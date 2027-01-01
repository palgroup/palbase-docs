> The full documentation index: https://palbase.studio/llms.txt

# Palbase in AI Assistants

Connect Claude, ChatGPT, Cursor, VS Code or Codex to Palbase, and your assistant works in your projects: it reads what your users did yesterday, drafts a coupon, turns a flag on, finds out why a release failed. It does so through one address, by the [Model Context Protocol](https://modelcontextprotocol.io) (MCP):

```text
https://mcp.palbase.studio/mcp
```

You sign in with your Palbase account in the browser, once per assistant. No key is copied anywhere.

## Connect

**Claude Code**

```bash
claude mcp add --transport http palbase https://mcp.palbase.studio/mcp
claude mcp login palbase
```

**Claude** (web, desktop and phone): open **Connectors**, press **Add**, then **Add custom connector**, and give it the address above. Claude finds the sign-in by itself. In a Team or Enterprise organization an owner adds it once under **Organization settings › Connectors**, and each member signs in with their own account.

**ChatGPT** (web): open **Plugins**, press the plus button, then **Add custom MCP server**. Give it a name, the address above as **Server URL**, and **OAuth**.

**Codex**

```bash
codex mcp add palbase --url https://mcp.palbase.studio/mcp
```

**VS Code**: `.vscode/mcp.json`

```json
{ "servers": { "palbase": { "type": "http", "url": "https://mcp.palbase.studio/mcp" } } }
```

**Cursor**: `.cursor/mcp.json`. Cursor names itself by a client id we registered for it:

```json
{
  "mcpServers": {
    "palbase": { "url": "https://mcp.palbase.studio/mcp", "auth": { "CLIENT_ID": "cursor" } }
  }
}
```

**Gemini CLI**: `~/.gemini/settings.json`, then `/mcp auth palbase` in a session.

```json
{
  "mcpServers": {
    "palbase": { "httpUrl": "https://mcp.palbase.studio/mcp", "oauth": { "enabled": true, "clientId": "gemini-cli" } }
  }
}
```

The sign-in page is Palbase's own. It names the assistant that asks, says where your answer goes, and asks for your permission each time an assistant is connected. You sign in there as you do in Studio: with GitHub, Google, a passkey, or your email and password. If you did not start a connection yourself, close it.

## What it does

The connection does what **your role** does, in every environment you can open, production included. A member's assistant cannot do what only an admin may, and there is no second set of permissions to keep.

| Ask for | What it uses |
|---|---|
| Which projects and environments do I have? | `list_environments` |
| How do I verify a webhook in Palbase? | `search_docs`, `read_docs` |
| Anything a module does: users, analytics, flags, campaigns, content, payments, storage, realtime, domains, support … | `search_operations` finds the call, `describe_operation` shows what it takes, `read` and `write` make it |
| How many people signed up this week, by country? | `run_sql`, which only reads |
| Why did the last release fail? | `read_logs` |

Your assistant reads with some tools and changes with one, `write`. Assistants ask you before a tool that changes something, unless you told yours not to: read what it is about to do, above all in production, where it takes effect at once.

**Releases** go the way they always do: a push to the branch a machine is tied to builds and releases it. From a conversation you follow a build, read why it was refused, release the branch's latest commit again, or go back to an earlier version.

## What it does not do

- **It does not change tables.** The schema is in your repository with the code that uses it, and a release changes the database ([Schema changes](https://palbase.studio/docs/backend/migrations)). Rows are read, added, changed and deleted.
- **It does not carry code.** Your assistant writes code in your repository; Palbase builds what you push.
- **It shows no secret, and takes no provider's key.** It lists the names of your secrets and sets new values, and never answers a value that is kept. API keys and access tokens are made in Studio. A payment provider or a store is connected on a page of ours: ask for it, and the assistant gives you a link that works once.
- **It runs no command in a machine.** A machine's environment holds your secrets. Run one with the CLI ([`palbase machines:exec`](https://palbase.studio/docs/machines/builds)).
- **It does not act as one of your users**: no sign-in, no message sent in their name.

## Hold a connection to one project

Add the project's id to the address, and the connection reaches that project and nothing else, whatever the assistant is asked:

```text
https://mcp.palbase.studio/mcp?project=<project id>
```

The id is in Studio's address when the project is open. Connect once for each customer or product you want kept apart.

## End a connection

**Account › Sessions** lists each assistant you connected, by its name, beside your browsers. End one there and it stops at its next request.

## A program, with no one signed in

A program — an agent on your server, a platform that builds apps — uses an [environment token](https://palbase.studio/docs/getting-started/access-tokens#environment-tokens) in place of a sign-in:

```bash
claude mcp add --transport http palbase https://mcp.palbase.studio/mcp \
  --header "Authorization: Bearer $PALBASE_TOKEN"
```

It reaches the token's one environment, for as long as the token lives, and does what the token's [permissions](https://palbase.studio/docs/getting-started/access-tokens#narrowing-it) name: a token with `analytics:read` and `flags:write` reads Analytics, changes flags, and is refused everything else with the name of the permission it lacks. The assistant is not even shown what the token cannot do.

An organization's access token (`pbo_`) and an account token (`pbu_`) are not taken here: they reach too much, for too long.

## Only the documentation

For an assistant that should know Palbase but touch nothing of yours, add the documentation alone. Nobody signs in:

```bash
claude mcp add --transport http palbase-docs https://mcp.palbase.studio/docs
```

## Your own product's MCP server

Your backend can offer the same to **your** users: they connect their assistant to your product and sign in with the account they have with you. See [MCP Servers](https://palbase.studio/docs/backend/mcp).
