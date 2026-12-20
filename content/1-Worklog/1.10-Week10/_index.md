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
| 2   | - Create an OAuth 2.0 Web Client in Google Cloud Console and add `GoogleIdentityProvider` to `template.yaml` under `HasGoogleOAuth`. <br> - Write `configure-google-auth.ps1` to pass secrets safely via parameter overrides. | 30/11/2026 | 30/11/2026      | <https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-social-idp.html> |
| 3   | - **OAuth Debugging:** guard `src/preSignup.mjs` with `event.triggerSource === "PreSignUp_SignUp"` so federated Google logins (`PreSignUp_ExternalProvider`) succeed. <br> - Upgrade Cognito domain to **`ManagedLoginVersion: 2`** with default branding so `&prompt=select_account` reaches Google. | 01/12/2026 | 01/12/2026      | <https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-managed-login.html> |
| 4   | - Build the OAuth popup bridge (`window.__zsOpenGooglePopup` 500×650, `postMessage`, `GoogleAuthBridge.jslib`) and silent logout (`window.__zsSilentCognitoLogout`) in the WebGL template. <br> - Add `GET /auth/oauth-config` and `POST /auth/google/exchange`. | 02/12/2026 | 02/12/2026      | <https://oauth.net/2/pkce/>                                       |
| 5   | - Implement **Forgot Password OTP** (`POST /auth/forgot-password`, `POST /auth/confirm-forgot-password`) and build the OTP modal in `StartGame.unity` (`AuthUIManager.cs`). | 03/12/2026 | 03/12/2026      | <https://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_ForgotPassword.html> |
| 6   | - **Anti-Cheat:** build `src/match.mjs` (`POST /match/start`, `POST /match/finish`) backed by `MatchSessionsTable` (1-hour TTL) to validate match duration before awarding gold/unlocking levels. <br> - Remove legacy `POST /profile/gold` and `PATCH /profile/level` routes (verified `HTTP 404`). | 04/12/2026 | 04/12/2026      | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html> |


### Week 10 Achievements:

* Google OAuth 2.0 + PKCE popup sign-in works smoothly with reliable account switching via `ManagedLoginVersion: 2` and silent Cognito logout.

* Fixed the `PreSignUp` trigger conflict blocking federated Google sign-ins.

* Delivered Forgot Password OTP recovery directly inside the game UI.

* Closed direct client reward-tampering endpoints in favor of TTL-backed server-verified match sessions.
