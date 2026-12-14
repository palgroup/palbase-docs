> The full documentation index: https://palbase.studio/llms.txt

# PalPay

PalPay handles orders and subscriptions through your existing Palbase client. Build your own screens and use the project's Palbase credentials. During the pilot, sandbox access is limited to the designated test environment. The app uses the same calls for every supported payment provider. Existing [Payments](https://palbase.studio/docs/payments/overview), [Billing](https://palbase.studio/docs/billing/overview) and Wallet clients keep their current routes.

| In the app | What to use it for |
| --- | --- |
| `pb.palpay.payments` | Follow an order, start checkout on a tap and show the server's payment result. |
| `pb.palpay.monetization` | Fetch plans for a placement, redeem an offer, purchase a digital product or manage a subscription. |
| `pb.palpay.state` | Read the signed-in customer's grants, invoices, credits, quotas, coupons and payment profile. |

The examples use the `pro` entitlement, `tokens` credits and a placement called `upgrade`. Use the identifiers in your own catalog. See [iOS](https://palbase.studio/docs/ios/palpay) and [Android](https://palbase.studio/docs/android/palpay) for native store purchases.

## Create one order on your server

Use your own authenticated order endpoint to calculate the amount, currency and payer. The example takes a server-issued guest reference and a saved idempotency key. The amount is in minor units. In TRY, `100000` means ₺1,000.

```ts
import { createServer } from "palbase/server";

export function shop(
  url: string,
  secretKey: string,
  savePayment: (order: string, payment: string) => Promise<void>,
) {
  const merchant = createServer({ url, secretKey }).palpay;
  return async (orderRef: string, guest: string, idempotencyKey: string) => {
    const { payment, checkout } = await merchant.payments.create({
      order_ref: orderRef,
      currency: "TRY",
      amount: 100000,
      payer: { kind: "guest", reference: guest },
    }, { idempotencyKey });
    await savePayment(orderRef, payment.id);
    return checkout;
  };
}
```

Keep the payment ID with your server's order and send only `checkout` to its buyer. Preserve the same reference and key if the request times out. A different amount needs a new decision by your server and buyer. Keep the checkout private, including in logs and analytics.

## Observe before confirming

The browser uses `palbase/web` with the project's publishable key. Call `watchOrder` once when the checkout loads. Connect `start` to the buyer's confirmation button and `close` to the screen's cleanup.

```ts
import { createClient, type PalPayCheckout, type PalPayPaymentState } from "palbase/web";

export function watchOrder(
  pb: ReturnType<typeof createClient>,
  checkout: PalPayCheckout,
  draw: (payment: PalPayPaymentState | undefined, error: unknown) => void,
) {
  const { payments } = pb.palpay;
  const order = payments.observe(checkout);
  const close = order.subscribe(({ data, error }) => draw(data, error));
  return { close, start: () => payments.start(checkout) };
}
```

- Show a loading state until the first result arrives. Treat a read error as an unknown result. Keep the order reference for recovery.
- Show the buyer the next step from the verified `next_action`. For an HTTPS redirect, let the buyer continue to the hosted page. A return to the shop only resumes the order. Never accept a payment status from the return URL.
- `authorized` reserves funds. `paid` confirms capture. Your backend can read the payment with `merchant.payments.get(id)`. Check the project, order reference, currency and amount before fulfilling once.
- A refund has its own reference and idempotency key. Make it from the server with `merchant.payments.refund(id, { reference, amount }, { idempotencyKey })`. Follow the result to completion. The order's `refunded` field tracks principal. For installments, `installment_returned` tracks the financing charge returned separately.

## Show membership on another device

Use a signed-in client for the customer's shared state. Subscribe when the view opens and call the returned function when it closes.

```ts
import { createClient, type PalPayAccess } from "palbase/web";

export function watchMember(
  pb: ReturnType<typeof createClient>,
  render: (access: PalPayAccess, tokens?: number) => void,
) {
  const { state } = pb.palpay;
  return state.subscribe(() => {
    render(state.access("pro"), state.credits("tokens")?.balance);
  });
}
```

The view can display a verified entitlement even when a different device bought it. A pending transaction, a signed-out session or a read error must never trigger a second purchase. Enforce the same entitlement on the server. A refund withdraws rights from its own purchase. Another valid grant can still keep access active.

On the web, subscribe to `pb.palpay.monetization.offerings("upgrade")`. Present the returned plans with their current prices and terms. On confirmation, pass the selected plan to `pb.palpay.monetization.purchase(plan, { reference })`. Keep that reference for retries. If a coupon expires or the selected offer changes, stop and ask the buyer to review the new price. A mobile store purchase stays under its store's renewal and refund rules.

## Check the result in Studio

Use the PalPay area in the enabled project to look up the order and inspect its attempts and refunds. Compare commissions, provider costs, reversals and payouts in the same currency. A captured payment can still be awaiting settlement. Sandbox balances and test rates do not represent a bank payout or a commercial price.

When a store operator needs to connect a test app, issue a private setup link for its identifier. The link is single-use and scoped to that app. Keep the credentials on the setup page. Use separate sandbox notification endpoints. A local StoreKit test signature works only on the isolated development server.
