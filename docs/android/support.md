> The full documentation index: https://palbase.studio/llms.txt

# Support

Add `palbase-support` to a [configured project](https://palbase.studio/docs/android/overview). Customers use a regular or guest session. Your staff use the [web desk](https://palbase.studio/docs/web/support).

```kotlin
// app/build.gradle.kts
dependencies {
    implementation(platform("studio.palbase:palbase-bom:0.36.0"))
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

Use a scope owned by the screen or its view model. Collect `inbox.state` to draw the tickets, selection, messages, typing and errors. Use `earlier()` to page back and `refresh()` on retry. Enable `markRead` only while the latest message is visible. An open preview can hide a live reply even in the foreground. For screens with overlays or scrollable history, leave automatic receipts off. Call `customer.api.readMyTicket` with the ticket ID and the last visible sequence when the reply comes into view. Close the inbox when leaving. This releases its resources and leaves the ticket open.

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
