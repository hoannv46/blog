+++
title = "Part 6: Control Plane with Embedded OpenRaft + redb, a Blind Failure Detector, and the Election Storms That Split MON From MGR"
date = 2026-12-17
weight = 6
description = "Why I embedded OpenRaft + redb instead of running external etcd or custom Paxos, Hard State vs. Soft State boundaries, a leader-failover bug that left 6 dead OSDs marked Up for 80+ minutes, and the election storms that forced me to split MON from MGR."

[taxonomies]
tags = ["rust", "storage", "openraft", "raft", "distributed-systems", "ruststor"]

[extra]
toc = true
+++

By the end of [Part 5](@/blog/building-ruststor-from-scratch/part-05-quic-rkyv-replication-deadlocks/index.md), the Data Plane could ship `RF=3` replicated writes over QUIC + `rkyv` and survive my first wave of distributed deadlocks.

One huge piece was still missing: **who owns the single source of truth for the `ClusterMap`?** Who decides an OSD is dead, who bumps the cluster `epoch` monotonically without crowning two leaders at once, and how do surviving OSDs learn when to re-peer?

That was the **Control Plane (Monitor)** milestone. I chose to embed **OpenRaft + `redb`** directly in Rust, and along the way ran straight into two unforgettable production-grade lessons: a failure detector blind spot right after leader failover, and Raft election storms that forced me to split MON from MGR.

## 1. Picking Consensus: Embedded `OpenRaft + redb` vs. External `etcd` vs. Custom Paxos

I weighed the three classic control-plane approaches used across storage systems:

- **Custom Multi-Paxos (Ceph style):** Proven for over a decade, yet building and maintaining custom Multi-Paxos solo is an enormous surface area for subtle bugs.
- **External `etcd` (Vitastor / Kubernetes style):** Mature and quick to wire up initially, but comes with two operational costs I wanted to avoid:
  1. Operators must run and babysit a **separate Go + `bbolt` HA cluster** (separate certs, periodic defrag, quota tuning, and a second distributed failure domain).
  2. `etcd` is a generic byte Key-Value store. Complex atomic transitions across `ClusterMap` state end up pushed into network CAS retry loops instead of strongly typed state-machine code.
- **Embedded `OpenRaft` + `redb` (My choice):**
  1. **Pure Rust, single stack:** Reuses the exact same `redb` ACID engine from Part 4 for the Raft log and state-machine snapshots, with zero C++ RocksDB or external Go binary to operate.
  2. **Typed Rust state machine:** The `ClusterMap` (a 2-level `Host -> OSD` hierarchy for host-level failure domains, plus `Pool` definitions and monotonic `epoch`) lives directly inside OpenRaft's state machine. Mutations like `RegisterOsd`, `MarkOsdDown`, and `UpdatePool` execute atomically under Rust's type system.
  3. **CP control plane, cached Data Plane:** A 3- or 5-node Monitor quorum is strictly CP: during a 1-3 second leader election, admin mutations pause, while **clients and OSDs keep serving I/O from their cached `ClusterMap`**. If a client writes with an outdated `epoch`, the OSD simply rejects it with `E_STALE_MAP` carrying the latest `epoch` so the client refreshes cleanly.

## 2. Hard State vs. Soft State, and Choosing Stateful PGs

A classic rookie mistake with Raft is pushing everything through consensus. If dozens of OSDs heartbeat every 2-3 seconds with IOPS and capacity metrics, committing every heartbeat through Raft + `fsync` quickly chokes the Monitor.

I drew a strict boundary between two classes of state:

![Control Plane architecture separating Hard State in redb/OpenRaft from Soft State in RAM across 3 Monitors, OSDs, and Smart Clients](control-plane-hard-vs-soft-state.svg)

- **Hard State (Raft-committed and persisted in `redb`):** The `ClusterMap` (`epoch`, `hosts`, `osds`, `pools`) and actual topology transitions (`Up -> Down`, pool creation, cluster config changes).
- **Soft State (In-memory on the Leader only, never written to Raft):** Each OSD's `last_heartbeat` timestamp and aggregated `PGStats` reported periodically by OSDs.

On the Data Plane side, I deliberately picked **Ceph-style Stateful PGs** over purely stateless shards: every PG tracks its own `epoch`, lifecycle state (`Creating -> Peering -> Active+Clean / Degraded / Recovering -> Down`), and operation log (`log_tail..log_head`). The Monitor merely observes aggregated `PGMap` health and stamps authoritative epochs, while each Primary OSD drives peering peer-to-peer with its Secondaries. If a server drops off the network for 5 minutes and returns, OSDs compare two integers (`epoch` and `log_head`) and replay only the missed writes without scanning entire drives or bottlenecking the Monitor.

Separating Hard State from Soft State kept Raft lean and fast, **yet hid a subtle trap** that only surfaced when I pulled power on a real server.

## 3. The Failure Detector Blind Spot After Raft Leader Failover

During a power-off failure test on a 4-node cluster, an unlucky coincidence happened: **Node 4 hosted both 6 OSDs AND the current Raft Leader**.

OpenRaft did its job cleanly: within a second, Monitor 2 detected the lost Leader, won a quorum vote, and took over leadership.

Yet 10 minutes later, and then **over 80 minutes later** (well past the 60-second heartbeat timeout), the cluster status still showed something bizarre:

- `osd`: reported **all 22/22 OSDs as `Up`** even though the 6 OSDs on Node 4 had been powered off the entire time.
- Hundreds of PGs whose Primary lived on those 6 dead OSDs remained permanently wedged in `creating/missing`, never transitioning to `Degraded` and never triggering automatic re-peering.

![Failure detector blind spot after Raft leader failover vs heartbeat seeding fix](failure-detector-blind-spot.svg)

Tracing the failure-detector loop revealed a painfully obvious flaw in hindsight:

1. Because `heartbeats` was **in-memory Soft State**, when Monitor 2 became the new Leader, its `heartbeats` map started **completely empty (`{}`)**.
2. Within 2 seconds, the 16 surviving OSDs sent heartbeats and populated their entries in `heartbeats`.
3. The 6 dead OSDs on powered-off Node 4 **never sent a heartbeat**, so they **never got an entry in `heartbeats`**.
4. The timeout checker iterated `for entry in heartbeats.iter() { if elapsed > timeout { mark_down() } }`! Because dead OSDs were absent from the map, they were **completely invisible forever**.

The fix was tiny, yet became a permanent rule in my head: **Heartbeat Seeding on `Follower -> Leader` transition**:

```rust
// Whenever a Monitor transitions from Follower to Leader,
// seed in-memory Soft State from Raft-persisted Hard State (ClusterMap)
if !was_leader {
    was_leader = true;
    let map = state_machine.get_cluster_map();
    for (osd_id, osd) in &map.osds {
        if osd.state == OsdState::Up && !heartbeats.contains_key(osd_id) {
            heartbeats.insert(*osd_id, OsdHeartbeat::seeded_at(now));
        }
    }
}
```

With those ten lines: the 16 live OSDs overwrite their seeded timestamp within ~2 seconds via real heartbeats, while the 6 dead OSDs silently age out past the timeout window, get marked `Down`, and trigger automatic re-peering and recovery.

The takeaway is universal: **any absence-based failure detector backed by Soft State MUST be seeded from Hard State upon leader failover.**

*(In related `kill -9` restart tests, I hit a twin Soft-State bug: when killed OSDs rebooted quickly and re-registered `Up`, the Monitor kept the previous dead process's stale `active+clean` PG stats in memory, tricking convergence checks into firing benchmarks while OSDs were still replaying their WALs. Immediately marking a rebooting OSD's PGs as `Peering` on re-registration, paired with parallelizing WAL boot recovery across slots, eliminated that false-ready window completely.)*

## 4. The Monolithic Monitor Mistake and the Election Storms That Split MON From MGR

Early on, I loved having **one monolithic Monitor daemon**. Because it felt convenient, every new operational feature went straight into the same binary:

- OpenRaft consensus + `redb` log + `ClusterMap`
- OSD liveness / failure detector
- **Smart PG Balancer** (computing PG migrations to balance capacity and load)
- **Prometheus HTTP Exporter** (scraping and formatting thousands of text metrics on demand)
- Dynamic QoS adjuster, backup scheduler, and GC coordinator

Everything looked fine on tiny dev clusters until PG counts and telemetry load grew. Then **Raft election storms started firing out of nowhere.**

![Monolithic Monitor stalling Tokio past 500ms and triggering OpenRaft election storms vs decoupled Pure MON Quorum and Out-of-Quorum MGR](mon-mgr-split-architecture.svg)

The root cause was a classic runtime collision inside one **shared Tokio runtime**:

- OpenRaft ran tight liveness timers (`heartbeat_interval = 200ms`, `election_timeout = 500-800ms`) for fast failover.
- Whenever the Smart Balancer ran a heavy placement calculation or Prometheus scraped a large telemetry snapshot on that same Tokio runtime, **event-loop stalls exceeded 500ms**.
- Followers missed leader heartbeats, assumed the Leader had died, and launched `VoteRequest` storms. Constant leader churn froze `ClusterMap` updates and stalled metadata operations across the cluster.

That was the moment I finally appreciated why Ceph split `ceph-mgr` out of `ceph-mon` years ago. I refactored the Control Plane into two strictly isolated processes:

1. **MON (Pure Consensus Quorum Plane):**
   - Does only three things: OpenRaft consensus + `redb` persistence, authoritative `ClusterMap` state, and OSD liveness heartbeats.
   - Zero HTTP servers, zero balancer sweeps, zero Prometheus formatting. The event loop stays whisper-quiet so Raft's 200ms heartbeats never miss a beat.
2. **MGR (`rs-mgr`, Out-of-Quorum Management Plane):**
   - Runs completely **outside Raft quorum**, talking to MON over a gRPC control channel.
   - Owns all heavy management services: Prometheus Exporter, REST Admin API, Smart Balancer, Dynamic QoS, Backup Scheduler, and GC Coordinator.
   - The key payoff: **if MGR crashes, OOMs, or gets hammered by dashboards, Raft quorum and client storage I/O do not even notice.**

Once MON ran in pure consensus mode decoupled from MGR, the spurious election storms vanished completely.

## Next Up in Part 7

With a rock-solid Control Plane in place (embedded OpenRaft + `redb` owning `ClusterMap`, failover blind spots patched with seeding, and MON cleanly decoupled from MGR), the cluster finally had a reliable brain.

In **Part 7**, closing out Act 2, I step outside the storage nodes to connect real workloads: building the **Smart Client**, stateless **Hierarchical Rendezvous Hashing (HRW) / CRUSH** placement, **Pools**, the **`rsadmin`** CLI, and my first end-to-end observability stack.
