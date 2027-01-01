> The full documentation index: https://palbase.studio/llms.txt

# React Native SDK

`palbase/react-native` is Palbase in a React Native or Expo app for iPhone, iPad and Android: signing people in, your own backend called with types, remote config, files, live channels, messaging, support, AI chats and analytics. Its calls are the [web SDK's](https://palbase.studio/docs/web/overview), so code you wrote for a site runs in the app. What a browser would bring comes from the phone: the session is kept in the keychain, and a file goes up straight from the disk.

What only a phone has is done by Palbase's own [iOS](https://palbase.studio/docs/ios/overview) and [Android](https://palbase.studio/docs/android/overview) SDKs, built into the app: Apple's and Google's sign-in, passkeys, pushes, calls, the video player, agents' voice, purchases and ads.

It needs Expo SDK 58 or newer. An app without Expo adds Expo's modules first ([An app without Expo](#an-app-without-expo)).

## Quick example

The app is registered in the project once per platform, and its settings are written into its own checkout:

```sh
# Once per project: a React Native app is an iPhone app and an Android app.
palbase apps:create ios "Shop" --slug shop-ios --team-id ABCDE12345
palbase apps:create android "Shop" --slug shop-android

# In each environment the app runs against.
palbase apps:env:set shop-ios --bundle com.example.shop -E main
palbase apps:env:set shop-android --package com.example.shop --sha256 play_signing=AB:CD:… -E main

# In the app's folder, the one with package.json.
npx expo install expo-constants expo-crypto expo-secure-store expo-sqlite palbase
palbase apps:sync shop-ios shop-android
```

`pb` in `palbase/` is now the app's client:

```tsx
// App.tsx
import { createUseSession, PalbaseError } from "palbase/react-native";
import { useState } from "react";
import { Button, Text, TextInput, View } from "react-native";
import { pb } from "./palbase";

const useSession = createUseSession(pb);

export default function App() {
  const session = useSession();
  if (session === undefined) return null; // the kept session is being read
  return session ? <Text>Signed in as {session.userId}</Text> : <SignIn />;
}

function SignIn() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [refused, setRefused] = useState("");

  async function signIn() {
    try {
      await pb.auth.signIn(email, password);
    } catch (e) {
      if (!(e instanceof PalbaseError)) throw e;
      setRefused(e.code === "network_error" ? "No connection." : "The address or the password is wrong.");
    }
  }

  return (
    <View>
      <TextInput placeholder="Email" autoCapitalize="none" keyboardType="email-address" value={email} onChangeText={setEmail} />
      <TextInput placeholder="Password" secureTextEntry value={password} onChangeText={setPassword} />
      <Button title="Sign in" onPress={() => void signIn()} />
      <Text>{refused}</Text>
    </View>
  );
}
```

This much runs in Expo Go too, with nothing to set up in Xcode or Gradle.

## The phone's own parts

Name Palbase's plugin in `app.json`, with the parts the app uses, and build the app:

```json
{
  "expo": {
    "plugins": [["palbase", { "notify": true, "calls": true }]]
  }
}
```

```sh
npx expo prebuild --clean
npx expo run:ios      # or run:android, or EAS Build
```

| Part | What it is |
|---|---|
| `"palbase"` alone | Sign-in with [Apple, Google and passkeys](https://palbase.studio/docs/react-native/auth#apple-google-and-passkeys), [uploads that go on in the background](https://palbase.studio/docs/react-native/files), and [proof that a call comes from your app](https://palbase.studio/docs/react-native/backend-calls#proof-that-it-is-your-app) |
| `notify` | [Pushes, the inbox's view and in-app campaigns](https://palbase.studio/docs/react-native/notifications) |
| `video` | [The video player, videos kept on the phone](https://palbase.studio/docs/react-native/videos), and a video made smaller before it is sent |
| `calls` | [Calls](https://palbase.studio/docs/react-native/calls) that ring the phone |
| `voice` | [Talking with an agent](https://palbase.studio/docs/react-native/voice) |
| `palpay` | [Selling in the App Store and in Google Play](https://palbase.studio/docs/react-native/palpay) |
| `ads` | [Ads](https://palbase.studio/docs/react-native/ads) |

The iPhone app is the one the project knows: `ios.bundleIdentifier` and `ios.appleTeamId` in `app.json` are those given to `apps:env:set` and `apps:create`. Under another name or team the phone does not let it keep a session, and signing in fails with `keychain_unavailable`.

The plugin sets what the system asks of the app: its permissions with their words, the background modes, and iOS 18 and Android 8 as the oldest it runs on. A part the app does not name is not in it. Expo Go is an app of its own and has none of them: there, a call of a part says which part is missing and how to add it.

## What is in `pb`

| In `pb` | What it is |
|---|---|
| `pb.auth` | Signing people up, in and out, and who is signed in ([Auth](https://palbase.studio/docs/react-native/auth)) |
| `pb.<backend>` | Your own backend: its calls, uploads and gateways, typed from its contract ([Calling Your Backend](https://palbase.studio/docs/react-native/backend-calls)) |
| `pb.storage`, `pb.videoDownloads` | The person's files, sent from the phone's disk ([Files](https://palbase.studio/docs/react-native/files)), and the videos they keep on it ([Videos](https://palbase.studio/docs/react-native/videos)) |
| `pb.analytics`, `pb.consent` | Events, screens, performance and errors, each while the person allows it ([Analytics & Consent](https://palbase.studio/docs/react-native/analytics)) |
| `pb.config` | Remote config, and in `pb.config.content` the words and pictures you write in Studio ([Remote Config](https://palbase.studio/docs/web/flags)) |
| `pb.socket` | Channels ([Realtime](https://palbase.studio/docs/web/realtime)) |
| `pb.messaging` | The person's direct and group conversations, kept on the phone too ([Messaging](https://palbase.studio/docs/web/messaging)). No app opens an [end-to-end encrypted one](https://palbase.studio/docs/messaging/encrypted#today) yet. Written against `palbase` before 0.204.0? [Moving to the New Messaging](https://palbase.studio/docs/messaging/upgrade) |
| `pb.calls` | The person's voice and video calls ([Calls](https://palbase.studio/docs/react-native/calls)) |
| `pb.support` | The person's tickets with your team ([Support](https://palbase.studio/docs/web/support)) |
| `pb.ai`, `pb.voice` | Chats with the project's agents, templates, and a question asked of a model ([Agent Chats](https://palbase.studio/docs/web/chats)), and talking with an agent out loud ([Voice](https://palbase.studio/docs/react-native/voice)) |
| `pb.notify` | Pushes, the person's inbox, campaigns, and which notifications they take ([Notifications](https://palbase.studio/docs/react-native/notifications)) |
| `pb.palpay` | What the app sells, and what the signed-in customer has: their access, credits and quotas ([PalPay](https://palbase.studio/docs/react-native/palpay)) |
| `pb.ads` | Ads for people who pay nothing ([Ads](https://palbase.studio/docs/react-native/ads)) |
| `pb.wallet`, `pb.commerce` | The person's balances and how they pay at a counter ([Wallet](https://palbase.studio/docs/react-native/wallet)), and the project's store ([Commerce](https://palbase.studio/docs/commerce/overview)) |

A page of the web SDK that a line above opens is written for a browser: its `pb` calls are the same here, and its HTML is not.

### In a component

| Bind once | What the hook answers |
|---|---|
| `createUseSession(pb)` | The session, `null` when no one is signed in, `undefined` until the kept one was read |
| `createUseConfig(pb)` | One value of the remote config, current: `useConfig("checkout.new", false)` |
| `createUseContent(pb)` | A text and a picture you write in Studio: `useText(key)`, `useImage(key)` |

The hooks of calls, videos, voice and the payment code (`useCalls`, `useVideoFeed`, `useVoice`, `useSpendCode`) are on their own pages.

## The environment in the build

`palbase apps:sync` writes the settings of every environment both apps are set in:

```text
palbase/
├── project.json              the checkout's project and apps
├── index.ts                  pb and connect
├── backends/backend.ts       each backend's typed client (pb.backend)
├── src/                      each environment's settings, and the choice between them
└── environments/             each environment's settings and contracts, as JSON
```

Commit it, and run the command again when the project changes. `palbase apps:sync --check` exits 1 in CI when it is not what the project gives now ([Syncing an App's Settings](https://palbase.studio/docs/apps/sync)).

A release runs in the production environment. Any other build runs in the environment the backends' clients were made from, which `palbase apps:sync --types staging` chooses. Name another for one build:

```sh
EXPO_PUBLIC_PALBASE_ENVIRONMENT=staging npx expo start
```

In EAS Build, set `EXPO_PUBLIC_PALBASE_ENVIRONMENT` in the profile's `env`. A name the checkout does not have stops the app as it starts, and says which there are.

## `connect(options)`

`pb` makes its client the first time it is used. An app with options gives them with `connect`, before anything reads `pb`:

```ts
// src/start.ts
import { connect } from "../palbase";

connect({
  analytics: { sessionStart: false }, // everything the app tells of itself, but this
  consent: { start: { analytics: "denied" }, textVersion: "2026-12" },
  language: "tr",
});
```

They are the web SDK's ([`createClient(options)`](https://palbase.studio/docs/web/overview#createclientoptions)), but for `analytics`, which is what a phone's app tells of itself ([What the app tells by itself](https://palbase.studio/docs/react-native/analytics#what-the-app-tells-by-itself)). The app's version is `app.json`'s, unless `appVersion` says another.

## Errors

A call that fails throws a `PalbaseError` with `status`, `code`, `message`, `requestId` and `retryAfter`; a call to your own backend, a `BackendError`. Both are the web SDK's ([Error Handling](https://palbase.studio/docs/web/errors)). `network_error`, with status `0`, is a phone with no connection.

## An app without Expo

The client reads the keychain, the disk and the app's version through Expo's modules, which a React Native app of its own adds:

```sh
npx install-expo-modules@latest
npx expo install expo-constants expo-crypto expo-secure-store expo-sqlite palbase
```

The app is on the React Native version Expo's SDK is made for, which is 0.88 for SDK 58. On a newer one the first command stops with `Unable to find compatible Expo SDK version`.

On 0.88 that command leaves two things to you:

- **The iPhone app's start.** `AppDelegate.swift` and `SceneDelegate.swift` are changed by hand, as [Expo's guide](https://docs.expo.dev/bare/installing-expo-modules/) shows. Until then the app does not compile: `overriding declaration requires an 'override' keyword`.
- **Where the release build finds Expo's command.** npm may keep it inside `expo`'s own folder, and the build then stops with `Cannot find module '@expo/cli'`. In Xcode's build phase **Bundle React Native code and images**, and in `android/app/build.gradle`, write

  ```js
  require.resolve('@expo/cli', { paths: [require.resolve('expo/package.json')] })
  ```

  in place of `require.resolve('@expo/cli')`.

The plugin works as `expo prebuild` writes the native projects, so [the phone's own parts](#the-phones-own-parts) are for an app whose `ios` and `android` folders are made that way.

## Related

- [Auth](https://palbase.studio/docs/react-native/auth): signing people in
- [Calling Your Backend](https://palbase.studio/docs/react-native/backend-calls): the typed client
- [Syncing an App's Settings](https://palbase.studio/docs/apps/sync): what `apps:sync` writes and when it refuses
