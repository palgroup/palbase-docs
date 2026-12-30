> The full documentation index: https://palbase.studio/llms.txt

# Notifications

`pb.notify` is what the app does for the project's messages: it registers the device, tells the app of the pushes the person taps, reads their inbox, shows the project's in-app campaigns, and keeps what they agreed to take. It is a package of its own, `palbase_notify`. Sending is your server's, with the secret key ([Notifications](https://palbase.studio/docs/backend/notifications)), never the app's.

```sh
flutter pub add palbase_notify
```

## Quick example

<!-- given: void openPage(String path) -->

```dart
import 'package:palbase_notify/palbase_notify.dart';

final allowed = await pb.notify.requestPush();

final taps = pb.notify.opened.listen((push) {
  if (push.deepLink case final link?) openPage(link.path);
});
```

`requestPush()` shows the system's question where the person has not answered it yet, and says whether they allow notifications. Ask from a tap of theirs, where they see what it is for. `allowed()` says the same without asking.

## Setting up push

**iPhone and iPad.** In Xcode, add the **Push Notifications** capability to the Runner target, and **Background Modes** with *Remote notifications* for silent pushes. The package registers the device at every launch, and the app writes no app delegate code for it. The project needs its APNs key ([Apple (APNs)](https://palbase.studio/docs/backend/notifications#every-channel-but-one-needs-a-provider-of-yours)).

**Android.** A push comes through Firebase Cloud Messaging. Put your Firebase project's `google-services.json` in `android/app`, and apply its Gradle plugin:

```text
// android/settings.gradle.kts, in plugins { }
id("com.google.gms.google-services") version "4.6.0" apply false

// android/app/build.gradle.kts, in plugins { }
id("com.google.gms.google-services")
```

Then give the environment the Firebase project's service account:

```sh
palbase notify:providers:set push fcm < service-account.json -E staging
```

The device is known to the project from the app's first launch, signed in or not, so a push reaches people who never signed up. It is the person's while they are signed in, and stops being theirs when they sign out: the next person on the phone does not get their notifications.

## Pushes

| Member | What it is |
|---|---|
| `opened` | The pushes the person tapped, or a button of. The first to listen is told the one that opened the app too |
| `received` | The pushes that came while the app was in front, and the silent ones that came while it ran |
| `deviceId()` | This device, as the project names it: `ios-` or `android-`, then the installation id a push to one device is sent to (`to: { installation_ids: [id] }`) |
| `devices()` | The person's devices |
| `unregister()` | The project forgets this device until the app is opened again |

A `PalbasePush` has its `title`, its `body`, the `data` your server sent with it, its `deepLink`, and the `action` of a button that was tapped. A deep link says where to go, and nothing about who may: check what it asks for as you would any other link.

The system shows a push that comes while the app is in front too. A message of [Messaging](https://palbase.studio/docs/flutter/messaging)'s is not shown then, and `pb.messaging.incoming` gives it to the app instead.

Whether a push was delivered, opened or dismissed is told to the project by itself. A report that cannot go now goes later.

### Buttons on a push

On iPhone and iPad a push shows buttons the app registered, in sets. Your server names a set in the push (`button_set`, [Notifications](https://palbase.studio/docs/backend/notifications#buttons-on-a-push)). Register the sets at every launch:

```dart
import 'package:palbase_notify/palbase_notify.dart';

await pb.notify.registerButtonSets({
  'payment_due': const [
    PushButton(id: 'paid', title: 'Paid', systemImage: 'checkmark'),
    PushButton(id: 'later', title: 'Ask tomorrow'),
  ],
});
```

A tap of a button is answered without opening the app unless the button says `opensApp: true`, and your backend hears it as `notification.action`. Android shows the push without its buttons.

### Pushes while an iPhone app is closed

An extension of the app tells the project that a push reached the phone with the app closed, and shows the push's picture. Without it such a push is shown, with no picture, and is not reported as delivered.

1. In Xcode, *File › New › Target › Notification Service Extension*. Give the target the `PalbaseNotificationService` product of the `palbase-swift` package, which the app already has, and replace its `NotificationService.swift`:

   ```swift
   import PalbaseNotificationService

   final class NotificationService: PalbaseNotificationService {}
   ```

2. Give the app and the extension the same **App Groups** group, such as `group.com.example.shop`, and the same **Keychain Sharing** group, the app's `<bundle id>.palbase`.
3. Name the group as the app starts:

   ```dart
   await pb.start(appGroup: 'group.com.example.shop');
   ```

The extension finds the project by what the app kept as it ran, so the app has to have been opened once.

An app with `palbase_messaging` gives the extension `PalbaseMessagingNotificationService` instead: it does the same, and brings a message's conversation to the phone too.

## The inbox

The signed-in person's inbox holds the messages your backend put there and the copies of pushes it chose to keep. It is the same on every device of theirs.

`InboxView` draws it ready, the newest first, with the cards designed in Studio as they were designed:

<!-- given: void openPage(String path) -->

```dart
import 'package:palbase_notify/palbase_notify.dart';

class Messages extends StatelessWidget {
  const Messages({super.key});

  @override
  Widget build(BuildContext context) => Scaffold(
    appBar: AppBar(title: const Text('Messages')),
    body: InboxView(pb, onOpen: (message, link) => openPage(link.path)),
  );
}
```

A tap marks a message read and opens its link, and a swipe deletes it. What is behind the view shows through it.

| Parameter | What it says |
|---|---|
| `onOpen` | A message's link is to be opened. The system opens it unless given |
| `onCustom`, `onOffer` | A card's own button was tapped, or an offer of the catalog's was taken. Such a button is not drawn unless given |
| `onUnread` | How many are unread, each time it changes: what a badge shows |
| `locale` | The language it is written in, the person's own unless given |
| `empty` | What an empty inbox says |
| `accent`, `brightness` | The unread mark's colour, and whether it is drawn for a light or a dark screen |

An app that draws its own reads `pb.notify.inbox`:

```dart
import 'package:palbase_notify/palbase_notify.dart';

final page = await pb.notify.inbox.list(limit: 20);
for (final item in page.items) {
  debugPrint('${item.readAt == null ? '•' : ' '} ${item.title}: ${item.body}');
}
```

| Method | What it does |
|---|---|
| `list(limit:, cursor:, locale:)` | A page, newest first: `items`, `nextCursor` and `unread` |
| `unread()` | How many are unread |
| `markRead(ids)`, `markAllRead()` | Marks messages read, on every device |
| `remove(id)` | Deletes a message, from every device |

An `InboxItem` has its `title`, `body`, `image`, `deepLink`, `category` and `data`, and `createdAt`, `expiresAt` and `readAt`. `card` is the definition of a card designed in Studio, as JSON.

## In-app messages

The project's in-app campaigns, a modal, a banner or a whole screen designed in Studio, are shown over the app once it starts them:

<!-- given: void openPage(String path), void showPaywall(String placement) -->

```dart
import 'package:palbase_notify/palbase_notify.dart';

pb.notify.inApp.start(
  InAppHandlers(
    onDeepLink: (link) => openPage(link.path),
    onShowPaywall: showPaywall,
  ),
);

await pb.notify.inApp.trigger('level_finished', properties: {'level': 3});
```

A campaign is shown when its trigger happens: an event or a screen the app records with `pb.analytics`, or one it names with `trigger`. Triggers are matched on the device, so no event leaves it for them.

`InAppHandlers` says what the app does with a message's buttons. A link is opened by the system, a code is copied and the push question is asked unless the app takes them itself. A paywall's button is not drawn without `onShowPaywall`, nor a button of the app's own without `onCustom`.

`stop()` shows them no more, and `refresh()` asks for the person's campaigns again.

## What the person takes

```dart
import 'package:palbase_notify/palbase_notify.dart';

final takes = await pb.notify.preferences(); // channel → category → whether they take it
await pb.notify.setPreferences({
  'push': {'marketing': !(takes['push']?['marketing'] ?? true)},
});

await pb.notify.follow('release-notes');
```

The channels are `email`, `sms`, `whatsapp` and `push`. A category the person never chose is on, and `transactional` is always on. `follow` and `unfollow` are for the topics the project opened to its people.

## Related

- [Notifications in your backend](https://palbase.studio/docs/backend/notifications): sending push, email, SMS and WhatsApp, templates, topics and campaigns
- [Analytics & Consent](https://palbase.studio/docs/flutter/analytics): the events a campaign waits for
- [Messaging](https://palbase.studio/docs/flutter/messaging): the person's conversations
