+++
title = "Đúng 1 năm sau commit đầu tiên: Mang RustStor và RustStorFS lên sân khấu CNCF Ho Chi Minh"
date = 2026-12-13
description = "Ngày 12/12/2025 tôi đẩy commit đầu tiên của RustStor. Tròn đúng 365 ngày sau, ngày 12/12/2026, tôi đứng chia sẻ hành trình RustStor và RustStorFS tại Cloud Native Vietnam Meetup ở TP.HCM."

[taxonomies]
tags = ["rust", "storage", "cncf", "kubernetes", "ruststor", "ruststorfs"]

[extra]
toc = true
social_media_card = "cncf-hcm-meetup-4.jpg"
+++

Hôm qua, ngày 12/12/2026, tôi có buổi chia sẻ Keynote 03 tại **CNCF Cloud Native Ho Chi Minh Meetup #4** (đồng tổ chức cùng **OpenInfra User Group Vietnam** tại LUMI HUB / Cloud Thinker) với chủ đề *"RustStor: Next-Generation High-Performance Storage Architecture"*.

Điều khiến tôi thật sự khựng lại ngay trước giờ lên sân khấu là mốc thời gian. Lúc xem lại lịch sử git đầu tuần, commit đầu tiên của [RustStor](https://ruststor.com) ghi đúng ngày **12/12/2025**. Tròn 365 ngày, không lệch một ngày nào.

Đúng một năm trước ngày hôm qua, toàn bộ dự án của tôi mới chỉ là 60 dòng Rust thử nghiệm `io_uring` đọc file `hello.txt` vào một buffer chưa căn chỉnh và lập tức dính lỗi `EINVAL` khi bật `O_DIRECT`. Mười hai tháng sau, tôi đứng chia sẻ với cộng đồng kỹ sư hệ thống và Cloud Native về Dual-Plane 100GbE RoCEv2, định dạng đĩa thô raw NVMe, sự cố bão bầu chọn OpenRaft, kiểm thử split-brain bằng Linux `netns`, và cả một hệ thống tệp phân tán thứ hai được thiết kế theo hướng gần như ngược lại.

![Chương trình CNCF Cloud Native Ho Chi Minh Meetup #4, Keynote 03: RustStor](cncf-hcm-meetup-4.jpg)

![Tròn 1 năm RustStor: Từ commit đầu tiên 12/12/2025 đến sân khấu CNCF Ho Chi Minh 12/12/2026](one-year-timeline.svg)

## Những điểm chính tôi chia sẻ tại Cloud Native Vietnam

Thay vì làm một bài giới thiệu sản phẩm bóng bẩy, tôi dành toàn bộ 18 slide cho những nút thắt kỹ thuật và các cú va thực tế trong suốt 1 năm qua:

### 1. Phần cứng NVMe Gen5 và 100GbE không hề chậm; phần mềm mới là cổ chai
Ổ PCIe Gen5 NVMe chỉ mất 10-20 micro giây và một chặng 100GbE RoCEv2 tốn dưới 10 micro giây. Vậy mà các hệ thống software-defined storage truyền thống vẫn thường xuyên ăn 100% CPU khi ổ NVMe mới chạy dưới 30% công suất và đuôi độ trễ P99 vọt lên 10-20 mili giây. Phần lớn ngân sách độ trễ biến mất vào context switch của thread pool, tranh chấp lock, khuếch đại ghi từ filesystem + LSM compaction và GC pause.

### 2. Những câu chuyện bug thực tế nhận được nhiều câu hỏi nhất
Những slide kéo được nhiều thảo luận nhất trong phần Q&A và Networking lại không phải là các bảng số liệu đẹp, mà là những lỗi rất "xương":

- **Vì sao nhúng OpenRaft thay vì chạy `etcd` ngoài, và sự cố bão bầu chọn:** Chạy gọn trong một file thực thi Rust giúp bỏ được một cụm Go/bbolt riêng phải bảo trì và defrag. Nhưng thời gian đầu, việc để Prometheus scrape và bộ cân bằng PG chạy chung Tokio runtime với OpenRaft đã làm nghẽn event loop vượt mốc 500ms và gây ra bão bầu chọn (election storm). Tách toàn bộ quản trị và telemetry ra tiến trình MGR nằm ngoài quorum mới dứt điểm được lỗi này.
- **Vì sao bật 100GbE RDMA ban đầu lại làm tốc độ ghi chậm gấp 7 lần QUIC:** Thời gian `wal_flush` xuống NVMe cục bộ chỉ tốn 28 micro giây, nhưng độ trễ ghi 4 KiB `RF=3` vọt lên `1.142 us` P50. Trace từng chặng mới bắt sống một dòng `tokio::time::sleep(100us)` bên trong vòng lặp poll RDMA đụng trúng timer wheel ~1ms của Tokio, làm worker ngủ mất `1.056 us` trên mỗi I/O. Thay nó bằng hàng đợi CQ 3 tầng dùng `ibv_comp_channel` + `AsyncFd` mới kéo độ trễ đọc `Q1T1` về mức `25 us` P50.
- **Vì sao `SIGSTOP` không thay được chia cắt mạng thật:** Unit test hay tạm dừng tiến trình không bao giờ bắt hết lỗi split-brain. Chỉ khi cô lập mạng thật bằng Linux `netns` (20/20 lượt chạy, 0% rò rỉ dữ liệu ghi bẩn), kết hợp Deterministic Simulation Testing và soak test chaos 72 giờ (hơn 2.355 chu kỳ), những lỗi biên cực tinh vi mới chịu lộ mặt.

### 3. Vì sao Block và File/AI cần hai kiến trúc đối lập (`RustStor` vs. `RustStorFS`)
Rất nhiều anh em hỏi tại sao không dựng luôn một lớp POSIX lên trên RustStor. Thực tế, workload block OLTP và workload file/AI kéo thiết kế về hai hướng ngược nhau:

- **[RustStor](https://ruststor.com) (`v1.2.149`):** Tối ưu cho database, OpenStack Cinder, native QEMU/KVM và Kubernetes CSI `RWO`. Định tuyến Zero-Metadata CRUSH/PG, đĩa thô raw NVMe (`RSDISK01`, không ext4/XFS), parallel quorum + two-phase WAL.
- **[RustStorFS](https://ruststorfs.com) (`v1.3.0`):** Tối ưu cho dữ liệu huấn luyện AI/ML, Kubernetes CSI `RWX` và OpenStack Manila. Định tuyến Zero-PG do Master điều phối (cắm thêm ổ NVMe chỉ đón chunk mới, 0% bão rebalance), 64-shard lock-free in-memory MDS cho hàng triệu file nhỏ, ParallelRaft bỏ nghẽn tuần tự của Raft cổ điển, và hợp nhất một namespace duy nhất cho S3, POSIX (`fuse-uring`), Micro-pNFS và PyTorch `PyO3` không cần nhân đôi dữ liệu.

### 4. Minh bạch mô hình Open-Core
Trên sân khấu tôi cũng nói rất thẳng về mô hình phát triển: phần lõi storage engine là thương mại (để đầu tư dài hạn cho NVMe/RDMA/SPDK/DPU và kiểm định bare-metal), còn toàn bộ lớp tích hợp chạm vào hạ tầng của người vận hành (driver OpenStack Cinder và Manila, tích hợp native QEMU/Libvirt, public C-ABI header, FIO async engine, Kubernetes CSI Helm charts và stack Prometheus/Grafana) đều mở mã nguồn (Apache-2.0 / GPL-2.0) để kỹ sư có thể tự audit 100%.

## Ba bài học đọng lại sau 365 ngày

Nếu phải nén cả một năm làm storage vào đúng 3 nguyên tắc ước gì tôi đã dán lên tường từ ngày đầu tiên:

1. **Trace tới từng micro giây trước khi tối ưu.** Cảm tính luôn đánh lừa bạn. Chỉ một dòng `sleep(100us)` vô tình cũng đủ xóa sổ toàn bộ sức mạnh của hạ tầng 100GbE RDMA.
2. **Kiểm thử lỗi thật ở tầng kernel càng sớm càng tốt.** Cô lập mạng `ip netns`, giật `kill -9`, ghi đứt WAL và soak test nhiều ngày luôn tìm ra những lỗi mà unit test đẹp đẽ bỏ sót.
3. **Để workload dẫn dắt kiến trúc.** Cố ép bài toán độ trễ block và bài toán hàng tỷ file nhỏ vào chung một khuôn mẫu chỉ khiến cả hai đều phải đánh đổi.

## Kế hoạch cho năm thứ 2

Đứng trên sân khấu hôm qua mang lại cảm giác khép lại Chương 1 hơn là cán đích. Trước mắt vẫn còn rất nhiều việc phải làm thật kỹ:

- **Ra mắt bản miễn phí cho homelab của RustStor** để anh em kỹ sư có thể tự cài, tự rút cáp mạng và kiểm chứng độ bền dữ liệu trên phần cứng của mình thay vì chỉ xem slide.
- **Chạy lại bộ benchmark đồng nhất trên đúng một build cố định**, công bố rõ tỷ lệ nén dữ liệu và tách riêng node bắn tải ngoài (tiếp thu thẳng những góp ý kỹ thuật rất sắc từ cộng đồng storage quốc tế).
- **Viết tiếp chuỗi bài [Xây dựng Distributed Block Storage bằng Rust từ con số 0](@/blog/building-ruststor-from-scratch/_index.vi.md)** ngay trên blog này, đi chậm từ Phần 5 (QUIC, `rkyv` và parallel replication) cho đến RDMA và kiểm thử split-brain.

Cảm ơn ban tổ chức **CNCF Cloud Native Ho Chi Minh**, **OpenInfra User Group Vietnam**, nhà tài trợ địa điểm **Cloud Thinker** đã tạo sân chơi rất chất lượng, và cảm ơn tất cả anh em đã ở lại trao đổi rất sâu trong phần Q&A và Networking về storage, Kubernetes CSI và OpenStack.

Tài liệu kiến trúc công khai, báo cáo benchmark và các repo tích hợp mã nguồn mở:
- **RustStor:** [ruststor.com](https://ruststor.com) · [github.com/ruststor](https://github.com/ruststor)
- **RustStorFS:** [ruststorfs.com](https://ruststorfs.com) · [github.com/ruststorfs](https://github.com/ruststorfs)
