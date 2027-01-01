> The full documentation index: https://palbase.studio/llms.txt

# Messaging

`pb.messaging` is the signed-in person's conversations on Android: their list, each conversation's timeline and its threads as `StateFlow`s Compose collects, kept in the app's own SQLite between launches and current over the project's socket. The app writes; it opens no socket, appends nothing and syncs nothing itself. A message's push brings its conversation onto the phone even while the app is closed. What the module is — history, encryption, timers, moderation, prices — is [Messaging](https://palbase.studio/docs/messaging/overview). An app that used `pb.messaging` before it had this shape moves over with [Moving to the New Messaging](https://palbase.studio/docs/messaging/upgrade#android), which says from which version on it has.

> **Note:** The calls have room for end-to-end encrypted conversations, and no app opens one yet: every conversation on this page is a standard one today. What an encrypted one adds, once a version opens them, is in [Encrypted Conversations](https://palbase.studio/docs/android/encrypted-messaging).

## Install

Palbase's packages come from its own repository; let the `studio.palbase` group come from there alone:

```kotlin
// settings.gradle.kts
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        exclusiveContent {
            forRepository { maven("https://palgroup.github.io/palbase-android/") }
            filter { includeGroup("studio.palbase") }
        }
    }
}
```

```kotlin
// app/build.gradle.kts
dependencies {
    implementation(platform("studio.palbase:palbase-bom:0.78.0"))
    implementation("studio.palbase:palbase")
    implementation("studio.palbase:palbase-notify")     // pushes: the FCM token, and the service that draws them
    implementation("studio.palbase:palbase-messaging")  // pb.messaging
}
```

## Quick example

```kotlin
import androidx.compose.foundation.clickable
import studio.palbase.PalbaseClient
import studio.palbase.messaging.Entry
import studio.palbase.messaging.messaging

@Composable
fun Inbox(pb: PalbaseClient, open: (String) -> Unit) {
    // The person's conversations, the latest first: drawn from the phone at once, then kept current.
    val list by remember { pb.messaging.conversations() }.state.collectAsState()
    Text("${list.unread} unread")
    LazyColumn {
        items(list.items, key = { it.id }) { c -> Text(c.title ?: "Chat", Modifier.clickable { open(c.id) }) }
    }
}

@Composable
fun Chat(pb: PalbaseClient, id: String) {
    val chat = remember(id) { pb.messaging.conversation(id) }
    val state by chat.state.collectAsState() // entries: its messages and those on their way; group; typing
    val scope = rememberCoroutineScope()
    var text by remember { mutableStateOf("") }
    LazyColumn { items(state.entries, key = { it.id }) { Line(it) } }
    LaunchedEffect(state.entries.size) { chat.markRead() }
    TextField(text, { text = it })
    Button(onClick = {
        val words = text
        text = ""
        scope.launch { chat.send(words) } // drawn at once; with no network, sent once it is back
    }) { Text("Send") }
}

@Composable
fun Line(entry: Entry) = when (entry) {
    is Entry.Message -> Text(entry.message.text ?: "a file")
    is Entry.Unverified -> Text(entry.message.text ?: "a file")
    is Entry.Pending -> Text("${entry.message.text ?: "a file"} (on its way)")
    is Entry.System -> Text("The conversation changed") // a name changed, somebody joined
    is Entry.Security -> Text("The security of this chat changed") // in an encrypted one alone: none today
}
```

`pb.messaging.direct(userId)` is the direct conversation with someone (the one there is, or a new one, shown to them with its first message); `group(title, memberIds)` makes a group, and answers its `conversation` and who is not in it (`notAdded`, each with the `reason`). Both take `encryption`: leave it out, for `Encryption.E2EE` is refused [today](https://palbase.studio/docs/messaging/encrypted#today).

Each conversation of `conversations()` has the last line the person sees in it (`last`, an entry, kept current as messages come, are edited or removed), whom it is with (`userId`) or its `title` and `photo`, and how it stands for them (`me`: `unreadCount`, `mutedUntil`). A conversation's state has `entries`, `userId` or `group` (its title, members and settings), `me`, `typing`, `security` (which kind it is, and `canSend`), and `hasEarlier`, false once a page says nothing is before, or the phone's copy holds every message of it from the first. In a direct conversation with somebody the person blocked (`pb.messaging.block(userId)`), `security` is `Security.Blocked` and `canSend` is `false` until they unblock them; that the other blocked them, nothing says.

A conversation's `send` takes text, or `SendOptions`: `replyTo`, `files`, `expiresIn`, `viewOnce`, and `sendAt` for a message the server sends later, words alone (`scheduled_files` otherwise). The SDK makes the small picture of a photo or a video and reads its size and length by itself. A message waits in the outbox while the phone is offline and goes once it can, once; `retry` sends one that failed again and `discard` lets it go, by its `clientMessageId`. `edit`, `remove`, `react`, `unreact`, `cancelScheduled` and `editScheduled` of `pb.messaging` change what was said, and answer nothing: the screens change by themselves. `markRead()` and `typing()` are the conversation's, and a thread's.

Files are encrypted on the phone (AES-256-GCM) before they are uploaded; `pb.messaging.open(message, attachmentId)` downloads and decrypts one, and a message seen once gives its files by `pb.messaging.viewOnce(message)` alone. A conversation in vanish mode (`update` with `UpdateConversation(vanish = true)`) drops what the person read when they leave it: once nothing collects its `state` any more.

## Spaces and open groups

A conversation may belong to a place of your app's — an organization, a workspace — when it is made with a `space` your app names (`org:<id>`), for good: `direct(userId, space = org)` opens the pair's conversation there (the two have one in each space, and one with none), `group(title, space = org, visibility = …)` makes a group there, `conversations(spaces = listOf(org))` lists a space's — its `unread` that space's — and `search(query, space = org)` searches one. Each conversation says its `space` (`null`: none).

An open group (`Visibility.OPEN`) is a channel: `openGroups(space)` lists a space's, each with how the person stands in it (`me`: `NONE`, `PENDING` or `JOINED`), and `join(conversationId)` lets the person in — the group then in their list at once (its `state` is `JOINED`; `PENDING` is what an encrypted group alone will say). Making one, listing and joining ask the project's hook (`open_group`, `list_open`, `join`): refused, a `PalbaseError` with code `not_allowed`. One an admin removed does not join again by themselves (`removed`), a full group takes nobody (`group_full`), and one your server made read-only takes nobody meanwhile (`read_only`). An open group names its space (`space_required`).

```kotlin
import studio.palbase.messaging.OpenGroup

val org = "org:2f6c0c1e-8a3b-4c1d-9e5f-0a1b2c3d4e5f"
val sidebar = pb.messaging.conversations(spaces = listOf(org))
val channels = pb.messaging.openGroups(org)
for (c in channels.items) if (c.me == OpenGroup.Membership.NONE) pb.messaging.join(c.id)
val dm = pb.messaging.direct("usr_01a1684c796e7394aa8ec75d893a8fe2", space = org)
```

A message your server wrote as someone (an assistant sending their words) says what wrote it: `message.via` (`"pal"`) — show it beside the message. It is `null` where they wrote it themselves.

## Sent, delivered, read

A message of the person's own says how far it came: `status` is `SENT` once the server has it, `DELIVERED` once everyone else in the conversation has it, and `READ` once all of them read it.

```kotlin
import studio.palbase.messaging.ConversationView
import studio.palbase.messaging.Message
import studio.palbase.messaging.MessageStatus

/** Beside a message of the person's own; nothing beside somebody else's. */
fun tick(message: Message): String = when (message.status) {
    MessageStatus.SENT -> "✓"
    MessageStatus.DELIVERED -> "✓✓"
    MessageStatus.READ -> "✓✓ read"
    null -> ""
}

/** A group's "seen by": the ids of who read it. `readers` has who it was `delivered` to as well. */
fun seenBy(chat: ConversationView, message: Message): List<String> = chat.readers(message.id).read
```

`status` is kept current while the conversation or the thread is open, and null elsewhere: in the list, in what a search found, and in somebody else's message. In a group of more than 32 people nobody is told how far the others are: it stays `SENT`, and both lists of `readers` are empty. In a direct conversation where one of the two hides their read receipts it stays `SENT`.

## Search

`pb.messaging.search(query)` finds the person's messages that say every word asked — a word's beginning finds it, "toplanti" finds "Toplantıda" — the newest first, across their conversations or in one (`conversationId`). Each `SearchHit` carries what a result row draws: the conversation's `title` (a group's, or the other person's name), its `sender`, `peer` (a direct one's other person, with their `image`) and `conversation` (a group's `photo`), and its `matches` — where its text or a file's name says what was asked, in UTF-16 offsets, as a `String`'s. The first page also lists the person's conversations whose name says it (`conversations`), found on the phone. What the module finds and never finds: [Messaging](https://palbase.studio/docs/messaging/overview#search).

A search asks the server today. Once encrypted conversations are open, one across conversations looks on the phone where the environment has them, for the server cannot read them ([End-to-end Encryption](https://palbase.studio/docs/messaging/encrypted#search)); `scope = SearchScope.SERVER` asks the server then too.

```kotlin
import androidx.compose.ui.text.SpanStyle
import androidx.compose.ui.text.buildAnnotatedString
import androidx.compose.ui.text.font.FontWeight
import studio.palbase.messaging.SearchMatch
import studio.palbase.messaging.SearchResults

@Composable
fun Found(query: String) {
    val results by produceState<SearchResults?>(null, query) { value = pb.messaging.search(query) }
    val found = results ?: return
    found.conversations.forEach { c -> Text(c.title ?: "Chat") } // their names say it: draw them first
    found.messages.forEach { hit ->
        Text(hit.title ?: "Chat")
        Text(buildAnnotatedString {
            append(hit.message.text ?: "")
            hit.matches.filter { it.field == SearchMatch.Field.TEXT }.forEach { m ->
                addStyle(SpanStyle(fontWeight = FontWeight.Bold), m.offset.toInt(), (m.offset + m.length).toInt())
            }
        })
    }
    // More: pb.messaging.search(query, cursor = found.nextCursor) while nextCursor is not null —
    // a page may hold fewer messages than asked, even none.
}
```

A find opens where it was said: `pb.messaging.conversation(hit.conversation.id, at = hit.message.id)` is the conversation's page around it, `focus` naming the message to scroll to and mark. `loadEarlier()` reads back from there and `loadLater()` forward; once it reaches the newest, `hasLater` is false and it reads on live. An answer the conversation's timeline does not show has a `threadRootId`: open its thread at it.

<!-- given: hit: studio.palbase.messaging.SearchHit -->

```kotlin
val view = hit.threadRootId?.let { root -> pb.messaging.thread(hit.conversation.id, root, at = hit.message.id) }
    ?: pb.messaging.conversation(hit.conversation.id, at = hit.message.id)
```

### By meaning

With the project's `search_by_meaning` on ([Messaging](https://palbase.studio/docs/messaging/overview#by-meaning)), `search(query, by = SearchBy.MEANING)` finds the messages nearest what the question means, in none of its words: "uçuş saati kaçta" finds "Uçağımız sabah dokuzda Sabiha Gökçen'den kalkıyor". The nearest come first, one page (`nextCursor` is null), each with `score` — how near, 0.3 to 1 — and no `matches`; `conversations` is empty. A hit opens as any does: `conversation(id, at = hit.message.id)`. The server alone does it: say `scope = SearchScope.SERVER` with it, and it goes on once other searches stay on the phone (`search_scope_required` otherwise).

```kotlin
import studio.palbase.messaging.SearchBy
import studio.palbase.messaging.SearchScope
import studio.palbase.runtime.PalbaseError

try {
    val found = pb.messaging.search("uçuş saati kaçta", by = SearchBy.MEANING, scope = SearchScope.SERVER)
    found.messages.forEach { hit -> println("${hit.title}: ${hit.message.text} (${"%.2f".format(hit.score)})") }
} catch (e: PalbaseError) {
    // search_by_meaning_off: the project searches by words alone. too_many_searches: a person asks
    // 30 at once, one more a minute (e.retryAfter). ai_payment_required: the project's AI use is spent.
}
```

## Pushes

The app uses its own Firebase project:

- put `app/google-services.json` in the app and apply the `com.google.gms.google-services` plugin;
- connect the same Firebase project to the Palbase project as its FCM push provider ([Notifications](https://palbase.studio/docs/android/notifications));
- touch `pb.notify` at launch: the installation's token is registered — the installation's while no one is signed in, the person's once someone is;
- on Android 13 and later, the app asks for `POST_NOTIFICATIONS` (the permission is in the module's manifest; asking is the app's).

`palbase-notify` brings its FCM service with its manifest: nothing more to declare. The project sends data messages, and the SDK draws them. A tap opens the app's launch activity with the push's data as extras, and `pb.messaging.opened(data)` says which conversation it is of:

<!-- given: @Composable fun Chat(id: String), @Composable fun Inbox() -->

```kotlin
import androidx.lifecycle.lifecycleScope

class MainActivity : ComponentActivity() {
    private var openChat by mutableStateOf<String?>(null)

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        if (savedInstanceState == null) tapped(intent)
        setContent { openChat?.let { Chat(it) } ?: Inbox() }
    }

    override fun onNewIntent(intent: Intent) {
        super.onNewIntent(intent)
        tapped(intent)
    }

    private fun tapped(intent: Intent) {
        val extras = intent.extras ?: return
        val push = extras.keySet().mapNotNull { key -> extras.getString(key)?.let { key to it } }.toMap()
        // Null: the app was opened by something else than a message's notification.
        lifecycleScope.launch { pb.messaging.opened(push)?.let { openChat = it.conversationId } }
    }
}
```

## Messages that arrive while the app is closed

Nothing to set up. While the app is closed or in the background, a message's push is drawn, and the same push reads its conversation into the phone's copy: open the app with no network and it is there.

## A message while the app is open

While the app is in front, a message's push is not drawn in the tray: its conversation is synced, and `pb.messaging.incoming` — a `SharedFlow<Incoming>` — gives the app each message someone else wrote that is new to the phone, once, whether the socket or the push brought it first. A sync, a page read, the person's own messages, what a muted conversation says, system lines and removed ones never come through it. `onScreen` says that the message is drawn already, in a conversation the person looks at:

<!-- given: @Composable fun IncomingBanner(message: Message, onClose: () -> Unit) -->

```kotlin
import studio.palbase.messaging.Message

var banner by remember { mutableStateOf<Message?>(null) }
LaunchedEffect(Unit) {
    pb.messaging.incoming.collect { came -> if (!came.onScreen) banner = came.message }
}
// A tap opens pb.messaging.conversation(m.conversationId).
banner?.let { m -> IncomingBanner(m) { banner = null } }
```

## Screenshots

While a photo or a video seen once is shown, keep the window out of screenshots and recordings (`FLAG_SECURE`): they come out black.

<!-- given: activity: Activity -->

```kotlin
import studio.palbase.messaging.protectViewOnce

DisposableEffect(Unit) {
    val release = pb.messaging.protectViewOnce(activity)
    onDispose { release() }
}
```

In vanish mode, a screenshot taken while the conversation is on the screen is told to the others by itself (Android 14 and later; `DETECT_SCREEN_CAPTURE` is in the module's manifest).

## Whom the person blocked

`pb.messaging.blockedUsers()` answers the ids of everybody they blocked, at once: a page of the app's settings lists them, each with a button that calls `pb.messaging.unblock(userId)`.

```kotlin
val blocked = pb.messaging.profiles(pb.messaging.blockedUsers())
```

`name` is `null` where they gave none. Somebody with no profile at all is in `blockedUsers()` alone: list them by the id, so that they can be unblocked too.

## A deleted group

When a group's owner or an admin deletes it — or its last member leaves — it goes from everyone's `conversations()` at once, and those who were in it can still report it for 14 days ([Messaging](https://palbase.studio/docs/messaging/overview#moderation)). `pb.messaging.deletedGroups` is a `StateFlow<List<DeletedGroup>>` of the groups the person can still report, the latest to stop first, each with `id`, `title`, `deletedBy` and `reportableUntil`; one goes at its `reportableUntil`. `report` names it by its id with no message; the last 30 messages the person saw in it go with the report. A group the project's server deleted is not among them.

```kotlin
import studio.palbase.messaging.ReportReason

@Composable
fun DeletedGroups() {
    val deleted by pb.messaging.deletedGroups.collectAsState()
    val scope = rememberCoroutineScope()
    deleted.forEach { group ->
        Button(onClick = {
            scope.launch {
                pb.messaging.report(group.id, ReportReason.HARASSMENT, userId = group.deletedBy)
            }
        }) { Text("Report ${group.title ?: "a group"}") }
    }
}
```

The title is the one the device had; it is null when the device no longer had the group as the word came — on the deleter's own device now and then.

## Signing out

The phone's copy is kept in the app's own SQLite, in files not backed up. When the person signs out it is dropped, unless `pb.messaging.keepOnSignOut = true` — then it is theirs again when they come back. Set it as the app starts, not where a conversation is first shown. Whoever signs in next never reads it; and unless copies are kept, the person who signs in drops any other's left there.
