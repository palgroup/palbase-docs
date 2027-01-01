> The full documentation index: https://palbase.studio/llms.txt

# Auth

Every environment has its own auth: its users, their sessions, the ways they may sign in, and the rules for all three. Nothing of it is shared with another environment, and nothing in it needs code of yours. This section is about setting it up and running it. Signing a person in from an app is [Web Auth](https://palbase.studio/docs/web/auth), and checking their token in a backend is [Authentication](https://palbase.studio/docs/backend/authentication).

Already have a login service or corporate identity provider? [External sign-in](https://palbase.studio/docs/auth/external-sign-in) lets you keep it while Palbase handles account mapping and module access.

## Where it is configured

Studio, the CLI and the Auth API read and update the same environment.

- In **Studio**, open **Authentication** in the environment. **Users** shows accounts and sign-in activity. Use **Roles** to group permissions, **Permissions** to review the catalog and **Permission history** to see who changed them. The other pages are **Providers**, **Sessions**, **Audit log**, **Test accounts**, **Templates** and **Settings**.
- The **CLI** runs `auth:*` commands in the environment selected with `palbase use` or `-E`. It asks for confirmation before changing a production environment. See [Choosing an environment](https://palbase.studio/docs/cli/overview#choosing-an-environment).
- Call the **Auth API** at `/admin/*` on the project's address with a secret key. Use `createServer({ url, secretKey }).auth` on a server or `Palbase.auth` in a `palbase/backend` app. An app's publishable key cannot call these endpoints.

| What | Studio | CLI | Admin call |
|---|---|---|---|
| The settings | **Authentication › Settings** (passwords, email confirmation, passkeys, email links, token lifetimes, security emails) | [`auth:settings:get`](https://palbase.studio/docs/cli/reference#palbase-authsettingsget), [`auth:settings:set`](https://palbase.studio/docs/cli/reference#palbase-authsettingsset) | `GET`/`PUT /admin/auth-settings` |
| Sign-in providers | **Authentication › Providers** | `auth:providers:*` | `/admin/providers`, `/admin/social-auth` |
| Users | **Authentication › Users** | `auth:users:*`, `auth:import` | `/admin/users` |
| Sessions | **Authentication › Sessions** | `auth:users:sign-out` | `/admin/sessions` |
| [Roles](https://palbase.studio/docs/auth/users#roles) | **Authentication › Roles** | `auth:roles:*` | `/admin/roles` |
| [Permission catalog](https://palbase.studio/docs/auth/users#permission-catalog) | **Authentication › Permissions** | `auth:permissions:*` | `/admin/permissions` |
| Effective permissions | **Authentication › Users** → select a user | `auth:users:permissions` | `/admin/users/{uid}/permissions` |
| [Permission changes](https://palbase.studio/docs/auth/users#permission-history) | **Authentication › Permission history** | `auth:permissions:history` | `/admin/permissions/history` |
| Blocking hooks | — | `auth:hooks:*` | `/admin/hooks` |
| OAuth clients | — | `auth:oauth-clients:*` | `/admin/oauth-clients` |
| Signing keys | — | `auth:signing-keys`, `auth:signing-keys:rotate` | `/admin/signing-keys` |
| The audit trail | **Authentication › Audit** | `auth:audit`, `auth:audit:export`, `auth:audit:verify` | `/admin/audit` |
| Test users | **Authentication › Test accounts** | `auth:test-users:*` | `/admin/test-users` |
| Auth's emails | **Authentication › Templates** | `notify:templates:*` | `/notify/templates/email/{slug}/{locale}` |

The pages of this section:

- [Sign-in Providers](https://palbase.studio/docs/auth/providers): email, phone, Google, Apple, GitHub and Microsoft, Apple's Game Center and Google Play Games for games, and guest accounts.
- [Users & Roles](https://palbase.studio/docs/auth/users): the users list, banning, signing out, deleting and exporting a user, roles, and bringing users over from another project.
- [Blocking Hooks](https://palbase.studio/docs/auth/hooks): an endpoint of yours that auth asks, and waits for, before a sign-up, a sign-in or a token.
- [Audit Trail](https://palbase.studio/docs/auth/audit): who did what, chained so a change to the record shows.
- [OpenID Provider](https://palbase.studio/docs/auth/openid-provider): other apps signing in with your users' accounts, service accounts, and sign-in tokens your server makes.

## The settings

```sh
palbase auth:settings:get
palbase auth:settings:set password_min_length=12 confirm_email_required=true
palbase auth:settings:set redirect_urls='["https://app.example.com/**","myapp://callback"]'
```

`auth:settings:set` takes `key=value` pairs. A value that reads as JSON is taken as JSON (`12`, `true`, a list); any other is text, so `site_url=https://app.example.com` needs no quotes. Only the keys given change.

A change is made against the revision it was read at. `GET /admin/auth-settings` answers the revision in its `ETag` header, and `PUT /admin/auth-settings` needs it back in `If-Match`: without it the answer is `428 settings_revision_required`, and with a revision that is no longer current, `412 settings_revision_conflict`. A change someone made in the meantime, in Studio or another terminal, is never overwritten; the CLI and Studio do this for you. From a server:

```ts
// scripts/auth-settings.ts
import { createServer } from "palbase/server";

const palbase = createServer({ url: process.env.PALBASE_URL!, secretKey: process.env.PALBASE_SECRET_KEY! });

const current = await palbase.auth.adminGetAuthSettings();
const saved = await palbase.auth.adminUpdateAuthSettings({
  headers: { "If-Match": current.headers.get("etag") ?? "" },
  // Only the fields sent change; an unknown field is refused.
  body: { password_min_length: 12, confirm_email_required: true },
});
console.log(saved.data.password_min_length, saved.headers.get("etag"));
```

Every field is checked against the values that will be in force together, so a maximum password length below the minimum, or a refresh token shorter-lived than the access token, is refused (`400`).

### Minimum sign-in policy

Set `sign_in_policy` for one environment through the admin API. Start with a test environment. Have users enroll and **test** their credentials before raising the minimum. Keep a separate working passkey for anyone who might need to replace a lost authenticator.

| Value | What opens a user session |
|---|---|
| `standard` (default) | Existing sign-in methods, subject to account factors, device checks and project rules. |
| `mfa` | A verified authenticator app code (TOTP) or an independent SMS challenge after the first method, or a passkey with user verification. A second text after phone sign-in does not qualify. |
| `passkey` | A normal WebAuthn credential with user presence and user verification. Recovery credentials have a separate purpose. |

1. Read `GET /admin/auth-settings` on your server and keep the response's `ETag` including its quotes. Keep the secret key on the server.
2. Send `PUT /admin/auth-settings` with that value in `If-Match` and a JSON body such as `{"sign_in_policy":"mfa"}`. A missing revision returns 428. A stale one returns 412. Read the settings again and review the change before retrying.
3. Read the setting back and test a new sign-in. Raising the minimum **ends every existing user session in the environment**, including sessions that already met it. Refresh tokens for those sessions stop working. Returning to `standard` permits new sign-ins without restoring any ended sessions.

In both stricter modes, a trusted device, an email code or a recovery code alone cannot satisfy the minimum. New users can start with passkey signup where enabled. A password-only signup is refused even when the address would need confirmation. A user without a qualifying factor can receive `403 second_factor_required`. For `403 passkey_required`, start the normal WebAuthn flow. Apply the same rules to [sign-in with your own server](https://palbase.studio/docs/auth/openid-provider#signing-in-with-your-own-server).

The stricter modes set a one-hour idle limit and a 24-hour absolute limit on a new session. A shorter configured lifetime still applies. A refresh cannot lower the required authentication level.

### New users

`signups_enabled` (default `true`) lets your apps create accounts. Off, every way a client opens one answers `403 signups_closed`: a sign-up with a password, a passkey sign-up, a guest, a phone's first code and a provider's first sign-in. People who have an account sign in as before, and your server still creates users with the secret key (`POST /admin/users`, imports, test users): it is how a closed app lets someone in.

```sh
palbase auth:settings:set signups_enabled=false
```

`invitations_by_provider_sign_in` (default `false`) lets a Google sign-in take up an [invitation](https://palbase.studio/docs/auth/users#inviting-someone) not yet taken up, at an address Google vouches for (Gmail, or a Google Workspace domain), whether sign-ups are open or closed: the person invited may sign up with Google from the invitation's link instead of choosing a password. Off, an invitation is taken up by its link, or another way that proves the address (a password reset, a sign-in link).

`device_request_details` (default `false`) keeps the name a device gives itself when it asks to sign in with the [device flow](https://palbase.studio/docs/auth/openid-provider#signing-in-a-device) (`device_name`) and answers the place its address is in (`location`) on the request your approval page reads. Off, a device request is kept and answered with the client, the address and the user agent alone.

### Passwords and email

| Key | Default | What it says |
|---|---|---|
| `password_min_length` | `8` | The shortest password accepted, 6 to 64. |
| `password_max_length` | `64` | The longest, never below the shortest. |
| `confirm_email_required` | `false` | A new email account confirms its address before it signs in. With it on, a sign-up answers no session, and a sign-in before the confirmation is `403 email_not_confirmed`. |
| `email_verification_method` | `code` | How an address is confirmed: a one-time `code` in the email, or a `link`. |

Under `standard`, with `confirm_email_required` off a new user is signed in before confirming their address, but nothing that signs in to the account is added until they confirm it — a second factor (authenticator app, text or email code), a passkey, recovery codes, a recovery contact, a trusted device, a first password or a linked provider is answered `403 email_unconfirmed` — so have your app ask for the confirmation before it offers MFA or a passkey.

A password found in a known breach is refused at sign-up and on every change (`400 password_breached`). Users created with the secret key can skip that check (`skip_password_hibp`).

### Your app's name

| Key | Default | What it says |
|---|---|---|
| `app_name` | none | Your app's name, as its people know it (`Koz`): what an [invitation](https://palbase.studio/docs/auth/users#inviting-someone)'s email and page say the person is invited to — "Koz invited you", "Join Koz". One line, 64 characters at most. Empty: "An app invited you". Only the invitation says it; auth's other emails stay brand-neutral. **Authentication › Settings › Your app** sets it too. |

### Links in auth emails

| Key | Default | What it says |
|---|---|---|
| `site_url` | none | The base of the links in auth emails: `https://app.example.com/auth/verify-email?token=…`, and the same for `reset-password` and `magic-link`. Empty: the pages auth serves itself. |
| `redirect_urls` | `[]` | Where a request's `redirect_to` may send a link instead: up to 100 URLs, wildcards and app schemes (`myapp://callback`) allowed. |

The order in which they are used, and the pages your site needs, are in [Where email links land](https://palbase.studio/docs/web/auth#where-email-links-land). A web app registered with `palbase apps:env:set <app> --redirect <url>` adds its redirects to the allow-list too.

### Sessions and tokens

| Key | Default | What it says |
|---|---|---|
| `access_token_ttl_seconds` | 1800 (30 minutes) | The access token's lifetime, 60 to 86400. |
| `refresh_token_ttl_seconds` | 2592000 (30 days) | The refresh token's, 3600 to 7776000: how long a user stays signed in without using the app. |
| `max_concurrent_sessions` | `0` | The most live sessions one user may hold; `0` is no limit. |
| `concurrent_session_strategy` | `revoke_oldest` | Past the limit: end the user's oldest sessions (`revoke_oldest`), or refuse the new sign-in with `409 max_sessions_reached` (`deny_new`). |
| `session_device_binding` | `false` | A session belongs to the device it was opened on: a refresh from another device, browser or operating system ends it. A change of network is only recorded in the audit trail. |
| `inactive_user_days` | `0` | Ban accounts with no sign-in, refresh or session activity for this many days, with the reason `inactive`: `0` is never, otherwise 30 to 3650. Test users are left alone; [unbanning](https://palbase.studio/docs/auth/users#banning) lets them back in, and the days are counted anew from then. |

A refresh token is used once: each refresh answers a new pair. An app that never received the answer sends the same refresh token again, and stays signed in as long as the token that replaced it was not used:

- within 30 seconds it gets the same new refresh token;
- later, a session bound to a key of the device (DPoP, as the iOS and Android SDKs' sign-ins are) still gets the same one, since only that device can sign the request;
- later, any other session gets another new refresh token for a day after the first answer, and the one answered before stops working.

A refresh token presented again in any other case, or one that stopped working, ends the session: someone else holds a copy of it.

A [guest](https://palbase.studio/docs/auth/providers#guests) has no way back but their session. One that is bound to a key of the device goes on for as long as that device signs its requests: past the end of its refresh token, and with one that was used before, so that a lost answer or a phone restored from a backup ends nothing. Each refresh still answers a new one. Where you set `refresh_token_ttl_seconds`, a guest's session ends with it as any other does. Once the guest is an account, the session is as any other.

`POST /auth/token/revoke` ends the session of a refresh token. For one that is bound to a key it wants that key's signature too (`401 invalid_dpop_proof`), so a copied refresh token cannot sign anybody out.

### Passkeys

| Key | Default | What it says |
|---|---|---|
| `passkey_require_identifier` | `true` | A passkey sign-up carries an identifier. With it off, an account can be only its passkey. |
| `passkey_identifier_kind` | `email` | Which identifier that is: `email` or `phone`. |

The origins a passkey is accepted from are the environment's web apps; see [Passkeys](https://palbase.studio/docs/web/auth#passkeys).

### Guests

`anonymous_sign_ins` (default `false`) lets a visitor have an account and a session without signing up. See [Guests](https://palbase.studio/docs/auth/providers#guests).

### Risk

| Key | Default | What it says |
|---|---|---|
| `risk_engine_enabled` | `false` | Score every sign-up and sign-in for risk, from 0 to 1. |
| `risk_step_up` | `0.3` | At this score a sign-in asks for a second factor: an email code when the account has none (it proves the inbox; the session it opens is `aal1`, as an email code is not a second factor). |
| `risk_strict_step_up` | `0.6` | At this score it asks for a strong one, an authenticator app or a passkey, when the account has one. A recovery code does not stand in for it: `/auth/mfa/recovery` answers `400 factor_not_allowed`, and the challenge's `mfa_token` stays for the strong factor. |
| `risk_block` | `0.8` | At this score the sign-up or sign-in is refused, answered as a wrong password or a failed sign-up would be, so the refusal does not tell anyone the account exists. |

The three scores are set together, in that order (step up < strict step up < block). The score is made from the device's attestation, the account's own sign-in history, and, when the environment connects its own account with them, [Fingerprint](https://fingerprint.com) and [MaxMind](https://www.maxmind.com). A risk engine that cannot answer refuses a sign-up with `503` rather than letting it through.

Those two, and [Have I Been Pwned](https://haveibeenpwned.com), are connected with the environment's own credentials, from a server:

| Call | What it does |
|---|---|
| `PUT /admin/integrations/fingerprint` | `{ api_key, region? }`: a Server API key, and `us`, `eu` or `ap`. The app sends the agent's visitor id as `fingerprint_visitor_id` with a sign-in. |
| `PUT /admin/integrations/maxmind` | `{ account_id, license_key }` |
| `PUT /admin/integrations/hibp` | `{ api_key, requests_per_minute? }`: turns on the breached-account watch. Each user's address is checked every 30 days, and an account found in a breach must reset its password at its next sign-in (`403 password_reset_required`). `GET /admin/breach-watch` says how many it checked and found. |

`GET /admin/integrations` says which are connected; the credentials are never answered. `DELETE /admin/integrations/{name}` disconnects one.

### Security emails

`security_notifications` lists the changes a user is emailed about: `password_changed`, `email_changed` (told to the old address), `identity_linked`, `identity_unlinked`, `mfa_factor_enrolled`, `mfa_factor_removed`, `mfa_recovery_code_used` (with how many codes are left), `passkey_added`, `passkey_removed`. A second factor or a passkey added or removed, and a recovery code used (`mfa_factor_enrolled`, `mfa_factor_removed`, `mfa_recovery_code_used`, `passkey_added`, `passkey_removed`), are mailed by default, in every project: a change to what a user signs in with that they did not make is how a stolen password shows. A recovery code opens that one sign-in: the account's second factors stay, and the next sign-in asks for one again. The others are off until the project turns them on. Each is sent only to a confirmed address, in the user's language, with its own template (`auth.security_<kind>`). **Authentication › Settings › Security notifications** turns each on and off.

### The OpenID provider

`oauth_login_url` and `fapi_enabled` are the environment's [OpenID Provider](https://palbase.studio/docs/auth/openid-provider#its-sign-in-page)'s.

### App Attest

`app_attest_mode` is `off` (the default), `monitor` or `enforce`: the switch of the backend routes marked `attest: true` ([Device attestation](https://palbase.studio/docs/backend/authentication#device-attestation)), read by the environment's machines every 30 seconds. `monitor` and `enforce` need an iOS or Android app registered with the environment (`palbase apps:env:set`).

Auth enrols a device when the app proves it: an iOS device's App Attest key (`POST /auth/devices/attest/ios`), or an Android device's Keystore key, whose attestation chain must end in one of Google's hardware attestation roots with no certificate on Google's revocation list, the key in the phone's secure hardware, the phone locked with a verified boot, and the app the registered package signed with a registered certificate (`POST /auth/devices/attest/android`). Both take the challenge of `POST /auth/devices/challenge` and need no session. The three are limited to 10 calls in 15 minutes per installation (or signed-in user) at an address: past that, `429 rate_limit_exceeded` with `Retry-After`, which the SDKs report as `enrolment_rate_limited`. An address has no limit over its installations, since a carrier puts thousands of phones behind one: past 1,500 calls in 15 minutes each further one answers a [proof of work](https://palbase.studio/docs/web/auth#proof-of-work) first. Auth verifies a request's proof when a server asks it to (`POST /admin/attest/devices/assert`, with the secret key; a passing verdict names the device, its `device_id` and `platform`), and answers the mode at `GET /admin/attest/devices/attest-policy` and the last hours' counts at `GET /admin/attest/devices/observations`. Palbase's iOS and Android SDKs do the enrolment and the proofs by themselves.

## Signing keys

The environment's tokens are signed with its own keys, `ES256`, and its key set is public at `https://<ref>.palbase.studio/.well-known/jwks.json`. That is how a backend checks a token without asking auth ([How the token is verified](https://palbase.studio/docs/backend/authentication#how-the-token-is-verified)).

```sh
palbase auth:signing-keys
palbase auth:signing-keys:rotate
```

Keys rotate on their own every 90 days. A key is published in the key set a day before it starts signing, so a verifier that reads the key set once a day already holds it. A key that stops signing goes on verifying the tokens it signed until the longest of them has expired, and is then retired. Its status says where it is: `next` (published, not signing), `active` (signs), `grace` and `verification_only` (verify only), `retired` (gone from the key set).

`auth:signing-keys:rotate` (`POST /admin/signing-keys/rotate`) makes the change now: the published next key, or a new one, signs from then on. Tokens already issued keep working. Rotate when you think a key may have been exposed; a verifier that sees the new `kid` reads the key set again.

## Auth's emails and texts

Auth sends its emails through the project's notifications, from templates that belong to the environment: `auth.email_verify` and `auth.email_verify_code` (confirming an address), `auth.password_reset`, `auth.magic_link`, `auth.user_invitation` (an [invitation](https://palbase.studio/docs/auth/users#inviting-someone)), `auth.mfa_otp` (a sign-in code by email), and the security emails above. A phone code is the SMS template `auth.sms_otp`.

**Authentication › Templates** edits them in each language and sends a test. Until the environment has its own email provider, auth's mail goes through the platform's shared sender with the default text; your edits are used once your own provider is connected ([Notifications](https://palbase.studio/docs/backend/notifications#every-channel-but-one-needs-a-provider-of-yours)). The shared sender holds each environment to its limits — 10 emails a minute and 100 an hour on Free, 60 and 1,000 when it pays —, each address to 5 an hour and 20 a day, sends nothing to an address that bounced or to a domain that takes no mail, and stops an environment whose mail bounces for a day ([The shared sender's limits](https://palbase.studio/docs/backend/notifications#the-shared-senders-limits)). The routes that send these emails to the address they name — a sign-in link, a reset, a verification sent again, a recovery started — ask a [proof of work](https://palbase.studio/docs/web/auth#proof-of-work) first, which the SDKs solve. The same templates are reachable as any others: `palbase notify:templates:set`, or `PUT /notify/templates/email/{slug}/{locale}` ([Templates](https://palbase.studio/docs/backend/notifications#templates)).

## Between environments

```sh
palbase config:diff --from staging --to main
palbase config:copy --from staging --to main
```

The auth part of `config:copy` makes the target's settings, phone sign-in, social providers, roles, blocking hooks and OAuth clients equal to the source's. Secrets are not copied: a provider secret the target lacks is named, with the command that sets it, and a hook or confidential OAuth client made in the target gets a secret of its own, printed once.

## Related

- [Web Auth](https://palbase.studio/docs/web/auth): the sign-in flows in an app
- [Authentication](https://palbase.studio/docs/backend/authentication): the token in a backend
- [Test Users](https://palbase.studio/docs/backend/test-users): accounts for tests
- [Webhooks](https://palbase.studio/docs/server/webhooks): `user.deleted`, `session.ended` and the other events auth sends
- [CLI reference](https://palbase.studio/docs/cli/reference#auth): every `auth:*` command
