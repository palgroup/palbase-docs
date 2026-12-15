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

Hold the observable inbox in SwiftUI state for this screen. Draw `tickets` and the selected ticket's `messages`. Use `earlier()` for older messages. Show `error` beside a retry that calls `refresh()` and indicate a break in live updates with `liveError`. Enable `markRead` only while the latest message is visible. An open preview can hide a live reply even in the foreground. For screens with overlays or scrollable history, leave automatic receipts off. When a reply comes into view in the foreground, call `try await inbox.confirmRead(ticketId: ticket.id, through: line.seq)`. Keep the ticket ID and sequence from that visible row together. The inbox rejects a delayed callback if the selection has changed or the message is no longer loaded. Call `close()` on the inbox when done. This stops the view without closing the customer's ticket.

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

## Forms and shared tickets

Read `try await customer.api.getTicketIntake()` to render each topic. Include the question shown with each answer. Use `SupportAPI.FormAnswer(key: field.key, kind: field.kind.rawValue, label: field.label, value: text)`. On `invalid_answers`, refresh the form and ask the customer to review changed questions before submitting again. Include a published issue with `issueId` when the customer selects one. Use `customer.inbox(includeShared: true)` to include shared conversations. Hide reply controls on tickets where `participant == true`. Discard previews when access ends. See [sharing and the first reply](https://palbase.studio/docs/support/overview#forms-and-shared-tickets).

When a reader confirms leaving, call `try await inbox.leaveSharedTicket(ticketId: ticket.id)` and refresh the list. Leaving is permanent for that reader on this ticket. The inbox removes the ticket on departure and when a file or read request reports lost access. Dismiss previews when the selection clears, even if their download is still running. A previously saved local copy cannot be recalled.

A reply to a closed ticket can start a separate conversation. Select the ticket returned by the send operation. If the response is lost, keep the same `clientMessageId` for the unchanged reply, including when the customer moves that draft to the continuation. Ask them to review the new conversation and its participants before they send. Give an edited reply a new ID.

## Voting on a suggestion

List the public topics with `try await customer.api.listSupportIssues()`. Offer voting on open suggestions. Send the version displayed to the customer, including when they withdraw a vote.

```swift
import PalbaseSupport

func setSuggestionVote(customer: SupportCustomer, shown: SupportAPI.SupportIssue,
                       voted: Bool) async throws -> SupportAPI.SupportIssue {
    try await customer.api.voteOnSupportIssue(
        issueId: shown.id, body: .init(version: shown.version, voted: voted)
    )
}
```

After `issue_changed`, read `try await customer.api.getSupportIssue(issueId: shown.id)` and show the new title before asking again. If the network dropped the response, check the returned `voted` value before allowing another change.

## First reply and handoff

Show the [original message](https://palbase.studio/docs/support/overview#common-issues-and-the-first-reply) for review when the project offers automated replies. Only the person who opened the ticket can choose. Keep the opening attachment and any unsent draft out of the preview.

Read `try await customer.api.getTicketIntake().assistantAvailable`. After confirmation, use `try await customer.api.chooseTicketAssistant(ticketId: ticketID, body: .init(choice: .answer))`. Pass `.human` when the customer asks for a person.

```swift
import PalbaseSupport

func readFirstReply(customer: SupportCustomer, ticketID: String) async throws -> String? {
    let ticket = try await customer.api.getMyTicket(ticketId: ticketID)
    return ticket.assistantState?.rawValue
}
```

After an interrupted choice, call `readFirstReply` while the same customer and ticket are still selected. Show the [current state](https://palbase.studio/docs/support/overview#common-issues-and-the-first-reply). If that read also fails, leave the draft intact and let the customer refresh.

## Ticket calls

Add `PalbaseCalls` and provide camera and microphone usage descriptions. On a user action call `pb.calls.callSupport(ticketId:video:start:)`. In the start closure use the supplied device ID and one stable request UUID with `customer.api.startMyTicketCall` and return its call ID. Recheck the selected ticket after permissions resolve. Hang up if the selection or session changed.

Use the call's screen sharing control only after an explicit choice. For optional speech capture, `sendSupportSpeech(ticketId:allowed:)` takes a closure that checks the current consent. Limit it to an active, unmuted speaker who chose to share. The check runs on the main actor before capture and again before upload. Cancel the task on withdrawal or backgrounding. If the microphone or input format changes, wait for a new choice before starting another clip. Stop sharing on backgrounding. Read the [call consent rules](https://palbase.studio/docs/support/overview#ticket-calls).
