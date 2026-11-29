> The full documentation index: https://palbase.studio/llms.txt

# Subscriptions

Manage recurring card subscriptions across **Stripe** and **iyzico** channels through one canonical API — with trials, period tracking, support extensions, self-service cancellation, and `payments.subscription.*` webhook events.

> Looking for mobile app-store subscriptions (StoreKit 2 & Google Play Billing) paired with paywalls and entitlements? See [In-App Purchases](https://palbase.studio/docs/iap/overview).

## Creating a recurring subscription

Create a subscription from your server via `POST /payments/subscriptions`. If the channel requires an initial card capture or 3D Secure verification, the returned `SubscriptionView` includes a `next_action` you hand off to the customer:

```ts
import { createServer } from "palbase/server";

const palbase = createServer({
  url: process.env.PALBASE_URL!,
  secretKey: process.env.PALBASE_SECRET_KEY!,
});

export async function startSubscription(customerId: string, planRef: string) {
  const { data: sub } = await palbase.payments.createSubscription({
    headers: { "Idempotency-Key": `sub:${customerId}:${planRef}` },
    body: {
      customer_id: customerId,
      product_name: "Pro Monthly",
      amount: 19900,
      currency: "TRY",
      interval: "month",
      interval_count: 1,
      description: "Pro Monthly",
      return_url: "https://app.example.com/billing",
      cancel_url: "https://app.example.com/pricing",
    },
  });
  return sub;
}
```

## Subscription states

| Status | Meaning |
|---|---|
| `pending` | Created and awaiting initial payment / 3DS completion. |
| `trialing` | Active in a free trial window (`trial_end`). |
| `active` | Paid and renewing automatically until canceled. |
| `past_due` | Renewal charge failed; provider retry schedule is active. |
| `paused` | Collection is paused at the provider. |
| `canceled` | Ended (`ended_at` says when): it gives nothing more. One only set not to renew stays `active`, with `cancel_at_period_end`. |
| `expired` | Ended without renewal. |

A subscription is `pending` until its first payment is made; from then on its row names the provider's subscription (`provider_sub_id`) and follows it — whoever changes it: your server, support, or the customer in the provider's portal.

## Events

Each change of a subscription is told once, to the project's webhooks and to a `palbase/backend` app's `@On` handlers ([Webhooks](https://palbase.studio/docs/server/webhooks)):

| Type | Sent when |
|---|---|
| `payments.subscription.changed` | It started, a period was paid for, a renewal was not charged, or something else of it moved: `change` says which. |
| `payments.subscription.canceled` | Its renewal was turned off — it keeps the period paid for (`cancel_at_period_end`) — or it ended (`status` `canceled`, `ended_at`). |

Two things at once are two events — a period's payment, then the cancellation that came with it. Both carry the subscription as it stands: `subscription_id`, `customer_id`, `provider`, `provider_sub_id`, `channel_key`, `livemode`, `status`, `cancel_at_period_end`, `current_period_start`, `current_period_end`, `trial_end`, `amount`, `currency`, `interval` and `interval_count`.

| `change` | What it tells |
|---|---|
| `started` | The first payment was made. The payment itself is `payments.payment.succeeded`, which carries the period it paid for. |
| `renewed` | A period's payment: `transaction` holds the provider's invoice (`id`), `amount_paid`, `tax_amount`, and the period it pays for (`period_start`, `period_end`). |
| `payment_failed` | A renewal was not charged: `status` is `past_due`, with the `invoice_id` and the `amount_due`. The provider tries again on its own schedule. |
| `canceled` | Its renewal was turned off, or it ended. |
| `updated` | Anything else: the period moved on, a failed charge was made after all, the renewal was turned back on. |

```ts
// src/modules/billing/subscription-events.ts
import { Log, On, type PlatformEvent } from "palbase/backend";

export class SubscriptionEvents {
  @On("payments.subscription.changed")
  changed(event: PlatformEvent<"payments.subscription.changed">): void {
    const { subscription_id, customer_id, status, current_period_end } = event.data;
    Log.info("subscription changed", { subscription_id, customer_id, status, current_period_end });
  }

  @On("payments.subscription.canceled")
  canceled(event: PlatformEvent<"payments.subscription.canceled">): void {
    const { subscription_id, status, cancel_at_period_end, current_period_end } = event.data;
    // status "canceled": it has ended. Otherwise it runs until current_period_end and does not renew.
    Log.info("subscription canceled", { subscription_id, status, cancel_at_period_end, current_period_end });
  }
}
```

A plan bought through [In-App Purchases' web checkout](https://palbase.studio/docs/iap/web) is a subscription here as well — listed, canceled and extended like any other — and its events carry `iap_context` (the catalog's `product_key` and `plan_key`). What the customer has by it is In-App Purchases' to say: read [`CustomerInfo`](https://palbase.studio/docs/iap/entitlements), not these events.

A subscription a buyer with no account bought that way is nobody's here: its `customer_id` is empty, it is listed without a `customer_id` filter, and its events are told all the same. Whoever redeems the purchase has it in In-App Purchases — their [`CustomerInfo`](https://palbase.studio/docs/iap/entitlements) — while the subscription here stays without a customer, managed from your server.

When a user is deleted, their subscriptions stop renewing at the provider, at the period's end, before their record is erased; with [`cancel_on_delete`](https://palbase.studio/docs/payments/channels#project-settings-3ds--velocity-controls) turned off they stay at the provider as they are, yours to end there. One bought through In-App Purchases stops when either setting says so — this one or IAP's own [`cancel_on_delete`](https://palbase.studio/docs/iap/customers#settings) — and its subscription stays listed here, without a `customer_id`, until the provider ends it.

A renewal or an end the provider told of and that did not arrive is found again. A subscription whose period is over and of which nothing was heard is asked about at its provider, within the hour. A renewal's payment is read from its invoice: a provider charges a renewal some time after the period turns (Stripe about an hour after), so a renewal whose payment was not told is asked about from an hour and a half after the turn, and its `payments.subscription.changed` (`change: "renewed"`) follows then — hourly for a day, then daily, while the provider still tries the charge. A subscription the provider no longer knows by the channel's keys — the channel was connected to another account, or moved from test to live — stays listed as it was: nothing says it ended, so it is not told as canceled. Canceling it from your server ends it here — the answer carries `provider_unknown: true` — and changes nothing at the provider: end it there if it still renews in the other account. A customer's own cancel of such a subscription is refused (`409 subscription_unknown_at_provider`): only your server ends it here.

## Operator & support actions

From Studio (**Payments › Subscriptions**) or your backend (`palbase/server`):

- **List subscriptions**: `GET /payments/subscriptions` (filterable by `customer_id`, cursor-paginated).
- **Extend billing period**: `POST /payments/subscriptions/{subscription_id}/extend` shifts the renewal date forward by 1–90 days for free.
- **Cancel subscription**: `POST /payments/subscriptions/{subscription_id}/cancel` with `{ at_period_end: true }` (default, keeps access through `current_period_end`) or `{ at_period_end: false }` (immediate cancellation).

## Customer self-service

Signed-in users manage their own subscriptions from `palbase/web`:

```ts
import { createClient } from "palbase/web";

const pb = createClient({
  url: "https://k3xq81w4m.palbase.studio",
  publishableKey: "pb_k3xq81w4m_cZ8yX7wV6uT5",
});

async function manageMyBilling() {
  const { subscriptions } = await pb.payments.subscriptions.list();
  const active = subscriptions.find((s) => s.status === "active");
  if (active) {
    await pb.payments.subscriptions.cancel(active.id);
  }

  // On Stripe channels, you can also open the hosted Customer Portal:
  const portalUrl = await pb.payments.portal("https://app.example.com/billing");
  return portalUrl;
}

void manageMyBilling;
```

## Related

- [Channels & Routing](https://palbase.studio/docs/payments/channels)
- [Refunds & Disputes](https://palbase.studio/docs/payments/refunds-disputes)
- [Server & Backend SDK](https://palbase.studio/docs/payments/server-sdk)
