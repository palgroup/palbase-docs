> The full documentation index: https://palbase.studio/llms.txt

# Support

Use `pb.support` for the customer and `pb.support.desk` for staff. Both use [the signed-in account](https://palbase.studio/docs/web/auth). Staff sign in with their own accounts on your [project's desk](https://palbase.studio/docs/support/overview). Keep secrets out of both screens.

## Open once

Create one operation key per submission. Reuse it when retrying the same submission after a lost response. Make a new one when the user changes what they want to send.

```ts
// src/lib/palbase.ts
import { createClient } from "palbase/web";

export const pb = createClient({
  url: "https://k3xq81w4m.palbase.studio",
  publishableKey: "pb_k3xq81w4m_cZ8yX7wV6uT5",
  appVersion: "1.0.0",
});
```

```ts
// src/question.ts
import { SupportUploadError } from "palbase/web";
import { pb } from "./lib/palbase";

export async function ask(orderId: string, image: File, key: string) {
  const files = [{ data: image, name: image.name, contentType: image.type }];
  try {
    const ticket = await pb.support.open({
      text: "Where is my order?",
      topic: "order",
      about: { kind: "order", id: orderId },
      idempotencyKey: key,
      files,
    });
    return { id: ticket.id };
  } catch (error) {
    if (!(error instanceof SupportUploadError)) throw error;
    // Show the open ticket now and offer this action on the same account.
    const { ticket, clientMessageId } = error;
    const thread = pb.support.ticket(ticket.id);
    return { id: ticket.id, retry: () => thread.send({ files, clientMessageId }) };
  }
}
```

Let a guest sign in anonymously first. Only guests can give `contactEmail`. Add a sign-in method to that same account before the guest loses the session. Omit the optional order reference when the question has no record. Set `client: false` to omit the app, version, language and device details. Ask the customer to review screenshots for sensitive information before attaching them.

## Keep the screen current

Subscribe for the lifetime of the screen. Read `state` again on each update. The lists and threads share the connection. The SDK reloads after reconnecting. Show errors, expose `refresh()` and unsubscribe when the user leaves. Clear the selected ticket, previews and drafts on account change.

On sign-out, remove the inbox and any open dialogs immediately, before you wait for `pb.auth.signOut()`. Stop subscriptions and ignore late responses from the previous session. If your app provides its own storage, clear that copy immediately and prevent a pending refresh from saving it again. A lost connection can leave the server session active. Tell the user when you cannot confirm revocation.

```ts
// src/tickets.ts
import { pb } from "./lib/palbase";

export function watch(id: string, draw: (messages: number, tickets: number) => void) {
  const tickets = pb.support.tickets();
  const thread = pb.support.ticket(id);
  const paint = () => draw(thread.state.entries.length, tickets.state.items.length);
  const stopList = tickets.subscribe(paint);
  const stopThread = thread.subscribe(paint);
  return {
    more: () => tickets.loadMore(),
    earlier: () => thread.loadEarlier(),
    visible: () => thread.markRead(),
    send: (text: string, clientMessageId: string) => thread.send({ text, clientMessageId }),
    stop() { stopThread(); stopList(); },
  };
}
```

Mark messages read when visible. Hold receipts while a dialog covers the conversation or the tab is hidden. When the customer returns, verify the selected ticket and call `markRead(seq)` for the last message they can see. Send typing hints with `typing()`. Retrieve an attachment with `file(messageId, attachmentId)` on that ticket. Reuse the same client message ID on retry. Call `close()` and let the customer choose a score with `rate(score, comment)`.

## Open a reply from a push

Serve the [push worker](https://palbase.studio/docs/web/notifications) at `/palbase-sw.js`. Ask from a click. Set `supportPath` to a route on your own origin. On a tap the worker puts the conversation ID in the URL fragment. Clear it from history, wait for sign-in and resolve it with that session. A missing or inaccessible conversation gets no preview.

Call `openReply()` on startup and on `hashchange` while signed in. A tap can reuse the active tab. If sign-in is pending, keep the ID in memory only. Discard it on sign-out. Before opening the result, check that the session and the most recent selection are still the same. Ignore a slow response after a second tap, a manual choice or an account switch.

```ts
// src/push.ts
import { pb } from "./lib/palbase";

export function enable() {
  return pb.notify.push.subscribe({ supportPath: "/help" });
}

export async function openReply() {
  const conversation_id = new URLSearchParams(location.hash.slice(1)).get("palbase-support");
  if (!conversation_id) return null;
  history.replaceState(null, "", location.pathname + location.search);
  return pb.support.fromNotification({ managed_by: "support", conversation_id });
}
```

## The staff desk

A ticket can leave a queue while the panel misses a live event. When your desk sends its regular heartbeat, call `pb.support.desk.me(ticketId)` with the open ticket ID. This checks access without reading the conversation or the customer card. If `ticket_visible` is `false`, the SDK clears the ticket from subscribed desk lists and conversation views. Close any separate preview for that ticket and discard cached data. A delayed answer for a previous ticket should leave the new draft intact. Calling `me()` without an ID omits the field.

If `me()` or `heartbeat()` returns 401 or 403, close the staff panel and discard any private data your application copied. The SDK clears previous desk views and cancels pending reads, including file downloads. The user's own customer session stays active. Create new desk views when the user regains access. A refusal for just one customer section does not end the staff session.

When a staff member downloads an attachment with `thread.file(messageId, attachmentId)`, the SDK rechecks ticket visibility after the encrypted bytes arrive. It decrypts the file only if the server confirms access. Keep the download tied to the active ticket and release object URLs when the view closes.

If the desk requires a second factor while a staff member is working, the next heartbeat can return 401 with `insufficient_user_authentication`. Let the staff member verify their identity or sign out. After verification, read membership again before reopening the inbox. If only one action asks for fresh verification, keep its confirmation and operation ID. Never submit it automatically after verification.

Only offer actions that the current staff member may take. Keep the desk's availability up to date with `setAvailability` and `heartbeat`. Load `desk.directory()` and `desk.teams()` to choose a destination. Use `desk.openFor` to help an existing customer over another channel.

```ts
// src/desk.ts
import { pb } from "./lib/palbase";

export function queue(draw: (count: number) => void) {
  const list = pb.support.desk.tickets({ view: "all", state: "open" });
  return list.subscribe(() => draw(list.state.items.length));
}

export function actions(id: string) {
  const thread = pb.support.desk.ticket(id);
  return {
    claim: () => thread.claim(),
    reply: (text: string, key: string) => thread.reply({ text, clientMessageId: key }),
    privateNote: (text: string) => thread.note(text),
    transfer: (team: string, note: string) => thread.handoff({ team, note }),
    reopen: (reviewedVersion: number) => thread.reopen(reviewedVersion),
  };
}
```

If a claim loses to another worker, refresh the queue. On a version conflict, let the worker review the current ticket before reopening it. Keep notes visually distinct from customer replies.

## Let a customer review diagnostics

Call `start` after the user opts in. Keep collecting only while the help screen is open. Pass the same preview object to the share button, including on retry. Leave the request ID out for a voluntary report.

```ts
// src/diagnostics.ts
import type { SupportReview } from "palbase/web";
import { pb } from "./lib/palbase";

const recorder = pb.support.diagnostics;

export function startReview() {
  recorder.start();
  recorder.log("Help opened");
  return () => recorder.stop();
}

export function preview(includeClient: boolean) {
  return recorder.review(includeClient);
}

export async function share(id: string, viewed: SupportReview, requestId?: string) {
  if (!viewed.entries.length) return;
  await pb.support.ticket(id).shareDiagnostics(viewed, requestId);
  recorder.clear();
}

export async function decline(id: string, requestId: string) {
  await pb.support.ticket(id).declineDiagnostics(requestId);
  recorder.clear();
}
```

Show `entries` and the optional `client` as text. Use the current ticket's `diagnostic_request_id` when responding. On the desk, call `thread.requestDiagnostics(requestId)` once per request and `thread.diagnostics(cursor)` to read the next page. Follow the [report access rules](https://palbase.studio/docs/support/overview#ask-for-a-diagnostic-report).

## Read the customer card

Load only the sections visible in this view. Asking for a section the staff member cannot read fails the request. Omitting the list asks for all sections that person may read. An empty list is invalid.

```ts
// src/customer-card.ts
import { pb } from "./lib/palbase";

export async function ordersFor(id: string, signal: AbortSignal) {
  const ticket = pb.support.desk.ticket(id);
  const card = await ticket.customer(["orders", "returns"], signal);
  return { sections: card.sections, timeline: card.timeline };
}
```

Give the reader `support.card_orders` and `support.card_returns` as well as access to the ticket. Treat `unavailable` as a failed lookup and `consent_required` as missing permission from the customer. A ready section can be empty. Use only the timeline entries backed by the returned sections. Abort pending reads and discard the old result when the selected ticket, role or signed-in account changes. See [the customer card](https://palbase.studio/docs/support/overview#customer-card).

### Select a store order or a return line

Ask for the `order_lines` section only when the operator wants to choose an item.
This read requires `support.card_order_lines` and adds an entry to the access log.
Use `thread.customer(["order_lines"], signal)` and check the section state before presenting the results.
A buyer's order can span several stores. Show the order number and store order number together.
For `cancel_order`, use the selected row's `fields.store_order_id`. For `return_order`,
also use that same row's `id` as `order_line_id` and ask the operator for the quantity.
Clear a previous line and quantity when switching stores. If `more` is true, the preview covers only the most recent lines.
Dismiss the list on a transfer or a change of operator.

## Confirm a desk action

Only offer actions the current worker may take. Show the exact target, effect and reason before submission. Generate a UUID when preparing the confirmation. Preserve the input, including that UUID, for recovery.

Wait for any outstanding read receipt and refresh the ticket before showing a new confirmation. Marking a message as read and recording an operation can both advance the version. Keep the reviewed version fixed until the worker cancels or receives a result.

Validate the details before the worker confirms. A subscription extension takes 1–90 days. A return takes 1–1,000,000 units on one order line. The store still checks how many units are eligible.

Keep the reason on one line. The limit is 512 UTF-8 bytes, reduced to 500 bytes for grants and subscription changes. Payment and wallet refunds also have a 500-character limit. Use `new TextEncoder().encode(reason).length` to count bytes and `Array.from(reason).length` to count Unicode code points.

```ts
// src/desk-actions.ts
import type { SupportActionInput } from "palbase/web";
import { pb } from "./lib/palbase";

export function prepareNotice(version: number, reason: string): SupportActionInput {
  return {
    version, id: crypto.randomUUID(), kind: "notify", reason,
    parameters: { body: "There is an update on your support ticket." },
  };
}

export function sendApproved(ticketId: string, input: SupportActionInput) {
  return pb.support.desk.ticket(ticketId).perform(input);
}
```

If the connection breaks, look up that ID with `thread.actions(cursor)` before retrying. Keep the same input. When the state is `running` or `review`, show the unresolved receipt to the worker and investigate before performing any other operation with the same effect. If the version is stale, refresh the ticket and seek confirmation again. See [action permissions](https://palbase.studio/docs/support/overview#desk-actions).

## Hours and team notifications

Read `await pb.support.hours()` when opening the help screen. Show `opens_at` in the viewer's time zone when the office is closed. Refresh when the page becomes visible. Keep the form available if the hours lookup fails.

```ts
// src/desk-hours.ts
import { pb } from "./lib/palbase";

export async function useInboxForMentions() {
  const desk = pb.support.desk;
  const current = await desk.notifications();
  return desk.setNotifications({ ...current, mention: "inbox" });
}

export async function volumeByTeam(from: string, until: string) {
  return pb.support.desk.report({ from, until, group_by: "team" });
}
```

Saving replaces all four notification choices. Always offer a channel for target warnings. Restrict the report view to people with `support.reports` and use the next cursor to get more groups. See [how time is counted](https://palbase.studio/docs/support/overview#hours-and-targets).

## Forms, participants and issues

Load `await pb.support.intake()` before building your form. Use the configured field keys and refresh the form after a validation error. A signed-in customer can browse public topics with `pb.support.issues()`. Offer a vote only on open suggestions. Pass the version shown to the customer for both voting and withdrawing a vote.

```ts
// src/suggestion.ts
import type { SupportIssue } from "palbase/web";
import { pb } from "./lib/palbase";

export function setSuggestionVote(shown: SupportIssue, voted: boolean) {
  return pb.support.vote(shown.id, voted, shown.version);
}
```

On `issue_changed`, refresh the title with `pb.support.issue(shown.id)`. Ask for a fresh choice if the suggestion is still open. If the response was lost, read back `voted` and `votes` before showing another action.

```ts
// src/ticket-intake.ts
import { pb } from "./lib/palbase";

export function askAboutDelivery(
  field: { key: string, kind: "date", label: string },
  date: string,
  key: string,
) {
  return pb.support.open({
    topic: "order", text: "My delivery has not arrived.",
    answers: [{ key: field.key, kind: field.kind, label: field.label, value: date }],
    idempotencyKey: key,
  });
}

export async function reviewReaders(id: string) {
  return pb.support.ticket(id).participants();
}

export async function shareWith(id: string, userId: string, reviewedVersion: number) {
  return pb.support.ticket(id).setParticipant(userId, true, reviewedVersion);
}
```

Pass the date field you rendered from the order form. On `invalid_answers`, fetch the form again. Keep the message and files. Discard answers to renamed or replaced questions and ask the customer to review the form before sending it again.

Show the people returned by `reviewReaders` and the exact person the customer chose. Pass the reviewed list's `version` to `shareWith`. Reset the confirmation if either the identity or list changes. On `stale_ticket`, show a fresh list before asking again. If a response is lost, read the list to check current access. Do not repeat the change automatically.

Use `pb.support.tickets({ includeShared: true })` for the combined inbox. Show tickets with `participant` set to true as read-only and use `thread.leave()` to leave. Discard copies of content and attachment links when access ends. A new message can create a successor ticket. Follow the ID the server returns.

Staff can use `linkIssue`, `duplicateOf` and `setContactBlocked` on an authorized desk thread. See [permissions and privacy](https://palbase.studio/docs/support/overview#forms-and-shared-tickets).

A reply to a closed ticket can start a separate conversation. Select the ticket returned by the send operation. If the response is lost, keep the same `clientMessageId` for the unchanged reply, including when the customer moves that draft to the continuation. Ask them to review the new conversation and its participants before they send. Give an edited reply a new ID.

## First reply and handoff

Show the [original message](https://palbase.studio/docs/support/overview#common-issues-and-the-first-reply) for review when the project offers automated replies. Only the person who opened the ticket can choose. Keep the opening attachment and any unsent draft out of the preview.

Check `assistant_available` on `await pb.support.intake()`. Call `thread.requestFirstAnswer()` only after confirmation. When the customer asks for a person, call `thread.requestHuman()` on the same customer thread.

```ts
// src/first-reply.ts
import type { CustomerThread } from "palbase/web";

export async function readFirstReply(thread: CustomerThread) {
  await thread.refresh();
  return thread.state.ticket?.assistant_state;
}
```

After an interrupted choice, call `readFirstReply` while the same customer and ticket are still selected. Show the [current state](https://palbase.studio/docs/support/overview#common-issues-and-the-first-reply). If that read also fails, leave the draft intact and let the customer refresh.

## Ticket calls

Start from `pb.support.ticket(id)` or `pb.support.desk.ticket(id)`. On a user gesture call `await thread.startCall({ requestId, video: false, signal })` with a new UUID. Abort a pending call when the view changes. For an incoming session from `pb.calls.onIncoming`, take the ticket ID from `session.state.call.metadata.palbase_support_ticket` and verify `await thread.call(session.id)` with the active account before offering `accept()` or `decline()`.

A specialist invited to an active group call can verify that room on a desk thread without subscribing to the ticket. Check that the returned room and ticket IDs match the invitation and the call is still active. Keep checking the room for consent changes. The invitation grants no conversation, call history or transcript access.

Use `await session.setScreenShare(true)` from a separate button. A worker can call `requestTranscription(callId)`. Only after the customer accepts with `allowTranscription(callId)` and the current call confirms active transcription may the speaker submit a clip using `session.submitSpeech(blob, signal)`. Stop sending on mute and cancel in-flight uploads on exit. Either side can call `stopTranscription(callId)`. Use `thread.calls()` and `thread.transcript(callId, after)` for history. On exit stop local tracks and call `await session.leave()`. Read the [call consent rules](https://palbase.studio/docs/support/overview#ticket-calls).
