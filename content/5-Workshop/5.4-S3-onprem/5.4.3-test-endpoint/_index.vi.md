---
title: "Hệ thống Phân tích Hành vi (SQS, Firehose, Glue & Athena)"
date: 2026-12-20
weight: 3
chapter: false
pre: " <b> 5.4.3. </b> "
---

Để cân bằng độ khó màn chơi, đánh giá mức độ phổ biến của thẻ kỹ năng và theo dõi vũ khí được ưa chuộng mà không làm chậm game, **Zombie Slayer** đẩy dữ liệu telemetry qua một pipeline phân tích hoàn toàn serverless.

## 1. Kiến trúc Pipeline

```text
Unity Client (AnalyticsManager.cs)
   │  LevelStart | LevelComplete | DieAtWave | CardSelected | WeaponUsed
   ▼
POST /analytics/event  (API Gateway + Cognito JWT)
   ▼
AnalyticsIngestFunction  (trả phản hồi ngay sau khi đẩy vào queue)
   ▼
Amazon SQS: AnalyticsQueue  ──(sau 3 lần lỗi)──► AnalyticsDLQ ──► CloudWatch Alarm
   │  BatchSize: 10 + ReportBatchItemFailures
   ▼
AnalyticsProcessorFunction  (timeout: 30s)
   ▼
Amazon Data Firehose: AnalyticsDeliveryStream
   │  Đệm: 60s hoặc 1 MB  |  Tiền tố: events/dt=!{timestamp:yyyy-MM-dd}/
   ▼
Amazon S3: AnalyticsDataBucket  (Private, mã hóa AES-256, tự xóa sau 90 ngày)
   ▼
AWS Glue Data Catalog  (zombie_slayer_analytics.game_events)
   ▼
Amazon Athena  (WorkGroup: zombie-slayer-backend-analytics)
```

### Tại sao đặt SQS + DLQ trước Firehose?
- **Phản hồi client cực nhanh:** `AnalyticsIngestFunction` kết thúc ngay sau khi ghi message vào SQS.
- **Cô lập lỗi:** Khi Firehose bị giới hạn tốc độ tạm thời, `ReportBatchItemFailures` giúp Lambda chỉ thử lại đúng bản ghi bị lỗi.
- **Không mất dữ liệu âm thầm:** Bản ghi lỗi sau 3 lần thử sẽ chuyển vào `AnalyticsDLQ` (giữ 14 ngày) và lập tức kích hoạt `AnalyticsDlqAlarm` qua CloudWatch + SNS.

![Amazon SQS AnalyticsQueue và AnalyticsDLQ](/images/5-Workshop/console/sqs-queues.png)

*Ảnh chụp AWS Console xác nhận cả hai hàng đợi `AnalyticsQueue` và `AnalyticsDLQ` được mã hóa SSE-SQS và không có thông điệp tồn đọng.*

## 2. Schema sự kiện (`game_events`)

Bảng external của AWS Glue đọc dữ liệu NDJSON bằng `org.openx.data.jsonserde.JsonSerDe` với các cột:

`event_id`, `event_time`, `dt`, `user_id`, `event_type`, `level`, `wave`, `survival_seconds`, `zombies_killed`, `card_name`, `card_level`, `is_buff`, `weapon_name`, `is_win`, `match_id`, `client_version`.

Các sự kiện do `Assets/Scripts/AWS/AnalyticsManager.cs` gửi lên:
- `LevelStart`
- `LevelComplete`
- `DieAtWave`
- `CardSelected` (thẻ kỹ năng & buff như Aura, UAV, Landmine, Plane)
- `WeaponUsed`

## 3. Ba truy vấn SQL lưu sẵn trên Amazon Athena

Cả ba truy vấn đều được tạo sẵn trong WorkGroup **`zombie-slayer-backend-analytics`** (kết quả truy vấn lưu tại `s3://<AnalyticsDataBucket>/athena-results/`):

### `LevelDifficultyAndWinRate`
Thống kê tỷ lệ thắng, số lần thua và wave tử vong trung bình của từng màn:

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

### `MostPickedSkillAndBuffCards`
Tìm ra những thẻ kỹ năng/buff được người chơi ưu tiên chọn nhất:

```sql
SELECT card_name,
       is_buff,
       COUNT(*) AS pick_count
FROM game_events
WHERE event_type = 'CardSelected' AND card_name <> ''
GROUP BY card_name, is_buff
ORDER BY pick_count DESC;
```

### `MostUsedWeapons`
Đếm số lượt trang bị và sử dụng vũ khí qua mọi trận đấu:

```sql
SELECT weapon_name,
       COUNT(*) AS equip_count
FROM game_events
WHERE event_type = 'WeaponUsed' AND weapon_name <> ''
GROUP BY weapon_name
ORDER BY equip_count DESC;
```

Athena tính phí theo dung lượng dữ liệu quét (per TB) và `AnalyticsDataBucket` tự xóa log thô sau 90 ngày nhờ S3 Lifecycle, giúp chi phí phân tích cho đồ án/sinh viên gần như bằng **$0/tháng**.
