> The full documentation index: https://palbase.studio/llms.txt

# Machines

A **machine** is your own code running on Palbase: a small sandboxed computer that runs one image of your project's, built from the code you send it or from a branch of a GitHub repository, and answers HTTPS at an address of its own. A [`palbase/backend`](https://palbase.studio/docs/backend/overview) app is the usual thing to run on one, but a machine runs whatever its build makes — a Next.js site, a Go service, a worker that only serves a health check.

Code reaches it one of two ways. [`palbase deploy`](https://palbase.studio/docs/machines/builds#sent-from-your-computer), in the code's directory, sends it from your computer and opens the machine the first time. Or you [connect GitHub](https://palbase.studio/docs/machines/github), give the machine a repository, a branch and a directory, and **a push to that branch is the deploy**. Either way it is built, rolled out beside the version that serves, and only then takes traffic. See [Builds, Logs & Rollback](https://palbase.studio/docs/machines/builds).

In Studio, machines live under **Cloud › Machines**: the project's, every environment's in one list. Everything Studio does there is the machines module's API, which takes the project's secret key — every step on these pages names the call beside the click.

## What a machine is

| | |
|---|---|
| Name | Lowercase letters, digits and dashes, starting with a letter, 32 characters at most. `backend` when left out. Not `github`, `network` or `sizes`, which are the API's own paths. |
| Source | The code last sent with `palbase deploy`, or a repository, a branch and a directory of it ([Connecting GitHub](https://palbase.studio/docs/machines/github)) |
| Size | How much CPU and memory it has, and whether it sleeps (below) |
| Port | The TCP port it listens on, `8080` unless you say otherwise. It also finds it in `PORT`. |
| Copies | How many copies run while it is awake, 1 to 100 — one on Free |
| Health check | A path that answers 2xx while it serves |
| Environment | Variables of your own, and the project secret set it starts with |
| Database | One of the project's [databases](https://palbase.studio/docs/machines/databases), or none |

A machine's name is the project's alone: no two machines of a project, in whatever environments, share one. Deleting a machine frees its name at once.

## The project's machines, and the environment each is bound to

A project's machines, [databases](https://palbase.studio/docs/machines/databases) and [sites](https://palbase.studio/docs/machines/hosting) are the **project's**; an environment is where settings live — its secrets, its modules, its apps. Each machine is **bound to one environment**: it starts with that environment's secrets and settings, its key acts as that environment's, and its address names that environment's ref. Three machines from three repositories may be bound to three environments of one project, or all to production.

- **One list.** Studio's project **Cloud** pages (Machines, Sites, Databases: the project's, with no environment to pick), `palbase machines:list`, an organization's token and an account token list every environment's machines you are a member of, each with the environment it is bound to (the **Environment** column, `env` in the CLI, `environment` in the API). The same holds for `databases:list` and `hosting:sites:list`. `palbase … -E <env>`, and `?environment=<ref>` in the API, show one environment's alone.
- **Read from any address, changed at its own.** A read that names a machine (`GET /machines/<name>/…`) is answered in the environment it is bound to, from whichever of the project's environments it was sent to — held to the caller's role **in that environment**. A change is made at the address of the environment it is bound to, where a change to production is confirmed and kept in that environment's audit; through the API, sent elsewhere, it is refused with `409 bound_to_environment`, naming the environment. Studio and the CLI send it there themselves: `palbase machines:update api --size standard-1x` needs no `-E`, and a change to a machine bound to production is confirmed as production's.
- **An environment's own credentials.** An environment's token, and an environment's secret key, reach what is bound to their environment alone: a machine of another environment is not found with them.
- **A new one** is bound to the environment you choose, and is made at its address. In the CLI: the one `-E` names, else the one chosen for the directory (`palbase use`), else you are asked (a script without either is refused). In Studio: the **Environment** of the new machine's, site's or database's sheet, asked each time; a production one is said to run with production's secrets and be billed there. Its name is the project's one: `409 name_taken` when another environment holds it. When two environments hold the same name (made before names were the project's), `-E` — or the environment chosen for the directory, when it holds one — says which; with neither, the CLI refuses (`ambiguous_name`) rather than act on production's. `-E` naming an environment other than the one a machine is bound to is refused too (`bound_elsewhere`): the command acts where it is bound, and a command naming none takes the only machine of the environment `-E` or the directory says, never one bound elsewhere.

### Renaming a machine or database

Use `POST /machines/{name}/rename` or `POST /databases/{name}/rename` with a JSON body such as `{"name":"orders"}`. The response gives the new name and address. A machine accepts the `If-Match` header from its last read. If another change intervened, read the machine again before retrying.

The resource keeps its ID and environment. Database data, backups and passwords stay in place. Attached machines receive updated connection strings. A machine keeps its builds and rolls out with the new `PALBASE_MACHINE` value. Check `former_hosts` or `former_urls` for previous addresses. A rename can retain up to 64 addresses. A name or address held by another resource of the same kind in the project returns a conflict.

Use the new name immediately for management calls, including task submissions. Drain outstanding work first if a worker uses its own machine name to queue more tasks. The previous public address still serves the backend during rollout. Close open machine previews before renaming their parent, and let any environment move finish first.

### Moving to another environment

```bash
palbase machines:move api --to staging
palbase databases:move notes --to staging
palbase hosting:sites:move web --to staging
```

A machine, a database and a site each move to another environment of the project (`POST /machines/{name}/move`, `/databases/{name}/move`, `/sites/{name}/move` at its environment's address, `202` with `moving_to` until it has; meanwhile a change of it is refused with `409 machine_moving`, `database_moving` or `site_moving`, and a move to its own environment lets the move go). Each answers throughout:

- **A machine** starts in the new environment at the version it serves, with that environment's secrets and settings; what ran where it left answers until it is up there (`moved_from`, ten minutes at most), then stops. Its domains of its own move with it and answer throughout. Its pull requests' previews are closed; the next push opens them there. The database it is given stays where it is kept, given to it across environments as its app.
- **A database** keeps its data where it is — nothing is copied — and is the new environment's in a few seconds: counted and paid for there, its host naming it. The machines given it are rolled out to the new host, beside the version that serves. Its migrations are the machines' of the environment that keeps it: a machine of another environment that runs them moves to the new environment too (it moves once the database has), or the move is refused (`409 migrations_where_kept`, naming the machines). A pull request's preview database moves with nothing; one being resized, restored or archived moves once that is done (`409 database_busy`).
- **A site** has its files and releases copied to the new environment while it serves on, then is the new environment's in one step; a build of it going on is stopped and built again there. Its domains of its own move with it.

**Its old address keeps working, for good**: whatever moves answers at the address it had too — a machine's `former_urls`, a database's `former_hosts`, a site's `urls` — so an app in a store, or a server, that names it is not broken by the move. The new address is the one to use from then on. A GitHub installation it is built through is linked to the new environment when it has none. In the month a database moves, what it used until then is counted in the environment it left, and what it uses after in the new one: never twice.

A move needs the admin role in both environments, and the new environment room for what moves, as for one opened there: its machines' and databases' limits and reservations, its sites (`409 too_many_machines`, `too_many_databases`, `too_many_sites` and the like). Its domains and its sites' files are the project's count, which a move within it does not change. Its name is the project's one (`409 name_taken`), and none of its domains may be added in the new environment too (`409 domain_in_environment`). A move that cannot be made by the time it is made — no room there any more, the environment gone — is let go of, and it says why (a machine's `state_reason`, a database's and a site's `move_note`).

### Deleting an environment

Deleting an environment asks what becomes of what is bound to it. With nothing chosen and something bound, it is refused (`409 environment_has_resources`, what is bound in its data), and Studio's **Danger zone** lists it and offers both ways:

```bash
palbase envs:delete staging --delete-bound      # deleted with it
palbase envs:delete staging --move-to main      # moved first: its machines, databases and sites
```

Moved, its machines, databases and sites go to the other environment as `machines:move`, `databases:move` and `hosting:sites:move` move them — keeping their data, answering throughout, their old addresses working — and the environment is deleted once each is up where it moved (the CLI waits; Studio answers `504 machines_still_moving` past 45 seconds, and the deletion is asked again). The passwords the CLI holds for its databases go with them. What cannot be moved is said, and nothing is deleted. Deleted with it, a database it keeps that a machine of another environment is given is not deleted at all (`409 database_given_elsewhere`): take the database from that machine first, or move it. An environment its organization froze answers nothing to ask what is bound to it: it is deleted with what is bound to it (`--delete-bound`). A machine moving into the environment is not moved out of it (`409 machines_moving_in`): let its move end, or go, first.

## Its address

The machine named `backend` is the project's backend and answers at the project's own name under the app domain; any other machine answers at its name and the project's ref:

```text
https://<ref>.app.palbase.studio          the machine named backend
https://<name>-<ref>.app.palbase.studio   any other machine

<ref> is the ref of the environment the machine is bound to.
```

The `url` field of the machine (Studio shows it as **Address**, with an **Open** button) is the address to use. A request there is your customers' own: no API key is asked for and none is added. Who may call a route is the app's to decide — a `palbase/backend` app checks the caller's access token on every route that needs one ([Authentication](https://palbase.studio/docs/backend/authentication)).

What the platform answers itself, before your program sees anything:

| Answer | When | Safe to send again |
|---|---|---|
| `404 no_such_machine` | The host names no machine (deleted, or never made) | — |
| `429 quota_exceeded` | The project has used its machine time for the period; `Retry-After` says until when | at that time |
| `429 rate_limited` | The project's machines are over its requests-per-second limit; `Retry-After: 1` | yes |
| `429 too_many_connections` | As many WebSockets are open to the project's machines as its plan holds at once ([Usage & limits](https://palbase.studio/docs/getting-started/usage-and-limits#rates)); `Retry-After: 5` | yes |
| `503 machine_waking` | The machine was asleep and is still coming up; the request did not reach it; `Retry-After: 5` | yes |
| `503 machine_unavailable` | The machine could not be woken or reached; `Retry-After: 2` | yes |
| `503 machine_database_asleep` | The machine's database sleeps — its project has no paid rights now (it is on Free, at its monthly limit, or its payment account has an unpaid charge), and the database has spent its free hours or disk traffic for the month, or is of a size that is paid for — and the machine does not come up while it does; the request did not reach it; no `Retry-After`. The answer names nothing; the machine's state (`palbase machines:get`, Studio's machine page) names the database and why | not until the project has paid rights again, or the month ends |

Every request to the address is counted where it arrives, whatever program answers it: Studio's machine page draws the machine's **Requests** by status class and its **Response time** (median and p95) over the period chosen — the platform's answers above among them, as your customers saw them. Thirty days are kept; of a request, only its time, status and duration — nothing of who sent it or what it asked.

A path whose first segment is `_palbase` — `/_palbase/health`, `/_palbase/crons` — is never sent to a machine from outside. It is the platform's own way in (its health checks, its [crons and tasks](#crons-and-tasks)), and a request for it from the internet is answered `404`. A backend's contract is not asked of it: its build writes it, and the platform keeps it with the build.

## Sizes

| Size | CPU | Memory | Sleeps | On Pay as you go |
|---|---|---|---|---|
| `shared-256` | 0.2 vCPU | 256 MiB | yes | free — 750 hours a month, then $7 a month ($0.0096 an hour) |
| `starter` | 0.5 vCPU | 512 MiB | never | $16 a month |
| `standard-1x` | 1 vCPU | 2048 MiB | never | $25 a month |
| `standard-2x` | 2 vCPU | 4096 MiB | never | $85 a month |
| `standard-4x` | 4 vCPU | 8192 MiB | never | $175 a month |
| `highmem-4x` | 4 vCPU | 16384 MiB | never | $225 a month |
| `standard-8x` | 8 vCPU | 16384 MiB | never | $300 a month |
| `highmem-8x` | 8 vCPU | 32768 MiB | never | $450 a month |
| `dedicated-1x` | 1 vCPU of its own | 2048 MiB | never | $94 a month |
| `dedicated-2x` | 2 vCPU of its own | 4096 MiB | never | $182 a month |

A month is 730 hours, and a machine is billed by the second it runs, each copy counted: a `standard-1x` that ran half the month is $12.50. `palbase machines:sizes` (`GET /machines/sizes`) lists every size with its price (`price_micros_per_hour`).

A **shared** size has a fraction of a CPU as its ceiling and is **put to sleep when it is idle** — after 15 minutes without a request — and woken by the next request, which waits for it. A request that waits longer than the wake allows is answered `503 machine_waking` with `Retry-After`, and asking again is what brings the answer. A **standard** size never sleeps and bursts up to its vCPU ceiling. A **dedicated** size has dedicated whole CPUs of its own and never sleeps. Memory is never shared: a machine's memory is its own whatever its size.

`shared-512` and `shared-1024`, sizes that were paid for and slept, are retired: a machine that has one runs on as it did, billed as `starter` and `standard-1x`, and none is opened at or moved to one.

Sleeping has consequences for code: a machine that sleeps runs nothing while it sleeps. A timer, an in-memory cache or a background loop stops with it, and a request that wakes it pays the start-up. Work that must happen on a schedule is a [cron](#crons-and-tasks), and work to be done once, now or later, a [task](#crons-and-tasks): the platform wakes the machine for either.

`shared-256` is the size every project may open. The others are sizes that are paid for: open to every environment of a project on Pay as you go whose payment account is not held ([Billing](https://palbase.studio/docs/getting-started/billing)); for another, opening a machine at one, or moving one to it, is refused with `403 size_not_available`; `palbase machines:sizes` lists the sizes the environment may open now ([Usage & Limits](https://palbase.studio/docs/getting-started/usage-and-limits)).

A project opens as many machines and databases as it needs. On Free what holds them is their hours — 750 machine hours and 400 database hours a month, shared by all of them ([Usage & Limits](https://palbase.studio/docs/getting-started/usage-and-limits)) — and, against abuse alone, 50 machines and 20 databases an environment, within 3.5 vCPU and 22.5 GiB: past those one more is refused with `409 too_many_machines` or `409 too_many_databases`, and what does not fit with `409 machines_over_limit`. On Pay as you go none of it applies, and each machine may scale up to 100 copies. The platform may hold an individual project to custom safety limits if needed; a refusal then names them.

When capacity is still being provisioned for a copy, the machine reports `state_reason_kind` `no_room` ("Waiting for room" in Studio) for a few minutes while its running copies continue serving.

## Copies

A machine runs **one copy** unless you give it more (`replicas`, **Copies** in Studio, 1 to 100). More than one copy is open to a project on Pay as you go: on Free a machine runs one copy (`403 copies_not_available`), and one of a project that is Free again runs one until it pays. Multiple copies are spread across fault domains so a single failure leaves the others serving, and incoming requests are balanced across healthy copies. Rollouts and platform maintenance replace copies gradually without dropping traffic, waiting for each replacement copy to pass its health check before stopping the old one. Every copy is of the machine's size and counts as one against the project's limits and its machine time.

What a copy keeps in its own memory or on its own disk, the others do not see — a session, a counter, a cache, a rate-limit window. A machine with more than one copy keeps those where every copy reaches them: its database, or the project's [cache](https://palbase.studio/docs/backend/cache). A long-lived connection (a WebSocket) stays with the copy that took it. The machine finds its number of copies in `PALBASE_REPLICAS`.

## The health check

A machine says it is well at a **health path**: a path on its port that answers 2xx while it serves. While it starts it has its **start window** to answer there — 90 seconds unless you give it another, 10 to 300 (`start_seconds` on the machine) — and once it serves, one that stops answering is sent no request, from about 2 seconds on until it answers again. One that has not answered for about **two minutes** is started again: a health path may ask its database, and a database that is started again is back well before that, in under a minute. A program that does real work before it can serve — downloads, a data migration — is given the time it takes; a version's rollout has as much longer than its 300 seconds as its window is above 90, and a new window rolls out as a new version.

A copy started again — past its start window, after it stopped answering, or out of its memory — is said: the project gets `machine.restarted` (why, when, and the version and build it runs; [webhooks](https://palbase.studio/docs/server/webhooks)), and the build it runs says it beside its state in `palbase machines:builds` ("version 36 was started again at 2026-11-10T19:34:00Z: it did not answer 2xx at /health within 90 s of starting (its start window) and was started again").

Leave the path empty and the build says it: a directory whose `package.json` depends on `palbase/backend` is asked at `/_palbase/health`, which the framework answers `200` while it serves and `503` while it stops. Give a `palbase/backend` app a health path of its own and it is sent requests only while it answers there, but it is started again only once the framework itself has not answered for about 6 seconds: however long its database is away, the app is not restarted for it. A machine that says nowhere is asked only whether it listens on its port.

## Its environment

The platform starts every machine with these, whatever else it is given:

| Variable | What it holds |
|---|---|
| `PORT` | The port it listens on |
| `PALBASE_URL` | The project's address, `https://<ref>.palbase.studio` |
| `PALBASE_PROJECT_ID` | The project's id |
| `PALBASE_REPLICAS` | How many copies of it run |
| `PALBASE_PLATFORM_SECRET` | The key the platform signs its own calls to this machine with ([crons and tasks](#crons-and-tasks), a backend's contract) |
| `PALBASE_SECRET_KEY` | The machine's own project secret key (`machine: <name>` under **Settings › API keys & webhooks**), provided automatically by the platform |
| `PALBASE_WEBHOOK_SECRET` | The signing secret for project events delivered to the machine, provided automatically by the platform |
| `PALBASE_MACHINE` | The machine's own name: what its program puts its tasks on the queue of |
| `PALBASE_DB_URL` | Given a database: where it answers, as the application's login |
| `PALBASE_DB_CONNECTIONS` | Given a database: how many connections to it one copy may hold |

Besides those, a machine has two sources of its own:

- **Environment variables** — settings, not secrets: one `NAME=value` a line in Studio's **Edit settings**, `env` in the API. 100 variables and 64 KiB at most. `PORT` is refused there, and a name the platform sets gives way to the platform's.
- **Secrets** — the project keeps its secrets in two sets, `production` and `development`, and a machine names the set it starts with (**Secrets** in **Edit settings**: *No secrets*, *Production secrets* or *Development secrets*). Every secret of the set is in the machine's environment by its name; a name in `env` wins over the same secret. When a secret of the set changes, the machine rolls out with the new value beside the version that serves. Studio's **Environment › Variables** screen holds the set the environment's machines start with — see [Secrets](https://palbase.studio/docs/backend/secrets).

List your own required variables in `.env.example` so a build pauses at `waiting_config` instead of rolling out an app that is missing a setting ([Builds](https://palbase.studio/docs/machines/builds)).

A change of size, port, copies, environment, secrets or health path rolls out beside the version that serves; a change of source is built first and rolls out once its build is up.

## Opening one

From a terminal: `palbase deploy` in the code's directory, or `palbase machines:create` for one built from a repository.

In Studio: **Cloud › Machines › New machine**. The sheet asks for the repository (only those the connected accounts can push to), the branch, the directory, the name, the size, the port and, optionally, a database and whether this machine runs its migrations. The branch's head is built at once; the machine answers at its address once that build is up.

From a server, with the secret key, it is one call — the same module Studio calls:

```ts
// scripts/open-machine.ts
import { createServer } from "palbase/server";

const palbase = createServer({ url: process.env.PALBASE_URL!, secretKey: process.env.PALBASE_SECRET_KEY! });

const { data: machine } = await palbase.machines.createMachine({
  body: {
    name: "backend",
    size: "shared-256",
    port: 8080,
    source: { repository: "acme/notes", branch: "main", path: "server" },
    secrets: "production",
  },
});

console.log(machine.state, machine.url); // building https://<ref>.app.palbase.studio
```

Inside a `palbase/backend` app the same client is `Palbase.machines`. The calls:

| Call | HTTP | What it does |
|---|---|---|
| `createMachine` | `POST /machines` | Opens a machine; its state is `building` |
| `listMachines` | `GET /machines` | The project's machines, by name |
| `getMachine` | `GET /machines/{name}` | What was asked for, and what runs |
| `updateMachine` | `PATCH /machines/{name}` | Changes its source, size, port, copies, env, secrets, health path or database |
| `deleteMachine` | `DELETE /machines/{name}` | Takes it away; its address stops answering |

A machine's `state` is `building` (no build of it runs yet), `starting`, `awake`, `asleep` or `failed` — `state_reason` says why it failed, or why a new version is not up. `version` counts the changes asked for and `running_version` the one that runs: they are equal once a change has rolled out.

## Crons and tasks

A machine that sleeps cannot keep a timer, and a timer in a machine with three copies fires three times. So the schedule — and the queue of work to be done once — are the platform's: the program **says** what crons and task types it has, and the platform **calls** it when a cron is due or a task's time comes — waking the machine for it, and calling one copy.

> **Note:** A backend on `palbase/backend` answers these calls itself: mark a provider with `@Cron` — see [Cron](https://palbase.studio/docs/backend/cron) — or `@Task` — see [Tasks](https://palbase.studio/docs/backend/tasks). Any other program answers the calls below.

The calls, all on the machine's own port, all signed with the key in `PALBASE_PLATFORM_SECRET`:

| Call | The program answers |
|---|---|
| `GET /_palbase/crons` | `{"crons": [{"name", "schedule", "time_zone", "timeout", "retry"}]}` — asked once each version comes up; `404` means it has none |
| `POST /_palbase/crons/<name>` | Runs the cron. The body is `{"cron", "run_id", "scheduled_at", "attempt"}`; the call is held open until it is done |
| `GET /_palbase/tasks` | `{"tasks": [{"name", "timeout", "retry", "concurrency"}]}` — asked with the crons; `404` means it has none |
| `POST /_palbase/tasks/<name>` | Does one attempt of a task. The body is `{"task", "id", "attempt", "payload", "created_at"}`; the call is held open until it is done |

A cron's `schedule` is five cron fields — minute, hour, day of month, month, day of week — on the clocks of `time_zone` (an IANA name; UTC when left out). `timeout` is the seconds an attempt has (30 when left out, 900 at most) and `retry` the attempts a run has after its first fails (5 when left out, 10 at most). A task type's `timeout` is 60 when left out (900 at most), its `retry` 5 (20 at most) and its `concurrency` — how many of its tasks are with the machine at once — 5 (50 at most). A name is letters, digits, `.`, `_` and `-`, 64 characters at most; a machine has 50 crons and 50 task types at most. What the platform cannot run (a bad schedule or zone, a value out of range) is left out of the list.

A `2xx` answer is done. For a cron, `404` is "no such cron in this version", and the run is skipped; anything else — or no answer within the timeout — is a failed attempt, made again after 10 s, 20 s, … up to five minutes apart. One run of a cron runs at a time: a cron due again while its last run is still going is **skipped**, not queued. For a task, `422` is "this task can never be done" — it fails at once — and anything else that is not `2xx` is a failed attempt, made again after 10 s, 20 s, … up to an hour apart.

Every call carries `Palbase-Signature: t=<unix seconds>,v1=<hex HMAC-SHA256(key, "<t>.<body>")>` — a webhook's signature, with the machine's key. `verifySignature` from `palbase/server` checks it:

```ts
// crons/server.ts
import { createServer } from "node:http";
import { verifySignature, WebhookSignatureError } from "palbase/server";

const key = process.env.PALBASE_PLATFORM_SECRET ?? "";

const crons = [{ name: "nightly-digest", schedule: "0 3 * * *", time_zone: "Europe/Istanbul", timeout: 120, retry: 3 }];

async function nightlyDigest(runId: string): Promise<void> {
  console.log(JSON.stringify({ msg: "digest", run_id: runId }));
}

createServer(async (req, res) => {
  const chunks: Buffer[] = [];
  for await (const chunk of req) chunks.push(chunk as Buffer);
  const body = Buffer.concat(chunks);
  const path = new URL(req.url ?? "/", "http://machine").pathname;

  if (path !== "/_palbase/crons" && !path.startsWith("/_palbase/crons/")) {
    res.writeHead(200).end("ok");
    return;
  }
  try {
    // A GET is signed over "<t>." and an empty body; a POST over its bytes as they arrived.
    const signature = req.headers["palbase-signature"];
    await verifySignature({ secret: key, signature: Array.isArray(signature) ? signature[0] : signature, body });
  } catch (e) {
    res.writeHead(e instanceof WebhookSignatureError ? 401 : 500).end();
    return;
  }

  if (req.method === "GET" && path === "/_palbase/crons") {
    res.writeHead(200, { "content-type": "application/json" }).end(JSON.stringify({ crons }));
    return;
  }
  if (req.method === "POST" && path === "/_palbase/crons/nightly-digest") {
    const run = JSON.parse(body.toString("utf8")) as { run_id: string; attempt: number };
    await nightlyDigest(run.run_id);
    res.writeHead(204).end();
    return;
  }
  res.writeHead(404).end();
}).listen(Number(process.env.PORT ?? 8080));
```

The same `run_id` comes with every attempt of one run, and the same `id` with every attempt of one task: key the work on it, and an attempt made again after a lost answer does not do it twice.

What the platform keeps of them, with the secret key:

| Call | HTTP | What it answers |
|---|---|---|
| `listCrons` | `GET /machines/{name}/crons` | The crons the running version said, each with its zone, when it is next due, whether it is paused, and its latest run |
| `listCronRuns` | `GET /machines/{name}/crons/{cron}/runs` | A cron's latest 50 runs, newest first: `running`, `waiting`, `succeeded`, `failed` or `skipped`, with the attempts each took, why one failed, and whether it was asked to run now. Runs are kept 7 days. |
| `runCron` | `POST /machines/{name}/crons/{cron}/run` | Runs it now, apart from its schedule (`409` while a run of it is not over) |
| `pauseCron` / `resumeCron` | `POST /machines/{name}/crons/{cron}/pause`, `…/resume` | Paused, it is not run until resumed, whatever version comes up; resumed, it is due at its next time |
| `enqueueTask` | `POST /machines/{name}/tasks` | Puts a task — `{"task", "payload", "delay" \| "run_at", "key"}` — of a type the running version declares |
| `listTasks` | `GET /machines/{name}/tasks` | Its tasks, newest first, of one `state` and `task` type or all; a task that succeeded or was cancelled is kept a day, one that failed 30 |
| `getTask` | `GET /machines/{name}/tasks/{task}` | One task, with its payload |
| `retryTask` / `cancelTask` | `POST /machines/{name}/tasks/{task}/retry`, `…/cancel` | A failed task back on the queue, its attempts counted on; a waiting one taken off it |
| `listTaskTypes` | `GET /machines/{name}/task-types` | The task types the running version declared, with what each one's queue holds |

## Reaching the internet

A machine reaches the internet as any server does — a payment provider's API, a webhook of yours, a package registry — on any port but 25: send mail through a provider's API or its submission port (587). It reaches nothing of the platform's own network: not another project's machine and not the platform's services, except at the platform's public address, as any client of it does.

What a project's machines and its [workflows' jobs](https://palbase.studio/docs/machines/pipelines#the-machine) send to the internet is counted, in bytes, as **Machine internet traffic** on the project's usage page (`machines.egress`). What they send to the platform at its public address, what goes to their databases, and what they take from the internet is not. What the project's answers send its clients — its machines' answers, its modules' (files storage hands out among them) — is counted as **Response traffic** (`edge.egress`), in bytes on the wire. Private files, videos and files over 25 MiB are sent by the CDN and counted as **Files through the CDN** (`storage.delivered`).

A free project sends 5 GB a month at full speed: its machines' internet traffic, its response traffic, its files through the CDN, its databases' client traffic and its sites' traffic together. Past it, until the month ends (UTC), it is slowed, never stopped — every byte still goes:
- its machines and its workflows' jobs send to the internet at about 256 kbit/s between them — each copy of a machine and each job its share; requests still go out, connections open at once and downloads keep going; what they send takes longer;
- its machines' answers to their clients go at about 256 kbit/s between them, as do the files its storage hands out (about 256 kbit/s for the project); its other answers — the API's JSON, realtime — are counted but not slowed.

Each machine's log says so when the slowing begins (`palbase: this project has sent 5 GB …`). What its machines send the project's databases and the platform at its public address is never slowed, DNS questions to the machine's resolvers keep a pace of their own, and a project that may use paid sizes is not slowed at all.

### Its outbound range

Every machine reaches the internet from one small range of addresses, the platform's, written as a CIDR (such as `203.0.113.8/29`). Studio shows it on the **Machines** page, under **Outbound address**. Add the whole range to a provider's allowlist when the provider — a bank, a payment or an SMS provider — lets in only the addresses it knows: a connection may leave from any address in it.

**The range is shared by every Palbase machine**, of every project. An allowlist of it lets in all of Palbase, not your project alone, so a provider must still know you by your own credentials, such as an API key. The range stays the same as the platform changes; a change of it is announced before it is made.

| Call | HTTP | What it answers |
|---|---|---|
| `getMachineNetwork` | `GET /machines/network` | `outbound_ips`: where machines reach the internet from, as ranges (CIDR); `shared`: `true`, every project's machines leave from them |

## Limits

| | |
|---|---|
| Machines per environment | as many as you need; on Free 50 at most, against abuse |
| Copies per machine | 1 on Free; 1 to 100 on Pay as you go |
| What machines and databases reserve between them | 3.5 vCPU and 22.5 GiB an environment on Free, against abuse; no limit on Pay as you go |
| Builds | As many as you need, held by the minute; one build at a time; 20 minutes at most each. On Free, 500 build minutes a month — builds, sites' builds and test and migration runs together — then no build until the month ends (`429 quota_exceeded`); on Pay as you go, past them, $0.021 a minute |
| Idle before a shared size sleeps | 15 minutes |
| Environment variables | 100, 64 KiB in all |
| Logs kept | 7 days, up to 1,200 lines a minute per machine; on Free, 1 GiB a month, then no new line kept until the month ends |
| Images kept | On Free, 1 GiB: past it the sites' build caches, then the machines' older images are taken back — never the image a machine runs, nor its newest; on Pay as you go $0.2625 a GiB-month past it |
| Tasks put on the queues | 1 million a month free; past it, on Free no task is put until the month ends (`429 quota_exceeded`), on Pay as you go $0.40 a million |
| Traffic, free project | 5 GB a month at full speed, machine internet traffic, response traffic, files through the CDN, database client traffic and site traffic together; then all of them, and storage's files, at about 256 kbit/s until the month ends (UTC); see [Reaching the internet](#reaching-the-internet) |
| Connections to the internet open at once | Per copy of a machine, by its memory: 4,096 for 256 MiB, twice that for each doubling — 8,192 (`starter`), 32,768 (`standard-1x`, `dedicated-1x` and larger). One more is refused at once (`connection refused` / a reset). Connections to the platform, to your databases and DNS queries are not counted. Close connections you no longer use, and pool those you reuse |

## Related

- [Connecting GitHub](https://palbase.studio/docs/machines/github) — the repository, branch and directory a machine is built from
- [Builds, Logs & Rollback](https://palbase.studio/docs/machines/builds) — what a deploy does, and how to go back
- [Databases](https://palbase.studio/docs/machines/databases) — Postgres of your own, and giving one to a machine
- [Backend SDK](https://palbase.studio/docs/backend/overview) — the framework most machines run
- [Secrets](https://palbase.studio/docs/backend/secrets) — the secret sets a machine starts with
- [Server SDK](https://palbase.studio/docs/server/overview) — `createServer`, the client every call on this page goes through
