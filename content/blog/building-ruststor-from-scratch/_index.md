+++
title = "Building a Distributed Block Store in Rust from Scratch"
description = "A 12-part engineering chronicle of RustStor: from questioning existing storage stacks and picking technologies, to io_uring, raw NVMe, OpenRaft, 100GbE RoCEv2, and split-brain chaos testing."
template = "series.html"
transparent = true
sort_by = "weight"
insert_anchor_links = "left"

[extra]
series = true
toc = false
tags = ["rust", "storage", "distributed-systems", "ruststor"]
+++

This 12-part series documents the real engineering journey behind building [RustStor](https://ruststor.com) solo from December 2025: which storage systems I studied, which technical bets paid off, which ones broke on bare-metal hardware, and the ugly bugs that shaped the current `v1.2.x` architecture.

Full disclosure: the production core of RustStor is proprietary (while the OpenStack Cinder, native QEMU/KVM, FIO engine, and observability repos are open-source under Apache-2.0/GPL-2.0). This series focuses on the architecture trade-offs, Linux/Rust fundamentals, and real failure modes that matter to anyone building storage infrastructure.

### Series Roadmap (12 Parts)

#### Act 1: Foundations and Single-Node NVMe Core
1. **[Part 1: Why build another block store? Studying Ceph, Vitastor, Mayastor, and Longhorn, five Day-0 bets, and what broke later.](@/blog/building-ruststor-from-scratch/part-01-why-and-tech-choices/index.md)**
2. **[Part 2: The Day-0 blueprint, a 60-line Linux `io_uring` experiment, `O_DIRECT` `EINVAL`, `AlignedBuffer`, and `Bytes`/`BytesMut`.](@/blog/building-ruststor-from-scratch/part-02-day0-blueprint-and-iouring/index.md)**
3. **[Part 3: Building a Write-Ahead Log from scratch: from segmented files to a raw-device ring buffer, primary/backup superblocks, and `kill -9` recovery.](@/blog/building-ruststor-from-scratch/part-03-wal-and-raw-ring-buffer/index.md)**
4. **[Part 4: Local metadata and space allocation: `redb` + `rkyv`, designing a persistent `BitmapAllocator`, and assembling `LocalObjectStore`.](@/blog/building-ruststor-from-scratch/part-04-metadata-allocator-local-store/index.md)**

#### Act 2: Going Distributed
5. **[Part 5: QUIC (`quinn`), the pivot to zero-copy `rkyv`, WAL-first parallel replication, and my first real deadlocks.](@/blog/building-ruststor-from-scratch/part-05-quic-rkyv-replication-deadlocks/index.md)**
6. **[Part 6: Control Plane with embedded OpenRaft + `redb`, a blind failure detector, and the election storms that forced me to split MON from MGR.](@/blog/building-ruststor-from-scratch/part-06-openraft-control-plane-mon-mgr-split/index.md)**
7. **Part 7** *(upcoming)*: Smart Client, deterministic CRUSH/HRW placement, Pools, `rsadmin`, and first end-to-end observability.

#### Act 3: Chasing Sub-Millisecond Tail Latency on Bare Metal
8. **Part 8** *(upcoming)*: Leaving ext4/XFS behind: the single-disk raw NVMe layout (`RSDISK01`) and thread-per-core `io_uring`.
9. **Part 9** *(upcoming)*: Moving to 100GbE Dual-Plane RDMA RoCEv2 (`ibverbs`): the 1ms Tokio timer-wheel trap (`sleep(100us)` turning into `1,056us`) and a 3-tier `AsyncFd` CQ.
10. **Part 10** *(upcoming)*: Write-path latency surgery: fixing the Tokio `Notify` double park/unpark trap, NUMA pinning, and the Dekker `SeqCst` wakeup race.

#### Act 4: Enterprise Services, Cloud Integration, and Durability Proof
11. **Part 11** *(upcoming)*: `O(1)` snapshot lineage, inline `RS64` compression, SIMD Reed-Solomon EC (`4+2`), and native QEMU/OpenStack Cinder/Kubernetes CSI.
12. **Part 12** *(upcoming)*: Proving durability under fire: Linux `netns` split-brain chaos runs, Deterministic Simulation Testing (DST), and 72-hour soak qualification.
