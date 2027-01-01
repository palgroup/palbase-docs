> The full documentation index: https://palbase.studio/llms.txt

# Messaging

`pb.messaging` is the signed-in person's conversations on iOS: their list, each conversation's timeline and its threads, as `@Observable` objects SwiftUI draws, kept in the app's SQLite between launches and current over the project's socket. The app writes; it opens no socket, appends nothing and syncs nothing itself. With the notification service extension, a message that arrives while the app is closed is already on the phone when it opens. What the module is — history, encryption, timers, moderation, prices — is [Messaging](https://palbase.studio/docs/messaging/overview). An app that used `pb.messaging` before it had this shape moves over with [Moving to the New Messaging](https://palbase.studio/docs/messaging/upgrade#ios), which says from which version on it has.

> **Note:** The calls have room for end-to-end encrypted conversations, and no app opens one yet: every conversation on this page is a standard one today. What an encrypted one adds, once a version opens them, is in [Encrypted Conversations](https://palbase.studio/docs/ios/encrypted-messaging).

## Install

Add `https://github.com/palgroup/palbase-swift` with Swift Package Manager, at 0.95.0 or later:

- the app's target: `Palbase` and `PalbaseMessaging`;
- the notification service extension's target (below): `PalbaseMessagingNotificationService`.

`PalbaseMessaging` carries the encryption library of the conversations that no app opens yet, and `PalbaseSupport`, which is built on it, does too. App Store Connect asks about it: [Export compliance](https://palbase.studio/docs/distribution/testflight#export-compliance).

## Quick example

```swift
import Palbase
import PalbaseMessaging
import SwiftUI

struct Inbox: View {
    let pb: PalbaseClient
    // The person's conversations, the latest first: drawn from the phone at once, then kept current.
    @State private var list: ConversationList?

    var body: some View {
        List(list?.items ?? [], id: \.id) { conversation in
            NavigationLink(conversation.title ?? "Chat") { Chat(view: pb.messaging.conversation(conversation.id)) }
        }
        .navigationTitle("Chats (\(list?.unread ?? 0))")
        .task { list = pb.messaging.conversations() }
    }
}

struct Chat: View {
    let view: ConversationView
    @State private var text = ""

    var body: some View {
        VStack {
            List(view.entries) { entry in
                switch entry {
                case .message(let m), .unverified(let m): Text(m.text ?? "a file")
                case .pending(_, let m): Text(m.text ?? "a file").foregroundStyle(.secondary) // on its way
                case .system: Text("The conversation changed").font(.footnote)   // a name changed, somebody joined
                case .security: Text("The security of this chat changed").font(.footnote)   // in an encrypted one alone: none today
                @unknown default: EmptyView()   // a kind of line a later SDK adds
                }
            }
            TextField("Message", text: $text)
                .onSubmit {
                    let words = text
                    text = ""
                    // Drawn at once, sent now or when the network is back — once.
                    Task { try? await view.send(words) }
                }
        }
        .onAppear { view.onScreen(true) }
        .onDisappear { view.onScreen(false) }
        .task { try? await view.markRead() }
    }
}
```

`pb.messaging.direct(with: userId)` is the direct conversation with someone (the one there is, or a new one, shown to them with its first message); `group(title:memberIds:)` makes a group, and answers its `conversation` and who is not in it (`notAdded`, each with the `reason`). Both take `encryption`: leave it out, for `.e2ee` is refused [today](https://palbase.studio/docs/messaging/encrypted#today).

Each of `ConversationList`'s `items` has the last line the person sees in it (`last`, an entry, kept current as messages come, are edited or removed), whom it is with (`userId`) or its `title` and `photo`, and how it stands for them (`me`: `unreadCount`, `mutedUntil`). `ConversationView` has `entries`, `userId` or `group` (its title, members and settings), `me`, `typing`, `security` (which kind it is, and `canSend`), `hasEarlier` (false once a page says nothing is before, or the device's copy holds every message of it from the first) and `loadEarlier()`; `thread(_:)` is a message's thread, `scheduled()` the person's messages for later. In a direct conversation with somebody the person blocked (`pb.messaging.block(_:)`), `security.status` is `.blocked` and `canSend` is `false` until they unblock them; that the other blocked them, nothing says.

## Spaces and open groups

A conversation may belong to a place of your app's — an organization, a workspace — when it is made with a `space` your app names (`org:<id>`), for good: `direct(with: userId, space: org)` opens the pair's conversation there (the two have one in each space, and one with none), `group(title:space:visibility:)` makes a group there, `conversations(spaces: [org])` lists a space's — its `unread` that space's — and `search(_:space:)` searches one. Each conversation says its `space` (`nil`: none).

An open group (`visibility: .open`) is a channel: `openGroups(space:)` lists a space's, each with how the person stands in it (`me`: `.none`, `.pending` or `.joined`), and `join(_:)` lets the person in — the group then in their list at once (its `state` is `.joined`; `.pending` is what an encrypted group alone will say). Making one, listing and joining ask the project's hook (`open_group`, `list_open`, `join`): refused, a `PalbaseError` with code `not_allowed`. One an admin removed does not join again by themselves (`removed`), a full group takes nobody (`group_full`), and one your server made read-only takes nobody meanwhile (`read_only`). An open group names its space (`space_required`).

```swift
// Sources/Workspace/Channels.swift
let org = "org:2f6c0c1e-8a3b-4c1d-9e5f-0a1b2c3d4e5f"
let sidebar = pb.messaging.conversations(spaces: [org])
let channels = try await pb.messaging.openGroups(space: org)
for c in channels.items where c.me == .none { _ = try await pb.messaging.join(c.id) }
let dm = try await pb.messaging.direct(with: "usr_01a1684c796e7394aa8ec75d893a8fe2", space: org)
```

A message your server wrote as someone (an assistant sending their words) says what wrote it: `message.via` (`"pal"`) — show it beside the message. It is `nil` where they wrote it themselves.

## Writing

A conversation's `send(_:)` takes text, or `SendOptions`: `replyTo`, `threadId` and `alsoInConversation`, `mentions`, `files` (encrypted on the phone before they are uploaded), `expiresIn` with `expiresFrom`, `viewOnce`, and `sendAt` for a message the server sends later, words alone (`scheduled_files` otherwise). The SDK makes the small picture of a photo or a video and reads its size and length by itself. A message waits in the outbox while the phone is offline and goes once it can, once; `retry(_:)` sends one that failed again and `discard(_:)` lets it go, by its `clientMessageId`. `edit`, `remove`, `react`, `unreact`, `cancelScheduled` and `editScheduled` of `pb.messaging` change what was said, and answer nothing: the screens change by themselves. `markRead()` and `typingNow()` are the conversation's, and a thread's; `open(_:attachment:)` downloads and decrypts a file, and a message seen once gives its files by `viewOnce(_:)` alone — held by the app, never by the phone's copy.

## Sent, delivered, read

A message of the person's own says how far it came: `status` is `.sent` once the server has it, `.delivered` once everyone else in the conversation has it, and `.read` once all of them read it.

```swift
/// Beside a message of the person's own; nothing beside somebody else's.
func tick(_ message: Messaging.Message) -> String {
    guard let status = message.status else { return "" }
    switch status {
    case .sent: return "✓"
    case .delivered: return "✓✓"
    case .read: return "✓✓ read"
    @unknown default: return ""
    }
}

/// A group's "seen by": the ids of who read it. `readers(of:)` has who it was `delivered` to as well.
@MainActor func seenBy(_ message: Messaging.Message, in chat: ConversationView) -> [String] {
    chat.readers(of: message.id).read
}
```

`status` is kept current while the conversation or the thread is open, and `nil` elsewhere: in the list, in what a search found, and in somebody else's message. In a group of more than 32 people nobody is told how far the others are: it stays `.sent`, and both lists of `readers(of:)` are empty. In a direct conversation where one of the two hides their read receipts it stays `.sent`.

## Search

`search(_:)` finds the person's messages that say every word asked — a word's beginning finds it, "toplanti" finds "Toplantıda" — the newest first, across their conversations or in one (`in:`). Each `SearchHit` carries what a result row draws: the conversation's `title` (a group's, or the other person's name), its `sender`, `peer` (a direct one's other person, with their `image`) and `conversation` (a group's `photo`), and its `matches` — where its text or a file's name says what was asked, in UTF-16 code units. The first page also lists the person's conversations whose name says it (`conversations`), found on the phone. What the module finds and never finds: [Messaging](https://palbase.studio/docs/messaging/overview#search).

A search asks the server today. Once encrypted conversations are open, one across conversations looks on the phone where the environment has them, for the server cannot read them ([End-to-end Encryption](https://palbase.studio/docs/messaging/encrypted#search)); `scope: .server` asks the server then too.

```swift
let found = try await pb.messaging.search("toplanti")
for c in found.conversations { print(c.title ?? "Chat") }   // their names say it: draw them first
for hit in found.messages {
    let text = hit.message.text ?? ""
    var row = AttributedString(text)   // the text, what was asked in bold
    for m in hit.matches where m.field == .text {
        let from = text.utf16.index(text.startIndex, offsetBy: m.offset)
        let to = text.utf16.index(from, offsetBy: m.length)
        if let r = Range(from..<to, in: row) { row[r].inlinePresentationIntent = .stronglyEmphasized }
    }
}
let more = try await pb.messaging.search("toplanti", cursor: found.nextCursor)   // while nextCursor is not nil
```

A find opens where it was said: `conversation(_:at:)` is the conversation's page around it, `focus` naming the message to scroll to and mark. `loadEarlier()` reads back from there and `loadLater()` forward; once it reaches the newest, `hasLater` is false and it is kept current as any. An answer the conversation's timeline does not show has a `threadRootId`: open its thread at it.

<!-- given: hit: SearchHit, var thread: ThreadView?, var chat: ConversationView? -->

```swift
if let root = hit.threadRootId {
    thread = pb.messaging.thread(hit.conversation.id, root: root, at: hit.message.id)
} else {
    chat = pb.messaging.conversation(hit.conversation.id, at: hit.message.id)   // chat.focus == hit.message.id
}
```

### By meaning

With the project's `search_by_meaning` on ([Messaging](https://palbase.studio/docs/messaging/overview#by-meaning)), `search(_:by: .meaning)` finds the messages nearest what the question means, in none of its words: "uçuş saati kaçta" finds "Uçağımız sabah dokuzda Sabiha Gökçen'den kalkıyor". The nearest come first, one page (`nextCursor` is nil), each with `score` — how near, 0.3 to 1 — and no `matches`; `conversations` is empty. A hit opens as any does: `conversation(_:at:)`. The server alone does it: say `scope: .server` with it, and it goes on once other searches stay on the phone (`search_scope_required` otherwise).

```swift
do {
    let found = try await pb.messaging.search("uçuş saati kaçta", by: .meaning, scope: .server)
    for hit in found.messages { print(hit.score ?? 0, hit.title ?? "", hit.message.text ?? "") }
} catch let e as PalbaseError {
    // search_by_meaning_off: the project searches by words alone. too_many_searches: a person asks
    // 30 at once, one more a minute. ai_payment_required: the project's AI use is spent.
    print(e.code)
}
```

## A message while the app is open

A message's push is not drawn as the system's banner while the app is in front: the message is synced, and `incoming()` gives it to the app to draw its own banner. Answer the system with what `Messaging.foregroundPresentation` says:

```swift
import Palbase
import PalbaseMessaging
import PalbaseNotify
import UIKit
import UserNotifications

final class AppDelegate: NSObject, UIApplicationDelegate, UNUserNotificationCenterDelegate {
    let pb = PalbaseClient(try! PalbaseConfiguration.environment.with(appGroup: "group.com.example.chat"))

    func application(_ application: UIApplication, didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data) {
        Task { try? await pb.notify.register(apnsToken: deviceToken) }
    }

    func userNotificationCenter(_ center: UNUserNotificationCenter, willPresent notification: UNNotification,
                                withCompletionHandler completionHandler: @escaping (UNNotificationPresentationOptions) -> Void) {
        pb.notify.willPresent(notification)
        // A message's push: none (the app draws its own); any other push: as the app wants.
        completionHandler(Messaging.foregroundPresentation(for: notification, of: pb) ?? [.banner, .sound])
    }
}
```

`incoming()` gives each message someone else wrote that is new to the phone once, whether the socket or the push brought it first — never what a sync or a page read, the person's own messages, or a muted conversation's. `onScreen` is true for the conversation on the screen:

```swift
import Palbase
import PalbaseMessaging
import SwiftUI

struct Root<Content: View>: View {
    @ViewBuilder var content: Content
    @State private var banner: IncomingMessage?

    var body: some View {
        content
            .overlay(alignment: .top) { if let banner { Text(banner.message.text ?? "a file") } }
            .task {
                for await m in pb.messaging.incoming() where !m.onScreen {
                    banner = m // draw m.message; a tap opens pb.messaging.conversation(m.message.conversationId)
                }
            }
    }
}
```

A tap on the system's notification: `pb.messaging.opened(userInfo)` says which conversation it is of:

<!-- given: @MainActor func open(conversation: String) -->

```swift
import PalbaseNotify
import UIKit
import UserNotifications

final class AppDelegate: NSObject, UIApplicationDelegate, UNUserNotificationCenterDelegate {
    func userNotificationCenter(_ center: UNUserNotificationCenter, didReceive response: UNNotificationResponse,
                                withCompletionHandler completionHandler: @escaping () -> Void) {
        pb.notify.didReceive(response)
        let push = response.notification.request.content.userInfo
        Task {
            // nil: the notification is not a message's.
            if let about = await pb.messaging.opened(push) { open(conversation: about.conversationId) }
        }
        completionHandler()
    }
}
```

## Messages that arrive while the app is closed

The `PalbaseMessagingNotificationService` extension shows a message's push and, while it does, brings that conversation's new messages into the phone's copy: open the app without a network and they are there.

1. **Add the extension.** *File › New › Target › Notification Service Extension*; give it `PalbaseMessagingNotificationService`, and replace its `NotificationService.swift`:

   ```swift
   import PalbaseMessagingNotificationService

   final class NotificationService: PalbaseMessagingNotificationService {}
   ```

2. **Share the copy and the session.** In *Signing & Capabilities*, give the app and the extension the same:
   - **App Groups**: one group, such as `group.<bundle id>` — where the conversations are kept;
   - **Keychain Sharing**: `<bundle id>.palbase`, the `keychain_group` `palbase apps:sync` writes to the environment's file — where the extension reads the session, and writes it back when it renews it.

   The app alone has **Push Notifications**.

3. **Give the app the group** (above): `PalbaseConfiguration.environment.with(appGroup: "group.<bundle id>")`, so it reads what the extension wrote. The extension reads the app's configuration from the shared keychain: the app must have been opened once.

The extension's `Info.plist` is Xcode's: `NSExtensionPointIdentifier` `com.apple.usernotifications.service`, `NSExtensionPrincipalClass` `$(PRODUCT_MODULE_NAME).NotificationService`. iOS gives an extension about 30 seconds, enough for a conversation's new messages. A muted conversation sends no push: its messages come when the app opens.

## Screenshots

iOS cannot stop a screenshot. A conversation's screen says it is shown (`onScreen(true)` as it appears, `onScreen(false)` as it goes): when a screenshot is taken while it shows a conversation in vanish mode or a message seen once, the others are told. A conversation in vanish mode (`update(_:_:)` with `vanish: true`) drops what the person read when they leave it: once the app holds no `ConversationView` of it any more.

## Whom the person blocked

`pb.messaging.blockedUsers()` answers the ids of everybody they blocked, at once: a page of the app's settings lists them, each with a button that calls `pb.messaging.unblock(_:)`.

```swift
let blocked = try await pb.messaging.profiles(pb.messaging.blockedUsers())
```

`name` is `nil` where they gave none. Somebody with no profile at all is in `blockedUsers()` alone: list them by the id, so that they can be unblocked too.

## A deleted group

When a group's owner or an admin deletes it — or its last member leaves — it goes from everyone's `conversations()` at once, and those who were in it can still report it for 14 days ([Messaging](https://palbase.studio/docs/messaging/overview#moderation)). `pb.messaging.deletedGroups()` is `@Observable`: its `items` are the groups the person can still report, the latest to stop first, each with `id`, `title`, `deletedBy` and `reportableUntil`, and one goes at its `reportableUntil`. `report(_:reason:)` names it by its id with no message; the last 30 messages the person saw in it go with the report. A group the project's server deleted is not among them.

```swift
let deleted = pb.messaging.deletedGroups()
for group in deleted.items {
    print(group.title ?? "a group", group.reportableUntil)
}
if let group = deleted.items.first {
    try await pb.messaging.report(group.id, reason: .harassment, userId: group.deletedBy)
}
```

The title is the one the device had; it is nil when the device no longer had the group as the word came — on the deleter's own device now and then.

## Signing out

When the person signs out, what the phone kept of their conversations is dropped, unless `pb.messaging.keepOnSignOut` is true — then it is theirs again when they sign back in. Set it as the app starts, not where a conversation is first shown. A deleted account leaves nothing on the phone even then. Kept or not, no one else who signs in on the phone reads it.
