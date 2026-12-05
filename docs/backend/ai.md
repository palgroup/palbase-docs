> The full documentation index: https://palbase.studio/llms.txt

# AI

`Palbase.ai` is the project's models and agents, from your backend. It answers one-shot questions (`ask`, `generate`, `stream`, `embed`, `image`), gives an agent tools that run on your machine, defines agents from each turn's context, and runs **chats**: conversations of the project's agents with the members your backend names. Every call is made with the app's secret key and is recorded with its cost. The models are the platform's, and nothing is configured to use them.

Every unguarded model call carries the project's secret key and runs from your backend. In apps, `palbase/web` (`pb.ai.templates`), the iOS SDK (`PalbaseAI`), and the Android SDK (`palbase-ai`) expose guardrailed, server-locked templates — plus `chats`, `sessions`, and `voice` in the native SDKs — while an app reaches a backend-orchestrated chat through one of your backend's [gateways](https://palbase.studio/docs/backend/gateways) and calls your routes for anything else.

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

Each takes `instructions`, `model`, `messages` (the conversation so far, in place of `prompt`), `metadata` (labels of your own, returned with the response) and `signal`. A `model` is a model's name (`"gpt-6-luna"`, below), or none for the project's default. There are no roles: a call names the model it runs on. `images` gives the question up to 4 pictures, each a file of the project's storage (`{ bucket, path }`), an https address (`{ url }`) or its bytes (`{ mediaType, data }`: base64 png, jpeg, webp or gif, up to 5 MiB each and 6 MiB together, kept in the project's storage while the question is answered, then deleted). A tool's pictures reach the model too. Once a response has ended, its `usage` says what it cost: `cost_nano_usd`, `usd`, and `cost_final` once nothing more of it can be settled. The question is asked with the secret key, so the model can be shown any file of the project's: check that a file is the user's own before you name it. `tools` and `maxToolCalls` give a one-shot answer the tools below, except a client tool, which only a chat has an app to answer.

### Naming a model

A `model` is a model's name, as a plain string — `"gpt-6-luna"`, `"claude-sonnet-5-5"`, `"gpt-6.1-terra"` — with no provider: the platform finds the one that serves it (your own key's, when the project connected one for it). `Palbase.ai.models()` lists the project's models, each with its `name`, the name to write, and its `display_name`, the name people read; `palbase ai:models` and Studio's **AI › Models & keys** list the same. A name the catalogue does not sell is refused with `unsupported_model`, which names the ones it sells. Left out, the project's default runs.

```ts
import { Palbase } from "palbase/backend";

const { chat } = await Palbase.ai.models();
const picked = chat.find((model) => model.name === "gpt-6.1-terra") ?? chat.find((model) => model.default);
const answer = await Palbase.ai.ask("Summarize this review.", { model: picked?.name });
```

A model Palbase no longer recommends is **deprecated**, never taken away: it stays in the catalogue, marked with the name of the model to use instead (`deprecated: { since, use_instead }`), and a call that names it runs on it as before.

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

## What it costs

The models answer with Palbase's own provider keys, unless the project connected a key of its own for the model's provider (`connectProvider`, or Studio's **AI › Models & keys**). A call under the project's own key is billed to it by the provider, and Palbase charges nothing for it.

Kimi K3.1 Pro (`kimi:kimi-k3.1-pro`, Moonshot AI) is answered only when a project names it: it is never the default. Moonshot's terms let it use what it is sent to improve its services: always on Palbase's key, and on a project's own key unless the project has agreed otherwise with Moonshot in writing. It always thinks, at `low`, `high` or `max` (`max` when none is named), and it reads pictures.

- **Each month brings $1.00 of Palbase's models free**, to each project: one dollar its environments spend together, whatever its plan ([Billing](https://palbase.studio/docs/getting-started/billing)). `GET /ai/spend` says what is left of it to the environment called: what its other environments have not spent.
- **Past it**, an environment of a project on Pay as you go pays at the provider's price and 10%, charged to the payment account that pays for its organization. One of a project on Free, whose payment account is held for a charge unpaid, or at its monthly limit is refused (`402 ai_payment_required`) until the month ends (UTC), or until the project is on Pay as you go and its account paid: it is served again within a minute.
- **A monthly budget.** An owner or an admin of the organization may set the most a project spends on Palbase's models in a month, in Studio's **AI › Settings** or with the CLI. Past it, calls to them are refused (`402 ai_budget_reached`) until the month ends or the budget is raised, and the organization's owners are emailed, once a month and budget. The project's key and its environment tokens cannot set it: what spends the money does not raise its own limit.
- A Free project's dollar and a budget hold as each use ends: a response is admitted with what the project has left, and one that would cost more, or is still running when it is reached, stops there with the error `ai_limit_reached` (a project with less than a cent left is at its limit: `402`). Responses running at once may each spend what was left, so the month may pass the limit by a little.
- **Pay as you go.** A paying project's responses — all its environments' together — are held, the same way, to what its payment account may still owe before it is charged — twice its threshold, less what it owes now; no more than the project's monthly limit still allows — and what is left of its free dollar. When less than a cent is left, calls are `402 ai_payment_required` until the account's charge is paid, which happens at once from its card.
- **Voice.** A voice session's model runs for as long as the session is open: an environment of a project on Free opens one on Palbase's models no more (`402 ai_payment_required`), one of a project on Pay as you go needs a dollar left of its budget and of what its account may still owe for each voice open, and an open one is closed (`ai_limit_reached`) when the project's free dollar, the environment's budget or that runs out. On the project's own OpenAI key it runs regardless.
- **A call stopped before finishing** (a turn stopped, a stream cancelled): when a provider does not report final token counts for an interrupted call, reasoning output is estimated conservatively and marked `estimated` (Studio: **Estimate**).
- **Each piece of AI work is billed once.** If a call is retried automatically after a transient failure, you are not double-billed for the repeat; spend, budgets, `/ai/usage`, and turn cost reflect a single call ([Billing](https://palbase.studio/docs/getting-started/billing#what-is-charged)). A turn you stop manually is billed for what it used before stopping.

`GET /ai/spend` says the month's spend at what it is billed, what is left of a Free project's dollar, the budget, and whether Palbase's models serve the project now (and if not, why). Studio shows the same on **AI › Models & keys**.

### Whose work it is

Each piece of AI work in a project is one person's, or the project's alone — what decides whose spend it is.

- **A turn is the work of the member who wrote the message that opens it**, with their own session. Another member who answers an approval or writes into the turn while it works does not make it theirs. A turn the project's server starts is the project's alone: its own message, a message it writes as a member (`as`), a goal, a trigger, an automation. A voice is the work of the member who started it; one the server starts is the project's. A template call is its user's, unless your server made it.
- **What counts.** What Palbase bills in the person's work, on Palbase's models and on the project's own provider key alike. A person's own Mac answering with their own CLI subscription costs the project nothing, so nothing of it is counted. A workspace's machine time belongs to no person.
- **Blocked, or a limit of 0, means AI is off for that person** (`PUT /ai/users/{user_id}/quota`: `blocked`, or `max_usd_day` / `max_usd_month` set to 0). Their messages, their messages to a subagent, the voices they start and their template calls are refused with `403 user_ai_blocked` ("AI is off for you in this project"), and so is a message of theirs written before and not yet given to the agent. A message the project's server writes as them is not their work, and goes. A template call your server makes for a user is refused when the user's own limits block them or set 0 (it would count on their counters); the project's default for its people does not apply to your server's calls.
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
| `subagents` | 16 at most: each a `name`, a `description` the agent reads to hand it work, and its own `instructions`, `model` and `tools`. `required: true` fails the turn when its part fails. What a subagent may do: [Subagents](#subagents-their-own-tools-no-shell-four-at-a-time). |
| `maxToolCalls` | The turn's tool calls, 1 to 10 000. Past it the agent is told it has no tools left, and answers. |
| `thinking` | `visible` shows the model's reasoning in the chat's stream as `thinking` parts. `hidden` does not ask for it. When the model's provider will not give it, the turn says so once: a `thinking` part with `unavailable: true`, the `model` and the provider's `reason`. One cause is an OpenAI organization not verified for reasoning summaries; Anthropic's models (`claude-sonnet-5-5`) and Kimi show theirs. |
| `toolOutputs` | When what a tool answered leaves what the model reads. `aged`, the default: once an output past 4 KiB is four messages old it is cut to its first three and last five lines, and the turn says where the whole of it is kept. A coding turn's prompts stay small. `window`: none is cut until the conversation nears the turn's window (`contextWindow`), the mark at which the platform compacts it, about three quarters of the window; past it they are cut before anything is summarised. It is for an agent that reads material and reproduces it: what it read stays before the model as it was read, and every step's prompt is billed for it. A subagent takes the agent's unless it says its own. |
| `advisor` | A second model that reads the agent's work and holds it to your rules: [The advisor](#the-advisor). |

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

### Subagents: their own tools, no shell, four at a time

A subagent has the tools its own entry names and no others: no shell and no workspace files — those are the agent's, which hands it the text it needs and takes back its answer. It runs on no machine of the workspace's: its tools run where they always do (your backend's, an MCP server's, HTTPS). The agent hands work to several subagents at once and goes on while they work: 4 at a time, and a subagent's own subagents one level down at most. `chats.sendToSubagent` messages one at work, and `chats.turnCost` counts what each spent.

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
| `chats.get(id)`, `chats.list({ member })`, `chats.delete(id)` | Reads a chat, lists them (a member's, or all), deletes one. A turn still running is stopped. |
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

`send` keys a message on its `clientId`: the same id sent again, a retry, is the same message, delivered once. One is made when you give none. `delivery` is for a message that comes while the agent works: `"next"` (the default) gives it the message at its next step, `"now"` cuts the step it is in.

**Writing as a member.** Without `as`, the server writes as itself, and decides any approval or tool call. With `as: userId`, it writes as that member and is held to their rules. The message is theirs and counts toward their messages a minute (`429 too_many_messages`). A turn another member began is theirs alone to decide or answer (`403 not_your_turn`). A user who is not a member is refused (`403 not_a_member`). A gateway does all of a member's work this way, as the member who sent the message.

**Events.** Every turn of a chat is an event of the project's: `ai.response.started` as it begins, whoever opened it (a member's message, the server's, the chat's goal), and `ai.response.completed` or `ai.response.failed` as it ends. A turn's event carries the chat (`chat_id`, its labels as `metadata`), the member it ran for (`user_id`, `null` for the server's), the labels of the message that opened it (`message_metadata`), whether it was the goal's (`goal_turn`, `goal_id`), and how it ended: `completed`, `failed` (its `error`: a `code`, a `message`, and whether asking again may help, `retryable`), `stopped`, or `budget_exceeded`. A turn that was `stopped` says who stopped it in `stopped_by`: `{ kind: "member", user_id }` for a member, themselves or your server acting as them (`as`); `{ kind: "server" }` for your server; `{ kind: "palbase", reason }` for a stop Palbase made itself: `handoff` (the chat was handed to another target `now`), `owner_left` (the owner of the machine it ran on left the chat), `goal_lapsed`, `permit_unbound` (its start could not be given its permit), and `chat_deleted` or `project_deleted` (seen only by a reader of the turn's end before the chat or project went: a deleted chat's turn has no event). A stop that met a tool's effect whose outcome is not known ends `failed_with_uncertain_side_effect` (an `ai.response.failed` with that code) and says who stopped it all the same. A stop from before Palbase kept who asked carries none. Take them with `@On("ai.response.completed")` ([Event Hooks](https://palbase.studio/docs/backend/hooks)). The chat's stream says the same on the turn's last part (`end`, `error`, `stopped_by`).

**Pictures and files.** A message carries files of the project's storage. `images: [{ bucket, path }]` are pictures the model is shown with it: up to 4 (as many as the model is shown at once), up to 5 MiB each, png, jpeg, webp or gif. A picture's type is read from its bytes, not its label, and anything else is `415 unsupported_image`. `files: [{ bucket, path, filename, contentType }]` are given to the agent with the message, up to 8, up to 50 MB each, by what their bytes are. A picture is shown, while the message shows fewer than 4. A chat that works in a workspace has each file in it before the agent reads the message, at `.palbase/attachments/<message id>/<filename>`, and gives its agent a file as Claude Code is given one's path: what the model sees itself comes with the message too (a picture, and a PDF of up to 10 pages, whole: every page as its text and as a picture), and everything else (a longer PDF, a Word, Excel or PowerPoint file, a CSV, a log, a zip) is read with the agent's tools as it needs: a log's end, a sheet's formulas, the pages of a PDF it is after. Nothing is drawn out into the conversation, where it would ride every step. A chat that works in no workspace has nothing else to read a file with: a PDF is given whole, and a Word, Excel or PowerPoint file (`.docx`, `.xlsx`, `.pptx`), or a text file such as a CSV, as its text, drawn out by Palbase: up to 400,000 bytes of it, each sheet of a workbook with its rows and dates. It refuses a file its agent would be given nothing of, such as a zip, an old `.doc`, or a fifth picture (`415`, `413` or `422 unreadable_attachment`). A message that carries pictures or files may have no words (`text: ""`): only one with neither is refused. The agent is told what each file is, how it was given and where. `filename` defaults to the path's last segment, and `contentType` to what storage says. A PDF is read by Claude and GPT models. A model reached through another provider's endpoint is told the PDF is there and that it cannot read it, and is given the other files' text as words. Each one is copied for the chat as the message is written, so the agent reads what was sent whatever later happens to the file, and the copy is deleted with the chat. The same bytes are kept once, and an object named twice (a picture that is also a file) is read once. Your server attaches any file of the project's storage, writing `as` a member or not: the decision is yours. A client, a member with their own session, attaches only a public bucket's files; a private bucket's file, even their own (`owner_id`), is attached by your server. Any other is `404 attachment_not_found`, the same answer as for a file that is not there. A message shows what it carries as `attachments` (images first): `kind` (`image` or `file`), `bucket`, `path`, `name`, `contentType`, `size`, `sha256`, and a file's `workspacePath` in a chat that has a workspace. The chat's members, and your server, read each one back at `GET /ai/chats/{id}/messages/{messageId}/attachments/{position}`. A fork begins with copies of what its history's messages carried, and its first turn shows the model the history's 4 newest pictures again.

**Budgets.** `send(id, { text, budget: { maxCostUsd: 0.5 } })` bounds what the turn that message starts may cost, its subagents' calls and its web searches counted. Past it the turn stops and ends `budget_exceeded`. A message into a turn already running takes that turn's budget.

**Settings.** `Palbase.ai.settings.put({ … })` sets what the project allows its chats: `userMessagesPerMinute` (1 to 600, 20 unless set), and `historyLimitBytes`, the chat history the project keeps: a free project at most 500 MiB, less if it says so; a project with paid rights keeps all of it (`historyLimitBytes` is `null`) unless it says a limit of its own, up to 1 TiB. Past it, a message is refused (`409 history_full`) until chats are deleted. `settings.get()` also says how much is kept now. `clients`, off unless set, lets a user's own session read and write the chats they are in at the project's address. The app SDKs read through it what a gateway does not carry — a chat's older history (`loadOlder`), a tool call's whole answer (`chatToolCall`), a workspace file or an attachment. A chat's live messages come through its gateway, or, for a chat left on its own channel, to the member's SDK itself ([A chat with no gateway](#a-chat-with-no-gateway)).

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
| `out_of_memory` | The turn ran out of memory; asked again it ends the same. A process stopped for any other reason ends `machine_restarted` | No |
| `model_output_invalid` | The model kept writing a tool call that could not be read | No |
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

What was said either way is the chat's: a `transcript` part of its stream for each line, and the same line in its history (`messages`, of `kind: "voice"`, with `voice: { id, role }`). The stream's `voice` part says when it began and when it ended. The end is told once, with its `close_reason` and `seconds`, whatever ended the voice: the person's connection was lost, the voice was closed, or the platform lost it (`lost`). A chat whose voice is live has its pipe written whether or not a turn is at work. A voice's start and end are the events `ai.voice.started` and `ai.voice.closed` (its `seconds` and `close_reason`).

## Workspaces

A chat attaches to an encrypted standalone workspace ([Workspaces](https://palbase.studio/docs/backend/workspaces)) via `workspace_id`. Workspace files are encrypted at rest in managed storage or BYOS under per-workspace keys, and isolated per session while mounted.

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

A workspace's machine is `ai.workspaces` on the bill: $0.09681 an hour of the time a turn holds it, by the second, with no free hours, beside the models' tokens. A parked machine costs nothing. Its metric is `ai.machines.seconds` ([Usage and limits](https://palbase.studio/docs/getting-started/usage-and-limits)), its price on the [billing terms](https://palbase.studio/legal/billing).

## A chat in an app

A chat reaches its members through a gateway declared with `chat: true`. When its first member joins, the gateway pipes the chat into its channel. From then on the **platform** writes the chat there itself: the members' messages, each answer as it is written, the tool calls, the approvals, the subagents' work and the advisor's readings. The backend is not in the stream. The channel keeps the chat a day (or what `durable` says), so a member who joins later, or was away, has all of it. What a member does in the chat (a message, a yes or a no, a client tool's answer, stop) comes to the gateway as one of its messages, and the backend does it **as them**.

The channel keeps a day of the chat. A chat opened later is read back at `GET /ai/chats/{id}/parts?limit=&cursor=`, a page at a time from its newest end back: the same parts the stream told, in their order, each under the id the channel told it under as it happened (`part_id`) and at the time it happened (`at`: when the platform's journal took it, RFC 3339 in UTC to the microsecond, `2026-11-28T06:36:15.321369Z`, the same as the channel told it, so a tool part's end minus its start is how long the call ran; a fork's history has none). A client that holds the channel's parts and pages of these keeps each one once: a numbered part by its `id`, an answer's text by its offset, as in the stream (the channel cuts an answer's text into other parts than a page does). A message or a turn the channel told again late, because it passed it before the platform recorded it, carries no `id` there, and a page tells it under its number. The last page reaches the chat's start and begins where a fork began. A client that already holds the channel's day passes the `id` of the oldest part it holds as `before=<id>`, and the first page starts just before that part, so the day is not read twice. Each page after it is read by its `next_cursor`. A call with both `cursor` and `before` is refused (`400`). A page reads `limit` of the chat's events (1 to 1000, 300 by default), or, with `turns=<n>` (1 to 20), back to where the chat's n-th turn before the cursor opens: `?turns=1` is the last turn whole, its opening first (a goal's turn opens at the goal's `turn_started`, any other at its start, the messages that began it right after), and `?turns=1&cursor=` of its `next_cursor` the turn before. Such a page says how many turns open in it (`turns`). One that would read more than 5000 events ends there with fewer, and its `next_cursor` reads on. A call with both `limit` and `turns` is refused (`400`). From a server, `Palbase.ai.chats.parts(id, { turns: 1, before })` reads the same page. A voice's end is in the pages under the id the channel told it (`vclosed:<voice>`). For a voice the engine lost, whose end its journal never says, it comes right after the voice's last part. Reading a page changes nothing. A client's `loadOlder()` reads the page before the oldest it holds, and `loadOlder({ turns: 1 })` the turn before it.

A tool call's answer is in the stream by its end: its last 16 KiB, with `omitted_bytes` saying what was left out. A build's log ends with what failed. A member who opens the call reads it whole at `GET /ai/chats/{id}/tool-calls/{callId}`, with secrets masked as the stream masks them. Your server reads a turn's tool calls as the engine committed them, arguments and results as they were, a page at a time, at `GET /ai/chats/{id}/tool-calls?turn=<responseId>&limit=&cursor=`. That is what a diff of the files the turn wrote is made of. A subagent's calls are read by its response (an agent part's `response_id`). A call the agent's harness ran itself on a machine of yours (`origin: "harness"`, see [AI on Your Own Machines](https://palbase.studio/docs/backend/ai-machines)) is read the same way; its answer is kept by its end, and `omitted_bytes` of the whole read says what was not kept. A project reads two of these, or of a chat's past pages, at once (`429 too_many_reads`).

```ts
// src/modules/support/support.gateway.ts
import { Authorize, Gateway, GatewayRefusal, OnFirst, Palbase, PalbaseError, Subscribe, z } from "palbase/backend";
import type { GatewayAuthorizeContext, GatewayContext, GatewayGrant, GatewayMessageContext } from "palbase/backend";

export const Say = z.object({ text: z.string().min(1).max(8000), clientId: z.string().max(64).optional(), delivery: z.enum(["next", "now"]).optional() });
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

@Gateway("support:{chatId}", { chat: true })
export class SupportGateway {
  // The chat's members, and no one else. A chat that is not there lets no one in.
  @Authorize()
  async enter(ctx: GatewayAuthorizeContext): Promise<GatewayGrant> {
    const chat = await Palbase.ai.chats.get(ctx.params.chatId).catch((e: unknown) => {
      if (e instanceof PalbaseError && e.status === 404) return null;
      throw e;
    });
    return chat?.members.some((m) => m.user_id === ctx.user.id) === true;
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
| Who is let in | Your `@Authorize` decides, per join. | The chat's members, where `clients` is on. |
| What a member does | A message of the gateway's, which your backend does as them: your own checks run first. | The chat's routes, as themselves: the module's rules alone. |
| What the channel keeps | A day (or what `durable` says), replayed to a member who joins later. | Ten minutes, given back to a member who rejoins after its number; older is read by page. |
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
- [Event Hooks](https://palbase.studio/docs/backend/hooks): `ai.response.started`, `ai.response.completed` and `ai.response.failed` (a background response's end, and every chat turn's start and end), `ai.goal.updated`, `ai.voice.started`, `ai.voice.closed`, `ai.voice.delegated`, `ai.secret_host_requested`, plus `workspace.published`, `workspace.conflict`, `workspace.deleted`
- [Workspaces](https://palbase.studio/docs/backend/workspaces): standalone encrypted workspaces, sync, S3 gateway and webhook events
- [AI on Your Own Machines](https://palbase.studio/docs/backend/ai-machines): runner pools of your own Macs and Linux machines, key rotation, environment variables and setup scripts
- [AI Variables & Secrets](https://palbase.studio/docs/backend/ai-env): the variables and secrets its sessions have, the hosts a secret may go to, a sealed value's rules, the hosts it asked for and who allows them
- [Secrets](https://palbase.studio/docs/backend/secrets): an HTTPS tool's signing secret
- [Row-Level Security](https://palbase.studio/docs/backend/row-level-security): what a tool finds as the chat's member
