> The full documentation index: https://palbase.studio/llms.txt

# Calls

`pb.calls` is the signed-in person's voice and video calls. A call rings the phone with the app closed, over the lock screen too: on iPhone through the system's own call screen, on Android through a call notification that opens your app. In the app you draw the call your own way. Kinds of call, who may call whom and what a call costs are in [Calls](https://palbase.studio/docs/calls/overview).

Calls are the phone's own, so the app is built with that part ([The phone's own parts](https://palbase.studio/docs/react-native/overview#the-phones-own-parts)):

```json
{ "expo": { "plugins": [["palbase", { "calls": true, "notify": true }]] } }
```

## Quick example

```tsx
// src/call-button.tsx
import { PalbaseError } from "palbase/react-native";
import { Button } from "react-native";
import { pb } from "../palbase";

export function CallButton({ userId, refused }: { userId: string; refused: (why: string) => void }) {
  async function call() {
    try {
      await pb.calls.call(userId, { video: true });
    } catch (e) {
      if (!(e instanceof PalbaseError)) throw e;
      refused(e.code === "in_another_call" ? "You are in a call already." : e.message);
    }
  }
  return <Button title="Call" onPress={() => void call()} />;
}
```

Each device of theirs rings. The answer is the call on this device, a `LiveCall`, and a refusal is a `PalbaseError`: `not_allowed`, `in_another_call`, `quota_exceeded` and the rest of [Calls over HTTP](https://palbase.studio/docs/calls/http#making-a-call).

## Setting up

**iPhone and iPad.** The plugin adds the push capability, the background modes, and words for the microphone's and the camera's questions. Say them your own way in `app.json`'s `ios.infoPlist` (`NSMicrophoneUsageDescription`, `NSCameraUsageDescription`). A closed app is rung through the project's APNs key, the one its [notifications](https://palbase.studio/docs/react-native/notifications#setting-up-push) use. The Simulator has no call screen of the system's: calls ring in the open app there.

**Android.** Calls ring through Firebase Cloud Messaging: `google-services.json` goes where [Notifications](https://palbase.studio/docs/react-native/notifications#setting-up-push) says. The package adds the permissions, the services and the notification a call needs, and a ring opens your app's own activity.

From Android 14 the person may say whether an app fills a locked screen. Without it a ring is a notification with its buttons at the top of the screen:

```ts
// src/full-screen.ts
import { pb } from "../palbase";

export async function askForFullScreen(): Promise<void> {
  if (!(await pb.calls.canRingFullScreen())) await pb.calls.openFullScreenSettings();
}
```

In Google Play Console, declare the foreground services of type phone call, microphone, camera and media projection. An app whose person force-stopped it does not ring until it is opened again: that is Android's rule.

## Drawing the call

`useCalls(pb).showing` is the call to draw: the one that rings, else the one the person is in, and for a moment one that ended. Put it over the whole app once, and a call is drawn wherever the person is:

```tsx
// src/call-screen.tsx
import { CallVideo, useCall, useCalls, type LiveCall } from "palbase/react-native";
import type { ReactNode } from "react";
import { Button, Modal, SafeAreaView, Text, View } from "react-native";
import { pb } from "../palbase";

/** Around the app's root layout. */
export function WithCalls({ children }: { children: ReactNode }) {
  const { showing } = useCalls(pb);
  return (
    <View style={{ flex: 1 }}>
      {children}
      <Modal visible={showing !== undefined}>{showing && <CallScreen key={showing.id} call={showing} />}</Modal>
    </View>
  );
}

function CallScreen({ call }: { call: LiveCall }) {
  const { title, phase, people, hasVideo, isMuted } = useCall(call);
  return (
    <SafeAreaView style={{ flex: 1 }}>
      <Text>{title}</Text>
      <Text>{phase}</Text>
      {people.map((person) =>
        person.hasVideo || person.sharesScreen ? (
          <CallVideo key={person.userId} call={call} of={person.userId} screen={person.sharesScreen} style={{ flex: 1 }} />
        ) : null,
      )}
      {hasVideo && <CallVideo call={call} style={{ width: 110, height: 160 }} />}
      {phase === "ringing" ? (
        <Button title="Accept" onPress={() => void call.accept()} />
      ) : (
        <Button title={isMuted ? "Unmute" : "Mute"} onPress={() => void call.setMuted(!isMuted)} />
      )}
      <Button title={phase === "ringing" ? "Decline" : "Hang up"} onPress={() => void call.hangUp()} />
    </SafeAreaView>
  );
}
```

`<CallVideo of>` draws a person's camera, with `screen` the screen they share, and without `of` this device's own camera. A picture is empty until there is one, which `person.hasVideo`, `person.sharesScreen` and the call's `hasVideo` say.

`useCalls` also has the parts by themselves: `ringing`, `current`, and `live` for every call on the device.

## The call

`useCall(call)` is a call as it is now, and `call.state` the same outside a component:

| In the state | What it is |
|---|---|
| `phase` | `ringing`, `invited` (asked into a group that does not ring), `calling`, `connecting`, `connected`, `reconnecting`, `elsewhere` (in it on another of their devices), `ended` |
| `endReason` | Why it ended: `hung_up`, `canceled`, `declined`, `missed`, `busy`, `failed`, `ended`, `left` a group that goes on, `answered_elsewhere` |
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

```ts
// src/groups.ts
import type { LiveCall } from "palbase/react-native";
import { pb } from "../palbase";

export function callTeam(userIds: string[]): Promise<LiveCall> {
  return pb.calls.callGroup(userIds, { video: true });
}

/** Later, or on another device of theirs: one they missed, declined or left. */
export function comeBack(callId: string): Promise<LiveCall> {
  return pb.calls.join(callId);
}
```

With `ring: false` nobody's phone rings: whoever is asked joins when they like, and their call is `invited` until then.

## A call at a place

A channel of your app, or a conversation of [Messaging](https://palbase.studio/docs/web/messaging), can have a call that people come into without being called. `useCallPlace` follows that place for as long as it is drawn:

```tsx
// src/meeting.tsx
import { useCallPlace } from "palbase/react-native";
import { Button } from "react-native";
import { pb } from "../palbase";

export function ChannelMeeting({ channelId }: { channelId: string }) {
  const meeting = pb.calls.place(`channel:${channelId}`);
  const { call, error } = useCallPlace(meeting);
  if (error) return <Button title="Try again" onPress={() => void meeting.refresh()} />;
  if (call) return <Button title="Join the meeting" onPress={() => void meeting.join()} />;
  return <Button title="Start a meeting" onPress={() => void meeting.start({ ring: false })} />;
}
```

A conversation's place is `conversation:` and its id. One call goes on at a place at a time: starting another is refused with a `PlaceBusyError`, whose `call` is the one going on. `not_allowed` is the project's rule saying no ([A call at a place](https://palbase.studio/docs/calls/overview#a-call-at-a-place)).

## Sharing a screen

`call.setScreenShare(true)` sends this device's screen into the call, apart from the camera, and the others draw it with `<CallVideo screen>`. The system asks the person first. On Android the whole screen is shared, and `screen_share_denied` says they did not let it.

On iPhone the app's own screen is shared. `configure({ screenShare })` says otherwise: `"appWindow"` is the app's window drawn from its views, which the system asks nobody about and has no video in it. `"broadcastExtension"` is the whole screen, through a Broadcast Upload Extension that an app keeping its `ios` folder adds in Xcode ([Sharing a screen](https://palbase.studio/docs/ios/calls#sharing-a-screen)).

## The iPhone's call screen

```ts
// src/call-kit.ts
import { pb } from "../palbase";

export async function everyCallOnTheSystemsScreen(): Promise<void> {
  await pb.calls.configure({ callKit: "always" });
}
```

Unless told otherwise, the system's screen carries a call that comes while the app is closed, behind another or the phone is locked, and the app's own screen rings in the open app. `"always"` gives every call to the system's screen, and `"never"` none, so calls ring in the open app alone. What you say is kept for the next launches, since a call can start the app before its JavaScript runs.

## Calling the team about a ticket

```ts
// src/support-call.ts
import type { LiveCall } from "palbase/react-native";
import { pb } from "../palbase";

export function callSupport(ticketId: string): Promise<LiveCall> {
  return pb.calls.callSupport(ticketId);
}
```

The ticket is open and has someone of the team on it: it says who is rung. The call is drawn as any other ([Support](https://palbase.studio/docs/web/support#ticket-calls)).

## Calls that were

`pb.calls.history({ missed: true, limit: 20 })` answers a page of the person's calls, the newest first, and `pb.calls.get(id)` one of them.

## Related

- [Calls](https://palbase.studio/docs/calls/overview): kinds of call, who may call whom, a call's life, prices
- [Ringing](https://palbase.studio/docs/calls/ringing): how a call rings each platform, and what its push carries
- [Notifications](https://palbase.studio/docs/react-native/notifications): the push providers a ring goes through
