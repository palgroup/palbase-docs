> The full documentation index: https://palbase.studio/llms.txt

# Refunds & Disputes

Palbase supports full and partial refunds either back to the **original payment method** or **instantly to the customer's closed-loop wallet**, plus double-entry wallet accounting for the disputes Stripe tells Palbase of.

## Issuing refunds

Every call to `POST /payments/refunds` requires an `Idempotency-Key` header so network retries never double-refund a payment. Leave `amount` out to refund all that is still refundable, or send a smaller minor-unit amount, with its `currency`, for a partial refund. `amount: 0` used to mean the same; it still does until the contract's next major version, and every such call is answered with the header `Palbase-Deprecated: amount-zero` — leave the field out instead. `null` and amounts below zero are refused (400 `invalid_amount`), and a `currency` other than the payment's is refused (422 `currency_mismatch`) with nothing given back. A payment taken at once gives back, with its price, the tax its provider added on top of it (a web subscription's first payment, a checkout whose tax is exclusive): the card's share and that tax, and a wallet's share to the wallet. Nothing else the card was charged above its share is the payment's — an installment's interest stays with the provider — and a payment captured by hand gives back what was captured.

### Money a closed payment receives goes back by itself

A provider can still take money on a payment after it was closed: iyzico's payment form cannot be closed from its API, so a buyer who kept it open can pay a payment that was canceled or expired; two pages of one payment can be paid at the same moment. Money that does not match its payment (another currency, less than its card's share) is given back the same way, and the payment stays payable. Palbase does not make the payment paid by such money, nor count it as the payment's. It closes the attempt that took it, gives the money back (a hold is voided, a charge refunded in full; a subscription the money began is ended) and tells you with `payments.payment.charge_returned` (`why`: `canceled`, `expired`, `paid_by_another`, `mismatch`, `balance_limit` — a top-up its wallet refused for good — or `customer_erased` — a top-up paid after its person was erased; a top-up given back for either of these two fails). The attempt lists it under `returned`. It is no refund of the payment's: `POST /payments/refunds` still refunds what the payment itself was paid. A provider out of reach is asked again until it takes it. One that refuses the channel's keys is asked again until they are mended, and told once meanwhile (`status: pending`). One that refuses for good, or a channel deleted since, is told with `status: failed`, and the money is yours to give back.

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

Refunds update `intent.refunded_amount` and emit `payments.refund.succeeded` — first `payments.refund.pending` for one the provider has not made yet ([a refund pending or failed at Stripe](#a-refund-pending-or-failed-at-stripe)). Inspect refund history at `GET /payments/refunds`.

### A payment refunded at Stripe

A refund made at Stripe outside Palbase — from its dashboard, or through its API with your own key — of any payment Palbase took through Stripe is read from Stripe when it tells of it (`charge.refunded`), written on the payment once, counted against what is left of it, and emitted as `payments.refund.succeeded` with `actor: "provider"`. That holds for a one-time payment, a card top-up (its wallet gives the money back, as a refund through Palbase takes it), an invoice's payment, and a subscription's payment — its first payment, a renewal, seats charged within a period ([a subscription's charges are payments](https://palbase.studio/docs/payments/subscriptions#a-subscriptions-charges-are-payments)). One that Palbase itself asked Stripe for is not written twice: a refund asked through Palbase — `POST /payments/refunds`, or a split's refund — carries Palbase's own key at Stripe (`metadata.palbase_refund`), and while its answer is not written yet, Stripe's word of the others waits and is read again once it is. One whose answer was lost and that Stripe made — you settled it `made: false` — is written under that key when Stripe tells of it, whole: the card's part Stripe made, and the wallet's share a refund of a payment a wallet paid part of was asked with (`metadata.palbase_wallet`). Asked again under its key, it is answered as written, and nothing is given twice. Only a payment that took money is followed: a hold canceled, or captured for less than it held, is no refund (Stripe lists none for it).

A marketplace sale's refund made at Stripe is its sellers' too: it is given back of the sale's splits in proportion to what was left of each, and each part as a refund through Palbase is — see [a sale refunded at Stripe](https://palbase.studio/docs/payments/marketplace#a-sale-refunded-at-stripe).

A refund past what is left of a payment — after one made at Stripe, say — is not asked of Stripe: it answers `409 refund_exceeds_remaining` with `refundable`, what can still be given back. One Stripe refuses as more than it holds of the charge reads Stripe's refunds of it first: when it finds one Palbase did not know — made at the dashboard, its word lost — it writes it and answers the same way; otherwise Stripe's own refusal is passed on. A refund made at iyzico's merchant panel is not read yet: refund iyzico payments through Palbase.

### A refund pending or failed at Stripe

Stripe makes some refunds pending and settles them later. Palbase writes such a refund `status: "pending"`, counts it given back — as Stripe counts it in what the charge gave back, so a refund past what is left is refused with it counted — and emits `payments.refund.pending`. `payments.refund.succeeded` is emitted once the refund is made: at its writing when Stripe made it at once, or when Stripe tells it settled (`was_pending: true`) — never both. Stripe tells each change of a refund with `charge.refund.updated`, which Palbase's endpoint at Stripe hears.

Stripe fails some refunds it made, minutes later — the card expired or was canceled (`failure_reason: "expired_or_canceled_card"`), a refund canceled at its dashboard before it was made — and the money is back in your Stripe balance: the buyer was given nothing. Palbase writes the refund `failed`, as if it was never made: the payment counts it no more and is refundable again; an invoice's refund is taken off the invoice; a card top-up's money its refund took out of the wallet is the wallet's again; the access a refund of a purchase or of a subscription's payment took is given back by In-App Purchases, unless another refund of that payment stands. `payments.refund.failed` is emitted once, with `failure_reason`, and with the payment's `payment_amount` and its `refunded_amount` by then. To give the money back again, ask a new refund under a new `Idempotency-Key`: the failed refund's key keeps it, and asked again it answers that refund as it is, `failed`. The same card often fails again — a refund to the customer's wallet (`destination: "wallet"`) is one way to give it. A marketplace sale's failed refund gives its seller their share back: see [a sale's refund that failed](https://palbase.studio/docs/payments/marketplace#a-sales-refund-that-failed). Commerce takes a failed refund off its order and owes the buyer its money as a return to complete: see [how money goes back](https://palbase.studio/docs/commerce/overview#how-money-goes-back).

## Disputes & wallet chargeback accounting

Palbase hears of a dispute from Stripe. When Stripe tells of one (`charge.dispute.*`), Palbase reads it again from Stripe, writes it under `GET /payments/disputes` (visible in Studio under **Payments › Disputes**) and emits `payments.dispute.opened` when it opens and `payments.dispute.closed` when it is won or lost. A dispute moved to review (`under_review`) emits nothing: read it from the list. A status told again is told once. A dispute's `status` is `opened` (any status of Stripe's other than these three), `under_review`, `won` or `lost`. A dispute of a subscription's renewal or of seats charged within a period is that charge's payment's, named by its `invoice_id`.

If the disputed payment was a wallet top-up, the wallet follows the dispute:

1. **Opened (`opened`, `under_review`)**: the wallet is not touched. The top-up's money stays spendable while the dispute is open.
2. **Lost (`lost`)**: Palbase posts one `chargeback_debit` of the dispute's amount. Money in the wallet whose time has ended is let go first; the wallet's money is taken; what it cannot cover becomes `debt`, the wallet is set `frozen: true` (its spends, holds and transfers are refused, top-ups still land) and `wallet.balance_changed` is told with `kind: "chargeback_debit"`, the balance after and `frozen: true`.
3. **Won after it was lost (`won`)**: Palbase gives back exactly what the loss took, once, as a `chargeback_reversal`. Like any money in, it pays the wallet's `debt` first; once the debt is zero the wallet is unfrozen.
4. **Won with nothing taken (`won`)**: a dispute won before it was ever lost moves nothing.

A status told twice, or by two deliveries at once, changes the wallet once: each effect is keyed by its dispute. While the wallet is busy, Stripe is answered `503` and tells it again. A dispute of a charge Palbase gave back as no money of its payment's ([money a closed payment receives](#money-a-closed-payment-receives-goes-back-by-itself)) is written and told with `returned_charge: true`, and takes nothing from the wallet.

Submit evidence in your Stripe dashboard before `evidence_due_at`.

### iyzico chargebacks are not told to Palbase

iyzico tells Palbase of no chargeback: its webhooks carry none, and Palbase has no route that writes one, so `GET /payments/disputes` lists none of iyzico's. When a cardholder disputes an iyzico payment, iyzico contacts you itself and you answer it by [iyzico's chargeback procedure](https://www.iyzico.com/assets/uploads/pdf/iyzico-ters-ibraz-chargeback-proseduru.pdf). Palbase takes nothing from the wallet of an iyzico top-up so disputed: when iyzico tells you of one, stop that wallet yourself with `PUT /wallet/customers/{customer_id}/{wallet_key}/freeze` and `{"frozen": true}` (its spends, holds and transfers are refused); `{"frozen": false}` lifts it. A wallet frozen by hand that also carries chargeback `debt` is unfrozen when money in pays that debt to zero.

## Related

- [Wallets & QR Spend Tokens](https://palbase.studio/docs/payments/wallet-qr)
- [Ledger, Drift & Audit Export](https://palbase.studio/docs/payments/audit)
- [Server & Backend SDK](https://palbase.studio/docs/payments/server-sdk)
