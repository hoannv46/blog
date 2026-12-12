+++
title = "Part 3: Building a Write-Ahead Log from Scratch, Then Throwing Away Files for a Raw Ring Buffer"
date = 2026-12-12
weight = 3
description = "How I built my first segmented Write-Ahead Log in Rust, caught silent crash-recovery gaps, threw away filesystem WAL files after 3 days, and moved to a raw block device ring buffer with redundant superblocks."

[taxonomies]
tags = ["rust", "storage", "wal", "nvme", "ruststor"]

[extra]
toc = true
+++

At the end of [Part 2](@/blog/building-ruststor-from-scratch/part-02-day0-blueprint-and-iouring/index.md), I had a working `BlockDevice` abstraction (`MockDevice` and `NvmeDevice`) pushing 4 KiB aligned buffers through `O_DIRECT` and `io_uring`.

One huge problem remained: nothing was crash-safe. Kill the process halfway through writing an object and its metadata, and you wake up to half-written garbage.

That brought me to Layer II of my Day-0 checklist: the **Write-Ahead Log (WAL)**. What surprised me was how fast the first "obvious" design collapsed, and how much refactoring happened in just three days between December 12 and December 15, 2025.

## 1. The First Attempt: Binary Framing and Segmented WAL Files

My first instinct was to copy how classic databases (PostgreSQL, RocksDB) do it: create a directory of append-only segment files (`wal_000.log`, `wal_001.log`, ...) with file rotation and an in-memory `EntryID -> Offset` index.

Every entry used a simple 20-byte fixed header followed by raw payload bytes:

- **Magic (`4 bytes`):** `0x57414C4C` (`"WALL"`) to distinguish real records from zeroed or uninitialized disk bytes.
- **Entry ID (`8 bytes`):** Monotonic `u64` sequence number.
- **Length (`4 bytes`):** Payload byte length (`u32`).
- **Checksum (`4 bytes`):** `CRC32` over the payload.
- **Payload (`N bytes`):** The actual serialized write operation.

![WAL Binary Record Format and Crash Recovery Truncation Handling](wal-record-format.svg)

Writing and reading entries back in happy-path tests took only a few hours. Then I stopped and ran a gap analysis (`06_wal_gap_analysis.md`) against real database crash scenarios, and immediately caught two blind spots in my own tests:

1. **Torn / partial writes were completely untested.** A real power loss or `kill -9` rarely corrupts a neat single-entry test file. Usually the disk ends abruptly right after the 20-byte header, or halfway through the payload. Recovery must treat an unexpected EOF as a torn tail write, discard that unacknowledged record, and cleanly return all preceding valid entries.
2. **Mid-log bit-rot handling was naive.** My first corruption test only wrote one entry and flipped a bit in it. If Entry 1 is valid, Entry 2 has a bad CRC32, and Entry 3 follows after it, recovery must stop cleanly at Entry 1 instead of crashing or silently skipping over Entry 2.

Adding explicit `test_wal_partial_write` and `test_wal_mid_corruption` cases caught edge cases in `read_exact` vs. short-buffer reads right away.

## 2. Why I Threw Away Segmented WAL Files After 3 Days

On December 15, right after getting segmented WAL files and rotation working, I stepped back and compared **Filesystem + `O_DIRECT`** against a **Raw Block Device** (`/dev/nvme0n1`) (`09_fs_vs_raw_comparison.md` and `10_raw_device_architecture.md`).

Here is an honest fact that surprised me when checking Linux 5.x/6.x benchmarks: raw throughput on modern XFS with `O_DIRECT` is only **3-5% slower** than a raw block device. So raw sequential speed alone was **not** the reason I threw away the filesystem WAL.

Three much more practical reasons forced the refactor:

![Filesystem Segmented WAL vs Raw Device Ring Buffer Comparison](fs-vs-raw-wal.svg)

1. **Tail latency determinism.** Even with `O_DIRECT`, ext4/XFS still runs JBD2 journaling, updates extent trees, and acquires inode locks during file creation and rotation. Those background hiccups show up right in P99 and P99.9 latency.
2. **You cannot create `wal_001.log` on `/dev/nvme0n1`.** My segmented `WalManager` depended heavily on `std::fs::read_dir`, `File::create`, and `PathBuf`. To the Linux kernel, a raw NVMe namespace is just one giant linear array of Logical Block Addresses (LBAs). There are no directories and no file rotation.
3. **Forcing the real architecture early.** Leaning on `mkdir` and `touch` hides the hardest part of a real Software-Defined Storage engine (just like Ceph BlueStore and Vitastor): owning the exact physical layout of the disk.

So on December 15, I deleted all `std::fs` and `PathBuf` dependencies from the WAL and rebuilt it directly on top of `trait BlockDevice` as a **Raw Device Circular Ring Buffer**.

## 3. Physical Layout: Ring Buffer + Redundant Primary & Backup Superblocks

Without a filesystem, the OSD needs a fixed anchor on disk so it knows where the WAL starts, how big it is, and where the active read/write pointers (`ring_tail`, `ring_head`) were before a crash.

Inspired by Ceph BlueStore's multi-copy labels and Vitastor's fixed regions (`12_industry_comparison_raw_device.md`), I laid out the raw device like this:

![Raw NVMe Block Device Physical Layout: Primary Superblock, WAL Ring Buffer, Data Region, Backup Superblock](raw-disk-layout.svg)

Four design details mattered immediately:

1. **Primary Superblock at LBA 0 (Offset `0 .. 4 KiB`):** Stores magic bytes, format version, `wal_capacity`, `ring_head`, `ring_tail`, and its own CRC checksum.
2. **Backup Superblock at the very end (`device_size - 4 KiB`):** On my first raw WAL draft, the superblock only lived at LBA 0. One bad sector at offset 0 meant losing the entire disk. Mirroring the superblock to the final 4 KiB block lets recovery detect a corrupt LBA 0, load the backup copy, and automatically **self-heal LBA 0** on boot.
3. **Wrap-around writes + 4 KiB `O_DIRECT` page padding:** When a WAL entry reaches the end of the ring region, the writer splits it cleanly and wraps the remainder back to offset `4 KiB`. Internally, the WAL buffers incoming appends in a 4 KiB `AlignedBuffer`; on `sync()`, any partial tail page is zero-padded and flushed so `NvmeDevice` never sees an unaligned write.
4. **Losing `ls` and `cat`:** The immediate tax of leaving ext4/XFS was losing standard OS inspection tools. The very next commit introduced a tiny CLI (`sds-admin`, later renamed `rsadmin`) just to format raw disks and dump superblock fields for debugging.

In simplified Rust, the core WAL abstraction shrunk to a clean `BlockDevice`-only interface:

```rust
pub const WAL_MAGIC: u32 = 0x5741_4C4C; // "WALL"

#[repr(C)]
pub struct WalHeader {
    pub magic: u32,
    pub entry_id: u64,
    pub payload_len: u32,
    pub crc32: u32,
}

#[repr(C)]
pub struct Superblock {
    pub magic: u64,
    pub wal_capacity: u64,
    pub ring_head: u64, // next write offset in ring
    pub ring_tail: u64, // oldest uncompacted offset in ring
    pub checksum: u32,
}
```

Because `Wal` only talks to `Arc<dyn BlockDevice>`, the exact same ring-buffer wrap-around, torn-write, and corrupted-LBA-0 self-healing tests ran in milliseconds on `MockDevice` and unchanged on real NVMe devices.

## 4. Honest Limitations at the End of Phase 2

Looking back at my Phase 2 architecture review (`13_phase_2_architecture_review.md`), this raw WAL was solid enough to build an Object Store on top of, **but it was far from done**. Three real bottlenecks were already obvious:

1. **Single `tokio::sync::Mutex` around the WAL:** Holding an async lock across `Superblock + PageBuffer + Index` while awaiting disk I/O kept ordering simple and safe, but serialized all appends to a single NVMe drive. (Later waves replaced this with sharded thread-per-core WALs and a `SyncCoalescer`.)
2. **Tail-page write amplification on frequent `sync()`:** Zero-padding and rewriting the same partial 4 KiB page on every individual `sync()` satisfies `O_DIRECT` alignment, but burns extra NAND writes without group commit batching.
3. **Linear startup scan time:** `Wal::recover()` scanned from `ring_tail` to `ring_head` hashing every entry to rebuild the in-memory index. Fine for a 64-512 MiB prototype WAL, too slow for multi-gigabyte logs without periodic checkpoints.

## Next Up: Part 4

By December 15, I had a raw-device WAL that survived `kill -9`, torn writes, and even a wiped LBA 0. Still, a WAL is only a journal: it cannot map object IDs to disk offsets or track free space across a terabyte NVMe drive.

In **Part 4**, I build Layer III: choosing `redb` + `rkyv` for local metadata, writing a persistent `BitmapAllocator` for the Data Region (making sure it never overwrites the Backup Superblock!), and assembling the first complete single-node `LocalObjectStore`.
