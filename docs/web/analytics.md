> The full documentation index: https://palbase.studio/llms.txt

# Analytics

`pb.analytics` sends the project's analytics module what the app's people do: the events it captures, page views, and what it knows of the person. It holds events and sends them together, a few seconds apart or twenty at a time, and a page that closes sends what it holds as it goes. With the `analytics` option of `createClient` it also records the browser's own measures: a page view per address, web vitals and the page's request timings. Nothing is collected that the person has not allowed: events, page views and person properties go only with the `analytics` key granted, the browser's timings only with `performance` ([Consent](https://palbase.studio/docs/web/consent)). What the project reads back (summaries, event lists, funnels, retention, people) is the secret key's, and Studio's Analytics screens show it.

## Quick example

```ts
// src/lib/palbase.ts
import { createClient } from "palbase/web";

export const pb = createClient({
  url: "https://k3xq81w4m.palbase.studio",
  publishableKey: "pb_k3xq81w4m_cZ8yX7wV6uT5",
  // Page views, web vitals and request timings, recorded by the client; the app's version kept with every event.
  analytics: { appVersion: "2.4.1" },
  // Collected before the person chooses. Where the law asks first, start them denied and ask: see Consent.
  consent: { start: { analytics: "granted", performance: "granted" } },
});
```

```ts
// src/checkout.ts
import { pb } from "./lib/palbase";

pb.analytics.capture("checkout_started", { plan: "pro", items: 3 });

// What is known of the person: the signed-in user, or this browser's anonymous visitor.
await pb.analytics.people.set({ plan: "pro" });
await pb.analytics.people.setOnce({ first_plan: "pro" });
await pb.analytics.people.add({ checkouts: 1 });

// A view the address does not show (a dialog, a step of a wizard).
pb.analytics.page({ title: "Checkout: payment" });
```

The calls go from the browser straight to the project's address, which answers a page on any site. See [Overview](https://palbase.studio/docs/web/overview#calling-the-project-from-a-browser).

## `pb.analytics`

| Member | What it does |
|---|---|
| `capture(event, properties?)` | Records an event: a name (a letter or `$`, then letters, digits and `_.:-$`, 64 at most) and its properties. |
| `page({ url?, title?, referrer?, properties? })` | Records a `$pageview`: the page's address unless given, its title, where the visitor came from. |
| `people.set`, `people.setOnce`, `people.unset`, `people.add` | Sets the person's properties, sets the ones not set already, removes some, adds to numbers. |
| `identify(traits?)` | Ties this browser's anonymous events to the signed-in user, with their traits. The client does it on its own when someone signs in. |
| `reset()` | Forgets this browser's anonymous id and session: the next visitor is someone new. The client does it on its own when someone signs out. |
| `flush()` | Sends what is held now. |
| `start(options?)` | Starts the browser's own measures, as the `analytics` option does: `pageViews`, `webVitals`, `network`, each on unless turned off. Returns what stops them. |
| `onEvent(listener)` | Told of each event the app captures, here in the page, whatever the person chose: what in-app messages are triggered by. Nothing leaves the page for it. |

An event is the signed-in user's when someone is signed in, and this browser's anonymous visitor's otherwise; once they sign in, their anonymous history is theirs. A session is half an hour without an event.

What could not be sent — no network, a project that could not answer — is kept and goes by itself: after 5 seconds, 30 seconds and then every 2 minutes, when the page is come back to, when the network is, and on the next page. An event keeps the time it happened, and is counted once however often it is sent. Up to 1,000 events and 1,000 timings wait; past them the oldest go first. Where the session is kept in memory, so is what waits.

What the client reads on its own goes as the page's **route**, not its address: no query, no fragment, and a path segment that is not a word of the route (a number, an id, an email, a token) becomes `:id`. `/orders/8f1c…/receipt?token=…` is sent as `/orders/:id/receipt`. The browser's referrer is cut the same way, since on a same-site arrival it is the whole previous address. What your code passes to `page()` is sent as you passed it. To send an address of your own the same way, pass it through `routeOf` from `palbase/web`: ``pb.analytics.page({ referrer: `${location.origin}${routeOf(previousPath)}` })``.

The browser's own measures, once started:

| Measure | What it is | Key |
|---|---|---|
| Page views | A `$pageview` for the first page and each navigation after it (history and back/forward). | `analytics` |
| Web vitals | LCP, CLS, INP, FCP and TTFB, as `web_vital` samples. | `performance` |
| Request timings | Each `fetch` the page makes: method, address without its query, status, time. | `performance` |

A timing goes without the person's id unless `analytics` is granted too. Refusing a key drops what was held of it at once.

## What an app sends

The client makes these calls for you. They are the analytics module's, with the publishable key over HTTPS, and a signed-in user's token makes what they send theirs:

| Call | What it is | Body |
|---|---|---|
| `POST /analytics/capture` | One event | `{ event, distinct_id, event_id?, resent?, properties?, session_id?, app_version?, timestamp?, sent_at? }` |
| `POST /analytics/batch` | Up to 100 events, 3 MiB | `{ events: [<capture bodies>] }` |
| `POST /analytics/page` | A `$pageview` | `{ distinct_id, url, title?, referrer?, properties?, session_id?, … }` |
| `POST /analytics/screen` | A `$screen` | `{ distinct_id, screen_name, properties?, session_id?, … }` |
| `POST /analytics/identify` | An `$identify`: who the user is | `{ distinct_id, anonymous_id?, traits? }` |
| `POST /analytics/alias` | An `$alias`: `from` is `to`'s person from then on | `{ from, to }` |
| `POST /analytics/people` | The person's properties | `{ set?, set_once?, unset?, add? }` |
| `POST /analytics/perf` | Up to 100 samples, 512 KiB: web vitals, request timings | `{ items: [ … ] }` |

- **`event`**: a letter or `$`, then letters, digits and `_.:-$`, 64 characters at most.
- **`distinct_id`**: who did it, 256 characters at most, with no NUL character. With a user's token the user's id is the distinct id, whatever the body says, so a signed-in user's events are theirs however the app wrote them.
- **`properties`** and **`traits`**: 100 at most, 8 KiB each as JSON, 32 KiB in all.
- **`event_id`** and **`resent`** (capture and batch): the event's own id, a UUID you make once (`400 invalid_event_id` for anything else), and `true` when an earlier request that carried it was never answered. Sent again with both, however much later, the event is kept once. Without an id the server makes one.
- **`timestamp`** and **`sent_at`**: unix milliseconds on the device's clock. The difference between `sent_at` and the server's clock is the device clock's error, and it is taken off `timestamp`. An event queued offline keeps its own `timestamp` and gets a fresh `sent_at` when it goes out.
- **`identify`'s `anonymous_id`** and **`alias`'s `from`**: the id linked to the person. Its history before is theirs, and if they are deleted, it goes too. An app links only to its signed-in user (with their token); with no one signed in it links none (`400 distinct_id_not_yours`). A user's id is never linked to another person (`400 invalid_distinct_id`). `$identify` and `$alias` are not sent through `capture` or `batch` (`400 reserved_event_name`).
- **`user_id`** (capture and batch): your server, with its secret key, says whose an event is — something a user did that your backend saw (a document approved, an order shipped). The event is that user's, as if their app had sent it signed in: on their timeline (source `server`), in their funnels, and acted on by their [journeys](https://palbase.studio/docs/backend/journeys#from-your-backend). `distinct_id` may be left out then. An app's event is its signed-in user's: one that names `user_id` is refused (`400 invalid_user_id`).

The headers say what the server cannot tell from the body:

| Header | Effect |
|---|---|
| `idempotency-key` | The same key sent again within two minutes is not kept twice. Send one per event, and send it again with a retry. |
| `x-platform` | `web`, `ios`, `android` or `macos` (a Mac app), kept with the event: a read of one platform (`platform=web`) finds it. `pb.analytics` sends `web`. |
| `x-palbase-client-version` | Your app's version, kept with the event. |
| `x-os-version` | The operating system's version. |
| `x-palbase-installation` | The install it came from (`pb.installation.id`): the platform's events about the install — a push that reached it while no one was signed in — are its person's. Sent only with `analytics` granted. |

## What comes back

A call is answered once what it sent is kept: on the platform's stream, written to the store within seconds, even while the store restarts. So a `202` means the event will be there.

| Status | When |
|---|---|
| `202` | Kept. A batch answers it when every event was kept. |
| `207` | A batch with some events refused: `{ accepted, rejected: [{ index, error, error_description }] }`. The rest were kept. |
| `400` | The body does not fit the rules above. A batch none of whose events was kept answers its first refusal. |
| `413` | Over the size limits. |
| `429` | Over what the project may send per second, all kinds together. `Retry-After` says when. |
| `503` | Not kept: send again with the same `idempotency-key`. |

What an app sends is counted against its own budget, per project per second, not against the requests the rest of the project's calls may make.

## Consent

Analytics follows what the person allowed, kept by `pb.consent`: events, page views, `identify` and person properties go only with `analytics` granted; web vitals and request timings with `performance`, and without the person's id unless `analytics` is granted too. A key with neither the person's choice nor a starting value collects nothing. Every call that carries the person's data says the install it came from, `X-Palbase-Installation`. See [Consent](https://palbase.studio/docs/web/consent) for the keys, the starting values and a consent screen.

A user's analytics go when the user is deleted — everything under any id they went by, and the install's events from while no one was signed in. The project's analytics settings (`PUT /analytics/settings`, with the secret key) say how long events are kept: 90 days unless changed.

## People

The anonymous id an app had before its person signed up is that person once `identify` names it: their events before and after are one person's in funnels, retention and their timeline. Properties are set of a person with `POST /analytics/people` (`{ set?, set_once?, unset?, add? }`; the client's `pb.analytics.people.set`, `setOnce`, `unset` and `add`): a signed-in user's are theirs, an anonymous visitor's are their anonymous id's. Where an install came from (`$initial_utm_source`, `$initial_referrer` …) is set once of the person who installed.

The project's server reads them with the secret key: `GET /analytics/people` lists the window's people, most recently seen first, each once whatever ids they went by, with the events they sent in it ([Reading analytics](https://palbase.studio/docs/analytics/reading#people-the-catalog-and-audiences)); `GET /analytics/people?query=…` finds a person by any id they went by or an email set of them (`$email`, or `email`) and answers that email with each person found, `GET /analytics/people/{person_id}` is their profile — with where they were last ([Where a person is](#where-a-person-is)) — and `GET /analytics/people/{person_id}/events` their timeline, newest first — what their apps sent, what their backend sent, and what Palbase did for them (a purchase, a push that reached their phone, a consent changed). `GET /analytics/catalog` lists every event a timeline can hold: Palbase's, with their fields, and the app's own as they arrived; `PUT /analytics/catalog/{name}` describes or hides one. Studio's **People** and **Event catalog** screens show the same.

An email set of a person is what an app or your server said of them, and no one checked it. A person who is one of your users has an account, and their address is the account's: the person's id is the user's, so `GET /admin/users/{person_id}` reads it, and `GET /admin/users?email=…` finds the account an address is ([Users](https://palbase.studio/docs/auth/users)). Studio's People lists the period's people with their account — its address and whether it is verified — read from auth as you look (one `GET /admin/users?ids=…` for a page), and finds a person by their account's address too; someone who never signed in has no account. Studio's Events shows each of the latest events with its person, their account, the device and the app's version.

## Where a person is

Each event is given the place of the address it came from — the user's own, because the browser sends it to the project directly: its `country` (ISO 3166-1 alpha-2), its `region` (a province or state, by its English name) and its `city` (a city or district). A person's profile says where their newest event that had a place came from; a summary breaks down by each of the three; an audience can pick people by them. Places come from DB-IP's IP to City Lite database: IP geolocation by [DB-IP](https://db-ip.com), CC BY 4.0. An address says where its network is, not the device: a phone on mobile data is often placed in its carrier's city.

## Audiences

An audience is the people a rule picks, among those behind the project's events. Its members are worked out when it is made or changed, then every minute, and each person who enters or leaves it from then on is told: `audience.entered` and `audience.exited` (`{ audience_id, audience_name, person_id, user_id }`) go into their timeline, to your webhook and to your backend's `@On` handlers. Its first members are not told they entered — the rule came to them, they did nothing — and neither is anyone when it is deleted. A push can go to an audience's members ([Notifications](https://palbase.studio/docs/backend/notifications#to-an-audience)).

The secret key's calls:

| Call | What it does |
|---|---|
| `POST /analytics/audiences` | Makes one: `{ name, description?, rule }`. A project keeps 100 at most. |
| `POST /analytics/audiences/preview` | Who a rule would pick now, without keeping it: how many, and the first twenty. A rule that takes longer than 20 seconds to work out answers `422 preview_too_slow`. |
| `GET /analytics/audiences`, `GET /analytics/audiences/{id}` | Each audience with its rule, how many are in it, when it was last worked out, and `state`: `ready`, or `pending` while a rule made or changed is worked out. |
| `PATCH /analytics/audiences/{id}` | Changes its name, description or rule. A changed rule is worked out anew, and, like a new one, tells no one at once. |
| `GET /analytics/audiences/{id}/members` | A page of its members: each one's person id, the user they signed in as, and the installs their events came from. |
| `GET /analytics/audiences/{id}/changes` | How its size moved in the last `window_seconds` (7 days unless said): how many entered, how many left, and `net`, counted from the window's start or the rule's last change, whichever is later (`since`, `rule_changed`). |
| `DELETE /analytics/audiences/{id}` | Deletes it and its members. |

A rule is one to twenty conditions, every one of which holds (`match: "all"`, unless said) or at least one (`"any"`):

```json
{
  "match": "all",
  "conditions": [
    { "type": "event", "event": "purchase", "did": false, "within": { "amount": 7, "unit": "days" } },
    { "type": "event", "event": "app_opened", "did": true, "at_least": 3, "within": { "amount": 30, "unit": "days" } },
    { "type": "property", "key": "tier", "op": "not_in", "value": ["gold", "silver"] },
    { "type": "place", "field": "city", "op": "in", "value": ["Istanbul", "Kadıköy"] },
    { "type": "platform", "op": "eq", "value": "ios" },
    { "type": "plan", "op": "not_in", "value": ["pro/monthly", "pro/annual"] },
    { "type": "language", "op": "eq", "value": "tr" },
    { "type": "push", "value": true }
  ]
}
```

| Condition | Picks a person who… |
|---|---|
| `event` | did (`did: true`) an event `at_least`, `at_most` or `exactly` so many times (at least once unless said; `at_most` counts the ones who never did it too), or did not (`did: false`), in the last `within`: `amount` `minutes`, `hours` or `days`, a year at most. The event is an app's own or one of Palbase's (`billing.purchase.completed`, `notification.opened` …). |
| `property` | has a property: `eq`, `neq`, `in` or `not_in` a list of up to 50, `gt`, `gte`, `lt`, `lte` (numbers), `contains` (text, any case), `set`, `not_set`. |
| `place` | was last in a `country`, `region` or `city`: `eq`, `neq`, or `in` or `not_in` a list of up to 50. |
| `platform` | last sent from `ios`, `android`, `web` or `macos` (a Mac app): `eq`, `neq`, `in` or `not_in`. |
| `plan` | holds a plan of the catalog by a live subscription (a trial, paid, in grace or being charged again), as billing knows it, or PalPay for a plan sold through it: `eq`, `neq`, `in` or `not_in` a plan as its product and its key (`pro/monthly`: a plan's key is its product's own). A person with two subscriptions holds both plans; a trial or a paid one past its end holds none, a paused one none. Both keep analytics in step, so a plan bought before you made the audience counts too. A store's test purchases count (a tester's sandbox Pro is a plan), so an audience with a `plan` condition is never trusted: no journey gives on it. |
| `language` | speaks a language, by what their app last said (the SDK sends `$locale` with each event: on iOS the language the app shows itself in, with the region; on Android the one the person set for the app, else the device's; on the web the browser's) or, for a signed-in person whose app said none, their newest push device's: `eq`, `neq`, `in` or `not_in` an ISO 639 code (`tr`, `en`). |
| `push` | can be reached by push (`value: true`) as an audience's push goes: a device of a signed-in person's, or, for someone who never signed in, a device of an install of theirs no one is signed in on — registered, not removed, and its notifications not turned off as far as the SDK says. A VoIP token takes calls alone and counts for nothing here. `false` picks the ones none reaches. |

`neq` and `not_in` hold for a person the value is not known of, as not `eq` and not `in`. A user who is deleted leaves every audience and never comes back to one. Studio's **Analytics › Audiences** screen builds a rule a condition at a time, previews it, and lists each audience's people.

## From the CLI

The secret key's reads and the analytics settings are also commands of the CLI, for the environment it is pointed at (`-E <env>`):

```sh
palbase analytics:summary --window 7d
palbase analytics:events --name checkout_started --window 24h --limit 20
palbase analytics:people ada@example.com
palbase analytics:settings:set retention_days=30
```

| Command | What it does |
|---|---|
| [`palbase analytics:summary`](https://palbase.studio/docs/cli/reference#palbase-analyticssummary) | What analytics counted over a window (`30m`, `24h`, `7d`): events, users, sessions, the top events. |
| [`palbase analytics:events`](https://palbase.studio/docs/cli/reference#palbase-analyticsevents) | The events recorded, newest first: by name, by user (their distinct id), over a window; each with its person, device and what sent it, 500 at a time by the cursor (`--cursor`). |
| [`palbase analytics:people`](https://palbase.studio/docs/cli/reference#palbase-analyticspeople) | The window's people, most recently seen first, with their accounts; or one person by an id they went by or their account's address (never by an address an app only set of them): their ids, account, last device and newest events. |
| [`palbase analytics:settings:get`](https://palbase.studio/docs/cli/reference#palbase-analyticssettingsget), [`palbase analytics:settings:set`](https://palbase.studio/docs/cli/reference#palbase-analyticssettingsset) | How long events are kept (`retention_days`), the share of performance samples kept (`perf_sample_pct`), whether bodies are kept (`console_bodies`). A shorter retention removes what is older within minutes. |

## Related

- [Overview](https://palbase.studio/docs/web/overview) — the client's options, and calling the project from a browser
- [Consent](https://palbase.studio/docs/web/consent) — the keys analytics follows
- [Auth](https://palbase.studio/docs/web/auth) — the session whose token makes events the user's
- [Reading analytics](https://palbase.studio/docs/analytics/reading) — summaries, breakdowns, funnels and retention, in Studio and through the API
- [Server SDK](https://palbase.studio/docs/server/overview) — reading summaries, events and funnels with the secret key
