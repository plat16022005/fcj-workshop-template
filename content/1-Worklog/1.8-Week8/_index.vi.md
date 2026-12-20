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
| 2   | - Phát triển `src/shop.mjs` (`/shop/catalog`, `/shop/buy-character`, `/shop/select-character`, `/shop/upgrade-weapon`) đảm bảo server tự kiểm tra giá và quyền sở hữu. | 16/11/2026   | 16/11/2026      | <https://docs.aws.amazon.com/lambda/>                             |
| 3   | - Phát triển `src/leaderboard.mjs` (`/leaderboard/submit`, `/leaderboard`) truy vấn nhanh theo 2 GSI `GlobalScoreIndex` và `WeeklyScoreIndex`. <br> - Phát triển `src/quests.mjs` (`/quests`, `/quests/checkin`, `/quests/progress`, `/quests/claim`). | 17/11/2026   | 17/11/2026      | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html> |
| 4   | - Cấu hình **Amazon EventBridge Scheduler** (`ScheduleV2`) kích hoạt `src/scheduler.mjs`: <br>&emsp; + `DailyQuestReset` (`cron(0 17 * * ? *)`, 00:00 UTC+7). <br>&emsp; + `WeeklyLeaderboardReward` (`cron(0 17 ? * SUN *)`, Thứ Hai 00:00 UTC+7). | 18/11/2026   | 18/11/2026      | <https://docs.aws.amazon.com/scheduler/>                          |
| 5   | - Kiểm thử tích hợp đầu-cuối các API `ShopFunction`, `LeaderboardFunction`, `QuestsFunction`, `SchedulerFunction` và rà soát phân quyền IAM tối thiểu cho từng Lambda role. | 19/11/2026   | 19/11/2026      | <https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html> |
| 6   | - Xây dựng `remote-config/game-config.json`, `src/config.mjs` (API dự phòng) và phân phối qua `RemoteConfigBucket` + `RemoteConfigCDN` (`dvye6y3rdjtas.cloudfront.net`). <br> - Viết script `deploy-remote-config.ps1`. | 20/11/2026   | 20/11/2026      | <https://docs.aws.amazon.com/cloudfront/>                         |


### Kết quả đạt được tuần 8:

* Hoàn thiện trọn bộ tính năng backend game: Cửa hàng (`ShopFunction`), Bảng xếp hạng (`LeaderboardFunction`) và Nhiệm vụ hằng ngày (`QuestsFunction`).

* Tự động hóa thành công lịch reset nhiệm vụ hằng ngày và phát thưởng Top 3 hàng tuần bằng **EventBridge Scheduler** mà không cần máy chủ cron.

* Triển khai hệ thống **Remote Config** qua S3 private + CloudFront OAC cho phép thay đổi máu/tốc độ zombie và hệ số thưởng ngay lập tức bằng `deploy-remote-config.ps1`.
