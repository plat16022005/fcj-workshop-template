---
title: "Tổng quan dự án"
date: 2026-12-20
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

## Tóm tắt điều hành

**Zombie Slayer** là tựa game bắn súng sinh tồn 2D xây dựng bằng Unity, được triển khai dưới dạng WebGL chạy trực tiếp trên trình duyệt thông qua AWS. Bài workshop này minh họa cách một lập trình viên cá nhân hoặc studio nhỏ có thể thay thế game server truyền thống luôn bật (always-on) bằng một **hệ thống backend serverless hoàn chỉnh, quản lý bằng Infrastructure as Code (IaC)** với **AWS SAM**.

Toàn bộ stack (`zombie-slayer-backend`) được triển khai tại Region `ap-southeast-1` (Singapore), tự động mở rộng theo lưu lượng người chơi, chống gian lận tiến trình từ phía client, thu thập dữ liệu gameplay phục vụ cân bằng màn chơi và phân phối bản build WebGL toàn cầu qua HTTPS với Amazon CloudFront.

## Bài toán đặt ra

Khi phát triển và vận hành một game indie trên nền tảng WebGL, dự án gặp phải các thách thức thực tế sau:

- **Chi phí vận hành khi không có người chơi:** Duy trì EC2 hoặc database chạy 24/7 gây lãng phí ngân sách trong giai đoạn thử nghiệm hoặc khi lượng người chơi không đều.
- **Gian lận phía Client (Anti-Cheat):** Mã Unity WebGL chạy ngay trên trình duyệt người dùng. Nếu cho phép client tự gọi API cộng vàng hoặc mở khóa màn (như `POST /profile/gold`), dữ liệu rất dễ bị giả mạo.
- **Trải nghiệm đăng nhập mượt mà:** Người chơi mong muốn cả đăng nhập email/mật khẩu (kèm quên mật khẩu bằng OTP) lẫn **đăng nhập Google 1 chạm**, đồng thời có thể đổi tài khoản Google dễ dàng.
- **Cân bằng game không cần rebuild:** Nếu chỉ số máu zombie, độ khó wave hoặc phần thưởng bị hardcode trong Unity, mỗi lần chỉnh sửa đều phải build lại toàn bộ WebGL.
- **Thiếu phân tích hành vi & giám sát:** Không có telemetry và cảnh báo thì nhà phát triển không thể biết màn nào quá khó, thẻ kỹ năng nào được chọn nhiều nhất hay khi nào API phát sinh lỗi.

## Giải pháp: 16 dịch vụ AWS đang hoạt động (+ tùy chọn WAFv2)

Stack `zombie-slayer-backend` giải quyết toàn bộ các bài toán trên bằng các dịch vụ AWS quản lý sẵn, trả tiền theo mức sử dụng:

| # | Dịch vụ AWS | Vai trò trong Zombie Slayer | Lý do lựa chọn (so với giải pháp khác) | Tài nguyên / Cấu hình thực tế |
|---|---|---|---|---|
| 1 | **Amazon Cognito** | Định danh người chơi, cấp JWT, liên kết Google OAuth 2.0, quên mật khẩu OTP | Miễn phí tới 10.000 MAU, tích hợp sẵn Google IdP & gửi OTP email — không phải tự xây hệ thống mật khẩu/JWT | User Pool `ap-southeast-1_OTUkSjem8`, `ESSENTIALS`, `ManagedLoginVersion: 2` |
| 2 | **Amazon API Gateway (HTTP API v2)** | Cổng REST API quản lý, xác thực JWT, CORS, giới hạn tốc độ | Độ trễ thấp hơn và rẻ hơn ~70% so với REST API v1, hỗ trợ sẵn JWT Authorizer | `https://jquukmqknb.execute-api.ap-southeast-1.amazonaws.com` (`40` burst / `20` req/s) |
| 3 | **AWS Lambda** | Xử lý logic backend phi trạng thái với 11 hàm Node.js 20 | Tự co về 0 khi không có tải ($0) và mở rộng tức thì — tránh tốn tiền EC2/ECS chạy 24/7 | `PreSignUp`, `Auth`, `Profile`, `Match`, `Leaderboard`, `Shop`, `Quests`, `Config`, `Scheduler`, `AnalyticsIngest`, `AnalyticsProcessor` |
| 4 | **Amazon DynamoDB** | Lưu trữ NoSQL độ trễ thấp (`PAY_PER_REQUEST`) | Truy vấn key/GSI mức mili-giây, hỗ trợ sẵn TTL tự xóa dữ liệu cũ, không tốn chi phí duy trì như RDS/Aurora | 5 bảng: `UsersTable`, `UsernamesTable`, `LeaderboardTable` (2 GSI), `QuestsTable`, `MatchSessionsTable` (TTL 1 giờ) |
| 5 | **Amazon S3** | Lưu trữ private cho WebGL, Remote Config JSON và hồ dữ liệu Analytics | Độ bền 11 số 9, có Lifecycle tự xóa log cũ, chi phí rẻ cho tệp tĩnh và dữ liệu NDJSON thô | 3 bucket private (`WebGLBucket`, `RemoteConfigBucket`, `AnalyticsDataBucket` mã hóa AES-256 + lifecycle 90 ngày) |
| 6 | **Amazon CloudFront** | CDN HTTPS toàn cầu với Origin Access Control (OAC) | Tải WebGL nhanh toàn cầu và bảo mật origin bằng SigV4 tốt hơn OAI cũ hoặc mở public S3 trực tiếp | WebGL (`d2w4ndgmfgugaz.cloudfront.net`), Remote Config (`dvye6y3rdjtas.cloudfront.net`) |
| 7 | **Amazon EventBridge Scheduler** | Tự động hóa tác vụ Live Ops theo lịch cron | Hỗ trợ múi giờ chuẩn xác, không cần nuôi server cron riêng | `DailyQuestReset` (`00:00 UTC+7`), `WeeklyLeaderboardReward` (Thứ 2 `00:00 UTC+7`) |
| 8 | **Amazon SQS** | Hàng đợi đệm bất đồng bộ & cơ chế retry cho sự kiện telemetry | Tách việc ghi telemetry khỏi độ trễ API game và chống mất dữ liệu qua DLQ tốt hơn ghi thẳng vào S3/Firehose | `AnalyticsQueue` + `AnalyticsDLQ` (`maxReceiveCount: 3`) |
| 9 | **Amazon Data Firehose** | Gom lô (micro-batch) dữ liệu NDJSON ghi vào S3 theo ngày | Tự động gom lô & phân vùng theo `dt=YYYY-MM-DD/`, tránh tạo quá nhiều tệp nhỏ trên S3 | `AnalyticsDeliveryStream` (`events/dt=!{timestamp:yyyy-MM-dd}/`, 60s / 1 MB) |
| 10 | **AWS Glue Data Catalog** | Quản lý schema phục vụ truy vấn SQL serverless | Lớp metadata gọn nhẹ cho phép Athena truy vấn trực tiếp trên S3, không cần ETL server hay Redshift | Database `zombie_slayer_analytics`, bảng external `game_events` |
| 11 | **Amazon Athena** | Truy vấn SQL serverless trực tiếp trên file NDJSON ở S3 | Trả tiền theo dữ liệu quét với chi phí gần $0/tháng thay vì duy trì database BI chạy liên tục | WorkGroup `zombie-slayer-backend-analytics` + 3 truy vấn lưu sẵn |
| 12 | **Amazon CloudWatch** | Thu thập metric, log Lambda, dashboard và cảnh báo ngưỡng | Giám sát gốc không cần cài agent cho toàn bộ dịch vụ serverless, nằm trong Free Tier | `ZombieSlayer-Ops-Dashboard` + 6 Alarms |
| 13 | **Amazon SNS** | Kênh gửi thông báo cảnh báo vận hành & chi phí | Kết nối thông báo đơn giản, tách rời từ cả CloudWatch Alarms và AWS Budgets tới email | `AlertSnsTopic` |
| 14 | **AWS Budgets** | Giám sát ngân sách tháng để giữ an toàn Free Tier | Cảnh báo sớm (80% thực tế / 100% dự báo) để phát hiện kịp thời lưu lượng bất thường hoặc cấu hình nhầm | `zombie-slayer-backend-monthly-budget` ($5/tháng, 80% thực tế / 100% dự báo) |
| 15 | **AWS IAM** | Phân quyền tối thiểu, chính sách OAC, chống Confused Deputy | Kiểm soát quyền chi tiết theo từng Lambda và điều kiện `aws:SourceArn` / `aws:SourceAccount`, miễn phí | Role riêng theo Lambda, `FirehoseDeliveryRole`, `aws:SourceArn` / `aws:SourceAccount` |
| 16 | **AWS CloudFormation & SAM** | Định nghĩa Infrastructure as Code và triển khai một lệnh | IaC gốc của AWS, cú pháp ngắn gọn cho serverless, tránh sai lệch khi cấu hình tay trên Console | `aws-backend/template.yaml` + `samconfig.toml` |
| *Tùy chọn* | **AWS WAFv2** | Giới hạn 500 req/5 phút/IP & AWS Managed Common Rule Set cho Cognito | Bảo vệ OWASP/bot sẵn sàng bật bằng tham số mà không cần đổi kiến trúc | `ZombieSlayerWebACL` (mặc định tắt `EnableWaf=false` để tiết kiệm chi phí) |

## Sơ đồ kiến trúc tổng thể

![Sơ đồ kiến trúc tổng thể Zombie Slayer trên AWS](/images/5-Workshop/5.1-Workshop-overview/zombie-slayer-architecture.png)

*Kiến trúc tổng thể 100% Serverless của Zombie Slayer tại Region `ap-southeast-1`: luồng phân phối tĩnh qua 2 CloudFront CDN (OAC), luồng API/xác thực qua API Gateway + Cognito (Google OAuth 2.0 PKCE & OTP) + 11 hàm Lambda + 5 bảng DynamoDB + EventBridge Scheduler, pipeline phân tích hành vi SQS → Lambda → Firehose → S3 → Glue → Athena, và hệ thống giám sát CloudWatch + Budgets → SNS.*

## Ước tính chi phí vận hành

- **Quy mô Demo / Đồ án (< 500 MAU, Free Tier):** **`~$0.00 – $0.15 / tháng`** (được kiểm soát bằng cảnh báo AWS Budgets $5/tháng).
- **Quy mô Production (~10.000 MAU, AWS Pricing Calculator `Before discounts`):** **`$10.13 / tháng`** *(tắt WAFv2; thực trả thấp hơn sau khi trừ Always Free Tier, hoặc +~$6–$8/tháng nếu bật `EnableWaf=true`)*.

Xem bảng phân tích chi phí chi tiết từng dịch vụ tại mục [5.5. Bảo mật, IAM, Giám sát & Kiểm soát Chi phí](../5.5-policy/).

Toàn bộ hàm Lambda, bảng DynamoDB, hàng đợi SQS và S3 bucket đều được khai báo gọn trong một file `aws-backend/template.yaml`. Bạn có thể triển khai hoặc cập nhật cả hệ thống dưới hai phút bằng lệnh `sam build` và `sam deploy`.
