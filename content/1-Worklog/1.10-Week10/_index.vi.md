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
| 2   | - Tạo OAuth 2.0 Web Client trên Google Cloud Console và thêm cấu hình Google Identity Provider vào template SAM. <br> - Viết script PowerShell để truyền secret an toàn qua tham số khi triển khai. | 30/11/2026   | 30/11/2026      | <https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-social-idp.html> |
| 3   | - **Gỡ lỗi OAuth liên kết:** cập nhật Lambda trigger trước khi đăng ký chỉ chạy với tài khoản gốc để không chặn đăng nhập Google. <br> - Nâng cấp domain Cognito lên **Managed Login v2** kèm giao diện mặc định để luôn hiển thị bước chọn tài khoản Google. | 01/12/2026   | 01/12/2026      | <https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-managed-login.html> |
| 4   | - Xây dựng cầu nối popup OAuth và đăng xuất ngầm Cognito trong template WebGL. <br> - Thêm các API lấy cấu hình OAuth và đổi mã ủy quyền Google lấy token. | 02/12/2026   | 02/12/2026      | <https://oauth.net/2/pkce/>                                       |
| 5   | - Triển khai luồng **Quên mật khẩu OTP** ở backend và dựng giao diện nhập mã OTP trong màn StartGame. | 03/12/2026   | 03/12/2026      | <https://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_ForgotPassword.html> |
| 6   | - **Chống gian lận (Anti-Cheat):** xây dựng API bắt đầu và kết thúc trận đấu kết hợp bảng DynamoDB có TTL 1 giờ để server kiểm tra thời gian chơi trước khi tự cộng vàng và mở khóa màn. <br> - Gỡ bỏ hoàn toàn các route cũ cho phép client tự cộng vàng hoặc qua màn trực tiếp. | 04/12/2026   | 04/12/2026      | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html> |


### Kết quả đạt được tuần 10:

* Đăng nhập Google OAuth 2.0 + PKCE hoạt động mượt mà trên cửa sổ popup, luôn cho phép chọn đổi tài khoản Google nhờ Managed Login v2 và silent logout.

* Khắc phục lỗi trigger trước khi đăng ký ảnh hưởng tới tài khoản liên kết Google.

* Hoàn thiện luồng Quên mật khẩu OTP ngay trong game mà không cần dịch vụ gửi mail ngoài.

* Loại bỏ lỗ hổng tự cộng vàng/qua màn từ phía client bằng phiên đấu xác thực server-side có TTL 1 giờ.
