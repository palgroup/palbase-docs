> The full documentation index: https://palbase.studio/llms.txt

# Calls

`pb.calls` is the signed-in person's voice and video calls. A call rings the phone with the app closed, over the lock screen too: on iPhone through the system's own call screen, on Android through a call notification that opens your app. In the app you draw the call your own way. It is a package of its own, `palbase_calls`. Kinds of call, who may call whom and what a call costs are in [Calls](https://palbase.studio/docs/calls/overview).

```sh
flutter pub add palbase_calls palbase_notify
```

## Quick example

<!-- given: userId: String -->

```dart
import 'package:palbase_calls/palbase_calls.dart';

final call = await pb.calls.call(userId, video: true);
await call.setMuted(true);
```

Each device of theirs rings. The answer is the call on this device, a `LiveCall`, and a refusal is a `PalbaseException`: `not_allowed`, `in_another_call`, `quota_exceeded` and the rest of [Calls over HTTP](https://palbase.studio/docs/calls/http#making-a-call).

## Setting up

**iPhone and iPad.** In Xcode, on the Runner target:

- add the **Push Notifications** capability, and **Background Modes** with *Voice over IP* and *Audio, AirPlay, and Picture in Picture*;
- say in `Info.plist` why the app asks for the microphone (`NSMicrophoneUsageDescription`) and, for video calls, the camera (`NSCameraUsageDescription`).

A closed app is rung through the project's APNs key, the one its [notifications](https://palbase.studio/docs/flutter/notifications#setting-up-push) use. The package registers the phone for calls and answers the system for you, and the app writes no app delegate code. The Simulator has no call screen of the system's: calls ring in the open app there.

**Android.** Calls ring through Firebase Cloud Messaging: `google-services.json` and its Gradle plugin go where [Notifications](https://palbase.studio/docs/flutter/notifications#setting-up-push) says. The package adds the permissions, the services and the notification a call needs, and a ring opens your app's own activity.

From Android 14 the person may say whether an app fills a locked screen. Without it a ring is a notification with its buttons at the top of the screen:

```dart
import 'package:palbase_calls/palbase_calls.dart';

if (!await pb.calls.canRingFullScreen()) {
  await pb.calls.openFullScreenSettings();
}
```

In Google Play Console, declare the foreground services of type phone call, microphone, camera and media projection. An app whose person force-stopped it does not ring until it is opened again: that is Android's rule.

## Drawing the call

`pb.calls.showing` is the call to draw: the one that rings, else the one the person is in, and for a moment one that ended. Put it over the whole app once, and a call is drawn wherever the person is:

<!-- given: widget Home -->

```dart
import 'package:palbase_calls/palbase_calls.dart';

class App extends StatelessWidget {
  const App({super.key});

  @override
  Widget build(BuildContext context) => MaterialApp(
    home: const Home(),
    builder: (context, app) => ValueListenableBuilder(
      valueListenable: pb.calls.showing,
      builder: (context, call, _) => Stack(
        children: [
          app!,
          if (call != null) Positioned.fill(child: CallScreen(call, key: ValueKey(call.id))),
        ],
      ),
    ),
  );
}

class CallScreen extends StatelessWidget {
  const CallScreen(this.call, {super.key});

  final LiveCall call;

  @override
  Widget build(BuildContext context) => ValueListenableBuilder(
    valueListenable: call,
    builder: (context, state, _) => Material(
      child: SafeArea(
        child: Column(
          children: [
            Text(state.title),
            Text(state.phase.name),
            for (final person in state.people)
              if (person.sharesScreen)
                Expanded(child: CallVideo.screen(call, of: person.userId))
              else if (person.hasVideo)
                Expanded(child: CallVideo(call, of: person.userId)),
            if (state.hasVideo) SizedBox(width: 110, height: 160, child: CallVideo.mine(call)),
            if (state.phase == CallPhase.ringing)
              FilledButton(onPressed: call.accept, child: const Text('Accept'))
            else
              TextButton(onPressed: () => call.setMuted(!state.isMuted), child: Text(state.isMuted ? 'Unmute' : 'Mute')),
            TextButton(onPressed: call.hangUp, child: Text(state.phase == CallPhase.ringing ? 'Decline' : 'Hang up')),
          ],
        ),
      ),
    ),
  );
}
```

`CallVideo` draws a person's camera, `CallVideo.screen` the screen they share, and `CallVideo.mine` this device's own camera. A picture is empty until there is one, which `person.hasVideo`, `person.sharesScreen` and `state.hasVideo` say.

`pb.calls` also has the parts by themselves: `ringing`, `current`, and `live` for every call on the device.

## The call

A `LiveCall` is a `ValueListenable`: `call.value` is a `CallState`, and whoever listens is told as it changes.

| In the state | What it is |
|---|---|
| `phase` | `ringing`, `invited` (asked into a group that does not ring), `calling`, `connecting`, `connected`, `reconnecting`, `elsewhere` (in it on another of their devices), `ended` |
| `endReason` | Why it ended: `CallEndReason.hungUp`, `.canceled`, `.declined`, `.missed`, `.busy`, `.failed`, `.ended`, `.left` a group that goes on, `.answeredElsewhere` |
| `title` | What a screen names it by: the caller of one that rings, else the others' names |
| `caller`, `people` | Who called, and the others in it, each with `name`, `imageUrl`, `isHere`, `isSpeaking`, `hasVideo`, `sharesScreen` |
| `isIncoming`, `isVideo`, `isGroup` | What kind of call it is |
| `connectedAt` | When it was answered, or the person came into a group: what a duration counts from |
| `isMuted`, `isCameraOn`, `isFrontCamera`, `isSpeakerOn`, `isSharingScreen` | How the controls stand |
| `audioRoute`, `audioRoutes` | Where the sound goes and where it can, on Android |
| `metadata`, `place` | The caller's app's own words about the call, and [the place](#a-call-at-a-place) it is held at |

| On the call | What it does |
|---|---|
| `accept()`, `decline()` | Answers a call that rings, or turns it down. `answered_elsewhere` when another of their devices was first |
| `hangUp()` | Leaves the call, or takes back one that is being made |
| `setMuted(…)`, `setSpeaker(…)` | The microphone, and the speaker |
| `setCamera(…)`, `flipCamera()` | The camera of a video call, and the other camera |
| `setAudioRoute(route)` | Takes the sound to one of `audioRoutes`, on Android |
| `invite(userIds)` | Asks more people in: a call of two becomes a group, going on |
| `setScreenShare(…)` | [Shares the screen](#sharing-a-screen), or stops |

The microphone, and the camera in a video call, are asked for when a call is first made or answered. On Android a call without the microphone is refused with `microphone_denied`. On iPhone it goes on in silence, so ask someone who said no to allow it in Settings.

## Groups

<!-- given: users: List<String>, callId: String -->

```dart
import 'package:palbase_calls/palbase_calls.dart';

final call = await pb.calls.callGroup(users, video: true);

// Later, or on another device of theirs: one they missed, declined or left.
final again = await pb.calls.join(callId);
```

With `ring: false` nobody's phone rings: whoever is asked joins when they like, and their call is `CallPhase.invited` until then.

## A call at a place

A channel of your app, or a conversation of [Messaging](https://palbase.studio/docs/flutter/messaging), can have a call that people come into without being called. `pb.calls.place` is that place, followed for as long as it is drawn:

```dart
import 'package:palbase_calls/palbase_calls.dart';

class ChannelMeeting extends StatelessWidget {
  const ChannelMeeting({super.key, required this.channelId});

  final String channelId;

  @override
  Widget build(BuildContext context) {
    final meeting = pb.calls.place('channel:$channelId');
    return ValueListenableBuilder(
      valueListenable: meeting,
      builder: (context, state, _) => switch (state) {
        CallPlaceState(:final failure?) => TextButton(onPressed: meeting.refresh, child: Text('${failure.message} Try again')),
        CallPlaceState(call: null) => TextButton(onPressed: () => meeting.start(ring: false), child: const Text('Start a meeting')),
        _ => TextButton(onPressed: meeting.join, child: const Text('Join the meeting')),
      },
    );
  }
}
```

A conversation's place is `conversation:` and its id. One call goes on at a place at a time: starting another is refused as `place_busy`, and the exception's `call` is the one going on. `not_allowed` is the project's rule saying no ([A call at a place](https://palbase.studio/docs/calls/overview#a-call-at-a-place)).

## Sharing a screen

`call.setScreenShare(true)` sends this device's screen into the call, apart from the camera, and the others draw it with `CallVideo.screen`. The system asks the person first. On Android the whole screen is shared, and `screen_share_denied` says they did not let it.

On iPhone the app's own screen is shared. `pb.calls.configure` says otherwise:

- `CallScreenSource.appWindow`: the app's window drawn from its views. The system asks nobody, a video is not in it, and it works in the Simulator.
- `CallScreenSource.broadcastExtension`: the whole screen, with the app in the background too, through a Broadcast Upload Extension you add in Xcode. [Sharing a screen](https://palbase.studio/docs/ios/calls#sharing-a-screen) in the iOS pages has its steps.

## The iPhone's call screen

```dart
import 'package:palbase_calls/palbase_calls.dart';

await pb.calls.configure(callKit: CallKitUse.always, icon: 'CallIcon', ringtone: 'ring.caf');
```

Unless told otherwise, the system's screen carries a call that comes while the app is closed, behind another or the phone is locked, and the app's own screen rings in the open app. `CallKitUse.always` gives every call to the system's screen, and `CallKitUse.never` none, so calls ring in the open app alone. `icon` is a 40-point template image and `ringtone` a sound file, both in the Runner target. What you say is kept for the next launches, since a call can start the app before its Dart code runs.

## Calls that were

```dart
import 'package:palbase_calls/palbase_calls.dart';

final page = await pb.calls.history(missed: true, limit: 20);
for (final call in page.calls) {
  debugPrint('${call.createdAt.toLocal()} ${call.endReason ?? call.state}');
}
```

`pb.calls.api` has the other calls an app may make of [the module's API](https://palbase.studio/docs/calls/http), such as a call's transcript.

## Related

- [Calls](https://palbase.studio/docs/calls/overview): kinds of call, who may call whom, a call's life, prices
- [Ringing](https://palbase.studio/docs/calls/ringing): how a call rings each platform, and what its push carries
- [Notifications](https://palbase.studio/docs/flutter/notifications): the push providers a ring goes through
- [Support](https://palbase.studio/docs/flutter/support): calling the team about a ticket
