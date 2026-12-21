> The full documentation index: https://palbase.studio/llms.txt

# Support

Add `palbase-support` to a [configured project](https://palbase.studio/docs/android/overview). Customers use a regular or guest session. Your staff use the [web desk](https://palbase.studio/docs/web/support).

```kotlin
// app/build.gradle.kts
dependencies {
    implementation(platform("studio.palbase:palbase-bom:0.50.0"))
    implementation("studio.palbase:palbase")
    implementation("studio.palbase:palbase-support")
    implementation("studio.palbase:palbase-messaging")
}
```

## Open and follow a ticket

```kotlin
import kotlinx.coroutines.CoroutineScope
import studio.palbase.PalbaseClient
import studio.palbase.support.SupportInbox
import studio.palbase.support.SupportReference
import studio.palbase.support.support

suspend fun askAboutOrder(
    client: PalbaseClient, scope: CoroutineScope, orderId: String, requestId: String
): SupportInbox {
    val customer = client.support.customer()
    val ticket = customer.open(
        text = "Where is my order?", topic = "order",
        idempotencyKey = requestId, about = SupportReference.order(orderId)
    )
    return customer.inbox(scope).apply {
        start()
        select(ticket.id)
    }
}
```

Keep the customer handle for one login. Generate one request ID per submission and reuse it after an interruption. A reference is optional. Guests may include `contactEmail`. Pass `includeClient = false` to omit app, language, OS and device information.

Use a scope owned by the screen or its view model. Collect `inbox.state` to draw the tickets, selection, messages, typing and errors. Use `earlier()` to page back and `refresh()` on retry. Enable `markRead` only while the latest message is visible. An open preview can hide a live reply even in the foreground. For screens with overlays or scrollable history, leave automatic receipts off. When a reply comes into view in the foreground, call `inbox.confirmRead(ticket.id, line.seq)`. Keep the ticket ID and sequence from that visible row together. The inbox rejects a delayed callback if the selection has changed or the message is no longer loaded. Close the inbox when leaving. This releases its resources and leaves the ticket open.

## Retry only the file

Let the customer review an image before attaching it. If `open` with `files` throws `SupportUploadException`, show the ticket and let the customer send those same files again on that login. Keep cancellation separate from upload errors.

```kotlin
import studio.palbase.messaging.OutgoingFile
import studio.palbase.support.SupportCustomer
import studio.palbase.support.SupportUploadException

suspend fun retryScreenshot(error: SupportUploadException, image: OutgoingFile, customer: SupportCustomer) {
    customer.send(error.ticket.id, clientMessageId = error.clientMessageId, files = listOf(image))
}
```

## A reply when the app was closed

Configure [notifications](https://palbase.studio/docs/android/notifications). Process taps from both the launch intent and `onNewIntent` after restoring the session. Consume the intent once. Clear pending links and any local previews on sign-out.

```kotlin
import android.content.Intent
import studio.palbase.support.SupportInbox

fun showReply(intent: Intent, inbox: SupportInbox) {
    if (intent.getStringExtra("managed_by") != "support") return
    val id = intent.getStringExtra("conversation_id") ?: return
    inbox.openNotification("support", id)
}
```

The SDK verifies ownership with the server, including for a closed ticket. When the ticket is gone or belongs to another account, show the list without displaying an old conversation.

## Review diagnostics

After the user opts in, call `customer.diagnostics.start()`. Record fixed labels such as `customer.diagnostics.log("Help opened")`. Let the customer inspect the entries from `customer.diagnostics.review(includeClient = false)`. When they choose to include device details, generate another preview and show those details too.

```kotlin
import studio.palbase.support.SupportCustomer
import studio.palbase.support.SupportReview
import studio.palbase.support.shareDiagnostics

suspend fun shareReviewedReport(
    customer: SupportCustomer, review: SupportReview, ticketId: String, requestId: String?
) {
    if (review.entries.isEmpty()) return
    customer.shareDiagnostics(review, ticketId, requestId)
    customer.diagnostics.clear()
}
```

Pass the ticket's current `diagnosticRequestId` for a request or `null` for a voluntary report. Reuse the preview for a retry. To decline, import `studio.palbase.support.declineDiagnostics` and call `customer.declineDiagnostics(ticketId, requestId)`. Call `customer.diagnostics.stop()` when leaving the screen. See [what staff can read](https://palbase.studio/docs/support/overview#ask-for-a-diagnostic-report).

## Show the next opening

Call `customer.hours()` from a coroutine when the screen becomes visible. If `open` is false, convert `opensAt` to the device time zone when available. Refresh at that opening and on resume. A failed lookup should leave the form usable. Customers can still open tickets outside [office hours](https://palbase.studio/docs/support/overview#hours-and-targets).

## Forms and shared tickets

Load `customer.api.getTicketIntake()` before rendering the topic fields. Send the question displayed with each answer using `SupportAPI.FormAnswer(field.key, kind = field.kind.value, label = field.label, value = text)`. On `invalid_answers`, refresh the form and ask the customer to review changed questions before submitting again. For a published issue use `issueId`. Include shared tickets with `includeShared = true` on the customer inbox. Disable replies when `participant == true` and discard previews on access loss. See [sharing and the first reply](https://palbase.studio/docs/support/overview#forms-and-shared-tickets).

When a reader confirms leaving, call `inbox.leaveSharedTicket(ticket.id)` and refresh the list. Leaving is permanent for that reader on this ticket. The inbox removes the ticket on departure and when a file or read request reports lost access. Dismiss previews when the selection clears, even if their download is still running. A previously saved local copy cannot be recalled.

A reply to a closed ticket can start a separate conversation. Select the ticket returned by the send operation. If the response is lost, keep the same `clientMessageId` for the unchanged reply, including when the customer moves that draft to the continuation. Ask them to review the new conversation and its participants before they send. Give an edited reply a new ID.

## Voting on a suggestion

Use `customer.api.listSupportIssues()` to show public topics. Offer voting on open suggestions. Send the version displayed to the customer, including when they withdraw a vote.

```kotlin
import studio.palbase.support.SupportAPI
import studio.palbase.support.SupportCustomer

suspend fun setSuggestionVote(
    customer: SupportCustomer, shown: SupportAPI.SupportIssue, voted: Boolean
): SupportAPI.SupportIssue = customer.api.voteOnSupportIssue(
    shown.id, SupportAPI.IssueVoteRequest(version = shown.version, voted = voted)
)
```

After `issue_changed`, read `customer.api.getSupportIssue(shown.id)` and show the new title before asking again. If the network dropped the response, check the returned `voted` value before allowing another change.

## First reply and handoff

Show the [original message](https://palbase.studio/docs/support/overview#common-issues-and-the-first-reply) for review when the project offers automated replies. Only the person who opened the ticket can choose. Keep the opening attachment and any unsent draft out of the preview.

Read `customer.api.getTicketIntake().assistantAvailable`. After confirmation, use `customer.api.chooseTicketAssistant(ticketId, SupportAPI.AssistantChoiceRequest(SupportAPI.AssistantChoiceRequest.Choice.ANSWER))`. Pass `Choice.HUMAN` when the customer asks for a person.

```kotlin
import studio.palbase.support.SupportCustomer

suspend fun readFirstReply(customer: SupportCustomer, ticketId: String): String? =
    customer.api.getMyTicket(ticketId).assistantState?.value
```

After an interrupted choice, call `readFirstReply` while the same customer and ticket are still selected. Show the [current state](https://palbase.studio/docs/support/overview#common-issues-and-the-first-reply). If that read also fails, leave the draft intact and let the customer refresh.

## Ticket calls

Add `palbase-calls` and request microphone and camera access as needed. Start with `client.calls.callSupport(ticketId, video)`. In its trailing lambda pass the supplied device ID and one stable UUID to `customer.api.startMyTicketCall` and return the resulting call ID. Verify the ticket again after permissions resolve. End the call if the session or ticket has changed.

Use the system screen capture prompt on an explicit share action. Stop capture on backgrounding. The callback passed to `sendSupportSpeech` must check current consent before and after capture. Only submit the active speaker's own unmuted audio. The check runs on the call engine's dispatcher. Use `withContext(Dispatchers.Main.immediate)` to read UI state. Cancel the recording job when the user withdraws. Wait for a new choice after an audio route or input format change. Read the [call consent rules](https://palbase.studio/docs/support/overview#ticket-calls).
