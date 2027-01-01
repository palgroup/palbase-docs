> The full documentation index: https://palbase.studio/llms.txt

# Analytics & Consent

`pb.analytics` is what the app's people do, how long its requests take, and the errors nothing in it caught. `pb.consent` is what the person allowed: `analytics` for events and screens, `performance` for timings, `diagnostics` for errors in full. A key with neither the person's choice nor a starting value collects nothing.

## Quick example

```ts
// src/start.ts
import { connect } from "../palbase";

connect({
  analytics: true, // what the app tells by itself
  // Until the person chooses, nothing goes.
  consent: { start: { analytics: "denied", performance: "denied", diagnostics: "denied" }, textVersion: "2026-12" },
});
```

```tsx
// src/ask.tsx
import { useEffect, useState } from "react";
import { Button, Text, View } from "react-native";
import { pb } from "../palbase";

/** Asks once, and again when the words change (textVersion). */
export function AskConsent() {
  const [asking, setAsking] = useState<string[]>([]);
  useEffect(() => {
    pb.consent.needsAsking().then(setAsking, () => {}); // no connection: at the next start
  }, []);
  if (asking.length === 0) return null;

  function choose(state: "granted" | "denied") {
    pb.consent.setMany(Object.fromEntries(asking.map((key) => [key, state])));
    setAsking([]);
  }

  return (
    <View>
      <Text>May the app keep how you use it, to become better?</Text>
      <Button title="Allow" onPress={() => choose("granted")} />
      <Button title="Do not allow" onPress={() => choose("denied")} />
    </View>
  );
}
```

A choice stands on the phone the moment it is made, and goes to the project with when it was made. `pb.consent.keys()` has each key's own words, by language, for a screen that asks key by key. The rest is the web SDK's: [Consent](https://palbase.studio/docs/web/consent).

## Events and screens

```ts
// src/checkout.ts
import { pb } from "../palbase";

export function checkedOut(items: number): void {
  pb.analytics.capture("checkout_started", { items, plan: "pro" });
}
```

With Expo Router, the root layout tells of each screen by its route, which holds no id of anyone's (`shop/[id]`):

```tsx
// app/_layout.tsx
import { Slot, useSegments } from "expo-router";
import { useEffect } from "react";
import { pb } from "../palbase";

export default function Layout() {
  const screen = useSegments().join("/") || "home";
  useEffect(() => pb.analytics.screen(screen), [screen]);
  return <Slot />;
}
```

| Member of `pb.analytics` | What it does |
|---|---|
| `capture(event, properties?)` | Records something the person did |
| `screen(name, properties?)` | Records a screen |
| `identify(traits?)` | Says more of the signed-in person. Who they are, the sign-in says by itself |
| `people` | What is kept of the person beside their events: `set`, `setOnce`, `add`, `unset` |
| `log(text, level?)`, `report()` | Keeps a line on the phone, and sends the lines kept so far as what led to an error |
| `flush()` | Sends what is waiting. It goes by itself every few seconds, and as the person leaves the app |

What could not be sent — no network, a project that could not answer — waits on the phone and goes by itself: after 5 seconds, 30 seconds and then every 2 minutes while the app runs, when the app comes back to the front, and at its next launch. An event keeps the time it happened, and is counted once however often it is sent. Up to 1,000 events and 1,000 timings wait; past them the oldest go first.

## What the app tells by itself

`analytics: true` turns all of these on, and an object turns some off (`{ timezone: false }`):

| Option | What it tells | Key |
|---|---|---|
| `install` | `$install`, once: the first time analytics is allowed, timed at the first launch | `analytics` |
| `appUpdated` | `$app_updated`, on the first launch of a new version | `analytics` |
| `appOpen`, `appBackground` | `$app_open` each time the app comes before the person, `$app_background` each time they leave it | `analytics` |
| `sessionStart` | `$session_start`: 30 minutes without an event end a session | `analytics` |
| `timezone` | The person's time zone, as their `$timezone` property | `analytics` |
| `network` | How long each of the client's requests took, and how it ended | `performance` |
| `errors` | An error nothing in the app caught | `analytics`, `diagnostics` |

An error is told as what it was and where it was thrown. Its message is never sent, because it may hold what a person wrote. One that ended the app is a `$crash` event on its next launch.

React shows an error thrown while drawing to its nearest error boundary, and a release of the app without one closes. Expo Router has a boundary of its own; tell of what it catches with `pb.analytics.log(…, "error")` and `pb.analytics.report()`.

## Related

- [Analytics](https://palbase.studio/docs/web/analytics): the events' rules, people, audiences and the calls under them
- [Consent](https://palbase.studio/docs/web/consent): the keys, and whose the choices are
