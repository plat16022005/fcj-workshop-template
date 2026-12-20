---
title: "Blogs Posted"
date: 2026-12-20
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Below are **3 technical blog posts** capturing real-world engineering lessons learned while building, securing, and monitoring the **Zombie Slayer Serverless WebGL on AWS** platform for the [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj) community.

### [Blog 1 - Building a Serverless Game Backend with AWS SAM, API Gateway HTTP API v2, Lambda & DynamoDB](3.1-blog1/)
How to replace always-on game servers with a 100% serverless backend (11 Node.js 20 Lambdas, 5 `PAY_PER_REQUEST` DynamoDB tables, 2 GSIs, 1-hour TTL) managed inside a single `template.yaml`, including fixing the recursive `.aws-sam/` packaging hang during `sam build`.

### [Blog 2 - Securing Unity WebGL: Google OAuth 2.0 PKCE with Cognito Managed Login v2 & Server-Side Anti-Cheat](3.2-blog2/)
Deep dive into two real browser-game security challenges: popup Google OAuth 2.0 + PKCE with reliable account switching (`ManagedLoginVersion: 2`, `PreSignUp_SignUp` guard, silent iframe logout), and replacing client-side reward calls with TTL-backed `POST /match/start` → `POST /match/finish` session verification.

### [Blog 3 - Serverless Game Analytics & Cost Control on AWS: SQS, Data Firehose, Glue, Athena & CloudWatch](3.3-blog3/)
Step-by-step guide to building a decoupled telemetry pipeline (`SQS + DLQ → Lambda → Data Firehose → AES-256 S3 → Glue → Athena`) with 3 real SQL balancing queries, paired with CloudWatch Dashboard, 6 Alarms, SNS, and a $5/month AWS Budget guardrail.
