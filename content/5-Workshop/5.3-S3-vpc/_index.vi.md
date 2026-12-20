---
title: "Kiến trúc & Thiết lập Hạ tầng"
date: 2026-12-20
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

Phần này trình bày triết lý kiến trúc đằng sau backend serverless của **Zombie Slayer** và hướng dẫn từng bước cách định nghĩa, kiểm tra và triển khai toàn bộ hạ tầng cloud bằng **AWS SAM**.

## Triết lý thiết kế kiến trúc

1. **Không tốn tài nguyên khi nhàn rỗi (Zero Idle Compute):** Mọi endpoint API chạy trên **AWS Lambda (Node.js 20)** sau **API Gateway HTTP API v2**, và toàn bộ bảng dữ liệu sử dụng **DynamoDB `PAY_PER_REQUEST`**. Khi không có người chơi, chi phí tính toán và cơ sở dữ liệu giảm về gần bằng 0.
2. **Hạ tầng dưới dạng mã (Infrastructure as Code):** Cognito, Lambda, DynamoDB, S3, CloudFront, EventBridge Scheduler, SQS/DLQ, Firehose, Glue, Athena, CloudWatch, SNS, AWS Budgets và WAFv2 tùy chọn đều được khai báo tập trung trong `aws-backend/template.yaml`.
3. **Origin hoàn toàn riêng tư:** Cả ba S3 bucket đều bật `PublicAccessBlockConfiguration`. Trình duyệt chỉ truy cập file thông qua **CloudFront Origin Access Control (OAC)** được ký bằng SigV4.
4. **Telemetry bất đồng bộ tách biệt:** Sự kiện phân tích gameplay không bao giờ làm chậm trải nghiệm chơi — `AnalyticsIngestFunction` đẩy nhanh vào **Amazon SQS**, còn `AnalyticsProcessorFunction` gom lô gửi sang **Data Firehose**.
5. **Bảo mật mặc định:** Xác thực JWT bảo vệ toàn bộ route thay đổi dữ liệu, các API cộng vàng/mở màn trực tiếp từ client đã bị loại bỏ và mỗi hàm Lambda chỉ có quyền IAM tối thiểu cần thiết.

## Nội dung trong phần này

- [5.3.1. Hạ tầng dưới dạng mã với AWS SAM](5.3.1-create-gwe/) — Phân tích chi tiết `aws-backend/template.yaml`, tham số, điều kiện, bảng dữ liệu và các hàm Lambda.
- [5.3.2. Biên dịch & Triển khai SAM Stack](5.3.2-test-gwe/) — Kiểm tra cú pháp, xử lý lỗi đóng gói đệ quy `.aws-sam/`, triển khai bằng `sam deploy` và bật Google OAuth.
