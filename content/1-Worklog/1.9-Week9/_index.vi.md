---
title: "Worklog Tuần 9"
date: 2026-11-23
weight: 1
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Thiết kế lại giao diện tối (dark theme) đồng bộ cho StartGame, MainMenu, màn chơi và màn Loading.
* Khắc phục các lỗi gameplay quan trọng khi chạy trên nền tảng WebGL.
* Tự động hóa quy trình triển khai Unity WebGL lên Amazon S3 private + CloudFront OAC.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------------------------------- |
| 2   | - Làm lại UI theo tone tối cho `StartGame.unity`, `MainMenu.unity` và HUD trong các màn Level; sửa văn bản thân thiện với người chơi (bỏ thuật ngữ kỹ thuật AWS/IT) và căn chỉnh RectTransform đáp ứng nhiều tỷ lệ màn hình. | 23/11/2026   | 23/11/2026      | <https://docs.unity3d.com/Manual/UISystem.html>                   |
| 3   | - Thiết kế lại màn hình `Loading.unity` (`LoadingUIBuilder.cs`, `LoadingManager.cs`), bỏ logo Unity splash và chỉnh tỷ lệ khung hình WebGL trong `Assets/WebGLTemplates/ZombieSlayer/index.html`. | 24/11/2026   | 24/11/2026      | <https://docs.unity3d.com/Manual/webgl-templates.html>            |
| 4   | - **Gỡ lỗi WebGL:** tìm ra nguyên nhân cả 5 kỹ năng vô dụng trên WebGL do `maxHp` kẻ địch chưa khởi tạo khiến `RemoteConfigManager` ghi đè `hp = 0`; bổ sung khởi tạo phòng thủ và sửa `UAV.cs`, `AirSupportSkill.cs`, `LevelUpManager.cs`. | 25/11/2026   | 25/11/2026      | <https://docs.unity3d.com/Manual/webgl-debugging.html>            |
| 5   | - Sửa lỗi súng Shotgun kẹt đạn khi không đủ số đạn cần thiết và bổ sung tự động nạp lại đạn (`Gun.cs`, `Shotgun.cs`, `Soldier.cs`). <br> - Sửa lại thứ tự kịch bản màn 2 và màn 3 bị hoán đổi trong `GameplayDarkUIBuilder.cs`. | 26/11/2026   | 26/11/2026      |                                                                   |
| 6   | - Viết script tự động `aws-backend/deploy-webgl.ps1` (đồng bộ `Build/WebGL/` lên `WebGLBucket` và tạo CloudFront invalidation). <br> - Triển khai bản WebGL đầu tiên lên `https://d2w4ndgmfgugaz.cloudfront.net` và kiểm thử trên trình duyệt. | 27/11/2026   | 27/11/2026      | <https://docs.aws.amazon.com/cli/latest/reference/cloudfront/create-invalidation.html> |


### Kết quả đạt được tuần 9:

* Hoàn thiện giao diện dark theme đồng nhất trên toàn bộ các scene cùng template WebGL riêng và màn hình loading mới.

* Khắc phục triệt để lỗi HP kẻ địch về 0 trên WebGL giúp 5 kỹ năng hoạt động chính xác, sửa lỗi nạp đạn Shotgun và đúng thứ tự màn 2/3.

* Tự động hóa hoàn toàn việc deploy bản build Unity WebGL lên S3 private + CloudFront OAC qua một lệnh `.\deploy-webgl.ps1`.
