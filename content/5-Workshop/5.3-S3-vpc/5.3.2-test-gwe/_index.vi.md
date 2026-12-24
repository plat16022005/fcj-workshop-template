---
title: "Biên dịch & Triển khai SAM Stack"
date: 2026-12-20
weight: 2
chapter: false
pre: " <b> 5.3.2. </b> "
---

Thực hiện các lệnh dưới đây trong thư mục `aws-backend/` để kiểm tra, biên dịch và triển khai stack serverless của **Zombie Slayer**.

## 1. Cài đặt phụ thuộc & kiểm tra cú pháp

```powershell
cd D:\zombie-slayer\aws-backend
npm install
npm run check
```

Lệnh `npm run check` chạy `node --check` trên toàn bộ file `.mjs` (`preSignup`, `auth`, `profile`, `match`, `analytics`, `leaderboard`, `shop`, `quests`, `config`, `scheduler`) để phát hiện sớm lỗi cú pháp trước khi đóng gói.

## 2. Tránh lỗi đóng gói đệ quy bằng `.npmignore`

Đảm bảo file `aws-backend/.npmignore` có nội dung:

```text
.aws-sam/
*.ps1
samconfig.toml
template.yaml
README.md
```

## 3. Kiểm tra & biên dịch template

```powershell
sam validate
sam build
```

Sau khi hoàn tất, 11 gói build Lambda sẽ nằm trong thư mục `.aws-sam/build/`.

## 4. Triển khai lần đầu với hướng dẫn

Trong lần triển khai đầu tiên, chạy `sam deploy --guided` để tự sinh file `samconfig.toml`:

```powershell
sam deploy --guided
```

Các lựa chọn khuyến nghị:
- **Stack Name:** `zombie-slayer-backend`
- **AWS Region:** `ap-southeast-1`
- **Allow SAM CLI IAM role creation:** `Y`
- **Save arguments to configuration file:** `Y`

Các lần cập nhật tiếp theo chỉ cần chạy:

```powershell
sam build
sam deploy
```

## 5. Kích hoạt Google OAuth 2.0 (Tùy chọn)

Sau khi đã tạo OAuth 2.0 Web Client trên Google Cloud Console, chạy script hỗ trợ (không bao giờ lưu secret vào Git):

```powershell
.\configure-google-auth.ps1 `
  -GoogleClientId "<GOOGLE_CLIENT_ID>" `
  -GoogleClientSecret "<GOOGLE_CLIENT_SECRET>" `
  -EnableWaf "false"
```

Bạn cũng có thể thêm tham số `-AlertEmail "you@example.com"` để đăng ký nhận thông báo CloudWatch Alarms và AWS Budgets qua email.

## 6. Kiểm tra CloudFormation Outputs

Sau khi stack đạt trạng thái `CREATE_COMPLETE` hoặc `UPDATE_COMPLETE`, xem danh sách Output thực tế:

```powershell
aws cloudformation describe-stacks `
  --stack-name zombie-slayer-backend `
  --region ap-southeast-1 `
  --query "Stacks[0].Outputs" `
  --output table
```

Các Output quan trọng do stack tạo ra:

| OutputKey | Giá trị thực tế |
|---|---|
| `ApiBaseUrl` | `https://jquukmqknb.execute-api.ap-southeast-1.amazonaws.com` |
| `UserPoolId` | `ap-southeast-1_OTUkSjem8` |
| `UserPoolClientId` | `7nbmj6249cq9gp0ojobi7bsv9j` |
| `CognitoHostedUiDomain` | `zombie-slayer-auth-610913594055.auth.ap-southeast-1.amazoncognito.com` |
| `GoogleOAuthRedirectUri` | `https://zombie-slayer-auth-610913594055.auth.ap-southeast-1.amazoncognito.com/oauth2/idpresponse` |
| `WebGLGameUrl` | `https://d2w4ndgmfgugaz.cloudfront.net` |
| `RemoteConfigUrl` | `https://dvye6y3rdjtas.cloudfront.net/game-config.json` |
| `AthenaWorkGroupName` | `zombie-slayer-backend-analytics` |
| `OpsDashboardName` | `ZombieSlayer-Ops-Dashboard` |

Cập nhật `ApiBaseUrl`, `UserPoolId`, `UserPoolClientId`, `AwsRegion` và `RemoteConfigUrl` vào cấu hình `AwsConfig` trong Unity để bản build WebGL kết nối trực tiếp tới stack vừa triển khai.

![AWS CloudFormation Stack zombie-slayer-backend Outputs](/images/5-Workshop/console/cloudformation-stack-outputs.png)

*Ảnh chụp AWS Console của stack `zombie-slayer-backend` (`UPDATE_COMPLETE`) hiển thị đầy đủ 16 Output được sinh tự động.*
