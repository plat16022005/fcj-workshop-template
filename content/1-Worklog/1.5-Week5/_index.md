---
title: "Week 5 Worklog"
date: 2026-10-26
weight: 1
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

* Master serverless execution fundamentals with AWS Lambda (Node.js 20 ESM) and AWS SDK v3.
* Understand NoSQL data modeling on Amazon DynamoDB (`PAY_PER_REQUEST`, Partition/Sort Keys, GSIs, TTL).
* Complete the 5-table DynamoDB schema design for the **Zombie Slayer** backend.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------- | ----------------------------------------------------------------- |
| 2   | - Study AWS Lambda fundamentals: <br>&emsp; + Execution environment lifecycle, cold starts, timeout, memory, and environment variables. <br>&emsp; + Writing Node.js 20 ES Module (`.mjs`) handlers. | 26/10/2026 | 26/10/2026      | <https://docs.aws.amazon.com/lambda/>                             |
| 3   | - Practice modular AWS SDK v3 (`@aws-sdk/client-dynamodb`, `@aws-sdk/lib-dynamodb`) to minimize Lambda bundle size. <br> - Set up `npm run check` using `node --check` for fast syntax verification. | 27/10/2026 | 27/10/2026      | <https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/>         |
| 4   | - Study Amazon DynamoDB: <br>&emsp; + `PAY_PER_REQUEST` vs. Provisioned capacity. <br>&emsp; + Primary Keys, Global Secondary Indexes (GSIs), and **Time To Live (TTL)**. | 28/10/2026 | 28/10/2026      | <https://docs.aws.amazon.com/dynamodb/>                           |
| 5   | - Design the 5 DynamoDB tables for Zombie Slayer: <br>&emsp; + `UsersTable` (`PK: userId`) and `UsernamesTable` (`PK: usernameLower`). <br>&emsp; + `LeaderboardTable` with 2 GSIs (`GlobalScoreIndex`, `WeeklyScoreIndex`). <br>&emsp; + `QuestsTable` (`PK: userId`) and `MatchSessionsTable` (`PK: matchId`, 1-hour TTL). | 29/10/2026 | 29/10/2026      | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/best-practices.html> |
| 6   | - **Practice:** <br>&emsp; + Test CRUD commands (`GetCommand`, `PutCommand`, `UpdateCommand`, `QueryCommand`) against a sample table and compare GSI queries vs. full `Scan`. | 30/10/2026 | 30/10/2026      | <https://cloudjourney.awsstudygroup.com/>                         |


### Week 5 Achievements:

* Became comfortable writing AWS Lambda functions in Node.js 20 ESM with modular AWS SDK v3 imports.

* Understood NoSQL data modeling on DynamoDB driven by access patterns rather than relational normalization.

* Finalized the 5-table `PAY_PER_REQUEST` DynamoDB schema for Zombie Slayer, covering case-insensitive unique usernames, 2 leaderboard GSIs, and TTL-based match sessions.
