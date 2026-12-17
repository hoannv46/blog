+++
title = "Phần 6: Control Plane với OpenRaft nhúng + redb, điểm mù failure detector và sự cố bão bầu chọn buộc tách MON khỏi MGR"
date = 2026-12-17
weight = 6
description = "Lý do chọn OpenRaft nhúng + redb thay vì etcd ngoài hay tự viết Paxos, ranh giới Hard State vs Soft State, lỗ hổng khiến 6 OSD chết vẫn hiện Up sau khi mất Leader, và bão bầu chọn buộc phải tách MON khỏi MGR."

[taxonomies]
tags = ["rust", "storage", "openraft", "raft", "distributed-systems", "ruststor"]

[extra]
toc = true
+++

Kết thúc [Phần 5](@/blog/building-ruststor-from-scratch/part-05-quic-rkyv-replication-deadlocks/index.vi.md), đường dữ liệu (Data Plane) đã có thể đẩy các lệnh ghi nhân bản `RF=3` qua QUIC + `rkyv` và sống sót qua 3 cái bẫy deadlock đầu tiên.

Nhưng cụm lúc đó vẫn còn một khoảng trống rất lớn: **ai là nguồn chân lý duy nhất nắm bản đồ cụm (`ClusterMap`)?** Ai quyết định OSD nào vừa chết, ai tăng số `epoch` tuần tự mà không xảy ra cảnh hai node tự nhận quyền điều phối, và khi một node chết đi làm sao các OSD còn lại biết để tự peering lại?

Đó là bài toán của **Control Plane (Monitor)**, nơi tôi chọn nhúng thẳng **OpenRaft + `redb`** vào Rust, rồi sau đó nhận về hai cú va thực chiến nhớ đời: một điểm mù của bộ phát hiện lỗi khi đổi Leader, và những cơn bão bầu chọn buộc tôi phải tách đôi MON khỏi MGR.

## 1. Chọn bộ máy đồng thuận: Vì sao chọn OpenRaft nhúng + `redb` thay vì `etcd` hay Paxos

Đặt 3 lựa chọn phổ biến nhất trong ngành storage lên bàn:

- **Tự viết Multi-Paxos (kiểu Ceph):** Đã chứng minh độ bền nhiều năm, nhưng tự thiết kế và bảo trì Multi-Paxos một mình là tự chuốc rủi ro khổng lồ. Chỉ một sai sót nhỏ ở bước chọn lịch sử chuẩn cũng đủ gây hỏng bản đồ cụm.
- **Dùng `etcd` ngoài (kiểu Vitastor / Kubernetes):** Chạy ổn định và triển khai nhanh lúc đầu, nhưng đi kèm hai cái giá tôi không muốn trả:
  1. Người vận hành phải nuôi thêm **một cụm Go + `bbolt` HA riêng biệt** (quản lý thêm chứng chỉ, defrag định kỳ, giới hạn dung lượng DB và thêm một miền lỗi độc lập).
  2. `etcd` là kho Key-Value byte thuần túy. Mọi phép biến đổi phức tạp trên `ClusterMap` đều phải ép thành vòng lặp Compare-And-Swap (CAS) qua mạng thay vì chạy logic định kiểu chặt trực tiếp.
- **Nhúng `OpenRaft` + `redb` (Lựa chọn của tôi):**
  1. **Thuần Rust, một hệ sinh thái duy nhất:** Tận dụng luôn `redb` đã kiểm chứng ở Phần 4 làm nơi lưu Raft log và snapshot state machine, không kéo thêm C++ RocksDB hay binary Go bên ngoài.
  2. **State Machine là struct Rust thật:** Toàn bộ `ClusterMap` (phân cấp 2 tầng `Host -> OSD` để đảm bảo các bản sao luôn nằm trên các máy vật lý khác nhau, kèm `Pool`, `epoch`) nằm thẳng trong bộ nhớ state machine của OpenRaft. Các lệnh như `RegisterOsd`, `MarkOsdDown`, `UpdatePool` được áp dụng nguyên tử và kiểm tra chặt ngay bằng hệ thống kiểu của Rust.
  3. **Tách tính sẵn sàng giữa Control Plane (CP) và Data Plane:** Cụm Monitor 3 hoặc 5 node là hệ thống CP nghiêm ngặt: nếu đang bầu Leader mới trong 1-3 giây, các lệnh quản trị tạm dừng; nhưng **Client và OSD đều giữ bản cache `ClusterMap`** nên I/O đọc/ghi trên cụm vẫn chạy tiếp không bị cắt đứt. Nếu Client lỡ gửi ghi bằng `epoch` cũ, OSD chỉ việc từ chối với mã `E_STALE_MAP` kèm số `epoch` mới để Client tự cập nhật.

## 2. Phân tách Hard State vs. Soft State và lý do chọn Stateful PG

Một sai lầm rất dễ mắc khi mới dùng Raft là ném mọi thứ vào Raft log. Nếu hàng chục OSD gửi heartbeat và thống kê IOPS mỗi 2-3 giây mà gói nào cũng đi qua đồng thuận Raft + `fsync` xuống đĩa, Monitor sẽ sập rất nhanh.

Tôi chia ranh giới cực kỳ rạch ròi giữa hai loại trạng thái:

![Kiến trúc Control Plane: Phân tách Hard State trong redb/OpenRaft và Soft State trên RAM giữa 3 Monitor, OSD và Smart Client](control-plane-hard-vs-soft-state.svg)

- **Hard State (Đi qua OpenRaft + lưu bền vững trong `redb`):** Cấu trúc `ClusterMap` (`epoch`, `hosts`, `osds`, `pools`) và các sự kiện đổi trạng thái thực sự (`Up -> Down`, thêm/xóa pool, thay đổi cấu hình cụm).
- **Soft State (Chỉ giữ trên RAM của Leader, không ghi vào Raft):** Bản đồ thời điểm heartbeat gần nhất (`last_heartbeat`) của từng OSD và bảng tổng hợp trạng thái PG (`PGStats`) mà các OSD gửi lên định kỳ.

Ở phía Data Plane, tôi cũng chọn thiết kế **Stateful PG (giống Ceph)** thay vì shard hoàn toàn stateless: mỗi PG giữ riêng `epoch`, trạng thái (`Creating -> Peering -> Active+Clean / Degraded / Recovering -> Down`) và nhật ký thao tác (`log_tail..log_head`). Monitor chỉ đóng vai trò người quan sát tổng hợp `PGMap` và phát `epoch` chuẩn, còn bản thân Primary OSD tự điều phối peering ngang hàng với các Secondary. Khi một máy chủ rớt mạng 5 phút rồi quay lại, OSD chỉ cần so hai con số `epoch` và `log_head` để bơm bù đúng các lệnh ghi bị lỡ mà không phải quét lại cả ổ NVMe và không làm nghẽn Monitor.

Thiết kế phân tách Hard State / Soft State đó chạy cực nhẹ, **nhưng lại giấu sẵn một cái bẫy rất tinh vi** mà chỉ đến khi giật nguồn máy chủ thật tôi mới nhìn thấy.

## 3. Điểm mù của Failure Detector khi Raft Leader chết chung với OSD

Một hôm chạy bài kiểm thử tắt đột ngột nguyên một máy chủ vật lý (Node 4), tình huống trùng hợp xảy ra: **Node 4 vừa chứa 6 OSD, vừa đang chạy đúng Monitor Leader của cụm Raft**.

Mọi thứ ở tầng OpenRaft diễn ra đẹp như sách giáo khoa: sau chưa đầy 1 giây, Monitor trên Node 2 phát hiện mất Leader, bầu cử xong và nhận quorum lên làm Leader mới.

Thế nhưng nhìn trạng thái cụm sau 10 phút, rồi hơn **80 phút** sau đó (vượt xa ngưỡng heartbeat timeout 60 giây), tôi thấy một cảnh tượng kỳ quặc:

- `osd`: vẫn báo **toàn bộ 22/22 OSD đều đang `Up`** (dù 6 OSD trên Node 4 đã tắt điện từ lâu!).
- Hàng trăm PG có Primary nằm trên 6 OSD chết đó đứng kẹt vĩnh viễn ở trạng thái `creating/missing`, hoàn toàn không chuyển sang `Degraded` và không tự bầu Primary mới để recovery.

![Điểm mù của Failure Detector khi soft-state heartbeats bị rỗng sau đổi Leader và cách sửa bằng Heartbeat Seeding](failure-detector-blind-spot.svg)

Truy ngược vào vòng lặp kiểm tra timeout của Monitor, nguyên nhân khiến tôi vừa cười vừa toát mồ hôi:

1. Vì bảng `heartbeats` là **Soft State trên RAM**, ngay khi Node 2 lên làm Leader mới, bảng `heartbeats` trên Node 2 bắt đầu từ trạng thái **rỗng (`{}`)**.
2. Trong vòng 2 giây, 16 OSD còn sống trên Node 1-3 gửi heartbeat lên và được ghi vào bảng `heartbeats`.
3. Còn 6 OSD đã tắt điện trên Node 4 **không bao giờ gửi heartbeat**, nên chúng **không hề có entry nào trong bảng `heartbeats`**.
4. Mà vòng lặp phát hiện chết lại duyệt đúng kiểu: `for entry in heartbeats.iter() { if elapsed > timeout { mark_down() } }`! Vì không có trong map, 6 OSD chết trở thành **vô hình vĩnh viễn** trước bộ phát hiện lỗi!

Cách sửa cực gọn nhưng trở thành một quy tắc thiết kế tôi không bao giờ quên: **Heartbeat Seeding ngay khoảnh khắc chuyển vai `Follower -> Leader`**:

```rust
// Mỗi khi Monitor vừa chuyển từ Follower lên Leader,
// nạp baseline từ Hard State (ClusterMap) vào Soft State (heartbeats)
if !was_leader {
    was_leader = true;
    let map = state_machine.get_cluster_map();
    for (osd_id, osd) in &map.osds {
        if osd.state == OsdState::Up && !heartbeats.contains_key(osd_id) {
            heartbeats.insert(*osd_id, OsdHeartbeat::seeded_at(now));
        }
    }
}
```

Với 10 dòng code đó: 16 OSD còn sống ghi đè mốc `now` chỉ sau 2 giây bằng heartbeat thật, còn 6 OSD chết im lặng sẽ chạm đúng ngưỡng timeout tối đa và tự động bị đánh dấu `Down`, kích hoạt re-peering và hồi phục dữ liệu hoàn toàn tự động.

Bài học rút ra rất rõ: **mọi cơ chế phát hiện lỗi dựa trên sự vắng mặt (absence-based detection) chạy trên Soft State đều phải được gieo hạt (seed) từ Hard State ngay sau failover.**

*(Ngoài ra, trong các đợt test `kill -9` toàn cụm OSD, tôi cũng gặp thêm một lỗi Soft State anh em khác: khi OSD khởi động lại quá nhanh, Monitor cập nhật OSD về `Up` nhưng quên xóa trạng thái `active+clean` cũ của tiến trình trước trong `PGStats`, làm kịch bản kiểm thử tưởng nhầm cụm đã hội tụ xong trong khi OSD thực chất còn đang replay WAL. Chuyển trạng thái PG liên quan về `Peering` ngay khi OSD đăng ký lại, kết hợp song song hóa bước replay WAL lúc khởi động đã dứt điểm hoàn toàn lỗi báo ảo đó.)*

## 4. Cú sập từ kiến trúc Monitor nguyên khối và lý do buộc tách MON khỏi MGR

Giai đoạn đầu, tôi rất thích sự gọn gàng của **một daemon Monitor duy nhất**. Vì thấy tiện, mỗi khi có thêm tính năng vận hành mới, tôi lại nhét tiếp nó vào trong cùng tiến trình Monitor đó:

- OpenRaft consensus + `redb` + `ClusterMap`
- Bộ phát hiện OSD sống/chết
- **Smart PG Balancer** (tính toán di chuyển PG để cân bằng dung lượng và tải)
- **Prometheus HTTP Exporter** (mở cổng HTTP serialize hàng nghìn chuỗi metrics text mỗi lần scrape)
- Bộ điều chỉnh QoS động, bộ lập lịch Backup snapshot và bộ điều phối thu hồi rác (GC)

Mọi thứ chạy yên ổn trên cụm test nhỏ, cho đến khi tải và số lượng PG tăng lên. **Các cơn bão bầu chọn (election storm) bắt đầu xuất hiện liên tục.**

![So sánh Monitor nguyên khối bị nghẽn Tokio gây bão bầu chọn OpenRaft và kiến trúc tách MON (Pure Quorum) khỏi MGR](mon-mgr-split-architecture.svg)

Nguyên nhân nằm thẳng ở xung đột bản chất giữa hai loại công việc chạy chung một **Tokio runtime**:

- OpenRaft được cấu hình nhịp tim khá chặt (`heartbeat_interval = 200ms`, `election_timeout = 500-800ms`) để phát hiện mất Leader nhanh.
- Trong khi đó, mỗi khi Smart Balancer chạy vòng quét tính toán hàng loạt PG, hoặc Prometheus quét lượng lớn telemetry và format chuỗi văn bản, các tác vụ CPU-bound / khóa đọc trên cùng runtime làm **trễ event loop vượt quá mốc 500ms**.
- Các Monitor Follower không nhận kịp heartbeat từ Leader, lập tức tưởng Leader đã chết và bắn `VoteRequest` bầu lại. Vòng xoáy bầu cử liên tục làm đóng băng Control Plane, OSD không lấy được `ClusterMap` mới và các thao tác quản trị treo cứng.

Lúc đó tôi mới thấm thía vì sao Ceph nhiều năm trước phải tốn công tách `ceph-mgr` ra khỏi `ceph-mon`. Tôi quyết định thực hiện cuộc tách tương tự, chia đôi hoàn toàn Control Plane thành hai tiến trình độc lập:

1. **MON (Pure Consensus Quorum Plane):**
   - Chỉ giữ đúng 3 việc cốt lõi: chạy OpenRaft + lưu log trong `redb`, làm nguồn chân lý `ClusterMap`, và tiếp nhận heartbeat sống/chết của OSD.
   - Không mở HTTP server, không chạy Smart Balancer, không format Prometheus metrics. Event loop luôn cực nhẹ để nhịp tim 200ms của Raft không bao giờ bị nghẽn.
2. **MGR (`rs-mgr`, Out-of-Quorum Management Plane):**
   - Chạy tách biệt hoàn toàn **bên ngoài Raft quorum**, giao tiếp với MON qua kênh gRPC điều khiển.
   - Gánh toàn bộ các tác vụ quản trị nặng: Prometheus Exporter, REST Admin API, Smart Balancer, Dynamic QoS, Backup Scheduler và GC Coordinator.
   - Điểm ăn tiền nhất: **nếu MGR có bị OOM, treo vì scrape quá tải hay restart nâng cấp, cụm MON quorum và đường I/O của khách hàng hoàn toàn không hề hấn gì.**

Sau khi tách sạch MON khỏi MGR, toàn bộ các cơn bão bầu chọn vô cớ biến mất hoàn toàn.

## Tiếp theo ở Phần 7

Với Control Plane đã đứng vững (OpenRaft + `redb` làm chân lý `ClusterMap`, điểm mù failure detector đã được vá bằng seeding, và MON chạy thuần đồng thuận tách khỏi MGR), cụm lưu trữ đã có đủ "bộ não".

Nhưng một mình Monitor và OSD nói chuyện với nhau vẫn chưa phục vụ được ứng dụng. Ở **Phần 7**, bài cuối của Chặng 2, tôi bước ra phía ngoài cụm: xây **Smart Client**, thuật toán định tuyến không trạng thái **Hierarchical Rendezvous Hashing (HRW) / CRUSH**, khái niệm **Pools**, công cụ quản trị **`rsadmin`** và những biểu đồ observability đầu tiên.
