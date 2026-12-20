---
title: "Tính năng Game, Phân tích & Triển khai WebGL"
date: 2026-12-20
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

Sau khi hạ tầng serverless đã sẵn sàng, phần này đi sâu vào **bốn lớp chức năng cốt lõi** biến **Zombie Slayer** từ một bản build Unity độc lập thành nền tảng game đám mây bảo mật, đo lường được và dễ vận hành.

## Nội dung trong phần này

- [5.4.1. Xác thực, Đăng nhập Google PKCE & Quên mật khẩu OTP](5.4.1-prepare/) — Cơ chế đăng ký gốc, đăng nhập Google qua cửa sổ popup cho phép chọn lại tài khoản (`ManagedLoginVersion: 2`), đăng xuất ngầm và khôi phục mật khẩu bằng OTP.
- [5.4.2. Chống hack Trận đấu, Cửa hàng, BXH & Nhiệm vụ](5.4.2-create-interface-enpoint/) — Xác thực phiên đấu phía server (`TTL` 1 giờ), khóa các API cộng vàng/mở màn trực tiếp và lịch tự động EventBridge Scheduler.
- [5.4.3. Hệ thống Phân tích Hành vi (SQS, Firehose, Glue & Athena)](5.4.3-test-endpoint/) — Thu thập telemetry bất đồng bộ, phân vùng S3 theo ngày, bảng Glue và 3 câu truy vấn SQL thực tế trên Athena.
- [5.4.4. Lưu trữ Unity WebGL & Phân phối CloudFront](5.4.4-dns-simulation/) — Build WebGL (`v1.4`), tự động đồng bộ S3 + xóa cache CloudFront và cập nhật Remote Config không cần build lại Unity.
