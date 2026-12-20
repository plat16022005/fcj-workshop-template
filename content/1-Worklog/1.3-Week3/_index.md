---
title: "Week 3 Worklog"
date: 2026-10-12
weight: 1
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

* Understand Amazon S3 object storage architecture, encryption at rest, and lifecycle policies.
* Learn how to lock down private buckets using Block Public Access and Bucket Policies.
* Practice global HTTPS static content delivery using Amazon CloudFront with Origin Access Control (OAC).

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------- | ----------------------------------------------------------------- |
| 2   | - Study Amazon S3 fundamentals: <br>&emsp; + Buckets, Objects, Prefixes, and Storage Classes. <br>&emsp; + Durability (11 nines) and availability model. <br> - Practice creating buckets and uploading files via Console & CLI. | 12/10/2026 | 12/10/2026      | <https://docs.aws.amazon.com/s3/>                                 |
| 3   | - Study S3 security controls: <br>&emsp; + Configuring `PublicAccessBlockConfiguration` (all 4 public block flags). <br>&emsp; + Server-side encryption (SSE-S3 AES-256). <br>&emsp; + Enforcing HTTPS-only access (`aws:SecureTransport`). | 13/10/2026 | 13/10/2026      | <https://cloudjourney.awsstudygroup.com/>                         |
| 4   | - Learn S3 Lifecycle Rules to automate storage tiering and expiration of old logs (e.g., 90-day retention). <br> - Practice mirroring local build folders with `aws s3 sync --delete`. | 14/10/2026 | 14/10/2026      | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html> |
| 5   | - Study Amazon CloudFront (CDN): <br>&emsp; + Edge Locations, Cache Behaviors, TTL, and Cache Invalidation. <br>&emsp; + Comparing legacy OAI vs **Origin Access Control (OAC)** with SigV4 signing. | 15/10/2026 | 15/10/2026      | <https://docs.aws.amazon.com/cloudfront/>                         |
| 6   | - **Practice:** <br>&emsp; + Host a static site inside a private S3 bucket. <br>&emsp; + Create a CloudFront Distribution with OAC (`SigningProtocol: sigv4`) and scope the Bucket Policy to `AWS:SourceArn`. <br>&emsp; + Verify HTTPS delivery and run `create-invalidation`. | 16/10/2026 | 16/10/2026      | <https://cloudjourney.awsstudygroup.com/>                         |


### Week 3 Achievements:

* Understood how to structure, encrypt, and optimize Amazon S3 storage costs using Storage Classes and Lifecycle Rules.

* Mastered private bucket protection with Block Public Access, Bucket Policies, and HTTPS-only (`aws:SecureTransport`) enforcement.

* Successfully deployed an HTTPS static website fronted by Amazon CloudFront with Origin Access Control (OAC), blocking direct public S3 access.

* Became proficient with S3 and CloudFront CLI commands (`aws s3 cp`, `aws s3 sync --delete`, `aws cloudfront create-invalidation`).
