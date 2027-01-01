> The full documentation index: https://palbase.studio/llms.txt

# Remote Config

Every project has feature flags and remote configuration: typed values, targeted by conditions, given to single users, read by its apps and kept up to date in them as they change. Apps **read** flags with the publishable key ([Remote Config on the Web](https://palbase.studio/docs/web/flags)). Your backend **defines** them, gives users their own values, and reads what any user would see — with the secret key: `Palbase.config` in a `palbase/backend` app, `createServer(…).config` anywhere else.

## Quick example

```ts
// src/modules/checkout/checkout.service.ts
import { Injectable, Palbase } from "palbase/backend";

@Injectable()
export class CheckoutService {
  /** Turns the new checkout on for one user — a beta tester, a support case. */
  async enableNewFlow(userId: string): Promise<void> {
    await Palbase.config.putUserValue({ path: { user_id: userId, key: "checkout.new_flow" }, body: { value: true } });
  }

  /** What that user's app reads for the flag now. */
  async newFlowFor(userId: string): Promise<boolean> {
    const { data } = await Palbase.config.getUserValues({ path: { user_id: userId } });
    return data.values["checkout.new_flow"] === true;
  }
}
```

## How a value is resolved

For each flag, a reader gets, in order:

1. The signed-in user's **own value**, if set (`override`).
2. The **assigned variant** if the reader participates in a running experiment (`experiment`).
3. The value of the **first matching condition** (`system`).
4. The flag's **default** (`system`).

An anonymous reader has no user overrides or user percentile. A verified installation can still receive an experiment variant. Removing an override reveals the next applicable value, including an existing assignment.

## Defining a flag

`PUT /flags/system/{key}` (`putDefinition`) defines a flag, or changes one:

```ts
// src/modules/checkout/flags.service.ts
import { Injectable, Palbase } from "palbase/backend";

@Injectable()
export class FlagsService {
  async onStart(): Promise<void> {
    await Palbase.config.putDefinition({
      path: { key: "checkout.new_flow" },
      body: {
        value_type: "bool",
        value: false,
        description: "The one-page checkout",
        conditions: [
          { when: "client.platform == 'ios' && client.app_version >= '2.10.0'", value: true },
          { when: "percentile <= 10", value: true },
        ],
      },
    });
    await Palbase.config.putDefinition({
      path: { key: "home.theme" },
      body: { value_type: "string", value: "light", variants: ["light", "dark", "contrast"] },
    });
  }
}
```

| Field | What it says |
|---|---|
| `value_type` | `bool`, `number`, `string` or `object`. |
| `value` | The default (8 KB at most). |
| `variants` | A string flag's allowed choices: every value — the default, a condition's, a user's — is one of them. |
| `conditions` | Targeting, in order, first match wins; 8 at most, each `{ when, value }`. |
| `description` | What the flag is for. |

A key is dot-separated segments, each a letter then letters, digits and underscores, 128 characters at most. A project defines **200 flags** at most. A write that would change the type under users' values, or leave a user's value outside the choices, is refused; so is a direct write while publishing is on (below). `listDefinitions`, `getDefinition` and `deleteDefinition` read and remove them; deleting a flag removes every user's value of it. Every reader is told of a change at once.

Studio's **Feature flags** screens edit the same definitions and users' values.

### Conditions

A condition's `when` is a small expression language: comparisons over a fixed set of variables, combined with `&&`, `||` and parentheses — no functions, no arithmetic. 512 characters and 16 comparisons at most.

| Variable | Where it comes from | Compared as |
|---|---|---|
| `client.platform` | the `X-Platform` header the app sends | a string |
| `client.locale` | the first language of `Accept-Language` | a string |
| `client.app_version` | `X-Palbase-Client-Version` | a version (`'2.10.0'` is above `'2.9.0'`) |
| `client.os_version` | `X-OS-Version` | a version |
| `percentile` | the signed-in user, hashed with the flag's key: 1 to 100 | a number |
| `server.country` | the country of the address the edge saw | a string (`'TR'`) |
| `server.now` | the server's clock | a time (`'2026-01-01T00:00:00Z'`) |

Operators: `==`, `!=`, `<`, `<=`, `>`, `>=`, `in ['ios', 'android']`, and for strings `startsWith`, `endsWith`, `contains`.

- **A variable outside the table** (`client.foo`) is refused when the flag is written — it could never match.
- **A variable the client did not send** does not match, and the flag falls back to its default.
- **`client.*` is what the client says.** Anyone can send any header, so a `client.*` condition chooses an experience, never access.
- **`percentile` is per flag:** `percentile <= 10` is a different tenth of users for each flag, so one unlucky user is not outside every experiment. It needs a signed-in user.
- **An unresolved country matches nothing**, `!=` included: "not Turkey" is never true of a caller whose country is unknown.
- **`server.now`** cannot be moved by a client's clock, which is what makes a scheduled change real.

## Users' own values

| Call | What it does |
|---|---|
| `putUserValue({ path: { user_id, key }, body: { value } })` | Gives one user their own value for one flag. |
| `putUserValues({ path: { user_id }, body: { values } })` | Many flags for one user (1000 at most). |
| `batchUserValues({ body: { operations: [{ user_id, values }] } })` | Many users at once, 1000 operations at most: all of them, or none. |
| `deleteUserValue({ path: { user_id, key } })` | Removes one; the answer is what resolves for them now. |
| `deleteUserValues({ path: { user_id } })` | Removes all of theirs; their flags resolve as anyone's again. |

Each value is checked against the flag's type and choices. The user's apps are told at once, on the user's own channel (`flags:<ref>:<user_id>`); everyone's are told of a definition change on `flags:<ref>`. The web SDK side of that is in [Remote Config on the Web](https://palbase.studio/docs/web/flags).

An override can be permanent or timed. For a timed change, first check `supports_override_expiry` on `GET /flags/system/{key}` in the target environment. Supply an absolute UTC `expires_at` alongside `value` in the request body. If the field is absent or false, stop before writing. Never retry a rejected write without its expiry. The two PUT operations and the batch POST accept options only in the JSON body. Unknown options and query parameters return `400 invalid_request`.

### Safe changes from the CLI

Pass `--revision 0` to `remote:set` to create a live key only when absent. For a later edit, use its `version` from `remote:get`. A conditional `remote:delete` also checks that removing the key would erase no active personal values. Projects with shared drafts use the draft review flow.

For a personal value, use the revision of that user's override. Keep it as a string. The CLI checks the version against the preview, then sends its ETag so a later change also stops the write.

```sh
palbase remote:users:set "$USER_ID" checkout.new_flow true --revision 0 --ttl 30m
palbase remote:preview checkout.new_flow --user "$USER_ID" --json
```

Inspect `values["checkout.new_flow"].override`. After reviewing the reason and deadline, pass its `version` to `palbase remote:users:unset "$USER_ID" checkout.new_flow --revision "$VERSION"`. A conflict leaves the other editor's value in place. Review it before trying again.

For a translation, `palbase remote:content:get hero --locale tr --user "$USER_ID" --override` reads that exact user and language. It includes a `revision` even when the personal translation is absent. Use it on the next `remote:content:set` or `remote:content:unset` for that same user and language. Omit `--override` to preview the text the user sees, including language fallback.

Use `palbase remote:content:history --limit 25 --json` for a page of edits, including drafts and personal overrides. Each row identifies an action, actor and revision. Pass the returned `next_cursor` unchanged to `--cursor`. For publication receipts alone, use `remote:content:releases`. A unique `--reason` on a write lets a deploy script look up its revision after a lost response.

## Reading as a user

```ts
// src/modules/checkout/preview.service.ts
import { Injectable, Palbase } from "palbase/backend";

@Injectable()
export class PreviewService {
  /** What an iOS 2.10 user would read — the conditions see this request's headers as the client's. */
  async asIosUser(userId: string): Promise<Record<string, unknown>> {
    const { data } = await Palbase.config.getUserValues({
      path: { user_id: userId },
      headers: { "X-Platform": "ios", "X-Palbase-Client-Version": "2.10.0" },
    });
    return data.values;
  }
}
```

`getUserValues` resolves every flag for one user, as their client would read it: their own values and their percentiles, with the client context taken from the call's headers. `getValues` with the secret key resolves for nobody in particular — the defaults and the conditions that need no user.

## Publishing

By default a definition changes the moment it is written. A project that wants changes reviewed turns **publishing** on, once and for good: the live flags become version 1, and from then on a definition changes only through a published draft — a direct `putDefinition` is refused with `409 publish_required`.

| Step | Call |
|---|---|
| Turn publishing on | `activateTemplates({ body: {} })` |
| Start the shared draft from the active version | `createTemplateDraft({ headers: { "If-Match": "flags-active-<version>" }, body: {} })` |
| Write or remove a parameter | `putTemplateParameter` / `removeTemplateParameter`, each with the draft's `If-Match` |
| See what publishing would do | `reviewTemplateDraft()` — each change, how many users' values it touches, and the issues that block it |
| Publish | `publishTemplate({ headers: { "If-Match": "<draft etag>", "Idempotency-Key": "<key>" }, body: { note } })` |
| Go back | `restoreTemplateVersion({ path: { version }, … })` starts a draft from an earlier version |

Every step names the revision it read (`If-Match`), so two people editing the one shared draft never overwrite each other. A draft with issues is refused with `409 template_validation_failed` and the issues. The same `Idempotency-Key` answers the first publication again, and `getPublishReceipt` reads a publication's answer back for a client that lost it.

## Palbase-managed flags

Flags under `palbase.` are the platform's: their type is fixed and they are not deleted.

## Which builds are in use

Apps' reads are counted by installation: `getCurrentInstallations()` answers the builds that read their flags in the last day, by platform and app version, and `getInstallationsDaily({ query: { days } })` the curve, kept 90 days.

## The `RemoteConfig` service

A backend reads values with `RemoteConfig`, **for the request's user**: the signed-in caller a handler serves, or a gateway's member. Their own value comes first, then the flag's. `isEnabled` is a plain boolean — a flag that cannot be read is off, and why is logged — and the other reads answer `{ data, error, status }`. A context names another user (`{ userId }`), or nobody (`{ userId: null }`): the flag's own value.

| Call | What it answers |
|---|---|
| `isEnabled(key, context?)` | Whether its value is truthy |
| `get(key, default?, context?)` | Its value; the default stands in when it is absent or cannot be read |
| `getVariant(key, context?)` | `{ name }` of a string value |
| `getAll(context?)` | Every flag: `{ name, enabled, variant? }` |
| `setOverride(key, value)` | The request's user's own value (400 without one) |
| `$asService().setOverrideForUser(userId, key, value)` … | Any user's, by id: `setOverridesForUser`, `clearOverrideForUser`, `clearAllOverridesForUser`, `batchSetOverrides` |

```ts
// palbase/palbase-env.d.ts
declare module "palbase/backend/stack" {
  interface Flags {
    new_checkout: true;
  }
}

export {};
```

```ts
// src/modules/checkout/checkout-flow.controller.ts
import { Controller, RemoteConfig, Get } from "palbase/backend";

@Controller("/checkout")
export class CheckoutFlowController {
  @Get("/flow")
  async flow(): Promise<{ flow: "new" | "classic" }> {
    return { flow: (await RemoteConfig.isEnabled("new_checkout")) ? "new" : "classic" };
  }
}
```

## Localized resources and shared experiments

Use `Palbase.config.content` for the language catalogue, individual translations, personal overrides, release review and publication. Use `Palbase.config.experiments` for shared trials. The same groups are on `createServer(…).config` and `cloud.project(ref).config`. These management calls require a trusted server or authorized access token. `config.content.collection` and `snapshot` read [published entries](https://palbase.studio/docs/web/content#read-on-a-server) there.

```ts
// src/modules/checkout/config-review.ts
import { Palbase } from "palbase/backend";

export async function reviewConfiguration() {
  const languages = await Palbase.config.content.getLanguages();
  const trials = await Palbase.config.experiments.listSharedExperiments({ query: { limit: 10 } });
  return { locales: languages.data.locales, trials: trials.data.experiments };
}
```

For a localized offer, review only the intended drafts and call `Palbase.config.content.createContentCandidate` with the reviewed proposal, candidate fingerprint and a stable idempotency key. It returns a private release ID. Copy the exact `targets["plus.cta"]` object into the resource variant. The live release stays current.

Use the immutable trial ID when previewing a winner. Keep the management key on the server.

```ts
// src/modules/checkout/preview-winner.ts
import { Palbase } from "palbase/backend";

export async function previewWinner(id: string, variant: string) {
  const preview = await Palbase.config.experiments.publishSharedExperimentWinner({
    path: { id }, body: { variant, dry_run: true },
  });
  return preview.data.changes;
}
```

Review the changes and scope. For publication send `dry_run: false` with an `Idempotency-Key` header. A retry must use the original key and body. Review target revisions before starting a shared experiment. Only a participating app can report actual visibility. A server can submit a verified outcome with `recordExperimentOutcome`. [Manage trials and translations from the CLI](https://palbase.studio/docs/cli/remote-config).

## Upgrading a backend

Replace `Palbase.flags` with `Palbase.config` and the request-scoped `Flags` import with `RemoteConfig`. In tests, use `withServices({ RemoteConfig: service }, run)`. The deprecated names refer to the same objects. The deprecated names are supported through 2027-03-20. The first breaking release on or after 2027-03-21 will remove them. Rerun `palbase types:pull` for the generated key declarations.

## Related

- [Remote Config on the Web](https://palbase.studio/docs/web/flags) — reading flags in the browser, and their live updates
- [Realtime](https://palbase.studio/docs/backend/realtime) — the socket the updates travel on
- [Server SDK Overview](https://palbase.studio/docs/server/overview) — calls, refusals and retries
- [Test Users](https://palbase.studio/docs/backend/test-users) — users to give values to while you try a flag
