> The full documentation index: https://palbase.studio/llms.txt

# Checkout & PaymentSheet

Palbase Payments follows a **server-authoritative PaymentIntent** architecture: your backend decides the price, currency, and optional wallet split; the client confirms and presents the canonical `NextAction` with **zero polling**.

## 1. Create a PaymentIntent on your server

Create an intent from your backend (`palbase/backend` or `palbase/server`) and return `{ id, client_secret }` to the browser:

```ts
import { createServer } from "palbase/server";

const palbase = createServer({
  url: process.env.PALBASE_URL!,
  secretKey: process.env.PALBASE_SECRET_KEY!,
});

export async function createOrderIntent(customerId: string, orderId: string) {
  const { data: intent } = await palbase.payments.createIntent({
    headers: { "Idempotency-Key": `order:${orderId}` },
    body: {
      customer_id: customerId,
      amount: 25000, // 250.00 TRY in minor units
      currency: "TRY",
      reference: orderId,
      description: `Order #${orderId}`,
      return_url: "https://shop.example.com/checkout/complete",
      cancel_url: "https://shop.example.com/checkout/canceled",
    },
  });

  return { id: intent.id, client_secret: intent.client_secret };
}
```

Once the payment ends, the buyer is sent back to `return_url` — to `cancel_url` when the payment failed or was canceled and you gave one — with how it ended in the address's query: `payment_intent` and `intent_id` (the payment's id, under both names), `status`, and `decline_code` when it was declined. A parameter of your own by one of these names is replaced; your other parameters are kept. Read the payment from your server before you fulfil the order: the query is the buyer's to write.

An address is taken only when it belongs to one of the project's registered apps (a web app's origin, a native app's scheme) and carries no `<`, `>`, `"`, `\`, space or control character as it stands (`400 return_url_not_allowed`); percent-encode them.

### Split card + wallet checkout

To let a customer pay part of an order from their closed-loop wallet and the remainder by card in one atomic checkout, pass `wallet_key` and `wallet_amount` in `POST /payments/intents`. Palbase places a two-phase wallet hold on `wallet_amount`, charges `amount - wallet_amount` on the routed card channel, and commits the wallet hold only when the card settles. A declined card does not end the payment — the buyer may pay again with another card — so its wallet share stays held; it is let go of when the payment is canceled or its time is up. The buyer can give up their own unpaid payment (`POST /payments/intents/{intent_id}/cancel` with their session, or the payment's `client_secret` for a guest): its wallet share is the buyer's again at once. The wallet's share is the buyer's again only once the payment ends, so a payment a wallet and a card pay together stays open an hour at most, whatever `expires_in_seconds` asks: a buyer who walks away has the balance back within the hour and a quarter. A card's payment, or a wallet's alone, keeps the time it was given.

A payment a wallet pays any of is made under an `Idempotency-Key` (`400 idempotency_key_required` without one). The key is kept with the payment for good: sent again — an hour, a week later — with the same body it answers the same payment (`200`, `Idempotent-Replayed: true`), with another body `422 idempotency_key_reused`. `wallet_key` asks for a `wallet_amount` of 1 or more (`400 wallet_amount_required`); leave both out for a card payment. Send `wallet_amount_max: true` to take what the wallet has, up to `wallet_amount`, and let the card pay the rest; the answer's `wallet_amount` says what the wallet paid. `unique_reference` names a basket: a second payment of it is answered with the first.

Items, when you send them, add up to `amount` — `quantity × unit_amount` over the lines, discount lines (below zero) counted; another total is refused `422 items_total_mismatch` with `items_total` and `amount`. Palbase shares the discounts out over the lines it sends to the provider, so the provider's basket always adds up to the price.

### Manual capture (authorize then capture)

Pass `capture_method: "manual"` when creating the intent. Once the customer completes 3DS/checkout, the intent enters `requires_capture`, emits `payments.payment.requires_capture` and says `capture_before`: when the provider lets go of the authorization (Stripe: seven days on). A payment the wallet pays whole is held the same way — its hold is the authorization — and captured or canceled with the same calls.

- **Capture** with `POST /payments/intents/{intent_id}/capture`, the whole or `{"amount": …, "currency": …}` of the payment's total: the wallet's share is taken whole and the card captured for the rest. `captured_amount` is what was captured, and what a refund can give back; the event says `released_amount`, what of the card's authorization was let go of. The wallet's share is held as long as the authorization, and checked before the provider is asked: one let go of is `409 wallet_share_unavailable`, nothing asked. A channel whose Stripe key may not write Payment Intents is `409 capture_permission_required`, nothing captured: grant the permission and capture again.
- **A capture whose answer is lost** is `202` with the payment `capture_pending`: Palbase asks the provider again with the same key, and the payment is captured once.
- **Cancel** with `POST /payments/intents/{intent_id}/cancel` and an optional `reason` — `duplicate`, `fraudulent`, `requested_by_customer` or `abandoned`; other words are refused (`400`). The payment is told canceled only once the provider let go of the authorization; one it cannot let go of yet — Stripe unreachable, the channel's key refused or without Payment Intents write, its Stripe app's access not renewed or the app taken off the account — is `503 cancel_pending`, kept held, and finished by Palbase once it can, or once `capture_before` passed. An authorized payment is yours to cancel: its buyer's cancel is `409 payment_authorized`.
- **Past `capture_before`** the payment ends `canceled` with `cancellation_reason: "authorization_expired"`, its wallet share let go, told once — unless the provider says it captured it: then it is `succeeded`.

## 2. Present PaymentSheet in the browser

`palbase/web/payments-ui` ships a zero-dependency, themeable drop-in **PaymentSheet** that handles saved cards, new cards, Turkish installments, embedded 3DS iframes, redirects, and split-payment summaries out of the box:

```ts
import { createClient } from "palbase/web";
import { openPaymentSheet } from "palbase/web/payments-ui";

const pb = createClient({
  url: "https://k3xq81w4m.palbase.studio",
  publishableKey: "pb_k3xq81w4m_cZ8yX7wV6uT5",
});

export async function checkoutOrder(intent: { id: string; client_secret?: string }) {
  const settled = await openPaymentSheet(pb.payments, {
    intent,
    appearance: {
      theme: "auto",
      primaryColor: "#2563eb",
      borderRadius: "12px",
    },
    allowSaveCard: true,
    allowInstallments: true,
  });

  if (!settled) return; // dismissed by customer
  if (settled.status === "succeeded") {
    console.log("Paid", settled.id);
  } else if (settled.status === "requires_capture") {
    console.log("Authorized, awaiting capture", settled.id);
  } else if (settled.status === "failed") {
    console.warn("Payment failed", settled.decline_code);
  }
}
```

You can also mount inline inside your own container element with `mountPaymentSheet(container, pb.payments, options)`.

## 3. Canonical NextAction & zero-polling settlement

When building a custom checkout UI with `pb.payments.confirm()` and `pb.payments.present()`, every provider converges onto canonical `next_action.type` values:

| `next_action.type` | Meaning | How `pb.payments.present()` handles it |
|---|---|---|
| `none` | Already settled (e.g. full wallet or frictionless off-session card). | Resolves immediately. |
| `redirect` | Provider-hosted checkout or full-page 3DS redirect (`url`). | Calls `onRedirect` or navigates to `url`. |
| `embed` | Sanitized 3DS or embedded checkout HTML (`html`). | Mounts a sandboxed iframe via `mountEmbedFrame()` and listens for the callback bridge `postMessage`. |
| `otp` | Bank or vault OTP challenge (`challenge_id`, `masked_phone`). | Calls `onOtp` and submits via `pb.payments.submitOtp()`. |

Realtime messages signal a change. The SDK reads the intent using the current customer's credentials or the checkout's client secret. It checks at the start, when the channel joins or rejoins, and when a relevant notification arrives. It reserves time for a final read before timing out. A checkout can recover a payment that completed while the device was offline, even if no notification arrives.

Treat `requires_capture` as an authorization. Only `succeeded` means the payment succeeded. If a confirmation response is lost, check status before allowing another attempt. Ending the wait, closing a sheet or switching accounts does not imply that the provider canceled a charge. Keep fulfillment on the backend and verify the final intent there.

## Related

- [Web SDK](https://palbase.studio/docs/payments/web-sdk)
- [Server & Backend SDK](https://palbase.studio/docs/payments/server-sdk)
- [Wallets & QR Spend Tokens](https://palbase.studio/docs/wallet/overview)
