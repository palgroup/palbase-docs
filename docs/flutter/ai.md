> The full documentation index: https://palbase.studio/llms.txt

# AI

`pb.ai` is the project's AI in the app: the signed-in person's chats with its agents, templates whose prompts stay on the server, and a question asked of a model. What an app may do is the project's to say, in its AI settings ([AI](https://palbase.studio/docs/backend/ai)).

## Quick example

<!-- given: class Bubble extends StatelessWidget { const Bubble(this.text, {super.key, required this.mine}); final String text; final bool mine; @override Widget build(BuildContext context) => Text(text); } -->

```dart
class Support extends StatefulWidget {
  const Support({super.key, required this.chatId});

  final String chatId;

  @override
  State<Support> createState() => _SupportState();
}

class _SupportState extends State<Support> {
  late final Future<AIChatHandle> _chat = pb.ai.chats.open(widget.chatId);

  @override
  void dispose() {
    _chat.then((chat) => chat.close()).ignore();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) => FutureBuilder(
    future: _chat,
    builder: (context, opened) {
      final chat = opened.data;
      if (chat == null) return const SizedBox.shrink();
      return ValueListenableBuilder(
        valueListenable: chat.state,
        builder: (context, state, _) => ListView(
          children: [
            for (final item in state.items)
              switch (item) {
                ChatMessage(:final text, :final mine) => Bubble(text, mine: mine, key: ValueKey(item.key)),
                ChatResponse(:final text) => Bubble(text, mine: false, key: ValueKey(item.key)),
                _ => SizedBox.shrink(key: ValueKey(item.key)),
              },
          ],
        ),
      );
    },
  );
}
```

The answer is there word by word as the agent writes it.

## The person's chats

```dart
final started = await pb.ai.chats.start('support'); // an agent the project lets its people start a chat with
final chat = await pb.ai.chats.open(started.id);
await chat.send('Where is my order?');
```

| Method of `pb.ai.chats` | What it does |
|---|---|
| `agents()` | The agents a person may start a chat with |
| `start(agent, title:)` | Starts one |
| `open(chatId)` | Follows one, done once its newest turns are there |
| `list()`, `watch()` | The person's chats, the last active first: a page, or a `Stream` of the first page as it changes |
| `rename`, `archive`, `delete` | What the person does to one |

Your backend may start the chat for the person instead, or write it into one of its [gateways](https://palbase.studio/docs/flutter/gateways#chat-gateways).

## Drawing a chat

`chat.state` holds a `ChatState`:

| Member | What it is |
|---|---|
| `items` | The conversation in order: `ChatMessage`, `ChatResponse`, and what else happened in it. End a `switch` over them with `_`. What did not change is the same object, and each has a stable `key` |
| `turn` | The last turn: its `status`, its `error` or what it is `waiting` on |
| `waiting` | What waits for the person: `approvals`, tool calls that need their yes, and `outputs`, tools the app runs itself |
| `goal`, `voice`, `execution` | The chat's goal, its voice, and where it runs |
| `hasOlder` | There is more of its past to read with `chat.loadOlder()` |

A `ChatResponse` has its whole `text`, and `parts`, the same answer split where a tool was called (`ChatTool`), a subagent was handed work (`ChatAgent`) or a step's reasoning began (`ChatThinking`).

## Answering the agent

<!-- given: chat: AIChatHandle, Future<bool> confirm(String question) -->

```dart
for (final call in chat.state.value.waiting.approvals) {
  final yes = await confirm('Let the agent use ${call.title ?? call.name}?');
  if (yes) {
    await chat.approve(call.approvalId!);
  } else {
    await chat.deny(call.approvalId!, reason: 'Not now');
  }
}
```

`chat.answer(callId, text)` answers a tool the app runs itself. `chat.stop()` stops the turn at work. `chat.ended` is done when the chat is no longer followed: with why, when the person was taken out of it.

## Templates

A prompt the app should not hold is a template of the project's. The app names it and gives its variables:

```dart
final written = await pb.ai.templates.run('product-blurb', variables: {'product': 'Olive oil', 'tone': 'warm'});

final buffer = StringBuffer();
await for (final piece in pb.ai.templates.stream('product-blurb', variables: {'product': 'Olive oil'})) {
  buffer.write(piece.text);
}
```

`templates.speech(name)` gives the bytes of what a speaking template says.

## A question asked of a model

Where the project lets its apps ask one ([An app's direct calls](https://palbase.studio/docs/backend/ai#an-apps-direct-calls)):

<!-- given: review: String -->

```dart
final answer = await pb.ai.ask('What goes well with aubergine?');
debugPrint(answer.text);

final title = await pb.ai.generate(
  'A dinner for two with aubergine',
  schema: {
    'type': 'object',
    'properties': {
      'title': {'type': 'string'},
    },
    'required': ['title'],
  },
  read: (json) => (json as Map<String, Object?>)['title']! as String,
);
debugPrint(title.output);

final decided = await pb.ai.decide(review, {'angry': const AIDecisionQuestion(yes: 'The writer is angry')});
```

`pb.ai.stream(prompt)` gives the answer piece by piece. What a call costs is counted in the person's allowance.

## The person's own machines

Where the project lets its people run chats on a computer of theirs ([AI on Your Own Machines](https://palbase.studio/docs/backend/ai-machines)), `pb.ai.machines` has the ones the signed-in person added:

```dart
final machines = pb.ai.machines.watch().listen((list) {
  for (final machine in list) {
    debugPrint('${machine.name}: ${machine.state}');
  }
});

final key = await pb.ai.machines.createKey(os: AIMachineKeyRequestOs.macos, arch: AIMachineKeyRequestArch.arm64);
```

A key makes one computer theirs. It is said once and waits fifteen minutes. `cordon(id)` gives a machine no new chat, `resume(id)` gives it chats again, and `delete(id)` takes it out.

## Related

- [Voice](https://palbase.studio/docs/flutter/voice): talking with the agent out loud

- [AI in your backend](https://palbase.studio/docs/backend/ai): agents, tools, chats and what they cost
- [Gateways](https://palbase.studio/docs/flutter/gateways#chat-gateways): a chat your backend writes into one of its own
