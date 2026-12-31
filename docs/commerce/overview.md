> The full documentation index: https://palbase.studio/llms.txt

# Commerce Overview

Palbase **Commerce** is the unified catalog, inventory, cart, single-transaction checkout, multi-seller marketplace, split order management (OMS), returns (RMA), invoicing, and seller settlement module. It pairs directly with [Marketplace Payments](https://palbase.studio/docs/payments/marketplace) for split card escrow and [Promotions](https://palbase.studio/docs/commerce/promotions) for discount evaluation.

## Commerce vs Billing

| Module | What it owns | SDK surface |
|---|---|---|
| **Commerce** (`/commerce/*`) | First-party D2C stores, multi-seller marketplaces (shared canonical catalog, per-seller listings, Buy Box ranking), physical & digital fulfillment, FBM/FBA inventory, guest and customer carts, blocking checkout hooks, split seller orders, RMA returns, VUK/TTK invoices, and seller settlements. | `pb.commerce`, `pb.commerce.seller(storeId)`, `createServer().commerce`, `Palbase.commerce`, `Commerce` |
| **Promotions** (`/promotions/*`) | Standalone and cart-integrated discount rules, coupon codes, stackable priority groups, budget caps, per-customer usage limits, and exact penny-level allocation across lines with zero rounding drift. | `createServer().commerce`, `Promotions` |
| **Billing** (`/billing/*`) | App Store StoreKit 2, Google Play Billing, unified digital subscription catalog, paywalls, placements, store offers, and cross-platform entitlements. | `pb.billing`, `createServer().billing`, `Palbase.billing` |

For hybrid brands that sell a digital course or membership on the web storefront and unlock mobile app access, set `grants_entitlement_key` on a digital variant — when checkout succeeds, `commerce` grants the matching entitlement in [Billing](https://palbase.studio/docs/billing/entitlements) automatically.

Only the project sells access: a variant that sets `grants_entitlement_key`, and a bundle that holds one, are created and listed with your secret key or in Studio. A store's owner or manager who tries gets `403 entitlement_not_allowed`. If you set the key on a variant stores already list, every one of them sells the access at its own price.

## Storefront & Seller Portal (`palbase/web`)

```ts
import { createClient } from "palbase/web";

const pb = createClient({
  url: "https://k3xq81w4m.palbase.studio",
  publishableKey: "pb_k3xq81w4m_cZ8yX7wV6uT5",
});

// Display the server quote before the buyer agrees to pay.
const catalog = await pb.commerce.listProducts({ q: "sneaker" });
const cart = await pb.commerce.createCart({ currency: "TRY" });
if (cart.id) {
  await pb.commerce.addItem(cart.id, { listing_id: "lst_123", quantity: 1 });
  await pb.commerce.applyPromoCode(cart.id, "WELCOME10");
  const quote = await pb.commerce.getCart(cart.id);
  console.log(catalog.products.length, quote.total_amount, quote.currency);
}
```

Signed-in sellers open a session-pinned portal handle with `pb.commerce.seller(storeId)`. If the user signs out or switches accounts mid-flight, requests fail fast with `SessionChangedError`.

## Import a physical catalog and scan a barcode

Keep the spreadsheet layout in the application. For a new workbook, start with this header and example row. Format `gtin` and `seller_sku` as **text** before entering codes. Spreadsheet prices are in major units.

```csv
gtin,seller_sku,title,price,currency,stock,inventory_policy,image_url,category,unit,branch,tax_category
0012345678905,F-001,Apples,42.50,TRY,8,track_deny,https://example.org/fruit.jpg,Fruit,each,Central,food
```

Map any incoming column names to these fields. Check the branch with the operator, choose the authorized store, and group by store and currency. Convert prices once using the currency's minor unit. For example, TRY 42.50 becomes `4250`. Send normalized JSON to `POST /commerce/stores/{store_id}/products/import` as a signed-in manager or owner. A server using a project secret can instead send the same body with a top-level `store_id` to `POST /commerce/products/import`. Keep the secret on the server.

```json
{
  "currency": "TRY",
  "items": [
    {
      "gtin": "0012345678905",
      "seller_sku": "F-001",
      "title": "Apples",
      "price": 4250,
      "stock": 8,
      "inventory_policy": "track_deny",
      "image_url": "https://example.org/fruit.jpg",
      "category": "Fruit",
      "tax_category": "food",
      "unit": "each"
    }
  ]
}
```

- Send 1–1,000 items per request, up to 1 MiB. Use `gtin`, `title` and `price` on every row. GTINs have 8, 12, 13 or 14 digits including the check digit. Keep source row numbers in the application. Omit missing optional fields. Malformed bodies, unknown fields, duplicate JSON keys and incorrect types fail the request.
- Each `results[].row` is a one-based index in `items`. Check every outcome even on HTTP 200. Rows can be `created`, `updated`, `unchanged`, `duplicate` (see `duplicate_of`), or `error` (see `error`). A conflicting GTIN or SKU rejects the conflicting rows. Other valid rows are applied together. Re-importing an unchanged row preserves its listing ID, price history and stock movements.
- The key is the store and GTIN. This operation handles single-variant physical products owned by that store with one new-condition listing. Manage shared, archived, multi-variant and multi-offer products separately. A store's approval settings still apply. Category and unit are labels in product attributes.
- Stock is the absolute on-hand count at the default location. A missing count preserves existing inventory. A new item without stock defaults to `none`, with counted stock to `track_deny`. Explicit `track_continue` allows selling beyond the count and initializes a missing level at zero. Only supply this policy when the store agrees to overselling. Use durable public HTTPS URLs for images.
- A seller can read `GET /commerce/stores/{store_id}/listings?currency=TRY&limit=200`. A server can use `GET /commerce/listings?store_id={store_id}&currency=TRY&limit=200`. Pages contain the listing `id`, `barcode`, `seller_sku`, `title`, `unit_amount`, `stock`, `available_stock` and `image_url` when present. Pass `next_cursor` as `cursor` for subsequent pages. Counts on the listing cover all locations.

For a scan, send `GET /commerce/catalog/products?store_id={store_id}&barcode=0012345678905`. Pass the barcode as a string to `pb.commerce.listProducts({ store_id, barcode })` so leading zeros survive. SDKs can also pass the GTIN as `q`. A numeric `q` of GTIN length uses exact matching even if its check digit is wrong. There is no approximate fallback. Require one unambiguous match with a `buybox`. Show `title`, `primary_media.url` when available and `buybox.unit_amount` in the returned currency. Add `buybox.listing_id` to the cart. A sold-out item may have a price and no Buy Box. Do not substitute a different variant or use the product handle as the scan key.

To correct a barcode, a project server sends `PATCH /commerce/variants/{variant_id}` with `{"gtin":"96385074"}`. Send an empty string to clear it. Archiving a variant releases its barcode, and archiving a listing releases its seller SKU. Archiving a product releases both. A later reactivation can return 409 if another active record claims the identifiers. Import creates a distinct product with its own URL when an older product has been archived.

## A store counter

Use the project's server to configure `PUT /commerce/settings` with `{"in_store_pickup":true,"store_tax_country":"TR","tax_included_default":true}` for a project selling in Turkey at tax-inclusive prices. This is a project-wide setting. It removes shipping charges from new counter sales. Existing orders keep the handoff rules in force at checkout. A project that only pins `store_tax_country` keeps shipping.

Use `PUT /commerce/tax-rates` for each country and class with `country`, `tax_category`, `name` and `rate_bps`. Choose the rates for the shop, including an explicit zero where applicable. A product's default class is `standard`. Set `tax_category` during quick creation, import or `PATCH /commerce/products/{product_id}`. Omit it on subsequent imports to preserve the current class. When `tax_rate_missing` is true, supply the missing configuration or let a trusted tax hook price those lines. The counter cannot charge the buyer while a rate is unresolved.

For a custom client, subscribe to `commerce_catalog:<project-ref>:<store-id>` in Palbase Realtime. Read the cart when the subscription joins, when it rejoins and on `changed`. This read-only channel carries an empty notification. It includes no amounts or order details. Use the new `current_unit_amount` (also `unit_amount`), `total_amount` and `quote_hash` from Commerce. Show a new total before accepting it and send the accepted hash as `expected_quote_hash` at checkout. On `409 cart_changed`, reload and ask the buyer to confirm the revised cart.

The SDKs do this read for you. See [Swift](https://palbase.studio/docs/ios/realtime) for observable state and [Kotlin](https://palbase.studio/docs/android/realtime) for a Flow. On the web, keep an immutable snapshot for each accepted purchase. Bind the button to the snapshot shown on screen. A later update should only change the offer on display.

```ts
import type { Cart, PalbaseClient } from "palbase/web";

function followCart(pb: PalbaseClient, cartId: string, storeId: string, show: (cart: Cart) => void,
                    onError: (error: unknown) => void) {
  return pb.commerce.watchCart(cartId, storeId, show, { onError });
}

// Call once on explicit confirmation. Keep the returned function until the outcome is known.
function preparePurchase(pb: PalbaseClient, accepted: Cart) {
  const { id, quote_hash } = accepted;
  const idempotencyKey = crypto.randomUUID();
  const body = { payment_method: "card", wallet_amount: 0 };
  return () => pb.commerce.checkoutApproved({ id, quote_hash }, body, { idempotencyKey });
}
```

Call the function returned by `followCart` when leaving the screen. Disable payment while a request is in flight. If its response is lost, retry the same prepared purchase with the same identity, body, key and accepted quote. A confirmed price or payment selection change requires a new approval and key. For REST, request `GET /commerce/carts/{cart_id}?preview_checkout=true` before displaying the total. Send `Idempotency-Key` and `expected_quote_hash` at checkout. The server verifies the quote after taxes, shipping and checkout hooks.

An interrupted checkout can return `201` and `status: "creating"` on retry. The order now exists. Follow that order by ID, or use the order number and guest order token. Wait for the outcome before starting any other payment. If that order becomes `pending_payment`, repeat the original request with its original key to recover the payment details. When it becomes `canceled`, re-read the reopened cart and get a new approval.

After payment, read the buyer's order. For each store order with `pickup_required`, request `POST /commerce/pickup-codes/{store_order_id}` using the buyer session or the guest **order** token in `X-Commerce-Guest-Token`. Display `pickup_code` as a QR. Keep it out of logs and analytics. The code expires in five minutes and a fresh request invalidates the previous one.

A staff member with fulfillment rights in that store sends `POST /commerce/stores/{store_id}/orders/{store_order_id}/fulfillments` with `{"kind":"pickup","status":"delivered","pickup_code":"<scanned value>"}`. Omit `items` and `packages`. Only hand over the remaining units when the server confirms delivery. If the request times out, read the store order's `picked_up_at` and status before retrying. A partial cancellation invalidates the old code. A settled cancellation allows a new one for the remaining units. An order confirmation alone is insufficient proof of pickup.

## How an order is paid

A checkout's `payment_method` is `card` (the default) or `wallet`, paid through [PalPay](https://palbase.studio/docs/palpay/overview), or one of the ways an order is made with nothing paid yet: `cod` (on delivery) and `bank_transfer`. A buyer picks one of those two only where the project sells that way — name them in the commerce settings' `offline_payment_methods` (`PUT /commerce/settings`); until then a buyer's checkout with one is refused (`403 payment_method_not_allowed`). `net_terms` is credit, and your server's to give: a checkout with the secret key takes it, and any of the others.

To pay fully from a wallet, send `payment_method: "wallet"` and `wallet_key` on the signed-in customer's cart. An omitted `wallet_amount` selects the full total. A short wallet fails the purchase. To split the payment, send `payment_method: "card"`, the wallet key, and a positive `wallet_amount` in minor units. A card payment with `wallet_amount: 0` clears a previous selection for this checkout.

For physical goods provide `shipping_address` with `line1`, `city` and a two-letter `country` matching `shipping_country`. A card payment at iyzico also needs who pays: send `payment_contact` with the buyer's `name`, `surname`, `identity_number`, `email`, `phone`, `address`, `city` and `country`. Without it the checkout answers `422 payment_contact_required` and no order is placed. These details go to the payment alone and are not written on the order.

An order still to be paid answers `checkout.palpay`, the buyer's own payment session. Leave out `payment_channel` and `return_url`: PalPay picks the account and takes the buyer back itself.

```ts
import type { PalbaseClient } from "palbase/web";

type Placed = Awaited<ReturnType<PalbaseClient["commerce"]["checkoutApproved"]>>;

// Call from the buyer's tap. An order with nothing left to pay has no session.
async function pay(pb: PalbaseClient, placed: Placed) {
  const session = placed.checkout?.palpay;
  if (!session) return;
  const payment = await pb.palpay.payments.start(session);
  if (payment.next_action?.url) location.assign(payment.next_action.url);
}
```

Follow the payment with `pb.palpay.payments.observe(session)`, as with [any PalPay order](https://palbase.studio/docs/palpay/overview#observe-before-confirming). Keep the session private, including in logs and analytics.

Leaving the payment page leaves the result open. If the buyer explicitly cancels, call `pb.palpay.payments.cancel(session, revision)` with the revision they saw, and wait for the server's outcome. A declined card can be tried again on the same payment. An order can be canceled with its payment page still open: if the buyer pays on that page afterwards, PalPay gives the money back by itself. Once PalPay confirms cancellation or expiry, Commerce cancels the unpaid order, releases the reservations and reopens the cart. Read the cart again, show any changes and use the fresh `expected_quote_hash` and a new idempotency key. If the payment succeeded, show the paid order.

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
