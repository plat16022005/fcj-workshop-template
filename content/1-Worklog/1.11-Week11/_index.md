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
| 2   | - Design an SQS analytics queue with a Dead-Letter Queue (3 retries, 14-day retention) to isolate failures and keep API latency low. <br> - Write the event ingestion Lambda and API endpoint. | 07/12/2026 | 07/12/2026      | <https://docs.aws.amazon.com/sqs/>                                |
| 3   | - Write the batch-processing Lambda (batch size 10, 30s timeout) with partial batch failure reporting. <br> - Configure **Amazon Data Firehose** buffering 60s/1 MB and partitioning output files by date. | 08/12/2026 | 08/12/2026      | <https://docs.aws.amazon.com/firehose/>                           |
| 4   | - Configure the private analytics S3 bucket (Block Public Access, SSE-S3 **AES-256**, HTTPS-only policy, and 90-day Lifecycle expiry). <br> - Define the AWS Glue database and external JSON events table. | 09/12/2026 | 09/12/2026      | <https://docs.aws.amazon.com/glue/latest/dg/populate-data-catalog.html> |
| 5   | - Create an Amazon Athena WorkGroup and 3 saved SQL queries covering level difficulty/win rates, popular skill/buff cards, and most used weapons. | 10/12/2026 | 10/12/2026      | <https://docs.aws.amazon.com/athena/>                             |
| 6   | - Integrate the analytics manager in Unity to track 5 gameplay events (level start, level complete, defeat wave, card selected, weapon used) and verify end-to-end ingestion to S3 and Athena. | 11/12/2026 | 11/12/2026      | <https://cloudjourney.awsstudygroup.com/>                         |


### Week 11 Achievements:

* Delivered a complete serverless analytics pipeline (API Gateway → Lambda → SQS + DLQ → Lambda → Firehose → S3 → Glue → Athena) managed in the SAM template.

* Protected telemetry reliability using partial batch failure reporting and DLQ isolation.

* Prepared 3 ready-to-run Athena SQL queries for level win rates, popular skill/buff cards, and weapon usage at near-$0/month cost.
