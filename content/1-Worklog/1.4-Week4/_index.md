---
title: "Week 4 Worklog"
date: 2026-10-19
weight: 1
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

* Master Amazon VPC networking fundamentals, CIDR planning, Public/Private Subnets, and routing.
* Distinguish clearly between Security Groups and Network ACLs.
* Understand how to expose secure, throttled HTTPS endpoints using Amazon API Gateway HTTP API v2.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------- | ----------------------------------------------------------------- |
| 2   | - Study Amazon VPC fundamentals: <br>&emsp; + CIDR blocks, Public vs. Private Subnets, and Availability Zones. <br>&emsp; + Internet Gateway (IGW), NAT Gateway, and Route Tables. | 19/10/2026 | 19/10/2026      | <https://docs.aws.amazon.com/vpc/>                                |
| 3   | - Study network-layer security: <br>&emsp; + Comparing stateful Security Groups vs. stateless Network ACLs. <br>&emsp; + Least-privilege port exposure and keeping internal services private. | 20/10/2026 | 20/10/2026      | <https://cloudjourney.awsstudygroup.com/>                         |
| 4   | - **Practice:** <br>&emsp; + Create a custom VPC with 2 Public Subnets and 2 Private Subnets. <br>&emsp; + Attach an Internet Gateway, configure Route Tables, and verify subnet connectivity. | 21/10/2026 | 21/10/2026      | <https://cloudjourney.awsstudygroup.com/>                         |
| 5   | - Study Amazon API Gateway: REST API vs. **HTTP API v2**, routes, stages, and JWT authorization fundamentals. | 22/10/2026 | 22/10/2026      | <https://docs.aws.amazon.com/apigateway/>                         |
| 6   | - Practice creating a sample HTTP API v2 endpoint, configuring CORS for Unity WebGL, enabling throttling (`ThrottlingBurstLimit: 40`, `ThrottlingRateLimit: 20`), and testing over HTTPS with `curl`. | 23/10/2026 | 23/10/2026      | <https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api.html> |


### Week 4 Achievements:

* Mastered CIDR planning, Public/Private Subnet isolation, IGW/NAT routing, and layered VPC network security.

* Clearly distinguished Security Group (instance-level, stateful) and Network ACL (subnet-level, stateless) use cases.

* Understood why **API Gateway HTTP API v2** fits serverless game backends better than REST API (lower latency, lower cost, native JWT authorizer).

* Successfully configured CORS and request throttling to protect API endpoints at the edge.
