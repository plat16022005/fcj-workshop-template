---
title: "Security, IAM, Monitoring & Cost Control"
date: 2026-12-20
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

Production-readiness goes beyond working APIs. This section documents how **Zombie Slayer** enforces least-privilege IAM, protects S3 data, monitors system health, and keeps monthly spending inside Free Tier guardrails.

## 1. IAM & Least-Privilege Security

Every serverless component receives only the exact permissions it needs:

| Component | Granted Permissions | Protection Pattern |
|---|---|---|
| `MatchFunction` | CRUD on `MatchSessionsTable` & `UsersTable`; Read-only on `RemoteConfigBucket` | Cannot touch `LeaderboardTable`, `QuestsTable`, or analytics buckets |
| `LeaderboardFunction` | CRUD on `LeaderboardTable`; Read-only on `UsersTable` | Cannot modify player gold or unlocked levels |
| `ConfigFunction` | Read-only on `RemoteConfigBucket` | Zero DynamoDB access |
| `AnalyticsIngestFunction` | `SQSSendMessagePolicy` on `AnalyticsQueue` only | Cannot write directly to S3 or DynamoDB |
| `AnalyticsProcessorFunction` | `firehose:PutRecord` / `PutRecordBatch` on `AnalyticsDeliveryStream` only | Scoped to a single delivery stream ARN |
| `FirehoseDeliveryRole` | S3 read/write scoped strictly to `AnalyticsDataBucket` | Cannot access WebGL or Remote Config buckets |
| `PreSignUpPermission` | `lambda:InvokeFunction` from `cognito-idp.amazonaws.com` | Confused Deputy protection via `SourceArn` |
| `AlertSnsTopicPolicy` | `sns:Publish` from `cloudwatch.amazonaws.com` & `budgets.amazonaws.com` | Confused Deputy protection via `aws:SourceAccount` |

### S3 & Transport Security
- **Block Public Access** is enabled (`true` on all four flags) across `WebGLBucket`, `RemoteConfigBucket`, and `AnalyticsDataBucket`.
- **CloudFront OAC (`sigv4`)** restricts bucket reads strictly to each distribution's `AWS:SourceArn`.
- **Encryption & HTTPS-Only:** `AnalyticsDataBucket` enforces **AES-256** server-side encryption and includes an explicit `DenyInsecureTransport` policy denying any request where `aws:SecureTransport` is `false`.

## 2. Optional Edge Protection (AWS WAFv2)

`template.yaml` includes an optional `AWS::WAFv2::WebACL` (`ZombieSlayerWebACL`) attached to Cognito User Pool:
- **`RateLimitPerIp`:** Blocks IPs exceeding `500` requests per 5 minutes.
- **`AWSManagedRulesCommonRuleSet`:** Protects against common OWASP exploits and bad bots.

**Cost-Aware Default:** `EnableWaf` defaults to `"false"` so the stack stays within the AWS Free Tier. Flip it on for security demos by passing `-EnableWaf "true"` to `configure-google-auth.ps1`.

## 3. CloudWatch Dashboard & 6 Alarms

The stack provisions **`ZombieSlayer-Ops-Dashboard`** with 6 real-time widgets:
1. API Gateway Requests & Errors (`Count`, `4xx`, `5xx`)
2. API Gateway Latency (`Latency`, `IntegrationLatency`)
3. Lambda Errors (`Auth`, `Profile`, `Match`, `AnalyticsIngest`)
4. Lambda Duration Avg (`Auth`, `Profile`, `Match`, `AnalyticsIngest`)
5. DynamoDB Consumed Capacity (`UsersTable`, `MatchSessionsTable`)
6. Analytics SQS Queue & DLQ Depth

Six automated **CloudWatch Alarms** publish straight to **`AlertSnsTopic`**:

| Alarm Name | Metric & Threshold | Evaluation Window |
|---|---|---|
| `Api5xxAlarm` | API Gateway `5xx >= 5` | 1 × 5 minutes |
| `AuthFunctionErrorsAlarm` | Lambda `Errors >= 3` | 1 × 5 minutes |
| `AuthFunctionDurationAlarm` | Lambda `Duration Avg > 3000 ms` | 2 × 5 minutes |
| `ProfileFunctionErrorsAlarm` | Lambda `Errors >= 3` | 1 × 5 minutes |
| `MatchFunctionErrorsAlarm` | Lambda `Errors >= 3` | 1 × 5 minutes |
| `AnalyticsDlqAlarm` | SQS DLQ `ApproximateNumberOfMessagesVisible >= 1` | 1 × 5 minutes |

![Amazon CloudWatch Dashboard - ZombieSlayer-Ops-Dashboard](/images/5-Workshop/console/cloudwatch-dashboard.png)

*Live **`ZombieSlayer-Ops-Dashboard`** displaying all 6 real-time widgets: API Gateway requests/errors, latency, Lambda errors, Lambda duration, DynamoDB consumed capacity, and SQS/DLQ depth.*

![Amazon CloudWatch - 6 Operational Alarms (All OK)](/images/5-Workshop/console/cloudwatch-alarms-6.png)

*All 6 CloudWatch Alarms active and reporting **`OK`** state on the AWS Console.*

## 4. Cost Control with AWS Budgets

To prevent surprise bills, `MonthlyFreeTierBudget` (`zombie-slayer-backend-monthly-budget`) monitors monthly spend against a **$5 USD** limit and notifies `AlertSnsTopic` on two triggers:
- **ACTUAL spend > 80%** ($4.00)
- **FORECASTED spend > 100%** ($5.00)

![AWS Budgets - $5 Monthly Budget](/images/5-Workshop/console/aws-budgets.png)

*Live AWS Budgets dashboard showing `zombie-slayer-backend-monthly-budget` ($5.00 limit, **$0.00** used, `Healthy` / `OK` status).*

## 5. AWS Pricing Calculator Cost Estimation (`ap-southeast-1`)

Below is the actual **AWS Pricing Calculator** workload estimate (`Zombie-Slayer-Serverless-10K-MAU`, generated **December 24, 2026**, Region `ap-southeast-1` Singapore, before discounts and Always Free Tier deductions) alongside the **Demo / Student (< 500 MAU)** scale:

![AWS Pricing Calculator Workload Estimate - Zombie Slayer 10K MAU](/images/5-Workshop/5.5-Policy/pricing-calculator-10k-mau.png)

*AWS Pricing Calculator (`Before discount rates as of December 24, 2026`) showing **$10.13 USD/month** across 16 usage lines for ~10,000 MAU before subtracting Always Free allowances.*

| Service Category | AWS Service & Configuration | Demo / Student (< 500 MAU) | Production (~10,000 MAU, Calculator) | Pricing Basis / Free Tier Note |
|---|---|---:|---:|---|
| **Compute** | **AWS Lambda** (11 functions, 256 MB, x86, 2M req × 200 ms) | $0.00 | **$2.07** | Gross list price *(Always Free: 1M req + 400,000 GB-s/mo)* |
| **API Layer** | **API Gateway HTTP API v2** (JWT, throttling, 2M req) | $0.00 – $0.10 | **$2.50** | $1.25 / 1M req in `ap-southeast-1` *(12-mo Free Tier: 1M/mo)* |
| **Database** | **Amazon DynamoDB** (5 `PAY_PER_REQUEST` tables, 1 GB, 3M R / 1M W) | $0.00 | **$0.92** | Always Free: 25 GB storage; on-demand read/write |
| **Identity** | **Amazon Cognito** (`ESSENTIALS`, Google IdP, OTP, ~10K MAU) | $0.00 | **$0.02** | Always Free up to 10,000 MAUs ($0.015/MAU after; tested at 10,001) |
| **Storage & CDN** | **Amazon S3** (1 GB Standard, PUT/GET) + **2 CloudFront CDNs** (OAC) | $0.00 – $0.05 | **$0.11** | CloudFront 50 GB / 1M req = **$0.00** *(Always Free: 1 TB + 10M req/mo)* |
| **Live Ops & Queue** | **EventBridge Scheduler** + **SQS** (`AnalyticsQueue` + DLQ, 500K req) | $0.00 | **$0.20** | Gross SQS price *(Always Free: 1M SQS req & 14M schedules/mo)* |
| **Analytics Lake** | **Data Firehose** (~0.2 GB Direct PUT) + **Glue** + **Athena** (100 q × 10 MB) | $0.00 | **$0.01** | Firehose **$0.01** + Athena **$0.00** + Glue free (< 1M objects) |
| **Monitoring & Budgets** | **CloudWatch** (1 Dashboard, 6 Alarms, 1 GB logs) + **SNS** + **Budgets** | $0.00 | **$4.30** | Gross list price *(Always Free: 3 dashboards, 10 alarms, 5 GB logs, 2 budgets)* |
| **Security & IaC** | **AWS IAM** + **CloudFormation / SAM** | $0.00 | **$0.00** | Included at no extra charge |
| **Edge Protection *(opt.)*** | **AWS WAFv2** (`EnableWaf=false` default) | $0.00 | **$0.00** *(+$6–$8 if enabled)* | Disabled by default to keep cost minimal |
| **Estimated Total / mo** | **AWS Pricing Calculator (`Before discounts`, WAFv2 off)** | **~$0.00 – $0.15** | **$10.13** | *(Actual net bill lower after Always Free Tier credits)* |

*(Note: Because the stack is 100% serverless, idle compute and database costs drop close to **$0/month**, and dev/demo spending is guarded by a **$5/month AWS Budget** alert.)*

## 6. AWS Well-Architected Framework Review (5 Pillars)

Below is a practical self-assessment of **Zombie Slayer** against the five core AWS Well-Architected pillars, including current strengths, accepted trade-offs, and planned production improvements:

### Operational Excellence
- **Current Practice:** All 16 AWS resources are codified in `aws-backend/template.yaml` (AWS SAM), pre-validated via `npm run check` and `sam validate`, and deployed via repeatable scripts (`deploy-webgl.ps1`, `deploy-remote-config.ps1`, `configure-google-auth.ps1`). Operational visibility is centralized in `ZombieSlayer-Ops-Dashboard` (6 widgets) with 6 Alarms publishing to `AlertSnsTopic`.
- **Incident Response Flow:** When an alarm fires (e.g., `Api5xxAlarm` or `AnalyticsDlqAlarm`), the operator inspects the corresponding Lambda CloudWatch Log Group, checks DLQ message payloads, fixes the root cause in code/template, redeploys via `sam deploy`, and replays or purges resolved DLQ items.
- **Gaps & Next Steps:** Add automated CI/CD (GitHub Actions with OIDC) and explicit CloudWatch Log Group retention periods (e.g., 14–30 days).

### Security
- **Current Practice:** Least-privilege IAM roles per Lambda function; Confused Deputy protections (`aws:SourceArn`, `aws:SourceAccount`); S3 Block Public Access on all 3 buckets; CloudFront OAC (`sigv4`); SSE-S3 AES-256 encryption and `DenyInsecureTransport` policy; Cognito + Google OAuth 2.0 PKCE (`ManagedLoginVersion: 2`) + API Gateway JWT Authorizer; server-authoritative anti-cheat (`MatchSessionsTable` TTL verification); zero hardcoded credentials in source control.
- **Trade-offs & Next Steps:** `ZombieSlayerWebACL` (WAFv2) is disabled by default (`EnableWaf=false`) to stay in the Free Tier and can be toggled on instantly for production exposure. Future hardening includes storing OAuth client secrets in AWS Secrets Manager with scheduled rotation and enabling KMS CMKs where compliance requires custom key policies.

### Reliability
- **Current Practice:** Core managed services (**API Gateway, Lambda, DynamoDB, Cognito, S3, SQS**) provide built-in **Multi-AZ availability** without manual cluster administration. Gameplay telemetry uses **SQS + DLQ (`maxReceiveCount: 3`)**, `ReportBatchItemFailures`, and `AnalyticsDlqAlarm` to prevent silent data loss during transient Firehose throttling. Remote Config includes `ConfigFunction` as a fallback API if CDN fetch fails.
- **Recovery (RTO / RPO):** Because the entire infrastructure is declared in `aws-backend/template.yaml`, the application stack can be recreated cleanly in a fresh Region in minutes (**RTO < 15 minutes** for stateless compute/config).
- **Trade-offs & Next Steps:** The current deployment runs in a **single Region (`ap-southeast-1`)**. For production durability, enable **DynamoDB Point-in-Time Recovery (PITR)** on player progression tables (`UsersTable`, `LeaderboardTable`, `QuestsTable`), enable **S3 Versioning** on `RemoteConfigBucket`, and implement exponential backoff retries in the Unity client for transient network drops.

### Performance Efficiency
- **Current Practice:** Chose **API Gateway HTTP API v2** over REST API v1 for lower latency and cost; **Node.js 20 ESM** with modular AWS SDK v3 imports to shrink Lambda package size and reduce cold starts; **DynamoDB GSIs** (`GlobalScoreIndex`, `WeeklyScoreIndex`) to serve leaderboards with targeted queries instead of full table scans; **CloudFront CDN** edge caching for global WebGL & Remote Config delivery; **SQS async buffering** so telemetry never blocks API response times; **Firehose micro-batching** (`60s / 1 MB`) and **`events/dt=yyyy-MM-dd/` partitioning** so Athena scans only relevant days.
- **Scaling & Trade-offs:** Lambda (256 MB) and DynamoDB `PAY_PER_REQUEST` auto-scale on demand, while API Gateway throttling (`40` burst / `20` req/s) protects the demo budget. For high concurrent player launches, raise throttling limits, benchmark Lambda memory/duration tuning (e.g., AWS Lambda Power Tuning), and consider provisioned concurrency on latency-critical endpoints like `AuthFunction` if cold starts become noticeable.

### Cost Optimization
- **Current Practice:** Serverless pay-per-use architecture drives idle compute and database costs to **$0/month** (`~$0.00 – $0.15/mo` at demo scale, **`$10.13/mo`** gross in AWS Pricing Calculator at ~10,000 MAU — see Section 5 above). Uses DynamoDB `PAY_PER_REQUEST`, 1-hour TTL on ephemeral match sessions, 90-day S3 Lifecycle expiry on analytics logs, `EnableWaf=false` default, and a **$5/month AWS Budget** alert (80% actual / 100% forecasted).
- **Next Steps at Scale:** Convert Athena datasets from NDJSON to compressed **Parquet/Gzip** to cut storage and query scan costs, enforce CloudWatch Log Group retention limits, and evaluate DynamoDB Provisioned Capacity with auto-scaling once traffic becomes steady and predictable.
