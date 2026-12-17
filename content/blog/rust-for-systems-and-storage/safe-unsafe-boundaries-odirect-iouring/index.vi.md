+++
title = "Cách tổ chức unsafe sạch trong Rust khi làm việc với O_DIRECT và io_uring"
date = 2026-12-17
weight = 2
description = "Viết storage hiệu năng cao bằng Rust chắc chắn phải đụng unsafe. Bài này đi thẳng vào 3 cái bẫy UB thực tế nhất (std::alloc cho O_DIRECT, hủy Future trong io_uring gây DMA use-after-free, ép kiểu header raw disk) và 4 kỷ luật giữ ranh giới unsafe luôn sạch."

[taxonomies]
tags = ["rust", "unsafe", "io_uring", "storage", "systems-programming"]

[extra]
toc = true
+++

Ở [Bài 1](@/blog/rust-for-systems-and-storage/why-rust-over-c-cpp-for-storage/index.vi.md), tôi có nhắc một thực tế: viết storage hiệu năng cao bằng Rust không bao giờ là 100% safe Rust. Bạn vẫn phải đụng `unsafe` khi cấp phát buffer căn chỉnh cho `O_DIRECT`, đẩy con trỏ DMA vào `io_uring`, hay đọc struct nhị phân từ đĩa thô.

Nhiều người mới chuyển sang viết hệ thống bằng Rust thường rơi vào một trong hai thái cực: hoặc sợ `unsafe` đến mức chấp nhận copy dữ liệu thừa hai ba lần, hoặc mở một khối `unsafe { ... }` ôm trọn cả hàm 150 dòng giống như đang viết C.

Cả hai cách đều sai. `unsafe` trong Rust **không hề tắt borrow checker**; nó chỉ mở đúng 5 quyền hạn hẹp (giải tham chiếu raw pointer, gọi `unsafe fn` / FFI, đụng `static mut`, implement `unsafe trait`, đọc field của `union`) và **chuyển trách nhiệm chứng minh bất biến an toàn từ trình biên dịch sang tay bạn**.

Trong bài này, tôi ghi lại 3 chỗ đụng `unsafe` nguy hiểm nhất khi làm storage với `O_DIRECT` và `io_uring`, cùng cách tôi nhốt chúng sau các safe wrapper để phần còn lại của codebase không bao giờ có thể gây ra Undefined Behavior (UB).

## 1. Bẫy cấp phát buffer căn chỉnh cho `O_DIRECT` (`std::alloc`)

Linux `O_DIRECT` bắt buộc địa chỉ RAM của buffer phải căn chỉnh theo bội số kích thước trang đĩa (thường là `4096` byte). `Vec<u8>` thông thường không đảm bảo điều này, nên bạn sẽ tự viết một kiểu `AlignedBuf` dùng `std::alloc`.

Viết một `AlignedBuf` nhìn qua chỉ khoảng 40 dòng, nhưng có tới **3 cái bẫy UB rất dễ dính**:

1. **Gọi `alloc` với `size == 0`:** Trong Rust, truyền `Layout` có `size == 0` vào `std::alloc::alloc` hoặc `alloc_zeroed` là **Undefined Behavior ngay lập tức**.
2. **Đọc bộ nhớ chưa khởi tạo như `&[u8]`:** Nếu bạn dùng `alloc` (bộ nhớ chứa byte rác) rồi trả về `&[u8]` trước khi ghi đầy dữ liệu, đó là **UB** theo mô hình bộ nhớ của Rust (kể cả trên x86_64). Hoặc dùng `alloc_zeroed`, hoặc quản lý độ dài đã khởi tạo bằng `MaybeUninit<u8>`.
3. **Lệch `Layout` giữa lúc `alloc` và lúc `dealloc`:** Nếu trong `Drop` bạn tính lại `Layout` bị lệch `size` hay `align` so với lúc cấp phát, trình cấp phát heap có thể hỏng âm thầm.

Cách viết sạch là **lưu chính xác `Layout` đã dùng** vào các trường private bên trong một module riêng, dùng `NonNull<u8>` và ghi rõ `// SAFETY:` ở từng khối `unsafe`:

```rust
use std::alloc::{alloc_zeroed, dealloc, handle_alloc_error, Layout};
use std::ptr::NonNull;
use std::slice;

pub struct AlignedBuf {
    ptr: NonNull<u8>,
    layout: Layout,
}

// SAFETY: AlignedBuf sở hữu độc quyền vùng nhớ heap không chia sẻ;
// chuyển sở hữu sang thread khác (Send) hoặc chia sẻ &AlignedBuf (Sync) đều an toàn.
unsafe impl Send for AlignedBuf {}
unsafe impl Sync for AlignedBuf {}

impl AlignedBuf {
    pub fn new_zeroed(size: usize, align: usize) -> Self {
        assert!(size > 0, "size must be non-zero");
        assert!(align.is_power_of_two(), "align must be power of two");
        assert!(size % align == 0, "size must be a multiple of align");

        let layout = Layout::from_size_align(size, align).expect("invalid layout");

        // SAFETY: layout.size() > 0 đã được assert ở trên.
        let raw = unsafe { alloc_zeroed(layout) };
        let ptr = NonNull::new(raw).unwrap_or_else(|| handle_alloc_error(layout));

        Self { ptr, layout }
    }

    pub fn as_slice(&self) -> &[u8] {
        // SAFETY: ptr hợp lệ cho layout.size() byte và đã khởi tạo bằng 0 từ alloc_zeroed.
        unsafe { slice::from_raw_parts(self.ptr.as_ptr(), self.layout.size()) }
    }

    pub fn as_mut_slice(&mut self) -> &mut [u8] {
        // SAFETY: &mut self đảm bảo truy cập độc quyền trên toàn bộ layout.size() byte.
        unsafe { slice::from_raw_parts_mut(self.ptr.as_ptr(), self.layout.size()) }
    }
}

impl Drop for AlignedBuf {
    fn drop(&mut self) {
        // SAFETY: ptr được cấp phát bằng chính self.layout và chưa từng bị giải phóng trước đó.
        unsafe { dealloc(self.ptr.as_ptr(), self.layout) };
    }
}
```

Điểm quan trọng nhất nằm ở **ranh giới quyền riêng tư theo module (module privacy boundary)**: vì `ptr` và `layout` là private, không một dòng safe Rust nào bên ngoài module này có thể đổi `layout` hay tạo ra hai `AlignedBuf` cùng trỏ tới một địa chỉ RAM.

## 2. Bẫy chết người nhất: Hủy Future trong `io_uring` gây DMA Use-After-Free

Đây là cái bẫy từng làm nhiều kỹ sư Rust dày dạn cũng phải khựng lại khi mới chuyển từ `epoll` sang `io_uring`.

Với I/O truyền thống (`epoll` + `pread`/`read`), kernel chỉ chạm vào buffer của bạn **trong đúng thời điểm syscall đang chạy**. Khi bạn viết `async fn read(&mut self, buf: &mut [u8])`, nếu người gọi bọc nó trong `tokio::time::timeout(...)` và hết giờ, Rust hủy Future và giải phóng `buf` hoàn toàn an toàn.

Với **`io_uring`**, câu chuyện đảo ngược hoàn toàn. Khi bạn đẩy một lệnh đọc (SQE) mang địa chỉ `buf.as_mut_ptr()` vào hàng đợi gửi của kernel, **phần cứng NVMe có thể thực hiện DMA ghi trực tiếp vào địa chỉ RAM đó bất cứ lúc nào cho đến khi kernel trả về CQE**.

![So sánh rủi ro Use-After-Free khi mượn &mut [u8] với io_uring và giải pháp Completion-Based Ownership](iouring-cancel-uaf.svg)

Nếu bạn thiết kế API nhận `&mut [u8]` rồi bọc nó trong `tokio::time::timeout`:

1. Bạn gửi địa chỉ `buf` cho kernel qua SQE rồi `.await` chờ CQE.
2. Hết timeout: `tokio` hủy Future ngay lập tức -> biến cục bộ `buf` bị `drop()` và trả vùng nhớ về cho allocator (có thể được cấp ngay cho một struct metadata khác).
3. 50 micro giây sau, ổ NVMe đọc xong 4 KiB và **DMA ghi đè thẳng vào đúng vùng nhớ vừa được tái sử dụng đó**.

Borrow checker hoàn toàn bất lực ở đây vì nó không nhìn thấy con trỏ thô đang nằm bên trong kernel Linux.

**Giải pháp chuẩn của hệ sinh thái Rust (`tokio-uring`, `monoio`, `compio` và các engine tự viết vòng ring):** chuyển hẳn sang mô hình **Completion-Based Ownership (chuyển sở hữu buffer tới lúc hoàn tất)**.

```rust
// Không an toàn với io_uring nếu caller có thể cancel Future:
// async fn read_at_unsound(&self, offset: u64, buf: &mut [u8]) -> io::Result<usize>;

// An toàn: chuyển hẳn quyền sở hữu AlignedBuf vào in-flight table của vòng ring
pub async fn read_at(
    &self,
    offset: u64,
    buf: AlignedBuf,
) -> (io::Result<usize>, AlignedBuf) {
    // 1. Cất `buf` vào slot trong bảng in-flight của vòng io_uring.
    // 2. Gửi SQE với con trỏ trỏ vào `buf` đang nằm cố định trong slot đó.
    // 3. Nếu Future bị drop (timeout/select!), đánh dấu slot = Cancelled,
    //    TUYỆT ĐỐI KHÔNG giải phóng `buf` ngay.
    // 4. Khi CQE quay về từ kernel:
    //    - Nếu Cancelled -> lúc này mới drop(buf) an toàn.
    //    - Nếu còn chờ   -> trả lại (Ok(n), buf) cho caller tái sử dụng.
    todo!()
}
```

Kiểu trả về `(io::Result<usize>, AlignedBuf)` nhìn hơi lạ mắt lúc mới làm quen (nhất là nếu quen C++ hay Go), nhưng nó biến lỗi DMA use-after-free kinh khủng nhất thành một điều **bất khả thi về mặt kiểu dữ liệu**: ngay cả khi caller hủy Future giữa chừng, `buf` vẫn sống trong vòng ring cho đến khi phần cứng NVMe thực sự nhả tay ra.

## 3. Đọc header `#[repr(C)]` từ đĩa thô: Đừng ép con trỏ bừa bãi

Một thói quen mang từ C sang rất dễ dính UB trong Rust là đọc 4 KiB từ đĩa thô rồi ép thẳng thành tham chiếu struct:

```rust
// Nguy hiểm: dễ dính UB vì alignment, bit pattern lỗi hoặc padding
let sb: &Superblock = unsafe { &*(buf.as_ptr() as *const Superblock) };
```

Dòng code 1 hàng đó ẩn tới 3 quả bom:

1. **Lệch căn chỉnh (misalignment):** Nếu `buf` không căn chỉnh đúng `align_of::<Superblock>()`, chỉ riêng việc tạo tham chiếu `&Superblock` đã là UB, kể cả chưa đọc trường nào.
2. **Bit pattern không hợp lệ do bit-rot trên đĩa:** Nếu `Superblock` chứa một trường `bool`, `enum` hay `NonZeroU64`, chỉ cần ổ đĩa hỏng 1 bit làm byte của `bool` biến thành `0x05`, việc tạo `&Superblock` sẽ kích hoạt UB ngay lập tức.
3. **Byte padding chưa khởi tạo:** Khi viết ngược một struct `#[repr(C)]` có khe padding ra đĩa bằng `slice::from_raw_parts`, Rust không đảm bảo giá trị của các byte padding đó, dễ làm hỏng kết quả tính CRC32C giữa các lần build và gây UB khi đọc byte uninit.

Cách tôi xử lý sạch mà gần như **không tốn một dòng `unsafe` nào**:

- Chỉ dùng kiểu số nguyên thủy cố định (`u32`, `u64`, `[u8; N]`) trong các struct lưu trên đĩa, **tự khai báo tường minh `_pad: [u8; N]`** để không bao giờ có padding ẩn.
- Dùng crate **`bytemuck`** (`#[derive(Pod, Zeroable)]`) hoặc **`zerocopy`** (`FromBytes`, `IntoBytes`). Trình biên dịch sẽ tự kiểm tra lúc compile rằng struct không có padding ẩn, mọi chuỗi bit bất kỳ đều hợp lệ (nên bạn lỡ bỏ `bool` vào là báo lỗi biên dịch ngay), và kiểm tra alignment lúc runtime trước khi cast.

```rust
use bytemuck::{Pod, Zeroable};

#[repr(C)]
#[derive(Clone, Copy, Pod, Zeroable)]
pub struct DiskSuperblock {
    pub magic: u64,
    pub wal_capacity: u64,
    pub ring_head: u64,
    pub ring_tail: u64,
    pub checksum: u32,
    pub _pad: u32, // Tường minh hóa padding để kích thước tròn 40 byte, không có khe ẩn
}

pub fn parse_superblock(raw: &[u8]) -> Option<&DiskSuperblock> {
    bytemuck::try_from_bytes(raw.get(..std::mem::size_of::<DiskSuperblock>())?).ok()
}
```

Không một chữ `unsafe`, chịu được cả dữ liệu rác từ đĩa hỏng mà không UB, và vẫn đạt đúng tốc độ zero-copy.

## 4. Bốn kỷ luật giữ vùng `unsafe` luôn nhỏ và dễ kiểm toán

![Bốn bẫy unsafe kinh điển trong Rust storage và quy tắc xử lý an toàn](unsafe-safety-checklist.svg)

Để lớp `unsafe` không bị phình ra mất kiểm soát theo thời gian, tôi ép mình giữ 4 kỷ luật sau:

1. **Mọi khối `unsafe` đều bắt buộc có `// SAFETY:` nêu rõ bất biến:** Không viết bình luận kiểu *"// SAFETY: cast pointer"* vô nghĩa; phải viết rõ *vì sao con trỏ hợp lệ, đã căn chỉnh, đã khởi tạo và không bị aliasing*. Nếu viết câu giải thích đó mà bản thân thấy ngập ngừng, khả năng cao đoạn code đó đang có lỗi.
2. **Đẩy `unsafe` xuống tầng thấp nhất, giữ 95% phía trên hoàn toàn safe:** Tách riêng `AlignedBuf`, lớp ring `io_uring`, lớp FFI sang module/crate riêng với các trường private chặt. Mọi logic replication, WAL, allocator, metadata ở trên đều chỉ gọi safe API.
3. **Chạy `Miri` trên toàn bộ unit test `unsafe` thuần CPU:** Bạn có thể bật `cargo +nightly miri test` để chạy thử nghiệm cho `AlignedBuf`, bộ cấp phát, parser nhị phân hay cấu trúc lock-free. `Miri` không giả lập được syscall `io_uring` thật, nhưng nó bắt sống cực kỳ chính xác các lỗi alignment, đọc bộ nhớ uninit, lệch `Layout` khi `dealloc` và vi phạm aliasing (Stacked/Tree Borrows) mà `cargo test` bình thường hoàn toàn bỏ qua.
4. **Dùng `bytemuck` / `zerocopy` thay cho tự ép kiểu con trỏ bằng tay:** Càng ít tự viết `unsafe` cho việc chuyển đổi byte, vùng cần kiểm toán càng thu hẹp lại đúng vào những chỗ thật sự chạm vào kernel và phần cứng.

## Tạm kết

Viết storage bằng Rust không phải là cố tỏ ra "trong sạch" bằng cách né tránh `unsafe`. Làm hệ thống thực chiến là chấp nhận `unsafe` ở đúng những điểm giao tiếp với phần cứng (`O_DIRECT`, DMA `io_uring`, FFI), nhưng xây quanh nó một ranh giới module kín kẽ, có chứng minh bất biến và chạy kiểm tra bằng `Miri`.

Khi làm đúng như vậy, bạn vừa lấy được gần như trọn vẹn hiệu năng sát phần cứng của C, vừa giữ lại được lý do lớn nhất khiến mình chọn Rust ngay từ đầu: yên tâm rằng phần lớn hệ thống không thể tự làm hỏng bộ nhớ của chính nó.
