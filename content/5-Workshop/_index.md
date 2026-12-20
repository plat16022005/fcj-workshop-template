---
title: "Workshop"
date: 2026-12-20
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# Serverless WebGL Game Platform on AWS (Zombie Slayer)

Welcome to the hands-on workshop documenting the end-to-end architecture, deployment, security, analytics, and WebGL delivery of **Zombie Slayer** — a Unity 2D survival shooter powered by a **100% serverless AWS backend** defined as Infrastructure as Code with **AWS SAM**.

{{% notice info %}}
**Live Deployment:** The production Unity WebGL build (`v1.4`) is served via Amazon CloudFront at [https://d2w4ndgmfgugaz.cloudfront.net](https://d2w4ndgmfgugaz.cloudfront.net), backed by stack `zombie-slayer-backend` in Region `ap-southeast-1` (Singapore).
{{% /notice %}}

## What You Will Build & Explore

By walking through this workshop, you will understand and reproduce a production-style serverless game backend combining **16 active AWS services** (plus an optional **AWS WAFv2** layer) designed to stay within or close to the AWS Free Tier:

- **Identity & Auth:** Amazon Cognito User Pool (`ESSENTIALS` tier, `ManagedLoginVersion: 2`), email/password registration, **Google OAuth 2.0 + PKCE** popup sign-in, and **Forgot Password OTP** reset flow.
- **Serverless API & Anti-Cheat:** Amazon API Gateway HTTP API v2 with JWT authorization and throttling, **11 AWS Lambda (Node.js 20)** functions, and **server-side match session verification** (`POST /match/start` → `POST /match/finish`).
- **Data & Live Ops:** **5 Amazon DynamoDB** `PAY_PER_REQUEST` tables (including TTL-backed match sessions and GSI-powered leaderboards), **Amazon EventBridge Scheduler** for daily/weekly resets, and **Remote Config** served from private S3 + CloudFront.
- **Game Analytics Pipeline:** Asynchronous telemetry ingestion via **Amazon SQS (+ DLQ)** → Lambda → **Amazon Data Firehose** → private AES-256 **Amazon S3** → **AWS Glue Data Catalog** → **Amazon Athena** with 3 saved SQL queries.
- **Observability, Security & Cost Control:** **Amazon CloudWatch** Dashboard + 6 Alarms, **Amazon SNS** alerts, **AWS Budgets** ($5/month threshold), least-privilege **AWS IAM** roles, and optional **AWS WAFv2**.
- **Global WebGL Delivery:** Private **Amazon S3** buckets fronted by **Amazon CloudFront** with Origin Access Control (OAC) and automated PowerShell deployment scripts.

## Workshop Contents

1. [5.1. Project Overview](5.1-workshop-overview/) — Executive summary, problem statement, AWS service inventory, and full architecture diagram.
2. [5.2. Prerequisites](5.2-prerequiste/) — Required tools, AWS CLI configuration, repository layout, and Google Cloud OAuth 2.0 setup.
3. [5.3. Architecture & Infrastructure Setup](5.3-s3-vpc/) — Serverless design philosophy, IaC breakdown of `template.yaml`, and deploying with AWS SAM.
4. [5.4. Core Features, Analytics & WebGL Delivery](5.4-s3-onprem/) — Authentication flows, anti-cheat match verification, SQS → Firehose → Athena analytics, and CloudFront WebGL hosting.
5. [5.5. Security, IAM, Monitoring & Cost Control](5.5-policy/) — Least-privilege IAM, S3 security, CloudWatch Dashboard & Alarms, SNS, AWS Budgets, and optional WAFv2.
6. [5.6. Cleanup & Wrap-up](5.6-cleanup/) — Safely removing AWS resources to avoid charges, key engineering lessons, and future roadmap.
