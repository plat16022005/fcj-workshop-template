---
title: "Worklog Tuần 5"
date: 2026-10-26
weight: 1
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* Nắm vững mô hình thực thi serverless với AWS Lambda (Node.js 20 ESM) và AWS SDK v3.
* Hiểu thiết kế dữ liệu NoSQL trên Amazon DynamoDB (chế độ on-demand, Partition/Sort Key, GSI, TTL).
* Thiết kế xong lược đồ 5 bảng DynamoDB cho backend game **Zombie Slayer**.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------------------------------- |
| 2   | - Tìm hiểu AWS Lambda: <br>&emsp; + Vòng đời execution environment, cold start, timeout, memory và biến môi trường. <br>&emsp; + Viết hàm handler Node.js 20 chuẩn ES Modules. | 26/10/2026   | 26/10/2026      | <https://docs.aws.amazon.com/lambda/>                             |
| 3   | - Thực hành AWS SDK v3 dạng modular cho DynamoDB để giảm kích thước gói Lambda. <br> - Thiết lập script kiểm tra cú pháp nhanh trước khi triển khai. | 27/10/2026   | 27/10/2026      | <https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/>         |
| 4   | - Tìm hiểu Amazon DynamoDB: <br>&emsp; + Chế độ on-demand so với Provisioned capacity. <br>&emsp; + Primary Key, Global Secondary Index (GSI) và tính năng **Time To Live (TTL)**. | 28/10/2026   | 28/10/2026      | <https://docs.aws.amazon.com/dynamodb/>                           |
| 5   | - Thiết kế lược đồ 5 bảng DynamoDB cho Zombie Slayer: <br>&emsp; + Bảng người dùng và bảng kiểm tra trùng tên (không phân biệt chữ hoa/thường). <br>&emsp; + Bảng xếp hạng kèm 2 GSI cho bảng xếp hạng toàn cầu và theo tuần. <br>&emsp; + Bảng nhiệm vụ và bảng phiên đấu (bật TTL tự xóa sau 1 giờ). | 29/10/2026   | 29/10/2026      | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/best-practices.html> |
| 6   | - **Thực hành:** <br>&emsp; + Viết thử các thao tác CRUD và truy vấn trên bảng mẫu, so sánh tốc độ truy vấn theo GSI với quét toàn bảng. | 30/10/2026   | 30/10/2026      | <https://cloudjourney.awsstudygroup.com/>                         |


### Kết quả đạt được tuần 5:

* Viết thành thạo các hàm AWS Lambda bằng Node.js 20 ESM kết hợp AWS SDK v3 gọn nhẹ.

* Nắm vững tư duy thiết kế NoSQL trên DynamoDB theo access pattern thay vì chuẩn hóa bảng kiểu SQL.

* Hoàn thiện thiết kế 5 bảng DynamoDB chế độ on-demand cho Zombie Slayer, bao gồm kiểm tra trùng tên người chơi, 2 GSI cho bảng xếp hạng toàn cầu/tuần và TTL tự động dọn phiên đấu.
