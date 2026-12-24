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
| 2   | - Implement Shop APIs (catalog, buy/select character, upgrade weapon) with server-side price and ownership checks. | 16/11/2026 | 16/11/2026      | <https://docs.aws.amazon.com/lambda/>                             |
| 3   | - Implement Leaderboard APIs (submit score, view rankings) querying global and weekly GSIs. <br> - Implement Daily Quests APIs (list, check-in, progress, claim rewards). | 17/11/2026 | 17/11/2026      | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html> |
| 4   | - Configure **Amazon EventBridge Scheduler** to trigger automated Live Ops jobs: <br>&emsp; + Daily quest reset at 00:00 UTC+7. <br>&emsp; + Weekly leaderboard reward distribution every Monday at 00:00 UTC+7. | 18/11/2026 | 18/11/2026      | <https://docs.aws.amazon.com/scheduler/>                          |
| 5   | - Run end-to-end integration tests across the Shop, Leaderboard, Quests, and Scheduler functions, and verify least-privilege IAM roles per Lambda. | 19/11/2026 | 19/11/2026      | <https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html> |
| 6   | - Create the game balance JSON config, a fallback config API, and serve it via private S3 + CloudFront. <br> - Write a PowerShell script to deploy config updates easily. | 20/11/2026 | 20/11/2026      | <https://docs.aws.amazon.com/cloudfront/>                         |


### Week 8 Achievements:

* Completed the core game backend services: Shop, Leaderboard, and Daily Quests.

* Automated daily quest resets and weekly Top 3 gold rewards with **EventBridge Scheduler**, eliminating dedicated cron servers.

* Launched **Remote Config** on private S3 + CloudFront OAC so enemy HP/speed and reward multipliers update instantly via a single deploy script.
