+++
title = "Part 2: The Day-0 Blueprint, 60 Lines of io_uring, and My First Wall with O_DIRECT"
date = 2026-12-11
weight = 2
description = "Translating Day-0 technology bets into a strict bottom-up blueprint, running my first 60-line Linux io_uring experiment in Rust, and hitting EINVAL, EBADF, and packed-struct traps on day one."

[taxonomies]
tags = ["rust", "storage", "io_uring", "linux", "ruststor"]

[extra]
toc = true
+++

In [Part 1](@/blog/building-ruststor-from-scratch/part-01-why-and-tech-choices/index.md), I laid out the systems I studied and the five Day-0 technology bets behind [RustStor](https://ruststor.com). On December 12, 2025, it was time to stop sketching comparisons and write actual code.

The hardest engineering decision on day one was not which crate to import. It was deciding **what to build first** and what to deliberately ignore.

## 1. The Day-0 Blueprint (`00_system_design_spec`) and Why I Built Bottom-Up

A common way distributed storage projects fail early is building top-down: spending the first month wiring up gRPC endpoints, Raft elections, and fancy cluster CLIs while the storage backend underneath is still a toy `HashMap` in RAM. Everything looks great in demos until you swap in a real NVMe drive, and suddenly `O_DIRECT` alignment, `fdatasync` latency, and crash recovery force a rewrite of half the codebase.

So I wrote a one-page blueprint (`00_system_design_spec`) that kept the Control Plane completely off the hot 4 KiB I/O path, and locked myself into a strict bottom-up checklist (`01_architecture_tasks`):

![Day-0 OSD-Centric and WAL-First Architecture Blueprint](day0-architecture.svg)

My build order was rigid:

1. **Layer I: Local Block I/O Engine** (`BlockDevice` trait, `io_uring`, `O_DIRECT` aligned buffers, `MockDevice`, `NvmeDevice`, and a `block-bench` CLI)
2. **Layer II: Write-Ahead Log (WAL)** (checksummed entries, group commit, `kill -9` replay)
3. **Layer III: Local Metadata & Space Allocator** (`redb` + `BitmapAllocator` + `LocalObjectStore`)
4. **Layer IV+: Only then add QUIC networking, parallel replication, and OpenRaft**

If a single node cannot read, write, flush, and survive `kill -9` cleanly on a local NVMe drive, adding three nodes and Raft just multiplies the bugs by three.

## 2. Touching Raw Linux `io_uring` Before Writing Any Storage Abstraction

Before designing `trait BlockDevice`, I created a tiny standalone directory (`research/iouring`) with one goal: prove I actually understood how Linux `io_uring` works at the ring-buffer level before wrapping it in async Rust abstractions.

With traditional blocking `read()` and `write()` calls, every single I/O pays a syscall and a context switch into the kernel. With `io_uring`, user space and the Linux kernel share two ring buffers in memory:

- **Submission Queue (SQ):** User space pushes I/O descriptors (SQEs) into the ring.
- **Completion Queue (CQ):** The kernel posts completion events (CQEs) when DMA finishes.

![Linux io_uring Shared Submission Queue and Completion Queue Flow](iouring-sq-cq.svg)

My very first file (`research/iouring/src/main.rs`) was 60 lines of plain Rust using the `io-uring` crate: read `hello.txt` through the SQ/CQ ring, then write the exact bytes out to `output.txt`:

```rust
use io_uring::{opcode, types, IoUring};
use std::fs;
use std::os::unix::io::AsRawFd;

fn main() -> std::io::Result<()> {
    let mut ring = IoUring::new(8)?;

    // 1. Push a READ request into the Submission Queue
    let fd_in = fs::File::open("hello.txt")?;
    let mut buf = vec![0u8; 1024];

    let read_e = opcode::Read::new(
        types::Fd(fd_in.as_raw_fd()),
        buf.as_mut_ptr(),
        buf.len() as _,
    )
    .build()
    .user_data(0x42);

    unsafe {
        ring.submission()
            .push(&read_e)
            .expect("submission queue is full");
    }

    ring.submit_and_wait(1)?;

    let cqe = ring.completion().next().expect("completion queue is empty");
    assert_eq!(cqe.user_data(), 0x42);
    let bytes_read = cqe.result();
    assert!(bytes_read >= 0, "read error: {}", bytes_read);

    // 2. Push a WRITE request with the exact bytes read
    let fd_out = fs::File::create("output.txt")?;
    let write_e = opcode::Write::new(
        types::Fd(fd_out.as_raw_fd()),
        buf.as_ptr(),
        bytes_read as _,
    )
    .build()
    .user_data(0x43);

    unsafe {
        ring.submission()
            .push(&write_e)
            .expect("submission queue is full");
    }

    ring.submit_and_wait(1)?;

    let cqe_write = ring.completion().next().expect("completion queue is empty");
    assert!(cqe_write.result() >= 0, "write error: {}", cqe_write.result());
    Ok(())
}
```

Right after that, I wrote a `criterion` benchmark (`benches/io_benchmark.rs`) comparing synchronous `FileExt::read_at` against batched `io_uring` (`BATCH_SIZE = 128`) doing 4 KiB random reads with `O_DIRECT` on a 100 MiB file.

Two lessons stood out immediately:
1. **`unsafe` starts on line one.** The moment you pass `buf.as_mut_ptr()` into an SQE, Rust's borrow checker no longer knows the kernel is holding that address. If your code drops or moves `buf` before the matching CQE comes back, the NVMe controller will happily DMA bytes over freed memory.
2. **Batching is the whole point.** Calling `submit_and_wait(1)` on every I/O still pays one syscall per request. Pushing 128 SQEs and calling `submit_and_wait(128)` amortizes the syscall cost across the entire batch.

## 3. Four Real Walls I Hit in the First Four Hours

Moving from that tiny experiment into the real `storage` crate (`BlockDevice`, `MockDevice`, `NvmeDevice`) immediately produced four classic systems-programming traps (all recorded verbatim in my Day-1 notes `02_block_engine_design.md`):

### Wall 1: `EINVAL` the Second `O_DIRECT` Turns On
Buffered I/O through the Linux page cache hides disk latency until dirty-page writeback suddenly stalls everything by 50+ ms. To bypass the page cache, you open the file or raw device with `libc::O_DIRECT`.

The moment I passed a standard `Vec<u8>` buffer to an `O_DIRECT` read/write, Linux rejected it with **`EINVAL` (Invalid Argument)**. `O_DIRECT` requires three things to be aligned to the block/page boundary (4,096 bytes): the file offset, the transfer length, and the **memory address of the buffer in RAM**. A normal `Vec<u8>` makes zero guarantees about 4 KiB address alignment.

The fix was writing a dedicated `AlignedBuffer` using `std::alloc::Layout`:

```rust
use std::alloc::{alloc, dealloc, Layout};
use std::slice;

pub struct AlignedBuffer {
    ptr: *mut u8,
    layout: Layout,
    size: usize,
}

impl AlignedBuffer {
    pub fn new(size: usize, align: usize) -> Self {
        let layout = Layout::from_size_align(size, align).expect("invalid layout");
        let ptr = unsafe { alloc(layout) };
        assert!(!ptr.is_null(), "aligned allocation failed");
        Self { ptr, layout, size }
    }

    pub fn as_mut_slice(&mut self) -> &mut [u8] {
        unsafe { slice::from_raw_parts_mut(self.ptr, self.size) }
    }
}

unsafe impl Send for AlignedBuffer {}

impl Drop for AlignedBuffer {
    fn drop(&mut self) {
        unsafe { dealloc(self.ptr, self.layout) };
    }
}
```

Allocating and freeing aligned 4 KiB blocks on every I/O creates allocator churn, so the next commit added a reusable `BufferPool` (`Arc<Mutex<Vec<AlignedBuffer>>>`) plus a staging guard: if a caller passes an unaligned buffer to `write_at`, `NvmeDevice` detects it and copies into a pooled `AlignedBuffer` before issuing `O_DIRECT` I/O instead of crashing with `EINVAL`.

### Wall 2: `EBADF` from `File::open`
Silly in hindsight, painful for 15 minutes during integration testing: `std::fs::File::open(path)` opens in **read-only** mode. `NvmeDevice` initialized without complaint, passed read tests, and then blew up with `EBADF` (Bad File Descriptor) on the first `write_at`. Switching to `OpenOptions::new().read(true).write(true).custom_flags(libc::O_DIRECT)` fixed it.

### Wall 3: `NamedTempFile` Vanishing Underneath Concurrent Tests
In integration tests, I created a `tempfile::NamedTempFile`, passed its path string into `NvmeDevice`, and let the `NamedTempFile` handle drop at the end of a helper function. `NamedTempFile` unlinks the file on drop, so concurrent worker threads suddenly hit I/O failures against a file that no longer existed. Keeping the handle alive explicitly for the full lifetime of each test fixed the flakiness.

### Wall 4: `#[repr(packed)]` Hardware Structs in Rust
When I started adding NVMe admin IOCTL structs to query real controller capabilities (`IdentifyController`, `awupf`, ZNS support), hardware layouts had to be `#[repr(packed)]`. Rust strictly forbids taking references (`&cmd.field`) to fields of a packed struct because an unaligned reference is undefined behavior on some architectures. Every packed field had to be copied into a local stack variable before logging or branching on it.

## 4. Designing `trait BlockDevice` and the Buffer Strategy

Once `O_DIRECT` and alignment worked reliably, I locked down two core boundaries in the `storage` crate so upper layers (WAL, metadata, replication) never had to care about Linux syscalls or raw pointers.

First, a strict rule for **which buffer type belongs where** on the hot path:

![Rust Storage Engine Buffer Strategy: AlignedBuffer, BytesMut, Bytes vs Vec](buffer-data-flow.svg)

- **`AlignedBuffer`**: Sits strictly at the `O_DIRECT` / `io_uring` boundary (4 KiB page-aligned, recycled via `BufferPool`).
- **`bytes::BytesMut`**: Used on ingress and `read_raw()` paths for mutable, zero-copy header/payload slicing before calling `.freeze()`.
- **`bytes::Bytes`**: Immutable, reference-counted buffer passed across caches, channels, and replication fan-out (`clone()` is `O(1)` with zero `memcpy`).
- **`Vec<u8>`**: Banned from hot I/O paths because it is unaligned for `O_DIRECT` and deep-copies on `.clone()`.

Second, a clean `BlockDevice` trait backed by two implementations: `MockDevice` (an in-memory backend for fast, deterministic unit tests without NVMe hardware) and `NvmeDevice` (supporting `O_DIRECT` file/block I/O and NVMe admin commands, keeping a safe `pread`/`pwrite` fallback path while validating kernel `io_uring` passthrough):

```rust
#[async_trait]
pub trait BlockDevice: Send + Sync {
    async fn read_at(&self, offset: u64, len: u32) -> io::Result<Bytes>;
    async fn write_at(&self, offset: u64, data: Bytes) -> io::Result<()>;
    async fn read_raw(&self, offset: u64, len: u32) -> io::Result<BytesMut>;
    async fn flush(&self) -> io::Result<()>;
    async fn size(&self) -> io::Result<u64>;
    fn alignment(&self) -> usize;
}
```

Separating `BlockDevice` cleanly paid dividends for the rest of the year. When I later built the WAL, bitmap allocator, and recovery tests, every test could run in milliseconds on `MockDevice` during local development and then run unchanged against real NVMe drives via `block-bench`.

## Next Up: Part 3

By the end of Day 1, I could push aligned 4 KiB blocks straight to disk with `O_DIRECT` and `io_uring` and measure P99 latency with `block-bench`. None of it was crash-safe yet: kill the process mid-write and your data is half-written garbage.

In **Part 3**, I build the first Write-Ahead Log (`Magic | Length | CRC32 | Payload`), run `kill -9` recovery tests, realize why segmented WAL files on a filesystem hit a wall, and throw them away for a raw-device ring buffer with redundant primary/backup superblocks.
