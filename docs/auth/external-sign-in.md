> The full documentation index: https://palbase.studio/llms.txt

# External sign-in

Keep your current login and use a Palbase session for the same person across modules. A connection belongs to one environment. Palbase selects the account by the connection and the source's permanent user ID. Changing an email address, a display name or a phone number cannot select a different account.

| What you already run | Connection | What the client does |
|---|---|---|
| A backend that validates its own sessions | `backend` | Ask your backend for a one-time code and exchange it using PKCE. |
| An OpenID Connect identity provider | `oidc` | Start a browser authorization request and complete the return to your registered callback. |

If you want a partner application to sign in through Palbase as the identity provider, see [OpenID Provider](https://palbase.studio/docs/auth/openid-provider).

## Set up in Studio

1. Open the environment in Studio and choose **Auth → External sign-in → Create connection**. Environment admins and owners can review connections. Changes require recent passkey verification.
2. Select **Custom backend** or **OpenID Connect**. Begin with **Linked accounts only** and a short session limit. Store any new connection key immediately. Leaving the page or closing the receipt hides it permanently. If you lose it, rotate the key.
3. Choose **Link account** under **Identities**. Verify the exact source subject and the existing Palbase user independently. If you choose **Require approval**, review each pending request before linking or allowing a new account.
4. Open **Integration guide** on the connection for the environment URL, connection ID and platform examples. Only the public connection ID and publishable configuration go into the app. Test the complete flow with a dedicated account before enabling it for customers.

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

Install `palbase` and import `createExternalBackend` on the server. The publishable key identifies the environment. Only the connection key gives the backend authority to issue a code. Use a separate, non-secret ID for each source session. A cookie or bearer token must never serve as that ID.

Mount the following handler at `POST /api/palbase/code`. Use your site's fixed HTTPS origin. Apply your usual request size limit and rate limit. Supply a function that validates the current login cookie, its expiry and revocation status and the CSRF token bound to that login. Return `null` on failure. On a native app route, authenticate the app's source session with your existing native authentication middleware. Never trust an origin header as authentication.

```ts
// src/server/issue-login.ts
import { createExternalBackend, type ExternalBackend, type ExternalBackendOptions } from "palbase/server"

type Login = {
  subject: string
  publicSessionId: string
  authenticatedAt: Date
  expiresAt: Date
}

type VerifyLogin = (request: Request, csrfToken: string) => Promise<Login | null>

export function codeHandler(
  serverConfig: ExternalBackendOptions,
  siteOrigin: string,
  verifyLogin: VerifyLogin,
) {
  const source = createExternalBackend(serverConfig)
  const headers = { "Cache-Control": "no-store" }
  return async function POST(request: Request) {
    const deny = (status: number) => new Response(null, { status, headers })
    const csrf = request.headers.get("x-csrf-token")
    if (request.method !== "POST" || !csrf || request.headers.get("origin") !== siteOrigin) {
      return deny(403)
    }
    if (request.headers.get("content-type")?.split(";")[0].trim() !== "application/json") {
      return deny(415)
    }
    const login = await verifyLogin(request, csrf)
    if (!login) return deny(403)
    const input = await request.json().catch(() => null)
    if (typeof input?.codeChallenge !== "string" || Object.keys(input).length !== 1) {
      return deny(400)
    }
    try {
      const { code } = await source.issueCode({
        subject: login.subject,
        sessionId: login.publicSessionId,
        authenticatedAt: login.authenticatedAt,
        expiresAt: login.expiresAt,
        codeChallenge: input.codeChallenge,
        signal: request.signal,
      })
      return Response.json({ code }, { headers })
    } catch (error) {
      return deny(error instanceof TypeError ? 400 : 503)
    }
  }
}

export async function endLogin(source: ExternalBackend, login: Login) {
  await source.revokeSession({ sessionId: login.publicSessionId })
}
```

Load `url`, `publishableKey`, `connectionId` and `connectionKey` from server configuration. In Next.js, export the handler returned by `codeHandler` as `POST` from a server route. Keep the key out of `NEXT_PUBLIC_*` and client components. Omitting browser credentials from outgoing requests to Palbase also keeps your cookie out of the exchange. Direct browser calls to the issue and revoke endpoints are rejected.

`authenticated_at` is the original authentication time, at most 24 hours ago. Use the real future source expiry, at most 365 days away. The Palbase session ends at the earliest applicable deadline, including the connection cap of 60 to 3600 seconds. Its default is 900 seconds. Refresh and subsequent step-up cannot extend the upstream deadline. A fresh external sign-in is required when the session ends.

### Web client example

Use your app's existing [Web client](https://palbase.studio/docs/web/overview) in a signed-out browser. The SDK generates the verifier in memory, redeems the single-use code for the configured connection and checks the account before saving the session. Wait for a signed-in result before opening protected content. The same three outcomes apply to OIDC, [iOS](https://palbase.studio/docs/ios/auth) and [Android](https://palbase.studio/docs/android/auth).

```ts
// src/external-login.ts
import type { createClient, ExternalSignInResult } from "palbase/web"

export type Client = ReturnType<typeof createClient>

export async function signInFromPortal(pb: Client, connectionId: string, csrf: string) {
  return pb.auth.signInWithBackend({
    connectionId,
    async requestCode(codeChallenge) {
      const response = await fetch("/api/palbase/code", {
        method: "POST",
        mode: "same-origin",
        credentials: "same-origin",
        cache: "no-store",
        redirect: "error",
        headers: { "Content-Type": "application/json", "X-CSRF-Token": csrf },
        body: JSON.stringify({ codeChallenge }),
      })
      if (!response.ok) throw new Error("Portal sign-in unavailable")
      return (await response.json()).code
    },
  })
}

export async function finish(
  result: ExternalSignInResult,
  ask: (type: "sms" | "totp") => Promise<string | null>,
) {
  if (result.status === "approvalPending") return result
  if (result.status === "signedIn") return result
  const factor = result.factors.includes("totp") ? "totp" : "sms"
  if (factor === "sms") await result.sendSmsCode()
  const code = await ask(factor)
  if (!code) {
    result.cancel()
    return
  }
  return result.verify(factor, code)
}
```

For `approvalPending`, show a waiting screen. After approval, start a fresh attempt. Keep an MFA challenge in memory only. An external assertion supplies one factor. The session uses `aal1` and method `external`, or `aal2` after the independent local challenge. Recovery codes and trusted devices cannot replace the challenge in this flow.

If you use HTTP directly, send `connection_id`, `code` and `code_verifier` to `POST /auth/external/exchange`. Pin the connection ID in the app's trusted configuration. Never get it from the code response. Use a fresh verifier and S256 challenge for every attempt.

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

### Browser redirect and return

If your app already has a browser callback bridge, use `pb.auth.signInWithOIDC({ connectionId, issuer, redirectURI, authorize })`. The `authorize` function opens the given authorization URL and returns the full HTTPS URL that arrived at the callback. Take all configuration from trusted app settings. Never derive it from return parameters.

For a browser popup, call `startSSO` directly from a click. The initiating page keeps the attempt in memory. This example requires a callback on the same trusted app origin, in the same browser storage partition. Use a separate minimal return page without third-party scripts, prefetching or analytics. Serve it with `Referrer-Policy: no-referrer` and `Cache-Control: no-store`. Exclude the query string from proxy and access logs.

```ts
// src/workforce.ts
import type { Client } from "./external-login"

export async function startSSO(pb: Client, connectionId: string) {
  const popup = window.open("about:blank", "_blank", "popup")
  if (!popup) throw new Error("Allow the sign-in popup")
  popup.opener = null
  try {
    const flow = await pb.auth.startOIDC({
      connectionId,
      issuer: "https://id.example.com/acme",
      redirectURI: "https://portal.example.com/sso/return",
    })
    const state = new URL(flow.authorizationURL).searchParams.get("state")
    const channel = new BroadcastChannel("workforce-" + state)
    let timer = 0
    try {
      const callback = await new Promise<string>((resolve, reject) => {
        channel.onmessage = ({ data }) => {
          if (typeof data === "string") resolve(data)
        }
        timer = window.setTimeout(() => reject(new Error("Sign-in expired")),
          Math.max(0, flow.expiresAt.getTime() - Date.now()))
        popup.location.replace(flow.authorizationURL)
      })
      return await flow.complete(callback)
    } catch (error) {
      flow.cancel()
      throw error
    } finally {
      window.clearTimeout(timer)
      channel.close()
    }
  } finally {
    popup.close()
  }
}
```

Run this script on the registered page before loading any other code. The page only forwards the callback to the waiting attempt. The SDK checks the actual URL and state, rejects duplicate parameters and provider errors, checks a returned issuer and consumes the attempt once. Use the same `finish` function as for a backend login.

```ts
// src/workforce-return.ts
const callback = location.href
const url = new URL(callback)
history.replaceState(null, "", url.pathname)
const states = url.searchParams.getAll("state")
if (url.origin + url.pathname === "https://portal.example.com/sso/return" &&
    states.length === 1 && /^[a-f0-9]{64}$/.test(states[0])) {
  const channel = new BroadcastChannel("workforce-" + states[0])
  channel.postMessage(callback)
  channel.close()
}
window.close()
```

For HTTP clients, post `connection_id` and a new S256 `code_challenge` to `/auth/external/oidc/start`. Keep the verifier, returned state and registered callback together for at most five minutes. Verify the issuer's origin, callback and state before opening the returned authorization URL. Palbase uses a separate verifier and nonce with the issuer and requests only the `openid` scope. Validate the exact callback, state, parameter uniqueness and issuer before exchanging. Reject errors and fragments. Send `connection_id`, `redirect_uri`, the original `code_verifier`, `state` and `code` to `POST /auth/external/oidc/exchange`. Forward `iss` unchanged when present. It is required when the provider advertises issuer identification.

The issuer's email, roles and assurance claims never set local privileges. Palbase verifies the issuer response, then applies the binding, risk decisions, hooks, account status, session limits and [sign-in policy](https://palbase.studio/docs/auth/overview). Under `passkey`, use interactive Palbase passkey sign-in. Under `mfa` an account needs a qualifying local factor before external login. Plan that enrollment before switching policy. A strict risk decision requires an enrolled TOTP factor for this flow. An initial external login cannot authorize sensitive changes requiring recent local authentication.

## Verify sign-in and source logout

1. Use an isolated environment, a dedicated test account and a fresh source session. Choose **Test connection** and **Start test** in Studio before signing in. The test records the environment's time and connection revision. It does not create users or sign anyone in on your behalf.
2. Sign in with your app. Complete any approval and MFA. Paste the resulting Palbase session ID (`sess_…`) into Studio. Choose **Check session** to check the user, identity and current roles. An optional permission name such as `orders.read` checks the account's current grant. Your application must still enforce its own authorization policy.
3. To test module access with the Web SDK, define a boolean flag `external_test` with a false default and set a true override only for the test account. Run the function below with the signed-in result. Submit the first report in place of the session ID. The SDK checks the anonymous default, refreshes the session and reads the user's override.
4. In the test environment, sign out at the source and deliver the logout to Palbase. Call the returned `afterLogout` function before local sign-out or token expiry. Submit the second report. Confirm a server-recorded source logout **and** HTTP 401 for the same previously accepted access token. Then clear the test client's local session. In the product, always clear the local session when the user signs out.

```ts
// src/test-external.ts
import type { ExternalSession } from "palbase/web"
import type { Client } from "./external-login"

export async function checkAccess(pb: Client, signedIn: ExternalSession) {
  const probe = await pb.auth.testExternalSession({
    sessionId: signedIn.sessionId,
    flag: "external_test",
  })
  return {
    firstReport: JSON.stringify(probe.report),
    afterLogout: async () => JSON.stringify(await probe.checkLogout()),
  }
}
```

The reports contain local IDs and observations. Keep them private. They cannot authorize a request. Studio looks up the session in the selected connection independently. It shows the app's Flags result separately from the server's session record. A local sign-out, expiration or key rotation cannot confirm delivery of a source logout. If the app still gets HTTP 200, check logout delivery. If the bearer changed, the session expired or the connection was edited, start a new test. Never paste a token, key, cookie, code or callback URL.

### Check the server record

From your administrative service, call `GET /admin/external-connections/{connection}/sessions` with `status=all` to include ended sessions. Filter by `user_id`, `identity_id` or the exact `session_id`.

- Save the page's `observed_at` and `revision` before signing in. For a fresh test, look for a later `created_at` and the same `connection_revision` on the new session. Start over if the connection changes.
- Check `refreshed_at` after renewing the session. Older records can lack a revision or refresh time. A missing value cannot confirm that step.
- A verified source logout that ends the session sets `status` to `revoked` and records the same time in `source_revoked_at` and `revoked_at`. A notification arriving after the session ended leaves the earlier cause intact.

The filtered `active_count` covers all matching sessions at `observed_at`, across pages. New sessions can begin before you apply a change. Use `GET /admin/external-connections/{connection}/activity` to check how many sessions a change actually ended.

## Upgrading an app that calls Auth directly

The helpers handle the sign-in states described above. If your app also calls the generated Auth API directly, rebuild it and check these cases before upgrading.

| Operation | What the caller needs to handle |
|---|---|
| `exchangeCustomToken` | Handle a second factor challenge before reading session fields. Keep the MFA token in memory. |
| `initiateRecovery`, `checkRecoveryStatus` | A 202 response carries a private receipt. Send `status_token` in the POST body. Handle a pending, approved, denied or expired request. Never use a user ID as a receipt or put the token in a URL. See [account recovery](https://palbase.studio/docs/auth/users). |
| Token responses | Support Bearer and DPoP. Native clients expose the wire value through `tokenType.rawValue` on Swift and `tokenType.value` on Android. Keep the same proof key for a DPoP session. |
| SMS enrollment | Handle the required recovery codes privately and update any test fixtures. |
| Auth settings | Include `sign_in_policy` when constructing a full settings response. |

## Logout, rotation and incidents

- In your server logout handler, call `source.revokeSession({ sessionId })` to close one session or `source.revokeSubject({ subject, revokedAt })` to sign the subject out across sessions. Persist the event until delivery succeeds. Keep its original time across retries.
- For a backend session, propagate every logout with `POST /auth/external/revoke`. Send `connection_id`, `connection_key` and exactly one of `source_session_id` or `subject`. A session ID closes that source session across devices. For a subject, also send `revoked_at` with the original RFC 3339 logout time. Palbase closes sign-ins through this connection authenticated up to and including that second. Wait for HTTP 204 and reuse the original time on retries to preserve later sign-ins. Issue a new source session ID on the next login.
- For a provider that supports [OpenID back-channel logout](https://openid.net/specs/openid-connect-backchannel-1_0.html), register `https://<ref>.palbase.studio/oauth/backchannel-logout?connection_id=<id>`. The issuer posts a signed `logout_token` as form data. A session-specific notification needs the same `sid` on the ID and logout tokens. A `sub`-only notification closes that subject's sessions up to the event time. Configure a short local lifetime when the issuer cannot send notifications.
- Also clear the app's local session at logout. Signing out locally does not terminate a separate session at your issuer. If your own service must check for a recent logout before a sensitive action, [verify the request with a fresh session check](https://palbase.studio/docs/backend/authentication#checking-a-session-before-a-sensitive-action). A signature check alone cannot detect a revoked session. Confirm that Palbase has received the source logout when testing this flow.
- Read `GET /admin/external-connections/{connection}` and use its ETag in `If-Match`. Send `PATCH /admin/external-connections/{connection}` with `{"enabled":false}` for emergency suspension. This ends the connection's sessions and invalidates unfinished logins. Other connections and local logins remain independent.
- Send `POST /admin/external-connections/{connection}/rotate` with `{}` for a backend key or a public OIDC client. For confidential clients send `client_secret` with its replacement. Store the newly issued backend key immediately. Every successful rotation or settings change ends sessions for that connection. Read the new ETag before further writes.

Account for bursts from shared server addresses. The sign-in service limits backend issue and revoke separately to 600 requests per minute per IP for each operation. Signed provider logout has its own limit of 150 per minute per IP. Honor `Retry-After` on 429 and prioritize logout delivery.

Keep credentials, codes, state, user identifiers and tokens out of URLs you construct, telemetry, support tickets and application logs. Record the request ID and outcome for diagnosis. Review the [audit trail](https://palbase.studio/docs/auth/audit) by connection and identity ID. A lost exchange response requires a fresh login. On HTTP 202 wait for a review decision, then start a new flow.
