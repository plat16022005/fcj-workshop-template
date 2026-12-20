---
title: "Worklog Tuần 2"
date: 2026-10-05
weight: 1
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

* Tạo thành công tài khoản AWS Free Tier và thiết lập quản lý quyền truy cập với AWS IAM.
* Sử dụng thành thạo AWS Management Console và AWS CLI.
* Nắm vững kiến thức cơ bản và thực hành khởi tạo máy chủ ảo Amazon EC2, gắn ổ đĩa EBS.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   | - Chuẩn bị môi trường phát triển cho việc học AWS. <br> - Tạo tài khoản AWS Free Tier. <br> - Khám phá AWS Management Console.                                                                                         | 05/10/2026   | 05/10/2026      |
| 3   | - Tìm hiểu AWS Identity and Access Management (IAM). <br> - Thực hành tạo IAM user và gán quyền.                                            | 06/10/2026   | 06/10/2026      | <https://www.youtube.com/playlist?list=PL4NoNM0L1m72rjn5s7VzKnaqEK7UTpeGa/> |
| 4   | - Cài đặt AWS CLI. <br> - Cấu hình AWS CLI bằng thông tin xác thực IAM. <br> - Tìm hiểu về AWS CLI và các lệnh cơ bản: <br>&emsp; + Xác minh cấu hình. <br>&emsp; + Truy xuất các vùng AWS có sẵn. <br>&emsp; + Liệt kê IAM users. <br>&emsp; + Hiển thị cấu hình CLI. | 07/10/2026   | 07/10/2026      | <https://www.youtube.com/watch?v=PWAnY-w1SGQ&t=1s/> |
| 5   | - Tìm hiểu tổng quan dịch vụ Amazon EC2: <br>&emsp; + Các nhóm Instance Types. <br>&emsp; + Khái niệm AMI (Amazon Machine Image). <br>&emsp; + Lưu trữ khối với EBS (Elastic Block Store). <br>&emsp; + Địa chỉ IP tĩnh Elastic IP. <br> - Tìm hiểu các phương thức kết nối SSH vào EC2 instance. | 08/10/2026   | 08/10/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 6   | - **Thực hành:** <br>&emsp; + Khởi tạo EC2 instance với Amazon Linux. <br>&emsp; + Cấu hình Security Group và tạo Key Pair để kết nối SSH. <br>&emsp; + Kết nối từ xa vào instance thông qua SSH. <br>&emsp; + Tạo, gắn thêm và định dạng ổ đĩa EBS volume. <br>&emsp; + Cấp phát và liên kết Elastic IP với EC2 instance. | 09/10/2026   | 09/10/2026      | <https://cloudjourney.awsstudygroup.com/> |


### Kết quả đạt được tuần 2:

* Đã tạo thành công tài khoản AWS Free Tier và thiết lập các biện pháp bảo mật tài khoản.

* Nắm vững kiến thức về AWS IAM, tạo thành công IAM User, gán policy và phân quyền truy cập an toàn.

* Làm quen với AWS Management Console và biết cách tìm kiếm, cấu hình tài nguyên trực tiếp trên web.

* Cài đặt và cấu hình thành công AWS CLI trên máy tính cá nhân bao gồm: Access Key, Secret Key, Default Region.

* Sử dụng AWS CLI để thực hiện các thao tác quản lý:
  * Kiểm tra cấu hình xác thực
  * Truy xuất danh sách các AWS Regions
  * Liệt kê danh sách IAM Users
  * Quản lý Key Pairs và kiểm tra thông tin dịch vụ

* Hiểu rõ kiến trúc dịch vụ Amazon EC2, phân biệt các dòng Instance Types, AMI, ổ lưu trữ khối EBS và địa chỉ Elastic IP.

* Khởi tạo thành công EC2 instance, cấu hình Security Group, kết nối qua SSH bằng Key Pair, tạo và gắn ổ đĩa EBS volume cũng như liên kết Elastic IP.
