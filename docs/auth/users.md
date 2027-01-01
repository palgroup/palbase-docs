> The full documentation index: https://palbase.studio/llms.txt

# Users & Roles

An environment's users are its auth module's: each has an id (`usr_…`), and any of an email address, a phone number, a password, linked provider accounts, passkeys and second factors. People make their own accounts from your app ([Web Auth](https://palbase.studio/docs/web/auth)). This page is about the other side: finding them, helping them, stopping them, and the roles your app gives them.

## Finding a user

Studio's **Auth › Users** lists the environment's users, newest first: their address or phone, whether they are active or banned, a test user, or have a second factor, which addresses are confirmed, when they signed up and last signed in. **Account status** shows the banned alone. A user's page has their contact details, how they sign in, their second factors, their sessions and their metadata, and the actions below.

```sh
palbase auth:users:list --limit 500
palbase auth:users:list --banned
palbase auth:users:list --email ada@example.com   # the account whose address it is
palbase auth:users:get usr_01J…
```

`auth:users:get` adds how they sign in and the roles they hold. From a server, `GET /admin/users` pages through them (`limit`, `cursor`, `banned`) and `GET /admin/users/{uid}` reads one, with the email and phone in clear. `GET /admin/users?email=ada@example.com` is the account whose address that is, or an empty list: a whole address, in any case — part of one finds no one, and a value that is no address is refused with `400 invalid_request`. `GET /admin/users?ids=usr_1,usr_2` gives those accounts alone, each once, newest first — up to 100 user ids, separated by commas; an id with no account, or one that is no user's id (every user's is `usr_` and a UUID), is not in it, and `limit` and `cursor` mean nothing beside it (a list of people reads their accounts so, in one request).

## Making one

```sh
palbase auth:users:create ada@example.com --verified < password.txt
```

The password is read from standard input, never from the command line. The account is made at once, with no email sent: share the password through a channel you trust — or invite the person, and they choose it ([Inviting someone](#inviting-someone)). **Auth › Users › Create user** does the same. `POST /admin/users` takes `{ email, password, email_verified?, metadata?, skip_password_hibp? }`; it skips the self-service sign-up's rate limits and bot checks, but still holds the password to the environment's policy and, unless told not to, to the known-breaches check.

`PATCH /admin/users/{uid}` changes a user's `email`, `email_verified` and `metadata`. A new address is unconfirmed unless `email_verified` is sent with it, and one another user has is `409 user_exists`. `metadata` is merged into what the user has: a key set to `null` is removed.

## Inviting someone

An invitation makes an account for a person and lets them choose its password: how your server adds its staff, or an admin a colleague. Palbase emails them a link; they open it, set the password on a page Palbase serves at the environment's own address, and sign in with it from your app. It is `POST /admin/users/invite`, with the project's secret key:

```ts
// staff.ts
import { createServer } from "palbase/server";

const palbase = createServer({ url: process.env.PALBASE_URL!, secretKey: process.env.PALBASE_SECRET_KEY! });

const { status, data } = await palbase.auth.adminInviteUser({ body: { email: "cashier@example.com", metadata: { shop: "kadikoy" } } });
// 201: an account made, invited — data.user.invited is true, data.invitation.expires_at seven days on
// 200: the address was invited before and had not taken it up: invited again (data.invitation.again)
await palbase.auth.adminAssignUserRole({ path: { uid: data.user.id, role: "cashier" } });
```

On a Palbase machine the same call is `Palbase.auth.adminInviteUser` ([Authentication](https://palbase.studio/docs/backend/authentication)). The body is `{ email, metadata?, locale?, redirect_to?, send_email? }`, and what it does is the account the address has:

| The address | What happens | Answer |
|---|---|---|
| has no account | An account is made for it, invited: it has no password, and cannot sign in with one, until the person sets it from the link. The link is emailed. | `201` |
| has an account invited that has not taken it up — no password set, never signed in, not banned | It is invited again: a new link is sent, the earlier ones no longer open it, and its seven days start now. The `metadata` sent is merged into the account's. | `200`, `invitation.again: true` |
| has any other account | Refused: `409 user_exists`, with the account's `user_id` and `email_verified`. Nothing is sent, and the account is left as it is — its password above all. Give it what you invited it for yourself, a role with `adminAssignUserRole` — **only when `email_verified` is true**: an account whose address is not confirmed was made by whoever typed the address, who may not own it. | `409` |

This is how Supabase's `inviteUserByEmail`, Firebase's `createUser` and Cognito's `AdminCreateUser` treat an address: an account the person already owns is never invited over, and an invitation not taken up is sent again.

### An invitation's life

1. **Invited.** The user has `invited: true` and an `invited_at` (Studio's **Users** shows *Invited*). Roles can be given to it already; it holds the [default role](#roles), as every new user does, and those you give it.
2. **The email names your app, and the link lives seven days.** It reads "**Koz** invited you to join. *Accept the invitation* and choose your password" ("Koz sizi davet etti. *Daveti kabul et* …" in Turkish) — your app's name is the [auth settings](https://palbase.studio/docs/auth/overview#your-apps-name)' `app_name` (`palbase auth:settings:set app_name=Koz`, or **Auth › Settings › Your app**); without one it says "An app invited you". The link opens Palbase's page at the environment's address, in the email's language (`locale`, else the environment's): its title names the app ("Join Koz"), the address the invitation was sent to is shown in a field that cannot be changed, and the person chooses the password — held to the environment's password policy and the known-breaches check. A link that opens nothing — expired, replaced by a later invitation, already taken up — says so as the page opens, before any password is typed.
3. **Taken up.** The password is set and the address confirmed (`email_verified`), and `invited` is false. The person signs in with their email and that password. `auth.invitation.accept` is in the audit log; the invitation itself is `admin.invite`. **Signing in with Google can take it up too, where you turn it on**: with `invitations_by_provider_sign_in` (off by default, [auth settings](https://palbase.studio/docs/auth/overview#new-users)), a Google sign-in at an invited address Google vouches for (a Gmail address, or one of a Google Workspace domain) opens the invited account, its address confirmed by Google, even while new sign-ups are closed. GitHub, Apple and any other address never take an invitation up, and neither does Google for a link that has expired or an account that is banned; such a refusal is `auth.invitation.accept` with `result: failure` and its reason. Off, a Google sign-in at an invited address is refused as at any account whose address is not confirmed (`identity_link_required`).
4. **Expired or replaced.** A link older than seven days says it has expired; one that a later invitation replaced says it is not valid, and one opened after the account is set up says so. Invite the address again for a new link. **The account stays when its link expires**: whoever owns the address can still take it up another way that proves the address — a password reset, a sign-in link — with the roles it was given.
5. **Taken back.** An invitation is withdrawn by deleting its account (`DELETE /admin/users/{uid}`, `palbase auth:users:delete`): an invitation sent to a wrong address is taken back so, not by letting it expire. A banned account takes no invitation up.

A role that matters — staff, an admin of your app — can be given once the invitation is taken up (`invited` false), rather than with the invitation: until then, the account is whoever owns the address you typed.

The person may take it up another way that proves the address — a password reset, a sign-in link — and the account is theirs from then: inviting it again is then `409 user_exists`.

An invitation to an address made for a test (`palbase auth:test-users:address`, [Test Users](https://palbase.studio/docs/backend/test-users)) opens a test user, as a sign-up with it does: nothing is sent, the invitation's mail is kept in its test inbox (`palbase auth:test-users:messages <user-id>`, the link among its variables as `accept_link`), and a test takes the invitation up from there. Another address no mail reaches (`.invalid`) is refused, `400 email_undeliverable`.

### Sending the link yourself, or your own page

`send_email: false` sends nothing: the answer carries the link as `invitation.accept_url`, for you to deliver — a text message, your own mail. It sets the account's password, so give it to the person alone.

`redirect_to` — a page of your app's, on the redirect allow-list (`redirect_urls` in the [auth settings](https://palbase.studio/docs/auth/overview)) — is where the link opens instead of Palbase's page. It receives `?token=`. As it opens, `POST /auth/invitations/open` (`{ token }`, with the publishable key) answers the address invited and your app's name (`{ email, app_name }`) — show the address fixed — or why the link opens nothing (`invalid_token`, `token_expired`, `token_used`); it changes nothing, so a mail scanner opening the link first spends nothing. The page then sends the token with the password the person chose to `POST /auth/invitations/accept` (`{ token, password, name? }`): `name` — up to 100 characters of plain text: no control or format characters, no web address — is kept as the account's metadata `name`, over one the invitation's metadata gave. It is the person's own word for themselves: show it as such, and decide nothing by it. They then sign in. The email itself is the environment's `auth.user_invitation` template (**Auth › Templates**).

### From the terminal and Studio

```sh
palbase auth:users:invite cashier@example.com              # emails the link
palbase auth:users:invite cashier@example.com --no-email   # prints it, sending nothing
```

`--redirect-to` and `--locale` are the call's `redirect_to` and `locale`. In Studio, **Auth › Users › Invite user** sends the same invitation.

An invitation makes an identity, as making a user with a password does: an environment's token (an agent's or CI's) is refused it, `403 token_out_of_scope`. The project's secret key on your server, a person's own CLI session and Studio make it.

## Knowing a password was changed

A backend that must know a user set their password — a staff account given a temporary one, unlocked once it is changed — asks Palbase, not the app: an app's "I changed it" can be sent by anyone who signed in. Better still, give no temporary password: [invite](#inviting-someone) the person, and the password is theirs from the first.

- **The user's `password_changed_at`** (`GET /admin/users/{uid}`, `adminGetUser`): when their password was last set — the account made with it, changed, reset, set first, or an invitation taken up. A temporary password you set at a time is changed when `password_changed_at` is later than it. A sign-in that rehashes the same password does not move it; an account with no password, or one imported from another system, has none.
- **`user.password_changed`** ([Webhooks](https://palbase.studio/docs/server/webhooks#the-events), `@On` in a backend): sent when the user's password is set by its owner, with `{ user_id, changed_at, method, is_test }` — `method` is `change`, `reset`, `set` or `invitation`. The backend unlocks the account there, with nothing asked of the app.
- **The audit trail** (`GET /admin/audit?user_id=…&event_type=auth.password.change`): that user's password changes, newest first — each `result` `success` or `failure` ([Audit Trail](https://palbase.studio/docs/auth/audit#reading-it)).

```ts
// src/modules/staff/password-changed.ts
import { Database, Injectable, On, type WebhookEvent } from "palbase/backend";

@Injectable()
export class PasswordChanged {
  // A staff account given a temporary password is unlocked once its owner set one of their own.
  @On("user.password_changed")
  async unlock(event: WebhookEvent<{ user_id: string; changed_at: string; method: string }>): Promise<void> {
    await Database.$asService().$query("update staff set must_change_password = false where user_id = $1", [event.data.user_id]);
  }
}
```

## Helping someone back in

| Studio (the user's page) | CLI | Admin call | What it does |
|---|---|---|---|
| **Create reset token** | — | `POST /admin/users/{uid}/reset-password` | A one-hour password reset token, answered to you, with no email sent. The person sets a new password with it (`pb.auth.password.confirmReset(token, …)`). |
| **Reset MFA** | — | `DELETE /admin/users/{uid}/mfa` | Removes MFA factors and recovery codes, ends sessions and clears trusted devices. The environment’s [sign-in minimum](https://palbase.studio/docs/auth/overview#minimum-sign-in-policy) still applies. Verify the owner independently and make sure they have another permitted way in before a reset. |
| **Revoke all sessions** | `auth:users:sign-out` | `POST /admin/users/{uid}/sessions/revoke-all` | Ends every session: each device signs in again. |
| — | — | `POST /admin/users/{uid}/credentials/revoke-all` | Ends every session and refresh token, and revokes the user's attested and trusted devices and pending transactions, at once. The account stays. |

### Replacing an authenticator

Complete TOTP or SMS enrollment in the same session within five minutes. Save the ten new recovery codes securely when shown. They replace earlier codes only after successful verification. The code used to verify a TOTP enrollment has already been spent. Wait for the next code before signing in. Removing a verified factor or a passkey signs the account out. A `409 last_auth_method` means the user must add another permitted method first.

Under `standard` a permitted recovery code can finish a pending MFA challenge once. A recovery passkey uses its own WebAuthn flow. Either recovery ends previous sessions, clears device trust and leaves enrolled factors in place. The resulting `aal1` session cannot prove a recent sign-in for sensitive changes. Neither recovery method satisfies a stricter minimum.

### Recovery contacts

A user can invite up to five distinct contacts. The owner's own address cannot serve as a contact. Each contact must accept their invitation. Removing or verifying a contact cancels outstanding votes.

- Submit `POST /auth/recovery/initiate` with `{"email":"user@example.com"}`. A `202` response contains a private `status_token`. It acknowledges the request without confirming an account or mail delivery.
- Poll `POST /auth/recovery/status` with the token in a JSON body, `{"status_token":"…"}`. Keep it out of URLs and logs. Receipts last up to 72 hours. A pending receipt starts with both counts at zero. A missing or expired receipt returns 404.
- Each verified contact can vote once. A strict majority must approve, with at least two contacts in either stricter mode. One denial closes the request. Approval ends sessions and clears trusted devices. It issues no login token and preserves the user's factors.

## Banning

```sh
palbase auth:users:ban usr_01J… --reason "chargeback fraud"
palbase auth:users:unban usr_01J…
```

A banned user's sessions end, and their sign-ins are refused with `403 user_banned` until they are unbanned. The reason is kept as `ban_reason`, and Studio shows it. **Ban user** and **Unban user** on the user's page do the same; the admin calls are `POST /admin/users/{uid}/ban` (`{ reason? }`) and `POST /admin/users/{uid}/unban`.

Once unbanned, a user signs in again. A [guest](https://palbase.studio/docs/auth/providers#guests) has nothing to sign in with, so a ban leaves their device a way back: once it is lifted, the device refreshes with the token it kept, and gets a new session of the same guest. This takes a session that is bound to a key of the device (DPoP), and a ban of less than a year. A guest without such a key does not come back, and neither does one who was banned before Palbase had this way back.

While the ban stands, the refresh is answered `401 session_revoked` with the `reason` `user_banned`. The [Godot add-on](https://palbase.studio/docs/games/sign-in#when-you-ban-a-guest) and the [iOS](https://palbase.studio/docs/ios/auth#guests) and [Android](https://palbase.studio/docs/android/auth#guests) SDKs keep the guest's token then. If your app calls the API itself, keep it too.

The environment can ban idle accounts by itself: `inactive_user_days` in the [auth settings](https://palbase.studio/docs/auth/overview#sessions-and-tokens).

## Sessions

Studio's **Auth › Sessions** lists the environment's live sessions: whose, the device and browser, the address, the authentication level, when each started and was last used. One can be revoked there. From a server, `GET /admin/sessions` (with `user_id` for one user's) and `DELETE /admin/sessions/{id}`.

Revoking a session prevents renewal. Its access token can still carry a valid signature, so `palbase/backend` also [checks whether the session is active](https://palbase.studio/docs/backend/authentication#how-the-token-is-verified). The default verifier caches that answer for one second. During an outage it can use the last answer for up to 15 seconds from the original check. For sensitive actions on your own server, [require a fresh check](https://palbase.studio/docs/backend/authentication#checking-a-session-before-a-sensitive-action). Backends hear `session.ended`.

## Deleting a user

```sh
palbase auth:users:delete usr_01J…
```

The user and everything auth holds for them go in one step: sessions, tokens, second factors, passkeys, linked providers, consents, roles. It cannot be undone. The project's other modules delete what is the user's too (a file stored with their `owner_id`, their flag values, their devices and messages), and your backends hear `user.deleted` to delete what is theirs in your own tables ([Event Hooks](https://palbase.studio/docs/backend/hooks)). **Delete user** on the user's page, and `DELETE /admin/users/{uid}`, do the same. A person deletes their own account from your app with `deleteAccount` ([Web Auth](https://palbase.studio/docs/web/auth#signing-out-and-deleting-the-account)).

## A user's own data

```sh
palbase auth:users:export usr_01J… --out ada.json
```

Everything auth holds about one person, as they may ask for it under the GDPR (articles 15 and 20), as JSON: their profile with the email and phone in clear, linked providers, sessions, consents, second factors, passkeys, devices, and their part of the audit trail. It holds no secrets: no password hash, no factor secret, no token. The export is itself recorded in the [audit trail](https://palbase.studio/docs/auth/audit). The file `--out` writes is readable by you alone. **Export user data** on the user's page, and `GET /admin/users/{uid}/export`, answer the same.

## Roles

An application role groups permissions in one environment. A user gets the union of the permissions on all their roles. For example, if both `editor` and `publisher` grant `posts.publish`, removing `editor` leaves the user able to publish. Banned accounts fail permission checks.

Open **Authentication › Roles** in Studio to create or edit a role. **Review changes** shows how many users hold it and how many would gain or lose an effective permission. The second count excludes banned accounts and accounts whose other roles cover all changed grants. It describes the current assignments. Removing a role can also affect routes that require that role by name.

The same work is available in the CLI.

```sh
palbase auth:roles:set editor --permissions posts.publish,posts.delete_any --description "Edits everyone's posts"
palbase auth:roles:set member --permissions posts.write --default yes
palbase auth:roles:list
palbase auth:roles:preview editor --permissions posts.publish
```

- A role's name is lowercase letters, digits and `_`, 64 at most. `anon`, `authenticated`, `service_role` and names starting `backend_` are the platform's.
- A permission is `resource.action`: lowercase, one dot, no wildcard (`posts.delete_any`). `--permissions` replaces the role's list; `""` empties it. Users who hold the role have the new list at once.
- `--default yes` gives the role to every new user, however the account is made: a sign-up with a password, a provider (Google, Apple …), a phone code or a passkey, a guest, an account made in Studio or with `POST /admin/users`, an invitation, a [test user](https://palbase.studio/docs/backend/test-users), an import. It is theirs from the account's first answer (`user.roles`), and `user.permissions_changed` says so. One role at most is the default; the users who were there before it keep what they hold.
- To delete a role that users hold, confirm the role name in Studio or run `palbase auth:roles:delete editor --force`. Without confirmation Auth returns `409`.

A role is given to a user, and taken back, from three places:

```sh
palbase auth:users:roles:grant usr_2f9c editor     # says whether they hold it now, and every role they hold
palbase auth:users:roles:revoke usr_2f9c editor
palbase auth:users:roles:list usr_2f9c
```

- **In Studio**, on the user's page (**Authentication › Users**, the user): **Roles** lists what the account holds; **Give role** offers the environment's other roles, **Remove** takes one back after a confirmation. Admins and owners can make changes. Members can inspect grants. **Effective permissions** lists every role behind each name. Enter a name to ask Auth for the account’s current decision.
- **From your server**, where the app decides it — a sign-up that makes someone staff, an approval:

| Admin call | What it does |
|---|---|
| `PUT /admin/users/{uid}/roles/{role}` | Gives the user the role. A role that is not defined is `400 role_not_defined`. |
| `DELETE /admin/users/{uid}/roles/{role}` | Removes a role. Repeating a revocation is safe. A missing user returns `404 user_not_found`. |
| `GET /admin/users/{uid}/roles` | The roles they hold; `404 user_not_found` for a user the project does not have. |
| `PUT /admin/roles/{name}`, `DELETE /admin/roles/{name}` | What `auth:roles:set` and `auth:roles:delete` call. |
| `GET /admin/users/{uid}/permissions` | Effective permissions and role sources. Use `?permission=posts.publish`, `?role=editor` or both for a decision. |
| `POST /admin/roles/{name}/preview` | Preview a proposed `permissions` array. Send an empty list to preview removing all grants. |
| `GET` or `PUT /admin/permissions` | Read or replace the declared catalog and strict mode setting. |
| `GET /admin/permissions/history` | Read changes, newest first. Filter by `user_id`, `role` or `permission`. |

A role update preserves omitted fields. An explicit `permissions` list replaces the grants. To avoid overwriting someone else’s edit, send the role’s `revision` as `expected_revision` in a PUT body or DELETE query. Use `"new"` for creation. A stale revision returns `409 role_changed`.

### Permission catalog

Open **Authentication › Permissions** for the role matrix. Each column shows what one role grants. Declaring a name documents it. To give someone that permission, add it to a role and assign the role. Check it on the [backend](https://palbase.studio/docs/backend/authentication#roles) before performing the action.

```sh
palbase auth:permissions:set orders.refund --description "Refund paid orders"
palbase auth:roles:set cashier --permissions orders.refund
palbase auth:users:roles:grant usr_2f9c cashier
palbase auth:users:permissions usr_2f9c --permission orders.refund
palbase auth:permissions:list
```

Strict mode starts **off**. The matrix marks names already used by roles but missing from the catalog. Review them for typos. Declare each valid name or remove it from its roles. Then run `palbase auth:permissions:strict yes` or enable strict mode in Studio. Auth refuses undeclared grants in strict mode. It also refuses to delete a declaration while any role uses it. The admin API requires the complete list of names and descriptions, `strict`, and the catalog’s current `expected_revision` on every save.

Run `palbase auth:permissions:types` from your TypeScript app and include `palbase/auth-permissions.d.ts` in your TypeScript project. It types both route options and server helpers, including existing grants in environments with strict mode off. Regenerate it after changing a name. Type checking is local. The server asks Auth for the current decision on every guarded request.

### Permission history

**Authentication › Permission history** records the actor, time, role and changes to grants, including automatic assignments at signup. History starts when this feature is enabled on the platform. An individual user filter shows assignments and revocations. Use a role filter to see edits to that shared role. A removed grant in the history can still be supplied by another role.

```sh
palbase auth:permissions:history --role cashier --limit 20
palbase auth:permissions:history --user usr_2f9c --json
```

Pass the returned `next_cursor` as `--cursor` to read older changes. Repeating an assignment or revocation that changes nothing produces no extra event or history entry. Large role edits queue permission notifications in batches of up to 256 users. Checks read the live grants immediately. A delayed notification carries the current set when that batch runs.

### Who defines and gives them

| Who | A development environment | A production environment |
|---|---|---|
| An admin or the owner of the organization, signed in to the CLI (`palbase auth:roles:set`, `palbase auth:users:roles:grant`) or to Studio (**Roles**, **Permissions** or a user’s **Roles**) | Yes | Yes |
| An admin [access token](https://palbase.studio/docs/getting-started/access-tokens) of the organization (`pbo_…`, a CI job's `PALBASE_TOKEN`) | Yes | Yes |
| A member of the organization, or a member access token | No: `403 console_role_required` — they read the roles and who holds them | No, the same |
| The app's backend, with its secret key (`Palbase.auth.adminAssignUserRole`, [Authentication](https://palbase.studio/docs/backend/authentication#roles)) | Yes | Yes |
| An environment token (`pbe_…`): an agent's ([Access Tokens](https://palbase.studio/docs/getting-started/access-tokens#what-no-environment-token-can-do)) | Yes, as its minter's role allows | No: `403 token_out_of_scope` |

An agent that builds the app sets up its roles where the app is built: in a development environment its token runs `palbase auth:roles:set customer --default yes`, and gives a test user another role with `PUT /admin/users/{uid}/roles/staff` — or makes the user with a [test user template](https://palbase.studio/docs/backend/test-users#a-template-can-give-the-user-a-role) that gives it. In a production environment — and in one not known to be a development environment: of no Studio project — the same calls answer `403 token_out_of_scope`, saying what does them there: a person, signed in; the backend's own code, with its secret key; or the default role, which every new user gets. A test user the token makes in production holds the default role too, as every new account does: what a default role lets a person do, give it to anyone who signs up. A token narrowed with `--scope` reaches roles in neither.

Sign-in responses include a snapshot in `user.roles`. The token’s `role` describes the database identity. Use [current grants](https://palbase.studio/docs/backend/authentication#roles) to authorize requests and `user.permissions_changed` to refresh displays.

## Bringing users over

`auth:import` brings users from another Palbase project, or from any source written as import bodies, with what they sign in with, so they notice nothing:

```sh
palbase auth:import users.ndjson --pepper-stdin < pepper.txt
palbase auth:import ./export/        # users-0001.json, users-0002.json … in order
```

A file is one import body (`{ "hash": { … }, "users": [ … ] }`, with no pepper in it), JSON lines with a user a line, or one JSON array of users. Each user keeps:

| Field | What is kept |
|---|---|
| `id` | Their id, `usr_` and a lowercase UUID. |
| `email`, `phone`, `email_verified`, `phone_verified`, `email_confirmed_by` | Their addresses, and who confirmed the email (`email`, `admin`, `google`, `apple`). |
| `password_hash`, `recovery_code_hashes` | Their password and recovery codes, as the source hashed them: `palbase-argon2id` only. Verified with the source's pepper until the user's next sign-in hashes the password again with this environment's. |
| `identities` | Their linked provider accounts: `provider` and the provider's `subject`. |
| `mfa_factors` | Second factors, at most one of each type: an authenticator app's secret, a phone, an email. |
| `passkeys` | Their WebAuthn credentials. A passkey signs in here when the environment's passkey host is the one it was registered for. |
| `sessions` | Their open sessions: the refresh token their app holds goes on working, here. An ended session, or a banned user's, is left behind. |
| `metadata`, `locale`, `banned`, `ban_reason`, `created_at`, `last_login_at` | As they were. |

The source's pepper, which the hashes were made with, is read from standard input (`--pepper-stdin`), never from a file or the command line. Auth keeps it sealed and uses it only to verify.

Users go 1000 to a call, and each is written whole or not at all. One user refused does not stop the others: the command lists each by id and why. A user whose id, address, phone, provider account, passkey or session the environment already has is refused (`user_exists`, `email_exists` …), never overwritten, so running the same import again writes only what the first run did not. The admin call is `POST /admin/users/import`, 1000 users and 1 MiB a call.

## Test users

Accounts made for tests, marked `test: true` in their tokens and left out of the counts, are [Test Users](https://palbase.studio/docs/backend/test-users): `palbase auth:test-users:create`, and Studio's **Auth › Test accounts**.

## Related

- [Overview](https://palbase.studio/docs/auth/overview): the environment's auth settings
- [Audit Trail](https://palbase.studio/docs/auth/audit): what was done to each user, and by whom
- [Authentication](https://palbase.studio/docs/backend/authentication): the user in a backend route
- [Webhooks](https://palbase.studio/docs/server/webhooks): `user.deleted`, `session.ended` and the other events
- [CLI reference](https://palbase.studio/docs/cli/reference#palbase-authuserslist): the `auth:users:*` commands
