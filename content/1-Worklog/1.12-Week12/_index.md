---
title: "Week 12 Worklog"
date: 2026-12-14
weight: 2
chapter: false
pre: " <b> 1.12. </b> "
---

### Week 12 Objectives:

* Set up comprehensive observability with Amazon CloudWatch Dashboard, 6 Alarms, Amazon SNS, and AWS Budgets ($5/month).
* Audit IAM least-privilege policies and ship the final WebGL v1.4 release via CloudFront.
* Complete the 3 technical blog posts, Proposal, FCAJ Workshop documentation, and full bilingual internship report.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------- | ----------------------------------------------------------------- |
| 2   | - Provision the operations CloudWatch Dashboard (6 widgets) and 6 CloudWatch Alarms covering API 5xx errors, Lambda errors/duration, and the analytics dead-letter queue. <br> - Configure SNS email alerts, a monthly AWS Budget ($5/mo: 80% actual / 100% forecasted), and an optional WAFv2 rule set (disabled by default). | 14/12/2026 | 14/12/2026      | <https://docs.aws.amazon.com/cloudwatch/> <br> <https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html> |
| 3   | - Audit per-Lambda IAM least-privilege policies, Confused Deputy protections, and HTTPS-only S3 bucket policies. <br> - Build and deploy final WebGL v1.4 (54.9 MB, 0 errors), verifying it loads properly via CloudFront. | 15/12/2026 | 15/12/2026      | <https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html> |
| 4   | - Write and edit 3 bilingual AWS technical blog posts (Serverless Game Backend with SAM, Google OAuth PKCE & Anti-Cheat, Analytics Pipeline & Cost Monitoring). | 16/12/2026 | 16/12/2026      | <https://www.facebook.com/groups/awsstudygroupfcj>                |
| 5   | - Complete the Proposal and full bilingual FCAJ Workshop documentation for Zombie Slayer Serverless WebGL on AWS. | 17/12/2026 | 17/12/2026      |                                                                   |
| 6   | - Review EN/VI parity across the 12-week Worklog, Events, Self-Assessment, and Feedback; validate the full Hugo site build with 0 errors and prepare the final internship presentation. | 18/12/2026 | 18/12/2026      | <https://gohugo.io/documentation/>                                |


### Week 12 Achievements:

* Operationalized proactive monitoring with CloudWatch Dashboard, 6 Alarms, SNS, and AWS Budgets ($5/month), with optional AWS WAFv2 ready to toggle on.

* Shipped stable WebGL release v1.4 live on CloudFront powered by 16 active AWS services.

* Completed 100% of the bilingual FCAJ Internship Report (12-week Worklog from 01/10 to 18/12/2026, Proposal, 3 Blogs, 3 Events, 6-chapter Workshop, Self-Assessment, and Feedback).
