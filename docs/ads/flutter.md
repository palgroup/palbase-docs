> The full documentation index: https://palbase.studio/llms.txt

# Ads in Flutter

The `palbase_ads` package shows the ads of your [placements](https://palbase.studio/docs/ads/overview#make-a-placement) in a Flutter app on iPhone, iPad and Android. It needs Flutter 3.50, iOS 18 and Android 8.

## Set it up

**1. Register the app**, once for each platform, and give it its place in the environment it runs in:

```bash
palbase apps:create ios "Kora" --slug kora-ios --team-id ABCDE12345
palbase apps:env:set kora-ios --bundle com.example.kora -E main
palbase apps:create android "Kora" --slug kora-android
palbase apps:env:set kora-android --package com.example.kora -E main
```

**2. Write the project's package**, in the Flutter app's folder, and add it with the ads:

```bash
palbase apps:sync kora-ios kora-android
flutter pub add palbase_ads palbase_flutter 'palbase_project:{"path":"palbase"}'
```

`palbase/` holds both apps' settings. Commit it.

**3. Raise the app's minimum versions:** in Xcode the Runner target's **Minimum Deployments** to 18.0, and in `android/app/build.gradle.kts`:

```kotlin
// android/app/build.gradle.kts
android {
    defaultConfig {
        minSdk = 26
    }
}
```

`pb` is your project's client, ready to use:

```dart
import 'package:palbase_ads/palbase_ads.dart';
import 'package:palbase_project/palbase.dart';
```

A release runs in the production environment. For one build in another: `flutter run --dart-define=PALBASE_ENVIRONMENT=staging`.

## A banner

<!-- given: widget Today -->

```dart
Column(
  children: [
    const Expanded(child: Today()),
    AdBanner(pb, placement: 'home_banner'),
  ],
)
```

It is as wide as its place and 60 points high, or 90 from 728 points wide. With no ad it takes no room. A new ad comes by itself, only while the banner is on the screen and nothing covers it.

## A full screen

<!-- given: void showResults() -->

```dart
Future<void> endSession() async {
  await pb.ads.show('session_end');
  showResults();
}
```

The ad covers the app. `show` answers once it is gone, or at once when there is none. Call it between two parts of the app, never in the middle of one. A game pauses itself before the call.

## An ad for a reward

<!-- given: void giveHint() -->

```dart
final ad = await pb.ads.show('one_hint');
if (ad.rewarded) giveHint();
```

`pb.ads.load('one_hint')` gets the ad and its video ready, and says whether there is one: offer the hint only then. The video starts without sound, and the person turns the sound on.

`ad.reason` says why there was no ad or no reward: `AdReason.subscriber`, `AdReason.capped`, `AdReason.closed` and [the others](https://palbase.studio/docs/ads/overview#when-there-is-no-ad). `ad.reward` is the reward as Palbase gave it.

A placement that gives [credits](https://palbase.studio/docs/ads/rewards#credits-given-by-palpay) gives them to the person signed in with `pb.auth`, and adds them to their balance by itself. Nobody signed in: `AdReason.signInRequired`. On iPhone, signing in needs the Keychain Sharing capability on the Runner target, with the group `$(PRODUCT_BUNDLE_IDENTIFIER).palbase`: the session is kept there.

## Info.plist

```bash
palbase ads:setup
```

Run it once in the Flutter project's folder. It writes the ad networks Palbase works with into the iPhone app's Info.plist, so that Apple can tell an advertiser which ad an install came from. Test ads need none.

## Other platforms

On the web, macOS, Windows and Linux the package shows nothing: a banner takes no room, and `show` answers `AdReason.unavailable`. For a website there is [the web SDK](https://palbase.studio/docs/web/ads).
