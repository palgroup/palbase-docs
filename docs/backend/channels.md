> The full documentation index: https://palbase.studio/llms.txt

# Channels

> **Note:** A `palbase/backend` app declares its channels as [gateways](https://palbase.studio/docs/backend/gateways): `@Gateway` classes, typed end to end, which the generated clients join. This page is the realtime module's own declaration, `Palbase.realtime.putChannels`, for a backend that is not a `palbase/backend` app. A channel a gateway matches is the gateway's, whatever this declaration says.

A channel's name is a string a client chooses. Proving who you are says nothing about which channels are yours — a chat's `dm:alice:bob` must not be readable by every signed-in user who can spell it — so only the project says what its channel names mean. It **declares** them: a list of patterns, each saying who may join the channels it matches and what they may do there. **A channel no pattern matches belongs to no one**, and no client may join it.

## Quick example

Read the current declaration before editing it. This server-side example adds a read-only inbox pattern and preserves the other rules and their order. Supply the project URL and secret key from trusted server configuration. Keep both fixed for the entire operation.

```ts
import { createServer } from "palbase/server";

export async function addInbox(url: string, secretKey: string) {
  const server = createServer({ url, secretKey });
  const current = await server.realtime.getChannels();
  const version = current.headers.get("etag");
  if (!version) throw new Error("Missing channel declaration version");
  const rules = current.data.channels;
  if (rules.some(rule => rule.pattern === "inbox:{uid}")) return;
  const response = await fetch(new URL("/realtime/channels", url), {
    method: "PUT",
    redirect: "error",
    headers: { apikey: secretKey, "Content-Type": "application/json", "If-Match": version },
    body: JSON.stringify({
      channels: [
        ...rules,
        { pattern: "inbox:{uid}", kind: "owner", publish: false, state_read: false, state_write: false },
      ],
    }),
  });
  if (!response.ok) throw new Error("Channel update failed (" + response.status + ")");
}
```

With a server SDK that supports conditional updates, pass `headers: { "If-Match": version }` and the same `body` object to `server.realtime.putChannels`.

Studio's **Realtime › Channels** editor uses the same ordered declaration. `PUT /realtime/channels` replaces the whole list. Send the strong `ETag` from `GET /realtime/channels` as `If-Match`, including its quotes. A missing version returns `428`. On `412`, reload and review the latest rules before applying your edit again. If an editor cannot represent a field, update the editor before saving.

## Patterns

A pattern is `:`-separated segments, 255 bytes at most. A segment written `{name}` matches exactly **one** non-empty segment; any other segment matches itself.

| Pattern | Matches | Does not match |
|---|---|---|
| `lobby` | `lobby` | `lobby:2` |
| `board:{id}` | `board:7f3a` | `board`, `board:7f3a:cards` |
| `game:{id}:chat` | `game:42:chat` | `game:42`, `game::chat` |

The segment counts must be equal — so `user:{uid}` never swallows `user:42:secrets` below it — and a capture name appears once in a pattern.

## The two kinds

| Kind | Who may join | What they may do |
|---|---|---|
| `owner` | Only the signed-in user named by the pattern’s single `{name}` capture. | Listen. Grant `publish`, `state_read` and `state_write` independently. |
| `public` | Any signed-in user of this project. | Listen. The same three optional rights apply. |

An `owner` pattern has exactly one capture: `inbox:{uid}` is the user `uid`'s, so `inbox:usr_123` is joined by `usr_123` alone. Both kinds need a **signed-in user**: the access token each join carries is who the user is, and a client with no one signed in joins none of the project's declared channels.

Your backend is never refused: what it publishes and writes with the secret key ([Realtime](https://palbase.studio/docs/backend/realtime)) reaches every subscriber of the channel, whatever the declaration lets clients do there.

### Retention and replay

For both kinds, omitted write and state permissions default to false. The migration makes existing owner grants explicit. Read the server's declaration before applying an older configuration file.

Use `durable: true` to store broadcasts for 86,400 seconds. Set `log_keep_seconds` from 1 to 604,800 to choose the retention period. Storage and replay are separate choices. With `history: "none"` (the default) a subscriber receives new events only. Grant `history: "retained"` on a durable rule to allow replay of its retained events. Use a [gateway](https://palbase.studio/docs/backend/gateways#who-may-join) to limit replay to a particular membership.

Removing a durable rule, disabling retention or reducing its period requires an explicit review. The server returns `409` unless the write includes `confirm_retention_loss: true`. Rule changes govern future access. To delete a specific channel's log, use the separate end action in [Realtime](https://palbase.studio/docs/backend/realtime#revalidate).

## First match wins

The declaration is matched in order, and the **first** pattern that matches a channel decides it — including deciding no:

This excerpt shows the order of two entries in `channels`.

```json
[
  { "pattern": "room:announcements", "kind": "public" },
  { "pattern": "room:{name}", "kind": "public", "publish": true }
]
```

Put the narrow patterns before the wide ones: written the other way round, `room:{name}` would match `room:announcements` first and let everyone publish there. A channel an `owner` pattern matches for a different user is refused there and then — it does not fall through to a later pattern.

## The platform's channels

Use `reserved_prefixes` and `reserved_topics` from `GET /realtime/channels` to validate declarations. Both lists come from the server that enforces them. For example, the platform manages `support:`, `commerce_catalog:`, `palpay:checkout:`, `palpay:customer:` and `palpay:offers:`. Some of the channels the SDKs use are listed below.

| Channel | Who | What it carries |
|---|---|---|
| `flags:<ref>` | Any client of the project, signed in or not. | The notice that the project's flags changed ([Remote Config](https://palbase.studio/docs/backend/flags)). |
| `flags:<ref>:<user_id>` | That user. | The notice that their own values changed. |
| `roles:<ref>:<user_id>` | That user. | Their permission set. |
| `ai:sessions:<user_id>` | That user. | Which of their chats changed (`session.changed.v1`; read that chat again), for a live sidebar. |

All four are read-only: only the platform writes them. `ai:sessions` itself, the project's whole list, is no channel: its join is refused `server_only`. Your server reads the project's sessions.

One more channel is the platform's to decide only where the project declared nothing for it: `chat:<chat_id>`, a chat's own channel, where the AI module writes the chat's stream ([A chat with no gateway](https://palbase.studio/docs/backend/ai#a-chat-with-no-gateway)). The chat's members join it and read it, and no member writes on it. It keeps the last ten minutes of the chat's parts, given back to a member that rejoins after its number (not counted as realtime messages the first time); older parts, and any told live without being kept when the chats' log budget for the hour is spent or the platform's log is full or out of reach (one told before a member's join took hold is not sent to that member), are read from `GET /ai/chats/{id}/parts`. `chat:` is not a reserved namespace: a pattern of yours that matches (`chat:{room}`) decides the channel instead, as any declared channel is decided — whoever your rule lets in then reads the streams of the chats written there. One thing holds whatever the rule says: on a channel named `chat:<chat_id>` a client's broadcast of the event `chat` is refused (`forbidden`), since that is how the platform tells a chat's parts.

## When it changes

- The server checks open memberships again when the declaration changes. A project rule or gateway decision lasts at most 60 seconds. A token, session or explicit expiry can end it earlier.
- A definitive denial ends the affected membership. Request a new join after access is restored. The client can retry a temporary failure. A failed check never extends the previous deadline.

## Limits

The declaration holds **100 patterns** at most. What the project's clients may use — connections, joins and events per second, channels per connection — is set with `putLimits` ([Realtime](https://palbase.studio/docs/backend/realtime)).

## From the CLI

```sh
palbase realtime:channels:get --json > channels.json   # the declaration, as the document to edit
palbase realtime:channels:set --file channels.json
palbase realtime:limits:set max_connections=500
palbase realtime:broadcast room:42 message '{"text":"hello"}'
```

Keep the exported `etag` and edit the `channels` array in place. To approve a reviewed reduction in retention, add `--confirm-retention-loss` to the set command. See the [CLI reference](https://palbase.studio/docs/cli/reference#realtime).

## Related

- [Realtime](https://palbase.studio/docs/backend/realtime) — broadcasting and writing state from your backend
- [Web Realtime](https://palbase.studio/docs/web/realtime) — joining a channel in the browser
- [Remote Config](https://palbase.studio/docs/backend/flags) — what `flags:<ref>` carries
- [Authentication](https://palbase.studio/docs/backend/authentication) — the user a join's token names
