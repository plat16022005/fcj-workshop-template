---
title: "Week 11 Worklog"
date: 2026-12-07
weight: 2
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

* Build an asynchronous gameplay telemetry pipeline using Amazon SQS (+ DLQ) and Amazon Data Firehose.
* Store date-partitioned NDJSON events in AES-256 encrypted S3 with an AWS Glue schema.
* Author 3 production SQL queries in Amazon Athena and integrate event tracking from Unity.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------- | ----------------------------------------------------------------- |
| 2   | - Design `AnalyticsQueue` with `AnalyticsDLQ` (`maxReceiveCount: 3`, 14-day retention) to isolate failures and keep API latency low. <br> - Write `ingestHandler` (`POST /analytics/event`) inside `src/analytics.mjs`. | 07/12/2026 | 07/12/2026      | <https://docs.aws.amazon.com/sqs/>                                |
| 3   | - Write `processHandler` (batch size 10, `Timeout: 30s`) with `ReportBatchItemFailures`. <br> - Configure **Amazon Data Firehose** (`AnalyticsDeliveryStream`) buffering 60s/1 MB to prefix `events/dt=!{timestamp:yyyy-MM-dd}/`. | 08/12/2026 | 08/12/2026      | <https://docs.aws.amazon.com/firehose/>                           |
| 4   | - Configure `AnalyticsDataBucket` (Block Public Access, SSE-S3 **AES-256**, `DenyInsecureTransport`, and 90-day Lifecycle expiry). <br> - Define Glue database `zombie_slayer_analytics` and external table `game_events` (`JsonSerDe`). | 09/12/2026 | 09/12/2026      | <https://docs.aws.amazon.com/glue/latest/dg/populate-data-catalog.html> |
| 5   | - Create Athena WorkGroup `zombie-slayer-backend-analytics` and 3 saved queries (`AWS::Athena::NamedQuery`): `LevelDifficultyAndWinRate`, `MostPickedSkillAndBuffCards`, `MostUsedWeapons`. | 10/12/2026 | 10/12/2026      | <https://docs.aws.amazon.com/athena/>                             |
| 6   | - Integrate `Assets/Scripts/AWS/AnalyticsManager.cs` in Unity tracking 5 events (`LevelStart`, `LevelComplete`, `DieAtWave`, `CardSelected`, `WeaponUsed`) and verify end-to-end ingestion to S3/Athena. | 11/12/2026 | 11/12/2026      | <https://cloudjourney.awsstudygroup.com/>                         |


### Week 11 Achievements:

* Delivered a complete serverless analytics pipeline `API Gateway → Lambda → SQS (+DLQ) → Lambda → Firehose → S3 → Glue → Athena` defined in `template.yaml`.

* Protected telemetry reliability using partial batch failure reporting (`ReportBatchItemFailures`) and DLQ isolation.

* Prepared 3 ready-to-run Athena SQL queries for level win rates, popular skill/buff cards, and weapon usage at near-$0/month cost.
