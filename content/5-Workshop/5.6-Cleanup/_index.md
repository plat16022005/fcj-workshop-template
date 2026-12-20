---
title: "Cleanup & Wrap-up"
date: 2026-12-20
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

When you finish testing or evaluating this workshop, remove the deployed AWS resources cleanly to keep your account tidy and avoid any unexpected ongoing charges.

## 1. Empty Non-Empty S3 Buckets

CloudFormation cannot delete S3 buckets that still contain objects. First read the bucket names from your stack outputs and empty all three:

```powershell
$region = "ap-southeast-1"
$stack  = "zombie-slayer-backend"

$buckets = aws cloudformation describe-stacks `
  --stack-name $stack `
  --region $region `
  --query "Stacks[0].Outputs[?contains(OutputKey,'BucketName')].OutputValue" `
  --output text

foreach ($b in ($buckets -split "\s+")) {
  if ($b) {
    Write-Host "Emptying s3://$b ..."
    aws s3 rm "s3://$b" --recursive --region $region
  }
}
```

## 2. Delete the AWS SAM Stack

Remove all 16 AWS service integrations (Cognito, API Gateway, 11 Lambdas, 5 DynamoDB tables, 2 CloudFront distributions, EventBridge Scheduler rules, SQS queues, Firehose, Glue, Athena, CloudWatch Dashboard/Alarms, SNS, and Budget) in one command:

```powershell
sam delete --stack-name zombie-slayer-backend --region ap-southeast-1
```

## 3. Clean Up External & Local Config (Optional)

- **Google Cloud Console:** Revoke or delete the OAuth 2.0 Web Client if you no longer plan to use Google Sign-In.
- **CloudWatch Log Groups:** Verify `/aws/lambda/zombie-slayer-backend-*` log groups are removed if you want zero residual logs.
- **Local Artifacts:** You may remove `aws-backend/.aws-sam/` and `Build/WebGL/` locally at any time (`sam build` recreates `.aws-sam/`).

## 4. Workshop Wrap-up & Key Takeaways

Through this project, **Zombie Slayer** evolved from a standalone Unity 2D game into a complete cloud-native serverless platform on AWS:

- **Infrastructure as Code Discipline:** Managing 16 active AWS services in `aws-backend/template.yaml` eliminated manual console drift and enabled repeatable deployments.
- **Real-World OAuth Pitfalls Solved:** Discovering and fixing Cognito's `PreSignUp` trigger guard (`event.triggerSource === "PreSignUp_SignUp"`) and upgrading to `ManagedLoginVersion: 2` ensured Google popup account switching works reliably.
- **Server-Authoritative Anti-Cheat:** Replacing direct client reward calls with TTL-backed match sessions (`POST /match/start` → `POST /match/finish`) protected game economy integrity.
- **Decoupled Data Analytics & Live Ops:** Streaming telemetry via SQS (+ DLQ) → Firehose → S3 → Glue → Athena enables SQL balancing queries while keeping API latency low.
- **Cost & Security Awareness:** Private S3 + CloudFront OAC, least-privilege IAM roles, AES-256 encryption, CloudWatch Alarms, SNS notifications, AWS Budgets ($5/mo), and optional WAFv2 follow AWS Well-Architected best practices.

### Potential Next Enhancements
- **CI/CD Automation:** Add GitHub Actions workflows using OIDC federation to run `npm run check`, `sam deploy`, and `deploy-webgl.ps1` automatically on merges to `main`.
- **Custom Domain & ACM TLS:** Attach a custom domain name (Route 53 + AWS Certificate Manager) to `WebGLCDN` and `ZombieSlayerHttpApi`.
- **Real-Time Multiplayer / Co-op:** Explore API Gateway WebSockets or Amazon GameLift for live cooperative survival modes.
