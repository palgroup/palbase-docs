> The full documentation index: https://palbase.studio/llms.txt

# MCP Servers

Give your product a place in your users' AI assistants. A class with `@McpServer` is a server that Claude, ChatGPT, Cursor and other assistants connect to at your machine's address, by the [Model Context Protocol](https://modelcontextprotocol.io) (MCP). Each `@McpTool` method is something the assistant may do. The person signs in with **your** project's accounts, on your own sign-in page, and a tool runs as them.

To connect an assistant to your Palbase projects instead, see [Palbase in AI Assistants](https://palbase.studio/docs/getting-started/mcp).

## Quick example

```ts
// src/modules/orders/orders.mcp.ts
import { McpServer, McpTool, NotFound, z, type McpContext } from "palbase/backend";
import { OrdersService } from "./orders.service";

const Find = z.object({ customer: z.string().min(1).describe("The customer's name, or a part of it") });
const Cancel = z.object({ order: z.string().uuid(), reason: z.string().max(500) });

@McpServer({
  name: "Acme",
  instructions: "The orders of the signed-in shop. Find an order before changing it, and say its number.",
})
export class AcmeMcp {
  constructor(private readonly orders: OrdersService) {}

  @McpTool({ description: "Find the shop's orders by customer, newest first.", input: Find, readOnly: true })
  findOrders({ customer }: z.infer<typeof Find>, ctx: McpContext) {
    return this.orders.byCustomer(ctx.user!.id, customer);
  }

  @McpTool({ description: "Cancel an order that has not shipped. The customer is told.", input: Cancel, destructive: true })
  async cancelOrder({ order, reason }: z.infer<typeof Cancel>, ctx: McpContext) {
    const cancelled = await this.orders.cancel(ctx.user!.id, order, reason);
    if (!cancelled) throw new NotFound("no such order, or it has shipped");
    return cancelled;
  }
}
```

```ts
// src/modules/orders/orders.service.ts
import { Injectable } from "palbase/backend";

export interface Order {
  id: string;
  number: number;
  customer: string;
}

@Injectable()
export class OrdersService {
  async byCustomer(shop: string, customer: string): Promise<Order[]> {
    return [{ id: crypto.randomUUID(), number: 1042, customer: `${customer} (${shop})` }];
  }

  async cancel(_shop: string, order: string, _reason: string): Promise<Order | null> {
    return { id: order, number: 1042, customer: "Ada" };
  }
}
```

```ts
// src/modules/orders/orders.module.ts
import { Module } from "palbase/backend";
import { AcmeMcp } from "./orders.mcp";
import { OrdersService } from "./orders.service";

@Module({ providers: [AcmeMcp, OrdersService] })
export class OrdersModule {}
```

Release it, and your users add `https://<ref>.app.palbase.studio/mcp` — or `https://<your domain>/mcp`, once the machine [has a domain](https://palbase.studio/docs/machines/domains) — to their assistant. The class is a provider like any other: its module lists it, and it takes its dependencies by constructor.

## The sign-in page

An assistant sends your user to sign in at a page of **yours**. Say where it is, once, in Studio under **Authentication › Settings** or with the CLI:

```bash
palbase auth:settings:set oauth_login_url=https://app.example.com/connect
```

The auth settings also hold `oauth_resources`, the servers people may sign in to. You need not write it: a machine adds its own address, and its domains', the first time an assistant asks.

The page says who asks, takes the person's yes, and signs them in as your app does:

```ts
// src/lib/palbase.ts
import { createClient } from "palbase/web";

export const pb = createClient({ url: "https://k3xq81w4m.palbase.studio", publishableKey: "pb_k3xq81w4m_cZ8yX7wV6uT5" });
```

```ts
// src/connect.ts
import { pb } from "./lib/palbase";

/** What the page shows: https://app.example.com/connect?auth_request_id=… */
export async function whoAsks() {
  const request = await pb.auth.signInRequest();
  if (!request) return null; // Nobody was sent here by an assistant.
  const { app } = request;
  return {
    request,
    asks: app.host ? `${app.name} (${app.host})` : app.name,
    reaches: app.reaches,
    // The answer goes to a program on this computer: it can call itself anything, so say it in words.
    onThisDevice: app.returnsToThisDevice,
  };
}

/** The person pressed Allow and signed in: on to the assistant. */
export async function allow(email: string, password: string): Promise<string | null> {
  const request = await pb.auth.signInRequest();
  if (!request) return "This request has ended: start again from the assistant.";
  if (request.approvalRequired) await request.allow();
  const { data } = await pb.auth.api.login({ body: { email, password, auth_request_id: request.id } });
  const next = await request.complete(data);
  if ("mfaRequired" in next) return "Enter the code of your second factor.";
  window.location.assign(next.continueTo);
  return null;
}
```

Show the app's **host**, not its name alone: anybody can name a program "Claude", and only Anthropic answers at `claude.ai`. Nobody is sent on to an app they did not allow in this browser: without `allow()`, the sign-in or `complete()` is refused `auth_request_approval_required`, also where whoever sent them the link had allowed it already. Any sign-in your project has works here, by passing `auth_request_id`: [OpenID Provider](https://palbase.studio/docs/auth/openid-provider) has each of them.

Assistants introduce themselves by an address that describes them, so there is nothing to register. For one that cannot (Cursor and Gemini CLI, today), create a public [OAuth client](https://palbase.studio/docs/auth/openid-provider) and give your users its client id.

## `@McpServer(options)`

| Option | What it is |
|---|---|
| `name` | What the assistant shows, up to 100 characters. |
| `path` | Where it answers: `/mcp` unless you say otherwise. An app may have several servers, each at its path. |
| `instructions` | What the assistant's model is told before it calls anything: what the server is for, what to call first. |
| `version` | Your server's version, as the assistant shows it. |
| `auth` | What the person must have beside a sign-in, as on a route: `{ verifiedEmail: true }`, `{ permission: "orders.write" }`, `{ role: "admin" }`, `{ aal: "aal2" }` for a second factor. The app's own `auth` unless you say otherwise. `false`: nobody signs in, and `ctx.user` is `null` — a documentation server's. |
| `params` | Names the address may carry to narrow a connection: `["shop"]` takes `/mcp?shop=42`. A token signed in for such an address is good for that shop alone. Your tools read it in `ctx.params` and hold themselves to it. |
| `origin` | Where people reach the server, `https://mcp.example.com`, when it is neither the machine's address nor a domain of it: behind a proxy of yours, or off Palbase. Tokens are then good for that address alone. |
| `acceptsToken` | Which of your app's own API tokens (`AppConfig.tokens`) sign a program in here: `(token) => token.startsWith("acme_")`. None unless you say so. |
| `rateLimit` | Its limit per caller; the app's own unless you say otherwise. |

## `@McpTool(options)`

| Option | What it is |
|---|---|
| `description` | What the model reads to decide when to call it. Say what it does, what it answers, and what it does not do. |
| `name`, `title` | Its name for the model (the method's, unless you say otherwise) and for people. |
| `input` | An object's schema (zod, or any Standard Schema that says itself as JSON Schema). It is checked before your method runs; `.describe()` each field, the model reads it. |
| `output` | An object's schema: the answer is then sent as data beside its text. |
| `readOnly` | It changes nothing. Assistants call such a tool without asking the person. |
| `destructive` | What it changes may be lost for good. A tool that is not `readOnly` is taken to be, unless you say `false`. |
| `idempotent` | Calling it again with the same input changes nothing more. |

`readOnly` and `destructive` tell the assistant when to ask its person. They are not a guard of yours: check in the tool, as in any route, that the person may do what they ask.

Few tools, well described, work better than one for each route: a model chooses badly among a hundred.

## What a tool gets and answers

The second argument is the call's `McpContext`: `user` (who signed in), `client` (the assistant they connected, by its client id), `params`, `accessToken` (to call your project's own APIs as them), `requestId` and `signal`.

A tool runs as a route does. It is one transaction, undone when it throws, and [row-level security](https://palbase.studio/docs/backend/row-level-security) sees the signed-in person. A returned string is what the model reads, as it is; anything else is sent as JSON. An error you throw on purpose — `new NotFound("no such order")` — is told to the model with its code and words, so it can say or mend it. Any other error is told as a failure and logged, and its message stays in your logs.

## What keeps it safe

- A token is made for **one** server and opens nothing else: not your other routes, not your project's API. A token of your app is not taken by the server either.
- Each connection is a session of the person's. Ending the session, a password reset or a ban ends the assistant's access at its next request.
- The server knows its own address. A request that claims another is refused `421 misdirected_request`, so a token made for another server of yours cannot be spent here.

## Try it on your computer

Run the backend with your development environment's keys, and connect an assistant to it. The server adds its own `http://localhost` address to that environment's `oauth_resources`, which a production environment refuses.

```bash
palbase run -- bun dev
```

```bash
claude mcp add --transport http acme-local http://localhost:8080/mcp
claude mcp login acme-local
```
