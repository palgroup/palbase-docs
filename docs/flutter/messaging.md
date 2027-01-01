> The full documentation index: https://palbase.studio/llms.txt

# Messaging

`pb.messaging` is the signed-in person's conversations: direct ones and groups, kept on the device, live, their files encrypted before they leave it. It is a package of its own, `palbase_messaging`. What the module does, and what your server sets up, is in [Messaging](https://palbase.studio/docs/messaging/overview). Its conversations are standard ones: no app opens an [end-to-end encrypted one](https://palbase.studio/docs/messaging/encrypted#today) yet, and this package has no calls for them.

```sh
flutter pub add palbase_messaging
```

## Quick example

`pb.messaging` gives views. Each is a `ValueListenable` that Flutter's own builder draws now and whenever it changes. A view is followed for as long as it is drawn, and there is nothing to dispose of. The app opens on what the device kept, with a network or without.

```dart
import 'package:palbase_messaging/palbase_messaging.dart';

class Inbox extends StatelessWidget {
  const Inbox({super.key, required this.open});

  final void Function(String conversationId) open;

  @override
  Widget build(BuildContext context) => ValueListenableBuilder(
    valueListenable: pb.messaging.conversations(),
    builder: (context, list, _) => ListView(
      children: [
        for (final conversation in list.items) ListTile(title: Text(conversation.title ?? 'Chat'), onTap: () => open(conversation.id)),
      ],
    ),
  );
}
```

`list.unread` counts the messages the person has not read, and `list.synced` says the project's conversations are all there.

## A conversation

```dart
import 'package:palbase_messaging/palbase_messaging.dart';

class Chat extends StatefulWidget {
  const Chat({super.key, required this.id});

  final String id;

  @override
  State<Chat> createState() => _ChatState();
}

class _ChatState extends State<Chat> {
  late final _chat = pb.messaging.conversation(widget.id);
  final _text = TextEditingController();

  @override
  void initState() {
    super.initState();
    _chat.onScreen(true);
  }

  @override
  void dispose() {
    _chat.onScreen(false);
    _text.dispose();
    super.dispose();
  }

  Future<void> _send() async {
    final text = _text.text;
    _text.clear();
    await _chat.send(text: text); // drawn at once; with no network, sent once it is back
  }

  @override
  Widget build(BuildContext context) => Column(
    children: [
      Expanded(
        child: ValueListenableBuilder(
          valueListenable: _chat,
          builder: (context, state, _) => ListView(
            children: [
              for (final entry in state.entries)
                switch (entry) {
                  MessageEntry(:final message) => Text(message.text ?? '', key: ValueKey(entry.id)),
                  PendingEntry(:final pending) => Text('${pending.request.text} (${pending.state.name})', key: ValueKey(entry.id)),
                },
            ],
          ),
        ),
      ),
      TextField(controller: _text, onSubmitted: (_) => _send(), onChanged: (_) => _chat.typing()),
    ],
  );
}
```

| Member of the view | What it does |
|---|---|
| `value.entries` | Its messages, the oldest first, then what is on its way |
| `value.members`, `value.typing` | Who is in it, and who is typing now |
| `loadEarlier()` | Reads older messages while `value.hasEarlier` |
| `markRead()` | The person read it |
| `onScreen(shown)` | It is on the screen, or no longer. An incoming message of it then says so, and needs no banner |
| `thread(messageId)` | The answers under a message, a view of their own |

`pb.messaging.direct(userId)` opens the conversation with someone, the one there is or a new one. `pb.messaging.group(title: …, memberIds: …)` makes a group.

## Files

A file is encrypted on the device before it is sent, and decrypted on the device that opens it:

<!-- given: chat: ConversationView, message: MessagingMessage, photo: String -->

```dart
import 'package:palbase_messaging/palbase_messaging.dart';

await chat.send(files: [MessageFile.path(photo, contentType: 'image/jpeg', width: 1200, height: 900)]);

final picture = await pb.messaging.open(message, message.attachments.first);
final widget = Image.memory(picture.bytes);
```

`send(…, viewOnce: const ViewOnce())` sends files that are seen once. `pb.messaging.viewOnce(message)` opens them, and the app calls `close()` on what it answers when they leave the screen. On Android the window is kept out of screenshots meanwhile.

## What is done to a message

<!-- given: message: MessagingMessage, chat: ConversationView, tomorrow: DateTime -->

```dart
import 'package:palbase_messaging/palbase_messaging.dart';

await pb.messaging.react(message, '👍');
await pb.messaging.edit(message, text: 'See you at nine');
await pb.messaging.remove(message);

await chat.send(text: 'Good morning', sendAt: tomorrow); // pb.messaging.scheduled lists what waits
```

A message goes for everyone when its writer takes it away within 48 hours, or a group's admin does. `remove(message, forEveryone: false)` hides it from the person alone.

## Search

```dart
import 'package:palbase_messaging/palbase_messaging.dart';

final found = await pb.messaging.search('toplantı');
for (final hit in found.messages) {
  debugPrint('${hit.title}: ${hit.message.text}');
}

final near = await pb.messaging.search('when is the flight', by: SearchBy.meaning);
```

A word's beginning finds it. By meaning needs the project's `search_by_meaning` ([Messaging](https://palbase.studio/docs/messaging/overview#by-meaning)). `pb.messaging.conversation(hit.conversation.id, at: hit.message.id)` opens a find where it was said, with `focus` naming the message to scroll to.

## Messages as they come

`pb.messaging.incoming` is a `Stream` of each message someone else writes, once, for a banner of the app's own:

<!-- given: void showBanner(MessagingMessage message) -->

```dart
import 'package:palbase_messaging/palbase_messaging.dart';

final listening = pb.messaging.incoming.listen((incoming) {
  if (!incoming.onScreen) showBanner(incoming.message);
});
```

A message that comes while the app is closed is announced by a push once the app has `palbase_notify` too, and the person allows it ([Notifications](https://palbase.studio/docs/flutter/notifications)).

## Safety and signing out

`pb.messaging.block(userId)` hears no more from someone, and `pb.messaging.report(…)` tells the project of a conversation, a person or a message. `pb.messaging.deletedGroups` holds the groups someone deleted that the person can still report.

The device drops its copy when the person signs out. After `pb.messaging.keepOnSignOut(true)` it is theirs again when they are back, and no one else's.

## Related

- [Messaging](https://palbase.studio/docs/messaging/overview): the module, its settings and what it costs
- [Auth](https://palbase.studio/docs/flutter/auth): the person whose conversations these are
