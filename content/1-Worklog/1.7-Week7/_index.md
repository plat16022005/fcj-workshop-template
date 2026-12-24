---
title: "Week 7 Worklog"
date: 2026-11-09
weight: 1
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* Set up player identity management with Amazon Cognito User Pool and App Client.
* Protect mutating API routes with a JWT Authorizer on API Gateway HTTP API v2.
* Integrate registration, login, token refresh, and profile sync into the Unity game client.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------- | ----------------------------------------------------------------- |
| 2   | - Study Amazon Cognito User Pool (Essentials tier), public App Client without a client secret, and password sign-in / token refresh authentication flows. | 09/11/2026 | 09/11/2026      | <https://docs.aws.amazon.com/cognito/>                            |
| 3   | - Write a pre-sign-up Lambda trigger to auto-confirm native email sign-ups for frictionless onboarding. <br> - Scope its invocation permission to the User Pool for Confused Deputy protection. | 10/11/2026 | 10/11/2026      | <https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-lambda-pre-sign-up.html> |
| 4   | - Build authentication endpoints (register, login, refresh) and profile endpoints (view profile, upgrade stats). <br> - Attach a JWT authorizer validating issuer and audience on protected routes. | 11/11/2026 | 11/11/2026      | <https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html> |
| 5   | - Build Unity C# authentication client scripts to send HTTP requests, manage JWT storage, and handle automatic token refresh. | 12/11/2026 | 12/11/2026      | <https://docs.unity3d.com/ScriptReference/Networking.UnityWebRequest.html> |
| 6   | - **Practice & Testing:** <br>&emsp; + Wire the StartGame UI to Cognito. <br>&emsp; + Test account sign-up, case-insensitive username uniqueness, login, and stat upgrades. | 13/11/2026 | 13/11/2026      | <https://cloudjourney.awsstudygroup.com/>                         |


### Week 7 Achievements:

* Completed secure player authentication powered by Amazon Cognito User Pool and HTTP API v2 JWT Authorizer.

* Separated player profile storage from username uniqueness checks, with server-side gold deduction for stat upgrades.

* Connected the Unity C# client directly to the AWS backend for seamless registration, sign-in, and cloud progression sync.
