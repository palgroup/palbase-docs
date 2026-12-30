> The full documentation index: https://palbase.studio/llms.txt

# Calling Your Backend

Your own backend runs on a machine at an address of its own. A Flutter app calls it through a client generated from the backend's contract: `palbase apps:sync` writes it into the app as `palbase/lib/backends/<name>.dart`. Each route is a typed method, each error the route can throw is a class, and every call carries the signed-in person's token.

## Quick example

The backend, a `palbase/backend` app on the machine named `backend`:

```ts
// src/modules/notes/notes.controller.ts
import { Body, Controller, Get, NotFound, Param, Post, User, z, type UserT } from "palbase/backend";

const CreateNote = z.object({ title: z.string().min(1).max(200) });
type CreateNote = z.infer<typeof CreateNote>;

interface Note {
  id: string;
  owner: string;
  title: string;
}

@Controller("/notes")
export class NotesController {
  private readonly notes = new Map<string, Note>();

  @Post("")
  create(@Body(CreateNote) body: CreateNote, @User() user: UserT): Note {
    const note = { id: crypto.randomUUID(), owner: user.id, title: body.title };
    this.notes.set(note.id, note);
    return note;
  }

  @Get("/{id}")
  read(@Param("id") id: string, @User() user: UserT): Note {
    const note = this.notes.get(id);
    if (!note || note.owner !== user.id) throw new NotFound("no such note");
    return note;
  }
}
```

The app, after `palbase apps:sync`:

```dart
import 'package:palbase_project/palbase.dart';

Future<Note?> readBack() async {
  final note = await pb.backend.notes.create(const NotesCreateRequest(title: 'Groceries'));
  try {
    return await pb.backend.notes.read(note.id);
  } on NotesReadNotFoundError {
    return null; // the route's own error, by its class
  }
}
```

## The generated client

- **The backend** is `pb.<name>`. The name is the machine's, camelCased (`pb.shopApi` for the machine `shop-api`), unless `palbase apps:sync --as shop-api=shop` names it.
- **A namespace per controller, a method per route.** `NotesController`'s `create` is `pb.backend.notes.create(…)`.
- **Its types** have the backend's own names where it named them: `create` and `read` both answer a `Note`. The rest are named after the route: `NotesCreateRequest`, `NotesReadError`. They are plain immutable classes with `fromJson` and `toJson`, and two with the same values are equal. No build step or annotation is needed.
- **A set of words** (`z.enum`) is open: a value the backend adds later reads as itself in an app that is already out.
- **Its gateways** are classes the app joins ([Gateways](https://palbase.studio/docs/flutter/gateways)).

An app with one backend imports `package:palbase_project/palbase.dart` alone. With several, each one's types are in its own library, `package:palbase_project/backends/<name>.dart`, because two backends may name a type alike.

The clients are made from one environment's backends, the checkout's `types_environment`, and every build of the app uses them. Run `palbase apps:sync` again when a backend's routes change. `palbase apps:sync --backend <dir>` makes the client from a backend's checkout on this computer, before any machine serves it.

## What a call carries

- The signed-in person's access token. With no one signed in the call goes without one, and the route decides.
- `Accept-Language`, the person's languages.
- An `Idempotency-Key` on every write.
- A field the route marks `encrypted()` sealed, and one it answers through `encrypt()` opened ([Encrypted Requests](https://palbase.studio/docs/backend/request-encryption)).

A call refused with a `401` about the token is renewed once and sent again. A read is sent again when the answer says "not now" (`429`, `502`, `503`, `504`) or none came. A write is sent again only when the contract says the route keeps its idempotency key.

## Errors

A failed call throws a `BackendException`. An error the route declares is a class of its own, under one sealed class for the route, and holds what the backend said beside it. Anything else is told by its `kind`:

```dart
import 'package:palbase_project/palbase.dart';

Future<String> titleOf(String id) async {
  try {
    return (await pb.backend.notes.read(id)).title;
  } on NotesReadError catch (e) {
    return switch (e) {
      NotesReadNotFoundError() => 'This note is gone.',
    };
  } on BackendException catch (e) {
    return switch (e.kind) {
      BackendFailure.network => 'No connection.',
      BackendFailure.rateLimited => 'Try again in ${e.retryAfter?.inSeconds ?? 60} seconds.',
      BackendFailure.validation => e.fields.map((f) => '${f.field}: ${f.message}').join('\n'),
      _ => 'Something went wrong (${e.requestId}).',
    };
  }
}
```

| `kind` | What it is |
|---|---|
| `server` | The backend answered with an error: `status`, `code`, `message`, `details`, and `data`, what its error carries |
| `validation` | A `400` that names `fields` |
| `rateLimited` | A `429`: `retryAfter` says how long |
| `unauthorized` | The route needs a signed-in person |
| `stepUpRequired` | The route asks for a stronger or more recent sign-in: `acrValues`, `maxAge`. Prove it again with [`pb.auth.mfa.stepUp`](https://palbase.studio/docs/flutter/auth#second-factors) and call again |
| `attestationRequired`, `attestationUnavailable` | The route takes calls from a genuine app on a genuine device alone ([Device attestation](https://palbase.studio/docs/backend/authentication#device-attestation)): `reason` says why this device could not be proved |
| `network` | No answer came |
| `transport` | The call was not sent: the environment names no such backend |
| `decode`, `encode` | The answer is not what the contract declares, or the call could not be written |

A route marked `attest: true` needs nothing in the app: the platform's SDK proves each call by itself, with App Attest on iPhone and a hardware-backed key on Android. A simulator or an emulator cannot be proved.

## Live answers

Every `GET` of the backend has a `live()`: the same answer, kept up to date. When something the route read is written, by this person or another, from the app or from anywhere, the route runs again as this person and the screen gets what changed. The backend adds nothing for it; what it is told of and when is in [Live Answers](https://palbase.studio/docs/backend/live), whose `TasksController` the samples here call.

`live()` is a `ValueListenable`:

```dart
class TasksScreen extends StatelessWidget {
  const TasksScreen({super.key});

  @override
  Widget build(BuildContext context) => ValueListenableBuilder(
    valueListenable: pb.backend.tasks.list.live(),
    builder: (context, tasks, _) => tasks.loading
        ? const Center(child: CircularProgressIndicator())
        : ListView(
            children: [
              for (final task in tasks.data ?? const <Task>[]) ListTile(key: ValueKey(task.id), title: Text(task.title)),
            ],
          ),
  );
}
```

Listening to it is what keeps it. There is nothing to start, stop or store: the first listener asks the backend, and once nobody listens any more it is let go of. The same question is the same listenable however many screens ask it, and all of an app's live answers share one connection, which comes back by itself.

| Of its value | |
|---|---|
| `data` | The last answer. It stays while a later try fails, and while there is no network. Where it is no longer this person's to have (`401`, `403`, `404`, `410`, or they signed out), it goes. |
| `loading` | Until the first answer or error. |
| `error` | Why there is no answer, or no newer one: the route's own error class, as a call throws it. The SDK goes on asking where that may help. |
| `offline` | The backend is not reached: `data` is what was last seen. |
| `pending` | What waits to be added to the answer, for a route that works [without a network](#without-a-network). |

## Without a network

A route the backend marks [`offline: true`](https://palbase.studio/docs/backend/live#without-a-network-offline-true) works on the device when there is no network. A `GET`'s last answer is there when the app opens. A write is not a `Future`: it returns at once with a `PalbaseWrite`, is shown in the live answers it changes, kept on the device, and sent when it can be, also after the app was closed.

```dart
import 'package:uuid/uuid.dart';

class OfflineTasksScreen extends StatelessWidget {
  const OfflineTasksScreen({super.key});

  @override
  Widget build(BuildContext context) => Column(
    children: [
      FilledButton(
        onPressed: () => pb.backend.tasks.create(TasksCreateRequest(id: const Uuid().v4(), title: 'Milk')),
        child: const Text('Add'),
      ),
      ValueListenableBuilder(
        valueListenable: pb.outbox,
        builder: (context, writes, _) => writes.waiting.isEmpty ? const SizedBox.shrink() : Text('${writes.waiting.length} to be sent'),
      ),
      Expanded(
        child: ValueListenableBuilder(
          valueListenable: pb.backend.tasks.list.live(),
          builder: (context, tasks, _) => ListView(
            children: [
              for (final task in tasks.data ?? const <Task>[])
                CheckboxListTile(
                  key: ValueKey(task.id),
                  title: Text(task.title),
                  value: task.done,
                  onChanged: (done) => pb.backend.tasks.update(task.id, TasksUpdateRequest(done: done ?? false)),
                ),
              for (final write in tasks.pending)
                ListTile(
                  key: ValueKey(write.id),
                  title: Text(write.input.title),
                  subtitle: Text(write.error?.message ?? 'To be sent'),
                  trailing: write.error == null ? null : TextButton(onPressed: write.retry, child: const Text('Try again')),
                ),
            ],
          ),
        ),
      ),
    ],
  );
}
```

| Of a `PalbaseWrite` | |
|---|---|
| `answer` | The backend's answer, whenever it comes: `final task = await pb.backend.tasks.create(input).answer`. It throws where the backend refuses the write, or it is discarded. Nothing has to await it. |
| `retry()`, `discard()` | Sends a refused one again; takes it back. |
| `input`, `id`, `name` | What was given, its own id, and the call that made it (`backend.tasks.create`). |

A write in `pending`, or in the outbox, is a `PalbasePendingWrite`: the same `retry`, `discard`, `input`, `id` and `name`, and `error`, why the backend refused it.

`pb.outbox` has everything the device took and the backend has not, of every route: its value has `waiting` and `refused`. Writes go in the order they were made. One the network or a busy backend kept from an answer is sent again, and done once. One the backend refuses is taken off the screen's answers and stays in `refused` until it is tried again or discarded.

What a person wrote is sent as that person only. Signing out deletes what they did not get to send, with the answers kept for them: ask first when `pb.outbox.value.waiting` is not empty. It is kept in the app's own files and left out of backups. What waits is sent while the app runs: one made just before it was closed goes the next time it is opened.

## Uploads

A backend's [`@Upload` route](https://palbase.studio/docs/backend/direct-uploads#upload-routes) takes a `PalbaseFile`: one on the device, read as it is sent, or bytes the app holds.

<!-- given: photo: String -->

```dart
final avatar = await pb.backend.profile.avatar(
  PalbaseFile.path(photo, contentType: 'image/jpeg'),
  onProgress: (progress) => debugPrint('${progress.sent} of ${progress.total} bytes'),
);
```

The call returns what the route's handler answered, once it did. `PalbaseFile.bytes(bytes, name: 'me.jpg')` sends bytes. Give a retry the same `idempotencyKey`, and it is the same upload. A route's upload also takes `compress`, `coverAt`, `control` and `background`, as [a bucket's does](https://palbase.studio/docs/flutter/storage#large-files).

## Routes that stream

A route that answers with server-sent events is a `Stream` of its typed events. It ends when the route's does, and cancelling the subscription closes the connection.

## Related

- [Live Answers](https://palbase.studio/docs/backend/live): what a live answer is told of, and what `offline: true` does
- [Gateways](https://palbase.studio/docs/flutter/gateways): a backend's own channels
- [Controllers & Routing](https://palbase.studio/docs/backend/controllers): the routes a client is generated from
- [Responses & Errors](https://palbase.studio/docs/backend/errors): the error envelope and the error classes
