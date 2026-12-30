> The full documentation index: https://palbase.studio/llms.txt

# Builds, Logs & Rollback

Code reaches a machine one of two ways: **`palbase deploy`** sends it from your computer, or **a push to its branch** has it built from GitHub. Either is built into an image, the image is rolled out **beside the version that serves**, and traffic moves to it once it is up — so a request never meets a gap, and a version that does not come up never takes one.

This page says how code is sent, follows one push from GitHub to traffic — code that is sent takes the same way from `queued` on —, then covers what you read on the way — the build's log, the machine's own lines — and how to go back.

## Sent from your computer

```sh
palbase deploy             # the backend in this directory
palbase deploy apps/api    # the one in another
```

The first time, `palbase deploy` makes what the backend lacks: a project named as its `package.json` is, chosen for the directory from then on ([`palbase use`](https://palbase.studio/docs/cli/overview#choosing-an-environment)); a [database](https://palbase.studio/docs/machines/databases), when the app has a schema; and the machine, `backend`. It then waits for the build and prints the address it answers at. After that the same command puts the next version live. The environment is production unless you name another (`-E staging`), so it asks before each change; `-y` confirms it where nobody can be asked.

**What is sent** is what git would keep of the directory: nothing a `.gitignore` names, and never `node_modules` or an `.env` file. The app is given its secrets by [`palbase secrets:set`](https://palbase.studio/docs/backend/secrets), not by a file. 50 MiB at most, compressed. The same code sent again is not built again.

**What GitHub adds.** A machine whose code is sent has no branch to follow, so it has no pull request previews, no checks to wait for and no deploy hooks. To have them, [connect GitHub](https://palbase.studio/docs/machines/github) and give the machine its repository, at any time; it keeps its address, its database and its settings:

```sh
palbase machines:update backend --repo you/notes --branch main
```

A machine is one or the other: once it has a repository, `palbase deploy` is refused, and says so.

## What a push does

```text
git push origin main
  └─ a build per machine whose directory the push changed   (Connecting GitHub)
       queued → building
         ├─ failed              the build's log says why
         ├─ waiting_config      .env.example names a variable the machine lacks
         └─ the image is ready
              └─ (a database's migrations, when this machine runs them: start)
                   ├─ testing           its tests run against the new version (test_command)
                   │    └─ failed       a test failed: the reason names it; it never takes traffic,
                   │                    the old one keeps serving, the migration is taken back
                   └─ the new version starts beside the old one
                        ├─ it answers its health check → traffic moves; the old one stops
                        │    └─ (migrations: complete, once nothing of the old version is left)
                        └─ it does not come up → the old one keeps serving
```

Each commit of the branch is built once for a machine, however often it is pushed. A builder is started when there is something to build and stopped when there is not, so a build after a quiet spell waits about two minutes for one. A project builds one thing at a time; a newer commit that arrives while an older one waits takes its place, and the older build ends `cancelled` (*Left behind* on its GitHub check).

A machine that deploys only after its commit's checks pass (`deploy_after_checks`) lets every push wait for its own checks, side by side. The first whose checks pass is built and leaves the older ones behind, so the machine only ever moves to a newer commit: an older push whose checks pass later is not built. A push whose checks fail ends `skipped`; the others keep waiting.

### Tests before it takes traffic

A machine that names a **test command** (`test_command`) has every new build tested before it takes traffic — the build is `testing` meanwhile. Once its database's migration has started, the new version comes up beside the one that serves, **as it will run**: its env, its secrets, its database. The build's own image then runs the command in a shell (`bun test`, `npm test`) against it:

- `PALBASE_TEST_BASE_URL` is where the new version answers; `PALBASE_TEST_AUTH_URL` the project's auth;
- **test users** the run makes for its tests (`test_users`), each with its access token, are in `PALBASE_TEST_IDENTITIES` — `api.signInAs("alice")` from `palbase/backend/test` (or `palbase/server/testing`, whatever the backend is written with) acts as one; they are deleted when the run ends, however it ends.

The tests reach what the machine reaches — its database, the project's storage, mail and the rest — so they write as the machine does: write tests that leave the data as a real user's session would, and that do not depend on an empty database.

They pass, and the version takes traffic. One fails, and the build fails: its `reason` names the tests that failed, its GitHub check shows the end of what they printed (what the run was given that is secret written over), the version never takes traffic, the machine keeps the version it runs, and the migration is taken back. The build's log (`palbase machines:builds:log <build>`) keeps, when the tests printed more than its last 200 lines, every test's result line under the line of its file first (bun's `(pass)`, `(fail)`, `(skip)`, vitest's, jest's, go's and the like; past 2,000 such lines, a line per file with its counts and every test that failed), then the end of what the tests printed and, under its own heading after it, the end of what **the new version itself** printed while they ran — where a `500` it answered a test with is, with its error, its stack and the request's id (`request_id`, the one the test's `TestApiError` names), secrets written over the same way. Those lines are in the machine's log too, as `source: "test"` (below). A run has 20 minutes. A build is tested as the machine named its tests when the build was released to it. `palbase test --machine <name>` runs the same command, as the same test users, on your computer.

To run them again on the code a machine serves — after a change of its `--test-command` or `--test-users`, or of the Bun its image pins — `palbase machines:deploy <name> --wait` builds its branch's head again, and the new build is tested before it takes traffic as a push's is; `palbase machines:builds:log <build>` shows what they printed. A build that served is not tested again in place: a new one is. A pull request's preview is built again by a push to it, or opened again with `palbase machines:previews:open <number> --machine <name>`.

### How the image is made

The build reads the machine's directory (its `path`):

- **With a `Dockerfile`** there, the build uses it, with the build context the machine names (its `context`, else its `path`).
- **Without one**, the platform automatically detects the runtime — Node, Bun, Go, Python, … — and builds the image from the repository.

A `palbase/backend` app ships a `Dockerfile` (see [Project Structure](https://palbase.studio/docs/getting-started/project-structure)): its decorators need the TypeScript compiler options that Bun reads from `tsconfig.json`, and a Dockerfile says exactly how it is run. A build has 20 minutes, and a repository is built from at most 1 GiB and 100,000 files.

### The Bun it runs

The Bun a machine runs — its program, its `bun install` and the tests a build runs before it takes traffic, all in the build's image — is the image's, and the repository pins it:

- **With a `Dockerfile`**, its `FROM`. `palbase init` writes `FROM oven/bun:1.4.5-alpine`; `FROM oven/bun:1.4.4-alpine` runs 1.4.4. The build's log shows it: `FROM docker.io/oven/bun:1.4.4-alpine` and `bun install v1.4.4`.
- **Without one**, automatic runtime detection reads the `packageManager` field of `package.json` (`"packageManager": "bun@1.4.4"`), else `engines.bun`, else a `.bun-version`, `mise.toml` or `.tool-versions` file. With none, it resolves the latest Bun at build time, so two builds of the same commit can differ: pin it.

The pin is the repository's, so it takes effect at the next build — a push, or `palbase machines:deploy <name>` to build the branch's head again. A machine's settings carry no Bun version.

### `.env.example`: what the program must be given

A `.env.example` in the machine's directory is read as **the list of variables the program needs**: every `NAME=` line is a name (comments, blank lines and `PORT` are skipped; a value after `=` is ignored).

```text
# .env.example — the names this backend reads; their values live in Palbase.
WEB_ORIGINS=
STRIPE_WEBHOOK_SECRET=
```

When the build is done, every name is looked for among what the machine will start with: its own environment variables, its secret set, and what the platform provides automatically (`PALBASE_URL`, `PALBASE_PROJECT_ID`, `PALBASE_SECRET_KEY`, `PALBASE_WEBHOOK_SECRET`, `PALBASE_REPLICAS`, `PALBASE_PLATFORM_SECRET`, and with a database `PALBASE_DB_URL` and `PALBASE_DB_CONNECTIONS`). A name found nowhere stops the rollout: the build waits as **`waiting_config`** (*Waiting for variables* in Studio, *Waiting for configuration* on GitHub), its `missing_env` lists the names, and it **rolls out by itself once the machine has them** — add the secret, or the variable, and nothing has to be pushed again.

Without this file nothing is checked, and an app missing a setting is rolled out to fail at start. The version before it keeps serving either way, but the waiting build says what is wrong by name; the failed start says it in its logs.

## The rollout

The new version starts beside the one that serves, and is held to its [health check](https://palbase.studio/docs/machines/overview#the-health-check): its start window (90 seconds unless the machine's `start_seconds` says) to answer `2xx` at its health path. Up, it takes the traffic and the old version is stopped — a `palbase/backend` app finishes the requests in flight first (20 seconds at most), then runs its `onShutdown()`. Not up, it never takes a request: the old version keeps serving, the build's check on GitHub says *Did not come up*, and the machine's `state_reason` says why.

A change that is not a push rolls out the same way: a new size, port, number of copies, environment, secret set, health path or start window, a changed secret of the machine's set, and a rollback.

**`SIGTERM` can arrive more than once during shutdown.** A `palbase/backend` app handles this automatically. In a custom Node or Bun server, keep your handler registered with `process.on("SIGTERM", …)` rather than `process.once` so a repeated signal does not terminate the process (exit 143) before in-flight requests finish (`503 machine_interrupted`).

### When a release migrates its database

A machine given a database with **Run migrations** on (`database.migrations: true`) migrates it as part of every release, with no step of yours:

1. **start** — before the new version starts, its image runs once with `PALBASE_DB_MIGRATE=start` and the owner's address in `PALBASE_DB_OWNER_URL` (`PALBASE_DB_URL` is still the app login's): what the new version needs is added beside what the running version uses. The version rolls out only once start succeeded.
2. **rollout** — both versions run against the same tables.
3. **complete** — once the new version has served and nothing of the old one is left, the image runs once more with `PALBASE_DB_MIGRATE=complete`, and what only the old version used is removed.

A start the app itself refuses — a change the schema cannot make while both versions run, or rows that do not fit it — ends the release: the machine stays on the build that serves, and what start began is taken back (`rollback`). A start that was only cut off (the database restarting, a lock not had in time) is run again and picks up where it stopped. What these runs write is in the machine's logs, marked `migration`. The schema side of all this is [Schema changes](https://palbase.studio/docs/backend/migrations); the database side is [Databases](https://palbase.studio/docs/machines/databases).

One migration is open at a time, and a database's migrations are one machine's: a second machine asking to run them is refused (`409 database_migrated_elsewhere`).

## Builds

Studio's machine page (**Cloud › Machines › `<name>`**) lists its **Builds**, newest first — every commit of the branch built for it, its state, and a **Running** badge on the one that serves. **Log** opens a build's log; **Roll back** is on every build that succeeded and does not run.

| State | What it means |
|---|---|
| `waiting_checks` | Waiting for its commit's checks on GitHub (`deploy_after_checks`); `reason` names what it waits for |
| `queued` | Waiting its turn: one build at a time per project |
| `building` | Being built |
| `testing` | Released to its machine; its tests (`test_command`) run against it before it takes traffic — they fail and it fails, `reason` naming them, and the machine runs what it ran |
| `waiting_config` | Built, waiting for what `.env.example` names (`missing_env`); rolls out once the machine has it |
| `succeeded` | Built and rolled out — or a newer build already had |
| `failed` | Not built, or not up; `reason` says which |
| `cancelled` | A newer commit was built first, the head of the branch was asked for (a deploy, or a change of source), the machine was deleted — or someone cancelled it (`cancelled by the project`) |
| `skipped` | Its commit's checks did not pass, or did not end in time; nothing of it was built (`reason`) |

| Call | HTTP | What it answers |
|---|---|---|
| `listBuilds` | `GET /machines/{name}/builds` | A page of builds, newest first (20 by default, `next_cursor` for the next) |
| `getBuild` | `GET /machines/{name}/builds/{build}` | One build: its commit and message, state, reason, `missing_env`, whether it runs |
| `getBuildLog` | `GET /machines/{name}/builds/{build}/log` | The build's log, its last MiB — where a failure is. `404 log_not_ready` before the build has started; `404 no_log` for one that ended before it ran (its `reason` says why) |
| `cancelBuild` | `POST /machines/{name}/builds/{build}/cancel` | Ends a build that has not rolled out — queued, waiting for its checks or its configuration, building; the machine runs what it ran. `409 build_not_cancellable` for one being tested or ended |

**Cancel** on a build still on its way stops it in Studio; `palbase machines:builds:cancel <build> --machine <name>` from the CLI. Its commit's check says it was cancelled; a push, a deploy or a deploy hook builds again.

A **deploy hook** builds the machine's branch's head when its URL is POSTed to — a CMS's *publish*, another service's schedule — as a site's does ([Deploy hooks](https://palbase.studio/docs/machines/hosting#built-from-github)): `palbase machines:hooks:create <name> --machine <machine>`, **Deploy hooks** on the machine's page. A machine read with its platform's tokens is built with a token, and takes none.

## Logs

What the machine writes to stdout and stderr is kept — every copy, every version (one that never came up too), its migration runs, and each new version while its tests ran against it — for **7 days**, up to 1,200 lines a minute per machine for each of those sources (its serving copies, its migration runs, a build's test run); past that, the rest of that minute is not kept — a test run that prints much takes nothing from the version that serves. Write one JSON object a line and each is one line to read back: `Log` from `palbase/backend` does exactly that, with the request's id on every line ([Backend SDK](https://palbase.studio/docs/backend/overview)).

Studio's machine page shows the last hour, the last 100, 500 or 2,000 lines of it. From the command line, `palbase machines:logs` reads them:

```sh
palbase machines:logs backend                           # the newest 200 lines of the last hour
palbase machines:logs backend --since 2h --lines 1000
palbase machines:logs backend --since 30m --search /products/idea
palbase machines:logs backend -f                        # then what it writes next
```

| Flag | |
|---|---|
| `--since <time>` | From when: an RFC 3339 time (`2026-11-10T05:03:00Z`) or a span ago (`10m`, `2h`, `1d`); an hour ago when left out, a week ago at most. The read goes up to now. |
| `--lines <n>` | How many lines at most, the newest of the window, printed oldest first: 200 by default, 5,000 at most |
| `--search <text>` | Only the lines that hold this text, in any case: the text itself, no pattern |
| `-f`, `--follow` | Keep printing what the machine writes next |

Each line is printed with its time, the copy that wrote it (the end of its name), its source when it is not the machine's own (`(migration)`, `(test)`, `(palbase)`) and what was written; with `--json`, each is the line object the API answers ([CLI reference](https://palbase.studio/docs/cli/reference#palbase-machineslogs)).

From a server, `readMachineLogs` (`GET /machines/{name}/logs`) answers NDJSON, one line object a line, oldest first, or newest first with `order=desc`:

| Query | |
|---|---|
| `since` | From when, inclusive (RFC 3339); an hour ago when left out, a week ago at most |
| `until` | Until when, exclusive — inclusive with `order=desc`; now when left out. Not with `follow`. |
| `lines` | How many lines at most, 1 to 5,000 (500 by default): the oldest of the window, or with `order=desc` the newest — for a followed read, before it follows |
| `order` | `asc` (the default): oldest first. `desc`: newest first. Not with `follow`. |
| `q` | Only the lines that hold this text, in any case. It is the text itself, no pattern: `%`, `_` and a backslash are themselves. 256 characters at most. A followed read follows those lines alone. |
| `follow` | `true` holds the answer open and sends what the machine writes next |

A query it cannot read is `400`, naming it: `invalid_since`, `invalid_until`, `invalid_lines`, `invalid_order`, `invalid_q` or `invalid_follow`.

Each line carries `ts` (to the nanosecond), `id` (ids sort as lines do, and the same line read twice has the same id), `stream` (`stdout` or `stderr`), `generation` (the machine's version that wrote it), `source` (`machine`, `migration` for a migration run, `test` for what a new version printed while its tests ran against it, or `palbase` for a line of the platform's own about the machine, on the stream `platform`, such as the [slowing of its traffic](https://palbase.studio/docs/machines/overview#reaching-the-internet)), `line` (what was written) and which copy wrote it.

```ts
// scripts/tail.ts
import { createServer } from "palbase/server";

const palbase = createServer({ url: process.env.PALBASE_URL!, secretKey: process.env.PALBASE_SECRET_KEY! });

type LogLine = { ts: string; id: string; stream: "stdout" | "stderr"; generation: number; source: "machine" | "migration"; line: string };

const since = new Date(Date.now() - 10 * 60_000).toISOString();
const { data } = await palbase.machines.readMachineLogs({ path: { name: "backend" }, query: { since, lines: 200 } });

for (const raw of (await data.text()).split("\n")) {
  if (!raw) continue;
  const l = JSON.parse(raw) as LogLine;
  console.log(l.ts, `v${l.generation}`, l.source, l.stream, l.line);
}
```

A followed read is held open for 5 minutes at most (and ends when the machine is deleted). A project holds 5 followed reads open at once; a sixth is `429 too_many_follows`. A reader whose connection ends goes on with `since=` the time of the last line it had — a line may then come twice, and its `id` says so. A newest-first read pages back the same way, with `until=` the time of the last line it had.

### Finding one request

Every answer of a `palbase/backend` app names its request — `X-Request-Id`, and `request_id` in a refusal's [envelope](https://palbase.studio/docs/backend/errors#the-error-envelope) — and every line `Log` writes while the request runs carries it, the framework's own line for a `500` among them. Search for it from a little before the request was made:

```sh
palbase machines:logs backend --since 2026-11-10T05:03:00Z --search req_6f1c2b9e-0d4a-4f7e-9b1a-3c5d7e9f2a10
```

The command reads from `--since` up to now. To hold a search to a window with an end — what a route failed with between 05:03 and 05:08 — ask the API with both ends. `Log` writes each line as JSON, so `"level":"error"` keeps the errors, and the framework's own names the method and path:

```ts
// scripts/errors-in-window.ts
import { createServer } from "palbase/server";

const palbase = createServer({ url: process.env.PALBASE_URL!, secretKey: process.env.PALBASE_SECRET_KEY! });

const { data } = await palbase.machines.readMachineLogs({
  path: { name: "backend" },
  query: { since: "2026-11-10T05:03:00Z", until: "2026-11-10T05:08:00Z", q: '"level":"error"', lines: 5000 },
});

for (const raw of (await data.text()).split("\n")) {
  if (raw && raw.includes("/products/idea")) console.log(raw);
}
```

Or give `q` the request's id to read that request's lines alone.

## Running a command in it

`palbase machines:exec` runs one command in a ready copy of the machine as it serves — the machine woken first if it is asleep — and prints what it printed, ending with its exit code. It is a look into the machine — the date it keeps, a file it wrote, the processes it runs — not a console, and not a job: a job is a [task or a cron](https://palbase.studio/docs/machines/overview#crons-and-tasks).

```sh
palbase machines:exec backend -- date
palbase machines:exec backend -- sh -c 'ls -la /tmp | wc -l'
palbase machines:execs backend          # who ran which, when, how it ended
```

| | |
|---|---|
| How it runs | Under `/bin/sh` in the machine's own container, with no terminal and no input; what follows `--` is the program and its arguments (its own `-h`, `--help`). An image with no `/bin/sh` runs none. |
| How long | 60 seconds; past them it is killed — with what it started — and the command ends with `124`. What it left running in the background when it ended is killed then. |
| What comes back | What it printed on its output and its errors, 1 MiB of them together at most. Every secret and key the machine is started with, and a password in an address (`PALBASE_DB_URL`'s), is written over with `***` — in its output and in the command kept. A value printed changed (encoded, split) is not recognised: written over is not hidden from someone who means to read it. |
| What is kept | Who ran which command, in which copy, when and how it ended — `machines:execs`, `GET /machines/{name}/execs` — never what it printed. |
| Who runs one | A person — an admin of the environment's organization, signed in to the CLI or with their account token — in any environment. In a production environment's machine no one else does: not a key, an organization's token (CI's) or an environment's (an agent's) — `403 exec_not_in_production`. Outside production they do; a token narrowed to scopes runs none. |

From a server, `execInMachine` (`POST /machines/{name}/exec`, `{ "command": ["date"] }`) answers `{ ending, exit_code, stdout, stderr, truncated, … }`: `ending` is `exited` (`exit_code` is the command's), `killed` (it ran past 60 s) or `failed` (it did not run: `reason` says why).

## Rollback

**Roll back** returns the machine to one of its builds that succeeded: a **new version** of the machine, running that build's image, rolled out beside the one that serves like any other. It is the only change of what a machine runs that is not made by a push or a `palbase deploy`. The images of a machine's last 10 successful builds are kept; an older build is refused (`409 build_not_deployable`).

```ts
// scripts/rollback.ts
import { createServer } from "palbase/server";

const palbase = createServer({ url: process.env.PALBASE_URL!, secretKey: process.env.PALBASE_SECRET_KEY! });

// The build that ran before the one that serves.
const { data: page } = await palbase.machines.listBuilds({ path: { name: "backend" } });
const previous = page.builds.find((b) => b.state === "succeeded" && !b.running);
if (previous) {
  const { data: machine } = await palbase.machines.rollbackMachine({ path: { name: "backend" }, body: { build: previous.id } });
  console.log(`rolling out version ${machine.version}: ${previous.commit}`);
}
```

The next push to the branch, or the next `palbase deploy`, is built and rolled out as usual, so a rollback holds until then. To keep a machine off a bad commit, revert it on the branch — or point the machine at another branch in **Edit settings**.

> **Note:** A rollback changes code, never data. Once a release's migration has completed, the build you return to reads the tables as that migration left them — a column it dropped is gone. A migration still open when its version is abandoned is taken back instead. Make a change an older build cannot read in two releases, so the one before keeps working: [Schema changes](https://palbase.studio/docs/backend/migrations).

## Related

- [Connecting GitHub](https://palbase.studio/docs/machines/github) — which pushes build which machines
- [Machines](https://palbase.studio/docs/machines/overview) — sizes, the health check, environment and secrets
- [Databases](https://palbase.studio/docs/machines/databases) — giving a machine a database, and its migrations
- [Schema changes](https://palbase.studio/docs/backend/migrations) — what start and complete do to your tables
- [Project Structure](https://palbase.studio/docs/getting-started/project-structure) — the Dockerfile and `.env.example` of a backend
