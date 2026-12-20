---
title: "Worklog Tuần 11"
date: 2026-12-07
weight: 2
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* Xây dựng pipeline thu thập telemetry gameplay bất đồng bộ với Amazon SQS (+ DLQ) và Amazon Data Firehose.
* Lưu trữ dữ liệu NDJSON phân vùng theo ngày trên S3 mã hóa AES-256 kèm schema AWS Glue.
* Viết 3 truy vấn SQL phân tích trên Amazon Athena và tích hợp gửi sự kiện từ Unity client.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------------------------------- |
| 2   | - Thiết kế `AnalyticsQueue` kèm `AnalyticsDLQ` (`maxReceiveCount: 3`, lưu 14 ngày) để cô lập lỗi và tránh làm tăng độ trễ API. <br> - Viết `ingestHandler` (`POST /analytics/event`) trong `src/analytics.mjs`. | 07/12/2026   | 07/12/2026      | <https://docs.aws.amazon.com/sqs/>                                |
| 3   | - Viết `processHandler` (batch size 10, `Timeout: 30s`) hỗ trợ báo lỗi từng phần (`ReportBatchItemFailures`). <br> - Cấu hình **Amazon Data Firehose** (`AnalyticsDeliveryStream`) đệm 60s/1 MB và ghi theo tiền tố `events/dt=!{timestamp:yyyy-MM-dd}/`. | 08/12/2026   | 08/12/2026      | <https://docs.aws.amazon.com/firehose/>                           |
| 4   | - Cấu hình `AnalyticsDataBucket` (Block Public Access, mã hóa SSE-S3 **AES-256**, chính sách `DenyInsecureTransport` và Lifecycle tự xóa sau 90 ngày). <br> - Khai báo database Glue `zombie_slayer_analytics` và bảng external `game_events` dùng `JsonSerDe`. | 09/12/2026   | 09/12/2026      | <https://docs.aws.amazon.com/glue/latest/dg/populate-data-catalog.html> |
| 5   | - Tạo Athena WorkGroup `zombie-slayer-backend-analytics` và 3 truy vấn SQL lưu sẵn (`AWS::Athena::NamedQuery`): `LevelDifficultyAndWinRate`, `MostPickedSkillAndBuffCards`, `MostUsedWeapons`. | 10/12/2026   | 10/12/2026      | <https://docs.aws.amazon.com/athena/>                             |
| 6   | - Tích hợp `Assets/Scripts/AWS/AnalyticsManager.cs` trong Unity gửi 5 sự kiện (`LevelStart`, `LevelComplete`, `DieAtWave`, `CardSelected`, `WeaponUsed`) và kiểm chứng luồng đầu-cuối từ game tới S3/Athena. | 11/12/2026   | 11/12/2026      | <https://cloudjourney.awsstudygroup.com/>                         |


### Kết quả đạt được tuần 11:

* Triển khai hoàn chỉnh pipeline phân tích game serverless `API Gateway → Lambda → SQS (+DLQ) → Lambda → Firehose → S3 → Glue → Athena` trong `template.yaml`.

* Đảm bảo độ tin cậy dữ liệu nhờ cơ chế retry từng phần (`ReportBatchItemFailures`) và hàng đợi DLQ không làm mất sự kiện âm thầm.

* Có sẵn 3 truy vấn SQL thực tế trên Athena phục vụ phân tích độ khó từng màn, thẻ kỹ năng được chọn nhiều và vũ khí phổ biến với chi phí gần như $0/tháng.
