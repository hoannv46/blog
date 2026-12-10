+++
title = "Giới thiệu"
template = "info-page.html"
path = "/vi/about"

[extra]
toc = false
quick_navigation_buttons = false
+++

Tôi là **Nguyễn Văn Hoàn (HoanNV)**, kỹ sư hệ thống và lưu trữ tại Việt Nam.

Công việc chính của tôi xoay quanh thiết kế lõi hệ thống lưu trữ phân tán, đường I/O trên Linux (`io_uring`, NVMe, NVMe-oF), RDMA RoCEv2, thuật toán đồng thuận Raft, OpenStack và hạ tầng lưu trữ Kubernetes.

### Các dự án đang xây dựng

- **[RustStor](https://ruststor.com)** — Hệ thống lưu trữ block phân tán bằng Rust (`io_uring` raw NVMe, Dual-Stack RDMA RoCEv2/QUIC, OpenRaft, OpenStack Cinder, Kubernetes CSI).
- **[RustStorFS](https://ruststorfs.com)** — Hệ thống tệp phân tán bằng Rust (Zero-PG, 64-shard in-memory MDS, ParallelRaft, hợp nhất S3 + POSIX / pNFS / PyO3, OpenStack Manila).

### Nội dung trên blog này

Đây là sổ tay kỹ thuật cá nhân: các câu chuyện debug thực chiến, mổ xẻ số liệu benchmark, các đánh đổi trong thiết kế hệ thống phân tán và ghi chép về Linux storage. Tài liệu kiến trúc chính thức và báo cáo benchmark gốc của từng sản phẩm được lưu trên GitHub ([github.com/ruststor](https://github.com/ruststor) và [github.com/ruststorfs](https://github.com/ruststorfs)).

### Liên hệ

- GitHub: [github.com/ruststor](https://github.com/ruststor) / [github.com/ruststorfs](https://github.com/ruststorfs)
- Email: `contact@ruststor.com`
