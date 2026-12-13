+++
title = "Part 4: Local Metadata, a Chunked Bitmap Allocator, and My First Complete LocalObjectStore"
date = 2026-12-13
weight = 4
description = "Choosing redb over RocksDB and Sled, avoiding Ceph's legacy extent-allocator OOM trap with a constant-RAM chunked bitmap, wiring up LocalObjectStore, and facing the 50% double-write tax."

[taxonomies]
tags = ["rust", "storage", "redb", "allocator", "ruststor"]

[extra]
toc = true
+++

By the end of [Part 3](@/blog/building-ruststor-from-scratch/part-03-wal-and-raw-ring-buffer/index.md), I had a raw-device Write-Ahead Log running directly on `BlockDevice` with wrap-around ring-buffer writes and redundant primary/backup superblocks.

A WAL alone, though, is just a crash-safe journal. On December 15-16, 2025, I still could not answer two basic questions for a real storage node:

1. Given an `object_id`, **which physical LBAs on this NVMe drive hold its bytes?**
2. When a new write arrives, **which 4 KiB blocks in the Data Region are free**, and how do I free them back without fragmenting RAM to death?

That was Layer III: building a **Metadata Store**, a **Space Allocator**, and wiring all four single-node components into `LocalObjectStore`.

## 1. Choosing the Metadata Store

I evaluated four options to map `object_id (u64) -> ObjectMetadata` (extents, size, timestamps, checksums):

![Metadata Store Decision: RocksDB vs Sled vs Redb vs Custom In-Memory WAL](metadata-tradeoffs.svg)

- **RocksDB (Rejected):** Unmatched random write throughput, and proven inside Ceph BlueStore. I rejected it for two reasons: LSM compaction storms ruin P99 predictability, and dragging a massive C++ build chain into a pure-Rust storage core slows down everything.
- **Sled (Rejected):** Clean pure-Rust API, but stalled maintenance and stability concerns were a non-starter for storage metadata.
- **Custom In-Memory + WAL (Deferred):** The Vitastor-style ideal: zero disk reads on metadata lookup and zero write amplification (only sequential WAL appends). The catch is engineering time: writing custom snapshots, checkpoints, and crash recovery from scratch would have delayed the whole project by months.
- **`redb` (Selected for Phase 3):** Pure Rust, Copy-on-Write (CoW) B-Tree, strong ACID transactions, and zero LSM compaction stalls. It gave me **80% of the benefit of a custom metadata store with 1% of the code**, with a clean path to keep hot metadata in RAM later (and eventually explore NVMe hardware atomic writes via `AWUPF` / `RWF_ATOMIC`).

The trade-off with `redb` was explicit from day one: single-writer serialization and higher random-write amplification than an LSM-tree. To mitigate that, I batched updates and grouped related writes (Object Metadata + Allocator Bitmap chunks) inside the same ACID `WriteTransaction`.

## 2. Space Allocation: Why a Chunked Bitmap Beats a Free List

Leaving ext4/XFS meant owning free-space management across terabytes of 4 KiB blocks. The classic textbook choice is an **Extent Free List** (a linked list or B-tree of `(start, length)` free ranges). It looks compact on an empty disk: just one entry covering the whole drive.

Then you read Ceph BlueStore's history. Ceph originally shipped an extent-based allocator ("Stupid Allocator") whose RAM usage scaled linearly with fragmentation. As real clusters aged and fragmented into millions of tiny gaps, **OSD memory usage exploded into OOMs**, forcing Ceph to migrate to a **Bitmap Allocator**.

That single historical lesson settled the decision immediately:

![Chunked Bitmap Allocator: Constant 32 MB RAM per 1 TB NVMe and Implicit Coalescing](bitmap-allocator-math.svg)

With a bitmap (`0` = free, `1` = used, 1 bit per 4 KiB block):

- **RAM usage is constant forever:** A 1 TB NVMe drive has `268,435,456` blocks of 4 KiB. At 1 bit per block, the entire allocation map takes **32 MB of RAM** whether the disk is brand new or 99% fragmented.
- **Freeing auto-coalesces for free:** Freeing a block is just clearing a bit (`0`). Neighboring free blocks naturally merge into larger contiguous extents with zero tree-rebalancing or merge logic.
- **Fast First-Fit scanning:** A 64-bit CPU checks 64 bits (256 KiB of disk space) in one instruction (`trailing_zeros` / `tzcnt`). I chose **First-Fit** over Best-Fit because block storage allocates uniform 4 KiB / 64 KiB chunks rather than arbitrary heap sizes, so stopping at the first contiguous gap is both faster and avoids scanning the whole disk.
- **Chunked persistence inside `redb`:** Instead of writing a 32 MB blob on every write, the global bitmap is split into fixed chunks (`ChunkID: u32 -> BitmapBlob`), cached in RAM, and flushed atomically in `redb`.
- **Hard disk-region boundary:** The allocator is strictly clamped to `[DATA_REGION_START .. BACKUP_SUPERBLOCK_OFFSET]` so an allocation bug can never overwrite LBA 0, the WAL ring, or the Backup Superblock at the end of the drive.

## 3. Wiring Everything Into `LocalObjectStore`

On December 16, all four single-node building blocks finally came together in one struct:

```rust
pub struct ObjectMetadata {
    pub object_id: u64,
    pub size: u64,
    pub extents: Vec<Extent>,
    pub checksum: u32,
}

pub struct LocalObjectStore {
    device: Arc<dyn BlockDevice>,
    wal: Arc<Wal>,
    metadata: Arc<MetadataStore>,
    allocator: Arc<BitmapAllocator>,
}
```

This marked a real milestone: the DataNode stopped being an in-memory simulation and became a persistent single-node storage engine with full `put`, `get`, and `delete` paths:

- **`put(object_id, payload)`:** Append `WriteOp` to WAL and `sync()` (point of durability) -> allocate extents from `BitmapAllocator` -> write payload to `BlockDevice` -> commit `ObjectMetadata` + dirty bitmap chunks atomically in `redb`.
- **`get(object_id)`:** Look up `ObjectMetadata` in `redb` -> read extents from `BlockDevice` -> verify checksum.
- **`delete(object_id)`:** Append `DeleteOp` to WAL and `sync()` -> look up extents -> free bits in `BitmapAllocator` -> remove key from `redb`.

## 4. The Honest Post-MVP Audit

Right after getting the first CRUD integration tests green on December 16, I wrote a blunt self-evaluation. Putting the pieces together worked, **and immediately exposed four flaws**:

![LocalObjectStore Write Path: Phase 3 Double-Write vs Big-Redirect Optimization](double-write-vs-big-redirect.svg)

1. **The 50% Double-Write Penalty (Biggest Perf Issue):**
   Writing the entire payload into the WAL and then writing it a second time into the Data Region gives dead-simple crash consistency, **but literally cuts write bandwidth in half**. That audit immediately sketched the **Small-Journal / Big-Redirect** optimization I built later: keep small writes (`< 64 KiB`) sequential in the WAL, while large writes go directly to fresh Data Extents (`fsync`), and only a tiny `ObjectID -> Extents` metadata pointer enters the WAL.
2. **`LocalObjectStore::recover()` was still an empty `TODO` on day one of integration:**
   The WAL itself replayed entries cleanly, but the glue code that rolls pending `WriteOp`/`DeleteOp` entries forward idempotently into `BitmapAllocator` and `redb` still had to be wired up and hammered with `kill -9` tests.
3. **No per-`object_id` concurrency lock:**
   Two concurrent writes to the same `object_id` could interleave (`Alloc A -> Alloc B -> Write A -> Write B -> Meta B -> Meta A`), leaking extents or leaving loose last-write-wins ordering. That pushed me to add per-object lock striping (`DashMap` / striped `Mutex`).
4. **Checksum field was initially hardcoded to `0` in the MVP:**
   Storing a `checksum` field in `ObjectMetadata` means nothing until you actually compute CRC32C on every write and reject bit-rot on every read.

## End of Act 1, Next Up: Going Distributed (Part 5)

With `LocalObjectStore` working, crash-recovery gaps documented, and `MockDevice` + `NvmeDevice` tests passing, **Act 1 (Single-Node Core)** was finally complete.

In **Part 5**, I leave single-node safety behind and step into **Act 2 (Going Distributed)**: choosing QUIC (`quinn`) and zero-copy `rkyv`, building a WAL-first parallel replication pipeline across OSDs, and debugging my first real distributed deadlocks.
