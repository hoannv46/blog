+++
title = "Phần 3: Tự viết Write-Ahead Log từ đầu, rồi bỏ file phân đoạn để lên Raw Ring Buffer"
date = 2026-12-12
weight = 3
description = "Quá trình tự viết WAL phân đoạn đầu tiên bằng Rust, phát hiện lỗ hổng test crash recovery, đập bỏ file WAL sau 3 ngày để chuyển sang ring buffer trên raw block device kèm cặp superblock dự phòng."

[taxonomies]
tags = ["rust", "storage", "wal", "nvme", "ruststor"]

[extra]
toc = true
+++

Kết thúc [Phần 2](@/blog/building-ruststor-from-scratch/part-02-day0-blueprint-and-iouring/index.vi.md), tôi đã có lớp trừu tượng `BlockDevice` (`MockDevice` và `NvmeDevice`) đẩy được các buffer 4 KiB căn chỉnh xuống đĩa qua `O_DIRECT` và `io_uring`.

Nhưng còn một lỗ hổng chí mạng: hệ thống hoàn toàn chưa chịu được crash. Chỉ cần tắt ngang tiến trình lúc đang ghi dở dữ liệu và metadata, khi bật lại bạn sẽ nhận về một đống rác ghi nửa vời.

Đó là lúc tôi bước sang Tầng II trong danh sách Ngày 0: **Write-Ahead Log (WAL)**. Điều khiến tôi bất ngờ là tốc độ sụp đổ của thiết kế "hợp lý" đầu tiên, và khối lượng đập đi làm lại diễn ra chỉ trong 3 ngày từ 12/12 đến 15/12/2025.

## 1. Thử nghiệm đầu tiên: Định dạng nhị phân và file WAL phân đoạn

Phản xạ đầu tiên của tôi là làm giống các database quen thuộc (PostgreSQL, RocksDB): tạo một thư mục chứa các file log ghi nối (`wal_000.log`, `wal_001.log`, ...) có xoay vòng file (rotation) và một chỉ mục trên RAM ánh xạ `EntryID -> Offset`.

Mỗi bản ghi dùng một header nhị phân cố định 20 byte đi kèm payload:

- **Magic (`4 byte`):** `0x57414C4C` (`"WALL"`) để phân biệt bản ghi thật với vùng đĩa trắng hoặc dữ liệu rác chưa khởi tạo.
- **Entry ID (`8 byte`):** Số thứ tự `u64` tăng dần đơn điệu.
- **Length (`4 byte`):** Độ dài payload (`u32`).
- **Checksum (`4 byte`):** Mã `CRC32` tính trên phần payload.
- **Payload (`N byte`):** Dữ liệu ghi thực tế.

![Định dạng nhị phân bản ghi WAL và cơ chế cắt bỏ bản ghi lỗi khi khôi phục crash](wal-record-format.svg)

Viết xong phần ghi/đọc cho luồng bình thường chỉ mất vài tiếng. Nhưng khi tôi dừng lại đối chiếu với các kịch bản sập nguồn thật (`06_wal_gap_analysis.md`), tôi lập tức phát hiện hai điểm mù trong chính bộ test của mình:

1. **Chưa hề test ghi dở (torn / partial write).** Khi mất điện hoặc dính `kill -9`, file hiếm khi hỏng đẹp đẽ trọn vẹn 1 bản ghi. Thực tế file thường bị cắt ngang ngay sau 20 byte header hoặc giữa chừng payload. Logic khôi phục bắt buộc phải nhận diện lỗi đọc thiếu (unexpected EOF) là bản ghi chưa kịp `sync()`, bỏ qua nó và trả về nguyên vẹn tất cả các bản ghi hợp lệ đứng trước.
2. **Test hỏng dữ liệu giữa log còn quá sơ sài.** Test đầu tiên của tôi chỉ ghi đúng 1 bản ghi rồi lật 1 bit. Trong thực tế, nếu Entry 1 hợp lệ, Entry 2 sai CRC32 và phía sau còn Entry 3, bộ khôi phục phải dừng sạch ở Entry 1 chứ không được panic hay âm thầm nhảy cóc sang Entry 3.

Bổ sung ngay hai bài test `test_wal_partial_write` và `test_wal_mid_corruption` giúp tôi bắt gọn các lỗi biên giữa `read_exact` và đọc thiếu buffer.

## 2. Vì sao tôi đập bỏ file WAL phân đoạn chỉ sau 3 ngày

Ngày 15/12, ngay sau khi làm xong rotation cho các file WAL, tôi ngồi so sánh thẳng **Filesystem + `O_DIRECT`** với **Raw Block Device** (`/dev/nvme0n1`) (`09_fs_vs_raw_comparison.md` và `10_raw_device_architecture.md`).

Có một thực tế khá bất ngờ khi xem các benchmark Linux 5.x/6.x: thông lượng thuần của XFS bật `O_DIRECT` chỉ chậm hơn raw device khoảng **3-5%**. Tức là tốc độ tuần tự thuần túy **không phải** lý do tôi bỏ filesystem.

Ba lý do thực tế hơn nhiều đã buộc tôi phải refactor ngay lập tức:

![So sánh WAL phân đoạn trên Filesystem và Raw Device Ring Buffer](fs-vs-raw-wal.svg)

1. **Độ ổn định của đuôi độ trễ (P99/P99.9).** Dù đã bật `O_DIRECT`, ext4/XFS vẫn chạy journal JBD2, cập nhật cây extent và khóa inode mỗi khi tạo hay xoay vòng file. Những cú khựng ngầm này bắn thẳng vào đuôi P99.
2. **Không thể tạo file `wal_001.log` bên trong `/dev/nvme0n1`.** Lớp `WalManager` ban đầu bám chặt vào `std::fs::read_dir`, `File::create` và `PathBuf`. Trong mắt nhân Linux, một ổ NVMe thô chỉ là một mảng tuyến tính khổng lồ các địa chỉ khối (LBA), không có khái niệm thư mục hay xoay file.
3. **Ép bản thân giải bài toán lõi từ sớm.** Dựa vào `mkdir` và `touch` chỉ giúp trì hoãn phần khó nhất của một hệ thống SDS thực thụ (như Ceph BlueStore hay Vitastor): tự làm chủ toàn bộ bố cục vật lý của đĩa.

Vì vậy ngày 15/12, tôi xóa sạch toàn bộ phụ thuộc `std::fs` và `PathBuf` khỏi WAL, viết lại hoàn toàn trên `trait BlockDevice` theo mô hình **Raw Device Circular Ring Buffer**.

## 3. Bố cục đĩa thô: Ring Buffer và cặp Superblock Primary / Backup

Khi bỏ filesystem, OSD cần một mỏ neo cố định trên đĩa để biết vùng WAL bắt đầu ở đâu, dung lượng bao nhiêu, và con trỏ đọc/ghi (`ring_tail`, `ring_head`) đang đứng tại vị trí nào trước khi sập nguồn.

Học theo cách nhân bản label của Ceph BlueStore và phân vùng cố định của Vitastor (`12_industry_comparison_raw_device.md`), tôi chia bố cục đĩa thô như sau:

![Bố cục vật lý trên ổ NVMe thô: Primary Superblock, WAL Ring Buffer, Data Region và Backup Superblock](raw-disk-layout.svg)

Bốn chi tiết thiết kế cực kỳ quan trọng ở giai đoạn này:

1. **Primary Superblock tại LBA 0 (Offset `0 .. 4 KiB`):** Lưu chuỗi magic, phiên bản định dạng, `wal_capacity`, `ring_head`, `ring_tail` kèm checksum CRC riêng.
2. **Backup Superblock ở cuối ổ (`device_size - 4 KiB`):** Ở bản nháp raw WAL đầu tiên, superblock chỉ nằm duy nhất ở LBA 0. Chỉ cần một bad sector rơi đúng LBA 0 là mất trắng cả ổ. Nhân bản thêm một bản dự phòng ở 4 KiB cuối cùng giúp quá trình khởi động phát hiện LBA 0 hỏng, khôi phục từ bản backup và tự động **tự sửa (self-heal) lại LBA 0**.
3. **Ghi vòng qua ranh giới (wrap-around) và đệm trang 4 KiB cho `O_DIRECT`:** Khi một bản ghi vượt quá cuối vùng ring, bộ ghi tự tách làm hai đoạn và quấn phần dư về lại offset `4 KiB`. Bên trong WAL giữ sẵn một trang `AlignedBuffer` 4 KiB; mỗi khi gọi `sync()`, phần chưa đầy trang sẽ được đệm byte 0 (zero-pad) trước khi flush để `NvmeDevice` luôn nhận đúng bội số 4 KiB.
4. **Cái giá khi rời bỏ ext4/XFS:** Ngay lập tức tôi mất sạch `ls`, `cat`, `df`. Commit kế tiếp buộc tôi phải viết thêm một công cụ CLI nhỏ (`sds-admin`, sau này là `rsadmin`) chỉ để format đĩa thô và đọc thông số superblock phục vụ debug.

Rút gọn bằng Rust, lõi định dạng của WAL giờ gọn sạch và không còn bóng dáng `std::fs`:

```rust
pub const WAL_MAGIC: u32 = 0x5741_4C4C; // "WALL"

#[repr(C)]
pub struct WalHeader {
    pub magic: u32,
    pub entry_id: u64,
    pub payload_len: u32,
    pub crc32: u32,
}

#[repr(C)]
pub struct Superblock {
    pub magic: u64,
    pub wal_capacity: u64,
    pub ring_head: u64, // vị trí ghi tiếp theo trong vòng
    pub ring_tail: u64, // vị trí cũ nhất chưa được dọn trong vòng
    pub checksum: u32,
}
```

Nhờ `Wal` chỉ làm việc qua `Arc<dyn BlockDevice>`, toàn bộ bài test ghi vòng wrap-around, ghi đứt nửa chừng và phá hỏng LBA 0 để kiểm tra tự sửa từ Backup Superblock đều chạy trong vài mili giây trên `MockDevice` và chạy y nguyên trên ổ NVMe thật.

## 4. Ba giới hạn thẳng thắn khi kết thúc Giai đoạn 2

Đọc lại bản tự đánh giá kiến trúc Giai đoạn 2 (`13_phase_2_architecture_review.md`), raw WAL này đủ vững để làm nền xây Object Store, **nhưng vẫn còn rất xa bản hoàn thiện**. Ba điểm nghẽn lộ rõ ngay lúc đó:

1. **Một khóa `tokio::sync::Mutex` bọc toàn bộ WAL:** Giữ async lock qua cả `Superblock + PageBuffer + Index` trong lúc đợi ghi đĩa giúp thứ tự luôn an toàn và dễ hiểu, nhưng tuần tự hóa toàn bộ luồng ghi vào một ổ NVMe. (Các đợt tối ưu sau này đã thay bằng WAL chia shard thread-per-core và `SyncCoalescer`.)
2. **Khuếch đại ghi ở trang đuôi khi `sync()` dày đặc:** Đệm 0 và ghi đè lại đúng trang 4 KiB cuối mỗi lần gọi `sync()` giúp thỏa mãn `O_DIRECT`, nhưng tốn thêm chu kỳ ghi NAND nếu chưa gộp nhóm commit (group commit).
3. **Thời gian quét khôi phục tăng tuyến tính:** `Wal::recover()` quét toàn bộ từ `ring_tail` tới `ring_head` và băm lại CRC để dựng lại chỉ mục trên RAM. Với WAL thử nghiệm 64-512 MiB thì ổn, nhưng sẽ quá chậm với log nhiều GB nếu chưa có cơ chế checkpoint định kỳ.

## Tiếp theo ở Phần 4

Đến ngày 15/12, tôi đã có một raw-device WAL chịu được `kill -9`, chịu được ghi dở và tự hồi sinh được cả khi LBA 0 bị hỏng. Tuy nhiên WAL mới chỉ là nhật ký ghi nối: nó chưa biết ánh xạ object ID ra offset nào trên đĩa và cũng chưa quản lý vùng trống cho hàng TB dữ liệu.

Ở **Phần 4**, tôi bắt đầu dựng Tầng III: chọn `redb` + `rkyv` cho metadata cục bộ, tự viết `BitmapAllocator` cho Data Region (kèm kỷ luật không bao giờ cấp phát đè vào Backup Superblock ở cuối ổ), và ghép tất cả lại thành `LocalObjectStore` hoàn chỉnh đầu tiên trên một node.
