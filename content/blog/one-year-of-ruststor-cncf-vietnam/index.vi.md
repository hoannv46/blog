+++
title = "Đúng 1 năm sau commit đầu tiên: Một buổi sáng ở CNCF Ho Chi Minh và những bài học đọng lại"
date = 2026-12-13
description = "Ngày 12/12/2025 tôi đẩy commit đầu tiên trong căn phòng quen thuộc. Đúng 365 ngày sau, sáng 12/12/2026, tôi đứng trước cộng đồng tại CNCF Ho Chi Minh. Bài viết này không nói nhiều về thông số, mà ghi lại cảm xúc và những bài học thật nhất sau năm đầu tiên."

[taxonomies]
tags = ["reflection", "lessons-learned", "cncf", "storage", "rust"]

[extra]
toc = true
social_media_card = "cncf-hcm-meetup-4.jpg"
+++

Sáng hôm qua, ngày 12/12/2026, tôi bước lên chia sẻ ở **CNCF Cloud Native Ho Chi Minh Meetup #4** (đồng tổ chức cùng **OpenInfra User Group Vietnam** tại LUMI HUB / Cloud Thinker).

Thật ra đến tận đầu tuần, lúc ngồi soạn lại slide và mở lịch sử git ra xem cho chắc ngày tháng, tôi mới khựng lại mất vài giây. Dòng commit đầu tiên của RustStor ghi đúng ngày **12/12/2025**. Không sớm hơn một ngày, cũng không muộn hơn một ngày. Tròn đúng 365 ngày kể từ buổi tối tôi gõ những dòng code thử nghiệm đầu tiên cho đến lúc cầm micro đứng trước anh em làm hạ tầng ở TP.HCM.

Tôi không phải người hay tin vào sự trùng hợp, nhưng khoảnh khắc nhìn thấy hai mốc ngày đó đặt cạnh nhau, cảm giác trong lòng rất lạ. Vừa hồi hộp, vừa nhẹ nhõm, vừa thấy cả một năm dài vừa qua như tua chậm lại trước mắt.

![Chương trình CNCF Cloud Native Ho Chi Minh Meetup #4 ngày 12/12/2026](cncf-hcm-meetup-4.jpg)

## Một năm làm việc trong im lặng

Phần lớn thời gian của 365 ngày vừa qua trôi qua rất lặng lẽ. Không có một nhóm đông người họp hành mỗi sáng, không có lộ trình truyền thông, chỉ có tôi, mấy chiếc máy chủ ồn ào, hàng đống log chạy kín màn hình và rất nhiều câu hỏi tự đặt ra rồi tự trả lời.

Có những ngày rất vui, khi một ý tưởng tưởng như điên rồ cuối cùng cũng chạy trơn tru từ đầu đến cuối. Nhưng nói thật, số ngày hoài nghi bản thân còn nhiều hơn thế. Đã không ít lần ngồi trước màn hình lúc nửa đêm, nhìn một lỗi treo hệ thống tìm ba ngày không ra nguyên nhân, tôi tự hỏi mình đang làm cái quái gì vậy. Người ta có cả đội ngũ hàng chục kỹ sư làm hàng chục năm, còn mình ngồi đây một mình xoay xở từng dòng code, liệu có đang lãng phí thời gian vào một thứ chẳng đi đến đâu không.

Cảm giác cô đơn khi làm kỹ thuật sâu một mình là thứ rất thật. Khi gặp bug khó, không có ai ngồi cạnh để cùng nhìn màn hình hay chỉ ra một giả định sai hiển nhiên. Khi vượt qua được một cột mốc quan trọng, cũng chẳng có ai để quay sang đập tay. Mọi thứ cứ nối tiếp nhau trong im lặng như vậy suốt gần trọn một năm.

![Hành trình 365 ngày từ dòng commit đầu tiên 12/12/2025 đến sân khấu CNCF Ho Chi Minh 12/12/2026](one-year-timeline.svg)

## Cảm giác khi bước ra khỏi màn hình terminal

Trước giờ lên sân khấu sáng hôm qua, tôi lo nhiều hơn là tự tin. Lo nhất không phải là nói vấp hay quên slide, mà là sợ câu chuyện của mình quá hẹp, quá khô khan, hoặc người nghe sẽ thấy đây chỉ là một bài kể lể về dự án cá nhân.

Nhưng điều làm tôi bất ngờ và vui nhất trong cả buổi sáng lại nằm ở cách mọi người phản ứng. Khi tôi lướt nhanh qua các phần tổng quan, khán phòng khá yên ắng. Chỉ đến lúc tôi bắt đầu kể thật về những cú vấp: lúc hệ thống tự đánh nhau vì bầu chọn liên tục, lúc nâng cấp phần cứng xịn lên mà chạy còn chậm hơn trước vì một dòng code chờ vô tình, hay lúc phải thừa nhận thiết kế cũ không gánh nổi bài toán mới và buộc phải tách hướng đi, lúc đó ánh mắt bên dưới mới thật sự sáng lên.

Đến phần hỏi đáp và giờ giải lao, nhiều anh em ở lại nói chuyện lâu hơn dự kiến. Có người hỏi rất thẳng về những điểm yếu, có người chia sẻ nỗi đau họ đang gặp mỗi ngày khi vận hành hạ tầng, có người hoài nghi và chất vấn ngược lại lựa chọn của tôi. Lạ là thay vì thấy áp lực, tôi lại thấy nhẹ người. Sau cả một năm chỉ nói chuyện với compiler và terminal, được nghe những câu hỏi sắc và thẳng thắn từ những người làm nghề thật sự mang lại một nguồn năng lượng rất khác.

## Năm bài học tôi mang về sau 365 ngày

Nếu bỏ hết tên công nghệ, kiến trúc hay thông số sang một bên, đây là 5 điều lớn nhất mà một năm vừa qua dạy cho tôi.

### 1. Khiêm tốn trước thực tế, đừng tin vào cảm tính của mình
Càng làm lâu, tôi càng dễ rơi vào bẫy chủ quan: nghĩ rằng mình hiểu rõ máy tính sẽ chạy thế nào nên đoán nguyên nhân thay vì đo. Năm vừa rồi tôi bị thực tế vả cho vài lần nhớ đời. Có những lúc tưởng nút thắt nằm ở chỗ cực kỳ phức tạp, cuối cùng mở trace ra mới thấy lỗi đến từ một dòng code rất ngớ ngẩn mà chính mình viết ra và bỏ qua. Bài học rút ra rất đơn giản: trong kỹ thuật, trực giác chỉ dùng để đặt giả thuyết, không bao giờ dùng để kết luận.

### 2. Sự hoài nghi của người khác là món quà, miễn là mình đủ bình tĩnh để nghe
Gần đây khi bắt đầu chia sẻ những gì mình làm ra cộng đồng, cả trên mạng lẫn trực tiếp hôm qua, tôi nhận được đủ mọi phản hồi. Có lời động viên, nhưng cũng có những góp ý rất gắt, thậm chí có người từ chối thẳng vì không tin tưởng dự án do một người làm. Lúc mới đọc hoặc mới nghe, phản xạ tự nhiên của cái tôi là muốn giải thích, muốn chứng minh mình đúng. Nhưng khi ngồi xuống đọc kỹ lại từng ý một, gần như lần nào những lời chê thẳng thắn nhất cũng chỉ đúng vào lỗ hổng lớn nhất mà tôi đang tự bỏ qua. Đi một mình giúp bạn đi nhanh, nhưng chỉ khi dám đưa việc mình làm ra trước sự soi xét của người khác, bạn mới nhìn thấy điểm mù của chính mình.

### 3. Đừng tự lừa mình bằng những bài kiểm tra "dễ tính"
Có những giai đoạn tôi rất hài lòng khi thấy toàn bộ test xanh rì. Cho đến khi thử giật nguồn đột ngột, cắt mạng thật, hoặc cho chạy liên tục nhiều ngày liền, mọi thứ mới vỡ tung ra. Cảm giác nhìn đứa con tinh thần của mình sụp đổ trong môi trường giả lập sự cố không dễ chịu chút nào, nhưng nó đỡ đau hơn gấp trăm lần so với việc để lỗi đó nằm im trong đầu và tự ru ngủ mình rằng hệ thống đã ổn. Tôi học được cách thấy mừng mỗi khi tái hiện được một lỗi khó, vì lỗi tìm thấy hôm nay là một đêm mất ngủ bớt đi sau này.

### 4. Dám thừa nhận sai hướng sớm hơn là cố đấm ăn xôi
Nửa đầu năm, tôi từng có tâm lý tiếc công: đã viết hàng nghìn dòng code theo một hướng rồi thì cố vá thêm để nó làm luôn việc khác. Kết quả là càng vá càng nặng nề, mỗi lần sửa chỗ này lại hỏng chỗ kia. Chỉ đến khi chấp nhận bỏ bớt cái tôi, thừa nhận hai bài toán khác nhau không thể nhồi chung vào một khuôn mẫu, mọi thứ mới thoáng trở lại. Công sức viết ra đoạn code bỏ đi đó không hề uổng phí; nó là học phí bắt buộc để tôi hiểu vì sao cách cũ không ổn.

### 5. Không cần chờ hoàn hảo mới dám chia sẻ
Nếu tôi đợi đến ngày mọi thứ hoàn chỉnh, không còn lỗi vặt, tài liệu đầy đủ từ A đến Z mới dám nhận lời lên sân khấu hay viết blog, chắc chắn hôm qua tôi vẫn đang ngồi ở nhà. Chia sẻ khi mình vẫn còn đang làm, vẫn còn nhiều thứ dang dở và dám nói thẳng phần nào chưa tốt lại hóa ra là cách học nhanh nhất. Người nghe không tìm một người biết tuốt; họ trân trọng một người dám kể thật những gì mình đã đi qua.

## Khép lại năm thứ nhất

Bước xuống khỏi sân khấu trưa hôm qua, cảm giác lớn nhất trong tôi không phải là tự hào vì đã hoàn thành một điều gì đó to tát, mà giống như vừa khép lại chương mở đầu của một cuốn sách rất dài.

Năm thứ nhất là năm tôi tự chứng minh với bản thân rằng mình đủ lì để đi qua những đoạn khó nhất mà không bỏ cuộc giữa chừng. Năm thứ hai sẽ là một bài toán khác hẳn: bớt nói về ý tưởng trên slide, làm cho mọi thứ dễ tiếp cận hơn để người khác có thể tự tay thử nghiệm, tiếp tục sửa những thiếu sót mà cộng đồng đã chỉ ra, và kiên nhẫn ghi chép lại hành trình này thật chậm, thật trung thực trong [chuỗi bài viết trên blog](@/blog/building-ruststor-from-scratch/_index.vi.md).

Cảm ơn ban tổ chức **CNCF Cloud Native Ho Chi Minh**, **OpenInfra User Group Vietnam** và **Cloud Thinker** đã cho tôi một cột mốc kỷ niệm 1 năm thật khó quên. Và cảm ơn tất cả anh em đã ngồi lắng nghe, đặt câu hỏi và ở lại trò chuyện cùng tôi sáng hôm qua. Hẹn gặp lại ở những chặng đường tiếp theo.
