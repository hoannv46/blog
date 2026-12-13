+++
title = "Phần 4: Metadata cục bộ, Chunked Bitmap Allocator và LocalObjectStore hoàn chỉnh đầu tiên"
date = 2026-12-13
weight = 4
description = "Lý do chọn redb thay vì RocksDB và Sled, tránh vết xe đổ OOM của extent allocator bằng chunked bitmap 32 MB/TB, ghép LocalObjectStore và đối mặt cái giá double-write 50% băng thông."

[taxonomies]
tags = ["rust", "storage", "redb", "allocator", "ruststor"]

[extra]
toc = true
+++

Kết thúc [Phần 3](@/blog/building-ruststor-from-scratch/part-03-wal-and-raw-ring-buffer/index.vi.md), tôi đã có một raw-device Write-Ahead Log chạy trực tiếp trên `BlockDevice` với ring buffer quấn vòng và cặp superblock dự phòng primary/backup.

Nhưng bản thân WAL mới chỉ là nhật ký chống mất dữ liệu. Tới ngày 15-16/12/2025, tôi vẫn chưa trả lời được hai câu hỏi cơ bản nhất của một node lưu trữ thật:

1. Cho một `object_id`, **dữ liệu của nó đang nằm ở những địa chỉ LBA vật lý nào trên ổ NVMe?**
2. Khi có lệnh ghi mới, **những block 4 KiB nào trong Data Region đang trống**, và làm sao thu hồi lại chúng mà không khiến RAM phình to khi đĩa phân mảnh?

Đó chính là Tầng III: xây dựng **Metadata Store**, **Space Allocator**, và ghép cả 4 thành phần đơn node thành `LocalObjectStore`.

## 1. Chọn Metadata Store cục bộ

Tôi đặt 4 phương án lên bàn cân để lưu ánh xạ `object_id (u64) -> ObjectMetadata` (extents, kích thước, timestamp, checksum):

![So sánh 4 phương án Metadata Store: RocksDB, Sled, redb và Custom In-Memory WAL](metadata-tradeoffs.svg)

- **RocksDB (Loại):** Tốc độ ghi ngẫu nhiên rất mạnh và đã được kiểm chứng trong Ceph BlueStore. Tôi loại vì hai lý do: các đợt compaction của LSM-tree phá nát độ ổn định P99, và kéo cả chuỗi build C++ FFI khổng lồ vào lõi thuần Rust làm nặng toàn bộ quy trình phát triển.
- **Sled (Loại):** API thuần Rust gọn đẹp, nhưng tiến độ phát triển bị chững lại cùng rủi ro ổn định là điều không thể đánh cược cho tầng metadata.
- **Custom In-Memory + WAL (Hoãn sang giai đoạn sau):** Kiến trúc lý tưởng kiểu Vitastor: tra cứu metadata hoàn toàn trên RAM và không gây write amplification (chỉ ghi nối WAL tuần tự). Điểm trừ duy nhất là thời gian: tự viết snapshot, checkpoint và cơ chế khôi phục an toàn sẽ làm trễ dự án hàng tháng trời.
- **`redb` (Chọn cho Giai đoạn 3):** Thuần Rust, Copy-on-Write (CoW) B-Tree, giao dịch ACID chặt chẽ và hoàn toàn không có bão compaction. Nó mang lại **80% lợi ích của một metadata store tự viết chỉ với 1% lượng code**, đồng thời vẫn mở đường cho việc giữ metadata nóng trên RAM về sau (và hướng tới ghi nguyên tử phần cứng NVMe qua `AWUPF` / `RWF_ATOMIC`).

Cái giá của `redb` đã rõ ngay từ ngày đầu: chỉ có 1 writer đồng thời và khuếch đại ghi ngẫu nhiên cao hơn LSM-tree. Để giảm tải, tôi gom các cập nhật liên quan (Object Metadata + các chunk Bitmap của Allocator) vào chung một `WriteTransaction` ACID của `redb`.

## 2. Cấp phát không gian đĩa: Vì sao Chunked Bitmap thắng Free List

Bỏ ext4/XFS nghĩa là phải tự quản lý vùng trống cho hàng TB các block 4 KiB. Cách làm sách giáo khoa đầu tiên ai cũng nghĩ tới là **Extent Free List** (danh sách liên kết hoặc cây B-Tree lưu các cặp `(start, length)`). Trên đĩa trống nhìn nó siêu gọn: chỉ đúng 1 phần tử đại diện cho cả ổ.

Nhưng lịch sử của Ceph BlueStore cho một bài học nhớ đời. Ban đầu Ceph dùng allocator dạng extent ("Stupid Allocator") khiến dung lượng RAM tăng tuyến tính theo mức độ phân mảnh. Khi cụm chạy lâu ngày và ổ đĩa bị xé thành hàng triệu mảnh nhỏ, **RAM của OSD phình to dẫn đến OOM**, buộc Ceph phải chuyển sang **Bitmap Allocator**.

Bài học đó giúp tôi chốt quyết định ngay lập tức:

![Chunked Bitmap Allocator: Tốn cố định 32 MB RAM cho mỗi 1 TB NVMe và tự gộp vùng trống](bitmap-allocator-math.svg)

Với Bitmap (`0` = trống, `1` = đã dùng, 1 bit cho mỗi block 4 KiB):

- **Dung lượng RAM cố định vĩnh viễn:** Một ổ NVMe 1 TB có `268.435.456` block 4 KiB. Với 1 bit mỗi block, toàn bộ bản đồ cấp phát chỉ tốn đúng **32 MB RAM**, dù ổ mới tinh hay đã phân mảnh 99%.
- **Tự động gộp vùng trống (implicit coalescing):** Giải phóng một block chỉ là đổi bit về `0`. Các bit `0` nằm cạnh nhau tự nhiên ghép thành vùng trống lớn mà không cần logic gộp cây phức tạp.
- **Quét First-Fit siêu nhanh:** CPU 64-bit quét được 64 bit (256 KiB dung lượng đĩa) chỉ trong một lệnh máy (`trailing_zeros` / `tzcnt`). Tôi chọn **First-Fit** thay vì Best-Fit vì block storage chủ yếu cấp phát các khối đều nhau 4 KiB / 64 KiB chứ không phải kích thước heap ngẫu nhiên, nên dừng ngay ở khoảng trống đầu tiên vừa nhanh hơn vừa đỡ quét cả ổ.
- **Lưu bền vững theo từng chunk trong `redb`:** Thay vì ghi cả cục 32 MB mỗi lần thay đổi, bitmap toàn cục được cắt thành các chunk cố định (`ChunkID: u32 -> BitmapBlob`), cache các chunk nóng trên RAM và flush nguyên tử trong `redb`.
- **Khóa cứng biên vùng dữ liệu:** Allocator bị giới hạn chặt trong khoảng `[DATA_REGION_START .. BACKUP_SUPERBLOCK_OFFSET]` để lỗi cấp phát không bao giờ được phép ghi đè lên LBA 0, vùng WAL hay Backup Superblock ở cuối ổ.

## 3. Ghép tất cả thành `LocalObjectStore`

Ngày 16/12, cả 4 viên gạch đơn node lần đầu tiên đứng chung trong một struct:

```rust
pub struct ObjectMetadata {
    pub object_id: u64,
    pub size: u64,
    pub extents: Vec<Extent>,
    pub checksum: u32,
}

pub struct LocalObjectStore {
    device: Arc<dyn BlockDevice>,
    wal: Arc<Wal>,
    metadata: Arc<MetadataStore>,
    allocator: Arc<BitmapAllocator>,
}
```

Đây là cột mốc thực sự: DataNode thoát khỏi giai đoạn mô phỏng trên RAM để trở thành một storage engine lưu trữ bền vững trên đĩa với đầy đủ 3 luồng `put`, `get`, `delete`:

- **`put(object_id, payload)`:** Ghi nối `WriteOp` vào WAL và `sync()` (điểm đảm bảo bền vững) -> xin cấp phát extent từ `BitmapAllocator` -> ghi payload xuống `BlockDevice` -> commit nguyên tử `ObjectMetadata` + các chunk bitmap thay đổi vào `redb`.
- **`get(object_id)`:** Tra cứu `ObjectMetadata` trong `redb` -> đọc các extent từ `BlockDevice` -> kiểm tra checksum.
- **`delete(object_id)`:** Ghi `DeleteOp` vào WAL và `sync()` -> tra cứu các extent -> trả bit về `0` trong `BitmapAllocator` -> xóa khóa khỏi `redb`.

## 4. Tự kiểm điểm thẳng thắn ngay sau bản MVP

Ngay khi bộ test CRUD đầu tiên chạy xanh vào ngày 16/12, tôi viết một bản tự đánh giá khá gắt. Ghép được mọi thứ chạy chung là một chuyện, nhưng **4 lỗ hổng lộ rõ ngay lập tức**:

![Đường ghi LocalObjectStore: Cái giá Double-Write ở bản MVP và hướng tối ưu Big-Redirect](double-write-vs-big-redirect.svg)

1. **Cái giá Double-Write ăn mất 50% băng thông (vấn đề hiệu năng lớn nhất):**
   Ghi toàn bộ payload vào WAL rồi lại ghi lần nữa xuống Data Region giúp logic khôi phục cực kỳ đơn giản, **nhưng cắt đôi băng thông ghi thực tế**. Bản tự đánh giá đó lập tức phác ra cơ chế **Small-Journal / Big-Redirect** được tôi xây ở giai đoạn sau: các lệnh ghi nhỏ (`< 64 KiB`) đi tuần tự qua WAL, còn dữ liệu lớn ghi thẳng 1 lần xuống Data Extents (`fsync`), sau đó chỉ ghi một bản ghi `ObjectID -> Extents` siêu nhỏ vào WAL.
2. **`LocalObjectStore::recover()` lúc vừa ghép xong vẫn là một hàm `TODO` trống:**
   Bản thân WAL đã replay được từng bản ghi, nhưng lớp keo nối để roll-forward các lệnh `WriteOp`/`DeleteOp` dở dang vào lại `BitmapAllocator` và `redb` một cách idempotent vẫn phải hoàn thiện và hành hạ bằng test `kill -9`.
3. **Chưa có khóa đồng thời theo từng `object_id`:**
   Hai luồng ghi song song vào cùng một `object_id` có thể đan xen nhau (`Alloc A -> Alloc B -> Write A -> Write B -> Meta B -> Meta A`), làm rò rỉ extent hoặc sai lệch thứ tự ghi cuối. Điều này buộc tôi bổ sung khóa theo `object_id` (`DashMap` / lock striping).
4. **Trường `checksum` trong bản MVP ban đầu đang gán cứng bằng `0`:**
   Có trường `checksum` trong `ObjectMetadata` chẳng có ý nghĩa gì nếu không tính thật CRC32C lúc ghi và kiểm chứng chống bit-rot lúc đọc.

## Khép lại Chặng 1, bước sang phân tán hóa (Phần 5)

Khi `LocalObjectStore` chạy ổn định, các lỗ hổng recovery đã được chỉ mặt đặt tên và bộ test chạy trơn tru trên cả `MockDevice` lẫn `NvmeDevice`, **Chặng 1 (Lõi NVMe đơn node)** chính thức khép lại.

Ở **Phần 5**, tôi rời khỏi vùng an toàn của một máy đơn để bước vào **Chặng 2 (Phân tán hóa)**: chọn tầng mạng QUIC (`quinn`) và `rkyv` zero-copy, dựng đường ống WAL-first parallel replication giữa các OSD, và đối mặt với những lỗi deadlock phân tán đầu tiên.
