+++
title = "Part 1: Why Build Another Block Store? Studying Ceph, Vitastor, Mayastor, and Five Day-0 Bets"
date = 2026-12-10
weight = 1
description = "Starting a distributed block storage engine solo sounds slightly reckless. Here is the hardware frustration that kicked it off, what I learned from Ceph, Vitastor, Mayastor, and Longhorn, my five Day-0 technology bets, and which ones came back to bite me."

[taxonomies]
tags = ["rust", "storage", "distributed-systems", "architecture", "ruststor"]

[extra]
toc = true
+++

Starting a distributed block storage engine by yourself sounds slightly reckless. Ceph has more than a decade of production scars. Vitastor is already fast. OpenEBS Mayastor already runs SPDK in Rust.

Yet in December 2025, I opened an empty directory and started designing what became [RustStor](https://ruststor.com).

The trigger was a frustration anyone who operates modern all-NVMe clusters has seen up close: you buy servers full of PCIe Gen5 NVMe drives capable of 10-20 microsecond media latency and wire them with 100GbE networking (under 10 microseconds on the wire). Then you put a traditional software-defined storage stack on top, run a 4 KiB database workload, and watch CPU cores hit 100% while the NVMe drives sit under 30% utilization and P99 latency spikes past 10-20 milliseconds.

Modern hardware is not slow. The software layer sitting on top of it eats 70-90% of the latency budget.

![4 KiB Write Latency Budget: Hardware vs Traditional SDS Software](latency-budget.svg)

This first post has zero code. Before writing a single struct or syscall, I spent time dissecting four existing storage systems, making five explicit technology bets, and listing the ugly realities I knew I would have to survive.

## 1. What I Studied (and Deliberately Rejected)

Nobody builds a storage engine from a blank slate. Almost every design choice in my earliest architecture notes (`00_system_design_spec` and `02_block_engine_design`) came from comparing four real systems:

### Ceph (BlueStore): The Blueprint for Correctness, Not Minimal Latency
Ceph is the gold standard in open-source storage for a reason. Studying it gave me two non-negotiable rules:
- **Keep the data path OSD-centric.** Clients compute placement locally (CRUSH-style deterministic hashing) instead of routing every 4 KiB I/O through a central metadata proxy.
- **Take epochs, peering, and failure domains seriously.** Fast storage that silently serves stale data after a network blip is useless.

At the same time, Ceph showed me exactly where latency disappears on all-NVMe clusters:
- Passing requests across thread pools and queues burns CPU on context switches and lock contention.
- Storing metadata in **RocksDB (LSM-tree)** introduces compaction stalls and a double-write tax (BlueStore WAL plus RocksDB WAL).
- Decades of C++ history and a custom Paxos stack make stripping the 4 KiB write path down to a few hundred microseconds brutally hard.

### Vitastor: The Closest Spiritual Cousin
Vitastor proved you do not need Ceph's internal weight to get reliable, low-latency replicated block storage. Its **WAL/journal-first** pipeline and flat on-disk layout were a huge influence on my first spec.

Where I deliberately diverged:
- **Memory safety under heavy concurrency:** Writing custom allocators, lock-free queues, and binary parsers in C/C++ means fighting subtle memory bugs forever.
- **External `etcd` dependency:** Relying on a separate Go/bbolt etcd cluster means operating a second distributed database with its own defrag, quota limits, and failure modes.

### OpenEBS Mayastor (SPDK): Respecting the Ceiling Without Becoming an Appliance
Because Mayastor is also written in Rust for NVMe workloads, I compared against it in detail right from day one.
- **What Mayastor nails:** Intel SPDK (userspace NVMe drivers + dedicated busy-polling cores) hits the absolute latency floor.
- **Why I walked away from SPDK:** SPDK unbinds NVMe drives from the Linux kernel (`vfio-pci`), demands hugepages, and burns 100% of pinned CPU cores even when zero I/O is happening. The moment you unbind a drive, standard Linux ops tools (`lsblk`, `iostat`, `nvme-cli`) go blind. I did not want to build an "SPDK appliance". I wanted a **Linux-native storage engine** that stays close to SPDK speed while still behaving like a normal Linux service.

### Longhorn: A Useful Counter-Example for Latency
Longhorn is approachable inside Kubernetes, which is why people like it. For latency-sensitive databases, though, two architectural choices are hard ceilings:
- **Go's Garbage Collector** makes flat sub-millisecond P99 latency hard under sustained high-IOPS churn.
- **Per-volume controller-replica chains wrapped in iSCSI** add hops and protocol overhead compared to a shared OSD mesh speaking a lean binary protocol.

### The Day-0 Comparison Matrix

![Distributed Block Storage Design Space: Operability vs Tail Latency](storage-landscape.svg)

| Dimension | Ceph (BlueStore) | Vitastor | Mayastor (SPDK) | Longhorn | My Day-0 Target |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Language | C++ | C / C++ | Rust + C (SPDK) | Go | Pure Rust core |
| Disk I/O | `libaio` / `io_uring` | `io_uring` / AIO | SPDK userspace polling | Standard Go I/O | Linux `io_uring` (`O_DIRECT`, `IOPOLL`) |
| Metadata | RocksDB (LSM) | Flat regions / slab | Etcd / custom | K8s / sparse files | WAL-first + embedded `redb` (B-tree) |
| Control Plane | Custom Paxos | External `etcd` | External `etcd` | K8s CRDs / `etcd` | Embedded `OpenRaft` |
| Network | TCP (Messenger v2) | TCP | NVMe-oF | TCP / iSCSI | QUIC (`quinn`) + `rkyv` (later + RDMA) |

## 2. Five Day-0 Technology Bets (and Honest Hindsight One Year Later)

Every architecture diagram looks clean before it hits real disks and switches. Looking back a year later, here are the five bets I made on day zero, why I made them, and what actually happened when they met bare-metal hardware:

![Five Day-0 Technology Bets vs One-Year Bare-Metal Reality](five-bets-scorecard.svg)

1. **Bet 1: Rust for the entire storage core.**
   - *Why:* Zero GC pauses like C++, with compile-time ownership checks over caches, async workers, and I/O buffers.
   - *Reality:* Huge win overall, but Rust does not save you once you hand raw pointers to Linux DMA (`io_uring`, NVMe `ioctl`, RDMA `ibverbs`). `unsafe`, 4 KiB buffer alignment, and `#[repr(packed)]` hardware structs show up in week one.

2. **Bet 2: Linux `io_uring` instead of `libaio` or SPDK.**
   - *Why:* Bet that batched SQ/CQ rings, `O_DIRECT`, `IOPOLL`, and registered fixed buffers could reach 90-98% of SPDK speed while keeping standard Linux kernel drivers and yielding CPU when idle.
   - *Reality:* Paid off. Keeping drives visible to standard Linux tooling made debugging and bare-metal operations drastically easier.

3. **Bet 3: Embedded `OpenRaft` + `redb` instead of external `etcd`.**
   - *Why:* One Rust binary to deploy, no external Go/bbolt cluster to baby-sit, and a strongly typed ClusterMap state machine.
   - *Reality:* Great operationally, **until it bit me hard**. Early on, running Prometheus scrapes and PG balancing on the same Tokio runtime as OpenRaft stalled the event loop past the 500ms election timeout and triggered Raft election storms (which forced me to decouple MON and MGR in Part 6).

4. **Bet 4: `redb` (pure-Rust B-tree) instead of RocksDB.**
   - *Why:* Pure-Rust build without heavy C++ FFI and no LSM compaction jitter on reads.
   - *Reality:* Solid for reads and early milestones, but heavy random-write metadata pressure eventually forced me to move hot metadata into RAM and design a raw NVMe metadata log for the next iteration.

5. **Bet 5: QUIC (`quinn`) + hybrid `bincode` / `rkyv` wire format.**
   - *Why:* Built-in TLS 1.3, multiplexed streams without TCP head-of-line blocking, `bincode` for control messages, and zero-copy `rkyv` for data payloads.
   - *Reality:* Great for general networks and mTLS fallback, **but it hit a hard latency ceiling**. User-space QUIC encryption and UDP overhead could not break below ~100-150 us on 100GbE, which eventually pushed me to build a Dual-Plane RDMA RoCEv2 (`ibverbs`) transport (where a single accidental `sleep(100us)` blew write latency up to `1,056 us`, covered in Part 9).

## 3. Three Hard Realities of Building Storage Solo

Beyond individual crates and protocols, three realities shaped everything that followed:

- **Skipping an abstraction means owning its failure modes forever.** Drop `etcd` and you own Raft compaction and split-brain fencing. Drop ext4/XFS and you own superblocks, free-space bitmaps, and partial-write recovery.
- **Making storage fast is the easy 20%; proving it is safe is the brutal 80%.** Hitting 150-microsecond 4 KiB writes is exciting. Proving that zero acknowledged writes vanish during a `kill -9`, a half-written WAL frame, or a real Linux `netns` network partition takes months of tedious chaos testing.
- **In storage, nobody trusts a diagram (especially from one engineer).** Bus factor and lack of multi-year production mileage are completely valid reasons for operators to be skeptical. The only honest answer is rigorous failure testing, transparent limitations, and reproducible benchmarks.

## Next Up: Part 2

With the reference architectures mapped out and the five bets on the table, **Part 2** gets hands-on: my Day-0 architecture blueprint (`00_system_design_spec`), the 60-line Rust `io_uring` experiment that started the codebase, and the very first wall I slammed into (`EINVAL` on `O_DIRECT`, `AlignedBuffer`, and `Bytes`/`BytesMut`).
