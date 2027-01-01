> The full documentation index: https://palbase.studio/llms.txt

# Remote Config

`pb.config` (`studio.palbase:palbase-flags`) is the project's flags as this reader sees them: each value resolved by the project for the app's platform, version and language, the signed-in user and their own values. It is read without waiting, because the values the app last had are kept on the device and are what it starts with. It is kept current: a change made in Studio reaches the app over the project's socket within moments, with no call of yours.

## Quick example

<!-- given: fun showNewCheckout() -->

```kotlin
import studio.palbase.flags.config

// Read now, with a default for a flag the app does not have (yet).
if (pb.config.bool("checkout.new_flow", default = false)) showNewCheckout()
val greeting = pb.config.string("home.greeting", default = "Hello")
val limit = pb.config.int("cart.max_items", default = 20)
```

In Compose, collect the values, and the screen is drawn again when one changes:

```kotlin
import androidx.compose.runtime.remember

@Composable
fun Greeting() {
    val title = remember(pb) { pb.config.observeString("home.greeting", "Hello") }
    val text by title.collectAsState()
    Text(text)
}
```

## Defaults and startup

Place the [public defaults file](https://palbase.studio/docs/cli/remote-config#bundle-public-defaults) in `src/main/assets/palbase/remote.defaults.json`. The client reads valid data for this account first, then bundled values, then the getter's fallback. A `next_launch` group lets a complete splash screen wait until the next launch. Leave critical decisions live.

```kotlin
import kotlin.time.Duration.Companion.milliseconds
import kotlin.time.Duration.Companion.seconds

suspend fun requiresUpdate(): Boolean {
    val key = "palbase.force_update"
    val check = pb.config.waitFor(listOf(key), 800.milliseconds, 300.seconds)
    val decision = check.bool(key)
    return (decision.isConfirmed || decision.isValidCachedDecision) && decision.value == true
}
```

This allows a cached decision verified within five minutes. Omit the last argument to require fresh confirmation. The shared request can complete after a timeout. Keep collecting `pb.config.observeBool("palbase.force_update", false)` to see subsequent changes.

## Localized text and images

```kotlin
@Composable
fun HomeHeading() {
    val title = remember(pb) { pb.config.content.observeText("home.title", default = "Home") }
    val label by title.collectAsState()
    Text(label)
}
```

Use `observeImage` for a localized image and `observeMetadata` for changes such as a renewed expiry. The SDK uses the current account and preferred languages. For one explicit translation call `pb.config.content.refresh(locale = "tr")` in a coroutine, then use `pb.config.content.text("home.title", locale = "tr")`. Map bundled defaults to local strings and drawables for the first offline launch.

A timed personal translation stops being visible at its deadline, even offline. Until the next successful refresh, `text` tries the local string or plural, then your `default`, then the key. Supply a readable default for each visible label.

The app language stays available separately. The SDK keeps eight recently used explicit languages in memory. Active collectors and pending requests keep their own entries. Collect the flow for as long as the screen displays the translation.

When upgrading, import `studio.palbase.flags.config` and replace the deprecated `pb.flags` with `pb.config`. Both properties use the same client. The deprecated names are supported through 2027-03-20. The first breaking release on or after 2027-03-21 will remove them.

## Reading values

| Member | What it returns |
|---|---|
| `bool(key, default)`, `string(key, default)`, `number(key, default)`, `long(key, default)`, `int(key, default)` | The flag's value as that type, or `default` when there is no such flag or its value is another type. |
| `decode<T>(key)` | An object flag as a `@Serializable` type of yours; `null` when it is missing or does not fit. `decode(key, deserializer)` takes the serializer. |
| `value(key)` | The value as JSON (`JsonElement`), or `null`. |
| `all` | Every flag's value by key. |
| `values` | The same, as a `StateFlow<Map<String, JsonElement>>`. |
| `source(key)` | `bundled` for a value packaged with the app, `system` for a server default or matching condition, `override` for the user’s own value, and `experiment` for an assigned variant. Returns `null` when the key is absent. |
| `version` | The version the values are current as of. |

```kotlin
import kotlinx.serialization.Serializable

@Serializable
data class Banner(val title: String, val color: String)

val banner: Banner? = pb.config.decode<Banner>("home.banner")   // null: no such flag, or not a Banner
```

A value is any JSON the flag's type allows: a boolean, a number, a string or an object.

## A signed-in user's values

The values are one reader's: the signed-in user's, or, with no one signed in, this app's. The values kept on the device are read at launch only when they are the same reader's. When someone signs in or out, the values held go (`values` is empty, and a listener is told their keys), the new reader's are read, and the listener is told again. One reader's values are never shown to another, even for the moment the new ones take to arrive.

## What a value is resolved from

Every read is resolved by the project for its reader, in this order: the user's own value when a signed-in user has one ([Users' own values](https://palbase.studio/docs/backend/flags#users-own-values)), then the variant of an experiment running on the flag, then the flag's first condition that matches, then its default ([How a value is resolved](https://palbase.studio/docs/backend/flags#how-a-value-is-resolved)).

What the client says about itself, with every read:

| Header | Sent as |
|---|---|
| `X-Platform` | `android` |
| `X-OS-Version` | The device's Android version (`Build.VERSION.RELEASE`) |
| `X-Palbase-Client-Version` | The app's `versionName` |
| `Accept-Language` | The user's languages ([Languages](https://palbase.studio/docs/android/overview#languages)) |
| `X-Palbase-Installation` | `pb.installation.id` on both snapshots and deltas |
| `X-Palbase-Installation-Secret` | Proof of the installation for experiments and audience conditions when no one is signed in |

The country a condition reads is that of the address the request came from: the device's own, because the app calls the project directly.

## Experiments

### Shared trials

A shared trial can change a plan and its localized button together. The app receives one selection through the normal readers. Draw both from the app language each time either key changes. A separate locale lookup returns a translation outside the offer.

Use `observeString` and `observeText` to trigger a redraw. Read the current pair together inside the redraw.

```kotlin
import java.util.UUID
import studio.palbase.PalbaseClient
import studio.palbase.flags.config

fun plusOffer(pb: PalbaseClient) =
    pb.config.string("plans.default", "monthly") to
        pb.config.content.text("plus.cta", default = "Continue")

suspend fun offerDidAppear(pb: PalbaseClient, eventId: UUID): Boolean =
    pb.config.reportVisible("plus_card_visible", target = "resource:plus.cta", eventId = eventId)
```

Generate one UUID per presentation. Report only after the whole card is on screen and keep the same UUID for a retry. A download, a read or a view of a previous offer during refresh contributes zero viewers. The method returns `false` when the view is ineligible, already counted for that event ID, or no longer current.

To keep the entire offer fixed during launch, put both keys in a single `next_launch` group. The first launch uses the last complete card or bundled defaults. A new selection can appear at the next launch after a complete download. The SDK checks it again before accepting visibility. A Live startup check for a separate key such as `palbase.force_update` can finish while the button is downloading. [Prepare and publish an offer](https://palbase.studio/docs/cli/remote-config).

### Existing single-flag experiments

When a single-flag experiment supplies the value, reading the flag by key (for example, `pb.config.bool("checkout.new_flow", false)`) reports `$flag_exposure` with `flag`, `experiment` and `variant`. The app must have initialized [Analytics](https://palbase.studio/docs/android/analytics) by using `pb.analytics`, and the person must allow analytics. Analytics records at most one exposure per flag and experiment in each session.

Fetching a snapshot or a delta and reading `all`, `values` or `source(key)` record no exposure. Read the flag by key where the person sees the result. The value is available even when analytics is off.

## Keeping up to date

The flags start being kept current the first time `pb.config` is used: the latest values are read, and the client joins the project's two flags channels on its socket.

| Channel | Who joins | What it says |
|---|---|---|
| `flags:<ref>` | Anyone reading the project's flags, with no one signed in too | The project's flags changed. |
| `flags:<ref>:<user_id>` | That user only | That user's own values changed. |

Told of a newer version, the client asks for what changed since the one it holds (`GET /flags/delta`). When the delta can no longer bring its values up to date, the project answers `410`, and the client reads a whole snapshot instead (`GET /flags/snapshot`, sent with the `ETag` of what it holds, answered `304` when nothing changed). A sign-in or a sign-out reads the values again for whoever is signed in now.

Register `onChange` for future value changes. Read the current value directly when setting up your screen. Renewing an expiry without changing the value leaves the value listener quiet. Keep callbacks short and call the returned function when the screen closes.

```kotlin
val stop = pb.config.onChange { keys -> println("changed: $keys") }
// or, in a coroutine: pb.config.changes.collect { keys -> … }
```

`pb.config.refresh()` brings the values up to date now: what changed since the version held, or a snapshot. It throws `PalbaseError` when the project could not be read, and the values held stay as they are.

## Turning a flag on for one user

A user's own value wins over the flag's conditions: give one from a server ([Users' own values](https://palbase.studio/docs/backend/flags#users-own-values)) or from a terminal, and it reaches their device on their channel:

```sh
palbase remote:users:set <user-id> checkout.new_flow true
palbase remote:users:get <user-id>
```

The debug console is opened for one user the same way ([Debug Console](https://palbase.studio/docs/android/debug-console)).

## Related

- [Content collections](https://palbase.studio/docs/android/content): a blog, a help center or a catalogue
- [Remote Config in your backend](https://palbase.studio/docs/backend/flags): defining flags, conditions and users' own values
- [Realtime](https://palbase.studio/docs/android/realtime): the socket the changes come over
- [Overview](https://palbase.studio/docs/android/overview): the client and its observable state
