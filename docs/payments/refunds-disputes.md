> The full documentation index: https://palbase.studio/llms.txt

# Refunds & Disputes

Palbase supports full and partial refunds either back to the **original payment method** or **instantly to the customer's closed-loop wallet**, plus automated double-entry chargeback protection when a provider dispute opens or closes.

## Issuing refunds

Every call to `POST /payments/refunds` requires an `Idempotency-Key` header so network retries never double-refund a payment. Pass `amount: 0` (or omit `amount`) to refund the full remaining refundable amount, or specify a smaller minor-unit amount for partial refunds. A payment taken at once gives back, with its price, the tax its provider added on top of it (a web subscription's first payment, a checkout whose tax is exclusive): the card's share and that tax, and a wallet's share to the wallet. Nothing else the card was charged above its share is the payment's — an installment's interest stays with the provider — and a payment captured by hand gives back what was captured.

### Money a closed payment receives goes back by itself

A provider can still take money on a payment after it was closed: iyzico's payment form cannot be closed from its API, so a buyer who kept it open can pay a payment that was canceled or expired; two pages of one payment can be paid at the same moment. Money that does not match its payment (another currency, less than its card's share) is given back the same way, and the payment stays payable. Palbase does not make the payment paid by such money, nor count it as the payment's. It closes the attempt that took it, gives the money back (a hold is voided, a charge refunded in full; a subscription the money began is ended) and tells you with `payments.payment.charge_returned` (`why`: `canceled`, `expired`, `paid_by_another` or `mismatch`). The attempt lists it under `returned`. It is no refund of the payment's: `POST /payments/refunds` still refunds what the payment itself was paid. A provider out of reach is asked again until it takes it. One that refuses the channel's keys is asked again until they are mended, and told once meanwhile (`status: pending`). One that refuses for good, or a channel deleted since, is told with `status: failed`, and the money is yours to give back.

### Original card vs instant wallet credit

- **`destination: "original"`** (default): Executes the provider refund (on iyzico, automatically picks same-day `cancel` vs post-settlement `refund`; on Stripe, creates a Stripe Refund).
- **`destination: "wallet"`**: Immediately credits the customer's closed-loop wallet (`wallet_key`) in a balanced double-entry `refund_to_wallet` ledger transaction — zero settlement lag and zero card-network refund wait.
  The provider never hears of a wallet refund: don't refund the same payment again in the provider's own dashboard, which would give the card back what the wallet already received. Refund what is left through this API, which counts both.

```ts
import { createServer } from "palbase/server";

const palbase = createServer({
  url: process.env.PALBASE_URL!,
  secretKey: process.env.PALBASE_SECRET_KEY!,
});

export async function issueInstantWalletRefund(intentId: string, refundRef: string, amountMinor: number) {
  const { data: refund } = await palbase.payments.createRefund({
    headers: { "Idempotency-Key": `refund:${refundRef}` },
    body: {
      intent_id: intentId,
      amount: amountMinor,
      destination: "wallet",
      wallet_key: "try",
      reason: "instant_store_credit",
    },
  });
  return refund;
}
```

Operators can issue both original-card and instant-wallet refunds directly from the transaction detail sheet in Studio (**Payments › Transactions**).

Settled refunds update `intent.refunded_amount` and emit `payments.refund.succeeded`. Inspect refund history at `GET /payments/refunds`.

### A subscription's payment refunded at Stripe

A refund made at Stripe's dashboard of a subscription's payment — its first payment, a renewal, seats charged within a period ([a subscription's charges are payments](https://palbase.studio/docs/payments/subscriptions#a-subscriptions-charges-are-payments)) — is read from Stripe when it tells of it (`charge.refunded`), written on the payment once, and emitted as `payments.refund.succeeded` with `actor: "provider"`. One that Palbase itself asked Stripe for is not written twice: while its answer is not written yet, Stripe's word of it waits and is taken again. A refund made at the dashboard of any other payment is not read yet: refund those with `POST /payments/refunds`.

## Disputes & automated wallet chargeback accounting

When Stripe or iyzico reports a chargeback or dispute via webhook, Palbase verifies the dispute with the provider, persists it under `GET /payments/disputes` (visible in Studio under **Payments › Disputes**), and emits `payments.dispute.opened`. A dispute of a subscription's renewal or of seats charged within a period is that charge's payment's, named by its `invoice_id`.

If the disputed PaymentIntent funded a closed-loop wallet top-up, Palbase automatically protects your balance sheet:

1. **Dispute opened (`needs_response` / `under_review`)**: Posts a balanced double-entry `chargeback_debit` against the customer's wallet. If the customer has already spent the funds, the uncovered portion becomes wallet `debt` and the wallet is automatically set to `frozen: true` so no further spending or transfers can occur.
2. **Dispute closed — Won (`won`)**: Emits `payments.dispute.closed`, posts a balanced `chargeback_reversal` ledger transaction, reduces `debt`, and unfreezes the wallet once debt reaches zero.
3. **Dispute closed — Lost (`lost`)**: Emits `payments.dispute.closed` and retains the `chargeback_debit` (and freeze if debt remains unpaid).

Submit evidence directly in your Stripe or iyzico merchant dashboard before `evidence_due_at`.

## Related

- [Wallets & QR Spend Tokens](https://palbase.studio/docs/payments/wallet-qr)
- [Ledger, Drift & Audit Export](https://palbase.studio/docs/payments/audit)
- [Server & Backend SDK](https://palbase.studio/docs/payments/server-sdk)
