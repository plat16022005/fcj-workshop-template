---
title: "Worklog Tuần 3"
date: 2026-10-12
weight: 1
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* Nắm vững kiến trúc lưu trữ đối tượng với Amazon S3, mã hóa dữ liệu và quy tắc vòng đời (Lifecycle).
* Hiểu cách bảo mật bucket private bằng Block Public Access và Bucket Policy.
* Thực hành phân phối nội dung tĩnh toàn cầu qua HTTPS bằng Amazon CloudFront kết hợp Origin Access Control (OAC).

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------------------------------- |
| 2   | - Tìm hiểu tổng quan Amazon S3: <br>&emsp; + Bucket, Object, Prefix và các lớp lưu trữ (Storage Classes). <br>&emsp; + Cơ chế độ bền 11 số 9 và tính sẵn sàng. <br> - Thực hành tạo bucket và tải tệp bằng AWS Console & CLI. | 12/10/2026   | 12/10/2026      | <https://docs.aws.amazon.com/s3/>                                 |
| 3   | - Tìm hiểu bảo mật S3: <br>&emsp; + Cấu hình `PublicAccessBlockConfiguration` (4 cờ chặn truy cập công khai). <br>&emsp; + Mã hóa dữ liệu phía server (SSE-S3 AES-256). <br>&emsp; + Chính sách bắt buộc HTTPS (`aws:SecureTransport`). | 13/10/2026   | 13/10/2026      | <https://cloudjourney.awsstudygroup.com/>                         |
| 4   | - Tìm hiểu S3 Lifecycle Rules để tự động chuyển lớp lưu trữ và hết hạn dữ liệu cũ (ứng dụng cho log hết hạn sau 90 ngày). <br> - Thực hành đồng bộ thư mục cục bộ lên S3 với `aws s3 sync --delete`. | 14/10/2026   | 14/10/2026      | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html> |
| 5   | - Tìm hiểu Amazon CloudFront (CDN): <br>&emsp; + Edge Locations, Cache Behavior, TTL và Cache Invalidation. <br>&emsp; + So sánh OAI cũ và **Origin Access Control (OAC)** dùng chữ ký SigV4. | 15/10/2026   | 15/10/2026      | <https://docs.aws.amazon.com/cloudfront/>                         |
| 6   | - **Thực hành:** <br>&emsp; + Dựng website tĩnh trên S3 private. <br>&emsp; + Tạo CloudFront Distribution với OAC (`SigningProtocol: sigv4`) và gắn Bucket Policy giới hạn `AWS:SourceArn`. <br>&emsp; + Kiểm tra truy cập HTTPS và xóa cache với `create-invalidation`. | 16/10/2026   | 16/10/2026      | <https://cloudjourney.awsstudygroup.com/>                         |


### Kết quả đạt được tuần 3:

* Hiểu rõ cách tổ chức, mã hóa và quản lý chi phí lưu trữ trên Amazon S3 bằng Storage Classes và Lifecycle Rules.

* Nắm vững mô hình bảo mật bucket riêng tư bằng Block Public Access, Bucket Policy và điều kiện bắt buộc HTTPS (`aws:SecureTransport`).

* Triển khai thành công website tĩnh truy cập qua HTTPS bằng Amazon CloudFront kết hợp Origin Access Control (OAC), ngăn hoàn toàn truy cập trực tiếp vào S3.

* Thành thạo các lệnh AWS CLI quản lý S3 và CloudFront (`aws s3 cp`, `aws s3 sync --delete`, `aws cloudfront create-invalidation`).
