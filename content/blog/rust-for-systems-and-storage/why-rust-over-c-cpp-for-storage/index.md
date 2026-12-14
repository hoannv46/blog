+++
title = "Why I Chose Rust Over C and C++ for Building Storage Systems"
date = 2026-12-14
weight = 1
description = "A practical systems engineer's view of where Rust genuinely outperforms C/C++ in storage infrastructure (compile-time data-race prevention, GC-free buffer lifetimes, exhaustive state machines, isolated unsafe boundaries) and where Rust still hurts."

[taxonomies]
tags = ["rust", "cpp", "storage", "systems-programming"]

[extra]
toc = true
+++

In storage engineering, C and C++ are still the undisputed heavyweights. The Linux kernel, ZFS, Ceph, RocksDB, SPDK, and nearly every NVMe and RDMA driver stack are built on them. Claiming C and C++ are obsolete in storage would ignore reality.

Yet when I started building a new storage engine from scratch, I chose **Rust** over C++. That decision had nothing to do with hype or generic "memory safety" slogans. When you build a multi-threaded storage daemon writing directly to raw NVMe drives and taking responsibility for never losing user data, there are **five concrete places** where Rust saves hundreds of hours hunting down the nastiest bugs in the field.

This opening post in my open-ended Rust series walks through those five real advantages, followed by an honest look at what Rust does **not** make easier than C or C++.

![Practical comparison between C/C++ and Rust across four major storage engineering pain points](c-cpp-vs-rust-storage.svg)

## 1. Compile-Time Data Race Prevention Matters Even More Than Buffer Overflows

When people talk about Rust, they usually jump straight to buffer overflows and use-after-free bugs. In a modern storage engine, however, the bug that truly costs you sleep is not always an instant segfault (at least a crash leaves a core dump). The real nightmare is a **silent data race corrupting in-memory metadata or allocation bitmaps**, only surfacing as broken data after 72 hours under heavy load.

A storage node juggles concurrent paths constantly: network I/O workers, WAL flushers, background compaction or GC, data scrubbing, and cluster topology updates.

In C++, a mutex and the data it protects are completely separate variables:

```cpp
// C++: the mutex sits next to the data; the compiler never forces you to lock it
struct AllocatorState {
    std::mutex mu;
    std::vector<uint64_t> bitmap;
    uint64_t free_blocks;
};

void bad_path(AllocatorState& st) {
    // Forgot lock_guard? Compiles cleanly, passes single-threaded tests!
    st.free_blocks -= 1;
}
```

Once a codebase crosses tens of thousands of lines, one rushed maintenance patch touching `free_blocks` or `bitmap` without locking `mu` compiles without a whisper.

In Rust, **`Mutex<T>` and `RwLock<T>` wrap and own `T` directly**:

```rust
// Rust: you literally cannot obtain a reference to the inner state without the lock guard
struct AllocatorInner {
    bitmap: Vec<u64>,
    free_blocks: u64,
}

struct AllocatorState {
    inner: Mutex<AllocatorInner>,
}

fn safe_path(st: &AllocatorState) {
    let mut guard = st.inner.lock().unwrap();
    guard.free_blocks -= 1;
}
```

Combined with the auto-traits **`Send`** (safe to transfer ownership across threads) and **`Sync`** (safe to share immutable references across threads), the compiler rejects accidentally shipping a non-thread-safe handle to a worker thread at build time. When you build systems without a 10-person review team checking every lock acquisition, this alone is Rust's biggest edge over C and C++.

## 2. Zero-Copy Buffer Lifetimes Without Garbage Collection Pauses

Low-latency block storage cannot tolerate stop-the-world GC pauses (Go, Java) when targeting sub-millisecond P99.9 tail latency. C and C++ avoid GC, but push manual lifetime discipline across every packet and disk buffer in the pipeline.

Even modern C++ with `std::unique_ptr`, `std::move`, and `std::span` leaves subtle traps wide open:

- **`std::move` does not stop use-after-move:** The moved-from variable stays in scope in a "valid but unspecified" state, and the compiler happily lets you touch it again.
- **`std::span` and `std::string_view` carry no lifetime proof:** If a slice pointing into a network receive buffer outlives the backing allocation (easy to do across async queues), you silently inherit a dangling pointer.

Rust closes both gaps at **zero runtime cost**:

- **Moves are destructive:** Once ownership of an `AlignedBuffer` or `BytesMut` transfers from a network worker to a disk worker, the compiler forbids the old scope from touching it.
- **Borrowed slices (`&'a [u8]`) are lifetime-checked:** A slice cannot outlive its owner. When zero-copy sharing across async tasks is required, reference-counted types like `Bytes` give C++-grade slicing performance while freeing memory deterministically the instant the last handle drops.

## 3. State Machines and Disk Errors You Cannot Accidentally Ignore

At its core, a distributed storage engine is a dense collection of interacting state machines: Placement Group lifecycles (`Creating`, `Peering`, `ActiveClean`, `Degraded`, `Recovering`), raw WAL record recovery outcomes, and NVMe I/O error classes.

In C, errors are integer codes (`-EINVAL`, `-EIO`, `-ENOSPC`) that are notoriously easy to drop. In C++, hot-path exceptions are commonly disabled (`-fno-exceptions`) for predictability, and `enum class` cannot attach per-variant payloads cleanly without verbose `std::variant` + `std::visit` boilerplate.

Rust's **Algebraic Data Types (`enum` with payloads)**, **exhaustive `match`**, and `#[must_use] Result<T, E>` turn the compiler into an unforgiving reviewer:

```rust
enum WalReadStatus {
    Valid { seq: u64, payload: Vec<u8> },
    TornWrite { offset: u64 },
    ChecksumMismatch { offset: u64, expected: u32, actual: u32 },
    EndOfLog,
}

fn handle_recovery(status: WalReadStatus) -> Result<(), RecoveryError> {
    match status {
        WalReadStatus::Valid { seq, payload } => apply_entry(seq, &payload),
        WalReadStatus::TornWrite { offset } => truncate_tail(offset),
        WalReadStatus::ChecksumMismatch { offset, .. } => quarantine_tail(offset),
        WalReadStatus::EndOfLog => Ok(()),
    }
}
```

The real payoff shows up **six months later during maintenance**: add a new variant like `CorruptedHeader` to `WalReadStatus`, and the compiler immediately flags every single `match` site across the entire workspace that fails to handle it. In storage, a forgotten failure branch can silently eat data.

## 4. Shrinking the Memory Corruption Blast Radius with `unsafe`

To be completely upfront: **high-performance storage in Rust is never 100% safe Rust.**

You will write `unsafe` code wherever your engine touches hardware or the Linux kernel directly:

- Allocating 4 KiB page-aligned buffers (`std::alloc::Layout`) for `O_DIRECT`.
- Passing raw DMA buffer addresses into `io_uring` Submission Queue entries.
- Calling C FFI into `libibverbs` (RDMA RoCEv2) or interpreting `#[repr(C)]` headers off raw block devices.

So why does Rust still beat C/C++ if `unsafe` is unavoidable? Because of the **blast radius**:

![Memory corruption blast radius comparison between C/C++ (100% of codebase) and Rust (isolated unsafe island under 5%)](unsafe-blast-radius.svg)

In C and C++, **100% of the codebase is effectively `unsafe`**. When a segfault or silent heap corruption strikes at 3 AM, every subsystem from network parsing to quorum logic to bitmap allocation is a suspect.

In Rust, `unsafe` sits trapped inside a tiny cage (typically under 5% of the codebase) behind safe wrappers like `AlignedBuffer`, `BlockDevice`, or an RDMA context wrapper. The other 95%+ (RPC, replication, Raft, peering, allocator, WAL framing, scrub) stays in safe Rust. If undefined behavior or memory corruption ever happens, I know immediately to audit those few hundred `unsafe` lines instead of hunting across an entire codebase.

## 5. `Cargo`, `clippy`, and Strict Integer Discipline in Daily Work

Tooling sounds mundane until you live inside a codebase for a year:

- **One workflow for builds, tests, and benchmarks:** Anyone who has fought large C++ storage CMake trees, mismatched system headers, and cryptic linker errors immediately appreciates having unit tests, integration tests, `criterion` benchmarks, and `cargo-fuzz` unified under `Cargo`.
- **No silent integer truncation or signed/unsigned surprises:** Storage math constantly mixes sector counts (`u32`), buffer lengths (`usize`), and multi-terabyte LBA byte offsets (`u64`). C/C++ implicit conversions make 64-to-32-bit truncation bugs frighteningly easy to ship (and one truncated offset can overwrite the start of a drive). Rust forces explicit conversions (`u64::from(...)`, `try_into()`), and `clippy` flags risky `as` casts automatically.

## 6. Being Honest: What Rust Does NOT Make Easier Than C/C++

A balanced post has to call out the real trade-offs. After a full year writing storage in Rust, four pain points stand out clearly:

1. **Slow compile times:** Heavy use of generics and proc-macros (`rkyv`, `serde`, `tokio`) across multi-crate workspaces makes incremental and release LTO builds noticeably slower than C.
2. **Fighting the Borrow Checker at async DMA boundaries (`io_uring`):** Rust's `&mut [u8]` borrowing model shines for synchronous I/O, but breaks down with `io_uring` because the kernel still holds the DMA pointer even if an async future is cancelled mid-flight. You have to switch to completion-based buffer ownership, which makes APIs noticeably trickier than passing a `void*` in C.
3. **FFI friction with C-first infrastructure libraries:** SPDK, DPDK, `libibverbs`, `libfuse`, and Linux kernel headers are native to C. In C/C++ you `#include` and call them directly; in Rust you run `bindgen`, verify struct layouts, and carefully design safe wrappers.
4. **Rust cannot fix distributed systems logic bugs:** The compiler stops memory corruption and data races, **not deadlocks** (holding an async `RwLock` across a network `.await` still hangs your cluster), not split-brain bugs, not missing `fsync` ordering barriers, and not broken quorum protocols. The hardest problems in storage remain systems engineering problems regardless of language.

## Closing Thoughts

For me, choosing Rust over C and C++ for storage was never about claiming Rust is "faster than C++." Both compile down to comparable machine code via LLVM and GCC; real performance comes from data layout, cache locality, and kernel interaction.

I chose Rust because it **turns the most expensive silent failure classes in C/C++** (data races, dangling buffers, forgotten error branches, silent LBA integer truncation, and codebase-wide UB risk) **into compile-time errors on my dev box**, freeing my energy for the problems no compiler can solve for you: durability under failure, tail latency, and distributed correctness.

In future posts in this series, I will zoom into concrete Rust systems topics as they come up: structuring small `unsafe` boundaries for `O_DIRECT` and `io_uring`, memory layout and zero-copy patterns, `async`/Tokio traps at microsecond scale, and writing clean FFI wrappers around low-level C libraries.
