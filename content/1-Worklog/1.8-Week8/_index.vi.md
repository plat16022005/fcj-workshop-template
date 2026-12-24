---
title: "Worklog Tuần 8"
date: 2026-11-16
weight: 1
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Phát triển đầy đủ các API tính năng game gồm Cửa hàng, Bảng xếp hạng và Nhiệm vụ hằng ngày.
* Tự động hóa tác vụ Live Ops bằng Amazon EventBridge Scheduler.
* Xây dựng hệ thống Remote Config qua S3 private + CloudFront để cân bằng game không cần rebuild Unity.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------------------------------- |
| 2   | - Phát triển các API Cửa hàng (danh mục, mua/chọn nhân vật, nâng cấp vũ khí) đảm bảo server tự kiểm tra giá và quyền sở hữu. | 16/11/2026   | 16/11/2026      | <https://docs.aws.amazon.com/lambda/>                             |
| 3   | - Phát triển các API Bảng xếp hạng (gửi điểm, xem xếp hạng) truy vấn nhanh theo 2 GSI toàn cầu và theo tuần. <br> - Phát triển các API Nhiệm vụ hằng ngày (xem danh sách, điểm danh, cập nhật tiến độ, nhận thưởng). | 17/11/2026   | 17/11/2026      | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html> |
| 4   | - Cấu hình **Amazon EventBridge Scheduler** kích hoạt tự động các tác vụ Live Ops: <br>&emsp; + Reset nhiệm vụ hằng ngày lúc 00:00 UTC+7. <br>&emsp; + Phát thưởng bảng xếp hạng tuần vào Thứ Hai lúc 00:00 UTC+7. | 18/11/2026   | 18/11/2026      | <https://docs.aws.amazon.com/scheduler/>                          |
| 5   | - Kiểm thử tích hợp đầu-cuối các API Cửa hàng, Bảng xếp hạng, Nhiệm vụ, Scheduler và rà soát phân quyền IAM tối thiểu cho từng Lambda role. | 19/11/2026   | 19/11/2026      | <https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html> |
| 6   | - Xây dựng file cấu hình cân bằng game (JSON), API dự phòng và phân phối qua S3 private + CloudFront. <br> - Viết script PowerShell để cập nhật cấu hình nhanh chóng. | 20/11/2026   | 20/11/2026      | <https://docs.aws.amazon.com/cloudfront/>                         |


### Kết quả đạt được tuần 8:

* Hoàn thiện trọn bộ tính năng backend game: Cửa hàng, Bảng xếp hạng và Nhiệm vụ hằng ngày.

* Tự động hóa thành công lịch reset nhiệm vụ hằng ngày và phát thưởng Top 3 hàng tuần bằng **EventBridge Scheduler** mà không cần máy chủ cron.

* Triển khai hệ thống **Remote Config** qua S3 private + CloudFront OAC cho phép thay đổi máu/tốc độ zombie và hệ số thưởng ngay lập tức bằng một script triển khai.
