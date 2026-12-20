---
title: "Worklog Tuần 10"
date: 2026-11-30
weight: 2
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Tích hợp đăng nhập Google OAuth 2.0 + PKCE cho phép mở cửa sổ popup chọn tài khoản khác nhau.
* Bổ sung chức năng Quên mật khẩu xác thực qua mã OTP email từ Amazon Cognito.
* Triển khai cơ chế chống hack vàng/qua màn bằng xác thực phiên đấu phía server với DynamoDB TTL.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------------------------------- |
| 2   | - Tạo OAuth 2.0 Web Client trên Google Cloud Console và thêm `GoogleIdentityProvider` vào `template.yaml` qua điều kiện `HasGoogleOAuth`. <br> - Viết script `configure-google-auth.ps1` truyền secret an toàn qua parameter overrides. | 30/11/2026   | 30/11/2026      | <https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-social-idp.html> |
| 3   | - **Gỡ lỗi OAuth liên kết:** bổ sung điều kiện `event.triggerSource === "PreSignUp_SignUp"` trong `src/preSignup.mjs` để không chặn đăng nhập Google (`PreSignUp_ExternalProvider`). <br> - Nâng cấp domain Cognito lên **`ManagedLoginVersion: 2`** kèm Managed Login branding để giữ nguyên `&prompt=select_account`. | 01/12/2026   | 01/12/2026      | <https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-managed-login.html> |
| 4   | - Xây dựng cầu nối popup OAuth (`window.__zsOpenGooglePopup` 500×650, `postMessage`, `GoogleAuthBridge.jslib`) và đăng xuất ngầm (`window.__zsSilentCognitoLogout`) trong template WebGL. <br> - Thêm route `GET /auth/oauth-config` và `POST /auth/google/exchange`. | 02/12/2026   | 02/12/2026      | <https://oauth.net/2/pkce/>                                       |
| 5   | - Triển khai luồng **Quên mật khẩu OTP** (`POST /auth/forgot-password`, `POST /auth/confirm-forgot-password`) và dựng giao diện nhập mã OTP trong `StartGame.unity` (`AuthUIManager.cs`). | 03/12/2026   | 03/12/2026      | <https://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_ForgotPassword.html> |
| 6   | - **Chống gian lận (Anti-Cheat):** viết `src/match.mjs` (`POST /match/start`, `POST /match/finish`) kết hợp `MatchSessionsTable` (TTL 1 giờ) để server kiểm tra thời gian chơi trước khi tự cộng vàng/mở khóa màn. <br> - Gỡ bỏ hoàn toàn route cũ `POST /profile/gold` và `PATCH /profile/level` (đã xác nhận trả `HTTP 404`). | 04/12/2026   | 04/12/2026      | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html> |


### Kết quả đạt được tuần 10:

* Đăng nhập Google OAuth 2.0 + PKCE hoạt động mượt mà trên cửa sổ popup, luôn cho phép chọn đổi tài khoản Google nhờ `ManagedLoginVersion: 2` và silent logout.

* Khắc phục lỗi trigger `PreSignUp` ảnh hưởng tới tài khoản liên kết Google.

* Hoàn thiện luồng Quên mật khẩu OTP ngay trong game mà không cần dịch vụ gửi mail ngoài.

* Loại bỏ lỗ hổng tự cộng vàng/qua màn từ phía client bằng phiên đấu xác thực server-side có TTL 1 giờ.
