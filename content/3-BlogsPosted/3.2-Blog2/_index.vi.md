---
title: "Blog 2"
date: 2026-12-05
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Bảo mật Unity WebGL: Đăng nhập Google OAuth 2.0 PKCE với Cognito Managed Login v2 và Chống hack phía Server

Khi đưa game Unity lên trình duyệt (WebGL), mọi dòng code C#/WASM đều nằm trên máy người dùng. Điều đó kéo theo hai bài toán bảo mật rất thực tế: **làm sao đăng nhập Google mượt mà mà không bị kẹt tài khoản cũ**, và **làm sao ngăn người chơi tự gọi API để gian lận vàng hoặc mở khóa màn**. Dưới đây là cách tôi giải quyết cả hai trong **Zombie Slayer**.

## 1. Bẫy "PreSignUp" khi kết hợp Email gốc và Google OAuth

Để người chơi đăng ký email/mật khẩu vào game ngay không cần xác minh thủ công, tôi gắn trigger Lambda `PreSignUpFunction` tự bật `autoConfirmUser = true`. Mọi thứ chạy ngon — cho tới khi bật đăng nhập Google!

Khi người dùng đăng nhập qua **Google**, Cognito vẫn gọi cùng hàm `PreSignUp` với `triggerSource` là `PreSignUp_ExternalProvider`. Nếu cứ set `autoConfirmUser = true` vô điều kiện, Cognito sẽ báo lỗi và chặn toàn bộ tài khoản liên kết. Giải pháp cực gọn trong `src/preSignup.mjs`:

```javascript
export const handler = async (event) => {
  if (event.triggerSource === "PreSignUp_SignUp") {
    event.response.autoConfirmUser = true;
    event.response.autoVerifyEmail = true;
  }
  return event;
};
```

## 2. Tại sao phải nâng cấp lên `ManagedLoginVersion: 2`?

Một lỗi khó chịu khác khi làm popup đăng nhập Google (`500×650` qua `GoogleAuthBridge.jslib` + `postMessage`): người chơi đăng nhập tài khoản Google A một lần, đăng xuất, bấm lại thì **bị tự động vào lại tài khoản A mà không hiện bảng chọn tài khoản**.

Nguyên nhân là giao diện **Cognito Hosted UI cũ (`ManagedLoginVersion: 1`) tự động cắt bỏ tham số `prompt=select_account`** trước khi redirect sang Google! Sau khi nâng cấp `ZombieSlayerUserPoolDomain` lên **`ManagedLoginVersion: 2`** kèm Managed Login branding mặc định và kết hợp đăng xuất ngầm qua hidden iframe (`window.__zsSilentCognitoLogout`), tham số `&prompt=select_account` được giữ nguyên tới `accounts.google.com` và người chơi đổi tài khoản Google hoàn toàn tự do.

## 3. Quên mật khẩu OTP không cần dựng mail server riêng

Bên cạnh Google OAuth 2.0 + PKCE (`GET /auth/oauth-config`, `POST /auth/google/exchange`), tài khoản email/mật khẩu cũng được tích hợp sẵn luồng **Quên mật khẩu OTP** ngay trong `StartGame.unity` qua hai endpoint `POST /auth/forgot-password` và `POST /auth/confirm-forgot-password` dùng trực tiếp cơ chế gửi mã OTP của Cognito.

## 4. Chống gian lận vàng & qua màn với DynamoDB TTL

Ở phiên bản đầu, client thắng màn gọi thẳng `POST /profile/gold` và `PATCH /profile/level`. Bất kỳ ai mở DevTools trình duyệt cũng có thể gửi `{"gold": 999999}` trong 3 giây.

Tôi đã **xóa bỏ hoàn toàn** hai route cũ này (trả về `HTTP 404`) và thay bằng luồng xác thực phiên đấu phía server dùng `MatchSessionsTable` (DynamoDB bật **TTL 1 giờ**):

1. **Bắt đầu màn chơi:** Unity gọi `POST /match/start { level }`. Server tạo `matchId` duy nhất gắn với `userId` từ JWT, lưu `startedAt` và `ttl = now + 3600`.
2. **Thắng màn:** Unity gọi `POST /match/finish { matchId, kills, score }`. Server kiểm tra đúng chủ sở hữu JWT, đảm bảo phiên chưa từng được trả thưởng, đối chiếu thời gian chơi thực tế trên server, đọc bảng thưởng từ S3 rồi mới tự cộng vàng và mở khóa màn tiếp theo.
3. **Tự dọn rác:** Nhờ TTL của DynamoDB, những phiên người chơi thoát ngang tự động bị xóa sau 1 giờ mà không cần viết cron job dọn dẹp.

## 5. Kết luận

Với game WebGL, quy tắc vàng luôn là: **không bao giờ tin dữ liệu nhạy cảm do trình duyệt tự tính**. Kết hợp Cognito `ManagedLoginVersion: 2` (OAuth 2.0 PKCE) và phiên đấu xác thực phía server có TTL giúp **Zombie Slayer** vừa dễ đăng nhập, vừa bảo vệ trọn vẹn kinh tế trong game.
