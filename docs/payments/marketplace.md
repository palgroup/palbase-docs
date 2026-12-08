> The full documentation index: https://palbase.studio/llms.txt

# Marketplace Payments

Palbase **Payments** supports multi-seller marketplaces natively across **iyzico Pazaryeri** and **Stripe Connect**, backed by a channel-agnostic double-entry seller ledger, BDDK 6493 escrow safeguards, and automated reconciliation.

## Dual PSP Support

- **iyzico Pazaryeri**: Sub-merchant onboarding (`POST /payments/sub-merchants`), split basket items (`payment_splits`), escrow item approval/disapproval (`POST /payments/splits/{split_id}/approve`, `POST /payments/splits/{split_id}/disapprove`), per-line v1 refunds (`POST /payments/splits/{split_id}/refund`), Turkish e-commerce %1 withholding tax (`withholding_tax_amount`) and installment fee separation (`installment_fee_amount`), plus Merchant-Initiated Transaction (MIT) recurring billing.
- **Stripe Connect**: Express, Custom, and Standard connected account creation, onboarding links, Separate Charges & Transfers, automatic `TransferReversal` on split refunds, and signed Connect webhooks.

## BDDK 6493 Safeguards & Double-Entry Seller Ledger

- **No Unlicensed Fiat Float**: `allow_marketplace_fiat_wallet` defaults to `false` — marketplace split orders refuse closed-loop fiat wallet funding (`422`) unless explicitly enabled for a licensed entity.
- **Seller Accounts & Debt Offset**: Every seller gets a double-entry seller ledger account tracking escrow, pending payouts, commission, withholding tax, and negative balances from post-payout refunds/chargebacks. The books are kept by sale: a refund takes back the seller's share of that sale's own escrow and platform top-up. On iyzico, the seller's share of what iyzico does not give back itself — a refund to the buyer's wallet, or one you gave outside the platform — comes off the item before its seller is paid; an item iyzico will not lower (one that had a card refund) pays its seller whole, and that share is their debt. A seller's debt is collected of their next sales — the whole of what each pays them, until the debt is paid: the platform's top-up of the sale first, then what the provider is not to pay of it. On Stripe the transfer is made smaller by it, and none is made of a sale the debt takes whole. On iyzico the approval sets what the item pays before iyzico is told to pay it — what the books release of it, less what it collects, to a kuruş at least: lower, or back up for an item left lowered; an item that had a card refund, or one with a share iyzico pays all the same, is not set: it pays its seller what iyzico holds, and the debt is collected of the next sale. Sales of a seller approved at once collect their debt once; an approval cut short keeps its part of the debt from the others for an hour. What a sale collected is its split's `debt_collected_amount`, told with `payments.split.approved`; what of it was past the debt by then — another sale collected it meanwhile — is held for the seller. What the platform holds for a seller — a top-up released, a debt it set off given back, a collection past the debt — is on their account as `owed_balance`, and is set off against what they owe; what the provider paid them is theirs, and never set off. An iyzico split is not approved while a refund of its payment iyzico may have made is not known (`409 refund_pending`); a Stripe split's transfer is its own, and a refund after it takes back what it sent. What a split pays its seller is set by its approval alone: `PUT /payments/splits/{split_id}` answers `409 split_payout_from_books`.
- **Zero-Drift Audit**: `palbase payments:audit:drift` verifies balanced double-entry accounting across both customer wallets and seller split ledgers.

## Server Usage

```ts
import { createServer } from "palbase/server";

const pb = createServer({
  url: "https://k3xq81w4m.palbase.studio",
  secretKey: process.env.PALBASE_SECRET_KEY!,
});

const sellers = await pb.payments.listSubMerchants();
console.log(sellers.data.sub_merchants.length);
```

## Refunding a split

`POST /payments/splits/{split_id}/refund` gives a buyer back all or part of one seller's line. Send the `amount` and let Palbase work out the rest:

```json
{ "amount": 4000, "destination": "original", "reason": "return" }
```

- **Where it goes** — to the card first, as far as the card paid this split and was not given back, the rest to the wallet; `"destination": "wallet"` sends all of it to the buyer's wallet. `"destination": "outside"` is money you gave the buyer yourself — a card refund the provider refused for good: the provider is asked for nothing, the payment is not counted given back, and the seller's share is taken back all the same, held to what is left of the split.
- **Who gives it back** — the seller, your commission, the tax withheld and your own discount each give back the share of their whole that the split's refunds so far are of what the buyer paid. A split refunded in parts gives back exactly its own amounts: 4,000 of a 10,000 split with a 1,000 commission and 8,900 for the seller reverses 400 of the commission and takes 3,560 back from the seller. A sale its seller made at a loss — the deductions past what it paid, its `seller_deficit_amount`, written as their debt — gives that debt back with it the same way (`seller_deficit_reversed_amount` in the answer): given back whole, the seller owes nothing for it. A refund by name names it itself, in `seller_deficit_reversed_amount`: unnamed, none is given back, and never more than is left of it. A refund made before refunds gave a debt back gives back its share by its amount, sent either way; with the refunds after it, the debt is given back once, and never past its whole. Such a split holds nothing for its seller: one sent with a `psp_escrow_amount` or a `platform_topup_amount` too answers `400 split_deficit_with_holdings`.

A server that keeps its own books sends the amounts by name instead (`card_refund_amount`, `wallet_refund_amount`, `seller_clawback_amount`, `platform_fee_reversed_amount`, `withholding_tax_reversed_amount`, `subsidy_reversed_amount`); the two ways together answer `400 invalid_refund`. Sent by name, an iyzico item is not lowered: the seller's share of what iyzico does not give back is paid with the item, and is their debt. Either way a refund is held to what is left of the split and of its payment. Asked again under the same `Idempotency-Key` for the same amount, it answers the refund it wrote and the provider is not asked again; for another amount it answers `409 idempotency_key_reused`. A payment with splits is given back through them, not through `POST /payments/refunds`.

A split its buyer paid nothing of — your discount paid its seller's share (a top-up) and your commission — whose sale is canceled whole is closed with `POST /payments/splits/{split_id}/close`: the top-up and the commission come back to you, the seller is owed nothing of it, and the split is `refunded`. Commerce closes the split of such a store order by itself. A payment whose splits were not settled yet is settled first: the payment is read of its provider, and a close it cannot be read for answers 5xx — ask again: asked again, a close finishes what it began. A split its buyer paid is given back by a refund instead (`409 split_not_closable`); one let go to its seller is refused until you pull it back (`409 split_not_closable`); one of a payment that never went through holds nothing to close (`409 split_not_captured`).

Two refusals are worth knowing. `422 marketplace_fiat_wallet_forbidden`: `"destination": "wallet"` and the wallet is of money (`kind: fiat`) — a marketplace payment does not fill one unless you allow it (`allow_marketplace_fiat_wallet`), at payment and at refund alike. `409 refund_failed`: the provider did not make the refund, and nothing was written. A refund the provider refused is asked for again as a new request: Stripe keeps a key's first answer for a day, a refusal too, so the same request sent again once the cause is gone — your balance topped up — goes to Stripe under a key of its own.

And one answer that is no refusal: `502 provider_unavailable`. The provider did not answer the refund — in time, or so it could be read — and may have made it. Palbase does not ask a provider twice for the same money, so until it is known every refund of that payment answers `409 refund_pending`, with the `Idempotency-Key` of the one that waits. On Stripe, send that request again under its key within a day: Stripe answers a key it has seen with the refund it made. Otherwise look the refund up at the provider and say what it did:

```bash
curl -X POST "https://<ref>.palbase.studio/payments/intents/$INTENT_ID/pending-refund" \
  -H "apikey: $PALBASE_SECRET_KEY" -H "Content-Type: application/json" \
  -d '{"made": true}'
```

`made: true` and the same request, sent again under its key, writes the refund without asking the provider; `made: false` and the key is let go, the payment refunded as before. On Stripe the same request sent again still goes under its own key: had Stripe made the refund after all, it answers with that refund, and none is made twice. The same request is the return completed again, or the same cancellation made again, in Commerce — or, when the order has changed since and the cancellation cannot be made the same, the refund itself sent to payments under that key and for that amount (`POST /payments/splits/{split_id}/refund`, or `POST /payments/refunds` for a payment with no splits). The answer to the settling names the key. Commerce does not learn of a refund written straight at payments: the cancellation it was the money of was never written there, so its units stay uncanceled, and canceling them in Commerce later gives their money back a second time — payments holds a refund to what is left of the store's whole order, not of those units.

On Stripe, what a transfer already sent the seller is taken back with the refund — whatever its destination — up to what was sent; what is not taken back that way is their debt, shown on their account and collected of their next sales — of a sale whose transfer was made smaller for their debt, what it collected is owed again (the split keeps showing what its approval collected). A split refunded in part before it is approved is approved for what is left of it. A split pulled back (`/disapprove`) gives back what its approval collected: Stripe takes back what the transfer sent, an iyzico item lowered for it is put back to what the books release of it (`502 provider_unavailable` while iyzico does not answer: ask again; one iyzico will not put back is approved again, as it was, and the disapproval answers `409 item_not_restored`), and the debt is the seller's again. Approved again, it is another approval, and its transfer another: send each approval and disapproval its own `Idempotency-Key`, or none — one that was another approval or disapproval of the split answers `409 idempotency_key_reused` before the provider is asked. An approval its provider does not answer answers `503 provider_unavailable`; one cut short so, or after its provider was asked, is made whole by the next request of the split, of what was done of the split since — that request answers `409 approval_pending` while the provider does not answer: ask again. An answer that asks you to ask again (`409 approval_pending`, `409 refund_in_progress`, `409 refund_pending`) is not kept against its `Idempotency-Key`: ask again under the same key.

Commerce does this for you when a return is completed or a paid order is canceled.

### A sale refunded at Stripe

Stripe leaves a refund's transfers to the platform: a charge refunded at its dashboard, or through its API, takes nothing back from the sellers it paid — "it's up to your platform to reconcile any amount owed back to it by reducing subsequent transfer amounts or by reversing transfers", in Stripe's words. Palbase does that for you. When Stripe tells of such a refund (`charge.refunded`), it is given back of the sale's splits in proportion to what was left of each — as Stripe itself reverses a destination charge's transfer in proportion to a part refund — and each split's part as a refund of it through Palbase is, with the buyer's money given back already: its seller's share comes off what is held for them; of a split paid out, back from the transfer that paid them, and what Stripe does not reverse is their debt, collected of their next sales; your commission, the tax withheld and your discount give back their shares. Each part is told with `payments.split.refunded`, `actor: "provider"` and the refund's `provider_refund_id`, and Commerce writes it on the store's order as a refund of money with nothing returned. While its parts are written the sale is held, and the next asking of the payment finishes them first: a refund of it meanwhile is made after them, of what is left — `409 refund_pending` only while Stripe does not answer (ask again in a minute) — and `POST /payments/intents/{intent_id}/pending-refund` finishes them too, then answers `409 no_pending_refund`, or `409 provider_refund_in_progress` while Stripe does not answer: there is nothing to settle. A refund you asked through Palbase whose answer was lost, and that Stripe made, is written on its split under its own key when Stripe tells of it — whole: the card's part Stripe made and the wallet's share it was asked with, which it carries at Stripe beside its key (`metadata.palbase_wallet`) — and asked again under that key, it is answered as written. One whose key names another refund — asked again after Stripe's day, or a key used for another payment — is given back of the split it names as a refund made at Stripe. What a split can no longer take — given back whole since, or its card given back whole — and what is past what is left of the splits is written as the payment's own, told with `payments.refund.succeeded`, and booked as yours: one you asked through Palbase under the key you asked it under (`actor: "payments"`; asked again under that key it answers `409 idempotency_key_reused`, since it is no split's refund), any other under Stripe's name (`actor: "provider"`). The payment counts what Stripe gave back, and no seller or wallet is charged or given it twice. A part whose transfer reversal Stripe does not answer is written once it does, with the reversal found by its key — never as the seller's debt beside it.

A refund past what is left of a split answers `409 refund_exceeds_split`, and one past what is left of its payment `409 refund_exceeds_remaining`; both say what can still be given back (`refundable`).

### A sale's refund that failed

A split's refund Stripe has not made yet is written `pending` and given back of the split as one made — told with `payments.split.refunded` (`status: "pending"`) and `payments.refund.pending`, and with `payments.refund.succeeded` once Stripe makes it. One Stripe fails after it made it — the buyer's card expired, say — gave the buyer nothing, and is as if it was never made: the split and the payment are refundable again, your commission, the tax withheld and your discount are as they were before it, and the seller's share it took back is theirs again where it was — back in the escrow held for them; of their debt, the debt is gone. Stripe does not undo a transfer reversal: what the refund took back of a transfer that paid them is held for them by the platform, on their account's `owed_balance` (`seller_share_held` in `payments.refund.failed`). The split's next refund takes the seller's share of it from there first, and asks Stripe for no second reversal of the same money; a debt of theirs is set off against it. Of a refund to a card and a wallet together whose card's share alone failed, the wallet's share stands, and the failure is told of the card's share (`original_refund_id` names the refund it was of). Ask a refund given again under a new `Idempotency-Key`: a split's refund answers its `status` — `pending`, `succeeded`, or `failed`, asked again under its key once Stripe failed it.

## CLI Commands

```bash
palbase payments:sub-merchants
palbase payments:sub-merchants:upsert --file seller.json
palbase payments:splits
palbase payments:splits:approve <split-id>
palbase payments:splits:refund <split-id> --card 5000 --clawback 4500
palbase payments:seller-accounts <seller-ref>
palbase payments:reconcile
```

Example `seller.json` (`seller_ref` is required; provider-specific fields such as `iban`, `tax_number`, and `sub_merchant_type` depend on your payment channel):

```json
{
  "seller_ref": "seller_42",
  "name": "Acme Goods",
  "sub_merchant_type": "private_company",
  "email": "payouts@acmegoods.example",
  "gsm_number": "+905551112233",
  "tax_number": "1234567890",
  "tax_office": "Kadikoy",
  "iban": "TR330006100519786457841326",
  "country": "TR",
  "currency": "TRY"
}
```

See [Commerce Overview](https://palbase.studio/docs/commerce/overview) for how multi-seller carts and split store orders connect automatically to Marketplace Payments.
