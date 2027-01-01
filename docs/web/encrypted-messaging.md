> The full documentation index: https://palbase.studio/llms.txt

# Encrypted Conversations

An end-to-end encrypted conversation in the browser is one of `pb.messaging`'s: opened with `encryption: "e2ee"`, and drawn, written in and searched with the calls of [Messaging](https://palbase.studio/docs/web/messaging). This page is what a web app does beside them: the page's policy, the screen that links the browser to the person's phone, verifying somebody, and what waits for the person. What the encryption covers, each state and every error code are in [End-to-end Encryption](https://palbase.studio/docs/messaging/encrypted).

> **Note:** No browser opens an encrypted conversation yet. `palbase` has the calls and keeps them closed: `encryption: "e2ee"` is refused with `device_required` or `encryption_off`, and `security.state` is `disabled` ([Today](https://palbase.studio/docs/messaging/encrypted#today)). What is on this page compiles now and does its work **once a version opens them**; [End-to-end Encryption](https://palbase.studio/docs/messaging/encrypted) says which.

## Quick example

A screen that draws both kinds. Today its conversation is a standard one:

```ts
// src/lib/palbase.ts
import { createClient } from "palbase/web";

export const pb = createClient({ url: "https://k3xq81w4m.palbase.studio", publishableKey: "pb_k3xq81w4m_cZ8yX7wV6uT5" });
```

```ts
// src/secure-chat.ts
import type { Entry } from "palbase/web";
import { pb } from "./lib/palbase";

function line(entry: Entry): string {
  switch (entry.kind) {
    case "message":
      return entry.message.text ?? "a file";
    case "unverified":
      return `${entry.message.text ?? "a file"} (checking who wrote it)`;
    case "pending":
      return `${entry.message.text ?? "a file"} (${entry.item.state})`;
    case "security":
      return entry.event.type === "identity_changed" ? `${entry.event.userId} has a new security identity` : "Some older messages are not on this device";
    case "system":
      return `The conversation changed: ${entry.event.type}${entry.event.unverified ? " (checking who did it)" : ""}`;
  }
}

const chat = await pb.messaging.direct("usr_01a1684c796e7394aa8ec75d893a8fe2");
const stop = chat.subscribe(() => {
  const { security, entries } = chat.state;
  console.log(security.encryption === "e2ee" ? "End-to-end encrypted" : "Chat", security.canSend);
  console.log(entries.map(line).join("\n"));
});
await chat.send("Hi!");
stop();
```

The lines are those of a standard conversation. `security` and `unverified` lines come in an encrypted one alone: a list that leaves them out hides from the person that somebody's identity changed. `direct(userId, { encryption: "e2ee" })` opens an encrypted one, where `security.state` is `ready`; left out, the conversation is of the kind [the environment's setting](https://palbase.studio/docs/messaging/encrypted#which-kind-a-conversation-is) says.

## Set up

The browser's part runs in a worker of the package, which your bundler takes with it. It is loaded where the environment's setting is `optional` or `required`, and nowhere else.

A page that sends a `Content-Security-Policy` adds, for encrypted conversations to open in it:

| Directive | Source | For |
|---|---|---|
| `script-src` | `'wasm-unsafe-eval'` | The encryption, which is WebAssembly |
| `worker-src` | `'self'` | The worker it runs in |
| `connect-src` | `'self'` | The WebAssembly file |
| `media-src` | `blob:` | The small picture of a video the person sends |

Where one is missing, the device's state is `disabled`, reason `browser`, and the console names it: `End-to-end encryption does not run here: the page's Content-Security-Policy stops it. Add 'self' to worker-src`. The reason is the same in a browser that lacks Ed25519 or Web Locks, and on a page that is not served over `https` (`localhost` is fine).

For notifications, copy the [service worker](https://palbase.studio/docs/web/notifications#the-service-worker) again each time you update `palbase`: a copy older than the version that opens encrypted conversations cannot read their messages, and says "New message".

## This browser's state

Once encrypted conversations are open, the SDK makes a device of the browser after sign-in. Where the person has a phone already, the phone links it by a QR code. Draw what the state says beside the encrypted conversations; standard ones work whatever it is. Show this screen from the day your app offers encrypted chats: today the state is `disabled` for everybody, and a guest who made an account would have none still.

```ts
// src/device-screen.ts
import type { DeviceState } from "palbase/web";
import { pb } from "./lib/palbase";

type Reason = Extract<DeviceState, { status: "disabled" }>["reason"];

const NOT_HERE: Record<Reason, string | null> = {
  project: null, // the environment has no encrypted conversations: nothing to say
  guest: "Make an account to use encrypted chats",
  session: "Encrypted chats do not work with this sign-in",
  clock: "Set this computer's date and time",
  browser: "Encrypted chats do not work in this browser",
  app: null, // no version of the SDK opens them yet; later: "Update the app to use encrypted chats"
  storage_full: "This computer is full. Once you make room, your encrypted chats go on by themselves",
  storage_damaged: "Your encrypted chats do not open here. Reload the page. If that does not help, sign out and in again: what is on this browser alone goes",
};

/** What to show; null: nothing. */
function screen(state: DeviceState): { words: string; qr?: string } | null {
  switch (state.status) {
    case "loading":
    case "locked":
      return null;
    case "ready": // who had them until this browser, for seven days
      return state.previous && { words: `Until this browser, your encrypted chats were on ${state.previous.model ?? "another device"}. If it was not yours, somebody else had them` };
    case "link_required":
    case "replaced":
      return { words: "Scan this code with your phone, or go on without it", qr: state.qr };
    case "reauth_required":
      return { words: "Sign in again to open your encrypted chats" };
    case "disabled": {
      const words = NOT_HERE[state.reason];
      return words ? { words } : null;
    }
  }
}

const { security } = pb.messaging;
const draw = () => console.log(screen(security.state));
const stop = security.subscribe(draw); // another code every few minutes, and the moment the phone links it
draw();
stop();
```

`qr` is the code's text: draw it with the QR library you use. "Go on without it" is `reset()`, for a person who has no other device. It signs their other devices off, shows their new identity to the people they talk to and cannot be undone, so ask first. Where the sign-in is not fresh it is refused with `reauth_required`: sign the person in again and call it once more.

A `ready` browser that took the account over from another main device names it in `previous` for seven days: `{ model, addedAt }`, both `null` where nobody can say which it was. Show it: a person who does not know that device learns that somebody else had their encrypted conversations. `previous` is `null` where there was none, where a phone scanned the browser's code, and where the person signed out of this browser and in again.

While the browser has no device, opening an encrypted conversation is refused with `device_required`, and one that is there says it as its `security.status`. Where its state is `disabled`, the ones it holds already are still listed, read and searched; `canSend` says whether the person writes there, [by the reason](https://palbase.studio/docs/messaging/encrypted#a-device-that-is-disabled).

## Their devices

The list, and cutting one off, for your settings page. Today both are refused with `device_required` or `encryption_off`.

```ts
// src/devices.ts
import { pb } from "./lib/palbase";

const { security } = pb.messaging;

const devices = await security.devices();
for (const d of devices) {
  console.log(d.name, d.platform, d.lastActiveAt, d.current ? "this one" : "", d.primary ? "main" : "");
}

/** From a tap beside a device that is lost: it reads nothing written from now on. */
export async function cutOff(deviceId: string): Promise<void> {
  await security.revokeDevice(deviceId);
}
```

## Verifying a person

Two people compare codes face to face: one shows theirs, the other scans it.

```ts
// src/verify.ts
import { pb } from "./lib/palbase";

const { security } = pb.messaging;

/** This device's code, for that person to scan. */
export async function codeFor(userId: string): Promise<{ qr: string; verified: boolean }> {
  return security.verificationCode(userId);
}

/** What the camera read: whether it is the code of the person the chat is with. */
export async function isTheirs(userId: string, code: string): Promise<boolean> {
  try {
    return (await security.verify(code)).userId === userId;
  } catch (e) {
    if ((e as { code?: string }).code === "identity_mismatch") return false;
    throw e;
  }
}
```

A person verified this way who gets a new identity closes the conversation: `security.status` is `verification_required` and `userIds` names whom to verify again. The browser knows what was scanned in it alone: a person who verified somebody on their phone does it here too.

## What waits for the person

A message that the SDK will not send without asking is a `pending` line whose `item.state` is `action_required`; `item.error` says why: `roster_changed`, `identity_changed` or `send_expired`. A message the person removed for everyone stands with `removing` until the server has taken it; where that did not go, the message has an `error`. The same two calls answer both.

```ts
// src/waiting.ts
import type { ConversationView } from "palbase/web";

const WHY: Record<string, string> = {
  roster_changed: "People joined since you wrote this. Send it to them too?",
  identity_changed: "Somebody here has a new security identity. Send it?",
  send_expired: "This was not sent for a week. Send it now?",
};

export async function answerWaiting(chat: ConversationView, ask: (question: string) => Promise<boolean>): Promise<void> {
  for (const entry of chat.state.entries) {
    if (entry.kind === "message" && entry.message.error) {
      if (await ask("This was not removed for everyone. Try again?")) await chat.retry(entry.message.id);
      else await chat.discard(entry.message.id); // it stays as it was
    }
    if (entry.kind !== "pending" || entry.item.state !== "action_required") continue;
    const { clientMessageId, error } = entry.item;
    if (await ask(WHY[error ?? ""] ?? "Send it?")) await chat.retry(clientMessageId);
    else await chat.discard(clientMessageId);
  }
}
```

## Groups

With `encryption: "e2ee"`, which is refused [today](https://palbase.studio/docs/messaging/encrypted#today):

```ts
// src/secure-group.ts
import { pb } from "./lib/palbase";

const input = document.querySelector<HTMLInputElement>("input[type=file]")!;
const picture = input.files![0];

const { conversation: team, notAdded } = await pb.messaging.group({
  title: "Design",
  memberIds: ["usr_01a1684c796e7394aa8ec75d893a8fe2"],
  encryption: "e2ee",
  photo: { data: picture, contentType: picture.type }, // a file: the server does not see it
});
for (const { user_id, reason } of notAdded) {
  if (reason !== "not_ready") console.log(user_id, "was not added:", reason); // not_ready comes in by itself
}
if (team.state.group?.waitingFor) console.log("People are coming in: what is written goes in a moment");

// A group its space finds: the listing is what those outside read, and is not encrypted.
const { conversation: open } = await pb.messaging.group({
  title: "Design",
  space: "org:2f6c0c1e-8a3b-4c1d-9e5f-0a1b2c3d4e5f",
  encryption: "e2ee",
  visibility: "open",
  listing: { title: "Design", description: "All that is on the screen" },
});
console.log(open.id);
```

`join(id)` into one answers `state: "pending"` until a device of somebody in it takes the person in; the conversation opens by itself then. The limits, and what a group's members see, are in [Groups](https://palbase.studio/docs/messaging/encrypted#groups).

## Notifications

`pb.notify.push.subscribe()` is all there is to turn on ([Notifications](https://palbase.studio/docs/web/notifications)): the service worker reads an encrypted message on the device and shows it, and the project is not told that it was delivered or opened, for that would say when a person reads. Open its conversation when it is tapped, as a standard one's:

```ts
// src/opened.ts
import { pb } from "./lib/palbase";

pb.notify.onOpened(async ({ data }) => {
  const about = await pb.messaging.opened(data); // null: the push is not a message's
  if (about) window.location.assign(`/chats/${about.conversationId}`);
});
```

## Reporting

A report of an encrypted conversation shows the person what goes with it before anything does:

```ts
// src/report.ts
import type { ConversationView, ReportPreview } from "palbase/web";

export async function reportMessage(chat: ConversationView, messageId: string, confirm: (preview: ReportPreview) => Promise<boolean>): Promise<void> {
  const draft = await chat.prepareReport({ reason: "harassment", messageIds: [messageId] });
  if (await confirm(draft.preview)) await draft.submit();
  else draft.cancel();
}
```

`attachmentIds` adds files of those messages; what is not named stays with the person (`preview.withheldFiles`).

## What the browser keeps

Of encrypted conversations, once a version opens them:

- **The keys.** Your site's code cannot read them. Code that gets into your site can use them while the site is open, and copy what was said until then. Whoever can read the computer's files (malware, a backup of the browser's profile) can copy the keys and what the browser keeps of the conversations: the disk's own encryption is what guards them. A browser taken off the person's devices reads no new message.
- **No backup.** A browser writes none. Its history is what it received since it was linked. Clearing the site's data removes it, and the device with it. `security.backup.state` is the backup of the person's phone, for a settings page to show.
- **After signing out** the device is off the person's account and its keys are gone. What was said goes too, unless `keepOnSignOut` is true ([Messaging](https://palbase.studio/docs/web/messaging#signing-out)).

One thing holds today already. **A page view goes without the browser's title** once a browser heard that the environment's setting is `optional` or `required`: a chat app puts names in it, or what was said. `pb.analytics.page({ title })` sends the one you give. In every other environment nothing changes.

## Related

- [End-to-end Encryption](https://palbase.studio/docs/messaging/encrypted) — what the server has, every state and error, the limits.
- [Messaging](https://palbase.studio/docs/web/messaging) — the calls both kinds share.
- [Moving to the New Messaging](https://palbase.studio/docs/messaging/upgrade) — for an app that used `pb.messaging` before.
