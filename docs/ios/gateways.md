> The full documentation index: https://palbase.studio/llms.txt

# Gateways

Your backend's [gateways](https://palbase.studio/docs/backend/gateways) are its realtime channels, and an iOS app joins them through the client `palbase apps:sync` generates ([Calling Your Backend](https://palbase.studio/docs/ios/backend-calls)). `pb.backend.join(RoomGateway(roomId: "42"))` returns once the backend let the signed-in user in, with a handle: the gateway's events arrive on it as a Swift enum, and its messages go out through it, each answered with the backend's ack. The app writes no channel name, event name or payload type of its own, and a gateway that carries a chat holds the chat's state for SwiftUI.

## Quick example

The backend's `RoomGateway` ([Gateways](https://palbase.studio/docs/backend/gateways#quick-example)): its pattern `room:{roomId}`, the events `message` and `welcome`, and the message `say`, answered with the new message's id.

```swift
import Palbase
import Palbe

func enterRoom(_ roomId: String) async {
    do {
        // Throws PBGatewayError.unauthorized when the backend does not let this user in.
        let room = try await pb.backend.join(RoomGateway(roomId: roomId))

        let listener = await room.on { event in
            switch event {
            case .message(let m): print("\(m.from): \(m.text)")
            case .welcome(let w): print("\(w.members) in the room")
            }
        }

        // The ack the backend's @Subscribe returned, as the message's case.
        if case .say(let said) = try await room.send(.say(.init(text: "hello"))) {
            print("taken as", said.id)
        }

        // When the screen goes:
        await room.off(listener)
        await room.leave()
    } catch let e as PBGatewayError {
        print("not taken:", e.reason) // the backend's own word, or the platform's: forbidden, unavailable, …
    } catch {
        print(error)
    }
}
```

## The generated types

Each gateway of the backend is a struct named by its class, `RoomGateway`, made with a value for each `{param}` of its pattern: `RoomGateway(roomId: "42")` is the channel `room:42`. Inside it:

| Member | What it is |
|---|---|
| `Event` | The events it sends, one case each, with its payload type: `.message(RoomGatewayMessageEvent)`, `.welcome(RoomGatewayWelcomeEvent)`. |
| `Send` | The messages a member may send: `.say(RoomGatewaySayMessage)`. |
| `Reply` | The acks, one case per message: `.say(RoomGatewaySayReply)`. |
| `pattern`, `durable`, `topic` | Its pattern, whether it keeps what it sends, and the channel this value names. |

An event the generated code does not know, from a backend that moved ahead of the app, is not delivered. Run `palbase apps:sync` again when the backend changes a gateway: a payload it no longer takes is then a compile error.

## Joining

`join(_:history:)` takes the generated value, opens the project's socket if it is not open, and returns a `GatewayHandle` once the backend let the user in. A param that is empty or holds a `:` would name another channel, and is refused before anything is sent (`invalid params`).

| Member of the handle | What it does |
|---|---|
| `on(_:)` | Listens to every event the gateway declares, as its `Event` enum. Returns a token. |
| `off(_:)` | Stops the listener the token names. |
| `send(_:)` | Sends one message and waits for the backend to take it: returns its `Reply`, or throws `PBGatewayError`. |
| `onClosed(_:)` | Clear the view when access or the session ends. A late listener runs immediately. Network drops and explicit `leave()` calls stay silent. |
| `onHistoryGap(_:)` | Reload an authorized snapshot when the server cannot resume the event history. |
| `leave()` | Drops the handle's listeners and lets go of the channel. |
| `topic` | The channel: `room:42`. |
| `seq` | A durable gateway's number of the last event the handle was sent; `nil` on one that keeps nothing. |
| `chat` | A chat gateway's chat: see [Chat gateways](#chat-gateways). |

`GatewayHandle` is an actor: its methods are awaited. Hold a handle for as long as its screen is on screen, and leave it when the screen goes (`.onDisappear`, or the end of a `.task`): a gateway with members is one its backend still runs for. Two handles of the same channel share one membership, and the channel is left with the last of them.

Only a signed-in user joins: the session the socket carries is who they are. The socket is one person's, and it closes when someone signs out or someone else signs in.

## Messages and acks

`send(_:)` returns what the backend's `@Subscribe` returned, as the message's `Reply` case. It throws `PBGatewayError`, whose `reason` says why the message was not taken:

| `reason` | What it means |
|---|---|
| The backend's own word | Its method threw `GatewayRefusal("…")`: `no_commands`, `not_your_turn`. Act on it. |
| `forbidden` (`.forbidden`) | The user may only listen on this channel, or the platform refused with no reason given. |
| `rate_limited` (`.rateLimited`) | Past the project's events per second. |
| `unavailable` (`.unavailable`) | The backend could not be asked just then. Worth trying again. |
| `no reply`, `socket closed` | No answer came. The message may have been taken. |
| `not joined` (`.notJoined`) | Nothing was sent: the handle was left, its socket closed for good, or the socket is being opened again. |
| `undecodable reply` | The backend took it, but its ack is not what the app's generated code reads: run `palbase apps:sync`. |

A join that is refused throws too: `unauthorized` when the backend did not let the user in, `unavailable` when it could not be asked (worth trying again). The values are static members of `PBGatewayError` to compare with: `catch let e as PBGatewayError where e == .unauthorized`.

A message goes to the backend alone, never to the other members. They hear what the backend emits.

## Durable gateways

A [durable gateway](https://palbase.studio/docs/backend/gateways#durable-gateways) can replay events within the period your backend authorizes. Use `history: false` to receive only new events on the initial join. The server can limit replay to the current membership or disable it completely.

Handles for one topic share a membership when they request the same history. Later handles start at the shared position. A conflicting request fails with `history_conflict`. Release all handles before changing this option.

After a disconnection the SDK resumes from the last position. If the next retained event is missing, `handle.onHistoryGap` reports `resync_required` and the new `logSeq`, which can be zero after deletion. Read the current resource through its authorized API before trusting the view again. The handle also reports a gap received during the join. Use `await handle.off(token)` with the returned listener token to stop observing.

A definitive access denial ends this membership. Request a fresh handle once the backend grants access again.

## Chat gateways

A gateway declared with `chat: true` carries a chat of the project's agents, which the platform writes into its channel ([AI](https://palbase.studio/docs/backend/ai#a-chat-in-an-app)). Its handle's `chat` is a `PBChat`, the chat's state folded from what the platform writes: from the chat's start, since the channel keeps it, and then each change as it comes. In SwiftUI, hold it as a `PBChatModel`, an `@Observable` on the main actor:

```swift
import Palbase
import Palbe
import SwiftUI

struct SupportChat: View {
    let chatId: String
    @State private var support: GatewayHandle<SupportGateway>?
    @State private var chat: PBChatModel?
    @State private var text = ""

    var body: some View {
        List {
            if let chat {
                ForEach(chat.state.items) { item in
                    switch item {
                    case .message(let m): Text(m.text).frame(maxWidth: .infinity, alignment: m.mine ? .trailing : .leading)
                    case .response(let r): Text(r.text)
                    case .goal, .voice: EmptyView()
                    @unknown default: EmptyView()   // a kind of item a later SDK adds
                    }
                }
                TextField("Message", text: $text)
                Button("Send") {
                    Task { _ = try? await support?.send(.say(.init(text: text))); text = "" }
                }
            }
        }
        .task {
            guard let joined = try? await pb.backend.join(SupportGateway(chatId: chatId)) else { return }
            support = joined
            chat = PBChatModel(joined.chat)
        }
        .onDisappear { Task { [support] in await support?.leave() } }
    }
}
```

`SupportGateway` and its `say` message are the backend's own, as [AI](https://palbase.studio/docs/backend/ai#a-chat-in-an-app) declares them. What the member does in the chat goes through the gateway's messages, and the backend does it as them: `say`, `decide` (an approval's yes or no), `answer` (a client tool's output) and `stop`.

| Member of `PBChat` | What it is |
|---|---|
| `state` | The chat now: the same value until something changes. |
| `onChange(_:)` | Told each time the state changes; a burst of parts is one change. Returns what stops it. |
| `updates` | An `AsyncStream` of the state now, then each change (the newest, for a reader that falls behind), until the gateway is left. |
| `hasOlder`, `loadOlder(_:chatId:limit:turns:)` | The channel keeps a day of chat events by default. The gateway grants replay separately. The chat API checks access when you request older parts. `loadOlder(pb, chatId:)` reads the page before what the state holds, with the member's own session (the project's AI settings let its users' sessions reach their chats: `clients`), and folds it in front: what the state holds is not folded again. It returns whether there is more, `false` once a page reached the chat's start or the gateway was left. `limit` reads that many of the chat's events (1 to 1000, 300 by default); `turns` (1 to 20) reads back to where that many more of the chat's turns open instead — `turns: 1` as the chat opens makes its last turn whole, however many thousand parts it holds, read page after page when it is longer than one. Not both. `loadOlder(limit:turns:load:)` reads the page through your backend instead: `load` is given a `PBChat.PartsQuery` (`before`, `cursor`, `limit`, `turns`) and returns a `PBChat.PartsPage(parts:nextCursor:turns:)`, its `turns` as palbase/ai's `chats.parts` says it. |

What `state` holds:

| Field | What it is |
|---|---|
| `items` | The conversation in order, an `Item` each: `.message(Message)`, `.response(Response)`, `.goal(GoalEvent)` and `.voice(VoiceEvent)`. Each has an `id` for `ForEach`. A subagent's answer is a part of its parent's. |
| `messages` | Each member's (or the server's) message: `clientId`, `id`, `text`, `author` (`nil`: the server), `authorName`, `status` (`.pending` until the agent has it, then `.delivered`, or `.failed` with its `error`), `kind` (`.text`, or `.voice` for a line said in the chat's voice), `attachments`, `metadata`, `createdAt`, and `mine`. |
| `responses` | Each answer, the subagents' too: `id`, `status` (`running`, `waiting`, `completed`, `failed`, `canceled`, `timed_out`, `budget_exceeded`), `end` and `error` once it ended, `text` so far, `parts`, `thinking`, `goal`, `startedBy`, `mine`, and when it happened: `times` (each status it came to, and when), `startedAt` and `endedAt`. |
| `turn` | The last turn's state: its `status`, and in `waiting.reason` what it waits for: `approval`, `tool_output`, `subagents`, `message` or `capacity` (no machine has taken it yet). |
| `waiting` | What waits for the signed-in user: `approvals`, the tool calls of their own turns waiting for their yes, and `outputs`, their client tool calls waiting for the app's answer. |
| `goal` | The chat's goal once one was set: `objective`, `status`, its stop code and reason, and its `events`. It names no dollar amount: a goal its budget stopped has the code `budget_spent` and the reason "The goal's budget is spent."; the budget is your server's to read. |
| `voice` | The chat's live voice, the last that began, live or ended: `status` (`started`, `closed`), `mine`, `seconds`, `closeReason`. See [Voice](https://palbase.studio/docs/ios/voice). |
| `forkedFrom` | A fork's: the `chatId` it was forked from and the message it was cut before. |

An answer's `parts` are its pieces in order: `.text(String)`, `.tool(Tool)` (a tool call: `callId`, `name`, `status`, `input`, `output`, and `approvalId` while it waits for a yes), `.agent(Agent)` (a subagent handed work), `.thinking(Thinking)` (a step's reasoning, when the agent shows it) and `.message(Message)` (a member's message written while the turn worked, where the answer had got to when it came; it never cuts a word, and it is an item of the conversation too: show it in the turn and skip the item, or show only the item). A tool call's `output` is its last 16 KiB, `omittedBytes` how much came before; `pb.chatToolCall(chatId:callId:)` reads the whole answer.

Every step says when it happened, as the platform's journal took it: RFC 3339 in UTC to the microsecond (`2026-11-28T06:36:15.321369Z`), the same whether the channel or a page of the past told it. A `Tool` and an `Agent` carry `times`, each state they came to and when, and `at`, the time of the state they are in: a call's `times["completed"]` minus its `times["running"]` is how long it ran, its wait for a yes apart. A `Thinking` has `startedAt` and `endedAt`; a `Response`'s `times`, `startedAt` and `endedAt` time the turn. A step whose time is on a page not read yet has none until `loadOlder` reads it.

A picture or a file a message carries is read back with `pb.chatAttachment(chatId:message:_:)`, as `Data` of the attachment's `contentType`. A file is attached by your backend, which sends the message naming it. Both reads go with the member's own session, as `loadOlder(pb, chatId:)` does.

`PBChat(parts:me:)` makes a chat from parts you give it, through the same fold: what a SwiftUI preview or a test shows a chat with.

## A chat with no gateway

A chat left on its own channel is followed by the member's own session, with no gateway and no backend route ([AI](https://palbase.studio/docs/backend/ai#a-chat-with-no-gateway)). Link `PalbaseAI`. `pb.ai.chats.open(_:)` returns a handle once the chat's newest turn is read: its state is the same `PBChat` a gateway gives, kept current from the channel, and what the member does in the chat is the handle's own.

<!-- given: chatId: String -->
```swift
import Palbase
import PalbaseAI

let chat = try await pb.ai.chats.open(chatId)
for await state in chat.updates {
    print(state.items.count, state.turn?.status.rawValue ?? "-")
}
```

After every join of the channel — the first, and each after a drop of the connection — the handle reads the chat's newest turn from its pages and folds it where it belongs; what the channel told meanwhile is taken after it, each part once. A long time away does not leave a hole in the middle: when the newest pages do not reach what the handle holds, it starts over from them. `state` is read at once, `updates` gives it again each time it changes, `hasOlder` and `loadOlder(limit:turns:)` read the turns before. In SwiftUI, hold `chat.chat` as a `PBChatModel`, as a gateway's chat is held above. `close()` lets the channel go. The handle ends — `updates` finishes, `failure` says why when the server took the member out of the chat (`join_refused`) — when the user signs out. `open` throws `join_refused` for one who is not a member, 404 for a chat that is not theirs, and `no_channel` for a chat whose stream your backend put into a gateway's channel: that one is followed through its gateway, above.

What the member does goes through the handle, as them:

<!-- given: chat: AIChatHandle, approvalId: String, callId: String -->
```swift
let sent = try await chat.send("Ship it")
let stopped = try await chat.stop()                       // the turn it stopped; nil when none was at work
try await chat.approve(approvalId)                        // or chat.deny(approvalId)
try await chat.answer(callId, text: "42")                 // a tool the app runs itself
let runsAt = try await chat.execution()                  // where it runs; state.execution says it live
```

`handoff(to:executor:when:graceSeconds:idempotencyKey:)` moves the chat to a machine, a pool or Palbase's cloud, where the project lets its users. `models()` lists what the chat's owner may pick for it (no price; `canChange` says whether the reader may; `auto` first where the project offers it, never the default), `setModel(to:)` and `setEffort(to:)` pick from the next answer (`""` goes back to the agent's own), and `goal()` reads the chat's goal without a budget. Each refusal is one error that says what to do, its code kept: `owner_required`, `model_change_disabled`, `effort_change_disabled`, `model_not_offered`, `effort_not_offered`. `pb.ai.chats.delete(_:)` deletes the chat for everyone where the project lets members (`member_delete_disabled` otherwise). `pb.ai.api` has every call the AI module serves an app, as its contract names them.

An answer of a turn that names `auto` says what was chosen: `chosen` is the chat's `model.chosen` part — `model`, `effort`, `tier` (0 the cheapest third of the project's models, 2 the dearest), `reason`, `by` — and `switches` each `model.switched` part, in order, when a provider did not serve a call and the turn went on with Palbase's key or another model. Both are codes, each folded once however often the channel and a page of the past tell it ([A model named auto](https://palbase.studio/docs/backend/ai#a-model-named-auto)).

<!-- given: chat: AIChatHandle -->
```swift
for item in chat.state.items {
    guard case .response(let answer) = item else { continue }
    if let last = answer.switches.last {
        print("\(last.fromModel) did not answer: \(last.toModel) went on (\(last.reason))")
    } else if let chosen = answer.chosen {
        print("auto chose \(chosen.model) at \(chosen.effort ?? "its own effort"): \(chosen.reason)")
    }
}
```

### The person's chats

`pb.ai.chats.list(_:limit:cursor:)` reads a page of the signed-in person's chats, and `watch(_:)` keeps the first page current. A row says its status as Palbase keeps it — `runStatus` is `idle`, `running` or `waiting` (on a person: `waiting` says `reason` — `approval`, `paused`, `machine`, `limit_reached` — and Palbase's sentence in `message`) — when its last turn did not complete and was not stopped, why (`unfinishedTurn`, until a new message), its `lastActivityAt` and whether the person archived it.

<!-- given: chatId: String -->
```swift
import Palbase
import PalbaseAI

// Chats waiting on someone, newest activity first, kept current.
for try await chats in pb.ai.chats.watch(AIChatFilter(status: .waiting)) {
    for chat in chats {
        print(chat.title, chat.waiting?.message ?? "")
    }
}

try await pb.ai.chats.rename(chatId, to: "Release notes")   // where the project lets members name chats
try await pb.ai.chats.archive(chatId)                       // the person's own list; a new message brings it back
```

`AIChatFilter` takes `status` (`all`, `active` — running or waiting —, `running`, `waiting`, `idle`), `startedByMe`, `archived` (`false`, the default, `true`, `all`), `sort` (`activity`, the default, or `created`) and `metadata` labels. `watch` follows the person's own channel, which tells which chat changed, and reads that chat's row again; it reads the list whole after each join and once a minute whatever the channel does, gives a list only when it differs from the last one, and ends with `not_signed_in` when the person signs out or someone else signs in. `rename` is the owner's, or any member's where the project lets (`member_rename_off`, `owner_required`), and `archive` is where the project lets members (`member_archive_off`).

### How a turn fails

A turn that did not complete and was not stopped says why in one code, the same on its response and on the turn's part: `response.error?.code` is a `PBChat.FailureCode`, an open table — a code a newer Palbase says is kept as it came (`PBChat.FailureCode(rawValue:)`), and a code compares with its string (`code == "tool_failed"`). `message` is Palbase's sentence, which says what happened and whether to ask again; `retryable` says whether asking again may go otherwise.

| Code | What happened |
| --- | --- |
| `provider_error` | The model's provider failed. |
| `machine_restarted` | The machine under the turn restarted while it worked. |
| `time_limit_exceeded` | The turn ran past the time its project allows. |
| `out_of_memory` | The turn's machine ran out of memory. |
| `no_machine_available` | Palbase's own pool had no machine for the turn. |
| `database_unavailable`, `database_connection_lost` | The database under the turn could not be reached, or the connection was lost. |
| `machine_not_reserved`, `machine_not_enrolled`, `machine_out_of_service` | A machine of the project's own: not reserved for the turn, not enrolled, or out of service. |
| `machine_removed` | The machine under the turn was deleted with `now` while it worked. |
| `machine_unconfined` | The coding CLI on the machine could not hold the turn's commands to its workspace. |
| `machine_overloaded` | The machine was too busy to check its workspace before the turn, and started nothing of it: `retryable`, ask again. |
| `model_output_invalid` | The model's output did not fit what the agent asked for. |
| `tool_failed` | A tool failed, or the machine under the turn went while it worked: billed. |
| `timed_out`, `budget_exceeded` | A background response that ran out of time, or of budget. |
| `internal_error` | A cause nobody classed. |

<!-- given: state: PBChat.State -->
```swift
if let error = state.responses.last?.error, error.code == .toolFailed {
    print(error.message ?? "", error.retryable == true ? "(try again)" : "")
}
```

### A member's own allowance and voice

`pb.ai.chats.allowance()` reads the signed-in person's own allowance — never a dollar figure: `dayPercent` and `monthPercent` are the share of each limit spent (whole, never past 100, `nil` where there is no such limit), `dayRenewsAt` and `monthRenewsAt` say when each window begins again, `working` whether their work goes on now, and `renewsAt` when it will while it does not (`nil` when a block holds it, which the project raises). When it runs out, their work waits (`waiting.reason` is `limit_reached`) and goes on by itself at `renewsAt`.

A manual voice in a call wakes on its phrases; where the project turned on member voice control, its member wakes it and any member of the chat puts it to sleep with their own session. Each refusal is one error that says what to do, its code kept: `voice_owner_only` (a wake of another member's voice), `too_many_wakes` (twenty wakes an hour in a chat; `retryAfter` says when), `server_only` (the project has not turned member voice control on), `voice_closed`.

<!-- given: chatId: String, voiceId: String -->
```swift
let mine = try await pb.ai.chats.allowance()
print(mine.dayPercent ?? 0, mine.working, mine.renewsAt as Any)

try await pb.ai.chats.wakeVoice(chatId, voiceId: voiceId)    // only the voice's own member
try await pb.ai.chats.sleepVoice(chatId, voiceId: voiceId)   // any member of the chat
```

`PBChat` folds a chat's parts into its state, and a gateway gives one, as the handle does.

## Asking a model from the app

Where the project lets its apps ([An app's direct calls](https://palbase.studio/docs/backend/ai#an-apps-direct-calls)), the signed-in person asks a text model or a decision model with no template between, paid within their allowance. Link `PalbaseAI`; a device proof the project asks for is made as the templates' is.

<!-- given: message: String -->
```swift
import Palbase
import PalbaseAI

nonisolated struct Trip: Decodable, Sendable {   // nonisolated: decoded off the main actor
    let city: String
    let days: Int
}

let reply = try await pb.ai.ask(message, instructions: "Answer in one sentence.", maxOutputTokens: 200)
print(reply.text, reply.model, reply.usage.usd)

let plan = try await pb.ai.generate(Trip.self, prompt: "Plan a weekend in İzmir.", schema: [
    "type": .string("object"),
    "properties": .object(["city": .object(["type": .string("string")]), "days": .object(["type": .string("integer")])]),
    "required": .array([.string("city"), .string("days")]),
])
print(plan.output.city, plan.output.days)

var streamed = ""
for try await piece in pb.ai.stream("Say hello in Turkish.") { streamed += piece.delta }

do {
    let decided = try await pb.ai.decide(.string(message), questions: [
        "complaint": AiAPI.DecisionQuestion(yes: "The customer is complaining."),
        "topic": AiAPI.DecisionQuestion(choose: .decisionOptionList([.decisionOptionName("billing"), .decisionOptionName("shipping")])),
    ])
    print(decided.answers["complaint"]?.probability ?? 0, decided.answers["topic"]?.choice ?? "-", decided.usage.costUsd)
} catch let refusal as PalbaseError where refusal.code == "client_direct_off" {
    print("the project keeps its apps to its templates")
}
```

`ask(_:instructions:model:maxOutputTokens:)` answers the model, its text and what it cost the person's allowance; `generate(_:prompt:schema:…)` decodes the answer as a document of the schema's shape; `stream(_:…)` gives it as the model writes it, a `delta` at a time; `decide(_:questions:model:)` answers each question in one shape, as [Decisions](https://palbase.studio/docs/backend/ai#decisions) says. A model is one the project lets its apps name, or none for its default; `auto` is a turn's and is refused before anything is sent (`unsupported_model`). Each refusal is a `PalbaseError` with the module's code: `anonymous_not_allowed` for a guest's session, `client_direct_off`, `model_not_allowed`, `user_limits_required`, `user_ai_limit_reached`. A stream cut short gives the pieces that came, then a `PalbaseError` with the code `stream_incomplete`: what came is a part of an answer, never all of it.

## A person's own machines

When the project lets its users connect machines of their own ([A person's own machine](https://palbase.studio/docs/backend/ai-machines#a-persons-own-machine)), `pb.ai.machines` is the signed-in person's: a key that enrols one, their list, and the list as it changes. Link `PalbaseAI`.

```swift
import Palbase
import PalbaseAI

// The person's machines now, then again each time one changes.
for try await machines in pb.ai.machines.watch() {
    for machine in machines {
        let seen = machine.lastSeenAt.map { "\($0)" } ?? "never"
        print(machine.name, machine.state, seen, machine.harnesses?.map(\.name.rawValue) ?? [])
    }
}
```

`watch()` reads the list, follows the person's own channel and reads again when Palbase says the list changed, and once a minute whatever the channel does. It yields a list only when it differs from the last one. A dropped connection does not end it: it ends with an error when the person is refused (`401`, `403`), signs out, or someone else signs in. `list()` and `get(_:)` read once.

A Mac app enrols the Mac it runs on. The key is said once: write it to a file only the person reads and hand that file to the agent the app carries, never the key on a command line ([Enrolling from the app](https://palbase.studio/docs/backend/ai-machines#enrolling-from-the-app)).

<!-- given: stateDir: URL -->
```swift
import Foundation
import Palbase
import PalbaseAI

let minted = try await pb.ai.machines.keys.create(os: .macos, arch: .arm64, label: "Work MacBook")
let keyFile = stateDir.appendingPathComponent("enroll.key")
FileManager.default.createFile(atPath: keyFile.path, contents: Data(minted.key.utf8), attributes: [.posixPermissions: 0o600])
// palbase-agent enroll --embedded --state-dir <stateDir> --key-file <keyFile> --url <minted.enroll.url> …
```

<!-- given: machineId: String -->
```swift
try await pb.ai.machines.cordon(machineId)                  // paused: it takes no new turn
try await pb.ai.machines.resume(machineId)
try await pb.ai.machines.delete(machineId, now: true)       // removed whatever it is doing
```

Each machine is its `id`, `name`, `state` (`.online`, `.offline`, or `.cordoned` when it is paused), `lastSeenAt`, `registeredAt` and `harnesses`, the coding CLIs found on it. A harness's `limits` are what the plan its CLI is signed in to has left, as the CLI reads it: each window (`window`: `.fiveHour`, `.daily`, `.weekly`, `.monthly`, or `.other` with `windowMinutes`) with its `usedPercent`, `resetsAt`, and `model` for a window that counts one model alone. `limitsReadAt` says when they were read: an offline machine keeps its last read. An empty list means the sign-in has no plan limits (an API key); `nil`, not read yet. A machine that is not the person's is `404 not_found` on every call, as one that does not exist. `keys.create` is refused `403 user_machines_disabled` while the project's setting is off, and `409 machine_limit_reached` when the person already holds as many machines as the project allows. `delete(_:)` removes a paused machine that holds nothing (`409 machine_not_cordoned`, `409 machine_busy` otherwise).

## Related

- [Calling Your Backend](https://palbase.studio/docs/ios/backend-calls): the generated client the gateways are in
- [Gateways in your backend](https://palbase.studio/docs/backend/gateways): patterns, who may join, events, messages, durable gateways
- [AI](https://palbase.studio/docs/backend/ai): the chats a chat gateway carries
- [Realtime](https://palbase.studio/docs/ios/realtime): the project's channels, and the socket they share
- [Voice](https://palbase.studio/docs/ios/voice): a chat's live voice
