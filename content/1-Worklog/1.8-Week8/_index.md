---
title: "Week 8 Worklog"
date: 2026-11-16
weight: 1
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* Implement core game backend APIs for Shop, Leaderboard, and Daily Quests.
* Automate Live Ops schedules using Amazon EventBridge Scheduler.
* Build a Remote Config pipeline via private S3 + CloudFront to tune game balance without rebuilding Unity.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------- | ----------------------------------------------------------------- |
| 2   | - Implement `src/shop.mjs` (`/shop/catalog`, `/shop/buy-character`, `/shop/select-character`, `/shop/upgrade-weapon`) with server-side price and ownership checks. | 16/11/2026 | 16/11/2026      | <https://docs.aws.amazon.com/lambda/>                             |
| 3   | - Implement `src/leaderboard.mjs` (`/leaderboard/submit`, `/leaderboard`) querying `GlobalScoreIndex` and `WeeklyScoreIndex` GSIs. <br> - Implement `src/quests.mjs` (`/quests`, `/quests/checkin`, `/quests/progress`, `/quests/claim`). | 17/11/2026 | 17/11/2026      | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html> |
| 4   | - Configure **Amazon EventBridge Scheduler** (`ScheduleV2`) triggering `src/scheduler.mjs`: <br>&emsp; + `DailyQuestReset` (`cron(0 17 * * ? *)`, 00:00 UTC+7). <br>&emsp; + `WeeklyLeaderboardReward` (`cron(0 17 ? * SUN *)`, Mon 00:00 UTC+7). | 18/11/2026 | 18/11/2026      | <https://docs.aws.amazon.com/scheduler/>                          |
| 5   | - Run end-to-end integration tests across `ShopFunction`, `LeaderboardFunction`, `QuestsFunction`, and `SchedulerFunction`, and verify least-privilege IAM roles per Lambda. | 19/11/2026 | 19/11/2026      | <https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html> |
| 6   | - Create `remote-config/game-config.json`, `src/config.mjs` (fallback API), and serve via `RemoteConfigBucket` + `RemoteConfigCDN` (`dvye6y3rdjtas.cloudfront.net`). <br> - Write `deploy-remote-config.ps1`. | 20/11/2026 | 20/11/2026      | <https://docs.aws.amazon.com/cloudfront/>                         |


### Week 8 Achievements:

* Completed the core game backend services: Shop (`ShopFunction`), Leaderboard (`LeaderboardFunction`), and Daily Quests (`QuestsFunction`).

* Automated daily quest resets and weekly Top 3 gold rewards with **EventBridge Scheduler**, eliminating dedicated cron servers.

* Launched **Remote Config** on private S3 + CloudFront OAC so enemy HP/speed and reward multipliers update instantly via `deploy-remote-config.ps1`.
