---
title: "Worklog Tuần 4"
date: 2026-10-19
weight: 1
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* Nắm vững kiến trúc mạng Amazon VPC, quy hoạch CIDR, phân chia Public/Private Subnet và định tuyến.
* Phân biệt rõ cơ chế lọc lưu lượng của Security Group và Network ACL.
* Hiểu cách thiết kế REST endpoint bảo mật bằng Amazon API Gateway HTTP API v2 (CORS, throttling, HTTPS).

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------------------------------- |
| 2   | - Tìm hiểu Amazon VPC: <br>&emsp; + Khối địa chỉ CIDR, Public Subnet, Private Subnet và Availability Zone. <br>&emsp; + Internet Gateway (IGW), NAT Gateway và Route Tables. | 19/10/2026   | 19/10/2026      | <https://docs.aws.amazon.com/vpc/>                                |
| 3   | - Tìm hiểu bảo mật tầng mạng: <br>&emsp; + So sánh Security Group (stateful) và Network ACL (stateless). <br>&emsp; + Nguyên tắc mở cổng tối thiểu và không phơi dịch vụ nội bộ ra internet. | 20/10/2026   | 20/10/2026      | <https://cloudjourney.awsstudygroup.com/>                         |
| 4   | - **Thực hành:** <br>&emsp; + Tạo VPC tùy chỉnh gồm 2 Public Subnet và 2 Private Subnet. <br>&emsp; + Gắn Internet Gateway, cấu hình Route Table và kiểm tra luồng kết nối giữa các subnet. | 21/10/2026   | 21/10/2026      | <https://cloudjourney.awsstudygroup.com/>                         |
| 5   | - Tìm hiểu Amazon API Gateway: so sánh REST API và **HTTP API v2**, cấu trúc route, stage và cơ chế JWT authorization. | 22/10/2026   | 22/10/2026      | <https://docs.aws.amazon.com/apigateway/>                         |
| 6   | - Thực hành tạo HTTP API v2 mẫu, cấu hình CORS cho Unity WebGL, thiết lập throttling (`ThrottlingBurstLimit: 40`, `ThrottlingRateLimit: 20`) và kiểm thử endpoint qua HTTPS bằng `curl`. | 23/10/2026   | 23/10/2026      | <https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api.html> |


### Kết quả đạt được tuần 4:

* Nắm vững quy hoạch CIDR, phân tách Public/Private Subnet, định tuyến qua IGW/NAT Gateway và mô hình phòng thủ nhiều lớp trong VPC.

* Phân biệt chính xác tình huống sử dụng Security Group (mức instance, stateful) và Network ACL (mức subnet, stateless).

* Hiểu lý do chọn **API Gateway HTTP API v2** thay vì REST API cho game backend serverless (độ trễ thấp hơn, chi phí rẻ hơn, hỗ trợ JWT authorizer sẵn).

* Cấu hình thành công CORS và throttling để bảo vệ API khỏi lưu lượng bất thường ngay tại cổng vào.
