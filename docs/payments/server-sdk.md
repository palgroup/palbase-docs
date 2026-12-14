> The full documentation index: https://palbase.studio/llms.txt

# Server & Backend SDK

Use `createServer().payments` in `palbase/server` (external Node/Bun/Edge servers) or `Palbase.payments` in `palbase/backend` (your Palbase-hosted backend machine) to create server-authoritative PaymentIntents, run two-phase wallet holds, issue refunds, manage subscriptions, query audit ledgers, and handle verified `payments.*` webhooks.

## Using `Palbase.payments` in `palbase/backend`

For a [Commerce](https://palbase.studio/docs/commerce/overview) cart, use the payment intent returned by checkout. Creating another intent can charge the buyer twice.

For your own order system, the client sends only an order ID. Load the signed-in buyer's payable order from your database. Use the approved price and currency stored there. If the quote has expired or changed, ask the buyer to review it again.

The example assumes two functions from your app. `loadPayableOrder` checks ownership and returns a locked quote with a unique, stable ID. `reconcileOnce` matches the server's payment record to that quote and records fulfillment once, even if an event is delivered again.

```ts
// src/modules/orders/orders.controller.ts
import { Body, Controller, On, Palbase, Post, User, z, type UserT } from "palbase/backend";

const CheckoutBody = z.object({
  orderId: z.string().min(1),
}).strict();

declare function loadPayableOrder(userId: string, orderId: string): Promise<{
  quoteId: string, orderId: string, amount: number, currency: string
}>;
declare function reconcileOnce(intentId: string): Promise<void>;

@Controller("orders", { auth: true })
export class OrdersController {
  @Post("checkout")
  async startCheckout(@User() user: UserT, @Body(CheckoutBody) body: z.infer<typeof CheckoutBody>) {
    const order = await loadPayableOrder(user.id, body.orderId);
    const key = `order:${order.quoteId}`;
    const { data: intent } = await Palbase.payments.createIntent({
      headers: { "Idempotency-Key": key },
      body: {
        customer_id: user.id,
        amount: order.amount,
        currency: order.currency,
        reference: order.orderId,
        unique_reference: key,
      },
    });
    return { intentId: intent.id };
  }

  @On("payments.payment.succeeded")
  async onPaymentSucceeded(event: { data: Record<string, unknown> }) {
    if (typeof event.data.intent_id === "string") await reconcileOnce(event.data.intent_id);
  }
}
```

## Helper utilities in `palbase/server`

`palbase/server` exports ergonomic helpers built directly on `createServer().payments`:

- **`withWalletHold(server, reservation, fn)`** & **`settleWalletHold(commitAmount, value)`**: Two-phase wallet holds with automatic rollback on throw and partial settlement support. See [Wallets & QR Spend Tokens](https://palbase.studio/docs/wallet/overview#two-phase-holds-withwallethold).
- **`isRetryableDecline(code)`**: Reports whether a canonical `DeclineCode` (`insufficient_funds`, `three_ds_failed`, `provider_unavailable`, etc.) can safely be retried.
- **`isPaymentsEvent(event)`**: Type-narrows a verified `PalbaseEvent` from `verifyWebhook()` to `PaymentsWebhookEvent`.

```ts
import { isPaymentsEvent, isRetryableDecline, verifyWebhook } from "palbase/server";

export async function handlePaymentsWebhook(rawBody: string, signature: string | null) {
  const event = await verifyWebhook({
    secret: process.env.PALBASE_WEBHOOK_SECRET!,
    signature,
    body: rawBody,
  });

  if (!isPaymentsEvent(event)) return;

  if (event.type === "payments.payment.failed") {
    const code = event.data.decline_code;
    console.log("Payment failed:", code, "retryable:", isRetryableDecline(code));
  }
}
```

## Check a sandbox channel from your server

Run `server.payments.checkIyzicoPwiSandbox({ path: { channel_key: "iyzico_tr" } })` from trusted administrative code with `createServer`. Read `data.result` as described in [the sandbox check](https://palbase.studio/docs/payments/iyzico#check-pay-with-iyzico-in-a-sandbox). This diagnostic never enables a purchase or a wallet top-up.

## Pay with iyzico for a signed-in buyer

Use `createBuyerPayments` from `palbase/server` in a request handler. Create one client for each request using your configured project URL, publishable key and the authenticated buyer's bearer token. Never pass a project secret or share the buyer client across requests. Check [channel eligibility](https://palbase.studio/docs/payments/iyzico) for each operation.

```ts
import { createBuyerPayments } from "palbase/server";

async function checkoutOptions(url: string, publishableKey: string, accessToken: string, channel: string) {
  const buyer = createBuyerPayments({ url, publishableKey, accessToken });
  const { data } = await buyer.getMyIyzicoSession({ query: { purpose: "commerce", channel } });
  return data;
}
```

After explicit approval, call `buyer.confirmIntent` with the intent path, an `Idempotency-Key` header and `body.iyzico_pwi` carrying the choice, TRY total, wallet contribution and provider remainder. Return the next action only to this buyer. Check `buyer.getIntent` before treating the payment as settled. The same request-scoped client exposes `unlinkMyIyzicoSession` and `topUpMyWallet`. Connect wallet funding only after separate approval.

## The channel's own API

What every channel has in common is `payments` itself. The rest of a channel — every endpoint of Stripe's API — is reached from the same SDK, through Palbase, with Stripe's own client or a call written by hand:

```ts
import { createServer } from "palbase/server";

const server = createServer({ url: process.env.PALBASE_URL!, secretKey: process.env.PALBASE_SECRET_KEY! });

export async function paymentLink(price: string) {
  const stripe = await server.payments.stripe("stripe_global");
  const link = await stripe.paymentLinks.create({ line_items: [{ price, quantity: 1 }] });
  return link.url;
}
```

See [Calling a Channel's Own API](https://palbase.studio/docs/payments/channel-calls) for what a call may change, its errors and the list of a channel's calls.

## Seats

A subscription sold by the seat changes its seats from your server, never from Stripe's billing portal: your app's own seat screen asks, and billing's `server.billing.changeSubscriptionQuantity` does it — a subscription is billing's, whatever channel sold it. More seats are charged at once for the days left (`proration: "charge_now"`, the default), off session; a card that declines adds nothing (`402 seat_payment_failed`). Fewer seats keep the ones paid for until the period's end and renew with fewer (`renewal_quantity`). The answer's `charged_now` is what the change charged at once, in minor units.

```ts
import { createServer } from "palbase/server";

const server = createServer({ url: process.env.PALBASE_URL!, secretKey: process.env.PALBASE_SECRET_KEY! });

export async function setSeats(customerId: string, subscriptionId: string, seats: number) {
  const { data } = await server.billing.changeSubscriptionQuantity({
    path: { customer_id: customerId, subscription_id: subscriptionId },
    body: { quantity: seats },
  });
  return { seats: data.subscription.quantity, fromNextRenewal: data.subscription.renewal_quantity, chargedNow: data.charged_now };
}
```

See [Subscriptions](https://palbase.studio/docs/billing/subscriptions) for every way the money moves.

## Webhook events

Subscribe to any of the 23 `payments.*` webhook events — and the wallet's three `wallet.*` ones, payments' too — in Studio (**Settings › Webhooks**) or with `@On(...)` in `palbase/backend`:

| Event | When it fires |
|---|---|
| `payments.payment.succeeded` | A PaymentIntent verified and settled (card, wallet, or split). |
| `payments.payment.failed` | A payment attempt failed with a canonical `decline_code`. |
| `payments.payment.canceled` | A PaymentIntent was canceled and any split wallet hold released. |
| `payments.payment.expired` | An unpaid PaymentIntent expired and any wallet hold was released. A declined attempt alone can still be retried. |
| `payments.payment.requires_capture` | A manual-capture PaymentIntent was authorized and awaits capture or cancel. |
| `payments.payment.charge_returned` | Money a provider took on a payment that was closed by then — canceled, expired, or paid by another of its attempts — or that did not match its payment, was given back (a hold voided or the charge refunded in full, `status: succeeded`), waits on you to mend the channel's keys (`status: pending`, told once), or could not be and is yours to give back (`status: failed`). The payment is not made paid by it, and none of its refunds counts it. |
| `payments.refund.succeeded` | A refund settled to the original card or instantly to a closed-loop wallet — once, at its writing or when the provider made it. |
| `payments.refund.pending` | A refund the provider took and has not made yet: counted given back meanwhile. |
| `payments.refund.failed` | A refund the provider made, or had not made yet, failed — the buyer was given nothing; it is as if it was never made, and the payment is refundable again. |
| `payments.invoice.finalized` | An [invoice](https://palbase.studio/docs/payments/invoices) was made at the provider: its number and hosted page are set. |
| `payments.invoice.paid` | An invoice was paid in full: by a card your server named, on the provider's hosted page, or in parts. |
| `payments.invoice.payment_failed` | A charge of an invoice was declined; the invoice stays `open` and can be paid with another card. |
| `payments.invoice.voided` | An open invoice was voided: nothing more is owed on it. |
| `payments.invoice.uncollectible` | An open invoice was marked uncollectible; it can still be paid. |
| `payments.invoice.refunded` | Money of a paid invoice was given back: the invoice's `refunded_amount` grew. |
| `payments.dispute.opened` | A provider chargeback or dispute opened against a payment. |
| `payments.dispute.closed` | A provider dispute closed (`won` or `lost`), applying chargeback debits or reversals. |
| `payments.subscription.changed` | A recurring subscription started, renewed, was not charged, was charged for seats added within its period (`change: "charged"`), or moved on (its period, its status, its seats): `change` says which. |
| `payments.subscription.canceled` | A recurring subscription's renewal was turned off (`cancel_at_period_end`), or it ended (`status` `canceled`, `ended_at`). |
| `wallet.balance_changed` | A customer's wallet balance changed — a load, a spend, a hold or its end, each side of a transfer, a debt, a vesting, a freeze: the balance after, its `kind` and the `amount` it moved of the spendable (also delivered over Realtime). |
| `wallet.hold_changed` | A two-phase wallet hold was opened (`held`), committed (`committed_amount`), released, or expired. |
| `wallet.vested` | A pending wallet credit vested and moved into available balance. |
| `payments.split.approved` | A marketplace split item was approved for seller payout release. |
| `payments.split.refunded` | A marketplace split item was refunded (with card refund and/or seller clawback). |
| `payments.sub_merchant.updated` | A marketplace sub-merchant onboarding or payout profile changed status. |
| `payments.customer.left_at_provider` | A deleted user's erasure left something at a channel's provider — subscriptions that go on renewing, saved cards, or their profile on the provider's customer record — because [`cancel_on_delete`](https://palbase.studio/docs/payments/channels#project-settings-3ds--velocity-controls) is off, or the provider could not be made to end or remove it (`reason`). Each item is told once, with the provider's ids (`provider_customer`, `provider_subscriptions`, `provider_checkouts`, `cards`): nothing in Palbase names them afterwards, so end them at the provider's dashboard. |

## Related

- [Server SDK Overview](https://palbase.studio/docs/server/overview)
- [Calling a Channel's Own API](https://palbase.studio/docs/payments/channel-calls)
- [Webhooks](https://palbase.studio/docs/server/webhooks)
- [Ledger, Drift & Audit Export](https://palbase.studio/docs/payments/audit)
