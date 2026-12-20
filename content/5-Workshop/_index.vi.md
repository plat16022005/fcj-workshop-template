---
title: "Workshop"
date: 2026-12-20
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# Nền tảng Game WebGL Serverless trên AWS (Zombie Slayer)

Chào mừng bạn đến với bài báo cáo workshop thực hành mô tả toàn bộ quá trình thiết kế kiến trúc, triển khai, bảo mật, phân tích dữ liệu và phân phối bản build WebGL của **Zombie Slayer** — tựa game bắn súng sinh tồn 2D xây dựng bằng Unity, vận hành trên **hệ thống backend AWS 100% serverless** được định nghĩa bằng Infrastructure as Code với **AWS SAM**.

{{% notice info %}}
**Bản triển khai thực tế (Live):** Bản build Unity WebGL (`v1.4`) đang được phân phối qua Amazon CloudFront tại [https://d2w4ndgmfgugaz.cloudfront.net](https://d2w4ndgmfgugaz.cloudfront.net), kết nối với stack `zombie-slayer-backend` tại Region `ap-southeast-1` (Singapore).
{{% /notice %}}

## Những gì bạn sẽ xây dựng & tìm hiểu

Thông qua bài workshop này, bạn sẽ nắm được cách xây dựng và vận hành một backend game serverless hoàn chỉnh kết hợp **16 dịch vụ AWS đang hoạt động** (cùng tùy chọn **AWS WAFv2**), tối ưu chi phí trong phạm vi AWS Free Tier:

- **Định danh & Xác thực:** Amazon Cognito User Pool (gói `ESSENTIALS`, `ManagedLoginVersion: 2`), đăng ký/đăng nhập email & mật khẩu, **đăng nhập Google OAuth 2.0 + PKCE** qua cửa sổ popup và luồng **Quên mật khẩu OTP**.
- **API Serverless & Chống gian lận:** Amazon API Gateway HTTP API v2 tích hợp JWT Authorizer và throttling, **11 hàm AWS Lambda (Node.js 20)**, cùng cơ chế **xác thực phiên đấu phía server** (`POST /match/start` → `POST /match/finish`).
- **Dữ liệu & Live Ops:** **5 bảng Amazon DynamoDB** (`PAY_PER_REQUEST`), hỗ trợ TTL tự xóa phiên đấu và Global Secondary Index (GSI) cho bảng xếp hạng; **Amazon EventBridge Scheduler** tự động reset nhiệm vụ hằng ngày/phát thưởng hằng tuần; **Remote Config** qua S3 private + CloudFront.
- **Pipeline Phân tích Dữ liệu Game:** Thu thập sự kiện bất đồng bộ qua **Amazon SQS (+ DLQ)** → Lambda → **Amazon Data Firehose** → **Amazon S3** mã hóa AES-256 → **AWS Glue Data Catalog** → **Amazon Athena** với 3 truy vấn SQL lưu sẵn.
- **Giám sát, Bảo mật & Kiểm soát Chi phí:** **Amazon CloudWatch** Dashboard + 6 Alarms, cảnh báo **Amazon SNS**, **AWS Budgets** (ngưỡng $5/tháng), phân quyền tối thiểu **AWS IAM** và tùy chọn **AWS WAFv2**.
- **Phân phối WebGL toàn cầu:** **Amazon S3** private kết hợp **Amazon CloudFront** Origin Access Control (OAC) và script PowerShell tự động đồng bộ, xóa cache CDN.

## Nội dung Workshop

1. [5.1. Tổng quan dự án](5.1-workshop-overview/) — Tóm tắt điều hành, bài toán đặt ra, danh sách dịch vụ AWS và sơ đồ kiến trúc tổng thể.
2. [5.2. Chuẩn bị](5.2-prerequiste/) — Công cụ cần thiết, cấu hình AWS CLI, cấu trúc repository và thiết lập Google Cloud OAuth 2.0.
3. [5.3. Kiến trúc & Thiết lập Hạ tầng](5.3-s3-vpc/) — Triết lý thiết kế serverless, phân tích `template.yaml` và triển khai bằng AWS SAM.
4. [5.4. Tính năng Game, Phân tích & Triển khai WebGL](5.4-s3-onprem/) — Xác thực người chơi, chống hack trận đấu, pipeline SQS → Firehose → Athena và hosting WebGL trên CloudFront.
5. [5.5. Bảo mật, IAM, Giám sát & Kiểm soát Chi phí](5.5-policy/) — Least-privilege IAM, bảo mật S3, CloudWatch Dashboard & Alarms, SNS, AWS Budgets và WAFv2 tùy chọn.
6. [5.6. Dọn dẹp tài nguyên & Tổng kết](5.6-cleanup/) — Hướng dẫn xóa tài nguyên an toàn để tránh phát sinh chi phí, bài học kinh nghiệm và hướng mở rộng.
