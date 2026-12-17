+++
title = "Xây dựng Distributed Block Storage bằng Rust từ con số 0"
description = "Series 12 phần ghi lại hành trình tự xây dựng RustStor: từ bài toán chọn công nghệ, mổ xẻ Ceph/Vitastor/Mayastor đến io_uring, raw NVMe, OpenRaft, 100GbE RoCEv2 và kiểm thử split-brain."
template = "series.html"
transparent = true
sort_by = "weight"
insert_anchor_links = "left"

[extra]
series = true
toc = false
tags = ["rust", "storage", "distributed-systems", "ruststor"]
+++

Series 12 phần này ghi lại hành trình kỹ thuật thực tế khi tôi tự xây dựng [RustStor](https://ruststor.com) từ tháng 12/2025: những hệ thống lưu trữ tôi đã mổ xẻ, những ván cược công nghệ thành công lẫn những quyết định vỡ trận trên máy chủ vật lý, và các sự cố thực tế đã định hình nên kiến trúc `v1.2.x` hiện nay.

Minh bạch ngay từ đầu: lõi storage engine của RustStor là mã nguồn thương mại, còn toàn bộ lớp tích hợp hạ tầng (OpenStack Cinder, native QEMU/KVM, FIO engine và stack observability) là mã nguồn mở (Apache-2.0/GPL-2.0). Series tập trung hoàn toàn vào các đánh đổi kiến trúc, nền tảng Linux/Rust và kinh nghiệm xử lý lỗi thực chiến.

### Lộ trình 12 phần

#### Chặng 1: Nền tảng & Lõi NVMe đơn node
1. **[Phần 1: Vì sao lại làm thêm một block storage? Mổ xẻ Ceph, Vitastor, Mayastor, Longhorn, 5 ván cược ngày đầu và những thứ sau này vỡ trận.](@/blog/building-ruststor-from-scratch/part-01-why-and-tech-choices/index.vi.md)**
2. **[Phần 2: Bản vẽ Ngày 0, bài thử `io_uring` 60 dòng, cú va `EINVAL` với `O_DIRECT`, `AlignedBuffer` và `Bytes`/`BytesMut`.](@/blog/building-ruststor-from-scratch/part-02-day0-blueprint-and-iouring/index.vi.md)**
3. **[Phần 3: Tự viết WAL từ đầu: từ file phân đoạn sang Raw Device Ring Buffer, cặp Superblock Primary/Backup và khôi phục sau `kill -9`.](@/blog/building-ruststor-from-scratch/part-03-wal-and-raw-ring-buffer/index.vi.md)**
4. **[Phần 4: Metadata cục bộ và cấp phát đĩa: chọn `redb` + `rkyv`, thiết kế `BitmapAllocator` và ghép thành `LocalObjectStore`.](@/blog/building-ruststor-from-scratch/part-04-metadata-allocator-local-store/index.vi.md)**

#### Chặng 2: Phân tán hóa
5. **[Phần 5: Mạng QUIC (`quinn`), cú quay xe sang `rkyv` zero-copy, đường ống WAL-first và những lỗi deadlock đầu tiên.](@/blog/building-ruststor-from-scratch/part-05-quic-rkyv-replication-deadlocks/index.vi.md)**
6. **[Phần 6: Control Plane với OpenRaft nhúng + `redb`, điểm mù failure detector và sự cố bão bầu chọn buộc tách MON khỏi MGR.](@/blog/building-ruststor-from-scratch/part-06-openraft-control-plane-mon-mgr-split/index.vi.md)**
7. **Phần 7** *(sắp ra mắt)*: Smart Client, định tuyến CRUSH/HRW, Pools, `rsadmin` và observability bước đầu.

#### Chặng 3: Săn từng micro giây trên máy chủ vật lý
8. **Phần 8** *(sắp ra mắt)*: Bỏ hẳn ext4/XFS: định dạng raw NVMe đơn đĩa (`RSDISK01`) và `io_uring` thread-per-core.
9. **Phần 9** *(sắp ra mắt)*: Lên 100GbE Dual-Plane RDMA RoCEv2 (`ibverbs`): bẫy timer wheel 1ms của Tokio (`sleep(100us)` thành `1,056us`) và CQ 3 tầng với `AsyncFd`.
10. **Phần 10** *(sắp ra mắt)*: Giải phẫu đường ghi: gỡ bẫy park/unpark kép của Tokio `Notify`, ghim core theo NUMA và lỗi race Dekker `SeqCst`.

#### Chặng 4: Tính năng Enterprise, Cloud & Chứng minh độ bền
11. **Phần 11** *(sắp ra mắt)*: Snapshot `O(1)`, nén `RS64`, SIMD Reed-Solomon EC (`4+2`) và tích hợp QEMU/OpenStack Cinder/Kubernetes CSI.
12. **Phần 12** *(sắp ra mắt)*: Chứng minh độ bền: cô lập mạng split-brain bằng Linux `netns`, Deterministic Simulation Testing (DST) và soak test 72 giờ.
