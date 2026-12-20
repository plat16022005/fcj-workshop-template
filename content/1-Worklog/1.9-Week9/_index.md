---
title: "Week 9 Worklog"
date: 2026-11-23
weight: 1
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

* Redesign a cohesive dark-theme UI across StartGame, MainMenu, Level HUD, and Loading screen.
* Fix critical gameplay bugs that appeared on WebGL builds.
* Automate Unity WebGL deployment to private Amazon S3 + CloudFront OAC.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------- | ----------------------------------------------------------------- |
| 2   | - Redesign UI with dark tactical styling across `StartGame.unity`, `MainMenu.unity`, and Level HUD; replace AWS/IT jargon with player-friendly copy and fix RectTransform anchors for responsive screens. | 23/11/2026 | 23/11/2026      | <https://docs.unity3d.com/Manual/UISystem.html>                   |
| 3   | - Redesign `Loading.unity` (`LoadingUIBuilder.cs`, `LoadingManager.cs`), remove default Unity splash branding, and tune the WebGL viewport inside `Assets/WebGLTemplates/ZombieSlayer/index.html`. | 24/11/2026 | 24/11/2026      | <https://docs.unity3d.com/Manual/webgl-templates.html>            |
| 4   | - **WebGL Debugging:** trace broken skills on WebGL to uninitialized enemy `maxHp` being zeroed by `RemoteConfigManager`; add defensive initialization and fix `UAV.cs`, `AirSupportSkill.cs`, and `LevelUpManager.cs`. | 25/11/2026 | 25/11/2026      | <https://docs.unity3d.com/Manual/webgl-debugging.html>            |
| 5   | - Fix Shotgun insufficient-ammo firing jam and add automatic reload (`Gun.cs`, `Shotgun.cs`, `Soldier.cs`). <br> - Fix swapped Level 2 and Level 3 scenarios inside `GameplayDarkUIBuilder.cs`. | 26/11/2026 | 26/11/2026      |                                                                   |
| 6   | - Write `aws-backend/deploy-webgl.ps1` (syncing `Build/WebGL/` to `WebGLBucket` and issuing CloudFront invalidation). <br> - Deploy WebGL live to `https://d2w4ndgmfgugaz.cloudfront.net` and verify in browser. | 27/11/2026 | 27/11/2026      | <https://docs.aws.amazon.com/cli/latest/reference/cloudfront/create-invalidation.html> |


### Week 9 Achievements:

* Delivered a unified dark-theme UI across all scenes with a custom WebGL template and redesigned loading screen.

* Resolved the WebGL enemy-HP zeroing bug (restoring all 5 skills), Shotgun auto-reload jam, and swapped Level 2/3 scenarios.

* Automated Unity WebGL deployment to private S3 + CloudFront OAC via a single `.\deploy-webgl.ps1` command.
