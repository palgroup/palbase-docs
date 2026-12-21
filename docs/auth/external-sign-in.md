> The full documentation index: https://palbase.studio/llms.txt

# External sign-in

Keep your current login and use a Palbase session for the same person across modules. A connection belongs to one environment. Palbase selects the account by the connection and the source's permanent user ID. Changing an email address, a display name or a phone number cannot select a different account.

| What you already run | Connection | What the client does |
|---|---|---|
| A backend that validates its own sessions | `backend` | Ask your backend for a one-time code and exchange it using PKCE. |
| An OpenID Connect identity provider | `oidc` | Start a browser authorization request and complete the return to your registered callback. |

If you want a partner application to sign in through Palbase as the identity provider, see [OpenID Provider](https://palbase.studio/docs/auth/openid-provider).

## Choose how to handle the first sign-in

Start in a separate environment. Use a dedicated client registration and separate secrets in every environment. The examples call the project's HTTPS origin from its SDK configuration. For `/admin` use the project secret in the `apikey` header from a trusted administrative service. On `/auth` use the publishable key. All JSON requests use `Content-Type: application/json`.

| `provisioning` | First sign-in of an unknown subject |
|---|---|
| `existing_only`, the default | Refused until an administrator binds the subject to an existing user. |
| `approval_required` | HTTP 202 with `approval_pending`. One review request is kept for seven days. No account or session is created while it waits. |
| `auto_create` | Create an account with the project's default roles when signups and local policy allow it. |

A subject is case-sensitive and must never be recycled. Use a stable database ID, or the OIDC `sub` for the registered issuer and client. An identity is unique in its connection. Each local account can have at most one identity per connection. Different connections can use the same subject with independent accounts. To use the same local account across two connections, verify and bind each one explicitly.

### Bind a known customer

Verify ownership of both accounts independently. Each email address or phone number already on the Palbase account must be verified. Anonymous accounts, banned users and platform owners cannot be linked. Send `POST /admin/external-connections/{connection}/identities` with the two permanent IDs.

```json
{
  "subject": "customer-8215",
  "user_id": "usr_0192f5e0-7c1a-7b3e-8d4f-1a2b3c4d5e6f"
}
```

Keep the identity ID and ETag. A duplicate or conflicting binding returns 409. An existing binding cannot be reassigned. Start the next login after the binding succeeds.

### Review a request

Read `GET /admin/external-connections/{connection}/identities?status=pending`. Both identity and connection lists take `limit` from 1 to 100 and an opaque `cursor` from the previous page's `next_cursor`. Protect the identity list because it contains the original subject.

Send `POST /admin/external-connections/{connection}/identities/{identity}/decision` with `If-Match` set to the quoted identity ID, a dot and its current revision, for example `"sid_123.1"`. A missing precondition returns 428. On 412, read the current record and check it again.

- `{"action":"approve","user_id":"usr_…" }` binds a verified existing account.
- `{"action":"approve"}` allows the next fresh login to create an account under `approval_required`.
- `{"action":"block"}` denies the subject, ends its sessions and keeps the decision across future sign-ins.
- `{"action":"restore"}` restores a blocked mapping to its original user. Review an unbound blocked subject with `approve`.

## Connect your own backend

Create a connection with `POST /admin/external-connections`.

```json
{
  "name": "Customer portal",
  "kind": "backend",
  "provisioning": "existing_only",
  "max_session_seconds": 900
}
```

Save `id` and store `connection_key` immediately in your backend's secret manager. A new key is shown once. Its holder can vouch for any subject on this connection, so give it only to the service that verifies logins. Keep the project secret out of that service.

1. The app creates a verifier locally. It sends only the S256 challenge to your backend.
2. Your backend checks the user session, CSRF protection and the expected browser origin. It gets the subject, session ID and timestamps from the validated session on the server.
3. Your backend calls `POST /auth/external/issue` with the connection credential and returns the resulting code only to the initiating app, over HTTPS with `Cache-Control: no-store`.
4. The app redeems the code at `POST /auth/external/exchange` with its original verifier. A code lasts at most 60 seconds and can be exchanged once.

### Backend example

Call this function only after session and request verification. Supply the server configuration from your secret store. Use a separate, non-secret identifier for the source session. A session cookie or access token must never serve as this identifier.

```ts
// src/server/issue-login.ts
type VerifiedSession = {
  subject: string
  sessionId: string
  authenticatedAt: Date
  expiresAt: Date
}

type BackendConfig = {
  projectOrigin: string
  publishableKey: string
  connectionId: string
  connectionKey: string
}

export async function issueLogin(
  config: BackendConfig,
  source: VerifiedSession,
  challenge: string,
) {
  if (typeof challenge !== "string" || !/^[A-Za-z0-9_-]{43}$/.test(challenge)) {
    throw new Error("Invalid S256 challenge")
  }
  const response = await fetch(new URL("/auth/external/issue", config.projectOrigin), {
    method: "POST",
    redirect: "error",
    headers: { apikey: config.publishableKey, "content-type": "application/json" },
    body: JSON.stringify({
      connection_id: config.connectionId,
      connection_key: config.connectionKey,
      subject: source.subject,
      source_session_id: source.sessionId,
      authenticated_at: source.authenticatedAt.toISOString(),
      expires_at: source.expiresAt.toISOString(),
      code_challenge: challenge,
    }),
  })
  if (response.status !== 201) throw new Error("Cannot issue a sign-in code")
  const { code, expires_at } = await response.json()
  return Response.json({ code, expires_at }, { headers: { "cache-control": "no-store" } })
}
```

`authenticated_at` is the original authentication time, at most 24 hours ago. Use the real future source expiry, at most 365 days away. The Palbase session ends at the earliest applicable deadline, including the connection cap of 60 to 3600 seconds. Its default is 900 seconds. Refresh and subsequent step-up cannot extend the upstream deadline. A fresh external sign-in is required when the session ends.

### Web client example

Use the [Web client's transport](https://palbase.studio/docs/web/overview) for the exchange. It sends the publishable key and handles the proof-of-work challenge. The existing `setSession` and `mfa` APIs finish the local login. In this example `/my-session/palbase-code` is a same-origin route that you implement with `issueLogin` above. Validate the CSRF token against the source session there.

```ts
// src/external-login.ts
import { createClient } from "palbase/web"

export function browserClient(url: string, publishableKey: string) {
  return createClient({ url, publishableKey })
}

type Client = ReturnType<typeof browserClient>
type Tokens = { access_token: string, refresh_token: string, expires_in: number }
type Challenge = { mfa_required: true, mfa_token: string, factors: string[] }

function base64url(bytes: Uint8Array) {
  return btoa(String.fromCharCode(...bytes)).replace(/\+/g, "-").replace(/\//g, "_").replace(/=+$/, "")
}

export async function pkce() {
  const verifier = base64url(crypto.getRandomValues(new Uint8Array(32)))
  const hash = await crypto.subtle.digest("SHA-256", new TextEncoder().encode(verifier))
  return { verifier, challenge: base64url(new Uint8Array(hash)) }
}

export async function finish(pb: Client, oidc: boolean, body: Record<string, string>) {
  const reply = await pb.transport.send({
    op: oidc ? "ExchangeExternalOIDC" : "ExchangeExternalCode",
    method: "POST",
    path: oidc ? "/auth/external/oidc/exchange" : "/auth/external/exchange",
    auth: [["ApiKeyAuth"]],
    answers: { 200: "json", 202: "json" },
    body: { kind: "json", contentType: "application/json", value: body },
  })
  if (reply.status === 202) return { pending: true } as const
  const login = reply.data as Tokens | Challenge
  if ("mfa_required" in login) return login
  return { user: await pb.auth.setSession(login) }
}

export async function signInFromPortal(pb: Client, csrf: string) {
  const { verifier, challenge } = await pkce()
  const r = await fetch("/my-session/palbase-code", {
    method: "POST",
    mode: "same-origin",
    redirect: "error",
    headers: { "content-type": "application/json", "x-csrf-token": csrf },
    body: JSON.stringify({ code_challenge: challenge }),
  })
  if (!r.ok) throw new Error("Portal sign-in failed")
  const { code } = await r.json()
  return finish(pb, false, { code, code_verifier: verifier })
}
```

Keep `mfa_token` in memory. For an offered TOTP factor, call `pb.auth.mfa.challenge(mfa_token, "totp", code)`. For an offered SMS factor, call `pb.auth.mfa.sendSmsCode(mfa_token)` and then `pb.auth.mfa.challenge(mfa_token, "sms", code)`. An external assertion supplies one factor. The session uses `aal1` and method `external`, or `aal2` after the independent local challenge. Recovery codes and trusted devices cannot replace the challenge in this flow.

## Connect an OpenID Connect provider

Register a dedicated authorization-code client at your issuer. Give each connection a distinct callback page in your app. Register that exact HTTPS URL and use the exact issuer for your organization, including its path and any trailing slash. On the admin server call `POST /admin/external-connections`. Substitute the client secret at runtime.

```json
{
  "name": "Workforce",
  "kind": "oidc",
  "issuer": "https://id.example.com/acme",
  "client_id": "customer-portal",
  "client_secret": "<read from your secret manager>",
  "redirect_uri": "https://portal.example.com/sso/return",
  "token_endpoint_auth_method": "client_secret_basic",
  "signing_alg": "RS256",
  "provisioning": "approval_required"
}
```

Palbase reads [OpenID discovery](https://openid.net/specs/openid-connect-discovery-1_0.html) when you create or rotate the connection. The issuer, authorization endpoint, token endpoint and JWKS must use the same public HTTPS origin, without redirects. Use lower-case DNS hostnames, the default HTTPS port, plain paths and no query or fragment. Private hosts are blocked. Supported client methods are `client_secret_basic`, `client_secret_post` and `none`. Omit the secret for `none`.

Choose one supported signing algorithm from `RS256`, `PS256` or `ES256`. The provider must support code flow with PKCE S256, a nonce and `max_age`. It must return a signed ID token with `kid`, `sub`, `auth_time` and the registered client as the sole audience. Public keys are read from the pinned JWKS endpoint. A provider requiring PAR or a different endpoint origin needs a compatible registration before it can be used.

1. Create a new verifier and challenge with `pkce()`. POST `connection_id` and `code_challenge` to `/auth/external/oidc/start` with the Web transport. Keep the verifier, returned `state`, connection ID and callback URI together in the initiating browser tab for at most five minutes.
2. Redirect to the exact returned `authorization_url`. Palbase uses a separate verifier and nonce with the issuer and requests only the `openid` scope.
3. On the registered page, check that the actual URL origin and path are the expected callback. Reject errors, duplicate parameters and unknown or mismatched state. Remove the saved transaction and clear the query string before loading any analytics. Set `Referrer-Policy: no-referrer` on this page.
4. Call `finish(pb, true, body)` with `connection_id`, `redirect_uri`, the original `code_verifier` and the returned `state` and `code`. Forward the returned `iss` unchanged when present. It is required when the provider advertises issuer identification.

### Browser redirect and return

Use the same client and the same trusted configuration on both pages. Set `connection`, `issuer` and `callback` from your app configuration. Never read them from a link or a return parameter. This example keeps a single pending sign-in per tab. Starting again replaces the previous one.

```ts
// src/workforce.ts
import { browserClient, finish, pkce } from "./external-login"

type Client = ReturnType<typeof browserClient>
type Registration = { connection: string, issuer: string, callback: string }
type Start = { authorization_url: string, state: string, expires_at: string }
const storageKey = "workforce-sign-in"

export async function startSSO(pb: Client, config: Registration) {
  const { verifier, challenge } = await pkce()
  const reply = await pb.transport.send({
    op: "StartExternalOIDC",
    method: "POST",
    path: "/auth/external/oidc/start",
    auth: [["ApiKeyAuth"]],
    answers: { 200: "json" },
    body: { kind: "json", contentType: "application/json", value: {
      connection_id: config.connection, code_challenge: challenge,
    } },
  })
  const { authorization_url, state, expires_at } = reply.data as Start
  const target = new URL(authorization_url)
  if (target.protocol !== "https:" || target.origin !== new URL(config.issuer).origin ||
      target.searchParams.get("state") !== state ||
      target.searchParams.get("redirect_uri") !== config.callback) {
    throw new Error("Unexpected authorization request")
  }
  sessionStorage.setItem(storageKey, JSON.stringify({ ...config, state, verifier, expires_at }))
  location.assign(target.href)
}

export async function completeSSO(pb: Client, config: Registration) {
  const url = new URL(location.href)
  const q = url.searchParams
  history.replaceState(null, "", url.pathname)
  const raw = sessionStorage.getItem(storageKey)
  sessionStorage.removeItem(storageKey)
  if (!raw || url.origin + url.pathname !== config.callback || url.hash ||
      q.has("error") || [...q.keys()].some(k => q.getAll(k).length !== 1)) {
    throw new Error("Invalid callback")
  }
  const saved = JSON.parse(raw)
  const state = q.get("state")
  const code = q.get("code")
  if (!code || !state || state !== saved.state || saved.issuer !== config.issuer ||
      saved.connection !== config.connection || saved.callback !== config.callback ||
      !(Date.parse(saved.expires_at) > Date.now()) ||
      (q.has("iss") && q.get("iss") !== config.issuer)) {
    throw new Error("Invalid or expired sign-in")
  }
  return finish(pb, true, {
    connection_id: config.connection, redirect_uri: config.callback,
    code_verifier: saved.verifier, state, code,
    ...(q.has("iss") ? { iss: config.issuer } : {}),
  })
}
```

The issuer's email, roles and assurance claims never set local privileges. Palbase verifies the issuer response, then applies the binding, risk decisions, hooks, account status, session limits and [sign-in policy](https://palbase.studio/docs/auth/overview). Under `passkey`, use interactive Palbase passkey sign-in. Under `mfa` an account needs a qualifying local factor before external login. Plan that enrollment before switching policy. A strict risk decision requires an enrolled TOTP factor for this flow. An initial external login cannot authorize sensitive changes requiring recent local authentication.

## Logout, rotation and incidents

- For a backend session, propagate every logout with `POST /auth/external/revoke`. Send `connection_id`, `connection_key` and exactly one of `source_session_id` or `subject`. A session ID closes that source session across devices. For a subject, also send `revoked_at` with the original RFC 3339 logout time. Palbase closes sign-ins through this connection authenticated up to and including that second. Wait for HTTP 204 and reuse the original time on retries to preserve later sign-ins. Issue a new source session ID on the next login.
- For a provider that supports [OpenID back-channel logout](https://openid.net/specs/openid-connect-backchannel-1_0.html), register `https://<ref>.palbase.studio/oauth/backchannel-logout?connection_id=<id>`. The issuer posts a signed `logout_token` as form data. A session-specific notification needs the same `sid` on the ID and logout tokens. A `sub`-only notification closes that subject's sessions up to the event time. Configure a short local lifetime when the issuer cannot send notifications.
- Also clear the app's local session at logout. Signing out locally does not terminate a separate session at your issuer. For your own services requiring immediate revocation, check [session standing](https://palbase.studio/docs/backend/authentication) before acting. Offline JWT verification alone cannot learn about a recent logout.
- Read `GET /admin/external-connections/{connection}` and use its ETag in `If-Match`. Send `PATCH /admin/external-connections/{connection}` with `{"enabled":false}` for emergency suspension. This ends the connection's sessions and invalidates unfinished logins. Other connections and local logins remain independent.
- Send `POST /admin/external-connections/{connection}/rotate` with `{}` for a backend key or a public OIDC client. For confidential clients send `client_secret` with its replacement. Store the newly issued backend key immediately. Every successful rotation or settings change ends sessions for that connection. Read the new ETag before further writes.

Account for bursts from shared server addresses. The sign-in service limits backend issue and revoke separately to 600 requests per minute per IP for each operation. Signed provider logout has its own limit of 150 per minute per IP. Honor `Retry-After` on 429 and prioritize logout delivery.

Keep credentials, codes, state, user identifiers and tokens out of URLs you construct, telemetry, support tickets and application logs. Record the request ID and outcome for diagnosis. Review the [audit trail](https://palbase.studio/docs/auth/audit) by connection and identity ID. A lost exchange response requires a fresh login. On HTTP 202 wait for a review decision, then start a new flow.
