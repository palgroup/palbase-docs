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

### What auto chose

An answer of a turn that names `auto` says what was chosen: `chosen` is the chat's `model.chosen` part — `model`, `effort`, `tier` (0 the cheapest third of the project's models, 2 the dearest), `reason`, `by` — and `switches` each `model.switched` part, in order, when a provider did not serve a call and the turn went on with Palbase's key or another model. Both are codes, each folded once however often the channel and a page of the past tell it ([A model named auto](https://palbase.studio/docs/backend/ai#a-model-named-auto)). A model picker's list (`pb.ai.api.getChatModels(chatId)`) has `auto` first where the project offers it, never the default.

<!-- given: chat: AIChatHandle -->

```kotlin
import studio.palbase.ai.AIChatHandle
import studio.palbase.realtime.PBChat

for (item in chat.state.value.items) {
    val answer = (item as? PBChat.Item.Response)?.response ?: continue
    val last = answer.switches.lastOrNull()
    val chosen = answer.chosen
    when {
        last != null -> println("${last.fromModel} did not answer: ${last.toModel} went on (${last.reason})")
        chosen != null -> println("auto chose ${chosen.model} at ${chosen.effort ?: "its own effort"}: ${chosen.reason}")
    }
}
```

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

## Why a turn did not finish

A turn that ends `failed` says why in `error`: a code, the module's sentence and whether asking again may help. The code is an `AIFailureCode` (`studio.palbase:palbase-ai`), an open value class: compare it with the constants below, and read any other as a code a newer module added (`code.value` is its text). A response and the turn part that ended it say the same code, and a chat's unfinished turn (`AIAPI.UnfinishedTurn.failureCode`) too.

<!-- given: handle: studio.palbase.ai.AIChatHandle -->

```kotlin
import studio.palbase.ai.AIFailureCode

val failure = handle.state.value.responses.lastOrNull()?.error
val advice = when (failure?.code) {
    AIFailureCode.BUDGET_EXCEEDED, AIFailureCode.TIMED_OUT -> "the turn ran past its limit"
    AIFailureCode.PROVIDER_ERROR, AIFailureCode.MACHINE_RESTARTED -> if (failure?.retryable == true) "try again" else failure?.message
    null -> null
    else -> failure?.message       // a code this SDK does not name yet: the module's own sentence
}
```

| Code | What happened |
|---|---|
| `PROVIDER_ERROR` | The model's provider failed after its tries. |
| `MACHINE_RESTARTED` | The machine the turn ran on restarted under it. |
| `TIME_LIMIT_EXCEEDED` | The turn ran past the time a turn may take. |
| `OUT_OF_MEMORY` | The machine ran out of memory. |
| `NO_MACHINE_AVAILABLE` | None of Palbase's machines was free for the turn. |
| `DATABASE_UNAVAILABLE`, `DATABASE_CONNECTION_LOST` | The database the turn works in did not answer, or its connection was lost. |
| `MACHINE_NOT_RESERVED` | The machine was not held for the turn. |
| `MACHINE_NOT_ENROLLED`, `MACHINE_OUT_OF_SERVICE` | A machine of the project's own that is not enrolled, or is out of service. |
| `MACHINE_UNCONFINED` | A machine of the project's own that is not confined as the platform requires. |
| `MODEL_OUTPUT_INVALID` | The model kept writing calls that did not parse. |
| `TOOL_FAILED`, `TOOL_ERROR_BUDGET_EXHAUSTED` | A tool the turn depended on failed, or the model kept calling a tool that kept refusing. |
| `CONTEXT_LENGTH_EXCEEDED` | The conversation is past the model's window. |
| `BUDGET_EXCEEDED`, `TIMED_OUT` | The turn's cost ceiling was reached, or it did not finish within its time. |
| `INTERNAL_ERROR` | A cause nobody classed. |

## Waking a manual voice

Where the project lets its members control a voice (its AI settings' `member_voice_control`), the person whose manual voice it is wakes it, and any member of the chat puts it to sleep, on their own session. The voice itself is [Voice](https://palbase.studio/docs/android/voice).

<!-- given: chatId: String, voiceId: String, show: (String) -> Unit -->

```kotlin
import studio.palbase.ai.ai
import studio.palbase.runtime.PalbaseError

try {
    pb.ai.chats.wakeVoice(chatId, voiceId)
    // ... and later, by any member of the chat:
    pb.ai.chats.sleepVoice(chatId, voiceId)
} catch (e: PalbaseError) {
    show(e.message ?: e.code)
}
```

| Code | Status | Why |
|---|---|---|
| `voice_owner_only` | 403 | Another member's voice: only the member who started it wakes it. |
| `server_only` | 403 | The project keeps a voice's commands to its server. |
| `voice_closed` | 409 | The voice has ended: start a new one. |
| `too_many_wakes` | 429 | Twenty wakes an hour for each member in a chat; `retryAfter` is when to try again. A refusal is told, not waited out. |

## Asking a model from the app

Where the project lets its apps ([An app's direct calls](https://palbase.studio/docs/backend/ai#an-apps-direct-calls)), the signed-in person asks a text model or a decision model with no template between, paid within their allowance; a device proof the project asks for is made as the templates' is.

<!-- given: message: String -->

```kotlin
import kotlinx.serialization.json.JsonObject
import kotlinx.serialization.json.JsonPrimitive
import kotlinx.serialization.json.add
import kotlinx.serialization.json.buildJsonObject
import kotlinx.serialization.json.put
import kotlinx.serialization.json.putJsonArray
import kotlinx.serialization.json.putJsonObject
import studio.palbase.ai.AIAPI
import studio.palbase.ai.ai
import studio.palbase.runtime.PalbaseError

val reply = pb.ai.ask(message, instructions = "Answer in one sentence.", maxOutputTokens = 200)
println("${reply.text} (${reply.model}, ${reply.usage.usd} USD)")

val schema = buildJsonObject {
    put("type", "object")
    putJsonObject("properties") {
        putJsonObject("city") { put("type", "string") }
        putJsonObject("days") { put("type", "integer") }
    }
    putJsonArray("required") { add("city"); add("days") }
}
val plan = pb.ai.generate(JsonObject.serializer(), "Plan a weekend in İzmir.", schema)
println(plan.output["city"])

val streamed = StringBuilder()
pb.ai.stream("Say hello in Turkish.").collect { streamed.append(it.delta) }

try {
    val decided = pb.ai.decide(
        JsonPrimitive(message),
        mapOf(
            "complaint" to AIAPI.DecisionQuestion(yes = "The customer is complaining."),
            "topic" to AIAPI.DecisionQuestion(choose = AIAPI.DecisionQuestion.Choose.DecisionOptionListCase(listOf("billing", "shipping").map { AIAPI.DecisionOptionEntry.DecisionOptionNameCase(it) })),
        ),
    )
    println("${decided.answers["complaint"]?.probability} ${decided.answers["topic"]?.choice} ${decided.usage.costUsd}")
} catch (refusal: PalbaseError) {
    if (refusal.code != "client_direct_off") throw refusal
    println("the project keeps its apps to its templates")
}
```

`ask(prompt, instructions, model, maxOutputTokens)` answers the model, its text and what it cost the person's allowance; `generate(serializer, prompt, schema, …)` decodes the answer as a document of the schema's shape; `stream(prompt, …)` is a `Flow` of the answer as the model writes it, a `delta` at a time; `decide(input, questions, model)` answers each question in one shape, as [Decisions](https://palbase.studio/docs/backend/ai#decisions) says. A model is one the project lets its apps name, or none for its default; `auto` is a turn's and is refused before anything is sent (`unsupported_model`). Each refusal is a `PalbaseError` with the module's code: `anonymous_not_allowed` for a guest's session, `client_direct_off`, `model_not_allowed`, `user_limits_required`, `user_ai_limit_reached`. A stream cut short gives the pieces that came, then a `PalbaseError` with the code `stream_incomplete`: what came is a part of an answer, never all of it.

## Their allowance

`pb.ai.chats.allowance()` is the signed-in member's own allowance, as shares and dates and never as money: `dayPercent` and `monthPercent` (the share of today's and this month's limit spent, whole and never past 100, `null` where they have no limit), `dayRenewsAt` and `monthRenewsAt`, `renewsAt` (when their work goes on by itself while a spent window holds it; `null` while it goes on) and `working` (whether it goes on now).

<!-- given: show: (String) -> Unit -->

```kotlin
import studio.palbase.ai.ai

val allowance = pb.ai.chats.allowance()
show(if (allowance.working) "${allowance.dayPercent ?: 0}% of today used" else "paused until ${allowance.renewsAt}")
```
