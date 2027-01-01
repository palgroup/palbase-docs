> The full documentation index: https://palbase.studio/llms.txt

# Messaging

Messaging is chat between a project's people: direct conversations and groups, with answers, threads, reactions, mentions, files, messages for later, messages that go after a while, photos seen once and vanish mode. It is a module every project has, like auth: there is no server to run. The web, iOS and Android clients keep each person's conversations on the device, current over the project's socket, so an app draws them and writes — sending, syncing and catching up are the client's.

- **Web**: `pb.messaging` ([Web Messaging](https://palbase.studio/docs/web/messaging))
- **iOS**: the `PalbaseMessaging` product ([iOS Messaging](https://palbase.studio/docs/ios/messaging))
- **Android**: `studio.palbase:palbase-messaging` ([Android Messaging](https://palbase.studio/docs/android/messaging))

## A person's history is their account's

What a person said and read is kept by the project, not by a phone. Signing out, deleting the app or opening it on a new phone loses nothing: when they sign in again, every conversation comes back from the server.

- **On the device.** Each client keeps a copy of the signed-in person's conversations so the app opens on them at once, without the network. When the person signs out, the copy is dropped, unless the app asks to keep it (`keepOnSignOut`). Kept or not, it is that person's alone: whoever signs in next on the same device never reads it — and, unless copies are kept, a person who signs in drops any another left there.
- **Written offline.** A message written without the network is drawn at once and waits in the device's outbox; it goes once the network is back — once, however often the app retries (each message carries its own `client_message_id`).
- **The socket drops.** What came meanwhile is read from the server's record of what changed for the person (`GET /messaging/sync`) as the socket comes back: nothing is missed.

## Kept encrypted

Every conversation has a key of its own, kept wrapped by the project's key: its messages' words, its title and its files' keys are stored sealed, and a copy of the database or a backup holds none of them in the clear. A file is encrypted on the device, with a key of its own, before it is uploaded: storage holds only what it cannot read. This is not end-to-end encryption, which is a [setting of its own](#end-to-end-encryption): Palbase opens a conversation's messages to deliver them, your server reads them with the secret key, and your organization's owners and admins read them in Studio — each read recorded, with who read it ([Your server](#your-server)). Your team's members see the conversations and the reports, not what was said.

## End-to-end encryption

A standard conversation, as above, is one your project can read. An end-to-end encrypted one is opened on its people's devices alone: neither Palbase nor your project reads, searches or removes what is said in it. It is not offered to every environment yet: Studio says whether it is to yours. No version of the web, iOS, Android, React Native or Flutter SDK opens one yet, so leave the setting `off` until [End-to-end Encryption](https://palbase.studio/docs/messaging/encrypted#today) says that one does.

Which of the two your people open is the environment's setting. Your organization's owners and admins change it in Studio (**Messaging › Encryption**), each time with their passkey; the whole team sees what it is, and who changed it when.

| | New conversations | Conversations there are |
|---|---|---|
| `off` (the default) | Standard | Encrypted ones take nothing new while it is off. They are never opened to the project |
| `optional` | Standard or encrypted, as your app opens them | Go on |
| `required` | Encrypted alone | Standard ones close **for good**: they are read, and nobody writes in them again, whatever you choose later |

Before anything changes, Studio counts what the change does to what there is today: the conversations that close, the scheduled messages that are not sent, how many of the people who write today have a device that can. Requiring encryption is confirmed by typing how many conversations close for good. It is not offered while the project has standard conversations of its people's that are not closed for good, archived ones too.

- **Who can use one.** People who signed in to your app themselves, in a version of it that has encrypted conversations. A guest makes an account first. People [another system signs in](https://palbase.studio/docs/auth/external-sign-in) cannot yet.
- **Your server** says nothing in an encrypted conversation. It makes one read-only, and takes someone out of a group.
- **Your hook** is asked about encrypted conversations too (`encryption: "e2ee"`). While it does not answer none is opened and nobody is added, whatever `on_error` says.
- **Your settings hold.** `retention_days` and `deleted_user_messages` reach the copies on people's devices and in their backups. A device that is off follows once it connects.
- **Support** conversations are standard, and the project reads them. Where encryption is required you say whether they go on.
- **Reports.** What is reported is what the reporter's device shows. Studio says of each message whether it is proven to be what was sent. An owner or an admin opens such a report by name; a secret key sees the list alone.

**For a lawful request**, an owner or an admin counts what there is of one person in Studio (**Messaging › What there is of a person**): how many conversations, messages and files the project can open, and how many are encrypted, which no one can open for you. It is counts alone, and each look is in the access log.

## What people do

- **Direct conversations and groups.** The direct conversation of two people is one, whoever opens it (`POST /messaging/conversations/direct`); a group has up to 1,000 members, an owner, admins, and policies for who writes, who adds people and who changes it.
- **Spaces.** A conversation made with a `space` your app names (`org:<id>`, `project:<id>`) belongs to that place of the app's, for good: the same two people have one direct conversation in each space, and one with none. A person's list, your server's list and search are narrowed to spaces (`?space=`). Your hook is told the space, so it says who may reach whom there.
- **Open groups.** A group is open (`visibility: "open"`, in a space) — found in its space's open groups (`GET /messaging/groups/open?space=`) and joined by the person themselves (`POST /messaging/conversations/{conversation_id}/join`), as a channel — or closed (the default): joined when someone adds you. Your hook says who may make or open one in a space, and who may find and join its groups. One an admin removed does not join again by themselves. An open group stays when its last person leaves, to be found and joined — with no owner or admin left, your server moderates it (`PATCH /messaging/admin/conversations/{conversation_id}`, its members, its messages). Opening a closed group lets whoever joins read what its history shows newcomers.
- **Answers and threads.** A message answers another inline, or in its thread: one level deep, with its count of answers, its last one and who answered, each thread's unread count, and the threads a person follows (`GET /messaging/threads`). A thread's answer may be shown in the conversation too.
- **Changing what was said.** A message is edited within 15 minutes, and removed for everyone by its writer within 48 hours (by a group's admin at any time), or for oneself.
- **Reactions**, several a person to a message; **mentions**; **read receipts** and **typing**; **presence** (online, last seen).
- **Files**: pictures, videos, voice notes and any file, encrypted on the device.
- **For later.** A message scheduled for a time is sent then by the server, the writer's phone off or not; until then only its writer sees it, and may change or take it back. A scheduled message carries text alone.
- **Messages that go.** A conversation's timer (a day, a week, 90 days or any number of days) makes each new message go after it; a message of its own goes after its seconds, counted from when it was sent or from when everyone it was for read it. When a message's time is up it goes from the server and from every device.
- **Seen once.** A photo or a video sent to be seen once (or twice) opens for its seconds and is gone: its file's key is dropped on the server, and the app holds the opened bytes, never the device's copy.
- **Vanish mode** (a direct conversation's): a message read goes once its reader leaves the conversation.
- **Muting** a conversation, or its mentions alone: a muted one sends no push.
- **Blocking** a person: what they send does not reach whoever blocked them (to their writer it looks sent). **Reporting** a conversation, a person or messages: the report is the project's ([Moderation](#moderation)).

**Kept for a report.** What goes from people's screens without their choosing is kept on the server for 14 days, sealed as it was, for a report alone — Messenger reviews a deleted message reported within 14 days, Instagram keeps a vanish-mode message as long:

- a message seen once, its time up, in vanish mode, or taken back by its writer or a group's admin: one who saw it can still report it, and what it said, its files too, goes with the report. Only someone who was in the conversation when it went — and, for a photo or video seen once, who opened it — reports what it said;
- what an edited message said before each change: a report of the message shows its earlier versions, those changed while the reporter was in the conversation. The people in it see the last version alone;
- a group a person deleted — its owner or an admin, or the last to leave: it goes from everyone's list at once, and stays sealed 14 days; those who were in it, when it went or before, report it (the app has it as deleted until then), and the last 30 messages each saw go with their report. Then it is gone.

Nothing else reads what is kept, and after 14 days it is gone — even when the project's retention or a deleted account takes the message sooner: with `deleted_user_messages: delete`, a person deleting their account does not wipe what they took back before. Say so in your app's privacy policy. What the project itself removes — its server, its retention — is kept for nothing: a conversation the project's server deletes goes at once, a group still sealed too.

A person may hide their read receipts (`PATCH /messaging/me`, `read_receipts: false`): in direct conversations they then show no one what they read and see no one's; in groups receipts are always shown.

## Search

A person finds their messages by their words — in one conversation, or across all of theirs — the newest first (`GET /messaging/search`). A word's beginning finds it: "toplanti" finds "Toplantıda", as capitals, accents and the Turkish i's are one. Every word asked must be there, in what was said or in a file's name. Each message found comes with the conversation it is in, the people it shows (who wrote it, and the other person of a direct conversation) and where it says what was asked, to highlight. The app opens the conversation at that message (`around`) and pages back and forward from there. The clients also list, first, the conversations whose name matches.

- **Only what the person sees.** Nothing from before they joined a group that keeps its history from new members, nor after they left; nothing they cleared or removed for themselves, nor an answer in the thread of one; nothing a person they block sent them since, in their direct conversation; nothing removed.
- **Never found.** Messages seen once, and those of vanish mode. A message changed is found by what it says now.
- **Kept encrypted.** Search indexes are stored encrypted per conversation so message words are never readable in plaintext in the database. Search matches word prefixes (a substring in the middle of a word such as `"plantı"` does not match, and a single character matches single-character words only).

Search covers a person's most recent active conversations and does not count against message storage quota.

### By meaning

With the project's `search_by_meaning` setting enabled, a person can also search messages semantically (`GET /messaging/search?by=meaning`), matching related concepts even when none of the exact words appear (for example, `"uçuş saati"` matches `"THY 14:30'da kalkıyor"`). Results are ordered by relevance (`score`), and honor the exact same visibility rules as word search.

- **Opt-in (off by default).** When enabled, message text (excluding system messages, view-once media, and vanish-mode messages) is indexed using an external embedding model, billed under project AI usage ([AI](https://palbase.studio/docs/backend/ai#what-it-costs)). Existing messages are indexed in the background; turning the setting off removes semantic indexes and stops further embedding calls. Disclose semantic search processing in your app's privacy policy when enabled.
- **Kept encrypted.** Semantic vectors are stored encrypted with the conversation's key so database backups hold no plaintext vectors.
- **Rate limits & budget.** Semantic search is rate-limited per user (`429 too_many_searches`, with `Retry-After`). If the project's AI allowance or budget is exhausted (`402 ai_payment_required`), messaging and keyword search continue uninterrupted and new messages are indexed once the allowance is restored.
- **Short messages.** Single-word messages (`"tamam"`) are matched by keyword search rather than semantic indexing.

## Screenshots

A browser does not say when someone takes a screenshot, and a phone cannot always stop one:

| | A photo or video seen once | Vanish mode |
|---|---|---|
| **Android** | The screen is kept out of screenshots and recordings (`FLAG_SECURE`): they come out black | Taken, and the others are told |
| **iOS** | Taken (iOS cannot stop one), and the others are told | Taken, and the others are told |
| **Web** | Not known | Not known |

"Told" is a line in the conversation, as WhatsApp's and Instagram's (`POST /messaging/conversations/{conversation_id}/screenshot`). No app can stop a second phone's camera.

## Pushes and the app in front

A message to someone who is not in the app reaches them as a push, through the project's notifications ([Notifications](https://palbase.studio/docs/backend/notifications)): set up an APNs key and Firebase for the apps first. The push says who wrote and what (`push_preview: false` for "a new message" alone), the app's badge is the person's unread count, and a conversation's messages group together. Support replies always use a generic alert. When the app opens, resolve the push's `conversation_id` through the signed-in customer's Support SDK before showing the reply.

A message's push is of the notify category `messaging`: a person may switch it off in their preferences (`push` › `messaging` — [Web](https://palbase.studio/docs/web/notifications), [iOS](https://palbase.studio/docs/ios/notifications), [Android](https://palbase.studio/docs/android/notifications)) and keep their account's pushes and their calls' ringing, which are transactional. The project's quiet hours and its marketing cap never hold it — a message waiting until morning is a conversation broken — and the person's consent to marketing is not asked for it. One the person switched off is in the project's message log as `skipped` (`preferences`).

While the app is in front, a message's push is not drawn as the system's banner: the client tells the app instead (web `onIncoming`, iOS `incoming()`, Android `incoming`), and the app draws its own banner — none for the conversation already on the screen.

On iOS and Android, the push also brings the message into the device's copy while the app is closed: open it with no network and it is there. On iOS this is the `PalbaseMessagingNotificationService` extension and an App Group ([iOS Messaging](https://palbase.studio/docs/ios/messaging#messages-that-arrive-while-the-app-is-closed)); on Android, the push itself ([Android Messaging](https://palbase.studio/docs/android/messaging#messages-that-arrive-while-the-app-is-closed)).

## Your server

With the secret key, your server makes conversations for people, adds and removes them, says something in a conversation (a booking's confirmation, a support agent), removes a message, and reads what was said — for moderation, support or an export (`GET /messaging/admin/conversations/{conversation_id}/messages`; a file's link: `GET …/messages/{message_id}/attachments/{attachment_id}`, the file opened with the key in its message).

Your organization's owners and admins read the same in Studio (**Messaging › Conversations**, a person's conversations by their user ID) and with the CLI (`palbase messaging:conversations:list --user <id>`, `palbase messaging:messages:list <conversation_id>`). A member of your team sees the conversations, not what was said: the platform refuses them. Every read of people's messages — a file opened too — is recorded with who read it: a developer by name, a key or a token by its id. Studio's **Access log** and `GET /messaging/admin/access-log` (`palbase messaging:access-log`) list them, 400 days.

**Who may write to whom** is everyone, unless the project's hook says otherwise: set `hook` in the settings and the project's endpoint is asked, signed as a webhook is, before a direct conversation is opened, someone is added to a group, a space's open groups are listed or one is joined — `messaging.can_message`, answering whether they may. When it does not answer, `on_error` says what happens: deny (the default; the app tries again) or allow — for a direct conversation and people added to a group alone: a space's open groups (making one, listing, joining) are refused while the hook is silent, whatever `on_error` says, as the hook is all that keeps one organization's groups from another's people; so is an encrypted conversation ([End-to-end encryption](#end-to-end-encryption)). The hook is not asked for each message: a conversation already open stays open until your server closes it.

The hook is POSTed `{ event: "messaging.can_message", action, encryption, from_user_id, to_user_ids, conversation_id, space }` and answers `200 { allowed_user_ids: [...] }`: whom of `to_user_ids` the person may reach — `direct` (a direct conversation), `group_add` (people added to a group); or, `to_user_ids` being the person alone, whether they may have an open group in a space (`open_group`: making one, or opening theirs), find a space's open groups (`list_open`) or join one (`join`) — naming them lets them in. `space` is the conversation's (absent: none). `encryption` is how the conversation is kept: `server`, a standard one, or `e2ee`, an end-to-end encrypted one. A workspace app answers "only people of the same organization".

**Writing as someone.** An assistant your server runs (no session of the person's) sends their words when they ask: `POST /messaging/admin/conversations/{conversation_id}/messages` with `as_user_id` and `via` (`"pal"`; required with `as_user_id`, so the others always know it was not their own hand). The message is theirs as if they sent it — what they may send there, the others' unread counts and pushes from them ("Ayşe (via pal): …", the push's `data.via`) — though not their reading: what they had not read stays unread. Every app shows `via` with it. `thread_id` answers in a thread. Not one of the conversation's people: `403 not_a_member`. Each is in the access log, the person named. From `palbase/server`: `palbase.messaging.adminSendMessage(…)`.

**Events.** Your backend hears of each message and each read, to keep an activity feed — "Ayşe wrote to you", "you were mentioned in #general" — and clear it once the person read the conversation:

- `messaging.message.created`: `{ conversation_id, conversation_kind, space, message_id, seq, kind, sender_id, via, thread_id, mention_ids, recipient_ids, has_attachments, created_at }` — `recipient_ids` are the conversation's people but its writer. With the setting `event_text` on, `text` too: never a message meant to go (vanish mode, seen once, living a while), and the words then stay on the event stream 7 days, outside the sealed store; off (the default), your server reads the message with the secret key.
- `messaging.conversation.read`: `{ conversation_id, space, user_id, read_seq, thread_id }` — a person read a conversation, or a thread of it, further. Their own message is read by them: `sender_id` says it.

One a message, one a read: they go only to what names them — an `@On("messaging.message.created")` handler of `palbase/backend`, a webhook endpoint listing them ([Webhooks](https://palbase.studio/docs/server/webhooks)) — never to an endpoint that takes every event, and are written only while one does (an endpoint made now hears them within 15 seconds).

**Closing a conversation.** When what let two people write ends — one unfollows the other, a booking is over, an event ended — your server makes their conversation read-only: its people still read what was said in it, and nobody writes in it — no message, reaction, edit, file or screenshot notice, no change to its title, picture, timer or vanish mode, nobody added to it or given a role, and a message scheduled in it fails (`read_only`) — while your server still may say and change anything in it, and a group's admins still remove people from it. It is told in the conversation, and undone the same way:

- the direct conversation of two people: `GET /messaging/admin/conversations?user_id=<one>&with=<the other>`;
- read-only, or writable again: `PATCH /messaging/admin/conversations/{conversation_id}` with `{"read_only": true}` (or `false`); the app sees `settings.read_only`, and a write answers `403 read_only`;
- the same call changes what a group's admins may: its title, description, picture and timer, and who writes in it, edits it and adds people (`send_policy`, `edit_policy`, `add_policy`) — a group your server made, too.

**A conversation the platform manages.** A help desk's ticket is a conversation too: the support module makes it, its customer its one member, and writes in it for the customer and for the desk (a message the desk wrote names its `author` — the desk member's name and picture, an id of the desk's, never their account — with `sender_id` null and `via` `"support"`). It carries `managed_by: "support"`. Its customer reads it as any conversation of theirs; they write in it, and it changes, through the support module alone — every messaging route that would change it answers `409 managed_conversation`, your server's too, but muting it and closing its screen. It is in no sync, list or search of theirs unless they name support (`?managed=support`, what the support SDK asks), its live changes go as `managed_changes` (an app's messaging engine hears only `changes` and `typing`, and lists what it hears), and your backend hears none of its messaging events and the project's retention leaves it: support tells what happens in a ticket, and keeps it its own time.

## Moderation

A person reports a message, someone or a conversation from your app. What the reported messages say when reported — their files too, and a message already gone from the screen while it is kept for a report — is copied into the report, sealed, and kept with it whatever becomes of the message.

- **You hear of it**: the `messaging.report.created` event reaches your webhook, and your organization's owners and admins are mailed — at most once an hour for the whole organization, one mail with each environment's reports of the hour. The mail says how many and why, never what was reported; an organization that runs its customers' apps passes each report on to them from the event.
- **Studio**: **Messaging › Reports** lists them. An owner or admin opens one — its reporter's words, the messages and their files — removes the messages for everyone, and marks it resolved in their own words; a member sees the list alone. App stores expect reports to be looked at in good time.
- **The CLI**: `palbase messaging:reports:list`, `palbase messaging:reports:get <id>`, `palbase messaging:reports:resolve <id> --resolution removed`.
- **Your server**: `GET /messaging/admin/reports`, `GET /messaging/admin/reports/{report_id}` (a file's link: `…/attachments/{attachment_id}`), `POST /messaging/admin/reports/{report_id}/resolve`.

A report resolved again is decided anew: each decision stays on it (`decisions`), with who made it and when. It is kept 190 days from the last one — the EU's Digital Services Act keeps a decision open to complaint at least six months, and six calendar months reach 184 days — and two years when never resolved; its copies and files go with it.

## A deleted account

When a person's account is deleted, messaging forgets them at once: their profile, their blocks, their reactions, their scheduled messages and what they hid for themselves go, and they leave every conversation. Their id goes from everything that is kept: where it stood — their messages, what others' messages say of them (a mention, "added", "left"), what a report copied of their messages, the access log's reads — a deleted user stands, `deleted_…`, the same one everywhere, with nothing personal kept. What is kept, for your privacy policy:

| What | Kept | How long |
|---|---|---|
| Their messages | as `deleted_user_messages` says: kept with no one's name on them, or removed | `keep`: as long as the project keeps messages; `delete`: gone at once |
| What went from screens before | what it said, for a report alone | 14 days |
| Reports of their messages | what the messages said, the writer a deleted user | 190 days once resolved, two years when never resolved |
| The access log | reads of their messages, naming a deleted user | 400 days |
| The answer to a request an app sent again (its retry) | as it was given, sealed | 2 days |
| That the account was deleted | its id, so nothing brings them back: a profile, a conversation, a group, a block or a mention for them is refused (`409 user_deleted`, or `user_deleted` among those a group did not take) — a backend syncing as the deletion runs too | 7 days |

## The project's settings

In Studio (**Messaging**), with the CLI (`palbase messaging:settings:set`, `palbase messaging:hook:set`; `palbase config:diff` and `palbase config:copy` compare and copy them between environments), or with the secret key (`GET` and `PUT /messaging/settings`):

| Setting | What it does |
|---|---|
| `retention_days` | Messages older are removed; none (the default): kept for good |
| `push_preview` | Preview ordinary messages by default, or announce only that one arrived. Support replies always hide the content. |
| `deleted_user_messages` | A deleted user's messages: `keep` (the default), their writer shown as a deleted user with nothing personal kept, or `delete` — save what went from screens before, kept its 14 days for a report |
| `hook` | Who may write to whom (above); none: anyone to anyone |
| `search_by_meaning` | Messages are found by what they mean too ([Search](#by-meaning)); off (the default): by their words alone, and no message goes to a model |
| `event_text` | `messaging.message.created` says what the message says ([Events](#your-server)); off (the default): who wrote to whom, not what |

## What it costs

| | Free each month | Past it |
|---|---|---|
| Messages sent | 1 million | $5.25 a million |
| What the messages weigh where they are kept | 1 GiB | $1.05 a GiB-month |

Message storage counts the encrypted message payload and storage metadata (1 GiB holds over a million short messages). File attachments count toward storage, socket deliveries toward realtime messages, and push notifications toward notifications ([Usage & Limits](https://palbase.studio/docs/getting-started/usage-and-limits)). A message sent again with the same `client_message_id` is counted once.

A free project past either is slowed, never stopped: its messages go at about one a second, all its people together. A send waits its turn, 10 seconds at the most; one that would wait longer is `429 slowed` with `Retry-After`, and the clients keep it in their outbox and send it again. Reading, syncing and everything else go on at full speed.
