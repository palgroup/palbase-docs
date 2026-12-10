> The full documentation index: https://palbase.studio/llms.txt

# Commerce Overview

Palbase **Commerce** is the unified catalog, inventory, cart, single-transaction checkout, multi-seller marketplace, split order management (OMS), returns (RMA), invoicing, and seller settlement module. It pairs directly with [Marketplace Payments](https://palbase.studio/docs/payments/marketplace) for split card escrow and [Promotions](https://palbase.studio/docs/commerce/promotions) for discount evaluation.

## Commerce vs In-App Purchases

| Module | What it owns | SDK surface |
|---|---|---|
| **Commerce** (`/commerce/*`) | First-party D2C stores, multi-seller marketplaces (shared canonical catalog, per-seller listings, Buy Box ranking), physical & digital fulfillment, FBM/FBA inventory, guest and customer carts, blocking checkout hooks, split seller orders, RMA returns, VUK/TTK invoices, and seller settlements. | `pb.commerce`, `pb.commerce.seller(storeId)`, `createServer().commerce`, `Palbase.commerce`, `Commerce` |
| **Promotions** (`/promotions/*`) | Standalone and cart-integrated discount rules, coupon codes, stackable priority groups, budget caps, per-customer usage limits, and exact penny-level allocation across lines with zero rounding drift. | `createServer().commerce`, `Promotions` |
| **In-App Purchases** (`/iap/*`) | App Store StoreKit 2, Google Play Billing, unified digital subscription catalog, paywalls, placements, store offers, and cross-platform entitlements. | `pb.billing`, `createServer().billing`, `Palbase.billing` |

For hybrid brands that sell a digital course or membership on the web storefront and unlock mobile app access, set `grants_entitlement_key` on a digital variant — when checkout succeeds, `commerce` grants the matching entitlement in [In-App Purchases](https://palbase.studio/docs/iap/entitlements) automatically.

## Storefront & Seller Portal (`palbase/web`)

```ts
import { createClient } from "palbase/web";

const pb = createClient({
  url: "https://k3xq81w4m.palbase.studio",
  publishableKey: "pb_k3xq81w4m_cZ8yX7wV6uT5",
});

// Browse products, create a cart, apply a promo code, and check out.
const catalog = await pb.commerce.listProducts({ q: "sneaker" });
const cart = await pb.commerce.createCart({ currency: "TRY" });
if (cart.id) {
  await pb.commerce.addItem(cart.id, { listing_id: "lst_123", quantity: 1 });
  await pb.commerce.applyPromoCode(cart.id, "WELCOME10");
  const checkout = await pb.commerce.checkout(cart.id, {});
  console.log(catalog.products.length, checkout.order_id, checkout.checkout?.id);
}
```

Signed-in sellers open a session-pinned portal handle with `pb.commerce.seller(storeId)`. If the user signs out or switches accounts mid-flight, requests fail fast with `SessionChangedError`.

## How an order is paid

A checkout's `payment_method` is `card` (the default) or `wallet`, paid through one of the project's payment channels, or one of the ways an order is made with nothing paid yet: `cod` (on delivery) and `bank_transfer`. A buyer picks one of those two only where the project sells that way — name them in the commerce settings' `offline_payment_methods` (`PUT /commerce/settings`); until then a buyer's checkout with one is refused (`403 payment_method_not_allowed`). `net_terms` is credit, and your server's to give: a checkout with the secret key takes it, and any of the others.

An order sent before it is paid — on delivery — is marked paid when the money is in (`POST /commerce/orders/{order_id}/mark-paid`): it is paid as any order is — its stock taken, its promotions used, its sellers' shares held, `commerce.order.paid` emitted — and stays where its shipping brought it. An order whose card payment is still open is paid by hand only once that payment is closed — Palbase closes it first, so the buyer cannot pay twice: one the buyer paid already answers `409 order_paid_by_payment` (the payment marks the order paid), and one that cannot be closed right now `409 order_payment_open` (ask again). A line your server prices (`custom_unit_amount`, with the secret key) keeps the quantity your server gave it.

## How money goes back

A return is of an order that was paid, and an order's returns and cancellations together give back no more than was paid for it. Completing a return (`POST /commerce/returns/{return_id}/complete`, or the store's own route) gives the buyer the money, and the return is `refunded` only once it is given:

- **A store with a payment account** — the order's payment split is refunded: to the card and the wallet as they paid, or to the buyer's wallet when the return's `refund_destination` is `wallet`. The seller gives back their share of it, and the platform's commission and the tax withheld go back in the same proportion: a return of half an order gives back half of each.
- **A store with none** (your own store) — the order's payment is refunded.
- **An order paid outside the platform** (`cod`, `bank_transfer`, `net_terms`) — the money goes back outside it, and whoever completes the return says so: `{"refunded_outside": true}`. Without it the answer is `409 refund_outside_required`. A card order whose payment never went through, marked paid by hand, is given back the same way. Store credit for such an order is your own money: your server completes the return with `refund_destination: "wallet"`; a store's member cannot.

When payments does not make the refund — nothing is left of the payment, say — the answer is `409` with payments' code, and the return stays as it was. A return asked to the buyer's wallet, in a project whose wallet is of money and may not be filled from a marketplace payment (`allow_marketplace_fiat_wallet`), is given back the way the order was paid, and its `refund_destination` says so. A return completed for a part of its line leaves the rest of the line its store's. Completing a return twice gives the money once; a second call while the first is at work answers `409 return_in_progress`.

A refund made at the payment provider outside Palbase — at Stripe's dashboard, or by its API directly — is written on the order by itself, as a return of money alone: `kind` `keep_item_refund`, `refunded`, `reason_code` `refunded_at_provider`, no line or unit named and the stock as it was. The store order and the order are given back in part, or whole once nothing is left of them, and `commerce.order.refunded` is emitted with the return's `return_id` and `source: "provider"`. Of a marketplace order it is written on the store order whose payment split it came off; of an order of several stores paid in one payment, it is shared among them by what is left of each. It counts as given back: a return or a refund past what is left is refused with what is left — `409 refund_exceeds_paid` from Commerce, or payments' `409 refund_exceeds_remaining` (past what is left of the payment) or `409 refund_exceeds_split` (of the store's split) — each with `refundable`, the amount in minor units that can still be given back; for a return refused for its `refund_shipping_amount`, what is left of the shipping.

A refund the payment provider has not made yet (`payments.refund.pending`) counts as given back meanwhile. One that fails at the provider after it was made — the buyer's card expired, say — gave the buyer nothing, and payments tells it (`payments.refund.failed`): the order and the store order no longer count it given back. A refund made at the provider outside Palbase, written as a return of money alone, is closed. The money of a return Commerce completed, or of a cancellation, is owed the buyer again: the return or the cancellation gives back that much less, and a return of money alone holds it — `kind` `keep_item_refund`, `approved`, `reason_code` `refund_failed`, its note naming the return it is of — which the store completes to give the money again, under its own key. What the return did of the goods stands: its units stay back on the shelf and counted returned, its entitlements taken; a cancellation's units stay canceled. Nothing is asked again by itself — the same card often fails again. A card closed or canceled takes no refund now: the provider gave the money back to the platform, and the project gives it the buyer another way (a bank transfer, say), then completes the return through its own route with `refunded_outside: true` — a store's route answers `403 refund_outside_forbidden`, and while a refund of it asked of the card before ended not known the answer is `409 refund_in_doubt`: complete it again without `refunded_outside`, and the card's answer settles it. Of a marketplace sale, the seller, the commission and the tax give their shares back as of a card's refund, and no refund is asked of the provider: the seller's share is taken first of what the failure held for them. `refund_failed` and `refunded_at_provider` are Commerce's own reasons: a return asked for under one answers `400 reason_code_reserved`. `commerce.order.refund_failed` is emitted once for each return or cancellation the refund was of, with `owed_return_id` (empty for a refund made at the provider), `amount` and the provider's `failure_reason`. Of a refund to a card and a wallet together whose card's share alone failed, the card's share alone is owed (`card_share_only`).

A store **turns a return down** with `POST /commerce/stores/{store_id}/returns/{return_id}/reject` and a `note` the buyer reads on the return (`rejection_note`); `commerce.return.rejected` is emitted. Who runs the marketplace has the last word: your server approves a return its store turned down (`POST /commerce/returns/{return_id}/approve`), and the buyer may ask for another. Not both for the same units: a return turned down is opened again only while its lines still have what it asks for — when the buyer has asked again for those units since, the approval answers `409 return_replaced`. A return that was refunded is not moved again; one turned down is moved by your server's approval alone; and one whose completion asked for its money is not turned down until payments says for certain that nothing was given (`409 return_state`): complete it. Payments answering `409 refund_in_progress`, `409 refund_pending` or `409 approval_pending` (an approval of the store's split cut short, not made whole yet), or not answering at all, is not that certainty: a refund its provider did not answer waits for your server to say what the provider did (`POST /payments/intents/{intent_id}/pending-refund`, see [Marketplace Payments](https://palbase.studio/docs/payments/marketplace)), and the return is completed after.

**Canceling** what was not sent yet (`POST /commerce/stores/{store_id}/orders/{store_order_id}/cancel`) gives back what the buyer paid for the canceled units as the cancellation is made — and the shipping, when nothing of the order is left — the same way a return does. `refund_amount` in the answer is what was given back; an order nobody paid for gives back 0. The canceled units go back in stock; units that are not there to sell — broken, or never found — are kept out of it with `restock: false`, for the request or for one of its `items`. An order canceled whole before it was paid is `canceled`: what it held is let go and its payment is closed, and money that comes all the same goes back by itself. One canceled in part is paid whole by its buyer, who is given the canceled units' price back when the payment goes through. When payments cannot say yet whether a refund was made, the units stay canceled and the cancellation waits for its money: the same request again settles it, or Palbase does, once; another cancellation of the order meanwhile answers `409 cancellation_in_progress`. Send an `Idempotency-Key`: under it a request is one cancellation however often it is sent, and under another key it is another. All of an order canceled again answers the cancellation that was made. An order whose payment is still being asked for is not canceled yet (`409 order_being_placed`: ask again). A cancellation gives back no more than its line has left after what its returns gave, and units of a line whose open return asks for the money they would give back wait for that return to be completed or turned down (`409 line_has_open_return`; `order_line_ids` names every line that waits); a line named that is no line of the store order is `404 order_line_not_found`, in a cancellation as in a return. An order given back whole is `refunded`, and a bundle is given back by its parts — in a return as in a cancellation, the line that names the bundle gives nothing more. A store order is read with its `cancellations`, where the money of each stands (`refund_state`) and how many times payments was asked for it. One that owes money for an order paid outside the platform (`outside`) is ended by whoever gave the money back there: `{"cancellation_id": "…", "refunded_outside": true}` to the same route, which cancels nothing. One payments refused to give back (`refused`, with its `refused_code`) is not asked again by itself: from your server, ask again with `{"cancellation_id": "…", "retry": true}`, or give the buyer the money yourself and say so with `refunded_outside: true`. Of a marketplace store, payments is then told it was given outside: nothing goes back through the platform, and the seller's share of the canceled units is taken back from what the seller is paid, or owed by the seller once paid — the refund is the seller's, whichever way the buyer got the money. When payments does not answer the word, Palbase tells it again by itself until it does; meanwhile asking again with `retry` answers `409 cancellation_in_progress`. `retry` answers 200 once payments gives the money, and payments' refusal (409) when it refuses again. A store's member can say neither (`403 refund_outside_forbidden`, `403 refund_retry_forbidden`): the project may have given the money outside meanwhile; a debt payments has not refused is `409 refund_not_refused`, one payments gave `409 refund_given`, and one being settled `409 cancellation_in_progress`; a `cancellation_id` of no cancellation of the store order is `404 cancellation_not_found`. A bundle is canceled and sent by its line, and its parts with it (`422 bundle_part` for a part named alone); an `Idempotency-Key` sent the same day with other units is `422 idempotency_key_reused`. A cancellation that gives money back emits `commerce.order.refunded` with its `cancellation_id`, and a line canceled whole loses the entitlement it granted. A shipment sends units a line still has to send (`422 invalid_fulfillment_quantity` otherwise), and keeps the units it sent. It moves on along its way — `pending`, `label_created`, `ready_for_pickup`, `shipped`, `in_transit`, `out_for_delivery`, `delivered` — to any state further on; one that `failed` or was `returned_to_sender` is delivered at last, sent on, or canceled, and `delivered` and `canceled` are where it ends (`409 invalid_fulfillment_transition`). A shipment not delivered may be canceled: its units are the order's again, to send or to cancel with their money — but not units a return asks back (`409 fulfillment_units_returned`). A store order canceled whole after it was paid sends nothing: what its payment split holds is let go at once — given back whole, its lines are closed. One its buyer paid nothing of — your discount paid it — has its split closed instead, within minutes, and so has one canceled whole before its order was paid, once the payment comes all the same (one whose split payments names late, within the hour after it is named): what your discount paid its seller comes back to you, and the seller is owed nothing of it; one payments will not close — let go to its seller already — is left as it is. A store's share of an order is let go **7 days after the order is delivered** unless the store (`escrow_hold_days`) or the project (`default_escrow_hold_days`, Commerce settings) names other days, from 0 to 90 — a week is the common reserve after delivery, the window a buyer most often returns in.

## Blocking Extension Hooks (`palbase/server`)

Core Commerce stays vertical-agnostic: connect your own shipping, tax, checkout validation, or Buy Box ranking logic via Standard Webhooks signed blocking hooks (`shipping.calculate`, `tax.calculate`, `checkout.validate`, `buybox.rank`):

```ts
import { createCommerceHookHandler } from "palbase/server";

export const POST = createCommerceHookHandler<{ country: string }, { shipping_amount: number }>({
  secret: process.env.COMMERCE_HOOK_SECRET!,
  handle: ({ payload }) => ({
    shipping_amount: payload.country === "TR" ? 4900 : 19900,
  }),
});
```

## CLI Commands

Manage stores, catalog products, orders, returns, settlements, and blocking hooks directly from the CLI:

```bash
palbase commerce:settings:get
palbase commerce:stores
palbase commerce:products --q sneaker
palbase commerce:products:quick --file product.json
palbase commerce:orders --status paid
palbase commerce:store-orders
palbase commerce:returns
palbase commerce:settlements
palbase commerce:hooks
```

Example `product.json` for `commerce:products:quick`:

```json
{
  "title": "Runner Sneaker",
  "handle": "runner-sneaker",
  "kind": "physical",
  "price": 149900,
  "currency": "TRY",
  "stock": 50
}
```

See [Promotions](https://palbase.studio/docs/commerce/promotions) and [Marketplace Payments](https://palbase.studio/docs/payments/marketplace) for discount rules and split seller payouts.
