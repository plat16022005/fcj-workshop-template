---
title: "Worklog Tuần 6"
date: 2026-11-02
weight: 1
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Nắm vững Infrastructure as Code (IaC) với AWS CloudFormation và AWS SAM.
* Viết template SAM quản lý tập trung toàn bộ tài nguyên backend Zombie Slayer.
* Triển khai thành công stack backend đầu tiên lên Region ap-southeast-1.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------------------------------- |
| 2   | - Tìm hiểu AWS CloudFormation: <br>&emsp; + Template YAML, Parameters, Conditions, Resources, Outputs và các hàm nội tại. | 02/11/2026   | 02/11/2026      | <https://docs.aws.amazon.com/cloudformation/>                     |
| 3   | - Cài đặt AWS SAM CLI và tìm hiểu cách khai báo template serverless. <br> - Khởi tạo cấu trúc thư mục backend gồm template, cấu hình package và thư mục mã nguồn. | 03/11/2026   | 03/11/2026      | <https://docs.aws.amazon.com/serverless-application-model/>       |
| 4   | - Định nghĩa cấu hình chung cho Node.js 20, khai báo tài nguyên đầu tiên trong template (DynamoDB tables, API Gateway HTTP API, Lambda functions, S3 buckets, CloudFront OAC). | 04/11/2026   | 04/11/2026      | <https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-specification.html> |
| 5   | - Kiểm tra tính hợp lệ và build ứng dụng SAM. <br> - **Xử lý sự cố:** khắc phục lỗi tiến trình build Node.js bị treo do đóng gói đệ quy thư mục build bằng cách bổ sung file bỏ qua đóng gói. | 05/11/2026   | 05/11/2026      | <https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-build.html> |
| 6   | - **Thực hành:** <br>&emsp; + Triển khai stack backend tại ap-southeast-1 và lưu lại cấu hình mặc định. <br>&emsp; + Kiểm tra toàn bộ CloudFormation Resources và Outputs trên Console & CLI. | 06/11/2026   | 06/11/2026      | <https://cloudjourney.awsstudygroup.com/>                         |


### Kết quả đạt được tuần 6:

* Hiểu rõ lợi ích của Infrastructure as Code trong việc loại bỏ sai lệch khi cấu hình thủ công trên AWS Console.

* Xử lý thành công lỗi đóng gói đệ quy của AWS SAM CLI trên Node.js.

* Triển khai thành công stack backend Zombie Slayer tại ap-southeast-1 và thu được đầy đủ Outputs (API URL, User Pool ID, App Client ID và Region).
