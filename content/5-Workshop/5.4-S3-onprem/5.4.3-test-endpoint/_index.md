---
title: "Game Analytics Pipeline (SQS, Firehose, Glue & Athena)"
date: 2026-12-20
weight: 3
chapter: false
pre: " <b> 5.4.3. </b> "
---

To balance level difficulty, evaluate skill card popularity, and monitor weapon usage without slowing down gameplay, **Zombie Slayer** streams telemetry through a fully serverless analytics pipeline.

## 1. Pipeline Architecture

```text
Unity Client (AnalyticsManager.cs)
   │  LevelStart | LevelComplete | DieAtWave | CardSelected | WeaponUsed
   ▼
POST /analytics/event  (API Gateway + Cognito JWT)
   ▼
AnalyticsIngestFunction  (returns immediately after enqueue)
   ▼
Amazon SQS: AnalyticsQueue  ──(after 3 failed attempts)──► AnalyticsDLQ ──► CloudWatch Alarm
   │  BatchSize: 10 + ReportBatchItemFailures
   ▼
AnalyticsProcessorFunction  (timeout: 30s)
   ▼
Amazon Data Firehose: AnalyticsDeliveryStream
   │  Buffer: 60s or 1 MB  |  Prefix: events/dt=!{timestamp:yyyy-MM-dd}/
   ▼
Amazon S3: AnalyticsDataBucket  (Private, AES-256, 90-day lifecycle expiry)
   ▼
AWS Glue Data Catalog  (zombie_slayer_analytics.game_events)
   ▼
Amazon Athena  (WorkGroup: zombie-slayer-backend-analytics)
```

### Why SQS + DLQ Before Firehose?
- **Fast Client Response:** `AnalyticsIngestFunction` finishes quickly after sending one SQS message.
- **Fault Isolation:** Transient Firehose throttling or downstream errors trigger partial batch retries via `ReportBatchItemFailures`.
- **Zero Silent Data Loss:** Messages failing 3 times move to `AnalyticsDLQ` (14-day retention) and immediately trigger `AnalyticsDlqAlarm` via CloudWatch + SNS.

![Amazon SQS AnalyticsQueue and AnalyticsDLQ](/images/5-Workshop/console/sqs-queues.png)

*Live AWS Console screenshot verifying both `AnalyticsQueue` and `AnalyticsDLQ` with SSE-SQS encryption enabled and zero stuck messages.*

## 2. Tracked Event Schema (`game_events`)

The Glue external table reads NDJSON records using `org.openx.data.jsonserde.JsonSerDe` with columns:

`event_id`, `event_time`, `dt`, `user_id`, `event_type`, `level`, `wave`, `survival_seconds`, `zombies_killed`, `card_name`, `card_level`, `is_buff`, `weapon_name`, `is_win`, `match_id`, `client_version`.

Events emitted by `Assets/Scripts/AWS/AnalyticsManager.cs`:
- `LevelStart`
- `LevelComplete`
- `DieAtWave`
- `CardSelected` (skills & buff cards such as Aura, UAV, Landmine, Plane)
- `WeaponUsed`

## 3. Production Athena Named Queries

All three SQL queries are provisioned automatically in WorkGroup **`zombie-slayer-backend-analytics`** (query results saved under `s3://<AnalyticsDataBucket>/athena-results/`):

### `LevelDifficultyAndWinRate`
Shows which levels are too difficult and the average wave where players die:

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
Identifies dominant or under-picked upgrade cards:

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
Measures weapon equip/usage counts across all matches:

```sql
SELECT weapon_name,
       COUNT(*) AS equip_count
FROM game_events
WHERE event_type = 'WeaponUsed' AND weapon_name <> ''
GROUP BY weapon_name
ORDER BY equip_count DESC;
```

Because Athena charges per terabyte scanned and `AnalyticsDataBucket` automatically expires raw events after 90 days via S3 Lifecycle rules, hobby/student projects pay virtually **$0/month** while retaining full SQL analytics power.
