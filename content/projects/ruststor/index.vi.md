+++
title = "RustStor"
description = "Hệ thống lưu trữ block phân tán bằng Rust dùng raw NVMe io_uring, dual-stack RDMA RoCEv2/QUIC và OpenRaft."
weight = 1

[taxonomies]
tags = ["rust", "storage", "rdma", "io_uring", "openstack", "kubernetes"]

[extra]
link_to = "https://ruststor.com"
+++

**RustStor** là hệ thống lưu trữ block phân tán viết bằng Rust, tối ưu cho database độ trễ thấp, OpenStack Cinder, QEMU/KVM và Kubernetes CSI.

- Trang sản phẩm: [ruststor.com](https://ruststor.com)
- Tài liệu kiến trúc & Benchmark: [github.com/ruststor/ruststor](https://github.com/ruststor/ruststor)
- Lớp tích hợp mã nguồn mở (Apache-2.0 / GPL-2.0): Cinder driver, native QEMU/Libvirt driver, FIO async engine và stack Prometheus/Grafana tại [github.com/ruststor](https://github.com/ruststor).
