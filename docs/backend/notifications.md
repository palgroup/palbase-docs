> The full documentation index: https://palbase.studio/llms.txt

# Notifications

Every project has notify: email, push, SMS and WhatsApp to its users, one-time codes by text, topics users follow, and each user's preferences about what they take. Your backend sends with the secret key — `Palbase.notify` in a `palbase/backend` app, `createServer(…).notify` anywhere else. Apps only register their own devices and set their own user's preferences and topics, with the publishable key and the user's token.

## Quick example

```ts
// src/modules/orders/notify.service.ts
import { Injectable, Palbase } from "palbase/backend";

@Injectable()
export class OrderNotices {
  async shipped(userId: string, email: string, orderId: string): Promise<void> {
    // Through the project's own email provider: a message composed whole.
    await Palbase.notify.sendEmail({
      body: { to: email, user_id: userId, subject: `Order ${orderId} has shipped`, text: "It is on its way." },
    });
    // To every device of the user's, through the project's own push account.
    await Palbase.notify.sendPush({
      body: { to: { user_ids: [userId] }, title: "Shipped", body: `Order ${orderId} is on its way`, deep_link: `myapp://orders/${orderId}` },
    });
  }
}
```

A send is **queued**, not delivered: it answers `202` with the message's id, and the message ends `sent` or `failed` later — each emits `notification.sent` or `notification.failed` to the project's webhook ([Webhooks](https://palbase.studio/docs/server/webhooks)).

**A sign-in code never waits for a campaign.** A topic's or an audience's push — a campaign — is sent in a lane of its own, and every other message in another: auth's codes and links first, then your other sends. However many pushes a campaign has queued, and however slowly its providers answer, a code — your project's own or another project's — is taken at once and sent in a slot no campaign holds. Two projects' campaigns at once go side by side, neither waiting for the other to end.

## Every channel but one needs a provider of yours

| Channel | Goes through |
|---|---|
| Email | Palbase sends authentication emails, [organization invitations](#invitations-with-no-provider-of-your-own) and [install invitations](https://palbase.studio/docs/distribution/direct-install#the-invitation-mail) with its default sender and templates. Connect **your own provider** to use your domain, localized templates and custom messages. |
| Push | Your own FCM, APNs or Expo account — a browser's through its own push service, with the project's Web Push key (nothing to set up). |
| Inbox, in-app messages | Palbase itself: nothing to set up. |
| SMS | Connect Twilio or Vonage. If you use both, set their priority. |
| One-time codes | Your own verification service (Twilio Verify), or your SMS providers — and with neither, **Palbase's shared verification channel**: nothing to set up, billed at carrier cost plus 10% past $4 a month (`notify.sms.shared`, [Usage & Limits](https://palbase.studio/docs/getting-started/usage-and-limits)). |
| WhatsApp | Your own WhatsApp Business account (Meta). |

Custom messages require your own email provider (`403 own_provider_required`). Only Auth can trigger reserved templates such as sign-in codes and password resets (`403 auth_template_reserved`). Your server can send `auth.org_invitation`. The shared sender enforces [limits](#the-shared-senders-limits) and returns `429 send_limit_reached` when you reach one.

### The shared sender's limits

The shared sender uses Palbase-managed email delivery for project auth emails and invitations. Because high bounce or spam rates affect sender reputation, the shared sender holds each project, and each address, to what a real app sends:

| Limit | Free | Pay as you go |
|---|---|---|
| Shared emails a minute, per project | 10 | 60 |
| Shared emails an hour, per project | 100 | 1,000 |
| Shared emails a month | your quota: 3,000 on Free, then usage ([Usage & Limits](https://palbase.studio/docs/getting-started/usage-and-limits)) | usage |

- **Past a minute's or an hour's limit** a send is `429 send_limit_reached`, with `Retry-After` and the moment the window ends in its message. Auth's mail and your invitations share one pool.
- **An address takes 5 shared emails an hour and 20 a day**, every project's together: no sign-in form mails one person without end. Past it, a send of your key's is `429 recipient_limit_reached`, until the hour or the day ends; auth's own emails are skipped (`skip_reason: recipient_limit`), since auth answers the same whether an address has an account or not.
- **An address whose domain takes no mail** — no MX record, a null one, no address — is refused before anything is queued: `400 invalid_email_domain`. (On your own provider this check is yours to turn on: `mx_check`.)
- **An address that bounced for good, or reported a shared email as spam**, is sent nothing again by the shared sender, whichever project's mail it is: the message is `skipped`, `skip_reason: suppressed`.
- **A project whose shared mail bounces stops for a day.** When at least 10 of its shared emails, and at least a tenth of them, bounced for good since the later of a day before and its last stop, its sends through the shared sender are refused with `429 shared_sender_paused` for 24 hours. `getDeliverability()` says why and when it sends again, `notification.shared_paused` is emitted, and the organization's owners are mailed. When the day is over it sends again, and stops again if its mail goes on bouncing. Check where the addresses your sign-ups use come from — a form a bot fills in, an imported list —; your own provider is held to none of this.

Auth's routes that send an email to whoever they name ask a [proof of work](https://palbase.studio/docs/web/auth#proof-of-work) first, priced by how fast your project is being asked: a bot that posts them in a loop pays for each email, a person's device does not notice.

Set providers in **Notifications → Providers** or with `putNotifyProvider`. Palbase encrypts credentials with the project's own key and never returns them. `getDeliverability()` reports the channel, active provider order, template source, delivery reports and any problem you need to resolve.

From the CLI, the credentials are piped in as JSON — never written on the command line, where the shell would keep them:

```sh
palbase notify:providers:set email sendgrid < sendgrid.json   # {"api_key": "…", "from_domain": "example.com"}
palbase notify:providers:set sms twilio --priority 1 < twilio.json
palbase notify:deliverability                                  # can each channel send now, and through what
palbase notify:send email ada@example.com --template welcome --var name=Ada
palbase notify:messages --limit 20                             # what was sent, and what became of it
```

**Apple (APNs).** The credential is a team-scoped APNs key — `{ "private_key": "-----BEGIN PRIVATE KEY-----…", "team_id": "…", "key_id": "…" }`, the `.p8` from Apple's Certificates, Identifiers & Profiles → Keys with Apple Push Notifications service on — and one key serves every app of the team, in both of Apple's environments. As it is saved, notify asks Apple about it, with a token no device holds, for each iOS app registered in the environment: a key Apple refuses (another team's, a revoked one, one not allowed for the app) is refused with `400 invalid_credentials`, saying Apple's answer; Apple not answering is `502 apns_unreachable`, and nothing is saved.

```sh
palbase notify:providers:set push apns < apns.json   # {"private_key": "…", "team_id": "ABCDE12345", "key_id": "3PSQ7G27A3"}
```

With an [Apple ID signed in](https://palbase.studio/docs/distribution/app-store#keys-made-for-you), Palbase makes the APNs keys for you instead: one for production and one for the sandbox, each scoped to the environment's iOS apps, and notify takes them as its provider — `key_id` signs production's pushes, `sandbox_key_id` (with `sandbox_private_key`) the sandbox's, and `made_by` is `"palbase"`. A key you set yourself is never replaced so.

A push to an iOS device goes **to the bundle of the app it was registered from** — the app whose publishable key registered it ([Client Apps](https://palbase.studio/docs/apps/overview)) — and **through the APNs environment its token is for**, which the iOS SDK says: `sandbox` for an app run from Xcode or signed for development, `production` for TestFlight, the App Store and ad hoc. So one environment reaches the development build (`com.example.app.dev`, sandbox), its TestFlight build (`com.example.app.dev`, production) and the App Store app (`com.example.app`, production), each app registered in it with its own key. A device that did not say (an older SDK) is tried in production when the key says `is_production`, else sandbox, then — Apple calling the token bad — the other; a key made for one environment alone, asked in the other, is asked in its own. The environment that reached a device is kept. A device whose app is not known (registered before its app was) goes to the environment's one iOS app, or to the key's optional `bundle_id`. Each push's delivery says where it went: `route` — `production com.example.app`.

**A provider that stops working** — an APNs key revoked, one not allowed for an app — fails every push alike. notify keeps it failing (`GET /notify/providers`: `failing_since`, `last_error`), Studio's **Notifications › Providers** shows it, and the organization's owners get an email — at most one a day a provider — as `notification.push_failing` (`{ project_id, channel, provider, error, failing_since }`) goes to your webhook. A push to the app it failed for that goes through, or the provider saved anew, ends it: a key that reaches one of your apps and not another stays failing for the other.

Templates (`notify:templates:*`), topics (`notify:topics:*`) and the message settings (`notify:settings:*`) have their commands too; every one is in the [CLI reference](https://palbase.studio/docs/cli/reference#notify).

## Email

### Send from your domain with Cloudflare Email Sending

1. In the account that owns your DNS zone, [enable Email Sending](https://developers.cloudflare.com/email-service/get-started/send-emails/). Verify the exact domain in your From address, including the subdomain if you use one. Check the SPF, DKIM, MX and DMARC records in the setup screen. Email Routing alone handles incoming mail. Review email preview settings before sending sign-in codes.
2. Create a token limited to **Email Sending Write** for that account. In **Notifications → Providers → Add provider**, select **Email** and **Cloudflare Email Sending**. Enter the account ID, token and a verified sender such as `hello@mail.example.com`. Amazon SES, SendGrid and SMTP are also available.
3. Enter a test inbox you control and choose **Send test email**. This sends a fixed message without a sign-in code. Check the address and display name in the inbox, then choose **Activate Cloudflare** within 15 minutes. If the test fails, your current provider keeps working.
4. In **Notifications → Settings**, set the sender name. An address override must use the same sending domain. If an old override blocks setup, clear it or change it to match the new domain. Under **Authentication → Templates**, choose a locale and edit the subject, HTML and plain text of `auth.email_verify_code`, `auth.password_reset` and `auth.org_invitation`. Keep the code or link variables the template requires.

**Recipient limits.** [Workers Free](https://developers.cloudflare.com/email-service/platform/limits/) can only send to recipients verified on the account. Permit a restricted account explicitly for testing. Use Workers Paid with an active sending domain to reach general recipients. Check `recipient_mode` for `verified_only` or `arbitrary`.

**Using the CLI.** Select the project and environment first. Keep `account_id`, `api_token` and `from_email` in one JSON object in your secret manager or in a private `sender.json` file outside the repository. The CLI reads it from standard input. Replace `you@example.com` with an inbox you control. For production, check the target with `-P` and `-E` before adding `-y` to each command that sends or changes settings.

```sh
palbase notify:providers:set email cloudflare --test-to you@example.com --check-only --json < sender.json
```

Open **Palbase email setup check** in the inbox and verify the sender. Set `CHECK_ID` to the `check_id` in the response. The test leaves your current provider in place. Activate within 15 minutes using the same credentials.

```sh
palbase notify:providers:set email cloudflare --priority 0 --check-id "$CHECK_ID" < sender.json
palbase notify:deliverability
```

For a restricted test account, add `--allow-verified-only` to the test command. To pause the sender, run `palbase notify:providers:set email cloudflare --disable`.

**Using the API.** The JavaScript SDK exposes `checkCloudflareEmail` for the test and `putNotifyProvider` for activation. For direct HTTP calls, send `credentials` with `account_id`, `api_token` and `from_email`, plus a separate `to` field, to `POST /notify/providers/email/cloudflare/check`. Set a unique `Idempotency-Key` and reuse it for retries of that same test. Add `allow_verified_only: true` only for restricted use. A successful response includes the status, expiry and a single-use `check_id`. Supply it with the same credentials, `active: true` and your preferred priority to `PUT /notify/providers/email/cloudflare`. Lower numbers go first. Changing credentials or sender settings requires another test.

**Delivery status.** `sent` means the provider accepted the message. Only `delivered` confirms that the recipient's mail server accepted it. For `unconfirmed`, check the provider logs before sending again. Palbase never retries an ambiguous acceptance or sends that content through the shared sender.

**Optional delivery reports.** Connect [Email Sending events](https://developers.cloudflare.com/email-service/reference/event-subscriptions/) for the exact domain to a dedicated queue. Add `subscription_id` and a separate random `webhook_secret` of at least 32 characters to your credentials. A queue consumer can relay each event to `https://<ref>.palbase.studio/notify/webhooks/email/cloudflare`. Send `Palbase-Email-Timestamp` as Unix seconds and `Palbase-Email-Signature` as lowercase hex HMAC-SHA256 using that secret over `<timestamp>.<ref>.<raw JSON body>`. Sign the exact bytes you send, with a fresh timestamp within five minutes. Retry a 503 with a delay. A 204 acknowledges the event. Reports show as verified once an event matches a real project send. The setup message does not count. [Copy the Worker and queue configuration](#relay-email-delivery-reports).

**Return to the shared sender.** Pause or delete the last active email provider. To pause via the API, send `{"active":false}` to the provider URL without credentials. New supported authentication emails and invitations use Palbase defaults. Queued custom content stays bound to its original sender. An outage on an active provider never switches custom mail to the shared account.

```ts
// src/modules/accounts/welcome.service.ts
import { Injectable, Palbase } from "palbase/backend";

@Injectable()
export class WelcomeService {
  async send(userId: string, email: string, name: string, locale: string): Promise<string | undefined> {
    const queued = await Palbase.notify.sendEmail({
      body: {
        to: email,
        user_id: userId, // the user's preferences hold, and deleting them deletes the message
        template: "welcome", // a template of your own: your own provider
        variables: { name },
        locale,
        category: "news", // only users who did not turn "news" off get it
      },
    });
    return queued.data.skipped ? undefined : queued.data.message_id;
  }
}
```

| Field | What it says |
|---|---|
| `to` | One address. |
| `template`, `variables` | A template and what fills it — or `subject` with `html` and/or `text` (own provider only). Without a text part, the html's text is sent as one. |
| `locale`, `locales` | The language to render in; `locales` are more it would take, most wanted first: each, then its language alone, then the project's default and English. |
| `category` | `transactional` (the default) reaches every user; any other — `marketing`, `news` — only users who did not turn it off on this channel. |
| `user_id` | The user the message is for. |
| `from`, `reply_to` | The send's own sender (own provider only). |
| `priority` | `high` is tried again sooner when it could not leave. |
| `metadata` | Your own data about the message (a JSON object, 4 KiB), kept with its report. |

A send that the user's preferences turn off answers `{ skipped: true }`: nothing was queued or counted.

### Templates

Templates are Handlebars — `{{name}}`, `{{#if}}`, `{{#each}}` …; in an HTML body `{{name}}` is escaped and `{{{name}}}` is not. `listEmailTemplates()` answers every template the project's email renders from — the platform's defaults and your overrides — with the variables each uses. `putEmailTemplate({ path: { slug, locale }, body: { subject, html_body, text_body } })` overrides one in a locale, and `deleteEmailTemplate` brings the default back. SMS templates work the same way (`putSmsTemplate`), and WhatsApp slugs map to templates approved on your Meta account (`putWhatsAppTemplate`). Studio's **Notifications › Templates** screen edits them.

### Invitations with no provider of your own

Inviting people to a workspace, a company or a team is nearly every product's, and the shared sender carries it: your backend sends the template `auth.org_invitation` with its key, and Palbase mails it from its own address — with no email provider of yours ([the `Notifications` service](#the-notifications-service) below sends one). Its variables are `inviter_name`, `org_name`, `accept_link` and `expires_at` (empty for an invitation that waits until it is taken).

```sh
palbase notify:send email ada@example.com --template auth.org_invitation \
  --var inviter_name=Ali --var org_name=Acme --var accept_link=https://app.example.com/join/abc --var expires_at=15.11.2026
```

- **`accept_link` is a page of your own app**: on your auth `site_url`'s address, any path on it, or matching your redirect allow-list (`palbase auth:settings:set redirect_urls=…`, or a web app's `palbase apps:env:set --redirect`). It is one link, as it is shown: `https` (or `http`), the characters a URL is written with — no space —, one `://` (a link in its query is percent-encoded), 2048 bytes at most. Another site, a user part (`https://someone@…`) or an app's own scheme is refused with `400 accept_link_not_allowed`, and nothing is sent. The check binds the link to the sites your auth settings name — the ones auth's own links lead to; those settings are your secret key's to change too, so keep the key on your server. When auth cannot be asked, the send is `503 auth_unavailable`, sends nothing, and may be retried.
- **Its words are names and a time**: `inviter_name` and `org_name` 1 to 100 characters (`inviter_name` may be an email address), `expires_at` 40 at most, each one line, with no link or web address (`://`, `www.`, a domain such as `example.com`), no invisible or direction-changing character, and not naming Palbase — the mail's reader opens a web address as a link, and the link it may carry is `accept_link`. Otherwise the send is `400 invalid_invitation`.
- **It goes in Palbase's words**, English or Turkish by `locale`: who invited whom to what, the link, its expiry when `expires_at` is not empty, and that it came through Palbase, which does not check the names an invitation gives. Your own words over it go through your own provider.
- **It waits behind your codes**: an invitation is sent after the sign-in codes and links in the shared sender's queue, and waits up to a day when the sender is throttled.
- **It counts against the shared sender's limits** in one pool with your auth mail — sign-up codes, resets, sign-in links: past them every send of the window is `429 send_limit_reached`, until the window ends or your own provider carries your email ([The shared sender's limits](#the-shared-senders-limits)).
- **What accepting does is yours**: the link opens your page, which checks your own invitation's token and adds the person. Auth's other templates stay auth's own flows' (`403 auth_template_reserved`), and a journey's step sends no invitation.

## Push

```ts
// src/modules/chat/push.service.ts
import { Injectable, Palbase } from "palbase/backend";

@Injectable()
export class ChatPush {
  async newMessage(to: string[], from: string): Promise<void> {
    const queued = await Palbase.notify.sendPush({
      body: {
        to: { user_ids: to },
        // A text, or one per locale: each device gets the one in its language.
        title: { en: "New message", tr: "Yeni mesaj" },
        body: { en: "{{from}} wrote to you", tr: "{{from}} size yazdı" },
        variables: { from },
        category: "chat",
        data: { kind: "message" },
      },
    });
    console.log(`queued ${queued.data.message_ids.length}, skipped ${queued.data.skipped_user_ids.length}`);
  }
}
```

A push is one message per user, delivered to **every device of theirs** — an Expo token through Expo, a VoIP token through APNs, an iOS token through APNs if the project has it (else FCM), Android through FCM, a browser through its own push service (Web Push, below). `to: { topic }` sends one message to a topic's followers instead. Fields beyond the title and body: `data` (4 KiB for the app), `deep_link`, `image` (https), `badge`, `sound`, `silent`, `content_available`, `mutable_content`, `collapse_key`, `ttl`, `priority`, `push_type: "voip"` for a call ring to `ios_voip` devices, and `button_set` for the buttons it shows ([below](#buttons-on-a-push)).

**Devices are the app's to register**, and the iOS and Android SDKs do it for you: `POST /notify/devices` with the token its push SDK gave it (`device_id`, `platform` — `android`, `ios`, `ios_voip` or `web` — `token`, the install's `installation_id`, and an iOS token's `apns_environment`: `sandbox` or `production`). With no one signed in, the publishable key alone registers it as the install's, proven with the install's secret (`X-Palbase-Installation-Secret`): a push that names the install — `to: { installation_ids }` — reaches it, so an app reaches people who never signed up. When someone signs in, their registration takes the device and it is theirs; signed out, the app registers it as the install's again. A user's device is the session's it was registered in: when the session ends — the user signed out or ended it from another device, its refresh token was revoked, an admin revoked it — the device is forgotten, and no push of theirs reaches it. A token another device held moves to this one. Your backend reads a user's devices (never their tokens) with `listUserDevices({ path: { user_id } })`. It forgets one with `deleteMyDevice({ path: { device_id } })` and the secret key — every registration of that device in the environment, whoever is signed in on it, no one included: a test device, a lost phone, an install no session will forget; from a terminal, `palbase notify:devices:list` finds it and `palbase notify:devices:delete <device_id>` forgets it.

**A device push reaches** is told as it comes and goes: `notification.device.registered` when it is new, or now another person's or in another language, and `notification.device.removed` when it is signed out of, deleted, its token is dead or taken by another device, or it went unused for 90 days (`{ device, platform, user_id, installation_id, locale, notifications }`, never the token). `notifications` is whether the person lets the app show notifications on the device, as the SDK reads it at each registration: Android registers a token whatever they chose, and iOS keeps one after they turned notifications off. Both events go into the person's timeline and to your webhook. A deleted user's devices go untold. What an audience's `push` and `language` conditions read is notify's own word of each device, kept in step every hour and again each week ([Audiences](https://palbase.studio/docs/web/analytics#audiences)): the devices you had before these events count too, a thousand a project an hour.

**An app taken off a phone** shows when its next push goes: APNs answers `410`, FCM `UNREGISTERED`. The device is forgotten, and `notification.uninstalled` (`{ platform, provider, device_id, installation_id, user_id }`) goes into the person's timeline and to your webhook — the uninstall you can count and reach back for by other means.

**How a push went on each device** is the app's to say, and the SDKs say it: every push carries a sealed receipt (`pb_receipt` in its data), and the app reports with it, no sign-in needed (`POST /notify/receipts`): it reached the phone (`delivered` — on iOS from the app's Notification Service Extension, even with the app closed; on Android as the app draws the notification), it could not be shown (`not_shown`: the app's notifications or its channel are off), it was `opened`, `dismissed`, or a button tapped (`action`). A push no device reported on by the time it expired (its `ttl`, or the providers' four weeks) is `unconfirmed`: the phone may have been off, or its report lost — not "not delivered". Each stage reached for the first time is an event (`notification.delivered`, `notification.opened` …) in the person's timeline. On Android a push goes to FCM as data only (`pb_title`, `pb_body`, `pb_receipt` and your own keys), and the app's own messaging service draws it ([Android notifications](https://palbase.studio/docs/android/notifications)): a system-drawn notification runs no app code, and nothing of it could be told.

### Buttons on a push

A push shows buttons when it names a set the app registered (`button_set`): on iOS the set is a notification category the app registers under that key ([iOS notifications](https://palbase.studio/docs/ios/notifications#buttons-on-a-push)). A tap is `notification.action`, with the button's id (`action_id`), the person (`user_id`) and the push's own `metadata` — what it was about — so your backend acts on a tap without keeping which push was which. A set's key is 1 to 64 of letters, digits and `_ . -`; a silent or VoIP push shows none.

```ts
// src/modules/bills/bill-due.ts
import { Injectable, On, Palbase, type PlatformEvents } from "palbase/backend";

@Injectable()
export class BillDue {
  async remind(userId: string, billId: string): Promise<void> {
    await Palbase.notify.sendPush({
      body: { to: { user_ids: [userId] }, title: { en: "Rent is due today", tr: "Kira bugün" }, button_set: "bill_due",
        metadata: { bill_id: billId } },
    });
  }

  @On("notification.action")
  async tapped(event: { data: PlatformEvents["notification.action"] }): Promise<void> {
    if (event.data.action_id === "paid") console.log(`bill ${String(event.data.metadata?.bill_id)} paid by ${event.data.user_id}`);
  }
}
```

A delivery of the event can come twice: key what it does on the push's `message_id`.

### Push templates

A push written once — a title and a body per language (Handlebars, as a push's own), a picture and a link — and sent by name: `PUT /notify/templates/push/{slug}/{locale}` (Studio: Notifications → Templates → Push), then `template` in place of a title and a body. Each device gets its person's language; one the template does not have gets the project's default language, else the template's first.

```ts
// src/modules/orders/shipped.service.ts
import { Injectable, Palbase } from "palbase/backend";

@Injectable()
export class OrderShipped {
  async tell(userId: string, order: string): Promise<void> {
    await Palbase.notify.sendPush({
      body: { to: { user_ids: [userId] }, template: "order.shipped", variables: { order }, category: "transactional" },
    });
  }
}
```

A send that names a template names no title or body of its own (`400 invalid_push`), and one the project has not is refused (`404 template_not_found`).

## Web push

A browser takes the project's pushes through **its own push service** (Chrome's, Firefox's, Safari's), with the standard Web Push and a VAPID key of the project's own — made as the first browser asks for it, sealed, nothing for you to set up or pay for. The web app subscribes with `pb.notify.push.subscribe()` (from a tap: browsers allow the prompt only then) and serves the SDK's service worker, `palbase/web/push-sw.js`, which shows each push, opens its link when it is tapped, and reports how it went — `delivered`, `opened`, `dismissed` — as the native SDKs do. A browser is a device like any other (`platform: "web"`): it is the signed-in user's, or the install's while no one is, and a push to the user reaches it with their phones. A subscription that ended — the person blocked the site, cleared it — is forgotten as it is next pushed, and `notification.uninstalled` goes into the timeline. `GET /notify/webpush` (Studio: Notifications → Providers) says how many browsers are subscribed.

## Inbox

Each person has an inbox: the messages your backend puts there, and — when a push says so (`inbox: true`), or the project's `inbox.push_copy` setting does — a copy of a push as it is delivered (once, however many devices took it). It is **the same on every device of theirs**: read on one, it is read on each; deleted, it is gone from each. A message stays its days — the project's `inbox.days` (90 unless set), or `expires_in_days` (1 to 365) — and an inbox keeps its newest 250. When the user is deleted, their inbox goes with them.

```ts
// src/modules/orders/inbox.service.ts
import { Injectable, Palbase } from "palbase/backend";

@Injectable()
export class OrderInbox {
  async receipt(userId: string, order: string): Promise<void> {
    await Palbase.notify.sendInbox({
      body: {
        to: { user_ids: [userId] },
        title: { en: "Your receipt", tr: "Fişiniz" },
        body: { en: "Order {{order}} is paid.", tr: "{{order}} numaralı sipariş ödendi." },
        variables: { order },
        deep_link: `myapp://orders/${order}`,
        expires_in_days: 30,
      },
    });
  }
}
```

A message is a title and a body (a text, or one per language: each reader gets theirs), with a picture, a link and `data` — or a designed card (`card`, a message definition as the in-app messages' below, `presentation: { type: "card" }`), drawn by the SDKs' renderer. The apps read the signed-in person's inbox (`GET /notify/inbox`, how many are unread with it), mark messages read (`POST /notify/inbox/read`, some or all) and delete one (`DELETE /notify/inbox/{id}`); the iOS, Android and web SDKs draw it ready (`InboxView`, `pb.notify.inbox.mount`). Your backend reads anyone's with `listInboxMessages({ query: { user_id } })` (Studio: Notifications → Log → Inbox).

## In-app messages

A message shown **in the app** — over it (a modal), across the whole screen, or as a banner at an edge — when something happens there. A campaign is what it shows, what shows it, whom it is for and how often:

```ts
// src/modules/growth/cart-reminder.service.ts
import { Injectable, Palbase } from "palbase/backend";

@Injectable()
export class CartReminder {
  async create(audienceId: string): Promise<string> {
    const { data } = await Palbase.notify.listInAppTemplates();
    const welcome = data.templates.find((t) => t.key === "welcome");
    if (!welcome) throw new Error("no welcome template");
    const { data: campaign } = await Palbase.notify.createInAppCampaign({
      body: {
        name: "Cart reminder",
        status: "active",
        definition: welcome.definition,
        // An event the app records — session_start as it opens — with properties it must have.
        trigger: { event: "cart_viewed", where: { plan: "pro" } },
        // None: everyone. An audience: its people who allowed personalization.
        audience_id: audienceId,
        // Beside the project's caps: at most this often for this campaign.
        limits: { per_day: 1, max_total: 3 },
        // The person's event within its hours of seeing it: counted as its conversion.
        conversion: { event: "purchase", hours: 24 },
      },
    });
    return campaign.id;
  }
}
```

- **What it shows** is a definition, the same kind as a paywall's: a theme and a free layout of components, in every language it has, drawn natively by the iOS, Android and web SDKs with their paywall renderer. Start from the module's designed messages (`listInAppTemplates`; Studio's editor shows each as the apps draw it). Its buttons go to a link, ask for push (the system's prompt, after the message's own ask; allowed, the device registers for pushes), show a paywall, or call the app's own code.
- **What shows it** is an event of the app's: one analytics records (`capture`, screens, page views) or the app names (`inApp.trigger`). Triggers are matched **on the device**: no event leaves it for them, whatever the person chose of analytics.
- **Whom it is for**: everyone, or an audience — and then only its people who **allowed personalization** (`personalization` consent). A message to everyone needs no consent to be shown.
- **How often**: the project's caps hold across every campaign — one a session, three a day, ten minutes apart unless its `in_app` settings say otherwise — and a campaign adds its own (`per_session`, `per_day`, `min_minutes`, `max_total`). The server counts each showing on every device of the person and refuses one past a cap (`409 frequency_capped`): two phones do not show it twice.
- **What it did**: each showing, button tapped and conversion is an event in the person's timeline (`notification.in_app_shown`, `notification.in_app_clicked`, `notification.in_app_converted`) and in the campaign's counts (`getInAppCampaignStats`: shown, people, clicked, dismissed, converted). A conversion is reported by the app while the person allows analytics.

The apps fetch the person's campaigns as each session starts (`GET /notify/in-app/messages`) and ask before showing one (`POST /notify/in-app/impressions`); the SDKs do both: `.palbaseInAppMessages(pb)` on iOS, `PalbaseInAppMessages(pb) { … }` on Android, `pb.notify.inApp.start()` on the web.

## Topics

```ts
// src/modules/teams/topics.service.ts
import { Injectable, Palbase } from "palbase/backend";

@Injectable()
export class TeamTopics {
  async create(teamId: string, members: string[]): Promise<void> {
    await Palbase.notify.createTopic({ body: { name: `team.${teamId}`, self_subscribe: false } });
    await Palbase.notify.addTopicSubscribers({ path: { name: `team.${teamId}` }, body: { user_ids: members } });
  }

  async announce(teamId: string, text: string): Promise<void> {
    await Palbase.notify.sendPush({ body: { to: { topic: `team.${teamId}` }, title: "Team", body: text } });
  }
}
```

A topic is **closed** unless `self_subscribe`: only your backend adds its followers, and a user asking is refused (`403 topic_closed`). An open topic is followed from the app — `POST /notify/topics/{name}/subscription` with the user's token — and any user may leave any topic. `changeTopic` opens or closes one, `removeTopicSubscriber` takes a user off, `deleteTopic` deletes it and who follows it.

## Preferences

A user's preferences are channel → category → whether they take it. `transactional` is always on and not theirs to turn off; a category they never set is on. Palbase's messaging sends its pushes as `messaging`, a category the person may switch off like any other ([Messaging](https://palbase.studio/docs/messaging/overview#pushes-and-the-app-in-front)); a call rings as transactional. The app reads and sets its own user's (`pb.notify.preferences()` and `setPreferences()` on the web, the same on iOS and Android); your backend reads and sets anyone's for them — what a support desk or your own settings page does:

```ts
// src/support.ts
import { Notifications } from "palbase/backend";

const { data: prefs } = await Notifications.preferences.get("usr_01a1…");
// Sets the ones it names and answers all of them; transactional stays on.
await Notifications.preferences.set("usr_01a1…", { email: { marketing: false } });
```

Every send with a `user_id` and a `category` honours them.

## When a message goes

A send may say when it goes, with `schedule`: `at`, a moment for everyone, or `local_time`, an hour on each recipient's own clock — a date and time with no zone. A recipient's clock is their newest device's time zone, which the iOS and Android SDKs register with the push token (`timezone` on `POST /notify/devices`); for one whose devices say none, it is the project's `default_timezone`. A local time already past on someone's clock goes to them at once.

```json
{
  "to": { "user_ids": ["usr_01a1…", "usr_01a2…"] },
  "title": { "en": "Good morning", "tr": "Günaydın" },
  "category": "marketing",
  "schedule": { "local_time": "2026-10-15T10:00" }
}
```

That push goes at 10:00 in New York to a user whose phone is in New York, and at 10:00 in Istanbul to one in Istanbul. Until then each message is `scheduled`, with `send_at` saying when.

A message that is not transactional — but a conversation's push (`messaging`), which goes at once — also keeps to the project's **send rules**, set with `putNotifySettings` or in Studio (**Notifications › Settings › When marketing goes**). A settings write that names none of the three keeps them as they are, so a client written before them does not wipe them; one named `null` is taken off:

| Setting | What it does |
|---|---|
| `default_timezone` | The clock of a recipient whose devices say none, an IANA name (`Europe/Istanbul`); UTC when unset. |
| `quiet_hours` | `{ start, end }`, `HH:MM` on the recipient's clock (`22:00` to `08:00` spans midnight; on the night the clocks change they still end at `08:00`). A message that would arrive in them is `held` until they end, then sent. |
| `marketing_cap` | `{ count, hours }`: how many such messages one recipient gets at most in a window. One more is `skipped`, with `skip_reason: "frequency_cap"`. |

Transactional messages — codes, receipts, security notices — go at once, whatever the hour and however many. When a waiting message's time comes it is decided again: what the user chose meanwhile holds (a category turned off skips it, `preferences`), and it waits out quiet hours and keeps to the cap like a new send.

| Status | What it means |
|---|---|
| `scheduled` | Waiting for its time (`send_at`). |
| `held` | Waiting out its recipient's quiet hours (`send_at`: when they end). |
| `skipped` | Not sent, and never will be. `skip_reason` says why: `consent` (they refused this channel's marketing), `frequency_cap`, `preferences`, `iys` (İYS holds no consent for it). |
| `canceled` | Taken back while it waited. |

`POST /notify/messages/{id}/cancel` takes back a `scheduled` or `held` message; one already on its way answers `409 message_not_waiting`. Studio's **Notifications › Log** shows each waiting message with when it goes, and takes it back.

An email, text or WhatsApp message a rule skips answers `{ message_id, skipped: true, skip_reason }` — its message is in the log; one the user's preferences turned off answers `{ skipped: true }` alone, and nothing was queued. A skipped text does not count against its number's one text a minute and ten a day.

## To an audience

`to: { audience: "<id>" }` sends a push to each member of an analytics audience once ([Analytics › Audiences](https://palbase.studio/docs/web/analytics#audiences)): a member who signed in, as their user; one who never did, on each install of theirs. Each member's push keeps to their own clock, quiet hours, the cap and what they allowed, like a send to them alone. The audience's members are taken as the send is worked through, so a push to a large audience goes out over a little while rather than in one burst.

A push to an audience or a topic with `schedule.at` waits whole until that moment and is spread then; with `schedule.local_time` it is spread at once, each member's push waiting for their own hour. Either way, taking back the push (`POST /notify/messages/{id}/cancel`, its own id) takes it back whole: its spreading stops, and every member's push still waiting goes with it.

## Consent, İYS and texts that say stop

What a person allowed in the app ([consent](https://palbase.studio/docs/web/analytics#consent)) holds for messages too: a send that is not transactional to someone who refused this channel's marketing — `marketing_push`, `marketing_email`, `marketing_sms`, `marketing_whatsapp` — is skipped (`consent`).

**A text that says stop.** Point your Twilio number's "A message comes in" webhook at `https://<ref>.<domain>/notify/webhooks/sms/twilio/inbound`. A text that is `STOP`, `STOPALL`, `UNSUBSCRIBE`, `CANCEL`, `END` or `QUIT` alone, or `DUR`, `İPTAL`, `IPTAL` or `RET` alone or with one word after it (your brand: `RET ACME`), in any case, is the refusal — "Cancel my order" is a question, not a refusal — of marketing texts of the user whose verified phone number sent it: recorded as their choice (`marketing_sms`, source `sms_stop`), it reaches their apps and your backend as any choice does, and their next marketing text is skipped. Twilio signs each call with your auth token and an unsigned one is refused; nothing is replied to the sender.

**İYS.** A brand that sends commercial messages in Turkey must hold each recipient's consent in İYS (İleti Yönetim Sistemi). Give notify your brand's own İYS API user — `putNotifyProvider({ path: { channel: "iys", provider: "iys" }, body: { credentials, priority: 0, active: true } })`, with `credentials` `{ username, password, iys_code, brand_code, recipient_type }` (`recipient_type` is `BIREYSEL` unless your recipients are traders, `TACIR`) — and then:

- a text to a Turkish number (`+90…`) or an email that is not transactional goes only where İYS holds an `ONAY`; one it does not is skipped (`iys`), and so is one İYS refuses to answer about as it stands. İYS out of reach, the message waits and is tried again. A number abroad is not İYS's, and is not asked about.
- each choice a user makes of `marketing_sms` or `marketing_email` from then on — in the app, by a stop text, through your server — is written to İYS as `ONAY` or `RET`, with where it was made (`HS_MOBIL` in the app, `HS_MESAJ` by a text, `HS_EPOSTA` by an email's link, `HS_CAGRI_MERKEZI` through your support), for their verified Turkish number (`+90…`) or their verified address. The choice holds for your messages at once; İYS is told by a job of your project's, tried again for about three days while İYS is out of reach.

Palbase is not an İYS integrator: the account is yours, and İYS's records are your brand's.

## SMS, codes and WhatsApp

| Call | What it does |
|---|---|
| `sendSms({ body: { to, body } })` | A text to one number in E.164 form (`+14155551212`): a body, or a `template` with `variables`. A number gets one text a minute and ten a day. It answers the segments and encoding the text takes. |
| `startVerification({ body: { to } })` | Has your verification service — Palbase's shared channel when you have none — generate a one-time code and text it. A number that cannot receive verification SMS is refused (`400 verification_refused`); past a free environment's $4 of Palbase's codes a month, `429 quota_exceeded`. |
| `checkVerification({ body: { to, code } })` | `{ approved }`: whether the code is the one it sent. |
| `sendWhatsApp({ body: { to, template_slug, variables } })` | A WhatsApp message: a text inside a conversation the user opened in the last 24 hours, a template approved on your Meta account, or one of your slugs. |

The project's message settings say where texts may go: `putNotifySettings` sets the default locale, the sender of email through your own provider, the countries texts may (`sms_countries`) and may not (`sms_blocked_countries`) reach, and the send rules ([When a message goes](#when-a-message-goes)).

## Reports

`listNotifyMessages({ query })` answers the project's messages, newest first — their delivery reports, never what they said — filtered by channel, status, user, category or a window. `getNotifyMessage({ path: { id } })` reads one: its status, attempts, provider, and what the provider reported after it left (delivered, bounced, opened …) when its credential lets it report — and, a push, how it went on each device and when it got to each stage. `getMetricsSummary()` counts them per channel, status and day. Studio's **Notifications** screens show the same reports, devices and metrics.

### Relay email delivery reports

You can run this Worker in your own account to update delivery status in Palbase. It forwards the sender, recipient and event identifiers and leaves out the subject and SMTP response. It needs a signing secret. Keep your Email Sending token in Palbase.

1. Create two private queues named `palbase-email-reports` and `palbase-email-reports-errors`. The second holds reports after their retries run out. These include email addresses, so limit access and set a retention period.
2. Create an [Email Sending subscription](https://developers.cloudflare.com/email-service/reference/event-subscriptions/) for your exact sending domain. Select delivered, bounced, failed, rejected and complained events. Send them to the first queue. Use a separate subscription, queue and signing secret for each environment.
3. Save the following files in an empty folder. Replace `yourref` with the environment ref in Studio, `mail.example.com` with your sending domain, and the subscription ID with the one you just created.

**`wrangler.jsonc`**

```json
{
  "name": "palbase-email-reports",
  "main": "worker.mjs",
  "compatibility_date": "2026-07-15",
  "workers_dev": false,
  "preview_urls": false,
  "vars": {
    "PALBASE_REF": "yourref",
    "SENDING_DOMAIN": "mail.example.com",
    "EVENT_SUBSCRIPTION_ID": "replace-with-your-subscription-id"
  },
  "queues": {
    "consumers": [{
      "queue": "palbase-email-reports",
      "max_batch_size": 5,
      "max_batch_timeout": 5,
      "max_retries": 24,
      "dead_letter_queue": "palbase-email-reports-errors"
    }]
  }
}
```

**`worker.mjs`**

```js
// One dedicated Email Sending event queue per subscription. No fetch
// handler, account API token or Palbase service key is needed here.
const encoder = new TextEncoder();

function report(event) {
  const { type, source, metadata, payload } = event;
  // Keep the subject, response from the remote mail server and any other
  // fields the provider may add out of the request to Palbase.
  return JSON.stringify({
    type,
    source: { type: source.type, domain: source.domain, zoneId: source.zoneId },
    metadata: {
      accountId: metadata.accountId, eventTimestamp: metadata.eventTimestamp,
      eventSubscriptionId: metadata.eventSubscriptionId,
    },
    payload: {
      eventId: payload.eventId, messageId: payload.messageId, sender: payload.sender,
      recipient: payload.recipient, ...(payload.bounce && { bounce: { type: payload.bounce.type } }),
    },
  });
}

async function forward(message, env, key) {
  try {
    const event = typeof message.body === "string" ? JSON.parse(message.body) : message.body;
    if (event?.source?.type !== "email.sending" ||
        event.source.domain !== env.SENDING_DOMAIN ||
        event.metadata?.eventSubscriptionId !== env.EVENT_SUBSCRIPTION_ID) {
      // A wrong subscription may be a setup error. Preserve it for review.
      message.retry({ delaySeconds: 120 });
      return;
    }
    const body = report(event);
    const stamp = String(Math.floor(Date.now() / 1000));
    const signed = encoder.encode(`${stamp}.${env.PALBASE_REF}.${body}`);
    const digest = await crypto.subtle.sign("HMAC", key, signed);
    const signature = Array.from(new Uint8Array(digest), (b) => b.toString(16).padStart(2, "0")).join("");
    const response = await fetch(`https://${env.PALBASE_REF}.palbase.studio/notify/webhooks/email/cloudflare`, {
      method: "POST", redirect: "error", signal: AbortSignal.timeout(10_000),
      headers: {
        "Content-Type": "application/json",
        "Palbase-Email-Timestamp": stamp,
        "Palbase-Email-Signature": signature,
      },
      body,
    });
    if (response.status === 204) message.ack();
    else message.retry({ delaySeconds: response.status === 503 ? 15 : 120 });
  } catch {
    // Do not log message bodies, destinations, signatures or error bodies.
    message.retry({ delaySeconds: 30 });
  }
}

export default {
  async queue(batch, env) {
    if (!/^[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?$/.test(env.PALBASE_REF ?? "") ||
        !env.SENDING_DOMAIN || !env.EVENT_SUBSCRIPTION_ID ||
        !/^[!-~]{32,4096}$/.test(env.PALBASE_REPORT_SECRET ?? "")) {
      throw new Error("Configure the environment, subscription, domain and reporting secret.");
    }
    const key = await crypto.subtle.importKey("raw", encoder.encode(env.PALBASE_REPORT_SECRET),
      { name: "HMAC", hash: "SHA-256" }, false, ["sign"]);
    await Promise.all(batch.messages.map((message) => forward(message, env, key)));
  },
};
```

Generate a random 32-byte value and encode it as hex. Save it as the **Webhook secret** in **Notifications → Providers** along with the **Event subscription ID**. Enter the same secret at the Wrangler prompt. Keep it out of your files and shell history.

```sh
npx wrangler deploy --dry-run
npx wrangler secret put PALBASE_REPORT_SECRET
npx wrangler deploy
```

If Wrangler asks to create the Worker, use the name from `wrangler.jsonc`. After activating the provider, send a normal project message to your test inbox. When a matching report arrives, Studio shows verified reports. If a message reaches the inbox while its status stays at `sent`, check the subscription domain, environment ref, secret and error queue. After confirming that the subscription is active, use a new test message with a distinct subject. Never resend the original to obtain a report. Replaying a report cannot send a second email.

## The `Notifications` service

A backend sends with `Notifications`, and each send answers `{ data, error, status }`:

- `Notifications.email.send({ to, subject?, html?, text?, templateSlug?, locale?, variables?, from?, reply_to?, category? })` — `to` one address, or several: one message each, in order, the first refusal ending them.
- `Notifications.push.send({ to, title?, body?, data?, deep_link?, category?, priority?, … })` — `to` a user's id, several, or `{ topic }`.

```ts
// src/modules/invites/invite-mail.service.ts
import { Injectable, Log, Notifications } from "palbase/backend";

@Injectable()
export class InviteMail {
  // An invitation to a company of the app's: through the shared sender too (Invitations with no provider of your own, above).
  async send(to: string, inviter: string, company: string, link: string): Promise<boolean> {
    const { error } = await Notifications.email.send({
      to,
      templateSlug: "auth.org_invitation",
      variables: { inviter_name: inviter, org_name: company, accept_link: link, expires_at: "" },
    });
    if (error) Log.warn("the invitation was not sent", { code: error.code });
    return error === null;
  }
}
```

## Journeys

A journey sends a person messages over time after something they did — a welcome over their first week, a win-back after they stopped buying — with waits, branches and A/B splits between them: [Journeys](https://palbase.studio/docs/backend/journeys).

## Related

- [Webhooks](https://palbase.studio/docs/server/webhooks) — `notification.sent`, `notification.failed`, `notification.received`, `notification.uninstalled`, `notification.push_failing`
- [Analytics](https://palbase.studio/docs/web/analytics#audiences) — the audiences a push can go to, and each person's consent
- [Server SDK Overview](https://palbase.studio/docs/server/overview) — calls, refusals, retries and `Idempotency-Key`
- [Secrets](https://palbase.studio/docs/backend/secrets) — the values your own code reads (a provider's credentials are kept by notify, sealed)
- [Test Users](https://palbase.studio/docs/backend/test-users) — users to send to while you try a flow
