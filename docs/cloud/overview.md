> The full documentation index: https://palbase.studio/llms.txt

# Overview

`palbase/cloud` is Palbase run from your own server: one client, made with your **organization's access token**, that does everything Studio and the CLI do through the API — open organizations, projects and environments, put projects on Pay as you go and have your payment account pay for them, read their usage and invoices, build machines and databases — and reaches every project's modules at its own address: its users, files, analytics, purchases and their charts, AI, messaging and the rest. It is for a product that opens a Palbase project for each of its own customers and keeps Palbase out of their sight: your customers sign in to your product, and your server does the rest with one token.

Use it from a server you control. It refuses to run in a browser — the token can open, change and pay for every project of your organization, so it never belongs in an app or a web page. An app keeps using `palbase/web`, the iOS or Android SDK, with its project's publishable key.

## The token

Make an access token in Studio (**Organization → Access tokens**) with the **admin** role, or **member** for a server that only reads. Making one is a person's to do — a token never makes another — as are accepting the terms and saving the organization's card. Keep it in your server's secrets, as `PALBASE_TOKEN`:

- It starts with `pbo_` and ends in a checksum: `palbase/cloud` refuses one that is cut short, mistyped or of another kind before anything is sent (`tokenIsWellFormed(token)` asks the same). Tokens made before 2026-10-25 carry no checksum: make a new one.
- It does what its role does, in your organization alone. Another organization's project answers `404`, the same as a project that does not exist.
- It ends on its date, when it is removed, and when the person who made it leaves the organization or is made less than its role.

## An organization for each customer: account tokens

An **account token** (`pbu_…`) is yours, not one organization's: with it your server opens an organization for each of your customers, and their projects in it. Make one in Studio (**Account → Tokens**) or with the CLI — it is shown once — and keep it in your server's secrets:

```bash
palbase account:tokens:create my-product --days 365
palbase account:tokens:list      # each by its hint (pbu_…a1b2), with the organizations it opened
palbase account:tokens:revoke <id>
```

- It reaches the organizations it opened, and only those: you are their owner, the token an admin of each. Every other organization answers `404`.
- In them it does what an admin does — projects, environments, their modules, billing — and renames an organization or deletes an empty one; never more than your own role there now. Members, invitations, tokens and project keys stay yours, in person.
- It stops at once, everywhere, when you delete it, when you leave one of its organizations (there, for good), or when your account is deleted. The keys of the environments it opened go with it.
- In each organization it opened it opens 2 Free projects of 2 environments each with nothing paid, counted to that organization alone — a project or an environment deleted counts until the month is out. A third answers `402 payment_account_required` until the organization is paid for by a payment account that has paid a charge; then it has no limit. Linking it to an account whose first charge is still to come (at the month's end, or when what it owes comes to its threshold) lets you move its projects to Pay as you go, but lifts no limit until that charge is paid.

Your customers pay you, and you pay Palbase: when a customer moves to a paid plan of yours, link their organization to your own payment account and move their project to Pay as you go. One payment account pays for every organization you link to it: you are charged once a month for all of them, and its report is each organization's month, item by item — what you bill your own customers by. Save two cards on it, from different banks if you can: a charge its default card declines is taken from the next. Declined by every card, it is tried again each day — and its environments go Free 7 days later, or as soon as what it owes, unpaid and not yet charged, comes to 50 USD: within hours for an account that spends much, at once for one charged at 50.

```ts
// customers.ts
import { PalbaseCloud } from "palbase/cloud";

const cloud = new PalbaseCloud({ token: process.env.PALBASE_ACCOUNT_TOKEN! });

// An organization for a new customer, and their project — Free, nothing paid.
const { data: customer } = await cloud.orgs.create({ body: { name: "Customer 1042" } });
const { data: made } = await cloud.projects.create({ path: { id: customer.id }, body: { name: "shop" } });
await cloud.projects.addEnvironment({ path: { id: made.project.id }, body: { name: "main", slug: "main" } });

// The customer moved to your paid plan: your payment account pays for their organization, their project on Pay as you go.
await cloud.billing.payer({ path: { id: customer.id }, body: { account: process.env.PALBASE_PAYER_ORG_ID! } });
await cloud.billing.steer({ path: { id: customer.id, project: made.project.id }, body: { plan: "pay_as_you_go", monthly_limit_micros: 100_000_000 } });

// At the month's end: what each customer's organization owed, environment by environment.
const { data: month } = await cloud.billing.report({ path: { id: process.env.PALBASE_PAYER_ORG_ID! }, query: { period: "2026-11" } });
for (const org of month.organizations) console.log(org.name, org.owed_micros / 1_000_000);
```

### Your customers' projects in an organization not billed

When Palbase agreed not to bill your organization (its Billing page says **Not billed**), keep each customer's project in it and bill them yourself: each opens Free, held to the free quotas and sizes, and no limit of 2 holds it. When a customer pays you, your server moves their project to Pay as you go with the organization's admin access token (`pbo_…`) — no payment account, no card: it may then open every size of machine and database, and its month is priced as anywhere and charged to no one. The organization's CSV (`cloud.billing.csv`) gives each project's month, past its free quota — what you bill that customer by. When they stop paying you, move it back to Free: its machines and databases of a paid size stop, and its data is kept.

```ts
// customers.ts — in your organization not billed
import { PalbaseCloud } from "palbase/cloud";

const cloud = new PalbaseCloud({ token: process.env.PALBASE_ORG_TOKEN! });
const org = process.env.PALBASE_ORG_ID!;

// A new customer's project: Free.
const { data: made } = await cloud.projects.create({ path: { id: org }, body: { name: "Customer 1042" } });

// They paid you: Pay as you go, no card. Stopped paying: back to Free.
await cloud.billing.steer({ path: { id: org, project: made.project.id }, body: { plan: "pay_as_you_go" } });
await cloud.billing.steer({ path: { id: org, project: made.project.id }, body: { plan: "free" } });
```

## Quick example

```ts
// server.ts
import { PalbaseCloud } from "palbase/cloud";

const cloud = new PalbaseCloud({ token: process.env.PALBASE_TOKEN! });

// One project for one of your customers, and its environment — Free until you move it to Pay as you go.
// A project opened by the API has no environment yet; its keys are shown once, as the environment is added.
const org = process.env.PALBASE_ORG_ID!;
const { data: made } = await cloud.projects.create({ path: { id: org }, body: { name: "customer-1042" } });
const { data: added } = await cloud.projects.addEnvironment({ path: { id: made.project.id }, body: { name: "main", slug: "main" } });
const ref = added.environment.ref;

// On Pay as you go — the project, all its environments: what they use past its free quota is charged to the payment
// account that pays for the organization, at the month's end — at most $200 a month.
await cloud.billing.steer({ path: { id: org, project: made.project.id }, body: { plan: "pay_as_you_go", monthly_limit_micros: 200_000_000 } });

// Its month — its environments together, each one's part — and its users, at the environment's own address.
const month = await cloud.billing.project({ path: { id: org, project: made.project.id } });
const users = await cloud.project(ref).auth.adminListUsers({ query: { limit: 50 } });
console.log(month.data, users.data.users.length);
```

Every call takes `{ path, query, headers, body }` as its operation needs them and answers `{ status, data, headers }`; a refusal is thrown as a `PalbaseError` with its `status` and `code`, as in [palbase/server](https://palbase.studio/docs/server/overview). Writes take an `Idempotency-Key` header and are safe to send again with the same one.

## What is in it

The client's own namespaces are Studio's API — the same calls Studio's screens make:

| Namespace | What it does |
| --- | --- |
| `orgs`, `invitations`, `projects` | the organization, its members, invitations and audit log; projects and their environments, usage, keys' hints, GitHub installations shared to a new environment |
| `billing` | the bill, cards, invoices and charges; a project's plan and monthly limit, an environment frozen; the payment account that pays for the organization |
| `webhooks`, `orgWebhooks` | an environment's webhook endpoints and deliveries; the organization's own endpoints for its projects' billing events |
| `environmentTokens` | tokens for one environment: an agent's, or one of your users' (below) |
| `apps`, `snippets`, `chartViews`, `accessRequests`, `docs` | client apps, saved database snippets and chart views, access requests, the docs' search |

`cloud.project(ref)` is one environment's modules: `auth`, `storage`, `analytics`, `billing`, `payments`, `wallet`, `commerce`, `campaigns`, `ai`, `messaging`, `calls`, `notify`, `flags`, `journeys`, `secrets`, `stores`, `realtime`, `workspaces` and `machines` (the project's machines, databases and sites, listed from any of its environments' refs with the environment each is bound to; a change is made at the ref of the environment it is bound to) — every call of theirs a server makes, by the names their API reference gives them. What only an app's user calls — signing in, signing up, a password reset — is not there: that is the apps' SDKs'.

## Your users: a token each

Your customers' people never get a Palbase account. When one of them works in your product — your dashboard, an AI agent acting for them — mint them a token for their project alone, in their role, for the time they need it:

```ts
import { PalbaseCloud } from "palbase/cloud";

const cloud = new PalbaseCloud({ token: process.env.PALBASE_TOKEN! });
const ref = "abcd1234efgh"; // the customer's environment

const { data: minted } = await cloud.environmentTokens.mint({
  path: { ref },
  body: { name: "dashboard", role: "member", on_behalf_of: "ada@customer-1042.com", expires_in_minutes: 60 },
});
// minted.token (pbe_…) reads that environment alone: another answers 404, a member's write 403.
```

The token is shown once. It does at most what its role does and never more than what minted it; it makes no token and does no organization's work; `on_behalf_of` is recorded beside its every call in the environment's audit. It ends after `expires_in_minutes` (5 to 240), when it is revoked, and when what minted it ends.

## Confirming for your users

A few steps are a person's to confirm — sending an app to App Review, releasing it, expiring a build ([Actions](https://palbase.studio/docs/distribution/overview#actions)). Your users have no Palbase account, so your server confirms for them with your organization's token, once an owner or an admin turns on **Confirms for people** for it in Studio (**Organization › Access tokens**). A `member` token is enough, and the safer one to keep for this: naming a person, it confirms a planned store action or a [catalog's plan](https://palbase.studio/docs/billing/catalog), and otherwise does only what a member may. Each confirmation names the person, and the action keeps them as its decider:

```ts
import { PalbaseCloud } from "palbase/cloud";

const ref = "abcd1234efgh"; // the customer's environment
const forAda = new PalbaseCloud({
  token: process.env.PALBASE_TOKEN!,
  fetch: (input: RequestInfo | URL, init?: RequestInit) => {
    const request = new Request(input, init);
    request.headers.set("Palbase-For", "yourplatform:user_42"); // who clicked, in your product
    return fetch(request);
  },
});
const stores = forAda.project(ref).stores;
const { data: action } = await stores.getAction({ path: { action_id: "the planned action's id" } });
// Shown to your user first: action.summary. Then, on their yes:
await stores.confirmAction({ path: { action_id: action.id }, body: { hash: action.hash } });
```

Ask your user before you confirm, with the plan's own summary: the hash makes sure what runs is what they read. A token without **Confirms for people** that names anyone is refused (`403 token_does_not_confirm`).

## A project your customer already has

A customer may bring a project of their own organization. Don't ask for their organization's access token: ask to be let into that one project, and an owner or an admin of theirs allows it in Studio. It is OAuth 2.0's authorization code with PKCE. Your platform is registered once, with its name, its site and the `https` addresses Studio may answer at: write to [support](https://palbase.studio/docs/support/overview).

1. Your server makes a `state` and a `code_verifier` (43 to 128 characters), keeps both beside the person who asked, and sends their browser to Studio with the verifier's SHA-256 in base64url. `environment` is the ref of any environment of the project, as the customer's code names it:

```text
https://palbase.studio/connect?client=yourplatform&redirect_uri=https://yourplatform.example/palbase/connected&state=<state>&code_challenge=<S256 of the verifier>&environment=abcd1234efgh
```

2. Studio answers at your address with `code` and `state`, or with `error=access_denied` where they pressed Cancel. Take an answer only from the person whose `state` it is.

3. Your server takes the code up within five minutes, once:

```bash
curl -s https://palbase.studio/v1/connect/token -H 'content-type: application/json' \
  -d '{"client":"yourplatform","redirect_uri":"https://yourplatform.example/palbase/connected","code":"<code>","code_verifier":"<verifier>"}'
```

The answer has the `token` (shown this once), the project, its organization's name and its environments. Use the token as any other, `new PalbaseCloud({ token })`: it [reaches that project alone](https://palbase.studio/docs/getting-started/access-tokens#a-platform-let-into-one-project). `GET /v1/connection` reads the connection with it, `POST /v1/connection/renew` makes it last 90 days from now (the token stays the same: call it daily), and `DELETE /v1/connection` lets it go. A token that has ended answers `401`: ask again.

## A typed client for an app you build

`palbase apps:sync` writes an app the typed client of its backend, in the app's own repository. A platform that builds its customers' apps on its server makes the same file there with `backendClient`, from the contract the machine's serving build answers, and commits it to the app's repository:

```ts
import { mkdir, writeFile } from "node:fs/promises";
import { backendClient, PalbaseCloud } from "palbase/cloud";

const cloud = new PalbaseCloud({ token: process.env.PALBASE_TOKEN! });
const ref = "abcd1234efgh"; // the customer's environment

// What the build that serves on the machine "backend" answers now.
const { data: contract } = await cloud.project(ref).machines.getMachineContract({ path: { name: "backend" } });
const source = backendClient(contract, { language: "swift", name: "backend", machine: "backend" });

await mkdir("app/Services/Generated", { recursive: true });
await writeFile("app/Services/Generated/Backend.swift", source);
```

- `language` is `swift` for iPhone and Mac, `kotlin` for Android. The app calls the backend by `name` (`pb.backend.rooms.create(…)`), and `machine` is the machine its Palbase configuration names.
- The file holds no address and no key: one client serves every environment whose backend answers the contract, and the app's configuration chooses which.
- Write it again when the backend changes. A route or a field that went away then stops the app's build, and not a call on someone's phone. The same contract makes the same bytes, and a route added is lines added, so two branches that each add one merge as any code does.
- `backendClient` runs where it is called and sends nothing. It throws on a contract no client can be made from, and says why.

## Billing events to your server

Register your organization's endpoint once, and each of your projects' billing events reaches it as it happens — with its `ref`, its name and the amounts:

```ts
import { PalbaseCloud } from "palbase/cloud";

const cloud = new PalbaseCloud({ token: process.env.PALBASE_TOKEN! });
const org = process.env.PALBASE_ORG_ID!;

const { data: endpoint } = await cloud.orgWebhooks.add({
  path: { id: org },
  body: { url: "https://api.example.com/palbase/billing", events: ["org.account.limit_reached"] },
});
// endpoint.secret is shown once: verify each delivery's Palbase-Signature with it.
```

They are signed as a project's events are ([Webhooks](https://palbase.studio/docs/server/webhooks)). An environment's own endpoints get its project's `billing.*` events with its `ref` and its `studio_project`, and never an amount: the amounts are the organization's.

The organization whose payment account pays for others is told of the account at its own endpoints, once for all the projects it pays for, in whichever organization:

| Event | When | What it carries |
| --- | --- | --- |
| `org.account.payment_failed` | every card declined a charge of the account (each day it is tried again) | `amount_micros`, `attempt`, `free_on` (when its projects go Free if it is still unpaid), `hold_at_micros` (what it owes as they go Free sooner), `hold_eta` (about when, at its pace of the last 24 hours; none when not before `free_on`), and `projects`: each one's `project_id`, `ref`, `name`, `organization_id` |
| `org.account.held` | the projects it pays for are held to the free quotas | `reason` (`unpaid` or `disputed`) and `projects` |

Neither carries anything of a card: no card's number or brand, no bank's answer.

## Your customers' stores: events, not Palbase's emails

Palbase emails an organization's people about its apps in the stores: when Apple ends an Apple ID's session, the person who signed it in (or the organization's owners); when App Review approves or rejects a version, the owners. A platform that runs its customers' stores from its own pages tells them itself. Turn the organization's store emails off — Studio's **Organization › Settings › Store emails**, or `PUT /v1/orgs/{id}/store-mail` on Studio's API with `{"store_mail": false}`, sent with the organization's admin access token or the account token that opened it — and Palbase emails nobody of that organization about its stores. Turning it on again brings the emails back; an organization that never turned it off gets them.

The events reach each environment's own endpoints as before ([Webhooks](https://palbase.studio/docs/server/webhooks)), whichever way the setting is:

| Event | When |
| --- | --- |
| `stores.apple.session.expired` | Apple ended the Apple ID's session the environment uses — its own, or one shared with it (`shared_from` names the environment that signed it in). One sign-in of the same Apple ID brings back every environment it was shared with. |
| `stores.version.changed` | A version's state changed at Apple; App Review's verdict carries `result` |
| `stores.review.message` | App Review wrote to the app in the Resolution Center |

What to do is a code beside each sentence, so your server tells your users in your own words and your own pages. A refusal of the stores module carries `action_code` beside `error_description` when a step of someone's mends it — `sign_in_again` for `409 apple_id_expired`, `create_record` for `409 app_record_missing`, `connect_key` for a key Apple no longer takes, `publish_privacy` for a version that lacks only its App Privacy. So do an Apple account, an Apple ID session and a Play connection that wait on someone (`action_code` beside `action`), a delivery that failed (beside `error`), and every sandbox readiness check that does not hold (`fix_code` beside `fix`, the CLI's line). The codes are listed in the stores module's reference (`NextStep`); a refusal of the request itself carries none.
