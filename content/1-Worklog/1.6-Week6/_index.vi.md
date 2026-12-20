---
title: "Worklog Tuần 6"
date: 2026-11-02
weight: 1
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Nắm vững Infrastructure as Code (IaC) với AWS CloudFormation và AWS SAM (`AWS::Serverless-2016-10-31`).
* Viết `aws-backend/template.yaml` quản lý tập trung toàn bộ tài nguyên backend Zombie Slayer.
* Triển khai thành công stack `zombie-slayer-backend` đầu tiên lên Region `ap-southeast-1`.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------------------------------- |
| 2   | - Tìm hiểu AWS CloudFormation: <br>&emsp; + Template YAML, `Parameters`, `Conditions`, `Resources`, `Outputs` và intrinsic functions (`!Ref`, `!Sub`, `!GetAtt`, `!If`). | 02/11/2026   | 02/11/2026      | <https://docs.aws.amazon.com/cloudformation/>                     |
| 3   | - Cài đặt AWS SAM CLI và tìm hiểu `Transform: AWS::Serverless-2016-10-31`. <br> - Khởi tạo cấu trúc thư mục `aws-backend/` với `template.yaml`, `package.json` và thư mục `src/`. | 03/11/2026   | 03/11/2026      | <https://docs.aws.amazon.com/serverless-application-model/>       |
| 4   | - Định nghĩa `Globals` cho Node.js 20, khai báo tài nguyên đầu tiên trong `template.yaml` (DynamoDB tables, API Gateway HTTP API, Lambda functions, S3 buckets, CloudFront OAC). | 04/11/2026   | 04/11/2026      | <https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-specification.html> |
| 5   | - Chạy `sam validate` và `sam build`. <br> - **Xử lý sự cố:** khắc phục lỗi `NodejsNpmBuilder:NpmPack` bị treo do `npm pack` đóng gói đệ quy `.aws-sam/build/` bằng cách bổ sung file `aws-backend/.npmignore`. | 05/11/2026   | 05/11/2026      | <https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-build.html> |
| 6   | - **Thực hành:** <br>&emsp; + Chạy `sam deploy --guided` tạo stack `zombie-slayer-backend` tại `ap-southeast-1` và lưu cấu hình vào `samconfig.toml`. <br>&emsp; + Kiểm tra toàn bộ CloudFormation Resources và Outputs trên Console & CLI. | 06/11/2026   | 06/11/2026      | <https://cloudjourney.awsstudygroup.com/>                         |


### Kết quả đạt được tuần 6:

* Hiểu rõ lợi ích của Infrastructure as Code trong việc loại bỏ sai lệch khi cấu hình thủ công trên AWS Console.

* Xử lý thành công lỗi đóng gói đệ quy của AWS SAM CLI trên Node.js bằng `.npmignore`.

* Triển khai thành công stack `zombie-slayer-backend` (`CREATE_COMPLETE`) tại `ap-southeast-1` và thu được đầy đủ Outputs (`ApiBaseUrl`, `UserPoolId`, `UserPoolClientId`, `AwsRegion`).
