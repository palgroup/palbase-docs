> The full documentation index: https://palbase.studio/llms.txt

# End-to-end Encryption

An end-to-end encrypted conversation is opened on its people's devices alone: what is said in it, its files and a group's name reach the server encrypted, with keys the server does not have. An app lists, draws and searches it with the same `pb.messaging` as a standard one. What it adds is around the conversation: the person's devices, their backup, and what your project can no longer read.

> **Note:** No app opens an encrypted conversation yet. The web, React Native, iOS and Android SDKs have the calls and keep them closed; the Flutter SDK does not have them yet. This page says which version opens them once one does. Until then [every conversation your app opens is a standard one](#today).

## Today

- **There is nothing to turn on.** Leave the environment's setting `off`. `required` closes its standard conversations for good and lets no other be opened, so nobody could write to anybody.
- A conversation opened without `encryption` is a standard one.
- `encryption: "e2ee"` is refused. In a browser: with `encryption_off` where the environment's setting is `off`, with `device_required` where it is not, and for a guest. In React Native and on iOS and Android: with `device_required`.
- `pb.messaging.security.state` is `disabled`. In a browser: reason `project` where the setting is `off`, `app` where it is `optional` or `required`, and `guest` for a guest, whatever the setting is. In React Native: reason `app`, for everybody. On iOS and Android: reason `app`, and `guest` for a guest.
- A search asks the server.

An app you write now needs no other calls for encrypted conversations later: one `pb.messaging` holds every conversation, and a screen draws both kinds with the same lines. The rest of this page, and of Encrypted Conversations for [the web](https://palbase.studio/docs/web/encrypted-messaging), [iOS](https://palbase.studio/docs/ios/encrypted-messaging) and [Android](https://palbase.studio/docs/android/encrypted-messaging), is what they are **once a version opens them**.

## Quick example

```ts
// src/lib/palbase.ts
import { createClient } from "palbase/web";

export const pb = createClient({ url: "https://k3xq81w4m.palbase.studio", publishableKey: "pb_k3xq81w4m_cZ8yX7wV6uT5" });
```

```ts
// src/secure.ts
import { pb } from "./lib/palbase";

/** Whether this device opens an encrypted conversation: on none today, and on its own once a version opens them. */
export const offersEncrypted = (): boolean => pb.messaging.security.state.status === "ready";

// Whichever kind it is, it is opened, drawn and written in alike. Today it is a standard one.
const chat = await pb.messaging.direct("usr_01a1684c796e7394aa8ec75d893a8fe2");
await chat.send("Hi!");

// The one thing that says which kind it is.
const label = chat.state.security.encryption === "e2ee" ? "End-to-end encrypted" : "Chat";
console.log(label);
```

Show "New encrypted chat" where `offersEncrypted()` says so, and open it with `direct(userId, { encryption: "e2ee" })`. The kind is said once, as a conversation is opened.

## Which kind a conversation is

A conversation's kind is chosen as it is opened and never changes. Once encrypted conversations are open, the environment's setting decides what may be asked for. Your organization's owners and admins change it in Studio ([Messaging](https://palbase.studio/docs/messaging/overview#end-to-end-encryption)).

| Setting | `encryption` left out | `e2ee` | `server` |
|---|---|---|---|
| `off` | Standard | Refused: `encryption_off` | Standard |
| `optional` | Standard | Encrypted | Standard |
| `required` | Encrypted | Encrypted | Refused: `encryption_required` |

- An app that leaves it out follows the setting. When the setting cannot be read, with no network for one, the call fails and nothing is opened.
- Two people have one direct conversation in each `space`, of one kind. Asked for as the other kind, it is refused with `security_mode_conflict`.
- What was said in a standard conversation does not move to an encrypted one, and an encrypted one does not become standard.

## What a conversation says of itself

`security.status` says whether the person can use the conversation on this device, and what they do about it where they cannot:

| Status | What it means | What to show |
|---|---|---|
| `loading` | This device looks the conversation up | Nothing |
| `ready` | It is open. `canSend` is `false` where the person may not write: only admins do, your server made it read-only, the device is [disabled](#a-device-that-is-disabled) | The composer, by `canSend` |
| `device_required` | This device opens no encrypted conversation now | What the [device's state](#the-persons-devices) asks for |
| `group_full` | The group has no room for this device | "This group has no room for this device. It is open on your other one"; it opens by itself once there is room |
| `verification_required` | Somebody the person [verified](#knowing-who-it-is) has a new identity: `userIds` | "Verify them again" |
| `blocked` | The person blocked the other of the two | "You blocked them", with `unblock` |
| `not_recognized` | This device lost its place in the conversation, and only devices it does not know would take it back | What was said, and "Leave, and have somebody add you again" |
| `archived` | It is over, or the person is not in it any more | What was said |
| `not_found` | The person has no conversation with this id | Your "not found" |

`canSend` is `false` in each but `ready`. A standard conversation has `loading`, `ready`, `blocked`, `archived` and `not_found` alone. In both kinds `blocked` is the person's own doing; that the other blocked them, nothing says.

## What the server has

| Encrypted on the device | What the server has |
|---|---|
| Messages, edits and reactions | Who is in a conversation, their roles, and when they came and left |
| Files, their names and their small pictures | Who wrote, when and in which order, kept 90 days at most; how large it was |
| A group's title, description and photo | An open group's `listing`, which those outside read |
| The history in a backup | A person's devices: platform, model, when each was last here |
| What is searched for on the device | Whom a person blocked or muted, and how far they read |

So of an encrypted conversation your app may say, and of a standard one, which each is today, it may not:

- Only the devices of the people in a conversation open its messages, its files and a group's name.
- Neither you nor Palbase can open its history.
- When somebody's security identity changes, the others see it in the conversation.
- On a new phone the history comes back from a backup whose key is in the person's own cloud.

Of neither kind may it say that nobody sees who writes to whom, that a screenshot cannot be taken, that an account cannot be taken over, or that a lost key can be recovered.

**An account can still be taken over.** Whoever controls the person's email address, phone number or your project can sign in as them. The earlier history does not open for that device, messages sent from then on do. It cannot be done quietly: the person's phone says another one took its place, and the people they talk to see the identity change.

## The person's devices

Once encrypted conversations are open, the SDK makes a device of the phone or browser by itself after sign-in; your app calls nothing for it. A person has five at most: one main phone, and those linked to it. Each works while the others are off.

Your app draws what `pb.messaging.security` says of this device. Today it comes to `disabled` everywhere:

| State | What it means | What to show |
|---|---|---|
| `loading` | The SDK sets the device up | Nothing |
| `locked` | The device's secure store does not open yet | Nothing: it goes on once the person unlocks the device |
| `ready` | In use; `deviceCount` is how many the person has, `previous` the main device before this one | Their devices, in settings; `previous`, where there is one |
| `link_required` | The account has another device | The QR code, and "I have no other device" |
| `replaced` | Another phone is the account's main one now | The QR code, to use both, and "Use this phone", to make it the main one again |
| `reauth_required` | The sign-in is too old to make an identity with | Your sign-in screen; it goes on by itself after it |
| `disabled` | No encrypted conversation with this sign-in or app | By its `reason`, below |

| `reason` | Why | What to show |
|---|---|---|
| `project` | The environment's setting is `off` | Nothing; in a conversation the device still holds, that writing is turned off |
| `guest` | A guest makes an account first | Your sign-up |
| `session` | The person was signed in from outside the app: [external sign-in](https://palbase.studio/docs/auth/external-sign-in), a device code | "Not available with this sign-in" |
| `clock` | The device's clock is a day or more off | "Set the date and time"; it goes on by itself |
| `browser` | The browser lacks what it takes, or the page's policy stops it ([Web](https://palbase.studio/docs/web/encrypted-messaging#set-up)) | "Use another browser" |
| `app` | The app's version of the SDK opens none: each, [today](#today) | Nothing today; "Update the app" once a later version of your app opens them |
| `storage_full` | The device has no room left | "Your device is full. Once you make room, your messages come and go by themselves" |
| `storage_damaged` | This version of the app cannot read what the device keeps of them | "Update the app. If that does not help, sign out and in again; without a backup, this device's history goes" |

### A device that is disabled

It keeps what it holds. Whatever the `reason`, the encrypted conversations already on the device are listed, read and searched as before, and their `security.status` stays `ready`; with `storage_damaged`, those that can still be read. Writing is what changes:

| `reason` | `canSend` | What the person writes |
|---|---|---|
| `project` | `false` | Refused: `encryption_off` |
| `guest`, `session`, `browser`, `app` | `false` | Refused: `device_required`. A message that waited to go already is kept, and waits |
| `storage_full` | `false` | Refused: `storage_full`. A message that waited is kept, and goes once there is room |
| `storage_damaged` | `false` | Refused: `storage_damaged` |
| `clock` | `true` | Waits as `pending`, as it does with no network, and goes by itself once the clock is right |

So draw the composer by `canSend`, and say why from the device's `reason`. The SDK erases nothing of a damaged store and signs nobody out: leave signing out to the person.

### Taking the account over

`previous` is there for seven days after a device takes the account over: the `model` of the main device until then, and when it was added. A person who does not know that device learns from it that somebody else had their encrypted conversations. Both are empty where nobody can say which it was. There is no `previous` where the account had no other main device, where that one scanned this one's code, after the person's own `reset()` on their main device, and where they signed out of this device and in again.

"I have no other device" and "Use this phone" both call `reset()`. It begins a new identity for the account: every other device is signed off from encrypted conversations, and the people the person talks to see the change. It asks for a fresh sign-in and cannot be undone, so ask first.

### A new phone

Signing in on a new phone makes it the main one: conversations go on there at once, and the history comes back from the [backup](#backup). The old phone says `replaced`. Deleting the app and installing it again is the same as a new phone. Where the account has a browser and no phone, a new phone starts with `link_required`: the browser reads its code, or the person calls `reset()`.

Opening the app on an old phone never makes it the main one.

### Linking a device

A browser, a tablet or a second phone shows the code of its `link_required` state, and the main phone scans it: `approveLink(code)`. The SDK renews the code every few minutes; draw the state's as it changes. The main phone alone links a device (`primary_device_required`), and a sixth is refused with `device_limit`.

`devices()` lists them, and `revokeDevice(id)` cuts one off: it reads nothing written from then on. What it already read stays on it.

## Backup

Once encrypted conversations are open, the main phone backs their history up by itself. The backup is encrypted on the phone; its key is in the person's iCloud Keychain on an iPhone, and with their Google backup on Android, where the phone has a screen lock. Palbase holds the encrypted pieces and never the key.

| State | What it means | What to show |
|---|---|---|
| `on` | `lastCompletedAt`: all that was on the phone by then is in it. `missingFiles`: how many files are not. `passkey`, `recoveryKey`: whether the person has one that opens it | When it was last complete, and the second key they do not have yet |
| `off` | The person turned it off | A switch, `enable()` |
| `restoring` | The history comes back; `progress` from 0 to 1, `asOf` the time it goes up to | A bar. Conversations work meanwhile |
| `key_required` | The key is not on this phone | "Restore with a passkey", `restore()`, and "with a recovery key", `restore(key)` |

- **Offer a second key to everyone.** The SDK cannot tell whether the cloud will bring the key to the next phone: it does not from an iPhone to Android, and Google brings it only as the new phone is set up from a backup. `addPasskey()` lets a passkey open the backup, on iOS 18.4 and later; `recoveryKey()` is the key as text, for the person to keep.
- **The recovery key stays the same until the person asks for another.** The first `recoveryKey()` makes it, and each later one on that phone gives the same. On a new phone, where the person wrote theirs down before, it is refused with `recovery_key_exists`: that one is still good, and the phone cannot show it. `renewRecoveryKey()` makes another, and the one before no longer opens the backup, so ask first.
- **Either call asks the phone's owner first**, by their face, fingerprint or passcode. A phone with no screen lock gives no key (`device_lock_required`), and its backup goes on.
- **A lost key is lost.** With no key in the cloud, no passkey and no recovery key, the history does not come back. Neither you nor Palbase can help. Conversations go on from that day.
- **A person keeps 10 GiB.** Once it is full, the oldest files make room.
- `disable()` deletes the backup and every copy of its key. It stays off on the next phone too.
- **A browser writes none.** It shows the main phone's. What is on a browser alone is lost with it.

Before a person signs out, warn them when `deviceCount` is 1 and the backup is `off`: the history goes with the device. What was written after `lastCompletedAt` goes as well.

## Knowing who it is

When somebody's identity changes (a new phone, a `reset()`), an encrypted conversation has a line of kind `security` that says so. Draw it; do not hide it behind a default.

Two people make sure of each other in person: one shows the code of `verificationCode(userId)`, the other scans it with `verify(code)`, which answers whose it is. A code that does not match that person's identity is refused with `identity_mismatch`. After that, a new identity of theirs closes the conversation (`verification_required`) until they are verified again. It counts on the device that scanned: a person with a phone and a browser verifies on each.

A line of kind `unverified` is a message whose writer's identity is still being checked against the public directory of keys. Draw it as such: it becomes a `message` by itself. A `system` line of a group has `unverified` for the same: who added or removed somebody, changed the title or a role, or did any other thing the line tells of, is still being checked. `actor_id` names them meanwhile, and `unverified` turns `false` by itself. It is always `false` in a standard conversation, and where nobody in particular did it (`actor_id` is `null`).

## Groups

An encrypted group is made and run with the same calls as a standard one, once a version opens them. What differs:

- **It holds 1,000 people and 3,000 devices.** Somebody who does not fit is not added, reason `group_full`: a person comes in with all their devices, or not at all. Where a member's new device does not fit, the group is not in that device's list and goes on on their others. Opened there by its id, as from a notification, it says `group_full`, and each call that writes in it is refused with that code. It opens by itself once there is room.
- **Somebody without a device yet is not refused.** `notAdded` says `not_ready`, `pendingMemberIds` lists them, and they come in by themselves once they have one.
- **A change of members can hold what is written for a moment.** `waitingFor` says why, `members` or `removal`, and it goes by itself after.
- **An open group's `listing` is not encrypted.** Those outside read its title, description and photo to find the group; a group without one is refused with `listing_required`. The group's own title stays encrypted.
- **Joining takes a member's device.** `join` answers `pending` until one of them is online, for up to 7 days; `cancelJoin` takes it back.
- **Who comes in later does not read what was said before.** `history_for_new_members` is refused with `history_unavailable`.
- **Your server adds nobody.** It takes a person out, and makes the group read-only.
- **One member cannot hold it up.** A changed app can send a change of the group that the others' devices cannot follow. Once it stops the devices of more than half of the people seen in the last seven days, two people at least, the conversation goes on in a new group by itself, with the same id, people and history. To those who run the group, a member's `unreadableChanges` says how many people stopped at a change of theirs in those seven days: as those people's devices say it, so a reason to look, not proof. An owner or admin takes the member out as any other.
- **An admin who lost their phone** is `suspended`: another who runs the group gives them the role again.

## Messages

| | In an encrypted conversation |
|---|---|
| Files | Ten of 100 MiB each in a message. The SDK makes the small picture and reads the size and the length by itself |
| Offline | A message is drawn at once and tried for 7 days |
| `action_required` | The message waits for the person: people came in since (`roster_changed`), somebody's identity changed (`identity_changed`), or its 7 days are over (`send_expired`). `retry` sends it to who is there now, `discard` lets it go |
| Scheduled | It waits on this device and goes once the app runs at its time; words alone (`scheduled_files`) |
| A device that was off | After 30 days some messages are gone from the server: a `security` line, `messages_missing`, stands where they were |
| `status`, `readers` | How far a message came, as in a standard one. Where one of two people hides their read receipts, it goes as far as `delivered` |
| Edit | Within 15 minutes, as in a standard one |
| Remove for everyone | Its writer within 48 hours, who runs the group at any time, as in a standard one. Until the server has taken it, the message stands as it was, with `removing`, and then says `deleted` |
| Mute | `all` or `none`. `mentions` is refused with `mentions_unavailable`: the server does not see whom a message names |
| Your settings | `retention_days` reaches the copies on devices and in backups |

A message to somebody who has no device yet waits until they do.

A removal that could not go is not shown as done: the message stands, `removing` is `false` again, and its `error` says why (`send_expired`, `delete_window_passed`, `conversation_closed`, `read_only`). `retry` with the message's id removes it again, and `discard` leaves it as it is. While it is being removed, an edit is refused with `not_editable` and a reaction with `cannot_react`. In a standard conversation `remove` waits for the server and is refused itself.

## Notifications

An encrypted message's push, as it goes through Apple, Google or the browser's push service, says "New message" and nothing of who wrote or what. The device reads the message and writes the notification itself. It stays "New message" where the device cannot: on an iPhone whose app has no notification extension, or that was restarted and not unlocked yet; and where your project's `push_preview` is off.

What is read on another device, taken back or over by its timer goes from the screen by itself.

## Search

Today a search asks the server. On a device that holds an encrypted conversation of the person's, a search across conversations stays on the device, through both kinds: what is asked for does not reach the server, whatever the environment's setting or the device's state is by then. It finds what this device has read so far. `scope: "server"` asks the server, which has the standard ones alone, and `by: "meaning"` needs it (`search_scope_required`).

A device that holds none yet searches the same way where the environment has encrypted conversations. Those who cannot have one are the exception, a guest and an app whose SDK has none (`disabled`, reason `guest` or `app`): their search asks the server.

## Reports

Of an encrypted conversation a person reports what their own device shows. `prepareReport` answers a preview of what goes to your team; nothing leaves before `submit()`. The files go only where they are named. `report`, which has no preview, is refused in an encrypted conversation with `preview_required`.

Messages that were taken back, ran out or were seen once can be reported for 14 days: `goneMessages()` lists them, without their words.

## Errors

A refused call is a `PalbaseError` with one of these codes, the same on every platform. Today whatever asks for an encrypted conversation, or for the person's devices, is refused with `device_required` or `encryption_off`.

| Opening and writing | |
|---|---|
| `encryption_off`, `encryption_required` | The environment's setting does not allow this kind; once it is `off`, nor writing in an encrypted conversation there is |
| `security_mode_conflict` | The two have a conversation of the other kind there |
| `device_required` | This device opens no encrypted conversation now, and writes in none: draw its [state](#the-persons-devices) |
| `storage_full`, `storage_damaged` | The device has no room left; what it keeps cannot be read. Its [state](#the-persons-devices) says so too |
| `listing_required` | An open encrypted group needs a `listing` |
| `not_allowed` | Your [hook](https://palbase.studio/docs/messaging/overview#your-server) does not let the person write to somebody there, or make, find or join the group; or the other person blocks them, which it does not say |
| `blocked` | The person blocked the other: once they unblock them, `retry` sends what waited |
| `removed` | An admin took the person out of the open group: somebody in it adds them back |
| `read_only` | Your server made the conversation read-only: nobody writes in it or joins it |
| `group_full` | No room for the person, or for this device |
| `photo_file_required`, `photo_address_required` | An encrypted group's photo is a file, a standard one's an address |
| `history_unavailable`, `mentions_unavailable` | Not in an encrypted conversation |
| `scheduled_files` | A message for later takes words alone |
| `not_waiting` | The message cannot be let go: the server may have it |
| `not_editable`, `cannot_react` | The message takes no edit, no reaction: it is removed, or being removed |
| `preview_required`, `search_scope_required` | Use `prepareReport`; ask with `scope: "server"` |

| Devices, verifying and backup | |
|---|---|
| `invalid_code`, `pairing_expired` | Not one of the app's codes; the code is old: scan the one on the screen now |
| `device_limit` | The person has five devices |
| `primary_device_required` | Only the main phone does this |
| `reauth_required` | Sign in again, then try again |
| `identity_mismatch` | The code does not match that person's identity: do not go on as if it did |
| `invalid_recovery_key`, `other_account` | Not a recovery key; another person's |
| `backup_not_opened` | The passkey or the recovery key given does not open this backup |
| `no_backup`, `backup_off` | None waits to be restored; the person turned it off |
| `passkey_no_secret`, `passkey_unavailable` | This passkey, or this device, cannot keep a key: offer the recovery key |
| `passkey_cancelled` | The person closed the prompt, or the phone did not take them for its owner |
| `recovery_key_exists` | The person wrote a recovery key down on another phone, and it is still good: they keep it, or ask for another with `renewRecoveryKey` |
| `device_lock_required` | The phone has no screen lock, so it gives no recovery key: ask the person to set one up, then call again |

`network_error`, `temporarily_unavailable`, `devices_changed`, `store_locked` and `rate_limited` pass: try again.

## What there is not yet

No SDK opens an encrypted conversation [today](#today). Beside that, there is nothing for:

- **React Native and Flutter.** React Native has the calls of the web, and nothing that would open an encrypted conversation there; the Flutter package has no `security`.
- **Apps your people signed in to from outside.** [External sign-in](https://palbase.studio/docs/auth/external-sign-in) and device codes make no device.
- **A backup from a browser.**
- **Anything your server writes** in an encrypted conversation: no messages, no assistant, no search on its side.
