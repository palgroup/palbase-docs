> The full documentation index: https://palbase.studio/llms.txt

# Support

`pb.support` is the signed-in person's tickets with your team, a guest's too: opening one, writing in it with files, and seeing the answer as it comes. It is a package of its own, `palbase_support`, and its messages and files are `palbase_messaging`'s. Your team answers from [a desk](https://palbase.studio/docs/web/support). What the module does, and how a desk is set up, is in [Support](https://palbase.studio/docs/support/overview).

```sh
flutter pub add palbase_support palbase_messaging
```

## Open a ticket

<!-- given: questionId: String, orderId: String -->

```dart
import 'package:palbase_support/palbase_support.dart';

final opened = await pb.support.open(
  text: 'Where is my order?',
  topic: 'order',
  idempotencyKey: questionId,
  about: SupportTicketReference(id: orderId, kind: SupportTicketReferenceKind.order),
);
debugPrint('Ticket ${opened.ticket.number}');
```

Make one `idempotencyKey` when the person sends the question, and keep it for another try: the ticket is opened once. `about` is optional. A guest can leave a `contactEmail`. The team sees the app, its version, the language and the device; `includeClient: false` leaves them out.

### With files

A ticket opens before its files go. When they do not go, the ticket is open without them, and `unsent` says why. Send the same files with its `clientMessageId`, and they arrive once:

<!-- given: photo: String -->

```dart
import 'package:palbase_messaging/palbase_messaging.dart';
import 'package:palbase_support/palbase_support.dart';

final files = [MessageFile.path(photo, contentType: 'image/jpeg', width: 1200, height: 900)];
final opened = await pb.support.open(text: 'It arrived broken', files: files);
if (opened.unsent case final unsent?) {
  await pb.support.send(opened.ticket.id, files: files, clientMessageId: unsent.clientMessageId);
}
```

## The person's tickets

`pb.support` gives views. Each is a `ValueListenable` that Flutter's own builder draws now and whenever it changes. A view is followed for as long as it is drawn, and there is nothing to dispose of.

```dart
import 'package:palbase_support/palbase_support.dart';

class Tickets extends StatelessWidget {
  const Tickets({super.key, required this.open});

  final void Function(String ticketId) open;

  @override
  Widget build(BuildContext context) => ValueListenableBuilder(
    valueListenable: pb.support.tickets(),
    builder: (context, state, _) => ListView(
      children: [
        for (final ticket in state.tickets)
          ListTile(title: Text('Ticket ${ticket.number}'), subtitle: Text(ticket.state), onTap: () => open(ticket.id)),
      ],
    ),
  );
}
```

`loadEarlier()` reads older tickets while `state.hasMore`.

## One ticket

```dart
import 'package:palbase_support/palbase_support.dart';

class Ticket extends StatefulWidget {
  const Ticket({super.key, required this.id});

  final String id;

  @override
  State<Ticket> createState() => _TicketState();
}

class _TicketState extends State<Ticket> {
  late final _ticket = pb.support.ticket(widget.id);
  final _text = TextEditingController();

  @override
  void dispose() {
    _text.dispose();
    super.dispose();
  }

  Future<void> _send() async {
    await _ticket.send(text: _text.text);
    _text.clear();
  }

  @override
  Widget build(BuildContext context) => ValueListenableBuilder(
    valueListenable: _ticket,
    builder: (context, state, _) => Column(
      children: [
        if (state.failure ?? state.liveFailure case final failure?)
          TextButton(onPressed: _ticket.refresh, child: Text('${failure.message} Try again')),
        Expanded(
          child: ListView(
            children: [for (final message in state.messages) Text(message.text ?? '', key: ValueKey(message.id))],
          ),
        ),
        if (state.isTyping) const Text('The team is typing'),
        TextField(controller: _text, onSubmitted: (_) => _send(), onChanged: (_) => _ticket.typing()),
      ],
    ),
  );
}
```

| Member of the view | What it does |
|---|---|
| `value.ticket` | Its state, who has it, its place in the queue |
| `value.messages` | What was written in it, the oldest first |
| `value.failure` | Why it could not be read. A ticket that is not the person's says so here |
| `value.liveFailure` | Why changes do not come by themselves |
| `refresh()` | Reads it again, and joins its changes again |
| `loadEarlier()` | Reads older messages while `value.hasEarlier` |
| `markRead(message)` | The person read it, up to this message |
| `open(message, attachment)` | A file of a message's, decrypted on the device |

Call `markRead` when a message is on the screen with nothing over it: the team sees that it was read. A message that is no longer in the view is refused with `message_not_loaded`.

A reply to a closed ticket can open another one. `send` answers with the ticket the reply is in, so go to `written.ticket.id`. For another try of the same reply, keep one `clientMessageId`.

## A reply when the app was closed

Set up [notifications](https://palbase.studio/docs/flutter/notifications). A push of the desk's leads to its ticket:

<!-- given: void show(String ticketId) -->

```dart
import 'package:palbase_notify/palbase_notify.dart';
import 'package:palbase_support/palbase_support.dart';

final listening = pb.notify.opened.listen((push) async {
  final ticket = await pb.support.ticketOf(push.data);
  if (ticket != null) show(ticket.id);
});
```

The project is asked whose ticket it is, a closed one too. The answer is null for a push of something else's, and for a ticket the signed-in person has no part in: show the list then.

## A report the person reads first

After the person agrees, the app keeps what it did lately in memory: lines you write, and how its calls to the project went, without their addresses or what they carried. It goes when they sign out.

```dart
import 'package:palbase_support/palbase_support.dart';

await pb.support.diagnostics.start();
await pb.support.diagnostics.log('Help opened');
```

Show them `review.entries`, then send that review and nothing recorded since:

<!-- given: Future<bool> agreesTo(SupportReview review), ticket: SupportCustomerTicket -->

```dart
import 'package:palbase_support/palbase_support.dart';

final review = await pb.support.diagnostics.review(includeClient: false);
if (review.entries.isNotEmpty && await agreesTo(review)) {
  await pb.support.diagnostics.share(review, ticket.id, requestId: ticket.diagnosticRequestId);
  await pb.support.diagnostics.clear();
}
```

`diagnosticRequestId` is there when the team asked for a report, and `diagnostics.decline(ticketId, requestId)` says no to it. Send the same review for another try. `diagnostics.stop()` ends the recording. [What the team can read](https://palbase.studio/docs/support/overview#ask-for-a-diagnostic-report) is in the module's page.

## Hours, forms and the rest

`pb.support.api` has every call of the module's API:

```dart
import 'package:palbase_support/palbase_support.dart';

final hours = await pb.support.api.getOfficeHours();
if (!hours.open) debugPrint('Back at ${hours.opensAt?.toLocal()}');

final intake = await pb.support.api.getTicketIntake();
for (final form in intake.forms ?? const <SupportTopicForm>[]) {
  debugPrint('${form.topic}: ${form.fields.length} questions');
}
```

| Call | What it does |
|---|---|
| `getTicketIntake()` | The topics' forms, and whether a first reply is offered. Pass what the person answered in `open(answers: …)`, each with the `label` they were shown. On `invalid_answers` the form changed: read it again |
| `closeMyTicket(id)`, `rateMyTicket(id, …)` | The person closes a ticket, and scores a closed one once |
| `chooseTicketAssistant(id, …)` | The person takes the assistant's first reply, or asks for someone of the team ([The first reply](https://palbase.studio/docs/support/overview#common-issues-and-the-first-reply)) |
| `listSupportIssues()`, `voteOnSupportIssue(id, …)` | The common issues, and a vote on a suggestion with the `version` the person was shown. On `issue_changed` show the new one before asking again |

## Ticket calls

With `palbase_calls`, set up as [Calls](https://palbase.studio/docs/flutter/calls#setting-up) says, the person calls whoever of the team has their open ticket. `pb.calls.showing` is the call to draw, as any other:

<!-- given: ticket: SupportCustomerTicket -->

```dart
import 'package:palbase_calls/palbase_calls.dart';
import 'package:palbase_support/palbase_support.dart';

final call = await pb.calls.callSupport(ticket.id, video: true);
```

When the desk calls them, the ticket's id is in the `metadata` of the call's state, under `palbase_support_ticket`.

A transcript of the call runs once the team asked for one and the person agreed. Then each clip of theirs is sent when they choose to:

<!-- given: call: LiveCall, ticket: SupportCustomerTicket -->

```dart
import 'package:palbase_calls/palbase_calls.dart';
import 'package:palbase_support/palbase_support.dart';

Future<bool> allowed() async {
  final now = await pb.support.api.getMyTicketCall(ticket.id, call.id);
  return now.transcript == SupportTicketCallTranscript.active;
}

await pb.support.api.setMyTicketCallTranscription(
  ticket.id,
  call.id,
  const SupportTicketCallConsentRequest(choice: SupportTicketCallConsentRequestChoice.allow),
);
await call.sendSupportSpeech(ticket.id, allowed: allowed);
```

`allowed` is asked before they are recorded and again before the clip goes. Muting ends the clip, and so does the call's end. `SupportTicketCallConsentRequestChoice.stop` takes the permission back ([What the calls keep to](https://palbase.studio/docs/support/overview#ticket-calls)).

## Shared tickets

`pb.support.tickets(includeShared: true)` has the ones others let the person into as well. They read such a ticket and do not write in it: leave the reply field out when `ticket.participant == true`. `leave()` takes them out of it for good. When their access ends, the view empties and `value.failure` says why, so close a file that is open then.

## Related

- [Support](https://palbase.studio/docs/support/overview): the desk, its hours, topics and roles
- [Notifications](https://palbase.studio/docs/flutter/notifications): the push that says the team answered
- [Messaging](https://palbase.studio/docs/flutter/messaging): conversations between the app's people
- [Calls](https://palbase.studio/docs/flutter/calls): voice and video
