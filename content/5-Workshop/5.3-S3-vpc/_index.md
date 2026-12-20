---
title: "Architecture & Infrastructure Setup"
date: 2026-12-20
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

This section explains the architectural philosophy behind **Zombie Slayer's** serverless backend and walks step-by-step through defining, validating, and deploying the entire cloud infrastructure with **AWS SAM**.

## Architectural Philosophy

1. **Zero Idle Compute:** Every API endpoint runs on **AWS Lambda (Node.js 20)** behind **API Gateway HTTP API v2**, and every database table uses **DynamoDB `PAY_PER_REQUEST`**. When nobody plays, compute and database costs drop to zero.
2. **Everything as Code:** Cognito, Lambda, DynamoDB, S3, CloudFront, EventBridge Scheduler, SQS/DLQ, Firehose, Glue, Athena, CloudWatch, SNS, AWS Budgets, and optional WAFv2 are declared together in `aws-backend/template.yaml`.
3. **Private Origins Only:** All three S3 buckets block public access (`PublicAccessBlockConfiguration`). Clients read assets strictly through **CloudFront Origin Access Control (OAC)** using SigV4 signing.
4. **Decoupled Asynchronous Telemetry:** Gameplay analytics events never block the player's match or API latency — `AnalyticsIngestFunction` pushes straight to **Amazon SQS**, while `AnalyticsProcessorFunction` batches records into **Data Firehose**.
5. **Security by Default:** JWT authorization guards all mutating API routes, legacy client-side reward mutations are removed, and each Lambda function receives an IAM role scoped only to the tables, queues, or buckets it needs.

## In This Section

- [5.3.1. Infrastructure as Code with AWS SAM](5.3.1-create-gwe/) — Detailed breakdown of `aws-backend/template.yaml`, parameters, conditions, data tables, and serverless functions.
- [5.3.2. Build & Deploy the SAM Stack](5.3.2-test-gwe/) — Running syntax checks, avoiding the `.aws-sam/` recursive packaging issue, deploying with `sam deploy`, and enabling Google OAuth.
