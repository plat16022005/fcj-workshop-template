---
title: "Week 6 Worklog"
date: 2026-11-02
weight: 1
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Master Infrastructure as Code (IaC) using AWS CloudFormation and AWS SAM.
* Author the SAM template to centrally manage all Zombie Slayer backend resources.
* Successfully deploy the first backend stack to Region ap-southeast-1.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------- | ----------------------------------------------------------------- |
| 2   | - Study AWS CloudFormation: <br>&emsp; + YAML templates, Parameters, Conditions, Resources, Outputs, and intrinsic functions. | 02/11/2026 | 02/11/2026      | <https://docs.aws.amazon.com/cloudformation/>                     |
| 3   | - Install AWS SAM CLI and learn serverless template transforms. <br> - Set up the backend project structure with template, package config, and source folder. | 03/11/2026 | 03/11/2026      | <https://docs.aws.amazon.com/serverless-application-model/>       |
| 4   | - Define Node.js 20 global settings and author core resources in the template (DynamoDB tables, HTTP API Gateway, Lambda functions, S3 buckets, CloudFront OAC). | 04/11/2026 | 04/11/2026      | <https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-specification.html> |
| 5   | - Validate and build the SAM application. <br> - **Troubleshooting:** fix the Node.js build hanging due to recursive packaging of the build folder by adding an ignore file. | 05/11/2026 | 05/11/2026      | <https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-build.html> |
| 6   | - **Practice:** <br>&emsp; + Deploy the backend stack in ap-southeast-1 using guided deployment and save default config. <br>&emsp; + Verify all CloudFormation resources and Outputs via Console & CLI. | 06/11/2026 | 06/11/2026      | <https://cloudjourney.awsstudygroup.com/>                         |


### Week 6 Achievements:

* Understood how Infrastructure as Code eliminates manual Console configuration drift.

* Diagnosed and resolved the AWS SAM Node.js recursive packaging hang.

* Successfully deployed the Zombie Slayer backend stack in ap-southeast-1 and retrieved live Outputs (API URL, User Pool ID, App Client ID, and Region).
