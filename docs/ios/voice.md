> The full documentation index: https://palbase.studio/llms.txt

# Voice

A chat of the project's agents can be talked to out loud ([AI › Voice](https://palbase.studio/docs/backend/ai#voice)). `PBVoice` (the `PalbaseVoice` product) is that voice on the device: the microphone goes to the platform's voice provider and its voice comes back, over WebRTC. The app makes the WebRTC offer, the app's own backend starts the voice with it, and the provider's key never leaves the platform.

## Install

`PalbaseVoice` ships directly in `https://github.com/palgroup/palbase-swift` for **iOS 18+** and **macOS 15+** with zero external dependencies:

```swift
.package(url: "https://github.com/palgroup/palbase-swift", from: "0.54.0")
```

Link `PalbaseVoice`; it brings `Palbase` with it. The app's Info.plist says why it asks for the microphone, in `NSMicrophoneUsageDescription`.

## Quick example

The backend starts the voice for the signed-in member, from a route of its own:

```ts
// src/modules/support/voice.controller.ts
import { Body, Controller, Palbase, Param, Post, User, z, type UserT } from "palbase/backend";

const Offer = z.object({ sdp: z.string().min(1) });

@Controller("/voice")
export class VoiceController {
  // The app's WebRTC offer in; the voice's id and the provider's answer out.
  @Post("/{chatId}")
  async start(@Param("chatId") chatId: string, @Body(Offer) body: z.infer<typeof Offer>, @User() user: UserT): Promise<{ id: string; sdp: string }> {
    const voice = await Palbase.ai.chats.voice.start(chatId, { transport: { type: "webrtc", sdp: body.sdp }, as: user.id });
    return { id: voice.id, sdp: voice.transport.sdp ?? "" };
  }

  @Post("/{chatId}/{voiceId}/close")
  async close(@Param("chatId") chatId: string, @Param("voiceId") voiceId: string, @User() user: UserT): Promise<{ seconds: number }> {
    const voice = await Palbase.ai.chats.voice.close(chatId, voiceId, { as: user.id });
    return { seconds: voice.seconds };
  }
}
```

The app connects, after `palbase apps:sync` wrote the backend's client:

```swift
import Palbase
import Palbe
import PalbaseVoice

@MainActor
func talk(chatId: String) async throws -> PBVoice {
    try await PBVoice.connect(start: { sdp in
        // The offer through the app's own backend; the voice it started and the provider's answer back.
        let started = try await pb.backend.voice.start(chatId: chatId, .init(sdp: sdp))
        return PBStartedVoice(id: started.id, sdp: started.sdp)
    }, onState: { state in
        print("voice:", state.rawValue)
    })
}
```

## Connecting

`PBVoice.connect(start:audioSession:iceTimeout:onError:onState:)` asks the person for their microphone, sets up the audio session, makes the peer connection and its offer, gathers its network candidates (for `iceTimeout`, 10 seconds at most by default), and hands the offer to `start`. `start` is the round trip to your backend; it returns a `PBStartedVoice(id:sdp:)`, the voice's id and the provider's answer. `connect` returns once the answer is set.

| Parameter | What it says |
|---|---|
| `start` | The offer (an SDP) in, the voice and its answer out, through your backend. |
| `audioSession` | `.managed` (the default): the voice sets the audio session up for voice chat, on the speaker unless something else is connected, and turns it off on close, letting other apps' sound come back. `.app`: the app set it up already and keeps it. |
| `iceTimeout` | How long the offer's candidates are gathered at most. |
| `onError` | The provider's word that something went wrong in the voice. |
| `onState` | The connection's state each time it changes. |

A microphone the person refuses throws `microphone_denied`. A refusal from your backend, or the connecting task cancelled, closes whatever was opened.

## The voice

`PBVoice` is on the main actor:

| Member | What it does |
|---|---|
| `id` | The voice your backend started: what it reads, tells and closes it by. |
| `state` | The connection's state: `new`, `connecting`, `connected`, `disconnected`, `failed` or `closed`. |
| `mute(_:)`, `muted` | Stops the provider hearing the microphone, and says whether it does not. |
| `close()` | Ends it here: the connection, the microphone, and the audio session it set up. |

Call `close()` when the voice is done, and close it on your backend too (`Palbase.ai.chats.voice.close`). A `PBVoice` the app lets go of without closing it is closed as it goes, so the microphone does not stay open behind it.

## Private tool requests over PCM

For an app that already captures audio, link `PalbaseAI`. The signed-in member can start a private stream in an existing chat with `pb.ai.voice.start(chatId: chatId, transport: .pcm, model: model, delegation: .client, clientTools: ["resize"], textOnly: true)`. This example assumes the member selected a Realtime model and your agent exposes a client tool named `resize`. Starting a live voice can incur a charge. Ask before starting capture and show a stop control throughout the stream.

Use the returned voice ID with `pb.ai.voice.appendAudio`. Send mono signed little-endian PCM16 at 24 kHz for Realtime. For Gemini Live, omit `textOnly` and use 16 kHz. Gemini Live generates billable output audio even if the app stays silent. Number the chunks from one and keep each chunk between 1 and 500 ms.

In a separate task, call `pb.ai.voice.nextAction`. An empty result means the wait expired. While executing an action, pass its ID as `activeId` to the next wait. Stop local work immediately on interruption. Confirm the member still permits each operation, validate the arguments and verify the outcome before calling `reply`. On local stop, stop capture and the worker, then call `cancelActions` and `close`. After a disconnect, check whether the previous change took effect before accepting another request.

## What was said

What is said either way is the chat's. A member who has the chat's gateway joined sees it in the chat's state ([Gateways](https://palbase.studio/docs/ios/gateways#chat-gateways)): each line as a message of kind `.voice`, with `voice.role` `.user` or `.assistant`, and `state.voice` (its `status`, `started` or `closed`, `mine`, `seconds` and `closeReason`), with an item when it begins and when it ends.

## Related

- [AI › Voice](https://palbase.studio/docs/backend/ai#voice): starting, telling and closing a voice from your backend
- [Gateways](https://palbase.studio/docs/ios/gateways): the chat's state, where what was said arrives
- [Calling Your Backend](https://palbase.studio/docs/ios/backend-calls): the generated client the offer goes through
