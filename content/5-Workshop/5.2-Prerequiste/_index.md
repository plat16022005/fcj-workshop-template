---
title: "Prerequisites"
date: 2026-12-20
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

Before deploying the **Zombie Slayer** serverless backend and WebGL frontend to AWS, make sure your workstation and cloud accounts meet the requirements below.

## 1. Required Tools

| Tool | Purpose | Recommended Version |
|---|---|---|
| **AWS Account** | Hosts Cognito, API Gateway, Lambda, DynamoDB, S3, CloudFront, Analytics, and Observability | Free Tier eligible |
| **AWS CLI v2** | Stack inspection, S3 sync, CloudFront invalidations, Cognito branding config | `>= 2.x` |
| **AWS SAM CLI** | Validates, builds, and deploys `aws-backend/template.yaml` | `>= 1.120` |
| **Node.js & npm** | Installs AWS SDK v3 dependencies and runs syntax checks (`npm run check`) | `Node.js 20.x` |
| **Unity Editor** | Opens the Zombie Slayer project and builds WebGL with the custom template | Unity 6 / WebGL Build Support |
| **PowerShell** | Runs automation scripts (`deploy-webgl.ps1`, `deploy-remote-config.ps1`, `configure-google-auth.ps1`) | Windows PowerShell 5.1+ |
| **Google Cloud Project** | *(Optional)* Required to enable **Google OAuth 2.0 + PKCE** sign-in | Free OAuth 2.0 Web Client |

## 2. Configure AWS CLI Credentials

Configure your IAM user or IAM Identity Center profile targeting `ap-southeast-1`:

```powershell
aws configure
# AWS Access Key ID: <YOUR_ACCESS_KEY_ID>
# AWS Secret Access Key: <YOUR_SECRET_ACCESS_KEY>
# Default region name: ap-southeast-1
# Default output format: json
```

Verify your active identity:

```powershell
aws sts get-caller-identity
```

## 3. Repository Structure

The project cleanly separates the Unity game client from the AWS serverless backend:

```text
zombie-slayer/
├── Assets/
│   ├── Scripts/AWS/                # Unity C# clients (AwsAuthManager, AnalyticsManager, RemoteConfigManager...)
│   ├── WebGLTemplates/ZombieSlayer/# Custom HTML/JS shell (OAuth popup bridge & silent logout)
│   └── Plugins/WebGL/              # GoogleAuthBridge.jslib native browser bridge
├── Build/WebGL/                    # Compiled Unity WebGL output (~54.9 MB for v1.4)
└── aws-backend/
    ├── template.yaml               # Master AWS SAM / CloudFormation template (1,307 lines)
    ├── samconfig.toml              # Saved SAM deploy parameters
    ├── package.json                # Node.js 20 ESM dependencies (AWS SDK v3)
    ├── .npmignore                  # Prevents npm pack from recursing into .aws-sam/
    ├── remote-config/
    │   └── game-config.json        # Live-ops enemy HP/speed & reward multipliers
    ├── src/                        # 10 ESM handler modules (11 Lambda functions)
    │   ├── preSignup.mjs
    │   ├── auth.mjs
    │   ├── profile.mjs
    │   ├── match.mjs
    │   ├── leaderboard.mjs
    │   ├── shop.mjs
    │   ├── quests.mjs
    │   ├── config.mjs
    │   ├── scheduler.mjs
    │   └── analytics.mjs           # Exports ingestHandler & processHandler
    ├── configure-google-auth.ps1   # Enables Google IdP + optional WAF/alert email
    ├── deploy-remote-config.ps1    # Uploads game-config.json & invalidates CloudFront
    └── deploy-webgl.ps1            # Syncs Build/WebGL to S3 & invalidates CloudFront
```

## 4. Google Cloud Console Setup (Optional for Google Sign-In)

To allow players to sign in with Google via Amazon Cognito Managed Login:

1. Open [Google Cloud Console](https://console.cloud.google.com/) and create or select a project.
2. Configure the **OAuth consent screen** (`External`) with scopes `openid`, `email`, and `profile`.
3. Create an **OAuth 2.0 Client ID** of type **Web application**:
   - **Authorized JavaScript origins:**
     - `https://zombie-slayer-auth-<ACCOUNT_ID>.auth.ap-southeast-1.amazoncognito.com`
     - `https://<WEBGL_CLOUDFRONT_DOMAIN>`
   - **Authorized redirect URIs:**
     - `https://zombie-slayer-auth-<ACCOUNT_ID>.auth.ap-southeast-1.amazoncognito.com/oauth2/idpresponse`
4. Keep your generated Client ID (`<GOOGLE_CLIENT_ID>`) and Client Secret (`<GOOGLE_CLIENT_SECRET>`) ready to pass to `configure-google-auth.ps1` after deploying the SAM stack.

{{% notice info %}}
You can deploy the entire backend **without** Google OAuth first by leaving `GoogleClientId` and `GoogleClientSecret` empty. The `HasGoogleOAuth` CloudFormation condition skips creating `GoogleIdentityProvider` until credentials are supplied.
{{% /notice %}}
