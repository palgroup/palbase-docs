> The full documentation index: https://palbase.studio/llms.txt

# Sign-in Providers

An environment's users sign in with email, a phone number, an account at Google, Apple, GitHub or Microsoft, or as a game's player with Apple's Game Center or Google Play Games, and visitors can have a guest account before they sign up. Email is always on. Every other way is off until you turn it on, in Studio's **Auth › Providers** or with `palbase auth:providers:set` ([Game Center and Google Play Games](#game-center-and-google-play-games) in Studio alone).

```sh
palbase auth:providers:list
```

`auth:providers:list` prints each provider, whether it is on, its clients, and the secrets it keeps (by name; a secret is never printed).

## Email

Email sign-in cannot be turned off, and has no switch of its own: an account with an address signs in with its password, a magic link or a passkey, as the app offers. Its rules are the environment's [auth settings](https://palbase.studio/docs/auth/overview#passwords-and-email): password lengths, whether an address is confirmed before the first sign-in, whether the confirmation is a code or a link, and where the links in its emails land.

The emails are sent through the environment's notifications ([Auth's emails and texts](https://palbase.studio/docs/auth/overview#auths-emails-and-texts)).

## Phone

A phone number signs in with a code texted to it (`POST /auth/otp`, then `POST /auth/otp/verify`), and a text can be a second factor. Its codes go through the environment's own SMS provider or verification service, set up in the notifications module ([SMS, codes and WhatsApp](https://palbase.studio/docs/backend/notifications#sms-codes-and-whatsapp)) — and, with neither, through Palbase's shared verification channel, with nothing to set up, billed at carrier cost plus 10% past $4 a month ([Usage & Limits](https://palbase.studio/docs/getting-started/usage-and-limits)).

```sh
palbase auth:providers:set phone --enable
palbase auth:providers:set phone otp_ttl_seconds=120 otp_max_attempts=5 allow_signups=false
palbase auth:providers:disable phone
```

| Setting | Default | What it says |
|---|---|---|
| `allow_signups` | `true` | A code sent to a number no account has makes an account. With it off, only existing accounts sign in by phone. |
| `otp_ttl_seconds` | `300` | How long a code is good for, 1 to 300 seconds. |
| `otp_max_attempts` | `5` | Wrong codes allowed before the code is spent, 3 to 10. |
| `sender` | `sms` | Who makes the code: `sms` (auth makes it, and texts it through your SMS provider with the template `auth.sms_otp`) or `verify` (your verification service makes and checks it). |
| `sms_second_factor` | `true` | Whether a text may be a user's second factor. Turn it off if you hold texts too weak for one. |

Studio sets them under **Auth › Providers**, the phone row's settings. Which countries a text may reach is the notifications settings' (`sms_countries`, `sms_blocked_countries`). A phone sign-in that is off answers `provider_not_enabled`.

## Google, Apple, GitHub and Microsoft

Social sign-in has three parts, set up per provider:

- **The switch.** A provider that is off signs no one in, whatever its clients say.
- **Clients.** A client is one app's way in: its `key`, the `application_key`, `platform` (`web`, `ios`, `macos`, `android`) and `variant` (a build: `release`, `debug` …) it serves, and the provider's own identifiers for it. An app asks for the clients of its application, platform and variant (`GET /auth/oauth/config`) and gets what a sign-in button needs, with nothing secret in it. A **browser client** sends the person to the provider's page and back; a **native client** signs in with the platform's own sheet (Sign in with Apple, Google's and Microsoft's SDKs) and hands auth the provider's ID token.
- **Secrets.** A browser client names the stored secret it uses (`credential_ref`). Secrets are kept by a name you choose, encrypted, and never answered. A native client needs none.

### What each provider needs

Register this callback with the provider, for every browser client:

```text
https://<ref>.palbase.studio/auth/oauth/callback/<provider>
```

`<provider>` is `google`, `apple`, `github` or `microsoft`. The host is the address the environment signs in at: its own, or [your own sign-in domain](#your-own-sign-in-domain) once it signs in there. Studio shows it, ready to copy, as **Backend callback URL** in the provider's settings, and `palbase auth:providers:list` prints each provider's. After the provider sends the person back there, auth sends them on to your app's **return URI**: one of the client's `return_uris`, exactly as listed, or the sign-in is refused (`invalid_return_uri`).

| Provider | Browser client | Its secret | Native clients |
|---|---|---|---|
| Google | `web_client_id`: the OAuth client id of a **Web application** client in Google Cloud | That client's secret | iOS and macOS: `bundle_id`, `ios_client_id`, `redirect_uri`. Android: `package_name`, `android_client_id`, `server_client_id` (the Web application client's id), `signing_certificate_sha1` |
| Apple | `services_id`: a **Services ID** with Sign in with Apple turned on | A Sign in with Apple **key** (the `.p8` file), with your Team ID and the key's Key ID | iOS and macOS: `bundle_id` |
| GitHub | `oauth_client_id`: an **OAuth App**'s client id | The OAuth App's client secret | — (browser only) |
| Microsoft | `application_id`: an app registration's **Application (client) ID**, and the `directory` it takes accounts from | A client secret of that registration | iOS, macOS and Android: `application_id`, `bundle_id` or `package_name`, `redirect_uri`, `directory` |

A Microsoft `directory` is `common` (work, school and personal accounts), `organizations` (work and school), `consumers` (personal), or the id of one organization's directory, for its accounts alone. Apple on Android signs in through the browser.

### From the CLI

```sh
# Google: a browser client named web, its return URI, and its secret from stdin.
palbase auth:providers:set google --client-id 1234567890-abc.apps.googleusercontent.com \
  --return-uri https://app.example.com/signin/callback --secret-stdin < google-secret.txt
palbase auth:providers:set google --enable

# Apple: the Services ID, and the .p8 key with its team and key ids.
palbase auth:providers:set apple --client-id com.example.web --return-uri https://app.example.com/signin/callback \
  --secret-stdin --team-id ABCDE12345 --key-id XYZ987WVU6 < AuthKey_XYZ987WVU6.p8
palbase auth:providers:set apple --enable

# Microsoft, for work and school accounts only.
palbase auth:providers:set microsoft --client-id 00000000-0000-0000-0000-000000000000 --directory organizations \
  --return-uri https://app.example.com/signin/callback --secret-stdin < microsoft-secret.txt
```

- `--client-id` sets the browser client that `--client` names (`web` by default), making it when the provider has none of that name. `--application` and `--variant` say what it serves (`app` and `release` by default); `--return-uri`, repeated, replaces its return URIs.
- `--secret-stdin` reads the secret from standard input, never from the command line, and keeps it under `--credential` (the provider's name by default).
- `--clients-file clients.json` replaces the provider's clients with a file's `{ "browser_clients": […], "native_clients": […] }`: the way to set native clients, and several at once.
- `palbase auth:providers:disable <provider>` turns a provider off and keeps its clients and secrets. `palbase auth:providers:secret:delete <name>` deletes a stored secret; one a client still uses is refused.

### In Studio

**Auth › Providers** lists every provider with its switch. A social provider's settings hold its clients (**Add client**: the client key, application key, platform, variant, browser or native, and the fields the table above names) and its **Browser credentials**: a secret saved under a credential key, which a browser client then selects. A Google client JSON or an Apple `.p8` file can be imported instead of pasting.

A change is made against the configuration read when the form opened: one saved elsewhere in the meantime is refused, and the form asks you to reopen it. The admin calls are the same: `GET /admin/social-auth` answers an `ETag`, and `PATCH /admin/social-auth/providers/{provider}` and `PUT /admin/social-auth/credentials/{key}` take it in `If-Match`.

### When the address is an existing account's

A provider account that is already linked signs in to its user. One that is not:

- **links to the account that holds its email address**, and signs in to it, when the provider hosts that address (Google for Gmail and Workspace addresses, Apple for iCloud addresses) and the account's address was confirmed and it has no second factor;
- **is refused** with `409 identity_link_required` when another account holds the address on any other terms: the person signs in to that account and links the provider from there;
- **makes a new account** when no account holds the address.

A signed-in user links another provider to their own account with the same flow (`purpose: "link"`). The app's side of the browser flow is in [Social sign-in](https://palbase.studio/docs/web/auth#social-sign-in).

## Game Center and Google Play Games

A player of a game is already known to the device: Apple's Game Center on iOS and macOS, Google Play Games on Android. Neither has a page to sign in at, so there is nothing to type and no browser: the game asks the device for a proof, auth checks it with Apple or Google, and the player has an account. Both are off until you turn them on in Studio's **Auth › Providers**.

**Do not make Play Games the only way into your game.** Google's rule is that Play Games Services "must not be used as your game's primary identity system" ([Google's guide](https://developer.android.com/games/pgs/migration/overview)): it brings a returning player back on a new device, beside an identity such as Sign in with Google. Turn on [Google](#google-apple-github-and-microsoft) too, and let your players link it. The same is wise for Game Center: a player who leaves Apple's devices has no Game Center to sign in with.

### What each needs

| | Game Center | Google Play Games |
|---|---|---|
| Where | iOS, macOS | Android |
| At Apple or Google | The app's **Game Center** capability, and Game Center turned on for it in App Store Connect | A **Game server** credential in the Play Console (**Play Games Services › Setup and management › Configuration**): it is a **Web application** OAuth client in Google Cloud. Beside it, the **Android** credential your build signs in with |
| The client's fields | **Bundle ID** | **Server Client ID**: the Web application client's id, and the **Stored credential** that holds its secret |
| A secret | None: Apple signs what the device sends | That client's secret, saved under **Credentials** first. Its JSON file from Google Cloud can be imported |

In Studio, open the provider, press **Add client**, and give the client a key of your choosing, your app's application key, the platform and the variant, as for [every other client](#google-apple-github-and-microsoft). Then turn on **Provider enabled** and save. There is no callback URL to register.

### The sign-in

The calls are the ones every provider's sign-in takes, with the publishable key as `apikey`.

1. **Read the client.** `GET /auth/oauth/config` with your `application_key`, `platform` and `variant`, and the provider by name: `provider=game_center` or `provider=play_games`. These two are answered only when they are named. Play Games' client carries the `server_client_id` the device needs next.
2. **Begin.** `POST /auth/oauth/transactions` with the client's key and a challenge: the SHA-256 of a secret only this sign-in holds, base64url without padding. The answer names the `transaction_id`, open for 10 minutes.

```json
{ "client_key": "gc-ios", "purpose": "sign_in", "completion_challenge": "<challenge>", "completion_challenge_method": "S256" }
```

3. **Ask the device for a proof**, after you began. A Game Center signature made before the sign-in is refused.
   - **Game Center:** once `GKLocalPlayer.local` is authenticated and `scopedIDsArePersistent()` answers `true`, call `fetchItems(forIdentityVerificationSignature:)`. It gives the address of Apple's key, a signature, a salt and a timestamp.
   - **Play Games:** once the player is signed in, call `requestServerSideAccess(serverClientId, false)`. It gives a server auth code, good once.
4. **Complete.** `POST /auth/oauth/transactions/{id}/complete` with the secret and the proof. The answer is a session, as with any provider.

Game Center's, with the signature and the salt in base64 and the timestamp as the number GameKit gave:

```json
{
  "completion_verifier": "<the secret>",
  "team_player_id": "T:_5f0c2d6b1a9e4f7d8c3b2a1908f7e6d5",
  "public_key_url": "https://static.gc.apple.com/public-key/gc-prod-12.cer",
  "signature": "<base64>",
  "salt": "<base64>",
  "timestamp": 1798646400000
}
```

Play Games':

```json
{ "completion_verifier": "<the secret>", "server_auth_code": "<the code>" }
```

An answer that was lost is asked for again with the same body, and is the same.

### From guest to a paired account

Start a new player as a [guest](#guests), so that the game opens at once, and add the rest behind it:

1. **Link the game service.** Begin with `"purpose": "link"` and the guest's session. The guest becomes an account and keeps its id, and everything saved under it.
2. **Offer Google sign-in**, for instance in the settings or after the first level. A link is refused to the session the guest began with (`403 reauthentication_required`). Sign in with the game service first, which asks the player nothing, then begin Google with `"purpose": "link"` from that session.

### When the player already has an account

A player with a new phone starts as a guest, and the game service they link is their old account's. The link answers `409 identity_already_linked` (`409 email_exists` when it is the provider's address that the other account holds), and the guest stays as it was. For five minutes the guest may go on in that account, and proves nothing again:

```http
POST /auth/oauth/transactions/{id}/switch
Authorization: Bearer <the guest's access token>

{ "completion_verifier": "<the secret>" }
```

It answers that account's session, as a sign-in does, and `mfa_required` when the account asks for a second factor. Only the guest that began the link can ask, and once.

**Ask the player first.** Nothing is merged: the guest and what it saved stay behind, so say which progress is kept ("Continue with your saved game, or stay in this one?"). To stay, do nothing: the guest's session goes on.

### What auth keeps

Auth keeps the player's ID at Apple or Google as the account's identity, and nothing else: no name, picture, email address or token. A name shown to other players is your game's to ask for and to check. Do not show a player's ID at Apple or Google to other players.

A game on Apple Arcade cannot use Game Center here. Apple signs the player's `gamePlayerID` for it in place of the `teamPlayerID`, and auth refuses that signature. Offer Sign in with Apple there.

Apple's ID is `teamPlayerID`, which is the same in all games of your Apple developer account. It is another one after a game moves to another developer's account, so let players link a second provider before you transfer a game.

### Refusals

| Answer | Why, and what to do |
|---|---|
| `401 invalid_identity_token` | The Game Center signature is not Apple's, not for this app and player, used before, or made before the sign-in began. Begin again, then ask GameKit for a new one |
| `422 player_id_not_persistent` | The ID sent lasts for this run of the game alone, or is not a `teamPlayerID`. Offer another sign-in |
| `422 oauth_provider_rejected` | Google did not take the code, which is good once and for a short time, or not the client's id and secret. The message says which |
| `422 oauth_exchange_failed` | Google took the code and did not say who the player is. Begin again |
| `409 identity_already_linked` | A link: the player is another account's. A guest may [go on in it](#when-the-player-already-has-an-account) |
| `409 no_account_to_switch_to` | A switch of a link that was not refused, or whose account let go of the player meanwhile |
| `503 identity_provider_unavailable` | Apple or Google did not answer. The sign-in stays open: complete it again |
| `403 pow_required` | More than 600 steps of social sign-ins came from this address within 5 minutes. Answer the [proof of work](https://palbase.studio/docs/web/auth#proof-of-work) and send the same request again. The apps' SDKs and the add-on for Godot do it by themselves. `createServer` of `palbase/server` does not, unless you set [`solveProofOfWork`](https://palbase.studio/docs/server/overview#createserveroptions) |

## Your own sign-in domain

A provider's consent screen names the domain it sends people back to. Google's says *Choose an account to continue to palbase.studio* until it is told otherwise, and so does every browser tab of your sign-in, and the passkey sheet. A subdomain of yours — `auth.example.com` — can answer the environment's sign-in instead: the social providers' callbacks, its [OpenID provider](https://palbase.studio/docs/auth/openid-provider), the pages its emails link to, and its passkeys. Google then says *continue to example.com*; it says your app's name once Google has verified your brand, which asks that you show in Google Search Console the domain is yours and that your home page is on it — that step is yours, at Google.

1. **Add the domain.** `palbase auth:domains:add auth.example.com`, or **Auth › Providers › Sign-in domain** in Studio. It prints two records for your DNS: a `CNAME` of `auth.example.com` to `domains.palbase.app`, and a `TXT` at `_palbase.auth.example.com` that shows it is this environment's. It answers once both are there and its certificate is issued — `palbase auth:domains` says when, and what is missing meanwhile. A subdomain only: your domain itself is your app's. Under a name [bought at Palbase](https://palbase.studio/docs/machines/domains) the records are written for you.
2. **Tell the providers.** Each one's callback at the domain is `https://auth.example.com/auth/oauth/callback/<provider>`; `auth:domains` and Studio print them. Add it beside the one at the environment's own address:
   - Google: the Web application client's **Authorized redirect URIs**, and `example.com` under the consent screen's **Authorized domains**.
   - Apple: the Services ID's **Domains and Subdomains** (`auth.example.com`) and **Return URLs**.
   - Microsoft: the app registration's **Web** redirect URIs. GitHub: the OAuth App's **Authorization callback URL** — GitHub takes one, so it moves with sign-in.
3. **Move sign-in to it.** `palbase auth:domains:use auth.example.com`, or **Sign in here** in Studio. It holds at once: a social sign-in begun after it goes back to the domain's callback — a provider that does not know it refuses the sign-in — and the environment's emails, its device-code page and its recovery pages name the domain. So do its passkeys, while it has none: see below.

What stays as it was: the environment's own address answers as before. A session begun there goes on, your backend's checks of its tokens go on, and your app's SDK keeps calling it. An OpenID client is answered as the address it discovered: at `https://auth.example.com/.well-known/openid-configuration` the issuer is `https://auth.example.com`, and the tokens minted there name it; at the environment's own address its own.

**Passkeys.** A passkey is bound for life to the address it was saved at — its relying party, the name the passkey sheet shows. While the environment has none saved, its passkeys follow where it signs in: move sign-in to `auth.example.com` first, and the sheet says *auth.example.com*. The first passkey saved keeps them there for good, wherever the environment signs in later; an environment that already has passkeys keeps them at its own address. `palbase auth:domains` and Studio say where they are saved and how many. A web app on your site uses them through [related origins](https://palbase.studio/docs/web/auth#passkeys), which the domain publishes; an iOS app lists `webcredentials:auth.example.com` in its Associated Domains and an Android app is published at the domain — `palbase apps:sync` writes the address into the app's settings, so sync and ship a build before it saves passkeys there.

`palbase auth:domains:use --none` moves sign-in back to the environment's own address; `palbase auth:domains:remove auth.example.com` takes the domain away — the one the environment signs in at is kept until sign-in moves, and the one its passkeys are saved at is kept while it has any (the refusal says how many). Keep the domain's DNS records while passkeys are saved there: without them, they sign no one in. While the domain does not answer (its DNS records gone), the environment signs in at its own address. A sign-in domain counts among the project's [custom domains](https://palbase.studio/docs/getting-started/usage-and-limits), every environment's together, and one is one environment's: another environment's, or another customer's, is refused.

### Your whole API at your domain

A domain of the environment can serve its whole address, not its sign-in alone: `api.example.com` then answers every module — auth, databases, storage, realtime, the AI, machines, notify, payments — as `https://<ref>.palbase.studio` does, and your app can be set up with `https://api.example.com` as its address. The environment's own address keeps answering everything as before: an app that calls it, a session begun there and your backend's checks go on unchanged, and an environment none of whose domains serves it whole sees no change at all.

1. **Add the domain serving the whole address**: `palbase auth:domains:add api.example.com --api`, or with the environment's secret key `POST /domains` with `{"host": "api.example.com", "whole_environment": true}`. A domain you already have is turned to it with `PATCH /domains/{host}` and `{"whole_environment": true}`; `false` takes it back to the sign-in alone, and its other modules answer at it no more. Its DNS records are a sign-in domain's (step 1 above), and it answers once they are there and its certificate is issued.
2. **Point your app at it**, as the address its SDK is set up with — once its SDK versions take the domain: the `palbase` package from 0.95.0 (`palbase/backend` takes the issuers in `PALBASE_ISSUERS` beside `PALBASE_URL`; a server on `palbase/server` gives them to its `TokenVerifier` as `issuers`), the iOS SDK from 0.31.1 and the Android SDK from 0.26.1 (a native app presents a signed URL at the address it was set up with, whichever of the environment's addresses the URL names; both below). From those versions an app that moves its address from the environment's own to the domain keeps its users signed in, its installation and its analytics ids: what each SDK keeps on the device is named by the environment, not by the address. Until they do, keep the app on the environment's own address. Serving the whole address moves no sign-in: the environment signs in where it did until you move it there too (step 3 above), after your providers know the domain's callbacks.

At the domain:

- **Sessions.** A session begun at the domain names it as its issuer (`iss`), and its tokens open the environment's APIs at either address. A machine is told the environment's other issuers in `PALBASE_ISSUERS` — its domains, comma-separated `https://` addresses, unset while it has none: a backend that checks a user's token takes one whose `iss` is `PALBASE_URL` or one of those, and whose `aud` names that same `iss`; the keys are the environment's, read at `PALBASE_URL`.
- **Storage.** A public file's `url` names [the CDN's address](https://palbase.studio/docs/backend/storage#the-cdn) wherever it is read. A signed upload URL asked for at the domain names the domain; one asked for at the environment's own address names that one. A signed download URL names [the CDN's address](https://palbase.studio/docs/backend/storage#the-cdn) wherever it is asked for. A signature is the environment's, not an address's: with the same path after `/signed/` and the same query, it reads at `/storage/signed/…` at the domain and at the environment's own address too. A video, or a file over 25 MiB, read at the domain with a public or signed URL is redirected (`302`) to its address at the CDN.
- **Realtime.** The socket opens at `wss://api.example.com/realtime/v1/websocket`, as at the own address.
- **What keeps the own address.** The addresses Palbase gives a provider, or hands out to be called later — payment providers' webhooks and payers' return pages, store notifications, an AI trigger's hook, install and connect links — name `https://<ref>.palbase.studio`, which answers whatever the domain does.
- **Limits.** A request to the domain goes through the CDN in front of it: its body is 100 MB at most, and an answer not begun within 125 seconds is cut.

## Guests

A guest is an account with no address, password or credential: only its session. A visitor can use your app as a guest and sign up later, and the account keeps its id, so what they did as a guest stays theirs. Turn guests on in the settings:

```sh
palbase auth:settings:set anonymous_sign_ins=true
```

Off, a guest sign-in answers `403 anonymous_sign_ins_disabled`. A guest is held to what holds a sign-up: the environment's user limit, proof of work, the risk engine and your `before.user.create` [hook](https://palbase.studio/docs/auth/hooks) (told `is_anonymous: true`), and 300 guests an hour from one address, 600 from one IPv6 /56 ([phones that prove themselves](#guests-behind-one-address) have more). Its access token says `is_anonymous: true`.

```ts
// src/lib/palbase.ts
import { createClient } from "palbase/web";

export const pb = createClient({ url: "https://k3xq81w4m.palbase.studio", publishableKey: "pb_k3xq81w4m_cZ8yX7wV6uT5" });
```

```ts
// src/guest.ts
import { pb } from "./lib/palbase";

/** A visitor's first visit: a guest account and its session. */
export async function startAsGuest(): Promise<string> {
  const current = await pb.auth.currentSession();
  if (current) return current.userId;
  const { data } = await pb.auth.api.signInAnonymously({ body: { locale: navigator.language } });
  if (!data.access_token || !data.refresh_token || !data.expires_in) throw new Error("the guest has no session");
  await pb.auth.setSession({ access_token: data.access_token, refresh_token: data.refresh_token, expires_in: data.expires_in });
  return data.user.id;
}

/** Later: the guest becomes an account with an address and a password, under the same id. */
export async function keepAccount(email: string, password: string): Promise<void> {
  await pb.auth.api.convertAnonymousUser({ body: { email, password } });
}

/** With the code the email carried. */
export async function confirmAccount(code: string): Promise<void> {
  await pb.auth.api.verifyAnonymousConversion({ body: { code } });
  await pb.auth.refreshSession(); // the new tokens no longer say is_anonymous
}
```

The address is the account's only once its owner confirms it: with the emailed code (`POST /auth/anonymous/convert/verify`, in the guest's own session) or, when the environment confirms by link, the link's token (`POST /auth/verify-email`). Until then the account is still a guest. An address another account holds is `409 email_exists`, and the guest stays signed in. A guest also becomes an account by adding a passkey, or by linking a social provider with its session; either way it keeps its id. Your backends hear `user.converted`.

### Guests behind one address

A phone carrier puts up to a few thousand phones behind one address, and an office or a school shares one too. So an address opens 300 guests an hour: every tenth of three thousand phones may install your app in the same hour. Under IPv6 an address is a /64, and the /56 it is in opens 600.

Where the environment uses [App Attest](https://palbase.studio/docs/auth/overview#app-attest) (`monitor` or `enforce`), a phone goes on past that. One that proves it runs your app, as you published it, is counted by itself: 5 guests an hour for the phone, and 3000 more for its address.

The phone is asked only when its address is full, so that a first start waits for nothing. A client that can prove itself says so with `X-Palbase-Attest-Capable: yes`, and is then answered `401 app_attest_required` in place of the `429`: the body's `data.reason` says what is missing, and the `X-Palbase-Attest-Challenge` header what to sign. It enrols if it has not (`POST /auth/devices/challenge`, then `POST /auth/devices/attest/ios` or `/android`), and sends the request again with its proof, as to a [backend's attested route](https://palbase.studio/docs/backend/authentication#device-attestation). A computer, a browser and a phone without a hardware key stay under the 300.

## Related

- [Overview](https://palbase.studio/docs/auth/overview): the auth settings
- [Web Auth](https://palbase.studio/docs/web/auth): the sign-in flows in a browser
- [Blocking Hooks](https://palbase.studio/docs/auth/hooks): approving a sign-up or a sign-in from your own code
- [Notifications](https://palbase.studio/docs/backend/notifications): the email and SMS providers auth sends through
- [CLI reference](https://palbase.studio/docs/cli/reference#palbase-authprovidersset): `auth:providers:set` and its flags
