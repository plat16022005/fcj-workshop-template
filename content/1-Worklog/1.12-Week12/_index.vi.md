---
title: "Worklog Tuần 12"
date: 2026-12-14
weight: 2
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu tuần 12:

* Thiết lập giám sát hệ thống toàn diện với Amazon CloudWatch Dashboard, 6 Alarms, Amazon SNS và AWS Budgets ($5/tháng).
* Rà soát bảo mật IAM tối thiểu, đóng gói bản phát hành cuối WebGL v1.4 trên CloudFront.
* Hoàn thiện 3 bài Blog kỹ thuật, Bản đề xuất (Proposal), tài liệu Workshop FCAJ và toàn bộ báo cáo thực tập song ngữ Anh – Việt.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------------------------------- |
| 2   | - Tạo CloudWatch Dashboard giám sát hệ thống (6 widgets) và 6 CloudWatch Alarms theo dõi lỗi API 5xx, lỗi/thời gian chạy của Lambda và hàng đợi lỗi phân tích dữ liệu. <br> - Gắn thông báo qua SNS, cảnh báo ngân sách AWS Budgets ($5/tháng: 80% thực tế / 100% dự báo) và tùy chọn WAFv2 (tắt mặc định). | 14/12/2026   | 14/12/2026      | <https://docs.aws.amazon.com/cloudwatch/> <br> <https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html> |
| 3   | - Rà soát phân quyền IAM tối thiểu cho từng Lambda, bảo vệ Confused Deputy và chính sách bắt buộc HTTPS cho các S3 bucket. <br> - Build và triển khai bản WebGL cuối v1.4 (54.9 MB, 0 lỗi), xác nhận tải ổn định trên CloudFront. | 15/12/2026   | 15/12/2026      | <https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html> |
| 4   | - Viết và biên tập 3 bài Blog kỹ thuật AWS song ngữ (Backend Serverless với SAM, Google OAuth PKCE & Anti-Cheat, Analytics Pipeline & Giám sát chi phí). | 16/12/2026   | 16/12/2026      | <https://www.facebook.com/groups/awsstudygroupfcj>                |
| 5   | - Hoàn thiện Bản đề xuất (Proposal) và toàn bộ tài liệu Workshop FCAJ song ngữ cho dự án Zombie Slayer Serverless WebGL on AWS. | 17/12/2026   | 17/12/2026      |                                                                   |
| 6   | - Rà soát đồng bộ song ngữ Worklog 12 tuần, Sự kiện đã tham gia, Tự đánh giá, Góp ý; chạy kiểm tra build website bằng Hugo không lỗi và chuẩn bị trình bày báo cáo cuối kỳ. | 18/12/2026   | 18/12/2026      | <https://gohugo.io/documentation/>                                |


### Kết quả đạt được tuần 12:

* Vận hành thành công hệ thống giám sát chủ động gồm CloudWatch Dashboard, 6 Alarms, SNS và AWS Budgets ($5/tháng), đồng thời giữ sẵn cấu hình AWS WAFv2 tùy chọn.

* Phát hành ổn định bản build WebGL cuối v1.4 trên CloudFront trên nền 16 dịch vụ AWS hoạt động thực tế.

* Hoàn chỉnh 100% báo cáo thực tập FCAJ song ngữ Anh – Việt (Worklog 12 tuần từ 01/10 đến 18/12/2026, Proposal, 3 bài Blog, 3 Events, Workshop 6 chương, Tự đánh giá và Đóng góp ý kiến).
