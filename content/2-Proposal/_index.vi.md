---
title: "Bản đề xuất"
date: 2026-10-15
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

Tại phần này, tôi tóm tắt mục tiêu, kiến trúc và lộ trình thực hiện dự án trong kỳ thực tập **First Cloud AI Journey**.

# Zombie Slayer — Nền tảng Game WebGL Serverless trên AWS
## Giải pháp Backend AWS Serverless hợp nhất cho Game bắn súng sinh tồn 2D

### 1. Tóm tắt điều hành
**Zombie Slayer** là tựa game bắn súng sinh tồn 2D phát triển bằng Unity, chạy trực tiếp trên trình duyệt dưới dạng WebGL. Dự án xây dựng một hệ thống backend **100% serverless trên AWS** (`zombie-slayer-backend`, Region `ap-southeast-1`) quản lý hoàn toàn bằng **AWS SAM** để phục vụ xác thực người chơi (email/mật khẩu, Google OAuth 2.0 PKCE, quên mật khẩu OTP), đồng bộ tiến trình, cửa hàng, bảng xếp hạng, nhiệm vụ tự động, chống gian lận phiên đấu, phân tích hành vi người chơi bằng SQL và phân phối game toàn cầu qua CloudFront HTTPS.

### 2. Tuyên bố vấn đề
*Vấn đề hiện tại*
Các game indie hoặc đồ án WebGL thường gặp bốn hạn chế lớn khi triển khai lên cloud:
- Duy trì máy chủ EC2 hoặc database chạy 24/7 tốn kém chi phí khi lưu lượng người chơi không đều.
- Mã Unity WebGL chạy ngay trong trình duyệt nên nếu cho client tự gọi API cộng vàng hay mở khóa màn thì rất dễ bị gian lận.
- Thiếu hệ thống xác thực linh hoạt (Google 1 chạm, đổi tài khoản Google, quên mật khẩu OTP) và thiếu cơ chế cân bằng game từ xa không cần rebuild Unity.
- Không có dữ liệu phân tích hành vi người chơi (tỷ lệ thắng từng màn, thẻ kỹ năng/vũ khí phổ biến) và không có cảnh báo lỗi hay vượt ngân sách.

*Giải pháp*
Dự án sử dụng **16 dịch vụ AWS đang hoạt động** (kèm tùy chọn **AWS WAFv2**): Amazon Cognito (`ManagedLoginVersion: 2`, Google IdP, OTP), API Gateway HTTP API v2 (JWT Authorizer, throttling), 11 hàm AWS Lambda (Node.js 20 ESM), 5 bảng DynamoDB (`PAY_PER_REQUEST`, 2 GSI, TTL 1 giờ), 3 S3 bucket riêng tư, 2 CloudFront Distribution với OAC (`sigv4`), EventBridge Scheduler, SQS + DLQ, Data Firehose, AWS Glue, Amazon Athena, CloudWatch Dashboard & 6 Alarms, SNS, AWS Budgets, IAM phân quyền tối thiểu và CloudFormation/SAM.

*Lợi ích và hoàn vốn đầu tư (ROI)*
Khi không có người chơi, chi phí tính toán và cơ sở dữ liệu tiệm cận **$0**. Thời gian triển khai lại toàn bộ hạ tầng giảm xuống dưới 2 phút nhờ IaC (`template.yaml`), cân bằng game qua Remote Config chỉ mất vài giây mà không cần rebuild WebGL, và ngân sách được kiểm soát chặt bằng cảnh báo AWS Budgets ở ngưỡng $5/tháng.

### 3. Kiến trúc giải pháp
Toàn bộ lưu lượng từ trình duyệt người chơi được tách rõ thành 3 luồng:
- **Nội dung tĩnh & Remote Config:** Trình duyệt tải WebGL (`v1.4`) và `game-config.json` qua HTTPS từ 2 CloudFront Distribution kết nối tới 2 S3 bucket riêng tư bằng OAC.
- **API & Xác thực:** Đăng nhập qua Cognito (email/mật khẩu hoặc popup Google OAuth 2.0 PKCE), gọi các route HTTP API v2 bảo vệ bằng JWT tới 11 hàm Lambda xử lý trên 5 bảng DynamoDB.
- **Phân tích & Giám sát:** Sự kiện telemetry đi bất đồng bộ qua `SQS (+DLQ) → Lambda → Firehose → S3 (AES-256, 90 ngày) → Glue → Athena`. CloudWatch Dashboard, 6 Alarms và AWS Budgets đẩy cảnh báo về SNS.

*Dịch vụ AWS sử dụng*
- *Amazon Cognito*: Định danh người chơi, JWT, Google OAuth 2.0 và OTP quên mật khẩu.
- *Amazon API Gateway (HTTP API v2)*: Cổng API HTTPS, JWT Authorizer, CORS và throttling (`40` burst / `20` req/s).
- *AWS Lambda*: 11 hàm Node.js 20 xử lý auth, hồ sơ, phiên đấu chống hack, cửa hàng, BXH, nhiệm vụ, cấu hình, scheduler và analytics.
- *Amazon DynamoDB*: 5 bảng `PAY_PER_REQUEST` (`UsersTable`, `UsernamesTable`, `LeaderboardTable` với 2 GSI, `QuestsTable`, `MatchSessionsTable` TTL 1 giờ).
- *Amazon S3 & CloudFront (OAC)*: Lưu trữ private và phân phối CDN toàn cầu cho WebGL, Remote Config và hồ dữ liệu Analytics.
- *Amazon EventBridge Scheduler*: Tự động reset nhiệm vụ hằng ngày và thưởng vàng Top 3 hằng tuần.
- *Amazon SQS (+DLQ), Data Firehose, AWS Glue & Amazon Athena*: Pipeline thu thập và truy vấn SQL hành vi người chơi.
- *Amazon CloudWatch, SNS, AWS Budgets, IAM & WAFv2 (tùy chọn)*: Giám sát, cảnh báo chi phí, phân quyền tối thiểu và bảo vệ biên.

*Thiết kế thành phần*
- *Xác thực & Tài khoản*: Hỗ trợ đăng ký tự xác nhận (`PreSignUp_SignUp`), đăng nhập Google popup (`prompt=select_account`) và silent logout.
- *Chống gian lận*: Gỡ bỏ route cũ `/profile/gold` và `/profile/level`, thay bằng luồng `POST /match/start` → `POST /match/finish` kiểm tra thời gian chơi trên server.
- *Live Ops*: Cập nhật máu/tốc độ quái, hệ số thưởng qua `game-config.json` không cần build lại game.
- *Phân tích dữ liệu*: 3 truy vấn SQL lưu sẵn trên Athena (`LevelDifficultyAndWinRate`, `MostPickedSkillAndBuffCards`, `MostUsedWeapons`).

### 4. Triển khai kỹ thuật
*Các giai đoạn triển khai*
1. *Nền tảng Cloud & Thiết kế kiến trúc* (Tháng 10/2026): Học IAM, EC2, S3, CloudFront OAC, VPC, API Gateway, Lambda và DynamoDB; chốt lược đồ 5 bảng dữ liệu.
2. *Xây dựng Backend IaC & Tính năng cốt lõi* (Tháng 11/2026): Viết `aws-backend/template.yaml` với AWS SAM, triển khai Cognito, Shop, BXH, Nhiệm vụ, EventBridge Scheduler, Remote Config và WebGL hosting.
3. *Bảo mật nâng cao, Analytics & Vận hành* (Tháng 12/2026): Tích hợp Google OAuth 2.0 PKCE (`ManagedLoginVersion: 2`), OTP quên mật khẩu, Anti-Cheat `MatchFunction`, pipeline SQS/Firehose/Glue/Athena, CloudWatch/SNS/Budgets, phát hành `v1.4` và hoàn thiện báo cáo.

*Yêu cầu kỹ thuật*
- *Client*: Unity (C#, `UnityWebRequest`, WebGL template tùy chỉnh, `GoogleAuthBridge.jslib`).
- *Backend*: Node.js 20 ESM, AWS SDK v3 modular, AWS SAM CLI, PowerShell scripts (`deploy-webgl.ps1`, `deploy-remote-config.ps1`, `configure-google-auth.ps1`).
- *An toàn*: Không lưu cứng thông tin nhạy cảm hay OAuth client secret trong mã nguồn; toàn bộ bucket S3 bật Block Public Access.

### 5. Lộ trình & Mốc triển khai
- *Tháng 1 (01/10 – 30/10/2026)*: Hoàn thành kiến thức AWS Core (IAM, EC2, S3, CloudFront OAC, VPC, API Gateway, Lambda, DynamoDB) và dựng khung thiết kế dự án.
- *Tháng 2 (02/11 – 27/11/2026)*: Triển khai SAM stack `zombie-slayer-backend`, hoàn thiện Cognito, Shop, BXH, Nhiệm vụ, Scheduler, Remote Config và đưa WebGL lên CloudFront.
- *Tháng 3 (30/11 – 31/12/2026)*: Hoàn thiện Google OAuth PKCE, OTP, chống hack phiên đấu, pipeline SQS/Firehose/Glue/Athena, CloudWatch/SNS/Budgets, phát hành bản `v1.4`, viết 3 bài Blog và hoàn tất báo cáo FCAJ.

### 6. Ước tính ngân sách
Dưới đây là kết quả dự toán từ **AWS Pricing Calculator** (`Zombie-Slayer-Serverless-10K-MAU`, ngày **24/12/2026**, `ap-southeast-1` Singapore, đơn giá gốc chưa trừ Always Free Tier) ở hai quy mô — **Demo / Đồ án (< 500 MAU)** và **Production (~10.000 MAU)**:

| Hạng mục | Dịch vụ AWS | Demo / Đồ án (< 500 MAU) | Production (~10.000 MAU, Calculator) |
|---|---|---:|---:|
| Tính toán | **AWS Lambda** (11 hàm, 256 MB, x86, 2M req × 200 ms) | $0.00 | **$2.07** |
| Cổng API | **API Gateway HTTP API v2** (JWT, throttling, 2M req) | $0.00 – $0.10 | **$2.50** |
| Cơ sở dữ liệu | **Amazon DynamoDB** (5 bảng `PAY_PER_REQUEST`, 1 GB, 3M R / 1M W) | $0.00 | **$0.92** |
| Định danh | **Amazon Cognito** (`ESSENTIALS`, Google OAuth PKCE, OTP) | $0.00 | **$0.02** |
| Lưu trữ & Phân phối | **Amazon S3** (1 GB) + **2 CloudFront CDN** (50 GB, 1M req — Free Tier) | $0.00 – $0.05 | **$0.11** |
| Lịch & Hàng đợi | **EventBridge Scheduler** + **SQS (+ DLQ, 500K req)** | $0.00 | **$0.20** |
| Phân tích dữ liệu | **Data Firehose** (~0.2 GB) + **AWS Glue** + **Amazon Athena** (100 q) | $0.00 | **$0.01** |
| Giám sát & Ngân sách | **CloudWatch** (1 Dashboard, 6 Alarms, 1 GB log) + **SNS** + **Budgets** | $0.00 | **$4.30** |
| Bảo mật & IaC | **AWS IAM** + **CloudFormation / SAM** | $0.00 | **$0.00** |
| Bảo vệ biên *(tùy chọn)* | **AWS WAFv2** (`EnableWaf=false` mặc định) | $0.00 | **$0.00** *(+$6–$8 nếu bật)* |
| **Tổng ước tính / tháng** | **AWS Pricing Calculator (`Before discounts`, tắt WAFv2)** | **~$0.00 – $0.15** | **$10.13** |

*(Lưu ý: Hóa đơn thực tế thấp hơn sau khi trừ hạn mức Always Free Tier của Lambda, SQS, CloudWatch và CloudFront. Xem ảnh chụp minh chứng tại [5.5. Bảo mật, IAM, Giám sát & Kiểm soát Chi phí](../5-workshop/5.5-policy/). Hệ thống demo được giám sát bởi cảnh báo **AWS Budgets $5/tháng**.)*

### 7. Đánh giá rủi ro
*Ma trận rủi ro*
- Vượt chi phí do spam API hoặc bật WAF nhầm: Ảnh hưởng trung bình, xác suất thấp.
- Gian lận vàng/qua màn từ trình duyệt người chơi: Ảnh hưởng cao, xác suất cao nếu không có xác thực phía server.
- Lỗi cấu hình OAuth hoặc kẹt tài khoản Google cũ: Ảnh hưởng trung bình, xác suất trung bình.
- Mất dữ liệu telemetry khi Firehose gặp lỗi tạm thời: Ảnh hưởng thấp, xác suất thấp.

*Chiến lược giảm thiểu*
- Bật API Gateway throttling (`40` burst / `20` req/s), giữ `EnableWaf=false` mặc định và thiết lập AWS Budgets cảnh báo tại 80% thực tế / 100% dự báo.
- Loại bỏ hoàn toàn route sửa trực tiếp vàng/level; bắt buộc xác thực phiên đấu `MatchSessionsTable` (TTL 1 giờ).
- Guard `event.triggerSource === "PreSignUp_SignUp"`, nâng cấp Cognito lên `ManagedLoginVersion: 2` và dùng silent logout iframe.
- Đặt SQS + DLQ (`maxReceiveCount: 3`) kết hợp `ReportBatchItemFailures` và `AnalyticsDlqAlarm`.

*Kế hoạch dự phòng*
- Toàn bộ hạ tầng nằm trong `aws-backend/template.yaml` nên có thể khôi phục hoặc triển khai lại ở Region khác trong vài phút.
- Khi cần chống DDoS/bot mạnh hơn, có thể bật ngay WAFv2 chỉ bằng tham số `EnableWaf=true`.

### 8. Kết quả kỳ vọng
*Cải tiến kỹ thuật*: Thay thế hoàn toàn game server luôn bật bằng nền tảng serverless 16 dịch vụ AWS có khả năng tự mở rộng, bảo mật JWT/OAuth PKCE, chống gian lận phiên đấu và đo lường gameplay bằng SQL.
*Giá trị dài hạn*: Tạo nền móng vững chắc về kiến trúc Cloud-Native/Serverless để đưa vào CV, đồ án tốt nghiệp và tái sử dụng cho các dự án web/game tiếp theo.
