---
title: "Week 7 Worklog"
date: 2026-11-09
weight: 1
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* Set up player identity management with Amazon Cognito User Pool and App Client.
* Protect mutating API routes with a JWT `CognitoAuthorizer` on API Gateway HTTP API v2.
* Integrate registration, login, token refresh, and profile sync into the Unity game client.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------- | ----------------------------------------------------------------- |
| 2   | - Study Amazon Cognito User Pool (`ap-southeast-1_OTUkSjem8`, `ESSENTIALS` tier), public App Client (`GenerateSecret: false`), and `ALLOW_USER_PASSWORD_AUTH` / `ALLOW_REFRESH_TOKEN_AUTH`. | 09/11/2026 | 09/11/2026      | <https://docs.aws.amazon.com/cognito/>                            |
| 3   | - Write `src/preSignup.mjs` Lambda trigger to auto-confirm native email sign-ups for frictionless onboarding. <br> - Attach `PreSignUpPermission` scoped with `SourceArn` for Confused Deputy protection. | 10/11/2026 | 10/11/2026      | <https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-lambda-pre-sign-up.html> |
| 4   | - Build `src/auth.mjs` (`/auth/register`, `/auth/login`, `/auth/refresh`) and `src/profile.mjs` (`/profile`, `/profile/upgrade`). <br> - Attach `CognitoAuthorizer` validating JWT issuer and audience. | 11/11/2026 | 11/11/2026      | <https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html> |
| 5   | - Build Unity C# clients (`Assets/Scripts/AWS/AwsAuthManager.cs`, `AwsConfig`) using `UnityWebRequest` to manage JWT storage and automatic token refresh. | 12/11/2026 | 12/11/2026      | <https://docs.unity3d.com/ScriptReference/Networking.UnityWebRequest.html> |
| 6   | - **Practice & Testing:** <br>&emsp; + Wire `StartGame.unity` UI to Cognito. <br>&emsp; + Test account sign-up, case-insensitive username uniqueness via `UsernamesTable`, login, and stat upgrades. | 13/11/2026 | 13/11/2026      | <https://cloudjourney.awsstudygroup.com/>                         |


### Week 7 Achievements:

* Completed secure player authentication powered by Amazon Cognito User Pool and HTTP API v2 JWT Authorizer.

* Separated player profile storage (`UsersTable`) from uniqueness enforcement (`UsernamesTable`), with server-side gold deduction for stat upgrades.

* Connected the Unity C# client directly to the AWS backend for seamless registration, sign-in, and cloud progression sync.
