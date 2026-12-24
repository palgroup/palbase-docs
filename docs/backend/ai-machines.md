> The full documentation index: https://palbase.studio/llms.txt

# AI on Your Own Machines

A chat that works in a [workspace](https://palbase.studio/docs/backend/ai#workspaces) runs its agent's commands on a machine. By default that is one of Palbase's own Linux machines, and nothing is set up. When the work needs a machine of yours (a Mac that builds an iOS app, a Linux box with a GPU or a toolchain of its own), make a **runner pool**, enrol your machines into it with `palbase-agent`, and start the chat on that pool. You run the machines and decide how many there are. Palbase tells you what they hold. A chat with no workspace needs no machine: it runs on Palbase's own servers, one that names the cloud (`"compute": {"kind": "cloud"}`) too — a cloud machine is for a workspace's files. When such a chat's turn does run on a machine — a pool's, or a person's own with its Palbase engine or one of its CLIs — it works in a [folder of its own](#a-chat-with-no-workspace-works-in-a-folder-of-its-own) there.

Pools, keys and machines are managed through the API (with the secret key), from your backend (`Palbase.ai.pools`, `Palbase.ai.machines`) or with the CLI (`palbase ai:pools:create`, `palbase ai:pools:state`, `palbase ai:machines:cordon` and the rest below). Studio has no page for them.

```ts
import { Palbase } from "palbase/backend";

await Palbase.ai.pools.create({ name: "mac-builds", os: "macos", arch: "arm64" });
const minted = await Palbase.ai.pools.keys.create("mac-builds", { label: "mac-mini-1" }); // minted.key and minted.enrollUrl, said once
const state = await Palbase.ai.pools.state("mac-builds"); // machines, capacityTotal, capacityUsed, waiting
await Palbase.ai.machines.cordon(state.machines[0].id);
```

```sh
palbase ai:pools:create mac-builds --os macos --arch arm64
palbase ai:pools:keys:create mac-builds --label mac-mini-1
palbase ai:pools:state mac-builds
palbase ai:machines:cordon <machine id>
palbase ai:machines:delete <machine id>
```

## Pools

A pool is of one type: an operating system (`linux` or `macos`) and an architecture (`amd64` or `arm64`). A machine of another type cannot enrol into it. Keep Macs and Linux machines in pools of their own.

```sh
curl -X POST "https://<ref>.palbase.studio/ai/pools" \
  -H "apikey: $PALBASE_SECRET_KEY" -H "Content-Type: application/json" \
  -d '{"name":"mac-builds","os":"macos","arch":"arm64"}'
# → 201 { "id": "pool_…", "name": "mac-builds", "os": "macos", "arch": "arm64", "created_at": "…" }
```

A pool is named in the API by its id or its name. `GET /ai/pools` lists the project's pools, each with its machines, the sessions they take at once (`capacity_total`), the sessions they hold now (`capacity_used`) and the sessions waiting for a place (`waiting`). `DELETE /ai/pools/{pool}` deletes a pool with no machine left in it. One that still has machines is refused with `409 pool_not_empty`.

## Enrolling a machine

Each machine enrols with a single-use key. `POST /ai/pools/{pool}/keys { label? }` mints one and says it once, with where the machine enrols: `enroll_url`, and `enroll` (its `url`, and a `server_name` and `ca_certificate` when the door's certificate needs them). Install `palbase-agent` on the machine (the same binary on macOS and Linux, arm64 and amd64; it goes into `~/.local/bin` and needs no root):

```sh
curl -fsSL https://get.palbase.studio/agent/install.sh | sh
```

Save the key to a file on the machine, then enrol it:

```sh
palbase-agent enroll --url "$ENROLL_URL" --key-file pool.key --capacity 3
```

`palbase-agent enroll` installs the service that runs the agent (launchd on macOS, a systemd user unit on Linux), starts it and returns. On a machine with no service manager, such as a container, the machine is enrolled all the same and the command says its service was not installed: run `palbase-agent` there in the foreground, as the container's command.

When `enroll` has a `server_name`, add `--server-name <server_name>`. When it has a `ca_certificate`, save it to a file and add `--ca-file <file>`.

`--capacity` is how many sessions the machine runs at once: 1 or more, 1 when not given. Each session is one chat's workspace, so size it by what one build takes (on a 64 GB Mac, 3 to 6). The key is used up as the machine enrols. A key used a second time is refused, and so is a machine whose type is not the pool's. `GET /ai/pools/{pool}/keys` lists a pool's keys (never the key itself; `last_used_at` is when a machine last enrolled with one), and `POST /ai/pool-keys/{key}/revoke` revokes one nobody used. Your project's key never goes to the machine.

A session's files are kept on the machine under the agent's own state directory (`~/.local/state/palbase-agent/workspaces` on Linux, `~/Library/Application Support/Palbase Agent/workspaces` on macOS).

**A chat works in the agent's own copy, never in a folder of yours.** On a [person's own machine](#a-persons-own-machine) too, a chat's workspace is a folder the agent makes in that workspace root, and the agent refuses a workspace anywhere else: no chat is opened in a checkout you name and works on it in place. What a chat has of your work reaches it as a copy — the repositories its workspace names, or a [workspace](https://palbase.studio/docs/backend/workspaces) a folder of yours syncs to with `palbase-agent workspace sync`, which carries what the workspace's `.palbasesync` lets through — and what the chat changes, it changes in its copy. A session reads a folder of yours in place only where the machine's `session-policy.json` names it in `read_folders` ([below](#a-harness-is-confined-to-its-workspace)), and then reads it and never writes it. A policy that names the home folder or the agent's own state directory there, or a folder that holds either, does not read: no turn starts under it.

On a Mac, every command of a session runs in a sandbox of the session's workspace, whatever runs the agent: Palbase's own executor and a coding CLI alike. It reads the workspace, the session's own folders, the system and the build's toolchains, and nothing of the account's home, `/Users`, `/Volumes` or another session's workspace; it writes the workspace and the session's own folders alone ([what it reads and writes](#a-harness-is-confined-to-its-workspace)). A Mac that cannot make that sandbox for a turn (its session policy does not read, its session folder cannot be kept) does not start the turn: it ends `failed` with Palbase's sentence for it — `machine_unconfined` for a turn of Palbase's own executor, `harness_unavailable` for a coding CLI's — and the machine's owner reads why in its `last_error`. A Mac whose `palbase-agent` is older than this release would run Palbase's own executor's commands as the machine's account, with the home open, so it is given no turn of Palbase's own executor: the turn ends `failed` with `machine_unconfined`, and its owner reads in the machine's `last_error` to update `palbase-agent` (run its install command again). A coding CLI's turn on such a Mac is not affected by this. A background task a turn of Palbase's own executor starts runs on in the sandbox after the turn, as on Linux, so the session's next turn still reaches the server it started; it is ended before a coding CLI's turn starts on that workspace, and before a turn of another session given the same folder, and a turn whose workspace still has one that cannot be ended ends `machine_unconfined`. Before a coding CLI's turn, every process of the machine's account whose working folder is in the session's workspace is ended too, a terminal opened there included: asked to end first, and made to a second later. A Mac that cannot list its processes in time for that (no CPU to spare, or a working folder on a mount that does not answer) starts nothing of the turn and ends it `machine_overloaded`, which asked again may start; one that is only slow to list them is waited for. On Linux each session runs in a sandbox of its own. What a sandbox does not stop is below: put a machine into a pool only for work that may share it.

On a Mac, what a repository runs (a session's command, or a filter in the commit tool's sandbox below) can also read the environment of every process of the machine's account: macOS lets a process of an account read another's, and no sandbox profile refuses it. A session's open secrets are in its commands' environment for its turn, so a session on a shared Mac reads another session's open secrets while that one's turn runs. A sealed secret never enters an environment, and a Mac is given none. The agent itself keeps no secret in its environment or on its command line. The token of a turn's own tool server is in the environment of Codex alone, which takes it from nowhere else, and the agent tells Codex to leave it out of the commands it runs (Codex otherwise hands them every variable it has); Claude Code and Antigravity CLI read it from a file of the turn's own, and Gemini CLI from its session's start.

The commit tool, the diff and a subagent's tree are git run by the agent on the machine, inside a sandbox of the session's workspace on both systems, with no network: git and what it starts write inside the workspace alone, never the workspace's own folder, read no other session's files, and signal no process outside the sandbox. On a Mac they also read nothing of your account's data outside your home folder: not the folder macOS keeps for your account under `/var/folders` (Launchpad's database, Find My's, crash reports) and not what Homebrew or MacPorts keep for the services they run (`/opt/homebrew/var`, `/usr/local/var`, `/opt/local/var`: a database's files and logs). They read the system and the tools you installed (Xcode, Homebrew's `bin`, `lib` and `etc`). An agent's setup script runs in a sandbox that reads the same. On a Linux machine where `palbase-agent` runs in a container without sandboxing support they run in that container, where the session's commands run. A machine that can do neither does not run them. A repository's filters run there:

- **Git LFS**: a commit stores the pointer and keeps the object in the repository, where the repository has the filter in its own settings (`git lfs install --local`). A subagent's tree has the file where the object is kept, and its pointer where it is not: nothing is downloaded or asked for, and nothing fails for it.
- **What does not run**: hooks, a file system monitor, commit signing, an external diff or `textconv`, and a partial clone's fetch of an object it lacks. A command of the session's own runs them as its sandbox lets it.
- **What it leaves running** ends with it: on Linux everything it started; on a Mac everything that stayed in its process group, which the sandbox keeps it from leaving with `setsid`. A process it starts on a Mac through `posix_spawn` with a session or a group of its own lives on, inside the same sandbox (no network, writes inside the workspace alone, signals nothing outside), until it ends.

This holds from the agent `0.0.0-dev.40eca06` (published 2026-12-01), and every agent published after it. An agent's version names the commit it was built from, not a number that grows: a machine whose `agent_version` is the one `https://get.palbase.studio/agent/latest.txt` names runs the newest agent, which carries it, and running a machine's install command again updates it to that one. A machine whose agent is older runs the commit tool, the diff and a subagent's tree as the agent itself, so a filter a repository names runs there as the machine's owner, until the agent is updated.

**The workspace's folder.** Each session's workspace is a folder in the agent's workspace root, and nothing that runs in it — the session's commands, the harness, the harness's own sandbox — can put a link in that folder's place, which would have the next turn start in a folder of yours. On a Mac the agent keeps the root to folders: no file or link is made directly in it, by anything of your account (folders are made, moved and removed there as ever, and what is inside them is not touched). The root keeps this when the agent is gone: deleting it removes it with it, and a root you keep takes files again after `chmod -a "everyone deny add_file" <root>`. Run that same command before you go back to an older agent on the same root, or start an older one beside it there: an older agent checks its root by making a file in it, and on a root kept so it reports the workspace unusable. The root must be on APFS, or on another volume with access control lists: on exFAT or a network share it cannot be kept so, and every session on it fails at its start, naming the root. On Linux each sandbox mounts the workspace, and a mount is not moved; where the agent runs in a container without sandboxing, the commands run in that container with it.

**Links in a workspace.** The agent reaches every file of a workspace from the workspace's folder, held open, one name at a time: a link is followed only to where it stays inside the workspace and is named relative to it. A link that names its target by a whole path, even one inside the workspace, is not followed: reading or writing through it is refused (`path_escape`) with the link named, while the folder that holds it is listed, searched and synced as ever (a link is no file of the workspace's tree; git keeps its own in the repository). A folder or file a session swaps for a link while the agent works is refused at the moment it is met, never read or written where it points.

A writable subagent's own tree is cut with its repository's `node_modules` a relative link to the parent's. The subagent reads through such a link, and through any relative link of its tree, wherever it stays inside the session's workspace, as the parent's file tool does: reading, listing, searching and a glob pattern whose leading folders name it. It writes only inside its own tree: a write through that link is refused (`path_escape`).

### The network and secrets on your Linux machines

On a Linux machine of yours, a session's commands have no network of their own. The agent runs a proxy for each workspace, and that workspace's commands reach the internet through it alone: public hosts only, never your local network or the machine's own ports. A sealed secret stays in that proxy. The commands see a placeholder, and the proxy puts the value into a request to one of the secret's hosts. An open secret is in the command's environment, as on a Mac ([Sealed or open](https://palbase.studio/docs/backend/ai-env#sealed-or-open)). A placeholder sent to a host its secret does not allow is sent as it is, and the host is asked about ([Hosts asked for](https://palbase.studio/docs/backend/ai-env#hosts-asked-for)).

The machine configures standard proxy environment variables (`HTTPS_PROXY`) and its session certificate bundle (`SSL_CERT_FILE`, `NODE_EXTRA_CA_CERTS`) automatically for each command. Clients that bring their own certificate bundle should point to `$SSL_CERT_FILE` (see [Outbound proxy behavior](https://palbase.studio/docs/backend/ai-env#outbound-proxy-behavior)). HTTP and HTTPS reach allowed public hosts through the proxy; SSH and `git://` require explicit proxy configuration if needed.

The proxy requires Linux 5.14 or newer and `bubblewrap`. On an older kernel, or when `palbase-agent` runs inside a container without sandboxing support, sessions run without network access and receive open secrets only; the agent logs this at startup.

What a session's commands write is masked with the open values its turn's commands were given: a command's output, a background task's log, and a file read or searched through the agent. Three things are not masked:

- A value first given after a background task started is not masked as that task writes its log. It is masked when the log is read.
- After the agent restarts, a value is masked again once a command carries it.
- A workspace's changes (its diff) show files as they are. A value written into a tracked file goes with them.

A background task's output that can no longer be masked stops reaching its log, and the task's status says so. The next line the task writes may end it, as when a terminal closes.

On Linux, `palbase-agent` runs as a systemd user unit: stopping, restarting or updating the agent ends the background tasks its sessions started. On a Mac they keep running, and their output keeps being masked after the agent restarts: what masks a task's output lives as long as the task, and as long as anything the task started (even outside its process group) keeps writing to that output.

## Starting a chat on a pool

Name the pool when the chat is started:

```sh
curl -X POST "https://<ref>.palbase.studio/ai/chats" \
  -H "apikey: $PALBASE_SECRET_KEY" -H "Content-Type: application/json" \
  -d '{"agent":"ios-builder","pool":"mac-builds","workspace":{"repos":[{"repo":"shop-app","branch":"agent/42"}]},"members":[{"user_id":"usr_…","owner":true}]}'
```

Every turn of the chat runs on that pool's machines, and so does every fork of it. A pool the project does not have is `400`. A chat that names a pool works in a workspace. A chat that names none runs on Palbase's own Linux machines. When every machine of the pool is full, the session waits for a place. It shows in the pool's `waiting` until one frees or you add a machine.

## Scaling the pool

Palbase sends no signal to scale on. Your own loop reads the pool's state, as often as you like, and adds or removes machines. A run it misses is put right by the next one.

`GET /ai/pools/{pool}/state` answers:

| Field | What it is |
| --- | --- |
| `machines[]` | Each machine: `id`, `label`, `os`, `arch`, `state` (`online`, `offline`, `cordoned`), `capacity`, `used`, `idle_since` (null while it holds a session), `last_seen_at`, `registered_at`. |
| `capacity_total`, `capacity_used` | The sessions the pool's machines take at once, and hold now. |
| `waiting` | Sessions waiting for a place: parked until a machine of the pool has room. |
| `oldest_waiting_since` | Since when the oldest has waited (null: none waits). |

To grow, enrol another machine. To shrink, **cordon** a machine first: `POST /ai/machines/{machine}/cordon`, and it takes no new session while the ones it holds run on. Once its `used` is 0, `DELETE /ai/machines/{machine}` removes it from the pool. A machine not cordoned is refused with `409 machine_not_cordoned`, and one that still holds a session with `409 machine_busy`. `POST /ai/machines/{machine}/resume` lets a cordoned machine take sessions again. Nothing is lost when a machine goes: a workspace's files are kept in its store, not on the machine.

A loop of your backend's, run every minute:

```ts
// src/modules/builds/scale.ts
const base = process.env.PALBASE_URL!; // https://<ref>.palbase.studio
const key = process.env.PALBASE_SECRET_KEY!;

type Machine = { id: string; state: "online" | "offline" | "cordoned"; used: number; idle_since: string | null };
type PoolState = { machines: Machine[]; waiting: number; oldest_waiting_since: string | null };

async function call(method: string, path: string): Promise<Response> {
  const res = await fetch(base + path, { method, headers: { apikey: key } });
  if (!res.ok && res.status !== 409) throw new Error(`${method} ${path}: ${res.status}`);
  return res;
}

/** Adds a machine while sessions wait; cordons one idle for 15 minutes, and returns it once it holds nothing. */
export async function scale(pool: string, rent: () => Promise<void>, giveBack: (machineId: string) => Promise<void>): Promise<void> {
  const state = (await (await call("GET", `/ai/pools/${pool}/state`)).json()) as PoolState;
  if (state.waiting > 0) {
    await rent(); // a new machine, enrolled with a key from POST /ai/pools/{pool}/keys
    return;
  }
  const idleSince = Date.now() - 15 * 60_000;
  for (const m of state.machines) {
    if (m.state === "cordoned" && m.used === 0) {
      if ((await call("DELETE", `/ai/machines/${m.id}`)).status === 204) await giveBack(m.id);
    } else if (m.state === "online" && m.idle_since !== null && Date.parse(m.idle_since) < idleSince) {
      await call("POST", `/ai/machines/${m.id}/cordon`);
    }
  }
}
```

## A person's own machine

A machine can belong to one of your app's users: the Mac they work on, connected from your Mac app with `palbase-agent` inside it. Such a machine has an **owner**. Only its owner and your server run a chat on it, read its state and what is installed on it, pause it and remove it. A machine enrolled into a pool with your secret key has no owner and is the project's, as above.

A person's machine holds their folders and the CLIs they are signed in to, so Palbase keeps other people off it:

- It takes only the chats that name it. A chat on a pool, a subagent's run, and the work of a chat that names another machine never land on it.
- It is named by its id alone. A name is not an id: `machine_id` is `rnr_…`, and a machine that does not exist, belongs to another project or is someone else's is `404` for a signed-in user, with the same words for all three.
- What is installed and signed in on it (`harnesses`) is read by its owner and your server, and by no one else.

### Turning it on

**Let app users connect their own machines** is off until a person turns it on: an owner or an admin of the organization, in Studio (AI → Settings) or signed in to the CLI. A key or a token cannot (`403 person_required`). `user_machine_limit` is how many machines one user holds at most, 1 to 20, 3 unless you say otherwise. Turning it off again leaves the machines already connected where they are and mints no new key; lowering the limit removes nobody's machine.

Your server mints a key for a user whatever the setting says.

### Enrolling from the app

The signed-in user asks for a key, with their own session and no key of yours on the device:

```sh
curl -X POST "https://<ref>.palbase.studio/ai/machine-keys" \
  -H "apikey: $PALBASE_PUBLISHABLE_KEY" -H "Authorization: Bearer $USER_ACCESS_TOKEN" -H "Content-Type: application/json" \
  -d '{"os":"macos","arch":"arm64","label":"work-macbook"}'
# → 201 { "id": "rpk_…", "key": "rpk_….…", "owner": "usr_…", "pool_id": "pool_…",
#         "enroll": { "url": "https://…", "server_name": "…", "ca_certificate": "-----BEGIN CERTIFICATE-----…" } }
```

The key is said once and enrols one machine, ever. It waits fifteen minutes for its machine; unused by then it enrols nothing. A user who already holds `user_machine_limit` machines, a key still waiting counted as one, gets `409 machine_limit_reached`; with the setting off, `403 user_machines_disabled`. From your server, the same call with the secret key names the user: `{ "os", "arch", "owner": "usr_…" }`.

Your app carries `palbase-agent` and `palbase-session-engine` side by side (both are in the agent's release archive, `https://get.palbase.studio/agent/<version>/palbase-agent-<version>-<os>-<arch>.tar.gz`; `latest.txt` beside it names the version). It writes the key and the certificate to files only the user reads, enrols once, and then runs the agent for as long as the app is open:

```sh
STATE="$HOME/Library/Application Support/MyApp/agent"     # the app's own folder, mode 0700
palbase-agent enroll --embedded --state-dir "$STATE" \
  --url "$ENROLL_URL" --server-name "$ENROLL_SERVER_NAME" --ca-file "$STATE/enroll-ca.pem" --key-file "$STATE/enroll.key"
palbase-agent --state-dir "$STATE" --exit-on-stdin-eof     # started by the app, its stdin a pipe the app holds
```

`--embedded` writes the machine's configuration and identity into `--state-dir` and installs no service: the app starts the agent itself. With `--exit-on-stdin-eof` the agent stops when the app that holds its standard input quits or crashes, so nothing of it runs on in the background. The key file is spent once the machine has enrolled; delete it. The machine's name is its host name.

People's machines join a pool Palbase opens by itself for each type, named `user-machines-macos-arm64` and the like. It shows among the project's pools, and its state lists each machine with its `owner`. It is not a chat's `pool`, and no target names it: a person's machine is named one at a time. A pool of your own may be named so too: Palbase knows its own pools by its record, never by their name, and opens the people's pool beside yours under a name of its own.

### Reading a person's machines

`GET /ai/machines` answers the signed-in user's own machines, and `GET /ai/machines/{machine}` one of them:

| Field | What it is |
| --- | --- |
| `id` | What a chat's target names: `rnr_…`. |
| `name` | The machine's host name. |
| `owner` | The user it belongs to. |
| `state` | `online` (its agent was heard from in the last 90 seconds), `offline`, or `cordoned` (paused: it takes no new work). |
| `last_seen_at`, `registered_at` | When its agent was last heard from, and when it enrolled. |
| `harnesses` | The coding CLIs found on it, and whether each is signed in ([below](#claude-code-codex-gemini-cli-or-antigravity-cli-as-the-agent)); beside each signed-in CLI, what its plan has left (`limits`, `limits_read_at`: [below](#what-the-owners-plan-has-left)). |
| `pool_id`, `os`, `arch` | Its pool and its type. |
| `agent_version` | The `palbase-agent` build it runs, as it said at its last connect; `null` until it has said one. |
| `last_error` | For its owner alone: why its coding CLI last refused a turn, in the CLI's own words (`code`, `message`, `at`; [below](#when-the-cli-ends-a-turn)). Left out for your server, and where there is none. |
| `cli_records` | For its owner alone, and only while one waits: the coding CLI's own records of chats that were deleted and are still on the machine (`pending`, `state`, `message`; [below](#a-deleted-chat-takes-its-cli-record-off-the-machine)). |

Your server reads one user's with `GET /ai/machines?owner=usr_…`, all of them in one answer, and any machine of the project by its id. Without `owner` it reads every machine of the project — each person's and your own, whose `owner` is `null` — a page at a time: `limit` (1–100, 20 unless said), then `cursor`, the `next_cursor` of the page before, until a page answers none. The one heard from last comes first, a machine never heard from after every one that was, as the list stood when you read its first page: a machine heard from while you page is listed again after the rest, as it is now, so no machine is passed over — keep the later one. Read from the first page again for the machines in their order now. That is how you find the machines whose agent needs an update, whoever's they are. A signed-in person who asks reads their own machines alone.

Studio's **AI › Machines** lists every machine of the project the same way, the one heard from last first, and "More machines" reads the next page — a machine listed again stays where it was first shown, saying what it says now, and the pages shown are read again together: each machine's name, owner (or "The project"), state, os and agent build, with "Update palbase-agent" and the install command on a machine whose build is not the release channel's latest (builds name commits and have no order, so any other build is told to update) (`https://get.palbase.studio/agent/latest.txt`).

The list changes without a call. Palbase tells the user's own realtime channel, `ai_machines:<ref>:<user id>`, the broadcast `machines.changed.v1` whenever one of their machines enrols, comes online, goes offline, is paused, resumed or removed, reports other CLIs, or reads a new figure of what their CLIs' plans have left. It carries no data: read the list again. Only that user joins the channel and only Palbase writes on it, and what it tells is not counted as your project's realtime messages. The client SDKs do both for you and hand your app the list each time it changes ([Web](https://palbase.studio/docs/web/gateways#a-persons-own-machines), [iOS](https://palbase.studio/docs/ios/gateways#a-persons-own-machines), [Android](https://palbase.studio/docs/android/gateways#a-persons-own-machines)). A machine that stops without a word is told offline within about two minutes.

### Running a chat on it

A chat runs on a person's machine when its `target` names it: `{"compute": {"kind": "machine", "machine_id": "rnr_…"}, "executor": {"kind": "palbase"}}`, or an `acp` executor for the owner's own CLI. Your server gives the target when it starts the chat or hands it over (`POST /ai/chats/{chat_id}/handoff`). The owner hands a chat they are a member of to their own machine themselves, and takes it off again, back to Palbase's own machines, with the same call: nothing but owning the machine is asked of them. Nobody else names it. Another member of the same chat who asks is refused, with the answer a machine that does not exist gets.

**A chat on a person's machine answers its owner alone.** Only what the owner writes runs there: their own message, or one your server writes as them (`as`). It runs in the chat's workspace on the owner's machine — [the agent's own copy](#enrolling-a-machine), not a folder of theirs — and, with an `acp` executor, on the owner's own subscription to the CLI, which its provider means for its holder's own work.

- **Anyone else's message is held.** Another member's message is written to the chat, and nothing of it is given to the agent on the machine: `POST /ai/chats/{chat_id}/messages` answers `202` with `status: "held"` and, in `error`, a sentence your app can show as it is: "this chat is on Alice's Mac right now: only its owner's messages run there. Yours waits in the chat and is answered once the chat moves off it." Your server's own message, one it writes as another member, and a trigger's are held the same way. Every member reads the held message, with its sentence, in the chat's messages.
- **The owner moves the chat off the machine** in one step, a handoff to the default target, and the held messages are answered there: one at a time, the oldest first, each in a turn of its own and from its writer's allowance (your server's from nobody's). A message whose writer has left the chat by then is not answered, and says so. The chat can go back onto the machine afterwards.
- **A chat holds 20 messages.** One more is written, marked `failed` with a sentence that says so, and its `POST` answers `409 too_many_held`. A trigger that fires into a chat on someone's Mac for days does not become a long row of turns on the day the chat moves: each firing past the bound is that trigger run's failure.
- **A goal** runs on a person's machine only when it was set as the owner (`as`). One set as your server, or as another member, is paused before the chat moves onto the machine, with a reason that says why. Setting or resuming a goal there as anyone but the owner is `409 machine_owner_only`, and so is a message to a subagent at work there.
- **The owner leaves the chat**, or your server takes them out: a turn running on their machine is stopped first, and the chat goes back to Palbase's own machines before they are gone. What was held is answered there.
- **A fork** keeps the machine only when its owner is the fork's one member. A fork with others in it runs on the default target, and its owner hands it onto their machine themselves.
- **Your variables on it.** A session's commands get the project's variables that are no secret, as on any machine. They get your open secrets only while app users' work may use them (`open_secrets_for_app_users`), whoever started the turn — your server's turn too: what reaches a person's machine, that person reads. A Mac is given no sealed secret.

### Moving a chat while a turn runs

`when` in the handoff says what becomes of a turn at work. `idle`, the default, is refused with `409 turn_in_progress`. `after_turn` lets the turn end and moves the chat then. `now` stops the turn, moves the chat, and starts the turn again there:

- **The message that opened the turn is given to the agent again**, in a turn of its own on the new target and from the same writer's allowance. The agent still has what the stopped turn did, and is told to go on from there: to check a call that was cut short before making it again. The answer has `active_run_action: "parked_and_resumed"` and the new turn's id in `resumed_response_id`. The message keeps its id, and its `response_id` names the new turn. A `budget` the message was sent with is one budget for both turns: the new one has what the stopped one left of it, and when nothing is left the message is marked `failed` instead.
- **When the turn cannot start at once**, `resumed_response_id` is left out and the message reads `held`. Palbase starts it within seconds. On another person's machine it waits, as [anyone else's message](#running-a-chat-on-it) does, until the chat leaves the machine. Do not send a "go on" message of your own: it would be a second turn.
- **A turn waiting for an approval** moves with its question. **A goal** goes on with its next turn.
- **A turn nothing starts again** is answered `active_run_action: "stopped"`: its writer has left the chat, or the message was recorded on the machine the chat left.
- **A stop holds.** A turn a member or your server stopped is not started again by a move, and a stop while the message reads `held` ends its wait: the message is the stopped turn's again.
- **A message the turn had not read yet** is marked `failed` with a sentence that says so, and is sent again by its writer.

Automatic failover (`auto_failover`) starts the turn again the same way.

### The owner's word

A chat with others in it goes onto a person's machine only once that person has read what it means for their subscription. The personal plans of Claude Code, Codex and Antigravity CLI are, by their providers' terms, for their holder's own work: running someone else's request on a person's plan can get that person's account restricted or closed. Palbase runs only the owner's own messages there, and asks the owner to confirm they know. Gemini CLI runs on no personal plan ([below](#claude-code-codex-gemini-cli-or-antigravity-cli-as-the-agent)): on its owner's paid Gemini API key or enterprise licence, under that key's or licence's own terms.

When the owner hands a chat with others in it onto their own machine, the answer is `409 consent_required`, with the sentence to show them (`text`) and its `version`:

```json
{
  "error": "consent_required",
  "status": 409,
  "version": "mac-shared-2026-12-02",
  "text": "Others are in this chat. Only your messages run on your Mac, on your CLI subscription; theirs do not run here — they are answered in the cloud when you move the chat there. Using your subscription for someone else's work may break the provider's terms and get your account closed. Continue?"
}
```

Show the sentence as it is. When they confirm, send the handoff again with `"consent_version"` set to that `version`: the chat moves, and Palbase keeps their word with the chat, the version and the time. It is asked for again only when the sentence changes. A chat that is the owner's alone asks for nothing.

- **Your server cannot give it for them.** Its handoff of a chat with others in it onto a person's machine, and a failover policy onto one (`PATCH /ai/chats/{chat_id}/execution`), are `409 consent_required` until that owner's word is kept for the chat.
- **A chat with others in it is not started on a person's machine**: no word can be kept for a chat that does not exist yet. Start it without that target, and let its owner hand it over.
- **Putting another member in a chat that already runs on its owner's machine** asks for the same word: `PUT /ai/chats/{chat_id}/members/{user_id}` is `409 consent_required`, and nobody is added. The owner gives it with a handoff onto the machine the chat is already on, naming `consent_version`: the word is kept and nothing moves. Then add the member.

### Who is told what

| Who asks | What they read of the machine |
| --- | --- |
| Its owner | Everything: `name`, `state`, `last_seen_at`, `agent_version`, `harnesses` with what each CLI's plan has left (`limits`), `last_error` and `cli_records`. |
| Your server | Everything but `last_error` and `cli_records`. |
| Another member of a chat that runs on it | Its name and whether it is online, in `GET /ai/chats/{chat_id}/execution` (`machine_name`, `machine_status`: `online` or `offline`) and in the chat's summary (`machine_name`, `machine_online`, and `compute`: `mac` or `linux`, the kind of machine). No `harnesses`, and a paused machine reads `offline`. |
| Anyone else | Nothing. The machine is `404`, and it is in no list of theirs. |

A turn that fails on a person's machine tells the chat its error's code and one fixed sentence, "the turn failed on the machine this chat runs on" (a turn its coding CLI ended has a code and a sentence of its own: [below](#when-the-cli-ends-a-turn)): the machine's own words — a CLI that is missing or too old, its version, a path — would say what is installed there. A turn that ran there keeps that sentence in the chat's history after the chat has moved to another target. Your server reads the engine's own detail on the response (`GET /ai/responses/{id}`), and the owner reads which CLIs are installed and ready on the machine in their own list (`harnesses`).

The chat's channel tells its members when the machine changes, as it does for any machine: `session.machine_status` with `chat_id`, `machine_id` and `status` (`online`, `offline`, or `removed`), and `failover_at` when the chat moves by itself after a time offline. Every member of the chat hears it, the owner or not, so it says no more than the second row.

### A chat with no workspace works in a folder of its own

On a machine that keeps files between turns, `palbase-agent` gives each chat without a workspace a folder of its own. Claude Code, Codex, Antigravity CLI and the Palbase engine use the same folder for that chat on that machine. Each command runs in a sandbox that keeps other chats and the rest of the home directory out of reach. While the folder is local, nothing of it is synced. A machine with no workspace root or one that seals every tree at the end of a turn cannot keep this folder.

The agent's [setup script and variables](#environment-variables-and-secrets) apply in that folder as in a workspace. The setup script runs at the folder's top before the agent's first command, before a CLI starts, in the same sandbox a workspace's setup runs in: it may clone a repository and write its `.git`, which a CLI's own commands cannot while the CLI runs ([git](#a-harness-is-confined-to-its-workspace)). The folder's repositories are read after it, the agent is paused while it runs, and every other rule of [a harness's setup](#claude-code-codex-gemini-cli-or-antigravity-cli-as-the-agent) holds. When the agent's definition names a `folder` (`"folder": "repo"`), the agent works in that folder inside the chat's folder: the CLI starts there and the agent's commands and file tools are held to it, as in a workspace. The folder is a plain relative folder: an absolute one, one with `..`, or a link laid at its name is refused. The folder has no hold to remember that the script ran, so the script runs again before each turn there: write it so a second run finds its work done (`[ -d repo/.git ] || git clone … repo`). This needs a machine that holds an agent to its folder (a Mac, or Linux where bubblewrap runs) and a `palbase-agent` from this release on. An older agent is given the chat's folder alone: the agent works at its top and the setup script does not run there, as before; update `palbase-agent` (run its install command again).

#### Moving to the cloud

With `palbase-agent` `0.0.0-dev.3f3af98` or later, moving a chat with files to the cloud creates a workspace for that chat. The agent uploads the files and the next turn runs on a cloud machine, even if you requested `serverless`. When you move the chat back to the Mac, the agent syncs cloud edits into the original folder. An empty folder needs no workspace and the chat runs serverless.

If the Mac is offline, the handoff still succeeds. The response says `files_pending: true` and names the actual target in `target.compute.kind`. The files stay on the Mac until it can send them. Palbase tries again before the next cloud turn. Automatic failover can also leave files pending. When the machine owner leaves the chat, Palbase moves the chat without fetching files from that person's machine.

[Deleting the chat](#a-deleted-chat-takes-its-cli-record-off-the-machine) removes its folder and the workspace created by the move. A workspace you supplied or shared with another chat stays in the project.

### A deleted chat takes its CLI record off the machine

When a chat whose turns ran through Claude Code, Codex, Gemini CLI or Antigravity CLI on a machine is deleted, the delete also removes that CLI's own record of the chat's session from the machine: Claude Code's transcript and its folder, Codex's rollout files and its entries in Codex's thread list (in Palbase's Codex home, `~/.palbase/codex`, and in `~/.codex` for a chat whose turns ran before the agent kept them there), Gemini CLI's session file, and Antigravity CLI's folder of the chat (`~/.palbase/antigravity/<session>`, where it keeps that chat alone: its conversation, its transcript and what it made), whole. Only the record of that chat's session goes; the CLI's other sessions, its settings and its prompt history are not touched, and the machine's agent decides where each CLI keeps its records: the request names only the CLI and the session.

The agent removes [the original folder](#a-chat-with-no-workspace-works-in-a-folder-of-its-own) on each machine, including a folder that has since synced with the cloud. If a turn is still using the folder, the agent removes it when that turn ends.

A conversation a chat leaves behind on a CLI goes the same way without waiting for the delete: when the chat moves away and back, the CLI begins a conversation of its own, and the one the chat had there before is taken off the machine once the new one replaces it.

A machine that is off keeps the work until it connects, then does it once. A machine whose `palbase-agent` is older than this release is not asked (an agent that old would end its connection on a request it does not know): the work waits until it is updated, and `cli_records` on the machine says so (`state` `waiting_for_agent_update`). If the agent could not remove a record, Palbase asks again with a growing wait and the machine's `cli_records` (`state` `failing`) carries the agent's own words in `message`. `waiting_for_machine` is a machine that is off. A machine that is deleted takes its waiting work with it.

### Pausing and removing

The owner, or your server, pauses a machine with `POST /ai/machines/{machine}/cordon` (it takes no new turn; what it holds runs on) and lets it work again with `…/resume`. `DELETE /ai/machines/{machine}` removes a paused machine that holds nothing, as for a pool's machine. `DELETE /ai/machines/{machine}?now=true` removes it whatever it is doing: its agent is cut off at once and cannot connect again, and a turn running on it ends failed with the code `machine_removed`.

A chat that still names a removed machine says so: `machine_status` is `removed`, its members hear `session.machine_status` with `removed`, and a message sent to it fails with `machine_removed` until the chat is handed to another target. The same Mac comes back only by enrolling again with a new key, as a new machine with a new id.

**When the owner's account is deleted**, their machines are removed that way, at once: a turn running on one stops, the agent is refused from then on, the keys they had not used yet enrol nothing, and the chats that named the machine say it was removed.

## Environment variables and secrets

Every command of every session of the project's agents has the project's variables, on every pool: Palbase's Linux machines and your own Linux and Mac machines. They are masked wherever a transcript would show them. A secret also says where it may go: the hosts a request may carry it to, where in that request it is put, and whether it is sealed or open ([AI Variables & Secrets](https://palbase.studio/docs/backend/ai-env)). A sealed secret is a placeholder in a command's environment, and the proxy beside the machine puts its value in only on a request to one of its hosts: Palbase's Linux machines have that proxy, and so do your own Linux machines whose agent runs it; a Mac has none, and neither has a Linux machine whose agent does not run it (an older agent, or one without bubblewrap), so a command there gets the variables that are no secret and the open secrets, and no sealed secret (the agent is told which key was not set, and why).

```sh
curl -X PUT "https://<ref>.palbase.studio/ai/env/NPM_TOKEN" \
  -H "apikey: $PALBASE_SECRET_KEY" -H "Content-Type: application/json" \
  -d '{"value":"npm_…","secret":true,"hosts":["registry.npmjs.org"]}'
```

A name is upper-case letters, digits and `_`, starting with a letter. `PALBASE_AI_…` is reserved. A value is up to 32 KiB, and a project sets up to 256 variables. A value is sealed where the sessions run and is never answered again, nor logged. `GET /ai/env` lists the names, whether each is a secret, its hosts, where it is put, whether it is open, and when each was set. `DELETE /ai/env/{key}` removes one. From your backend: `Palbase.ai.env.set("NPM_TOKEN", value)`, `Palbase.ai.env.list()`, `Palbase.ai.env.unset("NPM_TOKEN")`. With the CLI, give the value on standard input so it never sits on a command line: `palbase ai:env:set NPM_TOKEN --value-stdin < token.txt`, and `palbase ai:env:unset NPM_TOKEN`. A secret's hosts, its class and the rest, from your backend and the CLI: [From your backend and the CLI](https://palbase.studio/docs/backend/ai-env#from-your-backend-and-the-cli).

On a machine of yours a value reaches that machine, and the session's commands read it there. Give a pool's machines only what their work needs.

**An agent's own.** An agent's definition carries its own variables (`env`, 64 at most) and a **setup script** (`setup`), which each of its sessions runs once at its start, before the agent's first command, on every pool. Use it to install what the work needs (`brew bundle`, `npm ci`) on a machine you did not prepare. A chat with no workspace on a machine runs it in [its own folder](#a-chat-with-no-workspace-works-in-a-folder-of-its-own) there, before each turn.

```json
{
  "instructions": "You build the iOS app and fix what fails.",
  "model": "claude-sonnet-5-5",
  "env": {
    "SENTRY_AUTH_TOKEN": { "value": "sntrys_…", "hosts": ["sentry.io", "*.sentry.io"], "inject": ["header"] },
    "CONFIGURATION": { "value": "Debug", "secret": false }
  },
  "setup": "brew bundle --file=Brewfile && bundle install"
}
```

Each variable of `env` is a value alone, or an object that says what it says of itself, as a project's variable does: `{ "value", "hosts", "inject", "open", "secret", "acknowledge_open", "acknowledge_guessable" }`.

- **A value alone** is a sealed secret with no host yet. Its value follows a sealed value's rules: 8 bytes at least, with no line break, and one a person may have chosen only with `"acknowledge_guessable": true` ([A sealed value](https://palbase.studio/docs/backend/ai-env#a-sealed-value)). A short value that is no secret, such as `"Debug"`, is refused written alone (`400 secret_unusable`): write it with `"secret": false`.
- **`"secret": false`** is a variable that is no secret: the agent reads it as it is, with no hosts and no class, and none of those rules apply. Making a secret the definition kept no secret takes `"acknowledge_open": true`, as making one open does: the agent reads it from then on. Making one the definition kept open or no secret sealed again takes its value in the same write (`400 value_required`): only a value given is judged.
- **`hosts` and `inject`** are a sealed secret's ([Hosts](https://palbase.studio/docs/backend/ai-env#hosts), [Where a secret is put](https://palbase.studio/docs/backend/ai-env#where-a-secret-is-put)). **`"open": true`** makes it one the agent reads as it is, written with `"acknowledge_open": true` the first time ([Sealed or open](https://palbase.studio/docs/backend/ai-env#sealed-or-open)).

A host one of these secrets is sent to and not allowed for is asked about as a project variable's is. Allow puts the host on the project's list of the agents' allowed hosts, beside the definition's `env.<KEY>.hosts`, without changing the definition; deleting the agent deletes them ([Agents' allowed hosts](https://palbase.studio/docs/backend/ai-env#agents-allowed-hosts)). The variables and setup script of one definition are prepared once for the sessions that use them, at their first turn in a workspace. A chat started with a definition of its own that has variables or a setup script gets its own, as each version of an agent does: one per chat, shared with the chat's forks, never with another chat whose definition holds the same values, and forgotten after a week unused. Each takes a few calls at that first turn, before the agent's first command; a backend that starts many chats with definitions of their own pays that once per chat. In a backend's `Palbase.ai.agent(name, define)`, the same entry is `{ value, hosts, inject, open, secret, acknowledgeOpen, acknowledgeGuessable }`:

```ts
// src/modules/builds/builder.agent.ts
import { Palbase } from "palbase/backend";

export const builder = Palbase.ai.agent("builder", () => ({
  instructions: "You build the iOS app and fix what fails.",
  env: {
    SENTRY_AUTH_TOKEN: { value: process.env.SENTRY_AUTH_TOKEN!, hosts: ["sentry.io", "*.sentry.io"], inject: ["header"] },
    CONFIGURATION: { value: "Debug", secret: false },
  },
  setup: "brew bundle --file=Brewfile && bundle install",
}));
```

An agent's variables sit beside the project's: give them names of their own. Palbase keeps a definition's values sealed with your project's own key, never readable in its database, and opens them only for the sessions that run with them. A value is never answered again: an agent read back (`GET /ai/agents/{name}`) shows each name with an empty value. An agent written back with an empty value keeps the value it has, so a definition read, changed and put again loses nothing. What such a kept secret says of itself (its hosts, where it is put, its class, whether it is a secret) is changed without its value by a person alone: an owner or an admin signed in to Studio or the CLI. A key or a token is refused it (`403 person_required`) and gives the value with the change instead; rolling an agent back to a version that says otherwise is a person's too ([Who changes where a secret goes](https://palbase.studio/docs/backend/ai-env#who-changes-where-a-secret-goes)). A new name needs its value. Each definition's variables and script are written once, where its sessions run: an agent the project keeps as it is published or rolled back, an agent your backend defines at each turn (or a chat's own definition) at its first turn. Two definitions that differ, such as two chats' own or a version a chat stays on and the one published, never share them: each turn runs with its own definition's.

## Claude Code, Codex, Gemini CLI or Antigravity CLI as the agent

A chat on a machine of yours can run its turns on the CLI that machine's owner is signed in to (Claude Code, Codex, Gemini CLI or Antigravity CLI) instead of Palbase's own engine. The model is then the owner's own subscription's (Gemini CLI's, their own API key's or licence's): Palbase bills no model use for those turns. Gemini CLI runs on a paid Gemini API key or an enterprise licence alone: since 2026-06-18 Google no longer serves it to a Google AI Pro, Ultra or free sign-in, so a Gemini CLI signed in with a personal Google account runs no turn. The chat's `target` says so: its `executor` is `{"kind": "acp", "harness": "claude-code"}` (or `"codex"`, `"gemini-cli"`, `"antigravity"`) and its `compute` a machine or a pool of yours, given when the chat is started (`POST /ai/chats`) or moved (`POST /ai/chats/{chat_id}/handoff`). `GET /ai/chats/{chat_id}/execution` answers the chat's target and, under `harnesses`, the CLIs its machine has. Palbase calls such a CLI a **harness**.

A harness works as the chat's agent. It is given, at each turn:

- **The chat's conversation.** A chat is one session wherever its turns run: on Palbase's servers, on the machine's Palbase engine, or on any of its CLIs, on any model. A CLI that begins a conversation of its own — the chat's first turn on it, or the first after the chat moved to it from anywhere else, or back to it — is handed the session's earlier turns before the message, as text that says who said what: the summary Palbase keeps for the oldest turns and every turn after it, a picture or a file named by what it is (never by an address of your storage), up to 200,000 bytes, the middle left out past that with a line that says so. The pictures and files those turns shared go with them: Palbase reads each by the address its turn keeps — as a turn on its servers reads them — and puts it on the machine, in the folder of the turn's own files, and the CLI is told where they are, oldest first, after the turns. The 16 newest are given, in up to 4 MiB beside the rest of the turn; one past that, or whose address has expired (seven days after it was shared), is named with why, never put there. A CLI that goes on in its own conversation — the same CLI on the same machine, with no move since — is not handed them again: its conversation holds them. A model changed on the same CLI goes on in the same conversation.
- **Its folder, when the chat has no workspace.** The CLI is started in the chat's own folder on the machine ([below](#a-chat-with-no-workspace-works-in-a-folder-of-its-own)), never where `palbase-agent` was started (`/` for an agent macOS starts at login), and is confined to it as to a workspace. When the agent's definition names a `folder`, the CLI starts in that folder inside the chat's folder, after the setup script has run there.
- **The agent's tools.** Your backend's tools, your HTTPS tools, your MCP servers' tools and your app's client tools are listed to the harness by one MCP server, named `palbase`, that the agent on the machine serves on the loopback address for that turn alone. A call of one is not run on the machine: Palbase runs it as it runs any call of the chat (a backend tool runs in your backend, the agent's `max_tool_calls` counts it, a tool that asks for approval asks for it) and the harness's call returns the answer, its text and its pictures. A harness is held to the tools the agent declares: a call of any other is refused by Palbase, whatever the machine sent.
- **The agent's instructions.** Claude Code takes them appended to its own system prompt, read again at each turn. Codex takes them as its developer instructions, on its command line: on that machine a list of its processes shows them, and past 64 KB they lead each turn's message instead. Gemini CLI has no place for them beside its own prompt, and Antigravity CLI none when it runs headless, so they lead each turn's message there.
- **The agent's setup script and environment.** The setup script runs in the workspace, or in the chat's own folder when it has no workspace, before the harness starts, as it runs before an agent's first command. The harness is started with the project's and the agent's variables that are no secret, and with the open secrets. It is given no sealed secret, on a Linux machine with the proxy too: a harness's own requests do not pass that proxy. A key that was not set is named to the harness with why, and so is a setup script that failed. Every value the harness was started with is masked in what it says and in what its tools print, before any of it leaves the machine. The harness keeps the machine owner's home folder, where its sign-in is (Codex keeps a home of Palbase's that holds their sign-in alone, below). A setup script, and a backend answer's script, have a `$HOME`, a temporary folder and package caches of their own, in a folder of the machine's that no command of the agent's reads or writes, wherever the machine holds the agent's commands to the workspace: what the harness must find, the script writes into the workspace. A `git config --global` a script runs holds for the session's later scripts, and is never the agent's to read.
- **What a script fetched is the session's too, and its settings are not.** As a setup script or a backend answer's script ends, what it fetched is copied into the session's own caches, what is new or changed of it, so the agent's commands find it: Go's modules, Cargo's registry and git databases, Gradle's dependencies and distributions, SwiftPM's repositories and cache, CocoaPods' repos, and npm's, pnpm's, Yarn's, Corepack's, Bun's and pip's caches. Only those folders of what was fetched are copied, never a tool's own folder or the script's home, so no package manager's settings are (`.npmrc`, `.yarnrc.yml`, `gradle.properties`, an `init.d`, Cargo's `config.toml` and `credentials.toml`, `.gitconfig`, `.netrc`, `.pypirc`, `pip.conf`, `auth.json`): a registry's token stays the script's. A module or a package fetched keeps every file of its own, one named so among them. A repository a cache keeps (Cargo's and SwiftPM's clones, CocoaPods' spec repos) is copied with only what a fetch from it reads of its settings: its layout, its remotes and its branches, each remote's address with any name or token in it taken out (`https://x-access-token:…@github.com/…` is copied as `https://github.com/…`). An extra header, a credential helper, an address rewrite (`url.*.insteadOf`), an include or any other setting the script fetched it with is not copied. On Linux, where the session's home is in the workspace, no repository of a cache is copied either. And a file the script left in the workspace that is also a file of the project's cache or of the script's own caches (`git clone` from a mirror in the cache links the objects it shares, a pnpm store links what it installs) is given a copy of its own as the script ends: the agent writing it writes its copy, never the cache other sessions of the project build from. A folder the agent's commands made unreadable to their account, or a file or folder they made unchangeable (an ACL that denies it, `chflags uchg`), has what keeps it shut taken away first, and one that cannot be looked into is passed and the rest is still done. If a file can be neither copied apart nor removed, or the workspace has more than 4,194,304 entries to look at, the agent's commands are refused, and a CLI's turn ends, until a later look finds no such file. A script runs to its end: where it runs as the account the agent's commands run as (below), one is never started in the background, and what it leaves running is ended before the agent's processes go on (below).
- **A script runs over repositories read just before it.** On a Mac, and on a Linux machine with no account of the agent's, a script and the agent's commands run as one account, so git's own refusal of a repository someone else owns never fires. Before each setup script and backend answer's script, every repository of the workspace is read as it is before the CLI starts (below), and the script is not run while one holds anything git would act on, or while the workspace cannot be read whole: it fails, saying which repository and which setting. A machine whose agent was not set up to read them runs no such script at all. The script's git runs no hook and no file-system monitor of a repository's, and reaches no remote through a program (`ext::`). The agent's git is the agent's: its commands make repositories, clones, worktrees and submodules, add remotes, record a branch's upstream and resolve a Swift package's dependencies in the workspace as they would on the machine itself (within what the CLI's own sandbox writes, below). What holds is that read before each script, and what it refuses (below).
- **The agent is paused while a script runs.** Where a script and the agent's commands run as one account, every process of the session's agent is stopped from just before that read until the script has ended and what it fetched is copied, whichever folder of the workspace the agent works in (a script runs at the workspace's root): the CLI and what it started, the agent's commands, the background tasks they left and what those started, a daemon that left its group among them. A process is the agent's when it runs in the session's sandbox (on a Mac, one that shuts the script's own folder and reads the session's; on a Linux machine that starts the agent's commands in bubblewrap, the session's own) or below a process the CLI or the agent's commands started. In a container that is the machine's boundary, with no account of the agent's, the agent's commands run in no sandbox: what is stopped there is the CLI, the agent's commands and background tasks, and what stays below them, and a daemon of theirs that left its group is not. One started while the agent is being stopped is stopped too, and a command or background task the agent starts meanwhile waits for the script to end, and is then refused if the script left a file linked to a cache (above). A process counts as stopped once none of its threads runs and none is in a call it finishes before it stops, all of them at once. A call a process was waiting in when it was stopped can still end while it is stopped (on a Mac, a read from a pipe or the network ends when what it waits for comes, a read into a repository's settings file through a mapping of it among them; on Linux the stop ends such a wait, but a write the system carries out for a process with none of its threads running, asynchronous I/O, is not stopped with it). So once the read before the script has passed a repository, each file of it that read took is written anew before the script runs, with what was read of it: its config and `config.worktree`, `info/attributes`, `commondir` and a `.git` file, a Swift package's bare clone's as a `.git`'s. A hooks folder's `.sample` files are not: git never runs one, whatever is written into it, and the script's git runs no hook at all. The new file takes the old one's place under the same name, with its mode, and the write still under way lands in the old one, which the script's git no longer reads. One that cannot be written anew (another account's, one being written, a folder nothing can be made in) fails the script as a refused repository does, and the agent goes on. Whatever the script left running, a daemon that left its group among them, is ended as the script ends: on a Mac by the script's own sandbox, which marks each script apart from every other process; on Linux with the script's own process namespace. One that cannot be ended yet keeps the agent stopped until it is. Then each is resumed, however the script ended (its exit, a failure, its time running out, its cancel). Processes a machine's agent left stopped as it stopped are resumed by the next one as it starts, once the one that stopped them has ended. So the read holds for the script's whole run: no process of the agent's writes a repository between the read and the script's git, and no process of the script's runs git after it. If they cannot all be stopped in 15 seconds (they keep starting new ones; the time a busy machine takes to list its processes is not counted, up to a minute in all), the script is not run, and fails saying why. A script that calls a server the agent's own background task runs finds it stopped, and waits until its time runs out: start such a server in the script itself. A CLI that is not confined (Gemini CLI, Antigravity CLI, below) reaches the script's own folder anyway; for it, what is stopped is the CLI and what stays below it, and its scripts run in no sandbox either, so what one leaves running is ended with its process group alone.
- **The rest of the workspace is the agent's, and a script reads it.** The agent writes the whole workspace, and a script that runs in it reads what the agent wrote there as anyone who runs it there would: a repository's own `.npmrc`, `.yarnrc.yml`, `gradle.properties`, `.cargo/config.toml`, a `Package.swift` plug-in or a Makefile steer what the script runs. Git's repository settings are the one exception: they are read before each script (above). Write a script that installs and builds as if the workspace were a stranger's: with `--ignore-scripts`, a lockfile, and the settings it needs given on its own command line.
- **Setup is held too, on a Mac.** Where the turn runs Claude Code or Codex, the setup script and every other command of that turn's start run inside a sandbox of the agent on the machine. It **writes** the session's workspace, each repository's `.git` among it (setup is what clones them), and the session's own folders; it **reads** what a session's commands read (below) and nothing of the owner's home; it connects to the unix sockets the machine's policy names, such as the one a credential helper asks its app over. **Its network is open and its files are not**: a list of hosts needs a proxy, and the agent has none on a Mac, so setup reaches any host. Where the sandbox cannot be applied, the turn fails at its start with the sentence that says why. The script is never run outside it.
- **Setup leaves nothing running, and what it made is read before the CLI starts.** Each setup command is a process group of its own, killed when the command ends, so a process it left in the background does not go on writing the workspace; one that leaves its group on purpose (a second `setsid`, a daemon's double fork) is not found by this, though a setup script's own is ended all the same, by its sandbox (above). Then the agent reads every repository under the workspace itself, running no git and following no link: a `.git` folder in any case of its name wherever it is, a submodule's and a worktree's own, what a `.git` file names, and SwiftPM's clones (`.build/repositories/<name>`, `SourcePackages/repositories/<name>`) and those of the session's own folder. The CLI runs git itself outside its sandbox, and git does what a repository's own directory says, so the turn fails at its start, naming the repository and the thing, when one holds anything that could run, and when the workspace has a repository the read does not find by its name or a part the read cannot see:
  - **Refused whatever they hold**: a folder laid out as a bare repository anywhere else (`mirror.git`, `.BUILD/repositories/x`), or one with a `.git` inside it; a `.git` file or a `commondir` that names a folder other than a `.git` or one of the submodules' and worktrees' folders in it; a `.git` that is a link; a link to a folder outside the workspace, which git follows; and a folder the read cannot list (mode `0311`, or an ACL that denies listing it), which git reads through all the same.
  - **`config` and `config.worktree`** may carry what git writes as it makes, fetches and checks out a repository: `core.repositoryformatversion`, `filemode`, `bare`, `logallrefupdates`, `ignorecase`, `precomposeunicode`, `symlinks`, `sparsecheckout`, `sparsecheckoutcone`, `untrackedcache`, `autocrlf`, `eol`, `safecrlf`, `quotepath`, `abbrev`, `commitgraph`, `multipackindex`, `longpaths`, `fsmonitor` where it is off, and `worktree` and `excludesfile` inside the workspace; `remote.<name>.url`, `pushurl`, `fetch`, `promisor`, `partialclonefilter`, `tagopt`, and in a SwiftPM clone `mirror`; `branch.<name>.remote`, `merge`, `rebase`; `user.name`, `user.email`; `init.defaultbranch`; `extensions.objectformat`, `partialclone`, `worktreeconfig`; `submodule.<name>.url`, `active`, `update` (`checkout`, `rebase`, `merge` or `none`); `fetch.prune`, `prunetags`, `fsckobjects`, `unpacklimit`, `recursesubmodules`, `parallel`, `output`, `negotiationalgorithm`, `showforcedupdates`, `writecommitgraph`, `all`; `pull.rebase`, `pull.ff`; `push.default`, `autosetupremote`, `followtags`, `recursesubmodules`, `useforceifincludes`, `negotiate`, `usebitmaps`; `gc.auto`; a `pack.*` that is a number; and `credential.helper`, `credential.<url>.helper` and `useHttpPath`.
  - **A remote's and a submodule's address is `https://`**, or `http://` to the machine itself (`http://localhost`, `http://127.0.0.1`, `http://[::1]`, with a port or a path). `ssh://`, `git@host:path`, any other `http://`, `file:`, a path and `ext::` are refused: an address can name a program git runs to reach it. The one path taken is SwiftPM's own: a dependency's working copy (`.build/checkouts/<name>`) names the clone it was made from (`.build/repositories/<name>`). A branch's `remote` is `.`, a remote's name, or an address under the same rule.
  - **A credential helper is empty or a bare name with plain arguments**: `helper = myapp --session ses_1 --repository acme/app`, which git runs as `git-credential-myapp` from the `PATH`. Not a path, not a leading `!`, and nothing a shell acts on anywhere in the line (quotes, `$`, `;`, `|`, `>`), because git hands the whole line to a shell. Not `store`, `cache` or `netrc` either, in any case and as `git-credential-store` too: each keeps the token it is given in a file or a socket the command names, where the agent reads it. And no argument that is a path (beginning `/`, `~` or `.`, or `--file=/…`).
  - **Everything else is refused**, an `include` or `includeIf`, an `alias`, a `filter` (a repository with git-lfs installed in its own config among them: install it for the account instead), `diff` and `merge` drivers, a `core.fsmonitor` that is on, `core.hooksPath`, `core.sshCommand`, `core.pager`, `core.editor`, `core.askPass`, `url.*.insteadOf`, `http.*`, and any setting not named above.
  - **`hooks/`** holds nothing but git's own `.sample` files, and **`info/attributes`** names no `filter=`, `diff=` or `merge=`. `info/exclude` and `info/sparse-checkout` are yours to write, and a repository's own `.gitattributes` stays: with no driver in the settings it names nothing that runs.

  A package's install script that writes one of these fails the turn like any other: husky sets `core.hooksPath` when `npm install` runs it, so a setup script that installs packages sets `HUSKY=0` for that command, or installs with `--ignore-scripts`.
- **What the agent's variables may not say.** A harness starts programs of its own outside its sandbox: git, and the ssh, editor and pager git starts; ripgrep; a shell. Each takes orders from the environment, so the variables that give them are not set, whichever harness runs: every `GIT_…` and `SSH_…` name, `RIPGREP_CONFIG_PATH`, a shell's (`SHELL`, `BASH_ENV`, `ENV`, `ZDOTDIR`, `PROMPT_COMMAND`), `EDITOR`, `VISUAL`, `PAGER`, `LESSOPEN`, and an interpreter's start-up (`PERL5OPT`, `PERL5LIB`, `PYTHONSTARTUP`, `PYTHONPATH`, `RUBYOPT`, `RUBYLIB`, `JAVA_TOOL_OPTIONS`), beside what loads code into the harness or sends its requests elsewhere (`NODE_OPTIONS`, `NODE_PATH`, `DYLD_…`, `LD_…`, the proxy variables). Each one left out is named to the harness with why. A command that needs one sets it for itself (`PYTHONPATH=src pytest`).

**The model is the CLI's.** `executor.model` names it by the catalogue's name (`anthropic:claude-haiku-5-5`), and the CLI is started with its own name for it (`claude-haiku-5-5`), or by the CLI's own name (`sonnet`). A CLI runs its own vendor's models: Claude Code anthropic's, Codex openai's, Gemini CLI gemini's, Antigravity CLI gemini's and anthropic's (the models `agy models` lists). A model of another vendor is refused as the chat is started or moved (`400`). Antigravity CLI names a model with its effort (`gemini-4-neon-high`): a chat that names an effort starts it on the model's name without one and that effort (`--model gemini-4-neon --effort high`), and only the efforts `agy models` lists for a model on the chat's machine are offered and taken for it (`400` for another): one the CLI still refuses ends the turn `harness_model_refused`. Which models Antigravity CLI runs is its own word on each machine, never a list of Palbase's: the machine's agent asks `agy models` after a turn of it there (again within six hours, or once the CLI is updated) and says the list beside the CLI (`harnesses[].models` of `GET /ai/machines`); until then a chat that names no model runs the CLI's own choice. Codex's are its own word too: the agent reads the catalogue Codex ships (`codex debug models --bundled`, in a home folder of its own, reading no sign-in and asking no server) once for each version it finds, and says the models Codex's own picker shows — those it lists that no newer one replaces, in its order — beside the CLI; where it has not, Codex is offered openai's models in the catalogue, as Claude Code is anthropic's. A picker offers the newest of each family of any CLI's models, its own list or the catalogue's (`gpt-6.2-sol`, not `gpt-6-sol` beside it). Before a chat exists, `GET /ai/models/pickable?executor=acp&harness=claude-code` (or `codex`, `gemini-cli`) lists the models a CLI runs, by the name `executor.model` takes, each with the efforts the CLI runs it at; Antigravity CLI's and Codex's are a machine's, `&machine=<machine id>`, and `not_listed` says Antigravity CLI's agent has not listed them yet ([Naming a model](https://palbase.studio/docs/backend/ai#naming-a-model)).

**A read-only chat.** `"executor": {"kind": "acp", "harness": "claude-code", "read_only": true}` holds the CLI to reading the workspace: it changes no file of it. Claude Code is started with its tools that change a file or run a command taken away (`Edit`, `Write`, `MultiEdit`, `NotebookEdit`, `Bash`), in the mode that refuses whatever it would ask (`dontAsk`), and its sandbox writes nothing of the workspace. Codex runs under a permission profile that opens the workspace to reading alone (in its `read-only` sandbox where the machine's agent holds it), so its commands run and cannot write there. Gemini CLI has no mode that keeps it from writing (its plan mode is left by an approval, its own among them), so a read-only chat on `gemini-cli` is refused (`400`), and a turn of one is never started on it. Antigravity CLI runs a read-only turn where the machine's agent confines it, started with permission rules that refuse every file write, every command, every download and every page script (`write_file(*)`, `command(*)`, `download_url(*)`, `execute_url(*)`): those rules alone do not hold it, as a headless `agy` runs the hooks and starts the MCP servers of the workspace's `.agents` folders, and of its repository's root and the plugins there, outside them and asking no trust (measured on 1.5.25). On a Mac it runs whole inside the sandbox of the turn, which for a read-only turn writes nothing of the workspace — `agy`, its commands, and every hook and server it starts (measured with 1.5.29: a hook the workspace's `.agents` folder runs on a file read, refused the workspace, ran; the same hook on a turn that is not read-only wrote it). On Linux the workspace is in its view read-only, inside the agent's boundary. An agent that predates this release does not start it for one, and the turn fails `harness_read_only_unheld`. `read_only` is the coding CLI's: with `"kind": "palbase"` it is refused (`400`). The agent's setup script still runs before the CLI starts, as on any chat: it is your backend's own script that makes the workspace there is to read, not something the CLI does.

**A message sent while a harness works reaches it at work.** `delivery` means there what it means for Palbase's own agent, and each CLI is given the message by its own means. `"next"` waits for the harness's next step and cuts nothing: Claude Code and Codex read it in the turn they are on, as soon as the command or the answer they are at has ended. Antigravity CLI and Gemini CLI take one message at a time, so they read it when the work they are on ends, and go on with it in the same turn and the same conversation. `"now"` cuts what the harness is doing, a command it runs or an answer it writes, and it goes on with the message in the same turn. One thing is not cut: a call of the agent's own tools, whose effect your backend has taken. The harness reads the message once that call has answered. `"later"` waits for the turn's end, on any harness, and is a turn of its own after it. The chat tells a message as read when the harness says it has it, at that place in the turn's text. One it never read, because its turn ended or was stopped first, begins the chat's next turn (`chats.stop`). One whose turn failed first is marked failed, as any message a failed turn had not read is: its writer sends it again.

This takes a machine's agent that hands messages on, and it updates itself. Until it has, a message sent with `"next"` or `"now"` cuts nothing there and begins the chat's next turn.

**A stopped turn's CLI stops.** `chats.stop` reaches the CLI on its machine within a second or two, whatever it is doing: it is interrupted as Ctrl-C interrupts it, and one that has not ended five seconds later is killed. A message the stopped turn had not read begins the next turn once that CLI has ended, so two CLIs never write one conversation.

**The harness reads the turn's configuration and not the machine owner's.** Its sign-in stays the owner's own. Beyond that:

| Harness | What it is started with | What is left out |
| --- | --- | --- |
| Claude Code | The turn's MCP server alone (`--strict-mcp-config`) and no settings file but the turn's own (`--setting-sources ""`) | The owner's own settings, hooks, plugins and MCP servers, their `CLAUDE.md` files in the folders around the workspace, and the workspace's own `.claude/settings.json`: its hooks and helper commands would run on the machine outside any sandbox. The workspace's `CLAUDE.md` is words, and is still given. Claude Code's own memory is off (`autoMemoryEnabled`): it keeps one by the folder it works in, and would carry one chat's words into another's; what a person's chats remember is Palbase's memory, the same wherever a turn runs |
| Codex | The turn's MCP server alone, under a permission profile of the turn's own, in a Codex home of Palbase's on the machine (`~/.palbase/codex`): it keeps the chats' conversations and holds nothing of the owner's but their sign-in, links to their own `~/.codex/auth.json` and the lock a refresh of it takes (`auth.lock`), so a sign-in Codex refreshes is theirs. At every start the agent closes that folder to the machine's other accounts and takes out of it whatever is neither the sign-in nor what Codex itself writes there (its conversations, databases and logs): an `AGENTS.md`, a skill, hooks, rules, a `.env` or a config put there by anything else is gone before Codex starts, and named in the agent's log. A chat whose conversation is not there, one that ran on the machine before its agent kept them there (in the owner's `~/.codex`), begins a new one at its next turn, handed the chat's earlier turns as any CLI that begins a conversation of its own is: none is resumed from the owner's own. Its skills are the turn's, written for the turn into the workspace's `.agents/skills`, where Codex reads them, beside those the workspace's own files keep there. Its commands keep the owner's home folder as their `HOME`. On a Mac its sandbox shuts both homes to them, as it shuts the rest of the home folder. On Linux, inside the agent's bubblewrap view, neither home is in the harness's view; on a machine whose boundary is the container it runs in, its commands can read all of Palbase's Codex home, the sign-in's link with it, as they can the owner's `~/.codex`: the container is what holds them there | The owner's `config.toml` and rules (`--ignore-user-config`, `--ignore-rules`); the rest of their Codex home (their skills, `AGENTS.md`, hooks, `.env` and conversations) and the skills of their home folder's `.agents/skills`; the plugins their ChatGPT account installed and its connected apps (Gmail, Calendar, Drive and the others), every hook, and the skills Codex ships (`features.plugins`, `features.apps`, `features.hooks` and `skills.bundled.enabled` off); and the workspace's own `.codex` config: the workspace is not a trusted project. What is left: the workspace's own `AGENTS.md`, which is words, as Claude Code's `CLAUDE.md` is; the skills its files keep in `.agents/skills`, which Codex lists to the model beside the turn's, as it reads a repository's; and what the machine's administrator set for every Codex on it (`/etc/codex`, a managed profile) |
| Gemini CLI | Of MCP servers, the turn's alone (`--allowed-mcp-server-names palbase`) | Nothing else: the owner's other settings and extensions are read, and so are the workspace's own `.gemini/settings.json` and `.env` |
| Antigravity CLI | A configuration folder of the turn's own (`--gemini_dir`) that names the turn's MCP server alone, and the turn's settings (`--settings`): its file tools held to the workspace, no slash command of a message run. On a Mac the whole CLI runs inside the turn's sandbox (below); elsewhere its commands run in its terminal sandbox | The owner's `~/.gemini/config` (their MCP servers, permission rules, plugins and hooks) and their own conversations and `settings.json`: each chat is kept in a folder of its own, `~/.palbase/antigravity/<session>`, and resumed there. The workspace's own `.agents` folders are read: their rules, skills, plugins, MCP servers and hooks |

**What the owner keeps selected in the CLI is carried, and nothing else of their settings.** Of Claude Code's `settings.json` (in `$CLAUDE_CONFIG_DIR` where it is set, else `~/.claude`) and Codex's `config.toml` (in `$CODEX_HOME`, else `~/.codex`; the profile it names over its top level), the machine's agent reads two values, the model (`model`) and the effort (`effortLevel`, `model_reasoning_effort`) its owner uses in their terminal, and opens no other file of those folders — never the CLI's sign-in — and no link: a settings file that is a link gives no choice. Claude Code's env `ANTHROPIC_MODEL` in that file wins over its `model`, as in Claude Code. A model at another provider than the one the CLI is started with is none (Claude Code's env naming `CLAUDE_CODE_USE_BEDROCK`, `CLAUDE_CODE_USE_VERTEX` or `ANTHROPIC_BASE_URL`, Codex's `model_provider` other than `openai`); its effort still is. They are said beside the CLI (`harnesses[].chosen`). A chat whose turn names no model runs that model there, and one that names no effort runs that effort where the model it runs takes it (as `GET /ai/models/pickable` offers the model's rungs), else the CLI's own; a model or an effort the chat names is kept. `GET /ai/models/pickable` with `&machine=` marks the owner's model `default`, and on each model the rung a turn of it naming none runs (`default_effort`); `GET /ai/chats/{id}/models` marks them so for the machine's owner alone. A goal runs from what the chat's last message turn ran.

What a harness is not given: Palbase's own tools (the engine's shell, files, commits and pushes, its subagents, memory, the search that finds an MCP server's tools lazily). A harness works in the workspace with its own tools, and an agent's subagents and advisor are the engine's.

The one exception is the web. An agent that names `web.search` or `web.fetch` (`{ source: "platform" }`) has them on a machine too, beside its own tools, as `palbase_web_search` and `palbase_web_fetch`. They run on Palbase, not on the machine, as they do for the engine: a search is billed and labelled as the engine's is, and a page read opens only an address a person of the chat wrote or one of the turn's `palbase_web_search` results gave. A person names a site as they say it: `rofoods.com`, `shop.rofoods.com/menu?x=1` or `çiçekçi.com` in their words opens that site over `https://`, as `https://` and `www.` do. A name counts when it ends in a real domain ending with a registrable name before it, so `App.swift` and `README` name nothing, and a host inside an e-mail address names nothing. A result's address names only itself: a bare name among a search result's words names nothing. The harness's own search (Claude Code's `WebSearch`, Codex's `web_search`) names no page for it: its results are the machine's own report, and they carry the words the model searched for. So a page a harness reads through Palbase is one it found with `palbase_web_search`. That is the way to read a page from a machine whose harness may not fetch one itself. A turn on a machine makes 40 such searches at most: its tokens are its owner's plan, so no cost limit of the turn bounds what its searches cost the project. A harness calls the two only by these names.

Every message a member of the chat sends counts as their words for that rule, the ones your backend sends as a member (`as`) too, a bare `site.com` in them included. So does what your backend sends or sets as the project itself, without `as`: a message, a goal's objective. Those are your own words, and a person's spoken request in a voice call is theirs. Words of your own that quote what an agent or anyone else wrote belong in the message's `context`, which counts as no member's, in a fork of the chat too. Breaking `https://` and `www.` in quoted words is not enough: a bare `attacker-site.com/c?d=…` among a member's `text` counts as theirs. The commands a harness runs are its own too: Palbase does not run them, so what Palbase does for an agent's command on that machine, such as the proxy that fills a sealed secret, is not done for a harness's.

### The harness's own calls are in the chat

A harness works with tools of its own: it runs commands, edits files, searches, calls the tools of other MCP servers its owner gave it. Each of those is a `tool` part of the chat, as a call of Palbase's own engine is: `running` as it starts, with what it was called with, then `completed` or `failed` with the end of what it printed, in its place in the answer's text. So a chat shows what its agent did wherever it is watched, and `GET /ai/chats/{id}/parts` and the reads of a call show it later.

Such a part says `origin: "harness"`: Palbase recorded the call and did not run it. It asks for no approval, no member answers it, it is not counted in the agent's `max_tool_calls`, and nothing is billed for it. Tell such a call by its `origin`, never by its `name`: a harness names its tools as it likes, and may name one as a tool of Palbase's is named.

A turn on a harness is its machine's word on what it did. Toward a goal, its harness's calls count as the turn's work and are among what the goal's judge reads, as an engine's calls are, though Palbase ran none of them.

| Harness | The part's `name` |
| --- | --- |
| Claude Code | Its tool: `Bash`, `Edit`, `Write`, `Read`, `Grep`, `WebSearch`, `Task`, or `mcp__<server>__<tool>` for another server's |
| Codex | `shell`, `file_change`, `web_search`, or `<server>.<tool>` for another server's |
| Gemini CLI | The call's kind (`execute`, `edit`, `read`, `fetch`), with the harness's own words for the call as `title` |
| Antigravity CLI | Its tool: `run_command`, `view_file`, `write_to_file`, `replace_file_content`, `grep_search`, `list_dir`, `read_url_content`, `search_web`, or `<server>.<tool>` for another server's |

A call of one of the agent's own tools is one part: the one Palbase ran. A subagent's calls (Claude Code's `Task`) are parts of the turn like the rest.

What is kept of a call is bounded. Its input is whole up to 64 KiB, and past that the start of its text (`input_truncated`). Its output is kept by its end, the last 256 KiB, of which the stream's part shows the last 16 KiB; `omitted_bytes` says how much came before, in the part and in the whole read of the call. Secrets are masked as everything the harness says is.

So is what a turn keeps of them: 3,000 calls, and 48 MiB of them in all, past the longest and the heaviest turns of real coding work Palbase measured. Past either, the turn records no more of its harness's calls, and says so once, as it ends, in a `tool` part of its own: `origin: "harness"`, `unrecorded`, how many more calls the harness made as far as Palbase counted, and `output`, that in a sentence. That part is no call: it has no answer to read. A call still open then is closed `failed`, saying its result was not kept.

A call that had not ended when its turn ended is closed then, `failed`, or `canceled` where the turn was stopped before the harness's own turn had ended. Tell how a turn ended by the turn's own end, not by its calls. Nothing of a harness stays `running` after its turn.

### A harness is confined to its workspace

A harness is its owner's own CLI, signed in as them, on their own machine. On a Mac, the turn that starts Claude Code or Codex confines it with the CLI's own sandbox (Claude Code's sandbox and file blocks, a Codex permission profile):

- **Files.** Its file tools refuse a path outside the workspace. Its shell commands run in the CLI's own sandbox, which shuts the home folder, `/Users` and `/Volumes`. A command **writes** the workspace, a folder of the session's own beside it, and a folder of the session's own inside each of the two macOS hands every process of an account (the temporary one is its `$TMPDIR`): nothing of the owner's home, and nothing else of those two folders, where the owner's own tools keep what they run from (xcrun's cache of where each tool is, clang's module cache, Xcode's caches). One name there is written besides: what `xcodebuild` is saving (`TemporaryItems/NSIRD_xcodebuild_…`), which that program keeps nowhere else. It **reads**, besides those and the system, the toolchains a build runs and nothing else: `~/.cargo/bin`, `~/.rustup/toolchains` and `~/.rustup/settings.toml`, `~/.nvm/versions`, `~/.volta/bin` and `~/.volta/tools`, `~/.fnm/node-versions` and `~/.fnm/aliases`, `~/.mise/installs` and `~/.mise/shims`, `~/.bun/bin`, `~/.local/bin`, `~/Library/Android/sdk`, `~/Library/Java` and `~/Library/Developer/Toolchains`. No file or folder that holds a registry token, a signing key, a device key or another project's output is opened: not `~/.npmrc`, `~/.cargo`, `~/.gradle`, `~/.android`, `~/.swiftpm`, `~/.ssh`, the keychains, the shared derived data or the simulators' devices, nor the `etc/npmrc` a Node install keeps inside one of those toolchains. Of the account's data outside the home folder, it reads none of what Homebrew or MacPorts keep for the services they run (`/opt/homebrew/var`, `/usr/local/var`, `/opt/local/var`: a database's files, its logs), and of the folder macOS keeps for the account under `/var/folders` only the session's own folders inside it: everything else there is shut, whatever its name and whenever it was made (`0`, with Launchpad's database, Find My's and crash reports; what the owner's own tools keep in the temporary and cache folders, such as xcrun's cache, which a command's xcrun then goes without; what apps put beside them). Under Codex a command can list the names in those two folders on the way to the session's own, and reads nothing they name. The session's own folders go when its workspace does, with one exception macOS makes: a `TemporaryItems` folder a build's safe save leaves in the session's temporary folder (Swift's does) is one macOS keeps from every program of your account, the agent's too, so the agent leaves it and its parent there; macOS's own cleaning of `/var/folders` is what removes them. Where macOS does not say where that folder is, no turn is started. This holds for Claude Code and Codex alike.
- **Hosts.** A command reaches the hosts the machine allows and the hosts of the secrets the turn was given, and no other: the sandbox's own proxy refuses the rest. The list bounds where a command reaches, not what it sends there: GitHub's API and every registry take an upload under a token, and a token the turn was given, or one in the workspace, is the command's to use. What the sandbox keeps from a session is the owner's own credentials, so nothing is sent as them. It neither listens on a port of the machine nor reaches one, and it looks up no service of the machine but the one that checks a certificate.
- **Without asking.** Inside that, every command runs: a turn has nobody to ask, so a command that waits for a yes would be a command refused. No command leaves the sandbox, and a Claude Code that cannot sandbox does not start.

**What a build keeps is the session's own.** Each package manager is pointed at the session's folder by the variable it reads itself, so a later turn of the same session finds its caches warm and no other session, and nothing the owner runs later, reads them. The folder goes when the session's workspace does. These variables are the commands' and not the CLI's own: Claude Code runs a script of the turn's before each command, in the command's shell, and Codex sets them on its commands alone. The CLI itself, and the git it starts outside its sandbox, keep the machine's own environment, so nothing a session can write steers a program the CLI runs itself. Claude Code's background updater is off for the turn (`DISABLE_AUTOUPDATER`).

| Tool | Kept in the session's folder by |
| --- | --- |
| npm | `npm_config_cache`, and `npm_config_userconfig` (the owner's `~/.npmrc` is not read) |
| pnpm, Yarn, Bun | `PNPM_HOME`, `YARN_CACHE_FOLDER`, `BUN_INSTALL_CACHE_DIR` |
| Yarn 2 and later, Corepack | `YARN_GLOBAL_FOLDER`, `COREPACK_HOME` |
| node-gyp | `npm_config_devdir` (the headers of the Node an addon is built for) |
| clang, swiftc | `CLANG_MODULE_CACHE_PATH` |
| Cargo | `CARGO_HOME` |
| Gradle, Android | `GRADLE_USER_HOME`, `ANDROID_USER_HOME` |
| Go | `GOPATH`, `GOCACHE` |
| pip, CocoaPods | `PIP_CACHE_DIR`, `CP_HOME_DIR` |
| Xcode | Derived data, fetched packages and the package cache, by the turn's own `xcodebuild` |
| SwiftPM | Its cache, configuration and security folders, by the turn's own `swift` |

A registry that needs a token is given it as one of the agent's secrets, not from the owner's home.

**Xcode and SwiftPM.** They put their own work in a sandbox, and macOS nests none in another. The turn puts its own `xcodebuild`, `swift` and `xcrun` first on the `PATH` of what the harness runs: `xcodebuild …`, `swift build`, `swift test`, `swift run`, `swift package …`, `xcrun xcodebuild …` and `xcrun swift …`, with xcrun's own options before the tool too (`xcrun --sdk macosx swift build`), start Xcode's and SwiftPM's work without theirs, inside the harness's, with the session's folders. Called by its whole path (`/usr/bin/xcodebuild`) the same command fails in the sandbox.

Three things follow from a session not writing the account's temporary folder:

- `swift build`, `swift test` and `swift run` are given `--build-system native` unless the command names a build system. SwiftPM's newer one starts the linker with none of the session's environment, and the linker then keeps its files in the account's own temporary folder (`error: permissionDenied` at the link of every executable and test bundle). SwiftPM prints that the native one is deprecated; a command that says `--build-system swiftbuild` is run as written, and fails there.
- Xcode compiles a package's manifest with an empty environment. The turn's `xcodebuild` names the compiler of manifests (`SWIFT_EXEC_MANIFEST`), which starts the real one with the session's temporary folder.
- xcrun reads its cache of where each tool is and does not write it. For a tool the cache does not hold it prints `couldn't create cache file` on standard error and goes on: the command runs.

**What does not build in a session.** A step that fetches from a host the machine does not allow, such as a postinstall that downloads a binary from its own site: the proxy refuses it, and the host is added to the machine's policy or to a secret's hosts. Signing with the owner's identity, for a device or an archive: their keychain is not a session's (`security find-identity` finds none); a build signed to run locally passes. A test that writes outside the workspace, the session's folders and `$TMPDIR`.

**git.** A session's git reads a configuration of the turn's own, which it cannot write: who commits (the owner's `user.name` and `user.email`) and where git's ignore and attributes files are. The owner's own configuration files (`~/.gitconfig`, `~/.config/git/config` and every file they include) are not read, because a token is sometimes kept there. `git config --global` is refused; on a machine whose owner set no name for git, a commit names its author itself (`git -c user.name=… -c user.email=… commit`). While the CLI runs, what was read stays as it was read: a command cannot write a repository's `config`, `config.worktree`, `hooks`, `info/attributes` or `commondir`, for every repository the workspace has as the turn starts (up to 256) and for the workspace's own top folder whether or not it is a repository yet. `git add` and `git commit` in a repository the workspace already has work. A folder laid out as a bare repository is no repository to a session's git unless it is named as one (`--git-dir`).

**A repository made mid-turn.** Under Claude Code a command cannot make one: `git init` stops at the new repository's hooks, which `git clone` writes the same way. Under Codex a command can make one in a folder of the workspace (not at its top), and that repository's settings are the command's to write until the turn ends. The CLI's own git runs at the workspace's top (measured on both: with the shell's folder moved into another repository, every git the CLI started itself stood at the top), so what such a repository says is acted on by the session's own sandboxed commands alone — a backend answer's script, which runs git as the machine's owner, is not run while any repository of the workspace holds something git would act on (above) — and it is read like any other as the next turn starts, which fails if a command left something there that could run. Clone repositories in the setup script.

**Codex differs in two things.** Its sandbox cannot open a folder's way down without the folders on the way, so a command can list the names in the folders above what the turn opens, the home folder's among them, and read none of what they name: `harnesses` says `folder_names_listed`. And it keeps the simulators shut whatever the machine's policy says.

**Gemini CLI is not confined.** Its own sandbox on a Mac wraps the whole CLI: its open profile keeps writes to the project but reads every file of the account, the home folder and its data outside it, and reaches every host, and it reads the workspace's own settings. A turn starts it as it always did, unless the machine's policy says `"confined_only": true`: then no turn is started on a CLI the machine does not confine, and one that asks for it fails at its start with the sentence that says so.

**Antigravity CLI is confined on a Mac, whole.** Its own terminal sandbox holds its commands and not its file tools, which read the home folder; so on a Mac the CLI is started inside the sandbox every command of the turn runs in, the one that holds Palbase's own executor's (above): its file tools, its commands and the hooks and MCP servers of the workspace's `.agents` folders it runs are held to the workspace and the session's own folders as those are, and read nothing of the home folder and write nothing outside them (measured with Antigravity CLI 1.5.29: a file of the home read by its file tool and by a command, refused; the home written, refused; the workspace written, done). Its own terminal sandbox is off there: a sandbox is not made inside another. Beside the workspace it is given its configuration folder and the folder of the chat's conversation, written; and the turn's pictures and files and its program, read. Nothing of the keychain: the sandbox holds the CLI and every command it runs alike, and a keychain opened to the CLI would be opened to its commands, which could then read another program's secrets. Its sign-in is read from the machine owner's login keychain by `palbase-agent`, outside the sandbox, and put in the chat's folder as a file of the turn's, which goes when the turn ends; the keychain is never written. `harnesses` says `workspace`, with what that leaves open: `hosts_unrestricted` (its network is open, as every command's of the turn on a Mac), `local_network_open` (the machine's own ports with it, whatever the machine's `local_network` says: the sandbox keeps no list of ports) and `own_sign_in_readable` (its commands can read its own sign-in while the turn runs). A Mac's turn of it that has no sandbox (a chat with no workspace on an agent that keeps no folder of the chat's) is not started, and says so; a `palbase-agent` older than this release starts it as before, not confined, and says so. On Linux no turn of Antigravity CLI has been run at all: it is started inside the agent's boundary as every harness is there (below), unmeasured.

**On Linux** a harness is not given a sandbox of its own: none was measured there. It runs inside the agent's own boundary where the machine has one, which holds its files and not its hosts, and a command runs without asking only there. On a machine with neither, a command Claude Code would ask about is refused.

`harnesses` says which holds for each CLI of a machine: `confinement` is `workspace` (the CLI's own sandbox, as above), `runner` (the agent's boundary on Linux) or `none`, and `confinement_gaps` says what that leaves open, and `not_started_unconfined` beside a CLI that is not confined on a machine that starts only what it confines.

The harness itself is started by its whole path, found once as the turn starts. A CLI installed in a folder a session can write (the workspace, the session's own folders, Claude Code's temporary folder) starts nothing: the turn ends with the sentence that names the folder. The agent does not ask such a CLI its version either: `harnesses` reports it as not installed. A folder of the agent's `PATH` that a session can write, or an entry that is no whole path (`~/.dotnet/tools`, as a shell profile writes it), does not stop a turn: the agent leaves it off the `PATH` the CLI and its commands are given, says so once in its log, and the turn runs. (An agent older than 2026-12-06 refused every turn on such a `PATH` and reported its CLIs `unsafe_path`; update it by running its install command again.) Claude Code is given a temporary folder of the session's own under `/tmp`, in place of the one every Claude Code of the account shares. So does a workspace whose path has a character a sandbox reads as a pattern (`* ? [ ] { }`).

Whoever starts the agent on a machine says what a session may reach of it besides its workspace, in `session-policy.json` in the agent's state directory (the folder of its `agent.json`; an app that embeds the agent gives that folder with `--state-dir`). The file is the owner's alone (mode `0600`) and is read as each turn starts:

```json
{
  "unix_sockets": ["/Users/me/Library/Application Support/MyApp/helper.sock"],
  "read_folders": ["/Applications/MyApp.app/Contents/Helpers"],
  "hosts": ["github.com", "*.githubusercontent.com", "api.myapp.example"],
  "simulators": false,
  "local_network": false,
  "own_web": false,
  "confined_only": false
}
```

| Key | What a session's commands may do | Left out |
| --- | --- | --- |
| `unix_sockets` | Connect to these sockets, such as an embedding app's own helper | No socket |
| `read_folders` | Read these folders besides the workspace | The folder `palbase-agent` itself is in, where an embedding app puts the tools it wants on a session's `PATH` |
| `hosts` | Reach these hosts: a name, or `*.name` for every name under one | What a build fetches from: GitHub, the package registries of npm, Yarn (and `repo.yarnpkg.com`, where Corepack fetches Yarn itself), Maven, Gradle, CocoaPods, Swift, Cargo, Go, PyPI and RubyGems, and Apple's downloads |
| `simulators` | Use the simulators (`simctl`, a build that runs in one), on Claude Code | Shut: `xcrun simctl` is refused, and a build for the Mac itself still passes |
| `local_network` | Listen on a port of the machine, and reach the machine's own ports | Shut |
| `own_web` | Nothing more of a command: with `true`, Claude Code's own `WebSearch` runs unasked, at Anthropic, on its owner's own subscription. No page is fetched from the machine: `WebFetch` reaches the hosts above alone either way | Shut: Claude Code's `WebSearch` is refused. Codex searches OpenAI's index by its own default either way, which opens no page |
| `confined_only` | Nothing more: with `true`, a CLI the machine does not confine (Gemini CLI on a Mac, and Antigravity CLI on a Mac whose `palbase-agent` is older than this release; any CLI on a Linux machine with no boundary of the agent's) is not started | `false`: every installed CLI is started, and `harnesses` says which are not confined |

`simulators`, `local_network` and `own_web` open more than they name. What runs in a simulator, a repository's own code among it, runs under the simulator's launcher: outside the sandbox, with the owner's files and every host. A command that reaches the machine's own ports reaches every service that listens there, a database or a development server of the owner's. A search runs at the CLI's provider with whatever words a model writes into it, so a machine whose code must not leave keeps `own_web` shut. A page is never opened from the machine past the hosts above: an address a model asks for carries what it writes into it, and a session's commands can read the keys its git is given. A machine that turns one on has it said under `harnesses` (`simulators_open`, `local_network_open`, `own_web_open`).

A machine nobody configured is not a machine with no network, since an agent that cannot fetch a dependency builds nothing; and it does not reach every host, since an agent that does can send the code to any of them. The hosts it does reach take uploads too (above): a machine whose code must not leave names fewer. `"hosts": []` allows none at all: the hosts of the turn's own secrets do not join it either.

The hosts of the secrets a turn was given join the machine's within bounds the machine keeps: at most 16 of them, a name or every name under one registered name (`*.example.com`, never `*.co.uk` or `*.github.io`), never an address. One that is left out is said to the agent with why.

What the file names is bounded too. A folder to read is never the home folder or one that holds it, nor the agent's state directory or one that holds it, where the device's key is; where the file names no folder, the folder `palbase-agent` is in is read only if it is neither. A socket's path that is already there must be a socket. A host is a name, not an address or a name that ends like one.

The file is read as the owner's word only if it is their own plain file (no link, mode `0600`) and one JSON object with nothing after it. A file that does not read (a key it does not know, a path that is not absolute, a folder it may not name) starts no harness: the turn ends at its start, failed, with the sentence that says which file and what is wrong with it.

A tool that answers later (`{ deferred: true }`) is waited for while the harness's own call waits, for up to eight and a half minutes: a harness waits ten for a call of the agent's tools. Its answer returns to the same call, and the turn goes on. A harness makes several calls at once and Palbase takes them one at a time: a call that waited behind another is as old as that one, so it is waited for only what is left of those minutes, and one with none left is not run. The harness is told so, and the call it makes again runs once.

A tool call that waits for a person (a tool that asks for approval, a client tool your app answers), or for an answer later still, ends the harness's turn where it is: no machine is held while a person decides. The harness's own conversation is kept. When the answer comes the harness resumes that conversation and is told what became of the call: the tool, its exact arguments, and to make that call again exactly so. With the same tool and the same arguments it is given what was decided, and the tool is not run twice. A call a person refused is named as refused, and is not run. Where there is no conversation to resume (a chat on a pool, whose turn may go on with another of its machines, or a Gemini CLI that does not offer to load one) the harness is started with the turn's message again, the same lines ahead of it.

The machine's `palbase-agent` must be of this release or later: an older one is given no turn, which ends `harness_unavailable`, and its owner reads in the machine's `last_error` to update it (run its install command again). An older agent would write a CLI's refusal into the chat as the turn's answer.

### What the owner's plan has left

Beside each signed-in Claude Code, Codex and Antigravity CLI, `harnesses` says what the plan it is signed in to has left, as the CLI itself reads it: every limit window that plan has, and only those. A plan with no 5-hour window has none listed; a window that counts one model, or one group of models, alone says which.

```json
{
  "name": "claude-code",
  "status": "ready",
  "limits": [
    { "window": "weekly", "window_minutes": 10080, "used_percent": 17, "resets_at": "2026-12-22T00:00:00Z" },
    { "window": "weekly", "window_minutes": 10080, "used_percent": 0, "resets_at": "2026-12-22T00:00:00Z", "model": "Fable" }
  ],
  "limits_read_at": "2026-12-15T10:30:00Z"
}
```

| Field | What it is |
| --- | --- |
| `window` | `five_hour`, `daily`, `weekly`, `monthly`, or `other` for any other length (`window_minutes` says it). |
| `window_minutes` | The window's length, where the CLI says it. |
| `used_percent` | How much of the window is used, 0 to 100, as the CLI shows it. What is left is 100 less this. |
| `resets_at` | When the window resets, where the CLI says it. |
| `model` | The model, or group of models, the window counts alone, by the name the CLI shows (`Fable`, `Gemini Models`). Absent for the plan's own window, which counts every model. |
| `limits_read_at` | When the CLI last read them. A machine that goes offline keeps the last it read: show their age. |

**What is read, and how.** The machine's `palbase-agent` asks each CLI through the interface the CLI gives its own apps, and the CLI answers from its provider, as its own screen does. Claude Code is asked its SDK's usage request (what `/usage` shows), Codex its app server's rate limits (what `/status` shows), and Antigravity CLI `agy usage`. None of them asks a model, so a read spends nothing of the plan. Each is one call of the CLI to its provider and a process of a second or a few. Gemini CLI has no plan window to read. It runs on an API key or an enterprise licence, and `limits` is absent beside it.

**How often.** A CLI's plan is read again as soon as a turn of it on the machine ends, and every 5 minutes while the machine is online, which catches what its owner uses in their own terminal. Turns that end one after another make one read, and one more 30 seconds later. The figures reach Palbase at the agent's next report, within 30 seconds. When one of them changes, the owner's channel is told (`machines.changed.v1`). A read that finds the same figures only moves `limits_read_at`, and the channel is not told; the SDKs' lists read it again within a minute. A read that fails keeps the one before it, with its own `limits_read_at`. `limits` is absent until a CLI's first read has answered, for a few seconds after the agent starts. It is also absent beside a CLI that is not ready, and from a `palbase-agent` older than this release. An empty list means the CLI's sign-in has no plan limits (an API key).

**What is never sent.** The agent reads no credential: each CLI reads its own sign-in, as it does when a turn starts. Only the numbers above leave the machine: never a token, the account, its e-mail or the plan's name. They are the machine's owner's and your server's, as `harnesses` is. Of a machine of your project's own, `GET /ai/chats/{chat_id}/execution` gives the chat's members the CLIs without them.

### When the CLI ends a turn

A CLI on the machine can end a turn on its own side: its account is signed out, it reached its usage limit, it does not run the model the chat names. Such a turn ends in one attempt, `failed`, with a code and Palbase's own sentence for it, which the chat's members, your app and your server read. The CLI's own words are its owner's alone: the machine's `last_error` in their list (`GET /ai/machines`), masked as everything the harness says is and at most 1,000 bytes.

| Code | What happened | Asked again |
| --- | --- | --- |
| `harness_signed_out` | The CLI is not signed in on the machine, or its sign-in was refused | Not until the owner signs it in |
| `harness_limit_reached` | Its account reached its usage limit, its rate limit or its credit | Once the limit resets |
| `harness_model_refused` | It does not run the model the chat names | With another model |
| `harness_call_unanswered` | It ended its turn while one of the agent's tools it called had no answer | Yes (`retryable`) |
| `harness_path_unsafe` | `palbase-agent` would start the CLI from, or give it, a folder a session can write: one on its `PATH`, the CLI installed in one, or its own files kept in one | Once the owner moves it |
| `harness_unavailable` | The CLI cannot be started: not installed, too old, not confined where the machine starts only what it confines, or `palbase-agent` on the machine older than this release | Once the owner fixes it (updates `palbase-agent` by running its install command again) |
| `harness_read_only_unheld` | A read-only chat on a CLI or an agent that cannot be held to reading: Gemini CLI, Antigravity CLI on an agent older than this release, or an agent that predates read-only chats | With Claude Code, Codex or Antigravity CLI, on an updated agent |
| `machine_unconfined` | The machine cannot hold the turn's commands to its workspace, so it starts no part of the turn. For a turn of Palbase's own executor: its session policy does not read, its session folder cannot be kept, the sandbox cannot be made, or the Mac's `palbase-agent` is older than this release. For any turn, a coding CLI's too: a background task another session left running in the workspace cannot be ended (a coding CLI's turn whose own sandbox cannot be made ends `harness_unavailable`) | Once the owner fixes what `last_error` names |
| `machine_overloaded` | Before a coding CLI's turn, the machine could not tell in time whether anything an earlier turn left is still working in the workspace, so it starts no part of the turn: its processes could not be listed, on a Mac with no CPU to spare or with a working folder on a mount that does not answer. A Mac that is only slow is waited for | Yes (`retryable`); if it keeps ending so, the owner reads why in `last_error` |

A failure that may pass on its own (the CLI's model service erring or overloaded, a connection that broke) is a failed attempt, tried again as any is. So is a failure Palbase does not recognise as one of the above: it is tried again, and its words are the machine's `last_error`, with the code `harness_refused`.

Claude Code is started with its background work off: a helper it sends is waited for within the turn that sent it, so its result is in that turn's answer and nothing of it is cut off when the turn ends.

Every turn on a harness is started with the turn's configuration alone, as the table says, whether or not the agent has tools or instructions to give it. The CLI must be recent enough to be started so: Claude Code 2.1.314, Codex 0.163.0, Gemini CLI 0.33.0 or Antigravity CLI 1.5.25, or later. An older one, and one whose `--version` says no version the agent can read, is listed under `harnesses` with the status `outdated` and the version it needs (`min_cli_version`). A turn starts a CLI only on a version it read from that very program as the turn starts: on any other it ends at its start, failed, with the sentence that says which CLI, what it printed and what is needed. That sentence is the turn's own reason, as your app reads it.

## macOS VM Profiles & Key Rotation

On Apple Silicon macOS hosts, `palbase-agent` can run isolated VM profiles (`macos-xcode` for native `xcodebuild` / SwiftPM builds — up to 2 concurrent macOS VMs per host — and `linux-vm` for Linux builds):

```bash
palbase-agent vm init --profile macos-xcode
palbase-agent vm status
```

Give a machine a new device key without enrolling it again. Run this on the machine:

```bash
palbase-agent rotate-key
```

The machine keeps its `runner_id` and its enrollment key. You don't restart the agent: it takes up the new key by itself, and the old key stops working at once. A connection opened with the old key is closed, and it gets no more work. If the agent was enrolled with `--state-dir`, pass the same directory here.

A new device key doesn't replace the other keys on the machine, such as the one its secrets are sealed to. If the machine itself may be in someone else's hands, enroll it again with `--reset` instead, and delete the old machine from its pool in Studio.

If the command ends before it gets an answer, it keeps the new key on disk. Run `palbase-agent rotate-key --resume` to finish.

### If a machine is refused after a rotation

An earlier agent doesn't take up the new key while it runs. Restart the agent, and the machine comes back with the same `runner_id`.

If its log says the enrollment key "is bound to another machine", the key was rotated before Palbase kept new keys. Create a new key for its pool in Studio and enroll the machine again with `--reset`, along with the options you first enrolled it with:

```bash
palbase-agent enroll --url <url> --key-file <file> --reset
```

It comes back as a new machine. Delete the old one from the pool in Studio.

## Related

- [AI](https://palbase.studio/docs/backend/ai): agents, chats, runtime environments and workspaces
- [Workspaces](https://palbase.studio/docs/backend/workspaces): standalone workspaces, sync and S3 access
- [AI Variables & Secrets](https://palbase.studio/docs/backend/ai-env): a secret's hosts, sealed or open, its value's rules, the hosts it asked for and the agents' allowed hosts
- [Secrets](https://palbase.studio/docs/backend/secrets): your backend's own secrets
