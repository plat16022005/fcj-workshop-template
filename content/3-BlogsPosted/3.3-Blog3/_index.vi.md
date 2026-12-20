---
title: "Blog 3"
date: 2026-12-18
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Phân tích Hành vi Game & Kiểm soát Chi phí Serverless trên AWS: SQS, Data Firehose, Glue, Athena và CloudWatch

Làm game chạy được mới chỉ là một nửa chặng đường. Khi có người chơi thật, bạn cần trả lời những câu hỏi thực tế: *màn nào khó quá khiến người chơi bỏ cuộc? thẻ kỹ năng nào được chọn áp đảo? vũ khí nào ít ai đụng tới?* Và quan trọng hơn với sinh viên hay studio nhỏ: *làm sao đo được hết những thứ đó mà hóa đơn AWS hàng tháng vẫn tiệm cận $0?*

## 1. Pipeline Analytics tách biệt độ trễ khỏi gameplay

Nếu cho API `POST /analytics/event` ghi trực tiếp xuống S3 hoặc database, mỗi lần người chơi nhặt thẻ kỹ năng hay đổi vũ khí đều có nguy cơ bị khựng mạng. Kiến trúc trong **Zombie Slayer** đặt **Amazon SQS (+ DLQ)** làm bộ đệm bất đồng bộ:

```text
Unity (AnalyticsManager.cs)
  → POST /analytics/event (HTTP API v2 + JWT)
  → AnalyticsIngestFunction (đẩy vào SQS, trả response ngay)
  → AnalyticsQueue (+ AnalyticsDLQ sau 3 lần lỗi)
  → AnalyticsProcessorFunction (BatchSize 10, ReportBatchItemFailures)
  → Amazon Data Firehose (đệm 60s / 1 MB, prefix events/dt=YYYY-MM-DD/)
  → Amazon S3 (private, mã hóa AES-256, Lifecycle tự xóa sau 90 ngày)
  → AWS Glue (zombie_slayer_analytics.game_events)
  → Amazon Athena (WorkGroup: zombie-slayer-backend-analytics)
```

Nhờ `ReportBatchItemFailures`, nếu một bản ghi trong lô 10 sự kiện gặp lỗi tạm thời, Lambda chỉ thử lại đúng bản ghi đó. Sau 3 lần vẫn lỗi, bản ghi rơi vào `AnalyticsDLQ` và lập tức kích hoạt cảnh báo `AnalyticsDlqAlarm` qua CloudWatch + SNS — không mất dữ liệu âm thầm.

## 2. Ba truy vấn SQL thực tế trên Amazon Athena

Vì toàn bộ 3 câu query được khai báo sẵn dưới dạng `AWS::Athena::NamedQuery` trong `template.yaml`, bạn chỉ cần mở Athena và bấm **Run**:

**1. Tỷ lệ thắng & wave tử vong trung bình theo từng màn (`LevelDifficultyAndWinRate`):**
```sql
SELECT level,
       COUNT_IF(event_type = 'LevelStart') AS starts,
       COUNT_IF(event_type = 'LevelComplete') AS wins,
       COUNT_IF(event_type = 'DieAtWave') AS deaths,
       ROUND(100.0 * COUNT_IF(event_type = 'LevelComplete') / NULLIF(COUNT_IF(event_type = 'LevelStart'), 0), 2) AS win_rate_pct,
       ROUND(AVG(CASE WHEN event_type = 'DieAtWave' THEN wave END), 2) AS avg_death_wave
FROM game_events
GROUP BY level
ORDER BY level;
```

**2. Thẻ kỹ năng / buff được chọn nhiều nhất (`MostPickedSkillAndBuffCards`):**
```sql
SELECT card_name, is_buff, COUNT(*) AS pick_count
FROM game_events
WHERE event_type = 'CardSelected' AND card_name <> ''
GROUP BY card_name, is_buff
ORDER BY pick_count DESC;
```

**3. Vũ khí được trang bị nhiều nhất (`MostUsedWeapons`):**
```sql
SELECT weapon_name, COUNT(*) AS equip_count
FROM game_events
WHERE event_type = 'WeaponUsed' AND weapon_name <> ''
GROUP BY weapon_name
ORDER BY equip_count DESC;
```

Kết hợp cùng **Remote Config** (`game-config.json` trên S3 + CloudFront), bạn đọc số liệu từ Athena xong có thể chỉnh ngay độ khó zombie mà không cần rebuild bản WebGL.

## 3. Giám sát chủ động & khóa trần chi phí với CloudWatch + SNS + AWS Budgets

Để không phải ngày nào cũng mở Console kiểm tra tay, stack dựng sẵn:
- **`ZombieSlayer-Ops-Dashboard`** với 6 biểu đồ thời gian thực (API Requests/Errors, API Latency, Lambda Errors, Lambda Duration, DynamoDB Capacity, SQS Queue & DLQ).
- **6 CloudWatch Alarms** (`Api5xxAlarm`, `AuthFunctionErrorsAlarm`, `AuthFunctionDurationAlarm`, `ProfileFunctionErrorsAlarm`, `MatchFunctionErrorsAlarm`, `AnalyticsDlqAlarm`) gửi cảnh báo về **`AlertSnsTopic`**.
- **AWS Budgets (`zombie-slayer-backend-monthly-budget`)** đặt ngưỡng **$5/tháng**, tự báo qua SNS khi chi phí thực tế vượt **80% ($4)** hoặc dự báo vượt **100% ($5)**.
- **Lifecycle S3 90 ngày** tự động dọn file NDJSON cũ để tránh phình dung lượng lưu trữ và giảm lượng dữ liệu Athena phải quét.

## 4. Tổng kết

Bạn không cần một cụm Kafka hay kho dữ liệu Redshift đắt đỏ để có game analytics bài bản. Bộ công cụ serverless **SQS → Firehose → S3 → Glue → Athena + CloudWatch/Budgets** cho phép phân tích dữ liệu thật bằng SQL, phát hiện lỗi tức thì và giữ chi phí hoàn toàn trong tầm kiểm soát.
