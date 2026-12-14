> The full documentation index: https://palbase.studio/llms.txt

# Support

Add `Palbase` and `PalbaseSupport` from [the Swift package](https://palbase.studio/docs/ios/overview). This API is for customers. Your staff use a [web desk](https://palbase.studio/docs/web/support). Use a regular or guest session and obtain a new customer handle after each sign-in.

## Open and follow a ticket

```swift
import Palbase
import PalbaseSupport

@MainActor
func askAboutOrder(_ customer: SupportCustomer, orderId: String, requestId: String) async throws -> SupportInbox {
    let ticket = try await customer.open(
        text: "Where is my order?", topic: "order",
        idempotencyKey: requestId, about: .init(id: orderId, kind: .order)
    )
    let inbox = customer.inbox()
    await inbox.start()
    await inbox.select(ticketId: ticket.id)
    return inbox
}
```

Obtain `customer` with `try await pb.support.customer()`. Generate one request ID when the person submits the question and retain it for retries. An order reference is optional. A guest can give a `contactEmail`. To skip sending app, language, OS and device details, pass `includeClient: false`.

Hold the observable inbox in SwiftUI state for this screen. Draw `tickets` and the selected ticket's `messages`. Use `earlier()` for older messages. Show `error` beside a retry that calls `refresh()` and indicate a break in live updates with `liveError`. Enable `markRead` only while the latest message is visible. An open preview can hide a live reply even in the foreground. For screens with overlays or scrollable history, leave automatic receipts off. Call `customer.api.readMyTicket` with the ticket ID and the last visible sequence when the reply comes into view. Call `close()` on the inbox when done. This stops the view without closing the customer's ticket.

## Retry only the file

Add `PalbaseMessaging` to use `OutgoingFile`. Ask the customer to review the image first. Pass `files` when opening. On `SupportUploadError`, show the already open ticket and offer a retry with the exact same files and customer.

```swift
import PalbaseSupport
import PalbaseMessaging

func retryScreenshot(_ error: SupportUploadError, image: OutgoingFile, customer: SupportCustomer) async throws {
    _ = try await customer.send(
        ticketId: error.ticket.id, clientMessageId: error.clientMessageId, files: [image]
    )
}
```

## A reply when the app was closed

Set up [notifications](https://palbase.studio/docs/ios/notifications). Handle the notification response on cold launch too. When `managed_by` is `support`, pass its `conversation_id` after restoring the signed-in account. The lookup checks ownership on the server, including for closed tickets. Keep only a pending identifier while signing in and discard it on sign-out.

```swift
import PalbaseSupport

@MainActor
func showReply(inbox: SupportInbox, managedBy: String, conversationId: String) async {
    guard managedBy == "support" else { return }
    await inbox.openNotification(managedBy: managedBy, conversationId: conversationId)
}
```

If no ticket is selected, show the list. Never fall back to a cached conversation from a previous account.

## Review diagnostics

After the user opts in, call `customer.diagnostics.start()`. Record fixed labels such as `customer.diagnostics.log("Help opened")`. Let the customer inspect the entries and optional device details from `customer.diagnostics.review(includeClient: false)`. Show each new preview before allowing a submission.

```swift
import PalbaseSupport

func shareReviewedReport(_ review: SupportReview, customer: SupportCustomer,
                         ticketId: String, requestId: String?) async throws {
    guard !review.entries.isEmpty else { return }
    _ = try await customer.shareDiagnostics(review, ticketId: ticketId, requestId: requestId)
    customer.diagnostics.clear()
}
```

Use the current `diagnosticRequestId` for a request or `nil` for a voluntary submission. Reuse the same preview for a retry. To decline a request, call `try await customer.declineDiagnostics(ticketId: ticketId, requestId: requestId)`. Call `customer.diagnostics.stop()` when leaving the screen. See [what staff can read](https://palbase.studio/docs/support/overview#ask-for-a-diagnostic-report).

## Show the next opening

Call `try await customer.hours()` when the screen appears. If `open` is false, display `opensAt` in the customer's local time when available. Refresh after that opening and when the app returns to the foreground. A customer can still open a ticket outside [office hours](https://palbase.studio/docs/support/overview#hours-and-targets).
