+++
title = "Vì sao Block Storage và Distributed Filesystem cần hai kiến trúc đối lập"
date = 2026-12-10
description = "Ghi chép thiết kế khi xây dựng song song một hệ thống block storage (RustStor) và một hệ thống tệp phân tán (RustStorFS) bằng Rust."

[taxonomies]
tags = ["rust", "storage", "distributed-systems", "ruststor", "ruststorfs"]

[extra]
toc = true
# Nếu đăng lại một bài gốc đã xuất bản trên ruststor.com hoặc ruststorfs.com,
# bỏ comment dòng dưới để tránh bị Google phạt trùng nội dung SEO:
# canonical_url = "https://ruststor.com/blog/your-original-slug/"
+++

Khi đã có sẵn một block storage engine chạy ổn định, phản xạ tự nhiên là dựng thêm một lớp metadata server lên trên rồi gọi đó là distributed filesystem. Chúng tôi từng cân nhắc hướng đó, nhưng cuối cùng quyết định bỏ đi và thiết kế lại từ gốc.

Workload block (database OLTP, đĩa ảo KVM, Kubernetes RWO) và workload file/AI (hàng triệu file nhỏ, Kubernetes RWX, OpenStack Manila, PyTorch data loader) kéo gần như mọi quyết định kiến trúc về hai phía ngược nhau.

## 1. Hash PG cố định hay Zero-PG do Master điều phối

Với block storage ([RustStor](https://ruststor.com)), định tuyến CRUSH/PG rất hiệu quả vì client tự tính ra vị trí dữ liệu mà không cần hỏi metadata server trên đường I/O 4K.

Ngược lại, với hệ thống tệp phân tán ([RustStorFS](https://ruststorfs.com)), hash PG tĩnh lại gây đau đầu khi mở rộng cụm: chỉ cần cắm thêm một ổ NVMe hoặc một node mới có thể kích hoạt bão rebalance di chuyển hàng chục TB dữ liệu ngầm. Chuyển sang kiến trúc Zero-PG (chunk 64 MiB do Master phân bổ) giúp ổ đĩa mới chỉ cần đón các chunk ghi mới mà không gây bão dữ liệu, còn việc cân bằng nền được giao riêng cho Management Plane kiểm soát tốc độ.

## 2. Metadata theo Volume hay MDS chia 64 Shard trong RAM

Volume block chỉ cần quản lý ánh xạ khối đơn giản. Trong khi đó, filesystem phục vụ tập dữ liệu ảnh AI, JSON hay cache CI/CD bị dội liên tục bởi lệnh `stat`, `open` và duyệt thư mục.

Chia nhỏ chỉ mục inode và dentry thành 64 shard lock-free nằm trên RAM, đồng bộ bền vững qua cụm 3-node Raft + NVMe WAL, giúp loại bỏ điểm nghẽn khóa thư mục toàn cục trên đường metadata.

## 3. Raft tuần tự hay ParallelRaft

Raft cổ điển commit log theo thứ tự tuần tự, rất hợp cho Control Plane nhỏ gọn (quản lý ClusterMap/Epoch). Nhưng khi đưa xuống Data Plane có nhiều luồng ghi song song, cơ chế tuần tự sẽ gây nghẽn đầu hàng (head-of-line blocking). ParallelRaft cho phép commit song song các vùng LBA không xung đột ngay trên các worker `io_uring` thread-per-core.

## Tóm tắt so sánh

| Chiều thiết kế | RustStor (Block) | RustStorFS (File / AI) |
| :--- | :--- | :--- |
| Định tuyến dữ liệu | Zero-metadata CRUSH + PG | Zero-PG theo chunk 64 MiB |
| Metadata | Phân tán theo Volume / PG | 64-shard lock-free in-memory MDS |
| Replication | Parallel quorum + 2-phase WAL | ParallelRaft (commit không tuần tự) |
| Giao thức chính | QEMU, NVMe-oF ANA, VDUSE, CSI RWO | Hợp nhất S3 + POSIX (`fuse-uring`), Micro-pNFS, PyO3, CSI RWX |

Các bài tiếp theo sẽ đi sâu vào chi tiết debug `io_uring`, tối ưu đuôi độ trễ RDMA RoCEv2 và kiểm thử split-brain bằng Linux `netns`.
