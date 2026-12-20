---
title: "Anti-Cheat Match Verification, Shop, Leaderboard & Quests"
date: 2026-12-20
weight: 2
chapter: false
pre: " <b> 5.4.2. </b> "
---

Because Unity WebGL executes inside the player's browser, trusting client-submitted gold amounts or level unlocks is unsafe. This section covers how **Zombie Slayer** enforces server-side game authority across matches, progression, shop transactions, leaderboards, and live-ops scheduling.

## 1. Anti-Cheat Match Session Verification (`MatchFunction`)

Legacy direct-mutation routes (`POST /profile/gold` and `PATCH /profile/level`) were **completely removed** from API Gateway and `ProfileFunction` (returning `HTTP 404` when probed).

Instead, every playable match follows a two-step server-verified session flow backed by `MatchSessionsTable` (DynamoDB with **TTL enabled on `ttl`**, expiring automatically after 1 hour):

```text
1. Player starts level  ──► POST /match/start  { level }
                            • Creates unique matchId in MatchSessionsTable
                            • Records userId, level, startedAt, ttl (+3600s)
                            • Returns { matchId }

2. Player wins level    ──► POST /match/finish { matchId, kills, score }
                            • Verifies matchId exists & belongs to caller's JWT sub
                            • Verifies match has not already been finalized
                            • Checks elapsed server duration & reads reward config from S3
                            • Computes gold reward server-side & unlocks next level atomically
                            • Marks match finished (preventing replay attacks)
```

{{% notice info %}}
**Zero Manual Cleanup:** Setting DynamoDB `TimeToLiveSpecification` on attribute `ttl` guarantees abandoned or disconnected match sessions expire automatically after 1 hour with zero storage bloat or cleanup cron jobs.
{{% /notice %}}

## 2. Player Profile, Shop & Upgrade APIs

All routes require a valid Cognito JWT (`Authorization: Bearer <ID_TOKEN>`):

| Service / Lambda | Routes | Key Guarantees |
|---|---|---|
| `ProfileFunction` | `GET /profile`, `POST /profile`, `POST /profile/upgrade` | Enforces unique usernames via `UsernamesTable`; deducts gold server-side on stat upgrades (`ATTACK_PER_POINT=5`, `HP_PER_POINT=20`, `DEFEND_PER_POINT=2`, `GOLD_PER_POINT=20`) |
| `ShopFunction` | `GET /shop/catalog`, `POST /shop/buy-character`, `POST /shop/select-character`, `POST /shop/upgrade-weapon` | Server-authoritative item prices, ownership checks, and balance validation |
| `LeaderboardFunction` | `POST /leaderboard/submit`, `GET /leaderboard` | Fast sorted queries using `GlobalScoreIndex` and `WeeklyScoreIndex` GSIs without full table scans |
| `QuestsFunction` | `GET /quests`, `POST /quests/checkin`, `POST /quests/progress`, `POST /quests/claim` | Tracks daily check-ins, objective progress, and single-claim reward protection |

## 3. Automated Live Ops with EventBridge Scheduler

`SchedulerFunction` (`src/scheduler.mjs`) is triggered automatically by two **Amazon EventBridge Scheduler** (`ScheduleV2`) rules defined right in `template.yaml`:

| Schedule Name | Cron Expression (UTC) | Local Time (UTC+7) | Payload | Purpose |
|---|---|---|---|---|
| `DailyQuestReset` | `cron(0 17 * * ? *)` | Daily at `00:00` | `{"task":"daily_reset"}` | Resets daily quest cycle |
| `WeeklyLeaderboardReward` | `cron(0 17 ? * SUN *)` | Monday at `00:00` | `{"task":"weekly_reward"}` | Distributes Top 3 gold rewards and rolls weekly scores |

No EC2 cron server or manual admin button is required — Live Ops runs reliably every night and every week on schedule.
