---
title: "Các bài blogs đã đăng"
date: 2026-12-20
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Dưới đây là tổng hợp **3 bài blog kỹ thuật** chia sẻ lại những kinh nghiệm thực tế khi xây dựng, bảo mật và phân tích dữ liệu cho dự án **Zombie Slayer Serverless WebGL on AWS**, phục vụ cộng đồng [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj).

### [Blog 1 - Xây dựng Game Backend Serverless với AWS SAM, API Gateway HTTP API v2, Lambda và DynamoDB](3.1-blog1/)
Chia sẻ cách thay thế game server truyền thống luôn bật bằng kiến trúc serverless 100% (11 hàm Lambda Node.js 20, 5 bảng DynamoDB `PAY_PER_REQUEST`, 2 GSI, TTL 1 giờ) được định nghĩa trọn gói trong `template.yaml`, cùng cách xử lý lỗi `sam build` treo do `npm pack` đóng gói đệ quy `.aws-sam/`.

### [Blog 2 - Bảo mật Unity WebGL: Đăng nhập Google OAuth 2.0 PKCE với Cognito Managed Login v2 và Chống hack phía Server](3.2-blog2/)
Phân tích chi tiết hai bài toán bảo mật thực tế nhất trên game trình duyệt: tích hợp popup đăng nhập Google OAuth 2.0 + PKCE cho phép đổi tài khoản (với `ManagedLoginVersion: 2`, guard `PreSignUp_SignUp` và silent logout) và cơ chế chống gian lận phiên đấu `POST /match/start` → `POST /match/finish` kết hợp DynamoDB TTL.

### [Blog 3 - Phân tích Hành vi Game & Kiểm soát Chi phí Serverless trên AWS: SQS, Data Firehose, Glue, Athena và CloudWatch](3.3-blog3/)
Hướng dẫn xây dựng pipeline thu thập sự kiện bất đồng bộ (`SQS + DLQ → Lambda → Data Firehose → S3 AES-256 → Glue → Athena`) kèm 3 truy vấn SQL phân tích thực tế để cân bằng độ khó màn chơi, kết hợp CloudWatch Dashboard, 6 Alarms, SNS và AWS Budgets giữ chi phí dưới ngưỡng Free Tier.
