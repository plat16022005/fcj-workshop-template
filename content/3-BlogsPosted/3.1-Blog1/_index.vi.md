---
title: "Blog 1"
date: 2026-11-15
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Xây dựng Game Backend Serverless với AWS SAM, API Gateway HTTP API v2, Lambda và DynamoDB

Khi làm một tựa game Unity WebGL quy mô indie hoặc đồ án cá nhân, câu hỏi đau đầu đầu tiên về hạ tầng luôn là: *"Có nên thuê một máy chủ VPS/EC2 chạy 24/7 để viết API không?"*. Với lưu lượng người chơi thất thường — lúc thuyết trình có vài chục người truy cập, ban đêm gần như bằng 0 — máy chủ luôn bật vừa tốn tiền, vừa đòi hỏi tự vá bảo mật hệ điều hành và lo sập nguồn.

Trong dự án **Zombie Slayer**, tôi đã chuyển hoàn toàn sang kiến trúc **100% serverless trên AWS** được quản lý bằng một file duy nhất (`aws-backend/template.yaml`). Bài viết này chia sẻ kiến trúc thực tế, cách thiết kế dữ liệu DynamoDB và lỗi "kinh điển" khi dùng AWS SAM với Node.js.

## 1. Tại sao chọn HTTP API v2 thay vì REST API?

API Gateway có hai lựa chọn chính là REST API (v1) và HTTP API (v2). Với backend game cần độ trễ thấp và chi phí tối ưu:
- **HTTP API v2** rẻ hơn khoảng 70% và có độ trễ thấp hơn REST API v1.
- Hỗ trợ sẵn **JWT Authorizer** nối thẳng với Amazon Cognito User Pool mà không cần viết custom Lambda authorizer tốn thêm chi phí gọi hàm.
- Khai báo throttling (`ThrottlingBurstLimit: 40`, `ThrottlingRateLimit: 20`) và CORS cực gọn ngay trong `template.yaml`.

## 2. Thiết kế 5 bảng DynamoDB theo Access Pattern

Thay vì cố gắng nhồi mô hình quan hệ SQL vào DynamoDB, tôi tách thành **5 bảng `PAY_PER_REQUEST`** bám đúng nhu cầu truy vấn của game:

| Bảng | Khóa chính & Chỉ mục | Mục đích |
|---|---|---|
| `UsersTable` | `PK: userId` | Hồ sơ người chơi, vàng, màn đã mở, vũ khí và chỉ số |
| `UsernamesTable` | `PK: usernameLower` | Đảm bảo tên hiển thị duy nhất không phân biệt hoa thường |
| `LeaderboardTable` | `PK: userId` + 2 GSI (`GlobalScoreIndex`, `WeeklyScoreIndex`) | Lấy nhanh Top người chơi toàn cầu và theo tuần mà không phải `Scan` |
| `QuestsTable` | `PK: userId` | Tiến độ nhiệm vụ hằng ngày, chuỗi điểm danh và trạng thái nhận thưởng |
| `MatchSessionsTable` | `PK: matchId` (bật **TTL 1 giờ**) | Lưu phiên đấu phục vụ xác thực chống gian lận, tự động xóa khi hết hạn |

Mẹo nhỏ: chế độ `PAY_PER_REQUEST` giúp bạn **trả đúng số request phát sinh** và không phải lo hết dung lượng khi lượng người chơi tăng đột ngột.

## 3. Tách 11 hàm Lambda theo miền nghiệp vụ

Thay vì gom tất cả vào một "monolith Lambda", dự án tách thành 11 hàm Node.js 20 ESM gọn nhẹ dùng chung AWS SDK v3 modular (`Auth`, `PreSignUp`, `Profile`, `Match`, `Leaderboard`, `Shop`, `Quests`, `Config`, `Scheduler`, `AnalyticsIngest`, `AnalyticsProcessor`). Nhờ đó mỗi hàm chỉ được cấp đúng quyền IAM tối thiểu đối với bảng/bucket mà nó thực sự chạm tới.

## 4. Bài học xương máu khi chạy `sam build`: lỗi đóng gói đệ quy `.aws-sam/`

Ở những lần chạy `sam build` đầu tiên trên Node.js, bước `NodejsNpmBuilder:NpmPack` bị **treo cứng không thoát được**. Nguyên nhân là `npm pack` tự động quét và đóng gói luôn cả thư mục `.aws-sam/build/` đang nằm cùng cấp — tạo thành vòng lặp dung lượng phình vô hạn.

Cách khắc phục chỉ mất 5 giây: thêm file `aws-backend/.npmignore`:

```text
.aws-sam/
*.ps1
samconfig.toml
template.yaml
README.md
```

Kể từ đó, `sam build` và `sam deploy` hoàn tất toàn bộ 11 hàm Lambda, bảng DynamoDB, S3 và CloudFront trong chưa đầy 2 phút.

## 5. Kết quả đạt được

- **Chi phí ở trạng thái chờ:** **$0/tháng** (nằm gọn trong AWS Free Tier cho quy mô thử nghiệm).
- **Quản lý hạ tầng:** 100% có thể tái tạo bằng `sam validate && sam build && sam deploy`.
- **Độ sẵn sàng cao:** Tự động scale từ 0 lên hàng trăm request đồng thời mà không cần đụng tới cấu hình server.
