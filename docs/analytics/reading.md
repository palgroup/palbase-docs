> The full documentation index: https://palbase.studio/llms.txt

# Reading Analytics

What a project's analytics kept is read in two places: Studio's **Analytics** screens, for the people of the organization, and the analytics module's read calls, with the project's secret key, for a server, a report or an agent. Both read the same rows, and neither reads past the project's retention ([How long it is kept](https://palbase.studio/docs/analytics/overview#how-long-it-is-kept)).

## In Studio

Each screen reads the environment it is opened in, over the period chosen at its top: the last 24 hours, 7, 30 or 90 days.

| Screen | What it shows |
|---|---|
| **Analytics** | The period's events, people, page views and events per person, its activity over time, then its most viewed pages and where their views came from, its most recorded events, its events by platform, OS version and app version, and by country |
| **Events** | How often the events you choose were recorded, hour by hour or day by day, and the latest events as they arrive, each with its person, session, time and properties |
| **People** | A person found by any id they went by or their email: every id, their account as auth holds it, what they allowed, their properties and their whole timeline |
| **Audiences** | The people a rule picks, built a condition at a time, previewed before it is kept ([Audiences](https://palbase.studio/docs/web/analytics#audiences)) |
| **Event catalog** | Every event a timeline can hold: the platform's with their fields, and those your apps and backend sent in the last 30 days, each with a description your team writes |
| **Funnels** | Events in order, and how many people get from the first to the last within the time to convert, and where they leave |
| **Retention** | People by when they first did one event, and how many came back to do another, period by period |
| **Network** | Every request your apps and backend reported ([Performance](https://palbase.studio/docs/analytics/performance#requests)) |
| **Debug history** | What a device logged and sent before something went wrong ([Performance](https://palbase.studio/docs/analytics/performance#debug-history)) |

A member of the organization reads every screen; changing an audience or the catalog's descriptions is an admin's ([Organizations](https://palbase.studio/docs/getting-started/organizations#roles)).

## From a server

```ts
// server/weekly-report.ts
import { createServer } from "palbase/server";

const palbase = createServer({ url: process.env.PALBASE_URL!, secretKey: process.env.PALBASE_SECRET_KEY! });
const WEEK = 7 * 24 * 3600;

const summary = await palbase.analytics.getSummary({ query: { window_seconds: WEEK } });
console.log(`${summary.data.total} events by ${summary.data.unique_users} people in ${summary.data.unique_sessions} sessions`);
for (const e of summary.data.events.slice(0, 5)) console.log(e.name, e.count);

const countries = await palbase.analytics.getEventBreakdown({ query: { by: "country", event: "purchase", window_seconds: WEEK, limit: 5 } });
for (const row of countries.data.rows) console.log(row.value || "unknown", row.events, row.users);

const funnel = await palbase.analytics.runFunnel({
  body: { steps: ["signup_started", "signup_completed", "checkout_started"], window_seconds: WEEK, conversion_window_seconds: 24 * 3600 },
});
for (const step of funnel.data.steps) console.log(step.step, step.name, step.users, step.conversion_rate);

const retention = await palbase.analytics.runRetention({
  body: { first_event: "signup_completed", return_event: "app_opened", period: "week", periods: 8, window_seconds: 8 * WEEK },
});
for (const row of retention.data.rows) console.log(row.cohort_start, row.cohort_size, row.returns);
```

In a `palbase/backend` app the same calls are `Palbase.analytics`. A publishable key is refused every read (`403`): an app sends, and only the project's server reads.

Every read takes `window_seconds`, how far back to look: an hour unless said, 400 days at most, and never past the project's retention. The answers that page say `next_cursor`, which the next call passes as `cursor`; the last page has none.

The summary, the event timeline and breakdown, the samples and their timeline, funnels and retention also take `until`, where the window ends (RFC 3339, now unless said; the window is `window_seconds` before it), and `platform`, what one platform sent: `ios`, `android`, `web`, `macos`, or `server` for what the platform's own modules sent (a delivery, a purchase); your own server's events carry the `X-Platform` it sends. An `until` after now is now. To compare with the period before, ask again with `until` at the window's start: a count of people or a percentile cannot be taken from two windows' difference.

### Summary

`GET /analytics/summary` (`getSummary`): the window's events — `total`, by how many people (`unique_users`: the ids a person went by are one of them), in how many sessions (`unique_sessions`: the distinct `session_id`s of the events that named one; an event sent with none, as a server's or an identify, is no session) — and its 50 most frequent names with their `count`. `window_seconds` in the answer is the window read, after the retention bounded it.

### Events

| Call | HTTP | Answers |
|---|---|---|
| `listEvents` | `GET /analytics/events` | A page of the window's events, newest first, each with its `event_id`, `name`, `distinct_id`, `session_id`, `timestamp` (corrected for the device's clock) and `properties`; what sent it (`source`: `app`, `server` or `platform`) and the install it came from (`installation_id`); what the app said of itself (`platform`, `app_version`, `os_version`); where it came from (`country`, `region`, `city`); and whose it is (`person_id`: the user an anonymous id was identified as, or the id itself). `distinct_id` and `session_id` are always there, empty when the event had none; any other field the event did not have is left out. `name`, `distinct_id` and `session_id` narrow it; `limit` is 100 unless said, 500 at most |
| `getEventTimeline` | `GET /analytics/events/timeline` | The window's events bucket by bucket, oldest first: `events` and `users` in each, `bucket_ms` its start (unix milliseconds, UTC). `bucket` is `hour` or `day`: hours for two days or less, days beyond, unless said; `name` narrows it to one event. A bucket with no event is not a row |
| `listEventNames` | `GET /analytics/event-names` | Every name the window's events had, 1,000 at most |

### Breakdown

`GET /analytics/breakdown` (`getEventBreakdown`) splits the window's events by one dimension, the most frequent value first: for each `value`, how many `events` had it and how many people sent them (`users`).

| `by` | Splits by |
|---|---|
| `platform`, `app_version`, `os_version` | What the app said of itself |
| `country`, `region`, `city` | Where the event came from: an ISO 3166-1 alpha-2 country, a province or state, a city or district |
| `event` | The event's name |
| `property:<key>` | One of the events' properties: letters, digits and `_ . $ -`, 64 at most |

An absent or empty value is `""`; a property that is not a string is its JSON (a number, `true`, an array). `event` narrows it to one event; `limit` is 10 unless said, 100 at most.

### Funnels

`POST /analytics/funnel` (`runFunnel`) counts how many people took each step, in order, each within `conversion_window_seconds` of their first step.

| Field | What it says | Default |
|---|---|---|
| `steps` | 2 to 10 steps, in order: an event's name, or a step (below) | — |
| `window_seconds` | How far back the first step may be | an hour |
| `until`, `platform` | Where the window ends, and one platform's events | now, every platform |
| `conversion_window_seconds` | How long after the first step the last may be | an hour |
| `strict_order` | Any other of the funnel's events between two steps ends the way | `false` |
| `breakdown_by` | `platform`, `country`, `app_version` or `os_version`: the people counted by it too | — |
| `previous` | The funnel over the period before as well | `false` |

A step is `{ "event": "paywall_viewed", "label": "Saw the paywall", "first_time": true, "property": "paywall", "values": ["onboarding"] }`: its event; what a screen calls it; `first_time` counts only the first of that event a person ever sent (of what the project keeps), so a "first open" step is new people's; `property` with 1 to 20 `values` counts the event only when that property is one of them (a text as its words, a number or yes/no as JSON writes it: `"3"`, `"true"`). Each step is an event after the one before it (a later millisecond): a funnel of `purchase` twice counts the people who bought twice. A blank step is none. Events no one's — an install's, before anyone signed in on it — are no one's funnel.

Each step answers its place (`step`, from 1), its `name` and `label`, the `users` who reached it, its `conversion_rate` (its share of the first step's), its `step_conversion` (of the step before's) and `median_seconds`, how long its people took from the step before. `median_seconds_total` is how long the people who took every step took from the first to the last; `since` and `until` say the window read. With `breakdown_by`, `breakdown.groups` are the 20 values most people entered under, each person counted under the first value their funnel's events said (a person who began on the web and went on on their phone is the web's), and `more` says there were others. A person with more than 1,000 of the funnel's events in the window is counted, not timed. With `previous`, `previous` is the period as long as the window that ends where it begins, within what the project keeps (none when the window began where the retention does): its `users` at each step and its `conversion_rate`. A person's anonymous events count with their signed-in ones once an identify joined them. A funnel that cannot be worked out in 20 seconds is `422 funnel_too_slow`: a shorter window works it out. A project has at most two funnels and retention tables worked out at once; one more is `429 too_many_reads`, and `Retry-After` says when to ask again.

A project keeps up to 100 funnels by name: `POST /analytics/funnels` (`createFunnel`) saves `name`, `steps`, `conversion_window_seconds` (seven days unless said) and `strict_order`; `GET /analytics/funnels` lists them by name; `GET`, `PATCH` (each field named; the steps replaced whole) and `DELETE /analytics/funnels/{id}` read, change and delete one; `POST /analytics/funnels/{id}/run` (`runSavedFunnel`) works it out over the window its body names — `window_seconds`, `until`, `platform`, `breakdown_by`, `previous` — and answers as `runFunnel` does. Studio's **Funnels** screen keeps the same ones.

### Retention

`POST /analytics/retention` (`runRetention`) puts people in a cohort by the period in which they first did `first_event`, and counts how many of them did `return_event` in each period after.

| Field | What it says | Default |
|---|---|---|
| `first_event` | The event that puts a person in a cohort | — |
| `return_event` | The event that counts as coming back | — |
| `period` | `day`, `week` or `month` | `week` |
| `periods` | Periods followed after the cohort, 1 to 31 | 8 |
| `window_seconds` | How far back the cohorts start | 30 days |
| `until`, `platform` | Where the window ends, and one platform's events | now, every platform |
| `first_time` | Each cohort is the people new in its period: whose first `first_event` ever, of what the project keeps, was in it. Without it, a cohort is the people whose first `first_event` in the window was, so someone back after a month starts a cohort too | `false` |

The answer's `rows` are the cohorts, newest first: `cohort_start`, `cohort_size`, and `returns`, where `returns[0]` is the cohort's size and `returns[k]` the people back `k` periods later. `observable` says how many of the periods after have fully passed: a period still under way is not counted, so a young cohort's later columns are not zeros but not yet.

### People, the catalog and audiences

`GET /analytics/people` with no `query` lists the window's people (`window_seconds`, seven days unless said), most recently seen first, each once whatever ids they went by, with their `last_seen`, the `events` they sent in the window, what the app said of itself in their newest event that said it (`platform`, `app_version`) and their `first_seen` (their first event the project still keeps); `limit` is 50 unless said, 100 at most, `next_cursor` asks for the next page, and the first page's `total` is how many people the window saw. The list is who an app or your server sent an event for: someone known only by a property set of them, or by what the platform did for them, is found by a search and has a profile, but is not listed. A window too large to list in 20 seconds is `422 list_too_slow`: a shorter one lists. With a `query`, it, `GET /analytics/people/{person_id}` and `GET /analytics/people/{person_id}/events` find a person — by any id they went by, or by the email that stands of them (an address changed or taken back finds no one) — read what is known of them and their timeline; a person's id goes in the path escaped whole, as `encodeURIComponent` writes it. A person's `email` there is what was set of them, unchecked; their account's own address is auth's (`GET /admin/users/{person_id}`, `GET /admin/users?email=…`, and a page of people's accounts at once with `GET /admin/users?ids=…`); what they have bought and paid is billing's (`GET /billing/customers/standing?ids=…`, [Customers](https://palbase.studio/docs/billing/customers#where-customers-stand)); `GET /analytics/catalog` lists the events a timeline can hold — with who sent most of each in the window (`sent_by`: app, server or platform) and, of each property, a value it had and the share of the newest events of its name that carried it (`example`, `filled`); the audience calls make and read audiences. See [Web Analytics](https://palbase.studio/docs/web/analytics#people).

## From the CLI

```sh
palbase analytics:summary --window 7d
palbase analytics:events --name purchase --window 24h --limit 20
palbase analytics:events --user 3f2c9a1e-…    # one person's, newest first
palbase analytics:people --window 7d           # the window's people, with their accounts
palbase analytics:people ada@example.com       # one person: by any id they went by, or their account's address
```

`--window` takes `30m`, `24h`, `7d`; every command reads the environment chosen with `palbase use` or `-E` ([CLI reference](https://palbase.studio/docs/cli/reference#analytics)). `analytics:events` shows each event's person, device (platform, app version, OS) and what sent it, reads 500 at a time up to `--limit`, and says the cursor to read on from (`--cursor`). `analytics:people` with no id lists the window's people as `GET /analytics/people` does, each with their account from one read of auth (one auth could not read says "not read", not "no account"). With an id it opens the person who went by it; with an address, the person of the account whose address it is, as auth says — someone an app only set that address of is listed beside, marked as the app's unchecked word, never opened as them. Either way: their ids and installs, account, last device and place, and newest events; no one found exits 1.

## Errors

| Status | When |
|---|---|
| `400` | A field breaks its rule: a funnel of one step, a step's event that is no event's name, a label past 100 characters, a `by` that is not one of the dimensions, a `platform` not one of the five, an `until` past the retention, a `periods` past 31 |
| `404` | No saved funnel of that id (`funnel_not_found`) |
| `409` | A saved funnel of that name already (`funnel_exists`), or the project's 100 (`too_many_funnels`) |
| `422` | A funnel that cannot be worked out in 20 seconds (`funnel_too_slow`) |
| `403` | Not the project's secret key |
| `413` | A funnel's request past 256 KiB |
| `429` | Over the project's requests per second, or two funnels and retention tables of the project already being worked out (`too_many_reads`); `Retry-After` says when |
| `503` | The read could not be answered now; asking again is safe |

## Related

- [Analytics](https://palbase.studio/docs/analytics/overview) — what is kept, whose it is, and for how long
- [Performance](https://palbase.studio/docs/analytics/performance) — timings, requests and debug history
- [Web Analytics](https://palbase.studio/docs/web/analytics) — sending, people and audiences
- [Server SDK Overview](https://palbase.studio/docs/server/overview) — calls, refusals, retries and paging
