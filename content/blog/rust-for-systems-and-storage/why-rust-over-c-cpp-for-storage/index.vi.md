+++
title = "Vì sao tôi chọn Rust thay vì C/C++ khi viết hệ thống Storage"
date = 2026-12-14
weight = 1
description = "Nhìn thẳng từ góc độ kỹ sư viết storage: những điểm Rust thực sự giải quyết tốt hơn C/C++ (chống data race lúc biên dịch, vòng đời buffer không GC, state machine không bỏ sót nhánh, khoanh vùng unsafe) và những chỗ Rust vẫn làm bạn đau đầu."

[taxonomies]
tags = ["rust", "cpp", "storage", "systems-programming"]

[extra]
toc = true
+++

Trong thế giới phần mềm lưu trữ, C và C++ vẫn là hai ông lớn thực sự. Linux kernel, ZFS, Ceph, RocksDB, SPDK hay gần như toàn bộ hệ sinh thái driver NVMe và RDMA đều đứng trên C/C++. Viết một hệ thống storage mà nói C/C++ "lỗi thời" là chuyện rất phi thực tế.

Thế nhưng khi bắt tay tự xây hệ thống storage mới từ đầu, tôi vẫn chọn **Rust** thay vì C++. Lý do không phải vì chạy theo trào lưu hay khẩu hiệu "memory safety" chung chung. Khi trực tiếp viết storage daemon chạy đa luồng, ghi trực tiếp lên đĩa thô và chịu trách nhiệm giữ dữ liệu người dùng không được phép mất, có **5 điểm rất cụ thể** khiến Rust tiết kiệm cho tôi hàng trăm giờ debug những lỗi quái ác nhất.

Bài mở đầu cho chuỗi bài mở về Rust này sẽ đi thẳng vào 5 điểm mạnh thực tế đó, kèm theo phần nhìn nhận thẳng thắn về những thứ Rust **không** làm dễ hơn C/C++.

![So sánh thực tế giữa C/C++ và Rust trên 4 điểm đau lớn nhất khi viết storage](c-cpp-vs-rust-storage.svg)

## 1. Chống data race ngay lúc biên dịch: Đáng giá hơn cả lỗi tràn bộ đệm

Mọi người nhắc tới Rust thường nghĩ ngay đến lỗi tràn bộ đệm (buffer overflow) hay use-after-free. Nhưng trong một storage engine hiện đại, thứ khiến kỹ sư mất ăn mất ngủ nhất không phải lúc nào cũng là segfault (ít nhất crash ngay còn dễ bắt), mà là **data race âm thầm làm sai lệch metadata hoặc bitmap cấp phát đĩa** rồi chỉ lộ ra sau 3 ngày chạy tải nặng.

Trong một node lưu trữ, cùng một thời điểm có rất nhiều luồng chạy song song: luồng nhận I/O từ mạng, luồng đẩy WAL xuống NVMe, luồng dọn rác/compaction nền, luồng kiểm tra tính toàn vẹn (scrub) và luồng cập nhật trạng thái cụm.

Trong C++, khóa bảo vệ và dữ liệu là hai thứ đứng rời nhau:

```cpp
// C++: mutex chỉ đứng cạnh dữ liệu, trình biên dịch không ép bạn phải khóa
struct AllocatorState {
    std::mutex mu;
    std::vector<uint64_t> bitmap;
    uint64_t free_blocks;
};

void bad_path(AllocatorState& st) {
    // Quên lock_guard? Vẫn biên dịch sạch, chạy test đơn luồng vẫn xanh!
    st.free_blocks -= 1;
}
```

Khi codebase lớn dần lên vài chục nghìn dòng, chỉ cần một nhánh bảo trì sau này chạm vào `free_blocks` hoặc `bitmap` mà quên khóa `mu`, chương trình vẫn biên dịch không một lời cảnh báo.

Trong Rust, **`Mutex<T>` và `RwLock<T>` bọc trực tiếp lấy dữ liệu `T`**:

```rust
// Rust: không có lock guard thì hoàn toàn không lấy được tham chiếu tới dữ liệu bên trong
struct AllocatorInner {
    bitmap: Vec<u64>,
    free_blocks: u64,
}

struct AllocatorState {
    inner: Mutex<AllocatorInner>,
}

fn safe_path(st: &AllocatorState) {
    let mut guard = st.inner.lock().unwrap();
    guard.free_blocks -= 1;
}
```

Cộng thêm hai trait tự động **`Send`** (có thể chuyển sở hữu sang thread khác) và **`Sync`** (có thể chia sẻ tham chiếu bất biến giữa nhiều thread), trình biên dịch chặn ngay tại chỗ mọi tình huống vô tình ném một con trỏ hay một cấu trúc không an toàn đa luồng sang worker thread khác. Với một người làm hệ thống một mình không có đội review 10 người soi từng dòng lock, đây là lợi thế lớn nhất của Rust so với C/C++.

## 2. Kiểm soát vòng đời buffer zero-copy mà không có GC pause

Storage không thể sống chung với Garbage Collector stop-the-world (Go, Java) nếu mục tiêu là giữ đuôi độ trễ P99.9 dưới vài trăm micro giây. C/C++ không có GC, nhưng đổi lại bạn phải gánh kỷ luật quản lý bộ nhớ bằng tay trên toàn bộ đường đi của gói tin và block đĩa.

Ngay cả C++ hiện đại với `std::unique_ptr`, `std::move` và `std::span` vẫn có những kẽ hở rất tinh vi:

- **`std::move` trong C++ không ngăn bạn dùng tiếp biến đã bị chuyển đi (use-after-move):** Biến cũ vẫn còn trong phạm vi truy cập ở trạng thái "valid but unspecified" và trình biên dịch cho qua bình thường.
- **`std::span` hay `std::string_view` không kiểm tra vòng đời chủ sở hữu:** Nếu một lát cắt trỏ vào buffer nhận từ mạng còn sống lâu hơn buffer gốc (rất dễ xảy ra khi đẩy job sang hàng đợi bất đồng bộ), bạn dính ngay dangling pointer.

Rust giải quyết đúng chỗ ngứa đó mà **không tốn chi phí runtime**:

- **Move trong Rust là destructive move:** Ngay khi bạn chuyển quyền sở hữu một `AlignedBuffer` hoặc `BytesMut` từ luồng mạng sang luồng đĩa, trình biên dịch lập tức cấm luồng cũ đụng lại vào biến đó.
- **Lifetime của slice (`&'a [u8]`):** Một lát cắt mượn từ buffer bị trình biên dịch ràng buộc không bao giờ sống lâu hơn buffer gốc. Khi cần chia sẻ zero-copy qua nhiều tác vụ bất đồng bộ, `Bytes` (đếm tham chiếu nguyên tử, cắt slice không copy dữ liệu) vừa có hiệu năng ngang C++, vừa đảm bảo vùng nhớ chỉ được giải phóng đúng lúc tham chiếu cuối cùng rời đi.

## 3. State machine và xử lý lỗi không thể "quên nhánh"

Thực chất một distributed storage engine là cả một rừng máy trạng thái phức tạp chồng lên nhau: trạng thái của một Placement Group (`Creating`, `Peering`, `ActiveClean`, `Degraded`, `Recovering`), kết quả đọc một bản ghi WAL trên đĩa thô, hay các loại lỗi trả về từ thiết bị NVMe.

Trong C, mã lỗi là số nguyên (`-EINVAL`, `-EIO`, `-ENOSPC`) rất dễ bị bỏ qua nếu không gắn chặt kỷ luật kiểm tra từng giá trị trả về. Trong C++, exception ở đường nóng I/O thường bị tắt (`-fno-exceptions`) vì chi phí và khó kiểm soát luồng nhảy, còn `enum class` không mang kèm dữ liệu riêng cho từng trạng thái (phải kết hợp `std::variant` và `std::visit` khá dài dòng).

Rust có **Algebraic Data Types (`enum` mang payload)** đi kèm **`match` bắt buộc vét cạn** và `Result<T, E>` mang thuộc tính `#[must_use]`:

```rust
enum WalReadStatus {
    Valid { seq: u64, payload: Vec<u8> },
    TornWrite { offset: u64 },
    ChecksumMismatch { offset: u64, expected: u32, actual: u32 },
    EndOfLog,
}

fn handle_recovery(status: WalReadStatus) -> Result<(), RecoveryError> {
    match status {
        WalReadStatus::Valid { seq, payload } => apply_entry(seq, &payload),
        WalReadStatus::TornWrite { offset } => truncate_tail(offset),
        WalReadStatus::ChecksumMismatch { offset, .. } => quarantine_tail(offset),
        WalReadStatus::EndOfLog => Ok(()),
    }
}
```

Sức mạnh của cách viết này lộ rõ nhất lúc **bảo trì hệ thống sau 6 tháng**: khi bạn thêm một biến thể mới vào `WalReadStatus` (ví dụ `CorruptedHeader`), trình biên dịch lập tức báo lỗi đỏ ở **mọi vị trí `match` trong toàn bộ dự án** chưa xử lý trường hợp đó. Trong storage, quên xử lý một trạng thái lỗi đĩa có thể đồng nghĩa với mất dữ liệu; việc ép xử lý đủ nhánh ngay lúc compile giảm rất mạnh rủi ro bỏ sót.

## 4. Khoanh vùng rủi ro bằng ranh giới `unsafe`

Tôi cần nói rất thẳng điều này để tránh hiểu lầm: **viết storage hiệu năng cao bằng Rust không bao giờ là 100% safe Rust.**

Bạn vẫn bắt buộc phải dùng `unsafe` ở những nơi đụng thẳng vào phần cứng và kernel Linux:

- Cấp phát vùng nhớ căn chỉnh 4 KiB (`std::alloc::Layout`) cho `O_DIRECT`.
- Đẩy địa chỉ con trỏ buffer DMA vào vòng Submission Queue của `io_uring`.
- Gọi C FFI sang `libibverbs` (RDMA RoCEv2) hoặc ép kiểu header `#[repr(C)]` đọc từ đĩa thô.

Vậy Rust hơn C/C++ ở chỗ nào nếu vẫn phải viết `unsafe`? Câu trả lời nằm ở **bán kính ảnh hưởng khi có lỗi bộ nhớ (blast radius)**:

![So sánh vùng rủi ro lỗi bộ nhớ giữa C/C++ (100% codebase) và Rust (khoanh gọn trong lớp unsafe dưới 5%)](unsafe-blast-radius.svg)

Trong C/C++, **toàn bộ 100% dự án đều ở chế độ `unsafe`**. Khi cụm storage gặp segfault hoặc heap corruption lúc 3 giờ sáng, thủ phạm có thể nằm ở bất kỳ đâu: từ parser mạng, logic quorum, bảng metadata, bitmap allocator cho đến driver đĩa.

Trong Rust, phần `unsafe` bị nhốt gọn trong một cái lồng rất nhỏ (thường dưới 5% lượng code) nằm sau các lớp bọc an toàn như `AlignedBuffer`, `BlockDevice` hay wrapper RDMA. Hơn 95% mã nguồn còn lại (RPC, replication, Raft, peering, allocator, WAL framing, scrub) là safe Rust. Nếu xảy ra undefined behavior hay hỏng bộ nhớ, tôi biết ngay lập tức mình chỉ cần mở đúng vài trăm dòng `unsafe` đó ra kiểm toán từng dòng thay vì mò kim đáy bể trong hàng trăm nghìn dòng code.

## 5. `Cargo`, `clippy` và kỷ luật kiểu dữ liệu chặt trong vận hành hằng ngày

Điểm này nghe có vẻ phụ nhưng lại ảnh hưởng cực lớn đến tốc độ đi đường dài, nhất là với một kỹ sư làm hệ thống độc lập:

- **Một công cụ thống nhất cho build, test và benchmark:** Ai từng duy trì một dự án storage C++ với CMake, Autotools, lệch phiên bản thư viện hệ thống và lỗi linker mơ hồ sẽ thấy `Cargo` giống như được giải thoát. Viết xong một cấu trúc dữ liệu là có thể chạy ngay unit test, integration test, benchmark `criterion` và fuzz test (`cargo-fuzz`) bằng đúng một quy trình duy nhất.
- **Không tự động ép kiểu ngầm (implicit integer conversion):** Trong storage, bạn liên tục phải tính toán giữa số lượng sector `u32`, độ dài block `usize` và địa chỉ LBA `u64` trên các ổ NVMe 4 TB – 16 TB. C/C++ cho phép ép kiểu ngầm giữa số có dấu/không dấu và cắt cụt từ 64-bit xuống 32-bit mà rất dễ lọt qua mắt người (một lỗi tràn 32-bit là đủ ghi đè sạch dữ liệu đầu ổ). Rust ép mọi chuyển đổi kiểu phải tường minh (`u64::from(...)`, `try_into()`), kết hợp `clippy` cảnh báo luôn các phép ép `as` nguy hiểm.

## 6. Nói thẳng: Những chỗ Rust KHÔNG làm dễ hơn C/C++

Nếu chỉ khen Rust thì bài viết này sẽ rất thiếu trung thực. Sau một năm viết storage hằng ngày bằng Rust, đây là 4 điều khiến tôi vẫn phải trả giá:

1. **Thời gian biên dịch chậm:** Khi workspace nhiều crate và dùng nặng generics + proc-macro (`rkyv`, `serde`, `tokio`), thời gian chờ biên dịch lại (đặc biệt bản `--release` có LTO) dài hơn C rất rõ rệt.
2. **Vật lộn với Borrow Checker ở biên giới async DMA (`io_uring`):** Mô hình mượn tham chiếu (`&mut [u8]`) của Rust rất đẹp với I/O đồng bộ, nhưng đụng `io_uring` (nơi kernel giữ con trỏ buffer ngay cả khi future bị hủy giữa chừng) thì cách mượn thông thường không dùng được. Bạn buộc phải chuyển sang mô hình **chuyển hẳn quyền sở hữu buffer (completion-based ownership)**, kéo theo thiết kế API phức tạp hơn nhiều so với truyền một con trỏ `void*` trong C.
3. **Ma sát FFI với hệ sinh thái hạ tầng viết bằng C:** SPDK, DPDK, `libibverbs`, `libfuse` hay các header của Linux kernel đều sinh ra cho C. Trong C/C++ bạn `#include` là gọi thẳng; trong Rust bạn phải chạy `bindgen`, xử lý layout struct, quản lý lifetime và tự viết safe wrapper rất cẩn thận.
4. **Rust không chữa được lỗi logic phân tán:** Trình biên dịch bảo vệ bộ nhớ và chặn data race, **nhưng hoàn toàn không cứu được bạn khỏi deadlock** (ví dụ ôm `RwLock` xuyên qua `.await` mạng), không ngăn được split-brain, không phát hiện được việc quên `fsync` đúng thứ tự hay lỗi thiết kế giao thức quorum. Những bài toán khó nhất của storage vẫn nằm ở kỹ thuật hệ thống, không ngôn ngữ nào làm hộ được.

## Tạm kết

Với tôi, chọn Rust thay vì C/C++ khi viết storage không phải để chứng minh Rust "nhanh hơn C++" (cả hai đều biên dịch ra mã máy tương đương qua LLVM/GCC, hiệu năng cuối cùng quyết định bởi kiến trúc dữ liệu, cache locality và cách nói chuyện với kernel).

Tôi chọn Rust vì nó **biến hàng loạt lỗi thầm lặng đắt giá nhất của C/C++** (data race, dùng buffer đã giải phóng, quên nhánh lỗi, ép kiểu tràn LBA, lỗi bộ nhớ rải rác 100% codebase) **thành lỗi biên dịch ngay trên máy dev**, để tôi dành phần lớn thời gian và sức lực cho những bài toán thực sự khó của storage: độ bền dữ liệu, độ trễ đuôi và khả năng sống sót khi phần cứng hỏng.

Trong các bài tiếp theo của chuỗi này, tôi sẽ đi sâu hơn vào từng chủ đề thực chiến cụ thể với Rust: cách tổ chức `unsafe` an toàn cho `O_DIRECT` và `io_uring`, xử lý memory layout & zero-copy, những cái bẫy của `async`/Tokio khi săn độ trễ mức micro giây, và cách viết FFI sạch với các thư viện C tầng thấp.
