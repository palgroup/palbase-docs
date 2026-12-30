> The full documentation index: https://palbase.studio/llms.txt

# Gateways

A [gateway](https://palbase.studio/docs/backend/gateways) is a live channel of your backend: a `@Gateway` class that says who may join, what it sends, what its members may say and how each is answered. `palbase apps:sync` writes each one into the app's client as a class. The app joins it with the pattern's values, and types no channel name or event name of its own.

## Quick example

For the backend's `RoomGateway` (`@Gateway("room:{roomId}")`, with the events `message` and `welcome` and the message `say`, in [Gateways](https://palbase.studio/docs/backend/gateways#quick-example)):

<!-- given: void show(String line) -->

```dart
import 'package:palbase_project/palbase.dart';

final room = await pb.backend.join(const RoomGateway(roomId: '42')); // done once the backend let the person in

final listening = room.events.listen((event) {
  switch (event) {
    case RoomGatewayMessageEvent(:final from, :final text):
      show('$from: $text');
    case RoomGatewayWelcomeEvent(:final members):
      show('$members in the room');
  }
});

// The backend's answer, typed: what its @Subscribe("say") returned.
final said = await room.send(const RoomGatewaySayMessage(text: 'hello'));

await listening.cancel();
await room.leave();
```

A screen joins in `initState` and leaves in `dispose`:

```dart
import 'package:palbase_project/palbase.dart';

class Room extends StatefulWidget {
  const Room({super.key, required this.roomId});

  final String roomId;

  @override
  State<Room> createState() => _RoomState();
}

class _RoomState extends State<Room> {
  late final _room = pb.backend.join(RoomGateway(roomId: widget.roomId));
  final _lines = <String>[];

  @override
  void initState() {
    super.initState();
    _room.then((room) => room.events.listen((event) {
      if (event case RoomGatewayMessageEvent(:final text) when mounted) setState(() => _lines.add(text));
    }));
  }

  @override
  void dispose() {
    _room.then((room) => room.leave()).ignore();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) => ListView(children: [for (final line in _lines) Text(line)]);
}
```

## The handle

| Member | What it does |
|---|---|
| `events` | What the gateway sends, as its sealed type. The stream is done when the app leaves, or when the person who joined signs out |
| `send(message)` | Says one thing to the backend, and answers with its typed reply |
| `historyGaps` | Told when events of a durable gateway were lost on the way: read again what they are about |
| `leave()` | Leaves. A gateway someone is in is one its backend runs for, so leave when the screen goes |

Only a signed-in person joins. An event this version of the app does not know, from a backend that moved ahead of it, is not delivered.

A [durable gateway](https://palbase.studio/docs/backend/gateways#durable-gateways) begins with the events it kept. Pass `history: false` to `join` to hear only what is new. After a dropped connection the SDK rejoins and goes on from the last event it had.

## When it is refused

`join` and `send` throw a `PalbaseException` whose `code` says why:

| `code` | What it means |
|---|---|
| The backend's own word | Its method threw `GatewayRefusal("…")`: `no_commands`, `not_your_turn` |
| `unauthorized` | The backend did not let the person in |
| `forbidden` | The person may only listen here |
| `rate_limited` | Past the project's limits |
| `unavailable` | The backend could not be asked just then. Worth trying again |
| `no reply`, `socket closed` | No answer came. The message may have been taken |
| `not joined` | Nothing was sent: the app had left, or the session ended |

## Chat gateways

A gateway declared with `chat: true` carries a chat of the project's agents ([AI](https://palbase.studio/docs/backend/ai#a-chat-in-an-app)). Its handle also has `chat`, the chat as a screen draws it, the same `ChatState` that [`pb.ai.chats`](https://palbase.studio/docs/flutter/ai#drawing-a-chat) gives:

<!-- given: chatId: String -->

```dart
import 'package:palbase_project/palbase.dart';

final support = await pb.backend.join(SupportGateway(chatId: chatId));

support.chat.state.addListener(() {
  final state = support.chat.state.value;
  debugPrint('${state.items.length} items, the last turn is ${state.turn?.status}');
});

await support.send(const SupportGatewaySayMessage(text: 'Merhaba'));
await support.chat.loadOlder(chatId, turns: 5);
```

What the person does in the chat is said to the gateway, whose backend acts on it. `loadOlder` reads the past with the person's own session, and says whether there is more.

## Related

- [Gateways in your backend](https://palbase.studio/docs/backend/gateways): declaring one
- [AI](https://palbase.studio/docs/flutter/ai): a chat followed with no gateway
- [Realtime](https://palbase.studio/docs/flutter/realtime): channels the project declares by name
