> The full documentation index: https://palbase.studio/llms.txt

# Calling Your Backend

Your own backend runs on a machine at an address of its own. A React Native app calls it through a client generated from the backend's contract: `palbase apps:sync` writes it into the app as `palbase/backends/<name>.ts`. Each route is a typed method, each error the route can throw is a class, and every call carries the signed-in person's token.

## Quick example

The backend is [the web page's](https://palbase.studio/docs/web/backend-calls#quick-example): a `NotesController` on the machine named `backend`. The app, after `palbase apps:sync`:

```tsx
// src/new-note.tsx
import { isBackendError } from "palbase/react-native";
import { useState } from "react";
import { Button, Text, TextInput, View } from "react-native";
import { pb } from "../palbase";

export function NewNote({ added }: { added: (id: string) => void }) {
  const [title, setTitle] = useState("");
  const [refused, setRefused] = useState("");

  async function add() {
    try {
      added((await pb.backend.notes.create({ title })).id);
    } catch (e) {
      if (!isBackendError(e)) throw e;
      setRefused(e.fields?.map((f) => f.message).join(", ") ?? e.message);
    }
  }

  return (
    <View>
      <TextInput value={title} onChangeText={setTitle} />
      <Button title="Add" onPress={() => void add()} />
      <Text>{refused}</Text>
    </View>
  );
}
```

## The generated client

- **The backend** is `pb.<name>`. The name is the machine's, camelCased (`pb.shopApi` for the machine `shop-api`), unless `palbase apps:sync --as shop-api=shop` names it.
- **A namespace per controller, a method per route.** `NotesController`'s `create` is `pb.backend.notes.create(…)`. Its arguments are each path parameter, then the body or the query, then the options (`headers`, `signal`).
- **The types and the errors** of an app with one backend are imported from `./palbase`; with several, from each one's `palbase/backends/<name>`.
- **The calls are one environment's.** The client is made from the contract of the environment `--types` names, and calls the backend of the environment the build runs in ([The environment in the build](https://palbase.studio/docs/react-native/overview#the-environment-in-the-build)).
- **Encrypted fields** are sealed on the phone and opened on it ([Encrypted Requests](https://palbase.studio/docs/backend/request-encryption)).

What a refusal holds, what is sent again and what a route answers a signed-out person are the same as on the web: [What comes back](https://palbase.studio/docs/web/backend-calls#what-comes-back).

## Live answers

Every `GET` of the backend has a `live` beside it: the same answer, kept up to date. When something the route read is written, by this person or another, from the app or from anywhere, the route runs again as this person and the app gets what changed ([Live Answers](https://palbase.studio/docs/backend/live)). `useLive` takes the route and its arguments. Here it is the `list` of that page's `TasksController`:

```tsx
// src/task-list.tsx
import { useLive } from "palbase/react-native";
import { FlatList, Text } from "react-native";
import { pb } from "../palbase";

export function TaskList({ signedIn }: { signedIn: boolean }) {
  // Not asked yet while it is given false; a missing id waits the same way: useLive(pb.backend.notes.read, id).
  const { data, loading, error, offline } = useLive(signedIn && pb.backend.tasks.list);
  if (loading) return <Text>Loading…</Text>;
  if (data === undefined) return <Text>{error.message}</Text>;
  return (
    <FlatList
      data={data}
      keyExtractor={(task) => task.id}
      renderItem={({ item }) => <Text>{item.title}</Text>}
      ListHeaderComponent={offline ? <Text>No connection. This is what was last seen.</Text> : undefined}
    />
  );
}
```

There is nothing to start or stop. An answer is followed while a component shows it, and all of an app's live answers share one connection. They are let go of half a minute after the app leaves the screen, and are up to date again once it is back. What `data`, `error` and `offline` hold, and `live()` for code outside a component, are the same as on the web: [Live answers](https://palbase.studio/docs/web/backend-calls#live-answers).

## Without a network

A route the backend marks [`offline: true`](https://palbase.studio/docs/backend/live#without-a-network-offline-true) works on the phone when there is no network. A `GET`'s last answer is there when the app opens. A write returns at once: it is shown in the live answers it changes, kept on the phone, and sent when it can be, also after the app was closed.

`TasksController` is marked so:

```tsx
// src/offline-tasks.tsx
import { randomUUID } from "expo-crypto";
import { useLive, useOutbox } from "palbase/react-native";
import { Button, Text, View } from "react-native";
import { pb } from "../palbase";

export function OfflineTasks() {
  const { data, pending } = useLive(pb.backend.tasks.list);
  const { waiting } = useOutbox(pb);
  return (
    <View>
      <Button title="Add" onPress={() => pb.backend.tasks.create({ id: randomUUID(), title: "Milk" })} />
      {waiting.length > 0 && <Text>{waiting.length} to be sent</Text>}
      {data?.map((task) => (
        <Text key={task.id} onPress={() => pb.backend.tasks.update(task.id, { done: !task.done })}>
          {task.done ? `✓ ${task.title}` : task.title}
        </Text>
      ))}
      {pending.map((write) => (
        <View key={write.id}>
          <Text>{write.error ? write.error.message : write.input.title}</Text>
          {write.error && <Button title="Try again" onPress={() => write.retry()} />}
          {write.error && <Button title="Remove" onPress={() => write.discard()} />}
        </View>
      ))}
    </View>
  );
}
```

What a person wrote is sent as that person only, and signing out deletes what was not sent: ask first when `pb.outbox.state.waiting` is not empty. What a write holds, and what happens to one the backend refuses, is the same as on the web: [Without a network](https://palbase.studio/docs/web/backend-calls#without-a-network).

## Proof that it is your app

A route marked `attest: true` is called only by your own app on a genuine device ([Device attestation](https://palbase.studio/docs/backend/authentication#device-attestation)). It needs nothing in your code: in an app built with [Palbase's plugin](https://palbase.studio/docs/react-native/overview#the-phones-own-parts) the phone proves each call by itself, with App Attest on iPhone and a hardware-backed key on Android. A simulator, an emulator and Expo Go cannot be proved, and an enforced route refuses them.

## A gateway

A gateway is a live connection to your backend, typed on both sides:

```ts
// src/room.ts
import { pb, RoomGateway } from "../palbase";

/** Joins a room of the backend's; answers what leaves it. */
export async function follow(roomId: string, heard: (text: string) => void): Promise<() => void> {
  const room = await pb.backend.join(RoomGateway, { roomId });
  room.on("message", ({ text }) => heard(text));
  return () => room.leave();
}
```

The system ends the connection of an app left in the background. The client opens it and joins the room again ([Gateways](https://palbase.studio/docs/web/gateways)).

## Related

- [Files](https://palbase.studio/docs/react-native/files#an-upload-route): a file sent to a route of yours
- [Syncing an App's Settings](https://palbase.studio/docs/apps/sync): what `apps:sync` writes and when it refuses
