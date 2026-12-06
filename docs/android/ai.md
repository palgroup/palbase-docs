> The full documentation index: https://palbase.studio/llms.txt

# AI Chats

A signed-in user reads and writes the chats the project's agents hold with them, with their own session: no route of your backend in between. `pb.ai.chats` (`studio.palbase:palbase-ai`) lists the user's chats and keeps the list live, opens one as a handle that keeps its state current, and starts a chat of the user's own with an agent the project names. A chat your backend puts in a channel of its own is followed through its [gateway](https://palbase.studio/docs/android/gateways#chat-gateways) instead; `open` refuses it.

The project allows its app's users this with its AI settings (`clients`, and `member_agents` for a start of their own: [AI](https://palbase.studio/docs/backend/ai#chats)).

## Opening a chat

`open(chatId)` returns once the first page of the chat's past has been read and folded: the state it holds is the chat's, not an empty one. It joins the chat's own channel (`chat:<id>`), holds what the channel tells while each join's newest page is read, and folds both once, so a drop of the connection loses nothing and repeats nothing.

<!-- given: chatId: String -->

```kotlin
import studio.palbase.ai.ai
import studio.palbase.realtime.PBChat

val chat = pb.ai.chats.open(chatId)
try {
    chat.send("What is left to do?")
    val state: PBChat.State = chat.state.value
    println("${state.items.size} items, older ones: ${chat.hasOlder}")
} finally {
    chat.close()
}
```

In Compose, hold the handle while the screen is on screen:

<!-- given: chatId: String -->

```kotlin
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.DisposableEffect
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.collectAsState
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import studio.palbase.ai.AIChatHandle
import studio.palbase.ai.ai
import studio.palbase.realtime.PBChat

@Composable
fun Conversation(chatId: String) {
    var handle by remember { mutableStateOf<AIChatHandle?>(null) }
    LaunchedEffect(chatId) { handle = pb.ai.chats.open(chatId) }
    DisposableEffect(chatId) { onDispose { handle?.close() } }
    val chat = handle ?: return
    val state by chat.state.collectAsState()
    LazyColumn {
        items(state.items, key = { it.key }) { item ->
            when (item) {
                is PBChat.Item.Message -> Text(item.message.text)
                is PBChat.Item.Response -> Text(item.response.text)
                else -> Unit
            }
        }
    }
}
```

| Member of the handle | What it does |
|---|---|
| `state`, `updates` | The chat's `PBChat.State` ([the same state a chat gateway holds](https://palbase.studio/docs/android/gateways#chat-gateways)) as a `StateFlow`, and as a flow that ends when the handle is closed. |
| `hasOlder`, `loadOlder(limit, turns)` | Reads the page of the chat's past before what the state holds and folds it in front. Returns whether there is more. |
| `send(text, clientId)` | A message for the agent. A transient refusal is sent again with the same `clientId`, which is the same message. |
| `approve(approvalId)`, `deny(approvalId)` | Says yes or no to a tool call waiting for its member. |
| `answer(callId, output)` | The app's answer to a client tool call. |
| `stop()` | Stops the turn at work. |
| `handoff(target)`, `execution()` | Moves the chat to another place it runs, and reads where it runs now. |
| `close()` | Lets go of the chat. Its channel is left with the last handle of the chat; two handles of one chat share one channel and one state. |

`PBChat.Item` has more cases than a message and an answer: `Goal`, `Voice`, `HandedOff` (the chat moved to another place), `Compacted` (its context was compacted) and `Skipped`, a part the channel could not carry that stands in its place until the state has read it. A `when` over `item` is exhaustive with all of them, or ends with `else`.

A handle belongs to the person who opened it: once another person is signed in, each call is refused with `session_changed`, and a sign-out ends the handle.

## The person's chats

`list()` is a page of the user's chats, each row the chat's status: `runStatus` (idle, running or waiting), `waiting` (why: an approval, a pause, a machine, the allowance), `unfinishedTurn` (a turn that did not finish, and whether to try it again), and `lastActivityAt`. The filters cut before the page does, so a page is short only when it is the last.

<!-- given: render: (List<studio.palbase.ai.AIAPI.Chat>) -> Unit -->

```kotlin
import studio.palbase.ai.ai
import studio.palbase.ai.AIAPI

val page = pb.ai.chats.list(status = AIAPI.ListChatsStatus.ACTIVE, limit = 20)
render(page.chats)

pb.ai.chats.rename(page.chats.first().id, "Release notes")
pb.ai.chats.archive(page.chats.first().id)
```

`watch` is the first page, then the page again each time the platform says one of the user's chats changed (on the user's own channel `ai:sessions:<user id>`; each notice names one chat, which is read again as that row, never taken from the notice), after each join and every minute. It ends with `not_signed_in` when the person signs out or another signs in, and when you cancel the collector.

<!-- given: render: (List<studio.palbase.ai.AIAPI.Chat>) -> Unit -->

```kotlin
import studio.palbase.ai.ai
import studio.palbase.ai.AIAPI

pb.ai.chats.watch(status = AIAPI.ListChatsStatus.ACTIVE).collect { chats -> render(chats) }
```

`rename` and `archive` follow the project's settings (`member_rename`, `member_archive`): a member the project does not allow is refused `owner_required`, `member_rename_off` or `member_archive_off`.

## Starting a chat

A project that names agents for its members (`member_agents`, with a per-person allowance) lets a user start a chat of their own. `agents()` says which, and whether this user may start one now (`canStart` is false for a guest account, for a person whose AI is off, and with none named).

<!-- given: show: (String) -> Unit -->

```kotlin
import studio.palbase.runtime.PalbaseError
import studio.palbase.ai.ai

val agents = pb.ai.chats.agents()
if (agents.canStart) {
    try {
        val started = pb.ai.chats.start(agents.agents.first().name, title = "Help me plan", clientId = "plan-1")
        show(if (started.created) "started ${started.id}" else "already started ${started.id}")
    } catch (e: PalbaseError) {
        show(e.message ?: e.code)
    }
}
```

A start sent again with the same `clientId` is the chat it made (`created` is false), never a second one. Each refusal keeps its status and code and says what to do:

| Code | Status | Why |
|---|---|---|
| `member_start_disabled` | 403 | The project names no agent for its members. |
| `guest_not_allowed` | 403 | A guest account starts no chat. |
| `agent_not_allowed` | 403 | The agent is not on the list `agents()` gives. |
| `user_ai_blocked` | 403 | The person's AI is off in the project. |
| `client_id_used` | 409 | A start with this `clientId` made a chat the person has left since: use another. |
| `too_many_chats` | 429 | The person started as many chats this hour as the project allows; `retryAfter` is when the count falls. A refusal is told, not waited out. |

The chat is the user's alone. Start it `live` (`start(agent, live = true)`) when the app is to follow it at once; `open(id)` then joins its channel.
