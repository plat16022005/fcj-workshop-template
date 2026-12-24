---
title: "Week 10 Worklog"
date: 2026-11-30
weight: 2
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

* Integrate Google OAuth 2.0 + PKCE sign-in with a popup window allowing account switching.
* Add Forgot Password OTP reset flow powered by Amazon Cognito.
* Implement server-side anti-cheat match verification using DynamoDB TTL.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------- | ----------------------------------------------------------------- |
| 2   | - Create an OAuth 2.0 Web Client in Google Cloud Console and add Google identity provider configuration to the SAM template. <br> - Write a PowerShell setup script to pass secrets safely via parameter overrides. | 30/11/2026 | 30/11/2026      | <https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-social-idp.html> |
| 3   | - **OAuth Debugging:** update the pre-sign-up Lambda trigger to run only for native sign-ups so federated Google logins succeed. <br> - Upgrade the Cognito domain to **Managed Login v2** with default branding so account selection prompts work reliably. | 01/12/2026 | 01/12/2026      | <https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-managed-login.html> |
| 4   | - Build the OAuth popup bridge and silent Cognito logout in the WebGL template. <br> - Add API endpoints to fetch OAuth configuration and exchange Google authorization codes for tokens. | 02/12/2026 | 02/12/2026      | <https://oauth.net/2/pkce/>                                       |
| 5   | - Implement **Forgot Password OTP** backend routes and build the OTP modal in the StartGame scene. | 03/12/2026 | 03/12/2026      | <https://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_ForgotPassword.html> |
| 6   | - **Anti-Cheat:** build match start and finish endpoints backed by DynamoDB with a 1-hour TTL to validate match duration before awarding gold or unlocking levels. <br> - Remove legacy endpoints that allowed clients to modify gold or level directly. | 04/12/2026 | 04/12/2026      | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html> |


### Week 10 Achievements:

* Google OAuth 2.0 + PKCE popup sign-in works smoothly with reliable account switching via Managed Login v2 and silent Cognito logout.

* Fixed the pre-sign-up trigger conflict blocking federated Google sign-ins.

* Delivered Forgot Password OTP recovery directly inside the game UI.

* Closed direct client reward-tampering endpoints in favor of TTL-backed server-verified match sessions.
