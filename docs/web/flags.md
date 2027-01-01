> The full documentation index: https://palbase.studio/llms.txt

# Remote Config

`pb.config` holds the project's feature flags and remote configuration as this browser's reader sees them: every flag's value resolved by the project for this app and whoever is signed in, kept current as the flags change. A read takes no network: the client answers from the values it holds, which it keeps in the browser between visits, and brings them up to date behind your code. Flags are defined in Studio's flags screens or by a server, never from the browser (see [Remote Config in your backend](https://palbase.studio/docs/backend/flags)).

## Quick example

```ts
// src/lib/palbase.ts
import { createClient } from "palbase/web";

export const pb = createClient({
  url: "https://k3xq81w4m.palbase.studio",
  publishableKey: "pb_k3xq81w4m_cZ8yX7wV6uT5",
  // What a flag's conditions on the app's version read.
  appVersion: "2.4.1",
});
```

```ts
// src/checkout.ts
import { pb } from "./lib/palbase";

// The values the client holds now: last visit's for this reader, or the fallback before the first read.
const newCheckout = pb.config.bool("new_checkout", false);
const banner = pb.config.string("banner_text", "");
const limit = pb.config.number("cart_limit", 20);
const theme = pb.config.json<{ accent: string }>("theme", { accent: "#2f6feb" });
console.log(newCheckout, banner, limit, theme.accent);

// Told the keys whose values changed: a change in Studio, a sign-in, a sign-out.
const stop = pb.config.onChange((keys) => {
  if (keys.includes("new_checkout")) console.log("the checkout is now", pb.config.bool("new_checkout", false));
});

// Wait for the values to be current before the first render, when that matters more than speed.
await pb.config.refresh();
console.log(pb.config.all());
stop();
```

The client starts on first use: the first read, listener or `refresh()` reads the values for whoever is signed in and joins the flags' change channels. The read goes from the browser straight to the project's address, which answers a page on any site. See [Overview](https://palbase.studio/docs/web/overview#calling-the-project-from-a-browser).

## Defaults and a bounded startup check

Pass the imported `palbase/remote.defaults.json` object as `configDefaults` when calling `createClient`. For example, use `{ schema: 1, config: { "downloads.limit": 20 } }`. The client starts with the last valid data for this account, then the bundled default, then the fallback passed to the getter. `source(key)` reports `bundled` for an app default. See the [CLI guide](https://palbase.studio/docs/cli/remote-config#bundle-public-defaults).

Give only critical decisions a deadline. This check allows 800 ms for a current answer or a cached decision verified within the last five minutes. Without `maxAgeMs` the check requires fresh confirmation.

```ts
// src/startup.ts
import { pb } from "./lib/palbase";

export async function requiresUpdate() {
  const key = "palbase.force_update";
  const check = await pb.config.waitFor([key], { timeoutMs: 800, maxAgeMs: 300_000 });
  const decision = check.bool(key);
  return (decision.isConfirmed || decision.isValidCachedDecision) && decision.value === true;
}
```

A timeout ends this wait. The shared refresh can still finish. Use `pb.config.watch(key, callback)` to get the current value immediately and subsequent changes. Keep watching critical decisions after startup. Recheck after reconnecting if the result needs a fresh confirmation. A confirmed missing key has no value. Never authorize a protected action from a client setting.

## Localized text and images

```ts
// src/home.ts
import { pb } from "./lib/palbase";

export function bindTitle(element: HTMLElement) {
  return pb.config.content.watchText("home.title", text => {
    element.textContent = text;
  }, { fallback: "Home" });
}
```

Call the returned function on unmount. `watchImage` and `watchMetadata` follow the same pattern. A timed personal translation expires even offline. Until the next successful refresh, `text` tries the local `resources.text` resolver, then `fallback`, then the key. The SDK follows the active account and language. To show a second language without changing the first, await `pb.config.content.refresh({ locale: "tr" })` and use `pb.config.content.text("home.title", { locale: "tr" })`.

The app language has its own cache. The SDK also retains the eight most recently used explicit languages. Active listeners and pending `refresh()` calls keep their entries while in use. When showing several languages at once, subscribe to each visible value and release its listener on unmount.

For React, bind `createUseConfig(pb)` and `createUseContent(pb)` from `palbase/web/react` once. Use the returned `useConfig(key, fallback)`, `useText` and `useImage` hooks inside components. Server rendering and initial hydration use the supplied fallbacks.

For a splash screen that must stay unchanged during startup, place its keys in a `next_launch` group in your defaults file. Only a complete group becomes active at the next launch. Use `activeVersion(key)` for the visible version. Keep critical keys such as `palbase.force_update` live.

## Migrating from flags

Replace `pb.flags` with `pb.config`. The old property is deprecated and uses the same client. The deprecated names are supported through 2027-03-20. The first breaking release on or after 2027-03-21 will remove them. A backend named `config` needs a different local name. Run `palbase apps:sync --as config=appConfig` and use `pb.appConfig` for its calls. For command changes see [Remote Config in the CLI](https://palbase.studio/docs/cli/remote-config#migrate-existing-scripts).

## Reading values

| Member | What it answers |
|---|---|
| `bool(key, fallback)` | A boolean flag's value, or `fallback` when there is none or it is not a boolean. |
| `string(key, fallback)` | A string flag's value, or `fallback`. |
| `number(key, fallback)` | A number flag's value (a finite one), or `fallback`. |
| `json<T>(key, fallback)` | An object flag's value as your type, or `fallback`. The shape is not checked. |
| `value(key)` | A flag's value, any JSON, or `undefined` when there is none yet. |
| `all()` | Every flag's value by key. |
| `source(key)` | `bundled` for a value packaged with the app, `system` for a server default or matching condition, `override` for the user’s own value, and `experiment` for an assigned variant. Returns `undefined` when the key is absent. |
| `version` | The version the values are current as of. |
| `onChange(listener)` | Calls `listener(keys)` with the keys whose values changed. Returns the unsubscribe. |
| `refresh()` | Brings the values up to date now. It resolves when they are. |

Every read answers at once, from what the client holds. Before the first read has come back, a reader the browser has seen before gets the values it had last time, and a new one gets the fallback. Give every read a fallback the app works with.

## A signed-in user's values

When a user signs in or out, the SDK drops the previous reader's values and notifies listeners. It notifies them again when the next reader's values arrive. While offline, only the matching reader can use a cached snapshot.

A blank access or refresh token, or a token subject that conflicts with the stored user ID, makes the SDK start signed out. `await pb.auth.currentSession()` returns `null` and the previous user's private values stay unavailable. Supply local defaults for the first screen so it can open in that state.

## What a value is resolved from

Every read is resolved by the project for its reader, in this order:

1. **The user's own value**, when a signed-in user has one. A server gives users their values with the secret key (see [Remote Config in your backend](https://palbase.studio/docs/backend/flags#users-own-values)).
2. **The variant of an experiment** running on the flag, when the reader is one of its people.
3. **The flag's first condition that matches.** Conditions read what the client says about itself, the share of users a percentile picks (signed-in users only), the country of the address the request came from, the server's clock, and the analytics audiences the reader is in when they allowed personalization ([Consent](https://palbase.studio/docs/web/consent)).
4. **The flag's default.**

What the client says about itself, with every read:

| Header | Sent as | Read as |
|---|---|---|
| `X-Platform` | `web` | `client.platform` |
| `X-Palbase-Client-Version` | `createClient`'s `appVersion`, when given | `client.app_version` |
| `Accept-Language` | `createClient`'s `language`, or the browser's own | `client.locale`, its first language |
| `X-Palbase-Installation` | `pb.installation.id` | Counted toward which versions of your app are in use. |
| `X-Palbase-Installation-Secret` | The install's secret, kept in the browser, with no one signed in | Proves the install, so audiences and experiments can place a reader who is not signed in. |

The country is the one of the address the request came from: the user's own, because the browser calls the project directly.

A value is any JSON the flag's type allows: a boolean, a number, a string (one of the choices a string flag declares) or an object.

## Experiments

### Shared trials

A shared trial can change a plan and its localized button together. The app receives one selection through the normal readers. Draw both from the app language each time either key changes. A separate locale lookup returns a translation outside the offer.

```ts
// src/plus.ts
import { pb } from "./lib/palbase";

export function observeOffer(draw: (plan: string, button: string) => void) {
  const render = () => draw(
    pb.config.string("plans.default", "monthly"),
    pb.config.content.text("plus.cta", { fallback: "Continue" }),
  );
  const stopPlan = pb.config.watch("plans.default", render);
  const stopLabel = pb.config.content.watchText("plus.cta", render);
  render();
  return () => { stopPlan(); stopLabel(); };
}

export function offerDidAppear(eventId: string) {
  return pb.config.reportVisible("plus_card_visible", { target: "resource:plus.cta", eventId });
}
```

Generate one UUID per presentation. Report only after the whole card is on screen and keep the same UUID for a retry. A download, a read or a view of a previous offer during refresh contributes zero viewers. The method returns `false` when the view is ineligible, already counted for that event ID, or no longer current.

To keep the entire offer fixed during launch, put both keys in a single `next_launch` group. The first launch uses the last complete card or bundled defaults. A new selection can appear at the next launch after a complete download. The SDK checks it again before accepting visibility. A Live startup check for a separate key such as `palbase.force_update` can finish while the button is downloading. [Prepare and publish an offer](https://palbase.studio/docs/cli/remote-config).

### Existing single-flag experiments

For a single-flag experiment, `source(key)` is `experiment`. When the app reads such a flag by its key (`bool`, `string`, `number`, `json` or `value`), the client records the analytics event `$flag_exposure` with `{ flag, experiment, variant }`, once per analytics session for each flag and experiment, and only while the person allows analytics. That event is what an experiment's results count. `all()` records none, so read a flag in an experiment by its key where the person sees it.

Setting `analytics: false` turns off automatic browser measurements. Reading an experiment flag by key still records an exposure when the person has granted analytics consent. With consent denied or undecided, the value stays available and no exposure is sent.

## Keeping up to date

The client keeps the values current by itself. The project announces every change on two realtime channels, which the client joins on the project's socket:

| Channel | Who may join | What it says |
|---|---|---|
| `flags:<ref>` | Anyone reading the project's flags, with no one signed in too | The project's flags changed. |
| `flags:<ref>:<user_id>` | That user only | That user's own values changed. |

Told of a newer version, the client asks for what changed since the one it holds (`GET /flags/delta`). When the delta can no longer bring its values up to date (the reader's context, country or audiences changed, a time condition turned, or the deletions it would need are older than the 30 days kept), the project answers `410`, and the client reads a whole snapshot instead (`GET /flags/snapshot`, sent with the `ETag` of what it holds, answered `304` when nothing changed). A channel the project refuses, with realtime off, still leaves the reads: `refresh()` brings the values up to date.

Every read a client makes — `GET /flags`, a snapshot or a delta, a `304` among them — is metered against the project's flag reads.

## The calls under it

Every client call of the flags module is also on `pb.config.api`, typed, through the client's session:

| Call | Method | What it answers |
|---|---|---|
| `GET /flags/snapshot` | `api.getSnapshot()` | `{ values, sources, experiments?, sync_version, context_hash, fetched_at }`, `304` with `If-None-Match` when unchanged. |
| `GET /flags/delta?since=<sync_version>` | `api.getDelta({ query: { since } })` | `{ ops: [{ op: "put" \| "delete", key, value?, source, experiment?, version }], sync_version }`, `304` when nothing changed, `410` when a snapshot is needed. |
| `GET /flags` | `api.getValues()` | Every flag's value for this reader, alone. |

`pb.config` handles these calls automatically. If you use `pb.config.api` directly, keep each snapshot with its `sync_version` and `ETag` for that environment and reader. Send the matching ETag as `If-None-Match` on a delta. Two environments or users can have the same version and different values. On `410 resync_required`, replace the old values with a fresh snapshot.

## Errors

A read never throws: it answers the fallback. `refresh()` rejects with a `PalbaseError` when the read it waits for fails:

| Status | When |
|---|---|
| 401 | A key of another project, or a token that is not valid. |
| 429 | The project's request rate, or its flag reads for the period, are used up. `Retry-After` says when to try again. |
| 503 | The platform could not answer now. The read is made again with the next change, or the next `refresh()`. |

## Related

- [Content collections](https://palbase.studio/docs/web/content) — a blog, a help center or a catalogue
- [Remote Config in your backend](https://palbase.studio/docs/backend/flags) — defining flags and giving users their own values
- [Realtime](https://palbase.studio/docs/web/realtime) — the socket the change notices travel on
- [Consent](https://palbase.studio/docs/web/consent) — personalization, which audience conditions need
- [Overview](https://palbase.studio/docs/web/overview) — the client's options, `appVersion` and `language`
