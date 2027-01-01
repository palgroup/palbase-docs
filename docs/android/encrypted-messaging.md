> The full documentation index: https://palbase.studio/llms.txt

# Encrypted Conversations

An end-to-end encrypted conversation on Android is one of `pb.messaging`'s: opened with `encryption = Encryption.E2EE`, and drawn, written in and searched with the calls of [Messaging](https://palbase.studio/docs/android/messaging). This page is what an app does beside them: the screen for a phone that is not the main one, the person's devices and backup, verifying somebody, and what waits for the person. What the encryption covers, each state and every error code are in [End-to-end Encryption](https://palbase.studio/docs/messaging/encrypted).

> **Note:** No app opens an encrypted conversation yet. `palbase-messaging` has the calls and keeps them closed: `encryption = Encryption.E2EE` throws `device_required`, and `security.state` is `Disabled` with the reason `APP`, or `GUEST` for a guest ([Today](https://palbase.studio/docs/messaging/encrypted#today)). What is on this page compiles now and does its work **once a version opens them**; [End-to-end Encryption](https://palbase.studio/docs/messaging/encrypted) says which.

There is nothing more to install: the encryption is in `palbase-messaging`.

## Quick example

A list that draws both kinds. Today every conversation it is given is a standard one:

```kotlin
import studio.palbase.messaging.ConversationView
import studio.palbase.messaging.Encryption
import studio.palbase.messaging.Entry
import studio.palbase.messaging.SecurityEvent
import studio.palbase.messaging.messaging

@Composable
fun ChatLines(chat: ConversationView) {
    val state by chat.state.collectAsState()
    Text(if (state.security.encryption == Encryption.E2EE) "End-to-end encrypted" else "Chat")
    LazyColumn { items(state.entries, key = { it.id }) { Line(it) } }
}

@Composable
fun Line(entry: Entry) = when (entry) {
    is Entry.Message -> Text(entry.message.text ?: "a file")
    is Entry.Unverified -> Text("${entry.message.text ?: "a file"} (checking who wrote it)")
    is Entry.Pending -> Text("${entry.message.text ?: "a file"} (${entry.item.state})")
    is Entry.Security -> Text(words(entry.event))
    is Entry.System -> Text(if (entry.event.unverified) "The conversation changed (checking who did it)" else "The conversation changed")
}

private fun words(event: SecurityEvent): String = when (event) {
    is SecurityEvent.IdentityChanged -> "${event.userId} has a new security identity"
    is SecurityEvent.MessagesMissing -> "Some older messages are not on this phone"
}
```

Offer a new encrypted chat where this phone opens one: nowhere today, and on its own once a version does.

<!-- given: userId: String -->

```kotlin
import studio.palbase.messaging.DeviceState

if (pb.messaging.security.state.value is DeviceState.Ready) {
    val chat = pb.messaging.direct(userId, encryption = Encryption.E2EE)
    chat.send("Hi!")
}
```

`Entry.Security` and `Entry.Unverified` come in an encrypted conversation alone: a list that leaves them out hides from the person that somebody's identity changed. Leave `encryption` out and the conversation is of the kind [the environment's setting](https://palbase.studio/docs/messaging/encrypted#which-kind-a-conversation-is) says.

## This phone's state

Once encrypted conversations are open, the SDK makes the phone the account's main one as the person signs in. The app draws the states a person has to do something about, above the encrypted conversations; standard ones work whatever it is. Show this notice from the day your app offers encrypted chats: today no phone gets past `Disabled` with the reason `APP`, and a guest who makes an account does not either.

<!-- given: @Composable fun QRCode(text: String), fun signIn() -->

```kotlin
import studio.palbase.messaging.DeviceState
import studio.palbase.runtime.PalbaseError

@Composable
fun DeviceNotice() {
    val state by pb.messaging.security.state.collectAsState()
    when (val now = state) {
        DeviceState.Loading, DeviceState.Locked -> Unit
        is DeviceState.Ready -> now.previous?.let { // who had them until this phone, for seven days
            Text("Until this phone, your encrypted chats were on ${it.model ?: "another device"}. If it was not yours, somebody else had them.")
        }
        is DeviceState.LinkRequired -> LinkThisPhone(now.qr)
        is DeviceState.Replaced -> LinkThisPhone(now.qr)
        DeviceState.ReauthRequired -> Button(onClick = { signIn() }) { Text("Sign in again to open your encrypted chats") }
        is DeviceState.Disabled -> words(now.reason)?.let { Text(it) }
    }
}

@Composable
fun LinkThisPhone(qr: String) {
    var asksReset by remember { mutableStateOf(false) }
    val scope = rememberCoroutineScope()
    Column {
        QRCode(qr) // drawn by the app's own QR library; another every few minutes, and this with it
        Text("Scan this code with your main phone to use both")
        Button(onClick = { asksReset = true }) { Text("Use this phone as the main one") }
    }
    if (asksReset) {
        AlertDialog(
            onDismissRequest = { asksReset = false },
            text = { Text("Your other devices are signed off, and the people you talk to see the change.") },
            confirmButton = {
                TextButton(onClick = {
                    asksReset = false
                    scope.launch { useThisPhone() }
                }) { Text("Use this phone") }
            },
        )
    }
}

private suspend fun useThisPhone() {
    try {
        pb.messaging.security.reset()
    } catch (e: PalbaseError) {
        if (e.code == "reauth_required") signIn() // then they ask once more
    }
}

private fun words(reason: DeviceState.Disabled.Reason): String? = when (reason) {
    DeviceState.Disabled.Reason.PROJECT -> null // the environment has no encrypted conversations: nothing to say
    DeviceState.Disabled.Reason.GUEST -> "Make an account to use encrypted chats"
    DeviceState.Disabled.Reason.SESSION -> "Encrypted chats do not work with this sign-in"
    DeviceState.Disabled.Reason.CLOCK -> "Set the phone's date and time"
    DeviceState.Disabled.Reason.APP -> null // no version of the SDK opens them yet; later: "Update the app to use encrypted chats"
    DeviceState.Disabled.Reason.STORAGE_FULL -> "Your phone is full. Once you make room, your messages come and go by themselves"
    DeviceState.Disabled.Reason.STORAGE_DAMAGED ->
        "Your encrypted chats do not open on this phone. Update the app. If that does not help, sign out and in again: without a backup, the history on this phone goes"
}
```

`reset()` cannot be undone, and needs a fresh sign-in: `reauth_required` otherwise.

A phone that took the account over from another names that one in `previous` for seven days, with its `model` and `addedAt`: both null where nobody can say which it was. Show it: a person who does not know that device learns that somebody else had their encrypted conversations.

While the phone has no device, opening an encrypted conversation throws `device_required`, and one that is there says it as its `security`, `Security.DeviceRequired`. Where its state is `disabled`, the ones it holds already are still listed, read and searched; `canSend` says whether the person writes there, [by the reason](https://palbase.studio/docs/messaging/encrypted#a-device-that-is-disabled).

The reason is `APP` too where the app was installed without the SDK's library for the phone's processor, `libpalbase_e2ee_sdk.so`. Standard conversations work there, and Logcat says why, under the tag `Palbase`.

## Their devices

Once a version opens encrypted conversations, the main phone links a browser, a tablet or a second phone: scan the code that one shows, with your app's scanner, and give what it read.

```kotlin
import studio.palbase.messaging.AccountDevice
import studio.palbase.runtime.PalbaseError

/** What to tell the person after a scan. */
suspend fun link(scanned: String): String = try {
    "${pb.messaging.security.approveLink(scanned).name} is linked"
} catch (e: PalbaseError) {
    when (e.code) {
        "invalid_code" -> "This is not one of our codes"
        "pairing_expired" -> "The code is old. Scan the one on the screen now"
        "device_limit" -> "You have five devices. Remove one first"
        "primary_device_required" -> "Do this on your main phone"
        else -> "That did not work. Try again"
    }
}

/** From a button beside a device that is lost: it reads nothing written from now on. */
suspend fun cutOff(device: AccountDevice) {
    pb.messaging.security.revokeDevice(device.id)
}

val devices = pb.messaging.security.devices() // name, platform, current, primary, lastActiveAt
```

## Backup

Once a version opens encrypted conversations, the main phone backs their history up by itself. Its key goes to the person's next phone with their Google backup, where the phone has a screen lock, and only when that phone is set up from the backup. So give the backup a page in your settings, for a second key and for a phone the key did not come to:

```kotlin
import studio.palbase.messaging.BackupState

@Composable
fun BackupSettings() {
    val backup = pb.messaging.security.backup
    val state by backup.state.collectAsState()
    val context = LocalContext.current // the activity: the system's sheets show over it
    val scope = rememberCoroutineScope()
    var typed by remember { mutableStateOf("") }
    var key by remember { mutableStateOf<String?>(null) }
    var asksNewKey by remember { mutableStateOf(false) }
    var problem by remember { mutableStateOf<String?>(null) }
    fun run(work: suspend () -> Unit) {
        scope.launch {
            problem = try {
                work()
                null
            } catch (e: PalbaseError) {
                words(e.code)
            }
        }
    }
    Column {
        when (val now = state) {
            BackupState.Loading -> Unit
            BackupState.Off -> Button(onClick = { run { backup.enable() } }) { Text("Turn on the backup") }
            is BackupState.Restoring -> LinearProgressIndicator(progress = { now.progress.toFloat() })
            BackupState.KeyRequired -> {
                Button(onClick = { run { backup.restore(context) } }) { Text("Restore with a passkey") }
                TextField(typed, { typed = it }, label = { Text("Recovery key") })
                Button(onClick = { run { backup.restore(typed) } }) { Text("Restore with the recovery key") }
            }
            is BackupState.On -> {
                Text("Last backup: ${now.lastCompletedAt ?: "not yet"}")
                if (!now.passkey) Button(onClick = { run { backup.addPasskey(context) } }) { Text("Add a passkey") }
                Button(onClick = { run { key = backup.recoveryKey(context) } }) { Text("Show the recovery key") } // the person unlocks the phone for it
                key?.let { Text(it) }
                if (now.recoveryKey) Button(onClick = { asksNewKey = true }) { Text("Make a new recovery key") }
                Button(onClick = { run { backup.disable() } }) { Text("Turn off and delete") }
            }
        }
        problem?.let { Text(it) }
    }
    if (asksNewKey) {
        AlertDialog(
            onDismissRequest = { asksNewKey = false },
            text = { Text("The key you wrote down before will not open your backup any more.") },
            confirmButton = {
                TextButton(onClick = {
                    asksNewKey = false
                    run { key = backup.renewRecoveryKey(context) }
                }) { Text("Make a new one") }
            },
        )
    }
}

private fun words(code: String?): String? = when (code) {
    "passkey_cancelled" -> null
    "device_lock_required" -> "Set a screen lock on this phone first"
    "recovery_key_exists" -> "You wrote a key down on another phone. It is still good: keep it, or make a new one"
    "no_credentials" -> "You have no passkey yet"
    "passkey_no_secret", "passkey_unavailable" -> "Use a recovery key on this phone"
    "invalid_recovery_key", "backup_not_opened" -> "This does not open your backup"
    "other_account" -> "This recovery key is another account's"
    else -> "That did not work. Try again"
}
```

`recoveryKey` makes the key the first time and gives the same one after. A new phone cannot show the one the person wrote down on another: it throws `recovery_key_exists`, and that key goes on opening the backup. Only `renewRecoveryKey` makes another, and the one before stops working then.

Before it gives a key, either call has Android ask the phone's owner for their fingerprint, face or screen lock; your app asks nothing itself. A person who dismisses it, or is not recognized, is `passkey_cancelled`. A phone with no screen lock gives no key, `device_lock_required`: its backup goes on, and the same call gives the key once a lock is set.

`addPasskey` uses a passkey the person has in your app ([Passkeys](https://palbase.studio/docs/android/auth#passkeys)). Offer it or the recovery key to everyone: neither the SDK nor your app can tell whether the key will come to the next phone.

Before the person signs out, warn them where this is their only device and the backup is off: the history goes with it.

```kotlin
import studio.palbase.messaging.BackupState
import studio.palbase.messaging.DeviceState

fun losesHistoryBySigningOut(): Boolean {
    val security = pb.messaging.security
    return (security.state.value as? DeviceState.Ready)?.deviceCount == 1 && security.backup.state.value == BackupState.Off
}
```

## Verifying a person

Two people compare codes face to face: one shows theirs, the other scans it.

<!-- given: userId: String, scanned: String -->

```kotlin
val mine = pb.messaging.security.verificationCode(userId) // mine.qr: draw it for them to scan; mine.verified

// What the camera read of theirs. Throws identity_mismatch when it does not match that person's identity.
val isTheirs = pb.messaging.security.verify(scanned) == userId
```

A person verified this way who gets a new identity closes the conversation: its `security` is `Security.VerificationRequired`, and `userIds` names whom to verify again. The phone knows what was scanned on it alone: a person who uses a browser too verifies there as well.

## What waits for the person

A message that the SDK will not send without asking is an `Entry.Pending` whose `item.state` is `ACTION_REQUIRED`; `item.error` says why.

```kotlin
import studio.palbase.messaging.OutboxItem

@Composable
fun WaitingMessage(chat: ConversationView, item: OutboxItem) {
    val scope = rememberCoroutineScope()
    Text(
        when (item.error) {
            "roster_changed" -> "People joined since you wrote this. Send it to them too?"
            "identity_changed" -> "Somebody here has a new security identity. Send it?"
            "send_expired" -> "This was not sent for a week. Send it now?"
            else -> "Send it?"
        },
    )
    Button(onClick = { scope.launch { chat.retry(item.clientMessageId) } }) { Text("Send") }
    Button(onClick = { scope.launch { chat.discard(item.clientMessageId) } }) { Text("Delete") }
}
```

A message the person removed for everyone stands with `removing` until the server has taken it, and is `deleted` then. Where that did not go, the message has an `error`, and the same two calls answer it, by the message's id:

```kotlin
import studio.palbase.messaging.Message

@Composable
fun RemovalNotice(chat: ConversationView, message: Message) {
    val scope = rememberCoroutineScope()
    if (message.removing) {
        Text("Removing for everyone")
    } else if (message.error != null) {
        Text("This was not removed for everyone")
        Button(onClick = { scope.launch { chat.retry(message.id) } }) { Text("Try again") }
        Button(onClick = { scope.launch { chat.discard(message.id) } }) { Text("Leave it") }
    }
}
```

## Files and groups

A file is read from its address as it is sent, a part at a time, so a large video does not fill the memory. An encrypted group's photo is a file, not an address: the server does not see it. `Encryption.E2EE` is refused [today](https://palbase.studio/docs/messaging/encrypted#today).

<!-- given: video: Uri, picture: Uri -->

```kotlin
import studio.palbase.messaging.ConversationPhoto
import studio.palbase.messaging.Listing
import studio.palbase.messaging.NotAdded
import studio.palbase.messaging.OutgoingFile
import studio.palbase.messaging.SendOptions
import studio.palbase.messaging.Visibility

val (team, notAdded) = pb.messaging.group(
    "Design", memberIds = listOf("usr_01a1684c796e7394aa8ec75d893a8fe2"),
    encryption = Encryption.E2EE, photo = ConversationPhoto.File(OutgoingFile(picture)),
)
for (person in notAdded) {
    if (person.reason != NotAdded.Reason.NOT_READY) println("${person.userId} was not added") // NOT_READY comes in by itself
}
team.send(SendOptions(text = "Yesterday", files = listOf(OutgoingFile(video))))

// A group its space finds: the listing is what those outside read, and is not encrypted.
val open = pb.messaging.group(
    "Design", space = "org:2f6c0c1e-8a3b-4c1d-9e5f-0a1b2c3d4e5f", encryption = Encryption.E2EE,
    visibility = Visibility.OPEN, listing = Listing("Design", description = "All that is on the screen"),
).conversation
```

`join(id)` into one answers `PENDING` until a device of somebody in it takes the person in; the conversation opens by itself then. The limits, and what a group's members see, are in [Groups](https://palbase.studio/docs/messaging/encrypted#groups).

## Notifications

Nothing to add to [Messaging](https://palbase.studio/docs/android/messaging#pushes): the SDK reads an encrypted message on the phone and writes who sent it and what.

A tap on it is [a standard one's](https://palbase.studio/docs/android/messaging#pushes): `pb.messaging.opened(data)` says which conversation it is of.

## Reporting

A report of an encrypted conversation shows the person what goes with it before anything does:

<!-- given: chat: ConversationView, messageId: String, suspend fun confirm(preview: ReportPreview): Boolean -->

```kotlin
import studio.palbase.messaging.ReportPreview
import studio.palbase.messaging.ReportReason

val draft = chat.prepareReport(ReportReason.HARASSMENT, messageIds = listOf(messageId))
if (confirm(draft.preview)) draft.submit() else draft.cancel()
```

`attachmentIds` adds files of those messages; what is not named stays with the person (`preview.withheldFiles`).

## Related

- [End-to-end Encryption](https://palbase.studio/docs/messaging/encrypted) — what the server has, every state and error, the limits.
- [Messaging](https://palbase.studio/docs/android/messaging) — the calls both kinds share.
- [Moving to the New Messaging](https://palbase.studio/docs/messaging/upgrade) — for an app that used `pb.messaging` before.
