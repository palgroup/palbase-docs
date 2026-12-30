> The full documentation index: https://palbase.studio/llms.txt

# Flutter SDK

`palbase_flutter` is Palbase in a Flutter app for iPhone, iPad and Android: signing people in, your own backend called with types, remote config, analytics, live channels, files and AI chats. Under the Dart API runs the iOS SDK on iPhone and the Android SDK on Android, so the session is kept in the keychain or behind the Android keystore, calls are retried and renewed the same way, and a person sees the same thing on both.

It needs Flutter 3.50, iOS 18 and Android 8 (`minSdk = 26`).

The version on this page is **0.3.0**.

## Quick example

The app is registered in the project once per platform, and its settings are written into its own checkout:

```sh
# Once per project: a Flutter app is an iPhone app and an Android app.
palbase apps:create ios "Shop" --slug shop-ios --team-id ABCDE12345
palbase apps:create android "Shop" --slug shop-android

# In each environment the app runs against.
palbase apps:env:set shop-ios --bundle com.example.shop -E main
palbase apps:env:set shop-android --package com.example.shop --sha256 play_signing=AB:CD:… -E main

# In the app's folder, the one with pubspec.yaml.
palbase apps:sync shop-ios shop-android
flutter pub add palbase_flutter 'palbase_project:{"path":"palbase"}'
```

`palbase/` is now a Dart package of the app's own, `palbase_project`, and `pb` in it is the client:

<!-- given: widget Home, widget SignIn -->

```dart
// lib/main.dart
import 'package:material_ui/material_ui.dart';
import 'package:palbase_flutter/palbase_flutter.dart';
import 'package:palbase_project/palbase.dart';

Future<void> main() async {
  await pb.start();
  runApp(const App());
}

class App extends StatelessWidget {
  const App({super.key});

  @override
  Widget build(BuildContext context) => MaterialApp(
    home: ValueListenableBuilder(
      valueListenable: pb.auth.state,
      builder: (context, state, _) => switch (state) {
        AuthLoading() => const SizedBox.shrink(),
        AuthSignedOut() => const SignIn(),
        AuthSignedIn() => const Home(),
      },
    ),
  );
}
```

## The packages

| Package | What it adds |
|---|---|
| `palbase_flutter` | `pb` and everything in the table below |
| `palbase_messaging` | `pb.messaging`: the person's direct and group conversations ([Messaging](https://palbase.studio/docs/flutter/messaging)) |
| `palbase_notify` | `pb.notify`: pushes, the inbox, in-app campaigns and what the person takes ([Notifications](https://palbase.studio/docs/flutter/notifications)) |
| `palbase_palpay` | `pb.palpay`: what the app sells in both stores and on the web, and what the person has ([PalPay](https://palbase.studio/docs/flutter/palpay)) |
| `palbase_support` | `pb.support`: the person's tickets with your team ([Support](https://palbase.studio/docs/flutter/support)) |
| `palbase_wallet` | `pb.wallet`: the person's balances, and the code they pay with at a counter ([Wallet](https://palbase.studio/docs/flutter/wallet)) |
| `palbase_commerce` | `pb.commerce`: the project's store: catalog, cart, orders ([Commerce](https://palbase.studio/docs/flutter/commerce)) |
| `palbase_calls` | `pb.calls`: voice and video calls that ring a closed app ([Calls](https://palbase.studio/docs/flutter/calls)) |
| `palbase_video` | `VideoView`: a stored video's player, feeds, videos kept on the phone and smaller ones to send ([Videos](https://palbase.studio/docs/flutter/videos)) |
| `palbase_voice` | `pb.voice`: talking with one of the project's agents out loud ([Voice](https://palbase.studio/docs/flutter/voice)) |

| In `pb` | What it is |
|---|---|
| `pb.auth` | Signing people up, in and out, and who is signed in ([Auth](https://palbase.studio/docs/flutter/auth)) |
| `pb.<backend>` | Your own backend: its calls, uploads and [gateways](https://palbase.studio/docs/flutter/gateways), typed from its contract ([Calling Your Backend](https://palbase.studio/docs/flutter/backend-calls)) |
| `pb.config` | Remote config, and in `pb.config.content` the words and pictures you write in Studio ([Remote Config](https://palbase.studio/docs/flutter/flags)) |
| `pb.realtime` | Channels ([Realtime](https://palbase.studio/docs/flutter/realtime)) |
| `pb.storage` | The person's files ([Storage](https://palbase.studio/docs/flutter/storage)) |
| `pb.ai` | Chats with the project's agents, templates, and a question asked of a model ([AI](https://palbase.studio/docs/flutter/ai)) |
| `pb.analytics`, `pb.consent`, `pb.tracking` | Events, screens and performance, each while the person allows it ([Analytics & Consent](https://palbase.studio/docs/flutter/analytics)) |

Each module begins as it is first used, and one that is not used costs nothing at launch.

## Setting up the platforms

**iPhone and iPad.** In Xcode, set the Runner target's minimum deployment to iOS 18. Add the **Keychain Sharing** capability with the group `$(PRODUCT_BUNDLE_IDENTIFIER).palbase`: without it the SDK keeps no session, and sign-in fails with `keychain_unavailable`. The SDK comes through Swift Package Manager, which Flutter uses by itself. An app with passkeys adds **Associated Domains** with the entry `auth.associated_domains` names in its settings, `webcredentials:<ref>.palbase.studio`.

**Android.** Set `minSdk` to 26:

```text
// android/app/build.gradle.kts
defaultConfig {
    minSdk = 26
}
```

The package names the repository Palbase's Android SDK is published in, so there is none to add. Passkeys need the SHA-256 of every certificate the app is signed with: `palbase apps:env:set` takes each with its label.

## The environment in the build

`palbase apps:sync` writes the settings of every environment both apps are set in:

```text
palbase/
├── project.json                 the checkout's project and apps
├── pubspec.yaml                 the package, palbase_project
├── lib/
│   ├── palbase.dart             pb
│   ├── backends/backend.dart    each backend's Dart client (pb.backend)
│   └── src/                     each environment's settings
└── environments/                each environment's settings and contracts, as JSON
```

Commit it, and run the command again when the project changes. `palbase apps:sync --check` exits 1 in CI when it is not what the project gives now ([Syncing an App's Settings](https://palbase.studio/docs/apps/sync)).

A release build runs in the production environment. Any other build runs in the environment the backends' clients were made from, which `palbase apps:sync --types staging` chooses. Name another for one build:

```sh
flutter run --dart-define=PALBASE_ENVIRONMENT=staging
flutter build ipa --dart-define=PALBASE_ENVIRONMENT=staging
```

The app holds the settings of the environment it was built for and of no other. A name the checkout does not have stops the app as it starts, and says which there are.

## Starting

`pb.start()` before `runApp` is for an app that wants its analytics from the first moment, or that says what its consent starts as. Any other app can leave it out.

```dart
Future<void> main() async {
  await pb.start(
    consent: const PalbaseConsentOptions(textVersion: '2026-12'),
    analytics: const PalbaseAnalyticsOptions(crashes: false),
  );
  runApp(const Placeholder());
}
```

## Drawing what changes

What a screen draws is a `ValueListenable` or a `Listenable`, so Flutter's own builders redraw it and no state library is needed:

| Listen to | What it holds |
|---|---|
| `pb.auth.state` | Who is signed in |
| `pb.auth.permissions` | What they may do, for showing and hiding controls |
| `pb.config`, `pb.config.content` | The config's values, and the project's words and pictures |
| `channel.state` | A realtime channel's shared entries |
| `chat.state` | An AI chat as it is written |
| `pb.messaging.conversations()`, `pb.messaging.conversation(id)` | The person's conversations, and one of them |
| `pb.support.tickets()`, `pb.support.ticket(id)` | The person's tickets with your team, and one of them |
| `pb.wallet.balances`, `pb.wallet.spendCode(key)` | The person's balances, and a code to pay with |
| `pb.commerce.cart(id, storeId: …)` | A cart |
| `pb.calls.showing`, a `LiveCall`, `pb.calls.place(name)` | The call to draw, how it goes, and the one at a place |

What happens once, such as a gateway's event or a broadcast, is a `Stream`.

## Errors

A call that fails throws a `PalbaseException`:

| Member | What it is |
|---|---|
| `status` | The HTTP status; `0` when the request was never answered |
| `code` | A word that stays the same: the server's (`invalid_credentials`, `rate_limited`) or the client's (`network_error`) |
| `message` | What happened, in a sentence |
| `requestId` | The request's id, to find it in the environment's [Logs](https://palbase.studio/docs/getting-started/logs) |
| `retryAfter` | How long the server asked to wait, when it said |
| `body` | The refusal's body as it was sent |

```dart
try {
  await pb.auth.signIn(email: 'ada@example.com', password: 'wrong');
} on PalbaseException catch (e) {
  switch (e.code) {
    case 'invalid_credentials':
      debugPrint('The address or the password is wrong.');
    case 'network_error':
      debugPrint('No connection.');
    default:
      debugPrint('${e.code} (request ${e.requestId})');
  }
}
```

A call to your own backend throws a `BackendException`, which is a `PalbaseException` that also says what kind of failure it was ([Errors](https://palbase.studio/docs/flutter/backend-calls#errors)).

## What is not here yet

The packages run on iPhone, iPad and Android; a Flutter app for the web or the desktop has no Palbase package.

## Related

- [Auth](https://palbase.studio/docs/flutter/auth): signing people in
- [Calling Your Backend](https://palbase.studio/docs/flutter/backend-calls): the typed Dart client
- [Syncing an App's Settings](https://palbase.studio/docs/apps/sync): what `apps:sync` writes and when it refuses
