+++
title = "RustStor"
description = "Distributed block storage engine in Rust using raw NVMe io_uring, dual-stack RDMA RoCEv2/QUIC, and OpenRaft."
weight = 1

[taxonomies]
tags = ["rust", "storage", "rdma", "io_uring", "openstack", "kubernetes"]

[extra]
link_to = "https://ruststor.com"
+++

**RustStor** is a distributed, sharded block storage engine written in Rust for latency-sensitive databases, OpenStack Cinder, QEMU/KVM, and Kubernetes CSI workloads.

- Website: [ruststor.com](https://ruststor.com)
- Architecture Docs & Benchmarks: [github.com/ruststor/ruststor](https://github.com/ruststor/ruststor)
- Open-Source Integrations (Apache-2.0 / GPL-2.0): Cinder driver, native QEMU/Libvirt driver, FIO async engine, and Prometheus/Grafana deployment stack under [github.com/ruststor](https://github.com/ruststor).
