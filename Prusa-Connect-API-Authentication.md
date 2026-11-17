# Prusa Connect API: authentication

← Back to [Prusa Connect API overview](Prusa-Connect-API) · Label key: **[O]** observed, **[I]** inferred, **[verified]** confirmed against a live account, **[S]** consistent with Prusa's self-hosted Connect server source ([prusa3d/prusa-connect](https://github.com/prusa3d/prusa-connect) v0.1.0-beta.1)

Connect has several kinds of credentials:

| Credential | Used by | Sent as | Where it comes from |
|---|---|---|---|
| **Prusa Account access token** (a JWT) | Web app, PrusaSlicer, third-party tools | `Authorization: Bearer …` on `/app/*`, `/slicer/*` and GraphQL; MQTT password | OAuth2 + PKCE at `account.prusa3d.com` |
| **Printer token + fingerprint** | Printers | `Token` + `Fingerprint` headers on `/p/*`. Buddy firmware sends both on `GET /p/ws` **[S]** ([printer-configuration.md:24-35](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/docs/src/content/docs/printer-configuration.md?plain=1#L24-L35)) | `/p/register` ([printer protocol](Prusa-Connect-API-Printer-Protocol#3-registration-pregister)). The `prusa_printer_settings.ini` that Connect offers in each printer's settings also holds it, in `[service::connect]` **[S]** ([printer-configuration.md:137-140](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/docs/src/content/docs/printer-configuration.md?plain=1#L137-L140)) |
| **Camera token + fingerprint** | Cameras | `Token` + `Fingerprint` (+ `User-Agent`) | Connect UI / `/p/camera` ([cameras](Prusa-Connect-API-Cameras)) |
| **Per-printer "Prusa Connect API key"** (`prusaconnect_api_key` in the printer detail; a `slicer_token` alias reported by the community was not in a live response) | OrcaSlicer, PrusaSlicer ≤2.9 "PrusaConnect" print host | `X-Api-Key` | Printer settings in Connect ([upload shim](Prusa-Connect-API-Slicer-Integration#octoprint-compatible-upload-shim)) |
| **Team token** | Pre-registering Buddy printers | Written into `prusa_printer_settings.ini` | `POST /app/teams/{team_id}/token` |
| **`SESSID` cookie** (legacy) | Old server-side login | Cookie | `/app/login/prusa-auth` |

**There are no personal access tokens.** Neither the web app nor any public client offers a user API key. Every third-party tool reuses one of the public OAuth clients below.

---

## Prusa Account OAuth2 (authorization code + PKCE)

Every known client is a **public client** (no client secret), uses `code_challenge_method=S256`, and gets a JWT access token plus a rotating refresh token.

| Client | `client_id` | `redirect_uri` | `scope` | PKCE verifier |
|---|---|---|---|---|
| Connect web app | `MRHTlZhZqkNrrQ6FUPtjyusAz8nc59ErHXP8XkS4` (published in `https://connect.prusa3d.com/environment.js`) | `https://connect.prusa3d.com/login/auth-callback` | `basic_info user_operations email_lists openid connect employee` | 128 chars |
| PrusaSlicer | `oamhmhZez7opFosnwzElIgE2oGgI2iJORSkw587O` [ServiceConfig.cpp:57](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/Biz/Network/ServiceConfig.cpp#L57) | `prusaslicer://login` | `basic_info` | 40 chars `[A-Za-z0-9]` |
| Legacy server-side login (`GET /app/config`) | `f3WksSbEFcVd9MvvhYjTixKsWUph94geAVr8Yn56` | `https://connect.prusa3d.com/app/login/prusa-auth` | – | – (sets `SESSID`) |

* **Scopes:** PrusaSlicer requests only `basic_info`, and its token is still accepted by Connect REST, GraphQL and MQTT. So scopes do not appear to gate the Connect API **[I]**.
* **Redirect URIs:** a script running on your own machine cannot receive the web app's redirect (`https://connect.prusa3d.com/login/auth-callback`). The PrusaSlicer client's custom-scheme redirect is easier to intercept. That is why most community tools ([gioelemo/prusa-mcp](https://github.com/gioelemo/prusa-mcp), [BogdanStamenovic/prusa-connect](https://github.com/BogdanStamenovic/prusa-connect)) reuse it.

### 1. Authorize (browser)

```
https://account.prusa3d.com/o/authorize/?response_type=code
  &client_id=<client_id>
  &code_challenge=<base64url(sha256(verifier)) without '='>
  &code_challenge_method=S256
  &scope=basic_info
  &redirect_uri=prusaslicer://login
  [&embed=1&language=en&choose_account=1]      # PrusaSlicer extras
```

* **Social login:** PrusaSlicer also knows `https://account.prusa3d.com/login/{service}?next=/o/authorize/?…`.
* **No `state`:** PrusaSlicer sends no `state` parameter.
* **Callback:** the browser is redirected to `prusaslicer://login?code=…`.

Source: [UserAccountCommunication.cpp:45-84](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/Biz/UserAccount/UserAccountCommunication.cpp#L45-L84), [UserAccountCodeChallengeGenerator.cpp:14-63](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/Biz/UserAccount/UserAccountCodeChallengeGenerator.cpp#L14-L63)

### 2. Exchange the code

```http
POST https://account.prusa3d.com/o/token/
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=<code>&client_id=<client_id>&redirect_uri=prusaslicer://login&code_verifier=<verifier>
```

* **Response:** `access_token` (JWT), `refresh_token`, and `shared_session_key`. PrusaSlicer requires all three to be non-empty and never uses `shared_session_key` [UserAccountSession.cpp:183-205](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/Biz/UserAccount/UserAccountSession.cpp#L183-L205) [UserAccountSession.cpp:402-438](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/Biz/UserAccount/UserAccountSession.cpp#L402-L438).
* **Expiry:** clients read it from the JWT `exp` claim, not from `expires_in`.

### 3. Refresh

```http
POST https://account.prusa3d.com/o/token/
Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token&client_id=<client_id>&refresh_token=<refresh_token>
```

* **Refresh tokens are single-use.** Each refresh returns a new pair. A second app instance refreshing with an old token gets `invalid_grant`, according to a PrusaSlicer comment [UserAccountCommunicationTokenBase.cpp:334-339](https://github.com/prusa3d/PrusaSlicer/blob/e6c85c50dcc56f9968a61dfdd7a3b695e1004037/src/slic3r-shared/src/Slic3r/Biz/UserAccount/UserAccountCommunicationTokenBase.cpp#L334-L339).
* **When to refresh:** the web app refreshes about 60 s before `exp`. PrusaSlicer refreshes at `exp − max(lifetime/24, 10 s)`.
* **Lifetimes [verified]:**
  * access token: **2 hours** (7200 s);
  * refresh token: **30 days**.
  * Neither JWT has an `iat` claim; these were measured from `exp` immediately after a login.
* **JWT claims [verified]:**
  * Access token: `app` (`"connect"`), `connect_id`, `exp`, `is_employee`, `jti`, `scope` (the granted scopes, space-separated), `sid`, `sub` (integer user id), `type` (`"access"`).
  * The refresh token is also a JWT: `app`, `exp`, `jti`, `sid`, `sub`, `type`.
* **Signing [S]:** Prusa's self-hosted server describes the Prusa Account token as an RS256 JWT, checked offline against the issuer's published JSON Web Key Set ([extensions.md:170](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/docs/src/content/docs/extensions.md?plain=1#L170)). It names no issuer or key-set URL. The same verifier expects claims the live token lacks (next bullet), so treat the algorithm as Prusa's description, not as checked against a real token.
* **Claims mismatch [I]:** that server's `prusa-account` verifier requires `iss` and `exp`, reads `sub` as a string, and optionally checks `aud`, `nbf` and `iat` ([token.go:16-27](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/adapters/auth/prusaaccount/token.go#L16-L27), [token.go:60-74](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/adapters/auth/prusaaccount/token.go#L60-L74)). The live access token above has no `iss` and an integer `sub`, so that verifier would refuse it. Prusa's docs say the real Prusa Account integration lives in a private repository ([human-auth.md:357-359](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/docs/src/content/docs/human-auth.md?plain=1#L357-L359)), so the live result stands.

### 4. Who am I

`GET https://account.prusa3d.com/api/v1/me/` with `Authorization: Bearer …`

* **Response fields used:** `id` (the MQTT username), `public_username`, `email`, `avatar_small` (absolute URL), and in older versions `avatar_large` / `avatar`.
* **Connect's own view:** `GET https://connect.prusa3d.com/app/login`, or GraphQL `GetMe`.

### 5. First-time Connect use

The web app calls `POST https://connect.prusa3d.com/app/register` (Bearer) once after a user's first login, to create the Connect user `web:jwt-DkO1I18g.js`.

### Logout

* `https://account.prusa3d.com/logout` exists, but no client calls it, and no token-revocation endpoint is used.
* The web app also has `POST /app/logout`.

---

## Using the token

| Surface | How |
|---|---|
| REST `https://connect.prusa3d.com/app/*` | `Authorization: Bearer <access_token>` |
| PrusaSlicer endpoints `/slicer/*` | Same |
| GraphQL `https://connect-api.prusa3d.com/graphql` | Same, plus `graphql-client-name: connect-web` (web app only) |
| MQTT `wss://mqtt.prusa3d.com:8084/mqtt` | username = user id (`sub` / `me.id`), password = access token. **[verified]**: any client id is accepted |
| Embedded webview cookie | `POST https://connect.prusa3d.com/slicer/login` with the Bearer header sets a session cookie for the web app (PrusaSlicer) |
| Mobile gateway `https://connect-mobile-api.prusa3d.com/api/v1/*` | `Authorization` header. Community tools report that the web JWT works **[I]**; a check from the Connect page in a browser was blocked by CORS, so this is still unverified |

* **Optional headers:** `X-Request-Source` and `X-Client-Version` are supported by the web app's middleware but not set by it **[O]**.
* **The web app's own storage:** `localStorage['auth.access_token']`, `localStorage['auth.refresh_token']`, and a cookie `auth.access_token=<jwt>; path=/`. Prusa's self-hosted server also names `auth.access_token` as the cookie the Connect web client keeps its Prusa Account token in **[S]** ([principals.go:21-26](https://github.com/prusa3d/prusa-connect/blob/b194cb83b682822e95e839a3cecf4391f3929e87/internal/platform/auth/session/principals.go#L21-L26)). Some community tools tell users to copy the token from there.

Minimal Python sketch of the PKCE flow, using the PrusaSlicer client:

```python
import base64, hashlib, secrets, urllib.parse, requests

CLIENT_ID = "oamhmhZez7opFosnwzElIgE2oGgI2iJORSkw587O"
REDIRECT = "prusaslicer://login"
verifier = secrets.token_urlsafe(48)[:64]
challenge = base64.urlsafe_b64encode(hashlib.sha256(verifier.encode()).digest()).rstrip(b"=").decode()
print("Open:", "https://account.prusa3d.com/o/authorize/?" + urllib.parse.urlencode({
    "response_type": "code", "client_id": CLIENT_ID, "scope": "basic_info",
    "code_challenge": challenge, "code_challenge_method": "S256", "redirect_uri": REDIRECT}))
code = input("Paste the code= value from the prusaslicer://login?code=… redirect: ")
tok = requests.post("https://account.prusa3d.com/o/token/", data={
    "grant_type": "authorization_code", "code": code, "client_id": CLIENT_ID,
    "redirect_uri": REDIRECT, "code_verifier": verifier}).json()
printers = requests.get("https://connect.prusa3d.com/app/printers",
                        headers={"Authorization": f"Bearer {tok['access_token']}"}).json()
```

**Getting the code:** if PrusaSlicer is installed, it is registered for `prusaslicer://` and will grab the redirect. To read the code yourself, look in the browser's dev tools (Network tab) for the redirect.

---
Pages: [Overview](Prusa-Connect-API) · **Authentication** · [Printer protocol](Prusa-Connect-API-Printer-Protocol) · [REST](Prusa-Connect-API-REST) · [GraphQL & MQTT](Prusa-Connect-API-GraphQL-and-MQTT) · [Slicer integration](Prusa-Connect-API-Slicer-Integration) · [Cameras](Prusa-Connect-API-Cameras) · [Enums](Prusa-Connect-API-Enums)
