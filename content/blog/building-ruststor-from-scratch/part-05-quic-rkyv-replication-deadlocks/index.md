+++
title = "Part 5: QUIC (quinn), the Pivot to Zero-Copy rkyv, WAL-First Replication, and My First Distributed Deadlocks"
date = 2026-12-14
weight = 5
description = "Stepping into Act 2 (Going Distributed): why I chose QUIC (quinn) over raw TCP, the pivot from bincode to zero-copy rkyv (+56% IOPS), building a WAL-first parallel quorum pipeline, and three real early deadlocks."

[taxonomies]
tags = ["rust", "storage", "quic", "rkyv", "replication", "ruststor"]

[extra]
toc = true
+++

By the end of [Part 4](@/blog/building-ruststor-from-scratch/part-04-metadata-allocator-local-store/index.md), I finally had a working single-node `LocalObjectStore`: a `BlockDevice` abstraction, a crash-safe raw WAL ring buffer, `redb` metadata, and a chunked `BitmapAllocator`.

Working on a single machine gives you a comfortable illusion of control. That illusion evaporated the moment I stepped into **Act 2: Going Distributed**. A write is no longer done after one local `fsync`. It has to cross a network to peer nodes, survive dropped packets, tolerate a slow or dead replica, preserve log order, and never wedge the cluster.

On paper it sounds like "open a socket and ship some bytes." In practice, my first few weeks building the network and replication layer forced an early U-turn on wire serialization and hit me with three unforgettable distributed deadlocks.

## 1. Transport Selection: Why QUIC (`quinn`) Beat Raw TCP (and Why RDMA Waited)

I put three transport options on the table for OSD-to-OSD communication: **raw TCP (`tokio::net`)**, **QUIC (`quinn` over UDP)**, and jumping straight to **RDMA (`ibverbs`)**.

I ruled out RDMA for this first distributed milestone immediately. RDMA pushes latency down into the low microseconds, but hardware dependencies, NIC drivers, and memory registration management would have stalled the project for months before basic replication even worked.

The real decision was raw TCP vs. QUIC:

![Raw TCP single-stream head-of-line blocking vs QUIC multi-stream isolation and async runtime bridge](quic-vs-tcp-streams.svg)

TCP has raw kernel throughput on its side, yet using it directly for distributed storage brings two immediate headaches:

1. **Building a custom multiplexed framing protocol:** If tiny `Heartbeat` packets, urgent `ApplyAck` replies, and multi-hundred-KiB WAL batches share one TCP socket, a single dropped packet in a bulk WAL batch stalls every `Heartbeat` queued behind it (Head-of-Line blocking), risking false election timeouts. Writing custom framing and priority queues over TCP is error-prone busywork.
2. **Cluster security and node identity:** TCP gives you plaintext bytes; you still have to wire up `tokio-rustls` and mutual authentication by hand.

Picking **`quinn` (QUIC)** solved both problems on day one:

- **Native independent streams:** I split traffic across a **Control Stream** for `Heartbeat`, a single long-lived **Data Stream** (preserving strict log order for `AppendEntries` batches), and an **Ack Stream** for `ApplyAck`. Packet loss on bulk data never blocks heartbeats.
- **Two-stage handshake:** The transport layer enforces **mTLS (TLS 1.3)** against a shared Cluster CA. Immediately afterward, Stream 0 runs an **Application Handshake** exchanging `version`, `node_id`, `cluster_id`, and `epoch`. Any misconfigured node from another cluster or mismatched protocol version is dropped on the spot.
- **Clean `Transport` trait boundary:** Even while choosing QUIC, I knew user-space UDP + TLS encryption CPU cost would eventually become a ceiling at 100GbE. I deliberately planned a hybrid roadmap: ship distributed correctness fast with QUIC in Act 2, and keep a clean `Transport` trait boundary so I could plug in an `ibverbs` RoCEv2 backend later (covered in **Part 9**) without rewriting replication.

One practical detail to bridge right here was living across two async runtimes: the disk loop ran on `tokio-uring`, while `quinn` ran on standard `tokio` (`epoll`). I bridged the two via `tokio::sync::mpsc` channels passing ref-counted `Bytes` handles cheaply between network tasks and disk loops.

## 2. The Serialization Plot Twist: Rejecting `rkyv`, Picking `bincode`, Then Reversing Course

This was one of my favorite humbling turns in Act 2.

On day one of designing the replication wire format, I actually **rejected `rkyv`**. My reasoning sounded smart on paper: `rkyv` zero-copy deserialization is instant on trusted local data, but on untrusted network buffers you have to run `check_archived_root` to validate relative pointers against out-of-bounds reads or unaligned access. I worried that validation walk would cost as much as simply deserializing with `bincode`, while locking me into rigid schemas.

Since the entire cluster was homogeneous Rust gated by a versioned handshake, I started with **`bincode`**. Two things hit me right after:

1. **A silent deserializer bug that hung replication:** The Primary used standard `bincode::serialize`, while the Secondary used `DefaultOptions::new().with_limit(len).allow_trailing_bytes().deserialize(...)` with the exact wire payload length `len`. Instead of returning an error, that strict byte limit caused `bincode` to return a valid `AppendEntries` message with an **empty entries vector (`count = 0`)**. The Primary spun forever waiting for quorum while the Secondary calmly logged receiving zero entries. Only dumping raw hex bytes off the wire (confirming 40+ KiB of valid payload) stopped me from blaming the network layer and exposed the mismatched deserializer options.
2. **Reality in benchmarks and library status:** Shortly afterward, I learned `bincode` 1.x development had stalled, and early profiling showed per-packet allocations and deserialization burning noticeable CPU on 4 KiB writes. Looking again at my original "untrusted network" assumption: every OSD-to-OSD stream already sat inside a mutually authenticated mTLS tunnel verified by a strict cluster handshake.

I reversed my earlier call and migrated the data path from `bincode` to **zero-copy `rkyv`**. On the exact same early benchmark harness, 4 KiB random write throughput jumped **+56% in IOPS** (from `1,629` to `2,546` IOPS) purely by cutting packet processing overhead and allocations.

## 3. The WAL-First Parallel Replication Pipeline (and Two Safety Gaps I Plugged Fast)

The biggest architectural fork in Act 2 was simple: **should bulk block writes go through OpenRaft?**

I chose the same split used by Ceph and Vitastor:

- **Control Plane** (Cluster Map, OSD membership, PG placement) belongs in **OpenRaft** (covered in Part 6).
- **Data Plane** (high-IOPS replication) uses a **custom Primary-Secondary WAL-first pipeline** so I control batching, stream backpressure, and WAL-to-socket flow directly.

![WAL-first parallel quorum replication pipeline for RF=3 with min_size=2](wal-first-replication.svg)

Under a standard `RF=3`, `min_size=2` quorum configuration, every write follows four steps:

1. The Primary appends `WriteOp` to its local WAL and `fsync`s (durability copy #1, `acks = 1`).
2. The Primary broadcasts batched `AppendEntries` (`term`, `prev_log_index`, `prev_log_term`, entries, `primary_commit`) in parallel to both Secondaries over their long-lived Data Streams.
3. Each Secondary validates log continuity, appends and `fsync`s to its own WAL, and returns an `ApplyAck` carrying `last_persisted_index`.
4. The moment `acks >= min_size` (Primary plus the faster Secondary, meaning 2 of 3 durable copies), the Primary replies `OK` to the client. If the third replica hits an NVMe or network tail spike, it finishes asynchronously off the client's critical latency path.

The diagram looked clean, yet testing immediately exposed two serious safety holes:

### Safety Gap 1: "Phantom Logs" from Checking Only `prev_log_index`
My very first Secondary check only asked: *"Do I already have an entry at `prev_log_index`?"* That is strictly unsafe.

Suppose Leader A in `Term 1` writes Index 5 to a Follower and crashes. Leader B wins `Term 2` without that entry and writes a completely different Index 5 tagged `Term 2`. If Leader A recovers unaware it was deposed and sends `AppendEntries(prev_log_index = 5)`, checking only the index says YES and grafts stale `Term 1` history onto valid `Term 2` data.

The proper fix was storing `term` in every WAL entry header and checking **both `(prev_log_index, prev_log_term)`**. On a term mismatch, the Secondary rejects the batch, truncates conflicting trailing entries, and lets the Primary backtrack `next_index` until they find a common ancestor.

### Safety Gap 2: Non-Idempotent Restart Replay
Early crash-restart testing revealed two more cracks: if the WAL's `next_id` counter reset on boot, IDs collided; and without tracking which WAL entries had already landed in `redb`, recovery had to replay the whole log from scratch.

The fix was clean and permanent:

- Persist `next_id` inside the **WAL Superblock** on every `sync()`.
- Store **`last_applied_index`** in a system table inside **`redb` and commit it in the exact same ACID `WriteTransaction` as `ObjectMetadata`**.
- On startup, `LocalObjectStore` reads only `last_applied_index + 1..`. That skips millions of already-persisted entries and guarantees that if power dies right between WAL append and metadata commit, only that single pending entry replays.

## 4. My First Three Real Distributed Deadlocks

Nothing keeps you humble quite like turning on `RF=3` for the first time and watching your cluster lock itself solid. Three real deadlocks hit me in the first few weeks of Act 2:

![Three real distributed deadlocks: AB-BA lock across await, missing QUIC flush, and silent WAL ID desync spin loop](distributed-deadlocks.svg)

### Deadlock 1: Holding an Async `RwLock` Across a Network `.await` (AB-BA Peering Hang)
On December 18, 2025, my write smoke test reported `PG is Creating` on the first call, then hung forever on the second.

Tracing the logs revealed a textbook distributed AB-BA deadlock:

- **OSD 1**'s background `tick()` grabbed a **Write Lock** on the PG state, then called `drive_peering()` and fired an RPC to **OSD 2** *while still holding that lock*.
- At the exact same moment, **OSD 2**'s `tick()` held its own **Write Lock** on the same PG. When OSD 1's RPC arrived at OSD 2, the handler tried to acquire a **Read Lock** to inspect the local log and blocked behind OSD 2's own `tick()`. Both nodes froze waiting for each other forever.

From that night on, I enforced a strict rule across the entire codebase: **Snapshot -> Unlock -> I/O -> Relock**. Never hold a state lock across a network or disk `.await`:

```rust
// Wrong: holding a Write Lock across network .await -> AB-BA deadlock
// {
//     let mut pg = pg_lock.write().await;
//     for peer in pg.peers() {
//         client.query_log(peer).await?;
//     }
// }

// Right: Short snapshot -> Drop lock -> Free I/O -> Short write update
let peers = {
    let pg = pg_lock.read().await;
    pg.peers().to_vec()
};

let mut responses = Vec::with_capacity(peers.len());
for peer in peers {
    responses.push(client.query_log(peer).await?);
}

{
    let mut pg = pg_lock.write().await;
    pg.apply_peering_responses(responses);
}
```

### Deadlock 2: The "Optimization" That Froze QUIC
Trying to squeeze out extra throughput, I deleted `send.flush().await?` after `send.write_all()` on the QUIC stream, assuming `quinn` would coalesce frames and save RTT overhead.

The result: all 32 PGs stayed permanently stuck in `Creating`. Without an explicit flush, `quinn`'s internal buffer held small `Heartbeat` and initial `AppendEntries` frames locally, while the Primary immediately blocked on `recv.read_exact()` waiting for an ACK to a packet that had never left the machine.

Putting `send.flush().await?` back after framing brought all 32 PGs straight to `Active+Clean`. Any latency optimization that breaks protocol liveness is just a deadlock wearing a clever disguise.

### Deadlock 3: A "Helpful" `return Ok(eid)` Masking a WAL ID Desync (0 IOPS, 130% CPU)
In early January 2026, running a multi-PG write benchmark produced a burst of 58 ops, then **IOPS dropped to 0** at `5.8%` completion while OSD processes pegged at `106-133%` CPU in a tight spin loop.

Logs showed the Primary pushing WAL IDs `72..100` while the Secondary's WAL was already at ID `4008`. How could the cluster drift by nearly 4,000 IDs without crashing immediately?

The culprit was one defensive line I had written for duplicate handling: when `eid < current_id`, it logged a warning and executed **`return Ok(eid)`** silently. The Secondary quietly dropped every incoming entry, the Primary never saw quorum advance, and the retry loop burned 130% CPU forever.

Flipping that single line from `return Ok(eid)` to **fail loudly (`return Err(...)`)** immediately exposed the per-PG WAL ID isolation bug underneath. In that same stabilization pass, I caught a sneaky local split-brain too: when a cluster map change evicted an old Primary from the acting set, I stopped its peer tasks cleanly but **forgot to demote its local `role` from `Leader` to `Follower`**. Both old and new Primaries kept running concurrent recovery ticks against each other, trapping the PG in `Degraded` indefinitely.

## Next Up in Part 6

With the Data Plane reliably moving replicated writes over QUIC + `rkyv`, validating `(prev_log_index, prev_log_term)`, and surviving my first wave of distributed deadlocks, `RF=3` writes finally stabilized.

One massive half of the brain was still missing, though: **who decides which OSD is Primary, who detects a dead node within 4 seconds, and who bumps the cluster epoch without crowning two kings at once?**

In **Part 6**, I build the **Control Plane using embedded OpenRaft + `redb`**, and run straight into the election storms that forced me to split MON from MGR.
