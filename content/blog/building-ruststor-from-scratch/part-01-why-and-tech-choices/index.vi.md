+++
title = "Phần 1: Vì sao lại làm thêm một Block Storage? Mổ xẻ Ceph, Vitastor, Mayastor và 5 ván cược ngày đầu"
date = 2026-12-10
weight = 1
description = "Tự viết một distributed block storage engine một mình nghe có vẻ liều lĩnh. Đây là nỗi bức xúc phần cứng khiến tôi bắt đầu, bài học từ Ceph, Vitastor, Mayastor, Longhorn, 5 ván cược công nghệ ngày 0 và những cú vỡ trận sau đó."

[taxonomies]
tags = ["rust", "storage", "distributed-systems", "architecture", "ruststor"]

[extra]
toc = true
+++

Tự viết một hệ thống distributed block storage một mình nghe qua có vẻ hơi liều lĩnh. Ceph đã có hơn một thập kỷ chinh chiến production. Vitastor vốn đã rất nhanh. OpenEBS Mayastor cũng đã chạy SPDK bằng Rust.

Vậy mà tháng 12/2025, tôi vẫn mở một thư mục trắng và bắt đầu thiết kế thứ sau này trở thành [RustStor](https://ruststor.com).

Cú hích đến từ một cảnh tượng rất quen với bất kỳ ai từng vận hành cụm thuần NVMe: bạn mua cả dàn máy chủ cắm đầy ổ PCIe Gen5 NVMe có độ trễ vật lý chỉ 10-20 micro giây, nối với nhau bằng mạng 100GbE tốn chưa tới 10 micro giây truyền gói tin. Nhưng khi đặt một lớp software-defined storage truyền thống lên trên và chạy tải database 4 KiB, CPU chạm trần 100% trong khi ổ NVMe còn chưa chạy nổi 30% công suất, còn đuôi độ trễ P99 vọt lên 10-20 mili giây.

Phần cứng hiện đại không hề chậm. Chính lớp phần mềm ngồi phía trên đang nuốt mất 70-90% ngân sách độ trễ.

![Ngân sách độ trễ ghi 4 KiB: Phần cứng vs Phần mềm SDS truyền thống](latency-budget.svg)

Bài mở đầu này **chưa có dòng code nào**. Trước khi gõ một struct hay một syscall đầu tiên, tôi đã dành thời gian mổ xẻ 4 hệ thống lưu trữ có thật, đặt ra 5 ván cược công nghệ rõ ràng, và gạch đầu dòng những thực tế phũ phàng biết chắc mình phải vượt qua.

## 1. Những hệ thống tôi đã mổ xẻ (học gì và cố tình né gì)

Không ai tự nghĩ ra một storage engine từ hư vô. Gần như mọi quyết định trong các bản thiết kế đầu tiên của tôi (`00_system_design_spec` và `02_block_engine_design`) đều bắt nguồn từ việc so sánh 4 dự án lớn:

### Ceph (BlueStore): Chuẩn mực về tính đúng đắn, nhưng quá nặng cho độ trễ thấp
Ceph là thước đo của lưu trữ phân tán mã nguồn mở vì lý do rất rõ ràng. Đọc Ceph giúp tôi giữ lại hai nguyên tắc sống còn:
- **Đường dữ liệu lấy OSD làm trung tâm.** Client tự tính vị trí dữ liệu bằng hàm băm tất định (kiểu CRUSH) thay vì phải đi qua một metadata proxy trung tâm trên mỗi lệnh I/O 4 KiB.
- **Quản lý epoch, peering và miền lỗi cực kỳ chặt chẽ.** Một hệ lưu trữ chạy nhanh nhưng âm thầm trả về dữ liệu cũ sau một lần đứt mạng chớp nhoáng là vô nghĩa.

Nhưng Ceph cũng chỉ thẳng những chỗ độ trễ bị đốt sạch trên cụm thuần NVMe:
- Đẩy request qua nhiều lớp thread pool và hàng đợi ngốn CPU vào context switch và tranh chấp lock.
- Lưu metadata bằng **RocksDB (LSM-tree)** kéo theo bão compaction (write stalls) và cái giá ghi kép (WAL của BlueStore cộng thêm WAL của RocksDB).
- Hàng chục năm di sản C++ cùng bộ Paxos tự viết khiến việc ép đường ghi 4 KiB xuống vài trăm micro giây trở nên vô cùng chật vật.

### Vitastor: Người anh em gần nhất về tư duy
Vitastor chứng minh rằng bạn không cần bộ máy cồng kềnh như Ceph để có block storage phân tán nhanh và bền vững. Tư duy **WAL/journal-first** và bố cục vùng phẳng trên đĩa của Vitastor ảnh hưởng trực tiếp tới bản vẽ đầu tiên của tôi.

Hai chỗ tôi chủ động rẽ sang hướng khác:
- **An toàn bộ nhớ dưới tải đồng thời cao:** Tự viết allocator, hàng đợi lock-free và bộ đọc gói tin nhị phân bằng C/C++ đồng nghĩa với việc luôn phải canh chừng lỗi bộ nhớ âm thầm.
- **Phụ thuộc cụm `etcd` ngoài:** Dựa vào cụm Go/bbolt riêng đồng nghĩa người vận hành phải nuôi thêm một hệ cơ sở dữ liệu phân tán thứ hai với hạn mức dung lượng, defrag và tập lỗi riêng.

### OpenEBS Mayastor (SPDK): Tôn trọng trần hiệu năng, nhưng không muốn biến thành "thiết bị đóng hộp"
Vì Mayastor cũng viết bằng Rust cho NVMe nên tôi đặt lên bàn cân ngay từ tài liệu block engine đầu tiên:
- **Chỗ Mayastor làm cực tốt:** Intel SPDK (driver user-space + polling 100% trên core riêng) chạm sát sàn độ trễ vật lý của phần cứng.
- **Vì sao tôi không đi theo SPDK:** SPDK buộc phải gỡ ổ NVMe khỏi nhân Linux (`vfio-pci`), cấp hugepages riêng và đốt 100% CPU trên các core ghim sẵn ngay cả khi cụm chẳng có lệnh I/O nào. Khi đã gỡ khỏi kernel, mọi công cụ vận hành Linux quen thuộc (`lsblk`, `iostat`, `nvme-cli`) đều không còn thấy ổ. Tôi không muốn làm một "SPDK appliance"; tôi muốn xây một **Linux-native storage engine** tiệm cận tốc độ SPDK nhưng vẫn sống hòa thuận như một dịch vụ Linux chuẩn.

### Longhorn: Một ví dụ ngược rất đáng giá về độ trễ
Longhorn rất dễ cài trong Kubernetes, nhưng với workload database nhạy độ trễ thì có hai giới hạn cứng:
- **Garbage Collector của Go** khiến việc giữ đuôi độ trễ P99 phẳng dưới 1 mili giây ở tải IOPS cao trở nên rất khó.
- **Chuỗi controller-replica theo từng volume bọc qua iSCSI** cộng thêm nhiều chặng trung gian và overhead giao thức so với cụm OSD nói chuyện trực tiếp bằng giao thức nhị phân gọn.

### Bảng đối chiếu từ ghi chép Ngày 0

![Bản đồ thiết kế lưu trữ phân tán: Vận hành Linux-Native vs Đuôi độ trễ](storage-landscape.svg)

| Tiêu chí | Ceph (BlueStore) | Vitastor | Mayastor (SPDK) | Longhorn | Mục tiêu Ngày 0 của tôi |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Ngôn ngữ | C++ | C / C++ | Rust + C (SPDK) | Go | Thuần Rust ở lõi |
| Tầng I/O đĩa | `libaio` / `io_uring` | `io_uring` / AIO | SPDK userspace polling | Go I/O chuẩn | Linux `io_uring` (`O_DIRECT`, `IOPOLL`) |
| Metadata | RocksDB (LSM) | Vùng phẳng / slab | Etcd / tùy biến | K8s / sparse file | WAL-first + `redb` nhúng (B-tree) |
| Control Plane | Paxos tự viết | `etcd` ngoài | `etcd` ngoài | K8s CRD / `etcd` | `OpenRaft` nhúng sẵn |
| Tầng mạng | TCP (Messenger v2) | TCP | NVMe-oF | TCP / iSCSI | QUIC (`quinn`) + `rkyv` (sau thêm RDMA) |

## 2. Năm ván cược công nghệ Ngày 0 (và sự thật phũ phàng sau 1 năm)

Sơ đồ kiến trúc nào trên giấy cũng đẹp cho đến khi cắm vào ổ đĩa và switch thật. Nhìn lại sau 1 năm, đây là 5 ván cược ngày đầu của tôi, lý do chọn chúng, và kết cục thực tế khi chạy trên máy chủ vật lý:

![Tổng kết 5 ván cược công nghệ Ngày 0 sau 1 năm chạy trên máy chủ vật lý](five-bets-scorecard.svg)

1. **Ván cược 1: Dùng Rust cho toàn bộ phần lõi.**
   - *Lý do:* Không có GC pause như Go, lại có kiểm tra quyền sở hữu bộ nhớ lúc biên dịch cho cache, worker async và buffer I/O.
   - *Thực tế:* Rất đáng tiền về tổng thể, nhưng Rust lập tức "buông tay" ngay khi bạn đưa con trỏ thô sang DMA của Linux (`io_uring`, NVMe `ioctl`, RDMA `ibverbs`). `unsafe`, căn chỉnh bộ nhớ 4 KiB và struct phần cứng `#[repr(packed)]` đập vào mặt ngay từ tuần đầu tiên.

2. **Ván cược 2: Chọn Linux `io_uring` thay vì `libaio` hay SPDK.**
   - *Lý do:* Đặt cược rằng gom lô SQ/CQ, `O_DIRECT`, `IOPOLL` và fixed buffers có thể đạt 90-98% tốc độ SPDK mà vẫn giữ được driver kernel chuẩn và trả CPU khi rảnh.
   - *Thực tế:* Thắng lớn. Giữ ổ đĩa hiển thị trong các công cụ Linux chuẩn giúp việc debug và vận hành máy vật lý nhàn hơn rất nhiều.

3. **Ván cược 3: Nhúng `OpenRaft` + `redb` thay vì chạy `etcd` ngoài.**
   - *Lý do:* Chỉ triển khai 1 file thực thi Rust, không phải trông nom thêm cụm Go/bbolt bên ngoài, ClusterMap là struct Rust rõ kiểu.
   - *Thực tế:* Vận hành rất gọn, **cho đến khi nó cắn ngược tôi một cú đau điếng**. Thời gian đầu, tôi để Prometheus scrape và bộ cân bằng PG chạy chung Tokio runtime với OpenRaft; mỗi lần quét cụm làm nghẽn event loop quá 500ms là kéo theo bão bầu chọn Raft (buộc tôi phải tách riêng MON và MGR ở Phần 6).

4. **Ván cược 4: Chọn `redb` (B-tree thuần Rust) thay vì RocksDB.**
   - *Lý do:* Biên dịch thuần Rust không cần C++ FFI nặng nề, tránh được bão compaction làm giật độ trễ đọc.
   - *Thực tế:* Đọc rất mượt và giúp chạy nhanh ở giai đoạn đầu, nhưng khi áp lực ghi ngẫu nhiên lên metadata tăng cao, tôi vẫn phải kéo metadata nóng lên RAM và thiết kế log metadata chạy thẳng trên raw NVMe cho thế hệ tiếp theo.

5. **Ván cược 5: Chọn QUIC (`quinn`) + serialization lai `bincode` / `rkyv`.**
   - *Lý do:* Có sẵn TLS 1.3, đa luồng không bị head-of-line blocking như TCP, `bincode` cho gói điều khiển và `rkyv` zero-copy cho gói dữ liệu.
   - *Thực tế:* Rất tốt cho mạng phổ thông và làm phương án dự phòng mTLS, **nhưng sớm đụng trần độ trễ**. Chi phí mã hóa user-space và UDP của QUIC không phá nổi mốc ~100-150 us trên mạng 100GbE, cuối cùng đẩy tôi phải làm thêm tầng Dual-Plane RDMA RoCEv2 (`ibverbs`) (nơi chỉ một dòng `sleep(100us)` vô tình đã đẩy độ trễ ghi vọt lên `1,056 us`, sẽ kể chi tiết ở Phần 9).

## 3. Ba sự thật khó nuốt khi tự xây Storage một mình

Ngoài chuyện chọn crate hay giao thức, có 3 thực tế chi phối toàn bộ hành trình phía sau:

- **Bỏ lớp trừu tượng nào là bạn tự ôm toàn bộ lỗi của lớp đó.** Bỏ `etcd` nghĩa là tự gánh log compaction và chống split-brain cho Raft. Bỏ ext4/XFS nghĩa là tự viết superblock, bitmap cấp phát vùng trống và khôi phục ghi dở.
- **Làm cho nhanh chỉ là 20% dễ thở; chứng minh nó an toàn mới là 80% khắc nghiệt.** Ép lệnh ghi 4 KiB xuống 150 micro giây rất hứng thú. Nhưng chứng minh không mất một byte nào đã ACK khi bị `kill -9`, khi ghi đứt giữa chừng một frame WAL hay khi chia cắt mạng thật bằng Linux `netns` mới ngốn hàng tháng trời debug.
- **Trong ngành storage, không ai tin sơ đồ đẹp (nhất là khi chỉ có 1 người làm).** Rủi ro bus factor và việc chưa có nhiều năm chạy production là lý do hoàn toàn chính đáng để dân vận hành hoài nghi. Câu trả lời trung thực duy nhất là kiểm thử lỗi thật khắc nghiệt, minh bạch giới hạn và công khai cấu hình đo để ai cũng kiểm chứng được.

## Tiếp theo ở Phần 2

Khi bức tranh đối thủ và 5 ván cược đã đặt lên bàn, **Phần 2** sẽ bắt tay vào làm thật: bản vẽ kiến trúc Ngày 0 (`00_system_design_spec`), bài thử `io_uring` 60 dòng đầu tiên bằng Rust, và bức tường đầu tiên tôi húc phải (`EINVAL` khi bật `O_DIRECT`, `AlignedBuffer` và câu chuyện `Bytes`/`BytesMut`).
