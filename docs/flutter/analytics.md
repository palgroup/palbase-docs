> The full documentation index: https://palbase.studio/llms.txt

# Analytics & Consent

`pb.analytics` is what the app's people do, how the app performs, and its log. `pb.consent` is what the person allowed: `analytics` for events and screens, `performance` for timings, `diagnostics` for the log. While a key is not granted, nothing of it is recorded.

## Quick example

<!-- given: widget Home -->

```dart
// lib/main.dart
import 'package:material_ui/material_ui.dart';
import 'package:palbase_flutter/palbase_flutter.dart';
import 'package:palbase_project/palbase.dart';

Future<void> main() async {
  // Until the person chooses, analytics records nothing.
  await pb.start(
    consent: const PalbaseConsentOptions(start: {'analytics': ConsentState.denied}, textVersion: '2026-12'),
  );
  runApp(
    MaterialApp(
      navigatorObservers: [PalbaseScreenObserver(pb.analytics)], // each named route is a screen
      home: const Home(),
    ),
  );
}

void checkedOut(int items) => pb.analytics.capture('checkout_started', properties: {'items': items, 'plan': 'pro'});
```

Start the client before `runApp`: from then on it tells of the app's installs, its visits and its opening time by itself.

## Asking for consent

```dart
Future<void> askOnce(BuildContext context, Future<bool> Function(BuildContext) sheet) async {
  if ((await pb.consent.needsAsking()).isEmpty || !context.mounted) return;
  final agreed = await sheet(context);
  final state = agreed ? ConsentState.granted : ConsentState.denied;
  await pb.consent.setMany({'analytics': state, 'performance': state, 'diagnostics': state});
}
```

| Member of `pb.consent` | What it does |
|---|---|
| `keys()` | Every key of the project, with the words to ask it in, by language |
| `state(key)` | What it is now; null when nobody chose |
| `set(key, state)`, `setMany(choices)` | Keeps the person's choice, on the device and with their account |
| `needsAsking([keys])` | Those the person is to be asked about where they are |
| `region()` | Where they are, and which law holds there |
| `lastDeniedAt(key)` | When they last refused it: a reason not to ask again soon |
| `changes` | A `Stream` of each choice as it is made |

`PalbaseConsentOptions.start` says what each key is until the person chooses, `textVersion` is the version of the words they are asked with, and `customKeys` adds the app's own (`custom.newsletter`). The keys themselves are the same in every SDK ([The keys](https://palbase.studio/docs/web/consent#the-keys)).

On iPhone, tracking across other companies' apps also needs Apple's question. `pb.tracking.requestAuthorization()` asks it, and answers `notRequired` on Android. Say why the app asks in its Info.plist (`NSUserTrackingUsageDescription`).

## Events and screens

| Member of `pb.analytics` | What it does |
|---|---|
| `capture(event, properties:)` | Records something the person did |
| `screen(name, properties:)` | Records a screen. `PalbaseScreenObserver` does it for each route with a name |
| `identify(properties)` | Says more of the signed-in person. Who they are, the sign-in says by itself |
| `people` | What is kept of the person beside their events: `set`, `setOnce`, `add`, `unset` |
| `flush()` | Sends what is waiting. It goes by itself every few seconds, and as the app leaves the screen |

What could not be sent — no network, a project that could not answer — waits on the phone and goes by itself: after 5 seconds, 30 seconds and then every 2 minutes while the app runs, when the app comes back to the front, and at its next launch. An event keeps the time it happened, and is counted once however often it is sent. Up to about 1,000 events and 1,000 timings wait; past them the oldest go first.

## Performance and the log

```dart
Future<void> loadCatalog(Future<void> Function() load) async {
  final trace = pb.analytics.startTrace('catalog_load');
  try {
    await load();
  } finally {
    trace.stop(attributes: {'source': 'network'});
  }
}
```

`measure(name, value)` records a value the app timed itself, and `recordRequest(…)` a request it made to someone else; the SDK's own are recorded by themselves. `log(text, level:)` keeps a line on the device, and `report()` sends the lines kept so far as what led to an error.

A Dart error nothing in the app caught is reported as what it was and where it was thrown. Its message is never sent, because it may hold what a person wrote.

What the client tells by itself is in `PalbaseAnalyticsOptions`: `install`, `appOpen`, `appBackground`, `sessionStart`, `appUpdated`, `timezone`, `network`, `appStart`, `crashes`, `frames` and `errors`. Each is on until `pb.start` turns it off.

## Related

- [Consent](https://palbase.studio/docs/web/consent): the keys, and whose the choices are
- [Remote Config](https://palbase.studio/docs/flutter/flags#experiments): what counts a person in an experiment
