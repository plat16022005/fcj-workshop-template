---
title: "Blog 3"
date: 2026-12-18
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Serverless Game Analytics & Cost Control on AWS: SQS, Data Firehose, Glue, Athena & CloudWatch

Getting a game running in the browser is only half the job. Once players arrive, you need answers to real balancing questions: *Which level is frustratingly hard? Which skill card dominates picks? Which weapons are ignored?* And for students or solo developers, the follow-up question is just as important: *How do you track all of that while keeping your AWS bill near $0/month?*

## 1. Decoupling Telemetry Latency from Gameplay

Writing directly to S3 or a database inside `POST /analytics/event` risks adding latency to gameplay moments like picking upgrade cards or switching weapons. **Zombie Slayer** puts **Amazon SQS (+ DLQ)** in front as an asynchronous shock absorber:

```text
Unity (AnalyticsManager.cs)
  → POST /analytics/event (HTTP API v2 + JWT)
  → AnalyticsIngestFunction (enqueues & returns fast)
  → AnalyticsQueue (+ AnalyticsDLQ after 3 failed retries)
  → AnalyticsProcessorFunction (BatchSize 10, ReportBatchItemFailures)
  → Amazon Data Firehose (60s / 1 MB buffer, events/dt=YYYY-MM-DD/)
  → Amazon S3 (private, AES-256, 90-day Lifecycle expiry)
  → AWS Glue (zombie_slayer_analytics.game_events)
  → Amazon Athena (WorkGroup: zombie-slayer-backend-analytics)
```

With `ReportBatchItemFailures`, if one record in a batch of 10 hits a transient error, Lambda retries only that record. After 3 failed attempts it moves to `AnalyticsDLQ` and triggers `AnalyticsDlqAlarm` via CloudWatch + SNS — zero silent data loss.

## 2. Three Ready-to-Run Athena SQL Queries

All three queries are provisioned as `AWS::Athena::NamedQuery` resources inside `template.yaml`, ready to execute in Athena:

**1. Win rate & average death wave per level (`LevelDifficultyAndWinRate`):**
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

**2. Most picked skill and buff cards (`MostPickedSkillAndBuffCards`):**
```sql
SELECT card_name, is_buff, COUNT(*) AS pick_count
FROM game_events
WHERE event_type = 'CardSelected' AND card_name <> ''
GROUP BY card_name, is_buff
ORDER BY pick_count DESC;
```

**3. Most frequently equipped weapons (`MostUsedWeapons`):**
```sql
SELECT weapon_name, COUNT(*) AS equip_count
FROM game_events
WHERE event_type = 'WeaponUsed' AND weapon_name <> ''
GROUP BY weapon_name
ORDER BY equip_count DESC;
```

Paired with **Remote Config** (`game-config.json` served via S3 + CloudFront), you can inspect Athena results and rebalance enemy HP or rewards in seconds without rebuilding WebGL.

## 3. Proactive Monitoring & Cost Guardrails

Rather than checking the AWS Console manually every day, the stack ships with:
- **`ZombieSlayer-Ops-Dashboard`** featuring 6 real-time widgets (API Requests/Errors, API Latency, Lambda Errors, Lambda Duration, DynamoDB Capacity, SQS Queue & DLQ).
- **6 CloudWatch Alarms** (`Api5xxAlarm`, `AuthFunctionErrorsAlarm`, `AuthFunctionDurationAlarm`, `ProfileFunctionErrorsAlarm`, `MatchFunctionErrorsAlarm`, `AnalyticsDlqAlarm`) routing notifications to **`AlertSnsTopic`**.
- **AWS Budgets (`zombie-slayer-backend-monthly-budget`)** capped at **$5/month**, alerting via SNS at **80% actual ($4)** and **100% forecasted ($5)**.
- **90-day S3 Lifecycle rule** automatically expiring old NDJSON objects to minimize both storage and Athena scan costs.

## 4. Wrap-up

You do not need an expensive Kafka cluster or always-on Redshift warehouse to run serious game analytics. The serverless stack **SQS → Firehose → S3 → Glue → Athena + CloudWatch/Budgets** delivers SQL insights, instant failure alerting, and predictable near-zero cost.
