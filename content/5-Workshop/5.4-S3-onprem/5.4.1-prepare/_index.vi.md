---
title: "Xác thực, Đăng nhập Google PKCE & Quên mật khẩu OTP"
date: 2026-12-20
weight: 1
chapter: false
pre: " <b> 5.4.1. </b> "
---

**Zombie Slayer** hỗ trợ hai luồng định danh người chơi mượt mà dựa trên **Amazon Cognito User Pool** (`ap-southeast-1_OTUkSjem8`, gói `ESSENTIALS`) và hàm `AuthFunction` (`src/auth.mjs`).

## 1. Các Endpoint Xác thực

| Method & Route | Chức năng |
|---|---|
| `POST /auth/register` | Tạo tài khoản Cognito mới bằng email và mật khẩu |
| `POST /auth/login` | Đăng nhập qua `ALLOW_USER_PASSWORD_AUTH`, trả về ID/Access/Refresh token |
| `POST /auth/refresh` | Đổi refresh token lấy cặp JWT mới |
| `POST /auth/forgot-password` | Gửi mã OTP khôi phục mật khẩu qua email từ Cognito |
| `POST /auth/confirm-forgot-password` | Xác nhận mã OTP và đặt mật khẩu mới |
| `GET /auth/oauth-config` | Trả cấu hình Google OAuth, Cognito Hosted UI domain và client ID cho WebGL |
| `POST /auth/google/exchange` | Đổi Authorization Code + PKCE `code_verifier` lấy JWT của Cognito |

![Amazon API Gateway HTTP API v2 Routes và Authorizer](/images/5-Workshop/console/apigateway-routes.png)

*Ảnh chụp AWS Console của API Gateway HTTP API `zombie-slayer-backend (jquukmqknb)` hiển thị danh sách routes và JWT authorizer gắn trên endpoint bảo vệ như `GET /leaderboard`.*

## 2. Chặn trigger `PreSignUp` cho tài khoản liên kết Google

Tài khoản đăng ký trực tiếp bằng email được tự động xác nhận để người chơi vào game ngay. Tuy nhiên, khi đăng nhập bằng **Google**, Cognito vẫn gọi cùng hàm `PreSignUp` với `triggerSource` là `PreSignUp_ExternalProvider`. Nếu luôn gán `autoConfirmUser = true`, Cognito sẽ từ chối luồng đăng nhập liên kết.

File `aws-backend/src/preSignup.mjs` xử lý an toàn bằng điều kiện kiểm tra:

```javascript
export const handler = async (event) => {
  if (event.triggerSource === "PreSignUp_SignUp") {
    event.response.autoConfirmUser = true;
    event.response.autoVerifyEmail = true;
  }
  return event;
};
```

## 3. Luồng Google OAuth 2.0 + PKCE bằng Popup

Để giữ trải nghiệm chơi liền mạch mà không phải rời khỏi trang Unity WebGL:

1. Unity gọi `GET /auth/oauth-config` và sinh cặp PKCE `code_verifier` / `code_challenge`.
2. `Assets/WebGLTemplates/ZombieSlayer/index.html` cung cấp hàm `window.__zsOpenGooglePopup` (gọi qua `GoogleAuthBridge.jslib`), mở cửa sổ popup `500×650` trỏ tới `/oauth2/authorize` của Cognito kèm `identity_provider=Google` và `prompt=select_account` (tự dự phòng bằng redirect nếu trình duyệt chặn popup).
3. Sau khi người chơi chọn tài khoản Google, trang callback gửi mã `code` về cửa sổ game qua `window.postMessage`.
4. Unity gửi `{ code, codeVerifier, redirectUri }` lên `POST /auth/google/exchange`, nhận JWT, tải hoặc khởi tạo hồ sơ DynamoDB và chuyển vào menu chính.

## 4. Đăng xuất Cognito ngầm (Silent Logout)

Khi người chơi bấm Đăng xuất, `window.__zsSilentCognitoLogout` gọi endpoint `/logout` của Cognito trong một thẻ iframe ẩn để xóa session cookie mà không làm tải lại trang game, giúp lần đăng nhập tiếp theo luôn hiển thị bảng chọn tài khoản Google.

## 5. Quên mật khẩu (OTP)

Người chơi quên mật khẩu sử dụng trực tiếp hộp thoại OTP ngay trong màn `StartGame.unity`:
1. Nhập email → Unity gọi `POST /auth/forgot-password` (Cognito gửi mã OTP 6 chữ số qua email).
2. Nhập mã OTP + mật khẩu mới → Unity gọi `POST /auth/confirm-forgot-password`.
3. Đăng nhập lại ngay bằng mật khẩu mới.

![Amazon Cognito cấu hình Google Identity Provider](/images/5-Workshop/console/cognito-google-idp.png)

*Ảnh chụp AWS Console của Amazon Cognito User Pool hiển thị Google OAuth 2.0 Identity Provider (`openid email profile`) và bảng ánh xạ thuộc tính (`email`, `name`, `username`).*
