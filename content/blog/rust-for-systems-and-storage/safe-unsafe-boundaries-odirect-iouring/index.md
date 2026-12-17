+++
title = "Structuring Clean unsafe Boundaries in Rust for O_DIRECT and io_uring"
date = 2026-12-17
weight = 2
description = "High-performance storage in Rust cannot avoid unsafe. This post walks through three real UB traps (std::alloc for O_DIRECT, io_uring async cancellation causing DMA use-after-free, and raw disk struct casts) plus four rules that keep unsafe boundaries auditable."

[taxonomies]
tags = ["rust", "unsafe", "io_uring", "storage", "systems-programming"]

[extra]
toc = true
+++

In [Post 1](@/blog/rust-for-systems-and-storage/why-rust-over-c-cpp-for-storage/index.md), I stated an unavoidable reality: high-performance storage in Rust is never 100% safe Rust. You have to touch `unsafe` when allocating page-aligned buffers for `O_DIRECT`, passing DMA addresses into `io_uring`, or reading binary headers off raw block devices.

Engineers new to systems Rust often swing to one of two extremes: either avoiding `unsafe` at all costs (eating unnecessary buffer copies), or wrapping 150-line functions in a giant `unsafe { ... }` block as if writing C.

Both habits miss the point. `unsafe` in Rust **does not turn off the borrow checker**. It unlocks five narrow capabilities (dereferencing raw pointers, calling `unsafe fn` or FFI, accessing `static mut`, implementing `unsafe` traits, and reading union fields) and **shifts the burden of proving safety invariants onto you**.

This post covers the three nastiest `unsafe` traps I have dealt with around `O_DIRECT` and `io_uring`, and how I isolate them behind safe module boundaries so the rest of the codebase cannot trigger Undefined Behavior (UB).

## 1. The `O_DIRECT` Aligned Allocation Traps (`std::alloc`)

Linux `O_DIRECT` requires the buffer's RAM address to be aligned to the block size (typically `4096` bytes). Standard `Vec<u8>` does not guarantee 4 KiB alignment, so you end up writing an `AlignedBuf` around `std::alloc`.

That wrapper looks like 40 lines of trivial code, yet hides **three immediate UB traps**:

1. **Allocating `size == 0`:** Passing a zero-sized `Layout` into `std::alloc::alloc` or `alloc_zeroed` is **immediate Undefined Behavior** in Rust.
2. **Reading uninitialized memory as `&[u8]`:** Calling `alloc` (which leaves garbage bytes) and exposing `&[u8]` before every byte is written is **UB** under Rust's memory model, even on x86_64. Either use `alloc_zeroed`, or track initialized length explicitly with `MaybeUninit<u8>`.
3. **Mismatched `Layout` between `alloc` and `dealloc`:** Recomputing `Layout` slightly differently inside `Drop` corrupts the allocator silently.

The clean pattern stores the exact `Layout` inside private fields of a dedicated module, holds `NonNull<u8>`, and documents every `// SAFETY:` invariant explicitly:

```rust
use std::alloc::{alloc_zeroed, dealloc, handle_alloc_error, Layout};
use std::ptr::NonNull;
use std::slice;

pub struct AlignedBuf {
    ptr: NonNull<u8>,
    layout: Layout,
}

// SAFETY: AlignedBuf uniquely owns its heap allocation with no interior mutability;
// transferring ownership across threads (Send) or sharing &AlignedBuf (Sync) is sound.
unsafe impl Send for AlignedBuf {}
unsafe impl Sync for AlignedBuf {}

impl AlignedBuf {
    pub fn new_zeroed(size: usize, align: usize) -> Self {
        assert!(size > 0, "size must be non-zero");
        assert!(align.is_power_of_two(), "align must be power of two");
        assert!(size % align == 0, "size must be a multiple of align");

        let layout = Layout::from_size_align(size, align).expect("invalid layout");

        // SAFETY: layout.size() > 0 was asserted above.
        let raw = unsafe { alloc_zeroed(layout) };
        let ptr = NonNull::new(raw).unwrap_or_else(|| handle_alloc_error(layout));

        Self { ptr, layout }
    }

    pub fn as_slice(&self) -> &[u8] {
        // SAFETY: ptr is valid for layout.size() bytes and fully zero-initialized.
        unsafe { slice::from_raw_parts(self.ptr.as_ptr(), self.layout.size()) }
    }

    pub fn as_mut_slice(&mut self) -> &mut [u8] {
        // SAFETY: &mut self guarantees exclusive access across layout.size() bytes.
        unsafe { slice::from_raw_parts_mut(self.ptr.as_ptr(), self.layout.size()) }
    }
}

impl Drop for AlignedBuf {
    fn drop(&mut self) {
        // SAFETY: ptr was allocated with this exact self.layout and never freed earlier.
        unsafe { dealloc(self.ptr.as_ptr(), self.layout) };
    }
}
```

The real defense here is the **module privacy boundary**: because `ptr` and `layout` are private, no safe Rust code outside this module can mutate `layout` or alias two `AlignedBuf` instances onto the same pointer.

## 2. The Nastiest Trap: `io_uring` Async Cancellation Causing DMA Use-After-Free

This is the trap that catches even experienced Rust engineers moving from `epoll` to `io_uring`.

With readiness-based I/O (`epoll` + `pread`/`read`), the kernel only touches your buffer **during the synchronous syscall**. If you write `async fn read(&mut self, buf: &mut [u8])` and the caller wraps it in `tokio::time::timeout(...)`, dropping the Future on timeout frees `buf` safely because no kernel operation still holds its address.

With **`io_uring`**, the contract flips completely. Once you push a Submission Queue Entry (SQE) holding `buf.as_mut_ptr()` to Linux, **the NVMe controller can DMA straight into that RAM address at any instant until the kernel posts the matching CQE**.

![Why borrowing &mut [u8] causes DMA use-after-free on io_uring timeout cancellation vs completion-based ownership](iouring-cancel-uaf.svg)

If your API borrows `&mut [u8]` and a caller wraps it in `tokio::time::timeout`:

1. You submit `buf.as_mut_ptr()` in an SQE and `.await` the CQE.
2. The timeout fires: Tokio drops the Future immediately, Rust frees `buf`, and the heap allocator hands that memory to some unrelated metadata struct.
3. 50 microseconds later, the NVMe drive finishes reading 4 KiB and **DMAs directly on top of that live heap object**.

The borrow checker cannot catch this because it has no visibility into raw pointers held by the Linux kernel.

**The sound Rust pattern (`tokio-uring`, `monoio`, `compio`, and custom ring engines):** switch to **Completion-Based Ownership**.

```rust
// Unsound with io_uring if a caller can drop the Future via timeout/select!:
// async fn read_at_unsound(&self, offset: u64, buf: &mut [u8]) -> io::Result<usize>;

// Sound: move ownership of AlignedBuf into the ring's in-flight table
pub async fn read_at(
    &self,
    offset: u64,
    buf: AlignedBuf,
) -> (io::Result<usize>, AlignedBuf) {
    // 1. Move `buf` into an in-flight slot owned by the io_uring driver.
    // 2. Submit SQE pointing to that pinned buffer inside the slot.
    // 3. If the Future is dropped early, mark the slot Cancelled,
    //    and DO NOT free `buf` yet.
    // 4. When the kernel posts the CQE:
    //    - If Cancelled -> drop(buf) safely now that DMA is finished.
    //    - If active    -> return (Ok(n), buf) back to the caller for reuse.
    todo!()
}
```

Returning `(io::Result<usize>, AlignedBuf)` feels unusual at first if you come from C++ or Go, yet it turns the scariest DMA use-after-free bug into a **compile-time impossibility**: even if the caller cancels mid-flight, the ring keeps `buf` alive until the NVMe controller is genuinely done with it.

## 3. Reading `#[repr(C)]` Headers Off Raw Disk: Stop Blindly Casting Pointers

A C habit that quietly introduces UB in Rust is reading 4 KiB off disk and casting the raw pointer straight into a struct reference:

```rust
// Risky: alignment, invalid bit patterns from bit-rot, and hidden padding bytes
let sb: &Superblock = unsafe { &*(buf.as_ptr() as *const Superblock) };
```

That single line hides three traps:

1. **Misalignment:** If `buf` does not meet `align_of::<Superblock>()`, merely creating `&Superblock` is UB, even before reading a field.
2. **Invalid bit patterns from disk bit-rot:** If `Superblock` contains a `bool`, `enum`, or `NonZeroU64`, a single flipped bit turning a `bool` byte into `0x05` triggers immediate UB the moment you form `&Superblock`.
3. **Uninitialized padding bytes:** Casting a `#[repr(C)]` struct with implicit compiler padding back to `&[u8]` to write to disk reads uninitialized stack bytes (UB) and makes CRC32C checksums nondeterministic across builds.

My rule here is simple, zero-copy, and needs **zero `unsafe`**:

- Use only fixed-width primitive integers (`u32`, `u64`, `[u8; N]`) in on-disk structs, and **declare explicit `_pad: [u8; N]` fields** so there is zero implicit padding.
- Use **`bytemuck`** (`#[derive(Pod, Zeroable)]`) or **`zerocopy`** (`FromBytes`, `IntoBytes`). The compiler verifies at build time that every bit pattern is valid (accidentally adding a `bool` fails compilation) and that zero hidden padding exists, while runtime checks verify size and alignment cleanly.

```rust
use bytemuck::{Pod, Zeroable};

#[repr(C)]
#[derive(Clone, Copy, Pod, Zeroable)]
pub struct DiskSuperblock {
    pub magic: u64,
    pub wal_capacity: u64,
    pub ring_head: u64,
    pub ring_tail: u64,
    pub checksum: u32,
    pub _pad: u32, // Explicit padding: 40 bytes total, zero hidden padding bytes
}

pub fn parse_superblock(raw: &[u8]) -> Option<&DiskSuperblock> {
    bytemuck::try_from_bytes(raw.get(..std::mem::size_of::<DiskSuperblock>())?).ok()
}
```

Zero `unsafe`, safe even when parsing corrupted sectors off a dying drive, and still zero-copy.

## 4. Four Habits That Keep My `unsafe` Surface Small and Auditable

![Four classic Rust unsafe traps in storage and their sound engineering patterns](unsafe-safety-checklist.svg)

To prevent `unsafe` blocks from creeping across a storage codebase over time, I stick to four habits:

1. **Every `unsafe` block needs a real `// SAFETY:` invariant proof:** Never write filler comments like *"// SAFETY: cast pointer"*. State explicitly why the pointer is valid, aligned, initialized, and properly aliased. If writing that sentence makes you hesitate, you probably found a bug.
2. **Push `unsafe` to the lowest module boundary, keep 95%+ safe:** Isolate `AlignedBuf`, the `io_uring` ring driver, and C FFI behind private fields and safe wrappers. All upper layers (replication, WAL, allocator, metadata) stay strictly safe Rust.
3. **Run `Miri` on all CPU-side `unsafe` unit tests:** Running `cargo +nightly miri test` on `AlignedBuf`, custom allocators, binary parsers, and lock-free helpers catches alignment errors, uninitialized reads, mismatched `dealloc` layouts, and Stacked/Tree Borrows aliasing violations that normal `cargo test` silently passes. (`Miri` cannot execute real Linux `io_uring` syscalls, so keeping your buffer and parsing logic decoupled from syscalls pays off massively.)
4. **Reach for `bytemuck` or `zerocopy` before hand-writing pointer casts:** The less `unsafe` you write for byte reinterpretation, the smaller the audit surface stays where it actually belongs: kernel and hardware boundaries.

## Closing Thoughts

Writing storage in Rust is not about pretending `unsafe` does not exist. Real systems programming means accepting `unsafe` right where your code meets hardware (`O_DIRECT`, `io_uring` DMA, C FFI), wrapping it inside airtight module boundaries with explicit invariants, and hammering the CPU-side pieces with `Miri`.

Done right, you keep C-level bare-metal efficiency while preserving the exact reason to pick Rust in the first place: confidence that the vast majority of your storage engine cannot silently corrupt its own memory.
