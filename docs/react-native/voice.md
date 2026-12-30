> The full documentation index: https://palbase.studio/llms.txt

# Voice

`pb.voice` is a person talking with one of the project's agents out loud: the microphone goes to the voice provider, the agent's voice comes back, and what each says is written in the chat. What a voice may do and what it costs is in [AI › Voice](https://palbase.studio/docs/backend/ai#voice).

The sound is the phone's own, so the app is built with that part ([The phone's own parts](https://palbase.studio/docs/react-native/overview#the-phones-own-parts)):

```json
{ "expo": { "plugins": [["palbase", { "voice": true }]] } }
```

The plugin adds words for the microphone's question on iPhone; say them your own way in `app.json`'s `ios.infoPlist.NSMicrophoneUsageDescription`. To go on talking with the app in the background, add `"UIBackgroundModes": ["audio"]` there.

## Quick example

```tsx
// src/talk.tsx
import { PalbaseError, useVoice, type LiveVoice } from "palbase/react-native";
import { useEffect, useRef, useState } from "react";
import { Button, Text, View } from "react-native";
import { pb } from "../palbase";

export function Talk({ chatId, refused }: { chatId: string; refused: (why: string) => void }) {
  const [voice, setVoice] = useState<LiveVoice>();
  const left = useRef(false);

  useEffect(() => {
    left.current = false;
    return () => {
      left.current = true;
    };
  }, []);
  useEffect(() => () => void voice?.close(), [voice]);

  async function start() {
    try {
      const started = await pb.voice.talk(chatId);
      // The person left while it connected: the microphone does not stay open behind them.
      if (left.current) await started.close();
      else setVoice(started);
    } catch (e) {
      if (!(e instanceof PalbaseError)) throw e;
      refused(e.code === "microphone_denied" ? "Allow the microphone in Settings." : e.message);
    }
  }

  return voice ? <Talking voice={voice} /> : <Button title="Talk" onPress={() => void start()} />;
}

const SAYS = { connecting: "Connecting", connected: "Listening", disconnected: "Connecting again", failed: "The connection was lost", closed: "Ended" };

function Talking({ voice }: { voice: LiveVoice }) {
  const { phase, isMuted } = useVoice(voice);
  return (
    <View>
      <Text>{SAYS[phase]}</Text>
      <Button title={isMuted ? "Unmute" : "Mute"} onPress={() => void voice.mute(!isMuted)} />
      <Button title="End" onPress={() => void voice.close()} />
    </View>
  );
}
```

`talk` asks the person for their microphone the first time, starts the chat's voice as them and connects this device to it. A refusal is a `PalbaseError`: `microphone_denied` when they said no, or the project's own, such as `ai_limit_reached`. The chat is one of the person's ([Agent Chats](https://palbase.studio/docs/web/chats)).

The sound plays from the speaker, or from the person's headset when one is connected.

| Member of `LiveVoice` | What it is |
|---|---|
| `id` | The voice's id in its chat |
| `state` | How it is now, which `useVoice` draws: its `phase` (`connecting`, `connected`, `disconnected` while it is being made again, `failed`, `closed`) and `isMuted` |
| `mute(on)` | Turns the microphone off and on |
| `onError(listener)` | What the voice provider says went wrong while the voice goes on |
| `close()` | Ends it: the microphone, the connection and the chat's voice |

A voice whose connection failed lets go of the microphone by itself. Its `close()` still ends it in the chat, so call it either way. It ends by itself when the person signs out, or somebody else signs in.

`talk` takes the live `model` and the `voice` that speaks, the project's own unless you name one. An app that sets the phone's sound up itself passes `ownAudio: true`.

What is said, by either, is a message of the chat as it is said, so an open chat draws the conversation as it goes.

## Other ways to start one

```ts
// src/voices.ts
import type { LiveVoice, StartedVoice } from "palbase/react-native";
import { pb } from "../palbase";

/** A template of the project's that speaks live is talked to without a chat. */
export function talkToHost(name: string): Promise<LiveVoice> {
  return pb.voice.talkToTemplate("host", { variables: { name } });
}

/** A voice your own backend starts: your route takes the phone's offer, and answers what the project gave it. */
export function talkThroughBackend(startVoice: (offer: string) => Promise<StartedVoice>): Promise<LiveVoice> {
  return pb.voice.connect(startVoice);
}
```

A voice your backend starts is given instructions and context no app may give ([AI › Voice](https://palbase.studio/docs/backend/ai#voice)). Its `close()` ends it on this device, and your backend closes the voice it started.

## Related

- [AI › Voice](https://palbase.studio/docs/backend/ai#voice): starting, telling and closing a voice from your backend
- [Agent Chats](https://palbase.studio/docs/web/chats): the chat a voice belongs to
- [Calls](https://palbase.studio/docs/react-native/calls): the person's calls with other people
