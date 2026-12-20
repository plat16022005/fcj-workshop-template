---
title: "Dọn dẹp tài nguyên & Tổng kết"
date: 2026-12-20
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

Khi hoàn tất việc thực hành hoặc chấm báo cáo workshop, hãy xóa sạch các tài nguyên AWS đã triển khai để giữ tài khoản gọn gàng và tránh phát sinh chi phí ngoài ý muốn.

## 1. Làm rỗng các S3 Bucket

CloudFormation không thể xóa S3 bucket khi bên trong vẫn còn file. Trước tiên hãy lấy tên 3 bucket từ stack outputs và xóa toàn bộ dữ liệu bên trong:

```powershell
$region = "ap-southeast-1"
$stack  = "zombie-slayer-backend"

$buckets = aws cloudformation describe-stacks `
  --stack-name $stack `
  --region $region `
  --query "Stacks[0].Outputs[?contains(OutputKey,'BucketName')].OutputValue" `
  --output text

foreach ($b in ($buckets -split "\s+")) {
  if ($b) {
    Write-Host "Emptying s3://$b ..."
    aws s3 rm "s3://$b" --recursive --region $region
  }
}
```

## 2. Xóa AWS SAM Stack

Gỡ bỏ toàn bộ 16 dịch vụ AWS đã tích hợp (Cognito, API Gateway, 11 hàm Lambda, 5 bảng DynamoDB, 2 distribution CloudFront, lịch EventBridge Scheduler, SQS, Firehose, Glue, Athena, CloudWatch Dashboard/Alarms, SNS và Budget) chỉ bằng một lệnh:

```powershell
sam delete --stack-name zombie-slayer-backend --region ap-southeast-1
```

## 3. Dọn dẹp cấu hình ngoài & cục bộ (Tùy chọn)

- **Google Cloud Console:** Thu hồi hoặc xóa OAuth 2.0 Web Client nếu không còn sử dụng Đăng nhập Google.
- **CloudWatch Log Groups:** Kiểm tra và xóa các log group `/aws/lambda/zombie-slayer-backend-*` nếu muốn dọn sạch hoàn toàn lịch sử log.
- **Thư mục cục bộ:** Có thể xóa `aws-backend/.aws-sam/` và `Build/WebGL/` bất cứ lúc nào (`sam build` sẽ tự tạo lại `.aws-sam/`).

## 4. Tổng kết Workshop & Bài học kinh nghiệm

Qua dự án này, **Zombie Slayer** đã chuyển mình từ một game Unity 2D độc lập thành một nền tảng game serverless hoàn chỉnh trên AWS:

- **Kỷ luật Infrastructure as Code:** Quản lý 16 dịch vụ AWS trong `aws-backend/template.yaml` loại bỏ sai lệch khi cấu hình thủ công và giúp triển khai lại nhất quán.
- **Xử lý lỗi OAuth thực tế:** Phát hiện điều kiện bảo vệ trigger `PreSignUp` (`event.triggerSource === "PreSignUp_SignUp"`) và nâng cấp Cognito lên `ManagedLoginVersion: 2` giúp popup chọn tài khoản Google hoạt động ổn định.
- **Chống gian lận phía Server:** Thay thế API cộng thưởng trực tiếp từ client bằng phiên đấu có TTL (`POST /match/start` → `POST /match/finish`) bảo vệ tính toàn vẹn của kinh tế game.
- **Phân tích dữ liệu & Live Ops tách biệt:** Đẩy telemetry qua SQS (+ DLQ) → Firehose → S3 → Glue → Athena cho phép truy vấn SQL cân bằng game mà không tăng độ trễ API.
- **Tối ưu bảo mật & chi phí:** S3 private + CloudFront OAC, IAM phân quyền tối thiểu, mã hóa AES-256, CloudWatch Alarms, SNS, AWS Budgets ($5/tháng) và WAFv2 tùy chọn tuân thủ tốt các nguyên tắc AWS Well-Architected.

### Hướng phát triển tiếp theo
- **Tự động hóa CI/CD:** Thiết lập GitHub Actions dùng OIDC federation để tự động chạy `npm run check`, `sam deploy` và `deploy-webgl.ps1` khi gộp code vào nhánh `main`.
- **Tên miền riêng & ACM TLS:** Gắn tên miền tùy chỉnh (Route 53 + AWS Certificate Manager) cho `WebGLCDN` và `ZombieSlayerHttpApi`.
- **Multiplayer thời gian thực:** Mở rộng chế độ phối hợp co-op bằng API Gateway WebSockets hoặc Amazon GameLift.
