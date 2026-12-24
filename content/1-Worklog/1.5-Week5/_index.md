---
title: "Week 5 Worklog"
date: 2026-10-26
weight: 1
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

* Master serverless execution fundamentals with AWS Lambda (Node.js 20 ESM) and AWS SDK v3.
* Understand NoSQL data modeling on Amazon DynamoDB (on-demand capacity, Partition/Sort Keys, GSIs, TTL).
* Complete the 5-table DynamoDB schema design for the **Zombie Slayer** backend.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------- | ----------------------------------------------------------------- |
| 2   | - Study AWS Lambda fundamentals: <br>&emsp; + Execution environment lifecycle, cold starts, timeout, memory, and environment variables. <br>&emsp; + Writing Node.js 20 ES Module handlers. | 26/10/2026 | 26/10/2026      | <https://docs.aws.amazon.com/lambda/>                             |
| 3   | - Practice modular AWS SDK v3 for DynamoDB to minimize Lambda bundle size. <br> - Set up a quick syntax-check script for fast verification before deployment. | 27/10/2026 | 27/10/2026      | <https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/>         |
| 4   | - Study Amazon DynamoDB: <br>&emsp; + On-demand vs. Provisioned capacity. <br>&emsp; + Primary Keys, Global Secondary Indexes (GSIs), and **Time To Live (TTL)**. | 28/10/2026 | 28/10/2026      | <https://docs.aws.amazon.com/dynamodb/>                           |
| 5   | - Design the 5 DynamoDB tables for Zombie Slayer: <br>&emsp; + Users table and Usernames table (case-insensitive unique usernames). <br>&emsp; + Leaderboard table with 2 GSIs for global and weekly rankings. <br>&emsp; + Quests table and Match Sessions table (1-hour TTL). | 29/10/2026 | 29/10/2026      | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/best-practices.html> |
| 6   | - **Practice:** <br>&emsp; + Test basic CRUD and query operations against a sample table and compare GSI queries vs. full table scan. | 30/10/2026 | 30/10/2026      | <https://cloudjourney.awsstudygroup.com/>                         |


### Week 5 Achievements:

* Became comfortable writing AWS Lambda functions in Node.js 20 ESM with modular AWS SDK v3 imports.

* Understood NoSQL data modeling on DynamoDB driven by access patterns rather than relational normalization.

* Finalized the 5-table on-demand DynamoDB schema for Zombie Slayer, covering case-insensitive unique usernames, 2 leaderboard GSIs, and TTL-based match sessions.
