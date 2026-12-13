+++
title = "Exactly One Year After Commit #1: Taking RustStor and RustStorFS to the CNCF Ho Chi Minh Stage"
date = 2026-12-13
description = "On December 12, 2025 I pushed the first commit of RustStor. Exactly 365 days later, on December 12, 2026, I presented RustStor and RustStorFS at Cloud Native Vietnam Meetup in Ho Chi Minh City."

[taxonomies]
tags = ["rust", "storage", "cncf", "kubernetes", "ruststor", "ruststorfs"]

[extra]
toc = true
social_media_card = "cncf-hcm-meetup-4.jpg"
+++

Yesterday, December 12, 2026, I walked on stage at **CNCF Cloud Native Ho Chi Minh Meetup #4** (co-organized with **OpenInfra User Group Vietnam** and hosted at LUMI HUB / Cloud Thinker) to deliver Keynote 03: *"RustStor: Next-Generation High-Performance Storage Architecture"*.

What only really hit me right before the talk was the date. When I checked my git history earlier in the week, the very first commit of [RustStor](https://ruststor.com) was stamped **December 12, 2025**. Exactly 365 days earlier, down to the day.

A year ago yesterday, my entire storage project was a 60-line `io_uring` prototype reading `hello.txt` into an unaligned buffer and immediately failing with `EINVAL` the moment I turned on `O_DIRECT`. Twelve months later, I was walking systems and cloud-native engineers through dual-plane 100GbE RoCEv2, raw NVMe layouts, OpenRaft election storms, Linux `netns` split-brain chaos runs, and a second distributed filesystem built around the exact opposite architecture.

![CNCF Cloud Native Ho Chi Minh Meetup #4 Agenda, Keynote 03: RustStor](cncf-hcm-meetup-4.jpg)

![One Year of RustStor: From First Commit on Dec 12, 2025 to CNCF Ho Chi Minh on Dec 12, 2026](one-year-timeline.svg)

## What I Shared at Cloud Native Vietnam

Instead of giving a glossy product pitch, I structured the 18-slide deck around the actual engineering bottlenecks and failures from the past year:

### 1. Modern NVMe and 100GbE Are Not Slow; Software Is
PCIe Gen5 NVMe media takes 10-20 microseconds and a 100GbE RoCEv2 hop takes under 10 microseconds. Yet traditional software-defined storage stacks routinely peg CPU cores at 100% while NVMe drives sit below 30% utilization and P99 latency shoots past 10-20 ms. Most of the latency budget disappears into thread-pool context switches, lock contention, filesystem + LSM compaction write amplification, and GC pauses.

### 2. Real War Stories That Got the Most Questions
The slides that sparked the best conversations in Q&A and networking were not the happy-path numbers. They were the ugly bugs:

- **Why I embedded OpenRaft instead of operating external `etcd`, and the election storm it caused:** Running a single Rust binary eliminated a second distributed Go/bbolt cluster to defrag and monitor. Early on, though, running Prometheus scrapes and PG balancing on the same Tokio runtime as OpenRaft stalled the event loop past the 500ms election timeout and triggered election storms. Moving all management and telemetry into a decoupled out-of-quorum MGR process killed that failure mode permanently.
- **Why turning on 100GbE RDMA initially made writes 7x slower than QUIC:** Local NVMe `wal_flush` took 28 microseconds, yet 4 KiB replicated writes jumped to `1,142 us` P50. Tracing caught a single `tokio::time::sleep(100us)` backoff inside the RDMA poller landing on Tokio's ~1ms timer wheel and parking workers for `1,056 us` on every I/O. Replacing that with a 3-tier event-driven `ibv_comp_channel` + `AsyncFd` completion queue brought 4 KiB `Q1T1` reads down to `25 us` P50.
- **Why `SIGSTOP` is not a real network partition:** Unit tests and process pauses never caught real quorum-fencing bugs. Running real Linux `netns` split-brain partitions (20/20 runs, 0% dirty write leaks), deterministic simulation tests, and 72-hour chaos soak loops (2,355+ cycles) exposed subtle edge cases that looked impossible on paper.

### 3. Why Block and File/AI Forced Opposite Designs (`RustStor` vs. `RustStorFS`)
A question I got several times at the meetup was why I did not simply put a POSIX layer on top of RustStor. In practice, block OLTP workloads and AI/shared-file workloads fight each other:

- **[RustStor](https://ruststor.com) (`v1.2.149`):** Built for databases, OpenStack Cinder, native QEMU/KVM, and Kubernetes CSI `RWO`. Zero-metadata CRUSH/PG placement, raw NVMe layout (`RSDISK01`, zero ext4/XFS), inline parallel quorum + two-phase WAL.
- **[RustStorFS](https://ruststorfs.com) (`v1.3.0`):** Built for AI/ML training data, Kubernetes CSI `RWX`, and OpenStack Manila. Zero-PG master-directed placement (adding new NVMe drives absorbs fresh chunks with zero rebalance storm), a 64-shard lock-free in-memory MDS for millions of small files, ParallelRaft to remove sequential log head-of-line blocking, and a single namespace serving S3, POSIX (`fuse-uring`), Micro-pNFS, and GIL-free PyTorch `PyO3` without duplicating data.

### 4. Being Straightforward About Open-Core
I also kept the licensing model explicit on stage: the core storage engines are commercial (to fund long-term NVMe/RDMA/SPDK/DPU R&D and bare-metal qualification), while the entire layer that touches operator infrastructure (OpenStack Cinder and Manila drivers, native QEMU/Libvirt integration, public C-ABI header, FIO async engine, Kubernetes CSI Helm charts, and Prometheus/Grafana stack) is open-source under Apache-2.0 / GPL-2.0 so teams can audit 100% of their host integration.

## Three Lessons After 365 Days

If I had to compress an entire year of storage engineering into three rules I wish I had pinned to my wall on day one:

1. **Trace down to the microsecond before optimizing.** Intuition lies. One innocent `sleep(100us)` can erase the entire benefit of a 100GbE RDMA fabric.
2. **Test ugly kernel-level failures early.** Real `ip netns` partitions, sudden `kill -9`, torn WAL writes, and multi-day chaos soaks always catch bugs that clean unit tests miss.
3. **Let the workload dictate the architecture.** Trying to force block latency and billion-small-file shared storage into one rigid pattern compromises both.

## What Comes Next in Year 2

Standing on that stage yesterday felt like closing Chapter 1, not crossing a finish line. There is still plenty of honest engineering work ahead:

- **Releasing a free homelab edition of RustStor** so engineers can actually spin it up, pull cables, and test durability on their own hardware instead of reading slides.
- **Running clean, single-build benchmark sweeps** with explicit data compressibility ratios and dedicated external load-gen nodes (directly addressing sharp technical feedback I got from storage engineers online).
- **Continuing the [Building a Distributed Block Store in Rust from Scratch](@/blog/building-ruststor-from-scratch/_index.md) series** right here on this blog, walking slowly from Part 5 (QUIC, `rkyv`, and parallel replication) all the way through RDMA and split-brain testing.

A huge thank you to the **CNCF Cloud Native Ho Chi Minh** and **OpenInfra User Group Vietnam** organizers, **Cloud Thinker** for hosting the venue, and everyone who stayed through Q&A and networking with sharp questions on storage, Kubernetes CSI, and OpenStack.

Public architecture docs, benchmark reports, and open-source integration repos:
- **RustStor:** [ruststor.com](https://ruststor.com) · [github.com/ruststor](https://github.com/ruststor)
- **RustStorFS:** [ruststorfs.com](https://ruststorfs.com) · [github.com/ruststorfs](https://github.com/ruststorfs)
