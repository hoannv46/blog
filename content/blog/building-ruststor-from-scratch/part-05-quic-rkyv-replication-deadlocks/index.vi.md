+++
title = "Phần 5: Mạng QUIC (quinn), cú quay xe sang rkyv zero-copy, đường ống WAL-first và những lỗi deadlock đầu tiên"
date = 2026-12-14
weight = 5
description = "Bước vào Chặng 2 (Phân tán hóa): lý do tôi chọn QUIC (quinn) thay vì TCP thô, cú quay xe từ bincode sang rkyv zero-copy (+56% IOPS), đường ống WAL-first parallel quorum và 3 lỗi deadlock phân tán đầu tiên."

[taxonomies]
tags = ["rust", "storage", "quic", "rkyv", "replication", "ruststor"]

[extra]
toc = true
+++

Kết thúc [Phần 4](@/blog/building-ruststor-from-scratch/part-04-metadata-allocator-local-store/index.vi.md), tôi đã có một `LocalObjectStore` hoàn chỉnh chạy trên một node đơn: có `BlockDevice`, có raw WAL ring buffer chịu được `kill -9`, có `redb` và `BitmapAllocator`.

Mọi thứ trên một máy đơn tạo ra một cảm giác an toàn khá dễ chịu. Cho đến khi tôi chính thức bước vào **Chặng 2: Phân tán hóa**. Một lệnh ghi giờ không còn xong xuôi sau một lần `fsync` cục bộ nữa; nó phải đi qua mạng sang các node khác, chịu được gói tin rơi, chịu được một node chậm hoặc chết ngang, mà vẫn giữ đúng thứ tự và không treo cả cụm.

Trên giấy nghe như chỉ cần mở socket và copy byte. Thực tế, ngay những tuần đầu tiên dựng tầng mạng và replication, tôi đã phải quay xe về định dạng đóng gói dữ liệu và đụng thẳng 3 lỗi deadlock phân tán nhớ đời.

## 1. Chọn tầng mạng: Vì sao chọn QUIC (`quinn`) thay vì TCP thô (và hoãn RDMA)

Đặt 3 phương án lên bàn cho tầng truyền tải giữa các OSD: **TCP thuần (`tokio::net`)**, **QUIC (`quinn` trên UDP)** và nhảy thẳng lên **RDMA (`ibverbs`)**.

Tôi loại RDMA ngay cho giai đoạn đầu không phải vì không cần, mà vì bài toán ưu tiên. RDMA giảm độ trễ xuống mức micro giây, nhưng kéo theo phụ thuộc phần cứng, driver NIC và quản lý đăng ký vùng nhớ (Memory Registration) có thể ngốn mất nhiều tháng trước khi hệ thống kịp chạy nổi replication cơ bản.

Cuộc đấu thật sự nằm giữa TCP và QUIC:

![So sánh TCP một luồng bị Head-of-Line blocking và QUIC đa luồng với mTLS trên quinn](quic-vs-tcp-streams.svg)

TCP có ưu thế thuần túy về băng thông trong kernel, nhưng ngay khi áp vào storage phân tán sẽ đụng hai rắc rối lớn:

1. **Tự viết giao thức đa luồng (multiplexing) trên một kết nối TCP:** Nếu gửi chung gói `Heartbeat` nhỏ xíu, `ApplyAck` gấp và các lô WAL hàng trăm KiB trên cùng một socket TCP, chỉ cần rớt 1 gói tin ở lô dữ liệu là toàn bộ `Heartbeat` đứng sau bị chặn cứng (Head-of-Line blocking), dễ gây timeout bầu chọn oan. Tự viết framing + hàng đợi ưu tiên trên TCP vừa phức tạp vừa dễ lỗi.
2. **Bảo mật xác thực giữa các node:** Với TCP phải tự bọc thêm `tokio-rustls` và quản lý bắt tay.

Chọn **`quinn` (QUIC)** giải quyết gọn cả hai thứ đó ngay từ ngày đầu:

- **Đa luồng gốc (Native Streams):** Tôi tách riêng **Control Stream** cho `Heartbeat`, **Data Stream** (một luồng sống dài để bảo toàn thứ tự nghiêm ngặt cho `AppendEntries`), và **Ack Stream** cho `ApplyAck`. Mất gói trên Data Stream không làm tắc `Heartbeat`.
- **Bắt tay 2 lớp an toàn:** Lớp vận chuyển dùng **mTLS (TLS 1.3)** bắt buộc với Cluster CA chung; ngay sau đó trên Stream 0 chạy thêm một **Application Handshake** trao đổi `version`, `node_id`, `cluster_id` và `epoch`. Bất kỳ node nào cấu hình nhầm cụm hoặc lệch phiên bản giao thức sẽ bị ngắt kết nối ngay lập tức.
- **Tách ranh giới bằng trait `Transport`:** Ngay lúc chọn QUIC, tôi đã biết cái giá phải trả là chi phí CPU mã hóa TLS ở user-space khi sau này chạy lên 100GbE. Vì vậy tôi chủ đích giữ kiến trúc hybrid trong đầu: dùng QUIC để chạy đúng logic phân tán nhanh nhất ở Chặng 2, và bọc sau một `Transport` trait gọn gàng để đến **Phần 9** có thể cắm thêm backend `ibverbs` RoCEv2 mà không phải đập đi viết lại tầng replication.

Một điểm kỹ thuật nhỏ cần nối ngay ở tầng này là hai vòng lặp bất đồng bộ khác nhau: tầng đĩa dùng `tokio-uring`, còn `quinn` chạy trên `tokio` chuẩn (`epoll`). Tôi nối hai bên qua kênh `tokio::sync::mpsc` truyền trực tiếp handle `Bytes` (đếm tham chiếu như `Arc`, clone cực rẻ) giữa vòng mạng và vòng đĩa.

## 2. Cú quay xe serialization: Từ chối `rkyv`, chọn `bincode`, rồi đảo ngược quyết định

Đây là một trong những pha "tự vả" đáng nhớ nhất của tôi trong Chặng 2.

Lúc mới thiết kế giao thức mạng, tôi **đã gạt `rkyv` ra ngoài** dù biết tiếng nó là zero-copy deserialization. Lý do khi đó nghe rất hợp lý trên lý thuyết: với dữ liệu nhận từ mạng (vốn không đáng tin), `rkyv` bắt buộc phải chạy bước kiểm tra con trỏ tương đối (`check_archived_root`) để tránh đọc vọt bộ nhớ hoặc truy cập lệch biên. Tôi lo bước duyệt kiểm tra đó sẽ tốn thời gian ngang ngửa hoặc hơn cả việc copy thẳng bằng `bincode`, lại khó đổi schema.

Vì cả cụm đều viết bằng Rust và đã chặn phiên bản ở bước bắt tay, tôi chọn **`bincode`** trước. Và ngay lập tức tôi dính liền hai cú sốc:

1. **Lỗi im lặng khiến replication treo cứng:** Bên Primary gọi `bincode::serialize` chuẩn, còn bên Secondary lại dùng `DefaultOptions::new().with_limit(len).allow_trailing_bytes().deserialize(...)` với đúng chiều dài byte `len` vừa đọc trên mạng. Thay vì báo lỗi giải mã, giới hạn `with_limit` chặt đó làm `bincode` trả về một gói `AppendEntries` hợp lệ nhưng **mảng entries rỗng (`count = 0`)**. Primary lặp vô tận chờ quorum tiến lên, còn Secondary log bình thản là đã nhận thành công 0 bản ghi. Mãi đến khi tôi in raw hex dump của gói tin trên đường dây (hơn 40 KiB dữ liệu đầy đủ), tôi mới ngừng nghi oan tầng mạng và bắt sống lỗi lệch cấu hình deserializer.
2. **Thực tế đo đạc và tương lai của thư viện:** Không lâu sau, tôi phát hiện nhánh `bincode` 1.x đã ngừng phát triển, đồng thời profiling cho thấy chi phí cấp phát bộ nhớ và copy khi giải mã trên mỗi gói ghi 4 KiB ngốn CPU rõ rệt. Nhìn lại giả định ban đầu về "dữ liệu mạng không đáng tin": mọi kết nối giữa các OSD đều đã đi qua đường hầm mTLS nội bộ xác thực chứng chỉ hai chiều và bắt tay đúng `cluster_id`.

Tôi quyết định quay xe, chuyển toàn bộ đường dữ liệu từ `bincode` sang **`rkyv` zero-copy**. Kết quả trên cùng bộ benchmark sơ khai lúc đó là một cú nhảy tức thì: tốc độ ghi ngẫu nhiên 4 KiB **tăng 56% IOPS** (từ `1.629` lên `2.546` IOPS) chỉ nhờ cắt bỏ cấp phát bộ nhớ trên từng gói tin.

## 3. Đường ống WAL-First Parallel Replication (và hai lỗ hổng an toàn phải vá ngay)

Câu hỏi kiến trúc lớn nhất ở Chặng 2: **có nên đẩy thẳng dữ liệu block qua OpenRaft không?**

Tôi quyết định tách đôi theo đúng bài học từ Ceph và Vitastor:

- **Control Plane** (Cluster Map, danh sách OSD, bầu chọn phân công PG) giao cho **OpenRaft** (sẽ mổ xẻ ở Phần 6).
- **Data Plane** (ghi/đọc hàng trăm nghìn IOPS) tự viết đường ống **Primary-Secondary WAL-first** để toàn quyền kiểm soát batching, kiểm soát áp lực (backpressure) và đường đi từ WAL ra socket.

![Đường ống WAL-First Parallel Quorum Replication cho RF=3 với min_size=2](wal-first-replication.svg)

Với cấu hình phổ biến `RF=3` và ngưỡng quorum `min_size=2`, một lệnh ghi đi qua 4 bước:

1. Primary ghi nối `WriteOp` vào WAL cục bộ và `fsync` (xong bản sao đầu tiên, `acks = 1`).
2. Primary gom lô `AppendEntries` (chứa `term`, `prev_log_index`, `prev_log_term`, danh sách bản ghi WAL và `primary_commit`) rồi phát song song tới cả hai Secondary trên Data Stream.
3. Mỗi Secondary kiểm tra khớp log, ghi xuống WAL cục bộ, `fsync` và gửi lại `ApplyAck` mang `last_persisted_index`.
4. Ngay khi `acks >= min_size` (Primary + Secondary nhanh hơn, tức 2/3 bản sao đã xuống đĩa an toàn), Primary trả `OK` về client luôn. Secondary thứ ba (nếu đang dính tail latency của NVMe hoặc mạng) hoàn tất bất đồng bộ phía sau mà không kéo chậm độ trễ nhìn thấy từ client.

Nhìn sơ đồ thì rất gọn, nhưng ngay sau bản chạy thử đầu tiên, tôi phát hiện hai lỗ hổng an toàn cực nghiêm trọng:

### Lỗ hổng 1: "Phantom Log" khi chỉ kiểm tra `prev_log_index`
Bản đầu tiên của tôi bên Secondary chỉ kiểm tra đúng một câu: *"Tôi đã có bản ghi ở vị trí `prev_log_index` chưa?"*. Điều đó **hoàn toàn mất an toàn**.

Hãy tưởng tượng Leader A ở `Term 1` ghi bản ghi số 5 sang Follower rồi chết. Cụm bầu Leader B ở `Term 2` (không có bản ghi 5 cũ) và ghi một bản ghi số 5 khác mang `Term 2`. Khi Leader A sống lại chưa kịp biết mình đã hết nhiệm kỳ, nó gửi `AppendEntries` với `prev_log_index = 5`. Nếu Follower chỉ hỏi "có index 5 chưa?" rồi gật đầu, nó sẽ nối lịch sử cũ của `Term 1` vào sau dữ liệu hợp lệ của `Term 2`, tạo thành một bản log lai tạp hỏng hoàn toàn.

Cách vá duy nhất đúng chuẩn Raft: đưa trường `term` vào thẳng header của mỗi bản ghi WAL và buộc Secondary kiểm tra **cả cặp `(prev_log_index, prev_log_term)`**. Nếu lệch term ở cùng một index, từ chối thẳng, cắt bỏ đoạn nhánh xung đột và để Primary lùi `next_index` cho đến khi tìm ra tổ tiên chung.

### Lỗ hổng 2: Replay không idempotent sau khi khởi động lại
Khi mới ghép WAL với `redb`, lúc node khởi động lại có hai vấn đề: bộ đếm `next_id` của WAL có nguy cơ bị reset gây trùng ID, và nếu không nhớ mình đã áp tới bản ghi WAL nào vào `redb`, node buộc phải replay lại từ đầu (rất chậm và dễ áp lặp).

Giải pháp rất gọn nhưng dứt điểm:

- Lưu bền vững `next_id` vào **WAL Superblock** mỗi khi `sync()`.
- Lưu **`last_applied_index`** vào một bảng hệ thống trong **`redb` và cập nhật nó trong cùng một `WriteTransaction` ACID với `ObjectMetadata`**.
- Lúc khởi động lại, `LocalObjectStore` chỉ cần đọc từ `last_applied_index + 1` trở đi. Vừa bỏ qua được hàng triệu bản ghi cũ đã xuống đĩa, vừa đảm bảo nếu sập đúng khe giữa WAL và metadata thì chỉ bản ghi dở dang duy nhất đó được chạy bù.

## 4. Ba lỗi deadlock phân tán đầu tiên dạy tôi cách suy nghĩ lại

Không có gì làm bạn tỉnh táo nhanh bằng việc bật `RF=3` lần đầu và xem cụm tự khóa chết mình trước mặt. Đây là 3 lỗi deadlock/treo cụm thật sự đã đập thẳng vào mặt tôi ngay trong tháng đầu phân tán hóa:

![Ba lỗi deadlock phân tán đầu tiên: giữ lock qua await, xóa QUIC flush và return Ok nuốt lỗi WAL ID](distributed-deadlocks.svg)

### Deadlock 1: Giữ `RwLock` xuyên qua lệnh `.await` mạng (treo AB-BA lúc peering)
Hôm 18/12/2025, chạy script đẩy dữ liệu thử, lần đầu báo PG đang `Creating`, đến lần thứ hai thì client treo vĩnh viễn không bao giờ trả về.

Truy dấu log mới thấy một vòng khóa chết kinh điển giữa hai node:

- Vòng lặp `tick()` của **OSD 1** lấy **Write Lock** trên trạng thái PG, rồi trong lúc *vẫn đang ôm chặt khóa đó*, nó gọi RPC mạng sang **OSD 2** để hỏi log peering.
- Cùng thời điểm, vòng `tick()` của **OSD 2** cũng đang giữ **Write Lock** trên bản sao cục bộ của đúng PG đó. Khi yêu cầu RPC từ OSD 1 bay tới, handler xử lý bên OSD 2 cần lấy **Read Lock** để đọc log nên đứng chờ `tick()` của chính nó, trong khi hai bên cứ ôm khóa chờ nhau mãi mãi.

Từ hôm đó tôi đóng đinh một kỷ luật bất di bất dịch trong toàn bộ codebase: **mẫu Snapshot -> Unlock -> I/O -> Relock**. Không bao giờ được giữ lock trạng thái băng qua một lệnh `.await` mạng hay đĩa:

```rust
// Sai: ôm Write Lock xuyên qua network .await -> AB-BA deadlock
// {
//     let mut pg = pg_lock.write().await;
//     for peer in pg.peers() {
//         client.query_log(peer).await?;
//     }
// }

// Đúng: Snapshot ngắn -> Nhả lock -> Chạy I/O tự do -> Khóa lại để cập nhật
let peers = {
    let pg = pg_lock.read().await;
    pg.peers().to_vec()
};

let mut responses = Vec::with_capacity(peers.len());
for peer in peers {
    responses.push(client.query_log(peer).await?);
}

{
    let mut pg = pg_lock.write().await;
    pg.apply_peering_responses(responses);
}
```

### Deadlock 2: Cú "tối ưu" tự tay giết liveness của QUIC
Trong một đợt ham tối ưu băng thông, tôi xóa lời gọi `send.flush().await?` ngay sau `send.write_all()` trên luồng QUIC với suy nghĩ để `quinn` tự gom gói đỡ tốn RTT.

Hậu quả: toàn bộ 32 PG đứng im mãi mãi ở trạng thái `Creating`. Hóa ra các khung nhỏ như `Heartbeat` hay lô `AppendEntries` đầu tiên bị giữ lại nằm chờ trong buffer cục bộ của `quinn` chưa hề rời khỏi máy, trong khi Primary lại chuyển sang đứng chờ `recv.read_exact()` để nhận `ApplyAck` cho một gói tin... chưa từng được gửi đi.

Khôi phục lại `send.flush().await?` ngay sau mỗi khung dữ liệu giúp tất cả 32 PG lập tức chuyển sang `Active+Clean`. Một bài học đắt giá: mọi thủ thuật tối ưu hiệu năng nào vi phạm tính sống (liveness) của giao thức đều chỉ là một quả bom deadlock hẹn giờ.

### Deadlock 3: Dòng `return Ok(eid)` "tử tế" che giấu lỗi lệch WAL ID (0 IOPS, 130% CPU)
Đầu tháng 1/2026, khi đưa cụm nhiều PG lên chạy benchmark ghi liên tục, 58 lệnh đầu bay rất mượt rồi đột ngột **IOPS tụt về đúng 0** ở mốc `5.8%`, còn các tiến trình OSD ăn `106-133%` CPU quay cuồng không dừng.

Mở log ra mới tá hỏa: Primary đang cố gửi WAL ID `72..100`, còn Secondary đã vọt tới ID `4008`! Vì sao lỗi lệch tới gần 4.000 ID như vậy mà hệ thống không crash từ lâu?

Thủ phạm nằm ở đúng một dòng phòng vệ tôi viết trước đó để xử lý gói trùng: khi thấy `eid < current_id`, tôi chỉ in một dòng `WARN` rồi... **`return Ok(eid)`** để bỏ qua trong im lặng! Kết quả là Secondary âm thầm nuốt hết mọi bản ghi Primary gửi tới, Primary không bao giờ thấy quorum tiến lên nên quay vòng retry ở tốc độ 130% CPU.

Chỉ cần đổi đúng một dòng đó từ `return Ok(eid)` thành **fail loudly (`return Err(...)`)**, lỗi rò rỉ/dùng chung trạng thái đếm ID giữa các PG lập tức lộ nguyên hình. Cùng đợt ổn định đó, tôi cũng bắt thêm một lỗi split-brain cục bộ rất ngớ ngẩn: khi bản đồ cụm thay đổi và đẩy một Primary cũ ra khỏi tập `acting_set`, tôi đã tắt hết vòng replication peer của nó nhưng lại **quên đổi `role` từ `Leader` về `Follower`**, khiến cả Primary cũ lẫn Primary mới đều tự chạy recovery tick và khóa PG kẹt vĩnh viễn ở trạng thái `Degraded`.

## Tiếp theo ở Phần 6

Khi đường ống Data Plane đã đi được dữ liệu qua QUIC + `rkyv`, giữ được cặp `(prev_log_index, prev_log_term)` và dọn sạch 3 cái bẫy deadlock đầu tiên, cụm OSD cuối cùng cũng chạy được ghi nhân bản `RF=3` ổn định.

Nhưng vẫn còn một nửa bộ não đang thiếu: **ai là người quyết định OSD nào làm Primary, ai phát hiện một node vừa sập sau 4 giây, và ai tăng `epoch` bản đồ cụm mà không tạo ra hai ông vua cùng lúc?**

Ở **Phần 6**, tôi bắt tay dựng **Control Plane với OpenRaft nhúng + `redb`**, và đụng thẳng sự cố bão bầu chọn (election storm) buộc tôi phải tách đôi tiến trình MON khỏi MGR.
