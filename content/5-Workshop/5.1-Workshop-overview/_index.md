---
title: "Project Overview"
date: 2026-12-20
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

## Executive Summary

**Zombie Slayer** is a Unity 2D survival shooter deployed as a browser-playable WebGL game on AWS. This workshop demonstrates how a solo developer or small game studio can replace traditional always-on game servers with a **fully serverless, Infrastructure-as-Code (IaC) backend** built on **AWS SAM**.

The entire cloud stack (`zombie-slayer-backend`) runs in `ap-southeast-1` (Singapore), scales automatically from zero players to concurrent traffic spikes, protects player progression against client-side tampering, collects gameplay telemetry for data-driven level balancing, and delivers WebGL builds globally over HTTPS through Amazon CloudFront.

## Problem Statement

Building a modern web-based indie game introduces several engineering challenges:

- **Cost vs. Idle Time:** Running EC2 instances or managed databases 24/7 wastes budget when player traffic is sporadic or during development/testing phases.
- **Client-Side Cheating:** Unity WebGL code runs in the user's browser. Allowing the client to directly add gold or unlock levels (e.g., calling `POST /profile/gold`) makes progression trivial to forge.
- **Frictionless Onboarding:** Players expect both classic email/password accounts (with password recovery) and one-click **Google Sign-In**, including the ability to switch Google accounts cleanly.
- **Balancing Without Rebuilding:** Hardcoding enemy HP, wave difficulty, or reward multipliers requires a full Unity WebGL rebuild and redeploy for every tweak.
- **Lack of Telemetry & Ops Visibility:** Without structured analytics and alerting, developers cannot tell which level is too hard, which skill cards dominate, or when API errors spike.

## Solution: 16 Active AWS Services (+ Optional WAFv2)

The `zombie-slayer-backend` stack addresses every challenge above with managed, pay-per-use AWS services:

| # | AWS Service | Role in Zombie Slayer | Key Live Resource / Config |
|---|---|---|---|
| 1 | **Amazon Cognito** | Player identity, JWT issuance, Google OAuth 2.0 federation, OTP password reset | User Pool `ap-southeast-1_OTUkSjem8`, `ESSENTIALS`, `ManagedLoginVersion: 2` |
| 2 | **Amazon API Gateway (HTTP API v2)** | Managed REST endpoint, JWT authorization, CORS, throttling | `https://jquukmqknb.execute-api.ap-southeast-1.amazonaws.com` (`40` burst / `20` req/s) |
| 3 | **AWS Lambda** | Stateless backend business logic across 11 Node.js 20 functions | `PreSignUp`, `Auth`, `Profile`, `Match`, `Leaderboard`, `Shop`, `Quests`, `Config`, `Scheduler`, `AnalyticsIngest`, `AnalyticsProcessor` |
| 4 | **Amazon DynamoDB** | Low-latency NoSQL storage (`PAY_PER_REQUEST`) | 5 tables: `UsersTable`, `UsernamesTable`, `LeaderboardTable` (2 GSIs), `QuestsTable`, `MatchSessionsTable` (TTL 1h) |
| 5 | **Amazon S3** | Private storage for WebGL assets, remote config JSON, and analytics lake | 3 private buckets (`WebGLBucket`, `RemoteConfigBucket`, `AnalyticsDataBucket` w/ AES-256 + 90-day lifecycle) |
| 6 | **Amazon CloudFront** | Global HTTPS CDN with Origin Access Control (OAC) | WebGL (`d2w4ndgmfgugaz.cloudfront.net`), Remote Config (`dvye6y3rdjtas.cloudfront.net`) |
| 7 | **Amazon EventBridge Scheduler** | Automated Live Ops cron schedules | `DailyQuestReset` (`00:00 UTC+7`), `WeeklyLeaderboardReward` (Mon `00:00 UTC+7`) |
| 8 | **Amazon SQS** | Asynchronous buffering & retry isolation for gameplay telemetry | `AnalyticsQueue` + `AnalyticsDLQ` (`maxReceiveCount: 3`) |
| 9 | **Amazon Data Firehose** | Micro-batching NDJSON events into date-partitioned S3 objects | `AnalyticsDeliveryStream` (`events/dt=!{timestamp:yyyy-MM-dd}/`, 60s / 1 MB) |
| 10 | **AWS Glue Data Catalog** | Schema metadata registry for serverless SQL querying | Database `zombie_slayer_analytics`, external table `game_events` |
| 11 | **Amazon Athena** | Serverless SQL analytics over S3 NDJSON data | WorkGroup `zombie-slayer-backend-analytics` + 3 saved queries |
| 12 | **Amazon CloudWatch** | Metrics, Lambda logs, dashboard, and threshold alarms | `ZombieSlayer-Ops-Dashboard` + 6 Alarms |
| 13 | **Amazon SNS** | Pub/sub fan-out for operational & billing alerts | `AlertSnsTopic` |
| 14 | **AWS Budgets** | Monthly spend guardrails for Free Tier safety | `zombie-slayer-backend-monthly-budget` ($5/mo, 80% actual / 100% forecasted) |
| 15 | **AWS IAM** | Least-privilege execution roles, OAC policies, Confused Deputy protection | Per-Lambda roles, `FirehoseDeliveryRole`, `aws:SourceArn` / `aws:SourceAccount` |
| 16 | **AWS CloudFormation & SAM** | Reproducible Infrastructure as Code and single-command deployments | `aws-backend/template.yaml` + `samconfig.toml` |
| *Opt.* | **AWS WAFv2** | Rate limiting (500 req/5m/IP) & AWS Managed Common Rule Set on Cognito | `ZombieSlayerWebACL` (disabled by default via `EnableWaf=false` to save cost) |

## End-to-End Architecture Diagram

![Zombie Slayer End-to-End AWS Serverless Architecture](/images/5-Workshop/5.1-Workshop-overview/zombie-slayer-architecture.png)

*End-to-end 100% serverless architecture of Zombie Slayer in `ap-southeast-1`: static & remote config delivery via 2 CloudFront CDNs (OAC), authenticated gameplay APIs via API Gateway + Cognito (Google OAuth 2.0 PKCE & OTP) + 11 Lambda functions + 5 DynamoDB tables + EventBridge Scheduler, telemetry lake via SQS → Lambda → Firehose → S3 → Glue → Athena, and observability via CloudWatch + Budgets → SNS.*

## Estimated Operating Cost

- **Demo / Student scale (< 500 MAU, Free Tier):** **`~$0.00 – $0.60 / month`** (guarded by a $5/month AWS Budget alert).
- **Production scale (~10,000 MAU, WAFv2 disabled):** **`~$6.20 – $10.00 / month`** *(+~$6.00/month if `EnableWaf=true` is enabled)*.

See the full service-by-service cost breakdown in [5.5. Security, IAM, Monitoring & Cost Control](../5.5-policy/).

{{% notice tip %}}
All Lambda functions, DynamoDB tables, queues, and S3 buckets are defined in a single `aws-backend/template.yaml` file. You can deploy or update the entire backend in under two minutes with `sam build` and `sam deploy`.
{{% /notice %}}
