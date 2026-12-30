> The full documentation index: https://palbase.studio/llms.txt

# Realtime

Every project has realtime: **channels** its clients join over one socket, a **broadcast** on a channel that reaches every subscriber, and a **shared state** per channel — keyed entries every subscriber with state access reads, a snapshot when it joins and the changes after. Clients join and listen ([Web Realtime](https://palbase.studio/docs/web/realtime)). Your backend publishes as the project's server, with the secret key: `Palbase.realtime` in a `palbase/backend` app, `createServer(…).realtime` anywhere else. Who may join which channel is the project's [channel declaration](https://palbase.studio/docs/backend/channels).

> **Note:** A screen that shows rows of your database needs no channel: the app asks for the route [live](https://palbase.studio/docs/backend/live). Channels are for what is never stored, and for telling something outside your app's screens.

## Quick example

```ts
// src/modules/orders/live.service.ts
import { Injectable, Palbase } from "palbase/backend";

@Injectable()
export class OrderLive {
  /** Tells the order's owner, on their own channel, that its status changed. */
  async statusChanged(userId: string, orderId: string, status: string): Promise<void> {
    await Palbase.realtime.broadcast({
      body: { messages: [{ topic: `orders:${userId}`, event: "status", payload: { orderId, status } }] },
    });
  }
}
```

With `orders:{uid}` declared as an `owner` channel ([Channels](https://palbase.studio/docs/backend/channels)), the signed-in user — and only they — joins `orders:<their id>` and hears it as a `broadcast`:

```ts
// watch.ts
import { createClient } from "palbase/web";

const pb = createClient({ url: "https://<ref>.palbase.studio", publishableKey: "pb_<ref>_c…" });

export async function watch(userId: string, onStatus: (change: unknown) => void): Promise<() => void> {
  const channel = pb.socket.channel(`orders:${userId}`);
  const off = channel.on("broadcast", (frame) => {
    if (frame.event === "status") onStatus(frame.payload);
  });
  await channel.join(); // refused unless the declaration lets this user join
  return () => {
    off();
    channel.leave();
  };
}
```

## Broadcast

`POST /realtime/broadcast` accepts 1 to 100 events per call. The complete JSON body, including the `messages` array and its field names, must fit in 1 MiB.

| Field | What it is |
|---|---|
| `topic` | The channel's name, such as `orders:usr_123` — without the `realtime:` prefix the socket carries. |
| `event` | The event's name, which the client reads as the frame's `event`. |
| `payload` | Any JSON. |

It answers `202` with how many were published. A broadcast reaches every connected subscriber on the channel except the client that sent it — and the server is not a subscriber, so a server broadcast reaches them all.

A `429 log_budget` rejects the indicated event. A `503` can mean the server lost its acknowledgement. For example, if the response identifies `messages[2]`, the first two writes succeeded, the third may have succeeded and the rest were skipped. Check the outcome before sending more events. Replaying the whole batch can deliver duplicates.

A plain broadcast reaches connected subscribers. Use it to signal that a screen should read the latest value again. A [durable channel](https://palbase.studio/docs/backend/channels#retention-and-replay) can also replay retained events when the subscriber's grant permits it. A successful publish response does not prove that a particular device received the event.

## Revalidate

Call `POST /realtime/revalidate` with server credentials. A normal recheck accepts one `topic`, or `pattern` plus `params`. Add `user` to narrow a recheck to one member. Commit the policy change first.

| Action | Request body | Effect |
| --- | --- | --- |
| Recheck | `{"topic":"board:42","user":"usr_1"}` | Apply the current policy to that member. |
| Disconnect | `{"topic":"board:42","disconnect":true}` | Close current memberships and keep retained events. |
| End and erase | `{"topic":"board:42","end":true,"confirm_end":"board:42"}` | Close current memberships and delete the retained log. |

Disconnect and end target one topic and all its current members. Each requires the full topic and excludes `user`, patterns and the other action. A member who still has access may join again. An end does not delete application records. Confirm the environment and topic before erasing history.

## Shared state

Shared state is a temporary view of the channel. Keep the authoritative data in your application database. State and the [event log](https://palbase.studio/docs/backend/channels#retention-and-replay) have separate lifetimes.

`POST /realtime/state` accepts 1 to 100 operations per call. On a `503`, the indicated operation may have taken effect. Earlier writes remain applied. Check the current state before writing again.

```ts
// src/modules/boards/board-state.service.ts
import { Injectable, Palbase } from "palbase/backend";

@Injectable()
export class BoardState {
  async setCard(boardId: string, cardId: string, card: { title: string; column: string }): Promise<void> {
    await Palbase.realtime.writeState({ body: { ops: [{ topic: `board:${boardId}`, key: cardId, value: card }] } });
  }

  async removeCard(boardId: string, cardId: string): Promise<void> {
    await Palbase.realtime.writeState({ body: { ops: [{ topic: `board:${boardId}`, key: cardId, delete: true }] } });
  }
}
```

- **Durable entries** survive disconnects and expire 24 hours after their last write or refresh. The server can refresh entries on active channels. An explicit deletion takes effect sooner.
- **Synchronization** starts with the current state. An empty join clears any previous local values. The SDK applies each `state_diff` only to its expected revision. If the revision differs it requests a fresh `state_snapshot` with `state_resync`.
- **Small.** A value is any JSON, 16 KiB at most, and each channel has a budget: a write past it is refused with `422`, and the operations before it in the call stay applied.
- **Read by subscribers with state access.** Who has it is the declaration's `state_read` (and who may write from the client, `state_write`) — see [Channels](https://palbase.studio/docs/backend/channels).

Clients may also write **ephemeral** entries — their own presence — which are gone when they leave.

## Limits

`getLimits()` reads the limits the project holds its clients to, and the platform's above them; `putLimits({ body })` sets them: connections open at once (`max_connections`), broadcasts and state writes per second (`max_events_per_second`), joins per second (`max_joins_per_second`), and channels on one connection (`max_channels_per_connection`). `null` is the platform's own, and a value above the platform's has no effect beyond it. Studio's **Realtime** screen shows and sets the same limits, and can send a test message.

## The socket, from the client's side

Each client opens one socket at `GET /realtime/v1/websocket` on the project's host. It uses Phoenix Channels v2 frames. The publishable key opens the socket. The access token on each join identifies the user. The server checks channel rights on join, on renewal and when access changes.

The Web SDK opens `pb.socket` on the first join. It sends a heartbeat every 25 seconds, backs off between reconnects and rejoins its channels after a drop. Read `pb.socket.status` for connection state. A join waits while the socket cannot open.

If you restrict browser origins, a new socket must pass the latest policy published by the registry. After an origin is removed, existing sockets from that page close with code `1008` and reason `origin_not_allowed` on the next incoming frame or delivery once the change reaches the Realtime replica. A native client can connect without a browser origin. Always enforce access through the session and channel rules.

Your backend never subscribes: `palbase/server` has no socket. What a client sends that the server must act on is a call to one of your backend's routes.

## Channel names

Channel names have colon-separated segments and a limit of 255 bytes. Examples include `orders:<user_id>` and `game:42:chat`. Use the [server's reserved names](https://palbase.studio/docs/backend/channels#the-platforms-channels) when validating declarations. The server exposes both prefix and exact matches.

## The `Realtime` service

A backend broadcasts with `Realtime`: `Realtime.broadcast(channel, event, payload?)`, and a channel's state with `Realtime.state.set(channel, key, value)` and `Realtime.state.clear(channel, key)`. Each answers `{ data, error, status }`: the platform taking it, not every subscriber receiving it; it never fails the handler.

```ts
// src/modules/projects/project-signal.service.ts
import { Injectable, Realtime } from "palbase/backend";

@Injectable()
export class ProjectSignal {
  async changed(projectId: string, what: string): Promise<void> {
    await Realtime.broadcast(`project:${projectId}`, what, {});
  }
}
```

## Related

- [Gateways](https://palbase.studio/docs/backend/gateways) — a `palbase/backend` app's own realtime channels
- [Channels](https://palbase.studio/docs/backend/channels) — who may join, publish and write state
- [Web Realtime](https://palbase.studio/docs/web/realtime) — joining and listening in the browser
- [Server SDK Overview](https://palbase.studio/docs/server/overview) — calls, refusals and retries
- [Remote Config](https://palbase.studio/docs/backend/flags) — the live updates that ride the same socket
