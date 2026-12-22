> The full documentation index: https://palbase.studio/llms.txt

# Web SDK

`pb.payments` in `palbase/web` and the drop-in UI kit in `palbase/web/payments-ui` give browser apps a single provider-agnostic checkout, saved-card vault, closed-loop wallet, QR spend token, and subscription client — built on your environment's publishable key with zero polling.

## Client methods (`pb.payments`)

| Surface | Methods | What it does |
|---|---|---|
| Discovery | `capabilities({ currency?, channel? })`, `installments({ amount, currency, bin?, methodId? })` | Reads active channel feature flags and Turkish BIN installment tables. |
| Checkout | `getIntent(id)`, `confirm(id, opts)`, `submitOtp(id, opts)`, `present(intent, opts)`, `waitForIntent(id)` | Confirms server-created intents, drives canonical `NextAction` (redirect, 3DS iframe, OTP), and waits over Realtime. |
| Saved cards | `methods.list()`, `methods.add(opts)`, `methods.remove(id)` | Lists, vaults, and removes tokenized payment methods. |
| Billing profile | `profile.get()`, `profile.update(buyer)` | Saves buyer identity and address fields required by Turkish card processors. |
| Wallets & QR | `wallet.balances()`, `wallet.balance(key)`, `wallet.topUp(opts)`, `wallet.createSpendToken(opts)`, `wallet.onChange(fn)` | Reads live balances, initiates card-to-wallet top-ups, mints single-use `pst_...` QR tokens, and subscribes over Realtime. |
| Subscriptions | `subscriptions.list()`, `subscriptions.cancel(id)`, `portal(returnUrl)` | Lists/cancels recurring subscriptions and opens Stripe Customer Portal. |
| Live events | `onEvent(fn)` | Subscribes to `payments:<ref>:<uid>` broadcasts on the shared Realtime socket. |

## Pay with iyzico

Read [the requirements for this channel](https://palbase.studio/docs/payments/iyzico) before opting in. Set `allowPayWithIyzico: true` on a Commerce payment sheet to show Pay with iyzico when available. The buyer chooses a method and confirms the displayed amounts separately.

For a custom screen call `pb.payments.iyzicoSession({ purpose: "commerce", channel: intent.channel_key })`. If available, offer `{ action: "link" }` to choose or change a method on iyzico. When the buyer chooses the single masked method, use `{ action: "reuse", sessionId: method.session_id }`. To disconnect it call `pb.payments.unlinkIyzicoSession(channel)`. Clear the screen on `pb.payments.onBuyerChange`.

Call this function only after explicit confirmation. Use the exact snapshot shown to the buyer and retain its key for retries.

```ts
import type { IntentView, IyzicoChoice, PalbaseClient } from "palbase/web";

async function payApproved(pb: PalbaseClient, reviewed: IntentView, choice: IyzicoChoice, key: string) {
  if (reviewed.currency !== "TRY") throw new Error("Choose a TRY payment");
  const intent = await pb.payments.confirm(reviewed.id, {
    idempotencyKey: key,
    iyzico: {
      ...choice,
      amount: reviewed.amount,
      walletAmount: reviewed.wallet_amount,
      cardAmount: reviewed.card_amount,
      currency: reviewed.currency,
    },
  });
  return pb.payments.present(intent);
}
```

## Drop-in UI components (`palbase/web/payments-ui`)

All components use clean Shadow-safe / scoped styling with `PaymentsAppearance` (`theme: "light" | "dark" | "auto"`, `primaryColor`, `surfaceColor`, `textColor`, `borderRadius`, `fontFamily`, `locale`) and return a `PaymentViewHandle` (`destroy()`, `setAppearance()`):

```ts
import { createClient } from "palbase/web";
import {
  mountPaymentSheet,
  mountSavedCardsView,
  openPaymentSheet,
  type PaymentsAppearance,
} from "palbase/web/payments-ui";
import { mountSpendQRView, mountWalletTopUpSheet } from "palbase/web/wallet-ui";

const pb = createClient({
  url: "https://k3xq81w4m.palbase.studio",
  publishableKey: "pb_k3xq81w4m_cZ8yX7wV6uT5",
});

const appearance: PaymentsAppearance = {
  theme: "auto",
  primaryColor: "#0f172a",
  borderRadius: "10px",
};

export function initPaymentsViews(opts: {
  checkoutEl: HTMLElement;
  topUpEl: HTMLElement;
  cardsEl: HTMLElement;
  qrEl: HTMLElement;
  intent: { id: string; client_secret?: string };
}) {
  const sheet = mountPaymentSheet(opts.checkoutEl, pb.payments, {
    intent: opts.intent,
    appearance,
    onSuccess: (intent) => {
      if (intent.status === "succeeded") console.log("Paid", intent.id);
    },
  });

  const topUp = mountWalletTopUpSheet(opts.topUpEl, pb, {
    walletKey: "try",
    currency: "TRY",
    presets: [10000, 25000, 50000, 100000],
    appearance,
    onSuccess: (settled) => console.log("Top-up succeeded:", settled.id),
  });

  const cards = mountSavedCardsView(opts.cardsEl, pb.payments, {
    appearance,
    allowAdd: true,
    onChanged: (list) => console.log("Saved cards:", list.length),
  });

  const qr = mountSpendQRView(opts.qrEl, pb.wallet, {
    walletKey: "try",
    ttlSeconds: 60,
    autoRefresh: true,
    appearance,
  });

  return () => {
    sheet.destroy();
    topUp.destroy();
    cards.destroy();
    qr.destroy();
  };
}

// Or open PaymentSheet as a modal overlay without a pre-existing container:
export function openCheckoutModal(intent: { id: string; client_secret?: string }) {
  return openPaymentSheet(pb.payments, { intent, appearance });
}
```

## Checkout state

Use a payment sheet with separate authorization and capture results. Register `onAuthorized` to show “Awaiting capture” for `requires_capture`. Only `onSuccess` with `succeeded` indicates a completed payment. If confirmation may have reached the provider, the sheet offers a status check before retry. To customize its label, set `checkStatusButton` with the other labels.

For a custom view, call `pb.payments.waitForIntent(intentId, { clientSecret, signal })`. A change of buyer stops the wait. Discard the old intent and any entered OTP. [Checkout recovery](https://palbase.studio/docs/payments/checkout) explains why each notification triggers a new authorized read.

## Canonical decline messages

Map any `intent.decline_code` into a concise, customer-safe English string using `declineMessage()`:

```ts
import { declineMessage } from "palbase/web";

export function formatFailure(code: string | undefined): string {
  return declineMessage(code);
}
```

## Related

- [Checkout & PaymentSheet](https://palbase.studio/docs/payments/checkout)
- [Wallets & QR Spend Tokens](https://palbase.studio/docs/wallet/overview)
- [Web SDK Overview](https://palbase.studio/docs/web/overview)
