---
title: "Week 6 Worklog"
date: 2026-11-02
weight: 1
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Master Infrastructure as Code (IaC) using AWS CloudFormation and AWS SAM (`AWS::Serverless-2016-10-31`).
* Author `aws-backend/template.yaml` to centrally manage all Zombie Slayer backend resources.
* Successfully deploy the first `zombie-slayer-backend` stack to Region `ap-southeast-1`.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------- | ----------------------------------------------------------------- |
| 2   | - Study AWS CloudFormation: <br>&emsp; + YAML templates, `Parameters`, `Conditions`, `Resources`, `Outputs`, and intrinsic functions (`!Ref`, `!Sub`, `!GetAtt`, `!If`). | 02/11/2026 | 02/11/2026      | <https://docs.aws.amazon.com/cloudformation/>                     |
| 3   | - Install AWS SAM CLI and learn `Transform: AWS::Serverless-2016-10-31`. <br> - Scaffold `aws-backend/` with `template.yaml`, `package.json`, and `src/`. | 03/11/2026 | 03/11/2026      | <https://docs.aws.amazon.com/serverless-application-model/>       |
| 4   | - Define Node.js 20 `Globals` and author core resources in `template.yaml` (DynamoDB tables, HTTP API Gateway, Lambda functions, S3 buckets, CloudFront OAC). | 04/11/2026 | 04/11/2026      | <https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-specification.html> |
| 5   | - Run `sam validate` and `sam build`. <br> - **Troubleshooting:** fix `NodejsNpmBuilder:NpmPack` hanging due to recursive `.aws-sam/build/` packaging by adding `aws-backend/.npmignore`. | 05/11/2026 | 05/11/2026      | <https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-build.html> |
| 6   | - **Practice:** <br>&emsp; + Run `sam deploy --guided` to deploy `zombie-slayer-backend` in `ap-southeast-1` and save defaults to `samconfig.toml`. <br>&emsp; + Verify all CloudFormation resources and Outputs via Console & CLI. | 06/11/2026 | 06/11/2026      | <https://cloudjourney.awsstudygroup.com/>                         |


### Week 6 Achievements:

* Understood how Infrastructure as Code eliminates manual Console configuration drift.

* Diagnosed and resolved the AWS SAM Node.js recursive packaging hang using `.npmignore`.

* Successfully deployed `zombie-slayer-backend` (`CREATE_COMPLETE`) in `ap-southeast-1` and retrieved live stack Outputs (`ApiBaseUrl`, `UserPoolId`, `UserPoolClientId`, `AwsRegion`).
