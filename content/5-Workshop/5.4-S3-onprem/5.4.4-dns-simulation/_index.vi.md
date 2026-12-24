---
title: "Lưu trữ Unity WebGL & Phân phối CloudFront"
date: 2026-12-20
weight: 4
chapter: false
pre: " <b> 5.4.4. </b> "
---

Cả bản client **Unity WebGL** lẫn file cấu hình **Remote Config** JSON đều được lưu trong các **S3 bucket riêng tư (private)** và phân phối toàn cầu qua HTTPS bằng **Amazon CloudFront** tích hợp **Origin Access Control (OAC)** (`SigningProtocol: sigv4`).

## 1. Template WebGL tùy chỉnh & Bản build `v1.4`

Template tùy chỉnh tại `Assets/WebGLTemplates/ZombieSlayer/index.html` cung cấp:
- Giao diện tối (dark theme) tối ưu tỷ lệ khung hình cao cho game bắn zombie.
- Cầu nối JavaScript cho **đăng nhập Google OAuth 2.0 popup** (`window.__zsOpenGooglePopup`) và **đăng xuất Cognito ngầm** (`window.__zsSilentCognitoLogout`).
- Tích hợp màn hình loading tùy chỉnh và đã loại bỏ logo splash mặc định của Unity.

Thông tin bản phát hành **`v1.4`** (`Build/WebGL/`, ~54.9 MB, 0 lỗi):
- Đường dẫn chơi trực tiếp: [https://d2w4ndgmfgugaz.cloudfront.net](https://d2w4ndgmfgugaz.cloudfront.net)
- Đã kiểm tra thực tế trả về `HTTP 200` và `productVersion: "1.4"` trực tiếp từ CloudFront.

![Zombie Slayer Live WebGL Game trên CloudFront](/images/5-Workshop/console/live-game-webgl.jpg)

*Giao diện game **Zombie Slayer** Unity WebGL chạy trực tiếp trên trình duyệt qua CloudFront (`https://d2w4ndgmfgugaz.cloudfront.net`) với đăng nhập Email/Mật khẩu, Quên mật khẩu OTP và Đăng nhập bằng Google.*

![Amazon S3 - 3 Bucket Private tại ap-southeast-1](/images/5-Workshop/console/s3-buckets-3.png)

*Ảnh chụp AWS Console xác nhận đủ 3 S3 bucket riêng tư (`analyticsdatabucket`, `remoteconfigbucket`, `webglbucket`) tại `ap-southeast-1`.*

![Amazon CloudFront - 2 Distributions đang hoạt động](/images/5-Workshop/console/cloudfront-distributions-2.png)

*Ảnh chụp AWS Console xác nhận cả 2 CloudFront Distribution (`d2w4ndgmfgugaz.cloudfront.net` cho WebGL và `dvye6y3rdjtas.cloudfront.net` cho Remote Config) đều ở trạng thái `Enabled`.*

## 2. Tự động triển khai WebGL (`deploy-webgl.ps1`)

Thay vì tải file thủ công lên S3 Console và xóa cache bằng tay, script `aws-backend/deploy-webgl.ps1` tự đọc Output từ CloudFormation, đồng bộ thư mục `Build/WebGL/` lên `WebGLBucket` và tạo invalidation trên CloudFront:

```powershell
cd D:\zombie-slayer\aws-backend
.\deploy-webgl.ps1
```

Bên trong, script thực hiện hai lệnh cốt lõi:

```powershell
aws s3 sync $BuildDir "s3://$bucket/" --delete --region $Region
aws cloudfront create-invalidation --distribution-id $distId --paths "/*"
```

## 3. Cập nhật Remote Config không cần build lại Unity (`deploy-remote-config.ps1`)

Các thông số cân bằng game nằm trong `aws-backend/remote-config/game-config.json` và được `RemoteConfigManager` trong Unity tải từ:

`https://dvye6y3rdjtas.cloudfront.net/game-config.json`

Mỗi khi chỉnh sửa máu zombie, tốc độ di chuyển hay hệ số thưởng, bạn chỉ cần chạy lệnh dưới đây để áp dụng tức thì mà không cần build lại WebGL:

```powershell
cd D:\zombie-slayer\aws-backend
.\deploy-remote-config.ps1
```

Script tải `game-config.json` với `Content-Type: application/json` lên `RemoteConfigBucket` và xóa cache đường dẫn `/game-config.json` trên `RemoteConfigCDN`.

**Bài học kinh nghiệm thực tế:** Luôn khởi tạo giá trị `maxHp` mặc định an toàn trên script/prefab kẻ địch trước khi ghi đè từ Remote Config. Trước đó trên WebGL, việc chưa khởi tạo `maxHp` khiến giá trị HP bị về 0 khi cấu hình tải sớm, làm cả 5 kỹ năng mất tác dụng. Khởi tạo phòng thủ đã khắc phục triệt để lỗi này.
