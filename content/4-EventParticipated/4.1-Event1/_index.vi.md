---
title: "Event 1"
date: 2026-09-26
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Bài thu hoạch “Kick-off FCAJ Buildrathon 2026 – Season 01”

### Mục Đích Của Sự Kiện

- Khởi động chính thức chương trình **FCAJ Buildrathon 2026 – Season 01** với hành trình **6 tháng xây dựng sản phẩm Cloud / AI thực tế**.
- Giới thiệu cấu trúc lộ trình gồm **3 tháng đầu tự học nền tảng Cloud/AI** và **3 tháng sau ghép nhóm xây dựng sản phẩm thực tế có mentor hướng dẫn**.
- Định hướng vai trò Cloud Engineer trong kỷ nguyên Generative AI và tiêu chí đánh giá chất lượng báo cáo, worklog, blog và workshop.
- Kết nối sinh viên, các câu lạc bộ học thuật (như **AWS Student Builder Group HCMUTE**) và cộng đồng **Xóm Data** cùng đội ngũ FCAJ.

### Danh Sách Diễn Giả

- **Nguyễn Gia Hưng** - Head of Solutions Architect, AWS Vietnam
- **Phạm Văn Phóng** - FCAJ Program Admin
- **Lữ Hoàn Thiện** - Đội ngũ điều phối FCAJ

### Nội Dung Nổi Bật

#### Mô hình Buildrathon 6 tháng thay vì hackathon ngắn hạn
- Khác với các cuộc thi hackathon chỉ kéo dài 2–3 ngày để làm bản demo nhanh, **FCAJ Buildrathon 2026 – Season 01** tập trung rèn luyện chiều sâu kỹ thuật, kỷ luật tự học và hoàn thiện sản phẩm thực tế có thể chạy trên AWS.
- Giúp sinh viên chuyển từ việc học lý thuyết rời rạc sang xây dựng kiến trúc cloud hoàn chỉnh và hồ sơ năng lực (portfolio) thuyết phục.

#### Giai đoạn 1 (3 tháng đầu): Tự học nền tảng Cloud & AI
- Nắm vững các dịch vụ AWS cốt lõi (IAM, EC2, S3, CloudFront, VPC, API Gateway, Lambda, DynamoDB, CloudWatch) thông qua tài liệu và bài lab của **AWS Study Group**.
- Hình thành thói quen ghi chép **worklog hằng tuần**, viết **blog kỹ thuật** và xây dựng **workshop report** song ngữ Anh – Việt bằng Hugo.
- Đảm bảo tư duy bảo mật và kiểm soát chi phí trong phạm vi AWS Free Tier ngay từ đầu.

#### Giai đoạn 2 (3 tháng sau): Ghép nhóm xây dựng sản phẩm thực tế
- Hình thành các nhóm liên trường, cùng chọn bài toán thực tiễn và thiết kế giải pháp Cloud/AI có thể triển khai thực tế.
- Làm việc cùng đội ngũ **mentor FCAJ** để rà soát kiến trúc, tối ưu chi phí, kiểm thử bảo mật và trình bày sản phẩm cuối mùa.

#### Định hướng Cloud Engineer trong kỷ nguyên AI
- Chia sẻ góc nhìn từ anh **Nguyễn Gia Hưng** (*Head of Solutions Architect, AWS Vietnam*) về cách Cloud Engineer phát triển trong thời đại AI: không chỉ biết dùng dịch vụ cơ bản mà phải hiểu kiến trúc hệ thống, an toàn dữ liệu và khả năng vận hành thực tế.
- Chia sẻ từ anh **Phạm Văn Phóng** và anh **Lữ Hoàn Thiện** về quy định chương trình, cách theo dõi tiến độ và tận dụng tối đa sự hỗ trợ từ cộng đồng.

#### Giao lưu cộng đồng sinh viên & câu lạc bộ
- Kết nối trực tiếp giữa thành viên **FCAJ**, **AWS Student Builder Group HCMUTE** và cộng đồng **Xóm Data**.
- Chia sẻ kinh nghiệm học AWS, chuẩn bị đồ án, tìm đồng đội cùng định hướng Cloud & Data/AI.

#### Minh họa kiến trúc thực tế: Market Slack Bot
- **Luồng xử lý chính**: `Slack (requests) → Socket Mode (WebSocket) → Response gate (ambient posts) → Claude Code (print · JSON)` xử lý `mentions · DMs · active threads`.
- **Lớp ngữ cảnh & định hình**: Kết hợp `rules + SOUL + memory + message` với `SOUL.md` (`voice · scope`) và `Memory` (`thread context`).
- **Lập lịch tác vụ tự động**: `bot-schedule (planned turns) → Internal API (app-owned jobs) → Cron + database (memory · cron_jobs)`.

### Những Gì Học Được

#### Tư Duy Thiết Kế
- **Build-to-learn mindset**: Cách học Cloud nhanh và sâu nhất là xây dựng một sản phẩm thật, gặp lỗi thật và tự gỡ lỗi trên AWS.
- **Long-term consistency**: Giá trị thực sự đến từ sự bền bỉ suốt hành trình 6 tháng chứ không phải một bản demo chớp nhoáng 2–3 ngày.

#### Lộ Trình Học Tập & Kỹ Thuật
- Xác định rõ thứ tự ưu tiên học tập: AWS Core & bảo mật IAM → lưu trữ/CDN & mạng → Serverless/IaC → phân tích dữ liệu, giám sát và AI.
- Biết cách khai thác hệ sinh thái tài liệu của **AWS Study Group** và trình bày báo cáo khoa học qua **Hugo** song ngữ.

#### Kỹ Năng Phối Hợp & Kỷ Luật
- Tầm quan trọng của **kỷ luật ghi chép** (worklog, blog, tài liệu kiến trúc) để dễ nhìn lại tiến độ và làm việc nhóm hiệu quả ở giai đoạn 2.
- Chủ động kết nối với mentor và cộng đồng để tháo gỡ vướng mắc kịp thời.

### Ứng Dụng Vào Công Việc

- **Bám sát lộ trình 12 tuần (01/10 – 18/12/2026)**: Hoàn thành đầy đủ kiến thức từ nền tảng (IAM, EC2, S3, CloudFront OAC, VPC) đến Serverless IaC (AWS SAM), Cognito/OAuth 2.0 PKCE, SQS/Firehose/Glue/Athena và CloudWatch/SNS/Budgets.
- **Áp dụng vào sản phẩm thực tế Zombie Slayer**: Xây dựng trọn gói backend 16 dịch vụ AWS (`zombie-slayer-backend`) và phát hành Unity WebGL `v1.4` live qua CloudFront.
- **Chuẩn hóa tài liệu & cộng đồng**: Hoàn chỉnh toàn bộ báo cáo Hugo song ngữ (Worklog 12 tuần, Proposal, 3 bài Blog, Events, Workshop 6 chương, Tự đánh giá & Góp ý).

### Trải nghiệm trong event

Tham dự buổi **“Kick-off FCAJ Buildrathon 2026 – Season 01”** sáng thứ Bảy ngày **26/09/2026** tại **văn phòng AWS Việt Nam (Tầng 26, tòa nhà Bitexco Financial Tower, TP.HCM)** là cột mốc khởi đầu đầy hứng khởi cho hành trình Cloud/AI của tôi. Một số trải nghiệm nổi bật:

#### Học hỏi từ các diễn giả có chuyên môn cao
- Được trực tiếp lắng nghe định hướng nghề nghiệp và tầm nhìn công nghệ từ anh **Nguyễn Gia Hưng** (*Head of Solutions Architect, AWS Vietnam*).
- Sự hướng dẫn rõ ràng, gần gũi từ anh **Phạm Văn Phóng** (*FCAJ Program Admin*) và anh **Lữ Hoàn Thiện** giúp tôi nắm chắc cách thức tham gia, mốc đánh giá và cách tự quản lý tiến độ hiệu quả.

#### Trải nghiệm thực tế tại sự kiện
- Không khí buổi kick-off rất sôi nổi và truyền động lực khi hàng loạt bạn sinh viên cùng mục tiêu tụ họp ngay tại văn phòng AWS Việt Nam.
- Hiểu rõ bức tranh tổng thể của hành trình 6 tháng — từ giai đoạn tự học nền tảng đến giai đoạn ghép nhóm xây dựng sản phẩm cùng mentor.

#### Ứng dụng phương pháp & công cụ hiện đại
- Nắm vững cách kết hợp **tự học có hệ thống** với **ghi chép worklog, viết blog kỹ thuật và làm workshop thực hành** để củng cố kiến thức bền vững.
- Chuẩn bị sẵn tâm thế áp dụng Infrastructure as Code, bảo mật Free Tier và kiến trúc serverless ngay khi bước vào tuần 1 thực tập.

#### Kết nối và trao đổi
- Có cơ hội giao lưu trực tiếp với các bạn đến từ **AWS Student Builder Group HCMUTE**, cộng đồng **Xóm Data** và các thành viên mới của **FCAJ**.
- Những cuộc trò chuyện đầu mùa giúp mở rộng mạng lưới bạn bè cùng đam mê Cloud/AI và tạo nền tảng tốt cho giai đoạn ghép nhóm làm sản phẩm.

#### Bài học rút ra
- **Bắt đầu đúng lộ trình** giúp tiết kiệm rất nhiều thời gian so với tự mày mò không có định hướng.
- Một sản phẩm chạy thật trên cloud đi kèm tài liệu rõ ràng (worklog, blog, workshop) luôn có giá trị hơn nhiều so với việc chỉ xem video bài giảng.
- Sự đồng hành của mentor và cộng đồng (như FCAJ, AWS SBG HCMUTE, Xóm Data) là động lực rất lớn giúp giữ vững kỷ luật trong suốt hành trình dài.

#### Một số hình ảnh khi tham gia sự kiện

![Kiến trúc Market Slack Bot tại sự kiện ngày 26/09/2026](/images/4-EventParticipated/event1-market-slack-bot.jpg)

Tổng thể, sự kiện **Kick-off FCAJ Buildrathon 2026 – Season 01** không chỉ giúp tôi hiểu rõ lộ trình 6 tháng phía trước mà còn tiếp thêm động lực và định hướng cụ thể để bắt tay xây dựng dự án thực tế **Zombie Slayer** trên AWS.
