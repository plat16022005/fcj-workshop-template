---
title: "Authentication, Google OAuth PKCE & Forgot Password OTP"
date: 2026-12-20
weight: 1
chapter: false
pre: " <b> 5.4.1. </b> "
---

**Zombie Slayer** supports two seamless player identity paths backed by **Amazon Cognito User Pool** (`ap-southeast-1_OTUkSjem8`, `ESSENTIALS` tier) and `AuthFunction` (`src/auth.mjs`).

## 1. Auth API Endpoints

| Method & Route | Purpose |
|---|---|
| `POST /auth/register` | Creates a Cognito user using email/password |
| `POST /auth/login` | Authenticates via `ALLOW_USER_PASSWORD_AUTH` and returns ID/Access/Refresh tokens |
| `POST /auth/refresh` | Exchanges refresh token for fresh JWTs |
| `POST /auth/forgot-password` | Triggers Cognito OTP email verification code |
| `POST /auth/confirm-forgot-password` | Verifies OTP code and sets the new password |
| `GET /auth/oauth-config` | Tells Unity WebGL whether Google OAuth is enabled + Cognito Hosted UI domain & client ID |
| `POST /auth/google/exchange` | Exchanges Authorization Code + PKCE `code_verifier` for Cognito JWTs |

![Amazon API Gateway HTTP API v2 Routes and Authorizer](/images/5-Workshop/console/apigateway-routes.png)

*Live AWS Console screenshot of API Gateway HTTP API `zombie-slayer-backend (jquukmqknb)` showing configured routes and attached JWT authorizer on protected endpoints like `GET /leaderboard`.*

## 2. Guarding the `PreSignUp` Trigger for Federated Logins

Native email sign-ups are auto-confirmed so players can jump straight into the game. However, federated **Google** logins invoke the same `PreSignUp` Lambda with a different `triggerSource` (`PreSignUp_ExternalProvider`). Setting `autoConfirmUser` unconditionally causes Cognito to reject Google sign-ins.

`aws-backend/src/preSignup.mjs` prevents this with a targeted check:

```javascript
export const handler = async (event) => {
  if (event.triggerSource === "PreSignUp_SignUp") {
    event.response.autoConfirmUser = true;
    event.response.autoVerifyEmail = true;
  }
  return event;
};
```

## 3. Google OAuth 2.0 + PKCE Popup Flow

To deliver a smooth browser experience without leaving the Unity WebGL canvas:

1. Unity fetches `GET /auth/oauth-config` and generates a cryptographic PKCE `code_verifier` / `code_challenge`.
2. `Assets/WebGLTemplates/ZombieSlayer/index.html` exposes `window.__zsOpenGooglePopup` (called via `GoogleAuthBridge.jslib`), opening a centered `500×650` popup window to Cognito's `/oauth2/authorize` endpoint with `identity_provider=Google` and `prompt=select_account` (with redirect fallback if popups are blocked).
3. After the player picks a Google account, the callback page sends the authorization `code` back via `window.postMessage`.
4. Unity posts `{ code, codeVerifier, redirectUri }` to `POST /auth/google/exchange`, receiving JWT tokens, loading or creating the DynamoDB player profile, and entering the main menu.

## 4. Silent Cognito Logout

When a player clicks Sign Out, `window.__zsSilentCognitoLogout` loads Cognito's `/logout` endpoint in a hidden iframe to clear the Cognito session cookie silently without navigating away from the game screen, allowing the next player to choose any Google account cleanly.

## 5. Forgot Password (OTP)

Players who forget their password use the integrated OTP reset modal inside `StartGame.unity`:
1. Enter email → Unity calls `POST /auth/forgot-password` (Cognito emails a 6-digit OTP code).
2. Enter OTP code + new password → Unity calls `POST /auth/confirm-forgot-password`.
3. Immediately sign in with the updated password.

![Amazon Cognito Google Identity Provider Configuration](/images/5-Workshop/console/cognito-google-idp.png)

*Live AWS Console screenshot of Amazon Cognito User Pool showing the linked Google OAuth 2.0 Identity Provider (`openid email profile`) and attribute mappings (`email`, `name`, `username`).*
