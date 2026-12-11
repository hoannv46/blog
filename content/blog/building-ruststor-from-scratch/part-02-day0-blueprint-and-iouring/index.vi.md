+++
title = "Phần 2: Bản vẽ Ngày 0, 60 dòng io_uring và bức tường đầu tiên với O_DIRECT"
date = 2026-12-11
weight = 2
description = "Biến các ván cược công nghệ Ngày 0 thành bản vẽ đi từ dưới lên, chạy bài thử Linux io_uring 60 dòng bằng Rust và 4 bức tường thực tế va phải trong 4 tiếng đầu tiên (EINVAL, EBADF, packed struct)."

[taxonomies]
tags = ["rust", "storage", "io_uring", "linux", "ruststor"]

[extra]
toc = true
+++

Ở [Phần 1](@/blog/building-ruststor-from-scratch/part-01-why-and-tech-choices/index.vi.md), tôi đã kể lại các hệ thống mình nghiên cứu và 5 ván cược công nghệ đằng sau [RustStor](https://ruststor.com). Đến ngày 12/12/2025, đã đến lúc dừng vẽ bảng so sánh và bắt đầu gõ những dòng code đầu tiên.

Quyết định kỹ thuật quan trọng nhất trong ngày đầu tiên không phải là chọn crate nào, mà là quyết định **nên xây cái gì trước** và cố tình bỏ qua cái gì.

## 1. Bản vẽ Ngày 0 (`00_system_design_spec`) và kỷ luật xây từ dưới lên

Một cách rất nhanh để các dự án distributed storage chết yểu là đi từ trên xuống: mất cả tháng dựng gRPC API, bầu chọn Raft và bộ CLI hoành tráng trong khi tầng lưu trữ bên dưới vẫn chỉ là một `HashMap` giả trên RAM. Mọi thứ trông chạy mượt khi demo, cho tới ngày cắm ổ NVMe thật vào thì lỗi căn chỉnh `O_DIRECT`, độ trễ `fdatasync` và khôi phục sau crash ép bạn đập lại nửa codebase.

Vì vậy tôi viết ra một bản vẽ kiến trúc gọn đúng một trang (`00_system_design_spec`) giữ cho Control Plane hoàn toàn đứng ngoài đường I/O 4 KiB, và tự khóa mình vào một danh sách công việc đi chặt từ dưới lên (`01_architecture_tasks`):

![Bản vẽ kiến trúc Ngày 0: OSD-Centric và WAL-First](day0-architecture.svg)

Thứ tự xây dựng bắt buộc là:

1. **Tầng I: Local Block I/O Engine** (trait `BlockDevice`, `io_uring`, buffer căn chỉnh `O_DIRECT`, `MockDevice`, `NvmeDevice` và công cụ `block-bench`)
2. **Tầng II: Write-Ahead Log (WAL)** (bản ghi có checksum, group commit, khôi phục sau `kill -9`)
3. **Tầng III: Metadata cục bộ & Bộ cấp phát đĩa** (`redb` + `BitmapAllocator` + `LocalObjectStore`)
4. **Tầng IV+: Khi 1 node đã vững mới bắt đầu thêm mạng QUIC, replication song song và OpenRaft**

Nếu một node đơn còn chưa đọc, ghi, flush và sống sót sau `kill -9` ổn định trên ổ NVMe cục bộ, việc thêm 3 node với Raft chỉ khiến số lượng bug nhân lên gấp ba.

## 2. Chạm tay trực tiếp vào Linux `io_uring` trước khi viết bất kỳ lớp trừu tượng nào

Trước cả khi thiết kế `trait BlockDevice`, tôi tạo một thư mục thử nghiệm độc lập (`research/iouring`) với đúng một mục tiêu: chứng minh mình thực sự hiểu vòng đệm `io_uring` ở tầng thấp trước khi bọc nó vào các lớp async Rust.

Với các lệnh `read()` và `write()` đồng bộ truyền thống, mỗi thao tác I/O phải trả giá một syscall và một lần chuyển ngữ cảnh vào kernel. Với `io_uring`, user space và kernel Linux chia sẻ trực tiếp hai vòng đệm (ring buffer) trên bộ nhớ:

- **Submission Queue (SQ):** User space đẩy các mô tả lệnh I/O (SQE) vào vòng đệm.
- **Completion Queue (CQ):** Kernel đẩy sự kiện hoàn tất (CQE) ra khi phần cứng DMA xử lý xong.

![Cơ chế vòng đệm chia sẻ Submission Queue và Completion Queue của Linux io_uring](iouring-sq-cq.svg)

File code đầu tiên của tôi (`research/iouring/src/main.rs`) chỉ dài 60 dòng Rust thuần dùng crate `io-uring`: đọc `hello.txt` qua vòng SQ/CQ rồi ghi đúng số byte đó sang `output.txt`:

```rust
use io_uring::{opcode, types, IoUring};
use std::fs;
use std::os::unix::io::AsRawFd;

fn main() -> std::io::Result<()> {
    let mut ring = IoUring::new(8)?;

    // 1. Đẩy yêu cầu READ vào Submission Queue
    let fd_in = fs::File::open("hello.txt")?;
    let mut buf = vec![0u8; 1024];

    let read_e = opcode::Read::new(
        types::Fd(fd_in.as_raw_fd()),
        buf.as_mut_ptr(),
        buf.len() as _,
    )
    .build()
    .user_data(0x42);

    unsafe {
        ring.submission()
            .push(&read_e)
            .expect("submission queue is full");
    }

    ring.submit_and_wait(1)?;

    let cqe = ring.completion().next().expect("completion queue is empty");
    assert_eq!(cqe.user_data(), 0x42);
    let bytes_read = cqe.result();
    assert!(bytes_read >= 0, "read error: {}", bytes_read);

    // 2. Đẩy yêu cầu WRITE với đúng số byte vừa đọc
    let fd_out = fs::File::create("output.txt")?;
    let write_e = opcode::Write::new(
        types::Fd(fd_out.as_raw_fd()),
        buf.as_ptr(),
        bytes_read as _,
    )
    .build()
    .user_data(0x43);

    unsafe {
        ring.submission()
            .push(&write_e)
            .expect("submission queue is full");
    }

    ring.submit_and_wait(1)?;

    let cqe_write = ring.completion().next().expect("completion queue is empty");
    assert!(cqe_write.result() >= 0, "write error: {}", cqe_write.result());
    Ok(())
}
```

Ngay sau đó, tôi viết thêm một benchmark bằng `criterion` (`benches/io_benchmark.rs`) so sánh `FileExt::read_at` đồng bộ với `io_uring` gom lô (`BATCH_SIZE = 128`), đọc ngẫu nhiên 4 KiB có bật `O_DIRECT` trên file 100 MiB.

Hai bài học lộ ra ngay lập tức:
1. **`unsafe` xuất hiện từ dòng đầu tiên.** Ngay khi bạn đưa `buf.as_mut_ptr()` vào một SQE, borrow checker của Rust không còn biết kernel đang giữ địa chỉ đó. Nếu code của bạn drop hoặc di chuyển `buf` trước khi CQE tương ứng quay về, bộ điều khiển NVMe sẽ vô tư ghi DMA đè thẳng lên vùng nhớ đã giải phóng.
2. **Sức mạnh thật sự nằm ở gom lô (batching).** Gọi `submit_and_wait(1)` cho từng I/O lẻ vẫn tốn 1 syscall mỗi lệnh. Đẩy một lượt 128 SQE rồi gọi `submit_and_wait(128)` mới chia nhỏ chi phí syscall ra cho cả lô.

## 3. Bốn bức tường thực tế va phải ngay trong 4 tiếng code đầu tiên

Khi chuyển từ bài thử nhỏ đó sang viết crate `storage` thật (`BlockDevice`, `MockDevice`, `NvmeDevice`), tôi lập tức dính 4 cái bẫy lập trình hệ thống rất kinh điển (được tôi ghi chép lại nguyên văn trong `02_block_engine_design.md`):

### Bức tường 1: Lỗi `EINVAL` ngay khi bật `O_DIRECT`
I/O thông thường đi qua Linux page cache sẽ che giấu độ trễ thật của đĩa cho đến khi kernel đẩy dirty pages xuống đĩa và làm khựng hệ thống trên 50ms. Để bỏ qua page cache, bạn phải mở file hoặc thiết bị block với cờ `libc::O_DIRECT`.

Nhưng ngay khi tôi truyền một `Vec<u8>` thông thường vào lệnh đọc/ghi có `O_DIRECT`, Linux lập tức từ chối bằng lỗi **`EINVAL` (Invalid Argument)**. `O_DIRECT` yêu cầu 3 thứ phải căn chỉnh theo bội số kích thước trang đĩa (4.096 byte): offset trên đĩa, độ dài dữ liệu, và **địa chỉ vùng nhớ buffer trên RAM**. Một `Vec<u8>` chuẩn hoàn toàn không đảm bảo địa chỉ căn chỉnh 4 KiB.

Cách giải quyết là tự viết `AlignedBuffer` bằng `std::alloc::Layout`:

```rust
use std::alloc::{alloc, dealloc, Layout};
use std::slice;

pub struct AlignedBuffer {
    ptr: *mut u8,
    layout: Layout,
    size: usize,
}

impl AlignedBuffer {
    pub fn new(size: usize, align: usize) -> Self {
        let layout = Layout::from_size_align(size, align).expect("invalid layout");
        let ptr = unsafe { alloc(layout) };
        assert!(!ptr.is_null(), "aligned allocation failed");
        Self { ptr, layout, size }
    }

    pub fn as_mut_slice(&mut self) -> &mut [u8] {
        unsafe { slice::from_raw_parts_mut(self.ptr, self.size) }
    }
}

unsafe impl Send for AlignedBuffer {}

impl Drop for AlignedBuffer {
    fn drop(&mut self) {
        unsafe { dealloc(self.ptr, self.layout) };
    }
}
```

Cấp phát và giải phóng vùng nhớ 4 KiB căn chỉnh trên mỗi lệnh I/O sẽ làm nặng allocator, nên ngay ở commit kế tiếp tôi bổ sung một `BufferPool` (`Arc<Mutex<Vec<AlignedBuffer>>>`) để tái sử dụng buffer, kèm cơ chế staging: nếu caller đưa vào buffer chưa căn chỉnh khi gọi `write_at`, `NvmeDevice` tự phát hiện và copy sang một `AlignedBuffer` từ pool trước khi ghi `O_DIRECT` thay vì chết vì `EINVAL`.

### Bức tường 2: Lỗi `EBADF` do `File::open`
Nghe thì đơn giản nhưng cũng làm tôi mất 15 phút kiểm tra lúc chạy integration test: `std::fs::File::open(path)` mặc định mở ở chế độ **chỉ đọc (read-only)**. `NvmeDevice` khởi tạo trơn tru, pass toàn bộ bài test đọc, rồi sập ngay với lỗi `EBADF` (Bad File Descriptor) ở lệnh `write_at` đầu tiên. Chuyển sang `OpenOptions::new().read(true).write(true).custom_flags(libc::O_DIRECT)` mới hết.

### Bức tường 3: `NamedTempFile` tự biến mất giữa bài test đa luồng
Khi viết integration test, tôi tạo một `tempfile::NamedTempFile`, truyền chuỗi đường dẫn vào `NvmeDevice` rồi để biến `NamedTempFile` bị drop khi thoát hàm helper. Vì `NamedTempFile` tự xóa file ngay khi drop, các luồng chạy song song đột nhiên báo lỗi I/O trên một file không còn tồn tại. Giữ biến handle sống trọn vòng đời bài test giải quyết triệt để lỗi chập chờn này.

### Bức tường 4: Struct phần cứng `#[repr(packed)]` trong Rust
Khi bắt đầu thêm các struct NVMe Admin IOCTL để đọc thông số phần cứng thật (`IdentifyController`, `awupf`, hỗ trợ ZNS), bố cục bộ nhớ bắt buộc phải gắn `#[repr(packed)]`. Rust cấm tuyệt đối việc lấy tham chiếu (`&cmd.field`) vào trường của một packed struct vì tham chiếu không căn chỉnh gây undefined behavior trên một số kiến trúc CPU. Mọi trường trong struct đều phải copy sang biến cục bộ trên stack trước khi log hay so sánh.

## 4. Thiết kế `trait BlockDevice` và chiến lược Buffer đường nóng

Khi `O_DIRECT` và căn chỉnh bộ nhớ đã chạy ổn định, tôi chốt cứng hai ranh giới nền tảng trong crate `storage` để các tầng bên trên (WAL, metadata, replication) không bao giờ phải đụng trực tiếp vào syscall hay con trỏ thô.

Thứ nhất là quy ước rõ ràng **loại buffer nào nằm ở tầng nào** trên đường nóng:

![Chiến lược Buffer của Storage Engine Rust: AlignedBuffer, BytesMut, Bytes và Vec](buffer-data-flow.svg)

- **`AlignedBuffer`**: Nằm đúng ở biên giới `O_DIRECT` / `io_uring` (căn chỉnh 4 KiB, tái sử dụng qua `BufferPool`).
- **`bytes::BytesMut`**: Dùng ở đường nhận dữ liệu và `read_raw()` để cắt header/payload zero-copy trước khi gọi `.freeze()`.
- **`bytes::Bytes`**: Vùng nhớ bất biến có đếm tham chiếu (reference-counted), truyền qua cache, channel và fan-out sang các replica (`.clone()` chỉ tốn `O(1)`, không `memcpy`).
- **`Vec<u8>`**: Cấm dùng trên đường I/O nóng vì không căn chỉnh cho `O_DIRECT` và bị copy toàn bộ vùng nhớ mỗi khi `.clone()`.

Thứ hai là trait `BlockDevice` gọn gàng với 2 bản cài đặt: `MockDevice` (lưu trên RAM để chạy unit test siêu nhanh mà không cần phần cứng NVMe) và `NvmeDevice` (hỗ trợ `O_DIRECT` và lệnh NVMe admin, giữ sẵn đường dự phòng `pread`/`pwrite` trong lúc kiểm chứng `io_uring` passthrough):

```rust
#[async_trait]
pub trait BlockDevice: Send + Sync {
    async fn read_at(&self, offset: u64, len: u32) -> io::Result<Bytes>;
    async fn write_at(&self, offset: u64, data: Bytes) -> io::Result<()>;
    async fn read_raw(&self, offset: u64, len: u32) -> io::Result<BytesMut>;
    async fn flush(&self) -> io::Result<()>;
    async fn size(&self) -> io::Result<u64>;
    fn alignment(&self) -> usize;
}
```

Việc tách sạch `BlockDevice` ngay từ ngày đầu mang lại lợi ích xuyên suốt cả năm sau đó. Khi tôi viết tiếp WAL, bitmap allocator và các bài test khôi phục crash, toàn bộ test chạy trong vài mili giây trên `MockDevice` lúc dev, rồi đem y nguyên sang chạy trên ổ NVMe thật bằng công cụ `block-bench`.

## Tiếp theo ở Phần 3

Kết thúc Ngày 1, tôi đã có thể đẩy các block 4 KiB căn chỉnh thẳng xuống đĩa bằng `O_DIRECT` và `io_uring`, đồng thời đo được đuôi độ trễ P99 với `block-bench`. Nhưng hệ thống vẫn chưa hề an toàn khi mất điện: chỉ cần giết tiến trình giữa chừng là dữ liệu trên đĩa sẽ thành rác ghi dở.

Ở **Phần 3**, tôi sẽ đi vào quá trình tự viết Write-Ahead Log đầu tiên (`Magic | Length | CRC32 | Payload`), chạy thử nghiệm `kill -9`, nhận ra giới hạn của file WAL phân đoạn trên filesystem và đập bỏ nó để chuyển sang ring buffer chạy thẳng trên raw block device kèm cặp superblock dự phòng primary/backup.
