---
title: "Chuẩn bị"
date: 2026-12-20
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

Trước khi triển khai hệ thống backend serverless và frontend WebGL của **Zombie Slayer** lên AWS, hãy đảm bảo máy trạm và tài khoản cloud đáp ứng đầy đủ các yêu cầu dưới đây.

## 1. Công cụ cần thiết

| Công cụ | Mục đích | Phiên bản khuyến nghị |
|---|---|---|
| **Tài khoản AWS** | Chạy Cognito, API Gateway, Lambda, DynamoDB, S3, CloudFront, Analytics và Giám sát | Có hỗ trợ Free Tier |
| **AWS CLI v2** | Kiểm tra stack, đồng bộ S3, xóa cache CloudFront, cấu hình Cognito branding | `>= 2.x` |
| **AWS SAM CLI** | Kiểm tra cú pháp, build và triển khai `aws-backend/template.yaml` | `>= 1.120` |
| **Node.js & npm** | Cài đặt thư viện AWS SDK v3 và kiểm tra cú pháp (`npm run check`) | `Node.js 20.x` |
| **Unity Editor** | Mở dự án Zombie Slayer và xuất bản build WebGL theo template tùy chỉnh | Unity 6 / WebGL Build Support |
| **PowerShell** | Chạy script tự động (`deploy-webgl.ps1`, `deploy-remote-config.ps1`, `configure-google-auth.ps1`) | Windows PowerShell 5.1+ |
| **Google Cloud Project** | *(Tùy chọn)* Bật tính năng đăng nhập **Google OAuth 2.0 + PKCE** | OAuth 2.0 Web Client miễn phí |

## 2. Cấu hình thông tin xác thực AWS CLI

Cấu hình IAM user hoặc profile IAM Identity Center trỏ về Region `ap-southeast-1`:

```powershell
aws configure
# AWS Access Key ID: <YOUR_ACCESS_KEY_ID>
# AWS Secret Access Key: <YOUR_SECRET_ACCESS_KEY>
# Default region name: ap-southeast-1
# Default output format: json
```

Kiểm tra danh tính đang hoạt động:

```powershell
aws sts get-caller-identity
```

## 3. Cấu trúc mã nguồn dự án

Dự án tách biệt rõ ràng giữa game client Unity và backend serverless AWS:

```text
zombie-slayer/
├── Assets/
│   ├── Scripts/AWS/                # Client C# Unity (AwsAuthManager, AnalyticsManager, RemoteConfigManager...)
│   ├── WebGLTemplates/ZombieSlayer/# Template HTML/JS tùy chỉnh (cầu nối popup OAuth & đăng xuất ngầm)
│   └── Plugins/WebGL/              # Cầu nối JavaScript GoogleAuthBridge.jslib
├── Build/WebGL/                    # Thư mục xuất bản Unity WebGL (~54.9 MB ở phiên bản v1.4)
└── aws-backend/
    ├── template.yaml               # File AWS SAM / CloudFormation chính (1.307 dòng)
    ├── samconfig.toml              # Tham số triển khai SAM đã lưu
    ├── package.json                # Phụ thuộc Node.js 20 ESM (AWS SDK v3)
    ├── .npmignore                  # Ngăn npm pack đóng gói đệ quy thư mục .aws-sam/
    ├── remote-config/
    │   └── game-config.json        # Cấu hình live-ops (máu/tốc độ zombie, hệ số thưởng)
    ├── src/                        # 10 module ESM (tạo thành 11 hàm Lambda)
    │   ├── preSignup.mjs
    │   ├── auth.mjs
    │   ├── profile.mjs
    │   ├── match.mjs
    │   ├── leaderboard.mjs
    │   ├── shop.mjs
    │   ├── quests.mjs
    │   ├── config.mjs
    │   ├── scheduler.mjs
    │   └── analytics.mjs           # Xuất 2 handler: ingestHandler & processHandler
    ├── configure-google-auth.ps1   # Kích hoạt Google IdP + tùy chọn WAF/email cảnh báo
    ├── deploy-remote-config.ps1    # Tải game-config.json & tạo invalidation CloudFront
    └── deploy-webgl.ps1            # Đồng bộ Build/WebGL lên S3 & tạo invalidation CloudFront
```

## 4. Thiết lập Google Cloud Console (Tùy chọn cho Đăng nhập Google)

Để người chơi có thể đăng nhập bằng tài khoản Google thông qua Amazon Cognito Managed Login:

1. Truy cập [Google Cloud Console](https://console.cloud.google.com/) và tạo hoặc chọn một project.
2. Cấu hình **OAuth consent screen** (chế độ `External`) với các scope `openid`, `email`, và `profile`.
3. Tạo **OAuth 2.0 Client ID** loại **Web application**:
   - **Authorized JavaScript origins:**
     - `https://zombie-slayer-auth-<ACCOUNT_ID>.auth.ap-southeast-1.amazoncognito.com`
     - `https://<WEBGL_CLOUDFRONT_DOMAIN>`
   - **Authorized redirect URIs:**
     - `https://zombie-slayer-auth-<ACCOUNT_ID>.auth.ap-southeast-1.amazoncognito.com/oauth2/idpresponse`
4. Lưu lại Client ID (`<GOOGLE_CLIENT_ID>`) và Client Secret (`<GOOGLE_CLIENT_SECRET>`) để truyền vào script `configure-google-auth.ps1` sau khi triển khai SAM stack.

{{% notice info %}}
Bạn hoàn toàn có thể triển khai backend **trước** khi có Google OAuth bằng cách để trống `GoogleClientId` và `GoogleClientSecret`. Điều kiện `HasGoogleOAuth` trong CloudFormation sẽ tự bỏ qua tài nguyên `GoogleIdentityProvider` cho tới khi bạn cung cấp đủ thông tin.
{{% /notice %}}
