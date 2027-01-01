> The full documentation index: https://palbase.studio/llms.txt

# Webhooks

When something happens in a project — a user is deleted, a file is uploaded, a secret changes, an email bounces — the platform POSTs an **event** to each of the project's webhook endpoints that takes its type, signed with that endpoint's secret. `palbase/server` checks the signature: `verifyWebhookRequest(request, secret)` answers the event, or throws. A `palbase/backend` app does not call it at all — its `@On` handlers receive the events already checked (see [Event Hooks](https://palbase.studio/docs/backend/hooks)).

## Quick example

```ts
// server.ts
import { verifyWebhookRequest, WebhookSignatureError } from "palbase/server";

const secret = process.env.PALBASE_WEBHOOK_SECRET!; // whsec_…, shown once when the endpoint was made
const handled = new Set<string>();

export async function handle(request: Request): Promise<Response> {
  let event;
  try {
    event = await verifyWebhookRequest<{ user_id?: string }>(request, secret);
  } catch (e) {
    if (e instanceof WebhookSignatureError) return new Response(e.code, { status: 401 });
    throw e;
  }
  // A delivery may come twice: the event's id says it is the same one.
  if (handled.has(event.id)) return new Response(null, { status: 204 });
  if (event.type === "user.deleted") {
    console.log(`forget everything about ${event.data.user_id}`);
  }
  handled.add(event.id);
  return new Response(null, { status: 204 });
}
```

Any `2xx` is delivery. Anything else — another status, a timeout, a refused connection — and the platform sends the event again.

## Endpoints

An endpoint is an `https` URL on the public internet and the event types it takes — up to 500 of them, each dotted lowercase words such as `user.deleted`. An endpoint that names none takes every type except `messaging.message.created`, `messaging.conversation.read`, `support.message.created` and `support.ticket.read`. Select those events explicitly to receive messages or read receipts. A project has **5 endpoints at most**, besides the ones the platform keeps for its machines. When an endpoint is made, its secret (`whsec_` and 64 hex characters) is answered **once**; keep it in the receiving server's secrets.

Manage a project's endpoints in Studio, under an environment's **Settings › Webhooks**: add an endpoint (its secret is shown once, with a copy button), change its address or events, or delete it. Reading the list is open to the organization's members; adding, changing and deleting are an admin's — a person, or an admin [access token](https://palbase.studio/docs/getting-started/access-tokens). Each endpoint shows who made it: a person, an access token or an environment token, by the name it had then. An endpoint stays when the token that made it is deleted. Palbase's own environment is shown read-only. A `palbase/backend` app on a machine needs none of this: the platform gives the machine its `PALBASE_WEBHOOK_SECRET` and keeps an endpoint for exactly the events its app takes, listed as the machine's — not changed or deleted from here, and gone with the machine ([Event Hooks](https://palbase.studio/docs/backend/hooks)).

The CLI does the same:

```sh
palbase webhooks:create https://api.example.com/palbase --events user.deleted,file.uploaded --secret-to RECEIVER_WEBHOOK_SECRET
palbase webhooks:list
palbase webhooks:update <id> --events user.deleted
palbase webhooks:delete <id>
```

`--secret-to` keeps the new endpoint's secret in the environment's secrets (production, or development with `--dev`) instead of printing it, so a receiver that is itself a machine of the environment reads it by name. See the [CLI reference](https://palbase.studio/docs/cli/reference#webhooks).

### Failed deliveries

A delivery is tried 12 times, the wait growing up to five minutes between tries. When the endpoint still has not taken it, Palbase gives up and keeps the delivery for **30 days** under **Settings › Webhooks › Failed deliveries**: the event, the endpoint, how many times it was tried and why the last try failed. **Redeliver** sends the same event, with the same `Palbase-Event-Id` and body, to that endpoint again within seconds, signed afresh, as Stripe's *Resend* does. Your receiver already handles an event more than once by its id, so a redelivery is safe. Members read the list; an admin redelivers, and the redelivery is written to the organization's audit log. Studio's API does the same: `GET /v1/environments/{ref}/webhooks/deliveries?failed=true` and `POST /v1/environments/{ref}/webhooks/deliveries/{id}/redeliver`. A delivery whose endpoint was deleted is sent nowhere (`409 endpoint_gone`).

## What a delivery is

A delivery is a `POST` with a JSON body — the event — and three headers:

| Header | What it carries |
|---|---|
| `Palbase-Signature` | `t=<unix seconds>,v1=<hex HMAC-SHA256(secret, "<t>.<body>")>` |
| `Palbase-Event-Id` | The event's id (also in the body): the same id twice is the same event delivered again. |
| `Palbase-Event-Type` | The event's type (also in the body). |

```json
{
  "id": "6f2c1c9e-…",
  "type": "file.uploaded",
  "project_id": "2b7d…",
  "created_at": "2026-10-08T09:41:22Z",
  "data": { "bucket": "avatars", "path": "usr_123/face.png", "size": 48211, "content_type": "image/png", "owner_id": "usr_123" }
}
```

The platform waits **10 seconds** for an answer, follows no redirect, and tries an event up to **12 times**, waiting 1 s, 2 s, 4 s … up to five minutes between attempts. One project's slow or silent receiver holds back only that project's events.

**Delivery is at least once.** An event that reached your endpoint may be sent again — a retry after a timeout your server answered too late, or the platform's sender starting again — so key the work on the event's `id`, not on its arrival. An event is never dropped because an endpoint was down for a while: it is retried until it is taken or its attempts run out.

## The events

| Type | Sent when | `data` |
|---|---|---|
| `user.deleted` | A user is deleted — by themselves, or with the secret key. | `{ user_id, is_test, deleted_at }` |
| `user.password_changed` | A user's password is set by its owner: changed with the current one (`method: change`), reset from a link (`reset`), given to an account that had none (`set`), or an invitation taken up (`invitation`). An account made with a password, and a sign-in that rehashes it, say nothing. `changed_at` is the user's `password_changed_at`. | `{ user_id, changed_at, method, is_test }` |
| `session.ended` | A user's session ends — they signed out, ended it from another device, it was revoked (by an admin, a ban, a password reset, its refresh token used twice), it ran out with no one back to renew it (`ended_at` is then the moment its time was up), or the user was deleted. The session of a [guest](https://palbase.studio/docs/auth/providers#guests) that is bound to a key of their device does not run out, unless you set `refresh_token_ttl_seconds`: nothing is sent however long they stay away. When you [ban](https://palbase.studio/docs/auth/users#banning) such a guest, their session ends, but lifting the ban lets them back in. If that way back ends as well, for example because you revoke their sessions, the event comes a second time with the same `session_id`. | `{ user_id, session_id, ended_at }` |
| `file.uploaded` | An object is written: a `PUT`, a copy, an upload through a signed URL. | `{ bucket, path, size, content_type, owner_id }` |
| `file.deleted` | An object is deleted. | the same fields |
| `file.moved` | An object is given another path. | the same fields |
| `file.output.ready` | A picture asked of a stored file can be read, or a video's cover moved. | `{ bucket, path, owner_id, output_id, names, content_type, size, width, height }` |
| `file.video.playable` / `file.video.ready` | A [video](https://palbase.studio/docs/backend/videos) plays in its first quality, and then has all of them and its MP4. | `{ bucket, path, owner_id, duration, width, height, has_audio }` |
| `file.video.failed` | A video will not play, or with `playable` stays in the one quality it has. | `{ bucket, path, owner_id, error_code, playable }` |
| `file.video.transcribed` | What is said in a video is [written down](https://palbase.studio/docs/backend/videos#captions-by-themselves) as its captions, or is not: `error_code` says why. | `{ bucket, path, owner_id, language, error_code }` |
| `file.reported` | A person [reported a file](https://palbase.studio/docs/backend/videos#reports-and-closing-a-file), one of `reports` who did. | `{ bucket, path, owner_id, reason, reports }` |
| `file.blocked` / `file.unblocked` | A file was closed to everybody, or opened again. | `{ bucket, path, owner_id }`, and the `reason` it was closed for |
| `secret.changed` | A secret is written, rolled back or deleted. The value is never in the event. | `{ environment, name, version, change }` |
| `notification.sent` / `notification.failed` | A message ended sent, or failed. | `{ message_id, channel, rail, template, … }` |
| `notification.received` | A user sent a WhatsApp message to the project's number. | the message |
| `notification.uninstalled` | A push service said no app holds a device's token any more: the app was taken off the phone. The device is forgotten. | `{ platform, provider, device_id, installation_id, user_id }` |
| `notification.device.registered` | A device came to be reached by push, or what it is moved: new to the project, now another person's, on another platform, in another language, its notifications turned on or off. Its app's word, never a store's. | `{ device, platform, user_id, installation_id, locale, notifications }` |
| `notification.device.removed` | A device is reached by push no more: signed out of, deleted, its token dead or taken by another device, or unused for 90 days. | `{ device, platform, user_id, installation_id, locale, notifications }` |
| `notification.push_failing` | A push provider started failing for its own fault — its APNs key refused, a topic the key may not send to: every push through it fails until its setting is fixed ([Apple (APNs)](https://palbase.studio/docs/backend/notifications#every-channel-but-one-needs-a-provider-of-yours)). At most once a day a provider. | `{ project_id, channel, provider, error, failing_since }` |
| `journey.entered` / `journey.converted` | A person entered a journey, or their run reached its goal. A try on a test user's events carry `test: true` ([Journeys](https://palbase.studio/docs/backend/journeys#events)). | `{ journey, journey_id, run_id, user_id, test }` |
| `journey.step` | A person's run took a step. | `{ journey, journey_id, run_id, user_id, step, kind, outcome, test }` |
| `journey.event` | A journey's `event` step told the project's backend. | `{ journey, journey_id, run_id, user_id, step, name, data, test }` |
| `journey.ended` | A person's run ended: `completed`, `converted`, `exited`, `stopped`. | `{ journey, journey_id, run_id, user_id, reason, test }` |
| `support.membership.changed` | A member joined or left a team. | `{ operation, team }` |
| `support.message.created` | A message reached a ticket, including its opening message. Order messages by seq. Only endpoints that select this event receive it. | `{ number, seq, ticket_id, version }` |
| `support.note.created` | The desk added an internal note, including a handoff note. The note itself stays private. | `{ note_id, number, ticket_id, version }` |
| `support.reply.changed` | A saved reply changed. Its title and text stay private. | `{ operation, reply_id, shared }` |
| `support.settings.changed` | The project's support settings changed. | `{ operation }` |
| `support.staff.changed` | A staff profile, role, permission or availability changed. | `{ alias, operation }` |
| `support.team.changed` | A support team was created, changed or removed. | `{ operation, team }` |
| `support.ticket.changed` | A claim, assignment, transfer, change of team, state, priority, tags, rating, diagnostic decision, target warning or breach, timeout or desk action was recorded. Diagnostic and operation events carry only their kind. | `{ kind, number, ticket_id, version }` |
| `support.ticket.deleted` | An opened ticket was erased after expiry or account deletion. Remove local copies. | `{ number, ticket_id, version }` |
| `support.ticket.opened` | The first message reached the ticket. A failed reservation sends no event. | `{ number, state, ticket_id, version }` |
| `support.ticket.read` | The customer or the desk advanced its read position. Only endpoints that select this event receive it. | `{ number, seq, side, ticket_id, version }` |
| `support.watch.changed` | A staff member started or stopped following a ticket. | `{ number, ticket_id, version, watching }` |
| `messaging.report.created` | A person reported a conversation, someone in it or messages of it. Read what it carries with the secret key (`GET /messaging/admin/reports/{report_id}`); an organization that runs its customers' apps passes it on to them from here ([Messaging](https://palbase.studio/docs/messaging/overview#moderation)). | `{ report_id, conversation_id, reporter_id, reported_user_id, reason, message_count }` |
| `messaging.conversation.created` / `messaging.conversation.deleted` | A conversation was made — by a person, or the project's server — or deleted for everyone. | `{ conversation_id, kind, created_by, member_ids, space }` / `{ conversation_id, deleted_by }` |
| `messaging.message.created` | A message reached a conversation — a person's, or the project's server's (`via`) — with whom it is for and whom it names; its text only with the setting `event_text`. Sent only to an endpoint that names it, never to one of every event ([Messaging](https://palbase.studio/docs/messaging/overview#your-server)). | `{ conversation_id, conversation_kind, space, message_id, seq, kind, sender_id, via, thread_id, mention_ids, recipient_ids, has_attachments, text?, created_at }` |
| `messaging.conversation.read` | A person read a conversation, or a thread of it, further. Sent only to an endpoint that names it. | `{ conversation_id, space, user_id, read_seq, thread_id }` |
| `calls.call.started` / `calls.call.ended` | A call was made — ringing, or a group going on — or ended (`end_reason` says why) ([Calls](https://palbase.studio/docs/calls/server#webhooks)). | `{ call_id, kind, video, mode, state, caller_id, conversation_id, room }`, and `end_reason` when it ended |
| `calls.participant.joined` / `calls.participant.left` | A person answered or joined a call, or left it; or the project's agent came into it, or left ([Agents](https://palbase.studio/docs/calls/agents)). | the same fields, and `user_id`, `participant_kind` (`user` or `bot`) |
| `pipelines.run.started` / `pipelines.run.ended` | The first job of a repository's run has its machine, or the run succeeded, failed or was cancelled ([Pipelines](https://palbase.studio/docs/machines/pipelines#following-a-run)). | `{ repository, run }`: the repository's `id` and `name`, and the run with its `number`, `workflow`, `state`, `event`, `branch` and `sha` |
| `pipelines.run.failing` | A workflow started to fail on a branch or a tag its repository releases from: a run of a push, of a schedule or after another workflow failed there, and the one before it had not. Told once until it works again; the organization's owners get an email too ([Pipelines](https://palbase.studio/docs/machines/pipelines#following-a-run)). | `{ project_id, repository, run }`, the run as in `pipelines.run.ended` |
| `audience.entered` / `audience.exited` | A person came to be in an analytics audience, or left it. | `{ audience_id, audience_name, person_id, user_id, trusted }` |
| `machine.created` / `machine.updated` / `machine.deleted` | A machine was opened, changed, or taken away. | `{ name, source, size, replicas, port, version }` |
| `machine.restarted` | The platform ended a run of one of a machine's copies and started it again, once each: it did not answer its health path within its start window (`start_window`), stopped answering there (`health`), or ran out of its memory (`memory`) ([The health check](https://palbase.studio/docs/machines/overview#the-health-check)). | `{ name, machine_id, version, build_id, cause, reason, start_seconds, restarts, started_at, stopped_at }` |
| `stores.apple.changed` | The Apple account was connected, checked (and Apple's answer changed), refused (Apple refused a call for the team's agreements, or refused the key) or disconnected. The key is never in the event. | `{ change, issuer_id, key_id, status, capabilities }` |
| `stores.app.changed` | An app was linked to its store, or a Mac app to its download address. | `{ change, app_id, platform, bundle_id, asc_app_id }`: `platform` is `android` or `macos`, and an iOS app has none |
| `stores.package.changed` | A package was made, or its build arrived. | `{ change, package_id, app_id, build_number, version }` |
| `stores.delivery.requested` | A delivery to TestFlight was sent, or sent again. | `{ package_id, channel }` |
| `stores.delivery.changed` | A delivery moved: `queued`, `signing`, `uploading`, `processing`, `compliance`, `ready` or `failed`. | `{ package_id, channel, status, asc_build_id, error_code, error }` |
| `stores.group.changed` | A tester group was made, renamed, deleted, its testers set, or a build given to it. | `{ change, group_id, app_id, name, testers, package_id }` |
| `stores.action.changed` | A planned action (Beta App Review, export compliance, expiring a build, an App Store page or version step) was done, declined or failed. | `{ action_id, kind, package_id, app_id, status, summary }` |
| `stores.version.changed` | An app's App Store version came to a new state: sent to App Review, in review, approved, rejected, withdrawn or released. `result` is App Review's answer, `approved` or `rejected`, or `null`; `source` who told it: `apple_webhook`, `poll` or `action`. | `{ app_id, bundle_id, name, version, asc_version_id, previous_state, state, result, source }` |
| `stores.google.changed` | The Play connection was made, let in by a Google sign-in, checked (and Play's answer changed) or disconnected. | `{ change, service_account, status, capabilities, developer_id }` |
| `stores.webhook.changed` / `stores.build.changed` / `stores.beta_review.changed` / `stores.feedback.received` / `stores.product.changed` / `stores.play_release.changed` / `stores.vitals.changed` | An app's App Store Connect webhook, its build uploads, Beta App Review, testers' feedback, its in-app purchases' review, its Play releases and its crash data — each one is in [App Health](https://palbase.studio/docs/distribution/health#the-events). | the event's own |
| `database.created` / `database.updated` / `database.deleted` / `database.undeleted` / `database.purged` / `database.password_changed` / `database.restoring` | A database's life. | `{ name, size }` |
| `database.connections_closed` | The platform closed connections of a database, once each: the database gate they came through stopped and ended them, each client told so (`gate_stopped`), closed them while what they asked was not answered within 5 seconds, or their client did not read (`gate_cut`), or stopped without ending them (`gate_lost`) ([Databases](https://palbase.studio/docs/machines/databases#during-maintenance-and-resizes)). | `{ name, database_id, connections, cause, reason, closed_at }` |
| `database.out_of_memory` | A database's Postgres took more memory than its size has: it was ended, every connection with it, and started again. Once each ([Databases](https://palbase.studio/docs/machines/databases#memory)). | `{ project_id, database, database_id, size, memory_bytes, restarts, started_at, stopped_at }` |
| `database.awake_hours_warning` / `database.awake_hours_spent` | A Free project's `free` and preview databases, all its environments' together, have been awake 80% of the 400 hours they share a month, or all of them: they then sleep until the month ends ([Databases](https://palbase.studio/docs/machines/databases#sizes)). Once a month each, to the environment of the database it was read from. | `{ project_id, studio_project, database, database_id, month, threshold, awake_hours, awake_hours_limit, database_awake_hours }` |
| `database.awake_hours_billed_warning` / `database.awake_hours_billed` | The same of a project on Pay as you go, whose free databases run on past the 400 hours: each hour past them is billed at `price_per_hour` (US dollars), up to its monthly limit — at which it is sent `database.awake_hours_spent` as they are put to sleep. Once a month each. | the same fields, and `price_per_hour` |
| `payments.*` | PaymentIntent lifecycle (`succeeded`, `failed`, `canceled`, `requires_capture`), refunds (`refund.succeeded`), disputes (`opened`, `closed`), subscriptions (`changed`, `canceled`), and closed-loop wallet balance & hold changes — each one is in [Payments › Server & Backend SDK](https://palbase.studio/docs/payments/server-sdk#webhook-events). | the event's own |
| `billing.*` | A purchase, a renewal, a refund, an entitlement or credits changing — each one is in [Billing › Entitlements](https://palbase.studio/docs/billing/entitlements#events). | the event's own |
| `ai.response.started` | A chat's turn began: a member's message, the server's, the chat's goal, or the late messages of the turn before opened it. | `{ response_id, status: "running", model, metadata, chat_id, user_id, message_metadata, goal_id, goal_turn }` |
| `ai.response.completed` / `ai.response.failed` | A response started with `background: true` ended, or a chat's turn did. A turn's `status` is `completed`, `failed`, `stopped` or `budget_exceeded`, its `metadata` the chat's labels, one that failed says why in `error`, and one that was stopped says who stopped it in `stopped_by`: a member, your server, or Palbase with its reason ([AI](https://palbase.studio/docs/backend/ai)). | `{ response_id, status, model, metadata, cost_nano_usd, error?: { code, message, retryable }, stopped_by?: { kind, user_id?, reason? } }`, a turn's with `chat_id, user_id, message_metadata, goal_id, goal_turn` |
| `ai.chat.started` | A member started a chat themselves, with an agent the project names for it (`member_agents`). | `{ chat_id, agent, title, started_by, created_at }` |
| `ai.allowance.warning` | A person's allowance reached 80% of its day or its month (told once a window). Percent and renewal only, never a dollar figure. | `{ user_id, window, percent, renews_at }` |
| `ai.goal.updated` | A chat's goal was set, its status changed, or it was cleared. | `{ chat_id, goal_id, status, previous_status, stop_code, stop_reason, set_by, metadata }` |
| `ai.voice.started` / `ai.voice.closed` | A chat's voice began, or ended (closed, replaced, its member taken out, its chat deleted, lost). | `{ chat_id, voice_id, user_id, delegation, status, seconds, close_reason, metadata }` |
| `ai.voice.delegated` | A person asked a voice of `delegation: "events"` for something out loud: have it done, and answer with the voice's `speak`, naming the delegation. | `{ chat_id, voice_id, delegation_id, text, earlier, user_id, metadata }` |
| `ai.secret_host_requested` | An agent sent a sealed secret to a host it is not allowed for: the host got a placeholder, not the value, and the owners are asked to allow or dismiss it ([Hosts asked for](https://palbase.studio/docs/backend/ai-env#hosts-asked-for)). At most once a day a secret and host, and 10 a project a day. | `{ project_id, request_id, key, agent, host, asked_at }` |
| `content.published` / `content.unpublished` / `content.restored` | An entry of a [content collection](https://palbase.studio/docs/cli/content-collections) was published, taken back, or published again from an earlier version. `locales` are the languages whose readers get something else. The event does not carry the content. A [deploy hook](https://palbase.studio/docs/web/content#build-a-static-site) can take it as it is. | `{ release, collection, entry_id, locales }` |
| `workspace.published` / `workspace.conflict` / `workspace.deleted` | A standalone workspace committed a new sequence number, recorded a concurrent-write conflict, or was deleted ([Workspaces](https://palbase.studio/docs/backend/workspaces#webhook-events)). | `{ workspace_id, seq, manifest_id, writer, changed_count }` / `{ workspace_id, conflict_id, path, seq, writer }` / `{ workspace_id }` |

The modules' contracts say which of their operations emit which event; each is noted on the operation (for example, `PUT /storage/buckets/{bucket}/objects/{path}` "Emits file.uploaded").

Support sends an opening event only after the first message is saved. The opening message also has its own `support.message.created` event. Deduplicate deliveries by event ID. For each ticket, use `seq` to order messages and `version` to ignore stale views. A late message can fill a sequence gap without changing the ticket's current state. Read the ticket with your backend's authorized session for details. Events omit message bodies, file keys, note text, contact details, rating comments and saved reply text.

## Checking a delivery

The signature is an HMAC of the body **exactly as it arrived** — the bytes, before any JSON parsing. A parsed and re-serialised body is a different string and never verifies, so read the raw body first.

| Function | Use it for |
|---|---|
| `verifyWebhookRequest(request, secret, { toleranceSeconds?, now?, maxBytes? })` | A fetch `Request` (Node, Bun, Deno, Workers, a Next.js route handler): reads its body — 1 MiB at most unless `maxBytes` says — and its header. |
| `verifyWebhook({ secret, signature, body, toleranceSeconds?, now? })` | A body you already hold, as a string or bytes, and the header's value. |
| `verifySignature({ secret, signature, body, … })` | The check alone, for a signed call whose body is not an event (see below). |

Each throws a `WebhookSignatureError` whose `code` says why:

| `code` | Why |
|---|---|
| `missing_signature` | No `Palbase-Signature` header. |
| `malformed_signature` | The header is not `t=…,v1=…`. |
| `stale_timestamp` | `t` is more than `toleranceSeconds` (300 by default) from now: an old delivery sent again is not taken. |
| `signature_mismatch` | No `v1` is this body signed with this secret — a changed body, or another endpoint's secret. |
| `invalid_body` | The signed body is not JSON, or not an event (`id`, `type`, `project_id`, `created_at`, `data`). |
| `body_too_large` | The body is larger than `maxBytes`. |

`verifyWebhook` takes only an endpoint secret (`whsec_…`): an API key passed by mistake is a `TypeError`, not a check that quietly fails.

```ts
// app/api/palbase/route.ts
import { verifyWebhook, WebhookSignatureError } from "palbase/server";

export async function POST(request: Request): Promise<Response> {
  const body = await request.text(); // the raw body, before anything parses it
  try {
    const event = await verifyWebhook({
      secret: process.env.PALBASE_WEBHOOK_SECRET!,
      signature: request.headers.get("palbase-signature"),
      body,
    });
    console.log(event.type, event.id);
    return new Response(null, { status: 204 });
  } catch (e) {
    if (e instanceof WebhookSignatureError) return new Response(e.code, { status: 401 });
    throw e;
  }
}
```

## The platform's own calls to a machine

The platform signs what it asks of a machine the same way, with the key it starts every machine with in `PALBASE_PLATFORM_SECRET`: the crons' and tasks' lists and calls (`GET /_palbase/crons`, `POST /_palbase/crons/<name>`, `GET /_palbase/tasks`, `POST /_palbase/tasks/<name>`). Those paths are reached only by the platform: a request from outside whose path names them never gets to the machine. A program that serves them checks the call with `verifySignature`, whose body is the request's (empty for a `GET`). See [Machines](https://palbase.studio/docs/machines/overview).

## Related

- [Event Hooks](https://palbase.studio/docs/backend/hooks) — `@On` handlers in a `palbase/backend` app
- [Backend Webhooks](https://palbase.studio/docs/backend/webhooks) — a third party's deliveries (Stripe, GitHub, …) to a `palbase/backend` app, with `@Webhook`
- [Server SDK Overview](https://palbase.studio/docs/server/overview) — `createServer`, refusals and retries
- [Storage](https://palbase.studio/docs/backend/storage) — what emits `file.uploaded`, `file.deleted` and `file.moved`
- [Secrets](https://palbase.studio/docs/backend/secrets) — where a receiving server keeps its endpoint secret
