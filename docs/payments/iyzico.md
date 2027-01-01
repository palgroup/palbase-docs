> The full documentation index: https://palbase.studio/llms.txt

# iyzico

Connect **iyzico** (Sandbox or Live) to accept Turkish cards with 3D Secure support, BIN-based installment tables, recurring subscriptions, same-day cancellations, partial refunds, and signed webhook verification.

> **Note:** Payments takes no new environments: one with no account in Payments yet connects it to [PalPay](https://palbase.studio/docs/palpay/overview#connect-your-own-account).

## Connecting iyzico

- **In Studio**: Open **Payments › Channels**, click **Connect iyzico / Key**, choose **iyzico**, set your channel key (e.g. `iyzico_tr`), enter your iyzico API Key and Secret Key, and toggle Sandbox/Live mode.
- **In the CLI**:

```sh
# Interactive browser handoff form (keys never leave your browser -> environment)
palbase payments:iyzico:connect --channel iyzico_tr

# Non-interactive CI / script connect via stdin JSON
printf '{"key":"iyzico_tr","api_key":"sandbox-...","secret_key":"sandbox-...","livemode":false,"set_default":true}' \
  | palbase payments:iyzico:connect --stdin
```

Check the channel's credentials with a BIN lookup.

```sh
palbase payments:channels:check iyzico_tr
```

### Check Pay with iyzico in a sandbox

To check the merchant's third-party application from the payment server, select an active iyzico **sandbox** channel and run the following command as a project administrator.

```sh
palbase payments:channels:check iyzico_tr --iyzico-pwi-sandbox
```

The server asks iyzico for a hosted page for a sample item worth TRY 1.00. It discards the URL and token. No buyer signs in, no money moves and the channel's health and permissions stay unchanged.

| Result with `--json` | Next step |
| --- | --- |
| `page_created` | iyzico returned a valid page. Confirm the permitted uses with iyzico and complete the [buyer flow](#pay-with-iyzico-for-a-returning-buyer) in the sandbox. |
| `third_party_not_found` | iyzico returned `133910`. Ask the account manager to verify the merchant's sandbox application and the server IP allowlist. |
| `refused` | iyzico declined the request for another reason. Review the channel setup with iyzico. |

An unreadable reply or timeout returns `502 iyzico_probe_inconclusive`. Check again later. A live channel cannot run this test.

## Turkish installments (BIN lookup)

When routing to an iyzico channel, query installment counts and monthly totals from the card's first 6–8 digits (BIN) via `POST /payments/installments`:

```ts
import { createClient } from "palbase/web";

const pb = createClient({
  url: "https://k3xq81w4m.palbase.studio",
  publishableKey: "pb_k3xq81w4m_cZ8yX7wV6uT5",
});

const table = await pb.payments.installments({
  amount: 30000, // 300.00 TRY in kurus
  currency: "TRY",
  bin: "552879",
});

for (const opt of table.options) {
  console.log(opt.count, opt.total_amount, opt.installment_amount);
}
```

Pass the customer's chosen installment count when confirming the intent:

```ts
import { createClient } from "palbase/web";

const pb = createClient({
  url: "https://k3xq81w4m.palbase.studio",
  publishableKey: "pb_k3xq81w4m_cZ8yX7wV6uT5",
});

async function payWithInstallments(intentId: string, clientSecret: string) {
  const confirmed = await pb.payments.confirm(intentId, {
    clientSecret,
    installments: { count: 3 },
  });
  return pb.payments.present(confirmed);
}

void payWithInstallments;
```

`openPaymentSheet()` from `palbase/web/payments-ui` automatically fetches capabilities and displays the installment picker whenever the active channel supports installments.

## Buyer profile & fallback defaults

iyzico risk rules require buyer contact and billing address metadata (`name`, `surname`, `email`, `tax_id`, and `billing_address` with `line1`, `city`, `country`, and optional `line2`, `state`, `postal_code`, `contact_name`). Palbase lets customers save their profile once (`GET /payments/me/profile`, `PUT /payments/me/profile` via `pb.payments.profile`) and lets you configure safe fallback defaults in Studio (**Payments › Routing & Settings**) when a buyer omits optional fields.

## 3D Secure & authoritative webhook verification

- **Checkout Form.** iyzico controls the hosted page. A card payment can finish without a visible bank challenge, even when `three_ds_threshold` is zero. If your store requires 3D Secure for every payment, confirm the account configuration with iyzico and test it before launch.
- **Pay with iyzico.** When a buyer reuses a card, Palbase compares the card portion of the payment with `three_ds_threshold` in minor units. It requests 3DS at or above that threshold and for every debit card. A value of zero requests it for every reused card. Always follow `next_action` because the bank may still require a challenge below the threshold.
- **Callback & webhooks**: iyzico posts 3DS results to `POST /payments/callback/{provider}/{attempt_id}` and async lifecycle notifications to `POST /payments/webhooks/iyzico`.
- **Signature & Retrieve**: Palbase verifies the webhook HMAC signature when present and always performs an authoritative Retrieve call against iyzico before marking any PaymentIntent or refund as succeeded.

## No saved cards

An iyzico channel keeps no card for your project. A card a buyer saves on iyzico's payment page goes to the buyer's own iyzico wallet, and iyzico hands the merchant no card token for it; a merchant can keep a card only by sending its number through its own server, which Palbase never sees. So on an iyzico channel:

- `GET /payments/capabilities` reports `saved_cards: false`, and the web PaymentSheet (`palbase/web/payments-ui`) shows no "save card" checkbox.
- Adding a card (`POST /payments/me/methods`, `POST /payments/customers/{customer_id}/methods`) answers `422 setup_only_unsupported` before iyzico is asked anything: nothing is opened and nothing is charged.
- A payment confirmed with `save_method: true` goes through as any other, and its `method_save` reads `unsupported`.
- No card is charged with its holder away: a confirm with `off_session: true` answers `422 off_session_unsupported`.

A buyer's Masterpass cards are the buyer's own wallet's, not the project's: on a channel with Masterpass connected they are linked and listed, and each payment with one takes the buyer's one-time code.

To keep a customer's or a company's cards and charge them later, route those payments to a [Stripe](https://palbase.studio/docs/payments/stripe) channel.

## Pay with iyzico for a returning buyer

This option starts disabled. Before offering it, obtain [iyzico approval for tokenized wallet payments](https://docs.iyzico.com/odeme-metotlari/tokenize-cuzdan-odemesi/tokenization-entegrasyonu) for the merchant, environment, server addresses and intended use. Confirm Commerce and wallet funding separately. Check `iyzico_pwi_commerce` and `iyzico_pwi_top_up` on the channel's capabilities. Treat an absent flag as false. Reconnecting a channel requires a new approval. Keep ordinary Checkout Form available.

1. Ask the signed-in buyer for a choice on every purchase. Use `GET /payments/me/iyzico-session` with `purpose=commerce` and the intent's `channel`. For a wallet top-up, use `purpose=top_up` and let the server route the payment. Offer Pay with iyzico only when `available` is true. Guests are ineligible. A link requires the buyer's verified email to match the iyzico member.
2. Show the single `method` separately from saved cards. It may be the iyzico balance, a masked card or null. Keep the selection empty until the buyer chooses. The buyer can choose a different method on iyzico even when a link exists.
3. Display the total, the store wallet contribution and the remainder, all in TRY. For a 25.01 TRY order using 15 TRY of store credit, send `amount: 2501`, `wallet_amount: 1500`, `card_amount: 1001` and `currency: "TRY"` in `iyzico_pwi`. Palbase compares all four values with the existing payment. Include a zero wallet share when appropriate. Use a positive remainder and a single installment.
4. On explicit approval call `POST /payments/intents/{intent_id}/confirm` with a unique `Idempotency-Key`. For the first purchase or to change methods, use `action: "link"` without a session ID. This replaces the previous link and sends the buyer to iyzico. For a repeat purchase, use `action: "reuse"` with the displayed method's opaque `session_id`. Never collect card details or provider credentials in your app.
5. Follow the intent's `next_action`. A bank can still require 3DS. Check the authoritative intent after a return or interrupted redirect. Palbase waits for the signed amount and [iyzico’s explicit risk approval](https://docs.iyzico.com/odeme-metotlari/tokenize-cuzdan-odemesi/tokenization-entegrasyonu/odeme-ve-session-sorgulama). Hand over the goods only when the payment is `succeeded` and the order is `paid`. If the answer is lost, repeat the same request with its original key. A pending result can still settle. Never start another collection while it is pending.

On `iyzico_session_ended` clear the previous choice and offer a fresh hosted payment. On `iyzico_amount_changed` read the current totals and ask again.

To unlink, call `DELETE /payments/me/iyzico-session` with `channel`. Clear the selected method immediately. Palbase discards pending links and [revokes active sessions at iyzico](https://docs.iyzico.com/odeme-metotlari/tokenize-cuzdan-odemesi/tokenization-entegrasyonu/session-sonlandirma). On `503 iyzico_unlink_pending`, retry unlinking the same channel. The method stays disabled while revocation is pending. Changing a linked method also waits for revocation. The buyer's cards and payments already submitted remain intact.

See the [Web](https://palbase.studio/docs/payments/web-sdk), [iOS](https://palbase.studio/docs/payments/ios-sdk), [Android](https://palbase.studio/docs/payments/android-sdk) and [server](https://palbase.studio/docs/payments/server-sdk) SDKs and [wallet funding](https://palbase.studio/docs/wallet/overview).

## No invoices

iyzico has no invoices of its own: an invoice for a payer ([Payers & Invoices](https://palbase.studio/docs/payments/invoices)) asked of an iyzico channel answers `422 invoices_not_supported`, and `GET /payments/channels` reports `capabilities.invoices: false` for it. In Türkiye an invoice is the merchant's own document (e-Fatura or e-Arşiv, through its integrator); Palbase makes invoices on Stripe channels alone.

## Subscriptions

A recurring subscription on iyzico needs iyzico's subscription add-on on the merchant account: iyzico turns it on at the merchant's asking. On an account without it a subscription's checkout (`POST /billing/checkout`) answers `422 subscriptions_not_enabled`, opens nothing and charges nothing. (It was once sold as an ordinary payment there: charged once, and never renewed.)

An iyzico subscription is of one: iyzico's plans have no quantity. A `quantity` above one, at checkout or in `POST /billing/customers/{customer_id}/subscriptions/{subscription_id}/quantity`, answers `422 quantity_not_supported`; the channel's capabilities say `subscription_quantity: false`. Sell [seats](https://palbase.studio/docs/billing/subscriptions#seats) on a Stripe channel.

## Same-day cancel vs refund

iyzico distinguishes same-day void (`cancel`) from post-settlement `refund`. When you call `POST /payments/refunds` with `destination: "original"`, Palbase automatically selects the appropriate provider operation (`cancel` vs `refund`) and records `provider_op` on the refund record. For instant customer retention, pass `destination: "wallet"` to credit the customer's TRY wallet immediately.

## Related

- [Channels & Routing](https://palbase.studio/docs/payments/channels)
- [Checkout & PaymentSheet](https://palbase.studio/docs/payments/checkout)
