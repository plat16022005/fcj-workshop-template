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

{{% notice info %}}
**Mặc định tiết kiệm chi phí:** `EnableWaf` để mặc định `"false"` để giữ toàn bộ stack trong AWS Free Tier. Khi cần demo bảo mật WAF, chỉ cần truyền `-EnableWaf "true"` vào `configure-google-auth.ps1`.
{{% /notice %}}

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

## 4. Kiểm soát chi phí với AWS Budgets

Để tránh hóa đơn bất ngờ, `MonthlyFreeTierBudget` (`zombie-slayer-backend-monthly-budget`) theo dõi chi tiêu hằng tháng với ngưỡng **$5 USD** và gửi cảnh báo tới `AlertSnsTopic` khi:
- **Chi phí thực tế (ACTUAL) > 80%** ($4.00)
- **Chi phí dự báo (FORECASTED) > 100%** ($5.00)

## 5. Ước tính chi phí triển khai hạ tầng (`ap-southeast-1`)

Dưới đây là bảng ước tính chi phí hằng tháng khi triển khai toàn bộ **16 dịch vụ AWS serverless** của **Zombie Slayer** tại Region `ap-southeast-1` (Singapore), so sánh giữa quy mô **Demo / Đồ án (< 500 MAU, Free Tier)** và **Production quy mô vừa (~10.000 MAU, ~2 triệu API request/tháng, ~50 GB băng thông WebGL, ~200 MB log telemetry/tháng sau 12 tháng đầu)**:

| Nhóm dịch vụ | Dịch vụ AWS & Cấu hình chính | Demo / Đồ án (< 500 MAU) | Production (~10.000 MAU) | Ghi chú tính phí |
|---|---|---:|---:|---|
| **Tính toán (Compute)** | **AWS Lambda** (11 hàm, 256 MB, Node.js 20) | $0.00 | ~$0.40 – $1.20 | Always Free: 1M req + 400.000 GB-s/tháng |
| **Cổng API** | **API Gateway HTTP API v2** (JWT Authorizer, throttling) | $0.00 – $0.10 | ~$2.00 | $1.00 / 1M req (Free Tier 12 tháng đầu: 1M req/tháng) |
| **Cơ sở dữ liệu** | **Amazon DynamoDB** (5 bảng `PAY_PER_REQUEST`, 2 GSI, TTL 1h) | $0.00 | ~$1.75 | Always Free: 25 GB; tính theo ~3M reads / 1M writes |
| **Định danh (Identity)** | **Amazon Cognito** (`ESSENTIALS`, Google IdP, OTP) | $0.00 | $0.00 | Always Free tới 10.000 MAU (vượt ngưỡng: $0.015/MAU) |
| **Lưu trữ & CDN** | **Amazon S3** (3 bucket) + **2 CloudFront Distributions** (OAC) | $0.00 – $0.05 | ~$0.05 | CloudFront Always Free: 1 TB transfer + 10M HTTP req/tháng |
| **Tự động hóa & Hàng đợi** | **EventBridge Scheduler** + **SQS** (`AnalyticsQueue` + DLQ) | $0.00 | $0.00 | Always Free: 14M lịch/tháng & 1M SQS req/tháng |
| **Phân tích dữ liệu** | **Data Firehose** + **AWS Glue** + **Amazon Athena** | $0.00 – $0.25 | ~$0.50 – $1.50 | NDJSON lưu S3 Lifecycle 90 ngày; ~50–100 truy vấn SQL |
| **Giám sát & Ngân sách** | **CloudWatch** (Dashboard, 6 Alarms, Logs) + **SNS** + **Budgets** | $0.00 – $0.20 | ~$1.50 – $3.50 | Always Free: 3 Dashboard, 10 Alarms, 5 GB log, 2 Budgets |
| **Bảo mật & IaC** | **AWS IAM** + **CloudFormation / SAM** | $0.00 | $0.00 | Miễn phí hoàn toàn |
| **Bảo vệ biên *(tùy chọn)*** | **AWS WAFv2** (`EnableWaf=false` mặc định) | $0.00 | $0.00 *(+$6.00 nếu bật)* | Bật `EnableWaf=true`: $5 Web ACL + $1 rule + $0.60/1M req |
| **Tổng ước tính / tháng** | **Chưa bật WAFv2 (cấu hình mặc định)** | **~$0.00 – $0.60** | **~$6.20 – $10.00** | *(~$12.20 – $16.00/tháng nếu bật WAFv2)* |

*(Lưu ý: Chi phí thực tế sẽ thay đổi tùy theo lượng người chơi hoạt động, băng thông CloudFront vượt ngưỡng 1 TB/tháng, dung lượng dữ liệu Athena quét mỗi truy vấn và việc có bật tùy chọn `EnableWaf=true` hay không. Nhờ kiến trúc 100% serverless, khi không có người chơi chi phí tính toán và cơ sở dữ liệu tiệm cận **$0/tháng**.)*
