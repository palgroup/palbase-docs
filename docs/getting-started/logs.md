> The full documentation index: https://palbase.studio/llms.txt

# Logs

Studio's **Logs** page lists what happened in an environment, newest first, one category at a time:

| Category | A line is | Its source | Its level |
|---|---|---|---|
| **Requests** | A request to the environment's address, whichever module it went to, or to one of its machines' addresses, as the platform answered it — refused ones too | The module: `auth`, `storage`, `realtime`, `flags`, `notify`, `analytics`, `secrets`, `machines` (databases included), `stores`, `ai`, `messaging`, `calls`, `payments`, `billing`, `commerce`, `campaigns`, `journeys`, `workspaces`, or `other` for a path no module answers; the machine's name for a request to a machine | Info below 400, warn a 4xx, error a 5xx or no answer at all |
| **Auth** | An event of auth's audit trail: a sign-in, a sign-up, a password or session change | The event, such as `auth.login.success` | Warn a failure |
| **Notifications** | An email, SMS, WhatsApp message or push sent, and what became of it | The channel | Error one that did not arrive (failed, bounced, rejected, expired) |
| **Machines** | What a machine wrote, its migration runs included ([Builds, Logs & Rollback](https://palbase.studio/docs/machines/builds#logs)) | The machine | The level the line says of itself |
| **Builds** | A build of a machine's commit | The machine | Error a failed build, warn a cancelled one |

Each category is narrowed by text, by source and by level, over the last 15 minutes up to the last 7 days. **Live** reads again every 5 seconds; **Paused** holds the list still while you read it. A line opens whole, each of its fields with a copy button. The address of the page carries the category and the filters, so a view can be shared.

## Request lines

A request line holds metadata about the request, and nothing of its body or headers:

| Field | |
|---|---|
| `ts` | When the request arrived |
| `module` | The module it went to; empty for a request to a machine |
| `machine` | The machine it went to (its name), for a request to one of the project's machines |
| `method`, `path` | The path **without its query**: a signed URL's signature and a token travel in the query, so it is never kept. Past 2,048 bytes it is cut. A request to `messaging` keeps its route instead, `/messaging/conversations/:id/messages`, so that no line says who talks to whom or who blocked whom: find one by its `request_id` or its user. A failed transfer of a file that a module keeps for itself does the same |
| `endpoint` | The route the path is: what reads as an id — a number, a uuid, a user's id, an email, a token — is `:id`, so `/v1/orders/8812` and `/v1/orders/8813` are one endpoint, `/v1/orders/:id` |
| `status` | What the client was answered; `0` when it got no answer |
| `duration_ms` | Until the last byte of the answer was sent |
| `client_ip`, `user_agent` | Who asked: the client's IP address as received by the platform, and its user agent (its first 512 bytes) |
| `platform`, `app_version` | What the client said it is: `ios`, `android`, `web` or `macos` as the Palbase SDK says it on every request, or `web` for any browser's request; and the app's version the SDK sends. The client's word, shown as such; absent when it said nothing (an app built with an SDK older than the one that sends them) |
| `user_id` | The user the platform verified the request was sent for: the signed-in user of a module's request, and — for a request to a machine — the user whose Palbase access token of this environment the request carried (with its device's proof, when the token is bound to the device). The platform never holds a request to a machine to find out: a token's first request is named once auth has answered for it, its next ones are. Absent when none. A machine's program still decides who may do what |
| `request_id` | The `X-Request-Id` the client was answered with — the one to quote when asking about a request |
| `flags` | Present when the request ended before a module answered (for example: rejected by auth or rate limits, unmatched path, upstream unreachable or timed out, or client disconnected) |

Not its other headers, not its body. A line is kept **7 days** and deleted within a day after; a user's lines go when the user is deleted; only the project it was made for reads it.

A machine's path is kept as the request named it, without its query, as any HTTP log keeps it: your backend's paths are yours to shape, so keep a secret — a reset token, an invitation code — in the query or the body, never in the path. Under extreme request floods, request logging is rate-capped per project so high-volume traffic on one project does not affect logging for others.

From a server, `GET /analytics/requests` with the project's secret key answers the same lines, newest first:

| Query | |
|---|---|
| `window_seconds` | How long a window, 1 to 604,800 (a week); an hour when left out |
| `until` | Where the window ends (RFC 3339); now when left out |
| `module` | One module's requests only |
| `machine` | One machine's requests only (its name) |
| `platform` | Only what clients of one platform sent: `ios`, `android`, `web`, `macos` |
| `method` | One method's requests only (`GET`, `POST`, …) |
| `status_class` | `2xx`, `3xx`, `4xx` or `5xx` |
| `duration_min_ms` | Only requests that took at least this long |
| `level` | `info`, `warn`, `error`, one or more, comma-separated |
| `user_id` | One verified user's requests only |
| `q` | Text found in the path or the user agent, or a request id, a client address or a user, exactly |
| `limit` | How many lines at most, 1 to 500 (100 by default) |
| `cursor` | The `next_cursor` of the page before; absent on the last page |

```ts
// scripts/errors.ts
type RequestLine = { ts: string; module: string; method: string; path: string; status: number; request_id: string };

const res = await fetch(`${process.env.PALBASE_URL}/analytics/requests?window_seconds=600&level=error`, {
  headers: { apikey: process.env.PALBASE_SECRET_KEY! },
});
const { requests } = (await res.json()) as { requests: RequestLine[]; next_cursor?: string };

for (const r of requests) console.log(r.ts, r.status, r.module, r.method, r.path, r.request_id);
```

A secret key never goes in a browser: a call that carries one from a web page is refused (`401 secret_key_in_browser`).

## The requests summed and over time

`GET /analytics/requests/summary` takes the same filters (not `limit` or `cursor`) and counts the whole window, as Studio's **Requests** heads its list: `total` and `per_minute`, the counts by status class, `p50_duration_ms` and `p95_duration_ms`, `server_error_count` and `server_error_rate` (the 5xx share, 0 to 1), `server_error_endpoints` (how many endpoints the 5xx answers fell on) with `server_error_endpoint` (the one most did), and `slowest_endpoint` (the longest p95). An endpoint names its `module` or `machine`, its `method` and `endpoint`, its `requests`, `server_errors` and `p95_duration_ms`.

`GET /analytics/requests/timeline` takes the same filters and answers the window bucket by bucket, oldest first: minute by minute for six hours or less, hour by hour beyond, or the `bucket` you name (`minute`, `hour`, `day`). Each row has its start (`hour_ms`, unix milliseconds), its `requests` by status class, and its `p50_duration_ms` and `p95_duration_ms`; a bucket with no request is not a row.

```ts
// scripts/slowest.ts
type Endpoint = { module: string; machine?: string; method: string; endpoint: string; requests: number; p95_duration_ms: number };
type Summary = { total: number; per_minute: number; p95_duration_ms: number; server_error_rate: number; slowest_endpoint?: Endpoint };

const res = await fetch(`${process.env.PALBASE_URL}/analytics/requests/summary?window_seconds=900`, {
  headers: { apikey: process.env.PALBASE_SECRET_KEY! },
});
const sum = (await res.json()) as Summary;
const slowest = sum.slowest_endpoint;

console.log(`${sum.per_minute}/min, p95 ${sum.p95_duration_ms} ms, 5xx ${(sum.server_error_rate * 100).toFixed(2)}%`);
if (slowest) console.log(`slowest: ${slowest.method} ${slowest.endpoint} (${slowest.machine ?? slowest.module}) p95 ${slowest.p95_duration_ms} ms`);
```

## How many errors and warnings, source by source

Studio's **Logs** says above each source how many lines its window holds and how many of them are errors and warnings. Each source is counted by the module that keeps it, over the window you give (`since` and `until`, RFC 3339; the hour before `until`, and now, unless you say):

| Source | Read | What it counts |
|---|---|---|
| Requests | `GET /analytics/requests/summary` | Every request (`total`); a 5xx or no answer an error (`server_error_count`), a 4xx a warning (`client_error_count`) |
| Machines | `GET /machines/{name}/logs/counts` | A machine's lines (`lines`), and those whose JSON says it is an error or a warning (`errors`, `warnings`): its `level` as a word — `warning` is a warning; `err`, `fatal`, `panic`, `critical`, `crit`, `alert` and `emerg` are errors — or pino's number (40, 50, 60). A line that is not JSON says no level. A week back at most |
| Builds | `GET /machines/{name}/builds/counts` | A machine's builds begun in the window, by state (`states`): a `failed` one an error, a `cancelled` one a warning |
| Auth | `GET /admin/audit/counts` | The audit trail's events by result (`results`): a `failure` a warning. Nothing of the events' content |
| Notifications | `GET /notify/messages/counts` | The messages the list's filters let through (`channel`, `status`, `category`, …; the window is `created_after` and `created_before`), by status (`statuses`): one that did not reach its recipient (`failed`, `bounced`, `undelivered`, `expired`, `rejected`, `complained`) an error |
