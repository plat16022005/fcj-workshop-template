---
title: "Worklog Tuần 7"
date: 2026-11-09
weight: 1
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Thiết lập hệ thống định danh người chơi bằng Amazon Cognito User Pool và App Client.
* Bảo vệ các endpoint thay đổi dữ liệu bằng JWT Authorizer trên API Gateway HTTP API v2.
* Tích hợp luồng đăng ký, đăng nhập, làm mới token và đồng bộ hồ sơ vào game client Unity.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------------------------------- |
| 2   | - Tìm hiểu Amazon Cognito User Pool (gói Essentials), App Client công khai không dùng secret, cùng luồng đăng nhập bằng mật khẩu và làm mới token. | 09/11/2026   | 09/11/2026      | <https://docs.aws.amazon.com/cognito/>                            |
| 3   | - Viết Lambda trigger trước khi đăng ký để tự động xác nhận tài khoản email giúp người chơi vào game ngay. <br> - Giới hạn quyền gọi Lambda chỉ cho User Pool nhằm chống Confused Deputy. | 10/11/2026   | 10/11/2026      | <https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-lambda-pre-sign-up.html> |
| 4   | - Xây dựng các API xác thực (đăng ký, đăng nhập, làm mới token) và API hồ sơ (xem hồ sơ, nâng cấp chỉ số). <br> - Gắn JWT Authorizer kiểm tra issuer/audience cho các route bảo vệ. | 11/11/2026   | 11/11/2026      | <https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html> |
| 5   | - Xây dựng client C# trong Unity để gửi HTTP request, lưu trữ JWT token và tự động làm mới token khi hết hạn. | 12/11/2026   | 12/11/2026      | <https://docs.unity3d.com/ScriptReference/Networking.UnityWebRequest.html> |
| 6   | - **Thực hành & Kiểm thử:** <br>&emsp; + Kết nối UI màn StartGame với Cognito. <br>&emsp; + Kiểm thử tạo tài khoản, chặn trùng tên người chơi, đăng nhập và nâng cấp chỉ số nhân vật. | 13/11/2026   | 13/11/2026      | <https://cloudjourney.awsstudygroup.com/>                         |


### Kết quả đạt được tuần 7:

* Hoàn thiện luồng xác thực người chơi an toàn với Amazon Cognito User Pool và JWT Authorizer trên API Gateway HTTP API v2.

* Tách biệt rõ dữ liệu hồ sơ người chơi và bảng kiểm tra trùng tên, server tự tính chi phí vàng khi nâng cấp chỉ số.

* Kết nối thành công Unity C# client với AWS backend để đăng ký, đăng nhập và đồng bộ tiến trình người chơi theo thời gian thực.
