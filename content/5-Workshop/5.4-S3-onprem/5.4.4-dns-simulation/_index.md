---
title: "Unity WebGL Hosting & CloudFront Delivery"
date: 2026-12-20
weight: 4
chapter: false
pre: " <b> 5.4.4. </b> "
---

Both the playable **Unity WebGL** client and the live-ops **Remote Config** JSON are stored in **private Amazon S3 buckets** and delivered over HTTPS via **Amazon CloudFront** with **Origin Access Control (OAC)** (`SigningProtocol: sigv4`).

## 1. Custom WebGL Template & Build (`v1.4`)

The custom template at `Assets/WebGLTemplates/ZombieSlayer/index.html` provides:
- Responsive dark-themed full-height viewport tailored for Zombie Slayer.
- JavaScript bridge functions for **Google OAuth 2.0 popup login** (`window.__zsOpenGooglePopup`) and **silent Cognito logout** (`window.__zsSilentCognitoLogout`).
- Removal of default splash branding and custom dark loading screen integration.

Key build outputs for live release **`v1.4`** (`Build/WebGL/`, ~54.9 MB, 0 errors):
- Deployed URL: [https://d2w4ndgmfgugaz.cloudfront.net](https://d2w4ndgmfgugaz.cloudfront.net)
- Verified `HTTP 200` and `productVersion: "1.4"` directly from CloudFront.

![Zombie Slayer Live WebGL Game on CloudFront](/images/5-Workshop/console/live-game-webgl.jpg)

*Live **Zombie Slayer** Unity WebGL game running in the browser via CloudFront (`https://d2w4ndgmfgugaz.cloudfront.net`), showing email/password login, Forgot Password OTP, and Google Sign-In.*

![Amazon S3 - 3 Private Buckets in ap-southeast-1](/images/5-Workshop/console/s3-buckets-3.png)

*Live AWS Console screenshot showing all 3 private S3 buckets (`analyticsdatabucket`, `remoteconfigbucket`, `webglbucket`) in `ap-southeast-1`.*

![Amazon CloudFront - 2 Enabled Distributions](/images/5-Workshop/console/cloudfront-distributions-2.png)

*Live AWS Console screenshot confirming both CloudFront distributions (`d2w4ndgmfgugaz.cloudfront.net` for WebGL and `dvye6y3rdjtas.cloudfront.net` for Remote Config) are `Enabled`.*

## 2. Automated WebGL Deployment (`deploy-webgl.ps1`)

Instead of manually uploading files in the S3 Console and clearing cache by hand, `aws-backend/deploy-webgl.ps1` reads the stack outputs dynamically, syncs `Build/WebGL/` to `WebGLBucket`, and triggers a CloudFront invalidation:

```powershell
cd D:\zombie-slayer\aws-backend
.\deploy-webgl.ps1
```

Under the hood, the script executes:

```powershell
aws s3 sync $BuildDir "s3://$bucket/" --delete --region $Region
aws cloudfront create-invalidation --distribution-id $distId --paths "/*"
```

## 3. Remote Config Without Rebuilding Unity (`deploy-remote-config.ps1`)

Game balance parameters live in `aws-backend/remote-config/game-config.json` and are fetched by Unity's `RemoteConfigManager` from:

`https://dvye6y3rdjtas.cloudfront.net/game-config.json`

Whenever you tune enemy HP, movement speed, or reward multipliers, push updates in seconds without rebuilding Unity:

```powershell
cd D:\zombie-slayer\aws-backend
.\deploy-remote-config.ps1
```

This uploads `game-config.json` with `Content-Type: application/json` to `RemoteConfigBucket` and invalidates `/game-config.json` on `RemoteConfigCDN`.

**Real Lesson Learned:** Always initialize fallback `maxHp` values on enemy prefabs/scripts before applying Remote Config overrides. Earlier on WebGL, an uninitialized `maxHp` allowed an empty/early config fetch to zero out enemy HP, causing skill damage checks to fail silently. Defensive initialization fixed all 5 skills cleanly.
