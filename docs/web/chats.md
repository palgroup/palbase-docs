> The full documentation index: https://palbase.studio/llms.txt

# A person's chats

A signed-in person's chats are `pb.ai.chats`: their list (each chat's status, kept current), a chat opened on its own channel with its state folded for the app to draw, and what a member does in a chat — send, approve, stop, rename, archive, pick a model, delete. Everything is the person's own session's: what the project lets its members do is [its AI settings](https://palbase.studio/docs/backend/ai) (`clients`, `member_rename`, `member_archive`, `member_models`, `member_efforts`, `member_delete`), and a refusal says which.

## The gateway or the direct path

A chat reaches the app in one of two ways, and the state the app draws is the same type in both:

- **Through your backend's gateway** ([Gateways](https://palbase.studio/docs/web/gateways#chat-gateways)): your backend pipes a chat into a channel it declares, decides who joins and what each message may do, and the app talks to your backend's messages. Use it when your backend must sit between the person and the agent.
- **Directly** (`pb.ai.chats.open(chatId)`, this page): the person is a member of the chat and talks to it with their own session. Use it when the app needs no code of yours in between. A chat that a gateway pipes elsewhere is refused (`follow it through its gateway`).

## The client

`pb` below is the client of the [overview](https://palbase.studio/docs/web/overview), built once with the project's publishable key:

```ts
// src/lib/palbase.ts
import { createClient } from "palbase/web";

export const pb = createClient({
  url: "https://k3xq81w4m.palbase.studio",
  publishableKey: "pb_k3xq81w4m_cZ8yX7wV6uT5",
});
```

## The list

```ts
// src/chat-list.ts
import type { ChatRow } from "palbase/web";
import { pb } from "./lib/palbase";

/** The chats still at work or waiting, newest activity first, until the signal aborts. */
export async function followActive(show: (chats: ChatRow[]) => void, signal: AbortSignal): Promise<void> {
  for await (const chats of pb.ai.chats.watch({ status: "active", signal })) show(chats);
}

/** One page of the person's archived chats. */
export async function archived(cursor?: string) {
  const page = await pb.ai.chats.list({ archived: "true", limit: 20, cursor });
  return { rows: page.chats, next: page.nextCursor };
}
```

Each row is the chat's kept status: `runStatus` is `idle`, `running` or `waiting`; a waiting chat says why in `waiting` (`reason` is `approval`, `paused`, `machine` or `limit_reached`, with `userId` when it waits for a person, `since` and `message`, Palbase's own sentence for the person to read); a turn that did not finish is `unfinishedTurn` (its `code`, `message` and whether it is `retryable`) until a new message; `lastActivityAt` orders the list; `archived` is the person's own archive. A status the SDK does not know reads as `running`.

`list` takes `status` (`all`, `active`, `running`, `waiting`, `idle`), `startedBy: "me"`, `archived` (`false` by default, `true`, `all`), `sort` (`activity` by default, or `created`), `metadata`, `limit` and `cursor`. What is filtered is filtered before the page is cut, so a page is short only on the last.

`watch` hands over the first page, then again each time it changes, until you break out of the loop or abort. Palbase tells the person's own channel which chat changed and never the row: the SDK reads that row again, drops one that was removed or deleted, puts the rest where they belong and leaves a row that no longer matches the params. The page is read whole again after each join of the channel and once a minute whatever the channel does, so a dropped connection does not end it. It ends with `401 not_signed_in` when the person signs out, and with `SessionChangedError` when someone else signs in. Rows past the first page are not kept.

## Opening a chat

```ts
// src/chat.ts
import type { ChatState } from "palbase/web";
import { pb } from "./lib/palbase";

export async function openChat(chatId: string, draw: (state: ChatState) => void) {
  const chat = await pb.ai.chats.open(chatId);
  draw(chat.state);
  const stop = chat.subscribe(draw);
  return {
    say: (text: string) => chat.send(text),
    older: () => chat.loadOlder({ turns: 1 }),
    stop: () => chat.stop(),
    close: () => {
      stop();
      chat.close();
    },
  };
}
```

`open` resolves once the chat's newest page is read, so `state` is the chat, not an empty one. `state` is the same `ChatState` a gateway's chat has: the conversation as `items` in order, each answer's parts, what waits for the person (`waiting.approvals`, `waiting.outputs`), the goal, the voice and the chat's execution. `subscribe` tells each change, at most once a microtask; `hasOlder` and `loadOlder` read the chat's past a page at a time. Each time the channel is joined again after a dropped connection the newest page is read and folded in, and a page that does not meet what is held starts the chat over from what it read, never leaving a hole in the middle. Any number of `open` calls of one chat share one channel and one state.

What a member does:

- `send(text)` writes a message; a turn of its own starts when none runs. Send it again after a transient refusal with the same `clientId`: it is the same message.
- `approve(approvalId)` and `deny(approvalId)` decide a tool call waiting for the person's yes (the tool part's `approval_id`).
- `answer(callId, output)` answers a tool call of the app's own.
- `stop()` stops the turn at work.
- `handoff(request)` moves the chat to another execution target, `execution()` says where it runs. With `when: "now"` a turn at work is stopped and [started again there](https://palbase.studio/docs/backend/ai-machines#moving-a-chat-while-a-turn-runs).
- `close()` lets go; the channel is left with the last handle.

An answer of a turn that names `auto` says what was chosen: `chosen` is the chat's `model.chosen` part — `model`, `effort`, `tier` (0 the cheapest third of the project's models, 2 the dearest), `reason` and `by` — and `switches` each `model.switched` part, in order, when a provider did not serve a call and the turn went on with Palbase's key or another model (`from_model`, `to_model`, `reason`, `by`). Both are codes, each told once however often the channel and a page of the past tell it ([A model named auto](https://palbase.studio/docs/backend/ai#a-model-named-auto)).

```ts
// src/chat-model.ts
import type { ChatResponse } from "palbase/web";

export function modelLine(answer: ChatResponse): string | null {
  const last = answer.switches.at(-1);
  if (last) return `${last.from_model} did not answer: ${last.to_model} went on`;
  return answer.chosen ? `auto chose ${answer.chosen.model}${answer.chosen.effort ? ` (${answer.chosen.effort})` : ""}` : null;
}
```

## Name, archive, model, delete

```ts
// src/chat-settings.ts
import { PalbaseError } from "palbase/web";
import { pb } from "./lib/palbase";

export async function pickModel(chatId: string): Promise<string> {
  const { models, canChange } = await pb.ai.chats.models(chatId);
  if (!canChange || models.length === 0) return "the project offers no pick";
  try {
    await pb.ai.chats.setModel(chatId, models[0].name);
    return `from the next answer: ${models[0].displayName}`;
  } catch (e) {
    if (e instanceof PalbaseError && e.code === "owner_required") return "only the chat's owner picks";
    throw e;
  }
}

export const rename = (chatId: string, title: string) => pb.ai.chats.rename(chatId, title);
export const archive = (chatId: string, on = true) => pb.ai.chats.archive(chatId, on);
```

- `rename(chatId, title)` names the chat for everyone: its owner's, or any member's, as `member_rename` says (`owner_required`, `member_rename_off`). `archive(chatId, on)` archives it from the person's own list alone, as `member_archive` says (`member_archive_off`); a new message brings it back.
- `models(chatId)` reads what the chat's owner may pick, with no price: each model's `name`, `displayName`, `isDefault` and its `efforts`, the project's `efforts`, and `canChange`. Where the project offers `auto`, it comes first and is never the default. `setModel(chatId, name)` and `setEffort(chatId, rung)` change the chat from its next answer, an empty string going back to the agent's own. The chat's owner's alone (`owner_required`); the project offering none is `model_change_disabled` or `effort_change_disabled`; one it does not offer is `model_not_offered` or `effort_not_offered`.
- `goal(chatId)` reads the chat's goal without a budget or a cost: its `status`, why it stopped (`stopCode`, `stopReason`), what its next turn is, and what it has used in turns and seconds.
- `delete(chatId)` deletes the chat for everyone, as `member_delete` says (`off`, `owner`, `all`): `member_delete_disabled` otherwise, and the person leaves it instead.

Each refusal is one `PalbaseError` whose message says what to do, with the module's `code` kept. When a person's allowance runs out their work waits (`waiting.reason` is `limit_reached`) and goes on when it is raised.

## Your allowance, and waking a voice

```ts
// src/allowance.ts
import { PalbaseError } from "palbase/web";
import { pb } from "./lib/palbase";

/** What the person may tell their user: how much of today's limit is spent, and when their work goes on again. */
export async function allowanceNote(): Promise<string> {
  const a = await pb.ai.chats.allowance();
  if (a.working) {
    const share = Math.max(a.dayPercent ?? 0, a.monthPercent ?? 0);
    return a.dayPercent === null && a.monthPercent === null ? "no limit" : `${share}% of the nearest limit spent`;
  }
  return a.renewsAt === null ? "paused until the project raises it" : `goes on at ${a.renewsAt}`;
}

/** Wakes the person's own voice; says why when it may not. */
export async function wake(chatId: string, voiceId: string): Promise<string> {
  try {
    await pb.ai.chats.wakeVoice(chatId, voiceId);
    return "awake";
  } catch (e) {
    if (e instanceof PalbaseError && e.code === "too_many_wakes") return `try again in ${e.retryAfter ?? 60} s`;
    if (e instanceof PalbaseError && e.code === "voice_owner_only") return "only the voice's own member wakes it";
    throw e;
  }
}

export const sleep = (chatId: string, voiceId: string) => pb.ai.chats.sleepVoice(chatId, voiceId);
```

- `allowance()` reads the person's own allowance as shares and dates, never money: `dayPercent` and `monthPercent` (whole, never past 100, `null` where they have no limit), `dayRenewsAt` and `monthRenewsAt`, `working` (their work goes on now) and, while it does not, `renewsAt` (`null` while a block or a limit of 0 holds it, which the project raises). A person is told once a window when a share reaches 80, on their own channel and as the project's event `ai.allowance.warning`. The project's server has no allowance of its own (`user_required`); it reads a person's, in dollars, with its secret key.
- `wakeVoice(chatId, voiceId)` wakes the person's own call voice where the project lets its members (`member_voice_control`, in the AI settings); `sleepVoice` puts any voice of the chat to sleep (also only where the project has turned `member_voice_control` on: `server_only` otherwise). A voice that is another member's is `voice_owner_only` to wake, a project that has not turned it on is `server_only`, past twenty wakes an hour in a chat is `too_many_wakes` (`retryAfter` says when), and a voice that has ended is `voice_closed`.

## Asking a model from the app

Where the project lets its apps ([An app's direct calls](https://palbase.studio/docs/backend/ai#an-apps-direct-calls)), the signed-in person asks a text model or a decision model with no template between, paid within their allowance:

```ts
// src/ask.ts
import { PalbaseError } from "palbase/web";
import { pb } from "./lib/palbase";

export async function triage(message: string) {
  const reply = await pb.ai.ask(message, { instructions: "Answer in one sentence.", maxOutputTokens: 200 });
  const plan = await pb.ai.generate<{ city: string; days: number }>({
    prompt: "Plan a weekend in İzmir.",
    schema: { type: "object", properties: { city: { type: "string" }, days: { type: "integer" } }, required: ["city", "days"], additionalProperties: false },
  });
  let streamed = "";
  for await (const piece of pb.ai.stream("Say hello in Turkish.")) streamed += piece.delta;
  try {
    const decided = await pb.ai.decide({ input: message, questions: { complaint: { yes: "The customer is complaining." } } });
    return { reply: reply.text, plan: plan.output, streamed, complaint: decided.answers.complaint?.probability ?? 0, cost: reply.usage.usd };
  } catch (e) {
    if (e instanceof PalbaseError && e.code === "client_direct_off") return { reply: reply.text, plan: plan.output, streamed, complaint: 0, cost: reply.usage.usd };
    throw e;
  }
}
```

- `ask(prompt, { instructions, model, maxOutputTokens })` answers `{ model, text, usage }`; `generate({ prompt, schema })` reads the answer as a document of the schema's shape (`output`); `stream(prompt)` gives it as the model writes it, a `delta` at a time; `decide({ input, questions, model })` answers each question in one shape, as [Decisions](https://palbase.studio/docs/backend/ai#decisions) says, with `usage`.
- A model is one the project lets its apps name, or none for its default. `auto` is a turn's, not a direct call's: it is refused here before anything is sent (`unsupported_model`), as the module would.
- A refusal is a `PalbaseError` with the module's code: `anonymous_not_allowed` for a guest's session, `client_direct_off` where the project keeps its apps to its templates, `model_not_allowed`, `user_limits_required`, `user_ai_limit_reached`.
- A stream ends once its answer is whole and billed. One cut short — its provider's connection dropped — gives the pieces that came, then a `PalbaseError` with the code `stream_incomplete`: keep what came as a part of an answer, never as all of it.

## Related

- [Gateways](https://palbase.studio/docs/web/gateways): your backend between the person and the agent
- [Errors](https://palbase.studio/docs/web/errors): `PalbaseError` and what to do with each status
- [AI](https://palbase.studio/docs/backend/ai): the project's AI settings
