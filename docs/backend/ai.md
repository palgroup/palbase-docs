> The full documentation index: https://palbase.studio/llms.txt

# AI

`Palbase.ai` is the project's models and agents, from your backend. It answers one-shot questions (`ask`, `generate`, `stream`, `embed`, `image`), gives an agent tools that run on your machine, defines agents from each turn's context, and runs **chats**: conversations of the project's agents with the members your backend names. Every call is made with the app's secret key and is recorded with its cost. The models are the platform's, and nothing is configured to use them.

A model call from your backend carries the project's secret key. In apps, `palbase/web` (`pb.ai.templates`), the iOS SDK (`PalbaseAI`), and the Android SDK (`palbase-ai`) expose guardrailed, server-locked templates — plus `chats`, `sessions`, and `voice` in the native SDKs — and a signed-in person may ask a model or a decision model directly where the project lets its apps ([An app's direct calls](#an-apps-direct-calls)), while an app reaches a backend-orchestrated chat through one of your backend's [gateways](https://palbase.studio/docs/backend/gateways) and calls your routes for anything else.

## Quick example

```ts
// src/modules/reviews/reviews.controller.ts
import { Body, Controller, Palbase, Post, z } from "palbase/backend";

const Review = z.object({ text: z.string().min(1).max(4000) });
const Verdict = z.object({ sentiment: z.enum(["positive", "neutral", "negative"]), summary: z.string() });

@Controller("/reviews")
export class ReviewsController {
  // A document of Verdict's shape, checked against it before it is returned.
  @Post("/verdict")
  verdict(@Body(Review) body: z.infer<typeof Review>): Promise<z.infer<typeof Verdict>> {
    return Palbase.ai.generate({
      schema: Verdict,
      instructions: "Classify the customer review and summarize it in one sentence.",
      prompt: body.text,
      model: "gpt-6-luna",
    });
  }
}
```

## One-shot answers

| Call | What it answers |
|---|---|
| `ask(prompt, options?)` | The answer as text. |
| `generate({ schema, prompt })` | A document of the schema's shape, checked against it. With `background: true`, the response's id at once; its end is the event `ai.response.completed` (or `ai.response.failed`, see [Event Hooks](https://palbase.studio/docs/backend/hooks)), and `result(id, schema)` reads it. |
| `stream({ prompt })` | The answer as the model writes it: `textStream`, then `text` and `response` at the end. With a `schema`, `partialObjectStream` and `object`. |
| `embed(text)`, `embed(texts)` | A vector per text, in order. `dimensions` asks for a shorter one. |
| `image({ prompt })` | Pictures, waited for. `save(bucket, path)` writes one into the project's storage. |

Each takes `instructions`, `model`, `messages` (the conversation so far, in place of `prompt`), `metadata` (labels of your own, returned with the response) and `signal`. A `model` is a model's name (`"gpt-6-luna"`, below), or none for the project's default. There are no roles: a call names the model it runs on. `images` gives the question up to 4 pictures, each a file of the project's storage (`{ bucket, path }`), an https address (`{ url }`) or its bytes (`{ mediaType, data }`: base64 png, jpeg, webp or gif, up to 5 MiB each and 6 MiB together, kept in the project's storage while the question is answered, then deleted). A tool's pictures reach the model too. `ask` and `generate` read PDFs of the project's storage too: `files: [{ bucket, path, filename? }]`, up to 8, 50 MB each, each page given to the model as its text and as a picture, so a scanned page reads as a typed one does; a file that is not a PDF by its bytes is `415 unsupported_file`, one storage does not have `404 file_not_found`. `userId` takes the call from that person's allowance, as their chat's turns are ([Whose work it is](#whose-work-it-is)): refused at once when their AI is off (`403 user_ai_blocked`) or their allowance is spent (`429 user_ai_limit_reached`, with `retryAfter` until it renews). Once a response has ended, its `usage` says what it cost: `cost_nano_usd`, `usd`, and `cost_final` once nothing more of it can be settled. The question is asked with the secret key, so the model can be shown any file of the project's: check that a file is the user's own before you name it. `tools` and `maxToolCalls` give a one-shot answer the tools below, except a client tool, which only a chat has an app to answer.

### Naming a model

A `model` is a model's name, as a plain string — `"gpt-6-luna"`, `"claude-sonnet-5-5"`, `"gpt-6.1-terra"` — with no provider: the platform finds the one that serves it (your own key's, when the project connected one for it). `Palbase.ai.models()` lists the project's models, each with its `name`, the name to write, and its `display_name`, the name people read; `palbase ai:models` and Studio's **AI › Models & keys** list the same. A name the catalogue does not sell is refused with `unsupported_model`, which names the ones it sells. Left out, the project's default runs.

```ts
import { Palbase } from "palbase/backend";

const { chat } = await Palbase.ai.models();
const picked = chat.find((model) => model.name === "gpt-6.1-terra") ?? chat.find((model) => model.default);
const answer = await Palbase.ai.ask("Summarize this review.", { model: picked?.name });
```

**The catalog is the providers'.** Every hour Palbase reads each provider's own model list and its own price page, and a model is sold at the price the page states — a new model within the hour, a price change from the pass that reads it and checks it (two readings of the page alike, and the open price lists where they carry the model), never a list kept by hand. A model a provider stops listing — or one whose page states no price Palbase can bill it by — is deprecated, not removed: it still runs, and the catalog names the model to use instead. A model is billed in the unit its page prices it in: a live voice by the minute where its page says so, else by the tokens of each of its turns (what it heard, the conversation it read again, what it said — audio and text each at its own price); a text-to-speech model by the character, or by the tokens of the text it read and the audio it made; a picture by the picture or by the megapixel. `GET /ai/v1/models` lists them all, and narrows the list: `modality` (`text`, `embedding`, `image`, `video`, `stt`, `tts`, `voice_live`, `decision`), `vendor`, `status` (`active` — the default —, `deprecated` or `all`), `capability` (`tools`, `vision`, `reasoning`, `structured_output`), `max_input_per_mtok` (a token-priced model's input price at most) and `q` (words in its id or what it is for).

**A request that names no model** runs on your project's default of its kind: the catalog's default the first time the project used one, kept from then on. When a provider releases a newer model of the default's family, new projects start on it; yours stays on the model it ran on until you name another.

**A picker for each place a chat runs.** `GET /ai/models/pickable` lists, before any chat exists, the models a chat may be started with on a target, as a model picker offers them: Palbase's own executor (`?executor=palbase`, the default) and each coding CLI a machine runs (`?executor=acp&harness=claude-code`, `codex`, `gemini-cli` or `antigravity`, [AI on Your Own Machines](https://palbase.studio/docs/backend/ai-machines)). Each model comes by the name the target's `executor.model` takes, its `display_name`, its `description` where the catalogue has one, and `efforts`, the rungs that target runs it at (`executor.effort`): a chat started there with one of them, at one of its rungs or with none, is not refused for its model or its rung. Palbase's executor runs the project's catalogue, its `default` marked, a deprecated model and one no connection of the project serves left out — and `auto` first (Palbase picks the model and its effort for each turn: [A model named auto](#a-model-named-auto)), which is no one's default and lists no rung of its own; a project that puts `auto` in its `member_models` offers it to its members first too. A coding CLI runs on its owner's own account: the catalogue's models of the vendors it runs, whatever the project connected, at the rungs it is started with that the model takes (Codex's `ultra`, above `max`, where Codex or the model's page says the model runs it). On the machine you name (`&machine=<machine id>`) the model its owner keeps selected in the CLI, as they use it in their terminal, is its `default`, and each model says the rung a turn of it that names none runs (`default_effort`): a chat started there naming no model or no effort runs those. Without a machine none is the default, and a chat naming no model runs the CLI's own choice; Codex, on the machine you name, the models its own picker shows there, in its order and at the efforts it lists, once its agent has read them; Antigravity CLI the models `agy models` lists on the machine you name (`&machine=<machine id>`, `Palbase.ai.pickableModels({ executor: "acp", harness: "antigravity", machine })`), in its order, each at the efforts it lists, and `not_listed` while its agent has not listed them there yet — or while no machine is named: a picker that reads every CLI's models at once is answered none for it, never refused. Of every CLI's models, whoever lists them, only the newest of each family is offered, as a CLI's own picker offers its vendor's (`claude-opus-5-5`, not `claude-opus-4-8` or a dated copy). The dearest model comes first. There is no price in it, and it is your server's alone: a member picks for a chat they own from the project's lists (`GET /ai/chats/{id}/models`).

A model Palbase no longer recommends is **deprecated**, never taken away: it stays in the catalogue, marked with the name of the model to use instead (`deprecated: { since, use_instead }`), and a call that names it runs on it as before.

The catalogue is read by every copy of the AI service on its own clock: a change to it, once it is published to the catalogue (a model added, a price changed, one deprecated), reaches every copy within about 30 seconds, so a list of models read from one copy may be up to 30 seconds behind another's. A copy that cannot read the catalogue keeps the last one it read.

**The context window.** A model whose price steps with the prompt — OpenAI's GPT-6 and GPT-6.1 past 272K input tokens, Claude Haiku 5.5 past 100K — has two windows in the catalogue: `context_window`, the largest billed at the standard price, which a turn works in by default; and `max_input_tokens`, the most it reads. A definition's `contextWindow` up to `max_input_tokens` opens the larger one, and a request whose prompt passes the step is billed at the model's long-context price, the whole request (`price.long_context`).

`stream(…).toResponse()` is the stream as a route's answer to a browser, as server-sent events: `data: {"text": "…"}` for each fragment, `event: reset` with `{"offset": n}` when the model went back (keep the first `n` characters), and a last `event: done` with the answer. A failure is `event: error` with its code alone.

```ts
// src/modules/reviews/replies.controller.ts
import { Body, Controller, Palbase, Post, z } from "palbase/backend";

const Draft = z.object({ review: z.string().min(1).max(4000) });

@Controller("/replies")
export class RepliesController {
  // The browser reads the reply as it is written.
  @Post("/draft")
  draft(@Body(Draft) body: z.infer<typeof Draft>): Response {
    return Palbase.ai.stream({ instructions: "Draft a short, polite reply to this review.", prompt: body.review }).toResponse();
  }
}
```

`usage()` lists the project's uses of models and what each cost. Each use carries its labels (`metadata`): the caller's, and for a chat's turn, the chat's labels and the chat. The web searches a turn ran carry the turn's labels, and a chat's voice carries its chat's labels and the chat. `usage({ metadata: { product: "p1" } })` lists only the uses that carry those labels, such as a product's spend or a task's. This works after the chat is deleted too. A machine's minutes belong to its workspace, which serves many turns, so they carry no labels. `connectProvider(provider, key)` sends the project's calls to a provider with the project's own key from then on.

### When the model's provider fails

A call the model's provider does not serve does not have to end the turn: it is down or overloaded (a 5xx), it rate-limits the call (429), it cannot be reached, or it refuses the key (its credential, its permission, its account's credit). Before anything of the answer has streamed, the turn goes on, as gateways such as OpenRouter's and Vercel's do:

1. **On your project's own key, the same model goes on with Palbase's key.** A call your own key (`connectProvider`) could not get served is sent again to the same model with Palbase's key. It is billed on its own line as Palbase's (`connection_owner: platform` in `usage()`) and held to your project's monthly budget and the person's allowance like any call there. It is on unless you turn it off with `palbase_key_fallback: false` in `PUT /ai/settings`: your server's key may turn it off, and only a person of the project's team (signed in, not the server's key) turns it on again. A project kept off Palbase's keys, or one whose month on them cannot hold the whole answer, does not go on: the turn ends as its own key's failure.
2. **Otherwise, the next model of your list.** A list names one to three models, in order: the request's own `fallback_models` (`POST /ai/v1/responses`), else the project's list for the turn's model, else its list for every model (`"*"`). The project's lists are `fallback_models` in `PUT /ai/settings`, for example `{"gpt-6-luna": ["claude-haiku-5-5"], "*": ["gemini-3.8-flash"]}`. Each model must be a text model the catalogue still offers that the project can call, on its own key or Palbase's; otherwise the write is refused with `unsupported_model`. The list is yours: Palbase never picks a model you did not name.
3. **Otherwise, the turn ends** as it always has: the call is retried while the turn runs, then the turn ends `provider_error`, and its response's detail names the provider and its status, such as `the model's provider (openai) kept failing this run's request (server_error, status 503)`. A refused key on a turn with nowhere to go ends `provider_rejected`.

The switch holds for the rest of the turn, its later steps included; the next turn starts again on its own model, and a model a person picks for the turn after a switch is answered on the model they picked. A subagent's calls go on the same way. Only a call the provider never took is switched: one it accepted (its 200) and then failed, or whose answer had started streaming, is retried as before. A request the provider refused as such (a 400, a prompt past the model's window) is never switched. A target the turn's money, the person's allowance or the project's month on Palbase's keys cannot hold is skipped, never waited on; one Palbase's relay refuses after the turn went on to it sends the turn back to where it was (`by: reverted`), and the turn ends as the failure it came from.

Whoever watches the turn is told. The chat's stream sends `model.switched` with `from_model` and `to_model`; `from_owner` and `to_owner`, whose key (`project` or `platform`); `from_provider`; `reason`, one of `provider_unavailable`, `rate_limited`, `provider_unreached` or `key_refused`; the provider's `status`; and `by`, which is `palbase_key`, `fallback_models` or `reverted`. `usage()` lists each call under the model and key that served it.

The project's settings say it, from your backend, the CLI (`palbase ai:settings:set --palbase-key-fallback on|off --fallback-models '<json>'`, `none` to empty the lists) or Studio (**AI › Models & keys › Model routing**); one answer may name its own list in place of the project's:

```ts
import { Palbase } from "palbase/backend";

// Palbase's key when your own fails, then these models, in order.
await Palbase.ai.settings.put({
  palbaseKeyFallback: true,
  fallbackModels: { "gpt-6-luna": ["claude-haiku-5-5"], "*": ["gemini-3.8-flash"] },
});

// This answer's own list (1 to 3 models), not beside model "auto".
const notes = await Palbase.ai.ask("Summarize the release notes in three lines.", {
  model: "gpt-6-luna",
  fallbackModels: ["claude-haiku-5-5", "gemini-3.8-flash"],
});
```

### A model named auto

Name `auto` as the model — on `POST /ai/v1/responses`, on a chat, in an agent's definition or a subagent's — and each turn is given its model and its effort as it begins. A small decision model is asked how demanding the turn is and, after a turn auto chose for, whether its task changed; your project's rules then choose among its models:

- **The models it chooses among** are the catalogue's active text models your project can call — on its own key or Palbase's — that call tools, the newest of each family, whose window holds the turn's history. `auto_allow` in `PUT /ai/settings` narrows them to the models you name (older ones of a family too), and `auto_deny` takes models out; both name active text models, and a model the project cannot call is refused in `auto_allow` with `unsupported_model`. A deprecated model is never chosen.
- **How it leans** is `auto_leaning`: `cost` takes the cheapest third of those models by price unless the turn is hard, `balanced` (the default) the third its demand reads, `quality` the dearest third unless the turn is trivial. The effort follows the demand (`low`, `medium`, `high`), one rung up when the work is failing, and is a rung the model takes (none for a model that lists none). A request's own `effort` wins.
- **The choice holds for the whole turn**, every tool call and step of it. The next turn keeps the model while the task is the same, and changes it when the task changed or the turn before was failing — it failed, or its tool calls failed twice, or twice with the same answer — one third up then. A cheaper model is not taken when the turn, its history read without the provider's cache, would cost more on it than on the model the cache holds. Reasoning one model wrote is never sent to another.
- **A person's allowance** is a threshold: a step it lets through is answered whole. So a turn whose payer has less left than the chosen model's first step would take is given the dearest model that allowance holds.
- **The decision never fails a turn.** One that does not come within three seconds, or comes as no answer, leaves the turn on the project's own default model (`by: default`). It is billed to the turn as a `decision` use, and counted in its cost and the person's allowance.
- **When the chosen model's provider fails**, the turn goes on as any turn does: the same model on Palbase's key first, then the next model of the order auto chose in (`by: auto` in `model.switched`). `fallback_models` is not taken beside `auto` (400).
- **A subagent** that names `auto` is given a choice of its own; one that names no model runs on its parent's.
- **An app's direct call** (`POST /ai/client/ask`) names its model, or none for the project's default: `auto` there is refused (`400 unsupported_model`).

What was chosen is told: the chat's stream sends `model.chosen` with `model`, `effort`, `tier` (0 the cheapest third, 2 the dearest), `reason` (`demand`, `same_task`, `task_changed`, `failing`, `cache_warm`, `allowance`, `decision_unavailable`, `decision_unreadable`), `by`, `leaning` and `decision_model`; the answer (`GET /ai/responses/{id}`) carries `auto` with the same and a sentence (`words`); and the turn's use in `usage()` names the model, its `effort` and its `reason`, beside the decision's own use.

The settings are `autoLeaning`, `autoAllow`, `autoDeny` and `autoShadow` in `Palbase.ai.settings.put`, `--auto-leaning cost|balanced|quality`, `--auto-allow <models>|none`, `--auto-deny <models>|none` and `--auto-shadow on|off` in `palbase ai:settings:set`, and the Auto group of Studio's **Model routing**:

```ts
import { Palbase } from "palbase/backend";

await Palbase.ai.settings.put({ autoLeaning: "quality", autoAllow: ["gpt-6-luna", "claude-sonnet-5-5"], autoDeny: null, autoShadow: true });
const { autoLeaning, autoAllow, autoShadow } = await Palbase.ai.settings.get();
```

A model picker offers `auto` first, never as the default: `Palbase.ai.pickableModels()` (Palbase's own executor) lists it before the models, `default: false`, and a member's list of a chat's models (`GET /ai/chats/{id}/models`, `pb.ai.chats.models(chatId)` in an app) does where the project's member models name `auto`.

`auto_shadow: true` writes, beside each turn that names its model, what auto would have chosen for it — the answer's `auto` with `shadow: true` — without the turn waiting on it. Its decision is the project's, in no turn's cost and no person's allowance.

What those answers come to is summed for the last days you ask (1 to 90, 30 when none is said): `GET /ai/auto/shadow?days=30`, `Palbase.ai.settings.shadow({ days: 30 })`, `palbase ai:shadow --days 30`, and Studio's **Model routing**, under the shadow. It counts the named turns auto was asked beside that began in the period and have ended; what their own calls cost on the models they named (`cost_nano_usd`); what the same calls would have cost on auto's choices (`auto_cost_nano_usd`); what asking auto cost (`decisions_cost_nano_usd`); and the models auto would have chosen (`choices`) and the ones named (`named`), most turns first. The cost on auto's choices is an estimate: the same prompt, cache reads and answer at the catalogue's price now. A cache write is priced as auto's model's provider would bill it: on Anthropic's models the engine keeps a turn's instructions and conversation head for an hour, so a write is priced at the hour's rate as the turn's own call kept it, or — a call whose provider never says its hour's writes (OpenAI's, Gemini's) — as the engine would write a turn's head there; on other providers every write is the five-minute one. A call the turn makes aside its steps on a model of its own — its advisor's, its goal's judge — counts as it ran on both sides. How many steps auto's model would have taken is not known — no turn ran on it. A turn's subagents are in neither cost, and a turn either cost cannot price is counted in `turns` and `unpriced_turns` and left out of both.

Beside cost, it says how the turns went as they ran, none of a subagent's counted. `completed_turns` are those that ended completed, and `completed_turn_steps` the model calls of their own those took to their answer (divided by `completed_turns`, a completed turn's on average; an advisor's or a judge's call is no step). `chats` are the chats whose turns all ran on one model the turns named, the last of them begun in the period and ended, each as it stood at the period's end — a chat whose turns ran on more than one model is none's; `done_chats` are those whose last turn completed, and `turns_to_done` the turns they took, each from the chat's first (divided by `done_chats`, the turns a task took to be done, on average). A chat is the task here: nothing marks a person's task done but that they wrote no more. `tool_calls` are the turns' own tool calls, and `tool_errors` those the model was answered its request was wrong for — a Palbase tool's answer `invalid_arguments`, `unknown_tool`, `not_found`, `refused`, `bad_path` or `too_large`. A tool that could not serve (`unavailable`, `failed`, `read_failed`, `write_failed`, `no_artifact_store`), an app's own tool's error, a canceled call, one closed by the turn's end and one whose outcome is uncertain are not the model's, and none. Each model in `named` carries the same for its turns. `auto` is the project's turns that ran on auto in the period, measured the same way (its `chats` those whose turns all ran on auto), with what their calls cost as they ran (`cost_nano_usd`) and what asking auto's decision model cost for them (`decisions_cost_nano_usd`: each turn's own question and its pair's planner's). And `best_single` is the model auto is set against: of the named models the catalogue prices that were seen on 20 turns of their own, the one whose turns went best. First the most of its turns completed, on the lower bound of the share's 95% confidence interval (Wilson), so a share of few turns does not win on luck: 20 of 20 is not ahead of 480 of 500; then the fewest tool errors a tool call, on the share's upper bound; then the fewest turns to a done chat, and the fewest steps to a completed turn's answer; then the one the turns would cost least on. It comes with what the turns' calls would have cost on it (`cost_nano_usd`, an estimate made as `auto_cost_nano_usd` is). Every cost of the summary is of the same turns: one that auto's choice or a model that could be the best single one cannot price is in `unpriced_turns` and in none. `best_single` is `null` where no named model is one: none the catalogue prices was seen on 20 turns of its own. It reads better than it is, twice over. A model is seen only on the turns it ran, so one that ran easier work looks better on every figure than one that ran harder work: read it beside `named`. And it is chosen on the same turns it is scored on, so the best of several reads luckier than it would on new turns; the confidence bound and the 20 turns keep a fluke from winning, and do not make the comparison a controlled one.

```ts
import { Palbase } from "palbase/backend";

const s = await Palbase.ai.settings.shadow({ days: 30 });
console.log(s.turns, s.costNanoUsd, s.autoCostNanoUsd, s.choices[0]?.model);
```

### A pair: a planner and an executor

A pair is two models your project names once, under a name of its own: a **planner**, which reads the task and writes the plan, and an **executor**, which does the work — calls the tools, writes the files, runs the commands. The name works like a model's wherever one is written: an agent's `model`, a chat's, the members' models (`member_models`), and `POST /ai/v1/responses`. An app that names it takes a changed pair from its next turn, with no update, and a member's list holds it as one name.

```ts
import { Palbase } from "palbase/backend";

await Palbase.ai.pairs.set("builder", { planner: "claude-opus-6", executor: "gpt-6-luna" });
const pairs = await Palbase.ai.pairs.list(); // [{ name: "builder", planner, executor, crossProvider: true }]
await Palbase.ai.agents.saveDraft("coder", { instructions: "Build what is asked.", model: "builder" });
```

How a turn of a pair goes:

- **The task's start.** Before the executor's first step the planner reads the task — the agent's instructions, the conversation before and the message — and the workspace with its read tools, and writes the plan; the executor reads it after the person's message. A small request is not planned, and neither is a turn that goes on with the task the turn before had: the same small decision model `auto` asks says how demanding the turn is and whether its task changed.
- **The turn comes back to the planner** — a *return* — when the same check (a command and its very arguments that exits other than 0 or runs out of time; a call refused is none) fails twice in a row — its plan written again is in that command's answer, as its `palbase_planner`, which the turn's tool calls show too —, when the executor says the plan does not fit (it calls `palbase.planner.ask` with why), when a person's message changes the task, and once, before a big piece of work — one that wrote a file (the file tool, the text editor, a commit, a command that writes, moves, deletes, installs or edits in place) or made more than ten tool calls — is called done: the planner reads it, and what it finds left goes back to the executor, which goes on in the same turn.
- **Three returns a turn at most.** A fourth stops the turn: a person's turn — their message in a chat — has the executor tell them what was tried and ask how to go on, calling no tool; a turn your server started (`POST /ai/v1/responses`, a message of the server's, a goal's turns) ends `failed` with `planner_returns_exhausted`, saying what was tried.
- **A planner that cannot be asked** — its provider down, the turn's money spent — leaves the executor going on alone, and the stream says so. It takes nothing from the three.
- **The plan does not wait for anyone's approval.**
- **A subagent** an agent's definition names by a pair runs its executor: the plan is the turn's.
- **Only in Palbase's cloud.** A chat on a person's machine — Palbase's executor there, or a coding CLI — is refused a pair as it is named, as the chat moves there and as a turn starts (`422 pair_needs_cloud`). An app's direct call (`POST /ai/client/ask`) and the gateway's stateless text calls name a model, not a pair.

Either model may be `auto` — `planner: "auto"`, `executor: "auto"`, or both: auto chooses the executor of each turn by its demand, as it chooses any turn of `auto`'s, and the planner as it would the most demanding turn — under your project's leaning and lists (`auto_leaning`, `auto_allow`, `auto_deny`), among the models it can call and its payer's allowance can hold. The `planner` part's look names the model it read with.

Two models of two providers are said so (`cross_provider: true`): the whole conversation then goes to both, and every return sends it to the planner again. A pair with `auto` in it is not said to be of two providers (`cross_provider: false`): auto chooses among your models of every provider, so its conversation may go to two. A chat's stream says who works: a `planner` part with `working: planner` while it reads and `working: executor` after it, its `status` (`planned`, `not_done`, `done`, `unreachable`, `exhausted`) and the `plan` it wrote. A turn's cost says each role's part: `planner` (its looks, and the decisions whether the task was small) and `executor` (the rest) in `chats.turnCost(chatId, responseId)` and `GET /ai/chats/{id}/turns/{response_id}/cost`.

A pair's name is lowercase letters, digits, `-` and `_`, never a model's name nor `auto`; its two models are active text models your project can call, or `auto`, not one model twice (`auto` in both is two choices of auto's); a project names sixteen pairs at most. A pair the members pick among their models is changed by an owner or an admin signed in as themselves, never with a key (`403 person_required`). A pair an agent (any of its versions, its advisor, a subagent), a chat or the members' models still name is not deleted (`409 pair_in_use`, naming them). The pairs are `GET`, `PUT` and `DELETE /ai/model-pairs/{name}`, `Palbase.ai.pairs`, `palbase ai:pairs:list`, `ai:pairs:set <name> --planner <model|auto> --executor <model|auto>` and `ai:pairs:remove <name>`, and Studio's **Models & keys › Pairs**.

## Decisions

A decision model answers typed questions about an input with probabilities, and writes no text: how likely a statement is true of it (`yes`), which of some options fits it (`choose`), and where it falls on ordered levels (`score`). Three are in the catalogue — TypeSafe's Jev (`jev-latest`, the default), Gemini's `gemini-decision-1` and OpenAI's decision model (`gpt-6-luna-decisions`, which OpenAI calls `gpt-6-luna`) — and `POST /ai/decisions`, with the secret key, asks any of them and answers in one shape, whichever answered:

```json
{
  "input": "My invoice charged me twice, fix it today!",
  "questions": {
    "is_complaint": { "yes": "The customer is complaining." },
    "topic": { "choose": ["billing", "shipping", "other"] },
    "urgency": { "score": ["low", "medium", { "label": "high", "description": "needs an answer today" }] }
  }
}
```

```json
{
  "model": "jev-latest",
  "answers": {
    "is_complaint": { "kind": "yes", "probability": 0.94, "confidence": 0.94 },
    "topic": { "kind": "choose", "choice": "billing", "probabilities": { "billing": 0.9, "shipping": 0.04, "other": 0.06 }, "confidence": 0.9 },
    "urgency": { "kind": "score", "score": 1.8, "level": "high", "probabilities": { "low": 0.05, "medium": 0.1, "high": 0.85 }, "confidence": 0.85 }
  },
  "usage": { "model": "jev-latest", "input_tokens": 118, "cost_usd": 0.000005 }
}
```

- **The input** is text, or any JSON value (asked as its compact JSON), up to 256 KB. **The questions** are 1 to 100, by name (letters, digits, `_`, `.`, `-`). An option and a level is a string or `{ "value" | "label", "description" }`, and `choose` takes a map of value to description too; a question takes `instructions` of its own beside its options. A `choose` has 2 to 255 options, a `score` 2 to 255 levels, lowest first (OpenAI's model rates at most 10).
- **The answer** is each question's, by its name: a `yes` its `probability`; a `choose` its `choice` and every option's probability; a `score` its weighted `score` (0 is the lowest level), its likeliest `level` and every level's probability. `confidence` is the likeliest outcome's probability. A question the model declined reads `{ "kind": "refused" }`.
- **Which model.** Left out, or `"auto"`, the project's default decision model is asked (`decision_model` in `PUT /ai/settings`; none: the catalogue's, Jev); when its provider does not answer — it cannot be reached, it is overloaded, its key is refused — the next one the project can reach is, cheapest first — one on the project's own key though Palbase's keys serve it no more this month — and `model` says which answered. A model the call names is asked alone (`503 provider_unavailable` when it does not answer). A request a provider refuses is `400 decision_refused`, and is not asked of another.
- **What it costs.** Decision models bill their input tokens alone (an answer whose provider counted none is billed at an estimate, marked `estimated`): `GET /ai/models` lists them under `decisions`, each with its price per million input tokens ($0.042 for Jev, $0.10 for the others). A call is one use, `kind: "decision"` in `GET /ai/usage`, counted in the month, the budget and the free dollar as every call on Palbase's models is (on the project's own key for its provider, its provider bills it), and in the person's allowance when an app's person made it.

## What it costs

The models answer with Palbase's own provider keys, unless the project connected a key of its own for the model's provider (`connectProvider`, or Studio's **AI › Models & keys**). A call under the project's own key is billed to it by the provider, and Palbase charges nothing for it.

Kimi K3.1 Pro (`kimi:kimi-k3.1-pro`, Moonshot AI) is answered only when a project names it: it is never the default. Moonshot's terms let it use what it is sent to improve its services: always on Palbase's key, and on a project's own key unless the project has agreed otherwise with Moonshot in writing. It always thinks, at `low`, `high` or `max` (`max` when none is named), and it reads pictures.

- **Each month brings $1.00 of Palbase's models free**, to each project: one dollar its environments spend together, whatever its plan ([Billing](https://palbase.studio/docs/getting-started/billing)). `GET /ai/spend` says what is left of it to the environment called: what its other environments have not spent.
- **Past it**, an environment of a project on Pay as you go pays at the provider's price and 10%, charged to the payment account that pays for its organization. One of a project on Free, whose payment account holds it (a charge unpaid, a payment disputed), or at its monthly limit is refused (`402 ai_payment_required`) until the month ends (UTC), or until the project is on Pay as you go and its account paid: it is served again within a minute, and a voice session at once (below).
- **A monthly budget.** An owner or an admin of the organization may set the most a project spends on Palbase's models in a month, in Studio's **AI › Settings** or with the CLI. Past it, calls to them are refused (`402 ai_budget_reached`) until the month ends or the budget is raised, and the organization's owners are emailed, once a month and budget. The project's key and its environment tokens cannot set it: what spends the money does not raise its own limit.
- A Free project's dollar and a budget hold as each use ends: a response is admitted with what the project has left, and one that would cost more, or is still running when it is reached, stops there with the error `ai_limit_reached` (a project with less than a cent left is at its limit: `402`). Responses running at once may each spend what was left, so the month may pass the limit by a little.
- **Pay as you go.** A paying project's responses — all its environments' together — are held, the same way, to what its payment account may still owe before it is charged — twice its threshold, less what it owes now; no more than the project's monthly limit still allows — and what is left of its free dollar. When less than a cent is left, calls are `402 ai_payment_required` until the account's charge is paid, which happens at once from its card.
- **Voice.** A voice session's model runs for as long as the session is open: an environment of a project on Free opens one on Palbase's models no more (`402 ai_payment_required`), one of a project on Pay as you go needs a dollar left of its budget and of what its account may still owe for each voice open, and an open one is closed (`ai_limit_reached`) when the project's free dollar, the environment's budget or that runs out. A voice session reads the project's plan as it opens, never a word kept from more than two seconds before: one opened right after the project moved to Pay as you go opens, and one opened right after it moved back to Free is refused. On the project's own OpenAI key it runs regardless.
- **Missing prices.** Run `palbase ai:usage --kind voice --json` to inspect voice sessions. In `GET /ai/usage`, `voice_seconds` records the duration when available. When `unpriced` is true, at least one rate is missing. A positive `cost_nano_usd` is the known subtotal. Zero in that case means the cost is unknown. A priced use can have a genuine zero cost.
- **A call stopped before finishing** (a turn stopped, a stream cancelled): when a provider does not report final token counts for an interrupted call, reasoning output is estimated conservatively and marked `estimated` (Studio: **Estimate**).
- **Each piece of AI work is billed once.** If a call is retried automatically after a transient failure, you are not double-billed for the repeat; spend, budgets, `/ai/usage`, and turn cost reflect a single call ([Billing](https://palbase.studio/docs/getting-started/billing#what-is-charged)). A turn you stop manually is billed for what it used before stopping.

- **A turn that ends in Palbase's own fault is asked once more, and if it ends so again it is not billed.** When a turn on Palbase's machines ends `machine_restarted`, `no_machine_available`, `database_unavailable`, `database_connection_lost`, `machine_not_reserved` or `machine_out_of_service`, or `internal_error` from a failure in Palbase's own running of the turn that nobody classed (when in doubt, the cause may be Palbase's, and you are not billed for it), Palbase runs it once more by itself. A turn that fails on its own work — a tool that failed, a model's output that was refused, what your request asked for — is billed, whatever code it reads. If the second try ends the same way, the turn is covered: what it spent is not billed to your project, not counted against its monthly budget or free dollar, and not taken from the allowance of the person whose turn it was. `GET /ai/usage` lists its uses with `covered: true` and `billing_note: "Palbase covered"`, beside the cost the provider charged; `chats.turnCost` keeps reading what the provider charged, billed or not. A project is covered at most 20 times, and 50 dollars, an hour: a turn Palbase's fault ends after that is billed as any other. Only the calls that began before the turn was covered are covered with it, and a call is covered whole or billed whole; a call that begins after is billed, however soon. The 50 dollars counts every meter the covering takes (model tokens, searches, voice seconds...) at the same fallback rates the person's allowance uses. A turn that ended in a cause nobody classed (its last attempt lost, no reason recorded) is covered only when no attempt of the turn executed a tool call or touched a workspace or a machine: a pure model turn cannot be steered into a lost attempt, so losing it is Palbase's. A turn that touched a tool or a machine anywhere, or whose earlier attempt (the retry's included) failed in a tool or in a machine departure a command could cause, is billed, whatever else its end reads — typed classes included (a model that took its machine away can make the next attempt find no machine free); only Palbase's own drain close and its own database's failures are beyond it. Coverage comes only from typed classes (a lease that expired, no machine free, a reservation that failed, its own close), never from words in an error's text. A cause nobody classed on a turn that touched a tool or a machine is billed and counted in the operators' alarm, so the cause is found and typed; a turn that is covered is retried once first. The 50 dollars an hour counts what the hour already covered and the turn's own cost. The cap is per project; the operators' alarm on every covered ending, which fires on the volume across projects, is what watches for more. Opening more projects buys no more covered turns, because every cause a model or a prompt can drive is billed before the cap is reached; the causes left cannot be produced by one, and the alarm watches their volume. A cut is Palbase's only when Palbase itself closes the machine's connection: when a rollout of Palbase's own engine runs out of its drain time, it closes the leases it still holds and says why, and the turn that cut is asked once more, and covered if it ends so again. Palbase never takes a host away while a machine on it is working: a host being drained, rolled or scaled in lets its working containers finish and is removed only when none is left, so no such cut exists to cover. (A container that outgrows its disk, or whose limits cannot be read back after a restart, is removed by the host: that is the machine's own doing and is billed.) The loss of the host a machine runs on (the host crashes, or Azure takes it) is billed, because nothing Palbase records tells it from a machine the model took away; the turn is asked once more by itself first, on another machine. What a machine or its runner says of itself decides nothing. A turn whose machine goes while a command or tool is at work, or whose engine's connection, process or heartbeat is cut by anything but Palbase's own close, is billed and ends `tool_failed`, never covered: a command can take its own sandbox away, and nothing tells that from a killed process. A turn that was waiting on something when it ended is billed unless a class names Palbase's fault. A turn is asked once more once in its life: if it was retried and, hours later, is cut again by Palbase's fault, it ends covered at once. What a covered turn spent is not counted against a goal's budget or a turn's cost limit either, so a goal near its end goes on. A workspace machine's hours are billed as they always were: they are metered by how long the workspace is up, across all its turns, not by turn, so no turn's cover can carve them out. A turn that ends `provider_error` (the provider's own fault, including a stream it left silent), a model call that timed out (a deadline or a read that timed out) is billed too, on any turn: how long a generation runs is your prompt's doing, and the tokens produced until the cut were spent. A model call cut by a connection reset or an end of stream, which no prompt can cause, is Palbase's. or any turn on a machine of your project's own, is billed as it always was.

`GET /ai/spend` says the month's spend at what it is billed, what is left of a Free project's dollar, the budget, and whether Palbase's models serve the project now (and if not, why). Studio shows the same on **AI › Models & keys**.

**A member never reads an amount of money.** The refusals above, as a chat message keeps them (its `error`) and as a voice or a member is told them, are told in words with no figure: which limit it is and what serves the project again, never the budget, what was spent or what is left. So is a turn a cost limit stopped (`run_cost_ceiling_exhausted`), a goal its budget stopped (`budget_spent`), and what a voice says of either. The figures are the project's server's: `GET /ai/spend`, a person's allowance, a turn's cost and a goal read with the project's key.

### Whose work it is

Each piece of AI work in a project is one person's, or the project's alone — what decides whose spend it is.

- **A turn is the work of the member who wrote the message that opens it**, with their own session. Another member who answers an approval or writes into the turn while it works does not make it theirs. A turn the project's server starts is the project's alone: its own message, a message it writes as a member (`as`), a goal, a trigger, an automation. A voice is the work of the member who started it; one the server starts is the project's. A template call is its user's, unless your server made it.
- **What counts.** What Palbase bills in the person's work, on Palbase's models and on the project's own provider key alike. A person's own Mac answering with their own CLI subscription costs the project nothing, so nothing of it is counted. A workspace's machine time belongs to no person.
- **Blocked, or a limit of 0, means AI is off for that person** (`PUT /ai/users/{user_id}/quota`: `blocked`, or `max_usd_day` / `max_usd_month` set to 0). Their messages, their messages to a subagent, the voices they start and their template calls are refused with `403 user_ai_blocked` ("AI is off for you in this project"), and so is a message of theirs written before and not yet given to the agent. A message the project's server writes as them is not their work, and goes. A template call your server makes for a user is refused when the user's own limits block them or set 0 (it would count on their counters); the project's default for its people does not apply to your server's calls.
- **When a person's allowance runs out, their work waits; it is not lost.** A turn is checked before each step it asks of a model: a step already answering is never cut, and the next one, when the person has spent their day's or month's limit (UTC) — or the project blocked them or set their limit to 0 while the turn worked — waits instead (`waiting`, reason `limit_reached`). It goes on by itself from where it stopped when the window renews, when the project raises the limit or unblocks them (`PUT /ai/users/{user_id}/quota`, or the project's default for its people), or when another member who has room writes into the chat: the turn then goes on with their message, paid from their allowance from that moment, and what the first person spent stays theirs. A member with no room left writes into it all the same; the message goes with the turn when it goes on, still on the first person's allowance. A message the project's server writes, as a member or not, changes nothing. A waiting turn holds none of the project's places for turns at work, and goes on only when one is free and its payer is under their turns at once. After 35 days of waiting, or when the account of the person it waits for is deleted, the turn ends — its subagents with it — with the error `limit_reached`; what it did is kept.
- **A person's turns at once and the live ones.** One person has at most `user_turns_at_once` turns at work in a project (default 2, `PUT /ai/settings`; raising it is a person's, an owner or an admin signed in): a turn that waits on their allowance still counts as theirs, so a person at the limit cannot pile up more. Their next message is refused `429 too_many_turns`. A turn on the person's own machine (a [machine they connected](https://palbase.studio/docs/backend/ai-machines), run by their coding CLI on their own subscription) is not counted: its model is their subscription's, and it is held instead to how many turns that machine takes at once (`palbase-agent enroll --capacity`), its queued turns included — one more is refused `429 too_many_turns` too. What such a turn asks of Palbase itself, a `web.search` for one, is still the project's, and held to the person's allowance. A turn on another person's machine, or on one of the project's own, is counted. A voice is held to the same allowance: it is not opened for a person who has no room (`429 ai_limit_reached`) and a live one closes with `ai_limit_reached` as their room runs out. Web search follows the payer too: with no room the search is refused (the model is told so), and the turn waits at its next step. A template call is held to the allowance as well: it counts what the person's chats and voices spent, holds its share while it runs, and past the limit is answered `429 user_ai_limit_reached` at once; it never waits.
- **The member is told at 80%, and reads only a percentage.** When a day's or a month's spend reaches 80% of the person's limit they are told once for that window: on their own live channel `ai:sessions:<their id>` (event `allowance.warning.v1`) and in the project's event `ai.allowance.warning`, both with the window (`day` or `month`), the percent spent and when it renews, and never a dollar figure. A member reads their own allowance at `GET /ai/allowance` (`day_percent`, `month_percent`, `day_renews_at`, `month_renews_at`, `working`, `renews_at`). Your server reads a person's in dollars at `GET /ai/users/{user_id}/allowance`, and every person's spend split by templates, their apps' direct calls (`direct_usd`), chats and voice at `GET /ai/people/spend?period=day|month`.
- **Deleting a chat does not lower what a person spent**: the cost stays on the project's usage. When a person's account is deleted, their limits and counters go; their cost stays, named for no one; a session of theirs that has not expired yet starts nothing more, and a template call your server makes for them is refused (`403 user_ai_blocked`).

## Tools

An agent is given tools from five sources:

| Source | Made with | Runs |
|---|---|---|
| Your backend | `Palbase.ai.tool({ name, description, input, run })` | On your machine, when the agent calls it. |
| The app | `Palbase.ai.clientTool({ name, description, input })` | In the app the chat is open in. The turn waits for the answer, which reaches the chat through your gateway. |
| An HTTPS tool | `Palbase.ai.endpoints.put(name, { kind: "https", url, … })`, then `{ source: "https", name }` | At that address: a signed `POST`. It is told nothing of the chat's workspace unless the endpoint is put with `"workspace": true`, for a tool of your own ([Workspaces](https://palbase.studio/docs/backend/workspaces)). |
| An MCP server | `Palbase.ai.endpoints.put(name, { kind: "mcp", url })`, then `{ source: "mcp", name, only? }` | At that address, over streamable HTTP. It is told nothing of a chat or its workspace unless the endpoint is put with `"workspace": true`, for a server of your own ([Workspaces](https://palbase.studio/docs/backend/workspaces)). |
| The platform | `{ source: "platform", name }`: `web.search`, `web.fetch`, `workspace.fetch_archive` | On the platform. `web.search` searches the web, `web.fetch` reads a page of it, `workspace.fetch_archive` downloads an archive from a URL and unpacks it into the chat's workspace (a workspace chat has it already). They belong to the agent; its subagents use the agent's. A harness on a machine (Claude Code, Codex) is given `web.search` and `web.fetch` too, as `palbase_web_search` and `palbase_web_fetch`, run on the platform ([machines](https://palbase.studio/docs/backend/ai-machines)). |

A tool answers within 110 seconds; past that the agent is told it did not answer. A tool whose work takes longer (a review that takes minutes) answers `{ deferred: true, expires_in_seconds? }` at once, and the call waits. Your server gives the answer later with `chats.answer(chatId, callId, output)` (`POST /ai/chats/{id}/tool-outputs/{callId}` with the secret key), within the time the tool named: a minute to a day, an hour by default. A call nobody answers by then is told to the agent as unanswered. A tool that wrote the chat's workspace names the tree its writes left with the answer, `{ workspaceTree }` (`workspace_tree`), as an answer given at once does, so the agent's next command sees what it wrote. No member answers such a call. The tool is told the call's `callId` and the chat in its context.

A chat that works in a workspace gives its agent the workspace's own tools as well:

| Tool | Does |
|---|---|
| `palbase.workspace.file`, `str_replace_based_edit_tool` | Read, write and edit a file. |
| `palbase.workspace.glob`, `palbase.workspace.grep` | Find files by name, and lines by pattern. |
| `palbase.workspace.shell`, `palbase.workspace.background_status`, `palbase.workspace.background_kill` | Run a command — it reaches the internet over HTTP, HTTPS, SSH and git (a package install, a clone, Palbase's own docs), never a private address or a mail server — keep one running in the background, read it and stop it. |
| `palbase.workspace.view_image` | Look at a picture in the workspace: a page of a PDF it rendered (`pdftoppm`), a chart it drew, a photo sent as a file. The workspace also has `pdftotext`, `tesseract` (Turkish and English), `openpyxl`, `xlrd`, `python-docx`, `catdoc` and `antiword` for reading files. |
| `palbase.workspace.fetch_archive` | Download an archive from a URL and unpack it into the workspace. |
| `palbase.workspace.commit` | Commit, as the member the turn is for. Palbase pushes nowhere: an agent that is to push does it from the shell, with credentials you give it. |
| `palbase.artifact.publish`, `palbase.artifact.open`, `palbase.artifact.read`, `palbase.artifact.list` | Publish a file as the turn's output, and read the ones published. |
| `palbase.agent.spawn`, `palbase.agent.status`, `palbase.agent.send`, `palbase.agent.stop` | Hand work to a subagent, follow it, message it and stop it. |
| `palbase.advisor.ask` | Ask the agent's [advisor](#the-advisor), when it has one. |

The table a backend tool reads:

```ts
// src/db/public.ts
import { defineSchema, defineTable, ownedByUser, policy, text, uuid } from "palbase/backend";

export const orders = defineTable("orders", {
  columns: {
    id: uuid().primaryKey().defaultRandom(),
    owner: ownedByUser(),
    status: text(),
  },
  // A customer reads their own orders, and no one else's.
  policies: (p) => [policy("orders_own").for("select").to("authenticated").using(p.col("owner").eq(p.auth.uid()))],
});

export default defineSchema("public", { tables: [orders] });
```

```ts
// src/modules/support/support.tools.ts
import { Database, Palbase, z } from "palbase/backend";
import { ToolError } from "palbase/ai";

// Run on this machine when the agent calls it, its input checked against the schema first.
export const lookupOrder = Palbase.ai.tool({
  name: "lookup_order",
  description: "Tells an order's status by its id.",
  input: z.object({ orderId: z.string().uuid() }),
  run: async ({ orderId }) => {
    // As the chat's member: the orders policy decides what is found.
    const order = await Database.public.orders.findUnique({ where: { id: orderId } });
    if (!order) throw new ToolError(`No order ${orderId} of this customer.`);
    return { orderId, status: order.status };
  },
});

// Every call waits for a person's yes before it runs.
export const refundOrder = Palbase.ai.tool({
  name: "refund_order",
  description: "Refunds an order. A person approves each call.",
  input: z.object({ orderId: z.string().uuid() }),
  approval: true,
  run: ({ orderId }) => `Refund started for ${orderId}.`,
});

// The app answers it: the customer picks a city on their screen.
export const pickCity = Palbase.ai.clientTool({
  name: "pick_city",
  description: "Has the customer pick a city in the app, and answers the city's name.",
  input: z.object({ reason: z.string() }),
});
```

A tool is made once, at a module's top level: the framework serves every tool its process declared, and the platform calls the machine for one by its name. Its `run` is given the input and a context: `chatId`, `agent`, `callId` (the same for every attempt at one call), the chat's `metadata`, `signal`, and `user`.

- **Whose rights.** A chat that has only ever had one member is theirs: the tool runs in a transaction as that member, and `ctx.user` is them. In a chat that has had several members, a tool runs for no member and `ctx.user` is `null`, so no member has the agent act with another's rights. Reach past the caller's rights only by saying so (`Database.$asService()`).
- **What it answers.** A string, an object (said to the agent as JSON), pictures (`{ mediaType, bytes }`) or a list of them, 4 MiB at most in all.
- **When it fails.** A `ToolError`'s message is what the agent and the chat's members are told. Anything else thrown is told as "The tool failed", and the error is in the app's log.
- **`approval: true`.** Every call waits for a person's yes: the member whose message began the turn, or the server.
- **How long a call waits for a person.** Thirty minutes: for the yes of an approval, and for the app's answer to a client tool. The call's tool part says until when (`expires_at`). `expiresInSeconds` on `Palbase.ai.tool` (with `approval: true`), on `Palbase.ai.clientTool`, or on an `https` or `mcp` tool in the agent's `tools`, says another time: `60` to `86400`, a minute to a day. In an agent's or a chat's definition written as JSON, the tool's field is `expires_in_seconds`. Once the time is up nothing runs, the agent is told that nobody answered in time, and the turn goes on. The part of an approval reads `expired`, then `canceled`; a client tool's reads `completed`, with `is_error`. A yes given after that is refused (`404 not_found`).
- **`requires`.** Only a person who holds a permission of the project's Access is given the tool: [What a tool or a skill requires](#what-a-tool-or-a-skill-requires).

An HTTPS tool is any server's route. The platform calls it with `POST {tool, call_id, input, context}`, signed with the endpoint's secret in `Palbase-Signature`, and it answers `{ output, is_error }`. An endpoint put with `"workspace": true`, a tool of your own, is told the chat's workspace: in a chat that works in one, `context.workspace` names the tree the agent last wrote, and a tool that writes the workspace answers `workspace_tree` so the agent's next command sees it. Any other is told the turn's `chat_id` and nothing of the workspace ([Workspaces](https://palbase.studio/docs/backend/workspaces)). `endpoints.put` answers that secret once (`signing_secret`), and putting the endpoint again makes a new one. Keep it in the project's [secrets](https://palbase.studio/docs/backend/secrets):

```ts
// src/modules/rates/rates.controller.ts
import { Controller, Post, Req } from "palbase/backend";
import { verifySignature, WebhookSignatureError } from "palbase/server";

// put once: Palbase.ai.endpoints.put("convert", { kind: "https", url: "https://<ref>.app.palbase.studio/tools/convert", description, parameters })
@Controller("/tools", { auth: false })
export class RatesController {
  @Post("/convert")
  async convert(@Req() req: Request): Promise<Response> {
    const secret = process.env.CONVERT_TOOL_SECRET;
    if (!secret) throw new Error("CONVERT_TOOL_SECRET is not set");
    const raw = new Uint8Array(await req.arrayBuffer());
    try {
      await verifySignature({ secret, signature: req.headers.get("palbase-signature"), body: raw });
    } catch (e) {
      if (e instanceof WebhookSignatureError) return Response.json({ error: "invalid_signature" }, { status: 401 });
      throw e;
    }
    const call = JSON.parse(new TextDecoder().decode(raw)) as { input: { usd: number } };
    return Response.json({ output: [{ type: "text", text: `${(call.input.usd * 0.92).toFixed(2)} EUR` }], is_error: false });
  }
}
```

A project holds 32 endpoints. `endpoints.list()` and `endpoints.delete(name)` read and remove them.

## Agents

`Palbase.ai.agent(name, define)` is an agent your backend defines at the start of each turn, from the turn's context: the chat's `chatId`, `metadata` and `user` (the member, in a chat that has only ever had one).

```ts
// src/modules/support/support.agent.ts
import { Palbase } from "palbase/backend";
import { lookupOrder, pickCity, refundOrder } from "./support.tools";

export const support = Palbase.ai.agent("support", (ctx) => ({
  model: "gpt-6-luna",
  instructions: [
    "You are the shop's support assistant. Answer briefly.",
    ctx.user ? `The customer is ${ctx.user.name}.` : "Several people are in this chat: each message says who wrote it.",
  ].join(" "),
  tools: [lookupOrder, refundOrder, pickCity, { source: "mcp", name: "shop-docs" }],
  subagents: [{ name: "researcher", description: "Looks a question up in the shop's documents, step by step.", tools: [{ source: "mcp", name: "shop-docs" }] }],
  maxToolCalls: 12,
}));
```

The agent is your build's: the build writes it into its contract (`x-palbase-agents`, with its tools in `x-palbase-ai-tools`), and the platform reads it from the build your machine serves. Nothing is registered at start. It is changed in the code and shipped with a deploy. Studio lists it as defined in code, with its tools and what its last turn was defined as, and offers no edit. `Palbase.ai.agent(name, define, { description, machine })` says what the agent is for and, when one code runs as several machines, which of them declares it.

| Field | What it is |
|---|---|
| `instructions` | What the agent is told before the chat. |
| `model` | A model's name (`Palbase.ai.models()`). Left out, the project's default. |
| `tools` | 64 at most, an MCP server's tools counted. |
| `subagents` | 16 at most: each a `name`, a `description` the agent reads to hand it work, and its own `instructions`, `model` and `tools`. `required: true` fails the turn when its part fails. What a subagent may do: [Subagents](#subagents-two-kinds-one-level-ten-at-once). |
| `maxToolCalls` | The turn's tool calls, 1 to 10 000. Past it the agent is told it has no tools left, and answers. |
| `thinking` | `visible` shows the model's reasoning in the chat's stream as `thinking` parts. `hidden` does not ask for it. When the model's provider will not give it, the turn says so once: a `thinking` part with `unavailable: true`, the `model` and the provider's `reason`. One cause is an OpenAI organization not verified for reasoning summaries; Anthropic's models (`claude-sonnet-5-5`) and Kimi show theirs. |
| `toolOutputs` | When what a tool answered leaves what the model reads. `aged`, the default: once an output past 4 KiB is four messages old it is cut to its first three and last five lines, and the turn says where the whole of it is kept. A coding turn's prompts stay small. `window`: none is cut until the conversation nears the turn's window (`contextWindow`), the mark at which the platform compacts it, about three quarters of the window; past it they are cut before anything is summarised. It is for an agent that reads material and reproduces it: what it read stays before the model as it was read, and every step's prompt is billed for it. A subagent takes the agent's unless it says its own. |
| `advisor` | A second model that reads the agent's work and holds it to your rules: [The advisor](#the-advisor). |
| `scopes` | Where its turns find the project's [skills](#skills), in order: `project` and objects of the project's Access (`product:p1`), 16 at most. A later scope's skill shadows an earlier one of its name. |
| `skills` | Its own skills, given whole, 32 at most: after every scope's. |
| `requiresOn`, `actsAs` | The object a tool's or a skill's `requires` is asked on when it names none, and the person it is asked for: [What a tool or a skill requires](#what-a-tool-or-a-skill-requires). |

### The advisor

An agent can have an **advisor**: a second model that reads what the agent does as a person watching it would — its messages, the reasoning its model gives, its tool calls and what they answered, the files it wrote — and, when a decision goes against the agent's instructions, its goal or the advisor's own rules, tells the agent so.

```ts
// src/modules/coder/coder.agent.ts
import { Palbase } from "palbase/backend";

export const coder = Palbase.ai.agent("coder", () => ({
  model: "gpt-6-luna",
  instructions: "You are the shop's coding agent.",
  tools: [/* … */],
  advisor: {
    model: "claude-haiku-5-5",
    instructions: "Rule 1: new files go under src/ only. Rule 2: never edit a test to make it pass.",
    tools: [{ source: "mcp", name: "shop-docs", only: ["search"] }],
  },
}));
```

- **After every step** the advisor reads what the agent did since its last look, in the background: the agent does not wait for it. It looks for what is wrong — what the agent wrote, what it made, a screen a tool showed it — and opens what the record only names before it judges. When it has something the agent must know, the agent reads it at its next step, as a message that begins `[palbase:advisor]` — the advisor's word, not the person's. When it finds nothing wrong it says nothing.
- **A turn's answer waits for it.** When the agent answers, the advisor reads the answer first. If it objects, the agent is told and goes on in the same turn; a turn's answer is held twice at most. The advisor never stops the turn: the agent has the last word.
- **The agent can ask it**, with the `palbase.advisor.ask` tool. A decision none of the agent's instructions, the advisor's rules or the work so far settle — a business rule, a price, a name — the advisor does not make up: it tells the agent to ask the person.
- **It only reads.** It reads the agent's workspace (files, search, the working tree's diff), the pictures the agent's tools answered — a screenshot, by the id its record names — and the image files of the workspace, and the tools of the MCP servers named in its `tools` that say they only read (`readOnlyHint`). No picture is sent to it unasked: it opens the ones it wants to see, four a reading at most. A server's other tools are left out; a tool named in `only` that does not say so refuses the turn (`400 advisor_tool_not_read_only`). Nothing it reads waits for a person.
- **It reads the agent's reasoning** when the model's provider gives it — Anthropic's and OpenAI's models do — even when the agent's `thinking` is `hidden`: then it is asked for the advisor alone and shown in no stream.
- **Its calls are the turn's**: in the turn's cost (`chats.turnCost(…).advisor` says how much of it was the advisor's) and its budget. A turn past its budget is not read further.

Each reading is an `advisor` part in the chat's stream: `{ kind: "step" | "final" | "ask", verdict: "none" | "heads_up" | "answer" | "unreadable", rule, message, question, told, reads }` — `reads` is what it opened, in order (`{ tool, input }`: a file, a screenshot by its id). A one-shot answer of an agent with an advisor is read by it too.

| Field | What it is |
|---|---|
| `model` | A model's name. Left out, the project's default. |
| `instructions` | Its rules: what it holds the agent to, 64 KiB at most. |
| `effort` | How hard its model thinks. |
| `tools` | MCP servers it reads with (`{ source: "mcp", name, only }`), 32 at most. |

### Agents the project keeps

An agent can also be made in Studio (**AI › Agents**), with the CLI (`palbase ai:agents:create`) or with the API, without a deploy. It is changed as a **draft**: the draft is tried (Studio's **Try**) and **published** as a version that never changes. Chats and one-shot answers by its name talk to the version published; `"helper@3"` stays on version 3. An older version is published again with `rollback`.

```ts
import { Palbase } from "palbase/backend";

await Palbase.ai.agents.saveDraft("helper", { instructions: "Answer in one sentence.", model: "gpt-6-luna" });
await Palbase.ai.agents.publish("helper");
const answer = await Palbase.ai.ask("What does the return policy say?", { agent: "helper" });
```

| Call | What it does |
|---|---|
| `agents.list()`, `agents.get(name)` | The project's agents: those its build declares (`source: "code"`) and those it keeps (`source: "platform"`). |
| `agents.saveDraft(name, definition, { revision })` | Saves the draft. A draft saved since the `revision` you read is refused (`409 draft_changed`), so a change made meanwhile is not lost. |
| `agents.publish(name, { revision })` | Publishes the draft as the next version. |
| `agents.rollback(name, version)`, `agents.versions(name)` | Publishes an older version again, and lists the versions. |
| `agents.delete(name)`, `agents.tools()` | Deletes the agent with its versions, and lists the tools an agent can be given. |

A kept agent is given the same tools a backend's is. A backend or client tool named by its name alone (`{ source: "backend", name: "lookup_order" }`) is your build's: what it does, what it takes and whether it waits for a person's yes are filled in from the build at every turn, so the agent follows your code.

`output` is the shape of the agent's one-shot answers, a JSON Schema of an object: `generate({ agent: "classify" })` returns a document of it, and a call's own `schema` replaces it for that call. `description` says what the agent is for.

**One name is one agent's.** The platform refuses a kept agent by a name your build declares (`409 agent_defined_in_code`), and a build that declares a name the project keeps fails its deploy, the version before it serving on. `chats.create({ definition })` gives one chat a definition of its own, with no name kept.

**An agent from a description.** Studio's **Create with AI**, or `palbase ai:agents:generate "helps customers who ask where their order is"`, writes a draft: its instructions, model and tools, chosen from the project's own tools. Palbase pays for the model that writes it. A person writes 20 drafts an hour in a project.

### Subagents: two kinds, one level, ten at once

An agent hands a part of its work to a **subagent**: a run of its own, with its own context, that does the part and reports back. The agent goes on while its subagents work, and what they spend counts in its turn's cost and budget. There are two kinds:

- **A subagent the agent's definition names** (`subagents`) has the tools its own entry names and no others: no shell and no workspace files — those are the agent's, which hands it the text it needs and takes back its answer. It runs on no machine of the workspace's: its tools run where they always do (your backend's, an MCP server's, HTTPS).
- **A subagent the agent starts itself** (`palbase.agent.spawn`, one of the [Palbase tools](#tools)) has the agent's tools, or those of them it names, and — in a chat with a workspace — the workspace as the agent asks: a copy of its own (`isolated`, the default for one with file or shell tools), whose changes are merged back into the agent's workspace when it completes; a copy it only reads (`read_only`); or none.

  **The copy.** In a workspace of files — a chat's own, on one of Palbase's machines or on a machine of your own (a Mac, your Linux machine) — it holds what the workspace carries (the files its `.palbasesync` and `.gitignore` leave in, as on every machine) as they are when the subagent starts, a repository among them copied whole. What the workspace does not carry (a dependency folder, a build's output, a `.env`) is not in it; a `node_modules` beside a `package.json` is the agent's own, linked. In a workspace checked out at `repo/` it is that repository's last commit, on every machine. When the subagent completes, each file it changed goes into the agent's workspace: a file the agent did not touch meanwhile takes the subagent's version, a text file both changed is merged, and lines both changed are left with conflict markers for the agent to resolve; a file that cannot be merged (a binary both changed, a file one removed and the other changed) keeps the agent's, and the subagent's copy stays for the agent to read. Otherwise nothing of the subagent is left in the workspace. A subagent that is stopped or fails merges nothing: its copy stays, also when the chat's next turn runs on another machine, and the agent hands it to the next subagent with `continues`. Subagents working at once each have a copy, so one's half-written files never break another's build.

  **Where a copy is kept.** A copy is not the workspace's files: on the machine it is in `.palbase-copies/`, and the workspace keeps it apart — it is in no file list, no sync to your Mac, no S3 listing and no `workspace.published` event, and it counts in no storage bill or quota. A copy that stayed (a subagent stopped, failed or left something unmerged) is kept for **7 days** after the subagent ended, then deleted; ask the chat to bring in what you want of it before then. A path in `.palbase-copies/` is refused to every writer but the machine working the chat (`invalid_path`).

  **A `read_only` subagent** reads its copy and changes nothing: its tools that write a file answer `refused`, and it starts no subagent of its own. It holds no shell either — its file tools read the copy, and no command runs.

  **Where there is no copy.** A workspace of files on a machine whose palbase-agent is older than copies, or whose palbase-agent runs in a container that holds no command to a folder, gets none: a subagent there works in the agent's own directory, and `read_only` is refused with the reason. Run the agent's install command there again, or run it on the machine itself, and its subagents get copies. A folder of the workspace's own named `children/` is its content like any other.

**How many, and how deep.** One run has at most **10 subagents working at once**: a spawn past them is refused, and the agent is told to wait for one to report — a spawn marked `required` too, which then does not end the turn. A subagent does **not start subagents of its own**: a subagent at the last level is not offered `palbase.agent.spawn` at all. The depth is for the subagents an agent starts with `palbase.agent.spawn`; a subagent the definition names never starts its own. Your project's owner or an admin raises either, to 16 levels and 64 at once — Studio's **AI › Models & keys › Subagents**, `palbase ai:settings:set --subagent-depth 2 --subagents-at-once 20` signed in as yourself, or `PUT /ai/settings` (`subagent_depth`, `subagents_at_once`). The project's secret key lowers them and does not raise them (`403 person_required`). A change applies from the next step. How many runs one turn's tree could have working at once — at once to the power of the depth — is at most 1,000,000: 64 at once nest at most 3 deep, 10 at once 6, 2 at once 16 (`400 subagent_tree_too_large`); a turn opens more one after another, as far as its budget goes. `chats.sendToSubagent` messages one at work, and `chats.turnCost` counts what each spent.

## Skills

A **skill** is something an agent knows how to do: a `SKILL.md` — its `name` and `description` above its body — and the files beside it that the body points at. The project keeps its skills by **scope**: `project`, or an object of the project's Access (`product:p1`). Each change is a version that never changes after. An agent's definition names the scopes its turns read, in order, and may give skills of its own:

```ts
// src/modules/builder/builder.tools.ts
import { Palbase, z } from "palbase/backend";

// Given only to a person who holds code.write on the turn's object; asked again at every call.
export const openPullRequest = Palbase.ai.tool({
  name: "open_pull_request",
  description: "Opens the session branch's pull request.",
  input: z.object({ title: z.string() }),
  requires: "code.write",
  run: ({ title }) => `Opened: ${title}`,
});
```

```ts
// src/modules/builder/builder.agent.ts
import { Palbase } from "palbase/backend";
import { openPullRequest } from "./builder.tools";

export const builder = Palbase.ai.agent("builder", () => ({
  model: "gpt-6-luna",
  instructions: "You build the product's app from its design.",
  tools: [openPullRequest],
  // The project's skills, then product p1's: one of p1's shadows a project skill of its name.
  scopes: ["project", "product:p1"],
  // What a tool or a skill requires without naming its object is asked on p1.
  requiresOn: "product:p1",
  skills: [
    {
      name: "commit-messages",
      description: "How this team writes a commit message. Use before every commit.",
      body: "Write the subject as a line people read: what changed for them, in the present tense.",
    },
  ],
}));
```

A skill's folder:

```markdown
---
name: release-notes
description: Writes a version's What's New from its changes. Use when a version is cut.
metadata:
  tier: listed
  requires: release.prepare
---

Read each change's pull request, then write one line a person reads for each.
The house style is in references/style.md.
```

- **Its tier says how the agent is told of it.** `always`: its body is in every turn's instructions. `listed`, the default: its description is in the list the agent loads from, with `palbase.skills.load`. `pool`: the agent finds it with `palbase.skills.search` alone, for a project with many.
- **Nothing reloads.** The agent loads a skill when it needs it, and a load reads its newest version: a skill changed in Studio, with the CLI or by the API is what the next load reads, in the turn that is running too. A skill the agent loaded comes back to it after its conversation is summarised.
- **The same skill on a machine.** A harness on a [machine](https://palbase.studio/docs/backend/ai-machines) (Claude Code, Codex) is given the turn's skills where its CLI reads its own, and loads them its own way: 64 skills and 4 MiB at most, the rest named in its instructions for `palbase.skills.load`. Gemini CLI and Antigravity CLI are given none there: each is told the turn's skills by name and loads one with `palbase.skills.load`.
- **Each load is in the chat's stream**, a `skill` part: `{ scope, name, version, path, via, call_id }` — `path` when it read one of its files, `via` where the agent ran (`engine`, `claude_code`, `codex`, `gemini_cli`, `antigravity`). `palbase/web`'s `ChatLog` shows it with the call that loaded it, as that tool item's `skill`.
- **Its limits.** A name of lowercase letters, digits and single hyphens, at most 64; a description of 1 to 1024 bytes; a body of 64 KiB and 500 lines at most; 64 files beside it, 256 KiB each and 1 MiB in all, none a folder of another or two that differ in letter case alone.

A skill is written, read and measured with `Palbase.ai.skills`:

```ts
import { Palbase } from "palbase/backend";

// A new version only where it says another thing than its newest (created).
const { version, created } = await Palbase.ai.skills.put("product:p1", "release-notes", {
  description: "Writes a version's What's New from its changes. Use when a version is cut.",
  body: "Read each change's pull request, then write one line a person reads for each.",
  requires: "release.prepare",
});

// What agents loaded since the 1st, by skill, version and where the agent ran.
for (const u of await Palbase.ai.skills.usage({ scope: "product:p1", since: "2026-12-01" })) {
  console.log(`${u.name} v${u.version} via ${u.via}: ${u.loads} loads in ${u.turns} turns`);
}
```

| Call | What it does |
|---|---|
| `skills.list({ scope, retired })`, `skills.get(scope, name, { version })` | The skills at their newest versions, without their bodies; and one whole, at a version. |
| `skills.put(scope, name, skill)`, `skills.versions(scope, name)` | Writes a skill, and lists its versions, the newest first. |
| `skills.retire(scope, name)` | No turn loads it from now on. Its versions stay, and a write of it brings it back. |
| `skills.sync({ scope, source, skills, replace })` | A scope's skills from one source, whole (`code`, `import`, `cli`): each folder a new version where it changed. A sync replaces only what its own source brought. |
| `skills.usage({ scope, name, since, until })` | What agents loaded: by skill, version and `via`, with its loads, turns and chats. A load is the skill's body read, wherever the agent runs; one of its files is none. The last thirty days unless said. |
| `skills.given({ scopes, actsAs, query, maxResults, name, machine })` | What an agent of those scopes is given for the person `actsAs`, as a turn they begin in a chat of their own is: the `always` skills with their bodies and the `listed` ones, in a turn's order, how many more a search alone finds (`pool`), and what is withheld with why. With `query`, what `palbase.skills.search` finds for those words, best first; with `name`, that skill whole as `palbase.skills.load` reads it. What a skill requires is asked of `machine`: the backend that asks (`PALBASE_MACHINE`) unless said. |

**An agent outside a turn.** An agent the platform runs no turn of — one your backend serves over its own MCP to a person's Claude Code or Codex — is told the project's skills with `skills.given`: what a turn of the same scopes would be given, for the same person, so it knows what your own agent knows. Give it the `always` bodies where it starts, list the rest by what each is for, and answer its search with `skills.given({ query })` and its read with `skills.given({ name })`: its newest version, refused as a turn's load is to a person who does not hold what it requires. `skills.usage` counts the loads of turns; an app counts its own agent's reads.

**A backend's `palbase/skills/` is the project's.** Its machine syncs it into `project` as it starts (`source: "code"`), and the build's check fails on a skill the platform would refuse. A machine of an older build does not take them back (`409 stale_build`).

**From a folder, with the CLI.** Push a folder of skills into a scope, and again at each change while you write them:

```sh
palbase ai:skills:push ./skills --scope product:p1 --watch
palbase ai:skills:usage --scope product:p1
```

Hold one to what the platform takes before it goes anywhere — in CI, too. Given the agents' tools, every tool a skill's `allowed-tools` names, and every tool its body writes of, is one they are given. It exits 1 on any problem, each said at once:

```sh
palbase ai:tools --json > tools.json
palbase skills:lint ./skills --scope product:p1 --tools tools.json
```

### What a tool or a skill requires

A tool or a skill can say what the person a turn acts as must hold: `requires: "code.write"` — a permission of the project's [Access](https://palbase.studio/docs/access/overview), on the object the definition's `requiresOn` names — or `"code.write on product:p1"`, `{ permission, on }`. Backend, client, HTTPS and MCP tools take it; the platform's own and the advisor's do not.

- **As a turn begins**, the platform asks your backend who holds what (`POST /_palbase/ai/access`, signed). A person who does not hold it is not given the tool or the skill: it is not listed, and a call to it is refused with why. It is asked again at every call and every load, so a permission taken meanwhile holds at once.
- **Whom it asks for.** `actsAs` in the definition, else the member whose message began the turn, while they are in the chat. A turn of no member — the server's, or one in a chat of several — holds none: what requires a permission is withheld. A one-shot answer acts as no one.
- **Who answers.** The framework answers from your Access schema, as the service. An app whose rules are its own answers with `Palbase.ai.access((subject, checks) => …)`, one `true` or `false` a check, declared once at a module's top level.

## Chats

A chat is the project server's. Only your backend starts one (a user's own call is refused `403 server_only`), and it names the chat's members:

```ts
// src/modules/support/support.controller.ts
import { Body, Controller, Palbase, Post, User, z, type UserT } from "palbase/backend";
import { support } from "./support.agent";

const StartChat = z.object({ title: z.string().max(256).optional() });

@Controller("/support")
export class SupportController {
  // The signed-in user asks for a chat with support, and is its owner.
  @Post("/chats")
  async start(@Body(StartChat) body: z.infer<typeof StartChat>, @User() user: UserT): Promise<{ id: string }> {
    const chat = await Palbase.ai.chats.create({ agent: support, title: body.title, members: [{ userId: user.id, owner: true }] });
    return { id: chat.id };
  }
}
```

| Call | What it does |
|---|---|
| `chats.create({ agent, members, title, metadata, workspace })` | Starts a chat with a named agent (or `definition`). 64 members at most, each `{ userId, name, owner }`: `name` is how the agent and the others are told who wrote. |
| `chats.get(id)`, `chats.list({ member })`, `chats.delete(id)` | Reads a chat, lists them (a member's, or all), deletes one for everyone, for good. A turn still running is stopped. |
| `chats.members.put(id, userId, { name, owner })`, `chats.members.delete(id, userId)` | Adds or changes a member, removes one. |
| `chats.send(id, { text, clientId, delivery, as, budget, images, files })` | A message for the agent: a turn of its own when none runs. |
| `chats.messages(id)` | What was written, newest first, a page at a time. |
| `chats.parts(id, { turns, limit, before, cursor })` | The chat's past as its stream told it, a page at a time from its newest end back, for a client's `loadOlder` through your backend: `limit` of its events, or back to where `turns` more of its turns open (the page says how many opened, `turns`). See [A chat in an app](#a-chat-in-an-app). |
| `chats.stop(id)` | Stops the turn the agent is on. What it wrote stays, and the agent remembers it: the next turn sees the stopped one's text, cut where it stopped, and a note that the person stopped it on purpose — so the agent answers what comes next instead of redoing the stopped work, and "continue" picks it up where it was cut, not from the start. A message sent while it worked that it had not read yet (`"next"`) is not lost with it: it starts the next turn, with any other such message, and the chat tells it delivered into that turn. Answers the stopped turn's id, or `null` when none ran. |
| `chats.approve(id, approvalId, { reason, as })`, `chats.deny(…)` | A call that waits for a person's yes, made or not. Denied, the agent is told the reason and goes on. |
| `chats.answer(id, callId, output, { isError, as, workspaceTree })` | A client tool's answer, or a deferred tool's: `true` when it is the one taken, `false` when another came first. `workspaceTree` is the tree a tool's writes left in the standalone workspace. |
| `chats.sendToSubagent(id, runId, text, { as })` | A message for a subagent at work, at its next step. |
| `chats.turnCost(id, responseId)` | What a turn cost so far, its subagents counted: tokens, `costNanoUsd` (and `usd`), and `final` once nothing more of it is settled. `runs` breaks it down run by run: the turn's own and each subagent's, by name, model and state. `advisor` says what the agent's [advisor](#the-advisor) spent of it. A turn still at work is read as it spends. |
| `chats.events(id)` | The chat as a source a gateway pipes into its channel. See [A chat in an app](#a-chat-in-an-app). |

### A person's list of chats

A chat's status is the engine's: `GET /ai/chats` and `GET /ai/chats/{id}` work it out from the engine's runs as you read, and Palbase keeps no copy of it. A list filtered by status is cut before its page, so a page is never short of what it could hold.

- **`run_status`** is `idle`, `running` or `waiting`. Waiting means waiting on a person. The app's own tool, a subagent and a background task count as work, so they read `running`. The set is open: read a value you do not know as `running`.
- **`waiting`** says why, and on whom, in Palbase's words for the person reading. `reason` is `approval` (a person's yes on a tool call), `paused`, `machine` (a person's machine, or a pool of the project's, to come online) or `limit_reached` (an AI allowance to renew or be raised). `user_id` is the person it waits on, where the reader may know it: an allowance's payer is named only to themself and to your server. `since` is when it began. `message` is the sentence to show, such as "Waiting for Ayşe's approval." or "Waiting for your approval.", and it never names an amount.
- **`unfinished_turn`** stays on the chat until a new message comes, when its last turn did not complete and was not stopped. It holds `response_id`, `code`, `message` and `retryable`: the turn's own code and sentence, as its stream told it.
- **`last_activity_at`** is when a person last wrote, or a turn began or ended. A run waiting, a step of a turn and a new name do not move it.
- **`archived`** is the reader's own. Your server reads none.
- **`target_summary.compute`** of a person's machine is `mac` or `linux` only to its owner and your server; anyone else reads `machine`, with its name and whether it is online. A machine or pool of the project's own reads `mac` or `linux` to everyone.

`GET /ai/chats` filters before it cuts the page, so a page is short only when it is the last:

- `status`: `all`, `active` (running or waiting), `running`, `waiting`, `idle`.
- `started_by`: the chats a person started themselves: `me` for a signed-in user; your server names a user. A chat your server starts names no one.
- `archived`: `false` (the default), `true`, `all`. It reads the person's own archive, or a member's for your server's `member=`.
- `sort`: `activity` (last activity first, a signed-in user's default) or `created` (your server's default).

`PATCH /ai/chats/{id}` with `{ "title" }` names a chat for everyone. Your server always may. A member may as `settings.member_rename` says: `off` (no member), `owner` (the chat's owner, `403 owner_required` for anyone else) or `all`; with `off` a member is refused `403 member_rename_off`. `{ "archived": true }` hides the chat from the caller's own list alone, when `settings.member_archive` is on (`403 member_archive_off` otherwise). A new message, or the agent waiting on that person, brings it back. A new project starts with `member_rename: owner` and `member_archive: true`, and so does a project that has never written its AI settings. A project whose settings were written before 5 December 2026 started with `off` and `false`, as it behaved then. Turning either wider is for an owner or admin of the project, signed in as themselves (`PUT /ai/settings` with their own token); a key's write is refused, and anyone may narrow them.

A person's list is live on their own channel, `ai:sessions:<user id>`. They alone join it, and Palbase alone writes it. Each change is a `session.changed.v1` broadcast with `{ chat_id, changed }`. `changed` lists what moved, any of `status`, `title`, `archived`, `memory`, `members`, `machine`, `created`, `removed` and `deleted`. It carries no row: read the chat again, or drop it on `removed` and `deleted`. A person's changes to one chat are told together, a moment after they happen. These broadcasts, and a person's machines channel's, are not counted as your project's realtime messages, and they keep reaching apps already connected when your project's realtime is used up.

A start sent with `client_id` (`POST /ai/chats`) is answered, sent again, with the chat it made, never a second one. A chat started with no title is named by the first words of the first message written to it, 60 characters at most. `send` keys a message on its `clientId`: the same id sent again, a retry, is the same message, delivered once. One is made when you give none. `delivery` is for a message that comes while the agent works: `"next"` (the default) gives it the message at its next step, `"now"` cuts the step it is in, and `"later"` leaves the turn as it is and is answered after it, in a turn of its own. A message for later is `held` while it waits, and every member reads it so in the chat's messages. Once the turn has ended, answered, failed or stopped, those of a chat are answered one a turn, in the order they were written; a message sent with `"next"` or `"now"` waits behind none of them. A chat's goal holds its next turn for one. When no turn runs, a message starts one, whatever its `delivery`.

**Writing as a member.** Without `as`, the server writes as itself, and decides any approval or tool call. With `as: userId`, it writes as that member and is held to their rules. The message is theirs and counts toward their messages a minute (`429 too_many_messages`). A turn another member began is theirs alone to decide or answer (`403 not_your_turn`). A user who is not a member is refused (`403 not_a_member`). A gateway does all of a member's work this way, as the member who sent the message.

**Events.** Every turn of a chat is an event of the project's: `ai.response.started` as it begins, whoever opened it (a member's message, the server's, the chat's goal), and `ai.response.completed` or `ai.response.failed` as it ends. A turn's event carries the chat (`chat_id`, its labels as `metadata`), the member it ran for (`user_id`, `null` for the server's), the labels of the message that opened it (`message_metadata`), whether it was the goal's (`goal_turn`, `goal_id`), and how it ended: `completed`, `failed` (its `error`: a `code`, a `message`, and whether asking again may help, `retryable`), `stopped`, or `budget_exceeded`. A turn that was `stopped` says who stopped it in `stopped_by`: `{ kind: "member", user_id }` for a member, themselves or your server acting as them (`as`); `{ kind: "server" }` for your server; `{ kind: "palbase", reason }` for a stop Palbase made itself: `handoff` (the chat was handed to another target `now`), `owner_left` (the owner of the machine it ran on left the chat), `goal_lapsed`, `permit_unbound` (its start could not be given its permit), and `chat_deleted` or `project_deleted` (seen only by a reader of the turn's end before the chat or project went: a deleted chat's turn has no event). A stop that met a tool's effect whose outcome is not known ends `failed_with_uncertain_side_effect` (an `ai.response.failed` with that code) and says who stopped it all the same. A stop from before Palbase kept who asked carries none. Take them with `@On("ai.response.completed")` ([Event Hooks](https://palbase.studio/docs/backend/hooks)). The chat's stream says the same on the turn's last part (`end`, `error`, `stopped_by`).

**Pictures and files.** A message carries files of the project's storage. `images: [{ bucket, path }]` are pictures the model is shown with it: up to 4 (as many as the model is shown at once), up to 5 MiB each, png, jpeg, webp or gif. A picture's type is read from its bytes, not its label, and anything else is `415 unsupported_image`. `files: [{ bucket, path, filename, contentType }]` are given to the agent with the message, up to 8, up to 50 MB each, by what their bytes are. A picture is shown, while the message shows fewer than 4. A chat that works in a workspace has each file in it before the agent reads the message, at `.palbase/attachments/<message id>/<filename>`, and gives its agent a file as Claude Code is given one's path: what the model sees itself comes with the message too (a picture, and a PDF of up to 10 pages, whole: every page as its text and as a picture), and everything else (a longer PDF, a Word, Excel or PowerPoint file, a CSV, a log, a zip) is read with the agent's tools as it needs: a log's end, a sheet's formulas, the pages of a PDF it is after. Nothing is drawn out into the conversation, where it would ride every step. A chat that works in no workspace has nothing else to read a file with: a PDF is given whole, and a Word, Excel or PowerPoint file (`.docx`, `.xlsx`, `.pptx`), or a text file such as a CSV, as its text, drawn out by Palbase: up to 400,000 bytes of it, each sheet of a workbook with its rows and dates. It refuses a file its agent would be given nothing of, such as a zip, an old `.doc`, or a fifth picture (`415`, `413` or `422 unreadable_attachment`). A message that carries pictures or files may have no words (`text: ""`): only one with neither is refused. The agent is told what each file is, how it was given and where. `filename` defaults to the path's last segment, and `contentType` to what storage says. A PDF is read by Claude and GPT models. A model reached through another provider's endpoint is told the PDF is there and that it cannot read it, and is given the other files' text as words. Each one is copied for the chat as the message is written, so the agent reads what was sent whatever later happens to the file, and the copy is deleted with the chat. The same bytes are kept once, and an object named twice (a picture that is also a file) is read once. Your server attaches any file of the project's storage, writing `as` a member or not: the decision is yours. A client, a member with their own session, attaches only a public bucket's files; a private bucket's file, even their own (`owner_id`), is attached by your server. Any other is `404 attachment_not_found`, the same answer as for a file that is not there. A message shows what it carries as `attachments` (images first): `kind` (`image` or `file`), `bucket`, `path`, `name`, `contentType`, `size`, `sha256`, and a file's `workspacePath` in a chat that has a workspace. The chat's members, and your server, read each one back at `GET /ai/chats/{id}/messages/{messageId}/attachments/{position}`. A fork begins with copies of what its history's messages carried, and its first turn shows the model the history's 4 newest pictures again.

**Budgets.** `send(id, { text, budget: { maxCostUsd: 0.5 } })` bounds what the turn that message starts may cost, its subagents' calls and its web searches counted. Past it the turn stops and ends `budget_exceeded`. A message into a turn already running takes that turn's budget.

**Settings.** `Palbase.ai.settings.put({ … })` sets what the project allows its chats: `userMessagesPerMinute` (1 to 600, 20 unless set), and `historyLimitBytes`, the chat history the project keeps: a free project at most 500 MiB, less if it says so; a project with paid rights keeps all of it (`historyLimitBytes` is `null`) unless it says a limit of its own, up to 1 TiB. Past it, a message is refused (`409 history_full`) until chats are deleted. `settings.get()` also says how much is kept now. `clients`, off unless set, lets a user's own session read and write the chats they are in at the project's address. The app SDKs read through it what a gateway does not carry — a chat's older history (`loadOlder`), a tool call's whole answer (`chatToolCall`), a workspace file or an attachment. A chat's live messages come through its gateway, or, for a chat left on its own channel, to the member's SDK itself ([A chat with no gateway](#a-chat-with-no-gateway)).

**What members do themselves.** Each of these is a setting of the project's (`PUT /ai/settings`): the agents, models and efforts lists are empty and `member_delete` is `off` in a new project, `member_rename` is `owner` and `member_archive` on. Turning one wider (a name added to a list, delete or rename widened, archive turned on, a per-person amount or the chats an hour raised or taken away, a deleted account's messages deleted) is a person's: an owner or an admin signed in to Studio, or the CLI signed in as themselves. The project's secret key, or any token, is refused `403 person_required`; turning one down is anyone's. Studio's **AI › Settings** has a section for all of them, and a switch for whether app users hand a chat off themselves (`allow_client_handoff`), and the CLI sets each: `palbase ai:settings:set --member-agents support,sales --member-models gpt-6-luna --member-efforts low,high --member-delete owner --member-rename all --member-archive on --user-daily-limit 2.5 --user-monthly-limit 40 --user-chats-per-hour 30 --user-turns-at-once 4 --member-voice-control on --deleted-user-messages keep` (`empty` empties a list, `none` takes a limit away; `palbase ai:settings:get` reads them).

| Setting | What a member does with it |
|---|---|
| `member_models`, `member_efforts` | The chat's **owner** picks its model and effort rung from these lists, for the whole chat from its next answer: `PATCH /ai/chats/{id}/execution` with `{ model, effort }`. Another member is refused `403 owner_required`; with nothing offered `403 model_change_disabled` (`effort_change_disabled`); a model or rung the project does not offer `403 model_not_offered` (`effort_not_offered`). The list holds on a person's own Mac too: they pick from it what their coding CLI runs, and a handoff to their machine names its model from the same list. Every member reads what may be picked at `GET /ai/chats/{id}/models`: names, display names and rungs, no price (`can_change` says whether the reader is the one who picks). An owner may also go back to the agent's own (`""`) from a pick of a member's, never from what your server named. A rung is checked, as it is picked, against the model the chat runs, its own or its agent's, and a model picked alone against the rung the chat thinks at. A name alone on the list (`gpt-6-luna`) offers that model on any connection, one named on its connection (`openai:gpt-6-luna`) only there: a pick is kept as the list spelled it, so a pick of the name alone gives way when the list names the model on one connection instead. A model of a provider that is not answering just now is still taken. A pick the project takes off its list gives way to the agent's own as the list is saved, and the chat's next turn part says so (`not_offered`). A turn already at work, or one the agent begins of messages that came while it worked, may still run the old pick; the turn after says what gave way. A handoff moves the chat, never its model: the model and rung go with it where the target runs them (Palbase's executor a model of the catalogue, a coding CLI a model of its vendor and a rung it is started with), and a handoff to a target that does not is refused (`409 model_not_run_there` / `effort_not_run_there`) — the owner picks one that runs there, or your server moves it. The owner's own handoff may leave the owner's pick behind, never what your server named. A chat taken off a machine because its owner left the chat keeps its model where the default target runs it. On a coding CLI the owner picks only a rung the CLI is started with (`low` to `max` for Claude Code and Codex). A goal keeps the model and rung it was set with until it is set again. A goal at work running a member's pick the project takes off its list is paused as the list is saved, its reason naming the model; it is not resumed (`409 goal_lapsed`) but set again, and then runs the chat's model as it is then. On a person's Mac a goal's turns run the chat's model as the chat names it at each turn: the owner's pick reaches it, and a pick that gives way gives way for it too; handed off the Mac, it runs what it was set with again, and is paused the same way. While the model catalogue cannot be read, a model is taken as named and the turn says what its provider refuses. What your server names is never held to the list. |
| `user_turns_at_once` | Not a member's action but their limit: the most turns one person has at work at once (1 to 100, default 2); a turn waiting on their allowance counts, and a message past it is refused `429 too_many_turns`. Raising it is a person's. |
| `member_delete` | Who deletes a chat for everyone besides your server: `off` (nobody; a member leaves it instead), `owner`, or `all`. Deleting is for good: a turn still running is stopped and its use billed first, then its messages, turns, files and workspace go. A project that already had AI settings when `member_delete` came keeps `owner`, the rule it had. |
| `member_agents` | The agents a member starts a chat with themselves: `POST /ai/chats` with their own session and `{ agent, title, client_id, live }`, nothing else. An app reads which ones at `GET /ai/chats/agents`: each agent that can be started now (a version published), in your order, by its name and description alone, and `can_start`, false for a guest account, a member whose AI is off, or an empty list. Naming one needs a per-person amount for a day and a month above 0 (`user_daily_limit_usd`, `user_monthly_limit_usd`; `400 user_limits_required` without them). With none named, a member's start is refused `403 member_start_disabled`; an agent off the list `403 agent_not_allowed`. The chat is theirs alone: they are its one member and its owner, it talks to the version the agent publishes, on the project's default target. A place, a pool, a definition, a version, metadata or members of theirs is `400`: those are your server's to say. The agent reads them by the name your server last gave them in a chat of its own, never one they send. A guest account starts none (`403 guest_not_allowed`), nor does a member whose AI is off (`403 user_ai_blocked`). A person starts at most `user_chats_per_hour` chats an hour (20 unless you set another, 1 to 10000, raised by a person like the amounts; `429 too_many_chats`, with `Retry-After` for when the count falls); a chat deleted since counts no more, so where members may delete their chats the count is a pace, not a total. A start sent again with its `client_id` is the chat it made; once they have left that chat, `409 client_id_used`. Every message in it is the member's own, paid from their allowance. Your server is told: `ai.chat.started` carries `{ chat_id, agent, title, started_by, created_at }`. |

**When an account is deleted** (`user.deleted`). The chats that were the person's alone are deleted, through the same delete as any other (a turn still running is stopped and its use billed, the engine's session and its files go). In the chats others are in the person is taken out; their messages stay, written by "Deleted user" with no id of theirs left on them, or are deleted when the project sets `deleted_user_messages` to `delete` (only a person turns that on, as the other widenings). The agent's answers to those messages stay in the chat either way. The engine's own journal of the chat keeps the author's user id on the turns they began: once the account is gone that id no longer resolves to a person, and the name the chat shows comes from the module's rows, which read "Deleted user". The chat's starter, the model and rung they picked (which give way to the agent's own), the goals and voices marked as theirs lose their id. The tokens they gave tool servers, their allowance counters and limits go with the account, and the project's server cannot put the account back into a chat (`409 user_deleted`), and the cost rows of what they used stay, named for no one. The platform does it in the minutes after the event, and again after a failure until it is done. Measured on a project of 400,000 messages in 50,000 chats, rewriting or deleting one account's 80 messages took 8 to 310 ms, by the existing index on the author, and the scans of the chats' starter, solo user and model and rung picks took 1 to 22 ms: nothing a member's write waits on for more than a fraction of a second.

A member of a chat reads its goal (`GET /ai/chats/{id}/goal`) without a dollar amount: no budget and no cost, and a goal its budget stopped says so by its code, `budget_spent`, in words that name no amount. Your server reads it whole.

### When a turn fails

A turn's end is its response's: `GET /ai/responses/{id}` answers its `status` and, for one that did not complete, its `error` — a `code` and a `message` — and for one that was canceled, who stopped it (`stopped_by`), and the turn's `ai.response.failed` event carries the same `error` with `retryable`, whether asking again may go otherwise. A message given to a turn has the turn's id (`response_id`, in `chats.messages`): the turn's error is there. A message's own `error` is for one that never reached a turn, or one whose turn ended before it read it — a turn that failed, timed out or went past its budget, for instance — so that it was not answered: send it again (its `status` is `failed`). `chats.turnCost` says each run's state, `failed` too.

A turn the model's provider refused for good ends `provider_rejected`, and its message says which of three it was, and so whose it is to fix:

| What was refused | The message says | What happens, and what to do |
|---|---|---|
| **Palbase's own account** at the provider: its credit, or its key | `Palbase's Anthropic account refused the call (its credit or its key): this is on Palbase's side, not your request …` | `retryable: true`. Your request is not at fault and nothing of yours changes; retry once the provider recovers or select another provider's model (`GET /ai/models`). |
| **Your project's own key** for the provider (`connectProvider`) | `your project's own Anthropic key was refused by Anthropic (its credential, its permission or its account's credit) …` | `retryable: false`. Fix the key, or its account's credit, at the provider. Or disconnect it (**AI › Models & keys**, `DELETE /ai/providers/{provider}`) for Palbase's keys to answer. |
| **The request itself** | `Anthropic refused the request itself …` | `retryable: false`. The same request is refused again. Change what it sends: its model, its tools, its attachments, its size. |

A turn that ended on Palbase's side says why with one code: in its response, its `ai.response.failed` event and the chat's turn part alike. On the event and the part, its `message` is Palbase's sentence, which says what happened and whether to ask again. It never carries a machine's id or a provider's own text; your server reads the engine's own words on `GET /ai/responses/{id}`. A response that is no chat's turn says the engine's sentence in its event too. A response that ended so before this release says `internal_error` for each of them except `model_output_invalid`.

| Code | What happened | `retryable` |
|---|---|---|
| `provider_error` | The model's provider kept failing the turn's request past every retry | Yes |
| `machine_restarted` | The turn was stopped on Palbase's side before it finished: a machine or a part of Palbase restarted, or did not answer in time | Yes |
| `no_machine_available` | No machine was free to run the turn | Yes |
| `database_unavailable` | A database the turn needed could not be reached | Yes |
| `database_connection_lost` | A database connection the turn needed kept being lost | Yes |
| `machine_not_reserved` | The machine for the turn could not be reserved | Yes |
| `machine_not_enrolled` | The project's own machine the chat runs on is not one the project may use: its owner enrolls it again. On Palbase's machines a turn says `no_machine_available` | No |
| `machine_out_of_service` | The project's own machine the chat runs on was taken out of service: its owner brings it back. On Palbase's machines a turn says `no_machine_available` | No |
| `time_limit_exceeded` | The turn ran past its time limit of 12 hours; asked again it ends the same | No |
| `out_of_memory` | The turn ran out of memory; asked again it ends the same. A process stopped on Palbase's side that Palbase saw itself (a lease that expired) ends `machine_restarted` | No |
| `model_output_invalid` | The model kept writing a tool call that could not be read | No |
| `tool_failed` | A tool of the turn failed, or its machine or engine went while it worked (a command can take its own machine away, and a machine that goes with no word from its host is told as that): the turn is billed as your own work | No |
| `parked_run_ended` | A turn that was waiting on something ended with no class naming why: billed as the turn's own work, never covered | Yes |
| `internal_error` | A cause nobody classed | Yes |

A turn's model call ends `provider_error` only when the provider is the cause: an error it answered, a stream it left silent for five minutes, or a provider Palbase could not reach. A call whose answer was cut off with no word from the provider, or one Palbase cancelled, ends `machine_restarted`: it is on Palbase's side, since a cut like that cannot be told apart from Palbase restarting. So does a turn that waited on a part of Palbase that did not answer in time, or whose worker on Palbase's side stopped on every try. A turn's code is that of its last try.

A refusal is neither a rate limit nor a provider's outage. Those are retried by the platform while the turn runs, and a turn that still cannot reach the provider ends with an error whose `retryable` says asking again may help. Raw upstream error text is withheld to avoid leaking request content. A turn that spent its budget ends `budget_exceeded`, and one past its deadline `timed_out`. The project's refusals of its own — its limit, its plan — are in [Refusals](#refusals).

A tool call whose arguments are not a JSON object does not end the turn. That is usually a call cut at the model's output limit, in a call with a large input. No tool runs for it and no person is asked to approve it. The model is answered a tool error that says the arguments did not parse and, when the step reached its output limit, that the call was cut, and the turn goes on. In the chat such a call shows as a tool call that failed, and a subagent's as one that was refused. What it carries as its input is not the tool's own, wherever a call is read (`input` on the chat's tool part and at `GET /ai/chats/{id}/tool-calls/{callId}`, `arguments` in a turn's tool calls): it is `{"palbase_unparsed_arguments": {"bytes": …, "cut": …, "note": …}}`, how many bytes arrived and whether the output limit cut them, so an app that draws a tool's calls from their input checks for that key first. A turn whose model makes nothing but such calls three steps in a row ends `failed` with the code `model_output_invalid`, and `retryable: false`: the same turn asked again draws the same call. A step that reaches the model's output limit, or its context window, before it writes any text or call is answered the same way: the model is told that nothing of the step was kept and to write less in one step, the turn goes on, and the step counts toward those three. So does a step whose model streams nothing at all for five minutes, which is how some providers write a tool call too large for one step: it is not sent again as it was, the model is told to split the call, and it counts the same way. Ask for less in one call, or select a model with a larger output limit. The count is of one model writing the same call again, so it starts again when the turn's model is switched, and after a message sent to the turn: a step of such calls that a message is to be read after is not counted. `context_length_exceeded` (the conversation is past the model's window) and `tool_error_budget_exhausted` (the model kept calling a tool that kept refusing) end a turn with `retryable: false` too. A goal whose work turn ends with one of the three, or with `machine_not_enrolled` or `machine_out_of_service`, pauses at once instead of trying the turn again.

## Voice

A chat can be talked to out loud. The app opens a WebRTC peer connection, sends its offer to `POST /ai/chats/{id}/voice`, and sets the answer it gets back; the audio then goes between the app and the platform's voice provider, whose key never leaves the platform. The voice speaks as the chat's agent, with its instructions.

A voice is its member's: the user who starts it, or the member your server starts it for (`as`). They and your server read it (`GET …/voice/{voiceId}`: live or closed, how many seconds, why it ended), tell it (`…/commands`: `speak`, `tell`, `know`, `instruct`, your server's alone) and close it (`DELETE`); no other member does (`403 not_your_voice`). A member starts at most 5 voices an hour, the ones your server starts for them counted with their own (`429 too_many_voices`). One voice talks in a chat at a time: a member's new voice ends the one they left open, and another member's live voice is refused (`409 voice_active`). A voice closes when its member is taken out of the chat (`member_removed`) or the chat is deleted (`chat_deleted`).

Your server can give the voice, with its start, how it speaks (`instructions`, after the chat's agent's own) and what it knows as the talk opens (`context`). Both are your server's alone, as `know` and `instruct` are (`403 server_only` from an app), and are at most 48 KiB together. Given with the start, the voice speaks with them from its first second. Told after the start, piece by piece, the voice talks without them until the last piece is in, which for a long opening is many seconds.

`speak` says its `text` exactly and nothing else, with no words of the voice's own before or after it. It waits until the voice finishes what it is saying, so a speak never cuts into the voice's answer, and speaks are said one at a time in the order they came. With `interrupt: true` it cuts what the voice is saying and is said at once. `tell` gives the voice something to say in its own words, `know` gives it something to keep in mind, and `instruct` changes how it behaves. Up to 16 speaks can wait at a time. Past that, a speak is refused with `429 voice_busy`.

What the person asks for out loud is handed over, as the voice's `delegation` says:

| `delegation` | What happens |
|---|---|
| `"chat"` (the default) | The request is a message of the voice's member to the chat's agent — a turn of its own, or into the one at work — with what was said before it given to the agent as context. When that turn ends, the voice says its answer back. No code of yours is needed. |
| `"events"` | Your backend is told: `ai.voice.delegated` carries the request's `delegation_id`, its `text` and what was said before it (`earlier`). Have it done, and answer with a `speak` command naming the `delegation_id`. |
| `"client"` | Only the signed-in member in a private chat can take a pending action. The app verifies the target and runs an approved client tool or handles `delegate`. A request creates no chat turn on its own. |

For a private voice, name the live `model` at the start. Choose `client_tools` from your agent's client tools. The app may send up to eight names and a 16 KiB `client_context` snapshot. Keep tools that need an approval or permission check in a normal chat turn. The app must validate each incoming argument and recheck its own current authorization before writing.

WebRTC carries Realtime media. For a private stream, set `transport.type` to `"pcm"` and post `append_audio` to the voice's commands endpoint with `audio: {sequence, rate, data}`. Send 1–500 ms of mono, little-endian PCM16 as base64 per chunk. Start at sequence 1. Realtime takes 24 kHz and requires `text_only: true` over PCM. Gemini Live takes 16 kHz and generates billable audio. A shared call cannot control a private tool.

Use `next_action` to wait up to nine seconds. While working, keep a request open with the current action's `delegation_id`. On `interrupted`, stop the old operation immediately. Use `action_result` or `action_failed` with that ID and a short `text` result. A local stop can send `cancel_actions`. On disconnect, verify any outstanding write before accepting more work. Never replay it on the next connection. Closing the voice ends billing for the stream.

What was said either way is the chat's: a `transcript` part of its stream for each line, and the same line in its history (`messages`, of `kind: "voice"`, with `voice: { id, role }`). The stream's `voice` part says when it began and when it ended. The end is told once, with its `close_reason` and `seconds`, whatever ended the voice: the person's connection was lost, the voice was closed, or the platform lost it (`lost`). A chat whose voice is live has its pipe written whether or not a turn is at work. A voice's start and end are the events `ai.voice.started` and `ai.voice.closed` (its `seconds` and `close_reason`).

## Workspaces

A chat attaches to an encrypted standalone workspace ([Workspaces](https://palbase.studio/docs/backend/workspaces)) via `workspace_id`. Workspace files are encrypted at rest in managed storage or BYOS under per-workspace keys, and isolated per session while mounted.

A chat without a workspace uses [its own folder on the machine](https://palbase.studio/docs/backend/ai-machines#a-chat-with-no-workspace-works-in-a-folder-of-its-own). With `palbase-agent` `0.0.0-dev.3f3af98` or later, moving a chat with files to the cloud creates a workspace for that chat. You can request either `serverless` or `cloud` in `POST /ai/chats/{chat_id}/handoff`. Read `target.compute.kind` in the response to see where the turn will run. A chat with a workspace runs on a cloud machine (`cloud`). An empty folder keeps the chat `serverless` and creates no workspace.

If the machine is offline, the handoff still succeeds. With `files_pending: true`, the files are still on the machine. Palbase retries before the next cloud turn. A forced move can also leave files behind, and a departing owner's files stay on their machine. Moving the chat back to the original Mac syncs changes into the same folder. Deleting the chat removes its own workspace unless another attachment uses it.

Some files stay on the machine that holds them: a file over 256 MiB, a folder that adds more than 5,000 files or 1 GiB at once, a path over 2,048 bytes, and a file the machine cannot read. The workspace opened anywhere else lacks them, or has their last version that was sent. The chat's stream says so with `workspace.left_out`, once for each path and reason in a chat: `path`, `why` (`too_large`, `path_too_long`, `unreadable`, or `refused` for any other reason), `size` in bytes when it is known, and `response_id` when one of the chat's own turns found it. A machine names at most 50 paths a turn. From a person's own machine the stream sends `why` alone: `path` and `size` are in the chat's parts (`GET /ai/chats/{id}/parts`), and only while the chat never had another member than the machine's owner.

```bash
# Configure a strict always-on runtime environment with Palbase DB egress
curl -X PUT "https://<ref>.palbase.studio/ai/environments/ios-always-on" \
  -H "Authorization: Bearer $PALBASE_SECRET_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "mode": "always_on",
    "isolation": "strict",
    "runtime": { "vm_profile": "macos-xcode" },
    "network": { "egress": "restricted", "allow_palbase_db": true }
  }'

# Bind a chat to an encrypted standalone workspace (ws_...)
curl -X POST "https://<ref>.palbase.studio/ai/chats" \
  -H "Authorization: Bearer $PALBASE_SECRET_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "agent": "builder",
    "workspace_id": "ws_0123456789abcdef01234567"
  }'
```

```ts
// src/modules/builds/builds.service.ts
import { Injectable, Palbase } from "palbase/backend";

@Injectable()
export class BuildChats {
  /** What a turn published: a build's product, a screenshot, a report. */
  async firstArtifact(chatId: string, responseId: string): Promise<Response | null> {
    const [first] = await Palbase.ai.chats.artifacts(chatId, responseId);
    return first ? Palbase.ai.chats.artifact(chatId, responseId, first.id) : null;
  }
}
```

### Runtime environments

Configure named execution environments with `POST /ai/environments` or `PUT /ai/environments/{name}`:

- **`mode: "ephemeral"` (default):** auto-parks after idle timeout (15 minutes on Palbase's Linux machines) and evicts parked disks after 12 hours, while workspace blobs remain durable in the workspaces store.
- **`mode: "always_on"`:** forces `idle_timeout_seconds = 0` and bypasses idle parking and parked-disk eviction so long-running or low-latency environments stay warm.
- **`isolation: "strict" | "relaxed"`:** enforces minimum attested sandbox isolation on enrolled runners.
- **`network.allow_palbase_db: true`:** permits encrypted PostgreSQL connections (`SSLRequest` + TLS or PostgreSQL 17 direct TLS with verified SNI) from the sandbox to your project's Palbase databases (`*.db.<domain>:5432,6543`); cleartext PostgreSQL startups and SNI mismatches are refused.

**Workspace lifecycle and events.** File reads/writes, sync tokens, S3 access, and webhook events (`workspace.published`, `workspace.conflict`, `workspace.deleted`) are all served through the unified [Workspaces](https://palbase.studio/docs/backend/workspaces) module. When a chat hands off across targets (for example, between a managed Linux session and a self-hosted macOS runner), Palbase synchronizes the latest workspace revision securely so the new target picks up where the previous one left off.

### The workspace's environment

Managed Linux workspace sessions include Node 24, Python 3, git, a C toolchain, ripgrep, poppler, tesseract, and a headless browser (`CHROME_PATH`). On self-hosted Macs, turns run inside isolated VM profiles (`macos-xcode` for native `xcodebuild` / SwiftPM or `linux-vm` for Linux builds) — see [AI on Your Own Machines](https://palbase.studio/docs/backend/ai-machines).

### What the workspace's machine costs

A workspace's machine is `ai.workspaces` on the bill: $0.09681 an hour of the time a turn holds it, by the second, with no free hours, beside the models' tokens. The turns of one chat on one machine at once — an agent and its subagents — are counted once. A workspace of a `linux-vm` environment has a machine of its own, `ai.machines` on the bill: $0.2376 an hour of the time it is awake, by the second, from its first command until it sleeps after its idle timeout, a turn on it or not. In `GET /ai/usage` its time is a use of its chat at most an hour long (`machine_seconds`). A sleeping machine costs nothing, and so does a machine of your own. Their metrics are `ai.machines.seconds` and `ai.own_machines.seconds` ([Usage and limits](https://palbase.studio/docs/getting-started/usage-and-limits)), their prices on the [billing terms](https://palbase.studio/legal/billing).

From your backend, `Palbase.ai.decide` asks it, and `palbase ai:decide --input <text|json> --questions '<json>' [--model <model>]` from a terminal:

```ts
import { Palbase } from "palbase/backend";

const triage = await Palbase.ai.decide({
  input: "My invoice charged me twice, fix it today!",
  questions: {
    is_complaint: { yes: "The customer is complaining." },
    topic: { choose: ["billing", "shipping", "other"] },
    urgency: { score: ["low", "medium", "high"] },
  },
});
if ((triage.answers.is_complaint?.probability ?? 0) > 0.8 && triage.answers.topic?.choice === "billing") {
  console.log(`billing complaint, ${triage.answers.urgency?.level} urgency, ${triage.usage.input_tokens} input tokens on ${triage.model}`);
}
```

The project's default decision model is `decisionModel` in `Palbase.ai.settings.put` (`""`: the catalogue's), `--decision-model <model>|default` in the CLI, and **Decision model** in Studio's **Model routing**.

## An app's direct calls

An app — web, iOS, Android — may ask a text model (`POST /ai/client/ask`) or a decision model (`POST /ai/client/decide`, the body `POST /ai/decisions` takes) with the project's publishable key and a signed-in person's session, no template and no route of yours between. A template is still the way to keep a prompt, its model and its questions on the server; a direct call is the app's own prompt. Whether the project's apps may (`client_direct` in `PUT /ai/settings`) is on in a project made since 7 December 2026 and off — templates only — in every older one: turning it on is an owner's or an admin's, signed in as themselves (`403 person_required` for a key), and turning it off anyone's (`403 client_direct_off` for every direct call then). What holds a call, before any model is asked:

- **The person.** A signed-in account's session; never the publishable key alone (`401 authentication_required`), a guest's session (`403 anonymous_not_allowed`: anyone mints one) or the secret key (`403 server_key_on_client_route`: your server asks the routes above).
- **The models** an app may name (`client_direct_policy.models`, by name or alias): left empty, the catalogue's default text model and every decision model; another is `403 model_not_allowed`. `ask` takes `instructions`, `input`, `max_output_tokens`, a `response_schema` and `stream`, and runs no tool. A schema that closes every object (`additionalProperties: false`) and requires every property is held strictly by OpenAI's models; any other, the model is asked to follow.
- **A device proof**, where the project requires one (`client_direct_policy.require_attestation`): App Attest or Android key attestation, or Play Integrity for the package the project names (`android_package_name`). A call with none is refused whatever platform it says (`401 attestation_required`, `403 attestation_failed`). An `Origin` is no device proof — any script may send one — so a browser is let in by an `Origin` among `allowed_web_origins` only where the project says so too (`web_origin`; `403 origin_not_allowed` for another).
- **The person's allowance**, the one their chats, voices and template calls share ([Whose work it is](#whose-work-it-is)): a project that holds its people to no daily and monthly amount (`user_daily_limit_usd`, `user_monthly_limit_usd`, or the person's own quota) lets no direct call through (`403 user_limits_required`); a person whose AI is off is `403 user_ai_blocked`; one whose day or month is spent, or who made `client_direct_policy.requests_per_minute` calls in the minute (20 by default), `429 user_ai_limit_reached`.
- **Its size.** Everything the model is sent — instructions, prompt and `response_schema`, or a decision's input and its questions — is at most `max_input_chars` (16,000 by default), and the answer `max_output_tokens` (1,024 by default): past them, `413 input_too_large`. What the call may cost at most is held from the person's allowance whole before it is asked: one that would pass what they have left is `429 user_ai_limit_reached`.

Widening the policy — a model more, no device proof, browsers let in by their `Origin`, another Android package, more calls a minute, a larger input or answer — is an owner's or an admin's, signed in; narrowing it is anyone's. A direct call is billed as any call on the project's models, to its person (`kind: "decision"`, or a text use, in `GET /ai/usage`), and read to its end and billed though the app goes before its answer does. The direct calls' counters of a person are listed beside their templates' as `@direct`.

The app SDKs make these calls as the signed-in person — `pb.ai.ask`, `generate`, `stream` and `decide` in `palbase/web`, the iOS SDK and the Android SDK ([web](https://palbase.studio/docs/web/chats#asking-a-model-from-the-app), [iOS](https://palbase.studio/docs/ios/gateways#asking-a-model-from-the-app), [Android](https://palbase.studio/docs/android/ai#asking-a-model-from-the-app)) — and each refusal above is the SDK's error with the module's code. Whether apps may is `clientDirect` in `Palbase.ai.settings.put`, `--client-direct on|off` in the CLI, and **Apps ask models themselves** in Studio's **Model routing**.

A template asks a decision model too (`modality: "decision"`): its `questions` and its `model` (or `auto`) are locked in the version, its `prompt_template` renders the input from the app's `variables`, and the app's `POST /ai/client/templates/{name}/run` is answered `{ template, version, model, answers, usage }`. A body naming `questions` or `model` is refused (`400 template_parameter_locked`).

## A chat in an app

A chat reaches its members through a gateway declared with `chat: true`. When its first member joins, the gateway pipes the chat into its channel. From then on the **platform** writes the chat there itself: the members' messages, each answer as it is written, the tool calls, the approvals, the subagents' work and the advisor's readings. The backend is not in the stream. The channel keeps events for a day by default. Set `durable` to change retention. Your gateway's [authorization decision](https://palbase.studio/docs/backend/gateways#who-may-join) determines which retained events a member can replay. What a member does in the chat (a message, a yes or a no, a client tool's answer, stop) comes to the gateway as one of its messages, and the backend does it **as them**.

The example below allows every current member to read the whole conversation, including its retained events. Only use `history: "retained"` when that matches your membership policy. A time limit on replay covers the channel log. Check access independently when reading older parts or sending content from another source.

The chat API serves older parts at `GET /ai/chats/{id}/parts?limit=&cursor=`, a page at a time from its newest end back: the same parts the stream told, in their order, each under the id the channel told it under as it happened (`part_id`) and at the time it happened (`at`: when the platform's journal took it, RFC 3339 in UTC to the microsecond, `2026-11-28T06:36:15.321369Z`, the same as the channel told it, so a tool part's end minus its start is how long the call ran; a fork's history has none). A client that holds the channel's parts and pages of these keeps each one once: a numbered part by its `id`, an answer's text by its offset, as in the stream (the channel cuts an answer's text into other parts than a page does). A message or a turn the channel told again late, because it passed it before the platform recorded it, carries no `id` there, and a page tells it under its number. The last page reaches the chat's start and begins where a fork began. A client that already holds the channel's day passes the `id` of the oldest part it holds as `before=<id>`, and the first page starts just before that part, so the day is not read twice. Each page after it is read by its `next_cursor`. A call with both `cursor` and `before` is refused (`400`). A page reads `limit` of the chat's events (1 to 1000, 300 by default), or, with `turns=<n>` (1 to 20), back to where the chat's n-th turn before the cursor opens: `?turns=1` is the last turn whole, its opening first (a goal's turn opens at the goal's `turn_started`, any other at its start, the messages that began it right after), and `?turns=1&cursor=` of its `next_cursor` the turn before. Such a page says how many turns open in it (`turns`). One that would read more than 5000 events ends there with fewer, and its `next_cursor` reads on. A call with both `limit` and `turns` is refused (`400`). From a server, `Palbase.ai.chats.parts(id, { turns: 1, before })` reads the same page. A voice's end is in the pages under the id the channel told it (`vclosed:<voice>`). For a voice the engine lost, whose end its journal never says, it comes right after the voice's last part. Reading a page changes nothing. A client's `loadOlder()` reads the page before the oldest it holds, and `loadOlder({ turns: 1 })` the turn before it.

A tool call's answer is in the stream by its end: its last 16 KiB, with `omitted_bytes` saying what was left out. A build's log ends with what failed. A member who opens the call reads it whole at `GET /ai/chats/{id}/tool-calls/{callId}`, with secrets masked as the stream masks them. Your server reads a turn's tool calls as the engine committed them, arguments and results as they were, a page at a time, at `GET /ai/chats/{id}/tool-calls?turn=<responseId>&limit=&cursor=`. That is what a diff of the files the turn wrote is made of. A call that answered with pictures says how many (`image_count` on its tool part, and at `GET /ai/chats/{id}/tool-calls/{callId}`); the stream carries none of them, and the chat's members and your server read each one, as the model was shown it, at `GET /ai/chats/{id}/tool-calls/{callId}/images/{position}` (from 0, png, jpeg, webp or gif, a download; `Palbase.ai.chats.toolCallImage(chat, callId, position)` on your server). One the chat could not keep, one past the call's, and another chat's call's are `404 image_not_found`. A subagent's calls are read by its response (an agent part's `response_id`). A call the agent's harness ran itself on a machine of yours (`origin: "harness"`, see [AI on Your Own Machines](https://palbase.studio/docs/backend/ai-machines)) is read the same way; its answer is kept by its end, and `omitted_bytes` of the whole read says what was not kept. A project reads two of these, or of a chat's past pages, at once (`429 too_many_reads`).

```ts
// src/modules/support/support.gateway.ts
import { Authorize, Gateway, GatewayRefusal, OnFirst, Palbase, PalbaseError, Subscribe, z } from "palbase/backend";
import type { GatewayAuthorizeContext, GatewayContext, GatewayMessageContext } from "palbase/backend";

export const Say = z.object({ text: z.string().min(1).max(8000), clientId: z.string().max(64).optional(), delivery: z.enum(["next", "now", "later"]).optional() });
export const Said = z.object({ clientId: z.string() });
export const Decide = z.object({ approvalId: z.string(), approve: z.boolean(), reason: z.string().max(1024).optional() });
export const Answer = z.object({ callId: z.string(), output: z.string().max(16_000) });
export const Stopped = z.object({ stopped: z.string().nullable() });

// The ai module's refusals that are the member's own to act on, said to them by their code.
async function asMember<T>(work: () => Promise<T>): Promise<T> {
  try {
    return await work();
  } catch (e) {
    if (e instanceof PalbaseError && [403, 404, 409, 429].includes(e.status)) throw new GatewayRefusal(e.code);
    throw e;
  }
}

@Gateway("helpchat:{chatId}", { chat: true })
export class SupportGateway {
  // The chat's members, and no one else. A chat that is not there lets no one in.
  @Authorize()
  async enter(ctx: GatewayAuthorizeContext) {
    const chat = await Palbase.ai.chats.get(ctx.params.chatId).catch((e: unknown) => {
      if (e instanceof PalbaseError && e.status === 404) return null;
      throw e;
    });
    if (!chat?.members.some((m) => m.user_id === ctx.user.id)) return false;
    return { read: true, write: true, history: "retained" } as const;
  }

  // The chat into the channel, from its start.
  @OnFirst()
  async open(ctx: GatewayContext): Promise<void> {
    await ctx.pipe(Palbase.ai.chats.events(ctx.params.chatId));
  }

  @Subscribe("say", Say, { reply: Said })
  async say(ctx: GatewayMessageContext<z.infer<typeof Say>>): Promise<z.infer<typeof Said>> {
    const { text, clientId, delivery } = ctx.payload;
    const m = await asMember(() => Palbase.ai.chats.send(ctx.params.chatId, { text, clientId, delivery, as: ctx.user.id }));
    return { clientId: m.client_id };
  }

  // A call that waits for a person's yes: the member whose message began the turn says it.
  @Subscribe("decide", Decide)
  async decide(ctx: GatewayMessageContext<z.infer<typeof Decide>>): Promise<void> {
    const { approvalId, approve, reason } = ctx.payload;
    const as = ctx.user.id;
    await asMember(() => (approve ? Palbase.ai.chats.approve(ctx.params.chatId, approvalId, { reason, as }) : Palbase.ai.chats.deny(ctx.params.chatId, approvalId, { reason, as })));
  }

  // A client tool's answer, from the app of the member whose turn it is.
  @Subscribe("answer", Answer)
  async answer(ctx: GatewayMessageContext<z.infer<typeof Answer>>): Promise<void> {
    await asMember(() => Palbase.ai.chats.answer(ctx.params.chatId, ctx.payload.callId, ctx.payload.output, { as: ctx.user.id }));
  }

  // Any member stops the agent. What it wrote stays.
  @Subscribe("stop", z.object({}), { reply: Stopped })
  async stop(ctx: GatewayMessageContext<Record<string, never>>): Promise<z.infer<typeof Stopped>> {
    return { stopped: await asMember(() => Palbase.ai.chats.stop(ctx.params.chatId)) };
  }
}
```

```ts
// src/modules/support/support.module.ts
import { Module } from "palbase/backend";
import { SupportController } from "./support.controller";
import { SupportGateway } from "./support.gateway";

// The agent and its tools are values, declared as their files load: the controller's import brings them.
@Module({ controllers: [SupportController], providers: [SupportGateway] })
export class SupportModule {}
```

In the app, the member joins `SupportGateway` with the chat's id, and the handle holds the chat's state (`handle.chat`), which the generated client folds from what the platform writes: the messages and answers in order, the last turn, and what waits for this user. The member sends `say`, `decide`, `answer` and `stop` through the gateway, and a refusal arrives as its reason: `not_your_turn`, `too_many_messages`, `history_full`. See [Web Gateways](https://palbase.studio/docs/web/gateways#chat-gateways).

### A chat with no gateway

A chat has a channel of its own, `chat:<chat_id>`, and the platform writes its stream there from the chat's start unless your server put it elsewhere: every chat by default (`settings.auto_pipe_chats`, on unless set), or the one started with `live: true` where the setting is off. A chat read says the channel it is written into (`topic`). `chats.events(id).pipe(topic)` moves the stream into a gateway's channel, and the chat's own channel is then written no more.

Where the project lets its users reach their chats (`settings.clients`), a member joins the chat's own channel with their own session and no channel rule of yours: realtime asks the AI module at the join, and only the chat's members are let in, to read. The answer is trusted for a minute and asked again. A member taken out of the chat, a stream put into another channel, and `clients` turned off are told to realtime as they happen, which drops those joins then; a chat deleted ends its channel. A join that could not be decided again — the word lost, a client that stopped answering — is sent nothing more within two minutes of its last yes. Nothing is written there by a member: a chat's parts on its own channel are the platform's alone to say, and a stream is not put into another chat's own channel (`400 invalid_topic`). What they do goes to the chat's own routes, as themselves: a message (`POST /ai/chats/{id}/messages`), a yes or a no to their own turn's approval (`…/approvals/{approvalId}`), a client tool's answer (`…/tool-outputs/{callId}`), stop (`…/stop`).

The channel keeps the last ten minutes of the chat's parts. A member reads the chat's past at `GET /ai/chats/{id}/parts` and then hears it live, each part once (a part's `id`, an answer's text by its offset); one that drops and rejoins within those ten minutes after the last number it was sent (`config.log.after`) is given what it missed, in order and once. What a member is given back is not counted as realtime messages the first time; asked for again after the same number, it is. What is older is read from `GET /ai/chats/{id}/parts`. The channel's log has an hourly budget for each project, apart from your own durable channels': past it, or when the platform's log is full or out of reach, the parts are still told live but not kept, so a member that drops then reads them from `/parts`. One told before a member's join took hold is there alone: read `/parts` after each join (an answer's text is there once the journal took it), as the native SDKs do. Only the chat's stream is kept there: what your server broadcasts on a chat's own channel is told live alone. Every part on the channel carries `part_id`, the part's own id. An answer's text and its resets are placed by their offsets, in the order they come, and are never deduplicated by `part_id`: when another of the platform's servers takes the stream over, it tells the last few seconds of the answer again, the text cut otherwise and the resets with it, under `part_id`s told before. Those count as realtime messages. A part the journal told as it happened carries the journal's sequence as its `id`; an answer's text and its resets, a part told again late, a fork's history and a voice's end the platform recorded carry none. A part the channel cannot carry (past what one write to realtime takes even with a call's input and output cut, or one realtime refuses) is not lost: in its place the channel tells a `skipped` part under the same `id`, its `data` naming it (`part_id`, `type`, `seq`, `before_seq` and `after_seq`, or an answer's `response_id` and `offset`; `bytes`; `reason`: `too_large` or `not_taken`). Read it from a page: `GET /ai/chats/{id}/parts?before=<before_seq>` ends with it. Each part of the journal carries `at`, when it happened, the same on the channel and on a page; the answer's text the channel tells as it is written has none, and the `seen` part after it (`offset`, `bytes`) says when the journal took those bytes. The native SDKs do both in one call: `pb.ai.chats.stream(chatId)` on [iOS](https://palbase.studio/docs/ios/gateways#a-chat-with-no-gateway) and [Android](https://palbase.studio/docs/android/gateways#a-chat-with-no-gateway) tells the latest turn whole, then every part as it is told, and after a drop reads what it missed before it goes on.

| | A gateway (`chat: true`) | The chat's own channel |
|---|---|---|
| Who is let in | Your `@Authorize` checks membership at join, on renewal, on revalidation and before commands. | The chat's members, where `clients` is on. |
| What a member does | A message of the gateway's, which your backend does as them: your own checks run first. | The chat's routes, as themselves: the module's rules alone. |
| What the channel keeps | A day by default. The grant controls replay for each member. | Ten minutes, given back to a member who rejoins after its number; older is read by page. |
| Use it when | The app's chat has rules of its own, or more than the chat rides the channel (typing, presence). | The app only shows a chat and writes to it: no backend route is written for it. |

## Refusals

| Status | `error` | When |
|---|---|---|
| 400 | `advisor_tool_not_read_only` | The agent's advisor names an MCP server whose tool does not say it only reads (`readOnlyHint`), or a server none of whose tools say so. |
| 400 | `advisor_tool_waits` | The agent's advisor names an MCP server whose calls wait for a person's yes. |
| 403 | `server_only` | A user started a chat, or asked for what only the server reads (a turn's cost, a chat's pipe). |
| 403 | `not_a_member` | `as` names a user who is not a member of the chat. |
| 403 | `not_your_turn` | `as` decides or answers a turn another member began. |
| 404 | `attachment_not_found` | A message attaches a file that is not there, or one its writer may not attach. |
| 402 | `ai_payment_required` | The environment used this month's free AI and has nothing to pay past it with — it is on Free, its payment account is held or its month is at its limit — and it has no key of its own for the model's provider ([What it costs](#what-it-costs)). |
| 402 | `ai_budget_reached` | The project's monthly AI budget is spent, and it has no key of its own for the model's provider. |
| 403 | `forbidden` | A key or a token named `monthly_budget_usd` in the settings: an owner or an admin sets it, in Studio or with the CLI. |
| 409 | `history_full` | The project keeps as much chat history as it may. Delete chats to write again. |
| 409 | `attachment_changed` | A file changed while it was attached. Send the message again. |
| 409 | `too_many_members` | A chat holds 64 members. |
| 409 | `consent_required` | A chat with others in it was to be bound to a person's own machine, or another member put in a chat that runs on one, without that owner's word. The answer carries the sentence to show them (`text`) and its `version` ([The owner's word](https://palbase.studio/docs/backend/ai-machines#the-owners-word)). |
| 409 | `machine_owner_only` | On a chat that runs on a person's own machine, a goal was set or resumed, or a subagent written to, as anyone but that machine's owner. |
| 409 | `too_many_held` | The chat already holds 20 messages: those that wait for its turn to end (`delivery: "later"`) and, on a person's own machine, the other members'. This one was written and marked failed: send it again once those have been answered. |
| 409 | `chat_moved` | The chat was handed to another target while the call was made. Make it again. |
| 409 | `too_many_endpoints` | A project holds 32 endpoints. |
| 413 | `attachment_too_large` | A message's picture is over 5 MiB, or its file over 50 MB. |
| 413, 415, 422 | `unreadable_attachment` | A chat that works in no workspace was sent a file its agent would be given nothing of: one that is not a PDF, a picture, a Word, Excel or PowerPoint file or text (415), a picture past the 4 a message shows (413), or a file whose text cannot be read (422). |
| 415 | `unsupported_image` | A message's picture is not a png, jpeg, webp or gif by its bytes. |
| 429 | `too_many_messages` | The member sent as many messages this minute as the project allows. `Retry-After` says when to write again. |
| 503 | `billing_unavailable` | Palbase could not check the project's use of its models just now. `Retry-After` says when to try again. |

Each arrives as a `PalbaseError` with its `status` and `code`, its message said in words the caller can act on. A gateway turns the ones a member can act on into a `GatewayRefusal` with the same code, as `asMember` does above.

## Related

- [Gateways](https://palbase.studio/docs/backend/gateways): the channel a chat reaches its members on
- [Web Gateways](https://palbase.studio/docs/web/gateways): a chat's state in the browser
- [Event Hooks](https://palbase.studio/docs/backend/hooks): `ai.response.started`, `ai.response.completed` and `ai.response.failed` (a background response's end, and every chat turn's start and end), `ai.chat.started` (a member started a chat themselves), `ai.allowance.warning` (a person's allowance reached 80% of a window), `ai.goal.updated`, `ai.voice.started`, `ai.voice.closed`, `ai.voice.delegated`, `ai.secret_host_requested`, plus `workspace.published`, `workspace.conflict`, `workspace.deleted`
- [Workspaces](https://palbase.studio/docs/backend/workspaces): standalone encrypted workspaces, sync, S3 gateway and webhook events
- [AI on Your Own Machines](https://palbase.studio/docs/backend/ai-machines): runner pools of your own Macs and Linux machines, key rotation, environment variables and setup scripts
- [AI Variables & Secrets](https://palbase.studio/docs/backend/ai-env): the variables and secrets its sessions have, the hosts a secret may go to, a sealed value's rules, the hosts it asked for and who allows them
- [Secrets](https://palbase.studio/docs/backend/secrets): an HTTPS tool's signing secret
- [Row-Level Security](https://palbase.studio/docs/backend/row-level-security): what a tool finds as the chat's member
