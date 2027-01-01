> The full documentation index: https://palbase.studio/llms.txt

# Encrypted Conversations

An end-to-end encrypted conversation on iOS is one of `pb.messaging`'s: opened with `encryption: .e2ee`, and drawn, written in and searched with the calls of [Messaging](https://palbase.studio/docs/ios/messaging). This page is what an app does beside them: the screen for a phone that is not the main one, the person's devices and backup, verifying somebody, and what waits for the person. What the encryption covers, each state and every error code are in [End-to-end Encryption](https://palbase.studio/docs/messaging/encrypted).

> **Note:** No app opens an encrypted conversation yet. `PalbaseMessaging` has the calls and keeps them closed: `encryption: .e2ee` throws `device_required`, and `security.state` is `.disabled(.app)`, or `.disabled(.guest)` for a guest ([Today](https://palbase.studio/docs/messaging/encrypted#today)). What is on this page compiles now and does its work **once a version opens them**; [End-to-end Encryption](https://palbase.studio/docs/messaging/encrypted) says which.

There is nothing more to install: the encryption is in `PalbaseMessaging`.

## Quick example

A list that draws both kinds. Today every conversation it is given is a standard one:

```swift
import Palbase
import PalbaseMessaging
import SwiftUI

struct ChatLines: View {
    let view: ConversationView

    var body: some View {
        List(view.entries) { entry in
            switch entry {
            case .message(let m): Text(m.text ?? "a file")
            case .unverified(let m): Label(m.text ?? "a file", systemImage: "questionmark.circle")   // who wrote it is being checked
            case .pending(let item, let m): Text(m.text ?? "a file").foregroundStyle(item.state == .failed ? .red : .secondary)
            case .security(let event): Text(words(event)).font(.footnote)
            case .system(let event): Text(event.unverified ? "The conversation changed (checking who did it)" : "The conversation changed").font(.footnote)
            @unknown default: EmptyView()   // a kind of line a later SDK adds
            }
        }
        .navigationTitle(view.security.encryption == .e2ee ? "End-to-end encrypted" : "Chat")
        .onAppear { view.onScreen(true) }
        .onDisappear { view.onScreen(false) }
    }

    private func words(_ event: Messaging.SecurityEvent) -> String {
        switch event.kind {
        case .identityChanged(let userId): "\(userId) has a new security identity"
        case .messagesMissing: "Some older messages are not on this phone"
        @unknown default: "The security of this chat changed"
        }
    }
}
```

Offer a new encrypted chat where this phone opens one: nowhere today, and on its own once a version does.

<!-- given: userId: String -->

```swift
if case .ready = pb.messaging.security.state {
    let chat = try await pb.messaging.direct(with: userId, encryption: .e2ee)
    try await chat.send("Hi!")
}
```

`.security` and `.unverified` lines come in an encrypted conversation alone: a list that leaves them out hides from the person that somebody's identity changed. Leave `encryption` out and the conversation is of the kind [the environment's setting](https://palbase.studio/docs/messaging/encrypted#which-kind-a-conversation-is) says.

## This phone's state

Once encrypted conversations are open, the SDK makes the phone the account's main one as the person signs in. The app draws the states a person has to do something about, above the encrypted conversations; standard ones work whatever it is. Show this notice from the day your app offers encrypted chats: today no phone gets past `.disabled(.app)`, and a guest who makes an account does not either.

<!-- given: func signIn() -->

```swift
import CoreImage.CIFilterBuiltins

struct DeviceNotice: View {
    @State private var asksReset = false

    var body: some View {
        switch pb.messaging.security.state {
        case .loading, .locked: EmptyView()
        case .ready(deviceId: _, deviceCount: _, previous: let previous):
            if let previous {   // who had them until this phone, for seven days
                Text("Until this phone, your encrypted chats were on \(previous.model ?? "another device"). If it was not yours, somebody else had them.")
            }
        case .linkRequired(let qr), .replaced(let qr):
            VStack {
                QRCode(text: qr)   // another every few minutes: the state's changes, and this with it
                Text("Scan this code with your main phone to use both")
                Button("Use this phone as the main one") { asksReset = true }
            }
            .confirmationDialog("Your other devices are signed off, and the people you talk to see the change.", isPresented: $asksReset, titleVisibility: .visible) {
                Button("Use this phone", role: .destructive) { Task { await useThisPhone() } }
            }
        case .reauthRequired: Button("Sign in again to open your encrypted chats") { signIn() }
        case .disabled(let reason): if let notice = words(reason) { Text(notice) }
        @unknown default: EmptyView()
        }
    }

    private func useThisPhone() async {
        do { try await pb.messaging.security.reset() } catch {
            if (error as? PalbaseError)?.code == "reauth_required" { signIn() }   // then they ask once more
        }
    }

    private func words(_ reason: Messaging.DeviceState.DisabledReason) -> String? {
        switch reason {
        case .project: nil   // the environment has no encrypted conversations: nothing to say
        case .guest: "Make an account to use encrypted chats"
        case .session: "Encrypted chats do not work with this sign-in"
        case .clock: "Set the phone's date and time"
        case .app: nil   // no version of the SDK opens them yet; later: "Update the app to use encrypted chats"
        case .storageFull: "Your iPhone is full. Once you make room, your messages come and go by themselves"
        case .storageDamaged: "Your encrypted chats do not open on this iPhone. Update the app. If that does not help, sign out and in again: without a backup, the history on this iPhone goes"
        @unknown default: nil
        }
    }
}

struct QRCode: View {
    let text: String

    var body: some View {
        if let image { Image(decorative: image, scale: 1).interpolation(.none).resizable().scaledToFit() }
    }

    private var image: CGImage? {
        let code = CIFilter.qrCodeGenerator()
        code.message = Data(text.utf8)
        guard let drawn = code.outputImage else { return nil }
        return CIContext().createCGImage(drawn, from: drawn.extent)
    }
}
```

`reset()` cannot be undone, and needs a fresh sign-in: `reauth_required` otherwise.

A phone that took the account over from another names that one in `previous` for seven days, with its `model` and `addedAt`: both `nil` where nobody can say which it was. Show it: a person who does not know that device learns that somebody else had their encrypted conversations.

While the phone has no device, opening an encrypted conversation throws `device_required`, and one that is there says it as its `security.status`. Where its state is `disabled`, the ones it holds already are still listed, read and searched; `canSend` says whether the person writes there, [by the reason](https://palbase.studio/docs/messaging/encrypted#a-device-that-is-disabled).

## Their devices

Once a version opens encrypted conversations, the main phone links a browser, a tablet or a second phone: scan the code that one shows, with your app's scanner, and give what it read.

```swift
/// What to tell the person after a scan.
func link(_ scanned: String) async -> String {
    do {
        let device = try await pb.messaging.security.approveLink(scanned)
        return "\(device.name) is linked"
    } catch {
        switch (error as? PalbaseError)?.code {
        case "invalid_code": return "This is not one of our codes"
        case "pairing_expired": return "The code is old. Scan the one on the screen now"
        case "device_limit": return "You have five devices. Remove one first"
        case "primary_device_required": return "Do this on your main phone"
        default: return "That did not work. Try again"
        }
    }
}

/// From a button beside a device that is lost: it reads nothing written from now on.
func cutOff(_ device: Messaging.Device) async throws {
    try await pb.messaging.security.revokeDevice(device.id)
}

let devices = try await pb.messaging.security.devices()   // name, platform, current, primary, lastActiveAt
```

## Backup

Once a version opens encrypted conversations, the main phone backs their history up by itself, and a new iPhone with the same iCloud Keychain brings it back by itself. Give the backup a page in your settings, for a second key and for a phone the key did not come to:

```swift
struct BackupSettings: View {
    private let backup = pb.messaging.security.backup
    @State private var typed = ""
    @State private var key: String?
    @State private var asksNewKey = false
    @State private var problem: String?

    var body: some View {
        Form {
            switch backup.state {
            case .loading: EmptyView()
            case .off: Button("Turn on the backup") { run { try await backup.enable() } }
            case .restoring(let progress, _): ProgressView("Your history is coming back", value: progress)
            case .keyRequired:
                Button("Restore with a passkey") { run { try await backup.restore() } }
                TextField("Recovery key", text: $typed)
                Button("Restore with the recovery key") { run { try await backup.restore(recoveryKey: typed) } }
            case .on(passkey: let passkey, recoveryKey: let hasKey, lastCompletedAt: let last, missingFiles: _):
                LabeledContent("Last backup", value: last?.formatted() ?? "Not yet")
                if !passkey { Button("Add a passkey") { run { try await backup.addPasskey() } } }
                Button("Show the recovery key") { run { key = try await backup.recoveryKey() } }   // the person unlocks the phone for it
                if let key { Text(key).textSelection(.enabled) }
                if hasKey {
                    Button("Make a new recovery key") { asksNewKey = true }
                        .confirmationDialog("The key you wrote down before will not open your backup any more.", isPresented: $asksNewKey, titleVisibility: .visible) {
                            Button("Make a new one", role: .destructive) { run { key = try await backup.renewRecoveryKey() } }
                        }
                }
                Button("Turn off and delete", role: .destructive) { run { try await backup.disable() } }
            @unknown default: EmptyView()
            }
            if let problem { Text(problem) }
        }
    }

    private func run(_ work: @escaping () async throws -> Void) {
        Task {
            do { try await work(); problem = nil } catch { problem = words((error as? PalbaseError)?.code) }
        }
    }

    private func words(_ code: String?) -> String? {
        switch code {
        case "passkey_cancelled": nil
        case "device_lock_required": "Set a passcode on this iPhone first"
        case "recovery_key_exists": "You wrote a key down on another phone. It is still good: keep it, or make a new one"
        case "no_credentials": "You have no passkey yet"
        case "passkey_no_secret", "passkey_unavailable": "Use a recovery key on this phone"
        case "invalid_recovery_key", "backup_not_opened": "This does not open your backup"
        case "other_account": "This recovery key is another account's"
        default: "That did not work. Try again"
        }
    }
}
```

`recoveryKey()` makes the key the first time and gives the same one after. A new iPhone cannot show the one the person wrote down on another phone: it throws `recovery_key_exists`, and that key goes on opening the backup. Only `renewRecoveryKey()` makes another, and the one before stops working then.

Before it gives a key, either call has iOS ask the phone's owner for Face ID, Touch ID or the passcode; your app asks nothing itself. Face ID needs `NSFaceIDUsageDescription` in the app's Info.plist; without it, iOS asks for the passcode alone. A person who dismisses it, or is not recognized, is `passkey_cancelled`. An iPhone with no passcode gives no key, `device_lock_required`: its backup goes on, and the same call gives the key once a passcode is set.

`addPasskey()` uses a passkey the person has in your app ([Passkeys](https://palbase.studio/docs/ios/auth#passkeys)), on iOS 18.4 and later. iOS's own sheet says "Sign In" here too, so say on your button what it is for. Offer it or the recovery key to everyone: neither the SDK nor your app can tell whether iCloud Keychain is on, and it does not reach an Android phone.

Before the person signs out, warn them where this is their only device and the backup is off: the history goes with it.

```swift
func losesHistoryBySigningOut() -> Bool {
    guard case .ready(deviceId: _, deviceCount: 1, previous: _) = pb.messaging.security.state else { return false }
    return pb.messaging.security.backup.state == .off
}
```

## Verifying a person

Two people compare codes face to face: one shows theirs, the other scans it.

<!-- given: userId: String, scanned: String -->

```swift
let mine = try await pb.messaging.security.verificationCode(for: userId)   // mine.qr: draw it for them to scan; mine.verified

// What the camera read of theirs. Throws identity_mismatch when it does not match that person's identity.
let isTheirs = try await pb.messaging.security.verify(scanned) == userId
```

A person verified this way who gets a new identity closes the conversation: `security.status` is `.verificationRequired(userIds:)`, naming whom to verify again. The phone knows what was scanned on it alone: a person who uses a browser too verifies there as well.

## What waits for the person

A message that the SDK will not send without asking is a `.pending` line whose `item.state` is `.actionRequired`; `item.error` says why.

```swift
struct WaitingMessage: View {
    let chat: ConversationView
    let item: OutboxItem

    var body: some View {
        VStack {
            Text(why)
            Button("Send") { Task { try? await chat.retry(item.clientMessageId) } }
            Button("Delete", role: .destructive) { Task { try? await chat.discard(item.clientMessageId) } }
        }
    }

    private var why: String {
        switch item.error {
        case "roster_changed": "People joined since you wrote this. Send it to them too?"
        case "identity_changed": "Somebody here has a new security identity. Send it?"
        case "send_expired": "This was not sent for a week. Send it now?"
        default: "Send it?"
        }
    }
}
```

A message the person removed for everyone stands with `removing` until the server has taken it, and is `deleted` then. Where that did not go, the message has an `error`, and the same two calls answer it, by the message's id:

```swift
struct RemovalNotice: View {
    let chat: ConversationView
    let message: Messaging.Message

    var body: some View {
        if message.removing {
            Text("Removing for everyone").font(.footnote)
        } else if message.error != nil {
            Text("This was not removed for everyone").font(.footnote)
            Button("Try again") { Task { try? await chat.retry(message.id) } }
            Button("Leave it") { Task { try? await chat.discard(message.id) } }
        }
    }
}
```

## Files and groups

A file is read from where it lies, a part at a time, so a large video does not fill the memory. An encrypted group's photo is a file, not an address: the server does not see it. `encryption: .e2ee` is refused [today](https://palbase.studio/docs/messaging/encrypted#today).

<!-- given: video: URL, picture: Data -->

```swift
let (team, notAdded) = try await pb.messaging.group(
    title: "Design", memberIds: ["usr_01a1684c796e7394aa8ec75d893a8fe2"],
    photo: .file(OutgoingFile(data: picture, contentType: "image/jpeg")), encryption: .e2ee)
for person in notAdded where person.reason != .notReady {   // notReady comes in by itself
    print(person.userId, "was not added")
}
try await team.send(SendOptions(text: "Yesterday", files: [OutgoingFile(url: video)]))

// A group its space finds: the listing is what those outside read, and is not encrypted.
let (open, _) = try await pb.messaging.group(
    title: "Design", encryption: .e2ee, space: "org:2f6c0c1e-8a3b-4c1d-9e5f-0a1b2c3d4e5f",
    visibility: .open, listing: .init(title: "Design", description: "All that is on the screen"))
```

`join(_:)` into one answers `.pending` until a device of somebody in it takes the person in; the conversation opens by itself then. The limits, and what a group's members see, are in [Groups](https://palbase.studio/docs/messaging/encrypted#groups).

## Notifications

The notification service extension of [Messaging](https://palbase.studio/docs/ios/messaging#messages-that-arrive-while-the-app-is-closed) reads an encrypted message on the phone and writes who sent it and what. Set it up as there, app group and keychain group in both targets: without it, and until a restarted phone is unlocked once, an encrypted message's notification says "New message".

A tap on it is [a standard one's](https://palbase.studio/docs/ios/messaging#a-message-while-the-app-is-open): `pb.messaging.opened(_:)` says which conversation it is of.

## Reporting

A report of an encrypted conversation shows the person what goes with it before anything does:

<!-- given: chat: ConversationView, messageId: String, func confirm(_ preview: Messaging.ReportPreview) async -> Bool -->

```swift
let draft = try await chat.prepareReport(reason: .harassment, messageIds: [messageId])
if await confirm(draft.preview) { try await draft.submit() } else { draft.cancel() }
```

`attachmentIds` adds files of those messages; what is not named stays with the person (`preview.withheldFiles`).

## Related

- [End-to-end Encryption](https://palbase.studio/docs/messaging/encrypted) — what the server has, every state and error, the limits.
- [Messaging](https://palbase.studio/docs/ios/messaging) — the calls both kinds share.
- [Moving to the New Messaging](https://palbase.studio/docs/messaging/upgrade) — for an app that used `pb.messaging` before.
