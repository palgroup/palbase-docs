> The full documentation index: https://palbase.studio/llms.txt

# Realtime

`pb.realtime` (the `PalbaseRealtime` product) is the project's channels on its one realtime socket: what members broadcast, and a state every member sees the same. The socket, `pb.socket`, is in the core: it opens the first time a channel is joined and never before, so an app that only signs in or captures analytics opens none. Flags' live updates, consent and your backend's [gateways](https://palbase.studio/docs/ios/gateways) ride the same socket.

> **Note:** Your own backend's realtime channels are its [gateways](https://palbase.studio/docs/ios/gateways), joined through the client `palbase apps:sync` generates: typed events, and messages the backend answers with an ack. This page is the channels the project declares by name. A screen that shows what a route of your backend answers needs neither: read it [live](https://palbase.studio/docs/ios/backend-calls#live-answers).

## Quick example

```swift
import Palbase
import PalbaseRealtime

func follow(roomId: String) async throws {
    let room = pb.realtime.channel("room:\(roomId)")

    let stopMessages = await room.onBroadcast("message") { payload in
        if case .string(let text)? = payload["text"] { print("message:", text) }
    }
    room.onState { entries in
        print("\(entries.count) here")
    }

    // Throws the server's reason when it does not let the user in.
    try await room.join()

    // Presence: an ephemeral entry lives as long as this connection.
    try await room.set("typing:me", .bool(true), life: .ephemeral)
    try await room.broadcast("message", ["text": .string("hello")])

    // When the screen goes:
    await stopMessages()
    await room.leave()
}
```

Payloads and values are `JSONValue`: `.string`, `.number`, `.bool`, `.object`, `.array`, `.null`, and `decode(_:)` reads one as a `Decodable` type of yours.

## Channels

`pb.realtime.channel(_:)` returns a `RealtimeChannel` for that name. A channel is joined once however many listeners it has.

| Member | What it does |
|---|---|
| `join()` | Joins; returns once the server let the user in, throws its reason when it did not. Asked while the socket cannot open, it waits for it, with no error, and returns once the socket opens and the channel is joined; a `Task` cancelled meanwhile ends the wait (`CancellationError`), and the channel is still joined when the socket comes back, until it is left. |
| `leave()` | Leaves, and forgets the state it held. |
| `onBroadcast(_:_:)` | Listens to one event's broadcasts, a member's or the project's server's. Returns what stops it (an `async` closure). |
| `broadcast(_:_:)` | Sends an event to the channel's other members; the sender does not hear its own. The call does not wait for the server: one it refuses comes to `onRefused`. |
| `onRefused(_:)` | Listens to the server refusing a broadcast: `{event, reason}`, with `forbidden`, `rate_limited`, … Returns what stops it. |
| `entries` | The channel's state as the server last told it: `[String: Entry]`, each an `Entry` with its `value` and its `life`. |
| `onState(_:)` | Told the whole state each time it changes. Returns what stops it. |
| `set(_:_:life:)` | Writes one entry. The state changes when the server says so, for every member alike. |
| `deleteOwn(_:)` | Removes one entry this membership wrote: every other entry is its writer's. |
| `name` | The channel's name. |

An entry with `life: .durable` (the default) survives disconnects and expires 24 hours after its last write or refresh. Active channels can refresh entries. Keep permanent data in your application database. Use `.ephemeral` for presence that ends when the writer leaves. The SDK reads the current state on join and requests it again after a missed change.

Names are `:`-separated segments, 255 bytes at most.

## Who may join

A channel name is a string the app chooses, so being signed in says nothing about which channels are the user's. The project's server **declares** its channels ([Channels](https://palbase.studio/docs/backend/channels), `PUT /realtime/channels` with the secret key), and a channel no declaration matches belongs to no one:

| Declared `kind` | Who joins |
|---|---|
| `owner` | Only the user named by the pattern's one capture, such as `user:{uid}`. Publishing, reading state and writing state each require an explicit grant. |
| `public` | Any signed-in user of the project, with the rights the declaration gives: `publish` (broadcast), `state_read`, `state_write`. |

A refused join throws the server's reason: `unauthorized`, `forbidden`, `invalid_topic`, `rate_limited`, `too_many_channels`, `state_budget` or `unavailable`. Only `unavailable` is worth trying again. Some namespaces are the platform's, and no declaration can claim them: `flags:<ref>` and `flags:<ref>:<user>` carry [flag](https://palbase.studio/docs/ios/flags) changes, and the SDK joins them itself.

## Observe a store cart

Add the `PalbaseCommerce` product. Keep one `CartState` per cart in SwiftUI state. The state reads the authorized cart on startup, on a store catalog change and when the channel rejoins. A notification contains no prices. Read `state.cart` for the total, `state.error` for a failed refresh and `state.connectionError` for a socket issue. Call `state.stop()` when leaving the cart.

```swift
import PalbaseCommerce

@MainActor
func followCart(cartId: String, storeId: String) -> CartState {
    pb.commerce.watchCart(cartId: cartId, storeId: storeId)
}

@MainActor
func payForCart(accepted: Commerce.Cart, key: String) async throws -> Commerce.CheckoutResponse {
    try await pb.commerce.checkoutApproved(accepted, idempotencyKey: key)
}
```

Only pass the snapshot the buyer confirmed. Create a UUID for that confirmation. Keep it and the snapshot for a retry if the response is lost. On `409 cart_changed`, show the new total and ask again before using a new key. See [store pickup and split payments](https://palbase.studio/docs/commerce/overview).

A guest's cart comes with its `guestToken`, given once. Keep it with the cart's id in the keychain, and take the cart up again after the app was closed. When the guest signs in, give the cart to them, and go on with the cart that is answered: their own, with the guest's lines in it, when they had one.

```swift
import PalbaseCommerce

func resumeCart(cartId: String, guestToken: String) async throws -> Commerce.Cart {
    try await pb.commerce.resumeGuestCart(cartId: cartId, guestToken: guestToken)
}

func keepCart(cartId: String) async throws -> Commerce.Cart {
    try await pb.commerce.mergeCart(cartId)
}
```

`selectShipping(cartId:storeId:shippingOptionId:)` says how a store sends what is bought from it. Your server gives the app the options, from `GET /commerce/shipping-options`.

## Reconnection and access changes

The SDK retries a temporary interruption. A definitive access denial ends the affected membership, clears its cursor and stops automatic retries for that membership. After the backend restores access, join again. Signing out or changing accounts ends the previous user's handles.

A channel receives only the broadcasts and state its [declaration](https://palbase.studio/docs/backend/channels#retention-and-replay) or gateway permits. Ask for a single starting cursor per topic. Conflicting replay options fail with `history_conflict`. If a retained cursor cannot be resumed, use the [gateway's gap callback](https://palbase.studio/docs/ios/gateways#durable-gateways) to refresh the underlying resource.

Use each module's own state or listener for account data. For example, [Auth](https://palbase.studio/docs/ios/auth#effective-permissions) maintains permissions without any application subscription to a platform topic.

## The socket

Read `pb.socket.status` on the main actor. SwiftUI redraws the view when the connection changes.

```swift
import Palbase
import SwiftUI

struct ConnectionBadge: View {
    var body: some View {
        let status = pb.socket.status
        Label(status.rawValue, systemImage: status == .connected ? "bolt.fill" : "bolt.slash")
    }
}
```

| `status` | What it means |
|---|---|
| `idle` | Never opened: nothing has joined a channel yet. |
| `connecting` | Being opened. |
| `connected` | Open; the channels wanted are joined on it. |
| `reconnecting` | A channel is wanted and the socket is not open — it dropped (the network went, a heartbeat went unanswered) or could not open — and it is opened again after a pause. Show this as offline. |
| `disconnected` | Closed by the client: someone signed out or in, or no channel is wanted. |

Use `pb.socket.statusSince` for the time of the last change. A view reads the latest status. To handle each transition in order, iterate over `pb.socket.statusChanges`. `await pb.socket.reconnects` counts the times the socket opened again after it had been open: one drop and its return is one, however many attempts the return took, and an app begun offline whose socket opens at last has not reopened. Each one is `status` going from `reconnecting` to `connected`, the moment to read again what a channel that keeps no log missed.

The socket sends a heartbeat every 25 seconds. One that goes unanswered closes the socket, and a socket that drops is opened again after 0.5, 1, 2, 5, 10, then every 30 seconds, each pause jittered, with every channel still wanted joined again. A broadcast sent while the socket was down is not delivered; a channel's state comes back whole with the new join. When the session is refreshed, the new token goes to every joined channel without leaving it.

The socket is one person's. When someone signs in, signs out, or the session ends, the client closes it, and every channel with it, and a channel forgets the state it held. Join again for the user who is there now, for example from `pb.auth.changes` or a SwiftUI `.task(id: pb.auth.userId)`.

## Limits

The project holds its clients to limits the platform sets and the project may lower (`PUT /realtime/limits` from a server): connections open at once, broadcasts and state writes per second, joins per second, channels per connection. A project over its connection limit, or whose realtime quota is used up, is refused a new socket.

## Related

- [Gateways](https://palbase.studio/docs/ios/gateways): your backend's channels, typed, with messages and acks
- [Channels](https://palbase.studio/docs/backend/channels): declaring who may join what
- [Realtime in your backend](https://palbase.studio/docs/backend/realtime): broadcasting and writing state from a server
- [Web Realtime](https://palbase.studio/docs/web/realtime): the same channels in a browser
