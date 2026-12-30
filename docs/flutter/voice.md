> The full documentation index: https://palbase.studio/llms.txt

# Voice

`pb.voice` is a person talking with one of the project's agents out loud: the microphone goes to the voice provider, the agent's voice comes back, and what each says is written in the chat. It is a package of its own, `palbase_voice`. What a voice may do and what it costs is in [AI › Voice](https://palbase.studio/docs/backend/ai#voice).

```sh
flutter pub add palbase_voice
```

## Quick example

<!-- given: chatId: String -->

```dart
import 'package:palbase_voice/palbase_voice.dart';

final voice = await pb.voice.talk(chatId);
```

`talk` asks the person for their microphone the first time, starts the chat's voice as them and connects this device to it. It fails with a `PalbaseException`: `microphone_denied` when they said no, or the project's own refusal, such as `ai_limit_reached`. The chat is one of the person's ([AI](https://palbase.studio/docs/flutter/ai#the-persons-chats)).

## Setting up

**iPhone and iPad.** Say in `Info.plist` why the app asks for the microphone (`NSMicrophoneUsageDescription`). To go on talking with the app in the background, add **Background Modes** with *Audio, AirPlay, and Picture in Picture* to the Runner target.

**Android.** Nothing to add: the package brings the microphone's permission.

The sound plays from the speaker, or from the person's headset when one is connected.

## A screen to talk in

```dart
import 'dart:async';

import 'package:palbase_voice/palbase_voice.dart';

class Talk extends StatefulWidget {
  const Talk({super.key, required this.chatId});

  final String chatId;

  @override
  State<Talk> createState() => _TalkState();
}

class _TalkState extends State<Talk> {
  LiveVoice? _voice;

  Future<void> _start() async {
    final voice = await pb.voice.talk(widget.chatId);
    // The person left while it connected: the microphone does not stay open behind them.
    if (!mounted) return voice.close();
    setState(() => _voice = voice);
  }

  @override
  void dispose() {
    unawaited(_voice?.close());
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final voice = _voice;
    if (voice == null) return FilledButton(onPressed: _start, child: const Text('Talk'));
    return ListenableBuilder(
      listenable: Listenable.merge([voice.state, voice.muted]),
      builder: (context, _) => Row(
        children: [
          Text(switch (voice.state.value) {
            LiveVoiceState.connected => 'Listening',
            LiveVoiceState.failed => 'The connection was lost',
            LiveVoiceState.closed => 'Ended',
            _ => 'Connecting',
          }),
          TextButton(
            onPressed: () => voice.mute(!voice.muted.value),
            child: Text(voice.muted.value ? 'Unmute' : 'Mute'),
          ),
        ],
      ),
    );
  }
}
```

| Member of `LiveVoice` | What it is |
|---|---|
| `id` | The voice's id in its chat |
| `state` | How the connection goes, a `ValueListenable`: `connecting`, `connected`, `disconnected` while it is being made again, `failed`, `closed` |
| `mute(on)`, `muted` | Turns the microphone off and on, and says which it is |
| `errors` | What the voice provider says went wrong while the voice goes on |
| `close()` | Ends it: the microphone, the connection and the chat's voice |

A voice whose connection failed lets go of the microphone by itself. Its `close()` still ends it in the chat, so call it either way.

`talk` takes the live `model` and the `voice` that speaks, the project's own unless you name one. With `delegation: AIVoiceRequestDelegation.events` what the person asks for is your backend's to do, not a turn of the chat. An app that sets the phone's sound up itself passes `ownAudio: true`.

## What was said

Each line is a message of the chat as it is said, so an open chat draws the conversation as it goes. `message.voice` says that it was spoken, and by whom:

<!-- given: chat: AIChatHandle -->

```dart
for (final message in chat.state.value.messages) {
  final speaker = message.voice?.role;
  debugPrint('${speaker == ChatVoiceRole.assistant ? 'Agent' : 'You'}: ${message.text}');
}
```

`chat.state.value.voice` is the chat's last voice, live or ended, with how long it lasted and why it ended.

## Other ways to start one

A template of the project's that speaks live is talked to without a chat:

```dart
import 'package:palbase_voice/palbase_voice.dart';

final host = await pb.voice.talkToTemplate('host', variables: {'name': 'Ada'});
```

A voice your own backend starts is given instructions and context no app may give. Hand the device's offer to your route, and give back what it answers ([AI › Voice](https://palbase.studio/docs/backend/ai#voice)):

<!-- given: Future<({String id, String sdp})> startVoice(String offer) -->

```dart
import 'package:palbase_voice/palbase_voice.dart';

final voice = await pb.voice.connect((offer) async {
  final started = await startVoice(offer);
  return StartedVoice(id: started.id, sdp: started.sdp);
});
```

Its `close()` ends it on this device. Your backend closes the voice it started.

`pb.ai.voice` is a voice this device does not carry: one that joins a [call](https://palbase.studio/docs/flutter/calls), told to listen and to rest with `wake` and `sleep`, and a private one the app sends the sound of itself, with `appendAudio`, `nextAction` and `reply`.

## Related

- [AI › Voice](https://palbase.studio/docs/backend/ai#voice): starting, telling and closing a voice from your backend
- [AI](https://palbase.studio/docs/flutter/ai): the chat a voice belongs to
- [Calls](https://palbase.studio/docs/flutter/calls): the person's calls with other people
