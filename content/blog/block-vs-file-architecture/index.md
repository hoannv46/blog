+++
title = "Why Block Storage and Distributed Filesystems Need Opposite Architectures"
date = 2026-12-10
description = "Lessons from designing both a CRUSH/PG block store (RustStor) and a Zero-PG distributed filesystem (RustStorFS) in Rust."

[taxonomies]
tags = ["rust", "storage", "distributed-systems", "ruststor", "ruststorfs"]

[extra]
toc = true
# If cross-posting an article originally published on ruststor.com or ruststorfs.com,
# uncomment canonical_url to avoid SEO duplicate-content penalties:
# canonical_url = "https://ruststor.com/blog/your-original-slug/"
+++

When you already have a working distributed block storage engine, the obvious temptation is to bolt a metadata server on top of it and call it a distributed filesystem. We tried thinking through that path and ended up throwing it out.

Block workloads (databases, VM root volumes, Kubernetes RWO) and shared file/AI workloads (millions of small files, Kubernetes RWX, OpenStack Manila, PyTorch data loaders) pull almost every architectural knob in opposite directions.

## 1. Deterministic PG Hashing vs. Zero-PG Master Placement

For block storage ([RustStor](https://ruststor.com)), deterministic CRUSH/PG placement is great because clients compute object locations locally with zero metadata RPCs on the hot 4K I/O path.

On a shared filesystem ([RustStorFS](https://ruststorfs.com)), static PG hashing becomes a liability during Day-2 capacity expansion. Adding a new NVMe drive or node can trigger terabytes of background rebalance traffic right when the cluster is under pressure. Moving to master-directed 64 MiB chunk placement lets newly added drives simply absorb new writes with zero rebalance storm, while a separate management plane handles controlled background balancing.

## 2. Per-Volume Metadata vs. Sharded In-Memory MDS

A block volume only needs coarse-grained extent/block metadata. A filesystem serving image datasets, JSON labels, and CI caches gets hammered by `stat`, `open`, and directory traversal.

Splitting the inode and dentry index across 64 lock-free in-memory shards backed by a 3-node Raft + NVMe WAL control plane removes global directory lock contention from the metadata hot path.

## 3. Sequential Log Commits vs. ParallelRaft

Classic Raft commits log entries sequentially, which works well for a compact control-plane state machine like ClusterMap epochs. On a high-concurrency data plane, sequential log commits turn into head-of-line blocking. Using ParallelRaft lets non-conflicting LBA ranges commit out of order across thread-per-core `io_uring` workers.

## Summary

| Design Dimension | RustStor (Block) | RustStorFS (File / AI) |
| :--- | :--- | :--- |
| Placement | Zero-metadata CRUSH + PG | Zero-PG master-directed chunks |
| Metadata | Distributed per volume / PG | 64-shard lock-free in-memory MDS |
| Replication | Inline parallel quorum + 2-phase WAL | ParallelRaft (out-of-order commit) |
| Primary Protocols | QEMU, NVMe-oF ANA, VDUSE, CSI RWO | Unified S3 + POSIX (`fuse-uring`), Micro-pNFS, PyO3, CSI RWX |

More deep dives on `io_uring`, RDMA RoCEv2 tail latency, and split-brain testing coming next.
