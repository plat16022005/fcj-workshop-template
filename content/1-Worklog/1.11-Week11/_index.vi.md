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
| 2   | - Thiết kế hàng đợi SQS kèm Dead-Letter Queue (thử lại tối đa 3 lần, lưu 14 ngày) để cô lập lỗi và tránh làm tăng độ trễ API. <br> - Viết hàm Lambda và API tiếp nhận sự kiện. | 07/12/2026   | 07/12/2026      | <https://docs.aws.amazon.com/sqs/>                                |
| 3   | - Viết hàm Lambda xử lý theo lô (10 sự kiện/lô, timeout 30 giây) hỗ trợ báo lỗi từng phần. <br> - Cấu hình **Amazon Data Firehose** đệm 60 giây / 1 MB và phân vùng tệp dữ liệu theo ngày. | 08/12/2026   | 08/12/2026      | <https://docs.aws.amazon.com/firehose/>                           |
| 4   | - Cấu hình S3 bucket phân tích (Block Public Access, mã hóa SSE-S3 **AES-256**, chính sách bắt buộc HTTPS và Lifecycle tự xóa sau 90 ngày). <br> - Khai báo database AWS Glue và bảng dữ liệu sự kiện JSON. | 09/12/2026   | 09/12/2026      | <https://docs.aws.amazon.com/glue/latest/dg/populate-data-catalog.html> |
| 5   | - Tạo Amazon Athena WorkGroup và 3 truy vấn SQL lưu sẵn phân tích độ khó/tỷ lệ thắng theo màn, thẻ kỹ năng/buff được chọn nhiều và vũ khí phổ biến. | 10/12/2026   | 10/12/2026      | <https://docs.aws.amazon.com/athena/>                             |
| 6   | - Tích hợp module gửi telemetry trong Unity theo dõi 5 sự kiện gameplay (bắt đầu màn, hoàn thành màn, thua tại wave, chọn thẻ, dùng vũ khí) và kiểm chứng luồng đầu-cuối tới S3 và Athena. | 11/12/2026   | 11/12/2026      | <https://cloudjourney.awsstudygroup.com/>                         |


### Kết quả đạt được tuần 11:

* Triển khai hoàn chỉnh pipeline phân tích game serverless (API Gateway → Lambda → SQS + DLQ → Lambda → Firehose → S3 → Glue → Athena) trong template SAM.

* Đảm bảo độ tin cậy dữ liệu nhờ cơ chế retry từng phần và hàng đợi DLQ không làm mất sự kiện âm thầm.

* Có sẵn 3 truy vấn SQL thực tế trên Athena phục vụ phân tích độ khó từng màn, thẻ kỹ năng được chọn nhiều và vũ khí phổ biến với chi phí gần như $0/tháng.
