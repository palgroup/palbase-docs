> The full documentation index: https://palbase.studio/llms.txt

# Support

A customer opens a ticket from your app. Your team replies from a desk you build with the [web SDK](https://palbase.studio/docs/web/support). Both screens run with your project's publishable key and the person's own session. Customers can also use the [iOS](https://palbase.studio/docs/ios/support) or [Android](https://palbase.studio/docs/android/support) SDK. No application server is required for this path.

## Set up the desk

1. Decide which topic keys the app offers. Show a label such as “Where is my order?” and send `order`. Keep the list in the app or your own public configuration. Support settings require your server's key.
2. Create dedicated [Auth roles](https://palbase.studio/docs/auth/users#roles) for the desk and list them in `staff_roles`. Add each person with a role and teams. Choose names and pictures that customers can see. Use separate accounts for staff and customers in your tests.
3. Route topics to teams, with a default for everything else. Choose manual pickup, round robin or least loaded. A team member needs permission, capacity and availability to receive automatic work. Show the queue even when nobody can take it.
4. Walk through one ticket as a guest and two staff members. Have both try to claim it. After one wins, leave a private note and hand it off. Verify that the second member has the history, the guest sees the answer and only staff see the note.

Inspect an environment with the [CLI](https://palbase.studio/docs/cli/reference). Run the commands from a linked project or choose the project and environment explicitly.

```sh
palbase support:settings:get
palbase support:teams:list
palbase support:staff:list
palbase support:tickets:counts
```

## Add a team member

Create an Auth role named `support_agent` with `support.desk` and `support.reply`. Include it in your desk's `staff_roles` and create the `billing` team before running this example. In a linked development environment, replace the address with one you control.

```sh
palbase support:staff:add --file - <<'JSON'
{"email":"agent@example.com","role":"support_agent","teams":["billing"],"display_name":"Ada"}
JSON
palbase support:staff:list --state pending
```

An existing account needs a verified address. You can also identify it by `user_id` instead of `email`. A new address receives an invitation. The profile stays pending until the person accepts and visits the desk. Check the active list before assigning work. Repeating an invitation can send another email.

A desk manager needs `support.manage_staff` to manage profiles and can only grant permissions they hold. Keep the first manager's setup and project-wide settings with trusted administrators. Studio's project-wide Support requests require a project owner or administrator and are audited. Agents use their own sessions and the desk's permission checks.

## Who sees what

The customer reads their own tickets, including closed ones. Staff see the queue their permissions allow, and need permission to read messages, write replies and use other desk features. A staff member who also uses your app has separate customer and desk views. Check access on each action and discard the old screen on sign-out or access loss.

Support manages the conversation and its encrypted attachments. Read them through Support. The staff profile's public identity appears on replies. Notes, mentions and assignment history stay on the desk. A guest who adds a sign-in method to the same account keeps their tickets. An optional guest email cannot be used as proof of identity.

Use `about` to name an order, payment or another record. Treat its kind and ID as a hint. Verify the record and its owner independently before showing details or acting on it. The same applies to version, language and device information supplied by a client.

## Open from a server

A trusted fulfillment worker can start a conversation about a delay. Load the owner from the order in your database. Give each distinct delay a stable event ID and reuse that ID if the job retries. Keep the secret on the server. The desk is also available as `server.support` on a client from `palbase/server`.

```ts
import { Palbase } from "palbase/backend";

export async function onDelay(order: { id: string; owner: string }, eventId: string) {
  const { data } = await Palbase.support.openTicketFor({
    body: {
      user_id: order.owner,
      topic: "order",
      about: { kind: "order", id: order.id },
      text: "Your order is delayed. Our delivery team will help you here.",
    },
    headers: { "Idempotency-Key": eventId },
  });
  return data.id;
}
```

When a webhook arrives, verify its signature, deduplicate the event ID and fetch the current ticket if you need its state. A retry can arrive after a newer event. Keep internal notes and file keys out of webhook logs.

## Ask for a diagnostic report

The person handling an open ticket needs `support.reply` and `support.diagnostics` to ask for logs. Describe the problem you want the customer to reproduce before asking. They can decline, ignore the request or share a preview. Staff cannot turn on recording or read the local buffer. The customer can also offer a report without a request.

On the [web](https://palbase.studio/docs/web/support), [iOS](https://palbase.studio/docs/ios/support) or [Android](https://palbase.studio/docs/android/support) screen, explain what the app collects before starting. Use short, fixed labels. Keep personal data, credentials, URLs and request bodies out of app messages. A report includes up to 64 entries and fits in 48 KiB. A network entry records the module, method, status and duration. Let the user remove client details and inspect the final preview. Attach a screenshot separately after review. Once the customer taps Share, keep that exact preview and device choice for retries. An interrupted response can mean the server already saved the report. Calling review again creates a new submission.

Access to reports requires `support.diagnostics` and access to the ticket. Reads are audited. Reports are encrypted separately from the conversation. Clear every preview when the account changes. If a different device has already answered or the ticket has closed, refresh it and discard the old request.

Use `palbase support:tickets:request-diagnostics` with the ticket ID and a JSON file containing a fresh UUID in `id`. Reuse the UUID when retrying. Read submitted reports with `palbase support:tickets:diagnostics` and the ticket ID. Keep the output out of shared logs.

## Customer card

The staff desk can read records belonging to the verified owner of a ticket. A customer-supplied order or payment reference never selects its owner. Grant only the needed sections, for example `support.card_account` for the account or `support.card_orders` for orders. Access to each section is recorded in the ticket's access log. Device requests and analytics need the customer's analytics permission. Device logs require their diagnostics permission too. Ticket-specific reports have a separate review flow.

To provide an extra section, register an HTTPS endpoint with `palbase support:hooks:set customer --file hook.json --json`. Use a file containing `{"enabled":true,"url":"https://example.com/hooks/customer"}` with your own URL. Store the returned signing secret on the receiving server. When changing an existing hook, include the current `previous_id`. Grant `support.card_project` only to staff allowed to read every field the endpoint returns.

```ts
// src/customer-hook.ts
import { createSupportHookHandler } from "palbase/server";

export function customerHook(
  projectRef: string, secret: string, tierFor: (userId: string) => Promise<string>
) {
  return createSupportHookHandler({
    hook: "customer", projectRef, secret,
    async handle({ user_id }) {
      return { fields: { membership: await tierFor(user_id) } };
    },
  });
}
```

Pass the original Fetch request to the handler. It checks the signature and project and signs the reply. Look up data in that project's own account store. Return at most 24 short text fields. Use plain text in the [web desk](https://palbase.studio/docs/web/support#read-the-customer-card). A slow or invalid response makes just this section unavailable.

The `order_lines` preview has its own grant, `support.card_order_lines`. It includes the
buyer and store order numbers, IDs, unit amount in minor units, currency and quantities.
Use it to [select the store order for a cancellation or a return](https://palbase.studio/docs/web/support#select-a-store-order-or-a-return-line).
The operator needs a separate action permission to change an order. A return request still goes through Commerce approval and refund processing.

## Desk actions

A worker needs the open ticket assigned to them, `support.reply` and a separate `support.action_<kind>` permission for each action. Use `staff_mfa` to require two-step sign-in at the desk. Sensitive actions also require verification within the last five minutes. Inbox notices (`notify`) and device notifications (`push`) are exempt from this freshness check. Avoid personal details in text that could appear on a lock screen.

Use the [web desk](https://palbase.studio/docs/web/support#confirm-a-desk-action) for staff. Trusted server operations use the server identity. The server determines the customer from the ticket, checks ownership in the relevant module and keeps an action receipt. To review receipts from the CLI, run `palbase support:tickets:actions` with the ticket ID. Use `support:tickets:perform` only with a reviewed JSON file containing the same action ID on every retry.

The internal desk audit identifies the worker by their staff account's user ID. The actor sent to project action hooks is their public staff alias. Match it to the assignee profile's `id` on the ticket. Keep customer data and internal staff identifiers out of any response you show to customers.

A project can register separate [signed hooks](https://palbase.studio/docs/support/overview#customer-card) for three decisions.

- `before_assignment` suggests a team, priority or eligible assignee. Support still checks who can take the ticket.
- `before_action` returns `{"allow":true}` to approve the proposed action. Denial blocks it. An unreachable configured approval service stops the operation.
- `project_action` handles a project-defined kind such as `project_delivery`. Grant `support.action_project_delivery` separately. Use a unique record for each project and action ID, validate parameters against the ticket owner and save the result with its effect. Return the original result on replay.

```ts
// src/desk-approval.ts
import { createSupportHookHandler } from "palbase/server";

export function approveNoticesOnly(projectRef: string, secret: string) {
  return createSupportHookHandler({
    hook: "before_action", projectRef, secret,
    handle: ({ kind }) => ({ allow: kind === "notify" }),
  });
}
```

This example rejects all other kinds. Use separate signing secrets and keep reasons, request bodies and secrets out of endpoint logs.

## Hours and targets

Set `service_policy.office_hours` with an IANA time zone, weekly shifts and local holidays. Weekdays run from Monday (1) to Sunday (7). Split overnight shifts at midnight so a holiday can close just one side. Business hours determine what customers see and which minutes count toward a business target. Availability and capacity determine who receives work.

Give each priority a target for first reply, resolution or both. Choose `business` for scheduled minutes or `elapsed` for continuous time. Set a warning before the deadline. Changing the schedule leaves previously calculated deadlines in place. Changing a ticket's priority recalculates its targets.

`requeue_after_minutes` releases assigned work waiting on staff. A person who claims a ticket gets the full interval. `close_after_minutes` closes a ticket waiting on the customer after the last staff reply. Both intervals use elapsed time. Set either to zero to turn it off.

Each worker chooses inbox, push or email for assignment, customer reply, mention and target notices. The first three also offer `off`. For reports use the [staff desk](https://palbase.studio/docs/web/support#hours-and-team-notifications) or `palbase support:reports --group-by team`. Filter opening dates with `from` inclusive and `until` exclusive in the desk's time zone. Use up to 366 dates per request. A ticket groups under its current team and assignee.
