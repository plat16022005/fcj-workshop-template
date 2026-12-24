---
title : "Tạo một Gateway Endpoint"
date : 2024-01-01 
weight : 1
chapter : false
pre : " <b> 5.3.1 </b> "
title: "Hạ tầng dưới dạng mã với AWS SAM"
date: 2026-12-20
weight: 1
chapter: false
pre: " <b> 5.3.1. </b> "
---

1. Mở [Amazon VPC console](https://us-east-1.console.aws.amazon.com/vpc/home?region=us-east-1#Home:)
2. Trong thanh điều hướng, chọn **Endpoints**, click **Create Endpoint**:
Toàn bộ backend của **Zombie Slayer** được định nghĩa trong `aws-backend/template.yaml` theo chuẩn `AWS::Serverless-2016-10-31`. Thay vì thao tác thủ công trên 16 trang AWS Console, mọi tài nguyên đều được quản lý phiên bản, tham số hóa và có thể tái tạo chính xác.

{{% notice note %}}
Bạn sẽ thấy 6 điểm cuối VPC hiện có hỗ trợ AWS Systems Manager (SSM). Các điểm cuối này được Mẫu CloudFormation triển khai tự động cho workshop này.
## 1. Tham số (Parameters) & Điều kiện (Conditions)

Template cung cấp các tham số tùy chọn giúp dùng chung cho cả môi trường dev Free Tier lẫn môi trường bật WAF:

| Tham số | Mặc định | Mục đích |
|---|---|---|
| `GoogleClientId` | `""` | Google OAuth 2.0 Web Client ID |
| `GoogleClientSecret` | `""` (`NoEcho: true`) | Google OAuth 2.0 Client Secret (được ẩn trong CloudFormation) |
| `CognitoDomainPrefix` | `"zombie-slayer-auth"` | Ghép thêm `${AWS::AccountId}` để đảm bảo duy nhất toàn cầu |
| `EnableWaf` | `"false"` | Bật/tắt `ZombieSlayerWebACL` cho Cognito (tốn phí nếu bật `true`) |
| `AlertEmail` | `""` | Email tùy chọn đăng ký nhận cảnh báo từ `AlertSnsTopic` |
| `MonthlyBudgetLimitUsd` | `5` | Ngưỡng cảnh báo ngân sách tháng tính bằng USD |

Ba điều kiện giúp kiểm soát linh hoạt các tài nguyên tùy chọn:

```yaml
Conditions:
  HasGoogleOAuth: !And
    - !Not [!Equals [!Ref GoogleClientId, ""]]
    - !Not [!Equals [!Ref GoogleClientSecret, ""]]
  IsWafEnabled: !Equals [!Ref EnableWaf, "true"]
  HasAlertEmail: !Not [!Equals [!Ref AlertEmail, ""]]
```

{{% notice tip %}}
Sử dụng `!If [HasGoogleOAuth, [COGNITO, !Ref GoogleIdentityProvider], [COGNITO]]` cho thuộc tính `SupportedIdentityProviders` giúp tránh lỗi validation của CloudFormation khi triển khai chưa có Google OAuth và ngăn trùng lặp giá trị `COGNITO`.
{{% /notice %}}

![endpoint](/images/5-Workshop/5.3-S3-vpc/endpoints.png)
## 2. Cấu hình chung cho AWS Lambda

3. Trong Create endpoint console:
+ Đặt tên cho endpoint: s3-gwe
+ Trong service category, chọn **aws services**
Cả 11 hàm Lambda đều kế thừa cấu hình Node.js 20 ESM thống nhất:

![endpoint](/images/5-Workshop/5.3-S3-vpc/create-s3-gwe1.png)
```yaml
Globals:
  Function:
    Runtime: nodejs20.x
    Timeout: 10
    MemorySize: 256
```

+ Trong **Services**, gõ "s3" trong hộp tìm kiếm và chọn dịch vụ với loại **gateway**
Riêng `AnalyticsProcessorFunction` ghi đè `Timeout: 30` để xử lý thoải mái từng lô tối đa 10 bản ghi từ SQS khi đẩy sang Amazon Data Firehose.

![endpoint](/images/5-Workshop/5.3-S3-vpc/services.png)
## 3. Các nhóm tài nguyên chính trong `template.yaml`

+ Đối với VPC, chọn **VPC Cloud** từ drop-down menu.
+ Đối với Route tables, chọn bảng định tuyến mà đã liên kết với 2 subnets (lưu ý: đây không phải là bảng định tuyến chính cho VPC mà là bảng định tuyến thứ hai do CloudFormation tạo).
### Lớp Định danh (Amazon Cognito)
- `ZombieSlayerUserPool` (`UsernameAttributes: [email]`, `AutoVerifiedAttributes: [email]`) gắn trigger `PreSignUpFunction`.
- `ZombieSlayerUserPoolDomain` cấu hình **`ManagedLoginVersion: 2`** để giữ nguyên tham số truy vấn OAuth như `prompt=select_account` khi chuyển hướng sang Google.
- `ZombieSlayerAppClient` cấu hình public client (`GenerateSecret: false`), hỗ trợ `ALLOW_USER_PASSWORD_AUTH`, `ALLOW_REFRESH_TOKEN_AUTH` và luồng Authorization Code + PKCE (`code`).

![endpoint](/images/5-Workshop/5.3-S3-vpc/vpc.png)
### Lớp API (API Gateway HTTP API v2)
- `ZombieSlayerHttpApi` thiết lập throttling (`ThrottlingBurstLimit: 40`, `ThrottlingRateLimit: 20`), CORS và `CognitoAuthorizer` kiểm tra JWT issuer/audience trên mọi route bảo vệ.

+ Đối với Policy, để tùy chọn mặc định là Full access để cho phép toàn quyền truy cập vào dịch vụ. Bạn sẽ triển khai VPC endpoint policy trong phần sau để chứng minh việc hạn chế quyền truy cập vào S3 bucket dựa trên các policies.
### Lớp Dữ liệu (5 bảng DynamoDB)
- `UsersTable` (`PK: userId`) — Hồ sơ người chơi, vàng, màn chơi đã mở khóa, nhân vật sở hữu, cấp vũ khí và chỉ số.
- `UsernamesTable` (`PK: usernameLower`) — Đảm bảo tên hiển thị duy nhất không phân biệt hoa thường.
- `MatchSessionsTable` (`PK: matchId`, **bật TTL trên thuộc tính `ttl`**) — Phiên đấu đang diễn ra, tự xóa sau 1 giờ.
- `LeaderboardTable` (`PK: userId`) có 2 GSI:
  - `GlobalScoreIndex` (`boardKey` / `score`)
  - `WeeklyScoreIndex` (`weeklyKey` / `weeklyScore`)
- `QuestsTable` (`PK: userId`) — Tiến độ nhiệm vụ hằng ngày, chuỗi điểm danh và trạng thái nhận thưởng.

![endpoint](/images/5-Workshop/5.3-S3-vpc/policy.png)
### Lớp Xử lý Serverless (11 hàm Lambda)
| Hàm | Handler | Xác thực | Chức năng |
|---|---|---|---|
| `PreSignUpFunction` | `src/preSignup.handler` | Cognito Trigger | Tự động xác nhận tài khoản đăng ký trực tiếp bằng email |
| `AuthFunction` | `src/auth.handler` | Công khai | Đăng ký, đăng nhập, refresh, OTP quên mật khẩu, cấu hình OAuth & đổi code |
| `ProfileFunction` | `src/profile.handler` | JWT | `GET /profile`, `POST /profile`, `POST /profile/upgrade` |
| `MatchFunction` | `src/match.handler` | JWT | Chống gian lận `POST /match/start` & `POST /match/finish` |
| `LeaderboardFunction` | `src/leaderboard.handler` | JWT | Gửi điểm & xem bảng xếp hạng toàn cầu/tuần |
| `ShopFunction` | `src/shop.handler` | JWT | Xem cửa hàng, mua/chọn nhân vật, nâng cấp vũ khí |
| `QuestsFunction` | `src/quests.handler` | JWT | Điểm danh, cập nhật tiến độ nhiệm vụ, nhận thưởng |
| `ConfigFunction` | `src/config.handler` | Công khai | API dự phòng đọc `game-config.json` từ S3 |
| `SchedulerFunction` | `src/scheduler.handler` | EventBridge | Reset hằng ngày & thưởng vàng Top 3 hàng tuần |
| `AnalyticsIngestFunction` | `src/analytics.ingestHandler` | JWT | Nhận sự kiện gameplay và đẩy vào hàng đợi SQS |
| `AnalyticsProcessorFunction` | `src/analytics.processHandler` | SQS Batch | Đẩy lô sự kiện sang Data Firehose có báo lỗi từng phần |

+ Không thêm tag vào VPC endpoint.
+ Click Create endpoint, click x sau khi nhận được thông báo tạo thành công.

![endpoint](/images/5-Workshop/5.3-S3-vpc/complete.png)
### Lớp Lưu trữ, CDN, Phân tích & Giám sát
- `RemoteConfigBucket` + `RemoteConfigOAC` + `RemoteConfigCDN`
- `WebGLBucket` + `WebGLOAC` + `WebGLCDN`
- `AnalyticsQueue` + `AnalyticsDLQ` + `AnalyticsDataBucket` (mã hóa AES-256, tự xóa sau 90 ngày) + `AnalyticsDeliveryStream` + `AnalyticsGlueDatabase` + `AnalyticsEventsTable` + `AnalyticsAthenaWorkGroup` + 3 truy vấn `AWS::Athena::NamedQuery`
- `AlertSnsTopic` + 6 `AWS::CloudWatch::Alarm` + `OpsDashboard` + `MonthlyFreeTierBudget`
