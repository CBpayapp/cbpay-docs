---
title: "Social login (Google, Apple, Microsoft, Meta)"
description: "Sign up and sign in with Google, Apple, Microsoft and Facebook, passwordless"
slug: en/guides/social-login
lang: en
source_url: https://docs.cbpayapp.com/en/guides/social-login
---
> **Environments:** Test `https://cryptobank.qbank.cl/platform` (`pk_test_...`) - Live `https://api.qbank.cl/platform` (`pk_...`).

Your users can sign up and sign in with **Google, Apple, Microsoft or
Facebook** — no passwords to create or remember. CBPay uses the **token
exchange** model: the "Continue with…" button lives in your front end, the
user approves at the provider, your front end receives a credential and
passes it to the API; CBPay **verifies it cryptographically** and returns
the session.

```mermaid
sequenceDiagram
    participant U as User
    participant F as Your front end
    participant G as Provider (Google/Apple/MS/Meta)
    participant API as CBPay API
    U->>F: click "Continue with Google"
    F->>G: provider SDK (popup)
    G-->>F: credential (id_token / access_token)
    F->>API: POST /v1/auth/oauth {org, provider, credential}
    API->>G: verify signature and audience
    API-->>F: CBPay session (access_token)
```

> **Note**
Social login is enabled by your operator (organization), and **each
organization uses its own** Google/Apple/Microsoft/Meta apps, so the user
sees YOUR brand on the consent screen. Check which providers are active
with `GET /v1/auth/oauth/providers`.
## 1. Discover the enabled providers

To render the right buttons, your front end asks which providers are active
and with which `client_id`:

```bash
curl "https://api.qbank.cl/platform/v1/auth/oauth/providers?org=cbpay"
```

```json
{
  "providers": [
    { "provider": "google", "client_id": "1234567890-abc.apps.googleusercontent.com" },
    { "provider": "apple", "client_id": "com.yourcompany.cbpay.web" }
  ]
}
```

It is a public endpoint (no token needed): the `client_id` is not secret.

## 2. Get the credential in your front end

Each provider hands you a credential through its own SDK. Minimal examples:

#### Google

With [Google Identity Services](https://developers.google.com/identity/gsi/web):

```html
<script src="https://accounts.google.com/gsi/client" async></script>
<div id="g_id_onload"
     data-client_id="YOUR_CLIENT_ID"
     data-callback="onGoogle"></div>
<div class="g_id_signin"></div>
<script>
function onGoogle(response) {
  // response.credential is the id_token (JWT) you send to CBPay
  fetch("https://api.qbank.cl/platform/v1/auth/oauth", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      org: "cbpay", provider: "google", credential: response.credential
    })
  });
}
</script>
```

#### Apple

With [Sign in with Apple JS](https://developer.apple.com/documentation/sign_in_with_apple/sign_in_with_apple_js):
the response object carries `authorization.id_token`, which is what you send
as `credential`.

```js
const data = await AppleID.auth.signIn();
await fetch("https://api.qbank.cl/platform/v1/auth/oauth", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    org: "cbpay", provider: "apple", credential: data.authorization.id_token
  })
});
```

Apple returns the user's name **only the first time**; store it in your
front end if you need it. The email may be a private relay alias
(`...@privaterelay.appleid.com`) — it is valid and stable.

#### Microsoft

With [MSAL.js](https://learn.microsoft.com/entra/identity-platform/msal-overview):
after `loginPopup`, the result's `idToken` is the credential.

```js
const result = await msalInstance.loginPopup({ scopes: ["openid", "email", "profile"] });
await fetch("https://api.qbank.cl/platform/v1/auth/oauth", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    org: "cbpay", provider: "microsoft", credential: result.idToken
  })
});
```

#### Meta (Facebook)

With the [Facebook Login SDK](https://developers.facebook.com/docs/facebook-login/web):
Facebook is not OIDC, so you send the session's **access_token**.

```js
FB.login(function(response) {
  if (response.authResponse) {
    fetch("https://api.qbank.cl/platform/v1/auth/oauth", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        org: "cbpay", provider: "facebook",
        credential: response.authResponse.accessToken
      })
    });
  }
}, { scope: "email" });
```

## Human verification for new OAuth accounts

The optional `turnstile_token` is used only when this request would create a new account. Existing OAuth sign-ins do not need it. If the organization gate is enforced, send the fresh token returned by the Turnstile widget:

```json
{
  "org": "cbpay",
  "provider": "google",
  "credential": "eyJhbGciOiJSUzI1Ni…",
  "type": "person",
  "turnstile_token": "<fresh-turnstile-token>"
}
```

Without a valid token the API returns `400 turnstile_required`. Render the widget again and retry the same new-account request with the fresh token.

## 3. Exchange the credential for a session

```bash
curl -X POST https://api.qbank.cl/platform/v1/auth/oauth \
  -H "Content-Type: application/json" \
  -d '{
    "org": "cbpay",
    "provider": "google",
    "credential": "eyJhbGciOiJSUzI1Ni…",
    "type": "person",
    "pow": {"challenge": "<challenge>", "suffix": 1847293}
  }'
```

**New user** → the account is created and returns `201`:

```json
{
  "account": { "id": "9b1deb4d-…", "type": "person", "email": "ana@gmail.com", "display_name": "Ana" },
  "access_token": "eyJhbGciOiJIUzI1Ni…",
  "expires_at": "2026-07-09T21:00:00Z",
  "created": true
}
```

**Existing user** → signs in and returns `200` with `access_token`,
`account_id` and `role` (same as password login).

The `type` field (`person` | `company`, default `person`) is only used when
creating the account; it is ignored if the account already exists.

During attack mode, `pow` is optional for an existing-user login but required
when this request creates a new account. Obtain it from
`POST /v1/auth/pow-challenge` with `purpose: "oauth"` and the provider identity
key as the email value: `provider:subject@oauth.local` (for example,
`google:provider-subject@oauth.local`). The challenge is bound to that exact
value and is only for the account-creation path.

### How create vs. sign-in is decided

```mermaid
flowchart TD
    A[Verified credential] --> B{Identity already linked?}
    B -->|yes| C[Sign in to that account]
    B -->|no| D{Account with that email exists<br/>and provider verified it?}
    D -->|yes| E[Link the provider and sign in]
    D -->|no| F[Create new account + pending 2FA enrollment]
```

## 4. Social login and 2FA

OAuth login follows the same factor gate as password login. A new OAuth account returns `201` with `created: true`, `account`, and `status: "pending_2fa_enrollment"` instead of a session. An existing member without an enrolled factor receives `200` with the same pending enrollment shape. Follow `next` and use the returned `pending_token` with the public registration enrollment endpoints; do not send it as a bearer session.

After TOTP or SMS enrollment, the API returns the normal session. OAuth
auto-linking does not bypass mandatory enrollment. If the account already has
OTP enabled on login, the normal login second step also remains available:
`POST /v1/auth/oauth` returns `otp_required: true` and a `pending_token`,
completed with `POST /v1/auth/login/otp`. Passkey login with
`must_enroll_2fa` likewise returns `pending_2fa_enrollment`; complete the
registration with TOTP or SMS before receiving a session.

## 5. Link and unlink providers

A signed-in user can manage their sign-in methods:

```bash
# List linked providers
curl https://api.qbank.cl/platform/v1/me/identities \
  -H "Authorization: Bearer <token>"

# Link another provider (with a fresh credential from that provider)
curl -X POST https://api.qbank.cl/platform/v1/me/identities \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{ "provider": "apple", "credential": "eyJhbGci…" }'

# Unlink
curl -X DELETE https://api.qbank.cl/platform/v1/me/identities/apple \
  -H "Authorization: Bearer <token>"
```

You cannot unlink your **only** sign-in method: if the account has no
password and that provider is the only one linked, the API responds
`409 last_login_method` (set a password or link another provider first).

## Errors

| HTTP | `error` | What it means |
|---|---|---|
| 400 | `invalid_provider` | Provider outside `google/apple/microsoft/facebook` |
| 400 | `pow_required` | Attack mode requires a valid proof of work for a new account; request a challenge with `purpose: "oauth"` and retry the same creation request |
| 400 | `provider_not_configured` | Your organization has not enabled that provider |
| 401 | `invalid_credential` | The credential is invalid, expired or from another app |
| 409 | `email_conflict` | An account with that email already exists; sign in with your current method and link the provider from your session |
| 409 | `identity_taken` | That provider is already linked to another account |
| 409 | `last_login_method` | You cannot unlink your only sign-in method |

## FAQ

#### Do I need to handle redirects or OAuth callbacks?
    No. The consent flow happens in your front end with the provider SDK;
    you only send the resulting credential to CBPay. There are no callback
    pages or server-side state.
#### Can a user have both a password AND social login?
    Yes. They can register with email/password and later link Google, or
    the other way around. All methods point to the same account as long as
    the email matches and is verified.
#### What if the provider does not return a verified email?
    No automatic linking by email (prevents someone from claiming another
    person's email). A standalone account tied to that identity is created;
    the user can add email/password later.
#### Is the provider credential usable as a CBPay token?
    No. The provider credential is used once to verify you; every following
    call uses the CBPay `access_token`.
Passkey login also respects the enrollment gate: when `must_enroll_2fa` is true, `POST /v1/auth/passkey/login/finish` returns `pending_2fa_enrollment` and the member completes the registration wizard before receiving a session. A member still marked `RegisterPending` (email not yet verified) receives `invalid_credential` until the mailbox is confirmed; that is separate from the 2FA enrollment gate.

## Privacy for the initial social-login name

When the identity provider supplies an email-shaped name or a name that is only
a phone or document number, the new
account starts with a neutral visible name instead. Integrations should treat
the returned `display_name` as display-only and not assume it is an email.
