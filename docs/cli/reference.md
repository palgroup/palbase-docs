> The full documentation index: https://palbase.studio/llms.txt

# CLI reference

Every command of `palbase` 0.208.0 — the CLI in the `palbase` npm package — as its own help prints it. Run it with `npx palbase <command>`, or `palbase <command>` once the package is installed; `palbase help <command>` prints the same in a terminal. Signing in, choosing an environment and using a token in CI are in [the CLI overview](https://palbase.studio/docs/cli/overview).

1112 commands in 50 groups.

## Global flags

Every command takes these.

```text
  -P, --project <project>  the project (name or id; org/project when the name is in two organizations)
  -E, --env <env>          the project's environment (slug or ref)
      --json               print the answer as JSON
      --non-interactive    never ask: refuse what would need a question
  -y, --yes                confirm a change to a production environment without asking
      --debug              print each request the command sends
  -h, --help               show help
```

## General

### `palbase login`

Sign in with your Studio account

```sh
palbase login
```

Shows a one-time code and opens Studio, where you approve it while signed in there.
The CLI then holds a session of yours: Studio lists it with your others, and ending it there signs the CLI out.
On a machine with no browser (a server, an agent), open the address it prints on any device.

```text
      --no-browser  print the address instead of opening a browser
```

### `palbase logout`

Sign out: the session is ended at Palbase and forgotten on this computer

```sh
palbase logout
```

### `palbase whoami`

The account the CLI acts as, and the environment chosen for this directory

```sh
palbase whoami
```

### `palbase use`

Choose the environment this directory acts on (kept on this computer)

```sh
palbase use [<project>[/<env>] | <org>/<project>/<env>] [--clear]
```

Commands run in this directory, or a directory under it, then act on that environment unless -P/-E say otherwise.
Nothing is written into the project: two checkouts of it can each act on their own environment.
With no argument and a person at the terminal, it lists your environments to pick from.

```text
      --clear  forget the choice made for this directory
```

### `palbase status`

The environment this directory acts on: who you are there, the machines and databases bound to it

```sh
palbase status
```

### `palbase open`

Open the environment in Studio (its overview, or a section: auth, storage, flags, …)

```sh
palbase open [section]
```

### `palbase init`

Start a backend on palbase/backend here (or in `<dir>`): a health route, its module, its tests, a Dockerfile; --db adds a schema, its routes and their test

```sh
palbase init [dir] [--db] [--deploy] [--print]
```

Nothing already there is written over: a file init would write that exists stops it, naming the file.
--db's table is typed in palbase/palbase-env.d.ts by the block palbase db:types writes of the schema: run db:types again when you change it.
--print writes nothing: it prints the files as JSON ({ name, db, version, files: { `<path>`: `<text>` } }), for a program that seeds a repository with this release's starter (bunx `palbase@<version>` init --print `<name>` --db).
palbase deploy then puts it live — --deploy does it at once: init and an address, in one command.
To run it here, once it is deployed: bun install, then palbase run --db main -- bun dev (started without --db: palbase run -- bun dev).
Its tests: bun test (here, no app); palbase test --users alice,bob --base-url http://localhost:8080 -- bun test ./tests (against the app you started, as test users made for the run — with an environment's token, against the deployed machine: --base-url `https://<ref>.app.palbase.studio`); palbase deploy has the platform run them against each new version before it takes traffic.

```text
      --db         with a database: a schema file (a table each user reads alone) and its routes
      --deploy     put it live at once, as palbase deploy does: with a project, a database and a machine of its own
      --org <org>  the organization its project is made in (name or id), when you are in more than one
      --print      print the files as JSON, write nothing ([dir] names the package)
```

### `palbase deploy`

Put the backend in this directory (or in `<dir>`) live: its code is sent, built, tested and rolled out, and its address printed

```sh
palbase deploy [dir] [-E <env>] [--machine <name>] [--db <database>]
```

The first time, what it lacks is made: a project named as its package.json is, with its production environment, chosen for the directory from then on (palbase use); a database, when the app has a schema; and the machine. After that it goes to that environment, or to the one -P and -E name.
A new version takes traffic once it is well: its database is brought to its schema and its tests pass first (a backend palbase init started). Until then, and when it fails, the version before it answers.
It sends what git would keep: nothing .gitignore names, and never node_modules or an .env file (palbase secrets:set gives the app its secrets). 50 MiB at most, compressed.
To deploy on each push instead, connect GitHub and give the machine its repository: palbase machines:update `<name>` --repo owner/name --branch main.

```text
      --machine <name>  the machine that runs it (default: backend, and backend-<env> in an environment beside production); made on its first deploy
      --db <database>   the database it is given, opened when there is none of that name; "" for none (default: one of its own, when the app has a schema)
      --org <org>       the organization its project is made in (name or id), when you are in more than one
```

### `palbase strings`

Keep the app's translations (palbase/strings/) with its code: each t("…") a sentence, every language's file with it

```sh
palbase strings [--source <language>] [--add <language>] [--translate] [--prune]
```

Reads every t("…") the backend's source calls — imported from palbase/backend, or from a module of the app that re-exports it — in the app's directory (the nearest one up with a package.json). A sentence new in the code is added to each language's file, empty: t() answers it in the source language until it is translated. A translation is kept.
A sentence the code no longer calls is kept and listed; --prune takes it out of every file. A call it could not follow (a t from a module it does not read, a linked directory) is said, where.
palbase/strings/_meta.json names the source language (the one the sentences are written in); each other language is `palbase/strings/<language>.json`, "sentence": "translation". Edit them as any file of the app.
--translate has the environment's ai module translate what is empty (the project's AI use, as any other: its cost is in the AI usage; production's asks first). A translation is used as it is written; correct it in the file.
A table in the earlier format (version 2) is written in this one.

```text
      --source <language>  the language the sentences are written in, for a table not made yet (tr, en, pt-BR)
      --add <language>     a language to translate into: its file is made (may be given more than once)
      --translate          translate what is empty, with the environment's ai module (-P/-E, or palbase use)
      --prune              take the sentences the code no longer calls out of every file
```

### `palbase run`

Run a command with the environment's address and your own key in its environment, nothing written to disk

```sh
palbase run [--db <database>] [--no-push] -- <command> [args…]
```

palbase run -- bun dev, palbase run -- npm test: the app reads the project's development secrets at boot (PALBASE_SECRETS=development). A production secret's value is never read back: only the machines that start with it are given it.
--db main gives it that database of the project as well (PALBASE_DB_URL), as the app role a machine connects as, with the password this computer holds.
While it runs, the app's palbase/skills/ and palbase/mcp.json go into the environment's project scope, as the CLI's, and again as they change — what its machines sync as they start (--no-push: neither).

```text
      --db <database>  a database of the project the app is given (PALBASE_DB_URL)
      --no-push        push neither palbase/skills/ nor palbase/mcp.json
```

### `palbase test`

Run the backend's tests as the platform does before a build goes out: test users made for the run and deleted after, `PALBASE_TEST_*` in the command's environment

```sh
palbase test [--machine <name>] [--users <names>] [--base-url <url>] [--secrets development|production] [-- <command> [args…]]
```

palbase test --machine backend --base-url http://localhost:8080: the machine's own test command and test users, as the platform runs them before each build of it rolls out.
palbase test --users alice,bob --base-url http://localhost:8080 -- bun test: api.signInAs("alice") acts as a test user made for this run.
The command gets what palbase run gives it, and PALBASE_TEST_AUTH_URL (the environment's address), PALBASE_TEST_IDENTITIES (the run's test users, each with its token) and, with --base-url, PALBASE_TEST_BASE_URL (where the app under test answers; without it HTTP tests skip themselves).
The test users are deleted when the command ends, however it ends — Ctrl-C too: the command is stopped, they are deleted, and palbase test ends as the signal would have.
With PALBASE_TOKEN (an environment's token needs the scope auth:test-users) the test users are made and deleted with the token, and no key is made: the command gets no PALBASE_SECRET_KEY, so test the app where it is deployed — palbase test --users alice,bob --base-url `https://<ref>.app.palbase.studio` -- bun test ./tests (the machine named backend; `https://<name>-<ref>.app.palbase.studio` for another, as machines:list shows).

```text
      --machine <name>  a machine whose test command (when no command is given) and test users (when --users is not) are run
      --users <names>   the test users to make for the run, comma-separated
      --base-url <url>  where the app under test answers (http://localhost:8080)
```

### `palbase campaigns`

List the environment's multi-channel broadcast campaigns

```sh
palbase campaigns
```

### `palbase ads`

The placements the environment's apps show ads at, with their last seven days

```sh
palbase ads
```

### `palbase journeys`

The environment's journeys: each one's key, name, status, way in, and when it was published

```sh
palbase journeys [--status draft|live|stopped]
```

```text
      --status <status>  draft, live or stopped alone
```

## `env`

### `palbase env:pull`

Write what the backend needs to run here into .env.local: the environment's address and your own key — no secret's value

```sh
palbase env:pull [--file <path>]
```

The app reads the project's development secrets at boot (PALBASE_SECRETS=development); their names are listed as comments: set one in the file to override it. A production secret's value is never read back: only the machines that start with it are given it.
The key is yours (CLI — you (this computer)), good for 30 days, made again by env:pull and run; palbase logout revokes it.
Only the block between the palbase markers is written; the rest of the file stays as it is.

```text
      --file <path>  the file (default .env.local)
```

### `palbase env:tokens:list`

The environment's live tokens, by their hint (never their values)

```sh
palbase env:tokens:list
```

### `palbase env:tokens:create`

Mint a token of the environment for a program (an AI agent): your role in this environment alone, a few hours; shown this once

```sh
palbase env:tokens:create [--scope <scope>[,<scope>]] [--minutes <n>] [--name <name>]
```

It does in this environment what your role does — as your own CLI would — but never makes or shows a standing credential (a key, a token), changes people or roles, or deletes a project or an environment; nothing beyond this environment.
--scope narrows it to what it names, a read as much as a change. A module by its name: `<module>:read` reads it, `<module>:write` does everything its calls do — ads, ai, analytics, auth, cache, calls, campaigns, commerce, content, databases, domains, experiments, flags, games, journeys, messaging, notify, palpay, pipelines, realtime, secrets, simulators, sites, stores, support, wallet.
Parts of a module: machines:read the machines, their builds, crons, queues and pull requests' previews; machines:logs their logs; machines:previews opens a pull request's preview again; machines:deploy, sites:deploy and stores:deploy ship what is there already; machines:write everything of the machines; storage:read and storage:write a bucket's files, storage:manage the buckets too; workspaces:read and workspaces:write a workspace's files, workspaces:manage the workspaces too; secrets:read-names the secrets' names without their values; apps:sync what palbase apps:sync reads; auth:test-users the test users alone; support a question to Palbase's support line (palbase support:ask).
palpay:accounts connects the accounts your money goes to and carries the shop's configuration from one environment to another: only a token it was named for does, not one of palpay:write nor one that is not narrowed.
What ships — machines:deploy, machines:write, pipelines:write, sites:deploy, sites:write, stores:deploy, stores:write — is refused for a production environment.
Give it to the program as PALBASE_TOKEN: the CLI acts in this environment alone with it. It ends after --minutes (default 60, at most 240), and with what minted it.

```text
      --scope <scope>  narrow it to these, above (comma-separated, or given again); none: your role
      --minutes <n>    how long it lives (default 60, at most 240)
      --name <name>    what it is for, as the environment lists it
```

### `palbase env:tokens:revoke`

Revoke an environment's token (by its id; with PALBASE_TOKEN an environment's token, `self` revokes it): refused from its next request on

```sh
palbase env:tokens:revoke <id|self>
```

## `types`

### `palbase types:pull`

Write the environment's secret, flag and bucket names into palbase/palbase-env.d.ts as types: Secrets.get, RemoteConfig and Storage.buckets take them and no other

```sh
palbase types:pull [--file <path>] | --include content --target typescript|swift|kotlin [--from <schema.json>] [--check]
```

The names of the environment's secrets (both production and development sets), leaving out platform- and process-owned variables (`PALBASE_*`, `NODE_*`, `PG*` …), every flag, and each bucket with its renditions (`Storage.buckets.<name>.getPublicUrl(path`, { variant })) — never a value.
Only the block between the palbase:stack markers is written; the rest of the file stays as it is. Run it again when a name is added or taken away.
With --include content it writes types for the entries of a content schema instead: from the file --from names, without a network, or from the environment's active schema.

```text
      --file <path>        the file (default palbase/palbase-env.d.ts, or palbase/content/types.ts, ContentTypes.swift or ContentTypes.kt with --include content)
      --include <content>  generate types for content entries
      --from <path>        with --include content: read this schema file instead of the environment
      --target <language>  with --include content: typescript, swift or kotlin
      --package <name>     with --target kotlin: the package (default studio.palbase.content)
      --check              with --include content: fail when the file is out of date, write nothing
```

## `orgs`

### `palbase orgs:list`

Your organizations and your role in each

```sh
palbase orgs:list
```

### `palbase orgs:create`

Make an organization; you are its owner

```sh
palbase orgs:create <name>
```

With an account token in PALBASE_TOKEN, the token's maker is its owner and the token its admin: one organization more the token reaches.

### `palbase orgs:members:list`

An organization's members, and the invitations still open (for its admins)

```sh
palbase orgs:members:list
```

```text
      --org <org>  the organization (name or id); needed when you are in more than one
```

### `palbase orgs:members:invite`

Invite someone to an organization by email; they accept in Studio

```sh
palbase orgs:members:invite <email> [--role admin|member]
```

```text
      --org <org>    the organization (name or id)
      --role <role>  admin or member (default member)
```

### `palbase orgs:members:remove`

Take a member (by email or user id) or an open invitation out of an organization

```sh
palbase orgs:members:remove <email|user-id>
```

```text
      --org <org>  the organization (name or id)
```

### `palbase orgs:audit`

Who changed what at an organization's environments, through Studio or the CLI, newest first — its admins'

```sh
palbase orgs:audit [--org <org>] [--limit <n>]
```

A module keeps a change made through Studio as Studio's key's: this says whose it was. What was sent is not kept.

```text
      --org <org>  the organization (name or id)
      --limit <n>  how many at most (default 50)
```

### `palbase orgs:billing`

Who pays for an organization, how its payment account stands, and each project's plan, month and limit — its environments together

```sh
palbase orgs:billing [--org <org>]
```

A member reads the plans, what was used and who pays; the money (amounts, the card) is an owner's or an admin's.

```text
      --org <org>  the organization (name or id; the one of the project chosen here, or your only one)
```

### `palbase orgs:billing:charges`

A month's charges, by project and item — used, at the price table, charged past each project's free quota — and what each of its environments used, as a table or as CSV

```sh
palbase orgs:billing:charges [--period <YYYY-MM>] [--csv] [--org <org>]
```

--csv prints the CSV Studio downloads.

```text
      --org <org>         the organization (name or id; the one of the project chosen here, or your only one)
      --period <YYYY-MM>  the month (this one by default)
      --csv               print it as CSV
```

### `palbase orgs:billing:invoices`

The invoices of an organization's payment account — each month's charge, each charge at its threshold, each domain name bought and money put on an ad: Stripe makes one of each, and emails it

```sh
palbase orgs:billing:invoices [--org <org>]
```

```text
      --org <org>  the organization (name or id; the one of the project chosen here, or your only one)
```

### `palbase orgs:billing:project`

A project's place in the bill — its plan and its month's limit, all its environments' — read, or changed

```sh
palbase orgs:billing:project [-P <project>] [--plan free|pay_as_you_go] [--limit <usd>|none]
```

With no flag it shows the project: its plan, limit and month, item by item, and what each of its environments used.
A project is billed as one: its environments' usage together, past its one free quota. Pay as you go: what it uses past its free quota is owed to the payment account that pays for its organization (palbase orgs:billing:payer), charged at the month's end and as it comes to the account's threshold — and every environment of it, a new one too, has the paid sizes. A project is moved to it only while its organization is paid for by an account with a card.
At its limit it is Free until the month ends; the organization's other projects go on.
In an organization that is not billed a project starts Free too, held to the free quotas, and is moved to Pay as you go with no payment account and no card: it is then priced and billed to no one, with the paid sizes, and its limit holds nothing — its owners and admins are emailed as its month nears it and when it passes it.

```text
      --plan <free|pay_as_you_go>  Free (charged nothing, held to the free quotas) or Pay as you go (what its environments use past its free quota is charged)
      --limit <usd|none>           at most this much a month; none for no limit
```

### `palbase orgs:billing:env`

An environment frozen or thawed — its requests refused, its machines and databases stopped, its data kept

```sh
palbase orgs:billing:env [<project/env | ref>] --frozen yes|no [-y]
```

Frozen, its requests are refused and its machines and databases stopped, its data kept; only what it stores is charged, with its project. Freezing asks first; -y does not.
Its plan and its limit are its project's: palbase orgs:billing:project.

```text
      --frozen <yes|no>  frozen: its requests refused, its machines and databases stopped, its data kept
```

### `palbase orgs:billing:payer`

Link an organization to the payment account that pays for it — an organization of yours whose account it is — or to none

```sh
palbase orgs:billing:payer <account org | none> [--org <org>]
```

One payment account pays for many organizations: it is charged for what each one's projects on Pay as you go owe, in one invoice a month (palbase orgs:billing:report).
An admin of the organization who also manages the account (an owner or an admin of its organization) links it — or their account token. With none, its projects on Pay as you go go Free; what they owed so far stays the account's.

```text
      --org <org>  the organization (name or id; the one of the project chosen here, or your only one)
```

### `palbase orgs:billing:paid`

The organizations an organization's payment account pays for — its managers'

```sh
palbase orgs:billing:paid [--org <org>]
```

```text
      --org <org>  the organization (name or id; the one of the project chosen here, or your only one)
```

### `palbase orgs:billing:report`

A payment account's month: each organization it paid for, each project, what it owes — as a table or as CSV (item by item, and each environment's units)

```sh
palbase orgs:billing:report [--period <YYYY-MM>] [--csv] [--org <org>]
```

What an organization that pays for its own customers' organizations bills them by: --csv gives each item of each project, what the account is charged for it (owed), and what each of its environments used.

```text
      --org <org>         the organization (name or id; the one of the project chosen here, or your only one)
      --period <YYYY-MM>  the month (this one by default)
      --csv               print it as CSV
```

### `palbase orgs:ads`

What an organization's apps earned with ads, what became of it and where it goes

```sh
palbase orgs:ads [--org <org>]
```

For its owners and admins. A project's months are in palbase ads:earnings.

```text
      --org <org>  the organization (name or id; the one of the project chosen here, or your only one)
```

### `palbase orgs:ads:payout`

Say where what an organization earns with ads goes, from the next closed month on

```sh
palbase orgs:ads:payout bill|ads|bank [--holder <name> --iban <iban> [--person] [--city <city> --country <code>] [--street <street> --postal-code <code>]] [--org <org>]
```

bill: comes off the next Palbase invoice. ads: waits until you put it on an ad. bank: is paid on the 21st of the next month, from $50 on.
A bank account is the organization's own, with its holder's name exactly as the bank knows it; --person when the account is a person's, not a company's. A person at this terminal says yes to it, and the organization's owners and admins get an email.
The money arrives in the currency of the account. A bank in Switzerland or Liechtenstein asks for the city and the country the holder is in, one in Israel for the whole address.

```text
      --holder <name>       bank: the account holder, the organization's name as the bank has it
      --iban <iban>         bank: the IBAN of the account
      --person              bank: the account is a person's, not a company's: --holder is their first and last name
      --street <street>     bank: the holder's street and number, for an account in Israel
      --city <city>         bank: the holder's city, for an account in Switzerland, Liechtenstein or Israel
      --postal-code <code>  bank: the holder's postal code, for an account in Israel
      --country <code>      bank: the holder's country, as CH, for an account in Switzerland, Liechtenstein or Israel
      --org <org>           the organization (name or id; the one of the project chosen here, or your only one)
```

## `tokens`

### `palbase tokens:list`

An organization's access tokens (PALBASE_TOKEN for CI and agents): name, role, when they end and were last used — never their values

```sh
palbase tokens:list
```

```text
      --org <org>  the organization (name or id)
```

### `palbase tokens:create`

Make an access token of an organization for CI or an agent; its value is shown this once

```sh
palbase tokens:create <name> [--role member|admin] [--days <n>]
```

Give it to the CI as the secret PALBASE_TOKEN: the CLI acts with it in place of a sign-in. It reaches its organization's projects and environments at its role, and nothing of its people or tokens.
It ends after --days (default 90, at most 365), and goes when it is revoked or when the one who made it leaves the organization.

```text
      --org <org>    the organization (name or id)
      --role <role>  member (default) or admin: what it may change
      --days <n>     how many days it is good for (default 90)
```

### `palbase tokens:revoke`

Revoke an organization's access token (by its name or id): refused from its next request on

```sh
palbase tokens:revoke <name|id>
```

```text
      --org <org>  the organization (name or id)
```

## `account`

### `palbase account:tokens:list`

Your account tokens (for a program that opens organizations): name, how many organizations they reach, when they end and were last used — never their values

```sh
palbase account:tokens:list
```

### `palbase account:tokens:create`

Make an account token for a program that opens organizations; its value is shown this once

```sh
palbase account:tokens:create <name> [--days <n>]
```

Give it to the program as its secret (PALBASE_TOKEN, or palbase/cloud's token): it opens organizations — you their owner, the token their admin — and builds projects and environments there.
It reaches only the organizations it opened, never your others; it makes no token or key and changes no one's place. It ends after --days (default 90, at most 365), when it is revoked, and, in an organization, when you leave it.

```text
      --days <n>  how many days it is good for (default 90)
```

### `palbase account:tokens:revoke`

Revoke one of your account tokens (by its name or id): refused from its next request on; the organizations it opened stay yours

```sh
palbase account:tokens:revoke <name|id>
```

## `projects`

### `palbase projects:list`

Every project of your organizations, with its environments

```sh
palbase projects:list
```

### `palbase projects:create`

Make a project with its first environment (main), and print its keys

```sh
palbase projects:create <name> [--org <org>] [--env-name <name>]
```

The first environment is the project's production one: its slug is always main.
Its secret key is printed this once; keys:create makes more.

```text
      --org <org>        the organization (name or id)
      --env-name <name>  what the first environment is called on screen (default Production)
```

### `palbase projects:delete`

Delete a project and every environment of it

```sh
palbase projects:delete <project> [-y]
```

Its environments' data goes with them (the platform keeps it a week to bring back).

## `envs`

### `palbase envs:list`

A project's environments (the project chosen here, or -P)

```sh
palbase envs:list
```

### `palbase envs:create`

Add an environment to a project (staging, a developer's own)

```sh
palbase envs:create <slug> [--name <name>] [--from <env>]
```

Each environment is a project of its own on the platform: its users, data and keys are its own.
--from opens it with another environment's module settings (palbase config:copy: secrets are named, not copied).
Machines, databases and sites are the project's, each bound to one environment: a new environment opens with its settings alone, and one is made bound to it (machines:create -E `<slug>`) or moved there (machines:move `<name>` --to `<slug>`).

```text
      --name <name>  what it is called on screen (default: the slug)
      --from <env>   open it with this environment's settings (slug or ref)
      --with-cloud   refused: machines, databases and sites are the project's, and no environment opens with copies of them
```

### `palbase envs:delete`

Delete an environment of a project, with its data

```sh
palbase envs:delete <slug> [--delete-bound | --move-to <env>]
```

A project's machines, databases and sites are the project's, each bound to one environment. What is bound to the environment deleted is deleted with it (--delete-bound), or moved to another environment of the project first (--move-to `<slug>`); with neither and something bound to it, a person at the terminal is asked, and anything else is refused with what is bound.
Moved, they keep their data and answer throughout, and their old addresses keep working: the environment is deleted once each is up where it moved. The passwords this computer holds for its databases go with them.

```text
      --delete-bound   delete the machines, databases and sites bound to it with it
      --move-to <env>  move its machines, databases and sites to this environment of the project (its slug) before it is deleted
```

## `keys`

### `palbase keys:list`

The environment's API keys (never their values)

```sh
palbase keys:list
```

### `palbase keys:create`

Make an API key of the environment; its value is shown this once

```sh
palbase keys:create --kind publishable|secret [--label <label>]
```

```text
      --kind <kind>    publishable (ships in apps) or secret (servers only)
      --label <label>  what it is for, as Studio lists it
```

### `palbase keys:revoke`

Revoke an API key of the environment; what holds it is refused from then on

```sh
palbase keys:revoke <key-id>
```

## `auth`

### `palbase auth:settings:get`

The environment's auth settings: passwords, email confirmation, sessions, tokens, passkeys, risk

```sh
palbase auth:settings:get
```

### `palbase auth:settings:set`

Change auth settings: key=value, a value read as JSON when it is JSON (12, true, ["https://…"])

```sh
palbase auth:settings:set <key=value>…
```

Text needs no quotes (site_url=https://shop.example); quote text that reads as JSON: from_name='"123"'.
app_name=Koz names your app in its invitations ("Koz invited you"); app_name= clears it.
The change is made on the revision read: one made beside it in the meantime (Studio, another terminal) is refused, not overwritten.
palbase auth:settings:get lists the keys.

### `palbase auth:providers:list`

The sign-in methods: email, phone and the social providers, whether each is on, their clients, stored secrets (by name) and callback URLs

```sh
palbase auth:providers:list
```

Each social provider but Game Center and Play Games, which sign in on the device, sends its people back to a callback at the address the environment signs in at — its own, or one of its own domains (auth:domains): register it at the provider (Google's Authorized redirect URIs, Apple's Services ID Return URLs, Microsoft's and GitHub's redirect URIs).

### `palbase auth:providers:set`

Turn a sign-in provider on or off and set it up: its client, its secret (from stdin), phone codes

```sh
palbase auth:providers:set <provider> [--enable|--disable] [setting=value…] [--client-id <id>] [--secret-stdin] …
```

email is always on. phone: --enable/--disable, and its code settings as setting=value (allow_signups, otp_ttl_seconds, otp_max_attempts, sender, sms_second_factor).
google, apple, github, microsoft: --client-id sets the browser client --client names (default web), made when the provider has none of that name.
--secret-stdin reads the client's secret from stdin (Apple: the .p8 signing key, with --team-id and --key-id) and keeps it under --credential (default: the provider's name). It is never taken from the command line and never printed.
--clients-file replaces the provider's clients with the file's {"browser_clients": […], "native_clients": […]} (native apps, several clients).
game_center, play_games: their apps are native_clients, from --clients-file. Play Games has a secret, its Google client's (--secret-stdin); Game Center has none.

```text
      --enable               turn it on
      --disable              turn it off
      --client <key>         the browser client --client-id, --return-uri and the secret go to (default web)
      --client-id <id>       the provider's id of your app (Google web client id, Apple services id, Microsoft application id, GitHub client id)
      --return-uri <url>     where your app is sent back after sign-in (repeat it; replaces the list)
      --application <key>    the application the client is for (default app)
      --variant <name>       the build variant the client is for (default release)
      --directory <tenant>   microsoft: a tenant id, organizations, consumers or common (default common)
      --secret-stdin         read the client's secret (Apple: the .p8 key) from stdin
      --credential <key>     the name the secret is kept under (default: the provider's)
      --team-id <id>         apple: your team's id, with --secret-stdin
      --key-id <id>          apple: the signing key's id, with --secret-stdin
      --clients-file <path>  replace the provider's clients with the file's (JSON)
```

### `palbase auth:providers:disable`

Turn a sign-in provider off (phone, google, apple, github, microsoft, game_center, play_games); its clients and secrets stay

```sh
palbase auth:providers:disable <provider>
```

### `palbase auth:providers:secret:delete`

Delete a sign-in provider's stored secret by its name; one a client still uses is refused

```sh
palbase auth:providers:secret:delete <name>
```

### `palbase auth:domains`

The environment's own domains — auth.example.com — its sign-in answers at: whether each answers, what its DNS still needs, and where the environment signs in

```sh
palbase auth:domains
```

A domain of your own answers the environment's sign-in — its social providers' callbacks, its OpenID provider, its pages, its passkeys — so Google's consent screen, Apple's, the passkey sheet and your users' browsers show it, not the platform's address.
It says where the environment's passkeys are saved: while it has none they follow where it signs in, and the first one saved keeps them there for good.

### `palbase auth:domains:add`

Have the environment's sign-in answer at a subdomain of your own too (auth.example.com)

```sh
palbase auth:domains:add <host> [--api]
```

It answers once its DNS points at the platform (a CNAME) and says it is this environment's (the TXT record): both are printed. A subdomain only — your domain itself is your app's.
Then register its callback URLs at each social provider (printed), and move sign-in to it: palbase auth:domains:use `<host>`.
It counts among the project's domains, every environment's together.

```text
      --api  answer the environment's whole API there, not its sign-in alone
```

### `palbase auth:domains:use`

Sign the environment's people in at one of its own domains — or, with --none, at its own address again

```sh
palbase auth:domains:use <host> | --none
```

It holds at once: a social sign-in begun after it sends its provider back to the domain's callback, which the provider must know first (auth:domains prints them) — one that does not refuses the sign-in. The environment's emails and pages name the domain, and an OpenID client that discovers it is answered as it.
Its own address keeps answering as before: a session begun there, and your backend's checks of its tokens, go on.
While the environment has no passkey saved, its passkeys follow: the passkey sheet names the domain, and the first one saved keeps them there for good. An iOS app lists `webcredentials:<host>` in its Associated Domains — palbase apps:sync writes it — so sync and ship a build first.

```text
      --none  sign in at the environment's own address
```

### `palbase auth:domains:remove`

Stop the environment's sign-in answering at one of its own domains: at once, and another environment may add it

```sh
palbase auth:domains:remove <host>
```

The one it signs in at is kept: move sign-in first (auth:domains:use).
The one the environment's passkeys are saved at is kept while it has any: they sign in only there.

### `palbase auth:roles:list`

The environment's roles: their permissions, which one new users get, how many users hold each

```sh
palbase auth:roles:list
```

### `palbase auth:roles:set`

Make a role, or change one: its permissions (the list is replaced), description, whether new users get it

```sh
palbase auth:roles:set <name> [--permissions <a.b,c.d>] [--description <text>] [--default yes|no]
```

```text
      --permissions <list>  resource.action permissions, comma-separated or repeated; replaces the list ("" for none)
      --description <text>  what the role is for
      --default <yes|no>    whether new users get it (one role at most)
```

### `palbase auth:roles:delete`

Delete a role; one users hold is deleted only with --force, and is taken from them

```sh
palbase auth:roles:delete <name> [--force]
```

```text
      --force  delete it although users hold it
```

### `palbase auth:roles:preview`

Preview which grants change and how many users gain or lose an effective permission

```sh
palbase auth:roles:preview <name> --permissions <a.b,c.d>
```

```text
      --permissions <list>  the proposed list, comma-separated or repeated. Use "" to preview removing all grants
```

### `palbase auth:permissions:list`

List declared permissions, undeclared names in use and whether the catalog is enforced

```sh
palbase auth:permissions:list
```

### `palbase auth:permissions:set`

Declare a permission or edit its description

```sh
palbase auth:permissions:set <resource.action> [--description <text>]
```

```text
      --description <text>  what this permission allows
```

### `palbase auth:permissions:delete`

Remove a declared permission once no role uses it

```sh
palbase auth:permissions:delete <resource.action>
```

### `palbase auth:permissions:strict`

Require every role permission to be declared, or allow undeclared names again

```sh
palbase auth:permissions:strict <yes|no>
```

### `palbase auth:permissions:types`

Write the environment’s permission and role names to palbase/auth-permissions.d.ts for TypeScript

```sh
palbase auth:permissions:types
```

### `palbase auth:permissions:history`

Show recent role and permission changes with the actor and changes to grants

```sh
palbase auth:permissions:history [--user <id>] [--role <name>] [--permission <name>] [--limit <n>] [--cursor <cursor>]
```

```text
      --permission <name>  a permission such as orders.refund
      --role <name>        an application role
      --user <id>          only assignments for this user
      --limit <n>          changes per page, 1 to 200
      --cursor <cursor>    next_cursor from a previous page
```

### `palbase auth:users:permissions`

Show a user’s effective permissions, the roles granting them and the reason for a permission decision

```sh
palbase auth:users:permissions <user-id> [--permission <name>] [--role <name>]
```

```text
      --permission <name>  a permission such as orders.refund
      --role <name>        an application role
```

### `palbase auth:hooks:list`

The blocking hooks: what auth calls, and waits for, before a sign-up, a sign-in, a token

```sh
palbase auth:hooks:list
```

### `palbase auth:hooks:create`

Register a blocking hook; its signing secret is printed this once

```sh
palbase auth:hooks:create --event <event> --url <url> [--failure-mode deny|allow] [--timeout <ms>] [--disable]
```

```text
      --event <event>              before.user.create, before.login, before.token.issue, … (the module lists them)
      --url <url>                  the https endpoint auth calls and waits for
      --failure-mode <deny|allow>  what auth does when the hook does not answer in time (default deny)
      --timeout <ms>               how long auth waits, 100–5000 ms (default 5000)
      --disable                    register it turned off
```

### `palbase auth:hooks:update`

Change a blocking hook: its event, endpoint, timeout, failure mode, on or off (its secret stays)

```sh
palbase auth:hooks:update <id> [--event …] [--url …] [--failure-mode …] [--timeout …] [--enable|--disable]
```

```text
      --event <event>              before.user.create, before.login, before.token.issue, … (the module lists them)
      --url <url>                  the https endpoint auth calls and waits for
      --failure-mode <deny|allow>  what auth does when the hook does not answer in time (default deny)
      --timeout <ms>               how long auth waits, 100–5000 ms (default 5000)
      --enable                     turn it on
      --disable                    turn it off
```

### `palbase auth:hooks:delete`

Delete a blocking hook; auth stops calling it

```sh
palbase auth:hooks:delete <id>
```

### `palbase auth:oauth-clients:list`

The OAuth clients of the environment's OpenID provider (apps that sign in with your users' accounts)

```sh
palbase auth:oauth-clients:list
```

### `palbase auth:oauth-clients:create`

Register an OAuth client; a confidential client's secret is printed this once

```sh
palbase auth:oauth-clients:create <name> [--public] [--redirect-uri <url>…] [--grant <type>…] [--scope <scope>…] [--client-id <id>]
```

```text
      --public              a public client (a CLI, a mobile app): it has no secret
      --redirect-uri <url>  where it may send the browser back (repeat it)
      --grant <type>        authorization_code (default), refresh_token, client_credentials, urn:ietf:params:oauth:grant-type:device_code
      --scope <scope>       what it may ask for (default openid, profile, email)
      --client-id <id>      a client_id to use as it is (default: a random one)
```

### `palbase auth:oauth-clients:delete`

Delete an OAuth client (by its id or its client_id)

```sh
palbase auth:oauth-clients:delete <id|client-id>
```

### `palbase auth:import`

Bring users over with what they sign in with: ids, addresses, password hashes, providers, second factors, passkeys, open sessions

```sh
palbase auth:import <file|folder> [--pepper-stdin]
```

A folder holds import bodies, one a file (users-0001.json…, each without its pepper); a file holds one such body, JSON lines (a user each) or one JSON array.
Password and recovery-code hashes keep the source's pepper: give it on stdin with --pepper-stdin — never on the command line.
Users go 1000 a call. One refused does not stop the others; a user whose id or address the project has is refused, never overwritten.

```text
      --pepper-stdin  read the source's pepper from stdin
```

### `palbase auth:users:list`

The environment's users: id, email, verified, last sign-in; --banned for the banned alone, --email for one address's account

```sh
palbase auth:users:list [--banned] [--limit <n>] | --email <address>
```

```text
      --banned           only the banned
      --limit <n>        how many at most (default 100)
      --email <address>  the account whose address it is: a whole address, in any case
```

### `palbase auth:users:get`

One user: their email and phone, how they sign in, whether verified or banned, their roles

```sh
palbase auth:users:get <user-id>
```

### `palbase auth:users:create`

Make a user with an email and a password (read from stdin, never the command line)

```sh
palbase auth:users:create <email> [--verified]
```

```text
      --verified  their email is taken as verified
```

### `palbase auth:users:invite`

Invite a person to an account of the environment: Palbase emails them a link that sets its password, valid 7 days

```sh
palbase auth:users:invite <email> [--no-email] [--redirect-to <url>] [--locale <tag>]
```

An address no account has gets one, invited: it has no password, and cannot sign in with one, until the person sets it from the link. An account invited that has not taken it up is invited again: a new link, the earlier ones no longer open it, seven days from now. An address with an account is refused with that account's id: nothing is sent and its password is left as it is — give it what you invited it for yourself (a role: the admin API's PUT /admin/users/{uid}/roles/{role}).
The link opens Palbase's page at the environment's own address, where the person chooses the password; --redirect-to sends it to a page of your app's on the redirect allow-list instead, which takes the token to POST /auth/invitations/accept.
--no-email sends nothing and prints the link, for you to deliver: it sets the account's password, so give it to the person alone.

```text
      --no-email           send nothing: print the link, for you to deliver
      --redirect-to <url>  a page of your app's, on the redirect allow-list, the link opens instead of Palbase's
      --locale <tag>       the email's and the page's language: en, tr (default: the environment's)
```

### `palbase auth:users:delete`

Delete a user: their account, sessions and sign-ins go; backends hear user.deleted

```sh
palbase auth:users:delete <user-id>
```

### `palbase auth:users:ban`

Ban a user: their sessions end and they cannot sign in until unbanned

```sh
palbase auth:users:ban <user-id> [--reason <text>]
```

```text
      --reason <text>  why (kept with the ban)
```

### `palbase auth:users:unban`

Let a banned user sign in again

```sh
palbase auth:users:unban <user-id>
```

### `palbase auth:users:roles:list`

The roles a user holds

```sh
palbase auth:users:roles:list <user-id>
```

### `palbase auth:users:roles:grant`

Give a user a role of the environment; giving one they hold changes nothing

```sh
palbase auth:users:roles:grant <user-id> <role>
```

Roles belong to the environment. Use palbase auth:roles:list to see them and palbase auth:roles:set to define one. Permission checks use the current grants on each request. The token's role describes the database identity.

### `palbase auth:users:roles:revoke`

Take a role back from a user; taking one they do not hold changes nothing

```sh
palbase auth:users:roles:revoke <user-id> <role>
```

Roles belong to the environment. Use palbase auth:roles:list to see them and palbase auth:roles:set to define one. Permission checks use the current grants on each request. The token's role describes the database identity.

### `palbase auth:users:sign-out`

End every session of a user's: each device signs in again

```sh
palbase auth:users:sign-out <user-id>
```

### `palbase auth:users:export`

Everything the environment holds about one user, as the law lets them ask for it (GDPR art. 15/20): JSON

```sh
palbase auth:users:export <user-id> [--out <file>]
```

```text
      --out <file>  write it here instead of to standard output
```

### `palbase auth:audit`

Who did what in the environment's auth, newest first: sign-ins, changes to users and settings, admin actions

```sh
palbase auth:audit [--event <type>] [--limit <n>]
```

```text
      --event <type>  only this kind of event (user.login, admin.user.update…)
      --limit <n>     how many at most (default 50)
```

### `palbase auth:audit:verify`

Whether the audit trail is whole: each event chained to the one before, none changed or taken out

```sh
palbase auth:audit:verify
```

### `palbase auth:audit:export`

The audit trail as a file: JSON lines or CSV, a span of it, one kind of event

```sh
palbase auth:audit:export [--format ndjson|csv] [--from <time>] [--to <time>] [--event <type>] [--out <file>]
```

```text
      --format <ndjson|csv>  JSON lines (default) or CSV
      --from <time>          from this time on (RFC 3339: 2026-10-01T00:00:00Z)
      --to <time>            up to this time
      --event <type>         only this kind of event
      --out <file>           write it here instead of to standard output
```

### `palbase auth:signing-keys`

The keys the environment's tokens are signed with: the active one, those still verifying, the retired

```sh
palbase auth:signing-keys
```

### `palbase auth:signing-keys:rotate`

Sign with a new key from now on; tokens the old one signed go on verifying until they end

```sh
palbase auth:signing-keys:rotate
```

### `palbase auth:test-users:list`

The environment's test users (made with its secret key; their tokens say test: true)

```sh
palbase auth:test-users:list
```

### `palbase auth:test-users:create`

Make test users for a suite, of the kind a sign-in asks for: their passwords (and a second factor's key), and with --token an access token each, shown this once; --template has the backend write the data a screen needs for each

```sh
palbase auth:test-users:create [--count <n>] [--token] [--email <address>] [--password <pw> | --passwordless] [--phone <e164> [--otp <code>]] [--email-otp <code>] [--unverified] [--mfa totp|sms|email] [--template <name> [--machine <name>]]
```

A test user signs in as any user does; its tokens say test: true, so a backend can tell them apart. --token gives each an access token at once, for a test that calls the backend as that user.
Its mail and texts are kept for it, read with palbase auth:test-users:messages `<id>` — a sign-in link, a verification or second factor's code: a made address (…@test.invalid) is mailed nothing and a phone texted nothing, while --email with an address of yours gets its mail too.
Of the kind a sign-in asks for: --passwordless (a link, a code or a passkey alone), --unverified (its verification is tested), --phone with its fixed code (--otp, made when left out), --email-otp (a fixed code its email accepts: a reviewer reads no inbox), --mfa (a second factor from the start; totp answers its key once).
--template `<name>` has the backend write the data of its @TestUserTemplate({ name }) for each user — its seed for one account, in its own code (palbase/backend), run on the machine --machine names or the environment's only one, for test users alone. Each user is answered with the rows written, by table, and the commit whose code wrote them. A user is made with its template or not at all: one whose template was not written (no_template, not_a_test_user, template_failed, template_timeout, machine_unavailable) is deleted again, why and what to run next said on stderr and in the JSON's error, and the command ends with 1. At most 10 users at once with a template.
Right after a push the machine may still be building or rolling out its new code: the command waits until it serves — following the build, 30 minutes at most — and makes the users then, so a template you just added is found. A build that fails makes no user.
palbase auth:test-users:template writes another template for a user made with one; palbase auth:test-users:delete has the template undone before the user is deleted.
A pull request's preview is a machine of the environment's (`<name>-pr<number>`, as machines:list shows) and signs in the environment's users: --machine backend-pr1 has the preview's code write the template, into the preview's own database (`<database>-pr<number>`).

```text
      --count <n>             how many (default 1, at most 100; 10 with --template)
      --token                 an access token for each, too
      --email <address>       its address — one of yours gets its mail too (default: a made …@test.invalid)
      --password <pw>         its password (default: a made one)
      --passwordless          no password: it signs in by a link, a code or a passkey
      --phone <e164>          a verified phone, texted nothing
      --otp <code>            the phone's fixed code, six digits (default: a made one)
      --email-otp <code>      a fixed code its email accepts, six digits
      --unverified            its email unverified
      --mfa <totp|sms|email>  a second factor from the start
      --template <name>       a @TestUserTemplate of the backend's: its data written for each user
      --machine <name>        the machine whose backend has the template (default: the environment's only one)
```

### `palbase auth:test-users:messages`

A test user's mail and texts of the last 7 days, the 50 newest first: to whom, the code and the link each carried

```sh
palbase auth:test-users:messages <user-id> [--channel email|sms]
```

What a flow sent the user — a sign-in link, a verification or second factor's code, the project's own mail — is kept for it: a test reads the code or link here. --json answers each whole: its subject, text, HTML and the variables its template had.
A user who is no test user is refused (not_a_test_user): no one else's mail is kept.

```text
      --channel <email|sms>  only this channel's
```

### `palbase auth:test-users:address`

An address for an app's sign-up to be tested with: the account a sign-up with it opens is a test user, its mail kept for palbase auth:test-users:messages

```sh
palbase auth:test-users:address
```

The address (signup-…@test.invalid) is typed into the app's sign-up form: the account it opens is a test user — its tokens say test: true, it is not counted as an active user, its verification mail is kept, never sent. Used once.
It holds a place of the environment's test-user cap until it is used, or lapses a day after it was made. A sign-up with any other address opens an ordinary user.

### `palbase auth:test-users:template`

Have the backend write a @TestUserTemplate's data for a test user made with a template — the same one again answers what it wrote then

```sh
palbase auth:test-users:template <user-id> <template> [--machine <name>]
```

The user is one auth:test-users:create --template made on that machine: a test user is the machine's that made it. Asked again for a template it wrote, the platform answers what it wrote then, and the backend is not called: a template runs once for a user. The answer names the commit that wrote it — and when the machine serves other code now, says so: its rows are the older code's, and a new test user has the serving code's data.
Right after a push it waits, as auth:test-users:create does, until the machine serves its newest code.

```text
      --machine <name>  the machine whose backend has the template (default: the environment's only one)
```

### `palbase auth:test-users:delete`

Delete a test user — one made with a template has the backend undo it first

```sh
palbase auth:test-users:delete <user-id> [--machine <name>]
```

A test user made with --template is deleted through the machine that made it: the backend's undo of each template runs first — a template with none, or one the serving code no longer has, leaves its data to user.deleted (what ownedByUser() owns goes with the user), and a warning says that undo did not run — and an undo that fails keeps the user, for the delete to be asked again. Any other test user is deleted at once.
A pull request preview's test users (made with --machine `<name>-pr<number>`) are deleted with the preview: its own database, their data, went with it.
Without --machine the environment's machines are asked which made the user; a token that does not list the machines deletes it at once, its templates left to user.deleted.

```text
      --machine <name>  the machine that made the user with a template (default: whichever did)
```

## `storage`

### `palbase storage:buckets:list`

The environment's buckets: who may read and write each, the largest file and the types it takes

```sh
palbase storage:buckets:list
```

### `palbase storage:buckets:get`

A bucket's declaration in full, with its renditions

```sh
palbase storage:buckets:get <bucket>
```

### `palbase storage:buckets:set`

Make a bucket, or change one: who reads it, what an app's users store in it, its limits, its renditions

```sh
palbase storage:buckets:set <bucket> [--public|--private] [--users-read none|owner|users] [--users-write none|owner] [--user-quota <size>] [--guests yes|no] [--max-size <size>] [--types <a/b,c/*>] [--variants-file <path>] [--video 360|540|720|1080|off] [--transcribe on|off] [--moderation report|block|off] [--dry-run] [--revision <revision>]
```

What is not given is kept as it is (a new bucket: private, closed to the app's users, the platform's size, any type, no rendition, videos off, captions as given, looked at by nobody).
--video goes for the videos put in it from then on: palbase storage:files:video has one made ready that was there before.
--transcribe goes for the videos the bucket makes ready (--video), from then on: their sound is sent to an AI provider, and its length is billed to the AI usage of the project. palbase storage:files:video has one written down that was there before.
--moderation goes for the pictures and videos put in it from then on, which are sent to an AI provider to be looked at. What is found waits at palbase storage:reports.
The change goes on the revision that was read: one made by someone else meanwhile is refused (bucket_changed), not overwritten.
--dry-run says what would change and the revision it was worked out on; --revision holds the change to that revision.

```text
      --public                anyone may read its files, by their address
      --private               its files are read with links, and by the app's users as --users-read says
      --users-read <who>      what a signed-in user reads with their own token: none, owner (their own files) or users (every file)
      --users-write <who>     none, or owner: a signed-in user stores, replaces and deletes their own files
      --user-quota <size>     the most one user's files take in it: 500MB, 2GiB
      --guests <yes|no>       whether the same goes for users who did not sign up
      --max-size <size>       the largest file: 10MB, 512KiB, 1GB, bytes, or platform
      --types <list>          the content types it takes, comma-separated (image/* a family); "" for any
      --variants-file <path>  its renditions, a JSON list of { name, width, height, aspect, fit, crop, focus, format, quality, motion }
      --video <pixels>        have every video made ready to play: qualities up to this many pixels on its shorter side, a cover and an MP4; off for none
      --transcribe <on|off>   have what is said in every video written down as its captions, in the language it is said in
      --moderation <what>     have every picture and video looked at for nudity, violence and self-harm: report has what is found wait for your decision, block closes it until then too; off for no look
      --dry-run               say what would change, and change nothing
      --revision <revision>   change it only if it is still at this revision (storage:buckets:get, --dry-run)
```

### `palbase storage:buckets:delete`

Delete an empty bucket (one that still holds files is refused)

```sh
palbase storage:buckets:delete <bucket>
```

### `palbase storage:ls`

A bucket's objects, or those under a prefix: path, size, type

```sh
palbase storage:ls <bucket>[:prefix]
```

### `palbase storage:cp`

Copy files between this computer and a bucket: a file, or a folder whole with -r

```sh
palbase storage:cp <from> <to> [-r] [--owner <user id>] [--idempotency-key <key>]
```

bucket:path names an object of the environment; anything else is a path on this computer.
Up: a file to bucket:path (a path ending in / keeps the file name); with -r, a folder to bucket:prefix, its paths kept.
Down: bucket:path to a file; with -r, every object under bucket:prefix into a folder.
A file over 16 MiB goes up in parts. One that was stopped goes on from what was sent when the command is run again within six days with the key it named.

```text
  -r, --recursive              a folder (up) or a prefix (down), whole
      --idempotency-key <key>  reuse one key across runs for a single upload of the same file
      --owner <user id>        the user uploaded objects belong to (deleted with them)
```

### `palbase storage:rm`

Delete an object, or every object under a prefix with -r

```sh
palbase storage:rm <bucket:path> [-r]
```

```text
  -r, --recursive  every object under the prefix
```

### `palbase storage:url`

A signed download URL for one object

```sh
palbase storage:url <bucket:path> [--expires <seconds>] [--include-blocked]
```

```text
      --expires <seconds>  how long it works (default 3600, at most 604800)
      --include-blocked    also for a file that was closed (storage:files:block): whoever has the URL reads it
```

### `palbase storage:uploads:get`

Check an upload decision and its current source reference

```sh
palbase storage:uploads:get <upload-id>
```

Use the upload ID from @UploadedObject() or X-Upload-Id. A completed result is kept for 24 hours.
Only an accepted, current file has a reference. A missing result leaves the decision unknown.

### `palbase storage:files:get`

A file as storage keeps it: its reference, its addresses, its renditions and why one was not made

```sh
palbase storage:files:get <bucket:path | object id/version>
```

### `palbase storage:files:video`

Have a video made ready to play that was there before its bucket had videos made, or move its cover

```sh
palbase storage:files:video <bucket:path | object id/version> [--cover-at <seconds>]
```

It answers at once: palbase storage:files:get says how far the video is.

```text
      --cover-at <seconds>  the moment its cover shows, from its start: 2.5
```

### `palbase storage:files:captions`

Give a video captions in one language, in place of the ones it had in it, or take them back

```sh
palbase storage:files:captions <bucket:path | object id/version> <language> <file.vtt | --remove> [--label <name>]
```

The file is WebVTT, up to 1 MiB. The language is as a browser names it: en, tr, pt-BR.
The video's address is another from then on: one that is playing goes on without the change.

```text
      --label <name>  what a player's menu calls them (default: the language's own name)
      --remove        take the captions of this language back
```

### `palbase storage:files:block`

Close a file to everybody at once: only the secret key reads it

```sh
palbase storage:files:block <bucket:path | object id/version> [--reason <why>]
```

Every link and address it has stops within a minute. Its owner sees that it is closed and may delete it. palbase storage:files:unblock opens it again.

```text
      --reason <why>  why, kept with the file; its owner reads it too
```

### `palbase storage:files:unblock`

Open a closed file again to whom the bucket's rule lets

```sh
palbase storage:files:unblock <bucket:path | object id/version>
```

The links it had before it was closed stay closed.

### `palbase storage:plays`

How a bucket's videos, or one of them, played: how many, how fast they began, what was waited for and what failed

```sh
palbase storage:plays <bucket | bucket:path | object id/version> [--days <1-90>]
```

The players of palbase tell it, a player of your own by reportPlay. Days are UTC, today included.

```text
      --days <1-90>  the last this many days (default 30)
```

### `palbase storage:reports`

The files that were reported and nobody has decided on, the last reported first

```sh
palbase storage:reports [bucket]
```

palbase storage:files:block closes one to everybody, palbase storage:files:unblock opens one, and palbase storage:reports:dismiss leaves it as it is: each takes it off the list.
People report a file; so does a look at it, in a bucket set with --moderation.

### `palbase storage:reports:dismiss`

Leave a reported file as it is: its reports are done with

```sh
palbase storage:reports:dismiss <bucket:path | object id/version>
```

### `palbase storage:capabilities`

What the environment's storage serves, call by call, and the bounds it holds a request to

```sh
palbase storage:capabilities
```

## `remote`

### `palbase remote:list`

The environment's flags as they are live: type, default, targeting (and the draft's state when it publishes)

```sh
palbase remote:list
```

### `palbase remote:set`

Define a flag or change its default and targeting (into the draft when the environment publishes)

```sh
palbase remote:set <key> <value> [--type bool|number|string|object] [--condition "<expression> => <value>"…] [--description <text>] [--revision <version>]
```

The value is read as the flag's type: true/false, a number, text, or a JSON object; a new flag's type is the value's unless --type says it.
--condition replaces the targeting (first match wins, 8 at most); --clear-conditions takes it away; without either it stays.
An environment that publishes takes the change into its shared draft (palbase remote:publish makes it live); one that does not, live at once.

```text
      --revision <version>  require the live version from remote:get, or 0 to create only when absent
      --type <type>         bool, number, string or object
      --condition <rule>    "<expression> => <value>" (repeat it, in order)
      --clear-conditions    take its targeting away
      --variants <list>     a string flag's allowed values, comma-separated
      --description <text>  what the flag is for
```

### `palbase remote:delete`

Delete a flag, with every user's own value of it (from the draft when the environment publishes)

```sh
palbase remote:delete <key> [--revision <version>]
```

```text
      --revision <version>  require the live version from remote:get and refuse to remove active user values
```

### `palbase remote:publish`

Show the flags draft's changes against the live version, then publish it as the next version

```sh
palbase remote:publish [-m <note>]
```

```text
  -m, --note <note>  why: kept with the version
```

### `palbase remote:versions`

The published versions of the flags, newest first, and which one is live

```sh
palbase remote:versions [--limit <n>] [--cursor <cursor>]
```

```text
      --limit <n>        how many (default 20)
      --cursor <cursor>  next_cursor of the preceding page
```

### `palbase remote:rollback`

Make an earlier version of the flags live again (published as the next version)

```sh
palbase remote:rollback <version> [-m <note>]
```

```text
  -m, --note <note>  why (default: rollback to <version>)
```

### `palbase remote:publishing:enable`

Turn publishing on for the environment's flags: changes go into a shared draft, live once published — for good

```sh
palbase remote:publishing:enable
```

What is live now becomes version 1. From then on remote:set and remote:delete change the draft, remote:publish makes it live as the next version, and remote:rollback brings an earlier one back. It cannot be turned off.

### `palbase remote:users:get`

Show all values as resolved for one user

```sh
palbase remote:users:get <user-id>
```

### `palbase remote:users:set`

Override a key for one verified user, optionally for a limited time

```sh
palbase remote:users:set <user-id> <key> <value> [--ttl 2h] [--reason <text>] [--revision <version>]
```

```text
      --revision <version>  require the override.version from remote:preview for this key, or 0 to create only when absent
      --ttl <span>          duration in s, m, h or d, for example 30m or 2h
      --reason <text>       record why this user gets this value
```

### `palbase remote:users:unset`

Remove one personal value, or all personal values for this user if the key is omitted

```sh
palbase remote:users:unset <user-id> [key [--revision <version>]]
```

```text
      --revision <version>  require the override.version from remote:preview for this key
```

### `palbase remote:content:languages`

List languages, add translations or choose the default language

```sh
palbase remote:content:languages
```

```text
      --add <tags>     comma-separated languages to add
      --default <tag>  project default language
```

### `palbase remote:content:get`

Read the effective translation, a draft or a personal override

```sh
palbase remote:content:get <key> --locale <tag> [--user <id> [--override]] [--explain | --draft]
```

```text
      --locale <tag>           language tag, for example tr or en-US
      --user <id>              only this verified account, effective immediately
      --override               with --user, read the stored personal value and its revision without language fallback
      --explain                show selected locale, source, rule, expiry and result without the override
      --draft                  show the published translation and the draft for this language
      --platform <platform>    preview for this platform
      --app-version <version>  preview for this app version
```

### `palbase remote:content:set`

Draft a translation, publish just this language and key, or set a personal value

```sh
palbase remote:content:set <key> [text] --locale <tag> [--publish | --user <id> [--ttl 2h]]
```

```text
      --locale <tag>    language tag, for example tr or en-US
      --user <id>       only this verified account, effective immediately
      --publish         publish only this change after validation
  -m, --reason <text>   record a reason in the change history
      --revision <n>    require this revision, mandatory when editing an existing draft
      --file <path>     read JSON from a file or - for stdin
      --asset <path>    image reference JSON file, including a digest and dimensions
      --ttl <span>      duration for this user, such as 30m, 2h or 1d
      --section <name>  package section for a new key
      --group <name>    display together in one language
      --from <release>  copy the specified release into this draft
```

### `palbase remote:content:unset`

Draft or publish removal of a translation, discard a draft, or remove one override

```sh
palbase remote:content:unset <key> --locale <tag> [--user <id> | --publish | --discard --revision <n>]
```

```text
      --locale <tag>   language tag, for example tr or en-US
      --user <id>      only this verified account, effective immediately
      --publish        publish only this change after validation
  -m, --reason <text>  record a reason in the change history
      --revision <n>   require this revision, mandatory when editing an existing draft
      --discard        discard a draft and keep the published translation
```

### `palbase remote:content:import`

Validate or stage JSON, Xcode or Android translations without deleting omitted keys

```sh
palbase remote:content:import --locale <tag> --file <path> [--dry-run | --publish]
```

```text
      --file <path>      JSON file or -, .xcstrings catalog or Android strings.xml
      --defaults <path>  map native names with remote.defaults.json
      --locale <tag>     language tag, for example tr or en-US
      --dry-run          validate and show changes without saving
      --publish          publish only this change after validation
  -m, --reason <text>    record a reason in the change history
```

### `palbase remote:content:export`

Export a published language as importable JSON without personal data

```sh
palbase remote:content:export --locale <tag> [--prefix <prefix>] --json
```

```text
      --locale <tag>     language tag, for example tr or en-US
      --prefix <prefix>  only keys starting with this prefix
```

### `palbase remote:content:missing`

Show keys with no published translation, including drafts

```sh
palbase remote:content:missing --locale <tag>
```

```text
      --locale <tag>  language tag, for example tr or en-US
```

### `palbase remote:content:review`

Review open drafts or a selection before publishing

```sh
palbase remote:content:review [--locale <tag>] [--key <key>] [--reason <text>] --json
```

```text
      --locale <tag>   language tag, for example tr or en-US
  -m, --reason <text>  record a reason in the change history
      --key <key>      review just this key
```

### `palbase remote:content:prepare`

Save an immutable experiment candidate and keep the current release live

```sh
palbase remote:content:prepare --review <path>
```

```text
      --review <path>  read JSON from a file or - for stdin
```

### `palbase remote:content:publish`

Publish exactly the revisions in a saved JSON review

```sh
palbase remote:content:publish --review <path>
```

```text
      --review <path>  read JSON from a file or - for stdin
```

### `palbase remote:content:rollback`

Revalidate a previous release and restore it as a new one

```sh
palbase remote:content:rollback <release> [--dry-run] [--reason <text>]
```

```text
      --dry-run        validate and show changes without saving
  -m, --reason <text>  record a reason in the change history
```

### `palbase remote:content:releases`

List publication receipts, newest first

```sh
palbase remote:content:releases
```

```text
      --limit <n>        entries per page
      --cursor <cursor>  next_cursor of the preceding page
```

### `palbase remote:content:history`

List translation, publication and personal changes with their author and revision

```sh
palbase remote:content:history
```

```text
      --limit <n>        entries per page
      --cursor <cursor>  next_cursor of the preceding page
```

### `palbase remote:content:types`

Generate typed text and image accessors for this project

```sh
palbase remote:content:types --language ts|swift|kotlin --file <path>
```

```text
      --language <language>  ts, swift or kotlin
      --defaults <path>      validate resource types and group membership against the app bindings
      --file <path>          generated source file
      --package <name>       optional Kotlin package name
```

### `palbase remote:content:init`

Create a content schema with blog posts and help articles

```sh
palbase remote:content:init [--locales tr,en]
```

The file belongs in your repository. An existing file is never replaced.

```text
      --file <path>     the schema file (default palbase/content/schema.json)
      --locales <tags>  languages, the default one first (default en)
```

### `palbase remote:content:schema:check`

Validate the content schema file offline

```sh
palbase remote:content:schema:check
```

```text
      --file <path>  the schema file (default palbase/content/schema.json)
```

### `palbase remote:content:schema:diff`

Compare the file with the environment's active schema

```sh
palbase remote:content:schema:diff
```

safe changes apply as they are. review changes leave some drafts incomplete and are confirmed once more. blocked changes would break published content.

```text
      --file <path>  the schema file (default palbase/content/schema.json)
```

### `palbase remote:content:schema:apply`

Apply the schema file to the environment

```sh
palbase remote:content:schema:apply --if-version <n> [--reason <text>]
```

--if-version is the version schema:diff showed, 0 for the first schema. A schema applied by someone else meanwhile is never overwritten.
Applying the same file again changes nothing.

```text
      --file <path>     the schema file (default palbase/content/schema.json)
      --if-version <n>  the active version you compared with
  -m, --reason <text>   record a reason in the change history
```

### `palbase remote:content:schema:pull`

Save the environment's active schema to a new file

```sh
palbase remote:content:schema:pull --out <path>
```

```text
      --out <path>  the file to create
```

### `palbase remote:content:entries:create`

Save a new entry as a draft in one language

```sh
palbase remote:content:entries:create <collection> --locale <tag> --file <path>
```

```text
      --locale <tag>           language tag, for example tr or en-US
      --file <path>            read JSON from a file or - for stdin
  -m, --reason <text>          record a reason in the change history
      --idempotency-key <key>  repeat an earlier attempt safely: the same key and input take effect once
```

### `palbase remote:content:entries:update`

Change a draft or add a translation without touching what is published

```sh
palbase remote:content:entries:update <collection> <id> --locale <tag> --file <path> --if-revision <n>
```

Only the fields in the file change. null clears one. An edit based on an older revision is refused and names the fields others changed.

```text
      --locale <tag>           language tag, for example tr or en-US
      --file <path>            read JSON from a file or - for stdin
      --if-revision <n>        the revision you edited
  -m, --reason <text>          record a reason in the change history
      --idempotency-key <key>  repeat an earlier attempt safely: the same key and input take effect once
```

### `palbase remote:content:entries:get`

Read the draft and the published content of an entry in one language

```sh
palbase remote:content:entries:get <collection> <id> --locale <tag>
```

```text
      --locale <tag>  language tag, for example tr or en-US
```

### `palbase remote:content:entries:list`

List entries, most recently edited first

```sh
palbase remote:content:entries:list <collection> [--locale <tag>] [--status missing|draft|changed|published|archived]
```

```text
      --locale <tag>     language tag, for example tr or en-US
      --status <status>  missing, draft, changed or published in --locale, or archived
      --limit <n>        entries per page
      --cursor <cursor>  next_cursor of the preceding page
```

### `palbase remote:content:entries:preview`

Show a draft as readers would receive it, with what is missing

```sh
palbase remote:content:entries:preview <collection> <id> --locale <tag> --revision <n>
```

```text
      --locale <tag>  language tag, for example tr or en-US
      --revision <n>  the draft revision
```

### `palbase remote:content:entries:review`

Review a publication: changed fields, affected languages and what prevents it

```sh
palbase remote:content:entries:review <collection> <id> --locale <tags> --revision <n>
```

```text
      --locale <tags>         language, or several separated by commas
      --revision <n>          the draft revision to publish
      --shared-locale <tags>  published languages that also take the changed shared fields
```

### `palbase remote:content:entries:prepare`

Keep the reviewed revision as an experiment candidate and leave what is published live

```sh
palbase remote:content:entries:prepare <collection> <id> --locale <tags> --revision <n> --review <id>
```

Prints the target to put in an experiment definition. Every published language needs the candidate, and the address stays the same.

```text
      --locale <tags>          language, or several separated by commas
      --review <id>            the review to carry out
      --revision <n>           the draft revision to publish
      --shared-locale <tags>   published languages that also take the changed shared fields
  -m, --reason <text>          record a reason in the change history
      --idempotency-key <key>  repeat an earlier attempt safely: the same key and input take effect once
```

### `palbase remote:content:entries:publish`

Publish the reviewed revision in the selected languages

```sh
palbase remote:content:entries:publish <collection> <id> --locale <tags> --revision <n> --review <id>
```

Other languages stay as they are. An edit after the review makes it stale.

```text
      --locale <tags>          language, or several separated by commas
      --review <id>            the review to carry out
      --dry-run                show the review and change nothing
  -m, --reason <text>          record a reason in the change history
      --idempotency-key <key>  repeat an earlier attempt safely: the same key and input take effect once
      --revision <n>           the draft revision to publish
      --shared-locale <tags>   published languages that also take the changed shared fields
```

### `palbase remote:content:entries:unpublish`

Remove languages from publication, keeping drafts and history

```sh
palbase remote:content:entries:unpublish <collection> <id> --locale <tags> [--dry-run]
```

```text
      --locale <tags>          language, or several separated by commas
      --review <id>            the review to carry out
      --dry-run                show the review and change nothing
  -m, --reason <text>          record a reason in the change history
      --idempotency-key <key>  repeat an earlier attempt safely: the same key and input take effect once
```

### `palbase remote:content:entries:restore`

Publish the content of an earlier release again in the selected languages

```sh
palbase remote:content:entries:restore <collection> <id> --locale <tags> --release <n> [--dry-run]
```

Drafts, other languages and other entries do not change.

```text
      --locale <tags>          language, or several separated by commas
      --review <id>            the review to carry out
      --dry-run                show the review and change nothing
  -m, --reason <text>          record a reason in the change history
      --idempotency-key <key>  repeat an earlier attempt safely: the same key and input take effect once
      --release <n>            a restorable release from entries:history
```

### `palbase remote:content:entries:history`

List the releases of an entry in one language, newest first

```sh
palbase remote:content:entries:history <collection> <id> --locale <tag>
```

```text
      --locale <tag>     language tag, for example tr or en-US
      --limit <n>        entries per page
      --cursor <cursor>  next_cursor of the preceding page
```

### `palbase remote:content:entries:archive`

Archive an unpublished entry, or bring it back with --undo

```sh
palbase remote:content:entries:archive <collection> <id> [--undo]
```

```text
      --undo           bring the entry back
  -m, --reason <text>  record a reason in the change history
```

### `palbase remote:content:entries:export`

Save the current drafts of a collection in every language as an importable file

```sh
palbase remote:content:entries:export <collection> [--out <path>]
```

Archived entries, editor access and who edited what stay behind. An image is exported as its place in Storage: copy the files with palbase storage:cp.

```text
      --out <path>  write the file here instead of printing it
```

### `palbase remote:content:entries:import`

Create or update drafts from a file, without publishing or deleting anything

```sh
palbase remote:content:entries:import <collection> --file <path> [--update] (--dry-run | --plan <id>)
```

An entry keeps its id. Another system's id always stands for the same entry, so a second import updates it, and references by that id follow.
Invalid entries are reported and left out. The rest is saved.

```text
      --file <path>    read JSON from a file or - for stdin
      --update         replace drafts that say something else here
      --dry-run        show what would change and save nothing
      --plan <id>      the plan a dry run showed. A changed file or environment is refused
  -m, --reason <text>  record a reason in the change history
```

### `palbase remote:content:access:grant`

Let a user of your app edit or publish one collection or resource in one language

```sh
palbase remote:content:access:grant --user <id|email> (--collection <name> | --resource <key>) --locale <tag> --role editor|publisher [--shared]
```

An editor saves drafts. A publisher also publishes, unpublishes and restores.
The new role replaces what they had for the same collection or resource and language. It takes effect on their next request.

```text
      --user <id|email>    a user of the environment's own Auth
      --collection <name>  the collection they edit
      --resource <key>     or the one resource key they translate
      --locale <tag>       language tag, for example tr or en-US
  -m, --reason <text>      record a reason in the change history
      --role <role>        editor or publisher
      --shared             also let them change the fields every language shows
```

### `palbase remote:content:access:list`

List who may edit and publish what

```sh
palbase remote:content:access:list [--user <id|email>] [--collection <name> | --resource <key>]
```

```text
      --user <id|email>    a user of the environment's own Auth
      --collection <name>  the collection they edit
      --resource <key>     or the one resource key they translate
      --limit <n>          entries per page
      --cursor <cursor>    next_cursor of the preceding page
```

### `palbase remote:content:access:revoke`

Take back everything a user may do in one collection or resource and language

```sh
palbase remote:content:access:revoke --user <id|email> (--collection <name> | --resource <key>) --locale <tag>
```

Their next save or publication is refused, in open tabs too.

```text
      --user <id|email>    a user of the environment's own Auth
      --collection <name>  the collection they edit
      --resource <key>     or the one resource key they translate
      --locale <tag>       language tag, for example tr or en-US
  -m, --reason <text>      record a reason in the change history
```

### `palbase remote:experiments:catalog`

Browse existing tests by their original service and ID without changing assignments

```sh
palbase remote:experiments:catalog
```

```text
      --source <service>  one owner: flags, billing or palpay
      --cursor <token>    next_cursor for the selected owner
```

### `palbase remote:experiments:list`

List shared experiments in this environment

```sh
palbase remote:experiments:list
```

```text
      --cursor <token>  next_cursor from the previous page
      --limit <number>  experiments per page, 1 to 100 (default 20)
```

### `palbase remote:experiments:validate`

Check the audience and candidates with each owner without reserving anything

```sh
palbase remote:experiments:validate
```

```text
      --file <path>      experiment definition in JSON or - for stdin
      --defaults <path>  check app activation groups (default palbase/remote.defaults.json when present)
```

### `palbase remote:experiments:start`

Reserve every target and activate one revision

```sh
palbase remote:experiments:start
```

```text
      --file <path>        experiment definition in JSON or - for stdin
      --defaults <path>    check app activation groups (default palbase/remote.defaults.json when present)
      --request-id <uuid>  keep the same ID when retrying this start
```

### `palbase remote:experiments:get`

Read the definition and lifecycle of one shared experiment

```sh
palbase remote:experiments:get <key-or-id>
```

### `palbase remote:experiments:results`

Show unique assignments, actual views, conversion and measurement quality

```sh
palbase remote:experiments:results <key-or-id>
```

### `palbase remote:experiments:winner`

Review or publish one variant across all targets, preserving the original audience by default

```sh
palbase remote:experiments:winner <key-or-id> --variant <key> [--dry-run] [--everyone] [--request-id <uuid>]
```

```text
      --variant <key>      variant to publish
      --dry-run            show changes, audience and rollback without publishing
      --everyone           explicitly expand the audience to all eligible signed-in users
      --request-id <uuid>  reuse the operation ID to resume an interrupted publication
```

### `palbase remote:experiments:stop`

Stop the experiment or withdraw its winner, preserving open conversions

```sh
palbase remote:experiments:stop <key-or-id>
```

### `palbase remote:experiments:cancel`

Cancel a preparation or run and close its measurement windows

```sh
palbase remote:experiments:cancel <key-or-id>
```

### `palbase remote:defaults:pull`

Refresh only the public defaults selected for your application

```sh
palbase remote:defaults:pull
```

Start with --key downloads.limit --key splash.enabled. Later runs reuse the file’s keys and preserve its activation groups and resource names.
Only approve keys whose general values are safe to ship. System switches start off even if a live campaign is running.

```text
      --file <path>  defaults file (default palbase/remote.defaults.json)
      --key <name>   add a public parameter to the defaults file (repeatable)
```

### `palbase remote:defaults:check`

Validate bundled defaults, launch groups and local files offline

```sh
palbase remote:defaults:check
```

```text
      --file <path>            defaults file (default palbase/remote.defaults.json)
      --require <name[:type]>  require a key and optionally its bool, number, string, object, text or image type
      --resources <path>       platform file map for content (default remote.resources.json beside defaults)
```

### `palbase remote:get`

Inspect a live parameter or a Palbase-managed system key

```sh
palbase remote:get <key>
```

### `palbase remote:preview`

Resolve live or draft values for one reader, optionally showing the rules and the result without an override

```sh
palbase remote:preview [key] (--user <id> | --installation <id>) [--draft] [--explain]
```

```text
      --user <id>            a user of this environment
      --installation <id>    an anonymous installation
      --platform <value>     client platform, e.g. ios, android, web
      --app-version <value>  client app version
      --os-version <value>   client OS version
      --locale <value>       language tag, for example tr-TR
      --country <value>      two-letter country code
      --at <value>           simulate an RFC 3339 instant
      --draft                evaluate the shared draft
      --explain              show the ordered rule trace and decision metadata
```

### `palbase remote:batch`

Review and atomically set personal values from a JSON file or stdin

```sh
palbase remote:batch [--file <path>] [--dry-run]
```

Example input: {"operations":[{"user_id":"usr_42","values":{"palbase.debug_console":true}}],"reason":"Support"}
An optional expires_at applies to the whole batch. For repeated keys on one user, the last value wins.

```text
      --file <path>  JSON file, or - for stdin
      --dry-run      show the impact without writing
```

### `palbase remote:history`

List changes to definitions and personal values with their author and revision

```sh
palbase remote:history
```

```text
      --user <id>        only this user
      --key <key>        only this parameter
      --limit <n>        entries per page
      --cursor <cursor>  next_cursor of the preceding page
```

### `palbase remote:users:list`

List active personal values, most recent first

```sh
palbase remote:users:list
```

```text
      --user <id>        only this user
      --key <key>        only this parameter
      --limit <n>        entries per page
      --cursor <cursor>  next_cursor of the preceding page
```

## `flags`

### `palbase flags:list`

Deprecated. Use remote:list instead.

```sh
palbase flags:list
```

### `palbase flags:set`

Deprecated. Use remote:set instead.

```sh
palbase flags:set <key> <value> [--type bool|number|string|object] [--condition "<expression> => <value>"…] [--description <text>] [--revision <version>]
```

The value is read as the flag's type: true/false, a number, text, or a JSON object; a new flag's type is the value's unless --type says it.
--condition replaces the targeting (first match wins, 8 at most); --clear-conditions takes it away; without either it stays.
An environment that publishes takes the change into its shared draft (palbase remote:publish makes it live); one that does not, live at once.

```text
      --revision <version>  require the live version from remote:get, or 0 to create only when absent
      --type <type>         bool, number, string or object
      --condition <rule>    "<expression> => <value>" (repeat it, in order)
      --clear-conditions    take its targeting away
      --variants <list>     a string flag's allowed values, comma-separated
      --description <text>  what the flag is for
```

### `palbase flags:delete`

Deprecated. Use remote:delete instead.

```sh
palbase flags:delete <key> [--revision <version>]
```

```text
      --revision <version>  require the live version from remote:get and refuse to remove active user values
```

### `palbase flags:publish`

Deprecated. Use remote:publish instead.

```sh
palbase flags:publish [-m <note>]
```

```text
  -m, --note <note>  why: kept with the version
```

### `palbase flags:versions`

Deprecated. Use remote:versions instead.

```sh
palbase flags:versions [--limit <n>] [--cursor <cursor>]
```

```text
      --limit <n>        how many (default 20)
      --cursor <cursor>  next_cursor of the preceding page
```

### `palbase flags:rollback`

Deprecated. Use remote:rollback instead.

```sh
palbase flags:rollback <version> [-m <note>]
```

```text
  -m, --note <note>  why (default: rollback to <version>)
```

### `palbase flags:publishing:enable`

Deprecated. Use remote:publishing:enable instead.

```sh
palbase flags:publishing:enable
```

What is live now becomes version 1. From then on remote:set and remote:delete change the draft, remote:publish makes it live as the next version, and remote:rollback brings an earlier one back. It cannot be turned off.

### `palbase flags:users:get`

Deprecated. Use remote:users:get instead.

```sh
palbase flags:users:get <user-id>
```

### `palbase flags:users:set`

Deprecated. Use remote:users:set instead.

```sh
palbase flags:users:set <user-id> <key> <value> [--ttl 2h] [--reason <text>] [--revision <version>]
```

```text
      --revision <version>  require the override.version from remote:preview for this key, or 0 to create only when absent
      --ttl <span>          duration in s, m, h or d, for example 30m or 2h
      --reason <text>       record why this user gets this value
```

### `palbase flags:users:unset`

Deprecated. Use remote:users:unset instead.

```sh
palbase flags:users:unset <user-id> [key [--revision <version>]]
```

```text
      --revision <version>  require the override.version from remote:preview for this key
```

## `notify`

### `palbase notify:providers:list`

The environment's own providers, by channel and the order they are tried (never their credentials)

```sh
palbase notify:providers:list
```

### `palbase notify:providers:set`

Bring a provider for a channel: its credentials are piped in as JSON, checked as the sender will use them, never shown

```sh
palbase notify:providers:set <channel> <provider> [--priority <n>] [--enable|--disable] [--test-to <address>] < credentials.json
```

email cloudflare --test-to `<address>` reads {account_id, api_token, from_email}. Scope the token to Email Sending Write on the account with the verified sending domain. A subdomain needs its own setup.
The test sends one fixed email before activation. A queued result confirms acceptance only. A failed test leaves the current provider unchanged. Use --disable without stdin to pause this sender.
Use --check-only with --test-to to wait for inbox confirmation. Activate with --check-id and the same input within 15 minutes.
Workers Free can send only to verified recipients. For general recipients use Workers Paid. Optional delivery reports require a Worker relay, subscription_id and a separate webhook_secret.
For other email providers use ses {region, access_key_id, secret_access_key, from_domain}, sendgrid {api_key, from_domain}, smtp {host, port, username, password, from_email, use_starttls}.
For SMS use twilio {account_sid, auth_token, from_number} or vonage {api_key, api_secret, from}. For verification use twilio_verify {account_sid, auth_token, service_sid}.
whatsapp: meta {phone_number_id, access_token, api_version, app_secret, verify_token}. push: fcm (the service account JSON), apns {private_key, team_id, key_id, bundle_id, is_production}, expo {access_token}.
The credentials are read from stdin only: never from the command line, where the shell would keep them.

```text
      --priority <n>         lower is tried first (0 to 100)
      --test-to <address>    send a real Cloudflare test email to one inbox you control before enabling
      --allow-verified-only  accept a Cloudflare account restricted to verified recipients
      --check-only           test Cloudflare and return a 15-minute check ID without saving
      --check-id <id>        save the same credentials using a successful check instead of sending another test
      --enable               turn it on
      --disable              turn it off
```

### `palbase notify:providers:remove`

Forget a provider and its credentials

```sh
palbase notify:providers:remove <channel> <provider>
```

### `palbase notify:templates:list`

The templates messages render from: the platform's defaults and the ones the environment overrides

```sh
palbase notify:templates:list [--channel email|sms|whatsapp]
```

```text
      --channel <channel>  only this channel's (default: all three)
```

### `palbase notify:templates:get`

A template as it renders now in a locale (yours, or the platform's default); --json gives the document templates:set takes

```sh
palbase notify:templates:get <slug> --locale <locale> [--channel email|sms|whatsapp]
```

```text
      --channel <channel>  email (default), sms or whatsapp
      --locale <locale>    the template's locale: en, tr, pt-BR
```

### `palbase notify:templates:set`

Override a template in a locale, from a file or stdin (email: {subject, html_body, text_body} as JSON)

```sh
palbase notify:templates:set <slug> --locale <locale> [--channel email|sms|whatsapp] [--file <path>]
```

email: {"subject", "html_body", "text_body"}; sms: the text, or {"body"}; whatsapp: {"name", "language", "variables", "code_button"} of a template approved on your Meta account.
notify:templates:get … --json > t.json gives a document to edit and set back. Handlebars: {{name}}, {{#if}}, {{#each}}.

```text
      --channel <channel>  email (default), sms or whatsapp
      --locale <locale>    the template's locale: en, tr, pt-BR
      --file <path>        the template (default: stdin)
```

### `palbase notify:templates:delete`

Remove an override: the platform's default renders again (a WhatsApp mapping is forgotten)

```sh
palbase notify:templates:delete <slug> --locale <locale> [--channel email|sms|whatsapp]
```

```text
      --channel <channel>  email (default), sms or whatsapp
      --locale <locale>    the template's locale: en, tr, pt-BR
```

### `palbase notify:topics:list`

The topics users follow, how many follow each, whether they follow it from the app

```sh
palbase notify:topics:list
```

### `palbase notify:topics:create`

Make a topic users can follow; a push to it reaches its followers

```sh
palbase notify:topics:create <name> [--self-subscribe yes|no]
```

```text
      --self-subscribe <yes|no>  users follow it from the app (default no: the project adds them)
```

### `palbase notify:topics:delete`

Delete a topic and who follows it

```sh
palbase notify:topics:delete <name>
```

### `palbase notify:settings:get`

The environment's message settings: the default locale, who email is from, where texts may go

```sh
palbase notify:settings:get
```

### `palbase notify:settings:set`

Change message settings: key=value (from_email=…, sms_countries=["+90","+44"], mx_check=true)

```sh
palbase notify:settings:set <key=value>…
```

The change is made on the revision read: one made beside it in the meantime is refused, not overwritten.

### `palbase notify:send`

Send an email or a text through the environment's providers: written here, or a template with its variables

```sh
palbase notify:send <email|sms> <to> [--template <slug> --var name=value…] [--subject <s> --text <t> --html <h>] [--body <text>]
```

A message is sent as a backend sends it (POST /notify/email, /notify/sms): its delivery is in palbase notify:messages.

```text
      --template <slug>   a template of the environment (notify:templates:list)
      --var <name=value>  a template's variable (again for each)
      --locale <locale>   the template's locale
      --subject <text>    an email's subject
      --text <text>       an email's text
      --html <html>       an email's HTML
      --body <text>       a text's words
```

### `palbase notify:messages`

The messages the environment sent, newest first, and what became of each

```sh
palbase notify:messages [--limit <n>]
```

```text
      --limit <n>  how many (default 20)
```

### `palbase notify:deliverability`

Whether each channel can send now, through which providers, and what to do when it cannot

```sh
palbase notify:deliverability
```

### `palbase notify:devices:list`

The devices a push reaches, newest first: each user's, and the installations no one is signed in on — never a token

```sh
palbase notify:devices:list [--user <id>] [--platform android|ios|ios_voip|web] [--limit <n>]
```

```text
      --user <id>            one user's devices
      --platform <platform>  one platform's: android, ios, ios_voip or web
      --limit <n>            how many (default 50, at most 500)
```

### `palbase notify:devices:delete`

Forget a device — every token it registered, whoever is signed in on it, no one included: a push reaches it no more

```sh
palbase notify:devices:delete <device_id>
```

The device's id is the app's own name for it (notify:devices:list). The app registers it again when it next asks for push.

## `realtime`

### `palbase realtime:channels:get`

The channel declaration, in the order patterns are matched: who may join each, publish, read and write its state

```sh
palbase realtime:channels:get
```

### `palbase realtime:channels:set`

Apply an edited, versioned realtime channel declaration from a JSON file or stdin

```sh
palbase realtime:channels:set [--file <path>] [--confirm-retention-loss]
```

Each channel: {"pattern": "room:{id}", "kind": "public", "publish": true, "state_read": true, "state_write": false}, or {"pattern": "user:{uid}", "kind": "owner"}.
Edit the channels array from realtime:channels:get --json. Keep its etag. Rules are matched in order.
Set durable to true for 24 hours or supply log_keep_seconds (1 to 604800). Set history to retained to grant replay.

```text
      --file <path>             the declaration (default: stdin)
      --confirm-retention-loss  allow removing realtime channels or shortening retention
```

### `palbase realtime:limits:get`

The limits the environment holds its clients to (null: the platform's), and the platform's

```sh
palbase realtime:limits:get
```

### `palbase realtime:limits:set`

Change realtime limits: key=value (max_connections=500), null for the platform's

```sh
palbase realtime:limits:set <key=value>…
```

The keys: max_connections, max_events_per_second, max_joins_per_second, max_channels_per_connection. A value above the platform's has no effect beyond it.

### `palbase realtime:broadcast`

Send an event to a channel's subscribers, as the server does: its payload JSON (or text)

```sh
palbase realtime:broadcast <topic> <event> [payload]
```

## `analytics`

### `palbase analytics:settings:get`

How long analytics keeps events and console records, the share of performance samples kept, whether bodies are kept

```sh
palbase analytics:settings:get
```

### `palbase analytics:settings:set`

Change analytics settings: key=value (retention_days=30, perf_sample_pct=10, console_bodies=false)

```sh
palbase analytics:settings:set <key=value>…
```

A shorter retention removes what is older within minutes.

### `palbase analytics:events`

The events analytics recorded, newest first: whose, from which device and app version, and what sent them

```sh
palbase analytics:events [--name <event>] [--user <distinct-id>] [--window <24h>] [--limit <n>] [--cursor <c>]
```

Read 500 at a time, following the cursor until --limit; the last page's cursor (--cursor) reads on from where it stopped.

```text
      --name <event>   only this event's
      --user <id>      only this user's (their distinct id)
      --window <span>  how far back: 30m, 24h, 7d (default 24h)
      --limit <n>      how many (default 50, at most 10000)
      --cursor <c>     where a read before stopped: its next cursor
```

### `palbase analytics:people`

The window's people, most recently seen first, with their accounts; or one person by an id they went by or their account's address

```sh
palbase analytics:people [<id or email>] [--window <7d>] [--limit <n>] [--cursor <c>]
```

With no id: the people who sent an event in the window, each once whatever ids they went by, with their account, their app and their events in it.
With an id they went by: that person — their ids and installs, account, last device and place, and newest events.
With an address: the person of the account whose address it is, as auth says. Someone an app only set that address of is not taken for them: they are listed, with the app's word marked unchecked, to be named by id.

```text
      --window <span>  how far back the list looks: 24h, 7d, 90d (default 7d)
      --limit <n>      how many people (default 50, at most 1000), or a person's newest events (default 10, at most 100)
      --cursor <c>     where a list before stopped: its next cursor
```

### `palbase analytics:summary`

What analytics counted over a window: events, users, sessions, the top events

```sh
palbase analytics:summary [--window <24h>]
```

```text
      --window <span>  how far back: 30m, 24h, 7d (default 24h)
```

## `messaging`

### `palbase messaging:settings:get`

How the environment runs its conversations: how long messages are kept, whether a push says what one says, what becomes of a deleted user's messages, whether they are found by what they mean, whether a message's event says what it says, the hook

```sh
palbase messaging:settings:get
```

### `palbase messaging:settings:set`

Change how the environment runs its conversations: a setting left out is left as it is

```sh
palbase messaging:settings:set [--retention-days <days>|off] [--push-preview on|off] [--deleted-user-messages keep|delete] [--search-by-meaning on|off] [--event-text on|off]
```

A shorter retention removes the messages older than it, in every conversation. A deleted user's messages are kept or deleted as the setting is when the user is deleted.
Deleted, what of theirs had already gone from screens (seen once, its time up, vanish mode, taken back) stays its 14 days, sealed, for reports, then goes.
Search by meaning on: the app's search({ by: 'meaning' }) finds the messages nearest what a question means, no word of it needed. Each message's text (not a system message's, one seen a limited number of times, nor one of vanish mode) is embedded by the project's embedding model through the AI module and billed as the project's AI use; the messages written before are embedded in the background (seconds to minutes), a new one is found ~5 s after it is sent. Off: no message goes to a model, and the vectors are removed.
Event text on: messaging.message.created — told to the backend's webhooks and @On handlers that name it — carries the message's text (not a vanish-mode message's, one seen a limited number of times, nor one that goes after a time). The words leave the sealed store and stay on the event stream 7 days. Off: the backend reads the message with the secret key.
Only what changes is sent: a change made beside this one to another setting stays.

```text
      --retention-days <days|off>            messages older than this many days are removed (1–36500); off: kept for good
      --push-preview <on|off>                a push says what the message says (on), or only that one came (off)
      --deleted-user-messages <keep|delete>  a deleted user's messages: kept, their writer anonymous, or deleted (what went from screens before stays its 14 days for reports)
      --search-by-meaning <on|off>           messages are found by what they mean too (on: each embedded through the AI module, billed as AI use), or by their words alone (off)
      --event-text <on|off>                  messaging.message.created says what the message says (on), or who wrote to whom alone (off)
```

### `palbase messaging:hook:get`

The hook asked whom one may reach: where it is, how long it is waited for, what is done when it does not answer (never its secret)

```sh
palbase messaging:hook:get
```

### `palbase messaging:hook:set`

Set the hook asked whom one may reach, or change it; a new hook's signing secret is printed this once, or kept in a secret with --secret-to

```sh
palbase messaging:hook:set [--url <url>] [--timeout-ms <ms>] [--on-error allow|deny] [--secret-to <NAME> [--dev]]
```

Before a direct conversation opens, people are added to a group, someone makes or opens an open group, a space's open groups are listed or one is joined, the hook is POSTed {"event": "messaging.can_message", "action": "direct" | "group_add" | "open_group" | "list_open" | "join", "from_user_id", "to_user_ids", "conversation_id", "space"}, signed as Standard Webhooks sign (webhook-id, webhook-timestamp, webhook-signature), and answers 200 {"allowed_user_ids": […]}: whom of to_user_ids from_user_id may reach — for open_group, list_open and join, to_user_ids is [from_user_id], and naming them lets them in. space is the conversation's (absent: none).
A new hook takes --url (an https URL on the public internet). Its signing secret is printed this once, or kept in the environment's secrets with --secret-to (production; --dev: development) and printed nowhere. A hook changed keeps its secret: palbase messaging:hook:secret:rotate makes a new one.

```text
      --url <url>              where the hook is asked
      --timeout-ms <ms>        how long it is waited for: 100 to 5000 (a new hook: 2000)
      --on-error <allow|deny>  when it does not answer: allow everyone, or deny and the app is told to try again (a new hook: deny)
      --secret-to <NAME>       keep the new signing secret in the environment's secret NAME instead of printing it
      --dev                    with --secret-to: the development secrets, not production
```

### `palbase messaging:hook:remove`

Remove the hook: anyone may reach anyone, and its signing secret is forgotten

```sh
palbase messaging:hook:remove
```

### `palbase messaging:hook:secret:rotate`

Make the hook's signing secret anew: printed this once, or kept in a secret with --secret-to; the old one signs nothing more

```sh
palbase messaging:hook:secret:rotate [--secret-to <NAME> [--dev]]
```

The hook's calls are signed with the new secret alone from now: the endpoint verifies them with it (a machine reads a secret kept with --secret-to at its next start).

```text
      --secret-to <NAME>  keep the new signing secret in the environment's secret NAME instead of printing it
      --dev               with --secret-to: the development secrets, not production
```

### `palbase messaging:reports:list`

The reports people made, newest first: why, whom, which messages (what they carry: messaging:reports:get)

```sh
palbase messaging:reports:list [--status open|resolved] [--limit <n>] [--cursor <cursor>]
```

```text
      --status <status>  only the open ones, or only the resolved ones
      --limit <n>        at most this many (1–100, default 30)
      --cursor <cursor>  the next page, as the last one said it
```

### `palbase messaging:reports:get`

One report with what it carries: the reporter's note, what the messages it names said when reported and before they were edited

```sh
palbase messaging:reports:get <report id>
```

An owner's or an admin's (a member lists the reports, without what they carry); the read is in the project's access log. --json carries the messages' files with the keys that open them.
A report of a group a person deleted says who deleted it and when; naming no message, it carries the last 30 messages the reporter saw in it.
A report is deleted, with what it carries, 190 days after it is resolved; one never resolved, 2 years after it was made.

### `palbase messaging:reports:resolve`

Resolve a report, saying what came of it in the project's own words

```sh
palbase messaging:reports:resolve <report id> --resolution <text>
```

```text
      --resolution <text>  what came of it: 1 to 64 characters (warned, removed, nothing found…)
```

### `palbase messaging:access-log`

Each time people's messages were read or removed — by the project's server, or an owner or admin from Studio or the CLI — newest first: what, which conversation, whose, by whom (kept 400 days)

```sh
palbase messaging:access-log [--limit <n>] [--cursor <cursor>]
```

```text
      --limit <n>        at most this many (1–200, default 50)
      --cursor <cursor>  the next page, as the last one said it
```

### `palbase messaging:conversations:list`

The project's conversations, or a person's with --user, or a space's with --space, the latest first: whose, how many people, when it last moved

```sh
palbase messaging:conversations:list [--user <user id>] [--space <space>] [--limit <n>] [--cursor <cursor>]
```

```text
      --user <user id>   only this person's conversations
      --space <space>    only the conversations of this space (as org:<id>)
      --limit <n>        at most this many (1–100, default 30)
      --cursor <cursor>  the next page, as the last one said it
```

### `palbase messaging:messages:list`

What a conversation said, newest first — each read in the project's access log

```sh
palbase messaging:messages:list <conversation id> [--limit <n>] [--cursor <cursor>]
```

An owner's or an admin's: a member sees the conversations and the reports, not what was said.
--json carries the messages whole, their files with the keys that open them.

```text
      --limit <n>        at most this many (1–100, default 50)
      --cursor <cursor>  the next page, as the last one said it
```

### `palbase messaging:messages:delete`

Remove a message for everyone in its conversation: what it said and its files go (in the access log)

```sh
palbase messaging:messages:delete <conversation id> <message id>
```

It is not undone: asked before it is done, whatever the environment (-y confirms).

## `calls`

### `palbase calls:settings:get`

How the environment runs its calls: how many a call holds, how many calls a person may start in an hour, the hook

```sh
palbase calls:settings:get
```

### `palbase calls:settings:set`

Change how the environment runs its calls: a setting left out is left as it is

```sh
palbase calls:settings:set [--max-participants <n>] [--calls-per-hour <n>]
```

A call holds at most --max-participants, people and the project's bots together, as the setting was when the call was made: a change holds for the calls made after it.
Every call's media, one to one or in a group, goes through the platform's media server: no device learns another's address.
A person who has started --calls-per-hour calls in the last hour is refused another (too_many_calls).
Only what changes is sent: a change made beside this one to another setting stays.

```text
      --max-participants <n>  how many a call holds, people and bots together (2–100)
      --calls-per-hour <n>    how many calls one person may start in an hour (1–1000)
```

### `palbase calls:hook:get`

The hook asked whom one may call: where it is, how long it is waited for, what is done when it does not answer (never its secret)

```sh
palbase calls:hook:get
```

### `palbase calls:hook:set`

Set the hook asked whom one may call, or change it; a new hook's signing secret is printed this once, or kept in a secret with --secret-to

```sh
palbase calls:hook:set [--url <url>] [--timeout-ms <ms>] [--on-error allow|deny] [--places on|off] [--secret-to <NAME> [--dev]]
```

Before a call is made, or more people are asked into one, the hook is POSTed {"event": "calls.can_call", "action": "start" | "invite", "from_user_id", "to_user_ids", "video", "call_id", "conversation_id"}, signed as Standard Webhooks sign (webhook-id, webhook-timestamp, webhook-signature), and answers 200 {"allowed_user_ids": […]}: only those are called, and with none the call is refused.
With --places on, the hook is asked of places too ({"action": "place", "place", "from_user_id", "to_user_ids": [that person]}): it says who may see and join the meeting held at a place of the app (a channel). Off (a new hook), places are not asked of it, and a place's meeting is seen only by the people asked into it.
A new hook takes --url (a URL on the public internet). Its signing secret is printed this once, or kept in the environment's secrets with --secret-to (production; --dev: development) and printed nowhere. A hook changed keeps its secret: palbase calls:hook:secret:rotate makes a new one.

```text
      --url <url>              where the hook is asked
      --timeout-ms <ms>        how long it is waited for: 100 to 5000 (a new hook: 2000)
      --on-error <allow|deny>  when it does not answer: allow everyone, or deny and the call is refused (a new hook: deny)
      --places <on|off>        the hook answers places too: who may see and join a channel's meeting (a new hook: off)
      --secret-to <NAME>       keep the new signing secret in the environment's secret NAME instead of printing it
      --dev                    with --secret-to: the development secrets, not production
```

### `palbase calls:hook:remove`

Remove the hook: anyone may call anyone (blocks aside), and its signing secret is forgotten

```sh
palbase calls:hook:remove
```

### `palbase calls:hook:secret:rotate`

Make the hook's signing secret anew: printed this once, or kept in a secret with --secret-to; the old one signs nothing more

```sh
palbase calls:hook:secret:rotate [--secret-to <NAME> [--dev]]
```

The hook's calls are signed with the new secret alone from now: the endpoint verifies them with it (a machine reads a secret kept with --secret-to at its next start).

```text
      --secret-to <NAME>  keep the new signing secret in the environment's secret NAME instead of printing it
      --dev               with --secret-to: the development secrets, not production
```

### `palbase calls:list`

The project's calls, or a person's with --user, newest first: kind, voice or video, state, why it ended, who called, how many were in it, how long

```sh
palbase calls:list [--user <user id> [--missed]] [--state ringing|active|ended] [--limit <n>] [--cursor <cursor>]
```

A call's length is from its answer to its end, in seconds: a group call, which no one answers, has its people's seconds in calls:get.

```text
      --user <user id>   only this person's calls
      --missed           with --user: only the calls they missed (or were busy for)
      --state <state>    only the calls ringing, going on (active), or over (ended)
      --limit <n>        at most this many (1–100, default 20)
      --cursor <cursor>  the next page, as the last one said it
```

### `palbase calls:get`

One call with its people and bots: how each was in it (rung, joined, left, declined, missed, busy), for how many seconds, and what the media server sent them

```sh
palbase calls:get <call id>
```

Every call's media goes through the platform's media server, and a call is billed by the data it sent the call's people: each one's, in bytes, is as its meter last told it (up to a minute behind).
--json carries the call whole: its people's names and pictures, the caller's app's words about it (metadata), each one's bytes.

### `palbase calls:end`

End a call for everyone in it (asked before it is done, whatever the environment)

```sh
palbase calls:end <call id>
```

It is not undone: asked before it is done, whatever the environment (-y confirms). A call already over is left as it is.

## `config`

### `palbase config:diff`

Compare two environments' settings or preview a PalPay publication with --only palpay

```sh
palbase config:diff --from <env> --to <env> [--only <modules>]
```

- a key only in --from, + only in --to, ~ in both with other values. Ids, times and versions are not compared; a secret is compared as set or not, never by its value.
Exit code 0 when they are the same, 1 when they differ. --json gives each difference with both values.
For --only palpay, --out saves the reviewed plan in a new private file. With no --out, --json includes the approval. A blocker returns its code and key without a publishable file.
Use palbase palpay:schema config:diff --json for the --map schema and examples. Only published screens are read. All referenced assets must exist in the destination. Use destination IDs for edits after the first publication.

```text
      --from <env>      the environment compared from (slug or ref)
      --to <env>        the environment compared to (slug or ref)
      --only <modules>  choose among auth,storage,flags,notify,realtime,analytics,messaging,calls (the default), or use --only palpay for a reviewed publication
      --map <path | ->  PalPay destination mapping JSON from a file or stdin
      --out <new file>  save the reviewed PalPay plan to publish with config:copy
```

### `palbase config:copy`

Make one environment's module settings equal to another's (secrets excepted: their names are said)

```sh
palbase config:copy --from <env> --to <env> [--only <modules>] [--confirm-retention-loss]
```

It shows the differences, asks before changing a production environment (-y confirms), changes the target, and compares again.
A secret is never copied: a provider's credentials and a sign-in client's secret are listed by name for you to set. A new hook or OAuth client gets its own secret, printed this once.
What the target holds that its users depend on is not taken by a copy: a bucket with files, a role users hold, a topic users follow are left and said.
Machines, databases and sites are not settings: they are the project's, each bound to one environment (machines:create -E, machines:move --to).
Exit code 0 when the two are the same afterwards, 1 when a difference remains.
PalPay requires --only palpay, the preview from config:diff --out, and an idempotency key. Replaying that file with the same key returns the original publication. A changed destination rejects a new publication.

```text
      --from <env>               the environment compared from (slug or ref)
      --to <env>                 the environment compared to (slug or ref)
      --only <modules>           choose among auth,storage,flags,notify,realtime,analytics,messaging,calls (the default), or use --only palpay for a reviewed publication
      --confirm-retention-loss   allow removing realtime channels or shortening retention
      --file <path | ->          the reviewed PalPay preview file or stdin
      --idempotency-key <value>  a distinct key for each PalPay publication
```

## `secrets`

### `palbase secrets:list`

The environment's secrets by name, with their version — never their values

```sh
palbase secrets:list [--dev | --pipelines]
```

```text
      --dev        the development set (what a backend on a developer's computer reads, and a machine started with it), not production — whatever the environment is named
      --pipelines  the pipelines set: what the jobs of a connected repository's workflows are given
```

### `palbase secrets:set`

Set a secret: its value is read from stdin, never from the command line

```sh
palbase secrets:set <NAME> [--dev | --pipelines [--branch <pattern>]… [--tag <pattern>]…] < value
```

An environment has two sets, production and development, whatever the environment is named: Development's machines may start with its production set. A machine starts with the set it names (machines:update --secrets), and a change of that set rolls it out with the new value; a backend run with palbase run or env:pull reads development.
It says which of the environment's machines start with the set, and warns when none does.
--pipelines writes the set of its own that the jobs of a connected repository's workflows are given: each job the secrets it names. No machine starts with it, and a value of it is never read back. Whoever can push a branch can write a job that names it: --branch and --tag keep it to the runs of those, and to no pull request. Setting it again without them leaves that as it is (secrets:only changes it).

```text
      --dev               the development set (what a backend on a developer's computer reads, and a machine started with it), not production — whatever the environment is named
      --pipelines         the pipelines set: what the jobs of a connected repository's workflows are given
      --branch <pattern>  with --pipelines: give it to runs of this branch alone (repeat it, or a comma list; release/* is every branch under release/)
      --tag <pattern>     with --pipelines: give it to runs of this tag alone (v*)
```

### `palbase secrets:only`

Keep a pipelines secret to the runs of some branches and tags, its value as it is

```sh
palbase secrets:only <NAME> (--branch <pattern>… | --tag <pattern>… | --every-run)
```

A job that names it in a run of another branch or tag, or of a pull request, fails and says why. What you name replaces what was there: `*` is a name's part (`release/*`), `**` any name.

```text
      --branch <pattern>  with --pipelines: give it to runs of this branch alone (repeat it, or a comma list; release/* is every branch under release/)
      --tag <pattern>     with --pipelines: give it to runs of this tag alone (v*)
      --every-run         give it to every run again
```

### `palbase secrets:get`

Print one development secret's value (an admin's): a production secret's is never read back

```sh
palbase secrets:get <NAME> --dev
```

A production secret's value is never read back, by anyone: only the machines that start with it are given it, and it is changed by setting it again (secrets:set). The development set is what a backend on your computer reads (palbase run, env:pull): secrets:get NAME --dev prints one.

```text
      --dev  the development set (what a backend on a developer's computer reads, and a machine started with it), not production — whatever the environment is named
```

### `palbase secrets:unset`

Take a secret away

```sh
palbase secrets:unset <NAME> [--dev | --pipelines]
```

```text
      --dev        the development set (what a backend on a developer's computer reads, and a machine started with it), not production — whatever the environment is named
      --pipelines  the pipelines set: what the jobs of a connected repository's workflows are given
```

### `palbase secrets:versions`

A secret's versions, newest first — never their values

```sh
palbase secrets:versions <NAME> [--dev | --pipelines]
```

```text
      --dev        the development set (what a backend on a developer's computer reads, and a machine started with it), not production — whatever the environment is named
      --pipelines  the pipelines set: what the jobs of a connected repository's workflows are given
```

### `palbase secrets:rollback`

Put a secret back to one of its versions (a new version with that value)

```sh
palbase secrets:rollback <NAME> --version <n> [--dev | --pipelines]
```

```text
      --dev          the development set (what a backend on a developer's computer reads, and a machine started with it), not production — whatever the environment is named
      --pipelines    the pipelines set: what the jobs of a connected repository's workflows are given
      --version <n>  the version to go back to
```

### `palbase secrets:audit`

Every read and write of the environment's secrets, newest first: which secret, which key did it, when — never a value

```sh
palbase secrets:audit [--name <NAME>] [--dev | --prod | --pipelines] [--limit <n>]
```

A backend that reads the secrets at boot (palbase run, a machine) shows here as a read, with the key it read with: palbase keys:list names the key.
An encrypted column's values opened through Palbase (Studio's table, a secret key) are recorded under the column's address: --name patients.tc lists who opened them, and when.

```text
      --name <NAME>  only this secret's, or an encrypted field's opens (table.column)
      --dev          only the development secrets
      --prod         only the production secrets
      --pipelines    only the pipelines secrets
      --limit <n>    how many (default 30)
```

## `fields`

### `palbase fields:list`

The keys the environment's encrypted database fields are sealed with — never the keys themselves

```sh
palbase fields:list
```

### `palbase fields:rotate`

Make a new key for the environment's encrypted fields (an owner's or an admin's)

```sh
palbase fields:rotate
```

It comes into force in five minutes: by then every running backend has fetched it. New values are sealed with it from then on; a palbase/backend app seals its older values again with it, in the background.
The older keys go on opening what they sealed.

### `palbase fields:keys`

Download the environment's field keys into a file (its owner's): what opens a dump of its database elsewhere

```sh
palbase fields:keys --out <file>
```

The file opens every encrypted field of the environment: keep it as you would the database's password. It is the shape palbase/server's Fields reads: new Fields({ fetch: async () => JSON.parse(readFileSync(file, 'utf8')) }).
The download is in the secrets audit trail (secrets:audit).

```text
      --out <file>  where the keys go (made readable by you alone); never the screen
```

## `transit`

### `palbase transit:list`

The keys the encrypted fields of a request to the environment's backend are sealed to — their public halves alone

```sh
palbase transit:list
```

### `palbase transit:rotate`

Make a new key for the encrypted fields of requests to the backend (an owner's or an admin's)

```sh
palbase transit:rotate [--retire-previous]
```

Apps seal to it from their next fetch of the project's keys (within the hour), or at once with --retire-previous: every older key is retired with it — what to do when one may have been taken — and an app that seals to a retired one is told so, fetches the keys again and sends its call once more.
No app needs a new build: an app holds the project's signing key, not its keys.

```text
      --retire-previous  retire every older key at once
```

### `palbase transit:retire`

Retire a transit key that is not the one in use: no request sealed to it opens from then on

```sh
palbase transit:retire <key>
```

## `webhooks`

### `palbase webhooks:list`

The environment's webhook endpoints: where its events go, which (never their secrets)

```sh
palbase webhooks:list
```

### `palbase webhooks:create`

Add a webhook endpoint; its signing secret is printed this once, or kept in a secret with --secret-to

```sh
palbase webhooks:create <url> [--events <a,b>] [--secret-to <NAME> [--dev]]
```

A machine is given its own endpoint and its secret (PALBASE_WEBHOOK_SECRET) by the platform, for the events its app takes: this is for another receiver. --secret-to keeps the secret in the environment's secrets (production; --dev: development) and prints it nowhere.

```text
      --events <list>     the events it is sent, comma-separated (user.deleted, …); none: every event
      --secret-to <NAME>  keep its signing secret in the environment's secret NAME instead of printing it
      --dev               with --secret-to: the development secrets, not production
```

### `palbase webhooks:update`

Change a webhook endpoint's address or events (its secret stays)

```sh
palbase webhooks:update <id> [--url <url>] [--events <a,b>|""]
```

```text
      --url <url>      where it is delivered now
      --events <list>  the events it is sent now, comma-separated; "" for every event
```

### `palbase webhooks:delete`

Remove a webhook endpoint: its events are no longer delivered there

```sh
palbase webhooks:delete <id>
```

### `palbase webhooks:deliveries:list`

The deliveries the platform gave up on after its tries, still owed (--failed), or every one kept 30 days (--all)

```sh
palbase webhooks:deliveries:list [--failed] [--all]
```

```text
      --failed  those it gave up on and still owes (the default)
      --all     every one kept, those delivered again among them
```

### `palbase webhooks:deliveries:redeliver`

Send a failed delivery again: the same event, its id and body, to the endpoint it failed at, within seconds

```sh
palbase webhooks:deliveries:redeliver <id>
```

As Stripe's Resend: the receiver takes an event more than once by its Palbase-Event-Id. An admin's; it is written to the organization's audit log.

## `workspaces`

### `palbase workspaces:list`

The environment's synchronized workspaces: name, id, storage, seq, files, size

```sh
palbase workspaces:list
```

### `palbase workspaces:get`

One workspace: storage configuration, head revision, file count and byte size

```sh
palbase workspaces:get <id-or-name>
```

### `palbase workspaces:create`

Create a workspace on Palbase managed storage, or on your own S3 bucket with --byos

```sh
palbase workspaces:create [name] [--byos --endpoint <url> --bucket <name> --access-key-id <key>]
```

Without --byos, the workspace stores blobs in Palbase managed object storage.
With --byos, pipe the S3 secret access key on stdin (never passed as a flag): printf "%s" "$SECRET" | palbase workspaces:create app-ios --byos --endpoint https://… --bucket my-bucket --access-key-id AKIA…

```text
      --byos                          back this workspace with your own S3-compatible bucket (secret read from stdin)
      --endpoint <https-url>          S3-compatible HTTPS endpoint (e.g. https://s3.example.com)
      --bucket <bucket>               S3 bucket name
      --region <region>               S3 region (default: auto)
      --prefix <prefix>               optional object key prefix inside the bucket
      --access-key-id <key-id>        S3 access key ID (secret access key is read from stdin)
      --presign-endpoint <https-url>  optional public HTTPS endpoint used for presigned transfer URLs
      --virtual-host                  use virtual-hosted-style bucket URLs instead of path-style
```

### `palbase workspaces:delete`

Delete a workspace (refused if attached unless --force is passed)

```sh
palbase workspaces:delete <id-or-name> [--force]
```

```text
      --force  delete even when attached resources still reference this workspace
```

### `palbase workspaces:storage:set`

Rotate BYOS S3 credentials or update BYOS endpoint settings on a BYOS workspace

```sh
palbase workspaces:storage:set <id-or-name> --endpoint <url> --bucket <name> --access-key-id <key>
```

Pipe the new S3 secret access key on stdin. The bucket is probed before saving.

```text
      --endpoint <https-url>          S3-compatible HTTPS endpoint (e.g. https://s3.example.com)
      --bucket <bucket>               S3 bucket name
      --region <region>               S3 region (default: auto)
      --prefix <prefix>               optional object key prefix inside the bucket
      --access-key-id <key-id>        S3 access key ID (secret access key is read from stdin)
      --presign-endpoint <https-url>  optional public HTTPS endpoint used for presigned transfer URLs
      --virtual-host                  use virtual-hosted-style bucket URLs instead of path-style
```

### `palbase workspaces:byos:test`

Test a BYOS S3 bucket connection (SSRF check + live write/head/delete/presign probe)

```sh
palbase workspaces:byos:test --endpoint <url> --bucket <name> --access-key-id <key>
```

Pipe the S3 secret access key on stdin; nothing is persisted.

```text
      --endpoint <https-url>          S3-compatible HTTPS endpoint (e.g. https://s3.example.com)
      --bucket <bucket>               S3 bucket name
      --region <region>               S3 region (default: auto)
      --prefix <prefix>               optional object key prefix inside the bucket
      --access-key-id <key-id>        S3 access key ID (secret access key is read from stdin)
      --presign-endpoint <https-url>  optional public HTTPS endpoint used for presigned transfer URLs
      --virtual-host                  use virtual-hosted-style bucket URLs instead of path-style
```

### `palbase workspaces:tokens:list`

A workspace's sync tokens and workspace-scoped S3 keys

```sh
palbase workspaces:tokens:list <id-or-name> [--kind sync|s3]
```

```text
      --kind <sync|s3>  filter by token kind
```

### `palbase workspaces:tokens:create`

Mint a workspace sync token (pwt_…) or workspace-scoped S3 key pair (shown once)

```sh
palbase workspaces:tokens:create <id-or-name> [--kind sync|s3] [--access rw|ro] [--label <text>] [--ttl <seconds>]
```

```text
      --kind <sync|s3>  sync (default) or s3
      --access <rw|ro>  rw (default) or ro
      --label <text>    optional human label (e.g. mac-builder)
      --ttl <seconds>   time-to-live in seconds
```

### `palbase workspaces:tokens:revoke`

Revoke a workspace sync token or workspace-scoped S3 key immediately

```sh
palbase workspaces:tokens:revoke <id-or-name> <token-id>
```

### `palbase workspaces:s3-keys:list`

List project-wide S3 access keys spanning all workspaces in the environment

```sh
palbase workspaces:s3-keys:list
```

### `palbase workspaces:s3-keys:create`

Mint a project-wide S3 access key pair spanning every workspace in the environment (shown once)

```sh
palbase workspaces:s3-keys:create [--access rw|ro] [--label <text>] [--ttl <seconds>]
```

```text
      --access <rw|ro>  rw (default) or ro
      --label <text>    optional human label (e.g. ci-rclone)
      --ttl <seconds>   optional time-to-live in seconds
```

### `palbase workspaces:s3-keys:revoke`

Revoke a project-wide workspace S3 key immediately

```sh
palbase workspaces:s3-keys:revoke <key-id>
```

## `ai`

### `palbase ai:usage`

The environment's uses of models, newest first: what each was, what it cost, and whose key it went out with

```sh
palbase ai:usage [--kind text|embedding|decision|image|video|stt|tts|voice|web_search|machine] [--metadata key=value]… [--limit <n>] [--cursor <cursor>]
```

```text
      --kind <kind>           only uses of this kind (text, embedding, decision, image, video, stt, tts, voice, web_search, machine)
      --metadata <key=value>  only uses carrying this label (repeat for several): a product's spend, a task's
      --limit <n>             at most this many (1–500, default 50)
      --cursor <cursor>       the next page, as the last one said it
```

### `palbase ai:decide`

Ask a decision model typed questions about an input — how likely a statement is true of it, which option fits, where it falls on levels — answered with probabilities, billed on its own line

```sh
palbase ai:decide --input <text|json> --questions <json> [--model <decision model>]
```

Each question is {"yes": statement}, {"choose": options} or {"score": levels} (lowest first), by name, 1 to 100 of them, as JSON: --questions with {"complaint": {"yes": "The customer is complaining."}, "topic": {"choose": ["billing", "shipping"]}}.
--model names a decision model (palbase ai:models lists them); left out, the environment's default (ai:settings:set --decision-model) answers, and the next one when its provider does not.

```text
      --input <text|json>  what the questions are asked of: text, or any JSON value
      --questions <json>   the questions by name: {"name": {"yes"|"choose"|"score": …}}
      --model <model>      a decision model by name (default: the environment's)
```

### `palbase ai:spend`

What Palbase's models cost the environment this month: its project's free dollar and what is left of it to it, the monthly budget, and whether they serve it now — and if not, why

```sh
palbase ai:spend
```

Palbase's models are the platform's provider keys. A month brings a project a dollar of them free, its environments together: what is left of it to this one is what its other environments have not spent. Past it a Free project's environments use their own provider keys (ai:providers:set); a Pay as you go project's payment account pays, at the provider's price and 10%.
Its own provider keys always serve it, and are not counted here: their provider bills them.

### `palbase ai:shadow`

What auto would have chosen beside the environment's named turns, summed: how many, what they cost on the models they named and, estimated, on auto's choices, and the models auto would have chosen

```sh
palbase ai:shadow [--days <1-90>]
```

An environment that shadows (palbase ai:settings:set --auto-shadow on) has auto asked, beside each turn that names its model, what it would have chosen; asking is billed to it. This sums the turns that began in the last days (30 when none is said) and have ended.
The cost on auto's choices is an estimate: the same prompt, cache and answer at the catalogue's price now. How many steps auto's model would have taken is not known: no turn ran on it. A turn's subagents are in neither cost.

```text
      --days <1-90>  the last this many days (default 30)
```

### `palbase ai:models`

The models the environment may name — every text model with its rungs, window and price, and the embedding and picture models

```sh
palbase ai:models
```

### `palbase ai:providers:list`

The providers the environment calls with its own key (never the keys): its calls go out with them instead of the platform's

```sh
palbase ai:providers:list
```

### `palbase ai:providers:set`

Call a provider with the environment's own key: the key is piped in or typed unseen, never shown or put on the command line

```sh
palbase ai:providers:set <provider> [--key-stdin] < key.txt
```

Without --key-stdin the key is asked for at the terminal, and not echoed as it is typed or pasted.

```text
      --key-stdin  read the key from stdin (a pipe, a file)
```

### `palbase ai:providers:remove`

Forget the environment's own key for a provider: its calls go out with the platform's again

```sh
palbase ai:providers:remove <provider>
```

### `palbase ai:settings:get`

What the environment allows its chats — whether the app's users talk to the agents, how often, how much history is kept, whether their work has its open secrets — and its monthly AI budget

```sh
palbase ai:settings:get
```

### `palbase ai:settings:set`

Change what the environment allows its chats, and its monthly AI budget: a setting left out is left as it is

```sh
palbase ai:settings:set [--clients on|off] [--messages-per-minute <n>] [--history-limit <bytes>|none] [--monthly-budget <usd>|none] [--open-secrets-for-app-users yes|no] [--user-machines on|off] [--user-machine-limit <n>] [--member-agents <names>|empty] [--member-models <names>|empty] [--member-local-models <names>|empty] [--member-efforts <rungs>|empty] [--member-delete off|owner|all] [--member-rename off|owner|all] [--member-archive on|off] [--user-daily-limit <usd>|none] [--user-monthly-limit <usd>|none] [--user-chats-per-hour <n>] [--user-turns-at-once <n>] [--member-voice-control on|off] [--allow-client-handoff on|off] [--deleted-user-messages keep|delete] [--auto-leaning cost|balanced|quality] [--auto-allow <models>|none] [--auto-deny <models>|none] [--auto-shadow on|off] [--palbase-key-fallback on|off] [--fallback-models <json>|none] [--decision-model <model>|default] [--client-direct on|off] [--subagent-depth <n>] [--subagents-at-once <n>]
```

--open-secrets-for-app-users yes lets the work an app's user starts (a member's message, goal or voice) have the environment's open secrets (ai:env:set --open): anyone who signs in to the app can then drive an agent to read them — asked of you wherever it is turned on (-y confirms it). Off (the default), only the work its developers and its server start has them. Said, yes or no, by an owner or an admin of the organization signed in as themselves, never with a key or a token (PALBASE_TOKEN): refused before anything is sent.
--monthly-budget is the most the environment spends a month on Palbase's models (the platform's provider keys), at what it is billed: past it a call they would serve is refused (ai_budget_reached) until the month turns (UTC) or the budget is raised, and the organization's owners are emailed once. Its own provider keys are not counted: their provider bills them. palbase ai:spend says what is spent.
Only an owner or an admin of the organization sets it, as themselves: a member's change of it is refused, and so is a key's or a token's — what spends the money does not raise its own limit.
--user-machines on lets the app's signed-in users enrol a Mac or a Linux box of their own from the app, with their session and no secret key on the device (pb.ai.machines.keys.create); off (the default), such a key is refused (user_machines_disabled) and only the server mints one for a user it names. Turned off, the machines people already enrolled stay theirs and keep serving. --user-machine-limit is how many machines one user holds at most (1–20, 3 by default), a key still waiting for its machine counted as one: a user at it mints no new key (machine_limit_reached); lowered, nobody's machine is taken away.
What the app's signed-in members do with their own session: --member-agents names the agents a member starts a chat with (comma-separated, empty: no member starts one; it needs --user-daily-limit and --user-monthly-limit above 0); --member-local-models adds choices only on the signed-in chat owner's own read-only coding CLI. It gives no Cloud access. --member-models and --member-efforts name what a chat's owner picks its model and effort from (efforts: none, minimal, low, medium, high, xhigh, max; empty offers no effort at all); --member-delete says who deletes a chat for everyone besides the server (off, owner, all); --member-rename who names a chat (off, owner, all); --member-archive whether a member archives a chat from their own list; --user-daily-limit and --user-monthly-limit are the most one person's AI work costs a day and a month, in US dollars (0: no spending; none: no limit); --user-chats-per-hour is the most chats one member starts an hour (1–10000); --user-turns-at-once is the most turns one person has at work at once (1–100, 2 by default): one past it is refused (too_many_turns) until a turn of theirs ends; --member-voice-control on lets a voice's starter wake and put to sleep a manual voice of their own, and any member of the chat put it to sleep (off, the default: the server alone does); --deleted-user-messages is what becomes of a deleted account's messages in the chats others are in: keep (written by "Deleted user") or delete.
--allow-client-handoff on lets a signed-in app user hand a chat off to another target (a machine, the cloud) with their own session (pb.ai.chats.open(...).handoff); off (the default) keeps handoffs to the server. Turning it on is an owner's or an admin's, signed in as themselves.
Making any of these wider — an agent, a model or an effort added, delete, rename or archive turned wider, a limit or the chats an hour raised, deleted accounts' messages deleted — is an owner's or an admin's, signed in as themselves, never a key's or a token's (PALBASE_TOKEN); narrowing is anyone's.
A turn of model auto (a chat's, an agent's, POST /ai/v1/responses with model auto) is given its model and effort as it begins: --auto-leaning says how it chooses (cost: the cheapest that will do; balanced, the default; quality: the best), --auto-allow the models it may choose among (comma-separated; none: every text model the environment can call, the newest of each family), --auto-deny those it never chooses (none: no list), --auto-shadow on writes, beside each turn that names its model, what auto would have chosen (its decision is the environment's, in no turn's cost).
--subagent-depth is how deep the environment's subagents nest (1 to 16; 1, the default: a run starts subagents and a subagent does not start its own) and --subagents-at-once how many one run has working at once (1 to 64; 10 by default); at once to the power of the depth is at most 1,000,000 (64 at once nest at most 3 deep). Raising either is an owner's or an admin's, signed in as themselves, never a key's or a token's; lowering it is anyone's.
When a model's provider does not serve a call before its answer starts (down, overloaded, rate limited, unreached, its key refused): --palbase-key-fallback on goes on with the same model on Palbase's key for a call on the environment's own key (on by default; turning it back on is an owner's or an admin's, signed in as themselves), and --fallback-models the lists a turn goes on with, by its model (a JSON object: {"gpt-6-luna": ["claude-haiku-5-5"], `"*"`: ["gemini-3.8-flash"]}; none clears them).
--decision-model is the decision model palbase ai:decide and an app's pb.ai.decide ask when they name none (default: the catalogue's). --client-direct on lets the environment's apps ask its models directly (pb.ai.ask/generate/stream/decide) as a signed-in person, within their allowance; turning it on is an owner's or an admin's, signed in as themselves.

```text
      --clients <on|off>                      the app's users talk to the agents of their chats with their own session
      --messages-per-minute <n>               how many messages one user sends a minute (1–600)
      --history-limit <bytes|none>            the chat history kept at most, in bytes; none: the plan's
      --monthly-budget <usd|none>             the most spent a month on Palbase's models, in US dollars (0.01–1000000, cents at most); none: no budget
      --open-secrets-for-app-users <yes|no>   the work an app's user starts has the environment's open secrets
      --user-machines <on|off>                the app's signed-in users enrol machines of their own
      --user-machine-limit <n>                how many machines one user holds at most (1–20)
      --member-agents <names|empty>           the agents a member starts a chat with themselves (comma-separated; empty: none)
      --member-local-models <models|empty>    extra models on the chat owner’s own read-only coding CLI (bare model names, comma-separated, empty to clear)
      --member-models <models|empty>          the models a chat's owner picks its model from (comma-separated; empty: none)
      --member-efforts <rungs|empty>          the effort rungs a chat's owner picks from (none, minimal, low, medium, high, xhigh, max; empty: no effort)
      --member-delete <off|owner|all>         who deletes a chat for everyone besides the server
      --member-rename <off|owner|all>         who names a chat besides the server
      --member-archive <on|off>               a member archives a chat from their own list
      --user-daily-limit <usd|none>           the most one person's AI work costs a day, in US dollars (0: no spending)
      --user-monthly-limit <usd|none>         the most one person's AI work costs a month, in US dollars (0: no spending)
      --user-chats-per-hour <n>               the most chats one member starts an hour (1–10000)
      --user-turns-at-once <n>                the most turns one person has at work at once (1–100)
      --member-voice-control <on|off>         a voice's starter wakes and sleeps their manual voice; any member of the chat puts it to sleep
      --allow-client-handoff <on|off>         a signed-in app user hands a chat off to another target with their own session (off: only the server does)
      --deleted-user-messages <keep|delete>   what becomes of a deleted account's messages in chats others are in
      --auto-leaning <cost|balanced|quality>  how a turn of model auto chooses its model
      --auto-allow <models|none>              the models a turn of auto may choose among (none: every model the environment can call)
      --auto-deny <models|none>               the models a turn of auto never chooses (none: no list)
      --auto-shadow <on|off>                  write, beside a turn that names its model, what auto would have chosen
      --palbase-key-fallback <on|off>         a call on the environment's own key its provider did not serve goes on with the same model on Palbase's key
      --fallback-models <json|none>           the models a turn goes on with when its model's provider fails, by its model ({"*": [...]} for every model)
      --decision-model <model|default>        the decision model ai:decide and an app ask when they name none
      --client-direct <on|off>                the environment's apps ask its models directly as a signed-in person
      --subagent-depth <n>                    how deep subagents nest (1–16; 1, the default: a subagent does not start its own)
      --subagents-at-once <n>                 how many subagents one run has working at once (1–64; 10 by default)
```

### `palbase ai:pairs:list`

The environment's pairs: a name a turn takes as a model's, whose planner plans the turn and whose executor does the work

```sh
palbase ai:pairs:list
```

A pair's name is a model's name wherever one is written — an agent's model, a chat's, the members' models (--member-models), POST /ai/v1/responses. Its planner reads the task and writes the plan; its executor does the work; the turn comes back to the planner when the same check fails twice, when the executor says the plan does not fit, when a person's message changes the task, and once before a big piece of work is called done — three times a turn at most. A pair runs in Palbase's cloud alone. Two providers: the whole conversation goes to both, and each return to the planner sends it again.

### `palbase ai:pairs:set`

Name a pair, or change the one of that name: turns that name it take it from their next turn on

```sh
palbase ai:pairs:set <name> --planner <model|auto> --executor <model|auto>
```

Two active text models the environment can call (palbase ai:models), not one model twice, under a name no model has, nor auto; sixteen pairs at most.
Either model may be auto: auto chooses the executor of each turn by its demand, and the planner as the most demanding turn's, among the environment's models of every provider.

```text
      --planner <model>   the model that reads the task and writes the plan, or auto
      --executor <model>  the model that does the work, or auto
```

### `palbase ai:pairs:remove`

Forget a pair: refused while an agent, a chat or the members' models name it

```sh
palbase ai:pairs:remove <name>
```

### `palbase ai:agents:list`

The environment's agents: its backend's (its build's contract names them) and those it keeps, a draft and published versions

```sh
palbase ai:agents:list
```

### `palbase ai:agents:show`

One agent: where it stands and what it is — a kept one's published version (or its draft, or a version), a backend's last turn

```sh
palbase ai:agents:show <name> [--draft | --version <n>]
```

```text
      --draft        the draft, as the next publish makes a version of it
      --version <n>  that version, as it was published
```

### `palbase ai:agents:create`

Save the draft of an agent the environment keeps — a new one's, or a change of one's — and publish it with --publish

```sh
palbase ai:agents:create <name> [--from <file.json>] [--instructions <text>] [--description <text>] [--model <model>] [--tool <source:name>]… [--output-schema <file.json>] [--revision <n>] [--publish]
```

Its chats talk to the version published: a draft changes nothing until it is published (ai:agents:publish, or --publish here).
A change of an agent it keeps is made on its draft: each flag given replaces its field, and the rest stays.
--from is the whole definition as JSON ({ "instructions", "model", "tools": [{ "source", "name" }], "subagents", "output", … }) — or what ai:agents:generate --json printed; each flag given replaces its field.
--tool is source:name: `backend:<ai.tool>` (`backend:<machine>/<ai.tool>` for another machine's), `client:<ai.clientTool>`, `https:<endpoint>`, `mcp:<server>`, platform:web.search|web.fetch|workspace.fetch_archive (palbase ai:tools lists them). Given, the tools are those; a backend or client tool goes by its name alone, and the platform takes what it does from the build that declares it.
--revision is the draft's revision as it was read (ai:agents:show): when another was saved since, the save is refused (draft_changed) and nothing is lost.

```text
      --from <file.json>           the definition, as JSON
      --instructions <text>        what the agent is told to do
      --description <text>         what it is for, in a sentence or two
      --model <model>              the name of a model ai:models lists; left out, the default
      --tool <source:name>         a tool it is given (repeat for several)
      --output-schema <file.json>  the JSON Schema of its one-shot answers
      --revision <n>               the draft's revision the change is made on
      --publish                    publish the draft as the next version once it is saved
```

### `palbase ai:agents:publish`

Make the draft of an agent the next version, the one its chats talk to from their next turn

```sh
palbase ai:agents:publish <name> [--revision <n>]
```

```text
      --revision <n>  the draft as it was read: refused when another was saved since
```

### `palbase ai:agents:rollback`

Make a version an agent had the one its chats talk to again — and its draft that version

```sh
palbase ai:agents:rollback <name> <version>
```

### `palbase ai:agents:versions`

The versions an agent the environment keeps was published as, newest first, and the one its chats talk to

```sh
palbase ai:agents:versions <name> [--limit <n>] [--cursor <cursor>]
```

```text
      --limit <n>        at most this many (1–100, default 20)
      --cursor <cursor>  the next page, as the last one said it
```

### `palbase ai:agents:generate`

Write an agent from a description — instructions, a model, the environment's tools that fit — and save it as a draft with --save

```sh
palbase ai:agents:generate "<description>" [--name <name>] [--save] [--publish]
```

Nothing is kept unless --save (or --publish) says so: the definition is printed, for ai:agents:create --from.
It is written as you — your sign-in, or PALBASE_TOKEN — 20 an hour; the platform pays for it.

```text
      --name <name>  the name it is to have (left out: one is suggested)
      --save         save it as the draft of an agent of that name
      --publish      save it and publish it as the next version
```

### `palbase ai:agents:remove`

Forget an agent the environment keeps, its versions with it: its chats stay, and are refused a message until one of its name is there again

```sh
palbase ai:agents:remove <name>
```

### `palbase ai:templates:list`

List the project’s guardrailed client AI templates

```sh
palbase ai:templates:list
```

### `palbase ai:templates:publish`

Publish a guardrailed client AI template version so mobile/web apps can call it

```sh
palbase ai:templates:publish <name> [--version <n>]
```

```text
      --version <n>  specific version number to publish (defaults to latest draft)
```

### `palbase ai:templates:rollback`

Roll a guardrailed client AI template back to a prior version

```sh
palbase ai:templates:rollback <name> <version>
```

### `palbase ai:templates:remove`

Delete a guardrailed client AI template and all of its versions

```sh
palbase ai:templates:remove <name>
```

### `palbase ai:tools`

The tools an agent may be given: the backend's (its build's contract), the environment's endpoints, and the platform's

```sh
palbase ai:tools
```

### `palbase ai:chats:list`

The environment's chats, newest first — every one, a member's, or only active ones

```sh
palbase ai:chats:list [--member <user id>] [--status active|all] [--limit <n>] [--cursor <cursor>]
```

```text
      --member <user id>     only the chats this user is in
      --status <active|all>  active returns only chats with a running or waiting turn
      --limit <n>            at most this many (1–100, default 100)
      --cursor <cursor>      the next page, as the last one said it
```

### `palbase ai:chats:show`

One chat: its agent and members, and what they wrote, newest last — with what each turn cost (--cost)

```sh
palbase ai:chats:show <chat id> [--limit <n>] [--cost]
```

```text
      --limit <n>  its last this many messages (1–100, default 50)
      --cost       what each turn a message started cost, its subagents counted
```

### `palbase ai:chats:create`

Start a chat with one of the environment's agents — optionally on a runner pool and bound to a standalone workspace

```sh
palbase ai:chats:create --agent <name> [--pool <pool>] [--workspace <ws_id>] [--title <title>]
```

--agent is one of the environment's agents by name — its backend's, or one it keeps, whose published version each turn takes; name@N stays on version N.
--pool is one of its runner pools (ai:pools:list), by its id or its name: the chat's sessions run on the environment's own machines enrolled there. Left out, on the platform's own Linux machines.
--workspace binds an encrypted standalone workspace (palbase workspaces:list, ws_…) to the chat.

```text
      --agent <name>       the chat's agent, by name (name@N for a version)
      --pool <pool>        the runner pool its session runs on, by id or name
      --workspace <ws_id>  standalone workspace id (ws_…) bound to the chat
      --title <title>      the chat's title
```

### `palbase ai:chats:execution`

Show a chat's current execution target, target generation, machine online status, harnesses, and auto-failover state

```sh
palbase ai:chats:execution <chat id>
```

### `palbase ai:chats:handoff`

Teleport a chat session to another compute target and/or local ACP CLI harness

```sh
palbase ai:chats:handoff <chat id> --to <cloud|serverless|pool:<pool>|machine:<id>> [--harness claude-code|codex|gemini-cli|antigravity] [--when idle|after_turn|now] [--grace <seconds>] [--model <model>] [--effort <effort>]
```

Moves the chat session atomically (advancing target_generation so stale writes from the prior target are rejected with 409 superseded).
Leave --harness out to run on the Palbase single engine; pass --harness claude-code, codex, gemini-cli, or antigravity to execute through a locally installed ACP CLI on an enrolled machine.

```text
      --to <target>                 cloud, serverless, pool:<pool>, or machine:<machine_id>
      --harness <name>              ACP CLI harness: claude-code, codex, gemini-cli, or antigravity
      --when <idle|after_turn|now>  when to cut over (default idle)
      --grace <seconds>             grace window (1–60s) when --when now parks a running turn
      --model <model>               optional default model override on the new target
      --effort <effort>             optional default reasoning effort override
      --idempotency-key <key>       idempotency key so retries never double-teleport
```

### `palbase ai:chats:remove`

Delete a chat: a turn still running is stopped, and its history no longer counts

```sh
palbase ai:chats:remove <chat id>
```

### `palbase ai:endpoints:list`

The environment's HTTPS tools an agent may be given by name (their signing secrets are never said again); its MCP servers: palbase ai:mcp:list

```sh
palbase ai:endpoints:list
```

### `palbase ai:endpoints:remove`

Forget an HTTPS tool: an agent that names it is given it no more (an MCP server: palbase ai:mcp:remove)

```sh
palbase ai:endpoints:remove <name>
```

### `palbase ai:environments:list`

List the project's runtime environments (ephemeral or always_on)

```sh
palbase ai:environments:list
```

### `palbase ai:environments:get`

Inspect one runtime environment by name

```sh
palbase ai:environments:get <name>
```

### `palbase ai:environments:put`

Create or update a runtime environment (ephemeral or always_on)

```sh
palbase ai:environments:put <name> [--mode ephemeral|always_on] [--isolation strict|relaxed] [--image <image>] [--vm-profile macos-xcode|linux-vm] [--cpu <n>] [--memory-mb <n>] [--disk-mb <n>] [--idle-timeout <seconds>] [--min-warm <n>] [--max-instances <n>] [--egress default|restricted|none] [--allow-palbase-db] [--allow-host <host>]… [--setup <cmd>]…
```

```text
      --mode <ephemeral|always_on>         lifecycle mode (always_on never auto-parks)
      --isolation <strict|relaxed>         minimum sandbox isolation posture
      --image <image>                      base OCI container image
      --vm-profile <macos-xcode|linux-vm>  VM profile for isolated macOS or Linux sandboxes
      --cpu <n>                            vCPU count
      --memory-mb <mb>                     memory limit in MiB
      --disk-mb <mb>                       encrypted workspace disk budget in MiB
      --idle-timeout <seconds>             idle timeout before parking (0 for always_on)
      --min-warm <n>                       minimum pre-warmed instances
      --max-instances <n>                  maximum concurrent instances
      --egress <default|restricted|none>   outbound network egress policy
      --allow-palbase-db                   allow TLS/SSLRequest connectivity to project Palbase Postgres DBs
      --allow-host <host>                  allowlisted hostname when egress is restricted
      --setup <cmd>                        setup command executed when baking/initializing
```

### `palbase ai:environments:delete`

Delete a runtime environment and its build records

```sh
palbase ai:environments:delete <name>
```

### `palbase ai:pools:create`

Make a runner pool of the environment's: machines of your own, of one type, that a chat's workspace runs on

```sh
palbase ai:pools:create <name> --os linux|macos --arch amd64|arm64
```

A pool is of one type: its machines' operating system and architecture. Machines enrol into it with palbase-agent and a single-use key (ai:pools:keys:create); a chat runs on it when it names it (ai:chats:create --pool).
The environment scales it itself: ai:pools:state says what its machines hold and how many sessions wait.

```text
      --os <linux|macos>    its machines' operating system
      --arch <amd64|arm64>  its machines' architecture
```

### `palbase ai:pools:list`

The environment's runner pools: each one's type, its machines, the sessions they take and hold, and how many wait

```sh
palbase ai:pools:list
```

### `palbase ai:pools:delete`

Delete a runner pool with no machine left in it: cordon each machine, delete it once it holds no session, then the pool

```sh
palbase ai:pools:delete <pool>
```

### `palbase ai:pools:state`

A runner pool's state, as a scaling loop reads it: its machines, the sessions they take and hold, and how many wait since when

```sh
palbase ai:pools:state <pool>
```

### `palbase ai:pools:keys:create`

Mint a single-use key a machine enrols into a runner pool with: said once, here

```sh
palbase ai:pools:keys:create <pool> [--label <label>]
```

Save the key to a file on the machine and enrol it: palbase-agent enroll --url `<enroll_url>` --key-file `<file>` --capacity `<n>` (with --server-name and --ca-file when the answer names a server name and a CA) — the key never goes on a command line, where any process on the machine could read it; n is how many sessions the machine runs at once (1 or more, default 1). The machine serves the environment's sessions once whoever minted the key is gone.
It is minted by a person signed in, never with an environment's token (PALBASE_TOKEN).

```text
      --label <label>  what it is for — the machine it enrols
```

### `palbase ai:pools:keys:list`

A runner pool's enrolment keys — when each was minted, last used, revoked — none of them said again

```sh
palbase ai:pools:keys:list <pool>
```

### `palbase ai:pools:keys:revoke`

Revoke an enrolment key: no machine enrols with it any more

```sh
palbase ai:pools:keys:revoke <key id>
```

### `palbase ai:machines:cordon`

Cordon a machine of a runner pool: it takes no new session, and the sessions it holds go on

```sh
palbase ai:machines:cordon <machine id>
```

### `palbase ai:machines:resume`

Let a cordoned machine of a runner pool take sessions again

```sh
palbase ai:machines:resume <machine id>
```

### `palbase ai:machines:delete`

Delete a cordoned machine that holds no session from its runner pool: its palbase-agent is refused from then

```sh
palbase ai:machines:delete <machine id>
```

### `palbase ai:machines:harnesses`

List locally installed ACP CLI harnesses (claude-code, codex, gemini-cli, antigravity) reported by palbase-agent on a machine

```sh
palbase ai:machines:harnesses <machine id> [--pool <pool>]
```

```text
      --pool <pool>  the machine's runner pool (optional; searches all pools when omitted)
```

### `palbase ai:env:set`

Set a variable every session of the environment's agents has, and say where a secret may go: its value piped in or typed unseen, never shown or put on the command line

```sh
palbase ai:env:set <KEY> [--value-stdin] [--not-secret [--acknowledge-open]] [--host <host>]… [--inject header|query|body]… [--open --acknowledge-open] [--acknowledge-guessable] < value.txt
```

Every command of every session its agents begin from now has it — on the platform's machines and on its own pools — beside an agent's own (its definition's env), masked in a transcript. The value is sealed where the sessions run: never answered, never logged.
Without --value-stdin the value is asked for at the terminal, and not echoed as it is typed or pasted.
--not-secret says it is no secret: it is given to the agent as it is, with no hosts, never open; its value is masked and never shown either way. A secret made none is said with --acknowledge-open, or your yes at the terminal once the warning is shown; a new variable needs neither.
A secret is sealed (the default) or open. A sealed one says the hosts a request may carry it to (--host, 32 at most: an exact DNS name (api.stripe.com) or `*`. and one (`*.stripe.com`: one label more) — no IP address, port, single-label name or public suffix, and no wildcard over palbase.studio) and where in such a request it may be put (--inject: header, the default; query; body — never over plain http). Nothing of how a value is delivered changes until the proxy beside the machines swaps a sealed secret in only on a request to one of its hosts: one with no host yet is delivered as it is.
A sealed value is 8 bytes or more on one line (secret_unusable): a short one that is no secret — a region, a scheme — is set with --not-secret. One the platform finds a person may have chosen (fewer than 16 characters, or one kind of character only: secret_guessable) is kept sealed with --acknowledge-guessable, or with your yes at the terminal once the platform has said so; -y does not say it.
--host names all its hosts, those it had replaced — --host none takes them all away, and a sealed secret is made of an open one; ai:env:hosts:allow adds one.
--open: the agent reads it as it is, with no hosts and no inject — so anyone who can drive the environment's agents can get its value. Said with --acknowledge-open, or with your yes at the terminal once the warning is shown; -y does not say it.
--host, --inject or --open without --value-stdin changes what a variable set before says of itself and keeps its value (what is not given stays as it is): a person's change alone — an owner or an admin of the organization signed in as themselves (palbase login), never a key or a token (PALBASE_TOKEN), which say them with the value.

```text
      --value-stdin                 read the value from stdin (a pipe, a file)
      --not-secret                  it is no secret (its value is never shown either way)
      --host <host>                 a host a request may carry the secret to (repeat for several; none: no host)
      --inject <header|query|body>  where in a request to one of its hosts it may be put (repeat for several)
      --open                        the agent reads it as it is: no hosts, no inject
      --acknowledge-open            say you read that anyone who can drive the agents can get an open secret's value (or a secret made none's)
      --acknowledge-guessable       keep a value a person may have chosen sealed: say you read that an agent can confirm a guess at an allowed host
```

### `palbase ai:env:unset`

Remove a variable: sessions of the environment's agents begun from now no longer have it

```sh
palbase ai:env:unset <KEY>
```

### `palbase ai:env:list`

The variables every session of the environment's agents has: their names, whether each is a secret — sealed, with the hosts it may go to and where it is put, or open — and when each was set: never a value

```sh
palbase ai:env:list
```

### `palbase ai:env:hosts:allow`

Allow an ask — its host for its secret, a project's variable's or an agent's own — or let a variable's sealed secret go to one more host: only a host you know the secret belongs to

```sh
palbase ai:env:hosts:allow <request id> | <KEY> <host>
```

An agent can be led to send a secret anywhere: allow only a host you know the secret belongs to. palbase ai:env:hosts:requests lists the hosts the secrets were sent to that they are not allowed for, each by its request id.
`<request id>` (shr_…) allows any ask: its host goes on the variable's hosts (one of the environment's), or on the environment's allowances (an agent's own secret: palbase ai:env:hosts:allowances), and the asks it now allows are marked allowed.
`<KEY>` `<host>` lets one of the environment's variables go to a host no ask named. A host is an exact DNS name (api.stripe.com) or `*`. and one (`*.stripe.com`: one label more) — no IP address, port, single-label name or public suffix, and no wildcard over palbase.studio; a variable has 32 at most — ai:env:set `<KEY>` --host … names them all.
A person's alone: an owner or an admin of the organization signed in as themselves (palbase login), never a key or a token (PALBASE_TOKEN) — refused before anything is sent.

### `palbase ai:env:hosts:requests`

The hosts the environment's sealed secrets were sent to that they are not allowed for — each secret and host once, how many times, newest first

```sh
palbase ai:env:hosts:requests [--status asked|allowed|dismissed]
```

The placeholder went as it is, and the organization's owners are emailed at most once a day for each (3 a day for one secret, 10 an environment a day). Nobody has checked who runs a host listed here: each is shown with the registrable domain it is under — api.stripe.com.evil.io is evil.io's —, which an Allow hands the secret to.
Allow one only if you know the host is the secret's: palbase ai:env:hosts:allow `<request id>` — a project's variable's and an agent's own secret's alike (the agent's goes on the environment's allowances); or dismiss it: palbase ai:env:hosts:dismiss `<request id>`.
An environment keeps 500 asked, 50 of them a secret and 100 an agent's own secrets: an ask past one forgets an asked one alone — the secret's own oldest, else the oldest of the secret that holds the most, the one asked last among equals —, never a dismissed or an allowed one (500 of each are kept).

```text
      --status <asked|allowed|dismissed>  the asks of that status (default asked)
```

### `palbase ai:env:hosts:dismiss`

Dismiss an ask: its owners are never told of it again (it is still counted)

```sh
palbase ai:env:hosts:dismiss <request id>
```

One allowed is not undone here: its host is the secret's — ai:env:set `<KEY>` --host … names those a variable keeps (--host none: none); an agent's is taken away from the allowances (ai:env:hosts:allowances:remove).
A person's alone: an owner or an admin of the organization signed in as themselves, never a key or a token (PALBASE_TOKEN).

### `palbase ai:env:hosts:allowances`

The hosts the environment's agents' own secrets are allowed beside their definitions': each an owner's Allow of an ask, newest first

```sh
palbase ai:env:hosts:allowances
```

An agent's own secret (its definition's env) goes to the hosts its definition names and to those allowed here (palbase ai:env:hosts:allow `<request id>`). Take one away: palbase ai:env:hosts:allowances:remove `<allowance id>`.
An environment keeps 500. A new value keeps them; one goes with its key — a kept agent's once neither its draft nor its version published has it, a chat's own definition's with the last chat that has it, a backend's agent's after 30 days with no turn.

### `palbase ai:env:hosts:allowances:remove`

Take an allowance away: the agent's secret no longer goes to its host, and a request carrying it there is asked again

```sh
palbase ai:env:hosts:allowances:remove <allowance id>
```

A person's alone: an owner or an admin of the organization signed in as themselves, never a key or a token (PALBASE_TOKEN).

### `palbase ai:skills:list`

The environment's skills at their newest versions: every scope's, or those of the scopes named

```sh
palbase ai:skills:list [--scope <scope>]… [--retired]
```

```text
      --scope <scope>  project, an object of the project's Access (product:p1), or a person's (user:u1)
      --retired        the retired ones too
```

### `palbase ai:skills:get`

One skill whole: its body (or one of its files) at its newest version, or the one asked

```sh
palbase ai:skills:get <scope> <name> [--version <n>] [--file <path>]
```

```text
      --version <n>  a version it had
      --file <path>  one of its files (references/review.md) in place of its body
```

### `palbase ai:skills:versions`

A skill's versions, the newest first: what each said of itself, and where it came from

```sh
palbase ai:skills:versions <scope> <name>
```

### `palbase ai:skills:retire`

No turn loads a skill from now on: its versions stay, and a write of it brings it back

```sh
palbase ai:skills:retire <scope> <name>
```

### `palbase ai:skills:usage`

What agents loaded, by skill, version, where the agent ran (engine, claude_code, codex) and who asked (the agent, or a message): the last thirty days unless said

```sh
palbase ai:skills:usage [--scope <scope>] [--name <name>] [--since <time>] [--until <time>]
```

```text
      --scope <scope>  one scope's skills
      --name <name>    one skill's
      --since <time>   from (2026-12-01, or an RFC 3339 time)
      --until <time>   until
```

### `palbase ai:skills:push`

A folder of skills into a scope, as the CLI's: each a new version where it changed, and the CLI's that left the folder retired

```sh
palbase ai:skills:push <folder> --scope <scope> [--watch] [--keep]
```

The folder holds a folder for each skill (`<folder>/<name>/SKILL.md`, the files it points at beside it), or is one skill's own. Each is held to what the platform takes before anything is sent.
--watch pushes it again whenever it changes, until Ctrl-C: a turn loads a skill's newest version, so the next load reads the change with nothing to reload.
A backend's palbase/skills/ needs no push: its machine syncs it into project as it starts.

```text
      --scope <scope>  project, an object of the project's Access (product:p1), or a person's (user:u1)
      --watch          push again as the folder changes, until Ctrl-C
      --keep           retire none of the scope's skills the CLI pushed before that the folder does not hold
```

### `palbase ai:mcp:list`

The environment's MCP servers: every scope's, or those of the scopes named

```sh
palbase ai:mcp:list [--scope <scope>]…
```

```text
      --scope <scope>  project, an object of the project's Access (product:p1), or a person's (user:u1)
```

### `palbase ai:mcp:get`

One MCP server whole: how it is signed in to, what it requires, its tools' own settings — and, for a person, whether they may use it now and the tools it says to them

```sh
palbase ai:mcp:get <scope> <name> [--user <id>]
```

```text
      --user <id>  a person: their status at the server and the tools it lists to them
```

### `palbase ai:mcp:put`

Put an MCP server in a scope, whole: its address, how it is signed in to, what it requires — its secret piped in, never shown or on the command line

```sh
palbase ai:mcp:put <scope> <name> [--from <file.json>] [--url <url>] [--auth <auth>] [--description <text>] [--requires <permission[ on <object>]>] [--discovery <auto|eager|lazy|direct>] [--approval yes|no] [--workspace yes|no] [--token-stdin | --client-secret-stdin]
```

--from reads the server as JSON, as palbase/mcp.json writes each one (oauth and its tools' own settings with it); a flag given beside it takes its field's place.
auth: none; project_token (the project's token, --token-stdin; a put again without it keeps the one kept); user_oauth (each person signs in, from the app); user_token (each person's own token, from the app). A person's own scope's server is signed in to by them alone.
A project's server names the object what it requires is asked on (code.write on product:p1); an object's leaves it to the scope's.

```text
      --from <file.json>       the server as JSON (no secret in it)
      --url <url>              its https:// address on the public internet
      --auth <auth>            how it is signed in to: none, project_token, user_oauth, user_token
      --description <text>     what it is for, as the agent is told
      --requires <permission>  the permission of the project's Access a turn's person needs to be given it (code.write, or code.write on product:p1)
      --discovery <mode>       auto, eager, lazy, direct: how a turn finds its tools, or direct to reserve listed user_oauth tools for the backend
      --approval <yes|no>      every call waits for a person's yes
      --workspace <yes|no>     it is the project's own, told the chat's workspace in each call
      --token-stdin            read the project's token from stdin (auth project_token)
      --client-secret-stdin    read the secret of the OAuth client oauth.client_id names from stdin (auth user_oauth)
```

### `palbase ai:mcp:remove`

Remove an MCP server from its scope: no turn is given its tools from then on

```sh
palbase ai:mcp:remove <scope> <name>
```

### `palbase ai:mcp:push`

A JSON file of MCP servers into a scope, as the CLI's: each put as the file says it, and the CLI's that left the file removed

```sh
palbase ai:mcp:push <file.json> --scope <scope> [--watch]
```

The file is one JSON object, each server by its name, as palbase/mcp.json writes them: no secret in it (a server's token, or its OAuth client's secret, is put with the server alone: palbase ai:mcp:put … --token-stdin). It is held to what the platform takes before anything is sent.
--watch pushes it again whenever it changes, until Ctrl-C.
A backend's palbase/mcp.json needs no push: its machines sync it into project as they start.

```text
      --scope <scope>  project, or an object of the project's Access (product:p1): a person's servers are theirs to put
      --watch          push again as the file changes, until Ctrl-C
```

### `palbase ai:memory:list`

What a namespace keeps — a person's memory layer as their turns are told it — each topic by its name, line, length and when it last changed

```sh
palbase ai:memory:list <namespace> [--q <words>] [--limit <n>] [--cursor <cursor>]
```

Newest first, a page at a time (--cursor the page after); with --q, the topics that hold its words, best first, in one page.

```text
      --q <words>        the topics that hold these words
      --limit <n>        topics a page, 1 to 500 (default 200)
      --cursor <cursor>  the page after the one that said it
```

### `palbase ai:memory:get`

One topic of a namespace whole: its line, when it changed and when it ends, and what it holds

```sh
palbase ai:memory:get <namespace> <key>
```

### `palbase ai:memory:put`

Keep a topic in a namespace, in place of the one of its key: what it holds, and the line that says so

```sh
palbase ai:memory:put <namespace> <key> [--content <text> | --file <path> | < file] [--description <line>] [--ttl <seconds>]
```

A topic of a person's layer is as their turns keep one: its key one line, a --description (one line, at most 200 bytes) and at most 16 KiB — their turns are told its key and line in every recall.
A shared namespace's record holds at most 256 KiB; its --description is said with it.

```text
      --content <text>      what it holds
      --file <path>         what it holds, from a file (- for stdin)
      --description <line>  its one line: what it holds (a person's topic needs one)
      --ttl <seconds>       it ends this long from now
```

### `palbase ai:memory:delete`

Delete a topic of a namespace: no turn recalls it from then on

```sh
palbase ai:memory:delete <namespace> <key>
```

## `skills`

### `palbase skills:lint`

A folder of skills held to what the platform takes, and the tools they name to the tools the agents are given

```sh
palbase skills:lint <folder> [--scope <scope>] [--tools <file>]… [--tool <name>]…
```

Each skill's folder: its SKILL.md (name as the folder, a description, a body), its files and their sizes, its tier and requires — refused as the platform would refuse them, every reason at once.
With the agents' tools (--tools, a file: a JSON list, palbase ai:tools --json's answer, or a name a line; --tool, a name): every tool a skill's allowed-tools names, and every `tool_name` its markdown writes of a known tool's family, is one of them.
Exits 1 on any problem: a check for CI.

```text
      --scope <scope>  the scope it goes to (default project): a skill of project names its requirement's object
      --tools <file>   the agents' tools, from a file
      --tool <name>    an agent's tool
```

## `support`

### `palbase support:ask`

Ask Palbase about its platform and get a case number if an issue is filed

```sh
palbase support:ask "<question>" [--no-context]
```

This contacts Palbase's support line. To open a customer ticket in your own project, use support:tickets:open.
A model paid for by Palbase answers from the documentation. By default the CLI includes the machines and recent builds you can read and the end of a failed build log. Use --no-context to send just the question.
Keep private data and credentials out of your question. Palbase masks recognized secrets. It retains the masked question and answer for documentation improvements until the project is deleted. A filed issue can also include masked project context.
Save the case number when one is printed. Palbase emails you when the issue closes. If you use an environment token, organization owners receive the email.
Each person can ask 30 questions an hour. Each project can ask 60. An environment token with the support scope can ask questions.

```text
      --no-context  send the question alone, nothing of this environment's machines
```

### `palbase support:reports`

Measure ticket volume, response time, ratings and goals

```sh
palbase support:reports
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.

```text
      --from <from>          filter or order by from
      --until <until>        filter or order by until
      --team <team>          filter or order by team
      --assignee <assignee>  filter or order by assignee
      --group-by <group_by>  filter or order by group_by
      --limit <limit>        page size from 1 to 200
      --cursor <cursor>      the next_cursor from the last page
```

### `palbase support:settings:get`

Show how this help desk is configured

```sh
palbase support:settings:get
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.

### `palbase support:settings:set`

Change routing, retention, staff roles or desk settings

```sh
palbase support:settings:set --file <path|->
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.
Send a JSON object for PUT /support/settings. Keep message and note text out of shell history.

```text
      --file <path>  read SupportSettingsRequest as JSON from a file or from stdin (-)
```

### `palbase support:hooks:get`

Read a support hook configuration without the signing secret

```sh
palbase support:hooks:get <hook>
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.

### `palbase support:hooks:set`

Set a signed support hook (--json required, save the new secret securely)

```sh
palbase support:hooks:set <hook> --file <path|->
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.
Send a JSON object for PUT /support/hooks/{hook}. Keep message and note text out of shell history.

```text
      --file <path>  read SupportHookWrite as JSON from a file or from stdin (-)
```

### `palbase support:teams:list`

Show teams and how they distribute work

```sh
palbase support:teams:list
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.

```text
      --limit <limit>    page size from 1 to 200
      --cursor <cursor>  the next_cursor from the last page
```

### `palbase support:teams:set`

Create or update a team

```sh
palbase support:teams:set <team key> --file <path|->
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.
Send a JSON object for PUT /support/desk/teams/{team_key}. Keep message and note text out of shell history.

```text
      --file <path>  read TeamRequest as JSON from a file or from stdin (-)
```

### `palbase support:teams:remove`

Remove a team and transfer its work to --move-to or the default team

```sh
palbase support:teams:remove <team key>
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.

```text
      --move-to <move_to>              team to receive this team’s work
      --if-updated-at <if_updated_at>  only remove the team with this updated_at timestamp
```

### `palbase support:staff:list`

List members of the help desk

```sh
palbase support:staff:list
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.

```text
      --state <state>    filter or order by state
      --team <team>      filter or order by team
      --limit <limit>    page size from 1 to 200
      --cursor <cursor>  the next_cursor from the last page
```

### `palbase support:staff:get`

Show a staff member and their capacity

```sh
palbase support:staff:get <user id>
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.

### `palbase support:staff:add`

Add an existing user or invite a member to the desk

```sh
palbase support:staff:add --file <path|->
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.
Send a JSON object for POST /support/desk/staff. Keep message and note text out of shell history.

```text
      --file <path>  read AddStaffRequest as JSON from a file or from stdin (-)
```

### `palbase support:staff:update`

Change a member’s role, teams or capacity

```sh
palbase support:staff:update <user id> --file <path|->
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.
Send a JSON object for PATCH /support/desk/staff/{user_id}. Keep message and note text out of shell history.

```text
      --file <path>              read UpdateStaffRequest as JSON from a file or from stdin (-)
      --if-version <if_version>  only change the staff version that you reviewed
```

### `palbase support:staff:availability`

Set a member’s availability

```sh
palbase support:staff:availability <user id> --file <path|->
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.
Send a JSON object for PUT /support/desk/staff/{user_id}/availability. Keep message and note text out of shell history.

```text
      --file <path>              read AvailabilityRequest as JSON from a file or from stdin (-)
      --if-version <if_version>  only change the staff version that you reviewed
```

### `palbase support:staff:remove`

Remove a member from the desk and release their work

```sh
palbase support:staff:remove <user id>
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.

```text
      --if-version <if_version>  only change the staff version that you reviewed
```

### `palbase support:issues:list`

Browse curated public issues

```sh
palbase support:issues:list
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.

```text
      --kind <kind>      filter or order by kind
      --state <state>    filter or order by state
      --limit <limit>    page size from 1 to 100
      --cursor <cursor>  the next_cursor from the last page
```

### `palbase support:issues:publish`

Publish a reviewed title for all customers or edit it at its current version

```sh
palbase support:issues:publish <issue id> --file <path|->
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.
Send a JSON object for PUT /support/desk/issues/{issue_id}. Keep message and note text out of shell history.

```text
      --file <path>  read PublishIssueRequest as JSON from a file or from stdin (-)
```

### `palbase support:issues:close`

Close an issue and notify affected customers

```sh
palbase support:issues:close <issue id> --file <path|->
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.
Send a JSON object for POST /support/desk/issues/{issue_id}/close. Keep message and note text out of shell history.

```text
      --file <path>  read CloseIssueRequest as JSON from a file or from stdin (-)
```

### `palbase support:tickets:issue`

Associate one ticket with an issue or unlink it

```sh
palbase support:tickets:issue <ticket id> --file <path|->
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.
Send a JSON object for PUT /support/desk/tickets/{ticket_id}/issue. Keep message and note text out of shell history.

```text
      --file <path>  read LinkIssueRequest as JSON from a file or from stdin (-)
```

### `palbase support:tickets:participants`

List the read-only participants

```sh
palbase support:tickets:participants <ticket id>
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.

### `palbase support:tickets:participant`

Give or remove access to the conversation and attachments

```sh
palbase support:tickets:participant <ticket id> --file <path|->
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.
Send a JSON object for PUT /support/desk/tickets/{ticket_id}/participants. Keep message and note text out of shell history.

```text
      --file <path>  read ParticipantChange as JSON from a file or from stdin (-)
```

### `palbase support:tickets:contact`

Read the support contact policy of this customer

```sh
palbase support:tickets:contact <ticket id>
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.

### `palbase support:tickets:set-contact`

Allow or pause support contact for this customer only

```sh
palbase support:tickets:set-contact <ticket id> --file <path|->
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.
Send a JSON object for PUT /support/desk/tickets/{ticket_id}/contact-policy. Keep message and note text out of shell history.

```text
      --file <path>  read ContactPolicy as JSON from a file or from stdin (-)
```

### `palbase support:tickets:duplicate`

Close a duplicate of the same customer’s ticket

```sh
palbase support:tickets:duplicate <ticket id> --file <path|->
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.
Send a JSON object for POST /support/desk/tickets/{ticket_id}/duplicate. Keep message and note text out of shell history.

```text
      --file <path>  read DuplicateTicketRequest as JSON from a file or from stdin (-)
```

### `palbase support:tickets:list`

List tickets in the queue or search the desk

```sh
palbase support:tickets:list
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.

```text
      --view <view>                  filter or order by view
      --state <state>                filter or order by state
      --team <team>                  filter or order by team
      --assignee <assignee>          filter or order by assignee
      --priority <priority>          filter or order by priority
      --topic <topic>                filter or order by topic
      --tag <tag>                    filter or order by tag
      --requester-id <requester_id>  filter or order by requester_id
      --number <number>              filter or order by number
      --email <email>                filter or order by email
      --issue-id <issue_id>          filter or order by issue_id
      --target <target>              filter or order by target
      --sort <sort>                  filter or order by sort
      --limit <limit>                page size from 1 to 100
      --cursor <cursor>              the next_cursor from the last page
```

### `palbase support:tickets:counts`

Count tickets by queue and filter

```sh
palbase support:tickets:counts
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.

```text
      --view <view>                  filter or order by view
      --state <state>                filter or order by state
      --team <team>                  filter or order by team
      --assignee <assignee>          filter or order by assignee
      --priority <priority>          filter or order by priority
      --topic <topic>                filter or order by topic
      --tag <tag>                    filter or order by tag
      --requester-id <requester_id>  filter or order by requester_id
      --number <number>              filter or order by number
      --email <email>                filter or order by email
      --issue-id <issue_id>          filter or order by issue_id
      --target <target>              filter or order by target
```

### `palbase support:tickets:get`

Show a ticket and who holds it

```sh
palbase support:tickets:get <ticket id>
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.

### `palbase support:tickets:open`

Open a ticket for a user and send the first message

```sh
palbase support:tickets:open --file <path|->
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.
Send a JSON object for POST /support/desk/tickets. Keep message and note text out of shell history.

```text
      --file <path>  read DeskTicketOpenRequest as JSON from a file or from stdin (-)
      --key <id>     reuse this idempotency key when retrying the same opening
```

### `palbase support:tickets:messages`

Read the conversation (recorded in the access log)

```sh
palbase support:tickets:messages <ticket id>
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.

```text
      --limit <limit>    page size from 1 to 100
      --cursor <cursor>  the next_cursor from the last page
```

### `palbase support:tickets:reply`

Send a reply with a stable client_message_id

```sh
palbase support:tickets:reply <ticket id> --file <path|->
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.
Send a JSON object for POST /support/desk/tickets/{ticket_id}/messages. Keep message and note text out of shell history.

```text
      --file <path>  read TicketMessageRequest as JSON from a file or from stdin (-)
```

### `palbase support:tickets:notes`

Read the team’s private notes

```sh
palbase support:tickets:notes <ticket id>
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.

```text
      --limit <limit>    page size from 1 to 500
      --cursor <cursor>  the next_cursor from the last page
```

### `palbase support:tickets:note`

Leave a private note for the team

```sh
palbase support:tickets:note <ticket id> --file <path|->
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.
Send a JSON object for POST /support/desk/tickets/{ticket_id}/notes. Keep message and note text out of shell history.

```text
      --file <path>  read NoteRequest as JSON from a file or from stdin (-)
```

### `palbase support:tickets:priority`

Change the priority of a ticket

```sh
palbase support:tickets:priority <ticket id> --file <path|->
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.
Send a JSON object for PATCH /support/desk/tickets/{ticket_id}. Keep message and note text out of shell history.

```text
      --file <path>  read TicketPatchRequest as JSON from a file or from stdin (-)
```

### `palbase support:tickets:assign`

Assign a ticket to a team or staff member

```sh
palbase support:tickets:assign <ticket id> --file <path|->
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.
Send a JSON object for POST /support/desk/tickets/{ticket_id}/assign. Keep message and note text out of shell history.

```text
      --file <path>  read TicketAssignRequest as JSON from a file or from stdin (-)
```

### `palbase support:tickets:assign-many`

Assign a batch of tickets

```sh
palbase support:tickets:assign-many --file <path|->
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.
Send a JSON object for POST /support/desk/tickets/assign. Keep message and note text out of shell history.

```text
      --file <path>  read BulkAssignRequest as JSON from a file or from stdin (-)
```

### `palbase support:tickets:handoff`

Hand a ticket over with a private note

```sh
palbase support:tickets:handoff <ticket id> --file <path|->
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.
Send a JSON object for POST /support/desk/tickets/{ticket_id}/handoff. Keep message and note text out of shell history.

```text
      --file <path>  read TicketHandoffRequest as JSON from a file or from stdin (-)
```

### `palbase support:tickets:release`

Return a ticket to its queue

```sh
palbase support:tickets:release <ticket id>
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.

### `palbase support:tickets:snooze`

Put a ticket aside until a given time

```sh
palbase support:tickets:snooze <ticket id> --file <path|->
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.
Send a JSON object for POST /support/desk/tickets/{ticket_id}/snooze. Keep message and note text out of shell history.

```text
      --file <path>  read TicketSnoozeRequest as JSON from a file or from stdin (-)
```

### `palbase support:tickets:tags`

Replace the tags of a ticket

```sh
palbase support:tickets:tags <ticket id> --file <path|->
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.
Send a JSON object for PUT /support/desk/tickets/{ticket_id}/tags. Keep message and note text out of shell history.

```text
      --file <path>  read TicketTagsRequest as JSON from a file or from stdin (-)
```

### `palbase support:tickets:close`

Close a ticket for the team

```sh
palbase support:tickets:close <ticket id>
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.

### `palbase support:tickets:reopen`

Reopen a closed ticket at the version you read

```sh
palbase support:tickets:reopen <ticket id> --file <path|->
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.
Send a JSON object for POST /support/desk/tickets/{ticket_id}/reopen. Keep message and note text out of shell history.

```text
      --file <path>  read TicketReopenRequest as JSON from a file or from stdin (-)
```

### `palbase support:tickets:customer`

Read authorized customer records on this ticket (audited)

```sh
palbase support:tickets:customer <ticket id>
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.

```text
      --sections <sections>  filter or order by sections
```

### `palbase support:tickets:actions`

List operations and their receipts on a ticket

```sh
palbase support:tickets:actions <ticket id>
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.

```text
      --limit <limit>    page size from 1 to 30
      --cursor <cursor>  the next_cursor from the last page
```

### `palbase support:tickets:perform`

Perform one reviewed action (--json, keep the same body and id when retrying)

```sh
palbase support:tickets:perform <ticket id> --file <path|->
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.
Send a JSON object for POST /support/desk/tickets/{ticket_id}/actions. Keep message and note text out of shell history.

```text
      --file <path>  read TicketActionInput as JSON from a file or from stdin (-)
```

### `palbase support:tickets:calls`

List calls from the ticket, newest first

```sh
palbase support:tickets:calls <ticket id>
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.

```text
      --before <before>  filter or order by before
```

### `palbase support:tickets:call`

Read the current state of a ticket call

```sh
palbase support:tickets:call <ticket id> <call id>
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.

### `palbase support:tickets:transcript`

Read a page of the transcript (recorded in the access log)

```sh
palbase support:tickets:transcript <ticket id> <call id>
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.

```text
      --after <after>  filter or order by after
```

### `palbase support:tickets:diagnostics`

Read reviewed reports on one ticket (recorded in the access log)

```sh
palbase support:tickets:diagnostics <ticket id>
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.

```text
      --limit <limit>    page size from 1 to 10
      --cursor <cursor>  the next_cursor from the last page
```

### `palbase support:tickets:request-diagnostics`

Ask a customer to review and share recent logs

```sh
palbase support:tickets:request-diagnostics <ticket id> --file <path|->
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.
Send a JSON object for POST /support/desk/tickets/{ticket_id}/diagnostic-requests. Keep message and note text out of shell history.

```text
      --file <path>  read DiagnosticRequest as JSON from a file or from stdin (-)
```

### `palbase support:tickets:history`

See how the ticket changed over time

```sh
palbase support:tickets:history <ticket id>
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.

```text
      --limit <limit>    page size from 1 to 500
      --cursor <cursor>  the next_cursor from the last page
```

### `palbase support:tickets:access-log`

See who read or exported the conversation

```sh
palbase support:tickets:access-log <ticket id>
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.

### `palbase support:tickets:export`

Export the ticket and conversation (recorded in the access log)

```sh
palbase support:tickets:export <ticket id>
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.

### `palbase support:replies:list`

List shared saved replies

```sh
palbase support:replies:list
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.

### `palbase support:replies:create`

Save a shared reply

```sh
palbase support:replies:create --file <path|->
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.
Send a JSON object for POST /support/desk/replies. Keep message and note text out of shell history.

```text
      --file <path>  read ReplyRequest as JSON from a file or from stdin (-)
```

### `palbase support:replies:update`

Edit a shared reply

```sh
palbase support:replies:update <reply id> --file <path|->
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.
Send a JSON object for PATCH /support/desk/replies/{reply_id}. Keep message and note text out of shell history.

```text
      --file <path>  read ReplyPatchRequest as JSON from a file or from stdin (-)
```

### `palbase support:replies:remove`

Delete a shared reply

```sh
palbase support:replies:remove <reply id>
```

Runs as the project’s server. Use --json for the complete response, including file keys when present.

## `docs`

### `palbase docs:search`

Search Palbase's documentation by meaning: the sections that answer it, each with its address and its text

```sh
palbase docs:search "<what you need>" [--limit <n>]
```

Ask in English, the docs' language: a question finds the section it means by its meaning and by its words — say what you need, not the words of a heading.
Each result is a section of a page: its title, its address with the section's anchor, and its text (the first 4000 characters of a longer one — the address has the rest).
The docs teach the newest SDKs. Each result names the release it is written for, and when that `palbase` is newer than the one you run, the search says so: a name the section uses may be missing in yours.
Anyone may search, signed in or not: 10 searches in ten seconds, 30 a minute, 300 an hour. A sign-in or PALBASE_TOKEN is sent when there is one and is counted as itself; with none, your address is. When many search at once, a search waits its turn for a few seconds, or is told to search again in a moment.

```text
      --limit <n>  how many sections (1 to 10, default 5)
```

## `stores`

### `palbase stores:apple`

The environment's Apple account and Apple ID: whether each is connected, what Apple last said of them, what the key reaches

```sh
palbase stores:apple
```

### `palbase stores:apple:connect`

Connect an App Store Connect API key, or sign an Apple ID in: either goes from this computer straight to the environment, never through Studio

```sh
palbase stores:apple:connect --key-file <AuthKey_KEYID.p8> --issuer-id <issuer id> [--key-id <KEYID>] | --apple-id <email> [--team <team>] [--hybrid] | [--apple-id <email> [--hybrid]] --print-link
```

App Store Connect → Users and Access → Integrations → App Store Connect API makes the key and shows the Issuer ID; stores:apple then says what its role reaches.
Studio is asked for a one-time grant alone; the key is posted with it to the environment's own address. --print-link prints a link that takes the key in a browser instead.
--apple-id signs an Apple ID in, for what Apple's API does not do: App Review's messages and the answer to them, App Privacy, making an app record. Its password is read here and handed to Apple through the environment, never kept; then Apple's code, and the team when the Apple ID is in more than one. An owner's or an admin's.

```text
      --apple-id <email>             sign this Apple ID in instead of connecting a key
      --hybrid                       with --apple-id, require hybrid HPKE for the sign-in link and password
      --team <team>                  the Apple ID's team, by name or id, when it is in more than one
      --key-file <AuthKey_KEYID.p8>  the .p8 file Apple gave when the key was made
      --key-id <KEYID>               the key's id (default: from the file's name)
      --issuer-id <issuer id>        the account's issuer id
      --print-link                   only print a link that takes the key in a browser (valid 30 minutes, once)
```

### `palbase stores:apple:check`

Ask Apple about the connected key again (after the account holder accepted its agreements, or its role changed), or with --apple-id about the Apple ID

```sh
palbase stores:apple:check
```

```text
      --apple-id  check the Apple ID's session instead: whether Apple still takes it, its team and roles
```

### `palbase stores:apple:disconnect`

Take the environment's Apple key away (Apple keeps its apps and builds), or with --apple-id sign its Apple ID out

```sh
palbase stores:apple:disconnect
```

```text
      --apple-id  sign the Apple ID out, at Apple too, and forget its session; the key stays
```

### `palbase stores:apple:developer-id`

The Apple account's Developer ID, the certificate a Mac app given out from the web is signed with: whether Palbase has it

```sh
palbase stores:apple:developer-id
```

While Palbase waits for it, this looks for it at Apple. palbase stores:apple:developer-id:request writes the file it is made from.

### `palbase stores:apple:developer-id:request`

Write the signing request your team's Account Holder makes the Developer ID from, and open Apple's page for it

```sh
palbase stores:apple:developer-id:request [--out <file.certSigningRequest>] [--print-link]
```

Apple lets only the Account Holder make a Developer ID, on its website: there they choose Developer ID Application and upload the file. Palbase then finds the certificate at Apple by itself; there is nothing to bring back.
It is made once for the Apple account: asked again, the same request is written. Its private key stays in Palbase, sealed.

```text
      --out <file>  where to write the request (default developer-id.certSigningRequest)
      --print-link  print the address of Apple's page, and open no browser
```

### `palbase stores:apple:keys`

The keys Palbase made at Apple for the environment with its Apple ID, where each stands, and which keys the environment lacks

```sh
palbase stores:apple:keys
```

Palbase makes them with the Apple ID signed in for the environment (stores:apple:connect --apple-id): stores:apple:keys:make. No one downloads a .p8.

### `palbase stores:apple:keys:make`

Make at Apple, with the environment's Apple ID, the keys it lacks — App Store Connect API, APNs, In-App Purchase — and connect them: one confirmation

```sh
palbase stores:apple:keys:make
```

With no flag, every key the environment lacks; a key it has is kept. The Apple ID is an Admin or the Account Holder of the team.
APNs: one key for production and one for the sandbox, scoped to the environment's iOS apps; notify takes them. In-App Purchase: for one iOS app (--bundle with more than one); billing connects it.

```text
      --asc              the App Store Connect API key
      --apns             the APNs keys
      --in-app-purchase  the In-App Purchase key
      --bundle <value>   the iOS app the In-App Purchase key is for, when the environment has more than one
```

### `palbase stores:apple:keys:revoke`

Revoke at Apple an APNs or In-App Purchase key Palbase made for the environment (the App Store Connect key is revoked as stores:apple:disconnect takes it away)

```sh
palbase stores:apple:keys:revoke <key-id>
```

### `palbase stores:apple:share`

Share the environment's Apple ID session with another environment of the project, which uses it while it has none of its own

```sh
palbase stores:apple:share <environment>
```

You are an owner or an admin of both environments; a key or an environment token does not share. An environment that has an Apple ID signed in of its own, or uses one another environment lends it, is refused (borrower_signed_in, already_shared).
An environment of another project of your organization is lent it by the organization's token confirming for a person (Palbase-For), the token an owner or an admin of both: your platform's call, PUT `/stores/apple/session/shares/<environment>` — this command shares within the project. Each organization needs one person to mint a confirming token once; an account token confirms for no one.
It is lent to the lending environment's owners and admins — a person, or the organization's token —, never to the other environment's key or token.
Signed out, or signed in as another Apple ID or team, the session serves none it was shared with, and each is told once (stores.apple.session.changed); Apple ending it, each is told too, and one sign-in again of the same Apple ID and team serves them all again. stores:apple:unshare takes it back; stores:apple:unborrow, run in the other environment, stops it using it.

### `palbase stores:apple:unshare`

Take the environment's Apple ID session back from another environment it shares it with, or lends it to

```sh
palbase stores:apple:unshare <environment>
```

An environment of the project by its slug or ref; one of another project, or of another organization since, by its ref: the session's share is the environment's that lent it to take back, wherever the other environment is now. The other environment is told once (stores.apple.session.changed).

### `palbase stores:apple:unborrow`

Stop using the Apple ID session another environment lends this one

```sh
palbase stores:apple:unborrow
```

Run in the environment that uses it: the lending environment keeps its session, and this one is told once (stores.apple.session.changed). Sign an Apple ID in here, or have one shared again, for what needs one.

### `palbase stores:google`

The environment's Play connection: the service account Play Console invites, what Play let it reach

```sh
palbase stores:google
```

### `palbase stores:google:connect`

Connect Google Play: an admin of your Play Console signs in with Google, and the environment reaches the apps they choose

```sh
palbase stores:google:connect
```

No key changes hands: Palbase makes a service account for the environment, and the sign-in, used once, adds it to your developer account's users. The page asks which apps it reaches, and whether it handles their purchases.
The link works once, for 30 minutes: send it to whoever runs your Play Console, if that is not you.
--by-hand makes the service account alone. In Play Console → Users and permissions, invite it with the app (Release to testing tracks, Release to production; for purchases also View financial data and Manage orders and subscriptions), and check: stores:google:check.

```text
      --by-hand     only make the service account, to be invited in Play Console by hand
      --print-link  print the link, and open no browser
```

### `palbase stores:google:apps`

The apps Google Play lists for the environment, or where one package name stands there

```sh
palbase stores:google:apps [package name]
```

It asks Play itself: an app need not be linked, or have had a build.

### `palbase stores:google:check`

Ask Play what the environment's service account reaches of each Android app: after Play Console invited it

```sh
palbase stores:google:check
```

### `palbase stores:google:disconnect`

Delete the environment's service account at Google: Play Console's invite of it reaches nothing any more

```sh
palbase stores:google:disconnect
```

### `palbase stores:apple:sandbox-testers`

The Apple team's sandbox testers: the accounts that buy in the App Store's sandbox, how fast their subscriptions renew

```sh
palbase stores:apple:sandbox-testers
```

They are the team's, every environment's alike. Only a person makes one: App Store Connect › Users and Access › Sandbox.

### `palbase stores:apple:sandbox-testers:set`

Change how a sandbox tester buys: how fast its monthly subscriptions renew, whether its purchases are interrupted, its storefront

```sh
palbase stores:apple:sandbox-testers:set <email|id> [--renewal 3m|5m|15m|30m|1h] [--interrupt on|off] [--storefront <code>]
```

A monthly subscription renews at the rate given; a yearly one in proportion. Apple renews one 12 times at most, then lets it end.
An interrupted purchase stops for an action of the buyer's, as when a bank asks for one: what the app does then is tested.

```text
      --renewal <rate>      every 3m, 5m, 15m, 30m or 1h
      --interrupt <on|off>  interrupt its purchases
      --storefront <code>   the storefront it buys in, three letters (USA, DEU, TUR …)
```

### `palbase stores:apple:sandbox-testers:clear`

Clear sandbox testers' purchase history: each buys again as for the first time, introductory offers included

```sh
palbase stores:apple:sandbox-testers:clear <email|id>…
```

Apple clears them after it answers, which can take minutes. Then sign out of the sandbox account on the device and in again.

### `palbase stores:apps`

The environment's apps linked to their store

```sh
palbase stores:apps
```

### `palbase stores:apps:link`

Link an app of the project to its store: an iOS app to the App Store, an Android app to Google Play (with an upload key Palbase makes); a Mac app gets the address it is downloaded from

```sh
palbase stores:apps:link <app id> [--name <name in the store>]
```

```text
      --name <name>  its name in the store (default: the bundle id or package)
```

### `palbase stores:apps:record`

Make a linked iOS app's App Store Connect record with the Apple ID — Apple's API leaves it to a person on the website — and link the app to it

```sh
palbase stores:apps:record <app id> --name <App Store name> [--sku <sku>] [--locale <en-US>] [--company <seller name>]
```

```text
      --name <name>      its App Store name (30 characters at most)
      --sku <sku>        the record's own id in the team (default: the bundle id)
      --locale <locale>  its store page's first language (default: en-US)
      --company <name>   the seller's name, which a team's first app sets
```

### `palbase stores:apps:record:remove`

Remove a linked iOS app's App Store Connect record with the Apple ID, as App Store Connect's Remove App does (an app never approved)

```sh
palbase stores:apps:record:remove <app id>
```

### `palbase stores:apps:upload-key`

An Android app's upload key: the certificate Palbase signs its builds with (never its private key)

```sh
palbase stores:apps:upload-key <app id> [--out <file.pem>]
```

Play Console shows an app's upload key by this fingerprint; asked to change an app's upload key to Palbase's, it takes this certificate (--out).

```text
      --out <file.pem>  write the certificate (PEM) to this file
```

### `palbase stores:feedback`

An app's TestFlight feedback: testers' screenshots and crashes

```sh
palbase stores:feedback <app id>
```

### `palbase stores:feedback:get`

One of an app's TestFlight feedback: the device, the build, and a crash's log

```sh
palbase stores:feedback:get <app id> <crash|screenshot> <feedback id>
```

A crash's log is cut at 32 KiB: the exception and the crashed thread come first. A screenshot's images are Apple's links, which expire.

### `palbase stores:webhook`

An iOS app's App Store Connect webhook: whether Apple tells Palbase each change at once, and its last delivery

```sh
palbase stores:webhook <app id> [--make] [--ping]
```

Palbase makes the webhook when the app is linked (the key's role must be Admin or App Manager), and tries again every day while it is not on; meanwhile it reads Apple every few minutes.
--make points it at the environment again with a new secret; --ping asks Apple to send it a ping and waits for it to arrive.

```text
      --make  make it again: a new secret, pointed at the environment
      --ping  ask Apple to send it a ping, and wait for it to arrive
```

### `palbase stores:vitals`

An app's health as its store has it: crashes, terminations and hangs, crash and ANR rates by version

```sh
palbase stores:vitals <app id>
```

An iOS app: the crashes testers sent from TestFlight, what TestFlight counted of its newest builds (installs, sessions, crashes, feedback), its App Store versions' terminations, hangs and launches, and App Store crashes by day (the App Crashes report, an Admin key's).
An Android app: Play's Android vitals — each version code's crash and ANR rates over seven days, its errors, and what Play flagged.
A new day of it is the environment's stores.vitals.changed event.

### `palbase stores:packages`

The packages handed to the stores, newest first

```sh
palbase stores:packages [--app <app id>] [--limit <n>]
```

```text
      --app <app id>  only this app's
      --limit <n>     how many (1–200, default 20)
```

### `palbase stores:packages:get`

One package: its build, its bundles and its deliveries

```sh
palbase stores:packages:get <package id>
```

### `palbase stores:packages:create`

Make a package of an app: its build number, and the URL and token its build is uploaded with

```sh
palbase stores:packages:create <app id> --command-id <id> [--notes <text>] [--entitlements-file <json>]
```

The build is made with the build number it answers (an iOS or a Mac app's CFBundleVersion, an Android app's versionCode), then uploaded: palbase stores:packages:upload.
The same --command-id again answers the same package, with a new upload token while it waits for its build: a build machine sends its run's id.

```text
      --command-id <id>           names the request (a CI run id): sent again, the same package
      --notes <text>              notes kept with it (a commit, a branch)
      --entitlements-file <json>  what each bundle asks for, by bundle id ({"com.acme.app": {"aps-environment": "production"}})
```

### `palbase stores:packages:upload`

Hand a package its build: the .ipa, .aab, .apk or zipped Mac app goes straight to the environment's address with the upload token

```sh
palbase stores:packages:upload <package id> --file <app.ipa|app.aab|app.apk|app.zip> --token <upload token>
```

An Android app's App Bundle (.aab) goes to Play; its APK is installed directly on testers' phones (stores:deliver --channel development), signed with the app's upload key whatever it came signed with. The file is told by what it holds, not by its name.
A Mac app is uploaded as its .app, zipped (ditto -c -k --keepParent Shop.app Shop.zip): unsigned, as Palbase replaces any signature it has.
The token is the one stores:packages:create printed; PALBASE_UPLOAD_TOKEN stands in for --token, out of the process list.
The file goes with its Content-Length. While the module is busy with another upload it is sent again, after the wait the module names, five times at most; a package that has its build already (this token's upload arrived before) counts as uploaded.

```text
      --file <app.ipa|app.aab|app.apk|app.zip>  the unsigned .ipa, the Android App Bundle (unsigned, or signed with the app's upload key), the Android APK or the zipped Mac app the build machine made
      --token <upload token>                    the package's upload token
```

### `palbase stores:packages:bundle`

Download a package's bundle as Palbase signed it for Play: to upload it in Play Console by hand

```sh
palbase stores:packages:bundle <package id> --out <file.aab> [--channel <channel>]
```

stores:deliver sends every build to Play, an app's first too; when Play wants a release made in Play Console instead (Testing → Internal testing → Create new release), upload this file there: it is signed with the app's upload key.
The bytes come from the environment's address on a link the module sealed for this bundle, valid 15 minutes; Studio is asked for the link alone.

```text
      --out <file.aab>     where to write it
      --channel <channel>  the delivery to Google Play it was signed for (default play_internal)
```

### `palbase stores:deliver`

Send a package to a channel's testers: signed, handed to Apple or Play — or installed on their own phones directly; a Mac app is put up for download

```sh
palbase stores:deliver <package id> [--channel testflight|play_internal|play_closed|play_closed:<track>|play_open|development|download] [--groups <group,…>] [--what-to-test <text>] [--locale <locale>] [--restart-review] [--follow]
```

An iOS app goes to TestFlight: processed, then given to the groups; an export compliance question is answered with stores:export-compliance.
An Android app goes to Play's internal testing track unless --channel names another: play_closed (closed testing), `play_closed:<track>` (a closed testing track you made, by its name) or play_open (open testing) — to the testers Play Console lists for it. What Play has already is put on the next track as it is. A build goes to everyone on Google Play with stores:play:rollout.
Play reviews an app's changes together: a delivery that would start a review under way again stops (play_in_review) unless --restart-review allows it. An invite given in Play Console just now takes a while to reach Play's API: a delivery Play refuses then (google_not_allowed) is sent again later.
--channel development installs it directly, with no TestFlight: each person of the development groups named is mailed a link, their iPhone registers itself, and the package is signed for their phones — again, with no new build, when another phone comes. Sent again, it invites who joined the groups since. palbase stores:invitations `<package id>` shows where each person is.
An Android app's APK goes to development alone (its default), its bundle to Play alone: the APK is signed with the app's upload key and is ready for everyone invited at once — an Android phone registers nowhere.
A Mac app goes to download alone (its default): signed with the Apple account's Developer ID (stores:apple:developer-id), notarized by Apple, and given out to anyone at the app's address as soon as it is ready.
--follow says where the delivery is until it ends, and fails when the store refuses the build, or when TestFlight waits for the export compliance answer: a build job that ends with it is green only when the testers have the build. Without it the command ends once the delivery is taken, and palbase stores:deliveries `<package id>` says how it went.

```text
      --channel <channel>    where it goes: testflight, play_internal (default: the app's platform's), another of Google Play's testing tracks, development (direct install; an APK's default), or download (a Mac app's)
      --groups <group,…>     the groups it goes to, by id or name: the channel's own kind (TestFlight groups, or development groups)
      --what-to-test <text>  the note testers read
      --locale <locale>      the note's locale (default: the app's primary one)
      --restart-review       let Google Play's review of the app's other changes start over with this one
      --follow               say where the delivery is until it ends; the command fails when the delivery does
```

### `palbase stores:deliveries`

A package's deliveries: where each is now, and what to do when one failed

```sh
palbase stores:deliveries <package id>
```

### `palbase stores:invitations`

The people invited to install a package directly: how far each got, their mail, their phones

```sh
palbase stores:invitations <package id>
```

invited → opened (the link) → enrolled (a phone of theirs registered) → downloaded (a phone took the build to install it); or revoked, or expired.
A phone is signed once the package's build installs on it; registering, processing (Apple holds a new device up to 72 hours) or refused before that. Links are not listed: palbase stores:invite `<package id>` `<email>` answers a person's.

### `palbase stores:invite`

Invite one person to install a package directly: mails their link, and prints it

```sh
palbase stores:invite <package id> <email> [--no-mail] [--locale <language>]
```

A person invited already keeps their link — mailed again unless --no-mail —; an expired or revoked invitation is made again, with a new link. The package gets its development delivery when it had none.
The link works for 14 days. A person registers two new iPhones at most in 30 days, through whatever links they hold; a phone already theirs registers again freely. With an environment token the link works no longer than the token.

```text
      --no-mail            only print the link: nothing is mailed
      --locale <language>  the mail's and the page's language (en, tr; default: the project's)
```

### `palbase stores:invitations:revoke`

Revoke an invitation: its link, its build and its registration stop working

```sh
palbase stores:invitations:revoke <invitation id>
```

### `palbase stores:devices`

The phones registered for the project's development builds, and where each stands at Apple

```sh
palbase stores:devices
```

registering (to be registered at Apple when a build is signed for it), enabled, processing (Apple holds a new membership's 11th to 100th device out of builds for 24 to 72 hours) or refused, in Apple's words.
An Apple account registers 100 iPhones a membership year, and a removed one keeps its place until the year ends.

### `palbase stores:what-to-test:set`

Change what testers read with a package's TestFlight build, once Apple holds the build

```sh
palbase stores:what-to-test:set <package id> --text <text> [--locale <locale>]
```

Apple's note on the build, and the delivery's own; before Apple holds the build the module says so (build_not_at_apple) — stores:deliver --what-to-test sets it with the delivery.

```text
      --text <text>      the note testers read (4000 characters at most)
      --locale <locale>  its locale (default: the app's primary one)
```

### `palbase stores:groups`

An app's groups of testers

```sh
palbase stores:groups <app id>
```

### `palbase stores:groups:create`

Make a group of testers for an app: a TestFlight group, or a development group for direct install

```sh
palbase stores:groups:create <app id> <name> [--kind testflight|development]
```

A TestFlight group (an iOS app's default) is an internal and an external group at Apple, whose people Apple mails TestFlight's invitations.
A development group (an Android app's default) is Palbase's own list of the people a package is installed for directly (stores:deliver --channel development): nothing at Apple, no TestFlight invitation.

```text
      --kind <kind>  testflight or development (default: testflight for an iOS app, development for an Android app)
```

### `palbase stores:groups:rename`

Rename a group

```sh
palbase stores:groups:rename <group id> <name>
```

### `palbase stores:groups:delete`

Delete a group: its testers lose the builds it gave them

```sh
palbase stores:groups:delete <group id>
```

### `palbase stores:groups:testers`

A group's testers

```sh
palbase stores:groups:testers <group id>
```

### `palbase stores:groups:testers:set`

Set who a group holds, whole: those not named leave it

```sh
palbase stores:groups:testers:set <group id> (--emails <a@x,…> | --file <testers.txt>)
```

A file names one tester a line — email, or email,First,Last — or is a JSON array; - reads it from stdin. 100 at most.

```text
      --emails <a@x,…>  the testers' addresses
      --file <path>     the testers, one a line (- for stdin)
```

### `palbase stores:groups:testers:add`

Add one tester to a group; nobody else in it is touched

```sh
palbase stores:groups:testers:add <group id> <email> [--first-name <name>] [--last-name <name>] [--team-only]
```

A TestFlight group's tester gets Apple's invitation by mail. One of the account's App Store Connect users has each build at once; anyone else once Beta App Review passed it (--team-only refuses them instead). Those added in App Store Connect stay.

```text
      --first-name <name>  their first name
      --last-name <name>   their last name
      --team-only          refuse them unless they are one of the account's App Store Connect users
```

### `palbase stores:groups:testers:remove`

Remove one tester from a group: they lose the builds it gave them; nobody else in it is touched

```sh
palbase stores:groups:testers:remove <group id> <email>
```

### `palbase stores:groups:add-build`

Give a group a package that TestFlight has (external testers get it after Beta App Review)

```sh
palbase stores:groups:add-build <group id> <package id>
```

### `palbase stores:review-info`

An app's TestFlight test information as Apple holds it, in one locale, and what Beta App Review still lacks — the demo password only as set or not

```sh
palbase stores:review-info <app id> [--locale <locale>]
```

```text
      --locale <locale>  the locale to read (default: the app's primary one)
```

### `palbase stores:review-info:set`

What Beta App Review needs to know of an app: only the fields given are written; it answers what is still missing

```sh
palbase stores:review-info:set <app id> [--description <text>] [--feedback-email <a@x>] [--contact-… <…>] [--demo-account-name <name> --demo-password-stdin] [--notes <text>] [--locale <locale>]
```

```text
      --description <text>         what testers should test
      --feedback-email <a@x>       where testers send feedback
      --contact-first-name <name>  whom Apple calls: first name
      --contact-last-name <name>   last name
      --contact-phone <phone>      phone
      --contact-email <a@x>        email
      --demo-account-name <name>   a sign-in for the reviewer, when the app needs one
      --demo-password-stdin        read the demo account's password from stdin (never the command line)
      --notes <text>               notes to the reviewer
      --locale <locale>            the description's and feedback address's locale (default: the app's primary one)
```

### `palbase stores:beta-review`

Plan sending a package to Beta App Review (external testers get it after Apple's review); it runs when confirmed

```sh
palbase stores:beta-review <package id>
```

### `palbase stores:export-compliance`

Plan the export compliance answer of a package's build (the question TestFlight waits on); it runs when confirmed

```sh
palbase stores:export-compliance <package id> --uses-non-exempt-encryption yes|no
```

```text
      --uses-non-exempt-encryption <yes|no>  whether the app uses encryption beyond HTTPS and what iOS provides
```

### `palbase stores:expire`

Plan expiring a package's build in TestFlight (testers can no longer install it); it runs when confirmed

```sh
palbase stores:expire <package id>
```

### `palbase stores:listing:get`

An iOS app's draft App Store page — categories, age rating, each language's text and screenshots — and its revision

```sh
palbase stores:listing:get <app id> [--out <palbase/store/listing.json>]
```

--out writes the draft to a file to edit, under palbase/; stores:listing:put saves the edit on the revision printed. A screenshot can be named there by its file under palbase/ (relative to the draft's file) instead of its SHA-256: listing:put uploads it first.
Nothing of the draft is at Apple: stores:listing:plan compares it with App Store Connect, and the plan, once confirmed, writes it.

```text
      --out <file>  write the draft to this file, under palbase/
```

### `palbase stores:listing:put`

Save an iOS app's draft App Store page, whole, on the revision it was edited from — its screenshot files uploaded first

```sh
palbase stores:listing:put <app id> --file <palbase/store/listing.json> --revision <n>
```

A screenshot is named by its SHA-256, or by a file — a path from the draft's own file, under palbase/ (nothing else is read): each file is uploaded first, and the draft is saved with its SHA-256 in its place. The file itself is left as it is.
Of two people editing at once, the second is told — the draft moved past the revision they edited — never saved over. Nothing goes to Apple: stores:listing:plan says what the draft changes there.

```text
      --file <listing.json>  the draft, as stores:listing:get --out wrote it ('-' or none: stdin)
      --revision <n>         the revision it was edited from, as stores:listing:get printed it (0: the first)
```

### `palbase stores:screenshots:upload`

Upload screenshots for an iOS app's App Store page: each is kept by its SHA-256, which the draft names it by

```sh
palbase stores:screenshots:upload <app id> <file.png|file.jpg>…
```

Each is a PNG or JPEG of 10 MB at most, of a size the App Store takes: iPhone 6.9" (1320x2868, 1290x2796, 1260x2736), iPhone 6.5" (1242x2688, 1284x2778) or iPad 13" (2064x2752, 2048x2732), or turned. The same image again is the one kept.
stores:listing:put uploads the files a draft names itself; this is for the SHA-256 alone.

### `palbase stores:review-screenshot`

Upload the screenshot App Review is shown of an in-app purchase: kept by its SHA-256, which the catalog names it by

```sh
palbase stores:review-screenshot <app id> <file.png|file.jpg>
```

A PNG or JPEG of 10 MB at most, at an App Store screenshot size — iPhone 6.9" 1320x2868, 1290x2796 or 1260x2736; iPhone 6.5" 1242x2688 or 1284x2778; iPad 13" 2064x2752 or 2048x2732 (or turned): App Review takes an in-app purchase's screenshot at no other.
Name it in the catalog, channels.ios.review.screenshot = `"sha256:<hex>"`; the next plan (palbase billing:catalog:plan) gives it to App Store Connect, and Apple then has what it needs of the product to review it.

### `palbase stores:listing:plan`

Plan writing an iOS app's draft page to App Store Connect: what changes, language by language; it runs when confirmed

```sh
palbase stores:listing:plan <app id>
```

The draft is compared with the page of the app's version that can change; a field the draft leaves empty, and a language it has not, are left as they are.

### `palbase stores:testflight`

An iOS app's TestFlight as App Store Connect has it: its groups, and where each build stands with the team, with everyone else and with Beta App Review

```sh
palbase stores:testflight <app id>
```

Groups made in App Store Connect and builds uploaded there are named too. The states are Apple's own words.

### `palbase stores:testflight:testers`

Who tests an iOS app in TestFlight, whoever invited them, and how far each came

```sh
palbase stores:testflight:testers <app id>
```

### `palbase stores:versions`

An iOS app's App Store versions as App Store Connect has them: the one everyone has beside the one on its way, each with its rollout's day

```sh
palbase stores:versions <app id>
```

### `palbase stores:version`

An iOS app's App Store version as App Review will see it — its build, release, phased release, price, content rights, review contact — and what App Review would refuse it for

```sh
palbase stores:version <app id>
```

The demo account's password is never read out: only whether Apple holds one. watched is what the module last saw of the version sent to App Review (it reads it every few minutes).

### `palbase stores:version:prepare`

Prepare an iOS app's App Store version: its number, build, copyright, release, phased release, content rights, a free price, App Review's details

```sh
palbase stores:version:prepare <app id> [--version <x.y.z>] [--build <n>] [--copyright <text>] [--release manual|after_approval|scheduled] [--release-at <RFC 3339>] [--phased | --no-phased] [--third-party-content | --no-third-party-content] [--free] [--territories all] [--app-privacy published|unpublished] [--review-file <review.json>] [--demo-password-stdin]
```

Only what is given is written; --version makes the next version when the app has none that can change. The build is a TestFlight build of that version, by its number.
--review-file holds App Review's details as stores:version --json shows them (its review): a field the file leaves out stays as it is. The demo account's password is read from stdin alone (--demo-password-stdin), never from the file or the command line; it goes to Apple, and is never printed or kept.

```text
      --version <x.y.z>                      the version's number: makes it when the app has none that can change
      --build <n>                            the TestFlight build App Review gets, by its build number
      --copyright <text>                     the copyright line (2026 Your Company)
      --release <how>                        how it goes out once approved: manual, after_approval or scheduled
      --release-at <RFC 3339>                a scheduled release, not before then (alone, it is scheduled)
      --phased                               release it in phases over seven days
      --no-phased                            release it to everyone at once
      --third-party-content                  the content rights statement: the app shows, contains or reaches third-party content
      --no-third-party-content               the content rights statement: it does not
      --free                                 make an app with no price free everywhere (a paid price is set in App Store Connect)
      --territories <all>                    all: sell an app sold nowhere in every country and region (chosen ones are set in App Store Connect)
      --app-privacy <published|unpublished>  say the app's privacy details were published in App Store Connect (Apple has no API for them): the missing list stops asking for them
      --review-file <review.json>            App Review's details: contact, demo account, notes ('-': stdin)
      --demo-password-stdin                  read the demo account's password from stdin (never a file or the command line)
```

### `palbase stores:version:submit`

Plan sending an iOS app's prepared version to App Review — refused, with what is missing, until it has what App Review needs; it runs when confirmed

```sh
palbase stores:version:submit <app id> [--with <product id>,…]
```

--with sends the app's in-app purchases and subscriptions with the version, by product id: a product's first review goes with an app version, as Apple requires, and each is READY_TO_SUBMIT at Apple (its text, price, availability and review screenshot complete) or nothing is planned.

```text
      --with <product id,…>  in-app purchases sent to App Review with the version, by product id
```

### `palbase stores:version:withdraw`

Plan taking the version out of App Review: it is edited again, and sent again from the start; it runs when confirmed

```sh
palbase stores:version:withdraw <app id>
```

### `palbase stores:version:release`

Plan releasing an approved version that waits for its developer (a manual release) on the App Store, for good; it runs when confirmed

```sh
palbase stores:version:release <app id>
```

### `palbase stores:version:phased`

Plan pausing, resuming or completing the version's phased release (complete: everyone gets it now); it runs when confirmed

```sh
palbase stores:version:phased <app id> <paused|active|complete>
```

### `palbase stores:play:tracks`

An Android app's tracks on Google Play: each track's releases, whom they are given to, and how far their review is

```sh
palbase stores:play:tracks <app id>
```

Google Play is read every 10 minutes, and after each delivery and each step of a release; this shows what it said last.

### `palbase stores:play:rollout`

Plan a release's next step on Google Play: given out to a share of the people, to more of them, to nobody new, or to everyone; it runs when confirmed

```sh
palbase stores:play:rollout <app id> start|update|halt|resume|complete [--build <n>] [--percent <n>] [--channel <channel>] [--notes-file <notes.json>] [--restart-review]
```

start gives a build Play has from a testing track to --percent of the people, or to everyone without it. update changes how many get it. halt gives it to nobody new: whoever has it keeps it. resume goes on with a halted one. complete gives it to everyone.
Google Play itself unless --channel names a testing track. The track is read as the step is planned: one that changed before it is confirmed fails the plan, and it is planned again.
--notes-file is a list of { "locale": "en-US", "text": "…" }: what people read of the release. Without it, the release keeps the notes of the testing track it comes from.

```text
      --build <n>                the build to start (a package's build number), or which release the step is for when the track has two
      --percent <n>              how many of the people get it, above 0 and below 100 (start, update, resume)
      --channel <channel>        the track: play_production (default), play_open, play_closed or play_closed:<track>
      --notes-file <notes.json>  what people read of the release ('-': stdin)
      --restart-review           let Google Play's review of the app's other changes start over with this one
```

### `palbase stores:app-review`

An iOS app's Resolution Center, read with the Apple ID: App Review's messages, the guidelines a rejection names, its attachments, the answer not sent yet

```sh
palbase stores:app-review <app id>
```

Apple's API gives no reason for a rejection: the Apple ID signed in for the environment reads it (stores:apple:connect --apple-id). The five threads written to last.

### `palbase stores:app-review:answer`

Write the answer to an App Review thread, as App Store Connect's draft; --send sends it

```sh
palbase stores:app-review:answer <app id> <thread id> [--file <answer.txt>] [--send]
```

The answer is read from --file, or piped in. Without --send it stays a draft, which App Store Connect's website shows too; with --send it goes to App Review.

```text
      --file <answer.txt>  the answer (default: stdin)
      --send               send it to App Review once written
```

### `palbase stores:privacy`

An iOS app's App Privacy details as App Store Connect has them, read with the Apple ID

```sh
palbase stores:privacy <app id>
```

### `palbase stores:privacy:set`

Write an iOS app's App Privacy details at Apple with the Apple ID, and publish them with --publish

```sh
palbase stores:privacy:set <app id> --file <usages.json> [--publish]
```

The file is the details' lines in Apple's words: [{"category":"USER_ID","purpose":"APP_FUNCTIONALITY","data_protection":"DATA_LINKED_TO_YOU"}], or [{"data_protection":"DATA_NOT_COLLECTED"}] alone. What Apple has and the file lacks is removed; what the file has and Apple lacks is made.

```text
      --file <usages.json>  the lines (default: stdin)
      --publish             publish them once written
```

### `palbase stores:actions`

The actions planned at Apple and on Google Play, newest first: what each does, and whether it ran (running: a page still being written)

```sh
palbase stores:actions [--status planned|done|declined|failed] [--limit <n>]
```

```text
      --status <status>  only those planned, done, declined or failed
      --limit <n>        how many (1–200, default 30)
```

### `palbase stores:actions:confirm`

Run a planned action at Apple or on Google Play: it names the hash of the plan that was shown, and is asked about first

```sh
palbase stores:actions:confirm <action id> --hash <hash>
```

What it does is shown, then asked about — in every environment, as the store does not undo it. -y confirms without asking.
An App Store page's plan is written after the answer (its screenshots take minutes): the command waits for it to be done or failed, 15 minutes at most; stopping the wait does not stop the writing.

```text
      --hash <hash>  the plan's hash, as it was shown when it was planned
```

### `palbase stores:actions:decline`

Decline a planned action: it never runs

```sh
palbase stores:actions:decline <action id>
```

## `sim`

### `palbase sim:upload`

Add a build the project's simulators open: an .ipa, a simulator's .app, an .apk, an .aab or a web build's folder

```sh
palbase sim:upload <file or folder> [--platform ios|android|web] [--site <name>] [--owner <customer>] [--metadata key=value]… [--no-wait]
```

The file goes straight to the environment's storage. An .ipa made for a phone is made one a simulator opens, an .aab an APK; no App Store or Google Play account is asked for. An .app as Xcode builds it for the simulator is zipped first.
A folder is a web build, the files hosting:deploy would send: it opens in a browser at the address of the project's site (web, or --site's), which itself is not changed.
A build handed to the stores (stores:packages:upload) arrives by itself: it is not uploaded here again.

```text
      --platform <ios|android|web>  the file's platform, when its name does not say it
      --site <name>                 of a web build: the project's site it opens in the place of (web when left out)
      --owner <customer>            your own name for the customer whose build it is: their devices alone open it
      --metadata <key=value>        your own word about it, given back as it is (repeat for several)
      --no-wait                     end once the file arrived, without waiting until a simulator can open it
```

### `palbase sim:packages`

The builds the project's simulators open, newest first: the uploaded ones and those handed to the stores

```sh
palbase sim:packages [--owner <customer>] [--app <bundle id>] [--platform ios|android|web] [--state <state>] [--cursor <cursor>]
```

```text
      --owner <customer>            only this customer's
      --app <bundle id>             only this app's: its bundle id, its Android package, or a web build's host
      --platform <ios|android|web>  only this platform's
      --state <state>               only these: uploading, checking, ready or refused
      --cursor <cursor>             the page after this one
```

### `palbase sim:packages:delete`

Delete a build from the simulators' packages, with its files

```sh
palbase sim:packages:delete <package id>
```

One a device runs is refused. A build handed to the stores stays there.

### `palbase sim:embed`

Put the program a customer's own Mac opens simulators with into your Mac app, as Xcode builds it

```sh
palbase sim:embed [--web] [--app <Shop.app>] [--sign <identity>]
```

Run it in a Run Script phase of the Mac app's target: it takes the app and its signing identity from Xcode, and lays the program in before the app is sealed. The target's User Script Sandboxing and App Sandbox are off, and the phase's Output Files name $(TARGET_BUILD_DIR)/$(CONTENTS_FOLDER_PATH)/Resources/simstream-host/embedded.json: with it Xcode signs the app again after a new version.
The newest version is fetched, checked against its signature and kept on this Mac: a build without a network uses the one it has.
The app then starts it with SimulatorMac of the Swift package PalbaseSimulators.

```text
      --web              the browser of a web device too, about 370 MB in the app
      --app <path>       a built app, in place of the one Xcode builds; the app is signed after
      --sign <identity>  the identity to sign the program with (the target's own, in Xcode)
```

## `games`

### `palbase games:add`

Put Palbase into a Godot project, or bring its add-on up to date

```sh
palbase games:add [folder]
```

The folder (this one, unless named) is your Godot project. Palbase is in addons/palbase then, with its libraries for every platform, and project.godot has the two lines that turn it on.
Run again, it brings the newest add-on. What you wrote in addons/palbase stays there; a file of the add-on that you changed is kept beside it.
What is fetched is checked against Palbase's signature before anything is written.

### `palbase games:deploy`

Put a Godot game's modes live and, where Palbase runs its server copies, the game itself

```sh
palbase games:deploy [folder] [--godot <path>] [--exported <folder>] [--prune]
```

The folder (this one, unless named) is your Godot project: the same project is the game your players have and its server copy.
Its modes are in games.json beside project.godot, each as the API takes it: { "duel": { "scene": "res://duel.tscn", "players": { "least": 2, "most": 2 } } }
Unless every mode says "hosts": "player" or "own", your own Godot exports the project with its Linux preset, and the build is sent and tried: it plays once a server copy of it came to a room server. Then the modes that differ are put live.
The build and the modes are of the version the project setting palbase/games/version says: only players of that version meet in them, and those of another go on as they are.
The same game sent again, from an older commit, takes its version back to the build it was.
A match that is being played ends with the build it began with.

```text
      --godot <path>       the Godot that exports the project (default: godot, on PATH)
      --exported <folder>  send this folder, exported for Linux x86_64 already, without Godot
      --prune              take away the modes of this version that games.json does not name
```

### `palbase games:builds`

The game's builds, the one sent last first: whether each plays, its version and its size

```sh
palbase games:builds
```

PLAYS says which build each version of the game is played with now. --json says why one failed, with the last words the game printed.

### `palbase games:modes`

The game's modes as they are live: what each plays, for how many, and where its server copy runs

```sh
palbase games:modes
```

--json prints each whole: how players are looked for, and how long a place and an empty room are kept.

### `palbase games:rooms`

The game's rooms that are not over, and the last twenty that are: what is played in each, by how many, and where its server copy runs

```sh
palbase games:rooms
```

PLAYERS is how many are in the room now, of how many fit; of one that is over, how many came.
SINCE is when its first player came, or when it was made while nobody has; of one that is over, when it ended.
palbase games:logs `<room>` prints what its server copy printed, where HOSTS is palbase.

### `palbase games:logs`

What a room's server copy printed on Palbase's machines, from the room's start or in a window of time (--since, --until); -f follows it until the room is over

```sh
palbase games:logs [room] [-f] [--since <time>] [--until <time>] [--lines <n>] [--search <text>]
```

Without a room: the newest one Palbase plays now or, when it plays none, the last it played. palbase games:rooms lists them.
Each line says which server copy printed it: a room that lost its own was given another, and the last words of the lost one are there too. What a player's device or your own server ran is not here.
A window that has ended, read directly: palbase games:logs `<room>` --since 2026-11-10T05:03:00Z --until 2026-11-10T05:08:00Z --search ERROR. Its newest lines, as many as --lines, printed oldest first; --until alone reads the hour before it. The log keeps a week.

```text
  -f, --follow         keep printing what the room writes
      --since <time>   from when: an RFC 3339 time with its zone, or how long ago — 10m, 2h, 1d
      --until <time>   until when (not with -f): an RFC 3339 time with its zone, or how long ago — --until 30m ends the window 30 minutes ago
      --lines <n>      how many lines at most (default 200)
      --search <text>  only the lines that hold this text
```

## `payments`

### `palbase payments:channels`

List the environment's connected payment channels (Stripe, iyzico, Masterpass status and health)

```sh
palbase payments:channels
```

### `palbase payments:channels:check`

Probe a connected payment channel against its provider API to verify credentials and permissions

```sh
palbase payments:channels:check <channel key> [--iyzico-pwi-sandbox]
```

```text
      --iyzico-pwi-sandbox  only ask for a synthetic TRY 1.00 Pay with iyzico sandbox page, discard it and report the outcome. No charge or channel change
```

### `palbase payments:channels:default`

Set an active payment channel as the default fallback when no routing rule matches

```sh
palbase payments:channels:default <channel key>
```

### `palbase payments:channels:disconnect`

Disable a payment channel and remove its managed provider webhook endpoint

```sh
palbase payments:channels:disconnect <channel key>
```

### `palbase payments:stripe:install`

Mint a one-time link to install Palbase's Stripe App with one click (no API key pasted)

```sh
palbase payments:stripe:install [--channel <key>] [--sandbox | --live]
```

Opens the one-click Stripe App installation flow; works once for 30 minutes.
Use --sandbox to install in a Stripe sandbox, --live in Stripe live mode (test mode otherwise): choose the same place on the page Stripe opens.
While the App is in Stripe's review a live link is refused: connect the live account with a restricted key (payments:stripe:grant).

```text
      --channel <key>  target channel key (default: stripe)
      --live           install the Stripe App in live mode (test mode otherwise)
      --sandbox        install the Stripe App in a Stripe sandbox
```

### `palbase payments:stripe:grant`

Mint a one-time browser URL to connect a Stripe restricted key directly to the environment, with the permissions the key is made with

```sh
palbase payments:stripe:grant [--channel <key>]
```

The restricted key goes straight from your browser to the environment, never through this computer or an AI agent.
Without --channel, the link connects the environment's Stripe channel — over its key, as a channel going live connects its live key — or, with none, a channel named stripe; with several, name one.
It prints the permissions the key is made with in the Stripe Dashboard, read or write, and what each is for; the page shows them too.
Works once, for 30 minutes.

```text
      --channel <key>  the channel it connects (default: the environment's Stripe channel, or stripe)
```

### `palbase payments:iyzico:connect`

Connect an iyzico payment channel (browser grant by default, or --stdin JSON for CI)

```sh
palbase payments:iyzico:connect [--channel <key>] [--stdin [--live] [--default]]
```

Without --stdin, mints a one-time browser URL where a human pastes iyzico credentials directly into the environment.
With --stdin, reads JSON { "api_key", "secret_key", "masterpass"? } from stdin so secrets never appear in command-line arguments.

```text
      --channel <key>  the channel it connects (default: with --stdin iyzico_tr; a link connects the environment's iyzico channel, or iyzico_tr)
      --stdin          read { api_key, secret_key, masterpass? } JSON from stdin instead of minting a browser link
      --live           with --stdin: mark credentials as live production mode (sandbox otherwise)
      --default        with --stdin: set this channel as the project default
```

### `palbase payments:routing`

List deterministic payment channel routing rules ordered by priority

```sh
palbase payments:routing
```

### `palbase payments:routing:put`

Replace all deterministic channel routing rules from a JSON file or stdin

```sh
palbase payments:routing:put --file <rules.json>
```

Accepts either `{ "rules": [...] }` or a bare JSON array of routing rule objects.

```text
      --file <rules.json>  JSON rules file ('-' or omitted: stdin)
```

### `palbase payments:audit:drift`

Verify zero-drift double-entry accounting integrity across all ledger entries and wallets

```sh
palbase payments:audit:drift
```

Exits 0 when every double-entry transaction balances and every wallet matches its ledger entries; exits 1 on any discrepancy.

### `palbase payments:audit:export`

Export immutable double-entry ledger entries as CSV (default) or JSON

```sh
palbase payments:audit:export [--customer <id>] [--wallet <key>] [--kind <kind>] [--from <iso>] [--to <iso>] [--out <file>]
```

```text
      --customer <id>  filter by customer UID
      --wallet <key>   filter by wallet key
      --kind <kind>    filter by ledger transaction kind
      --from <iso>     inclusive RFC 3339 start timestamp
      --to <iso>       exclusive RFC 3339 end timestamp
      --out <file>     write CSV export to this file path
```

### `palbase payments:sandbox:verify`

Run live env-driven sandbox verification against iyzico Sandbox and/or Stripe Test Mode

```sh
palbase payments:sandbox:verify [--use-connected] [--channel <key>] [--currency <ISO>] [--bin <digits>]
```

Reads PALBASE_IYZICO_SANDBOX_API_KEY + PALBASE_IYZICO_SANDBOX_SECRET_KEY and/or PALBASE_STRIPE_TEST_KEY from the environment (always livemode: false).
Pass --use-connected to verify already-connected test/sandbox channels without connecting new credentials.
Skips gracefully with setup instructions when no sandbox credentials are present.

```text
      --use-connected   verify already-connected test/sandbox channels on the environment
      --channel <key>   optional channel key filter when using --use-connected
      --currency <ISO>  currency for capabilities/installment probe (default: TRY for iyzico, USD for stripe)
      --bin <digits>    test card BIN prefix for installment lookup (default: 554960)
```

### `palbase payments:sub-merchants`

List marketplace sub-merchants registered across iyzico Pazaryeri and Stripe Connect channels

```sh
palbase payments:sub-merchants [--seller <ref>] [--channel <key>] [--status <status>] [--limit <n>] [--cursor <token>]
```

```text
      --seller <ref>     filter by seller_ref
      --channel <key>    filter by channel key
      --status <status>  filter by sub-merchant status
      --limit <n>        maximum rows to return (default 50)
      --cursor <token>   pagination cursor from previous page
```

### `palbase payments:sub-merchants:upsert`

Create or update a marketplace sub-merchant (iyzico Pazaryeri or Stripe Connect) from JSON file or stdin

```sh
palbase payments:sub-merchants:upsert --file <submerchant.json>
```

```text
      --file <submerchant.json>  JSON payload file ('-' or omitted: stdin)
```

### `palbase payments:sub-merchants:sync`

Refresh a marketplace sub-merchant status and payout readiness directly from its PSP

```sh
palbase payments:sub-merchants:sync <sub-merchant-id>
```

### `palbase payments:splits`

List marketplace payment splits and escrow settlement state

```sh
palbase payments:splits [--intent <id>] [--seller <ref>] [--status <escrow_status>] [--limit <n>] [--cursor <token>]
```

```text
      --intent <id>             filter by PaymentIntent UUID
      --seller <ref>            filter by seller_ref
      --status <escrow_status>  filter by escrow_status (pending, held, approved, transferred, disapproved, refunded)
      --limit <n>               maximum rows to return (default 50)
      --cursor <token>          pagination cursor from previous page
```

### `palbase payments:splits:approve`

Approve a held marketplace payment split for seller payout (iyzico item/approve or Stripe Connect transfer)

```sh
palbase payments:splits:approve <split-id>
```

### `palbase payments:splits:disapprove`

Reverse escrow approval on a marketplace payment split (iyzico item/disapprove or Stripe transfer reversal)

```sh
palbase payments:splits:disapprove <split-id>
```

### `palbase payments:splits:refund`

Execute a partial or full item-level marketplace split refund with seller clawback

```sh
palbase payments:splits:refund <split-id> --card <minor units> --clawback <minor units> --currency <ISO> [--wallet <minor units>] [--fee-reversed <minor units>] [--tax-reversed <minor units>] [--reason <text>]
```

Every amount is in minor units of the split's currency — digits only, 15000 = 150.00 TRY — and --currency names that currency: the platform refuses one that is not the split's (currency_mismatch) before anything moves.

```text
      --card <minor units>          card refund amount, in minor units (digits only)
      --wallet <minor units>        wallet refund amount, in minor units (default: 0)
      --clawback <minor units>      seller clawback amount, in minor units (digits only)
      --fee-reversed <minor units>  platform commission reversed, in minor units (default: 0)
      --tax-reversed <minor units>  withholding tax reversed, in minor units (default: 0)
      --currency <ISO>              the split's currency, which the amounts are in (ISO 4217, e.g. TRY): required with an amount
      --reason <text>               optional refund reason
```

### `palbase payments:seller-accounts`

Inspect channel-independent escrow, top-up escrow, payable, and debt balances for a marketplace seller

```sh
palbase payments:seller-accounts <seller-ref>
```

### `palbase payments:seller-accounts:ledger`

List immutable double-entry ledger entries affecting a marketplace seller account

```sh
palbase payments:seller-accounts:ledger <seller-ref> [--limit <n>] [--cursor <seq>]
```

```text
      --limit <n>     maximum entries to return (default 100)
      --cursor <seq>  sequence cursor for older entries
```

### `palbase payments:reconcile`

Run full payments & marketplace accounting reconciliation (zero-drift Checks 1-6 plus cash-flow summary)

```sh
palbase payments:reconcile [--from <iso>] [--to <iso>]
```

```text
      --from <iso>  inclusive RFC 3339 start timestamp for cash-flow window
      --to <iso>    exclusive RFC 3339 end timestamp for cash-flow window
```

### `palbase payments:payers`

Show a payer's billing profile: a user, or a company or team your server names

```sh
palbase payments:payers <customer-id>
```

### `palbase payments:payers:put`

Write a payer's billing profile whole (name, email, billing address, tax id) from a JSON file or stdin

```sh
palbase payments:payers:put <customer-id> [--file <profile.json>]
```

```text
      --file <path>  the profile as JSON (default: stdin)
```

### `palbase payments:payers:delete`

Forget a payer: its records at the providers first (its cards with them), then its profile and cards here

```sh
palbase payments:payers:delete <customer-id>
```

### `palbase payments:payers:cards`

List a payer's saved cards, each channel's default first

```sh
palbase payments:payers:cards <customer-id>
```

### `palbase payments:payers:cards:add`

Open the provider's page that saves a card for a payer, nothing charged, and print its address

```sh
palbase payments:payers:cards:add <customer-id> --return-url <url> [--channel <key>] [--default] [--billing-address]
```

```text
      --return-url <url>  where the page sends the card holder back to (an allowed URL)
      --channel <key>     the channel to save the card on (default: routing)
      --default           make the card the payer's default on its channel once saved
      --billing-address   ask the billing address on the page and keep it in the payer's profile
```

### `palbase payments:payers:cards:default`

Make one of a payer's saved cards the default on its channel

```sh
palbase payments:payers:cards:default <customer-id> <method-id>
```

### `palbase payments:payers:cards:remove`

Take one of a payer's saved cards off the provider's vault and the list

```sh
palbase payments:payers:cards:remove <customer-id> <method-id>
```

### `palbase payments:payers:portal`

Open the provider's billing portal for a payer and print its address

```sh
palbase payments:payers:portal <customer-id> --return-url <url> [--channel <key>]
```

```text
      --return-url <url>  where the portal sends the payer back to (an allowed URL)
      --channel <key>     the channel whose provider hosts the portal
```

### `palbase payments:payers:adopt`

Bring over a customer the channel's provider already has as a payer: its cards and its default card, nothing charged, its subscriptions left at the provider

```sh
palbase payments:payers:adopt <customer-id> --channel <key> --provider-customer <id> [--default-card <id>]
```

```text
      --channel <key>           the channel whose provider account holds the customer
      --provider-customer <id>  the provider's id of the customer (Stripe: cus_…)
      --default-card <id>       the provider's id of the card that becomes the payer's default (Stripe: pm_…; default: the one the provider charges the customer's invoices to, else the oldest)
```

### `palbase payments:invoices`

List a payer's invoices, newest first

```sh
palbase payments:invoices <customer-id> [--limit <n>] [--cursor <token>]
```

```text
      --limit <n>       maximum invoices to return (default 50, at most 100)
      --cursor <token>  pagination cursor from the previous page
```

### `palbase payments:invoices:create`

Invoice a payer at Stripe (lines, currency, tax) from a JSON file or stdin, charged to a saved card unless it says otherwise

```sh
palbase payments:invoices:create <customer-id> [--file <invoice.json>] [--card <method-id>]
```

```text
      --file <path>       the invoice as JSON: currency, lines, and optional collection_method, pay… (default: stdin)
      --card <method-id>  the saved card to charge (default: the payer's default card on the channel)
```

### `palbase payments:invoices:get`

Show an invoice: its status, totals, tax, what was paid and refunded, its page

```sh
palbase payments:invoices:get <invoice-id>
```

### `palbase payments:invoices:pay`

Charge an open or uncollectible invoice again, with the card named or the invoice's own

```sh
palbase payments:invoices:pay <invoice-id> [--card <method-id>]
```

```text
      --card <method-id>  the saved card to charge (default: the invoice's card, or the payer's default)
```

### `palbase payments:invoices:send`

Have Stripe e-mail an invoice collected by e-mail (send_invoice) to the payer

```sh
palbase payments:invoices:send <invoice-id>
```

### `palbase payments:invoices:void`

Void an open or uncollectible invoice: nothing more is owed on it

```sh
palbase payments:invoices:void <invoice-id>
```

### `palbase payments:invoices:uncollectible`

Mark an open invoice uncollectible (it can still be paid)

```sh
palbase payments:invoices:uncollectible <invoice-id>
```

## `palpay`

### `palbase palpay:guide`

Show how to operate PalPay from the terminal and from an AI agent

```sh
palbase palpay:guide
```

### `palbase palpay:commands`

List PalPay commands, their roles, API operations and external handoffs

```sh
palbase palpay:commands
```

### `palbase palpay:describe`

Describe one command, its API parameters, request schema and response schema offline

```sh
palbase palpay:describe <command or operation>
```

### `palbase palpay:schema`

Print a standalone JSON Schema for a PalPay request or reply

```sh
palbase palpay:schema <command, operation or config:diff> [--response]
```

```text
      --response  Describe the response instead of the request body
```

### `palbase palpay:catalog:decide`

Publish or decline a proposal

```sh
palbase palpay:catalog:decide <id> --idempotency-key <string> --file <path | ->
```

Confirm the original digest. If another version was published, review the changes again.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:catalog:decide --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:catalog:get`

Read a catalog revision

```sh
palbase palpay:catalog:get
```

Omit the revision to read the current catalog. Revision zero represents an empty environment.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:catalog:get --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --revision <integer>       Published revision number.
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:catalog:proposal`

Read a proposal

```sh
palbase palpay:catalog:proposal <id>
```

Check the digest and the affected products.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:catalog:proposal --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:catalog:propose`

Preview a catalog change

```sh
palbase palpay:catalog:propose --idempotency-key <string> --file <path | ->
```

Create a proposal bound to this exact document and base revision.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:catalog:propose --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:catalog:publish`

Publish a catalog

```sh
palbase palpay:catalog:publish --idempotency-key <string> --file <path | ->
```

Supply an exact base revision and either a document or a prior revision to restore.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:catalog:publish --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:catalog:revisions`

List catalog revisions

```sh
palbase palpay:catalog:revisions
```

Read up to 50 immutable publications, newest first.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:catalog:revisions --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --before <integer>         Return only older revisions.
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:catalog:stores`

Compare the catalog with the stores

```sh
palbase palpay:catalog:stores
```

Lists what App Store Connect and Google Play still lack of the current catalog, step by step. It reads only what PalPay wrote before; a product made by hand is found by its ID when the step is written, and kept.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:catalog:stores --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:catalog:stores:write`

Write the catalog to the stores

```sh
palbase palpay:catalog:stores:write --idempotency-key <string> --file <path | ->
```

Confirms a comparison by its digest and has both stores written in the background. Some steps cannot be undone: show them to a person first. If the catalog or the connected app changed since, compare again.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:catalog:stores:write --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:catalog:stores:writes`

List store writes

```sh
palbase palpay:catalog:stores:writes
```

Read up to 50 writes, newest first.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:catalog:stores:writes --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:catalog:stores:writes:get`

Read a store write

```sh
palbase palpay:catalog:stores:writes:get <id>
```

Check what each store answered.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:catalog:stores:writes:get --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:catalog:validate`

Validate a catalog

```sh
palbase palpay:catalog:validate --file <path | ->
```

Validation never writes to a store.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:catalog:validate --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->          Read the JSON request from a file or standard input
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:checkout:cancel`

Cancel an open checkout

```sh
palbase palpay:checkout:cancel <id> --file -
```

Submit the revision the buyer saw. A checkout nobody has paid yet can be closed, its payment page open or not; a pending bank response cannot be overridden. For a late charge, follow charge_return on the canceled payment. Never fulfill a canceled order.
Set PALBASE_PUBLISHABLE_KEY. For a signed-in customer, also set PALBASE_USER_ACCESS_TOKEN.
palbase palpay:describe palpay:checkout:cancel --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <->                 Read the private JSON request from standard input only
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:checkout:form`

Open a secure checkout form

```sh
palbase palpay:checkout:form <id> --file -
```

Buyer only. Request the current checkout form after a deliberate user action. Requires the session token, current revision and, for a signed-in order, the original member. This read never confirms a payment.
Set PALBASE_PUBLISHABLE_KEY. For a signed-in customer, also set PALBASE_USER_ACCESS_TOKEN.
palbase palpay:describe palpay:checkout:form --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <->                 Read the private JSON request from standard input only
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:checkout:installments`

Read available installments

```sh
palbase palpay:checkout:installments <id> --file -
```

Read amounts allowed by this order and returned by the payment account. An optional issuer prefix narrows the results. Never send a full card number. Checkout confirms final eligibility.
Set PALBASE_PUBLISHABLE_KEY. For a signed-in customer, also set PALBASE_USER_ACCESS_TOKEN.
palbase palpay:describe palpay:checkout:installments --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <->                 Read the private JSON request from standard input only
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:checkout:read`

Read a checkout

```sh
palbase palpay:checkout:read <id> --file -
```

Reads the buyer view without confirming a payment. Auth users must also supply their matching session.
Set PALBASE_PUBLISHABLE_KEY. For a signed-in customer, also set PALBASE_USER_ACCESS_TOKEN.
palbase palpay:describe palpay:checkout:read --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <->                 Read the private JSON request from standard input only
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:checkout:start`

Start checkout

```sh
palbase palpay:checkout:start <id> --file -
```

Starts the displayed revision once. A delayed retry returns the current status. An explicit new confirmation is required following a definitive decline.
Set PALBASE_PUBLISHABLE_KEY. For a signed-in customer, also set PALBASE_USER_ACCESS_TOKEN.
palbase palpay:describe palpay:checkout:start --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <->                 Read the private JSON request from standard input only
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:commission`

Read Palbase's commission

```sh
palbase palpay:commission
```

What Palbase takes of this project's real sales, and what it came to this month. It is on the project's Palbase bill: nothing is taken from a sale. A sale owes the rate of the moment it is paid, on what the buyer paid with tax, and what goes back to the buyer takes its part of the commission with it. A month (UTC) whose sales stay below `free_below_usd` owes nothing. One that comes to it owes the commission on all of its sales, a few minutes after it does. Test sales owe nothing.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:commission --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:companies:invoices`

List standalone invoices

```sh
palbase palpay:companies:invoices <company>
```

Newest first, including refunds and unpaid amounts.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:companies:invoices --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --limit <integer>          Number of records to return.
      --cursor <string>          Opaque next_cursor from the previous page.
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:companies:invoices:issue`

Finalize a standalone invoice

```sh
palbase palpay:companies:invoices:issue <company> --idempotency-key <string> --file <path | ->
```

Issue an itemized invoice through the selected connection. Save the customer’s profile first: without one the answer is 422 `profile_required`. Reuse the same key and reference to resume after a network error.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:companies:invoices:issue --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:companies:methods`

Read saved company cards

```sh
palbase palpay:companies:methods <company>
```

Includes a project scoped fingerprint for checking disputes.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:companies:methods --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:companies:methods:add`

Start card setup

```sh
palbase palpay:companies:methods:add <company> --idempotency-key <string> --file <path | ->
```

Open the returned private secure page to save a card without a charge. Wait for a verified method before using it.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:companies:methods:add --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:companies:methods:default`

Choose a default payment method

```sh
palbase palpay:companies:methods:default <company> <method_id>
```

Selects an existing method for the same customer and connection only.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:companies:methods:default --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:companies:methods:remove`

Remove a saved company card

```sh
palbase palpay:companies:methods:remove <company> <method_id>
```

The original processor must confirm removal.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:companies:methods:remove --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:companies:portal`

Open the customer portal

```sh
palbase palpay:companies:portal <company> --file <path | ->
```

The URL grants temporary access to a private page. Do not log or share it. The page is a subscription's when `purchase` names it: its card, its invoices and its cancellation at the end of the period. By `channel` it is the one the buyer needs: that of a subscription whose payment failed, or of the saved cards, or of the newest subscription. A buyer with neither at Stripe is answered 404. What the buyer changes there comes back to PalPay: `palpay.customer.changed` follows for the saved cards and the billing details (`palpay.method.saved` when a company saves a card), `palpay.purchase.changed` for a subscription.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:companies:portal --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->          Read the JSON request from a file or standard input
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:companies:profile:clear`

Clear receipt details

```sh
palbase palpay:companies:profile:clear <company> --revision <string>
```

Clears only the selected profile. Cards, purchases, invoices and access remain.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:companies:profile:clear --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --revision <string>        Required. Current profile revision.
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:companies:profile:get`

Read a payment profile

```sh
palbase palpay:companies:profile:get <company>
```

Personal billing details are kept separate from purchases and access.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:companies:profile:get --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:companies:profile:set`

Replace a payment profile

```sh
palbase palpay:companies:profile:set <company> --file <path | ->
```

An edit must carry the last revision. A retry with the same values does not produce a second change.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:companies:profile:set --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->          Read the JSON request from a file or standard input
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:configuration:get`

Read the publishable configuration

```sh
palbase palpay:configuration:get
```

Read the current revision, catalog, branding, published screen references, asset checksums and placements in one snapshot. Draft content, store review notes and customer records stay private.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
An environment token makes it with the permission palpay:accounts.
palbase palpay:describe palpay:configuration:get --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:configuration:preview`

Preview a configuration publication

```sh
palbase palpay:configuration:preview --file <path | ->
```

Validate the target revision, catalog, placements, paywalls and registered assets together without committing them. Return the digest for approval. Use the same plan and target for publication.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
An environment token makes it with the permission palpay:accounts.
palbase palpay:describe palpay:configuration:preview --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->          Read the JSON request from a file or standard input
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:configuration:publish`

Publish a reviewed configuration

```sh
palbase palpay:configuration:publish --idempotency-key <string> --file <path | ->
```

Supply the digest and exact plan from the preview. A changed target or an unsaved screen edit blocks the entire publication. Only the approved changes and their events commit together. The request limit is one MiB.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
An environment token makes it with the permission palpay:accounts.
palbase palpay:describe palpay:configuration:publish --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:connections`

List test accounts

```sh
palbase palpay:connections
```

Read the enabled currency routes. Account credentials are never returned.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:connections --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --sandbox                  The test payments of the environment, once real ones are open too
      --live                     Its real payments, to set them up before they are open
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:connections:archive`

Retire an unused payment route

```sh
palbase palpay:connections:archive <id> --idempotency-key <string>
```

Remove all routing rules first. Keep credentials available for existing payments, billing periods and refunds. The account comes back when its owner enters its keys on a new connection page.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
An environment token makes it with the permission palpay:accounts.
palbase palpay:describe palpay:connections:archive --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:connections:check`

Verify current account access

```sh
palbase palpay:connections:check <id>
```

Verify the original account and report charge and payout permissions separately. Unknown means the provider did not attest to a permission. This check cannot confirm individual payment methods, webhook delivery or bank deposits.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
An environment token makes it with the permission palpay:accounts.
palbase palpay:describe palpay:connections:check --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:connections:check-iyzico-pwi-sandbox`

Check Pay with iyzico sandbox permission

```sh
palbase palpay:connections:check-iyzico-pwi-sandbox <id> --idempotency-key <string>
```

Request a test checkout page with a fixed synthetic basket. The page is discarded. No charge, order or buyer session is created. A page confirms initialization only. This check never enables the payment method.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
An environment token makes it with the permission palpay:accounts.
palbase palpay:describe palpay:connections:check-iyzico-pwi-sandbox --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:connections:get`

Inspect a masked account

```sh
palbase palpay:connections:get <id>
```

Review the connection, enabled routes and time of the last verified notification. Credentials and remote identifiers are excluded.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:connections:get --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:connections:grant`

Make a connection page

```sh
palbase palpay:connections:grant --file <path | ->
```

Make a one-time page where an account's owner enters its keys, to connect a new account or renew the keys of the same one. Keys of an account this project already knows renew that connection, also one you archived. You choose the currencies the account takes. The page cannot change them, create a managed account or disable signed notifications.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
An environment token makes it with the permission palpay:accounts.
palbase palpay:describe palpay:connections:grant --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->          Read the JSON request from a file or standard input
      --sandbox                  The test payments of the environment, once real ones are open too
      --live                     Its real payments, to set them up before they are open
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:connections:iyzico-pwi`

Read Pay with iyzico permissions

```sh
palbase palpay:connections:iyzico-pwi <id>
```

This account binding covers one credential generation. Check approved and enabled uses separately. A sandbox page check does not grant access.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
An environment token makes it with the permission palpay:accounts.
palbase palpay:describe palpay:connections:iyzico-pwi --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:connections:iyzico-pwi:set`

Set Pay with iyzico preferences

```sh
palbase palpay:connections:iyzico-pwi:set <id> --idempotency-key <string> --file <path | ->
```

Use the binding and revision just read. Each use requires independent approval. Disabling a use retires its buyer sessions.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
An environment token makes it with the permission palpay:accounts.
palbase palpay:describe palpay:connections:iyzico-pwi:set --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:connections:link`

Link a payment account

```sh
palbase palpay:connections:link <id> --idempotency-key <string> --file -
```

Choose a unique account UUID and verify a connection before routing any orders. Only credentials for that same account can replace them. What belongs to the account stays unless you send another: the secret its notifications are signed with, its merchant number and its publishable key.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:connections:link --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <->                  Read the private JSON request from standard input only
      --sandbox                   The test payments of the environment, once real ones are open too
      --live                      Its real payments, to set them up before they are open
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:connections:operations`

Inspect payment processing history

```sh
palbase palpay:connections:operations <id>
```

Page through checkout, capture, cancellation and refund attempts by creation time. No credentials or raw requests are returned.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:connections:operations --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --limit <integer>          Number of records to return.
      --cursor <string>          Opaque next_cursor from the previous page.
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:coupons`

Read coupons

```sh
palbase palpay:coupons
```

Read issued, activated and used counts separately.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:coupons --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --limit <integer>          Number of records to return.
      --cursor <string>          Opaque next_cursor from the previous page.
      --sandbox                  The test payments of the environment, once real ones are open too
      --live                     Its real payments, to set them up before they are open
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:coupons:codes`

List codes issued for a coupon

```sh
palbase palpay:coupons:codes <id>
```

Treat assigned codes as private information.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:coupons:codes --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --limit <integer>          Number of records to return.
      --cursor <string>          Opaque next_cursor from the previous page.
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:coupons:create`

Create a coupon

```sh
palbase palpay:coupons:create --idempotency-key <string> --file <path | ->
```

Specify a shared code with max_redemptions or the size of a single-use series. Every coupon points to an existing offer.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:coupons:create --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --sandbox                   The test payments of the environment, once real ones are open too
      --live                      Its real payments, to set them up before they are open
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:coupons:get`

Read a coupon

```sh
palbase palpay:coupons:get <id>
```

Read the campaign totals and expiry.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:coupons:get --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:coupons:revoke`

Stop a coupon

```sh
palbase palpay:coupons:revoke <id> --idempotency-key <string>
```

Existing paid periods remain in force.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:coupons:revoke --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:customers`

Find customers

```sh
palbase palpay:customers
```

Search with exactly what a person writing in or your records have: a customer's reference or ID; your reference of an order or a purchase; a payment, purchase or invoice ID; a Google Play order ID; Apple's original transaction ID; a customer or subscription ID at your own Stripe or iyzico account. A guest who got an account is found as that account.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:customers --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --limit <integer>          Number of records to return.
      --cursor <string>          Opaque next_cursor from the previous page.
      --q <string>               Exact reference or identifier: of a customer, or of what they bought.
      --sandbox                  The test payments of the environment, once real ones are open too
      --live                     Its real payments, to set them up before they are open
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:customers:access:grant`

Grant an entitlement

```sh
palbase palpay:customers:access:grant <id> --idempotency-key <string> --file <path | ->
```

Record an independent support grant. Use one reference per decision.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:customers:access:grant --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:customers:access:revoke`

Revoke a support grant

```sh
palbase palpay:customers:access:revoke <id> <grant_id> --idempotency-key <string>
```

This operation cannot revoke a purchased period.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:customers:access:revoke --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:customers:coupons:issue`

Assign a code

```sh
palbase palpay:customers:coupons:issue <id> --idempotency-key <string> --file <path | ->
```

Assign a personal code from a series. Repeated issuance returns the same code.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:customers:coupons:issue --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:customers:credits`

Read the credit ledger

```sh
palbase palpay:customers:credits <id>
```

Page through movements including refunds, reversals and debt in descending order.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:customers:credits --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --limit <integer>          Number of records to return.
      --cursor <string>          Opaque next_cursor from the previous page.
      --currency <string>        Credit currency.
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:customers:credits:forgive`

Forgive a debt

```sh
palbase palpay:customers:credits:forgive <id> --idempotency-key <string> --file <path | ->
```

Write down debt without creating a balance.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:customers:credits:forgive --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:customers:credits:grant`

Grant credits

```sh
palbase palpay:customers:credits:grant <id> --idempotency-key <string> --file <path | ->
```

A support or promotion reference identifies exactly one award.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:customers:credits:grant --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:customers:ensure`

Name a customer

```sh
palbase palpay:customers:ensure --file <path | ->
```

Name a customer of your application: a team or an account as a company, or a person by their user id. A repeat answers the same customer. Everything else is asked by its id.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:customers:ensure --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->          Read the JSON request from a file or standard input
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:customers:get`

Inspect customer history

```sh
palbase palpay:customers:get <id>
```

Each page contains sales paid by this customer, also as the guest they were before they had an account, and refunds for those sales.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:customers:get --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --limit <integer>          Number of records to return.
      --cursor <string>          Opaque next_cursor from the previous page.
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:customers:invoices`

List standalone invoices

```sh
palbase palpay:customers:invoices <id>
```

Newest first, including refunds and unpaid amounts.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:customers:invoices --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --limit <integer>          Number of records to return.
      --cursor <string>          Opaque next_cursor from the previous page.
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:customers:invoices:issue`

Finalize a standalone invoice

```sh
palbase palpay:customers:invoices:issue <id> --idempotency-key <string> --file <path | ->
```

Issue an itemized invoice through the selected connection. Save the customer’s profile first: without one the answer is 422 `profile_required`. Reuse the same key and reference to resume after a network error.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:customers:invoices:issue --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:customers:limits:clear`

Clear a quota override

```sh
palbase palpay:customers:limits:clear <id> <limit_key> --idempotency-key <string>
```

Resumes the allowance from the catalog and active rights.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:customers:limits:clear --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:customers:limits:grant`

Grant more quota

```sh
palbase palpay:customers:limits:grant <id> <limit_key> --idempotency-key <string> --file <path | ->
```

Adds units to this window once for each reference.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:customers:limits:grant --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:customers:limits:set`

Override a quota

```sh
palbase palpay:customers:limits:set <id> <limit_key> --idempotency-key <string> --file <path | ->
```

The override can expire at a specified instant.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:customers:limits:set --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:customers:methods`

List saved methods for a customer

```sh
palbase palpay:customers:methods <id>
```

Returns only masked methods stored with permission on the selected customer.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:customers:methods --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:customers:methods:add`

Start card setup

```sh
palbase palpay:customers:methods:add <id> --idempotency-key <string> --file <path | ->
```

Open the returned private secure page to save a card without a charge. Wait for a verified method before using it.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:customers:methods:add --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:customers:methods:default`

Choose a default payment method

```sh
palbase palpay:customers:methods:default <id> <method_id>
```

Selects an existing method for the same customer and connection only.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:customers:methods:default --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:customers:methods:remove`

Remove a customer payment method

```sh
palbase palpay:customers:methods:remove <id> <method_id> --idempotency-key <string>
```

The original provider must confirm removal. This operation does not cancel a subscription or change historical payments.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:customers:methods:remove --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:customers:portal`

Open the customer portal

```sh
palbase palpay:customers:portal <id> --file <path | ->
```

The URL grants temporary access to a private page. Do not log or share it. The page is a subscription's when `purchase` names it: its card, its invoices and its cancellation at the end of the period. By `channel` it is the one the buyer needs: that of a subscription whose payment failed, or of the saved cards, or of the newest subscription. A buyer with neither at Stripe is answered 404. What the buyer changes there comes back to PalPay: `palpay.customer.changed` follows for the saved cards and the billing details (`palpay.method.saved` when a company saves a card), `palpay.purchase.changed` for a subscription.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:customers:portal --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->          Read the JSON request from a file or standard input
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:customers:profile:clear`

Clear receipt details

```sh
palbase palpay:customers:profile:clear <id> --revision <string>
```

Clears only the selected profile. Cards, purchases, invoices and access remain.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:customers:profile:clear --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --revision <string>        Required. Current profile revision.
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:customers:profile:get`

Read a payment profile

```sh
palbase palpay:customers:profile:get <id>
```

Personal billing details are kept separate from purchases and access.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:customers:profile:get --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:customers:profile:set`

Replace a payment profile

```sh
palbase palpay:customers:profile:set <id> --file <path | ->
```

An edit must carry the last revision. A retry with the same values does not produce a second change.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:customers:profile:set --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->          Read the JSON request from a file or standard input
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:customers:purchase`

Read a customer's purchase

```sh
palbase palpay:customers:purchase <id> <purchase_id>
```

The purchase, with the page its customer pays on while there is one.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:customers:purchase --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:customers:retire`

Retire a settled customer

```sh
palbase palpay:customers:retire <id> --idempotency-key <string>
```

Remove the private profile, card references and customer binding. Resolve all outstanding orders, subscriptions, invoices, credit balances and holds first. Auth and Wallet remain independent. Original payment IDs remain available for refunds. The same name starts fresh.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:customers:retire --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:customers:sell`

Sell to a customer

```sh
palbase palpay:customers:sell <id> --idempotency-key <string> --file <path | ->
```

Sell a plan or a pack to a customer from your server, and send them to redirect_url to pay. The page is made by the payment provider: where the answer has no redirect_url yet, read the purchase until it does. In a test environment without a payment account it is a test page of PalPay's. A customer who already has a plan of the product is answered 409 already_subscribed. More seats than the plan is sold by are answered 409 quantity_unavailable. A page of the same product they left unpaid is closed for this one.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:customers:sell --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:customers:spend`

Spend credits or quota

```sh
palbase palpay:customers:spend <id> --idempotency-key <string> --file <path | ->
```

Select exactly one of currency or limit. A quota may price overflow in credits.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:customers:spend --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:customers:spend:commit`

Commit a reservation

```sh
palbase palpay:customers:spend:commit <id> <spend_id> --idempotency-key <string> --file <path | ->
```

Commit up to the reserved units. Any remainder becomes available.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:customers:spend:commit --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:customers:spend:extend`

Extend a reservation

```sh
palbase palpay:customers:spend:extend <id> <spend_id> --idempotency-key <string> --file <path | ->
```

Supply a new duration in seconds.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:customers:spend:extend --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:customers:spend:hold`

Reserve credits or quota

```sh
palbase palpay:customers:spend:hold <id> --idempotency-key <string> --file <path | ->
```

Select exactly one of currency or limit. Reservations expire after 10 minutes by default.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:customers:spend:hold --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:customers:spend:release`

Release a reservation

```sh
palbase palpay:customers:spend:release <id> <spend_id> --idempotency-key <string>
```

Release units reserved for a canceled job.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:customers:spend:release --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:customers:spend:reverse`

Reverse a spend

```sh
palbase palpay:customers:spend:reverse <id> <spend_id> --idempotency-key <string> --file <path | ->
```

The amount is the cumulative reversal target. Omit it for a full reversal.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:customers:spend:reverse --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:customers:state`

Read customer access

```sh
palbase palpay:customers:state <id>
```

Includes all current grants and the most recent sales and invoices.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:customers:state --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:disputes`

List disputes

```sh
palbase palpay:disputes
```

Includes held funds, final chargebacks and response deadlines.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:disputes --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --limit <integer>          Number of records to return.
      --cursor <string>          Opaque next_cursor from the previous page.
      --payment-id <string>      Only this payment.
      --sandbox                  The test payments of the environment, once real ones are open too
      --live                     Its real payments, to set them up before they are open
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:disputes:get`

Review a dispute

```sh
palbase palpay:disputes:get <id>
```

Records this access. Returns the latest hundred actions, newest first.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:disputes:get --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:disputes:record`

Record a review action

```sh
palbase palpay:disputes:record <id> --idempotency-key <string> --file <path | ->
```

Use opaque evidence references. This does not transmit a file or change a processor decision.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:disputes:record --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:disputes:report-sale`

Flag an order for review

```sh
palbase palpay:disputes:report-sale <id> --idempotency-key <string> --file <path | ->
```

Use a reason code and an opaque reference to supporting material. Never submit raw card or personal data.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:disputes:report-sale --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:disputes:respond`

Submit evidence to the processor

```sh
palbase palpay:disputes:respond <id> --idempotency-key <string> --file <path | ->
```

Submit a Stripe file ID once, or, for a test payment, a documented evidence fixture. The case stays open pending a decision.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:disputes:respond --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:disputes:sync`

Check for processor disputes

```sh
palbase palpay:disputes:sync <id> --idempotency-key <string>
```

Check this captured Stripe payment using the original account. A status cannot be supplied by the caller.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:disputes:sync --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:experiments`

List paywall experiments

```sh
palbase palpay:experiments
```

At most one hundred experiments per page.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:experiments --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --placement <string>       Placement key.
      --before <string>          Exclusive last id of the previous page.
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:experiments:get`

Get one experiment

```sh
palbase palpay:experiments:get <id>
```

Includes its variants and status.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:experiments:get --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:experiments:results`

Measure screen conversion

```sh
palbase palpay:experiments:results <id>
```

One paid purchase per chain. Subsequent invoices and refunds affect the relevant currency totals.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:experiments:results --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --window-days <integer>    Days after first exposure. Between one and ninety. Defaults to seven.
      --sandbox                  The test payments of the environment, once real ones are open too
      --live                     Its real payments, to set them up before they are open
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:experiments:start`

Test two to four published screens

```sh
palbase palpay:experiments:start --idempotency-key <string> --file <path | ->
```

Assignments stay stable per viewer and experiment.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:experiments:start --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:experiments:stop`

Stop an experiment

```sh
palbase palpay:experiments:stop <id> --idempotency-key <string>
```

Retain the control screen.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:experiments:stop --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:experiments:winner`

Apply the winning screen

```sh
palbase palpay:experiments:winner <id> --idempotency-key <string> --file <path | ->
```

Updates the referring rules or the placement in one transaction.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:experiments:winner --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:finance:compare`

Compare a statement line

```sh
palbase palpay:finance:compare --idempotency-key <string> --file <path | ->
```

Compare the reported net to the net proceeds at the time of import, without booking an adjustment.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:finance:compare --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:finance:comparisons`

Read statement comparisons

```sh
palbase palpay:finance:comparisons
```

Review recorded amounts and differences in minor units, newest first.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:finance:comparisons --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --limit <integer>          Number of records to return.
      --cursor <string>          Opaque next_cursor from the previous page.
      --discrepancies            Only lines with a difference.
      --sandbox                  The test payments of the environment, once real ones are open too
      --live                     Its real payments, to set them up before they are open
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:finance:ledger`

Read the settlement journal

```sh
palbase palpay:finance:ledger
```

Read each debit and credit in transaction minor units. Settlement information on converted costs is supplementary.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:finance:ledger --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --limit <integer>          Number of records to return.
      --cursor <string>          Opaque next_cursor from the previous page.
      --from <string>            Inclusive posting time.
      --until <string>           Exclusive posting time.
      --currency <string>        Transaction currency.
      --payment-id <string>      One payment and all its movements.
      --account-ref <string>     Original account.
      --sandbox                  The test payments of the environment, once real ones are open too
      --live                     Its real payments, to set them up before they are open
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:finance:ledger:audit`

Reconcile payments with the journal

```sh
palbase palpay:finance:ledger:audit
```

Compare sales, fees, refunds, transfers, bank payments and disputes by currency. Reports up to 25 affected payment identifiers per currency. Pending processor costs are counted separately. No adjustments are booked. After the database was restored from a backup it also tells how far each account was compared with its provider's record, and what that record holds and the database lost.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:finance:ledger:audit --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --sandbox                  The test payments of the environment, once real ones are open too
      --live                     Its real payments, to set them up before they are open
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:finance:ledger:export`

Export the settlement journal

```sh
palbase palpay:finance:ledger:export --out <new file>
```

Download the entire selection as CSV, including original processor settlement information where available. Narrow the time range for exports larger than 10,000 rows.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:finance:ledger:export --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --from <string>            Inclusive posting time.
      --until <string>           Exclusive posting time.
      --currency <string>        Transaction currency.
      --payment-id <string>      One payment and all its movements.
      --account-ref <string>     Original account.
      --sandbox                  The test payments of the environment, once real ones are open too
      --live                     Its real payments, to set them up before they are open
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:finance:ledger:settle`

Settle a forgotten movement

```sh
palbase palpay:finance:ledger:settle <id> --idempotency-key <string>
```

Take a movement that a restored database lost off the list, once you settled it at the provider yourself. What it was of can be sold anew: until then an order, a refund or a subscription asked for again is matched with it.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:finance:ledger:settle --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:finance:statement`

Read the proceeds and check a provider payout for one sale

```sh
palbase palpay:finance:statement <id>
```

Read a captured payment in its original account. Omit both options for a local calculation. Set verify to true to compare the card charge, fee and each refund with the original provider. A verified Stripe receipt can show the original charge balance and availability as of this check. Later refunds and bank payouts are separate entries. Supply a report date to ask Stripe or iyzico for the matching sale. A Stripe report uses the automatic payout creation day in UTC. An iyzico report uses the settlement day in Istanbul. A provider report cannot confirm that a seller, a separate business or a bank customer received funds. Simulator payouts are reported separately. The request never sends money or changes a route.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:finance:statement --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --date <string>            Report date for a card payment, YYYY-MM-DD. The date must lie between payment creation and today in the report time zone.
      --verify                   Compare a Stripe or iyzico card receipt with the ledger. No payout report is requested unless a date is also supplied.
      --sandbox                  The test payments of the environment, once real ones are open too
      --live                     Its real payments, to set them up before they are open
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:finance:summary`

Summarize financial movements

```sh
palbase palpay:finance:summary
```

Aggregates posted movements in the requested period for each currency. The default includes all history.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:finance:summary --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --from <string>            Inclusive start.
      --until <string>           Exclusive end.
      --sandbox                  The test payments of the environment, once real ones are open too
      --live                     Its real payments, to set them up before they are open
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:finance:usage:audit`

Reconcile usage for one customer

```sh
palbase palpay:finance:usage:audit <id>
```

Compare ledger entries, live lots, debt, reservations, quota usage and reversals over one consistent snapshot.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:finance:usage:audit --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:finance:wallet`

List wallet transactions

```sh
palbase palpay:finance:wallet
```

Read the complete set of debits and credits for each wallet transaction. Requires the isolated Wallet service.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:finance:wallet --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --limit <integer>          Number of records to return.
      --cursor <string>          Opaque next_cursor from the previous page.
      --from <string>            Inclusive start of the period.
      --until <string>           Exclusive end of the period.
      --wallet-key <string>      One wallet.
      --customer-id <string>     Customer on either side of a transfer.
      --kind <string>            Exact transaction kind.
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:finance:wallet:audit`

Verify wallet balances

```sh
palbase palpay:finance:wallet:audit
```

Check all transactions, lots, open holds, debt and order reservations. Only period totals use the date filter. Hold and release amounts are reported separately from settled money. Requires the isolated Wallet service.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:finance:wallet:audit --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --from <string>            Inclusive start of the period.
      --until <string>           Exclusive end of the period.
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:finance:wallet:export`

Export wallet transactions

```sh
palbase palpay:finance:wallet:export --out <new file>
```

Download one CSV row per debit or credit, up to 500 transactions within the signed report size limit. Narrow the date range for larger reports. Requires the isolated Wallet service.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:finance:wallet:export --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --from <string>            Inclusive start of the period.
      --until <string>           Exclusive end of the period.
      --wallet-key <string>      One wallet.
      --customer-id <string>     Customer on either side of a transfer.
      --kind <string>            Exact transaction kind.
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:invoices:get`

Read an invoice

```sh
palbase palpay:invoices:get <id>
```

Use its status and payment id to follow the payment.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:invoices:get --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:invoices:pay`

Charge a saved card

```sh
palbase palpay:invoices:pay <id> --idempotency-key <string> --file <path | ->
```

Uses the original invoice and its connection. Confirm the returned status before changing access.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:invoices:pay --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:invoices:send`

Send the invoice by email

```sh
palbase palpay:invoices:send <id> --idempotency-key <string>
```

Uses the original invoice and its connection. Confirm the returned status before changing access.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:invoices:send --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:invoices:sync`

Verify payment status

```sh
palbase palpay:invoices:sync <id> --idempotency-key <string>
```

Uses the original invoice and its connection. Confirm the returned status before changing access.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:invoices:sync --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:invoices:void`

Void an open invoice

```sh
palbase palpay:invoices:void <id> --idempotency-key <string>
```

Uses the original invoice and its connection. Confirm the returned status before changing access.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:invoices:void --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:invoices:write-off`

Mark an invoice uncollectible

```sh
palbase palpay:invoices:write-off <id> --idempotency-key <string>
```

Uses the original invoice and its connection. Confirm the returned status before changing access.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:invoices:write-off --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:links:issue`

Issue a private link for a guest order

```sh
palbase palpay:links:issue <id> --idempotency-key <string> --file <path | ->
```

Use an eligible original guest checkout, a product label and the revision shown. Issuing a replacement invalidates the old link. No direct amounts, wallet loads, card storage, transfers or subscriptions.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:links:issue --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:links:policy:get`

Read order link permissions

```sh
palbase palpay:links:policy:get <id>
```

Read the current shop label and revision for this test account.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:links:policy:get --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:links:policy:set`

Configure order links

```sh
palbase palpay:links:policy:set <id> --idempotency-key <string> --file <path | ->
```

Enabling requires a fresh probe of this verified account and no outstanding suspension. This does not approve a live merchant.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
An environment token makes it with the permission palpay:accounts.
palbase palpay:describe palpay:links:policy:set --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:links:revoke`

Invalidate an order link

```sh
palbase palpay:links:revoke <id> --idempotency-key <string>
```

Disable future opens of the link and QR code. A payment already submitted at the bank still requires reconciliation.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:links:revoke --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:live`

Open, pause or resume real payments

```sh
palbase palpay:live --idempotency-key <string> --file <path | ->
```

Name the environment and the revision just read. Connect an account or a store app for real payments first, then activate. Test payments go on beside the real ones for the people on the test list, and nothing tested is moved or deleted. Pause new sales before replacing an account real payments use, and resume after it.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:live --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:live:preview`

Read whether real payments are open

```sh
palbase palpay:live:preview
```

The state, its revision and what still stops real payments from opening. Checks the accounts that take real payments without changing anything or starting a charge. No result confirms an external bank deposit.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:live:preview --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:me:coupons:redeem`

Activate a code

```sh
palbase palpay:me:coupons:redeem --idempotency-key <string> --file <path | ->
```

Bind an eligible code to your account and refresh offering prices. The same code again answers the same state until it is used; a used one is refused with offer_unavailable.
Set PALBASE_PUBLISHABLE_KEY and PALBASE_USER_ACCESS_TOKEN for the signed-in customer.
palbase palpay:describe palpay:me:coupons:redeem --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:me:guest:claim`

Prepare to link a guest

```sh
palbase palpay:me:guest:claim
```

Call before leaving an authenticated guest session. Keep this proof private.
Set PALBASE_PUBLISHABLE_KEY and PALBASE_USER_ACCESS_TOKEN for the signed-in customer.
palbase palpay:describe palpay:me:guest:claim --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:me:guest:link`

Link verified guest purchases

```sh
palbase palpay:me:guest:link --file -
```

Present the proof after signing in to a permanent account. Everything the guest paid for moves, also where the account already has the same: two running subscriptions of one product are then both in `subscriptions`, each managed where it was bought. What the guest got for nothing moves unless the account had the same: a person has a free offer or a trial once, and the day's rewards for ads count over both. What is above that ends at the link and is never charged on the web; a store's trial goes on and gives its plan from the first payment on. A purchase still being paid is the account's from then on, also when the guest is deleted before it is paid: one begun at a store arrives once the store reports it, and one on the web is in `purchases` with the state `pending` or `review` until it is paid or closed. Nothing is given for a payment that fails. Never transfers saved payment methods, billing addresses or Wallet balances. Duplicate delivery to the same account is safe. After the link the guest answers 403 `guest_closed` to every write.
Set PALBASE_PUBLISHABLE_KEY and PALBASE_USER_ACCESS_TOKEN for the signed-in customer.
palbase palpay:describe palpay:me:guest:link --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <->                 Read the private JSON request from standard input only
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:me:invoices`

Read customer invoices

```sh
palbase palpay:me:invoices
```

Read this customer’s most recent invoices.
Set PALBASE_PUBLISHABLE_KEY and PALBASE_USER_ACCESS_TOKEN for the signed-in customer.
palbase palpay:describe palpay:me:invoices --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --purchase-id <string>     Filter by purchase.
      --limit <integer>          Number of records to return.
      --cursor <string>          Opaque next_cursor from the previous page.
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:me:iyzico-session`

Check my last Pay with iyzico method

```sh
palbase palpay:me:iyzico-session --purpose <string>
```

For the selected purpose, supply an existing payment ID to check its original connection. Otherwise the default TRY route applies. No reusable credential is returned.
Set PALBASE_PUBLISHABLE_KEY and PALBASE_USER_ACCESS_TOKEN for the signed-in customer.
palbase palpay:describe palpay:me:iyzico-session --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --purpose <string>         Required. purpose
      --payment-id <string>      payment_id
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:me:iyzico-sessions`

List my open iyzico sessions

```sh
palbase palpay:me:iyzico-sessions
```

Check pending, active and retiring authorizations, including off-route ones.
Set PALBASE_PUBLISHABLE_KEY and PALBASE_USER_ACCESS_TOKEN for the signed-in customer.
palbase palpay:describe palpay:me:iyzico-sessions --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:me:iyzico-sessions:unlink`

Disconnect my Pay with iyzico session

```sh
palbase palpay:me:iyzico-sessions:unlink <session_id>
```

Stop reuse immediately. A 202 means the provider has not confirmed termination yet. Check again by the same ID.
Set PALBASE_PUBLISHABLE_KEY and PALBASE_USER_ACCESS_TOKEN for the signed-in customer.
palbase palpay:describe palpay:me:iyzico-sessions:unlink --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:me:methods`

Read my saved methods

```sh
palbase palpay:me:methods
```

Only the masked information of this authenticated customer. No provider tokens or card numbers are returned.
Set PALBASE_PUBLISHABLE_KEY and PALBASE_USER_ACCESS_TOKEN for the signed-in customer.
palbase palpay:describe palpay:me:methods --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:me:methods:add`

Start card setup

```sh
palbase palpay:me:methods:add --idempotency-key <string> --file <path | ->
```

Open the returned private secure page to save a card without a charge. Wait for a verified method before using it. An address of no registered app is answered 400 return_url_not_allowed.
Set PALBASE_PUBLISHABLE_KEY and PALBASE_USER_ACCESS_TOKEN for the signed-in customer.
palbase palpay:describe palpay:me:methods:add --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:me:methods:default`

Choose a default payment method

```sh
palbase palpay:me:methods:default <method_id>
```

Selects an existing method for the same customer and connection only.
Set PALBASE_PUBLISHABLE_KEY and PALBASE_USER_ACCESS_TOKEN for the signed-in customer.
palbase palpay:describe palpay:me:methods:default --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:me:methods:remove`

Remove my saved payment method

```sh
palbase palpay:me:methods:remove <method_id>
```

Unlinks the method from the original processor customer and retires its local reference. Only the owner may repeat this command.
Set PALBASE_PUBLISHABLE_KEY and PALBASE_USER_ACCESS_TOKEN for the signed-in customer.
palbase palpay:describe palpay:me:methods:remove --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:me:offers`

Read eligible promotions

```sh
palbase palpay:me:offers
```

No impression is recorded. The signed quote for a plan includes the applicable price.
Set PALBASE_PUBLISHABLE_KEY and PALBASE_USER_ACCESS_TOKEN for the signed-in customer.
palbase palpay:describe palpay:me:offers --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:me:offers:claim`

Claim access

```sh
palbase palpay:me:offers:claim <offer> --idempotency-key <string>
```

Take an eligible timed entitlement once. A monetary discount instead requires a purchase.
Set PALBASE_PUBLISHABLE_KEY and PALBASE_USER_ACCESS_TOKEN for the signed-in customer.
palbase palpay:describe palpay:me:offers:claim --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:me:offers:purchase`

Purchase a quoted plan

```sh
palbase palpay:me:offers:purchase --idempotency-key <string> --file <path | ->
```

Use a unique client reference. Sales never accept a price or renewal account from a buyer. A customer who already has a plan of the offer's product, bought here or in a store app, is answered 409 already_subscribed: the plan is managed where it was bought. A payment page of the same product they left unpaid is closed for this one. One whose payment is being checked, or whose page its provider cannot close (iyzico), is answered 409 invalid_state. An address of no registered app is answered 400 return_url_not_allowed.
Set PALBASE_PUBLISHABLE_KEY and PALBASE_USER_ACCESS_TOKEN for the signed-in customer.
palbase palpay:describe palpay:me:offers:purchase --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:me:offers:view`

Record an impression

```sh
palbase palpay:me:offers:view <offer> --idempotency-key <string> --file <path | ->
```

Use one reference per actual display of this promotion. This does not activate or consume an offer.
Set PALBASE_PUBLISHABLE_KEY and PALBASE_USER_ACCESS_TOKEN for the signed-in customer.
palbase palpay:describe palpay:me:offers:view --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:me:portal`

Open the customer portal

```sh
palbase palpay:me:portal --file <path | ->
```

The URL grants temporary access to a private page. Do not log or share it. The page is a subscription's when `purchase` names it: its card, its invoices and its cancellation at the end of the period. By `currency` it is the one the buyer needs: that of a subscription whose payment failed, or of the saved cards, or of the newest subscription. A buyer with neither at Stripe is answered 404. What the buyer changes there comes back to PalPay: `palpay.customer.changed` follows for the saved cards and the billing details (`palpay.method.saved` when a company saves a card), `palpay.purchase.changed` for a subscription. An address of no registered app is answered 400 return_url_not_allowed.
Set PALBASE_PUBLISHABLE_KEY and PALBASE_USER_ACCESS_TOKEN for the signed-in customer.
palbase palpay:describe palpay:me:portal --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->          Read the JSON request from a file or standard input
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:me:profile:clear`

Clear receipt details

```sh
palbase palpay:me:profile:clear --revision <string>
```

Clears only the selected profile. Cards, purchases, invoices and access remain.
Set PALBASE_PUBLISHABLE_KEY and PALBASE_USER_ACCESS_TOKEN for the signed-in customer.
palbase palpay:describe palpay:me:profile:clear --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --revision <string>        Required. Current profile revision.
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:me:profile:get`

Read a payment profile

```sh
palbase palpay:me:profile:get
```

Personal billing details are kept separate from purchases and access.
Set PALBASE_PUBLISHABLE_KEY and PALBASE_USER_ACCESS_TOKEN for the signed-in customer.
palbase palpay:describe palpay:me:profile:get --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:me:profile:set`

Replace a payment profile

```sh
palbase palpay:me:profile:set --file <path | ->
```

An edit must carry the last revision. A retry with the same values does not produce a second change.
Set PALBASE_PUBLISHABLE_KEY and PALBASE_USER_ACCESS_TOKEN for the signed-in customer.
palbase palpay:describe palpay:me:profile:set --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->          Read the JSON request from a file or standard input
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:me:purchases:get`

Look up a purchase

```sh
palbase palpay:me:purchases:get <id>
```

A pending purchase grants no access.
Set PALBASE_PUBLISHABLE_KEY and PALBASE_USER_ACCESS_TOKEN for the signed-in customer.
palbase palpay:describe palpay:me:purchases:get --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:me:redemptions:checkout`

Prepare a web purchase for the app

```sh
palbase palpay:me:redemptions:checkout <id>
```

Only for a verified web purchase in an isolated guest session. For a guest with other benefits use intentional guest linking.
Set PALBASE_PUBLISHABLE_KEY and PALBASE_USER_ACCESS_TOKEN for the signed-in customer.
palbase palpay:describe palpay:me:redemptions:checkout --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:me:redemptions:preview`

Preview before accepting a purchase

```sh
palbase palpay:me:redemptions:preview --file -
```

Read product and plan without disclosing the payer or taking ownership.
Set PALBASE_PUBLISHABLE_KEY and PALBASE_USER_ACCESS_TOKEN for the signed-in customer.
palbase palpay:describe palpay:me:redemptions:preview --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <->                 Read the private JSON request from standard input only
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:me:redemptions:purchase`

Accept a web purchase

```sh
palbase palpay:me:redemptions:purchase --file -
```

Sign in to the receiving account and confirm acceptance. Retry on the same account is safe.
Set PALBASE_PUBLISHABLE_KEY and PALBASE_USER_ACCESS_TOKEN for the signed-in customer.
palbase palpay:describe palpay:me:redemptions:purchase --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <->                 Read the private JSON request from standard input only
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:me:refund-preference`

Choose whether to share consumption with Apple

```sh
palbase palpay:me:refund-preference --idempotency-key <string> --file <path | ->
```

Disclose consumption for a refund request only with the current account’s explicit consent.
Set PALBASE_PUBLISHABLE_KEY and PALBASE_USER_ACCESS_TOKEN for the signed-in customer.
palbase palpay:describe palpay:me:refund-preference --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:me:spend`

Spend your own credits

```sh
palbase palpay:me:spend --idempotency-key <string> --file <path | ->
```

Only for currencies with client spending explicitly enabled.
Set PALBASE_PUBLISHABLE_KEY and PALBASE_USER_ACCESS_TOKEN for the signed-in customer.
palbase palpay:describe palpay:me:spend --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:me:state`

Read the signed-in customer

```sh
palbase palpay:me:state
```

Use active access grants for feature checks. Server time and verified receipts determine access.
Set PALBASE_PUBLISHABLE_KEY and PALBASE_USER_ACCESS_TOKEN for the signed-in customer.
palbase palpay:describe palpay:me:state --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:me:stores:prepare`

Prepare a native purchase

```sh
palbase palpay:me:stores:prepare --file <path | ->
```

Bind this account, selected store product and eligible offer to a stable reference. The native sheet uses the store price. No payment or benefit is recorded. A customer who already has a plan of the product — the same plan, one bought on the web or in another app, or one bought once — is answered 409 already_subscribed: the store changes only a subscription of its own app. A payment page of the same product they left unpaid on the web is closed for this purchase. One whose payment is being checked, or whose page its provider cannot close, is answered 409 invalid_state.
Set PALBASE_PUBLISHABLE_KEY and PALBASE_USER_ACCESS_TOKEN for the signed-in customer.
palbase palpay:describe palpay:me:stores:prepare --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->          Read the JSON request from a file or standard input
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:me:stores:report`

Verify a store purchase or restore

```sh
palbase palpay:me:stores:report --file -
```

Replay a verified receipt without repeating its benefits. Finish an Apple transaction only after a successful response. Play confirmation is handled by the server. A purchase that belongs to another account answers 409 store_other_account and gives this account nothing: on a shared store account, skip it when restoring. One made before the app sold through PalPay, or in the store itself, belongs to the first account that reports it while it gives access; 409 store_product_unknown says the published catalog does not sell its product. A sale with an offer this customer had used already, on a sheet kept since before, answers 409 store_offer_used and gives nothing: do not acknowledge, consume or finish it. While an unpaid web checkout of theirs holds the offer it answers 409 offer_unavailable instead: report it again once that checkout is paid or closed. For store_offer_used, error_description says how the money comes back: PalPay has Google Play cancel the subscription and return the money at once. Apple returns it when the customer asks, and renews the subscription until they cancel it: its first period paid in full gives the plan, from the day it begins. Where Google Play sold it in place of a plan that runs, the customer keeps that one until the day it was paid to, and error_description says so.
Set PALBASE_PUBLISHABLE_KEY and PALBASE_USER_ACCESS_TOKEN for the signed-in customer.
palbase palpay:describe palpay:me:stores:report --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <->                 Read the private JSON request from standard input only
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:me:subscriptions:manage`

Manage a subscription

```sh
palbase palpay:me:subscriptions:manage <id> --idempotency-key <string> --file <path | ->
```

A period-end cancellation preserves the paid period. Refresh after the provider confirms it.
Set PALBASE_PUBLISHABLE_KEY and PALBASE_USER_ACCESS_TOKEN for the signed-in customer.
palbase palpay:describe palpay:me:subscriptions:manage --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:merchant:application`

Read the shop

```sh
palbase palpay:merchant:application
```

Read the project's shop and whether one can be opened. Test and live mode have a shop each.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:merchant:application --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --sandbox                  The test payments of the environment, once real ones are open too
      --live                     Its real payments, to set them up before they are open
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:merchant:apply`

Open the shop

```sh
palbase palpay:merchant:apply --idempotency-key <string> --file -
```

Open the project's shop. Palbase opens its account at the provider: no key and no account of yours is needed. With sandbox=false this is how a project goes live. The same request returns the same shop. A detail the provider refuses is named in `shop_details_refused`: send it again corrected. What the provider still misses is named in `missing_details`, and what it could not verify in `unverified_details`. In test mode every project may, in live mode the organizations Palbase approved. When the answer needs information, give the shop's owner the approval page.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:merchant:apply --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <->                  Read the private JSON request from standard input only
      --sandbox                   The test payments of the environment, once real ones are open too
      --live                      Its real payments, to set them up before they are open
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:merchant:onboard`

Get the owner's approval page

```sh
palbase palpay:merchant:onboard
```

Ask for the provider's page where the shop's owner confirms their phone, gives what is missing and agrees to the terms. For a real shop Stripe may also ask them for an identity document and a selfie. Give the provider every detail you have first: once this page was made, only the owner changes them. The address works once and expires: give it to nobody else, and ask for a new one when it no longer opens. The shop opens by itself once the provider verified it. On a shop that already sells, its owner changes the bank account and the shop's details on the same page, after a code sent to their phone. A shop in Türkiye has no such page: ask Palbase.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:merchant:onboard --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --sandbox                  The test payments of the environment, once real ones are open too
      --live                     Its real payments, to set them up before they are open
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:merchant:sync`

Check the shop now

```sh
palbase palpay:merchant:sync --idempotency-key <string>
```

Ask the provider how the shop stands now. PalPay asks by itself when the provider says the shop changed, so this only saves a wait.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:merchant:sync --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --sandbox                   The test payments of the environment, once real ones are open too
      --live                      Its real payments, to set them up before they are open
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:monetization:settings:get`

Read access and reporting preferences

```sh
palbase palpay:monetization:settings:get
```

Independent from payment branding. Uses recorded fees when available.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:monetization:settings:get --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:monetization:settings:set`

Save access and reporting preferences

```sh
palbase palpay:monetization:settings:set --idempotency-key <string> --file <path | ->
```

Use the revision returned by GetMonetizationSettings. Existing receipts keep their amounts.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:monetization:settings:set --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:offerings`

Read an offering

```sh
palbase palpay:offerings --placement <string>
```

Reading plans does not count as an exposure. Use the signed quote for the current customer.
Set PALBASE_PUBLISHABLE_KEY. For a signed-in customer, also set PALBASE_USER_ACCESS_TOKEN.
palbase palpay:describe palpay:offerings --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --placement <string>       Required. Where the plans are shown.
      --currency <string>        Exact selling currency.
      --locale <string>          Preferred language.
      --channel <string>         Storefront.
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:offers:rules`

Read offer eligibility

```sh
palbase palpay:offers:rules
```

Read the effective eligibility rule for each published offer in catalog order.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:offers:rules --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:offers:rules:set`

Select eligible customers

```sh
palbase palpay:offers:rules:set --idempotency-key <string> --file <path | ->
```

The default requires an activated code. Public, first purchase and win-back eligibility must be explicit.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:offers:rules:set --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:offers:stats`

Read offer results

```sh
palbase palpay:offers:stats
```

Lifetime counts by published offer in catalog order, with confirmed redemptions by provider or promotional grant.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:offers:stats --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --sandbox                  The test payments of the environment, once real ones are open too
      --live                     Its real payments, to set them up before they are open
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:payments`

List payments

```sh
palbase palpay:payments
```

Newest orders first. Multiple attempts share one payment.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:payments --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --limit <integer>          Number of records to return.
      --cursor <string>          Opaque next_cursor from the previous page.
      --payer-id <string>        Filter by customer id.
      --order-ref <string>       Exact order reference.
      --sandbox                  The test payments of the environment, once real ones are open too
      --live                     Its real payments, to set them up before they are open
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:payments:cancel`

Cancel a pending payment or authorization

```sh
palbase palpay:payments:cancel <id> --idempotency-key <string>
```

Close a checkout nobody has paid yet, its payment page open or not, or release an authorized hold. A pending bank response cannot be overridden. A page at iyzico cannot be closed there: a charge it still makes is returned to the buyer, never captured. Capture and cancellation are mutually exclusive.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:payments:cancel --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:payments:capture`

Capture an authorization

```sh
palbase palpay:payments:capture <id> --idempotency-key <string>
```

Request full capture of an existing authorization. Observe the payment until the processor confirms.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:payments:capture --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:payments:create`

Create a payment

```sh
palbase palpay:payments:create --idempotency-key <string> --file <path | ->
```

Call from a trusted project server. The order reference permanently identifies the original amount, terms and parties. Share only checkout with the payer.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:payments:create --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:payments:get`

Inspect a payment

```sh
palbase palpay:payments:get <id>
```

Returns the attempts, refunds and journal entries from one consistent snapshot.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:payments:get --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:payments:recheck`

Investigate the original attempt

```sh
palbase palpay:payments:recheck <id> --idempotency-key <string>
```

Request a check on a pending processor result. A return or a delayed webhook never establishes success.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:payments:recheck --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:payments:refund`

Reserve a refund

```sh
palbase palpay:payments:refund <id> --idempotency-key <string> --file <path | ->
```

The reference identifies this refund for the life of the sale. A pending refund reserves the amount until settlement. Simulation outcomes apply only to simulator payments. Money that the buyer's bank holds for a dispute is refused with 409 payment_disputed.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:payments:refund --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:paywalls`

List active paywalls

```sh
palbase palpay:paywalls
```

Draft bodies are available from the individual screen.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:paywalls --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:paywalls:assets`

List registered screen assets

```sh
palbase palpay:paywalls:assets
```

Content and digests are scoped to this project.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:paywalls:assets --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:paywalls:assets:delete`

Unregister an unused asset

```sh
palbase palpay:paywalls:assets:delete <id> --idempotency-key <string>
```

Keeps the underlying stored file.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:paywalls:assets:delete --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:paywalls:assets:register`

Inspect and register an asset

```sh
palbase palpay:paywalls:assets:register --idempotency-key <string> --file <path | ->
```

Only accepts relative paths in this project’s paywall-assets bucket.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:paywalls:assets:register --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:paywalls:create`

Start a purchase screen

```sh
palbase palpay:paywalls:create --idempotency-key <string> --file <path | ->
```

Use revision zero for a new draft.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:paywalls:create --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:paywalls:delete`

Archive an unused screen

```sh
palbase palpay:paywalls:delete <name or id> --idempotency-key <key> (--file <request> | --revision <n>)
```

Rejects active references. Editions remain available for reporting.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:paywalls:delete --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --revision <n>              Require the revision you read. Use 0 to create.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:paywalls:edit`

Replace a draft

```sh
palbase palpay:paywalls:edit <id> --idempotency-key <string> --file <path | ->
```

Requires the current revision. Published editions remain immutable.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:paywalls:edit --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:paywalls:get`

Get a paywall draft

```sh
palbase palpay:paywalls:get <name or id> [--version <n>] [--out <file>]
```

Includes the latest revision number.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:paywalls:get --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <value>              Write the editable definition to a new file and its schema under palbase/
      --version <value>          Read a published version instead of the draft
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:paywalls:publish`

Publish a checked screen

```sh
palbase palpay:paywalls:publish <name or id> --idempotency-key <key> (--file <request> | --revision <n>)
```

Every referenced plan and asset must be available.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:paywalls:publish --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --revision <n>              Require the revision you read. Use 0 to create.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:paywalls:sample`

Read the bytes of a sample

```sh
palbase palpay:paywalls:sample <id>
```

Check the template digest before copying into the project bucket.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:paywalls:sample --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:paywalls:templates`

List built-in paywall definitions

```sh
palbase palpay:paywalls:templates
```

A template carries schema-checked data, including the ids of any sample assets.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:paywalls:templates --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:paywalls:validate`

Validate a screen

```sh
palbase palpay:paywalls:validate --file <file> [--publish]
```

Runs draft or publication checks without saving the document.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:paywalls:validate --json

```text
      --file <file | ->          Read a local paywall definition. Use - for stdin.
      --publish                  Check all publication rules including assets and packages
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:paywalls:versions`

List immutable editions

```sh
palbase palpay:paywalls:versions <id>
```

Up to fifty per page.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:paywalls:versions --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --before <integer>         Exclusive version number.
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:paywalls:versions:get`

Read a specific edition

```sh
palbase palpay:paywalls:versions:get <id> <number>
```

Includes the original definition.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:paywalls:versions:get --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:paywalls:view`

Record a visible paywall

```sh
palbase palpay:paywalls:view <id> --idempotency-key <string> --file -
```

Use the decision once, within fifteen minutes, for the same viewer.
Set PALBASE_PUBLISHABLE_KEY. For a signed-in customer, also set PALBASE_USER_ACCESS_TOKEN.
palbase palpay:describe palpay:paywalls:view --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <->                  Read the private JSON request from standard input only
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:placements`

List named purchase surfaces

```sh
palbase palpay:placements
```

Includes ordered targeting rules.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:placements --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:placements:attributes`

List the names used by targeting

```sh
palbase palpay:placements:attributes
```

Does not return viewer values.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:placements:attributes --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:placements:delete`

Retire a placement

```sh
palbase palpay:placements:delete <placement> --idempotency-key <key> (--file <request> | --revision <n>)
```

Stop its experiments before archiving.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:placements:delete --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --revision <n>              Require the revision you read. Use 0 to create.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:placements:get`

Inspect a placement

```sh
palbase palpay:placements:get <id>
```

Returns the current revision and default screen.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:placements:get --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:placements:preview`

Explain the decision for a sample viewer

```sh
palbase palpay:placements:preview <id> --file <path | ->
```

Never issues a view receipt.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:placements:preview --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->          Read the JSON request from a file or standard input
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:placements:resolve`

Choose a compatible screen and current plans

```sh
palbase palpay:placements:resolve <id> --file <path | ->
```

Read-only. An installation id allows consistent assignment while signed out. Only prices in the signed offering are actionable.
Set PALBASE_PUBLISHABLE_KEY. For a signed-in customer, also set PALBASE_USER_ACCESS_TOKEN.
palbase palpay:describe palpay:placements:resolve --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->          Read the JSON request from a file or standard input
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:placements:results`

Measure screen conversion

```sh
palbase palpay:placements:results <id>
```

One paid purchase per chain. Subsequent invoices and refunds affect the relevant currency totals.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:placements:results --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --window-days <integer>    Days after first exposure. Between one and ninety. Defaults to seven.
      --sandbox                  The test payments of the environment, once real ones are open too
      --live                     Its real payments, to set them up before they are open
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:placements:rules:put`

Replace the ordered rules

```sh
palbase palpay:placements:rules:put <id> --idempotency-key <string> --file <path | ->
```

All conditions in a rule must pass.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:placements:rules:put --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:placements:set`

Place a published screen

```sh
palbase palpay:placements:set <placement> --idempotency-key <key> (--file <request> | --revision <n> --paywall <name or id>)
```

Use revision zero to create. Requires the current revision to edit.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:placements:set --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --revision <n>              Require the revision you read. Use 0 to create.
      --paywall <value>           Use this published paywall by name or id
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:purchases`

Read purchases

```sh
palbase palpay:purchases
```

Newest 50 purchases first.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:purchases --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --customer-id <string>     Filter by customer.
      --limit <integer>          Number of records to return.
      --cursor <string>          Opaque next_cursor from the previous page.
      --sandbox                  The test payments of the environment, once real ones are open too
      --live                     Its real payments, to set them up before they are open
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:purchases:get`

Inspect a purchase

```sh
palbase palpay:purchases:get <id>
```

Inspect the renewal owner, currently available commands and up to 50 recent actions. Every change checks the current version.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:purchases:get --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:risk`

Inspect the review queue

```sh
palbase palpay:risk
```

Review processor exceptions, unusual refund patterns and merchant reports.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:risk --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --limit <integer>          Number of records to return.
      --cursor <string>          Opaque next_cursor from the previous page.
      --state <string>           Filter the current state.
      --payment-id <string>      Restrict to one sale.
      --sandbox                  The test payments of the environment, once real ones are open too
      --live                     Its real payments, to set them up before they are open
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:risk:decide`

Record a review decision

```sh
palbase palpay:risk:decide <id> --idempotency-key <string> --file <path | ->
```

Provide the current revision. Record a document, an external escalation or reply by reference, suspend links or close the review. An escalation here records an external action without sending data. Resolving does not reenable links.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:risk:decide --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:risk:get`

Inspect a review

```sh
palbase palpay:risk:get <id>
```

Read the original payment, its current refunds, account reference and operator decisions.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:risk:get --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:routes`

Read routing rules

```sh
palbase palpay:routes
```

The revision changes with the explicit rules. Marketplace orders inherit payment settings for the same currency unless overridden. Test payments on other unconfigured routes are simulated; no real one is taken on them (payment_account_required).
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:routes --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --sandbox                  The test payments of the environment, once real ones are open too
      --live                     Its real payments, to set them up before they are open
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:routes:replace`

Replace routing rules atomically

```sh
palbase palpay:routes:replace --idempotency-key <string> --file <path | ->
```

Send the current revision and all explicit overrides. Omitted routes revert to their defaults. Stale edits, duplicate destinations and unavailable accounts leave the current rules intact. So does an iyzico account given subscriptions without iyzico's subscription service (subscriptions_unavailable).
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
An environment token makes it with the permission palpay:accounts.
palbase palpay:describe palpay:routes:replace --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --sandbox                   The test payments of the environment, once real ones are open too
      --live                      Its real payments, to set them up before they are open
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:routes:set`

Route new sales

```sh
palbase palpay:routes:set --idempotency-key <string> --file <path | ->
```

Route future payments, marketplace orders or subscriptions. Marketplace orders inherit the payment route until you explicitly choose a separate destination or simulator. Existing transactions keep their connection. Set simulator to true to clear a route. Test clocks are available on Stripe sandbox subscriptions.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
An environment token makes it with the permission palpay:accounts.
palbase palpay:describe palpay:routes:set --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --sandbox                   The test payments of the environment, once real ones are open too
      --live                      Its real payments, to set them up before they are open
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:sandbox:dispute`

Exercise the dispute lifecycle

```sh
palbase palpay:sandbox:dispute <id> --idempotency-key <string> --file <path | ->
```

Simulator payments only. Use the same reference and amounts throughout one case.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:sandbox:dispute --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:sandbox:payment`

Simulate a processor result

```sh
palbase palpay:sandbox:payment <id> --idempotency-key <string> --file <path | ->
```

Applies one simulator event to a particular attempt. A provider transaction cannot be simulated.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:sandbox:payment --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:sandbox:payout`

Test a bank payout

```sh
palbase palpay:sandbox:payout <id> --idempotency-key <string> --file <path | ->
```

Records the outcome of a simulated bank transfer against the net proceeds of a captured order. Reuse the reference to settle or return that payout.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:sandbox:payout --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:sandbox:seller-payout`

Record a simulated bank transfer

```sh
palbase palpay:sandbox:seller-payout <id> --idempotency-key <string> --file <path | ->
```

Only for the simulator after release. A bank return does not refund the buyer.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:sandbox:seller-payout --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:sandbox:seller-verification`

Set a simulated seller decision

```sh
palbase palpay:sandbox:seller-verification <id> --idempotency-key <string> --file <path | ->
```

Real provider accounts cannot be activated or blocked by this operation.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:sandbox:seller-verification --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:sandbox:subscription`

Advance a simulated subscription

```sh
palbase palpay:sandbox:subscription <id> --idempotency-key <string> --file <path | ->
```

Each event requires the expected version. This route refuses provider purchases.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:sandbox:subscription --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:sellers`

List sellers

```sh
palbase palpay:sellers
```

Filter by an exact seller reference across test accounts.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:sellers --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --limit <integer>          Number of records to return.
      --cursor <string>          Opaque next_cursor from the previous page.
      --reference <string>       Exact reference.
      --sandbox                  The test payments of the environment, once real ones are open too
      --live                     Its real payments, to set them up before they are open
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:sellers:account`

Read a seller balance

```sh
palbase palpay:sellers:account <id>
```

See earnings after refunds and chargebacks. Amounts held, transferred, to recover, paid out to a bank and awaiting bank confirmation are separate for each currency.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:sellers:account --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:sellers:enroll`

Register a seller

```sh
palbase palpay:sellers:enroll <id> --idempotency-key <string> --file -
```

Queue provider onboarding. Use a fresh seller UUID and keep it for retries. Registration alone is not authorization to pay a seller.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:sellers:enroll --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <->                  Read the private JSON request from standard input only
      --sandbox                   The test payments of the environment, once real ones are open too
      --live                      Its real payments, to set them up before they are open
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:sellers:enroll-store`

Onboard store PSP sub-merchant account

```sh
palbase palpay:sellers:enroll-store <store_id> --file -
```

Enroll a store in the current project. PalPay requires country and currency. Retry a lost response with the same store ID and application. Changing the beneficiary requires separate review. Environment tokens cannot change where the store gets paid.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:sellers:enroll-store --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <->                 Read the private JSON request from standard input only
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:sellers:get`

Read a seller

```sh
palbase palpay:sellers:get <id>
```

Check requirements and transfer eligibility separately from bank payout eligibility.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:sellers:get --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:sellers:ledger`

List seller movements

```sh
palbase palpay:sellers:ledger <id>
```

Read shares, returns, transfers, reversals and confirmed bank movements on this seller account only.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:sellers:ledger --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --limit <integer>          Number of records to return.
      --cursor <string>          Opaque next_cursor from the previous page.
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:sellers:onboard`

Create an onboarding link

```sh
palbase palpay:sellers:onboard <id> --idempotency-key <string>
```

Creates a hosted link for one seller. Only use it in the authenticated seller flow.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:sellers:onboard --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:sellers:sync`

Refresh seller requirements

```sh
palbase palpay:sellers:sync <id> --idempotency-key <string>
```

Look up this seller at the account where it registered.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:sellers:sync --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:settings:get`

Read the environment's payment settings

```sh
palbase palpay:settings:get
```

Whether the environment still takes test payments alone, and whether the PalPay brand is shown.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:settings:get --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:settings:set`

Change brand visibility

```sh
palbase palpay:settings:set --idempotency-key <string> --file <path | ->
```

Changes the optional credit on the buyer checkout. Required payment notices remain visible.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:settings:set --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:splits:decide`

Decide on a seller share

```sh
palbase palpay:splits:decide <id> --idempotency-key <string> --file <path | ->
```

Block or unblock a seller share. For payments created directly in PalPay, release its remaining amount here. A Commerce order must be released through its store order after delivery and the hold period. Use palpay:splits:release-order with the order line's payments_split_id on 409 commerce_release_required. iyzico approves a whole item without an amount. A partial refund or chargeback before approval returns 409 seller_share_changed. Check the split, review and verified statement. Retrying or unblocking cannot change the original approval amount. While the payment is disputed a release returns 409 payment_disputed. The buyer can still receive the remaining refund while the share is held. For an explicit processor refusal, correct the cause before sending a new release. Resume reconciles the original Stripe instruction and can replay its key during the safe period after a negative search. Accepted instructions can still be processing.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:splits:decide --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:splits:release-order`

Release the seller share for a delivered PalPay store order

```sh
palbase palpay:splits:release-order <store_order_id> --idempotency-key <string> --file <path | ->
```

Use the store order ID and its line's payments_split_id. Commerce checks the same delivery, hold, return and cancellation conditions as the scheduled release. A successful answer contains the split id. Status released confirms the seller transfer. Status releasing means PalPay has accepted the request and the provider has yet to confirm it. Check the payment for the transfer and bank status. Keep one Idempotency-Key per action. Retry with the same key after a lost response, order_busy or split_not_due. Read the order again on split_mismatch. A seller_share_changed response requires reconciliation before approval.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:splits:release-order --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. A stable key for this store order and seller share.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:stores`

List connected store apps

```sh
palbase palpay:stores
```

Read the configured app and its notification status. No keys are returned.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:stores --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --sandbox                  The test payments of the environment, once real ones are open too
      --live                     Its real payments, to set them up before they are open
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:stores:check`

Verify access to a store app

```sh
palbase palpay:stores:check --channel <string>
```

Check the connection without sending a notification, publishing products or changing a purchase.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
An environment token makes it with the permission palpay:accounts.
palbase palpay:describe palpay:stores:check --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --channel <string>         Required. App platform.
      --sandbox                  The test payments of the environment, once real ones are open too
      --live                     Its real payments, to set them up before they are open
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:stores:connect`

Connect a store app

```sh
palbase palpay:stores:connect --idempotency-key <string> --file -
```

Use revision zero for a new app. Rotation keeps the app identity and cannot change an existing callback at the provider. A Google Play app needs no credentials: connect Google Play for the project, invite its account in Play Console with access to the app, its financial data and its orders and subscriptions, then enter the returned notification_topic there. app_not_registered: the project has no Android app with this package. play_not_invited: Play does not let the account read the app yet. google_unavailable: Google Play cannot be reached for this app yet. Try again later.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe palpay:stores:connect --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <->                  Read the private JSON request from standard input only
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:stores:disconnect`

Disconnect a store app

```sh
palbase palpay:stores:disconnect --idempotency-key <string> --file <path | ->
```

Remove the encrypted key at the supplied revision. Preserve purchase history and existing rights.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
An environment token makes it with the permission palpay:accounts.
palbase palpay:describe palpay:stores:disconnect --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:stores:grant`

Delegate a store connection

```sh
palbase palpay:stores:grant --file <path | ->
```

Choose the app and the revision before issuing a private URL. Only the key owner enters credentials. A new invitation invalidates the previous one for this platform.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
An environment token makes it with the permission palpay:accounts.
palbase palpay:describe palpay:stores:grant --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->          Read the JSON request from a file or standard input
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:stores:recheck-invoice`

Check a Google Play invoice against its order

```sh
palbase palpay:stores:recheck-invoice <id> --idempotency-key <string>
```

Read the existing order from Google Play and reconcile confirmed refunds and chargebacks on this invoice, including older periods. This never requests a refund or issues a new entitlement. Use a new idempotency key for a fresh check.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:stores:recheck-invoice --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:stores:refused-sales`

Read refused sales

```sh
palbase palpay:stores:refused-sales
```

Newest 50 first. The purchases a store sold with an offer their buyer had used already (`store_offer_used`). They gave nothing, so they are in no purchase, invoice or report. PalPay gives one from Google Play back at once: refund says how that stands. The App Store takes that request from the buyer alone. Google Play ends the running plan that such a purchase was to replace: kept_plan is that one, which its buyer keeps until the day it was paid to.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:stores:refused-sales --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --customer-id <string>     Filter by customer.
      --limit <integer>          Number of records to return.
      --cursor <string>          Opaque next_cursor from the previous page.
      --sandbox                  The test payments of the environment, once real ones are open too
      --live                     Its real payments, to set them up before they are open
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:stores:test-notification`

Request or check an Apple test

```sh
palbase palpay:stores:test-notification --idempotency-key <string> --file -
```

Send an empty object to request delivery or supply the previous token for its status. A TEST event does not grant access.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
An environment token makes it with the permission palpay:accounts.
palbase palpay:describe palpay:stores:test-notification --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <->                  Read the private JSON request from standard input only
      --sandbox                   The test payments of the environment, once real ones are open too
      --live                      Its real payments, to set them up before they are open
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:subscriptions:charts`

List available subscription reports

```sh
palbase palpay:subscriptions:charts
```

Includes filter values and the measures for each chart.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:subscriptions:charts --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:subscriptions:charts:get`

Measure subscription activity

```sh
palbase palpay:subscriptions:charts:get <chart>
```

All values use the reporting currency. Missing conversions appear explicitly.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:subscriptions:charts:get --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --csv                      Write the report as CSV with --out
      --from <string>            The first day, YYYY-MM-DD: 30 days, 12 weeks or 12 months before `to` unless said.
      --to <string>              The last day, YYYY-MM-DD, included: today unless said (a later day is today).
      --resolution <string>      The periods: day, week (ISO, Monday to Sunday) or month; day unless said.
      --segment <string>         Split the chart by a dimension (a segmentable chart's).
      --filter <value>           Keep what has, for each dimension named, one of the values given: one dimension:value a parameter, repeated for more (filter=store:app_store&filter=country:TR&filter=country:DE), at most 20; the value is everything after the first colon (commas and colons are the value's). A segmentable chart's. Repeat for more values.
      --currency <string>        The currency to report money in, for this answer: one the European Central Bank publishes a reference rate for. The project's reporting currency (settings) unless said.
      --revenue-type <string>    What of the money a monetary chart counts: gross (what customers paid), net_of_taxes, or proceeds (net of taxes and the store's commission); gross unless said. What the ledger does not state is estimated, and the answer says so (estimated).
      --window-days <integer>    The conversion charts' conversion timeframe and the lifetime charts' customer lifetime, in days from a customer's first day (0: that day); to now unless said.
      --cohort <string>          The cohort explorer's cohorts: new_customers (by their first day; unless said) or new_paying_customers (by their first payment).
      --sandbox                  The test payments of the environment, once real ones are open too
      --live                     Its real payments, to set them up before they are open
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:subscriptions:invoices`

Read invoices

```sh
palbase palpay:subscriptions:invoices
```

Track each sale or subscription period including failures and refunds.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:subscriptions:invoices --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --customer-id <string>     Filter by customer.
      --purchase-id <string>     Filter by purchase.
      --limit <integer>          Number of records to return.
      --cursor <string>          Opaque next_cursor from the previous page.
      --sandbox                  The test payments of the environment, once real ones are open too
      --live                     Its real payments, to set them up before they are open
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:subscriptions:manage`

Manage a subscription

```sh
palbase palpay:subscriptions:manage <id> --idempotency-key <string> --file <path | ->
```

Change the seats, or request another allowed action from the renewal owner. The purchase's detail lists what may be asked now. seats sets how many the next period is of and charges nothing now. seats_now adds seats within this period: quantity is the new total, the days left are charged to the subscription's card at once, and the seats are there once that is paid. Too little to charge, and seats in a trial, are free until the next period. A declined card adds nothing and changes nothing (402). seats_now is for subscriptions paid by card through Stripe. What cannot be changed answers 409 with the reason: quantity_unavailable (the plan is not sold by so many seats), seats_only_added (seats_now of no more seats than there are), subscription_ending (resume it first), iyzico_only_stops.

plan and plan_now move a web subscription to another plan of its group that is on sale in its currency: product and plan name it. It stays the same purchase, and each invoice keeps the plan it was for. plan begins it with the next period and charges nothing now: next_plan says what is to come, and asking for the plan the subscription is on takes the change back. plan_now begins a full period of it at once: the card is charged its price less what is left of the period it cuts short (the invoice's credit), and what the earlier plan gave ends. It ends a running discount too. A declined card changes nothing (402). What the subscription cannot move to answers 409: same_plan, plan_unavailable, quantity_unavailable, subscription_ending, discount_running (plan, while the next periods are discounted), and for plan_now also plan_change_waiting (take the waiting change back first), plan_costs_less (what is left of the period covers the new plan: use plan), period_refunded (a payment of this period is disputed or was given back) and test_clock_not_moved (a test clock stands where the period began: advance it first). The payment whose rest plan_now took off pays for the new period too: given back in full, or lost in a dispute, it ends the subscription. While a change waits, seats, seats_now and extend answer plan_change_waiting. Stripe takes nothing off for a paid period that was extended, or that a change to a plan of another period was taken back in: plan_now answers plan_refused until it ends, and seats_now is refused too. With iyzico only plan is possible, between plans of the same period (iyzico_only_stops, iyzico_keeps_period). With Stripe the connection's key needs the permission Prices, write (price_write_permission_required).

extend makes the period the subscription is in longer by days, for nothing: what it gives stays, and the next payment is taken at the new end. While a paid period is extended seats_now and plan_now are refused; use seats and plan, which begin with the next period. A subscription whose next periods are still discounted is not extended (discount_running). iyzico extends none. cancel stops the renewal and leaves the paid period; end stops the subscription and its access at once, and gives no money back: refund the payment for that.

A subscription bought in a store is managed as far as its store lets an app. App Store: extend, by 1 to 90 days, at most twice a year and not in a free trial; Apple decides refunds, and only the customer cancels. Google Play: extend, cancel, and refund, which gives back the latest payment (mode full) or what is left of its period (mode prorated) and ends the subscription at once. The connected Google Play account needs Manage orders and subscriptions for the app. The other actions answer 409 with whose word it is: store_decides_refunds, customer_cancels, customer_resumes, customer_changes_plan, store_ends_by_refund, trial_not_extended, store_not_connected.

seats_now, plan, plan_now, extend and every action at a store are answered once the provider or the store did them. One it refused answers 409 and changed nothing, except store_unreachable, which may still have been taken: period_changed, store_permission, store_refused, store_ended, store_not_connected, store_unreachable, plan_refused, provider_refused.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:subscriptions:manage --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:subscriptions:overview`

Measure subscription activity

```sh
palbase palpay:subscriptions:overview
```

All values use the reporting currency. Missing conversions appear explicitly.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:subscriptions:overview --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --revenue-type <string>    What of the money a monetary chart counts: gross (what customers paid), net_of_taxes, or proceeds (net of taxes and the store's commission); gross unless said. What the ledger does not state is estimated, and the answer says so (estimated).
      --currency <string>        The currency to report money in, for this answer: one the European Central Bank publishes a reference rate for. The project's reporting currency (settings) unless said.
      --sandbox                  The test payments of the environment, once real ones are open too
      --live                     Its real payments, to set them up before they are open
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:wallet:top-up`

Open a checkout for my wallet

```sh
palbase palpay:wallet:top-up --idempotency-key <string> --file <path | ->
```

Open a PalPay checkout for the signed-in customer's own balance. Wallet must confirm the currency and amount. Use the returned checkout to observe and confirm the payment. Only a verified successful payment can credit the wallet.
Set PALBASE_PUBLISHABLE_KEY and PALBASE_USER_ACCESS_TOKEN for the signed-in customer.
palbase palpay:describe palpay:wallet:top-up --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Use a distinct key for each write. Reuse the same key and body after a transport failure.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:web:logo`

Read current checkout artwork

```sh
palbase palpay:web:logo <id> --out <new file>
```

Only the current merchant logo is public at its project-specific image identifier. Replacing or clearing it closes this URL. This image grants no access to a payment.
This public read sends no app or project credentials to PalPay.
palbase palpay:describe palpay:web:logo --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:web:readiness`

Inspect what each currency can take

```sh
palbase palpay:web:readiness
```

Read the effective route for each currency and purpose. Device and bank eligibility are checked at hosted checkout. Check the connection separately to verify current credentials.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe palpay:web:readiness --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --sandbox                  The test payments of the environment, once real ones are open too
      --live                     Its real payments, to set them up before they are open
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:paywalls:put`

Create or edit a paywall from a local definition at an expected revision, optionally publishing it

```sh
palbase palpay:paywalls:put <name or id> --file <file> --revision <n> --idempotency-key <key> [--publish]
```

```text
      --revision <n>             Require the revision you read. Use 0 to create.
      --file <file | ->          Read a local paywall definition. Use - for stdin.
      --idempotency-key <key>    Required. Reuse the key and original input when retrying a change.
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --publish                  Check publication rules, save the draft and publish the returned revision
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:placements:rules:get`

Read placement rules and their revision as a file for palpay:placements:rules:put

```sh
palbase palpay:placements:rules:get <placement> [--out <file>]
```

```text
      --out <new file>           Write the editable JSON to a new file
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:paywalls:guide`

Print the offline paywall authoring guide with complete examples for AI

```sh
palbase palpay:paywalls:guide
```

```text
      --out <file>  Write under palbase/ for local editing
```

### `palbase palpay:paywalls:schema`

Print the JSON Schema used to edit PalPay paywalls

```sh
palbase palpay:paywalls:schema
```

```text
      --out <file>  Write under palbase/ for local editing
```

### `palbase palpay:paywalls:new`

Write a new paywall's definition to a file from one of the module's templates, selling the catalog's own packages, its pictures uploaded to the project

```sh
palbase palpay:paywalls:new <name> --template <key> [--package <template package>=<product.plan> …] [--out <palbase/palpay/paywalls/name.json>]
```

A template sells pro.monthly, pro.yearly, family.monthly, family.yearly and lifetime.once: each is renamed to the catalog's package that stands for it — the same one when the catalog sells it, else a plan of the same period. One that nothing stands for is said, and stays: --package `pro.yearly=<product>.<plan>` names it.
A template's pictures are uploaded to the project's public bucket paywall-assets (made when there is none; a private one is left as it is, and nothing is written) and registered; the definition names the project's assets in their place.
Nothing is saved to the environment but those assets: the file is edited, checked and looked at (palpay:paywalls:validate, :preview, :check), then saved with palpay:paywalls:put `<name>` --file `<file>` --revision 0 --idempotency-key `<save-key>`.

```text
      --template <key>           the template, as palpay:paywalls:templates lists them
      --dry-run                  Check the local selection without fetching the template, uploading assets or writing a file
      --package <from=to>        a template's package and the catalog's that stands for it (repeat it, or a comma list)
      --out <file>               where under palbase/ (default: palbase/palpay/paywalls/<name>.json)
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:paywalls:preview`

A picture of a paywall as an app draws it — the SDK's own renderer, in a headless browser — to look at before it is saved

```sh
palbase palpay:paywalls:preview <name|id> | --file <paywall.json> [--platform ios|android|web|macos] [--appearance light|dark] [--locale <tag>] [--text-size default|largest] [--package <key>] [--state tab=<id>,switch=on|off,sheet=<id>] [--full] [--all] [--out <png>] [--html <file>]
```

It draws the file being edited (--file), or a paywall's draft by its name. The picture is the platform's screen: its status bar and home indicator kept clear, as on a phone. --full draws the whole paywall instead: the part that scrolls in full, the header and the footer once.
Prices are the environment's catalog's, as the platform sells each package; a package it does not sell there is drawn at a sample price, and named. The project's assets are downloaded and drawn when their bytes are the ones registered.
It needs Chrome, Chromium, Edge or Brave (PALBASE_BROWSER names another; PALBASE_BROWSER_ARGS adds to its arguments, as --no-sandbox in a container that has no sandbox for it). Without one the page is written as HTML to open, and it exits 3; when the browser or the renderer cannot draw it, 4.
--all draws every platform in both appearances at both text sizes into one folder (`palbase/palpay/paywalls/.preview/<name>/`). --html writes the page alone, to open in a browser. palpay:paywalls:check measures what is drawn and lists what is wrong.

```text
      --prices <state>           ready (default), loading (no prices yet) or error (no price for --package, or for any package if omitted)
      --file <paywall.json>      the definition to draw ('-': stdin)
      --locale <tag>             the reader's language (default: the definition's default_locale)
      --package <product.plan>   the package selected
      --state <k=v,…>            tab=<id> (every tabs component on it), switch=on|off, sheet=<id> (open)
      --width <px>               the screen's width in CSS pixels (default: the platform's)
      --height <px>              the screen's height (default: the platform's)
      --platform <platform>      ios (default), android or web: the screen and the platform's rules
      --appearance <appearance>  light (default) or dark
      --text-size <size>         default, or largest: every text at the largest size a reader sets
      --full                     the whole paywall, as tall as it is, not the screen alone
      --all                      every platform × appearance × text size, into one folder
      --out <file>               the PNG under palbase/ (default: palbase/palpay/paywalls/.preview/<name>-<platform>-<appearance>.png); with --all, the folder
      --html <file>              write the page alone, as HTML under palbase/, to open in a browser
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:paywalls:check`

Measure a paywall as an app draws it, on every screen, and list what is wrong — code — where — what — exiting 1 while anything is

```sh
palbase palpay:paywalls:check <name|id> | --file <paywall.json> [--platform …] [--appearance …] [--text-size …] [--locale <tag>] [--package <key>] [--state …]
```

It draws the paywall with the SDK's own renderer in a headless browser — every platform, light and dark, at the default and the largest text size, unless a flag names one — and measures what shows:
overflow_x: wider than the screen · text_cut: a text cut off · word_broken: a word (a price) broken across lines · purchase_hidden: no purchase button on the screen as it opens · covered_by_footer: an interactive part still under the fixed footer with the paywall scrolled to its end · large_gap: an empty band over 12% of the screen · contrast: text under WCAG's 4.5:1 (3:1 large) · selection_contrast: the selected package or tab under 3:1 from the others · small_target: a target under 44×44 on a phone, 24×24 on the web (a switch, a link inside a sentence and a carousel's dots aside) · image_missing: an image that did not load · repeated_text: the same words twice in one package.
Each names the component by its path in the definition (root.children[2]) and the words it shows. A text over a picture or a gradient is said apart, as not measured (unmeasured_contrast): a note, not a problem.
Also checks publication against the catalog. Errors such as fixed_price and unknown_package are problems on all screens. Warnings are notes.
--json prints { problems: [{ code, where, message, screens }], notes: [ … ], screens }.
It exits 0 when nothing is wrong, 1 when something is (and on a refusal: --json then prints { error } instead), 3 without a browser, 4 when the browser or the renderer could not draw the paywall.

```text
      --prices <state>           ready (default), loading (no prices yet) or error (no price for --package, or for any package if omitted)
      --file <paywall.json>      the definition to draw ('-': stdin)
      --locale <tag>             the reader's language (default: the definition's default_locale)
      --package <product.plan>   the package selected
      --state <k=v,…>            tab=<id> (every tabs component on it), switch=on|off, sheet=<id> (open)
      --width <px>               the screen's width in CSS pixels (default: the platform's)
      --height <px>              the screen's height (default: the platform's)
      --platform <platform>      ios, android, web or macos alone (default: all four)
      --appearance <appearance>  light or dark alone (default: both)
      --text-size <size>         default or largest alone (default: both)
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:paywalls:assets:upload`

Upload a paywall asset to project storage and register its verified bytes with PalPay

```sh
palbase palpay:paywalls:assets:upload <file> [--kind image|video|font|html]
```

```text
      --kind <value>             Check the expected kind of the file
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:storekit`

Generate an Xcode StoreKit test file from the published PalPay iOS catalog

```sh
palbase palpay:storekit [--app <app>] [--out <palbase/….storekit>] [--storefront <code>] [--revision <n>] [--check]
```

All plans need a price or price override in the selected currency. No currency conversion is performed.
Reads only PalPay and the project app. Keeps Xcode test settings when regenerating. Does not contact App Store Connect.
Add the file in Xcode and select it under Edit Scheme → Run → Options → StoreKit Configuration. Choose None before an App Store sandbox run.
To verify Xcode purchases on a local Palbase server, export the public certificate from Xcode and use palpay:storekit:certificate. A hosted project requires Apple sandbox transactions.

```text
      --app <app>                Palbase app slug or ID. Defaults to the only matching app in this checkout or project.
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <path>               Default: palbase/environments/<env>/palpay/<app>.storekit
      --storefront <code>        Three-letter Apple storefront, e.g. TUR, DEU or USA. Defaults to the file or catalog currency.
      --revision <n>             Read this published catalog revision. Defaults to the current revision.
      --check                    Compare without writing. Inspect matches, differences, notes and revision in JSON.
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:storekit:certificate`

Trust the Xcode public test certificate for one app on a local Palbase development server

```sh
palbase palpay:storekit:certificate <certificate.cer> [--app <app>] --revision <n> --idempotency-key <key>
```

Only for palbase.localhost. Select the .storekit file in Xcode, then Editor → Save Public Certificate. Accepts DER or PEM.
Use the iOS store revision from palpay:stores or 0 for the first connection. Repeat the original key and input after an interrupted response.

```text
      --app <app>                Palbase app slug or ID. Defaults to the only matching app in this checkout or project.
      --revision <n>             Require the revision you read. Use 0 to create.
      --idempotency-key <key>    Required. Reuse the key and original input when retrying a change.
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:stores:doctor`

Check the app, store IDs, published catalog and optional simulator or emulator without making a purchase

```sh
palbase palpay:stores:doctor [--app <app>] [--device <booted | simulator UDID | emulator-5554>]
```

Validates the published catalog without saving. catalog_problems includes store-specific warnings such as missing review information.
Checks only this project and the selected virtual device. Does not verify an Apple or Google account, store availability, approval or transactions.
Use palpay:stores:check to test connected store credentials. Use palpay:storekit to generate the local iOS test catalog.

```text
      --app <app>                Palbase app slug or ID. Defaults to the only matching app in this checkout or project.
      --device <device>          Inspect one booted simulator with xcrun or emulator with adb. Omit to skip local checks.
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:go-live`

Open your shop and take real payments

```sh
palbase palpay:go-live [--file -] [--sandbox] [--out <new file>]
```

Country, currency and business_type open the shop. Add site, activity and details (the company, its people, the IBAN) and its owner has nothing left to type on Stripe’s page: a code sent to their phone, then Agree. For a real shop Stripe may also ask them for an identity document and a selfie.
A shop in Türkiye is opened at iyzico, at once and with no page: give all its details. It takes one-time payments in lira. To sell subscriptions there, connect an iyzico account of your own.
The details go to Stripe or iyzico and are not kept. Print their shape with palbase palpay:schema palpay:merchant:apply --json.
Once the shop is verified, it takes every sale no account of yours takes, and real payments open. Nothing changes in your app.
Run it again without --file to go on where it stopped. Without a person at the terminal add --out and give the page to the shop’s owner.
Once the shop is open, --out writes the page where its owner changes the bank account or the business details, or gives what Stripe asks for later, after a code sent to their phone. In Türkiye ask Palbase instead.

```text
      --file <->                 Who sells, as JSON on standard input: the body of palpay:merchant:apply. Needed the first time.
      --sandbox                  Open a test shop instead. Nothing real is charged or paid out.
      --out <new file>           Write the owner’s one-time page to a new private file (0600), and do not wait.
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:connect`

Connect your own Stripe or iyzico account to take payments with

```sh
palbase palpay:connect <stripe | iyzico> [--live | --sandbox] [--currency <code>…] [--renew <connection id>] [--out <new file>]
```

Opens a one-time page in the browser. For Stripe it offers a new key with the permissions already chosen. The keys never pass through the terminal.
PalPay adds its notification address to the Stripe account. For iyzico the address is shown to enter in its panel.
Test payments take test keys and need no account of yours: the simulator stands in. Real payments take live keys: use --live to connect the account before they are open.
Without a person at the terminal, use --out. The page works once, for 30 minutes.
An environment token opens the page with the permission palpay:accounts.

```text
      --sandbox                  The test payments of the environment, once real ones are open too
      --live                     Its real payments, to set them up before they are open
      --currency <code>          A currency the account takes, payments and subscriptions both. Repeat for more. Without it, EUR, GBP and USD go to Stripe and TRY to iyzico, unless another account takes them.
      --renew <connection id>    Enter new keys of an account that is already connected.
      --out <new file>           Write the page’s one-time address to a new private file (0600) for the person who holds the account, and do not wait.
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase palpay:merchant:status`

Check payment routes, account permissions and optional seller balances without changing the project

```sh
palbase palpay:merchant:status [--connection <id>] [--seller <id>] [--sandbox | --live]
```

Use a signed-in developer, an authorized organization token, or an environment token with the permission palpay:accounts beside palpay:read. Reads the active connections and asks each selected provider for its current status.
Real payments that are closed or paused use real credentials but take no new sale. Run palpay:live:preview to check the next transition.
An account’s permissions say nothing of its marketplace sellers’. Unknown means the provider gave no evidence.
A payout permission does not confirm a bank payment. Seller balances are the last recorded values. See palpay:sellers:ledger for individual entries.

```text
      --connection <id>          Probe only this active connection. The report still lists all routes.
      --seller <id>              Include one marketplace seller and its recorded balances in minor units.
      --sandbox                  The test payments of the environment, once real ones are open too
      --live                     Its real payments, to set them up before they are open
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

## `wallet`

### `palbase wallet:charge`

Charge customer wallet

```sh
palbase wallet:charge --idempotency-key <string> --file -
```

Atomically debits a customer's closed-loop wallet (by customer_id or single-use QR spend_token) with double-entry ledger accounting and FIFO lot expiry. Requires Idempotency-Key.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe wallet:charge --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <->                  Read the private JSON request from standard input only
      --idempotency-key <string>  Required. Unique client-supplied idempotency key (1-255 chars) ensuring safe retries without duplicate charges, refunds, or ledger movements.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase wallet:credit`

Credit customer wallet

```sh
palbase wallet:credit --idempotency-key <string> --file <path | ->
```

Grants promotional rewards, cashback, or administrative adjustments to a customer wallet with optional lot expiry. Requires Idempotency-Key. A future vests_at schedules a pending lot. An immediate credit returns a transaction and balance. Retrying the original key after vesting can return the same lot with status 200.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe wallet:credit --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Unique client-supplied idempotency key (1-255 chars) ensuring safe retries without duplicate charges, refunds, or ledger movements.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase wallet:customers:freeze`

Freeze or unfreeze customer wallet

```sh
palbase wallet:customers:freeze <customer_id> <wallet_key> --file <path | ->
```

Freezes or unfreezes spending on a customer's wallet (e.g. during fraud or chargeback investigation).
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe wallet:customers:freeze --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->          Read the JSON request from a file or standard input
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase wallet:customers:get`

Get customer wallet balances

```sh
palbase wallet:customers:get <customer_id>
```

Reads all closed-loop wallet balances for a specific customer.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe wallet:customers:get --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase wallet:holds:commit`

Commit wallet hold

```sh
palbase wallet:holds:commit <hold_id> [--file <path | ->]
```

Commits an active wallet hold for the full or partial amount, releasing any unused remainder back to available balance. A payment's wallet share (a hold its payment made) is its payment's: 409 hold_belongs_to_payment.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe wallet:holds:commit --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->          Read the JSON request from a file or standard input
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase wallet:holds:create`

Create two-phase wallet hold

```sh
palbase wallet:holds:create --idempotency-key <string> --file -
```

Reserves funds in a customer wallet for an in-flight order, ride, or AI job. Must be committed or released before TTL expiry. Requires Idempotency-Key.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe wallet:holds:create --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <->                  Read the private JSON request from standard input only
      --idempotency-key <string>  Required. Unique client-supplied idempotency key (1-255 chars) ensuring safe retries without duplicate charges, refunds, or ledger movements.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase wallet:holds:extend`

Extend wallet hold

```sh
palbase wallet:holds:extend <hold_id> --file <path | ->
```

Gives an open wallet hold ttl_seconds more from now (60 to 86400), in the database's clock. A hold whose time is over is 409 hold_expired, with available_now. Closed to an environment's token in a production environment (403 token_out_of_scope): the app's backend extends holds there. A payment's wallet share (a hold its payment made) is its payment's: 409 hold_belongs_to_payment.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
In production, use an account or organization identity.
palbase palpay:describe wallet:holds:extend --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->          Read the JSON request from a file or standard input
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase wallet:holds:release`

Release wallet hold

```sh
palbase wallet:holds:release <hold_id>
```

Releases an active wallet hold and returns the reserved funds to available balance. A payment's wallet share (a hold its payment made) is its payment's: 409 hold_belongs_to_payment.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe wallet:holds:release --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase wallet:holds:retake`

Retake wallet hold

```sh
palbase wallet:holds:retake <hold_id> [--file <path | ->]
```

Commits a wallet hold whose time is over: still held, it is committed; already let go, its amount (or the amount sent) is taken again from what the wallet has now, or refused 409 insufficient_wallet_balance as any spend. An open hold is committed as commit does, and a hold committed already answers its commit. Closed to an environment's token in a production environment (403 token_out_of_scope). A payment's wallet share (a hold its payment made) is its payment's: 409 hold_belongs_to_payment.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
In production, use an account or organization identity.
palbase palpay:describe wallet:holds:retake --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->          Read the JSON request from a file or standard input
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase wallet:me`

List my wallet balances

```sh
palbase wallet:me
```

Returns the signed-in customer's live closed-loop wallet balances (available, held, frozen).
Set PALBASE_PUBLISHABLE_KEY and PALBASE_USER_ACCESS_TOKEN for the signed-in customer.
palbase palpay:describe wallet:me --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase wallet:me:spend-token`

Create single-use QR spend token

```sh
palbase wallet:me:spend-token --file <path | ->
```

Mints a short-lived single-use opaque spend token (`pst_...`) the customer presents as a QR code for POS or merchant wallet charges.
Set PALBASE_PUBLISHABLE_KEY and PALBASE_USER_ACCESS_TOKEN for the signed-in customer.
palbase palpay:describe wallet:me:spend-token --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->          Read the JSON request from a file or standard input
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase wallet:me:top-up`

Top up my wallet

```sh
palbase wallet:me:top-up --idempotency-key <string> --file -
```

Creates and initiates a real-money PaymentIntent to top up one of the customer's wallets. The top-up's channel is the project's routing's: a `channel` naming another than routing picks answers `403 channel_choice_forbidden`. In an environment gone live, a top-up through a test or sandbox channel answers `409 channel_mode_mismatch` before its form. Past the buyer's limit of failed payments — by its address, and by the customer — it answers `429 velocity_limit_exceeded`, as a confirmation does, and a card refused here counts toward it. Pay with iyzico requires the signed-in buyer, a fresh payment, an explicit iyzico_pwi approval and an Idempotency-Key. Always use the same key and amounts after an interruption. Check the payment status on return. Authorizing a different method requires a fresh checkout. An unavailable channel only accepts the existing checkout methods.
Set PALBASE_PUBLISHABLE_KEY and PALBASE_USER_ACCESS_TOKEN for the signed-in customer.
palbase palpay:describe wallet:me:top-up --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <->                  Read the private JSON request from standard input only
      --idempotency-key <string>  Required. Unique client-supplied idempotency key (1-255 chars), the user's own: a top-up sent again under it is the payment the first made. One whose answer was lost (503 payment_outcome_unknown, which names the payment as intent_id) is asked of its provider again, and its card is never charged twice.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase wallet:pending:void`

Void pending wallet credits

```sh
palbase wallet:pending:void --file <path | ->
```

Voids unvested pending cashback or referral wallet lots tied to a refunded order or source reference.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe wallet:pending:void --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->          Read the JSON request from a file or standard input
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase wallet:test-balances:close`

Close test balances

```sh
palbase wallet:test-balances:close
```

Closes the wallets' test balances before the environment goes live: each wallet's balance and any debt of test money goes to a closed test account, with a closing line in the ledger, and the answer names what was closed, wallet by wallet. What `reset_test_balances: true` does on a live channel's connect, for a path that has none (the Stripe App, an environment token's link). Asked again, it closes nothing. Refused with `409 already_live` once the environment has gone live, and with `409 test_money_open` — its `open` lists what — while a payment, a hold, a scheduled credit or an owed credit is open. Closed to environment tokens. Where the project's wallets are kept with PalPay, test balances are apart from real ones and stay when real payments open: this empties them, whenever you like.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
This operation requires an account or organization identity. An environment token cannot perform it.
palbase palpay:describe wallet:test-balances:close --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase wallet:transfer`

Transfer wallet balance

```sh
palbase wallet:transfer --idempotency-key <string> --file <path | ->
```

Atomically transfers closed-loop wallet balance between two customers with deadlock-free ordered row locking. Backend secret-key only; requires Idempotency-Key. Where the project's wallets are kept with PalPay, a tester's test money and another customer's real money are never exchanged: `409 different_money`.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe wallet:transfer --json

```text
      --dry-run                   Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>            Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->           Read the JSON request from a file or standard input
      --idempotency-key <string>  Required. Unique client-supplied idempotency key (1-255 chars) ensuring safe retries without duplicate charges, refunds, or ledger movements.
      --request-timeout-ms <ms>   Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase wallet:wallets`

List wallet definitions

```sh
palbase wallet:wallets
```

Lists configured closed-loop wallets for the project.
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe wallet:wallets --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

### `palbase wallet:wallets:put`

Create or update wallet definition

```sh
palbase wallet:wallets:put (--file <path | -> | --key <key> --name <name> --currency <ISO> [--kind fiat|points] [--min <minor units>] [--max <minor units>] [--expires-days <n>] [--inactive])
```

Creates or updates a closed-loop wallet definition (currency, top-up bounds, expiry policy).
Use your Palbase login or a permitted PALBASE_TOKEN for this project.
palbase palpay:describe wallet:wallets:put --json

```text
      --dry-run                  Check input and show the selected project and environment offline, without sending a request or writing a file
      --out <new file>           Write the complete response to a new private file (0600). Sensitive fields are omitted from the terminal
      --file <path | ->          Read the JSON request from a file or standard input
      --key <key>                stable lowercase wallet key (e.g. try, usd, store_credit)
      --name <name>              human-readable wallet display name
      --currency <ISO>           3-letter ISO 4217 currency code (e.g. TRY, USD)
      --kind <fiat|points>       wallet kind (default: fiat)
      --min <minor units>        minimum top-up, in minor units of the currency: digits only, 15000 = 150.00 TRY (default: 100)
      --max <minor units>        maximum top-up, in minor units of the currency: digits only, 15000 = 150.00 TRY (default: 5000000)
      --expires-days <n>         optional default lot expiry in days
      --inactive                 create or mark the wallet inactive
      --request-timeout-ms <ms>  Limit each HTTP request, including the response body (default 60000 ms)
```

## `commerce`

### `palbase commerce:settings:get`

Show the environment's commerce settings (currency, commission, withholding, escrow)

```sh
palbase commerce:settings:get
```

### `palbase commerce:settings:set`

Update the environment's commerce settings from JSON (--file or stdin)

```sh
palbase commerce:settings:set [--file <path>]
```

```text
      --file <path>  JSON file with commerce settings
```

### `palbase commerce:stores`

List the environment's first-party and marketplace seller stores

```sh
palbase commerce:stores
```

### `palbase commerce:stores:create`

Create a first-party or marketplace seller store from JSON (--file or stdin)

```sh
palbase commerce:stores:create [--file <path>]
```

```text
      --file <path>  JSON file with store payload
```

### `palbase commerce:products`

List catalog products (optionally filtered with --q)

```sh
palbase commerce:products [--q <query>]
```

```text
      --q <query>  search query
```

### `palbase commerce:products:quick`

Quick-create a product, default variant, listing, price, and initial stock from JSON

```sh
palbase commerce:products:quick [--file <path>]
```

```text
      --file <path>  JSON file with quick product payload
```

### `palbase commerce:orders`

List parent commerce orders (optionally filtered by --status)

```sh
palbase commerce:orders [--status <status>]
```

```text
      --status <status>  filter by order status
```

### `palbase commerce:orders:get`

Inspect a commerce order including its per-store splits and line items

```sh
palbase commerce:orders:get <order id>
```

### `palbase commerce:store-orders`

List per-seller split store orders

```sh
palbase commerce:store-orders [--store <store id>] [--status <status>]
```

```text
      --store <id>       filter by store UUID
      --status <status>  filter by status
```

### `palbase commerce:returns`

List RMA returns and partial-refund requests

```sh
palbase commerce:returns
```

### `palbase commerce:settlements`

List seller settlement statements

```sh
palbase commerce:settlements
```

### `palbase commerce:settlements:generate`

Generate a deduplicated seller settlement statement from JSON (--file or stdin)

```sh
palbase commerce:settlements:generate [--file <path>]
```

```text
      --file <path>  JSON file with store_id, currency, period_start_at, period_end_at
```

### `palbase commerce:hooks`

List configured blocking commerce extension hooks

```sh
palbase commerce:hooks
```

### `palbase commerce:hooks:set`

Register or rotate a blocking commerce hook endpoint (returns signing secret once)

```sh
palbase commerce:hooks:set [--file <path>]
```

```text
      --file <path>  JSON file with hook_point, url, timeout_ms, fail_mode
```

### `palbase commerce:hooks:delete`

Delete a blocking commerce extension hook

```sh
palbase commerce:hooks:delete <hook id>
```

## `promotions`

### `palbase promotions:rules`

List promotion rules (automatic, code, and referral campaigns)

```sh
palbase promotions:rules [--status <status>]
```

```text
      --status <status>  filter by status
```

### `palbase promotions:rules:create`

Create a promotion rule from JSON (--file or stdin)

```sh
palbase promotions:rules:create [--file <path>]
```

```text
      --file <path>  JSON file with rule definition
```

### `palbase promotions:rules:archive`

Archive a promotion rule

```sh
palbase promotions:rules:archive <rule id>
```

### `palbase promotions:codes:create`

Create a single or referral promo code for a rule

```sh
palbase promotions:codes:create <rule id> [--file <path>]
```

```text
      --file <path>  JSON file with code payload
```

### `palbase promotions:codes:batch`

Generate a batch of single-use promo codes for a rule

```sh
palbase promotions:codes:batch <rule id> [--file <path>]
```

```text
      --file <path>  JSON file with count, prefix, expires_at
```

### `palbase promotions:evaluate`

Dry-run evaluate applicable promotions against a cart JSON payload

```sh
palbase promotions:evaluate [--file <path>]
```

```text
      --file <path>  JSON file with evaluate request
```

### `palbase promotions:redemptions`

List committed and reversed promotion redemptions

```sh
palbase promotions:redemptions
```

## `billing`

### `palbase billing:settings`

The module's settings: how the web's sales are taxed, what test purchases open, a deleted user's subscriptions, the quotas' time zone and the charts' money

```sh
palbase billing:settings
```

Changed with palbase billing:settings:set.

### `palbase billing:settings:set`

Change the module's settings — the ones the flags name, the rest as they are — asked about first on a production environment

```sh
palbase billing:settings:set [--web-tax none|managed] [--sandbox-access everyone|allowlist|nobody] [--sandbox-allowlist <id,…>] [--time-zone <IANA>] [--currency <code>] [--commission standard|small_business] [--web-percent <n>] [--web-fixed <amount>] [--web-fixed-currency <code>] [--app-store-link-percent <n>] [--app-store-link-days <n>]
```

--web-tax managed is Stripe's Managed Payments: Stripe is the merchant of record and works out, collects and files the tax. It is refused while a channel web checkouts go to cannot sell with it — the Stripe App's (connect a restricted key: palbase payments:stripe:grant) or one not Stripe's — and while a web product has no tax code; turn it on in the Stripe Dashboard (Settings › Managed Payments) too.
--sandbox-access is what a store's test purchases open (the App Store's sandbox — App Review and TestFlight buy there — Google Play's test cards, Xcode): everyone, the allowlist alone, or nobody.
The charts' settings (--currency … --app-store-link-days) are those of palbase billing:charts:settings.

```text
      --web-tax <tax>               none or managed
      --sandbox-access <who>        everyone, allowlist or nobody
      --sandbox-allowlist <ids>     the customers, comma-separated, whose test purchases open entitlements under allowlist ("" for none)
      --time-zone <zone>            where the quotas' days and months begin: Europe/Istanbul
      --currency <code>             the reporting currency
      --commission <commission>     standard (30%) or small_business (15%)
      --web-percent <n>             web payment provider share of a payment, in percent (2.9)
      --web-fixed <amount>          web payment provider fixed fee per payment (0.30)
      --web-fixed-currency <code>   currency of the web fixed fee (USD)
      --app-store-link-percent <n>  the App Store's share of a web purchase linked out of the iOS app, in percent
      --app-store-link-days <n>     for how many days after the link a purchase owes it
```

### `palbase billing:catalog:get`

The environment's catalog: its newest revision, the products it sells and what they give

```sh
palbase billing:catalog:get [--out <catalog.json>]
```

--out writes the catalog to a file to edit; catalog:put saves the edit with the revision it was edited from, which is printed.

```text
      --out <catalog.json>  write the catalog (the JSON catalog:put takes) to this file
```

### `palbase billing:catalog:put`

Save a new revision of the whole catalog, on the revision it was edited from; nothing is written to a store

```sh
palbase billing:catalog:put --file <catalog.json> --revision <n>
```

The module checks it first: a catalog that breaks a rule is refused with every problem, and nothing is saved.
Of two people editing at once, the second is told — the catalog moved past the revision they edited — never overwritten.
The stores are brought to it by a plan: palbase billing:catalog:plan.

```text
      --file <catalog.json>  the catalog, as catalog:get --out wrote it ('-' or none: stdin)
      --revision <n>         the revision it was edited from (0 for the first), as catalog:get printed it
```

### `palbase billing:catalog:validate`

Check a catalog without saving it: every problem, with its path and the store whose rule it breaks

```sh
palbase billing:catalog:validate --file <catalog.json>
```

```text
      --file <catalog.json>  the catalog ('-' or none: stdin)
```

### `palbase billing:catalog:plan`

Plan bringing the stores to the catalog's newest revision, store by store, before anything is written

```sh
palbase billing:catalog:plan [<plan id>]
```

A plan is confirmed with its hash (billing:catalog:confirm); the App Store and Google Play parts are written by the stores module once their accounts are connected.
With a plan's id it makes none: it shows that plan, and once confirmed what each store answered — the state of every product written, and a price that changes on a later day.

### `palbase billing:catalog:confirm`

Write a plan to App Store Connect and Google Play through the stores module: it names the hash of the plan that was shown, and is asked about first

```sh
palbase billing:catalog:confirm <plan id> --hash <hash>
```

What it writes is shown, then asked about — in every environment: a product made in App Store Connect or Google Play never goes away. -y confirms without asking.

```text
      --hash <hash>  the hash the plan printed
```

### `palbase billing:catalog:decline`

Decline a plan: its Stripe part is never written

```sh
palbase billing:catalog:decline <plan id>
```

### `palbase billing:catalog:revisions`

Every revision the catalog was saved as, the newest first: who saved it, when, and when a plan of it was written to the stores

```sh
palbase billing:catalog:revisions [--limit <n>] [--cursor <next>]
```

billing:catalog:revision `<n>` reads one; billing:catalog:restore `<n>` puts it back as the next revision.

```text
      --limit <n>      revisions a page (default 50, at most 200)
      --cursor <next>  the next page, as the last one printed it
```

### `palbase billing:catalog:revision`

The catalog as it was saved at a revision

```sh
palbase billing:catalog:revision <revision> [--out <catalog.json>]
```

--out writes that revision's catalog to a file, as catalog:get --out writes the newest.

```text
      --out <catalog.json>  write the revision's catalog to this file
```

### `palbase billing:catalog:restore`

Put an older revision of the catalog back, as its next revision; nothing is written to a store

```sh
palbase billing:catalog:restore <revision>
```

It is saved as an edit is: checked against today's rules, what customers bought kept in it — a revision that breaks one is refused with every problem.
The stores are brought to it by a plan, confirmed: palbase billing:catalog:plan.

### `palbase billing:customers`

Find customers by what a person writing in has: their id, an id their store gave a purchase, or the email they bought with on the web

```sh
palbase billing:customers <query>
```

The query is a customer's id; Apple's original transaction id or any transaction id; a Google order id (GPA.…, a renewal's ..N or not); Stripe's subscription, payment intent, invoice or customer id; or an email address.
An email finds a buyer who had no account at checkout, matched whole (case aside): the address is never kept, an HMAC of it is.

### `palbase billing:customer:get`

What a customer has, whatever store they bought in: entitlements, subscriptions, purchases, credits and limits

```sh
palbase billing:customer:get <customer id>
```

The customer is the user's id; a guest merged into an account answers as the account.

### `palbase billing:customer:history`

What happened to a customer, the newest first: payments, refunds, cancellations, grants, credits, moves — with who did each, and why

```sh
palbase billing:customer:history <customer id> [--limit <n>] [--cursor <next>]
```

Credits spent are the credits' own entries; here are the credits given, taken back, expired and forgiven.

```text
      --limit <n>      events a page (default 50, at most 200)
      --cursor <next>  the next page, as the last one printed it
```

### `palbase billing:customer:grants`

The entitlements given a customer — active, ended and revoked — with each grant's id, reason and who gave it

```sh
palbase billing:customer:grants <customer id>
```

End one: palbase billing:customer:revoke `<customer id>` `<grant id>`.

### `palbase billing:customer:grant`

Give a customer one of the catalog's entitlements, for a while or for life, saying why — a promotion, a support case, a tester

```sh
palbase billing:customer:grant <customer id> <entitlement> --reason <why> [--for 30d | --until <date>]
```

The reason is the record. Without --for or --until the grant is for life. It prints the grant's id: billing:customer:revoke ends it.
A customer not seen before is made; nothing is charged, in any store.

```text
      --reason <why>  why it is given (500 characters at most): the record
      --for <span>    how long: 12h, 30d, 2w
      --until <date>  when it ends (2026-12-31, or a time)
```

### `palbase billing:customer:revoke`

End a granted entitlement now; what the customer bought is not touched

```sh
palbase billing:customer:revoke <customer id> <grant id>
```

The grant's id is the one billing:customer:grant printed. The entitlement stays on while a purchase still gives it.

### `palbase billing:customer:extend`

Move a customer's subscription renewal days later, for free: the App Store's extension, Google Play's deferral, Stripe's next charge moved

```sh
palbase billing:customer:extend <customer id> <subscription id> --days <1-90> --reason customer_satisfaction|service_issue|other [--note <why>]
```

The subscription's id is the one billing:customer:get prints. The App Store extends a paid, active subscription, at most 90 days and twice a year.
The store is asked again after: the new expiry is printed, and the customer's history keeps it with who did it.

```text
      --days <n>      how many days (1 to 90)
      --reason <why>  customer_satisfaction, service_issue or other: as the App Store asks it
      --note <why>    what support writes of it (500 characters at most): the record
```

### `palbase billing:customer:refund`

Refund a customer's subscription — its latest payment, or what is left of its period — and end it now: Google Play and Stripe

```sh
palbase billing:customer:refund <customer id> <subscription id> --mode full|prorated [--note <why>]
```

The customer's access ends as it answers. The App Store decides its own refunds: the customer asks Apple, which asks the app what they used — Palbase answers it when they consented in the app.

```text
      --mode <kind>  full: the latest payment; prorated: what is left of its period
      --note <why>   what support writes of it (500 characters at most): the record
```

### `palbase billing:customer:cancel`

Turn a customer's subscription renewal off: it ends at its period's end, the customer keeping what they paid for — Google Play and Stripe

```sh
palbase billing:customer:cancel <customer id> <subscription id> [--note <why>]
```

An App Store subscription's renewal is the customer's to turn off (Settings › Apple ID › Subscriptions).

```text
      --note <why>  what support writes of it (500 characters at most): the record
```

### `palbase billing:customer:credits`

A customer's credit entries, the newest first: given, spent, taken back, expired, forgiven — with who did each, and why

```sh
palbase billing:customer:credits <customer id> [--credits <key>] [--limit <n>] [--cursor <next>]
```

```text
      --credits <key>  one of the catalog's credits alone
      --limit <n>      entries a page (default 50, at most 200)
      --cursor <next>  the next page, as the last one printed it
```

### `palbase billing:customer:credits:give`

Give a customer credits, saying why — a support case, a promotion — for a while or until spent

```sh
palbase billing:customer:credits:give <customer id> <credits> <amount> --reason <why> [--source support|promotion] [--for 30d | --until <date>]
```

What they owe is paid first from what is given. Nothing is charged, in any store.

```text
      --reason <why>   why they are given (500 characters at most): the record
      --source <kind>  support (the default) or promotion
      --for <span>     how long they last: 12h, 30d, 2w
      --until <date>   when they expire (2026-12-31, or a time)
```

### `palbase billing:customer:credits:forgive`

Forgive what a customer owes of a credit — all of it, or an amount — saying why

```sh
palbase billing:customer:credits:forgive <customer id> <credits> --reason <why> [--amount <n>]
```

```text
      --reason <why>  why it is forgiven (500 characters at most): the record
      --amount <n>    how much of it (default: all they owe)
```

### `palbase billing:customer:limit:set`

Set a customer's own maximum of a limit — above or below the catalog's — saying why, for a while or until cleared

```sh
palbase billing:customer:limit:set <customer id> <limit> <max> --reason <why> [--for 30d | --until <date>]
```

```text
      --reason <why>  why (500 characters at most): the record
      --for <span>    how long: 12h, 30d, 2w
      --until <date>  when it ends (2026-12-31, or a time)
```

### `palbase billing:customer:limit:clear`

Clear a customer's own maximum of a limit: the catalog's counts again

```sh
palbase billing:customer:limit:clear <customer id> <limit>
```

### `palbase billing:customer:limit:give`

Give a customer more of a limit for its current period, saying why — a gift on top of their maximum

```sh
palbase billing:customer:limit:give <customer id> <limit> <amount> --reason <why> [--source support|promotion]
```

```text
      --reason <why>   why it is given (500 characters at most): the record
      --source <kind>  support (the default) or promotion
```

### `palbase billing:storekit`

An Xcode StoreKit configuration of the environment's iOS products, under palbase/: a build Xcode runs buys them with no App Store

```sh
palbase billing:storekit [--app <app>] [--out <palbase/….storekit>] [--storefront <code>]
```

Each plan is the App Store product its store id names, with its text in every language the catalog has and its price; a subscription is in its group, at its tier's level, with its introductory offer and the catalog's offers on it as promotional offers (a grant has no store).
Prices are in the storefront's currency: the catalog's price, or the amount set by hand in that currency. The storefront is --storefront, else the one the file has, else the one the catalog's currency is the App Store's own price in (USD: USA, EUR: Germany, TRY: Turkey …), else USA.
Made again, the file is made whole from the catalog — the same catalog, the same file — keeping the test settings Xcode's Editor menu wrote in it. Nothing outside palbase/ is written: Xcode is pointed at the file in the scheme.

```text
      --app <app>                 the iOS app it is for (default: the one this checkout syncs, or the project's only one)
      --out <palbase/….storekit>  where under palbase/ (default: palbase/environments/<env>/<app>.storekit)
      --storefront <code>         the App Store storefront prices are in, by its three letters (USA, DEU, TUR, GBR, JPN …)
```

### `palbase billing:apple`

The environment's App Store connection: the In-App Purchase key, where the App Store reports, whether Xcode's purchases are taken

```sh
palbase billing:apple
```

### `palbase billing:apple:test`

Ask Apple for a TEST notification to the environment's address again, and say what came of it

```sh
palbase billing:apple:test
```

The App Store is asked to send its TEST notification (sandbox) to the address the stores module bound — the In-App Purchase key connected is used, no .p8 is needed. One asked for when the address was bound that never arrived is asked for again.
It waits up to a minute for Apple to try, then says whether it arrived or, when it did not, what Apple says of its send: each attempt and why it failed (TLS, a timeout, an error status…). palbase billing:doctor says the same later.
It exits 1 while the TEST has not arrived.

### `palbase billing:apple:connect`

Connect an In-App Purchase key for an iOS app: it goes from this computer straight to the environment, never through Studio

```sh
palbase billing:apple:connect --key-file <SubscriptionKey_KEYID.p8> [--key-id <KEYID>] [--issuer-id <issuer id>] [--app <app>] | --print-link
```

App Store Connect → Users and Access → Integrations → In-App Purchase makes the key (`SubscriptionKey_<KEYID>.p8`) and shows the Issuer ID — the team's, the same as its App Store Connect API keys': left out, the one stores:apple connected is taken.
The environment verifies the app's purchases and reads its subscriptions with it, and has the stores module point the App Store's notifications at the environment.
Studio is asked for a one-time grant alone; the key is posted with it to the environment's own address. --print-link prints a link that takes the key in a browser instead.

```text
      --key-file <SubscriptionKey_KEYID.p8>  the .p8 file Apple gave when the key was made
      --key-id <KEYID>                       the key's id (default: from the file's name)
      --issuer-id <issuer id>                the team's issuer id (default: the connected App Store Connect key's)
      --app <app>                            the iOS app (default: the one this checkout syncs, or the project's only one)
      --print-link                           only print a link that takes the key in a browser (valid 30 minutes, once)
```

### `palbase billing:apple:disconnect`

Forget the environment's In-App Purchase key: the App Store's purchases and notifications are refused from then on (what was bought stays)

```sh
palbase billing:apple:disconnect
```

### `palbase billing:apple:xcode-certificate`

Take the purchases Xcode's StoreKit Testing signs with this certificate, as test purchases — never on production; --remove stops

```sh
palbase billing:apple:xcode-certificate <certificate.cer> | --remove
```

Xcode saves the certificate: select the .storekit file (palbase billing:storekit makes it), then Editor › Save Public Certificate.
From then on what the app reports signed with it — Xcode's own purchases, on a developer's Mac — is a test purchase of the environment, with or without an In-App Purchase key; nothing of it is asked of Apple. Set again, it replaces the one before.
The production environment takes only what the App Store signed: it is refused there.

```text
      --remove  stop taking Xcode's purchases (those taken stay)
```

### `palbase billing:google`

The environment's Google Play purchases: the app they are made in, the topic its Play Console names, whether Play's test notification arrived

```sh
palbase billing:google
```

### `palbase billing:google:connect`

Sell on Google Play in one of the project's Android apps: Palbase makes the app's notifications topic and has it pushed to this environment

```sh
palbase billing:google:connect [--app <app>]
```

The project's Play connection (palbase stores:google:connect) is the account Palbase reads and acknowledges the app's purchases as: its Play Console invites it with View financial data and Manage orders and subscriptions.
Then, in Play Console: Monetize with Play › Monetization setup › Real-time developer notifications, the topic this prints, Save, and Send test notification — palbase billing:google says when it arrived.

```text
      --app <app>  the Android app (default: the one this checkout syncs, or the project's only one)
```

### `palbase billing:google:disconnect`

Stop taking the environment's Google Play purchases: Play's notifications stop reaching it, and the app's reports are refused (what was bought stays)

```sh
palbase billing:google:disconnect
```

### `palbase billing:doctor`

Whether the environment sells where its catalog sells — the App Store (App Store Connect and billing) and the web (its payment channels, tax, events) — check by check, with the fix of each that fails

```sh
palbase billing:doctor [--app <app>]
```

The App Store: Apple is asked now — the keys, the agreements, the app's App Store Connect record, where the App Store reports, the sandbox testers, each product's state, the catalog's last confirmation; and whether Xcode's purchases are taken. A catalog that sells nothing there is told so, and none of it counts.
The web: each payment channel web checkouts go to is asked at its provider now (a call that changes nothing) — whether it takes its key, and whether the key may do what checkout and the customer portal need; web_tax against those channels (Managed Payments works on a Stripe channel connected with a restricted key, not through the Stripe App); with web_tax managed, each web product's tax code; Stripe's events' endpoint and when the last came. A catalog that sells nothing on the web is told so.
It exits 1 while a check that is not informational fails: run it again until every line is ✓.

```text
      --app <app>  the iOS app (default: the environment's one linked app)
```

### `palbase billing:paywalls`

The environment's paywalls: each one's draft revision, the version published, and the placements that show it

```sh
palbase billing:paywalls
```

A paywall is a JSON definition: billing:paywalls:get writes one to a file, billing:paywalls:put saves the edit as its draft, billing:paywalls:publish makes the draft what the apps draw.
An app sees a paywall once it is published and a placement shows it.
How a definition is written — every component and field, and three to start from: palbase billing:paywalls:guide

### `palbase billing:paywalls:get`

Write a paywall's draft — or a version published — to a file to edit, with the revision it is at

```sh
palbase billing:paywalls:get <name|id> [--out <palbase/paywalls/name.json>] [--version <n>]
```

The file is the definition alone, as billing:paywalls:put takes it, under palbase/paywalls/. Its first line names its JSON Schema, written beside it (palbase/paywalls/paywall.schema.json), so an editor checks the file as it is edited.
The revision printed is the one an edit is saved on: billing:paywalls:put --revision.

```text
      --out <file>   where under palbase/ (default: palbase/paywalls/<name>.json)
      --version <n>  a published version instead of the draft
```

### `palbase billing:paywalls:validate`

Check a paywall definition as publishing it would, without saving it: every problem, by its path

```sh
palbase billing:paywalls:validate --file <paywall.json>
```

Every rule of the schema is checked, and every package against the environment's catalog as it is. A warning (what App Review expects of a paywall, say) does not stop a save or a publish.
It exits 1 while a problem that is not a warning is left; --json prints { valid, problems } either way.

```text
      --file <paywall.json>  the definition ('-' or none: stdin)
```

### `palbase billing:paywalls:put`

Save a definition as a paywall's draft, on the revision it was edited from — or make the paywall, at revision 0; --publish publishes it too

```sh
palbase billing:paywalls:put <name|id> --file <paywall.json> --revision <n> [--publish]
```

The module checks it first: a definition that breaks a rule is refused with every problem, and nothing is saved.
Of two people editing at once, the second is told — the draft moved past the revision they edited — never overwritten.
What the apps draw changes only when the draft is published (--publish, or billing:paywalls:publish). A new paywall takes the name its definition gives.
How a definition is written: palbase billing:paywalls:guide

```text
      --file <paywall.json>  the definition, as billing:paywalls:get wrote it ('-' or none: stdin)
      --revision <n>         the draft revision it was edited from, as billing:paywalls:get printed it (0 makes a new paywall)
      --publish              publish the saved draft as the next version
```

### `palbase billing:paywalls:publish`

Publish a paywall's draft as its next version: what the apps asking for a placement that shows it draw from then on

```sh
palbase billing:paywalls:publish <name|id> [--revision <n>]
```

It is checked as the apps will get it: every package must be sold by the catalog, every asset still what was registered.
--revision names the draft revision that was looked at: a draft saved since is not published in its place. Without it, the draft as it is now is published.
A draft the same as the newest version publishes nothing new.

```text
      --revision <n>  the draft revision looked at (default: the draft as it is now)
```

### `palbase billing:paywalls:delete`

Delete a paywall and its versions; one a placement or a running experiment shows is not deleted

```sh
palbase billing:paywalls:delete <name|id>
```

### `palbase billing:paywalls:schema`

The JSON Schema of a paywall definition: every component, its fields and their bounds, for an editor or an agent to check a file against

```sh
palbase billing:paywalls:schema [--out <palbase/paywalls/paywall.schema.json>]
```

It is the module's contract, as the CLI was built with it: a file that passes may still be refused for what only the module knows (the catalog's packages, the project's assets) — billing:paywalls:validate asks it.
billing:paywalls:get writes it too, and names it on the first line of each file ("$schema").

```text
      --out <file>  where under palbase/ (default: palbase/paywalls/paywall.schema.json); --json prints it instead
```

### `palbase billing:paywalls:guide`

How a paywall definition is written by hand — for an agent or a person: the flow, every component and field in the contract's words, three definitions to start from

```sh
palbase billing:paywalls:guide [--out <palbase/paywalls/GUIDE.txt>]
```

It is made from the definition's JSON Schema the CLI carries (billing:paywalls:schema), so it says what this version of the CLI checks.

```text
      --out <file>  write it to a file under palbase/ instead of printing it
```

### `palbase billing:paywalls:assets`

The project's paywall assets: the images, videos, fonts and HTML blocks a definition names `asset:<id>`

```sh
palbase billing:paywalls:assets
```

### `palbase billing:paywalls:assets:upload`

Upload a file to the project's storage and register it for paywalls: it answers the `asset:<id>` a definition names

```sh
palbase billing:paywalls:assets:upload <file> [--kind image|video|font|html]
```

The file goes to the project's public bucket paywall-assets (made when there is none; a private one is left as it is, and refuses). The module then reads it there, says what it is by its bytes, and keeps their SHA-256: an app draws what it downloads only when it is that.
An image is PNG, JPEG or WebP, at most 2 MiB; a video MP4 or MOV, 50 MiB; a font TTF, OTF or WOFF2, 5 MiB; an HTML block a zip with index.html at its root, 5 MiB.

```text
      --kind <kind>  what the file is meant to be: one whose bytes are another kind is refused
```

### `palbase billing:paywalls:assets:delete`

Forget a paywall asset no paywall names, and remove its file from the project's storage

```sh
palbase billing:paywalls:assets:delete <asset:id|id>
```

### `palbase billing:paywalls:preview`

A picture of a paywall as an app draws it — the SDK's own renderer, in a headless browser — to look at before it is saved

```sh
palbase billing:paywalls:preview <name|id> | --file <paywall.json> [--platform ios|android|web|macos] [--appearance light|dark] [--locale <tag>] [--text-size default|largest] [--package <key>] [--state tab=<id>,switch=on|off,sheet=<id>] [--full] [--all] [--out <png>] [--html <file>]
```

It draws the file being edited (--file), or a paywall's draft by its name. The picture is the platform's screen: its status bar and home indicator kept clear, as on a phone. --full draws the whole paywall instead: the part that scrolls in full, the header and the footer once.
Prices are the environment's catalog's, as the platform sells each package; a package it does not sell there is drawn at a sample price, and named. The project's assets are downloaded and drawn when their bytes are the ones registered.
It needs Chrome, Chromium, Edge or Brave (PALBASE_BROWSER names another; PALBASE_BROWSER_ARGS adds to its arguments, as --no-sandbox in a container that has no sandbox for it). Without one the page is written as HTML to open, and it exits 3; when the browser or the renderer cannot draw it, 4.
--all draws every platform in both appearances at both text sizes into one folder (`palbase/paywalls/.preview/<name>/`). --html writes the page alone, to open in a browser. billing:paywalls:check measures what is drawn and lists what is wrong.

```text
      --file <paywall.json>      the definition to draw ('-': stdin)
      --locale <tag>             the reader's language (default: the definition's default_locale)
      --package <product.plan>   the package selected
      --state <k=v,…>            tab=<id> (every tabs component on it), switch=on|off, sheet=<id> (open)
      --width <px>               the screen's width in CSS pixels (default: the platform's)
      --height <px>              the screen's height (default: the platform's)
      --platform <platform>      ios (default), android or web: the screen and the platform's rules
      --appearance <appearance>  light (default) or dark
      --text-size <size>         default, or largest: every text at the largest size a reader sets
      --full                     the whole paywall, as tall as it is, not the screen alone
      --all                      every platform × appearance × text size, into one folder
      --out <file>               the PNG under palbase/ (default: palbase/paywalls/.preview/<name>-<platform>-<appearance>.png); with --all, the folder
      --html <file>              write the page alone, as HTML under palbase/, to open in a browser
```

### `palbase billing:paywalls:check`

Measure a paywall as an app draws it, on every screen, and list what is wrong — code — where — what — exiting 1 while anything is

```sh
palbase billing:paywalls:check <name|id> | --file <paywall.json> [--platform …] [--appearance …] [--text-size …] [--locale <tag>] [--package <key>] [--state …]
```

It draws the paywall with the SDK's own renderer in a headless browser — every platform, light and dark, at the default and the largest text size, unless a flag names one — and measures what shows:
overflow_x: wider than the screen · text_cut: a text cut off · word_broken: a word (a price) broken across lines · purchase_hidden: no purchase button on the screen as it opens · covered_by_footer: an interactive part still under the fixed footer with the paywall scrolled to its end · large_gap: an empty band over 12% of the screen · contrast: text under WCAG's 4.5:1 (3:1 large) · selection_contrast: the selected package or tab under 3:1 from the others · small_target: a target under 44×44 on a phone, 24×24 on the web (a switch, a link inside a sentence and a carousel's dots aside) · image_missing: an image that did not load · repeated_text: the same words twice in one package.
Each names the component by its path in the definition (root.children[2]) and the words it shows. A text over a picture or a gradient is said apart, as not measured (unmeasured_contrast): a note, not a problem.
--json prints { problems: [{ code, where, message, screens }], notes: [ … ], screens }.
It exits 0 when nothing is wrong, 1 when something is (and on a refusal: --json then prints { error } instead), 3 without a browser, 4 when the browser or the renderer could not draw the paywall.

```text
      --file <paywall.json>      the definition to draw ('-': stdin)
      --locale <tag>             the reader's language (default: the definition's default_locale)
      --package <product.plan>   the package selected
      --state <k=v,…>            tab=<id> (every tabs component on it), switch=on|off, sheet=<id> (open)
      --width <px>               the screen's width in CSS pixels (default: the platform's)
      --height <px>              the screen's height (default: the platform's)
      --platform <platform>      ios, android, web or macos alone (default: all four)
      --appearance <appearance>  light or dark alone (default: both)
      --text-size <size>         default or largest alone (default: both)
```

### `palbase billing:paywalls:templates`

The module's designed paywalls to start from: each one's key, what it looks like, and the packages it sells

```sh
palbase billing:paywalls:templates
```

palbase billing:paywalls:new `<name>` --template `<key>` writes one to a file, selling the catalog's own packages.

### `palbase billing:paywalls:new`

Write a new paywall's definition to a file from one of the module's templates, selling the catalog's own packages, its pictures uploaded to the project

```sh
palbase billing:paywalls:new <name> --template <key> [--package <template package>=<product.plan> …] [--out <palbase/paywalls/name.json>]
```

A template sells pro.monthly, pro.yearly, family.monthly, family.yearly and lifetime.once: each is renamed to the catalog's package that stands for it — the same one when the catalog sells it, else a plan of the same period. One that nothing stands for is said, and stays: --package `pro.yearly=<product>.<plan>` names it.
A template's pictures are uploaded to the project's public bucket paywall-assets (made when there is none; a private one is left as it is, and nothing is written) and registered; the definition names the project's assets in their place.
Nothing is saved to the environment but those assets: the file is edited, checked and looked at (billing:paywalls:validate, :preview, :check), then saved with billing:paywalls:put `<name>` --file `<file>` --revision 0.

```text
      --template <key>     the template, as billing:paywalls:templates lists them
      --package <from=to>  a template's package and the catalog's that stands for it (repeat it, or a comma list)
      --out <file>         where under palbase/ (default: palbase/paywalls/<name>.json)
```

### `palbase billing:placements`

The environment's placements: each one's default paywall, its rules and the experiment running on it

```sh
palbase billing:placements
```

An app asks for a placement by its key (pb.billing.paywall("onboarding")): an experiment running for everyone there decides first, then the first of its rules that holds for the viewer, then its default paywall.

### `palbase billing:placements:set`

Give a placement its default paywall — what it shows whoever none of its rules holds for — making the placement when it is new

```sh
palbase billing:placements:set <placement> --paywall <name|id>
```

The apps asking for it get the paywall's newest version they can draw; a paywall never published is nothing yet: they draw their own until it is.

```text
      --paywall <name|id>  the paywall it shows
```

### `palbase billing:placements:delete`

Forget a placement and its rules: the apps that ask for it draw their own paywall

```sh
palbase billing:placements:delete <placement>
```

### `palbase billing:placements:rules:get`

A placement's rules, in the order they are read — each with its conditions, schedule and target — and their revision

```sh
palbase billing:placements:rules:get <placement> [--out <palbase/….json>]
```

--out writes them to a file to edit ({ "rules": [ … ] }); rules:put saves the edit on the revision printed.

```text
      --out <file>  write the rules to this file, under palbase/
```

### `palbase billing:placements:rules:put`

Replace a placement's rules — all of them, in the order they are to be read — on the revision they were edited from

```sh
palbase billing:placements:rules:put <placement> --file <rules.json> --revision <n>
```

The first rule in effect whose conditions all hold for a viewer shows its target: a published paywall, or the variant of the experiment running on the placement for the rules. At most 50 rules of at most 10 conditions.
A condition reads country, platform, app, app_version, sdk_version, locale, entitlement, first_seen_days or an attribute the app sends; billing:placements:preview tries rules against a viewer before they are saved (--rules).
Of two people editing at once, the second is told — the rules moved past the revision they edited — never overwritten.

```text
      --file <rules.json>  the rules, as rules:get --out wrote them ('-' or none: stdin)
      --revision <n>       the revision they were edited from, as rules:get printed it
```

### `palbase billing:placements:preview`

What a placement shows a viewer, and why: the experiment, the rule that decided — every rule, condition by condition — or the default

```sh
palbase billing:placements:preview <placement> [--platform ios|android|web|macos] [--country TR] [--app-version 2.1.0] [--sdk palbase-swift@0.2.0] [--locale tr-TR] [--attr key=value …] [--user <id>] [--rules <file>] [--at <RFC3339>]
```

The viewer is what its app would send. With --user, the user's entitlements and the days since they were first seen are the project's; the user (else an installation) is who an experiment's variant is drawn for.
--rules tries rules not yet saved (a rules:put file) instead of the saved ones; --at, a moment (a scheduled rule's start). Nothing is counted or changed.

```text
      --platform <platform>    ios, android, web or macos
      --country <code>         the store's country: ISO 3166-1, two or three letters
      --app-version <version>  the app's version
      --sdk <name@version>     the SDK the app draws with (palbase-swift@0.2.0)
      --locale <tag>           the viewer's language (BCP 47)
      --attr <key=value>       what the app says of the viewer (repeat it, or a comma list)
      --user <id>              the signed-in user
      --rules <file>           rules to try instead of the saved ones
      --at <RFC 3339>          the moment (default: now)
```

### `palbase billing:placements:results`

What each of a placement's rules showed and what its viewers did — exposures, viewers, purchases, conversion, revenue — beside the rules since removed, an experiment's variants and the default

```sh
palbase billing:placements:results <placement> [--days <n>] [--window-days <n>] [--sandbox]
```

What was shown in the last days (30 unless said, at most 90). The rules come in the order they are read, then the rules the placement no longer has, the variants of an experiment for everyone there, its default.
A purchase counts once, for what its buyer saw first at the placement, within the window after seeing it (7 days unless said): the purchases the stores confirmed, never what an app reports. Revenue is what was paid to date, renewals in, refunds out.

```text
      --days <n>         the days of what was shown the results look back over, 1 to 90 (default 30)
      --window-days <n>  the days after first seeing what was shown a purchase counts for it, 1 to 90 (default 7)
      --sandbox          count the stores' test purchases too
```

### `palbase billing:placements:attributes`

The attribute keys the environment's apps sent with a placement's paywall, as they said them — suggestions for attribute conditions, the most used first, each with its JSON type and the hours it was seen in

```sh
palbase billing:placements:attributes
```

An app sends what it says of the viewer as attributes (pb.billing.paywall(placement, { attributes })); the keys are kept, never the values. They are what apps said, unverified — anyone with the publishable key can send one —: a help to write rules, not a list of what the app defines.
A key is seen again at most once an hour, and counted in one more hour as often. At most 200 are kept: past them a new key takes the place of the key seen longest ago once that one was last seen over a day ago, so keys sent once age out.

### `palbase billing:experiments`

The environment's paywall experiments: the placement each runs on, its variants and their shares, and how it ended

```sh
palbase billing:experiments [--placement <placement>]
```

```text
      --placement <placement>  one placement's alone
```

### `palbase billing:experiments:start`

Start an experiment on a placement: each viewer is shown one of 2 to 4 published paywalls, by weight, the same one every time

```sh
palbase billing:experiments:start <placement> --variants <paywall>=<weight>,<paywall>=<weight>[,…] [--audience placement|rules] [--name <name>]
```

audience placement (the default): everyone at the placement, decided before its rules; the placement is made when new and keeps its default for when the experiment ends.
audience rules: only the viewers the placement's rules send to it — a rule's target names the experiment (billing:placements:rules:put).
The first variant is what a stop keeps. One experiment runs on a placement at a time; each variant's paywall must be published.

```text
      --variants <paywall=weight,…>  the paywalls (name or id) and their weights; key:paywall=weight names a key (else a, b, c, d)
      --audience <audience>          placement (default) or rules
      --name <name>                  the experiment's name (default: the placement and its paywalls)
```

### `palbase billing:experiments:stop`

Stop a running experiment, at once: what it showed becomes its first variant's paywall; its results stay

```sh
palbase billing:experiments:stop <id|name>
```

### `palbase billing:experiments:winner`

End a running experiment with its winner: the winner's paywall becomes the placement's default — or, with --as-rule, a rule shows it to everyone

```sh
palbase billing:experiments:winner <id|name> --variant <key> [--as-rule]
```

For an experiment for everyone at the placement, --as-rule rolls the winner out as a live rule at the top of its rules (to narrow later) and leaves the default as it is. For one for the rules, the rules that targeted it show the winner's paywall.
billing:experiments:results says which variant leads and whether calling it is sound yet.

```text
      --variant <key>  the winning variant's key
      --as-rule        roll the winner out as a rule for everyone, at the top of the placement's rules
```

### `palbase billing:experiments:results`

What each variant's viewers did — exposures, viewers, purchases, conversion, revenue — each one's chance to convert best, and whether calling the leader is sound

```sh
palbase billing:experiments:results <id|name> [--window-days <n>] [--sandbox]
```

A purchase counts for the first variant its buyer saw, within the window after seeing it (7 days unless said): the purchases the stores confirmed, never what an app reports. Revenue is what was paid to date, renewals in, refunds out.
The chance to win is Bayesian (each variant's rate a Beta distribution): how likely each one is best. The leader is called soundly once every variant has been seen enough and its chance is high enough; until then the reasons are said.

```text
      --window-days <n>  the days after first seeing a variant a purchase counts for it, 1 to 90 (default 7)
      --sandbox          count the stores' test purchases too
```

### `palbase billing:charts`

The purchase charts, each with its definition: what it counts, over which period, and how refunds, product changes, resubscriptions and test purchases count

```sh
palbase billing:charts
```

A chart is read with billing:charts:get `<chart>`; the figures of now with billing:charts:overview.

### `palbase billing:charts:overview`

The project's figures at a glance: MRR, active subscriptions and trials now; revenue, new customers and active customers over the last 28 days

```sh
palbase billing:charts:overview [--revenue-type gross|net_of_taxes|proceeds] [--currency <code>] [--sandbox]
```

```text
      --revenue-type <type>  gross (default), net_of_taxes or proceeds
      --currency <code>      the currency to report money in (default: the reporting currency)
      --sandbox              count the stores' test purchases too
```

### `palbase billing:charts:get`

One purchase chart, period by period — a table of its periods and segments, or the module's CSV

```sh
palbase billing:charts:get <chart> [--from <YYYY-MM-DD>] [--to <YYYY-MM-DD>] [--resolution day|week|month] [--segment <dimension>] [--filter <dimension:value>]… [--revenue-type <type>] [--currency <code>] [--window-days <n>] [--cohort new_customers|new_paying_customers] [--sandbox] [--csv [--out <palbase/….csv>]]
```

Days are UTC; from and to are both included, at most two years apart (by default the last 30 days, 12 weeks or 12 months). A period marked `*` is not over: its value may still change.
Money is in the reporting currency (billing:charts:settings) at the European Central Bank's rate of the day it was paid; proceeds take off the store's commission and Stripe's fee, which the ledger does not hold: they are estimated, and so are taxes a store did not state.
--csv prints the module's CSV (a row a segment and period) — on the terminal its control characters escaped —; with --out it is written to that file, under palbase/. A cell that would start a spreadsheet formula (=, +, -, @) begins with a quote.

```text
      --from <YYYY-MM-DD>         the first day
      --to <YYYY-MM-DD>           the last day, included (default today)
      --resolution <resolution>   day (default), week or month
      --segment <dimension>       split by a dimension (billing:charts lists them)
      --filter <dimension:value>  keep only this value, one each --filter: --filter store:app_store --filter country:TR
      --revenue-type <type>       gross (default), net_of_taxes or proceeds
      --currency <code>           the currency to report money in (default: the reporting currency)
      --window-days <n>           the conversion window or customer lifetime, in days from a customer's first day, 0 to 730 (default: to now)
      --cohort <cohort>           the cohort explorer's cohorts: new_customers (default) or new_paying_customers
      --sandbox                   count the stores' test purchases too
      --csv                       the module's CSV instead of a table
      --out <file>                with --csv, write it to this file, under palbase/
```

### `palbase billing:charts:settings`

The charts' settings — the reporting currency, the stores' commission, web payment processing fee and the App Store's fee on web purchases linked out of the app — read, or changed with the flags given

```sh
palbase billing:charts:settings [--currency <code>] [--commission standard|small_business] [--web-percent <n>] [--web-fixed <amount>] [--web-fixed-currency <code>] [--app-store-link-percent <n>] [--app-store-link-days <n>]
```

Every amount is converted to the reporting currency at the European Central Bank's rate of the day it was paid; the ledger keeps what was paid as it was paid, so a change redraws every chart from its first day.
The commission is what proceeds take off App Store and Google Play payments: standard (30%; 15% of a subscription's renewals after its first paid year in the App Store, and of every Google Play subscription) or small_business (15%). Web fee — its share and fixed part — is taken off web payments; the ledger does not hold it, so proceeds are estimated.
The App Store's link fee is what Apple takes of a web purchase bought through a link out of the iOS app in its United States storefront, within the days after the link: nothing today (App Review Guideline 3.1.1(a)), set here once Apple charges one.

```text
      --currency <code>             the reporting currency, one the European Central Bank published a rate for in the last ten days
      --commission <commission>     standard (30%) or small_business (15%)
      --web-percent <n>             web payment provider share of a payment, in percent (2.9)
      --web-fixed <amount>          web payment provider fixed fee per payment (0.30)
      --web-fixed-currency <code>   currency of the web fixed fee (USD)
      --app-store-link-percent <n>  the App Store's share of a web purchase linked out of the iOS app, in percent (0)
      --app-store-link-days <n>     for how many days after the link a purchase owes it (7)
```

## `campaigns`

### `palbase campaigns:create`

Create a draft or scheduled multi-channel broadcast from JSON (--file or stdin)

```sh
palbase campaigns:create [--file <path>]
```

```text
      --file <path>  JSON file with broadcast payload
```

### `palbase campaigns:start`

Start dispatching a broadcast campaign to its target audience

```sh
palbase campaigns:start <broadcast id>
```

### `palbase campaigns:pause`

Pause a running broadcast campaign

```sh
palbase campaigns:pause <broadcast id>
```

### `palbase campaigns:cancel`

Cancel a broadcast campaign and cancel queued notify batches

```sh
palbase campaigns:cancel <broadcast id>
```

### `palbase campaigns:stats`

Show delivery, holdout lift, and variant conversion stats for a broadcast

```sh
palbase campaigns:stats <broadcast id>
```

### `palbase campaigns:onsite`

List the environment's on-site and in-app campaigns

```sh
palbase campaigns:onsite
```

### `palbase campaigns:onsite:create`

Create an on-site / in-app campaign from JSON (--file or stdin)

```sh
palbase campaigns:onsite:create [--file <path>]
```

```text
      --file <path>  JSON file with on-site campaign payload
```

### `palbase campaigns:links`

List the environment's allowlist-validated tracking links

```sh
palbase campaigns:links
```

### `palbase campaigns:links:create`

Create an allowlist-validated tracking link from JSON (--file or stdin)

```sh
palbase campaigns:links:create [--file <path>]
```

```text
      --file <path>  JSON file with tracking link payload
```

## `ads`

### `palbase ads:create`

Make a placement: a spot of the app where an ad shows

```sh
palbase ads:create <name> --format banner|interstitial|rewarded
```

Your app asks for the ad by the name, which does not change: pb.ads.show("extra_minutes").
A rewarded ad gives a PalPay credit (--credit voice --amount 5) or something of your app's own (--reward "1 hint").
Until live ads are on in an app (palbase ads:live:on), every ad there is a test ad.

```text
      --format <format>  banner, interstitial or rewarded
      --refresh <span>   a banner: how often the next ad comes (30s to 10m; 30s unless given)
      --apart <span>     an interstitial: the least time between two ads one person sees (30s to 1d; 1m unless given)
      --per-day <n>      a rewarded ad: how many one person sees a day (1 to 100; 10 unless given)
      --credit <key>     a rewarded ad: the PalPay credit it gives, by the catalog's key
      --amount <n>       with --credit: how much of it an ad gives
      --reward <text>    a rewarded ad: what your own app gives, as the person reads it ("1 hint")
```

### `palbase ads:change`

Change how often a placement shows ads, or what it gives

```sh
palbase ads:change <name>
```

```text
      --refresh <span>  a banner: how often the next ad comes (30s to 10m; 30s unless given)
      --apart <span>    an interstitial: the least time between two ads one person sees (30s to 1d; 1m unless given)
      --per-day <n>     a rewarded ad: how many one person sees a day (1 to 100; 10 unless given)
      --credit <key>    a rewarded ad: the PalPay credit it gives, by the catalog's key
      --amount <n>      with --credit: how much of it an ad gives
      --reward <text>   a rewarded ad: what your own app gives, as the person reads it ("1 hint")
```

### `palbase ads:pause`

Show no ads at a placement for now

```sh
palbase ads:pause <name>
```

Every placement at once: palbase ads:settings:set show_ads=false

### `palbase ads:resume`

Show ads at a paused placement again

```sh
palbase ads:resume <name>
```

### `palbase ads:delete`

Delete a placement and its counts; the rewards it gave stay

```sh
palbase ads:delete <name>
```

### `palbase ads:settings:get`

Whether the environment shows ads, and who sees none

```sh
palbase ads:settings:get
```

### `palbase ads:settings:set`

Pause every ad, or say who sees none: key=value

```sh
palbase ads:settings:set <key=value>…
```

show_ads=false pauses every ad.
hide_from_subscribers=true shows none to who has an entitlement in PalPay; entitlements='["pro"]' says which ones, [] is any.

### `palbase ads:rewards`

The rewards people were given for watching ads, the newest first

```sh
palbase ads:rewards [--user <id>] [--state waiting|given|refused]
```

```text
      --user <id>        one person's alone
      --state <state>    waiting (PalPay has not answered yet), given or refused
      --limit <n>        how many (1 to 100; 50 unless given)
      --cursor <cursor>  the page after another's next_cursor
```

### `palbase ads:setup`

Name Palbase's ad networks in the iPhone app's Info.plist

```sh
palbase ads:setup [folder or Info.plist]
```

Run it once in the app's folder, and again when Studio says a network was added: Apple tells an advertiser of an install only for the networks the app names.
It adds what is missing under SKAdNetworkItems and AdNetworkIdentifiers and changes nothing else. A project with no Info.plist gets one, and an Expo app's are named in its app.json, which its Info.plist is written from.
Android and web apps need nothing.

### `palbase ads:apps`

The project's apps, and whether live ads show in each

```sh
palbase ads:apps
```

### `palbase ads:live:on`

Ask for live ads in one app

```sh
palbase ads:live:on <app> --audience 13+|children
```

The app is named by its bundle, package, origin or id: palbase ads:apps lists them.
Palbase looks at the app first and mails the owners what it decided. Until then it shows test ads, and it needs no new version.
Google Play lets an app for children show ads of the SDKs on its own list alone, and Palbase is not on it yet: an Android app for children keeps its test ads. An iPhone or web app for children gets only the ads Palbase marked as fit for them.

```text
      --audience <who>   13+ (13 and older), or children (children too)
      --store <url>      the app's page in its store, or the site's address, where Palbase does not find it by itself
      --agree <version>  agree to the terms of this version, without being asked
```

### `palbase ads:live:agree`

Agree to newer publisher terms for an app live ads are on in

```sh
palbase ads:live:agree <app>
```

Until its owner agrees, an app of older terms shows Palbase's own ads alone, which earn nothing. Nothing else of it changes, and it is not reviewed again.

```text
      --agree <version>  agree to the terms of this version, without being asked
```

### `palbase ads:live:off`

Show test ads in an app again, or take back what waits for a review

```sh
palbase ads:live:off <app>
```

Turning live ads on again needs a new review.

### `palbase ads:app-ads`

Whether the app-ads.txt of an app's site names Palbase, and the lines it has to have

```sh
palbase ads:app-ads <app>
```

Who buys an app's showings looks in that file for who may sell them. Without Palbase's lines other ad networks pay less, or nothing.
A site on Palbase that has no such file can lead to the one Palbase keeps: palbase hosting:sites:update `<site>` --app-ads.

### `palbase ads:devices`

The phones and browsers that get test ads in a live app, and those that asked for an ad in the last hour

```sh
palbase ads:devices
```

### `palbase ads:devices:add`

Give a phone or a browser test ads in a live app, and count nothing it does

```sh
palbase ads:devices:add <id> --name <name>
```

Open the app on it and show an ad: palbase ads:devices then lists it with its id. Tap no live ad of your own app: add the phone first.

```text
      --name <name>  what you call it ("My phone")
```

### `palbase ads:devices:remove`

Give a test device live ads again

```sh
palbase ads:devices:remove <id>
```

### `palbase ads:own`

Your project's own ads, shown in other projects' apps

```sh
palbase ads:own
```

### `palbase ads:own:create`

Draft an ad from a page of the App Store or Google Play, a site, or one of your apps

```sh
palbase ads:own:create <link> | --app <app>
```

Palbase reads the name, the text and the pictures there. Nobody sees the ad before you send it (ads:own:send) and Palbase approves it.

```text
      --app <app>  one of the project's apps, by its bundle, package, origin or id
```

### `palbase ads:own:get`

One of your ads, where it was shown in the last seven days, what it brought, and what to change of it

```sh
palbase ads:own:get <id>
```

### `palbase ads:own:change`

Change an ad's words, pictures, links or countries

```sh
palbase ads:own:change <id>
```

A changed ad needs a new review (ads:own:send). One that is on keeps showing its approved version until then.
A banner shows the icon and the title. A full-screen ad needs a tall or a wide picture, or a video; a rewarded spot shows only ads with a video (MP4, 5 to 60 seconds).

```text
      --advertiser <name>  who advertises, up to 50 characters
      --title <text>       up to 30 characters
      --text <text>        a sentence under the title, up to 90 characters
      --button <button>    get, open, play, learn_more, shop: written in the person's language
      --countries <codes>  where it shows: DE,AT — or all
      --ios <url>          what it opens on an iPhone
      --android <url>      what it opens on Android
      --web <url>          what it opens in a browser
      --icon <file>        the square icon
      --tall <file>        the picture for an upright screen
      --wide <file>        the picture for a sideways screen
      --video <file>       the video
      --remove <parts>     take out icon, tall, wide, video, ios, android, web: an ad without a link for a platform does not show there
```

### `palbase ads:own:send`

Send an ad to Palbase for review; an approved ad starts by itself once it has money

```sh
palbase ads:own:send <id>
```

Palbase mails the owners what it decided. It needs an advertiser, a title, a text, an icon and a link, and each link has to open.

```text
      --agree <version>  agree to the terms of this version, without being asked
```

### `palbase ads:own:withdraw`

Take an ad back from its review, to change it

```sh
palbase ads:own:withdraw <id>
```

### `palbase ads:own:pause`

Stop one of your ads for now

```sh
palbase ads:own:pause <id>
```

It is given to nobody within seconds. A phone that already loaded it may show it for up to 10 minutes.

### `palbase ads:own:resume`

Start a paused ad again, without a new review

```sh
palbase ads:own:resume <id>
```

### `palbase ads:own:delete`

Delete one of your ads and its numbers; money left on it goes back to where it came from

```sh
palbase ads:own:delete <id>
```

### `palbase ads:own:price`

What a tap on one of your ads costs, and the most it spends in a day

```sh
palbase ads:own:price <id> [--tap <dollars>] [--day <dollars>]
```

You never pay more than this for a tap, and a higher price is shown more often. It needs no new review.
A day starts at 00:00 UTC. The ad stops for the day when it reached its limit.

```text
      --tap <dollars>  what a tap costs, from 0.05 to 20
      --day <dollars>  the most it spends in a day
```

### `palbase ads:own:money`

Every move of one of your ads' money, the newest first

```sh
palbase ads:own:money <id>
```

### `palbase ads:own:add-money`

Put money on one of your ads, from the organization's card or from what its apps earned

```sh
palbase ads:own:add-money <id> <dollars> [--from card|earnings]
```

The card is charged at once, with an invoice, and only once a person at this terminal says yes. Where VAT applies, it is added to the amount.
At least $20 from a card, $1 from earnings. An approved ad starts by itself once it has money.
What the ad does not spend comes back when you ask: palbase ads:own:money-back `<id>`.

```text
      --from <source>  card (unless given): the card of the organization's payment account. earnings: what its apps earned
```

### `palbase ads:own:money-back`

Get back all that is left on one of your ads: the ad stops

```sh
palbase ads:own:money-back <id>
```

It goes back to where it came from, the card or your earnings. A phone that already loaded the ad may show it for up to 10 minutes; taps on it are not charged.

### `palbase ads:earnings`

What the project's apps earned with ads, by month

```sh
palbase ads:earnings [<month>]
```

A month closes on the 5th of the next one; until then it is an estimate. Name one (2027-01) for its apps, and for why some taps did not count.
What other ad networks showed is an estimate until the network pays, a month or two later; it counts in the month the money came.
Where the money goes is the organization's: palbase orgs:ads.

### `palbase ads:google`

Your project's ads on Google

```sh
palbase ads:google
```

### `palbase ads:google:create`

Draft an ad on Google, for a page of the App Store or Google Play, a site, one of your apps, or an ad you show in apps

```sh
palbase ads:google:create <link> | --app <app> | --ad <id>
```

Palbase reads the page and writes a first draft. Nobody sees it, and nothing is charged, before a person sends it, Palbase approves it, and a person starts it in Studio.

```text
      --app <app>  one of the project's apps, by its bundle, package, origin or id
      --ad <id>    an ad you show in apps (ads:own): its words and what it opens
```

### `palbase ads:google:get`

One of your ads on Google, what Google says it did, and what to change of it

```sh
palbase ads:google:get <id>
```

The numbers are Google's own, read every hour. Google can lower them for a few days, when it takes out taps that were not real.

### `palbase ads:google:change`

Change an ad's titles, texts, search words, countries, languages, whom it leaves out or its budget

```sh
palbase ads:google:change <id>
```

Titles and texts are given all together and take the place of the ones there: 3 to 5 titles of up to 30 characters, 2 to 5 texts of up to 90 (a site's ad takes 4).
A changed ad needs a new review, which a person asks for in Studio. One that is on keeps showing its approved version until then.
A site's ad can be kept from people who have an account in your project: those who allowed you to share their data with ad companies. Google gets their email addresses as one-way codes, and needs at least 100.
A budget is $50 to $10,000 over 3 to 90 days. Once it is paid, a person adds to it in Studio.

```text
      --title <text>              a title (repeat for each)
      --text <text>               a text (repeat for each)
      --words <words>             a site's ad: what people search for who should see it: meeting notes app,voice notes
      --countries <codes>         where it shows: DE,AT
      --languages <codes>         an app's ad: the languages of the people who see it: de,tr — or all
      --leave-out-users <yes|no>  a site's ad: whether people who have an account do not see it
      --url <url>                 a site's ad: the page it opens
      --budget <dollars>          what Google may take in all
      --days <days>               how many days it runs
```

### `palbase ads:google:withdraw`

Take an ad on Google back from its review, to change it

```sh
palbase ads:google:withdraw <id>
```

### `palbase ads:google:delete`

Delete an ad on Google that never started, or one that ended and whose money went back

```sh
palbase ads:google:delete <id>
```

### `palbase ads:google:price`

What an ad on Google costs: its budget, Palbase's fee, and what Google asks on top in some countries

```sh
palbase ads:google:price <id> [--budget <dollars>] [--days <days>]
```

Without them it is the ad's own budget and days. For an ad that runs, it is what is added to both: at least $20, and 0 days or more.
It asks and charges nothing: a person pays in Studio. What the ad does not spend comes back 7 days after it ends, with its share of the fee.

```text
      --budget <dollars>  what Google may take in all
      --days <days>       how many days it runs
```

### `palbase ads:google:money`

Every move of an ad's money on Google, the newest first

```sh
palbase ads:google:money <id>
```

### `palbase ads:meta`

Your project's ads on Instagram and Facebook

```sh
palbase ads:meta
```

### `palbase ads:meta:create`

Draft an ad on Instagram and Facebook that opens a page of your site

```sh
palbase ads:meta:create <link> | --ad <id>
```

Palbase takes its first words and its picture from the page. Nobody sees it, and nothing is charged, before a person sends it, Palbase approves it, and a person starts it in Studio.

```text
      --ad <id>  an ad you show in apps (ads:own) that opens a site: its words and that site
```

### `palbase ads:meta:get`

One of your ads on Instagram and Facebook, what Meta says it did, and what to change of it

```sh
palbase ads:meta:get <id>
```

The numbers are Meta's own, read every hour. Meta can lower them for a few days, when it takes out taps that were not real.

### `palbase ads:meta:change`

Change an ad's titles, texts, picture, countries, whom it looks for or leaves out, or its budget

```sh
palbase ads:meta:change <id>
```

Titles and texts are given all together and take the place of the ones there: 3 to 5 titles of up to 30 characters, 2 to 4 texts of up to 90.
A changed ad needs a new review, which a person asks for in Studio. One that is on keeps showing its approved version until then.
It can look for people like your users, and be kept from those who have an account. Both go by the people who allowed you to share their data with ad companies: Meta gets their email addresses as one-way codes, and needs at least 100.
A budget is $50 to $10,000 over 3 to 90 days. Once it is paid, a person adds to it in Studio.

```text
      --title <text>              a title (repeat for each)
      --text <text>               a text (repeat for each)
      --picture <file>            its picture, wider than tall: PNG, JPEG or WebP
      --countries <codes>         where it shows: DE,AT
      --like-users <yes|no>       whether Meta looks for people like your users
      --leave-out-users <yes|no>  whether people who have an account do not see it
      --url <url>                 the page it opens
      --budget <dollars>          what Meta may take in all
      --days <days>               how many days it runs
```

### `palbase ads:meta:withdraw`

Take an ad on Instagram and Facebook back from its review, to change it

```sh
palbase ads:meta:withdraw <id>
```

### `palbase ads:meta:delete`

Delete an ad on Instagram and Facebook that never started, or one that ended and whose money went back

```sh
palbase ads:meta:delete <id>
```

### `palbase ads:meta:price`

What an ad on Instagram and Facebook costs: its budget, Palbase's fee, and what Meta asks on top in some countries

```sh
palbase ads:meta:price <id> [--budget <dollars>] [--days <days>]
```

Without them it is the ad's own budget and days. For an ad that runs, it is what is added to both: at least $20, and 0 days or more.
It asks and charges nothing: a person pays in Studio. What the ad does not spend comes back 7 days after it ends, with its share of the fee.

```text
      --budget <dollars>  what Meta may take in all
      --days <days>       how many days it runs
```

### `palbase ads:meta:money`

Every move of an ad's money on Instagram and Facebook, the newest first

```sh
palbase ads:meta:money <id>
```

### `palbase ads:own:write`

Have Palbase AI write one of your ads: three versions, and what to pay for a tap

```sh
palbase ads:own:write <id> [--note <text>]
```

It reads the page the ad opens and says only what the page or your note says. The ad stays as it was until you take one of the versions.
Palbase AI writes for a person signed in with palbase login: an environment token is refused.

```text
      --note <text>  what it should say, in your own words: up to 500 characters
```

### `palbase ads:own:draw`

Have Palbase AI draw a picture for one of your ads, for an upright screen or a sideways one

```sh
palbase ads:own:draw <id> tall|wide [--note <text>] [--from <picture>]
```

It draws from the app's icon and its store pictures, or the site's own. The picture carries no words: the ad's title, text and button come on top. The ad stays as it was until you take it.
Palbase AI writes for a person signed in with palbase login: an environment token is refused.

```text
      --note <text>     what it should show, or what to change of --from, in your own words: up to 500 characters
      --from <picture>  a picture it drew before, adf_…: it is changed as the note says
```

### `palbase ads:google:write`

Have Palbase AI write one of your ads on Google: titles, texts, a site's search words, and a budget

```sh
palbase ads:google:write <id> [--note <text>]
```

It reads the page the ad opens and says only what the page or your note says. The ad stays as it was until you take the proposal.
Palbase AI writes for a person signed in with palbase login: an environment token is refused.

```text
      --note <text>  what it should say, in your own words: up to 500 characters
```

### `palbase ads:meta:write`

Have Palbase AI write one of your ads on Instagram and Facebook: titles, texts and a budget

```sh
palbase ads:meta:write <id> [--note <text>]
```

It reads the page the ad opens and says only what the page or your note says. The ad stays as it was until you take the proposal.
Palbase AI writes for a person signed in with palbase login: an environment token is refused.

```text
      --note <text>  what it should say, in your own words: up to 500 characters
```

### `palbase ads:meta:draw`

Have Palbase AI draw the picture of one of your ads on Instagram and Facebook

```sh
palbase ads:meta:draw <id> [--note <text>] [--from <picture>]
```

It draws from the site's own icon and pictures. The picture carries no words: the title, the text and the button come beside it. The ad stays as it was until you take it.
Palbase AI writes for a person signed in with palbase login: an environment token is refused.

```text
      --note <text>     what it should show, or what to change of --from, in your own words: up to 500 characters
      --from <picture>  a picture it drew before, adf_…: it is changed as the note says
```

### `palbase ads:own:not-now`

Put away what your own numbers say to change of one of your ads, for 60 days

```sh
palbase ads:own:not-now <id> <suggestion>
```

ads:own:get lists the suggestions of an ad, each with its id.

### `palbase ads:google:not-now`

Put away what your own numbers say to change of an ad on Google, for 60 days

```sh
palbase ads:google:not-now <id> <suggestion>
```

ads:google:get lists the suggestions of an ad, each with its id.

### `palbase ads:meta:not-now`

Put away what your own numbers say to change of an ad on Instagram and Facebook, for 60 days

```sh
palbase ads:meta:not-now <id> <suggestion>
```

ads:meta:get lists the suggestions of an ad, each with its id.

## `journeys`

### `palbase journeys:get`

A journey's definition, as JSON: to edit and push again (a draft), or to push under a new key (a published one)

```sh
palbase journeys:get <key>
```

### `palbase journeys:validate`

Check a journey file without saving it: every problem, at its path, with what to do about it

```sh
palbase journeys:validate <file|->
```

### `palbase journeys:push`

Save a journey file as a draft — new, or the draft's new version — and, with --publish, publish it

```sh
palbase journeys:push <file|-> [--key <key>] [--publish]
```

The key is --key, else the file's name (winback.json is winback).
A published journey does not change: push the file under a new key with --publish, then stop the old one (journeys:stop).

```text
      --key <key>  the journey's key (default: the file's name)
      --publish    publish it once saved: people enter from then on
```

### `palbase journeys:publish`

Publish a draft: people enter it from now on, and it no longer changes

```sh
palbase journeys:publish <key>
```

### `palbase journeys:simulate`

Walk a made-up person through a journey — a file, or a key — as it would run: each step, when, what it would do, how it ends; nothing is sent

```sh
palbase journeys:simulate <file|key> [--user <id>] [--property name=value]… [--audience <id>]… [--timezone <zone>] [--event name@PT2H]… [--start <time>]
```

The person enters at --start (now unless it says) and does each --event a while after entering: --event billing.purchase.completed@P1D.
Their --property values are what branches read, --audience the audiences they are in, --timezone where a wait until a time of day is.

```text
      --user <id>              the person's id (it picks their way at a split)
      --property <name=value>  a property of theirs
      --audience <id>          an audience they are in
      --timezone <zone>        their IANA time zone (Europe/Istanbul)
      --event <name@while>     an event of theirs, a while after entering (PT2H, P1D)
      --start <time>           when they enter (RFC 3339); now unless it says
```

### `palbase journeys:stats`

What came of a journey: who entered, how their runs ended, who is in it now, its goal's conversions, each step's outcomes

```sh
palbase journeys:stats <key>
```

### `palbase journeys:runs`

A journey's people: each run's state, the step it is at, how it ended, and the steps it took

```sh
palbase journeys:runs <key> [--user <id>] [--state held|active|waiting|ended] [--limit <n>]
```

```text
      --user <id>      one person's runs
      --state <state>  held, active, waiting or ended
      --limit <n>      how many, newest first (default 50, at most 200)
```

### `palbase journeys:stop`

Stop a live journey for good: no one enters it, the runs in it end, its report stays

```sh
palbase journeys:stop <key>
```

### `palbase journeys:copy`

Copy a journey's definition into a new draft: how a published journey is changed

```sh
palbase journeys:copy <key> <new-key> [--name <name>]
```

```text
      --name <name>  the copy's name (default: the journey's)
```

### `palbase journeys:delete`

Delete a journey with its runs and its report; the people in a live one leave it at once

```sh
palbase journeys:delete <key>
```

### `palbase journeys:blueprints`

List built-in sandboxed seller automation blueprints

```sh
palbase journeys:blueprints
```

### `palbase journeys:store-blueprints`

List seller blueprint journeys activated for a marketplace store

```sh
palbase journeys:store-blueprints <store id>
```

### `palbase journeys:store-blueprints:activate`

Activate a sandboxed seller automation blueprint for a store from JSON (--file or stdin)

```sh
palbase journeys:store-blueprints:activate <store id> [--file <path>]
```

```text
      --file <path>  JSON file with blueprint activation payload
```

### `palbase journeys:store-blueprints:delete`

Stop and delete a blueprint journey owned by a marketplace store

```sh
palbase journeys:store-blueprints:delete <store id> <key>
```

## `apps`

### `palbase apps:list`

The project's apps, and what each is in every environment it is set in

```sh
palbase apps:list
```

### `palbase apps:create`

Register an app of the project (an iOS or Mac app names its Apple team); then set it in each environment (apps:env:set)

```sh
palbase apps:create ios|android|web|macos <name> [--slug <slug>] [--team-id <id>] [--app-id-prefix <prefix>]
```

An app is one product on one platform: its widgets, notification service and other extensions are not apps of their own — Apple gives them bundles under the app's, and they share its sign-in.
The slug is the app's file in a checkout: `palbase/environments/<env>/<slug>.json`.

```text
      --slug <slug>             its name in a checkout (default: from the name)
      --team-id <id>            an iOS or Mac app's Apple team: 10 characters, Apple Developer › Membership
      --app-id-prefix <prefix>  an iOS or Mac app's App ID prefix when it is not the team's (an app made before 2011, or moved from another team)
```

### `palbase apps:get`

An app of the project, with what it is and its key in every environment it is set in

```sh
palbase apps:get <app>
```

### `palbase apps:update`

Rename an app, or change an iOS or Mac app's Apple team: every environment it is in is told

```sh
palbase apps:update <app> [--name <name>] [--team-id <id>] [--app-id-prefix <prefix>|""]
```

```text
      --name <name>             what it is called
      --team-id <id>            an iOS or Mac app's Apple team
      --app-id-prefix <prefix>  its App ID prefix; "" for the team's
```

### `palbase apps:delete`

Delete an app: suspended in every environment for 30 days — its builds stop reaching the project — then removed for good

```sh
palbase apps:delete <app>
```

### `palbase apps:restore`

Bring a deleted app back as it was, with its keys, in every environment

```sh
palbase apps:restore <app>
```

### `palbase apps:env:set`

What an app is in the environment: its bundle (iOS, Mac), package and signing certificates (Android) or origins (web)

```sh
palbase apps:env:set <app> [--bundle <id> [--app-clip <id>] [--watch <id>]] [--package <id> --sha256 <label>=<fingerprint>…] [--origin <url>… --redirect <url>…]
```

iOS: the app's bundle in this environment; its App Clip and watch app are the bundle followed by one more part. Its extensions are not set: they share the app's.
Mac: the app's bundle in this environment, alone — a Mac app has no App Clip or watch app. Its extensions and helpers are not set: they share the app's.
Android: its application ID and the SHA-256 of each certificate it is signed with — Play Console › App signing (Google's app signing key, not the upload key), ./gradlew signingReport for a debug key. Label each: debug, play_signing, upload…
Web: the origins its pages are served from (https; http only on this computer) and the addresses a sign-in may return to.
The platform publishes it to Apple and Google for the environment: a device sees a change in a day or so (Apple caches its file; Android 15 re-checks within a week).

```text
      --bundle <id>                 an iOS or Mac app's bundle identifier here
      --app-clip <id>               its App Clip's bundle (the bundle followed by one more part)
      --watch <id>                  its watch app's bundle (the bundle followed by one more part)
      --package <id>                an Android app's application ID here
      --sha256 <label=fingerprint>  a signing certificate's SHA-256, labelled (play_signing=AB:CD:…); every one the app is signed with
      --origin <url>                a web app's origin
      --redirect <url>              an address a sign-in may return to
```

### `palbase apps:env:unset`

Take an app out of the environment: its key there revoked, Apple's and Google's files no longer naming it

```sh
palbase apps:env:unset <app>
```

### `palbase apps:sync`

Write each environment's settings and backend clients (Palbe) of this checkout's apps under palbase/ — nothing else is touched

```sh
palbase apps:sync [<app>…] [--check] [--types <env>] [--remove <app>]… [--backend [<machine>=]<dir> [--entry <file>]] [--as <machine>=<name>]… [--transit <env>/<machine>=<1|2>]…
```

The apps named join this checkout's (palbase/project.json); with none named, its apps are synced. --remove unlinks an app from palbase/project.json and removes its generated files.
`palbase/environments/<env>/`: each app's settings (`<app>.json`), each backend's contract (`contracts/<machine>.openapi.json`) and Palbe client made from it — TypeScript for a web app, Swift for an iOS or Mac app (in `palbase/<app>.palbase`), Kotlin for an Android app. A web app imports pb from `palbase/<app>.ts` (or createBrowser / createServer from `palbase/<app>.ssr.ts` for Next.js / SSR): one environment's for the editor (--types), the build's mode's for the build (palbase() in vite.config), which type-checks the app against that environment.
In a Flutter app (its pubspec.yaml depends on flutter) palbase/ is a Dart package, palbase_project, for its iOS and Android apps together: the app imports pb from package:palbase_project/palbase.dart, and each backend's types from `package:palbase_project/backends/<name>.dart`. A release runs in the production environment and any other build in the types' environment (--types); flutter build `--dart-define=PALBASE_ENVIRONMENT=<env>` names another. Only the settings of the environment a build runs in are in the app.
In a React Native app (its package.json depends on react-native) palbase/ is one client for its iOS and Android apps together: the app imports pb from ./palbase, with each backend's types. A release runs in the production environment and any other build in the types' environment (--types); `EXPO_PUBLIC_PALBASE_ENVIRONMENT=<env>` names another.
--check writes nothing: it exits 1 naming what differs from the project now — for CI. With an environment token (pbe_…), only that environment's files are synced or checked; other environments stay untouched.
--backend makes a backend's Palbe from its checkout on this computer (its palbase/backend app writes its contract and exits; nothing is connected to), to try an endpoint before any machine serves it. It applies to one environment (-E, or the active/types non-production environment) and never overwrites production unless -E main is passed.
A backend is `pb.<name>` in the apps — pb.shopApi.rooms.create() for the machine shop-api — unless --as names it (--as shop-api=shop): the name is the checkout's, the same in every environment, and none of the client's own (auth, flags, storage, …). Machines of different environments may take one name — Production's backend and Development's backend-dev both pb.backend with --as backend-dev=backend — so the app's code builds against either; two machines of one environment may not.

```text
      --check                          write nothing; exit 1 when the checkout is not what the project gives now
      --types <env>                    the environment the editor's types and a Flutter or React Native app's backend clients are of (remembered in palbase/project.json)
      --remove <app>                   unlink an app (slug or id) from palbase/project.json and remove its generated files
      --backend <[machine=]dir>        a backend's checkout here: its Palbe made from the contract it writes for one environment (-E or non-production), never overwriting production unasked
      --entry <file>                   with --backend, the backend's entry file (default src/main.ts)
      --transit <env/machine=version>  remember the encrypted request version for one backend, 1 for classic or 2 for hybrid HPKE on supported clients
      --as <machine=name>              a backend's name in the apps (pb.<name>): its machine's camelCased unless named; the same in every environment, and another environment's machine may take it too (remembered in palbase/project.json)
```

### `palbase apps:sdkconfig`

An app's settings in the environment, as palbase apps:sync writes them: its address, its publishable key, what its modules tell it

```sh
palbase apps:sdkconfig <app> [--format json|env]
```

The publishable key is public: it ships in the app. A secret key never does.

```text
      --format <format>  json (default) or env
```

## `github`

### `palbase github:connect`

Link the environment to GitHub: Palbase Cloud's GitHub app on the account whose repositories machines are built from

```sh
palbase github:connect [--device | --github-token-stdin | --from <env> [--repo <owner/name>…]] [--installation <account|id>] [--all-envs]
```

Opens GitHub; back from it, the page shows the account and you link it by writing the environment's ref.
--from `<env>`: the installation another environment of the organization linked (its slug in this project, or its ref), linked here too with no GitHub sign-in — a program that opens a project for each product (an admin, or an admin access token). The environment reaches what the GitHub user who linked it there can push to.
--repo `<owner/name>` (given again for more): with --from, the environment reaches those repositories of the installation alone, never one it reaches later — a product's environment builds nothing of another product's.
--device: no browser here — GitHub's device flow (a code you enter at github.com/login/device on any device); the GitHub token stays in memory.
--all-envs links every environment of the project the same way.

```text
      --device                     GitHub's device flow, for a computer with no browser (a server, an agent)
      --github-token-stdin         a GitHub user's token from stdin (CI): the installations it reaches, no browser and no code
      --installation <account|id>  which installation to link, when the GitHub user reaches more than one (--device)
      --all-envs                   link every environment of the project
      --from <env>                 another environment of the organization whose linked installation this one shares (its slug in this project, or its ref): no GitHub sign-in
      --repo <owner/name>          with --from: the repositories it reaches of the installation, and no other (given again for more)
```

### `palbase github:list`

The GitHub accounts linked to the environment, and who linked each

```sh
palbase github:list
```

### `palbase github:repos`

The repositories machines of the environment may be built from

```sh
palbase github:repos
```

### `palbase github:disconnect`

Unlink a GitHub account from the environment; its repositories are no longer built

```sh
palbase github:disconnect <account|installation-id>
```

## `workflows`

### `palbase workflows:list`

The repositories the environment listens to, each with its newest run

```sh
palbase workflows:list
```

### `palbase workflows:init`

Put a workflow in this repository to start from; without a name, list them

```sh
palbase workflows:init [name]
```

The file goes to .palbase/workflows of the repository the directory is in, for you to change and commit. The comment it opens with says what it needs before its first run.
A file that is there is not written over.

### `palbase workflows:connect`

Run a repository's workflows on its pushes, pull requests and schedules

```sh
palbase workflows:connect [owner/name]
```

A workflow is a .yml file in the repository's .palbase/workflows.
An environment listens to a repository on its own: -E names the environment, or the one chosen for this directory is taken.
The project's GitHub link has to reach the repository: palbase github:connect. Connecting it again reads its name and its default branch's workflows again.

### `palbase workflows:disconnect`

Stop listening to a repository: its runs are cancelled, and deleted with their logs

```sh
palbase workflows:disconnect [owner/name]
```

### `palbase workflows:releases`

The branches and tags whose jobs act in a production environment by themselves

```sh
palbase workflows:releases [--branch <name>] [--tag <name>] [--repo <owner/name>]
```

A job whose permissions name palbase or id-token acts with a key of its own. In a production environment it starts by itself from these alone; from anywhere else, a pull request too, it waits for palbase workflows:allow. In a development environment nothing waits.
Without --branch and --tag it says what they are.

```text
      --branch <name>      in place of the branches so far, comma-separated or given again; * stands for any part of a name ('' for the default branch, whatever it is called)
      --tag <name>         in place of the tags so far, the same way: 'v*' ('' for none)
      --repo <owner/name>  the connected repository; without it, the one this directory's origin names
```

### `palbase workflows:try`

Run a workflow with what is on this computer, before it is pushed

```sh
palbase workflows:try [workflow.yml] [job…] [--input <NAME=value>]… [--follow] [--repo <owner/name>]
```

A workflow is a .yml file in .palbase/workflows. Its name comes before the jobs', and can be left out where there is one alone.
It runs the jobs you name and those they need, or every job that has no only: a release kept to tags or to main does not start by itself.
The newest commit GitHub has is taken, and what differs here is sent with it: commits not pushed, changes not committed and new files. What .gitignore leaves out stays here. Nothing is committed, staged or pushed.
A trial is given none of the project's secrets, uses the branch's cache without changing it, and shows nothing on the commit. PALBASE_TRIAL is true in its steps.
An input named without a value, --input NAME, has it read from stdin and never from the command line; for more than one, stdin holds a JSON object of them: {"NAME": "value"}.

```text
      --input <NAME=value>  a value the workflow asks for under inputs (repeat it); a secret one is named alone, and its value read from stdin
      --follow              print what the jobs do until the run ends; the command fails when the run does
      --repo <owner/name>   the connected repository; without it, the one this directory's origin names
```

### `palbase workflows:run`

Run a workflow of a branch's newest commit now, or one you send with --file

```sh
palbase workflows:run [workflow.yml] [job…] [--file <path>] [--input <NAME=value>]… [--branch <name>] [--background] [--follow] [--repo <owner/name|project>]
```

A workflow is a .yml file in .palbase/workflows. Its name comes before the jobs', and can be left out where there is one alone.
It runs the jobs you name and those they need, or what a push to the branch would run. A job with only: manual runs when it is named here.
An input named without a value, --input NAME, has it read from stdin and never from the command line; for more than one, stdin holds a JSON object of them: {"NAME": "value"}.
It runs what is pushed. palbase workflows:try runs what is on this computer.
With --file the workflow comes with the request: its jobs run on the branch's code, or with --repo project in an empty folder, for a project that needs no repository. It is given none of the project's secrets; a value one of its jobs needs is a secret input. The workflows it calls are sent with it from the same folder.

```text
      --branch <name>       the branch (default: the repository's default branch)
      --file <path>         a workflow of this computer, sent with the request; the branch keeps its own
      --background          nobody waits for it: it leaves the machines to the runs somebody does
      --input <NAME=value>  a value the workflow asks for under inputs (repeat it); a secret one is named alone, and its value read from stdin
      --follow              print what the jobs do until the run ends; the command fails when the run does
      --repo <owner/name>   the connected repository; without it, the one this directory's origin names; project for the runs of no repository
```

### `palbase workflows:runs`

A repository's runs, newest first

```sh
palbase workflows:runs [--workflow <file>] [--repo <owner/name|project>] [--limit <n>] [--cursor <cursor>]
```

```text
      --workflow <file>    the workflow, by its file in .palbase/workflows, such as release.yml
      --repo <owner/name>  the connected repository; without it, the one this directory's origin names; project for the runs of no repository
      --limit <n>          how many, 1 to 100 (default 20)
      --cursor <cursor>    continue from next_cursor of the answer before
```

### `palbase workflows:show`

A run: its jobs, and the step that failed

```sh
palbase workflows:show <number> [--repo <owner/name|project>]
```

```text
      --repo <owner/name>  the connected repository; without it, the one this directory's origin names; project for the runs of no repository
```

### `palbase workflows:logs`

What the jobs of a run printed

```sh
palbase workflows:logs <number> [--job <name>] [--follow] [--repo <owner/name|project>]
```

The project's secrets are masked. With --json, one document holds every line; it is printed once the run ends when --follow is given.

```text
      --job <name>         only this job
      --follow             print what the jobs do until the run ends; the command fails when the run does
      --repo <owner/name>  the connected repository; without it, the one this directory's origin names; project for the runs of no repository
```

### `palbase workflows:cancel`

Stop a run: a running job has a short time to clean up

```sh
palbase workflows:cancel <number> [--repo <owner/name|project>]
```

```text
      --repo <owner/name>  the connected repository; without it, the one this directory's origin names; project for the runs of no repository
```

### `palbase workflows:retry`

Run an ended run again, at the same commit

```sh
palbase workflows:retry <number> [--failed] [--follow] [--repo <owner/name|project>]
```

A run started with secret inputs is not run again: they are forgotten once it ends. Start another with workflows:run.

```text
      --failed             only the jobs that did not succeed, with what the others left
      --follow             print what the jobs do until the run ends; the command fails when the run does
      --repo <owner/name>  the connected repository; without it, the one this directory's origin names; project for the runs of no repository
```

### `palbase workflows:allow`

Let go what waits for a person: a pull request from another repository, or jobs that act in production

```sh
palbase workflows:allow <number> [--job <name>] [--repo <owner/name|project>]
```

Read the change first. A pull request from another repository runs without the project's secrets. A job that acts in production does so from a commit no branch or tag of workflows:releases names; the run keeps who let it.

```text
      --job <name>         only this job
      --repo <owner/name>  the connected repository; without it, the one this directory's origin names; project for the runs of no repository
```

### `palbase workflows:artifacts`

Download the files a job left, as one tar.gz

```sh
palbase workflows:artifacts <number> [--job <name>] [--to <file>] [--repo <owner/name|project>]
```

Artifacts are kept for 13 days. The address needs no key: whoever has it can download the files.

```text
      --job <name>         only this job
      --to <file>          where to save it; without it, the address it is downloaded at, good for an hour
      --repo <owner/name>  the connected repository; without it, the one this directory's origin names; project for the runs of no repository
```

### `palbase workflows:deliveries`

What a run delivered and where it is, or what is live

```sh
palbase workflows:deliveries [number] [--repo <owner/name|project>]
```

Of a run: every backend, site and app version made of its commit, whichever of its runs sent it. Without a number: what is live in the environment, what is on its way and what failed last.

```text
      --repo <owner/name>  the connected repository; without it, the one this directory's origin names; project for the runs of no repository
```

## `pipelines`

### `palbase pipelines:plan`

Review a pinned build and its execution policy

```sh
palbase pipelines:plan [commit-sha] [--definition <recipe>] [--package <path>] [--cache <mode>]
```

Supply --definition and a full SHA to inspect a proposed repository connection. Without these flags, read the approved plan.
A connection change increments the revision. Read the current plan again before starting a run.

```text
      --definition <value>  review go, node-dist, node-build or palbase.yml from a full commit SHA
      --package <value>     Go main package relative to the registered root (default .)
      --cache <value>       for an approved cache experiment, use seed, packages, compiler or combined (default clean)
```

### `palbase pipelines:run`

Start the exact reviewed build

```sh
palbase pipelines:run <commit-sha> --digest <sha256> [--cache <mode>] --revision <revision> [--key <uuid>]
```

A change uses the revision you reviewed. A stale revision requires you to review the workspace again.
After a lost response repeat the same arguments, including --key. A different request needs a new key.

```text
      --revision <value>  the workspace revision just reviewed with pipelines:plan or pipelines:runs
      --key <uuid>        reuse this request key after an interrupted response (otherwise generated)
      --cache <value>     for an approved cache experiment, use seed, packages, compiler or combined (default clean)
      --digest <value>    the plan digest returned by pipelines:plan
```

### `palbase pipelines:runs`

List the project’s pipeline runs and remaining daily allowance

```sh
palbase pipelines:runs [--cursor <cursor>]
```

```text
      --cursor <value>  continue from next_cursor in the previous answer
```

### `palbase pipelines:logs`

Read a run’s logs in attempt and sequence order

```sh
palbase pipelines:logs <run-id> [--follow]
```

With --follow and --json, one document is printed when the run finishes.

```text
      --follow  wait for a terminal result, including replacement attempts
```

### `palbase pipelines:cancel`

Cancel the open pipeline run

```sh
palbase pipelines:cancel <run-id> --revision <revision> [--key <uuid>]
```

A change uses the revision you reviewed. A stale revision requires you to review the workspace again.
After a lost response repeat the same arguments, including --key. A different request needs a new key.

```text
      --revision <value>  the workspace revision just reviewed with pipelines:plan or pipelines:runs
      --key <uuid>        reuse this request key after an interrupted response (otherwise generated)
```

### `palbase pipelines:retry`

Retry a finished run at the same commit

```sh
palbase pipelines:retry <run-id> --revision <revision> [--key <uuid>]
```

A change uses the revision you reviewed. A stale revision requires you to review the workspace again.
After a lost response repeat the same arguments, including --key. A different request needs a new key.

```text
      --revision <value>  the workspace revision just reviewed with pipelines:plan or pipelines:runs
      --key <uuid>        reuse this request key after an interrupted response (otherwise generated)
```

### `palbase pipelines:connect`

Approve the reviewed repository instructions and push policy

```sh
palbase pipelines:connect <commit-sha> --definition <recipe> [--package <path>] --digest <sha256> --policy <sha256> --revision <revision> [--key <uuid>]
```

Only the registered repository and branch are eligible. A connection does not grant deployment rights.
After a lost response repeat the exact request with the same --key. Use a new key for any other change.

```text
      --policy <value>      reviewed connection policy digest
      --revision <value>    the workspace revision just reviewed with pipelines:plan or pipelines:runs
      --key <uuid>          reuse this request key after an interrupted response (otherwise generated)
      --definition <value>  review go, node-dist, node-build or palbase.yml from a full commit SHA
      --package <value>     Go main package relative to the registered root (default .)
      --digest <value>      reviewed plan digest
```

### `palbase pipelines:disconnect`

Revoke the connection and cancel its unfinished builds

```sh
palbase pipelines:disconnect --policy <sha256> --revision <revision> [--key <uuid>]
```

Only the registered repository and branch are eligible. A connection does not grant deployment rights.
After a lost response repeat the exact request with the same --key. Use a new key for any other change.

```text
      --policy <value>    reviewed connection policy digest
      --revision <value>  the workspace revision just reviewed with pipelines:plan or pipelines:runs
      --key <uuid>        reuse this request key after an interrupted response (otherwise generated)
```

### `palbase pipelines:site-preview`

Approve or withdraw one pull request preview for an existing static build

```sh
palbase pipelines:site-preview <run-id> --site <uuid> --pr <number> --manifest <sha256> --revision <revision> [--withdraw] [--key <uuid>]
```

Sites checks the pull request and the exact commit independently. A receipt confirms permission only.
Use the same arguments and --key after an interrupted response.

```text
      --site <value>      the site ID from pipelines:runs
      --pr <value>        open pull request number in the approved repository
      --manifest <value>  the artifact manifest digest from pipelines:logs
      --withdraw          withdraw the current permission for this exact run, site, manifest and pull request
      --revision <value>  the workspace revision just reviewed with pipelines:plan or pipelines:runs
      --key <uuid>        reuse this request key after an interrupted response (otherwise generated)
```

### `palbase pipelines:image`

Build a machine’s image from the commit a run tested

```sh
palbase pipelines:image <run-id> --machine <name> [--cancel]
```

The machine keeps serving its current version until pipelines:release applies the image.
Repeating the command follows the build already under way instead of starting another.

```text
      --machine <value>  the machine of the run’s target environment the image is for
      --cancel           cancel the image build that is under way
```

### `palbase pipelines:image-log`

Read the log of a run’s image build

```sh
palbase pipelines:image-log <run-id> --machine <name>
```

```text
      --machine <value>  the machine of the run’s target environment the image is for
```

### `palbase pipelines:release`

Release a run’s built image to its machine

```sh
palbase pipelines:release <run-id> --machine <name> [--prepare]
```

The image is copied by its digest and nothing is built again. The machine checks its health before it takes traffic.
A machine changed since the image was ordered refuses it. Build another image for it.

```text
      --machine <value>  the machine of the run’s target environment the image is for
      --prepare          copy the image where the machine runs it and stop before it takes traffic
```

## `machines`

### `palbase machines:sizes`

The machine sizes, and which of them this environment may open now

```sh
palbase machines:sizes
```

### `palbase machines:list`

The project's machines, each with the environment it is bound to: size, state, the version serving, address

```sh
palbase machines:list [-E <env>]
```

A project's machines are the project's: each is bound to one of its environments, whose settings, secrets and modules it takes, and the list is every environment's you reach. -E lists that environment's alone, as an environment's own token does.

### `palbase machines:call`

Call a route of a machine's backend as its apps do: the fields its contract marks encrypted sealed, its answer's opened

```sh
palbase machines:call <machine> <METHOD> <path> [--data <json>] [--token <access token>] [--hybrid]
```

palbase machines:call api POST /patients --data '{"name":"Ada","tc":"10000000146"}'
The route is found in the machine's contract; a field it marks encrypted (palbase/backend's encrypted() and encrypt()) goes sealed to the project's key in use and comes back opened, as the app's generated client does.
--token is a user's access token, for a route that takes one; without it the call is nobody's.
The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another. Its encrypted fields are sealed to that environment's key.

```text
      --hybrid         require hybrid HPKE for encrypted fields
      --data <json>    the request's body, as JSON
      --token <token>  a user's access token: the call is theirs
```

### `palbase machines:get`

A machine of the project in full: the environment it is bound to, its source, size, database and the build serving

```sh
palbase machines:get [name]
```

The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.
Named by none, it is the only machine of the environment chosen for this directory or named by -E — never one bound elsewhere — else, when neither says, the project's only one; or the one this directory's code is built into.

### `palbase machines:create`

Make a machine of the project from the code in this directory, bound to one of its environments and built on every push to its branch

```sh
palbase machines:create [name] [-E <env>] [--size <size>] [--db <database> --migrations] [--repo --branch --path --context] …
```

Run in a checkout, it reads the repository from origin, the branch from HEAD and the directory from where you are; flags say otherwise.
It is bound to the environment -E names, or to the one chosen for this directory: a person at the terminal is asked which, anyone else names it with -E. It takes that environment's settings, secrets and modules.
The first build starts at once; --wait follows it until the machine serves, and prints its address.
The environment needs its GitHub link first: palbase github:connect.

```text
      --repo <owner/name>                 the GitHub repository (default: this checkout's origin)
      --branch <branch>                   the branch whose pushes are built and rolled out (default: the one checked out)
      --path <dir>                        the directory built, from the repository's root (default: this directory's place in it)
      --context <dir>                     what the build is given above --path (a monorepo: ".")
      --size <size>                       its size (palbase machines:sizes lists them)
      --replicas <n>                      how many copies run, 1 to 100 (one on Free), spread for high availability — with --max-replicas, the fewest its load runs (2 at least)
      --max-replicas <n>                  scale its copies by its load, up to n (2 to 100; Pay as you go): as many run as keep each near --cpu-percent and --memory-percent of its size
      --cpu-percent <p>                   with --max-replicas: the share of a copy's processor it is kept near, 10 to 95 (a copy is added above it)
      --memory-percent <p>                with --max-replicas: the share of a copy's memory it is kept near, 10 to 95
      --no-autoscaling                    stop scaling it by its load: it runs --replicas (or the fewest it ran) always
      --port <port>                       the port it listens on (it also finds it in PORT)
      --always-on                         keep it awake: never put to sleep when idle (a project on Pay as you go pays its every hour; on Free a shared machine sleeps when idle)
      --no-always-on                      let it sleep when idle again
      --previews                          build each pull request against its branch into a preview of its own, in this environment with its settings — production's too
      --no-previews                       preview no pull request from now on
      --preview-forks                     preview a fork's pull requests without asking (fork protection off): anyone's code runs with this environment's settings and secrets — a person's to do, signed in with palbase login
      --no-preview-forks                  a fork's pull request waits for an admin to authorize each push (fork protection, the default): previews:authorize
      --health <path>                     where it answers 2xx while well; a release that does not is not rolled out
      --start-seconds <s>                 how long its program has to answer its health path (--health, or its build's) once it starts, 10 to 300 (default 90): past it, it is started again — give a program that downloads or migrates before it serves the time it takes. With no health path it is asked only whether it listens, and is not started again: past its window, the machine says nothing answers on its port
      --openapi-path <path>               where its app serves its OpenAPI contract, when it is not a Palbase backend (apps:sync makes its client from it); "" for a Palbase backend's own
      --db <database>                     a database of the project it is given, whichever environment keeps it (PALBASE_DB_URL); "" for none
      --migrations                        run the database's migrations before each release (a Palbase backend's)
      --secrets <production|development>  the secrets it is started with, by name; "" for none
      --var <K=V>                         a setting it is started with (repeat it); secrets go in secrets:set
      --test-command <command>            what each new build runs before it takes traffic, in its image, against the new version itself once its migration has run (bun test, npm test); a failure fails the build and the machine runs what it ran; "" for none
      --test-users <names>                the test users each test run makes for its tests (api.signInAs), comma-separated; "" for none
      --wait                              follow the first build until the machine serves
```

### `palbase machines:update`

Change a machine of the project, in the environment it is bound to: the change rolls out as a new version beside the one serving

```sh
palbase machines:update [name] [--size …] [--replicas …] [--db …] [--repo --branch --path --context] …
```

The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.
Named by none, it is the only machine of the environment chosen for this directory or named by -E — never one bound elsewhere — else, when neither says, the project's only one; or the one this directory's code is built into.

```text
      --repo <owner/name>                 the GitHub repository (default: this checkout's origin)
      --branch <branch>                   the branch whose pushes are built and rolled out (default: the one checked out)
      --path <dir>                        the directory built, from the repository's root (default: this directory's place in it)
      --context <dir>                     what the build is given above --path (a monorepo: ".")
      --size <size>                       its size (palbase machines:sizes lists them)
      --replicas <n>                      how many copies run, 1 to 100 (one on Free), spread for high availability — with --max-replicas, the fewest its load runs (2 at least)
      --max-replicas <n>                  scale its copies by its load, up to n (2 to 100; Pay as you go): as many run as keep each near --cpu-percent and --memory-percent of its size
      --cpu-percent <p>                   with --max-replicas: the share of a copy's processor it is kept near, 10 to 95 (a copy is added above it)
      --memory-percent <p>                with --max-replicas: the share of a copy's memory it is kept near, 10 to 95
      --no-autoscaling                    stop scaling it by its load: it runs --replicas (or the fewest it ran) always
      --port <port>                       the port it listens on (it also finds it in PORT)
      --always-on                         keep it awake: never put to sleep when idle (a project on Pay as you go pays its every hour; on Free a shared machine sleeps when idle)
      --no-always-on                      let it sleep when idle again
      --previews                          build each pull request against its branch into a preview of its own, in this environment with its settings — production's too
      --no-previews                       preview no pull request from now on
      --preview-forks                     preview a fork's pull requests without asking (fork protection off): anyone's code runs with this environment's settings and secrets — a person's to do, signed in with palbase login
      --no-preview-forks                  a fork's pull request waits for an admin to authorize each push (fork protection, the default): previews:authorize
      --health <path>                     where it answers 2xx while well; a release that does not is not rolled out
      --start-seconds <s>                 how long its program has to answer its health path (--health, or its build's) once it starts, 10 to 300 (default 90): past it, it is started again — give a program that downloads or migrates before it serves the time it takes. With no health path it is asked only whether it listens, and is not started again: past its window, the machine says nothing answers on its port
      --openapi-path <path>               where its app serves its OpenAPI contract, when it is not a Palbase backend (apps:sync makes its client from it); "" for a Palbase backend's own
      --db <database>                     a database of the project it is given, whichever environment keeps it (PALBASE_DB_URL); "" for none
      --migrations                        run the database's migrations before each release (a Palbase backend's)
      --secrets <production|development>  the secrets it is started with, by name; "" for none
      --var <K=V>                         a setting it is started with (repeat it); secrets go in secrets:set
      --test-command <command>            what each new build runs before it takes traffic, in its image, against the new version itself once its migration has run (bun test, npm test); a failure fails the build and the machine runs what it ran; "" for none
      --test-users <names>                the test users each test run makes for its tests (api.signInAs), comma-separated; "" for none
```

### `palbase machines:move`

Bind a machine to another environment of the project: it starts there with that environment's settings, secrets and modules

```sh
palbase machines:move <name> --to <env>
```

The machine starts in the new environment at the version it serves, and what ran where it left answers until it is up there: no request goes unanswered. Its address names the new environment (`<name>-<its ref>`), and the one it had keeps working, for good.
Its domains of its own move with it and answer throughout. Its pull requests' previews are closed: a new push opens them in the new environment. The database it is given stays where it is kept, given to it across environments (databases:move moves a database).
It moves out of the environment it is bound to; -E picks it where two environments hold its name.
It needs the admin role in both environments, and the new environment room for it.

```text
      --to <env>  the environment of the project it moves to (its slug)
```

### `palbase machines:env:list`

What a machine of the project is started with, and where each comes from (the platform, the machine, its secrets)

```sh
palbase machines:env:list [name]
```

The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.
Named by none, it is the only machine of the environment chosen for this directory or named by -E — never one bound elsewhere — else, when neither says, the project's only one; or the one this directory's code is built into.

### `palbase machines:env:set`

Set settings a machine of the project is started with (not secrets: secrets:set keeps those)

```sh
palbase machines:env:set K=V… [--machine <name>]
```

The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.
Named by none, it is the only machine of the environment chosen for this directory or named by -E — never one bound elsewhere — else, when neither says, the project's only one; or the one this directory's code is built into.

```text
      --machine <name>  the machine (default: the only one of the environment chosen here or -E's, the project's only one when neither says, or this directory's)
```

### `palbase machines:env:unset`

Take settings away from what a machine of the project is started with

```sh
palbase machines:env:unset K… [--machine <name>]
```

The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.
Named by none, it is the only machine of the environment chosen for this directory or named by -E — never one bound elsewhere — else, when neither says, the project's only one; or the one this directory's code is built into.

```text
      --machine <name>  the machine (default: the only one of the environment chosen here or -E's, the project's only one when neither says, or this directory's)
```

### `palbase machines:builds`

A machine's builds, newest first

```sh
palbase machines:builds [name]
```

The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.
Named by none, it is the only machine of the environment chosen for this directory or named by -E — never one bound elsewhere — else, when neither says, the project's only one; or the one this directory's code is built into.

### `palbase machines:previews`

A machine's pull request previews, newest first: each a machine of its own while its pull request is open

```sh
palbase machines:previews [name]
```

The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.
Named by none, it is the only machine of the environment chosen for this directory or named by -E — never one bound elsewhere — else, when neither says, the project's only one; or the one this directory's code is built into.

### `palbase machines:previews:authorize`

Build a fork's pull request's preview of a machine: its code runs with this environment's settings and secrets

```sh
palbase machines:previews:authorize <pull request> [--machine <name>]
```

A pull request from a fork waits for an admin of the environment (fork protection): look at what it changes first. The head shown is the one built; a push since asks again.
A person authorizes it, signed in with palbase login: an environment's token (PALBASE_TOKEN) cannot.
The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

```text
      --machine <name>  the machine (default: the only one of the environment chosen here or -E's, the project's only one when neither says, or this directory's)
```

### `palbase machines:previews:open`

Open a machine's pull request preview again — one closed after 3 days with no push, or refused — at the pull request's head

```sh
palbase machines:previews:open <pull request> [--machine <name>]
```

Its machine is made again and built at the pull request's head; a machine that runs its database's migrations has its preview given a new, empty database of its own, migrated by the preview's release.
A preview that is open goes on as it is, and its 3 days start again. A fork's, under fork protection, opens at a head an admin authorized (previews:authorize).
The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.
Named by none, it is the only machine of the environment chosen for this directory or named by -E — never one bound elsewhere — else, when neither says, the project's only one; or the one this directory's code is built into.

```text
      --machine <name>  the machine (default: the only one of the environment chosen here or -E's, the project's only one when neither says, or this directory's)
```

### `palbase machines:domains`

A machine's own domains: whether each answers, and what its DNS still needs

```sh
palbase machines:domains [--machine <name>]
```

The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

```text
      --machine <name>  the machine (default: the only one of the environment chosen here or -E's, the project's only one when neither says, or this directory's)
```

### `palbase machines:domains:add`

Have a machine answer at a domain of your own too (www.example.com, or example.com — with its www)

```sh
palbase machines:domains:add <host> [--machine <name>] [--primary www|apex | --only] [--redirect-status 301|302|307|308]
```

It answers once its DNS points at the platform and says it is the environment's the machine is bound to (the TXT record): both are printed.
At an apex (example.com) its www is added too, and one redirects to the other, as Vercel does: the apex to www.example.com unless --primary apex; --only adds the domain alone.
An apex takes an A record at the platform's address, which any DNS host has; a subdomain a CNAME. A domain is one environment's until it is removed there.
The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

```text
      --machine <name>          the machine (default: the only one of the environment chosen here or -E's, the project's only one when neither says, or this directory's)
      --primary <www|apex>      at an apex: the address visitors end up at, the other redirecting to it (default: www)
      --only                    add the domain alone: no www, no redirect
      --redirect-status <code>  the redirect's status: 301, 302, 307 or 308 (default: 308)
```

### `palbase machines:domains:redirect`

Send a domain's visitors to another domain of the machine's — the same path and query there — or, with --none, have it answer itself

```sh
palbase machines:domains:redirect <host> (--to <host> [--status 301|302|307|308] | --none) [--machine <name>]
```

It holds at once. A domain redirects to one that answers itself, and one others redirect to answers itself.
The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

```text
      --machine <name>  the machine (default: the only one of the environment chosen here or -E's, the project's only one when neither says, or this directory's)
      --to <host>       another domain of the machine's
      --status <code>   301, 302, 307 or 308 (default: 308)
      --none            redirect nowhere: the domain answers itself
```

### `palbase machines:domains:remove`

Stop a machine answering at a domain: at once, and another environment may add it

```sh
palbase machines:domains:remove <host> [--machine <name>]
```

The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

```text
      --machine <name>  the machine (default: the only one of the environment chosen here or -E's, the project's only one when neither says, or this directory's)
```

### `palbase machines:builds:log`

A build's log (the newest build's when none is named)

```sh
palbase machines:builds:log [build] [--machine <name>]
```

The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.
Named by none, it is the only machine of the environment chosen for this directory or named by -E — never one bound elsewhere — else, when neither says, the project's only one; or the one this directory's code is built into.

```text
      --machine <name>  the machine (default: the only one of the environment chosen here or -E's, the project's only one when neither says, or this directory's)
```

### `palbase machines:builds:cancel`

Cancel a machine's build that has not ended: its run is stopped, and the machine serves what it served

```sh
palbase machines:builds:cancel <build> [--machine <name>]
```

A push, a deploy or a deploy hook builds again.
The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

```text
      --machine <name>  the machine (default: the only one of the environment chosen here or -E's, the project's only one when neither says, or this directory's)
```

### `palbase machines:logs`

A machine's log: the last hour, or a window of time (--since, --until); -f follows what it writes next

```sh
palbase machines:logs [name] [-f] [--since <time>] [--until <time>] [--lines <n>] [--search <text>]
```

Besides the machine's own lines: its migration runs' (migration), and what a build printed while its tests ran against it (test) — the error it answered a test with, and that request's id: palbase machines:logs `<name>` --search `<request_id>`.
A window that has ended, read directly: palbase machines:logs `<name>` --since 2026-11-10T05:03:00Z --until 2026-11-10T05:08:00Z --search /products/idea. Its newest lines, as many as --lines, printed oldest first; --until alone reads the hour before it. The log keeps a week.
The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.
Named by none, it is the only machine of the environment chosen for this directory or named by -E — never one bound elsewhere — else, when neither says, the project's only one; or the one this directory's code is built into.

```text
  -f, --follow         keep printing what the machine writes
      --since <time>   from when: an RFC 3339 time with its zone, or how long ago — 10m, 2h, 1d
      --until <time>   until when (not with -f): an RFC 3339 time with its zone, or how long ago — --until 30m ends the window 30 minutes ago
      --lines <n>      how many lines at most (default 200)
      --search <text>  only the lines that hold this text
```

### `palbase machines:deploy`

Build the head of a machine's branch now and roll it out, as a push does

```sh
palbase machines:deploy [name] [--wait]
```

A push to the branch does this by itself; this is for the one GitHub did not deliver, or a build again.
The commit is the branch's head on GitHub: push first.
The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.
Named by none, it is the only machine of the environment chosen for this directory or named by -E — never one bound elsewhere — else, when neither says, the project's only one; or the one this directory's code is built into.

```text
      --wait  follow the build until the machine serves it
```

### `palbase machines:hooks`

A machine's deploy hooks: what each is called, and when it last built — never their URLs

```sh
palbase machines:hooks [--machine <name>]
```

The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

```text
      --machine <name>  the machine (default: the only one of the environment chosen here or -E's, the project's only one when neither says, or this directory's)
```

### `palbase machines:hooks:create`

Make a deploy hook: a URL that builds the machine's branch head when it is POSTed to (a CMS's publish, a schedule)

```sh
palbase machines:hooks:create <name> [--machine <name>]
```

Its URL is printed this once: anyone who holds it builds the machine, so keep it as a secret, and delete the hook if it leaks. A build it asks for is held to the project's builds as a push's is.
A machine has 5 at most.
The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

```text
      --machine <name>  the machine (default: the only one of the environment chosen here or -E's, the project's only one when neither says, or this directory's)
```

### `palbase machines:hooks:delete`

Delete a deploy hook: its URL builds nothing from now on

```sh
palbase machines:hooks:delete <hook id> [--machine <name>]
```

The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

```text
      --machine <name>  the machine (default: the only one of the environment chosen here or -E's, the project's only one when neither says, or this directory's)
```

### `palbase machines:rollback`

Serve an earlier build again (the one before the serving one, or a named one)

```sh
palbase machines:rollback [name] [--to <build>]
```

The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.
Named by none, it is the only machine of the environment chosen for this directory or named by -E — never one bound elsewhere — else, when neither says, the project's only one; or the one this directory's code is built into.

```text
      --to <build>  the build to go back to (default: the last one that served before)
```

### `palbase machines:crons`

The crons a machine runs on a schedule (its app's @Cron classes): when each is next due, on which zone's clocks, and how its last run went

```sh
palbase machines:crons [name]
```

The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.
Named by none, it is the only machine of the environment chosen for this directory or named by -E — never one bound elsewhere — else, when neither says, the project's only one; or the one this directory's code is built into.

### `palbase machines:crons:runs`

A cron's runs, newest first

```sh
palbase machines:crons:runs <cron> [--machine <name>]
```

The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.
Named by none, it is the only machine of the environment chosen for this directory or named by -E — never one bound elsewhere — else, when neither says, the project's only one; or the one this directory's code is built into.

```text
      --machine <name>  the machine (default: the only one of the environment chosen here or -E's, the project's only one when neither says, or this directory's)
```

### `palbase machines:crons:run`

Run a cron now, apart from its schedule — the machine woken for it if asleep

```sh
palbase machines:crons:run <cron> [--machine <name>]
```

The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.
Named by none, it is the only machine of the environment chosen for this directory or named by -E — never one bound elsewhere — else, when neither says, the project's only one; or the one this directory's code is built into.

```text
      --machine <name>  the machine (default: the only one of the environment chosen here or -E's, the project's only one when neither says, or this directory's)
```

### `palbase machines:exec`

Run one command in a machine as it serves and print what it printed — its secrets written over — ending with its exit code

```sh
palbase machines:exec <machine> -- <command> [args…]
```

palbase machines:exec backend -- date, palbase machines:exec backend -- sh -c 'ls /tmp | wc -l': the command runs in a ready copy of the machine (woken first if asleep), under /bin/sh, with no terminal and no input; this command ends with its exit code.
It is killed after 60 s, with what it started (this command then ends with 124), and what it left running in the background is killed when it ends; what it prints comes back up to 1 MiB. Every secret and key the machine starts with, and a password in an address, is written over with `***`.
Who ran what, and how it ended, is kept — never what it printed: palbase machines:execs `<machine>`. In a production environment's machine only a person runs one — signed in, or with their account token — not a key, an organization's token or an environment's.
The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

### `palbase machines:execs`

The commands run in a machine with machines:exec, newest first: who ran which, when, how it ended — never what it printed

```sh
palbase machines:execs <machine>
```

The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

### `palbase machines:crons:pause`

Pause a cron: it is not run until resumed, whatever version of the machine comes up meanwhile

```sh
palbase machines:crons:pause <cron> [--machine <name>]
```

The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.
Named by none, it is the only machine of the environment chosen for this directory or named by -E — never one bound elsewhere — else, when neither says, the project's only one; or the one this directory's code is built into.

```text
      --machine <name>  the machine (default: the only one of the environment chosen here or -E's, the project's only one when neither says, or this directory's)
```

### `palbase machines:crons:resume`

Resume a paused cron: it is due at its next time from now — what it missed is not made up

```sh
palbase machines:crons:resume <cron> [--machine <name>]
```

The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.
Named by none, it is the only machine of the environment chosen for this directory or named by -E — never one bound elsewhere — else, when neither says, the project's only one; or the one this directory's code is built into.

```text
      --machine <name>  the machine (default: the only one of the environment chosen here or -E's, the project's only one when neither says, or this directory's)
```

### `palbase machines:tasks`

The tasks on a machine's queue (its app's @Task classes), newest first: of one state, one type, or all

```sh
palbase machines:tasks [--machine <name>] [--state waiting|running|succeeded|failed|cancelled] [--task <type>] [--limit <n>]
```

The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.
Named by none, it is the only machine of the environment chosen for this directory or named by -E — never one bound elsewhere — else, when neither says, the project's only one; or the one this directory's code is built into.

```text
      --machine <name>  the machine (default: the only one of the environment chosen here or -E's, the project's only one when neither says, or this directory's)
      --state <state>   only tasks in this state
      --task <type>     only tasks of this type
      --limit <n>       the most listed (50; 100 at most)
```

### `palbase machines:tasks:types`

The task types a machine's running version declares, and what each one's queue holds

```sh
palbase machines:tasks:types [name]
```

The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.
Named by none, it is the only machine of the environment chosen for this directory or named by -E — never one bound elsewhere — else, when neither says, the project's only one; or the one this directory's code is built into.

### `palbase machines:tasks:get`

One task on a machine's queue, with what it carries

```sh
palbase machines:tasks:get <task id> [--machine <name>]
```

The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.
Named by none, it is the only machine of the environment chosen for this directory or named by -E — never one bound elsewhere — else, when neither says, the project's only one; or the one this directory's code is built into.

```text
      --machine <name>  the machine (default: the only one of the environment chosen here or -E's, the project's only one when neither says, or this directory's)
```

### `palbase machines:tasks:enqueue`

Put a task on a machine's queue, as its app's Tasks.enqueue does

```sh
palbase machines:tasks:enqueue <type> [--payload '<json>'] [--delay <seconds>] [--key <key>] [--machine <name>]
```

The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.
Named by none, it is the only machine of the environment chosen for this directory or named by -E — never one bound elsewhere — else, when neither says, the project's only one; or the one this directory's code is built into.

```text
      --machine <name>   the machine (default: the only one of the environment chosen here or -E's, the project's only one when neither says, or this directory's)
      --payload <json>   what it carries: a JSON value (64 KiB at most)
      --delay <seconds>  due this many seconds from now (30 days at most)
      --key <key>        put once under this key (held until a day after the task is over)
```

### `palbase machines:tasks:retry`

Put a task that failed back on the queue, due now, with as many attempts again as its type gives

```sh
palbase machines:tasks:retry <task id> [--machine <name>]
```

The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.
Named by none, it is the only machine of the environment chosen for this directory or named by -E — never one bound elsewhere — else, when neither says, the project's only one; or the one this directory's code is built into.

```text
      --machine <name>  the machine (default: the only one of the environment chosen here or -E's, the project's only one when neither says, or this directory's)
```

### `palbase machines:tasks:cancel`

Take a task that is waiting off the queue: it is not run, nor tried again

```sh
palbase machines:tasks:cancel <task id> [--machine <name>]
```

The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.
Named by none, it is the only machine of the environment chosen for this directory or named by -E — never one bound elsewhere — else, when neither says, the project's only one; or the one this directory's code is built into.

```text
      --machine <name>  the machine (default: the only one of the environment chosen here or -E's, the project's only one when neither says, or this directory's)
```

### `palbase machines:contract`

The API a Palbase backend serves (its OpenAPI document), as the platform reads it from the machine

```sh
palbase machines:contract [name]
```

The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.
Named by none, it is the only machine of the environment chosen for this directory or named by -E — never one bound elsewhere — else, when neither says, the project's only one; or the one this directory's code is built into.

### `palbase machines:delete`

Delete a machine of the project, in the environment it is bound to: it stops serving, its address answers nothing

```sh
palbase machines:delete <name>
```

The machine is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

## `hosting`

### `palbase hosting:import`

Import a GitHub repository's directory, as Vercel does: what it is found to be — a static web app, a web app that runs on a server, a backend — is made and built on every push

```sh
palbase hosting:import [-E <env>] [--repo <owner/name>] [--branch <branch>] [--path <dir>] [--name <name>] [--as static|server|backend]
```

Run in a checkout, it reads the repository from origin, the branch from HEAD and the directory from where you are; flags say otherwise.
What it makes is the project's. It is bound to the environment -E names, or to the one chosen for this directory: a person at the terminal is asked which, anyone else names it with -E.
What the directory is, is read on GitHub at the branch's head — its package.json, its framework's configuration, its lockfile, its Node.js version — and printed before anything is made; at a terminal you are asked to go ahead.
static: a site, built as found. server (Next.js, Nuxt, SvelteKit on a server): a machine, and a site of its name with no files whose server it is — its address on the hosting domain, and its CDN. backend: a machine. --as makes it the other way.
A static site's pull requests and other branches, and a web app's pull requests, are previewed from the start — for the project's team alone (hosting:previews:link shares one); a backend's previews are turned on as a machine's are (machines:update --previews).
The environment needs its GitHub link first: palbase github:connect.

```text
      --repo <owner/name>           the GitHub repository (default: this checkout's origin)
      --branch <branch>             the branch whose pushes are built (default: the one checked out)
      --path <dir>                  the directory, from the repository's root (default: this directory's place in it)
      --name <name>                 the site's and the machine's name (default: the directory's, or the repository's at its root)
      --as <static|server|backend>  make it as this, whatever it is found to be
```

### `palbase hosting:deploy`

Deploy a folder as a static site of the project: only the files that changed are sent, and the site serves them at once

```sh
palbase hosting:deploy <folder> [--site <name>] [-E <env>] [--spa | --no-spa]
```

The folder is what your build wrote (dist, build, out, public): every file in it is served, at its path from the folder's root.
The site is opened on its first deploy. --spa answers a path no file answers with /index.html (a single-page app), --no-spa with 404: the site is changed to it when it is not that already.
A folder of one page, index.html, is taken for a single-page app when the site is opened.
The site is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.
One its first deploy opens is the project's too. It is bound to the environment -E names, or to the one chosen for this directory: a person at the terminal is asked which, anyone else names it with -E.

```text
      --site <name>  the site (default: web — that of the environment chosen here or -E's, refused when it is bound elsewhere; with neither, the project's; it answers at the ref of the environment it is bound to)
      --spa          a single-page app: answer every path no file answers with /index.html
      --no-spa       not a single-page app: a path no file answers is 404
```

### `palbase hosting:sites:list`

The project's static sites, each with the environment it is bound to: where each answers and the release it serves

```sh
palbase hosting:sites:list [-E <env>]
```

A project's sites are the project's, each bound to one of its environments and built with its settings and secrets. The list is every environment's you reach; -E lists that environment's alone, as an environment's own token does.

### `palbase hosting:sites:create`

Open a static site of the project — built from GitHub on every push with --repo/--branch, or deployed from a folder (hosting:deploy opens one too)

```sh
palbase hosting:sites:create [name] [-E <env>] [--spa] [--repo <owner/name> --branch <branch> --path <dir>] [--build-command …] [--output <dir>] [--build-env K=V]… [--previews [--preview-forks]] [--server <machine> [--server-path <prefix>]…] [--no-protect-previews]
```

With --branch (and --repo, or in a checkout of a GitHub repository), its branch's head is built at once and on every push: the folder its build writes is served.
With --previews, each pull request against the branch is built too and answers at `<name>-pr<n>-<ref>` until it closes; the pull request is told where.
With --server, a machine of the environment answers what its files do not — the paths --server-path names, or every path: a site with no files whose server is a web app's machine is that app's address and CDN.
Its previews are its team's alone unless --no-protect-previews: hosting:previews:link shares them.
It is bound to the environment -E names, or to the one chosen for this directory: a person at the terminal is asked which, anyone else names it with -E. It is built with that environment's settings and secrets.
The environment needs its GitHub link first: palbase github:connect.

```text
      --spa                        a single-page app: every path no file answers is its /index.html
      --repo <owner/name>          build it from this GitHub repository on every push (default with --branch: this checkout's origin)
      --branch <branch>            the branch whose pushes are built
      --path <dir>                 the site's directory in the repository (default: this directory's place in it)
      --install-command <command>  what installs its packages (default: from its lockfile — pnpm, yarn, npm, bun)
      --build-command <command>    what builds it (default: its package.json's build script)
      --output <dir>               the folder the build writes (default: what its builder writes — dist, build, out, …)
      --build-env <K=V>            a setting the build runs with (repeat it): what its pages are sent (VITE_*), never a secret
      --previews                   build each pull request against its branch into a preview of its own, in this environment with its settings — production's too
      --preview-forks              preview a fork's pull requests without asking (fork protection off): anyone's code runs with this environment's settings and secrets — a person's to do, signed in with palbase login
      --server <machine>           the environment's machine that answers what the site's files do not: its API (--server-path), or every path of a web app that runs on a server (Next.js, Nuxt, SvelteKit) — at the site's addresses, through its CDN
      --server-path <prefix>       a path the server answers, ending in / (repeat it): /api/; none, and it answers every path
      --protect-previews           its previews — its pull requests' and its branches' — are its team's alone: a visitor signs in with Studio, or holds a share link (hosting:previews:link); the default
      --no-protect-previews        anyone with a preview's address opens it
```

### `palbase hosting:sites:update`

Change a site of the project, where it is bound: whether it is a single-page app, where it is built from, what its build runs, its server, who opens its previews

```sh
palbase hosting:sites:update <name> [--spa | --no-spa] [--repo … --branch … --path …] [--no-source] [--build-command …] [--output …] [--build-env K=V]… [--previews | --no-previews] [--preview-forks | --no-preview-forks] [--server <machine>] [--server-path <prefix>]… [--no-server] [--protect-previews | --no-protect-previews] [--app-ads | --no-app-ads]
```

The site is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

```text
      --spa                        a single-page app: every path no file answers is its /index.html
      --no-spa                     not a single-page app: a path no file answers is 404
      --repo <owner/name>          build it from this GitHub repository on every push (default with --branch: this checkout's origin)
      --branch <branch>            the branch whose pushes are built
      --path <dir>                 the site's directory in the repository (default: this directory's place in it)
      --install-command <command>  what installs its packages (default: from its lockfile — pnpm, yarn, npm, bun)
      --build-command <command>    what builds it (default: its package.json's build script)
      --output <dir>               the folder the build writes (default: what its builder writes — dist, build, out, …)
      --build-env <K=V>            a setting the build runs with (repeat it): what its pages are sent (VITE_*), never a secret
      --no-source                  build it from no repository any more: deploy folders alone
      --previews                   build each pull request against its branch into a preview of its own, in this environment with its settings — production's too
      --no-previews                preview no pull request from now on
      --preview-forks              preview a fork's pull requests without asking (fork protection off): anyone's code runs with this environment's settings and secrets — a person's to do, signed in with palbase login
      --no-preview-forks           a fork's pull request waits for an admin to authorize each push (fork protection, the default): previews:authorize
      --server <machine>           the environment's machine that answers what the site's files do not: its API (--server-path), or every path of a web app that runs on a server (Next.js, Nuxt, SvelteKit) — at the site's addresses, through its CDN
      --server-path <prefix>       a path the server answers, ending in / (repeat it): /api/; none, and it answers every path
      --protect-previews           its previews — its pull requests' and its branches' — are its team's alone: a visitor signs in with Studio, or holds a share link (hosting:previews:link); the default
      --no-protect-previews        anyone with a preview's address opens it
      --no-server                  no machine answers for it any more: its files answer every path
      --app-ads                    with no app-ads.txt of its own, it leads to Palbase's, which names who sells your apps' ads (palbase ads:app-ads); a network you use beside Palbase goes into a file of your own
      --no-app-ads                 its /app-ads.txt is its own files' alone
```

### `palbase hosting:sites:move`

Bind a site to another environment of the project: its files go with it, and it answers throughout

```sh
palbase hosting:sites:move <name> --to <env>
```

Its files and releases are copied to the new environment while it serves on, then it is the new environment's, in a few seconds: its address names it (`<name>-<its ref>`), and the one it had keeps working, for good. Its domains of its own move with it and answer throughout.
Its pull requests' previews are closed: a new push opens them there. A build of it going on is stopped and built again there; its GitHub link is made in the new environment when it has none.
It moves out of the environment it is bound to; -E picks it where two environments hold its name.
It needs the admin role in both environments, and the new environment room for it: a site more, its files, its domains.

```text
      --to <env>  the environment of the project it moves to (its slug)
```

### `palbase hosting:sites:delete`

Delete a site of the project, in the environment it is bound to: its addresses serve nothing from now on

```sh
palbase hosting:sites:delete <name>
```

The site is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

### `palbase hosting:releases`

A site's releases, newest first: the ten newest are kept to return to

```sh
palbase hosting:releases [--site <name>]
```

The site is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

```text
      --site <name>  the site (default: web — that of the environment chosen here or -E's, refused when it is bound elsewhere; with neither, the project's)
```

### `palbase hosting:rollback`

Serve an earlier release of a site again, at once (the one before the serving one, or a named one)

```sh
palbase hosting:rollback [--site <name>] [--to <release id | #number>]
```

The site is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

```text
      --site <name>   the site (default: web — that of the environment chosen here or -E's, refused when it is bound elsewhere; with neither, the project's)
      --to <release>  the release: its id, or its number (#3)
```

### `palbase hosting:builds`

A site's newest builds (a site built from GitHub), or one with its log

```sh
palbase hosting:builds [build] [--site <name>] [--wait]
```

The site is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

```text
      --site <name>  the site (default: web — that of the environment chosen here or -E's, refused when it is bound elsewhere; with neither, the project's)
      --wait         with a build: follow it until it ends
```

### `palbase hosting:build`

Build a site's branch head now and serve it, as a push does — following the build to its end, its log as it grows

```sh
palbase hosting:build [--site <name>] [--no-wait]
```

It ends as the build does: 0 once the site serves it (its address printed), 1 when it failed, was cancelled or skipped — the site serves what it served.
Where its environment waits for a commit's checks or for a member's approval, the build waits first, and what for is said.
Ctrl-C stops following it, not the build: hosting:builds:cancel cancels it.
The site is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

```text
      --site <name>  the site (default: web — that of the environment chosen here or -E's, refused when it is bound elsewhere; with neither, the project's)
      --no-wait      ask for the build and end: hosting:builds follows it
```

### `palbase hosting:builds:cancel`

Cancel a site's build that has not ended: its run is stopped, and the site serves what it served

```sh
palbase hosting:builds:cancel <build> [--site <name>]
```

A push, a deploy or a deploy hook builds again.
The site is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

```text
      --site <name>  the site (default: web — that of the environment chosen here or -E's, refused when it is bound elsewhere; with neither, the project's)
```

### `palbase hosting:hooks`

A site's deploy hooks: what each is called, and when it last built — never their URLs

```sh
palbase hosting:hooks [--site <name>]
```

The site is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

```text
      --site <name>  the site (default: web — that of the environment chosen here or -E's, refused when it is bound elsewhere; with neither, the project's)
```

### `palbase hosting:hooks:create`

Make a deploy hook: a URL that builds the site's branch head when it is POSTed to (a CMS's publish, a schedule)

```sh
palbase hosting:hooks:create <name> [--site <name>]
```

Its URL is printed this once: anyone who holds it builds the site, so keep it as a secret, and delete the hook if it leaks. A build it asks for is held to the project's builds as a push's is.
A site has 5 at most.
The site is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

```text
      --site <name>  the site (default: web — that of the environment chosen here or -E's, refused when it is bound elsewhere; with neither, the project's)
```

### `palbase hosting:hooks:delete`

Delete a deploy hook: its URL builds nothing from now on

```sh
palbase hosting:hooks:delete <hook id> [--site <name>]
```

The site is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

```text
      --site <name>  the site (default: web — that of the environment chosen here or -E's, refused when it is bound elsewhere; with neither, the project's)
```

### `palbase hosting:previews`

A site's previews — its pull requests' and its other branches' — newest first: where each answers, and whether it is built

```sh
palbase hosting:previews [--site <name>]
```

A branch's preview answers at `<name>-git-<branch>-<ref>` from its first push while the site previews, until the branch is deleted or a month passes with no push.
The site is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

```text
      --site <name>  the site (default: web — that of the environment chosen here or -E's, refused when it is bound elsewhere; with neither, the project's)
```

### `palbase hosting:previews:authorize`

Build a fork's pull request's preview of a site: its code runs with this environment's settings and secrets

```sh
palbase hosting:previews:authorize <pull request> [--site <name>]
```

A pull request from a fork waits for an admin of the environment (fork protection): look at what it changes first. The head shown is the one built; a push since asks again.
A person authorizes it, signed in with palbase login: an environment's token (PALBASE_TOKEN) cannot.
The site is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

```text
      --site <name>  the site (default: web — that of the environment chosen here or -E's, refused when it is bound elsewhere; with neither, the project's)
```

### `palbase hosting:previews:links`

A site's share links that have not ended: each opens its protected previews to whoever holds it — never their tokens

```sh
palbase hosting:previews:links [--site <name>]
```

The site is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

```text
      --site <name>  the site (default: web — that of the environment chosen here or -E's, refused when it is bound elsewhere; with neither, the project's)
```

### `palbase hosting:previews:link`

Make a share link of a site's protected previews: whoever holds it opens any of them, for 1 to 30 days

```sh
palbase hosting:previews:link [--site <name>] [--name <name>] [--days <1-30>]
```

Its token is printed this once: add `?_palbase_pass=<token>` to any preview's address and the preview opens — for a reviewer, a client, a test run. hosting:previews:unlink closes the previews to it at once.
A site has 20 at most.
The site is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

```text
      --site <name>  the site (default: web — that of the environment chosen here or -E's, refused when it is bound elsewhere; with neither, the project's)
      --name <name>  what it is for, as the links are listed: who holds it (64 at most)
      --days <days>  how many days it opens the previews, 1 to 30 (default: 7)
```

### `palbase hosting:previews:unlink`

Delete a share link: the site's previews close to it at once

```sh
palbase hosting:previews:unlink <link id> [--site <name>]
```

The site is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

```text
      --site <name>  the site (default: web — that of the environment chosen here or -E's, refused when it is bound elsewhere; with neither, the project's)
```

### `palbase hosting:previews:pass`

An address that opens one of a site's protected previews in your browser, as you: for 12 hours

```sh
palbase hosting:previews:pass <preview url> [--site <name>]
```

The address is the preview's, with a pass of yours in its query: opened in a browser, the preview keeps it in a cookie of its own and opens for 12 hours. A team member's alone — share links (hosting:previews:link) are for others.
The site is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

```text
      --site <name>  the site (default: web — that of the environment chosen here or -E's, refused when it is bound elsewhere; with neither, the project's)
```

### `palbase hosting:domains`

A site's own domains: whether each answers, and what its DNS still needs

```sh
palbase hosting:domains [--site <name>]
```

The site is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

```text
      --site <name>  the site (default: web — that of the environment chosen here or -E's, refused when it is bound elsewhere; with neither, the project's)
```

### `palbase hosting:domains:add`

Have a site answer at a domain of your own too (www.example.com, or example.com — with its www)

```sh
palbase hosting:domains:add <host> [--site <name>] [--primary www|apex | --only] [--redirect-status 301|302|307|308]
```

It answers once its DNS points at the platform and says it is the environment's the site is bound to (the TXT record): both are printed.
At an apex (example.com) its www is added too, and one redirects to the other, as Vercel does: the apex to www.example.com unless --primary apex; --only adds the domain alone.
An apex takes an A record at the platform's address, which any DNS host has; a subdomain a CNAME. A domain is one environment's until it is removed there.
The site is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

```text
      --site <name>             the site (default: web — that of the environment chosen here or -E's, refused when it is bound elsewhere; with neither, the project's)
      --primary <www|apex>      at an apex: the address visitors end up at, the other redirecting to it (default: www)
      --only                    add the domain alone: no www, no redirect
      --redirect-status <code>  the redirect's status: 301, 302, 307 or 308 (default: 308)
```

### `palbase hosting:domains:redirect`

Send a domain's visitors to another domain of the site's — the same path and query there — or, with --none, have it answer itself

```sh
palbase hosting:domains:redirect <host> (--to <host> [--status 301|302|307|308] | --none) [--site <name>]
```

It holds at once. A domain redirects to one that answers itself, and one others redirect to answers itself.
The site is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

```text
      --site <name>    the site (default: web — that of the environment chosen here or -E's, refused when it is bound elsewhere; with neither, the project's)
      --to <host>      another domain of the site's
      --status <code>  301, 302, 307 or 308 (default: 308)
      --none           redirect nowhere: the domain answers itself
```

### `palbase hosting:domains:remove`

Stop a site answering at a domain: at once, and another environment may add it

```sh
palbase hosting:domains:remove <host> [--site <name>]
```

The site is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

```text
      --site <name>  the site (default: web — that of the environment chosen here or -E's, refused when it is bound elsewhere; with neither, the project's)
```

## `domains`

### `palbase domains:search`

Whether a domain name is free, what it costs to register and to renew, and the free names near it and under other endings

```sh
palbase domains:search <name> [--page <number>] [--org <org>]
```

Takes a whole name (example.com) or a word (example). It takes no project and no card, and changes nothing.
A price is before tax: domains:buy shows the whole of it before anything is charged.
The best-known endings come first; --page 2 and on has the others.

```text
      --page <number>  which page of endings to look at (default: the first)
      --org <org>      the organization (name or id; the one of the project chosen here, or your only one)
```

### `palbase domains:buy`

Buy a domain name and connect it to a site or a machine: the whole offer is shown first, and a person's yes alone charges

```sh
palbase domains:buy <name> [--site <name> | --machine <name> | --org <org>] [--primary www|apex | --only] [--dry-run]
```

The offer says how long the name is registered for — a year under most endings — what it connects to, whom it is registered to, which account and card pay, the price with its tax, what renewing it costs, the DNS it writes and what its hosts add to the project's bill. Then each thing it asks is asked by itself, no being the answer to an empty line: the purchase, the registration terms and the registry's own, renewing it, and — for a Free project — moving to Pay as you go.
Some registries have to be told more of whom the name is registered to, like a date of birth or a company number: that is asked here, first.
A card or a registrant that is missing is given on its page in Studio, which is opened: neither is typed here.
Nobody but a person at the terminal buys. With --yes, --non-interactive or no terminal the order is made and waits for a person in Studio: the command ends with approval_required, the order's id and its page (exit 1).
It follows the order until the name is registered. Ctrl-C ends the following, not the purchase: domains:resume goes on with it, from any computer.

Examples:
palbase domains:buy example.com                                       for the only site or machine of this directory's project
palbase domains:buy example.com -P shop --site web                    for one named
palbase domains:buy example.com --org acme                            for the organization, connected to nothing yet
palbase domains:buy example.com -P shop --site web --dry-run --json   the offer alone
palbase domains:buy example.com -P shop --site web --yes --json       for a script or an agent: a person approves it in Studio

```text
      --site <name>         the site it leads to (default: the only site or machine there is)
      --machine <name>      the machine it leads to
      --org <org>           the organization (name or id) to buy it for, connected to nothing yet
      --primary <www|apex>  the address visitors end up at, the other redirecting to it (default: www)
      --only                connect the name alone: no www, no redirect
      --dry-run             show the offer: order nothing, change nothing
```

### `palbase domains:orders`

An organization's domain purchases, the newest first: what became of the money, the registration and the connection of each

```sh
palbase domains:orders [--org <org>]
```

A renewal is among them. With -P, those for that project alone.

```text
      --org <org>  the organization (name or id; the one of the project chosen here, or your only one)
```

### `palbase domains:resume`

Go on with a purchase, from any computer: approve the order that waits for it, or follow the one under way until the name is registered

```sh
palbase domains:resume <order> [--org <org>]
```

An order nobody approved yet is shown its offer as it is now, and asked about as domains:buy asks.

```text
      --org <org>  the organization (name or id; the one of the project chosen here, or your only one)
```

### `palbase domains:status`

Where a domain name or its order stands: the payment, the registration, the registrant's e-mail address, the DNS and the HTTPS of each host, each by itself

```sh
palbase domains:status (<name> | --order <order>) [--wait] [--org <org>]
```

It looks once and ends with 0, whatever is still on its way. --wait looks until the name answers over HTTPS — or, leading to nothing, is registered — for 30 minutes at most, and ends with 0 for that alone.
Ctrl-C ends the looking, not what is looked at.

```text
      --order <order>  an order, by its id, in place of a name
      --wait           look until it is over
      --org <org>      the organization (name or id; the one of the project chosen here, or your only one)
```

### `palbase domains:connect`

Have a domain name you bought here, or a subdomain of it, lead to a site, a machine or a whole environment: its DNS records and its certificate are seen to

```sh
palbase domains:connect <name> [--site <name> | --machine <name> | --api] [--primary www|apex | --only]
```

The name itself leads to one site or machine, its www with it, and connecting it again moves it. The first time, the environment's API and sign-in answer at `api.<name>` too.
A subdomain leads to what it is given to, whatever the name leads to: -P and -E name another project or environment.

Examples:
palbase domains:connect example.com --site web
palbase domains:connect staging.example.com --site web-staging
palbase domains:connect api.staging.example.com --api -E staging

```text
      --site <name>         the site it leads to (default: the only site or machine there is)
      --machine <name>      the machine it leads to
      --api                 a subdomain: the environment itself, its whole API and its sign-in
      --primary <www|apex>  the name itself: the address visitors end up at, the other redirecting to it (default: as it is, www at first)
      --only                the name itself: it alone, no www, no redirect
```

### `palbase domains:disconnect`

Have a domain name you bought here, or a subdomain of it, lead nowhere: the records Palbase wrote for it are taken out, and the name stays yours

```sh
palbase domains:disconnect <name> [--org <org>]
```

The name itself takes its www with it, and leaves its other subdomains where they lead.
A subdomain an environment signs its people in at stays until sign-in is moved: palbase auth:domains:use.

```text
      --org <org>  the organization (name or id; the one of the project chosen here, or your only one)
```

### `palbase domains:dns`

The DNS records of a domain name you bought here: your own, and those Palbase writes for what it leads to

```sh
palbase domains:dns <name> [--org <org>]
```

```text
      --org <org>  the organization (name or id; the one of the project chosen here, or your only one)
```

### `palbase domains:dns:add`

Add a DNS record to a domain name you bought here, or the ones Google Workspace's mail takes

```sh
palbase domains:dns:add <name> (<host> <type> <value> [--ttl <seconds>] | --google-workspace [--verification <text>]) [--org <org>]
```

`<host>` is @ for the name itself, www for a host under it. An MX or SRV value begins with its priority.
--google-workspace adds Google's mail server and the record that lets it send as the name, where its mail goes nowhere else.

Examples:
palbase domains:dns:add example.com @ TXT "some-verification=abc"
palbase domains:dns:add example.com @ MX "10 mail.example.net"
palbase domains:dns:add example.com --google-workspace --verification google-site-verification=abc

```text
      --ttl <seconds>        how long others remember it (default: 3600)
      --google-workspace     the records Google Workspace's mail takes
      --verification <text>  with --google-workspace: the text Google asks for to see that the name is yours
      --org <org>            the organization (name or id; the one of the project chosen here, or your only one)
```

### `palbase domains:dns:remove`

Take one of your own DNS records out of a domain name you bought here

```sh
palbase domains:dns:remove <name> <host> <type> [<value>] [--org <org>]
```

As palbase domains:dns shows it. The value is needed only where the host has several records of the type.

```text
      --org <org>  the organization (name or id; the one of the project chosen here, or your only one)
```

### `palbase domains:renew`

Renew a domain name you bought here once, now: what it costs and until when it is kept is shown first, and a person's yes alone charges

```sh
palbase domains:renew <name> [--dry-run] [--org <org>]
```

Most registries take a renewal at any time; some take it in the last weeks alone, and the day it can be done from is said.
A renewal cannot be cancelled or refunded. One the registrar refuses is given back in full.
It follows the renewal until it is done. Ctrl-C ends the following, not the renewal.
To have a name renewed by itself: palbase domains:auto-renew `<name>` on

```text
      --dry-run    show what it costs: renew nothing
      --org <org>  the organization (name or id; the one of the project chosen here, or your only one)
```

### `palbase domains:auto-renew`

Have a domain name you bought here renewed by itself each time it ends, or not any more

```sh
palbase domains:auto-renew <name> on|off [--org <org>]
```

On: a person agrees to the most a renewal may cost, charged to the card of the account that pays about 25 days before the name's last day. It is mailed two weeks before that.
Off: the name ends on its last day, and its site stops answering there.

```text
      --org <org>  the organization (name or id; the one of the project chosen here, or your only one)
```

## `databases`

### `palbase databases:sizes`

The database sizes, and which of them this environment may open now

```sh
palbase databases:sizes
```

A size that never sleeps holds the storage its database says — databases:create --storage, 1 GB or a multiple of 5, up to 4,000 — or the size's own: its price is its CPU and memory, and its storage is billed beside it by the GB-month past its first GB. free and hobby hold their size's.

### `palbase databases:list`

The project's databases, each with the environment that keeps it: size, state, how full

```sh
palbase databases:list [-E <env>]
```

A project's databases are the project's: any machine of the project may be given one, whichever environment keeps it (machines:update --db). The list is every environment's you reach; -E lists that environment's alone, as an environment's own token does.

### `palbase databases:get`

A database of the project in full: the environment that keeps it, and how to connect to it

```sh
palbase databases:get <name>
```

The database is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

### `palbase databases:create`

Open a database of the project, kept by one of its environments; its passwords are kept on this computer (the platform shows them once)

```sh
palbase databases:create [name] [-E <env>] [--copy-of <database>] [--size <size>] [--storage <GB>] [--storage-autoscaling] [--allow <ip/cidr,…>] [--backup-days <n>] [--show-passwords]
```

It is bound to the environment -E names, or to the one chosen for this directory: a person at the terminal is asked which, anyone else names it with -E. It is counted and paid for there; any machine of the project may be given it.
A size that never sleeps holds the storage --storage says — 1 GB or a multiple of 5, up to 4,000 — or the size's own, billed by the GB-month past its first (palbase databases:sizes); with --storage-autoscaling it grows by half when 90% full. free and hobby hold their size's.
--copy-of makes it a copy of another database of the same environment, as that one is now: its rows, its schema and its roles. The other serves on, nothing of it changes, and the copy goes its own way: its passwords, its address and its backups are its own. It is made in minutes, from the other's backups: a database opened minutes ago is copied once it has its first. It takes the other's size unless --size says one that holds as much.

```text
      --copy-of <database>   start with what another database of the environment holds now (default: empty)
      --size <size>          its size (palbase databases:sizes lists what is open; default: free, or the size of the one it copies)
      --storage <GB>         what it holds, in GB: 1 or a multiple of 5, up to 4,000 (default: its size's) — a size that never sleeps
      --storage-autoscaling  grow its storage by itself: by half when 90% full, six hours at least apart (default: off, read-only once full)
      --allow <list>         who may connect, as addresses or CIDRs, comma-separated (default: anyone with the password)
      --backup-days <n>      how many days of backups to keep, 1 to 35
      --show-passwords       print the passwords too (they are kept on this computer either way)
```

### `palbase databases:update`

Change a project database's size, its storage, who may connect to it, or how long its backups are kept

```sh
palbase databases:update <name> [--size <size>] [--storage <GB>] [--storage-autoscaling|--no-storage-autoscaling] [--allow <list>|""] [--backup-days <n>] [--wait]
```

A new size is taken at once and the database moves to it serving on (palbase databases:sizes lists them): its sessions on the direct port end once, when its primary moves, and new logins wait a few seconds then.
--storage grows what a size that never sleeps holds, where it is, serving on: more than it holds, 1 GB or a multiple of 5, up to 4,000 — never less, and six hours at least after it last grew. It keeps it through a change of size.
The database is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

```text
      --size <size>             the size to move it to
      --storage <GB>            what it holds, grown, in GB: 1 or a multiple of 5, up to 4,000
      --storage-autoscaling     grow its storage by itself: by half when 90% full, six hours at least apart
      --no-storage-autoscaling  grow it only when asked: read-only once full
      --allow <list>            who may connect (comma-separated addresses or CIDRs); "" for anyone with the password
      --backup-days <n>         how many days of backups to keep, 1 to 35
      --wait                    with --size: follow the move until it serves at the new size
```

### `palbase databases:password:reset`

Make a project database role's password new; it is kept on this computer, the old one stops working

```sh
palbase databases:password:reset <name> --role owner|app [--show-password]
```

The app role's new password reaches the machines given the database as they roll out with it; they keep serving.
The database is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

```text
      --role <role>    owner (migrations, the console) or app (what the machines use)
      --show-password  print it too
```

### `palbase databases:restore`

Bring a database of the project back to a moment of its backups

```sh
palbase databases:restore <name> --to <time>
```

The database is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

```text
      --to <time>  the moment, as an RFC 3339 time (2026-10-08T12:00:00Z)
```

### `palbase databases:move`

Bind a database to another environment of the project: its data stays as it is, and it answers throughout

```sh
palbase databases:move <name> --to <env>
```

Nothing is copied: the database keeps its data where it is and answers throughout. In a moment it is the new environment's — what it is counted and paid for from then on, its host (`<name>-<its ref>`) — and the host it had keeps working, for good. The machines given it are rolled out to the new host.
Its migrations are the machines' of the environment that keeps it: the machines that run them move with it with --with-machines (each once the database has, its migrations theirs there); without it, such a move is refused, naming them.
It moves out of the environment that keeps it; -E picks it where two environments hold its name.
It needs the admin role in both environments, and the new environment room for it as for a database opened there. The passwords this computer holds for it go with it.

```text
      --to <env>       the environment of the project it moves to (its slug)
      --with-machines  move the machines that run its migrations with it
```

### `palbase databases:delete`

Delete a database of the project (the platform keeps it 7 days to take back)

```sh
palbase databases:delete <name>
```

The database is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

### `palbase databases:undelete`

Take back a database of the project deleted in the last 7 days

```sh
palbase databases:undelete <name>
```

The database is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

### `palbase databases:purge`

Delete a deleted database of the project for good, now

```sh
palbase databases:purge <name>
```

The database is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.

## `db`

### `palbase db:url`

A project database's connection address, for any tool (Prisma, Drizzle, pg_dump, a GUI)

```sh
palbase db:url [name] [--role owner|app] [--pooled] [--with-password]
```

The database is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.
Named by none, it is the only database of the environment chosen for this directory or named by -E — never one bound elsewhere — else, when neither says, the project's only one.
Without --with-password the address holds no password: give the tool PGPASSWORD, or pass --with-password and keep the line out of your history.
The address asks for a checked certificate (sslmode=verify-full). Node drivers check it against the system's roots by themselves; psql, pg_dump and other libpq tools do only with PGSSLROOTCERT=system (Postgres 16+). The address does not say so itself: a driver that sends what it does not know to the server (postgres.js) would be refused.

```text
      --role <role>    owner (migrations, dumps) or app (what the machines use); default owner
      --pooled         the pooled port (transaction pooling): for an app's many short connections
      --with-password  put the password in the address
```

### `palbase db:shell`

Psql on a database of the project (it wakes if asleep); -c runs one statement and ends

```sh
palbase db:shell [name] [--role owner|app] [--command <sql>]
```

The database is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.
Named by none, it is the only database of the environment chosen for this directory or named by -E — never one bound elsewhere — else, when neither says, the project's only one.

```text
      --role <role>    owner (migrations, dumps) or app (what the machines use); default owner
  -c, --command <sql>  run this and end
```

### `palbase db:dump`

A copy of a database of the project (pg_dump's custom format), as its owner

```sh
palbase db:dump [name] [--file <path>] [--schema-only]
```

The database is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.
Named by none, it is the only database of the environment chosen for this directory or named by -E — never one bound elsewhere — else, when neither says, the project's only one.

```text
      --file <path>  where to write it (default <database>-<time>.dump)
      --schema-only  its structure, not its data
```

### `palbase db:restore`

Load a dump into a database of the project, as its owner: a custom-format dump (pg_restore) or a .sql file (psql)

```sh
palbase db:restore <file> [--db <name>] [--clean]
```

A database Palbase did not make is taken over by its first release: its tables stay as they are (palbase db:pull writes their schema files).
The database is the project's: the command acts in the environment it is bound to. -E picks it where two environments hold its name, and is refused when it names another.
Named by no --db, it is the only database of the environment chosen for this directory or named by -E, else, when neither says, the project's only one.

```text
      --db <name>  the database (default: the environment's only one — chosen here or -E's — else the project's)
      --clean      drop what the dump makes before making it again
```

### `palbase db:copy`

Copy the data of a database one environment of the project keeps into a database another keeps

```sh
palbase db:copy --from <env> --to <env> [--db <name>] [--to-db <name>]
```

A database is the project's, bound to one environment: --db is one --from keeps, --to-db one --to keeps — each its environment's only one when it is not named.
The target is overwritten with the source: what it held of the same tables goes (pg_restore --clean).
An encrypted field (.encrypted(), palbase/server's fields) is copied as •••, sealed with the target's keys: one environment's values never land readable in another.

```text
      --from <env>    the environment copied from (slug)
      --to <env>      the environment copied into (slug)
      --db <name>     the database --from keeps (default: its only one)
      --to-db <name>  the database --to keeps (default: its only one)
```

### `palbase db:plan`

What a start of the app's schema would do to a database, and what it would refuse — nothing is changed

```sh
palbase db:plan [--url <postgres-url> | --db <name>] [--check]
```

--check ends with 1 when the schema would be refused: run it in CI before a push to production (-E main).

```text
      --url <postgres-url>  a database of your own (a local Postgres 18): the schema goes in it at once
      --db <name>           a database of the project, acted on where it is bound (default: the only one of the environment chosen here or -E's, else, when neither says, the project's)
      --entry <file>        the app's entry, what it is started with (default src/main.ts)
      --check               end with 1 when the plan has refusals
```

### `palbase db:status`

A database's Palgres ledger: the version serving, and the migration open and who opened it

```sh
palbase db:status [--url <postgres-url> | --db <name>]
```

```text
      --url <postgres-url>  a database of your own (a local Postgres 18): the schema goes in it at once
      --db <name>           a database of the project, acted on where it is bound (default: the only one of the environment chosen here or -E's, else, when neither says, the project's)
      --entry <file>        the app's entry, what it is started with (default src/main.ts)
```

### `palbase db:push`

Try the app's schema on a database: your own one at once, the environment's beside the version serving

```sh
palbase db:push [--url <postgres-url> | --db <name>] [--reset]
```

On a database of your own (--url) the migration is started and completed at once; a refused one can --reset (its data goes, the schema is made anew).
On the environment's database it is only started: the release serving goes on with its version, your backend with yours; the next release completes it, or takes its place.
One migration is open at a time: yours is replaced by your next push; another developer's or a release's is said, and yours waits.
Production's schema changes with its releases alone: db:push refuses it (db:plan -E main shows what a release would do).

```text
      --url <postgres-url>  a database of your own (a local Postgres 18): the schema goes in it at once
      --db <name>           a database of the project, acted on where it is bound (default: the only one of the environment chosen here or -E's, else, when neither says, the project's)
      --entry <file>        the app's entry, what it is started with (default src/main.ts)
      --reset               with --url: make the schema anew, its data gone
```

### `palbase db:migrate`

A migration step by hand: start, complete or rollback — for a database whose app runs elsewhere, or to finish one

```sh
palbase db:migrate <start|complete|rollback> [--url <postgres-url> | --db <name>]
```

An app that is not one of the environment's machines: start, release the app, then complete once the old one is gone (pgroll's way).

```text
      --url <postgres-url>  a database of your own (a local Postgres 18): the schema goes in it at once
      --db <name>           a database of the project, acted on where it is bound (default: the only one of the environment chosen here or -E's, else, when neither says, the project's)
      --entry <file>        the app's entry, what it is started with (default src/main.ts)
```

### `palbase db:pull`

Write the schema files (`src/db/*.ts` or `db/*.ts`) of what a database holds: to take a database over

```sh
palbase db:pull [--url <postgres-url> | --db <name>] [--dir <dir>]
```

Its first release then takes the database over: the tables stay as they are, nothing is copied.

```text
      --url <postgres-url>  a database of your own (a local Postgres 18): the schema goes in it at once
      --db <name>           a database of the project, acted on where it is bound (default: the only one of the environment chosen here or -E's, else, when neither says, the project's)
      --entry <file>        the app's entry, what it is started with (default src/main.ts)
      --dir <dir>           where db/ is written (default: src when src/ exists, else here)
```

### `palbase db:seed`

Run src/db/seed.ts (or db/seed.ts) against a database that is not production

```sh
palbase db:seed [--url <postgres-url> | --db <name>] [--file <path>]
```

```text
      --url <postgres-url>  a database of your own (a local Postgres 18): the schema goes in it at once
      --db <name>           a database of the project, acted on where it is bound (default: the only one of the environment chosen here or -E's, else, when neither says, the project's)
      --entry <file>        the app's entry, what it is started with (default src/main.ts)
      --file <path>         the seed script (default src/db/seed.ts when present, else db/seed.ts)
```

### `palbase db:types`

Write the app's tables into palbase/palbase-env.d.ts as types — rows, inserts, unique keys and relations both ways (with, has) — from its schema files

```sh
palbase db:types [--entry <file>] [--file <path>]
```

`Database.public.<table>` and `Database.<schema>.<table>` are typed from them with no import and no generic — the relations of a foreign key to another file's table too, which a schema's own type (TablesOf) cannot see: an app that declares Tables with TablesOf leaves that out once it has these. palbase init --db writes the block of its starter schema; run db:types again when a schema changes.
No database is asked: the app is started in its types mode, which reads its schema files and writes nothing else. Only the block between the palbase:env markers is written; run it again when a schema changes.

```text
      --entry <file>  the app's entry, what it is started with (default src/main.ts)
      --file <path>   the file (default palbase/palbase-env.d.ts)
```

## `access`

### `palbase access:schema:set`

Puts an access schema into a database: its types, relations and permissions, compiled into the database's own views and row policies

```sh
palbase access:schema:set <file> [--url <postgres-url> | --db <name>] [--dry-run] [--drop-relationships]
```

The schema is a text of its own (type / table / relation / permission / rows): the docs page "Access" writes it out. `-` reads it from the input.
It is checked against the database as it is — a table or a column the schema names that is not there is refused, and nothing changes — and applied in one transaction as the tables' owner.
The database needs nothing of Palgres or the backend framework: any backend asks through SQL (access.check, access.objects, access.subjects, the `access.<type>__<name>` views).
A schema that no longer keeps a relation which has relationships is refused, unless --drop-relationships takes them away.

```text
      --url <postgres-url>  a database of your own (a local Postgres), by its address
      --db <name>           a database of the project, acted on where it is bound (default: the environment's only one)
      --dry-run             say what would change, change nothing
      --drop-relationships  take away the relationships of relations the schema no longer keeps
```

### `palbase access:schema:get`

The access schema a database answers from, as its text

```sh
palbase access:schema:get [--url <postgres-url> | --db <name>]
```

```text
      --url <postgres-url>  a database of your own (a local Postgres), by its address
      --db <name>           a database of the project, acted on where it is bound (default: the environment's only one)
```

### `palbase access:test`

Holds an access schema to a file of expected answers: ends with 1, naming each expectation it breaks — no database is asked

```sh
palbase access:test <file>
```

The file is JSON: the schema it is about ("schema": a path beside it, or "schema_text"), rows ("tables"), relationships ("type:id#relation@user:id") and what is expected ("expect").
A relationship for everyone is written `"type:id#relation@user:*"` (every signed-in user) or "@public"; one that ends, { "is": "type:id#relation@user:id", "until": "2026-12-01T00:00:00Z" } — and "now" is the moment the file is asked at.
An expectation is { subject, can / cannot, on: "type:id" }, { subject, holds, of: "type", exactly: [ids] } or { who: "permission", on: "type:id", exactly: [subjects] }.
"visitor": true stands in place of "subject" for somebody who has not signed in; { open: "permission", on: "type:id", to: "public" | "users" | "visitors" | "nobody" } expects how wide a name is open.
Run it in CI before a schema is deployed: a change that opens or closes something nobody meant fails there.

### `palbase access:check`

Whether a subject holds a relation or a permission on an object, as the database answers it

```sh
palbase access:check <subject> <permission> <type:id> [--url <postgres-url> | --db <name>]
```

Ends with 0 when it does and 1 when it does not; a name the schema does not have is refused.

```text
      --url <postgres-url>  a database of your own (a local Postgres), by its address
      --db <name>           a database of the project, acted on where it is bound (default: the environment's only one)
```

### `palbase access:objects`

The objects of a type a subject holds a relation or a permission on

```sh
palbase access:objects <subject> <permission> <type> [--url <postgres-url> | --db <name>]
```

```text
      --url <postgres-url>  a database of your own (a local Postgres), by its address
      --db <name>           a database of the project, acted on where it is bound (default: the environment's only one)
```

### `palbase access:subjects`

The subjects that hold a relation or a permission on an object — and whether it is open to everyone

```sh
palbase access:subjects <permission> <type:id> [--url <postgres-url> | --db <name>]
```

The subjects are those something names: a relationship of their own, a column, a group they are in.
What is open to everyone names nobody, and is said on a line of its own: to every signed-in user (`user:*`), to everyone, signed in or not (public) — or to who has not signed in alone, where the schema takes it from every signed-in user.

```text
      --url <postgres-url>  a database of your own (a local Postgres), by its address
      --db <name>           a database of the project, acted on where it is bound (default: the environment's only one)
```

### `palbase access:relationships:list`

The relationships a database keeps: who is what of which object

```sh
palbase access:relationships:list [--object <type:id>] [--subject <user:id>] [--relation <name>] [--limit <n>] [--url <postgres-url> | --db <name>]
```

Only what is given and taken through access is listed; a relation the schema reads from a column of a table is that table's row.
One given until a moment is listed with it, until it has ended: what has ended is in the history (access:history).

```text
      --url <postgres-url>  a database of your own (a local Postgres), by its address
      --db <name>           a database of the project, acted on where it is bound (default: the environment's only one)
      --object <type:id>    of this object (or of every object of a type: type:*)
      --subject <user:id>   given to this subject (user:<id>, an object <type>:<id>, user:* or public)
      --relation <name>     of this relation
      --limit <n>           at most this many (default 100, at most 1000)
```

### `palbase access:relationships:grant`

Gives a subject a relation on an object

```sh
palbase access:relationships:grant <type:id> <relation> <user:id | type:id | user:* | public> [--until <when>] [--by <who>] [--url <postgres-url> | --db <name>]
```

The object must be there (its row, where its type has a table), and the relation one the schema keeps and gives to that kind of subject.
`user:*` gives it to every signed-in user and public to everyone, signed in or not — one relationship, where the schema says the relation takes them (relation viewer: user | `user:*` | public).
--until gives it until a moment: a length of time from now (90s, 30m, 12h, 30d, 2w) or the moment itself (2026-12-01T00:00:00Z). It stops holding at that moment by itself, and the history says so.
Given again while it is held, it takes the end said now — none, without --until.
The history records it, with who did it: --by, or `cli:<your email>`.

```text
      --url <postgres-url>  a database of your own (a local Postgres), by its address
      --db <name>           a database of the project, acted on where it is bound (default: the environment's only one)
      --until <when>        the moment it ends: from now (90s, 30m, 12h, 30d, 2w) or a moment (2026-12-01T00:00:00Z)
      --by <who>            who the history says did it (default cli:<your email>)
```

### `palbase access:relationships:revoke`

Takes a relation on an object away from a subject

```sh
palbase access:relationships:revoke <type:id> <relation> <user:id | type:id | user:* | public> [--by <who>] [--url <postgres-url> | --db <name>]
```

What is taken stops holding with the statement that takes it.
`user:*` and public take back what was given to everyone; what somebody holds by name stays theirs.
The history records it, with who did it: --by, or `cli:<your email>`.

```text
      --url <postgres-url>  a database of your own (a local Postgres), by its address
      --db <name>           a database of the project, acted on where it is bound (default: the environment's only one)
      --by <who>            who the history says did it (default cli:<your email>)
```

### `palbase access:relationships:sweep`

Removes the relationships whose time has passed: nothing reads them, and each is told in the history as it ended

```sh
palbase access:relationships:sweep [--limit <n>] [--url <postgres-url> | --db <name>]
```

A relationship given until a moment stops holding at that moment by itself; its row stays until it is given again or taken, something is given on its object, or this runs. No answer is another before and after.
It takes --limit at most (default and most: 10000), the longest ended first, and says how many went: run it again while it says the limit. In SQL: SELECT access.sweep().

```text
      --url <postgres-url>  a database of your own (a local Postgres), by its address
      --db <name>           a database of the project, acted on where it is bound (default: the environment's only one)
      --limit <n>           at most this many (default 10000, at most 10000)
```

### `palbase access:history`

Who gave and took which relationship, which ended by itself, and when: the newest first

```sh
palbase access:history [--object <type:id>] [--subject <user:id>] [--relation <name>] [--limit <n>] [--url <postgres-url> | --db <name>]
```

A relationship given until a moment is told with its end, and told again — "ended" — at the moment it stopped holding.

```text
      --url <postgres-url>  a database of your own (a local Postgres), by its address
      --db <name>           a database of the project, acted on where it is bound (default: the environment's only one)
      --object <type:id>    of this object (or of every object of a type: type:*)
      --subject <user:id>   given to this subject (user:<id>, an object <type>:<id>, user:* or public)
      --relation <name>     of this relation
      --limit <n>           at most this many (default 100, at most 1000)
```
