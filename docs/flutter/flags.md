> The full documentation index: https://palbase.studio/llms.txt

# Remote Config

`pb.config` is the project's settings as this person's app sees them: each value resolved by the project for the app's platform, version and language, and for the signed-in person. It is read without waiting, from the copy the device keeps, and a change made in Studio reaches the app over the project's connection with no call of yours.

## Quick example

<!-- given: widget NewCheckout, widget Checkout -->

```dart
ListenableBuilder(
  listenable: pb.config,
  builder: (context, _) => pb.config.bool('checkout.new_flow', fallback: false) ? const NewCheckout() : const Checkout(),
)
```

Outside a widget, read it the same way:

```dart
final greeting = pb.config.string('home.greeting', fallback: 'Hello');
final limit = pb.config.int('cart.max_items', fallback: 20);
```

## Reading values

| Member | What it returns |
|---|---|
| `bool`, `string`, `number`, `int` `(key, fallback:)` | The value as that type, or `fallback` when there is none or it is another type |
| `value(key)` | The value as JSON gives it, or null |
| `all` | Every value by key |
| `source(key)` | Where it comes from: the app's own defaults, a rule, the person's own value, an experiment |
| `version` | The version of the config the device holds |
| `refresh()` | Asks the project now. It is asked by itself too: as the app opens, and when it changes |

The first moment after launch, before the device's copy is read, every value is its fallback. An app that must not show one even then awaits it:

```dart
Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await pb.config.ready;
  runApp(const Placeholder());
}
```

When someone signs in or out, the values held go and the new reader's are read. One person's values are never shown to another.

## The values an app ships with

The app's first run has no copy yet. Keep the values it starts with in the checkout, and `palbase apps:sync` puts them in the package:

```sh
palbase remote:defaults:pull --key checkout.new_flow --key home.greeting
palbase apps:sync
```

## Waiting for the project's word

For a choice that is not to change once it is shown, such as a required update, wait for the project itself, up to a limit:

```dart
Future<bool> requiresUpdate() async {
  const key = 'palbase.force_update';
  final check = await pb.config.waitFor([key], timeout: const Duration(milliseconds: 800), maxAge: const Duration(minutes: 5));
  final decision = check.decision(key);
  return (decision.isConfirmed || decision.isValidCachedDecision) && decision.value == true;
}
```

`maxAge` accepts an answer the device got that recently when the wait fails. `check.reason` says why the wait ended.

## Words and pictures

`pb.config.content` has the project's texts and images in the person's language, written in Studio:

```dart
ListenableBuilder(
  listenable: pb.config.content,
  builder: (context, _) {
    final hero = pb.config.content.image('home.hero');
    return Column(
      children: [
        if (hero != null) Image.memory(hero.bytes, semanticLabel: hero.alt),
        Text(pb.config.content.text('home.title', args: {'name': 'Ada'}, fallback: 'Welcome')),
      ],
    );
  },
)
```

Until the project's words are there, and where it has none, `text` gives `fallback`, or the key. `image` gives null, and the app shows its own. `args` go into the words' `{places}`, with the language's plural rules. `text(key, locale: 'tr')` reads one language.

## Experiments

Reading a value by its key where the person sees the result is what counts them in an experiment on it. Analytics records it, while the person allows analytics. For a trial that changes a whole card, say so once it is on the screen:

<!-- given: eventId: String -->

```dart
final counted = await pb.config.reportVisible('plus_card_visible', target: 'resource:plus.cta', eventId: eventId);
```

Use one `eventId`, a UUID, for one showing of the card, and the same one for a retry.

## Related

- [Remote Config in your backend](https://palbase.studio/docs/backend/flags): defining values, conditions and people's own
- [Remote Config from the CLI](https://palbase.studio/docs/cli/remote-config): the same from a terminal, and the defaults file
- [Analytics & Consent](https://palbase.studio/docs/flutter/analytics): what records an experiment's viewers
