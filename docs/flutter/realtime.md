> The full documentation index: https://palbase.studio/llms.txt

# Realtime

`pb.realtime` is the project's channels: what members say on them, and a state they share. Every channel goes over one connection, opened the first time one is joined and opened again by itself after a drop.

> **Note:** Your own backend's live channels are its gateways, with typed events and answers ([Gateways](https://palbase.studio/docs/flutter/gateways)). This page is the channels the project declares by name.

## Quick example

<!-- given: void draw(Object? cursor) -->

```dart
final room = pb.realtime.channel('room:42');

// Listened to before the join, none is missed.
final listening = room.on('cursor').listen(draw);

await room.join(); // throws when the project does not let the person in
await room.broadcast('cursor', {'x': 10, 'y': 20});

// Later:
await listening.cancel();
await room.leave();
```

## Channels

| Member | What it does |
|---|---|
| `join()` | Joins, done once the project let the person in. One that failed may be tried again |
| `on(event)` | A `Stream` of what the others say as that event. The app does not hear its own |
| `broadcast(event, payload)` | Says something to the others |
| `state` | The channel's shared entries, a `ValueListenable` |
| `set(key, value, life:)` | Writes an entry, which whoever joins later is told too |
| `delete(key)` | Takes away an entry this person wrote |
| `refusals` | What the app sent and the channel did not take: `reason` (`forbidden`, `rate_limited`) and `event` |
| `historyGaps` | Told when broadcasts of a channel that keeps them were lost on the way |
| `leave()` | Leaves for good. A new `channel(name)` joins again |

## Shared state

An entry is kept as its `life` says: `ChannelLife.durable`, the default, survives its writer leaving and expires 24 hours after it was last written; `ChannelLife.ephemeral` goes when its writer does, which makes it who is here and who is typing.

<!-- given: room: PalbaseChannel, userId: String -->

```dart
await room.set('here:$userId', {'name': 'Ada'}, life: ChannelLife.ephemeral);
```

<!-- given: room: PalbaseChannel -->

```dart
ValueListenableBuilder(
  valueListenable: room.state,
  builder: (context, entries, _) => Text('${entries.keys.where((key) => key.startsWith('here:')).length} here'),
)
```

Keep permanent data in your own database.

## Who may join

The project declares its channels, and one that no declaration matches belongs to no one. An `owner` channel (`user:{uid}`) is its user's alone; a `public` one is any signed-in person's, with the rights the declaration gives. See [Channels](https://palbase.studio/docs/backend/channels). A join that is refused throws a `PalbaseException`.

A channel is one person's: when they sign out, its streams are done and its state is empty. Join again for whoever is there now.

## Related

- [Gateways](https://palbase.studio/docs/flutter/gateways): your backend's channels, typed
- [Channels](https://palbase.studio/docs/backend/channels): declaring who may join what
- [Realtime in your backend](https://palbase.studio/docs/backend/realtime): saying something from a server
