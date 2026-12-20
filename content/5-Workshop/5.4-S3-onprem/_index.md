---
title: "Core Features, Analytics & WebGL Delivery"
date: 2026-12-20
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

With the serverless foundation deployed, this section walks through the **four core operational layers** that turn **Zombie Slayer** from a standalone Unity build into a secure, measurable, live cloud game.

## In This Section

- [5.4.1. Authentication, Google OAuth PKCE & Forgot Password OTP](5.4.1-prepare/) — How native registration, Google Sign-In popup account selection (`ManagedLoginVersion: 2`), silent logout, and OTP password reset work end-to-end.
- [5.4.2. Anti-Cheat Match Verification, Shop, Leaderboard & Quests](5.4.2-create-interface-enpoint/) — Server-verified match sessions (`TTL` 1 hour), closing direct client reward endpoints, and automated EventBridge Live Ops schedules.
- [5.4.3. Game Analytics Pipeline (SQS, Firehose, Glue & Athena)](5.4.3-test-endpoint/) — Decoupled gameplay telemetry ingestion, S3 partitioning, Glue schema, and the 3 production Athena SQL queries.
- [5.4.4. Unity WebGL Hosting & CloudFront Delivery](5.4.4-dns-simulation/) — Building WebGL (`v1.4`), automating S3 sync + CloudFront invalidation, and serving Remote Config JSON without rebuilding Unity.
