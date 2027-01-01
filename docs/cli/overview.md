> The full documentation index: https://palbase.studio/llms.txt

# CLI

`palbase` is the command line for your organizations, projects and environments. It comes in the same npm package as the SDKs: `npx palbase <command>` runs it with nothing installed, and in a project that depends on `palbase` it runs the version installed there.

`palbase deploy` puts the backend in the directory you are in live, and makes the project, the database and the machine it needs the first time ([Builds, Logs & Rollback](https://palbase.studio/docs/machines/builds#sent-from-your-computer)). A machine built from a GitHub repository is deployed by a push to its branch instead; `palbase machines:deploy` builds the branch's head again, for a push GitHub did not deliver. The CLI does the rest too — registering client apps and writing their settings, the purchase catalog, an environment's auth, storage, flags and notification settings, tokens for CI and agents, a database's dumps and restores. It is also how a script, a CI job or an AI agent works with Palbase. Every command is in the [CLI reference](https://palbase.studio/docs/cli/reference).

## Signing in

```sh
npx palbase login
```

`login` shows a one-time code and opens Studio, where you approve it while signed in. On a computer with no browser — a server, a container, an agent's sandbox — `palbase login --no-browser` prints the address to open on any device. The CLI then holds a session of yours: Studio lists it beside your other sessions, and ending it there signs the CLI out. `palbase logout` ends it from the terminal, and `palbase whoami` prints who the CLI acts as.

## Choosing an environment

Most commands act on one environment of one project. `palbase use` chooses it for the directory you are in:

```sh
palbase use shop/main          # the project "shop", its environment "main"
palbase use acme/shop/staging  # when two organizations have a project named "shop"
palbase status                 # who you are there, its machines and databases
```

The choice is kept on this computer, not in the repository, so two checkouts of the same project can each act on their own environment. Commands run in that directory, or one under it, act on it. `-P <project>` and `-E <env>` choose for a single command instead:

```sh
palbase remote:list -P shop -E staging
```

A change to a production environment asks for confirmation; `--yes` gives it in a script. `--non-interactive` makes a command refuse anything that would ask, and `--json` prints the answer as JSON for a program to read. These are the [global flags](https://palbase.studio/docs/cli/reference#global-flags) every command takes.

## Inspect remote configuration

To check which values the app receives, run `palbase remote:list` in the selected environment. It shows each live flag's type, default and targeting rules. When publishing is enabled, it also shows whether a draft exists.

These commands read the flags and shared experiments in staging without changing your directory's selection.

```sh
palbase remote:list -P shop -E staging --json --non-interactive
palbase remote:experiments:list -P shop -E staging --json --non-interactive
```

See [Remote Config](https://palbase.studio/docs/cli/remote-config) to change a value, preview one account or publish translations. [Content collections](https://palbase.studio/docs/cli/content-collections) cover blog posts, help articles and other entries.

## Projects, environments and keys

```sh
palbase projects:create shop                 # a project with its first environment, main; its keys are printed
palbase envs:create staging --from main      # another environment of the project chosen here
palbase keys:create --kind publishable --label web
palbase open auth                            # the environment's Auth section in Studio
```

`palbase projects:list` and `palbase envs:list` list what you can reach. A new key's value is printed once; `palbase keys:list` lists the environment's keys without their values, and `palbase keys:revoke <key-id>` refuses whatever holds one from its next request.

Two environments of a project drift apart as settings change in one and not the other. `palbase config:diff --from staging --to main` shows how their module settings differ — auth, storage, flags, notifications, realtime, analytics, messaging, calls — and `palbase config:copy --from staging --to main` makes the second equal to the first; secrets are not copied, only named. `palbase types:pull` writes the environment's secret (production and development), flag and bucket names into `palbase/palbase-env.d.ts`, so `Secrets.get`, `Flags` and `Storage.buckets` accept those names and no others.

## Running a backend on your computer

`palbase init` starts a backend on `palbase/backend` in the current directory: a health route, its module, its tests, a Dockerfile, and an `AGENTS.md` that tells a coding agent its commands and rules; `--db` adds a schema with its routes and their test ([Project Structure](https://palbase.studio/docs/getting-started/project-structure)), and `--deploy` puts it live at once. Nothing that already exists is written over.

The backend needs the environment's address and a key to run. Two commands give it them:

- `palbase env:pull` writes them into `.env.local`, between markers it owns; the rest of the file stays as it is. The key is yours, lasts 30 days, and is revoked by `palbase logout`. No secret's value is written: the app reads the project's secrets when it starts.
- `palbase run -- bun dev` runs a command with them in its environment and writes nothing to disk. `--db main` gives it that database of the project as well (`PALBASE_DB_URL`): the real one, so what the app writes there stays.

`palbase test` runs the backend's tests the way the platform runs them before a build takes traffic: test users are made for the run, their tokens are handed to the command, and they are deleted when it ends ([Testing](https://palbase.studio/docs/backend/testing)). In production it asks before making them; `-y` says yes.

```sh
palbase test --users alice,bob --base-url http://localhost:8080 -- bun test ./tests
```

## Your workflows

[Pipelines](https://palbase.studio/docs/machines/pipelines) runs a repository's `.palbase/workflows` on machines of ours. From the repository's folder:

```sh
palbase workflows:init test          # a workflow to start from, for you to change
palbase workflows:try --follow       # run what is on this computer, before you push it
palbase workflows:runs               # newest first
palbase workflows:logs 42 --follow
```

## Reviewed builds

A project enrolled in the private preview of reviewed builds also has commands that show a commit's build before it starts. They need no workflow in the repository; every other project uses its workflows.

```sh
palbase pipelines:plan   # the commit, the build's steps and its limits
palbase pipelines:runs
```

`palbase pipelines:logs <run-id> --follow` follows a run from the list. If the repository connection changes, read the plan again to get the new revision.

## In CI

A CI job signs in with an organization's access token instead of a person: set it as the job's `PALBASE_TOKEN` secret, and the CLI acts with it at its role — member or admin — on every project of the organization.

```sh
palbase tokens:create github-actions --role admin --days 90
```

The value is printed once. Tokens are listed with `palbase tokens:list` (never their values) and revoked with `palbase tokens:revoke <name>`; [Access Tokens](https://palbase.studio/docs/getting-started/access-tokens) says what a token may and may not do. In CI, `palbase apps:sync --check` exits 1 when the app's committed settings and clients are not what the project gives now.

## For an AI agent

An agent that works on one environment gets an environment token rather than an organization's: it does what your role does in that environment alone, for a few hours, and never makes or shows a standing credential, changes people or their roles in the organization, or deletes a project or an environment. Your app's own roles it sets up in a development environment, not in a production one ([Users & Roles](https://palbase.studio/docs/auth/users#who-defines-and-gives-them)).

```sh
palbase env:tokens:create --minutes 120 --name coding-agent
palbase env:tokens:create --scope machines:read,machines:logs   # only read machines and their logs
```

Give the agent the value as `PALBASE_TOKEN`. `--scope` narrows it to the [permissions](https://palbase.studio/docs/getting-started/access-tokens#narrowing-it) you name: `analytics:read`, `flags:write`, `machines:deploy`; every module has `:read` and `:write`, and what releases is refused in a production environment. `palbase env:tokens:list` lists the live ones and `palbase env:tokens:revoke <id>` ends one at its next request. The docs an agent reads are at `/llms.txt`, with every page in one file at `/llms-full.txt`.

## Searching the docs

`palbase docs:search` finds what these docs say about what you need — by its meaning, in your own words; ask in English, the docs' language — and prints the sections that answer it, each with its address and its text:

```sh
palbase docs:search "<what you need>"
palbase docs:search "<what you need>" --limit 3 --json
```

Say what you need as a question of your own — what you are trying to do, not the words of a heading — and the search finds the sections that mean it.

It needs no sign-in, and a page changed here is found by what it says now within minutes. A caller searches 10 times in ten seconds, 30 a minute and 300 an hour: a sign-in or `PALBASE_TOKEN`, sent when there is one, as itself, and a search with neither by its address. When many search at once, a search waits its turn for a few seconds, or is told to search again in a moment. `--json` prints what the search answered — what an agent reads.

## Asking Palbase's support line

Use `support:ask` for a question about Palbase. To help customers in your own app, see [Support](https://palbase.studio/docs/support/overview) and the [project commands](https://palbase.studio/docs/cli/reference#support).

```sh
palbase support:ask "Why does my machine build stop at npm ci?" --no-context
```

With `--no-context`, the CLI sends just the question. Otherwise it can include the environment's machines, recent builds and the end of a failed build log, limited to what your sign-in or token can read. Leave credentials and customer information out of your question. Palbase masks recognized secrets. It keeps the masked question and answer to improve documentation until the project is deleted. A filed issue may include masked project context.

If the command prints a case number, save it. Palbase emails you when the related issue closes. For an environment token with the `support` scope, the organization's owners receive that email. A person can ask 30 questions an hour and a project can ask 60.

## What the commands cover

| Group | What it does |
|---|---|
| [`account`](https://palbase.studio/docs/cli/reference#account), [`orgs:billing`](https://palbase.studio/docs/cli/reference#orgs) | Account tokens, the organization's plans, monthly limits, invoices and usage charges ([Billing](https://palbase.studio/docs/getting-started/billing)) |
| [`orgs`](https://palbase.studio/docs/cli/reference#orgs), [`projects`](https://palbase.studio/docs/cli/reference#projects), [`envs`](https://palbase.studio/docs/cli/reference#envs) | Organizations and their members, projects, environments ([Organizations](https://palbase.studio/docs/getting-started/organizations)) |
| [`tokens`](https://palbase.studio/docs/cli/reference#tokens), [`keys`](https://palbase.studio/docs/cli/reference#keys), [`env`](https://palbase.studio/docs/cli/reference#env) | Access tokens, an environment's API keys, environment tokens and `.env.local` |
| [`apps`](https://palbase.studio/docs/cli/reference#apps) | The apps that call the project, and the settings and backend clients written into their repositories ([Client Apps](https://palbase.studio/docs/apps/overview)) |
| [`auth`](https://palbase.studio/docs/cli/reference#auth) | Sign-in providers, settings, roles, hooks, users, the audit trail ([Auth](https://palbase.studio/docs/auth/overview)) |
| [`access`](https://palbase.studio/docs/cli/reference#access) | Relationship-based access control schemas, grants, checks and offline tests ([Access](https://palbase.studio/docs/access/overview)) |
| [`remote`](https://palbase.studio/docs/cli/reference#remote) | Feature flags, targeted values, localized content and shared experiments |
| [`storage`](https://palbase.studio/docs/cli/reference#storage), [`notify`](https://palbase.studio/docs/cli/reference#notify), [`realtime`](https://palbase.studio/docs/cli/reference#realtime), [`analytics`](https://palbase.studio/docs/cli/reference#analytics), [`secrets`](https://palbase.studio/docs/cli/reference#secrets), [`webhooks`](https://palbase.studio/docs/cli/reference#webhooks) | Each core module's settings and data |
| [`messaging`](https://palbase.studio/docs/cli/reference#messaging), [`calls`](https://palbase.studio/docs/cli/reference#calls) | Conversations, moderation reports, messaging settings, voice/video calls and hooks ([Messaging](https://palbase.studio/docs/messaging/overview), [Calls](https://palbase.studio/docs/calls/overview)) |
| [`fields`](https://palbase.studio/docs/cli/reference#fields), [`transit`](https://palbase.studio/docs/cli/reference#transit) | Field-encryption key management and request transit encryption keys ([Field Encryption](https://palbase.studio/docs/backend/encryption), [Request Encryption](https://palbase.studio/docs/backend/request-encryption)) |
| [`workspaces`](https://palbase.studio/docs/cli/reference#workspaces) | Synchronized workspaces, BYOS S3 configuration, sync tokens and S3 keys ([Workspaces](https://palbase.studio/docs/backend/workspaces)) |
| [`ai`](https://palbase.studio/docs/cli/reference#ai) | AI providers, agents, models, sealed environments, runner pools, spend and usage ([AI](https://palbase.studio/docs/backend/ai)) |
| [`payments`](https://palbase.studio/docs/cli/reference#payments) | Payment channels (Stripe and iyzico), deterministic routing rules, closed-loop wallets, marketplace splits, zero-drift checks and audit export ([Payments](https://palbase.studio/docs/payments/overview)) |
| [`commerce`](https://palbase.studio/docs/cli/reference#commerce), [`promotions`](https://palbase.studio/docs/cli/reference#promotions) | Storefronts, products, orders, returns, promotion rules and promo codes ([Commerce](https://palbase.studio/docs/commerce/overview), [Promotions](https://palbase.studio/docs/commerce/promotions)) |
| [`campaigns`](https://palbase.studio/docs/cli/reference#campaigns), [`journeys`](https://palbase.studio/docs/cli/reference#journeys) | Broadcasts, slide-in campaigns, deep links, lifecycle journeys and seller blueprints ([Campaigns](https://palbase.studio/docs/campaigns/overview), [Journeys](https://palbase.studio/docs/backend/journeys)) |
| [`billing`](https://palbase.studio/docs/cli/reference#billing) | The catalog, paywalls, App Store & Google Play connections, charts and customers ([Billing](https://palbase.studio/docs/billing/overview)) |
| [`stores`](https://palbase.studio/docs/cli/reference#stores) | Builds, testers and review on TestFlight and Google Play ([App Distribution](https://palbase.studio/docs/distribution/overview)) |
| [`github`](https://palbase.studio/docs/cli/reference#github), [`machines`](https://palbase.studio/docs/cli/reference#machines), [`hosting`](https://palbase.studio/docs/cli/reference#hosting) | Connecting GitHub, machines, sites, previews, custom domains, builds, logs, crons and tasks ([Machines](https://palbase.studio/docs/machines/overview), [Sites, Previews & Domains](https://palbase.studio/docs/machines/hosting)) |
| [`workflows`](https://palbase.studio/docs/cli/reference#workflows) | A repository's workflows: their runs, logs and artifacts, and a trial of what is not pushed ([Pipelines](https://palbase.studio/docs/machines/pipelines)) |
| [`databases`](https://palbase.studio/docs/cli/reference#databases), [`db`](https://palbase.studio/docs/cli/reference#db) | Databases, their backups, connection addresses, `psql`, dumps and schema plans ([Databases](https://palbase.studio/docs/machines/databases)) |
| [`config`](https://palbase.studio/docs/cli/reference#config), [`types`](https://palbase.studio/docs/cli/reference#types) | Comparing and copying module settings between environments, and the environment's names as TypeScript types |
| [`docs`](https://palbase.studio/docs/cli/reference#docs) | Searching these docs by meaning ([Searching the docs](#searching-the-docs)) |
| [`support`](https://palbase.studio/docs/cli/reference#support) | [Your app's help desk](https://palbase.studio/docs/support/overview) and [questions for Palbase](#asking-palbases-support-line) |
