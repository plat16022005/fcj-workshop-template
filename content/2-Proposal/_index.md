---
title: "Proposal"
date: 2026-10-15
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

In this section, I summarize the goals, architecture, and roadmap of the project built during my **First Cloud AI Journey** internship.

# Zombie Slayer — Serverless WebGL Game Platform on AWS
## A Unified AWS Serverless Backend Solution for a 2D Survival Shooter

### 1. Executive Summary
**Zombie Slayer** is a Unity 2D survival shooter delivered directly in the browser via WebGL. The project implements a **100% serverless AWS backend** (`zombie-slayer-backend`, Region `ap-southeast-1`) defined entirely as Infrastructure as Code with **AWS SAM**, supporting player authentication (email/password, Google OAuth 2.0 PKCE, Forgot Password OTP), cloud progression sync, shop, leaderboards, scheduled daily/weekly quests, anti-cheat match verification, SQL gameplay analytics, and global HTTPS delivery via Amazon CloudFront.

### 2. Problem Statement
*Current Challenges*
Indie games and student WebGL projects commonly run into four cloud engineering bottlenecks:
- Always-on EC2 servers or relational databases waste money during development and sporadic traffic.
- Because Unity WebGL runs inside the browser, letting the client directly call gold or level-unlock APIs makes cheating trivial.
- Players expect convenient onboarding (one-click Google sign-in, switching Google accounts cleanly, OTP password reset) and live balance updates without rebuilding WebGL.
- Without telemetry and ops alerts, developers lack visibility into level difficulty, popular cards/weapons, API errors, or surprise cloud bills.

*Solution*
The platform combines **16 active AWS services** (plus optional **AWS WAFv2**): Amazon Cognito (`ManagedLoginVersion: 2`, Google IdP, OTP), API Gateway HTTP API v2 (JWT Authorizer, throttling), 11 AWS Lambda functions (Node.js 20 ESM), 5 DynamoDB tables (`PAY_PER_REQUEST`, 2 GSIs, 1-hour TTL), 3 private S3 buckets, 2 CloudFront distributions with OAC (`sigv4`), EventBridge Scheduler, SQS + DLQ, Data Firehose, AWS Glue, Amazon Athena, CloudWatch Dashboard & 6 Alarms, SNS, AWS Budgets, least-privilege IAM, and CloudFormation/SAM.

*Benefits and ROI*
At idle, compute and database costs drop to **$0**. Full stack redeployment takes under two minutes via `template.yaml`, balance tweaks via Remote Config take seconds without rebuilding Unity, and monthly spend is guarded by a $5/month AWS Budget alert.

### 3. Solution Architecture
Player traffic is cleanly separated into three serverless flows:
- **Static Assets & Remote Config:** The browser fetches WebGL (`v1.4`) and `game-config.json` over HTTPS from 2 CloudFront distributions backed by private S3 buckets via OAC.
- **API & Identity:** Players sign in via Cognito (native email/password or Google OAuth 2.0 PKCE popup) and call JWT-protected HTTP API v2 routes served by 11 Lambdas and 5 DynamoDB tables.
- **Analytics & Observability:** Telemetry streams asynchronously through `SQS (+DLQ) → Lambda → Firehose → S3 (AES-256, 90-day expiry) → Glue → Athena`, while CloudWatch Dashboard, 6 Alarms, and AWS Budgets publish alerts to SNS.

*AWS Services Used*
- *Amazon Cognito*: Player identity, JWT issuance, Google OAuth 2.0 federation, and OTP password reset.
- *Amazon API Gateway (HTTP API v2)*: Managed HTTPS API, JWT Authorizer, CORS, and throttling (`40` burst / `20` req/s).
- *AWS Lambda*: 11 Node.js 20 functions handling auth, profile, anti-cheat matches, shop, leaderboard, quests, config, scheduling, and analytics.
- *Amazon DynamoDB*: 5 `PAY_PER_REQUEST` tables (`UsersTable`, `UsernamesTable`, `LeaderboardTable` w/ 2 GSIs, `QuestsTable`, `MatchSessionsTable` 1h TTL).
- *Amazon S3 & CloudFront (OAC)*: Private storage and global CDN delivery for WebGL, Remote Config, and the analytics lake.
- *Amazon EventBridge Scheduler*: Automated daily quest reset and weekly Top 3 reward distribution.
- *Amazon SQS (+DLQ), Data Firehose, AWS Glue & Amazon Athena*: Asynchronous telemetry ingestion and serverless SQL analytics.
- *Amazon CloudWatch, SNS, AWS Budgets, IAM & Optional WAFv2*: Monitoring, cost guardrails, least-privilege access, and edge protection.

*Component Design*
- *Identity & Access*: Auto-confirm native sign-ups (`PreSignUp_SignUp`), Google popup account picker (`prompt=select_account`), and silent iframe logout.
- *Anti-Cheat*: Legacy `/profile/gold` and `/profile/level` routes removed; replaced by `POST /match/start` → `POST /match/finish` server-side validation.
- *Live Ops*: Tune enemy HP/speed and reward multipliers in `game-config.json` with zero Unity rebuilds.
- *Analytics*: 3 saved Athena SQL queries (`LevelDifficultyAndWinRate`, `MostPickedSkillAndBuffCards`, `MostUsedWeapons`).

### 4. Technical Implementation
*Implementation Phases*
1. *Cloud Foundations & Architecture Design* (October 2026): Study IAM, EC2, S3, CloudFront OAC, VPC, API Gateway, Lambda, and DynamoDB; finalize the 5-table schema.
2. *IaC Backend & Core Game Services* (November 2026): Author `aws-backend/template.yaml` with AWS SAM; ship Cognito, Shop, Leaderboard, Quests, EventBridge Scheduler, Remote Config, and WebGL hosting.
3. *Advanced Security, Analytics & Operations* (December 2026): Add Google OAuth 2.0 PKCE (`ManagedLoginVersion: 2`), OTP reset, anti-cheat `MatchFunction`, SQS/Firehose/Glue/Athena pipeline, CloudWatch/SNS/Budgets, WebGL `v1.4` release, and final report.

*Technical Requirements*
- *Client*: Unity (C#, `UnityWebRequest`, custom WebGL template, `GoogleAuthBridge.jslib`).
- *Backend*: Node.js 20 ESM, modular AWS SDK v3, AWS SAM CLI, PowerShell automation (`deploy-webgl.ps1`, `deploy-remote-config.ps1`, `configure-google-auth.ps1`).
- *Security*: Zero hardcoded AWS keys or OAuth client secrets in source control; Block Public Access enabled on all S3 buckets.

### 5. Timeline & Milestones
- *Month 1 (01/10 – 30/10/2026)*: Complete AWS Core foundations (IAM, EC2, S3, CloudFront OAC, VPC, API Gateway, Lambda, DynamoDB) and finalize project design.
- *Month 2 (02/11 – 27/11/2026)*: Deploy SAM stack `zombie-slayer-backend`, complete Cognito, Shop, Leaderboard, Quests, Scheduler, Remote Config, and CloudFront WebGL hosting.
- *Month 3 (30/11 – 31/12/2026)*: Deliver Google OAuth PKCE, OTP reset, anti-cheat sessions, SQS/Firehose/Glue/Athena pipeline, CloudWatch/SNS/Budgets, WebGL `v1.4`, 3 technical blogs, and final FCAJ report.

### 6. Budget Estimation
Below is the estimated monthly cost to deploy **Zombie Slayer's 16 serverless AWS services** (`ap-southeast-1`, Singapore) across two scales: **Demo / Student (< 500 MAU, Free Tier)** and **Production (~10,000 MAU, ~2M API req, ~50 GB WebGL egress, ~200 MB telemetry/month after the initial 12-month Free Tier)**:

| Category | AWS Service | Demo / Student (< 500 MAU) | Production (~10,000 MAU) |
|---|---|---:|---:|
| Compute | **AWS Lambda** (11 functions, 256 MB, Node.js 20) | $0.00 | ~$0.40 – $1.20 |
| API Layer | **API Gateway HTTP API v2** (JWT, throttling) | $0.00 – $0.10 | ~$2.00 |
| Database | **Amazon DynamoDB** (5 `PAY_PER_REQUEST` tables, 2 GSIs, 1h TTL) | $0.00 | ~$1.75 |
| Identity | **Amazon Cognito** (`ESSENTIALS`, Google OAuth PKCE, OTP) | $0.00 | $0.00 |
| Storage & CDN | **Amazon S3** (3 buckets) + **2 CloudFront CDNs** (OAC) | $0.00 – $0.05 | ~$0.05 |
| Live Ops & Queue | **EventBridge Scheduler** + **SQS (+ DLQ)** | $0.00 | $0.00 |
| Analytics Lake | **Data Firehose** + **AWS Glue** + **Amazon Athena** | $0.00 – $0.25 | ~$0.50 – $1.50 |
| Monitoring & Budgets | **CloudWatch** (Dashboard, 6 Alarms) + **SNS** + **Budgets** | $0.00 – $0.20 | ~$1.50 – $3.50 |
| Security & IaC | **AWS IAM** + **CloudFormation / SAM** | $0.00 | $0.00 |
| Edge Protection *(opt.)* | **AWS WAFv2** (`EnableWaf=false` default) | $0.00 | $0.00 *(+$6.00 if enabled)* |
| **Estimated Total / mo** | **Default config (WAFv2 disabled)** | **~$0.00 – $0.60** | **~$6.20 – $10.00** |

*(Note: Actual cost scales with active players, CloudFront transfer beyond 1 TB/month, Athena bytes scanned, and optional `EnableWaf=true` — enabling WAFv2 brings Production to **~$12.20 – $16.00/month**. Dev/demo spending is guarded by a **$5/month AWS Budget** alert.)*

### 7. Risk Assessment
*Risk Matrix*
- Unexpected cost spikes from API abuse or accidental WAF activation: Medium impact, low probability.
- Client-side gold/level cheating in browser WebGL: High impact, high probability without server authority.
- Federated OAuth misconfiguration or stuck Google account selection: Medium impact, medium probability.
- Telemetry drop during transient Firehose throttling: Low impact, low probability.

*Mitigation Strategy*
- Enforce API Gateway throttling (`40` burst / `20` req/s), keep `EnableWaf=false` by default, and configure AWS Budgets alerts at 80% actual / 100% forecasted spend.
- Remove direct client reward endpoints; enforce TTL-backed `MatchSessionsTable` session verification.
- Guard `event.triggerSource === "PreSignUp_SignUp"`, upgrade Cognito to `ManagedLoginVersion: 2`, and use silent iframe logout.
- Buffer telemetry with SQS + DLQ (`maxReceiveCount: 3`), `ReportBatchItemFailures`, and `AnalyticsDlqAlarm`.

*Contingency Plan*
- Because every resource lives in `aws-backend/template.yaml`, the entire stack can be redeployed cleanly in another Region within minutes.
- Stronger edge protection can be toggled on instantly by setting `EnableWaf=true`.

### 8. Expected Outcomes
*Technical Improvement*: Replaces always-on game servers with a 16-service serverless AWS platform featuring auto-scaling, JWT/OAuth PKCE security, server-side anti-cheat, and SQL gameplay analytics.
*Long-Term Value*: Provides a production-style Cloud-Native reference architecture for graduation projects, portfolio interviews, and future web/game deployments.
