> The full documentation index: https://palbase.studio/llms.txt

# Notifications

`pb.notify` is what the app does for the project's messages: it registers the device, tells the app of the pushes the person taps, reads their inbox, shows the project's in-app campaigns, and keeps what they agreed to take. Sending is your server's, with the secret key ([Notifications](https://palbase.studio/docs/backend/notifications)), never the app's.

Pushes, `InboxView` and the campaigns are the phone's own, so the app is built with that part ([The phone's own parts](https://palbase.studio/docs/react-native/overview#the-phones-own-parts)):

```json
{ "expo": { "plugins": [["palbase", { "notify": true }]] } }
```

## Quick example

```tsx
// src/pushes.tsx
import { router } from "expo-router";
import { useEffect } from "react";
import { Button } from "react-native";
import { pb } from "../palbase";

/** Opens what a tapped push leads to. In the root layout, once. */
export function usePushes() {
  useEffect(() => pb.notify.onOpened(({ deepLink }) => {
    if (deepLink) router.push(new URL(deepLink).pathname as "/");
  }), []);
}

export function AskForPushes({ asked }: { asked: (allowed: boolean) => void }) {
  return <Button title="Tell me when it ships" onPress={() => void pb.notify.requestPush().then(asked)} />;
}
```

`requestPush()` shows the system's question where the person has not answered it yet, and says whether they allow notifications. Ask from a tap of theirs, where they see what it is for. `allowed()` says the same without asking.

## Setting up push

**iPhone and iPad.** The plugin adds the push capability and the background mode for silent pushes, and the package registers the device at every launch. The project needs its APNs key ([Apple (APNs)](https://palbase.studio/docs/backend/notifications#every-channel-but-one-needs-a-provider-of-yours)).

**Android.** A push comes through Firebase Cloud Messaging. Put your Firebase project's `google-services.json` beside `app.json`, and name it there:

```json
{ "expo": { "android": { "googleServicesFile": "./google-services.json" } } }
```

Then give the environment the Firebase project's service account:

```sh
palbase notify:providers:set push fcm < service-account.json -E staging
```

The device is known to the project from the app's first launch, signed in or not, so a push reaches people who never signed up. It is the person's while they are signed in, and stops being theirs when they sign out: the next person on the phone does not get their notifications.

## Pushes

| Member | What it is |
|---|---|
| `onOpened(listener)` | The pushes the person tapped, or a button of. The first to listen is told the one that opened the app too |
| `onReceived(listener)` | The pushes that came while the app was in front, and the silent ones that came while it ran |
| `deviceId()` | This device, as the project names it: `ios-` or `android-`, then the installation id a push to one device is sent to (`to: { installation_ids: [id] }`) |
| `unregister()` | The project forgets this device until the app is opened again |

Both listeners return what stops them. A `Push` has its `title`, its `body`, the `data` your server sent with it, its `deepLink`, and the `action` of a button that was tapped. A deep link says where to go, and nothing about who may: check what it asks for as you would any other link.

The system shows a push that comes while the app is in front too. Whether a push was delivered, opened or dismissed is told to the project by itself. A report that cannot go now goes later.

### Buttons on a push

On iPhone and iPad a push shows buttons the app registered, in sets. Your server names a set in the push (`button_set`, [Notifications](https://palbase.studio/docs/backend/notifications#buttons-on-a-push)). Register the sets at every launch:

```ts
// src/push-buttons.ts
import { pb } from "../palbase";

export async function registerButtons(): Promise<void> {
  await pb.notify.registerButtonSets({
    payment_due: [
      { id: "paid", title: "Paid", systemImage: "checkmark" },
      { id: "later", title: "Ask tomorrow" },
    ],
  });
}
```

A tap of a button is answered without opening the app unless the button says `opensApp: true`, and your backend hears it as `notification.action`. Android shows the push without its buttons.

### Pushes while an iPhone app is closed

A push that comes while the app is closed is shown, without its picture, and is not reported as delivered. An extension of the app does both. The plugin does not write one: an app that keeps its `ios` folder in its repository adds it in Xcode, as the [iOS page](https://palbase.studio/docs/ios/notifications#the-notification-service-extension) says.

## The inbox

The signed-in person's inbox holds the messages your backend put there and the copies of pushes it chose to keep. It is the same on every device of theirs.

`InboxView` draws it ready, the newest first, with the cards designed in Studio as they were designed:

```tsx
// src/messages.tsx
import { router } from "expo-router";
import { InboxView } from "palbase/react-native";
import { pb } from "../palbase";

export function Messages({ unread }: { unread: (count: number) => void }) {
  return (
    <InboxView
      client={pb}
      onOpen={(_message, link) => router.push(new URL(link).pathname as "/")}
      onUnread={unread}
      style={{ flex: 1 }}
    />
  );
}
```

A tap marks a message read and opens its link, and a swipe deletes it. What is behind the view shows through it.

| Prop | What it says |
|---|---|
| `onOpen` | A message's link is to be opened. The system opens it unless given |
| `onCustom`, `onOffer` | A card's own button was tapped, or an offer of the catalog's was taken. Such a button is not drawn unless given |
| `onUnread` | How many are unread, each time it changes: what a badge shows |
| `locale` | The language it is written in, the person's own unless given |
| `empty` | What an empty inbox says |
| `accent`, `appearance` | The unread mark's colour, and whether it is drawn for a `light` or a `dark` screen |

An app that draws its own reads `pb.notify.inbox`, whose calls are the web SDK's ([Inbox](https://palbase.studio/docs/web/notifications#inbox)) and need no part of the phone's.

## In-app messages

The project's in-app campaigns, a modal, a banner or a whole screen designed in Studio, are shown over the app once it starts them:

```ts
// src/campaigns.ts
import { router } from "expo-router";
import { pb } from "../palbase";

export function startCampaigns(): void {
  pb.notify.inApp.start({
    onDeepLink: (link) => router.push(new URL(link).pathname as "/"),
    onShowPaywall: (placement) => void pb.palpay.monetization.showPurchaseScreen(placement),
  });
}

export async function levelFinished(level: number): Promise<void> {
  await pb.notify.inApp.trigger("level_finished", { level });
}
```

A campaign is shown when its trigger happens: an event or a screen the app records with `pb.analytics`, or one it names with `trigger`. Triggers are matched on the device, so no event leaves it for them.

The handlers say what the app does with a message's buttons. A link is opened by the system, a code is copied and the push question is asked unless the app takes them itself. A paywall's button is not drawn without `onShowPaywall`, nor a button of the app's own without `onCustom`.

`stop()` shows them no more, and `refresh()` asks for the person's campaigns again.

## What the person takes

```ts
// src/taken.ts
import { pb } from "../palbase";

/** Turns the marketing pushes on or off for the signed-in person. */
export async function takeMarketing(on: boolean): Promise<void> {
  await pb.notify.setPreferences({ push: { marketing: on } });
}
```

`preferences()` answers all of it, by channel (`email`, `sms`, `whatsapp`, `push`) and category. A category the person never chose is on, and `transactional` is always on.

## Related

- [Notifications in your backend](https://palbase.studio/docs/backend/notifications): sending push, email, SMS and WhatsApp, templates, topics and campaigns
- [Analytics & Consent](https://palbase.studio/docs/react-native/analytics): the events a campaign waits for
- [Calls](https://palbase.studio/docs/react-native/calls): a call that rings the phone
