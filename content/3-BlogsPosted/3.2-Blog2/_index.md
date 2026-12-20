---
title: "Blog 2"
date: 2026-12-05
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Securing Unity WebGL: Google OAuth 2.0 PKCE with Cognito Managed Login v2 & Server-Side Anti-Cheat

When you ship a Unity game to WebGL, every line of client logic executes inside the player's browser. That creates two practical security challenges: **making Google Sign-In smooth without trapping users in a stale account**, and **stopping players from forging gold or level-unlock requests**. Here is how I solved both in **Zombie Slayer**.

## 1. The `PreSignUp` Trigger Trap with Federated Google Logins

To let native email/password sign-ups enter the game right away, I attached a `PreSignUpFunction` Lambda trigger setting `autoConfirmUser = true`. Everything worked smoothly — until Google federation was enabled.

When a user signs in via **Google**, Cognito invokes the exact same `PreSignUp` Lambda with `triggerSource` set to `PreSignUp_ExternalProvider`. Unconditionally setting `autoConfirmUser = true` causes Cognito to reject federated sign-ins. The clean fix in `src/preSignup.mjs`:

```javascript
export const handler = async (event) => {
  if (event.triggerSource === "PreSignUp_SignUp") {
    event.response.autoConfirmUser = true;
    event.response.autoVerifyEmail = true;
  }
  return event;
};
```

## 2. Why `ManagedLoginVersion: 2` Matters for Google Account Switching

Another subtle bug surfaced when testing the `500×650` Google popup (`GoogleAuthBridge.jslib` + `postMessage`): after signing in with Google Account A once and logging out, clicking Google Sign-In again **silently reused Account A with no account picker**.

The root cause was that **classic Cognito Hosted UI (`ManagedLoginVersion: 1`) strips `prompt=select_account`** before redirecting to Google. Upgrading `ZombieSlayerUserPoolDomain` to **`ManagedLoginVersion: 2`** with default Managed Login branding — combined with silent iframe logout (`window.__zsSilentCognitoLogout`) — preserves `&prompt=select_account` all the way to `accounts.google.com` so players can switch accounts freely.

## 3. Built-in Forgot Password OTP Recovery

Alongside Google OAuth 2.0 + PKCE (`GET /auth/oauth-config`, `POST /auth/google/exchange`), email/password users get an in-game **Forgot Password OTP** flow inside `StartGame.unity` powered by `POST /auth/forgot-password` and `POST /auth/confirm-forgot-password`, eliminating the need for a separate SMTP server.

## 4. Server-Side Anti-Cheat with DynamoDB TTL

Early prototypes let the browser call `POST /profile/gold` and `PATCH /profile/level` directly. Anyone opening browser DevTools could POST `{"gold": 999999}` in three seconds.

I **removed both legacy routes completely** (verified `HTTP 404`) and replaced them with a two-step server-verified session flow on `MatchSessionsTable` (DynamoDB with **1-hour TTL**):

1. **Match Start:** Unity calls `POST /match/start { level }`. The server creates a unique `matchId` tied to the caller's JWT `sub`, storing `startedAt` and `ttl = now + 3600`.
2. **Match Finish:** Unity calls `POST /match/finish { matchId, kills, score }`. The server validates ownership, blocks replay calls, verifies elapsed duration against server time, reads reward multipliers from S3, and computes gold/level unlocks atomically.
3. **Zero Cleanup Jobs:** DynamoDB TTL automatically removes abandoned match sessions after one hour.

## 5. Key Takeaway

For browser games, the golden rule holds: **never trust client-computed rewards**. Pairing Cognito `ManagedLoginVersion: 2` (OAuth 2.0 PKCE) with TTL-backed server-verified match sessions keeps **Zombie Slayer** frictionless to join and resilient against tampering.
