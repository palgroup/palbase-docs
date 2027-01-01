> The full documentation index: https://palbase.studio/llms.txt

# Moving to the New Messaging

From `palbase` 0.204.0, iOS 0.94.0 and Android 0.78.0 on, `pb.messaging` has one shape for every conversation, whichever way it is kept, and an app that used it before changes its code once: what a line of a chat is, where a conversation's name and members are, and a few calls. Nothing changes for the people who write: their conversations, what waits to be sent and what is scheduled stay. Your server's code stays as it is.

The shape has room for [end-to-end encrypted conversations](https://palbase.studio/docs/messaging/encrypted), which **no app opens yet**. Until one does, every conversation your app opens is a standard one, as before.

## Quick example

The two screens every chat app has, on the web:

| | Before | Now |
|---|---|---|
| A row of the list | `item.last_message?.text` | `item.last?.kind === "message" ? item.last.message.text : null` |
| Whom a chat is with | `state.conversation?.peer_id` | `state.userId` |
| A line of a chat | `entry.kind === "message" ? entry.message.text : entry.item.request.text` | `entry.message.text`, in `message` and `pending` lines; a `system` line has `entry.event` |

The compiler names each line to change. On the web three things change without one; [iOS](#ios) and [Android](#android) have their own:

- **`onIncoming` tells of less.** It told of every message somebody else wrote. It tells now of what a notification would come for if the app were closed: at `none` nothing, in a muted conversation and at `mentions` only what names the person, and an answer that only its thread shows where they follow the thread or are named. A support ticket's messages do not come here. Its second argument, `onScreen`, says whether the person looks at where the message was written, so an app that skipped the open conversation itself need not any more.
- **`push-sw.js` is another file.** Copy it to your site again ([Notifications](https://palbase.studio/docs/web/notifications#the-service-worker)).
- **What the browser kept goes at every sign-out**, also in an app that did not use `pb.messaging` since the page was opened, unless `keepOnSignOut` is true.

## Web and React Native

In the tables `messaging` is `pb.messaging`, `chat` is `messaging.conversation(id)`, `state` is `chat.state`, and `group` is `state.group`, which is `null` in a conversation of two.

### Calls

| Before | Now |
|---|---|
| `messaging.send(id, "Hi")` | `chat.send("Hi")` |
| `messaging.markRead(id, seq)` | `chat.markRead(seq)` |
| `messaging.markRead(id, undefined, rootId)` | `messaging.thread(id, rootId).markRead()` |
| `messaging.typing(id)`, `messaging.typing(id, rootId)` | `chat.typing()`, `messaging.thread(id, rootId).typing()`: call it at every key, there is nothing to wait for |
| `messaging.api.addMembers({ path: { conversation_id: id }, body: { user_ids } })` | `messaging.addMembers(id, userIds)`, which answers who did not come in, and why |
| `messaging.api.removeMember({ path: { conversation_id: id, user_id: userId } })` | `messaging.removeMember(id, userId)` |
| `messaging.api.updateMember({ path: { … }, body: { role } })` | `messaging.setRole(id, userId, role)` |
| `messaging.api.clearConversation({ path: { conversation_id: id } })` | `messaging.clear(id)` |
| `messaging.api.listBlocks()`, a page at a time | `messaging.blockedUsers()`: the ids of all of them. `messaging.profiles(ids)` says who they are: it takes any number of ids now, none too, and keeps their order ([Whom the person blocked](https://palbase.studio/docs/web/messaging#whom-the-person-blocked)) |
| `messaging.ready()`, `messaging.sync()`, `messaging.flush()` | Nothing: `messaging.conversations().state.synced` says when the list is up to date |
| `chat.refresh()` | Nothing: a conversation is read as it is opened, and again once the network is back |
| `messaging.close(id)` | Nothing: in vanish mode what was read goes once nothing on the page listens to the conversation. Call what `chat.subscribe()` returned as the person leaves it |
| `const chat = await messaging.join(id)` | `const { state, conversation: chat } = await messaging.join(id)`; `state` is `joined` or `pending` |
| What `edit`, `react`, `unreact`, `update`, `screenshot` and `editScheduled` answered | Nothing: the conversation's state, and `messaging.scheduled().state`, have what changed |
| `messaging.report({ conversation_id, user_id, message_ids, reason, note })` | `messaging.report({ conversationId, userId, messageIds, reason, note })`; of the answer, `id` stays, and `created_at` and `status` are gone |

### A conversation's state

`state.conversation` and `state.members` are gone.

| Before | Now |
|---|---|
| `state.conversation.kind === "group"` | `group !== null` |
| `state.conversation.peer_id`, `.space`, `.managed_by` | `state.userId`, `.space`, `.managedBy` |
| `state.conversation.title`, `.description`, `.photo`, `.visibility`, `.member_count` | `group.title`, `.description`, `.photo?.url`, `.visibility`, `.memberCount` |
| `state.conversation.settings.timer_seconds`, `.vanish`, `.read_only` | `state.timerSeconds`, `.vanish`, `.readOnly` |
| `state.conversation.settings.send_policy`, `.edit_policy`, `.add_policy`, `.history_for_new_members` | `group.sendPolicy`, `.editPolicy`, `.addPolicy`, `.historyForNewMembers` |
| `state.conversation.me.unread_count`, `.muted_until`, `.notify_level` | `state.me.unread_count`, `.muted_until`, `.notify_level` |
| `state.conversation.me.state === "active"` | `state.security.status !== "archived"`. A deleted conversation is `archived` too (`state.conversation.deleted`) |
| `state.members`, each with `user_id`, `role`, `state` | `group.members`, each with `userId` and `role`: those who are in it now. The person's own role is there too, no longer in `me.role` |
| `state.members`, each with `delivered_seq`, `read_seq` | `message.status` of the person's own message: `"sent"`, `"delivered"` or `"read"`; `chat.readers(message.id)` says who |
| Whether the person may write, put together from the policy, the role and `read_only` | `state.security.canSend` |

### Lines

`state.entries` of a conversation and of a thread. Every entry has an `id`, for a list's keys.

| Before | Now |
|---|---|
| `entry.message.kind === "system"`, `entry.message.system` | `entry.kind === "system"`, `entry.event` |
| `entry.message.kind === "call"` | `entry.message.call !== null` |
| `entry.message.kind === "media"` | `entry.message.attachments.length > 0` |
| A `pending` line's `entry.item.request.text`, `entry.item.createdAt` | `entry.message.text`, `entry.message.createdAt` |
| `entry.item.attempts` | Gone; `entry.item` keeps `clientMessageId`, `state` and `error` |
| A message that was not sent | It waits for the person: `chat.retry(entry.item.clientMessageId)` sends it again, `chat.discard(…)` lets go of it |
| A message's `client_message_id`, `kind`, `system`, `version`; an attachment's `file_key` | Gone |

`unverified` and `security` lines are an encrypted conversation's alone. A screen that draws them now draws both kinds then ([Encrypted Conversations](https://palbase.studio/docs/web/encrypted-messaging)).

### The list

`messaging.conversations().state.items`. A row has `id`, `encryption`, `title`, `photo`, `space`, `me` and these; the rest is in the conversation's own state.

| Before | Now |
|---|---|
| `item.peer_id`, `item.managed_by`, `item.photo` | `item.userId`, `item.managedBy`, `item.photo?.url` |
| `item.last_message`, a message | `item.last`, an entry as in a conversation |
| `item.last_message_at` | `item.at` |

### Threads, messages for later, search, open groups

| Before | Now |
|---|---|
| `thread.state.root`, and `root` of each of `messaging.threads()`: a message | An entry: `root.kind === "message" && root.message.text` |
| `thread.focus` | `thread.state.focus` |
| Of each of `messaging.scheduled().state`: `conversation_id`, `send_at`, `request?.text` | `conversationId`, `sendAt`, `message.text` |
| `hit.conversation.peer_id` | `hit.conversation.userId` |
| `hit.photo`, `match.photo` | `hit.conversation.photo?.url`, `match.conversation.photo?.url` for a group; `hit.peer?.image`, `match.peer?.image` for a person |
| Of each of `messaging.openGroups()`: `member_count`, `photo`, `joined` | `memberCount`, `photoUrl`, `me === "joined"`; `created_at` and `last_message_at` are gone |

### Types

| Before | Now |
|---|---|
| `Messaging`, `ConversationView`, `ConversationList`, `ThreadView`, `ScheduledList`, `DeletedGroupList`, as classes | Types: `import type` |
| `Conversation` | `ListedConversation`, or `ConversationView["state"]` |
| `Member` | `GroupMember` |
| `ConversationViewState`, `ConversationListState`, `ThreadViewState`, `DeletedGroupListState` | `ConversationView["state"]`, `ConversationList["state"]`, `ThreadView["state"]`, `DeletedGroupList["state"]` |
| `SearchOptions`, `SearchResults`, `SearchMatch`, `Hit`, `Observed`, `ThreadState` | Gone |

What a state holds is read-only.

## iOS

`messaging` is `pb.messaging`, `conversation` is `messaging.conversation(id)`. What the SDK tells is its own types, with `Date`s and enums, in place of the server's `MessagingAPI` ones. A word the server says that the SDK does not know is `.unknown`. Three things change without the compiler naming a line:

- **`incoming()` tells of less**: what the person's phones would have said, and not what is written in a muted conversation. `m.onScreen` says whether it is on screen.
- **Set `keepOnSignOut` as the app starts**, not where it first shows a conversation. What the phone kept goes at every sign-out otherwise, also in an app that opened no conversation since it started.
- **`send` with `sendAt` takes words alone.** With a file it throws `scheduled_files` before anything is uploaded.

The app is larger, by about 8.5 MB on an iPhone (4.2 MB compressed): `PalbaseMessaging` carries the encryption core for what comes next. App Store Connect asks about it: [Export compliance](https://palbase.studio/docs/distribution/testflight#export-compliance).

### iOS: lines of a timeline

`conversation.entries` and `thread.entries`.

| Before | Now |
|---|---|
| `case .message(let m)` with `m.kind == .system` | `case .system(let event)`: `event.kind`, `event.actorId`, `event.createdAt` |
| `case .pending(let item)`, `item.request.text` | `case .pending(let item, let message)`, `message.text`, `message.attachments`. `item.attempts` and `item.createdAt` are gone (`message.createdAt`) |
| | `.unverified(message)` and `.security(event)`, for encrypted conversations alone. A `switch` that ends with `@unknown default` goes on without them |
| `m.kind == .call`, `m.kind == .media` | `m.call != nil`, `!m.attachments.isEmpty` |
| `m.clientMessageId`, `m.version`, `attachment.fileKey` | Gone. `m.removedReason` is an enum |
| `thread.root`, a `Message?` | An `Entry?`: `if case .message(let root) = thread.root` |

### iOS: a conversation on the screen

`ConversationView`.

| Before | Now |
|---|---|
| `conversation.conversation?.peerId`, `?.space`, `?.managedBy` | `conversation.userId`, `.space`, `.managedBy`, an enum |
| `conversation.conversation?.title`, `.description`, `.memberCount` | `conversation.group?.title`, `.description`, `.memberCount`. `group` is nil in a direct conversation |
| `conversation.conversation?.photo` | `conversation.group?.photo?.url`; `messaging.openPhoto(id)` reads the picture |
| `conversation.conversation?.settings.sendPolicy`, `.editPolicy`, `.addPolicy`, `.historyForNewMembers` | `conversation.group?.sendPolicy`, `.editPolicy`, `.addPolicy`, `.historyForNewMembers` |
| `conversation.conversation?.settings.readOnly`, `.timerSeconds`, `.vanish` | `conversation.readOnly`, `.timerSeconds`, `.vanish` |
| `conversation.conversation?.isOpen` | `conversation.group?.visibility == .open` |
| `conversation.members` | `conversation.group?.members`, each with its `userId` and `role` |
| `m.seq` compared with each member's `readSeq` | `m.status`: `.sent`, `.delivered` or `.read`; `conversation.readers(of: m.id)` says who |
| `conversation.conversation?.me?.unreadCount` | `conversation.me.unreadCount` |
| The person is in it no more, or it was deleted | `conversation.security.status == .archived` |
| `await conversation.typingNow()` | `conversation.typingNow()` |
| `try await conversation.close()` | `conversation.onScreen(false)`. In vanish mode what the person read goes once the app holds neither the conversation's view nor a thread's |

### iOS: the list

`messaging.conversations().items`.

| Before | Now |
|---|---|
| `item.lastMessage`, `item.lastMessageAt` | `item.last`, an `Entry?`, and `item.at` |
| `item.peerId`, `item.photo`, `item.me?.unreadCount` | `item.userId`, `item.photo?.url`, `item.me.unreadCount` |
| `item.kind == .group` | `item.userId == nil` |
| `item.encryption == "…"` | `item.encryption == .server` or `.e2ee` |

### iOS: calls

| Before | Now |
|---|---|
| `messaging.send(id, text: "…")`, `messaging.send(id, options)` | `messaging.conversation(id).send("…")`, `.send(options)` |
| `messaging.markRead(id)`, `messaging.markRead(id, thread: root)` | `messaging.conversation(id).markRead()`, `messaging.thread(id, root: root).markRead()` |
| `await messaging.typing(id)`, `await messaging.typing(id, thread: root)` | `messaging.conversation(id).typingNow()`, `messaging.thread(id, root: root).typingNow()` |
| `messaging.close(id)` | `messaging.conversation(id).onScreen(false)`, for the `onScreen(true)` the view said before |
| `ready()`, `sync()`, `flush()` | Nothing: `conversations().synced` says when the list is up to date |
| `let c = try await messaging.join(id)` | `let (state, c) = try await messaging.join(id)` |
| `group(title:photo: "https://…")` | `photo: .url("https://…")` |
| `settings: .init(timerSeconds: 3600)` | `settings: .init(timerSeconds: .set(3600))` |
| `update(id, .init(description: "…", timerSeconds: 3600))` | `update(id, .init(description: .set("…"), timerSeconds: .set(3600)))`; `.clear` takes one away. `photo` is `.set(.url("…"))` or `.clear`. The parts of `.init(…)` go in another order |
| `updateMe(.init(image: "…", name: "…"))` | `updateMe(.init(name: .set("…"), image: .set("…")))`, and `defaultTimerSeconds` too |
| `notifications(id, .init(mutedUntil: date, notifyLevel: .mentions))` | `notifications(id, mutedUntil: .set(date), notifyLevel: .mentions)` |
| `report(.init(conversationId: id, messageIds: ids, reason: .spam))` | `report(id, reason: .spam, messageIds: ids)` |
| What `edit`, `react`, `unreact`, `update`, `screenshot` and `editScheduled` answered | Nothing: the screens change by themselves |
| A scheduled message's `item.request?.text` | `item.message.text`. In `editScheduled(id, .init(…))` `mentions` comes last |
| `SendOptions(viewOnce: (limit: 1, seconds: 10))` | `SendOptions(viewOnce: .init(limit: 1, seconds: 10))` |
| An open group's `group.joined`, `group.photo` | `group.me == .joined`, `group.photoUrl` |
| `hit.photo`, `match.photo` | `hit.conversation.photo?.url`, `match.conversation.photo?.url` for a group; `hit.peer?.image`, `match.peer?.image` for a person |
| `incoming()`'s `m.conversation` | `m.message.conversationId` |
| `Messaging.Member`, `Messaging.Conversation` | `Messaging.GroupMember`, `Messaging.ListedConversation` in the list |

### iOS: what was the server's

`messaging.api` is gone.

| Before | Now |
|---|---|
| `api.addMembers`, `api.removeMember`, `api.updateMember` | `messaging.addMembers(id, userIds:)`, `.removeMember(id, userId:)`, `.setRole(id, userId:role:)` |
| `api.clearConversation`, `api.messageReaders` | `messaging.clear(id)`, `messaging.conversation(id).readers(of:)` |
| `api.listMessages`, `api.getMessage`, `api.listReplies` | `messaging.conversation(id)`, `messaging.conversation(id, at:)`, `messaging.thread(id, root:)`, and their `loadEarlier()` and `loadLater()` |
| `api.listBlocks`, a page at a time | `messaging.blockedUsers()`: the ids of all of them. `messaging.profiles(ids)` says who they are: it takes any number of ids now, none too, and keeps their order ([Whom the person blocked](https://palbase.studio/docs/ios/messaging#whom-the-person-blocked)). Of one conversation, `conversation.security.status == .blocked` says it |

The notification service extension of Messaging stays as it is. One of your own, a subclass of `PalbaseNotificationService` that overrides `work`, answers now what the notification says: `func work(on:configuration:) async -> PalbaseNotificationWords?`, nil to show the push as it came.

## Android

`messaging` is `pb.messaging`, and its types are in `studio.palbase.messaging`: the SDK's own, with `Instant`s and enums, in place of the server's `MessagingAPI` ones. A word the server says that the SDK does not know is `UNKNOWN`. Three things change without the compiler naming a line:

- **`incoming` tells of less**: what the person's phones would have said, and not what is written in a muted conversation. `it.onScreen` says whether it is on screen.
- **Set `keepOnSignOut` as the app starts**, not where it first shows a conversation. What the phone kept goes at every sign-out otherwise, also in an app that used no `pb.messaging` since it started.
- **`send` with `sendAt` takes words alone.** With a file it throws `scheduled_files` before anything is uploaded.

The app is larger, by about 9 MB on an `arm64-v8a` phone (4.6 MB compressed): `palbase-messaging` carries the encryption core for what comes next, and JNA, which calls it.

### Android: opening a conversation

| Before | Now |
|---|---|
| `group("Design", photo = url)` | `group("Design", photo = ConversationPhoto.Url(url))` |
| `visibility = MessagingAPI.Conversation.Visibility.OPEN` | `visibility = Visibility.OPEN` |
| `settings = MessagingAPI.GroupSettings(timerSeconds = 3600, sendPolicy = MessagingAPI.GroupSettings.SendPolicy.ADMINS)` | `settings = GroupSettings(timerSeconds = Change.To(3600), sendPolicy = Policy.ADMINS)` |
| `group(…).first`, `.second` | `group(…).conversation`, `.notAdded`. `val (team, notAdded) = group(…)` stays |
| `val c = join(id)` | `join(id).conversation`; `join(id).state` is `JOINED` |
| `openGroups(space, limit = null)` | `openGroups(space)`: 30 of them, or `limit` |
| An open group's `joined`, `photo` | `me == OpenGroup.Membership.JOINED`, `photoUrl`. `createdAt` and `lastMessageAt` are gone |

### Android: the list

`messaging.conversations().state`.

| Before | Now |
|---|---|
| `item.peerId`, `item.kind` | `item.userId`: null of a group |
| `item.lastMessage`, `item.lastMessageAt` | `item.last`, an `Entry?`, and `item.at` |
| `item.me?.unreadCount` | `item.me.unreadCount` |
| `item.photo` | `item.photo?.url` |

### Android: a conversation on the screen

`messaging.conversation(id).state`, and a thread's.

| Before | Now |
|---|---|
| `state.conversation?.peerId`, `?.space`, `?.me` | `state.userId`, `state.space`, `state.me` |
| `state.conversation?.title`, `?.description`, `?.photo`, `?.memberCount`, `?.visibility` | `state.group?.title`, `?.description`, `?.photo?.url`, `?.memberCount`, `?.visibility` |
| `state.conversation?.settings?.timerSeconds`, `?.vanish`, `?.readOnly` | `state.timerSeconds`, `state.vanish`, `state.readOnly` |
| `state.conversation?.settings?.sendPolicy`, and the other policies | `state.group?.sendPolicy`, a `Policy` |
| `state.conversation?.deleted`, or the person is in it no more | `state.security is Security.Archived`. Whether one can write is `state.security.canSend` |
| `state.members` | `state.group?.members`, each with its `userId` and `role` |
| `member.deliveredSeq`, `member.readSeq` | `message.status`, and `conversation(id).readers(message.id)` for who |
| `Entry.Sent` | `Entry.Message`. A `when` has `Unverified`, `Pending`, `Security` and `System` too |
| `message.system?.type == "member_joined"` | `Entry.System`, a line of its own, whose `event` is `SystemEvent.MemberJoined` |
| `message.removedReason == "expired"` | `message.removedReason == RemovedReason.EXPIRED` |
| `entry.item.request.text`, `entry.item.createdAt` | `entry.message.text`, `entry.message.createdAt` |
| `OutboxState.FAILED` | `OutboxItem.State.FAILED`. `ACTION_REQUIRED` is new, `item.attempts` is gone |
| A thread's `state.root?.text` | `(state.root as? Entry.Message)?.message?.text` |
| `threads()`: `item.root` | `item.message`; when it was answered last is `item.message.lastReplyAt` |

### Android: writing

| Before | Now |
|---|---|
| `messaging.send(id, …)`, `markRead(id, seq)`, `typing(id)` | `messaging.conversation(id).send(…)`, `.markRead(seq)`, `.typing()` |
| `markRead(id, threadId = root)`, `typing(id, root)` | `messaging.thread(id, root).markRead()`, `.typing()` |
| `SendOptions(expiresFrom = MessagingAPI.SendRequest.ExpiresFrom.READ)` | `SendOptions(expiresFrom = ExpiresFrom.READ)` |
| `MessagingAPI.Mention(length, offset, userId)`, `mentions = null` | `Mention(userId, offset, length)`; leave `mentions` out |
| What `edit`, `react`, `unreact`, `update`, `screenshot` and `editScheduled` answered | Nothing: the screens change by themselves |
| `editScheduled(id, MessagingAPI.UpdateScheduled(text = …))` | `editScheduled(id, UpdateScheduled(text = …))` |
| `scheduled().state`: `it.request?.text` | `it.message.text`. `state` and `failure` are gone |
| `incoming.collect { show(it) }` | `incoming.collect { if (!it.onScreen) show(it.message) }` |

### Android: changing a conversation or a person

What changes is named: `Change.To(value)`, or `Change.Clear` to take it away. What is left out stays.

| Before | Now |
|---|---|
| `update(id, MessagingAPI.UpdateConversation(title = "Design", timerSeconds = 3600))` | `update(id, UpdateConversation(title = "Design", timerSeconds = Change.To(3600)))` |
| `update(id, MessagingAPI.UpdateConversation(photo = url, description = "…"))` | `update(id, UpdateConversation(photo = Change.To(ConversationPhoto.Url(url)), description = Change.To("…")))` |
| `notifications(id, MessagingAPI.NotificationsRequest(mutedUntil = at))` | `notifications(id, UpdateNotifications(mutedUntil = Change.To(at)))` |
| `MessagingAPI.NotificationsRequest.NotifyLevel.NONE` | `NotifyLevel.NONE` |
| `updateMe(MessagingAPI.UpdateProfile(name = "Ada", showLastSeen = false))` | `updateMe(UpdateProfile(name = Change.To("Ada"), showLastSeen = false))` |
| `report(MessagingAPI.ReportRequest(conversationId = id, reason = MessagingAPI.ReportRequest.Reason.SPAM))` | `report(id, ReportReason.SPAM)`, with `note`, `userId` and `messageIds` by name |

### Android: search

| Before | Now |
|---|---|
| `hit.photo`, `match.photo` | `hit.conversation.photo?.url`, `match.conversation.photo?.url` for a group; `hit.peer?.image`, `match.peer?.image` for a person |
| `MessagingAPI.SearchMatch.Field` | `SearchMatch.Field` |
| `hit.score`, a `Float` | A `Double` |

### Android: gone

| Before | Now |
|---|---|
| `ready()`, `sync()`, `flush()` | Nothing: `conversations().state.value.synced` says when the list is up to date |
| `close(id)`, `watchScreenshots(activity, id)` | Nothing: a screenshot is heard of while the conversation's `state` is collected, and what was read in vanish mode goes once it is not |
| `api`'s members, clearing and readers | `messaging.addMembers`, `.removeMember`, `.setRole`, `.clear`, and `messaging.conversation(id).readers(…)` |
| `api`'s blocks, a page at a time | `messaging.blockedUsers()`: the ids of all of them. `messaging.profiles(ids)` says who they are: it takes any number of ids now, none too, and keeps their order ([Whom the person blocked](https://palbase.studio/docs/android/messaging#whom-the-person-blocked)). Of one conversation, `state.security is Security.Blocked` says it |
| `MessagingView`, `Messaging.TYPING_EVERY` and the other constants | Nothing in their place |

## New with it

- **`message.status` and `chat.readers(message.id)`** say how far a message of the person's own came, and with whom ([Sent, delivered, read](https://palbase.studio/docs/web/messaging#sent-delivered-read)).
- **A tap on a notification**: `messaging.opened(…)` says which conversation it is of ([the web](https://palbase.studio/docs/web/messaging#a-message-while-the-app-is-open), [iOS](https://palbase.studio/docs/ios/messaging#a-message-while-the-app-is-open), [Android](https://palbase.studio/docs/android/messaging#pushes)). On the web the page hears of it by `pb.notify.onOpened`.
- **What is taken away is said**: a group's description, its photo and its timer are cleared by `null` on the web, `.clear` on iOS and `Change.Clear` on Android.
- **A report shows what goes with it** before it is sent: `chat.prepareReport(…)`.
- On the web, **a message that waits goes by itself once the server is back**, also one that was written before the app was closed and opened again without a network.
- On the web, **a line or a row that did not change is the same object as before**, so a screen draws again what changed alone, and **a group's messages can stay**: `messaging.group({ title, settings: { timer_seconds: null } })`. Left out, they live as the person has it for whatever they begin.

## Related

- Messaging on [the web and in React Native](https://palbase.studio/docs/web/messaging), on [iOS](https://palbase.studio/docs/ios/messaging) and on [Android](https://palbase.studio/docs/android/messaging) — every call.
- [End-to-end Encryption](https://palbase.studio/docs/messaging/encrypted) — what encrypted conversations will be, and which version opens them.
