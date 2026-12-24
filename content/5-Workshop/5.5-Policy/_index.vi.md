---
title: "Bảo mật, IAM, Giám sát & Kiểm soát Chi phí"
date: 2026-12-20
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

Một hệ thống sẵn sàng vận hành thực tế cần nhiều hơn các API chạy được. Phần này trình bày cách **Zombie Slayer** áp dụng phân quyền tối thiểu IAM, bảo mật S3, giám sát sức khỏe hệ thống và kiểm soát chi phí trong phạm vi Free Tier.

## 1. IAM & Nguyên tắc đặc quyền tối thiểu (Least Privilege)

Mỗi thành phần serverless chỉ nhận đúng quyền hạn tối thiểu phục vụ chức năng của nó:

| Thành phần | Quyền hạn được cấp | Cơ chế cô lập bảo mật |
|---|---|---|
| `MatchFunction` | CRUD trên `MatchSessionsTable` & `UsersTable`; chỉ đọc `RemoteConfigBucket` | Không thể truy cập `LeaderboardTable`, `QuestsTable` hay bucket Analytics |
| `LeaderboardFunction` | CRUD trên `LeaderboardTable`; chỉ đọc `UsersTable` | Không thể sửa vàng hoặc mở khóa màn của người chơi |
| `ConfigFunction` | Chỉ đọc `RemoteConfigBucket` | Không có quyền truy cập DynamoDB |
| `AnalyticsIngestFunction` | `SQSSendMessagePolicy` trên duy nhất `AnalyticsQueue` | Không ghi trực tiếp vào S3 hay DynamoDB |
| `AnalyticsProcessorFunction` | `firehose:PutRecord` / `PutRecordBatch` trên duy nhất `AnalyticsDeliveryStream` | Giới hạn chặt theo một ARN duy nhất |
| `FirehoseDeliveryRole` | Đọc/ghi S3 giới hạn trong `AnalyticsDataBucket` | Không chạm tới bucket WebGL hay Remote Config |
| `PreSignUpPermission` | `lambda:InvokeFunction` cho `cognito-idp.amazonaws.com` | Chống Confused Deputy bằng điều kiện `SourceArn` |
| `AlertSnsTopicPolicy` | `sns:Publish` cho `cloudwatch.amazonaws.com` & `budgets.amazonaws.com` | Chống Confused Deputy bằng điều kiện `aws:SourceAccount` |

### Bảo mật S3 & Kênh truyền
- **Block Public Access** được bật cả 4 cờ trên `WebGLBucket`, `RemoteConfigBucket` và `AnalyticsDataBucket`.
- **CloudFront OAC (`sigv4`)** giới hạn quyền đọc bucket chỉ cho đúng `AWS:SourceArn` của từng distribution.
- **Mã hóa & Bắt buộc HTTPS:** `AnalyticsDataBucket` bật mã hóa **AES-256** và áp dụng policy `DenyInsecureTransport` từ chối mọi yêu cầu có `aws:SecureTransport: false`.

## 2. Bảo vệ biên tùy chọn (AWS WAFv2)

`template.yaml` định nghĩa sẵn tài nguyên tùy chọn `AWS::WAFv2::WebACL` (`ZombieSlayerWebACL`) gắn vào Cognito User Pool:
- **`RateLimitPerIp`:** Chặn IP gửi vượt quá `500` request trong 5 phút.
- **`AWSManagedRulesCommonRuleSet`:** Ngăn chặn các mẫu tấn công OWASP phổ biến và bot độc hại.

**Mặc định tiết kiệm chi phí:** `EnableWaf` để mặc định `"false"` để giữ toàn bộ stack trong AWS Free Tier. Khi cần demo bảo mật WAF, chỉ cần truyền `-EnableWaf "true"` vào `configure-google-auth.ps1`.

## 3. CloudWatch Dashboard & 6 Cảnh báo (Alarms)

Stack tự tạo **`ZombieSlayer-Ops-Dashboard`** với 6 biểu đồ theo dõi thời gian thực:
1. Lưu lượng & lỗi API Gateway (`Count`, `4xx`, `5xx`)
2. Độ trễ API Gateway (`Latency`, `IntegrationLatency`)
3. Lỗi Lambda (`Auth`, `Profile`, `Match`, `AnalyticsIngest`)
4. Thời gian xử lý trung bình Lambda (`Auth`, `Profile`, `Match`, `AnalyticsIngest`)
5. Dung lượng tiêu thụ DynamoDB (`UsersTable`, `MatchSessionsTable`)
6. Độ sâu hàng đợi SQS & DLQ của Analytics

Sáu **CloudWatch Alarms** tự động gửi cảnh báo về **`AlertSnsTopic`**:

| Tên Alarm | Metric & Ngưỡng kích hoạt | Cửa sổ đánh giá |
|---|---|---|
| `Api5xxAlarm` | API Gateway `5xx >= 5` | 1 × 5 phút |
| `AuthFunctionErrorsAlarm` | Lambda `Errors >= 3` | 1 × 5 phút |
| `AuthFunctionDurationAlarm` | Lambda `Duration Avg > 3000 ms` | 2 × 5 phút |
| `ProfileFunctionErrorsAlarm` | Lambda `Errors >= 3` | 1 × 5 phút |
| `MatchFunctionErrorsAlarm` | Lambda `Errors >= 3` | 1 × 5 phút |
| `AnalyticsDlqAlarm` | SQS DLQ `ApproximateNumberOfMessagesVisible >= 1` | 1 × 5 phút |

![Amazon CloudWatch Dashboard - ZombieSlayer-Ops-Dashboard](/images/5-Workshop/console/cloudwatch-dashboard.png)

*Ảnh chụp **`ZombieSlayer-Ops-Dashboard`** thực tế với đủ 6 widgets theo dõi lưu lượng/lỗi API Gateway, độ trễ, lỗi Lambda, thời gian xử lý Lambda, dung lượng DynamoDB và hàng đợi SQS/DLQ.*

![Amazon CloudWatch - 6 Alarms đang ở trạng thái OK](/images/5-Workshop/console/cloudwatch-alarms-6.png)

*Toàn bộ 6 CloudWatch Alarms đang hoạt động ổn định ở trạng thái **`OK`** trên AWS Console.*

## 4. Kiểm soát chi phí với AWS Budgets

Để tránh hóa đơn bất ngờ, `MonthlyFreeTierBudget` (`zombie-slayer-backend-monthly-budget`) theo dõi chi tiêu hằng tháng với ngưỡng **$5 USD** và gửi cảnh báo tới `AlertSnsTopic` khi:
- **Chi phí thực tế (ACTUAL) > 80%** ($4.00)
- **Chi phí dự báo (FORECASTED) > 100%** ($5.00)

![AWS Budgets - Ngân sách tháng $5.00](/images/5-Workshop/console/aws-budgets.png)

*Ảnh chụp AWS Budgets xác nhận `zombie-slayer-backend-monthly-budget` (ngưỡng $5.00, đã dùng **$0.00**, trạng thái `Healthy` / `OK`).*

## 5. Dự toán chi phí bằng AWS Pricing Calculator (`ap-southeast-1`)

Dưới đây là kết quả dự toán thực tế lập trực tiếp trên **AWS Pricing Calculator** (`Zombie-Slayer-Serverless-10K-MAU`, ngày **24/12/2026**, Region `ap-southeast-1` Singapore, đơn giá gốc chưa trừ chiết khấu và hạn mức Always Free Tier) so sánh với quy mô **Demo / Đồ án (< 500 MAU)**:

![Dự toán chi phí AWS Pricing Calculator - Zombie Slayer 10K MAU](/images/5-Workshop/5.5-Policy/pricing-calculator-10k-mau.png)

*Kết quả AWS Pricing Calculator (`Before discount rates as of December 24, 2026`) đạt tổng **$10.13 USD/tháng** cho 16 dòng mức sử dụng ở quy mô ~10.000 MAU (chưa trừ hạn mức Always Free Tier).*

| Nhóm dịch vụ | Dịch vụ AWS & Cấu hình chính | Demo / Đồ án (< 500 MAU) | Production (~10.000 MAU, Calculator) | Ghi chú tính phí / Free Tier |
|---|---|---:|---:|---|
| **Tính toán (Compute)** | **AWS Lambda** (11 hàm, 256 MB, x86, 2M req × 200 ms) | $0.00 | **$2.07** | Giá gốc *(Always Free: 1M req + 400.000 GB-s/tháng)* |
| **Cổng API** | **API Gateway HTTP API v2** (JWT, throttling, 2M req) | $0.00 – $0.10 | **$2.50** | $1.25 / 1M req tại `ap-southeast-1` *(Free Tier 12 tháng: 1M/tháng)* |
| **Cơ sở dữ liệu** | **Amazon DynamoDB** (5 bảng `PAY_PER_REQUEST`, 1 GB, 3M R / 1M W) | $0.00 | **$0.92** | Always Free: 25 GB; tính theo lượt đọc/ghi thực tế |
| **Định danh (Identity)** | **Amazon Cognito** (`ESSENTIALS`, Google IdP, OTP, ~10K MAU) | $0.00 | **$0.02** | Miễn phí tới 10.000 MAU ($0.015/MAU sau đó; nhập thử 10.001) |
| **Lưu trữ & CDN** | **Amazon S3** (1 GB Standard, PUT/GET) + **2 CloudFront CDN** (OAC) | $0.00 – $0.05 | **$0.11** | CloudFront 50 GB / 1M req = **$0.00** *(Always Free: 1 TB + 10M req/tháng)* |
| **Tự động hóa & Hàng đợi** | **EventBridge Scheduler** + **SQS** (`AnalyticsQueue` + DLQ, 500K req) | $0.00 | **$0.20** | Giá gốc SQS *(Always Free: 1M SQS req & 14M lịch/tháng)* |
| **Phân tích dữ liệu** | **Data Firehose** (~0.2 GB Direct PUT) + **Glue** + **Athena** (100 q × 10 MB) | $0.00 | **$0.01** | Firehose **$0.01** + Athena **$0.00** + Glue miễn phí (< 1M objects) |
| **Giám sát & Ngân sách** | **CloudWatch** (1 Dashboard, 6 Alarms, 1 GB log) + **SNS** + **Budgets** | $0.00 | **$4.30** | Giá gốc *(Always Free: 3 Dashboard, 10 Alarms, 5 GB log, 2 Budgets)* |
| **Bảo mật & IaC** | **AWS IAM** + **CloudFormation / SAM** | $0.00 | **$0.00** | Miễn phí hoàn toàn |
| **Bảo vệ biên *(tùy chọn)*** | **AWS WAFv2** (`EnableWaf=false` mặc định) | $0.00 | **$0.00** *(+$6–$8 nếu bật)* | Tắt mặc định để tối ưu chi phí |
| **Tổng ước tính / tháng** | **AWS Pricing Calculator (`Before discounts`, tắt WAFv2)** | **~$0.00 – $0.15** | **$10.13** | *(Thực trả thấp hơn sau khi trừ Always Free Tier)* |

*(Lưu ý: Nhờ kiến trúc 100% serverless, chi phí tính toán và cơ sở dữ liệu khi không có người chơi tiệm cận **$0/tháng**, và môi trường demo luôn được giám sát bằng cảnh báo **AWS Budgets $5/tháng**.)*

## 6. Đánh giá theo AWS Well-Architected Framework (5 trụ cột)

Dưới đây là đánh giá thực tế kiến trúc **Zombie Slayer** theo 5 trụ cột cốt lõi của AWS Well-Architected Framework, gồm các giải pháp đã áp dụng, đánh đổi (trade-off) hiện tại và hướng cải thiện khi lên production lớn hơn:

### Vận hành xuất sắc (Operational Excellence)
- **Hiện trạng:** Toàn bộ 16 dịch vụ được quản lý bằng mã nguồn trong `aws-backend/template.yaml` (AWS SAM), kiểm tra cú pháp trước khi đóng gói (`npm run check`, `sam validate`) và triển khai qua các script tự động (`deploy-webgl.ps1`, `deploy-remote-config.ps1`, `configure-google-auth.ps1`). Giám sát tập trung trên `ZombieSlayer-Ops-Dashboard` (6 widgets) kèm 6 Alarms gửi thông báo qua `AlertSnsTopic`.
- **Quy trình xử lý sự cố (Runbook cơ bản):** Khi alarm kích hoạt (ví dụ `Api5xxAlarm` hoặc `AnalyticsDlqAlarm`), người vận hành mở CloudWatch Log Group tương ứng của Lambda, kiểm tra payload lỗi trong DLQ, sửa lỗi trên code/template, deploy lại bằng `sam deploy` và xử lý lại/dọn thông điệp trong DLQ.
- **Hạn chế & Cải thiện:** Bổ sung pipeline CI/CD tự động (GitHub Actions + OIDC) và cấu hình thời gian giữ log (log retention 14–30 ngày) cho các CloudWatch Log Group.

### Bảo mật (Security)
- **Hiện trạng:** IAM phân quyền tối thiểu theo từng Lambda; bảo vệ Confused Deputy (`aws:SourceArn`, `aws:SourceAccount`); bật Block Public Access trên cả 3 S3 bucket; CloudFront OAC (`sigv4`); mã hóa SSE-S3 AES-256 và chính sách `DenyInsecureTransport`; xác thực Cognito + Google OAuth 2.0 PKCE (`ManagedLoginVersion: 2`) + JWT Authorizer; chống gian lận phiên đấu phía server (`MatchSessionsTable` TTL 1 giờ); không lưu cứng secret trong mã nguồn.
- **Đánh đổi & Cải thiện:** WAFv2 (`ZombieSlayerWebACL`) mặc định tắt (`EnableWaf=false`) để giữ Free Tier và có thể bật ngay khi cần tăng cường bảo vệ biên. Hướng nâng cấp tiếp theo gồm lưu secret OAuth trên AWS Secrets Manager (tự động xoay vòng) và dùng KMS CMK nếu cần kiểm soát khóa mã hóa riêng.

### Độ tin cậy (Reliability)
- **Hiện trạng:** Các dịch vụ managed cốt lõi (**API Gateway, Lambda, DynamoDB, Cognito, S3, SQS**) có sẵn tính sẵn sàng **Multi-AZ** mặc định. Luồng telemetry dùng **SQS + DLQ (`maxReceiveCount: 3`)**, báo lỗi từng phần (`ReportBatchItemFailures`) và `AnalyticsDlqAlarm` để không mất sự kiện âm thầm khi Firehose lỗi tạm thời. Remote Config có sẵn `ConfigFunction` làm API dự phòng khi không tải được từ CDN.
- **Khôi phục sự cố (RTO / RPO):** Nhờ toàn bộ hạ tầng nằm trong `aws-backend/template.yaml`, có thể tái tạo toàn bộ stack ở một Region khác trong vài phút (**RTO < 15 phút** cho tầng compute và cấu hình tĩnh).
- **Đánh đổi & Cải thiện:** Hiện hệ thống chạy trên **một Region (`ap-southeast-1`)**. Khi vận hành quy mô lớn hơn, nên bật **DynamoDB Point-in-Time Recovery (PITR)** cho các bảng tiến trình người chơi (`UsersTable`, `LeaderboardTable`, `QuestsTable`), bật **S3 Versioning** cho `RemoteConfigBucket` và bổ sung retry/backoff phía Unity client khi rớt mạng tạm thời.

### Hiệu năng (Performance Efficiency)
- **Hiện trạng:** Chọn **API Gateway HTTP API v2** thay vì REST API v1 để giảm độ trễ và chi phí; dùng **Node.js 20 ESM** kèm AWS SDK v3 dạng modular để thu gọn gói Lambda và giảm cold start; dùng **DynamoDB GSI** (`GlobalScoreIndex`, `WeeklyScoreIndex`) thay vì quét toàn bảng (`Scan`); cache toàn cầu qua **CloudFront CDN**; tách luồng telemetry bất đồng bộ qua **SQS** để không làm chậm API người chơi; **Firehose gom lô** (`60s / 1 MB`) và **phân vùng `events/dt=yyyy-MM-dd/`** giúp Athena chỉ quét đúng ngày cần phân tích.
- **Mở rộng & Đánh đổi:** Lambda (256 MB) và DynamoDB `PAY_PER_REQUEST` tự mở rộng theo lưu lượng, còn API Gateway throttling (`40` burst / `20` req/s) được đặt ở mức an toàn cho bản demo. Khi lượng người chơi đồng thời tăng mạnh, cần nâng giới hạn throttling, tinh chỉnh memory/CPU Lambda và cân nhắc provisioned concurrency cho hàm nhạy độ trễ như `AuthFunction`.

### Tối ưu chi phí (Cost Optimization)
- **Hiện trạng:** Kiến trúc serverless trả theo mức dùng giúp chi phí compute và database khi rảnh về **$0/tháng** (`~$0.00 – $0.15/tháng` ở quy mô demo và **`$10.13/tháng`** giá gốc trên AWS Pricing Calculator ở mức ~10.000 MAU — xem Mục 5 ở trên). Kết hợp DynamoDB `PAY_PER_REQUEST`, TTL 1 giờ cho phiên đấu tạm, Lifecycle 90 ngày trên S3 analytics, mặc định tắt WAFv2 và cảnh báo **AWS Budgets $5/tháng** (80% thực tế / 100% dự báo).
- **Tối ưu khi scale lớn:** Chuyển dữ liệu analytics từ NDJSON sang **Parquet/Gzip** để giảm dung lượng lưu trữ và dữ liệu Athena quét, giới hạn log retention trên CloudWatch và cân nhắc chuyển sang Provisioned Capacity (kèm auto-scaling) khi lưu lượng ổn định.
