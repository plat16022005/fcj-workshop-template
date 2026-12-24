---
title: "Infrastructure as Code with AWS SAM"
date: 2026-12-20
weight: 1
chapter: false
pre: " <b> 5.3.1. </b> "
---

The entire **Zombie Slayer** backend lives in `aws-backend/template.yaml` using the `AWS::Serverless-2016-10-31` transform. Instead of clicking through 16 AWS Console pages manually, every resource is version-controlled, parameterized, and reproducible.

## 1. Template Parameters & Conditions

The template exposes safe optional parameters so the same file works in Free Tier development or WAF-hardened production:

| Parameter | Default | Purpose |
|---|---|---|
| `GoogleClientId` | `""` | Google OAuth 2.0 Web Client ID |
| `GoogleClientSecret` | `""` (`NoEcho: true`) | Google OAuth 2.0 Client Secret (masked in CloudFormation) |
| `CognitoDomainPrefix` | `"zombie-slayer-auth"` | Prefixed with `${AWS::AccountId}` for global uniqueness |
| `EnableWaf` | `"false"` | Toggles `ZombieSlayerWebACL` on Cognito (extra cost when `true`) |
| `AlertEmail` | `""` | Optional email subscribed to `AlertSnsTopic` |
| `MonthlyBudgetLimitUsd` | `5` | Monthly AWS Budget alert threshold in USD |

Three conditions control optional resources cleanly:

```yaml
Conditions:
  HasGoogleOAuth: !And
    - !Not [!Equals [!Ref GoogleClientId, ""]]
    - !Not [!Equals [!Ref GoogleClientSecret, ""]]
  IsWafEnabled: !Equals [!Ref EnableWaf, "true"]
  HasAlertEmail: !Not [!Equals [!Ref AlertEmail, ""]]
```

Using `!If [HasGoogleOAuth, [COGNITO, !Ref GoogleIdentityProvider], [COGNITO]]` on `SupportedIdentityProviders` avoids CloudFormation validation errors when deploying without Google OAuth credentials and prevents duplicate `COGNITO` entries.

## 2. Global Lambda Runtime Settings

All 11 Lambda functions share a clean Node.js 20 ESM configuration:

```yaml
Globals:
  Function:
    Runtime: nodejs20.x
    Timeout: 10
    MemorySize: 256
```

`AnalyticsProcessorFunction` overrides `Timeout: 30` to comfortably handle SQS batches of up to 10 records when forwarding to Amazon Data Firehose.

## 3. Core Resource Groups in `template.yaml`

### Identity Layer (Amazon Cognito)
- `ZombieSlayerUserPool` (`UsernameAttributes: [email]`, `AutoVerifiedAttributes: [email]`) wired to `PreSignUpFunction`.
- `ZombieSlayerUserPoolDomain` configured with **`ManagedLoginVersion: 2`** so OAuth query parameters like `prompt=select_account` pass through reliably to Google.
- `ZombieSlayerAppClient` configured as a public client (`GenerateSecret: false`) supporting `ALLOW_USER_PASSWORD_AUTH`, `ALLOW_REFRESH_TOKEN_AUTH`, and Authorization Code + PKCE (`code` flow).

### API Layer (API Gateway HTTP API v2)
- `ZombieSlayerHttpApi` defines global throttling (`ThrottlingBurstLimit: 40`, `ThrottlingRateLimit: 20`), CORS headers, and `CognitoAuthorizer` validating JWT issuer and audience on all protected routes.

### Data Layer (5 DynamoDB Tables)
- `UsersTable` (`PK: userId`) — Player profile, gold, unlocked levels, owned characters, weapon upgrades, stats.
- `UsernamesTable` (`PK: usernameLower`) — Enforces case-insensitive unique display names.
- `MatchSessionsTable` (`PK: matchId`, **TTL enabled on `ttl`**) — Active match sessions expiring automatically after 1 hour.
- `LeaderboardTable` (`PK: userId`) with 2 GSIs:
  - `GlobalScoreIndex` (`boardKey` / `score`)
  - `WeeklyScoreIndex` (`weeklyKey` / `weeklyScore`)
- `QuestsTable` (`PK: userId`) — Daily quest progress, check-in streaks, and reward claim status.

![Amazon DynamoDB - 5 Active On-Demand Tables](/images/5-Workshop/console/dynamodb-tables-5.png)

*Live AWS Console screenshot verifying all 5 `Active` On-Demand DynamoDB tables (`LeaderboardTable` with 2 GSIs, `MatchSessionsTable`, `QuestsTable`, `UsernamesTable`, `UsersTable`).*

### Serverless Compute (11 Lambda Functions)
| Function | Handler | Auth | Purpose |
|---|---|---|---|
| `PreSignUpFunction` | `src/preSignup.handler` | Cognito Trigger | Auto-confirms native email sign-ups |
| `AuthFunction` | `src/auth.handler` | Public | Register, login, refresh, OTP forgot-password, OAuth config & code exchange |
| `ProfileFunction` | `src/profile.handler` | JWT | `GET /profile`, `POST /profile`, `POST /profile/upgrade` |
| `MatchFunction` | `src/match.handler` | JWT | Anti-cheat `POST /match/start` & `POST /match/finish` |
| `LeaderboardFunction` | `src/leaderboard.handler` | JWT | Score submission & top global/weekly queries |
| `ShopFunction` | `src/shop.handler` | JWT | Catalog, character unlock/select, weapon upgrade |
| `QuestsFunction` | `src/quests.handler` | JWT | Daily check-in, quest progress, reward claims |
| `ConfigFunction` | `src/config.handler` | Public | Fallback API read of `game-config.json` from S3 |
| `SchedulerFunction` | `src/scheduler.handler` | EventBridge | Daily reset & weekly Top 3 gold payout |
| `AnalyticsIngestFunction` | `src/analytics.ingestHandler` | JWT | Enqueues gameplay telemetry into SQS |
| `AnalyticsProcessorFunction` | `src/analytics.processHandler` | SQS Batch | Sends batches to Data Firehose with partial failure reporting |

![AWS Lambda - 11 Node.js 20.x Event Functions](/images/5-Workshop/console/lambda-functions-11.png)

*Live AWS Console screenshot showing all 11 deployed Node.js 20.x Lambda functions created by `aws-backend/template.yaml`.*

### Storage, CDN, Analytics & Observability
- `RemoteConfigBucket` + `RemoteConfigOAC` + `RemoteConfigCDN`
- `WebGLBucket` + `WebGLOAC` + `WebGLCDN`
- `AnalyticsQueue` + `AnalyticsDLQ` + `AnalyticsDataBucket` (AES-256, 90-day expiry) + `AnalyticsDeliveryStream` + `AnalyticsGlueDatabase` + `AnalyticsEventsTable` + `AnalyticsAthenaWorkGroup` + 3 `AWS::Athena::NamedQuery` resources
- `AlertSnsTopic` + 6 `AWS::CloudWatch::Alarm` resources + `OpsDashboard` + `MonthlyFreeTierBudget`
