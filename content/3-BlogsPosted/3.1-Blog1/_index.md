---
title: "Blog 1"
date: 2026-11-15
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Building a Serverless Game Backend with AWS SAM, API Gateway HTTP API v2, Lambda & DynamoDB

When building an indie Unity WebGL game or capstone project, the first infrastructure question is almost always: *"Should I rent an always-on VPS/EC2 box for my backend APIs?"* With bursty player traffic — dozens of testers during a demo, near zero overnight — an always-on server wastes money while forcing you to patch the OS and babysit uptime.

For **Zombie Slayer**, I built a **100% serverless AWS backend** defined in a single template (`aws-backend/template.yaml`). Here is the architecture, how I modeled the DynamoDB tables, and the subtle AWS SAM Node.js packaging bug I hit along the way.

## 1. Why HTTP API v2 Over REST API?

Amazon API Gateway offers both REST API (v1) and HTTP API (v2). For a cost-sensitive, low-latency game backend:
- **HTTP API v2** is roughly 70% cheaper and noticeably lower latency than REST API v1.
- Built-in **JWT Authorizer** integrates directly with Amazon Cognito User Pools — no extra Lambda authorizer invocations.
- Default throttling (`ThrottlingBurstLimit: 40`, `ThrottlingRateLimit: 20`) and CORS rules take just a few lines in `template.yaml`.

## 2. Modeling 5 DynamoDB Tables by Access Pattern

Instead of forcing relational SQL design into NoSQL, I split storage into **5 `PAY_PER_REQUEST` tables** tailored to actual gameplay queries:

| Table | Keys & Indexes | Purpose |
|---|---|---|
| `UsersTable` | `PK: userId` | Player profile, gold, unlocked levels, weapons, and stats |
| `UsernamesTable` | `PK: usernameLower` | Case-insensitive unique display name enforcement |
| `LeaderboardTable` | `PK: userId` + 2 GSIs (`GlobalScoreIndex`, `WeeklyScoreIndex`) | Fast sorted Top global/weekly queries without full `Scan` |
| `QuestsTable` | `PK: userId` | Daily quest progress, check-in streaks, and claims |
| `MatchSessionsTable` | `PK: matchId` (**1-hour TTL**) | Ephemeral anti-cheat match sessions that auto-expire |

Using `PAY_PER_REQUEST` means you pay strictly for actual requests and never have to guess provisioned capacity ahead of a traffic spike.

## 3. Splitting 11 Lambda Functions by Domain

Rather than stuffing everything into one giant monolith Lambda, the backend uses 11 compact Node.js 20 ESM functions sharing modular AWS SDK v3 imports (`Auth`, `PreSignUp`, `Profile`, `Match`, `Leaderboard`, `Shop`, `Quests`, `Config`, `Scheduler`, `AnalyticsIngest`, `AnalyticsProcessor`). This makes least-privilege IAM effortless: each function only touches the exact tables, queues, or buckets it needs.

## 4. Real Troubleshooting Lesson: `sam build` Hanging on `.aws-sam/`

During my earliest `sam build` attempts, `NodejsNpmBuilder:NpmPack` hung indefinitely. The culprit was `npm pack` recursively archiving the `.aws-sam/build/` folder inside the same working directory, ballooning the tarball continuously.

The 5-second fix was adding `aws-backend/.npmignore`:

```text
.aws-sam/
*.ps1
samconfig.toml
template.yaml
README.md
```

Once excluded, `sam build` and `sam deploy` packaged and updated all 11 Lambdas, DynamoDB tables, S3 buckets, and CloudFront distributions in under two minutes.

## 5. Results

- **Idle cost:** **$0/month** (comfortably inside the AWS Free Tier for dev/demo traffic).
- **Reproducibility:** 100% Infrastructure as Code via `sam validate && sam build && sam deploy`.
- **Automatic scaling:** Scales seamlessly from zero players to concurrent bursts with zero server patching.
