> The full documentation index: https://palbase.studio/llms.txt

# Channels & Routing

An environment can connect multiple payment channels simultaneously — for example `iyzico_tr` for Turkish Lira cards with installments and 3DS, and `stripe_global` for international USD/EUR payments — and route every PaymentIntent deterministically by currency, country, or payment kind.

> **Note:** Payments takes no new environments: one with no account in Payments yet connects it to [PalPay](https://palbase.studio/docs/palpay/overview#connect-your-own-account).

## Managing channels

Use Studio (**Payments › Channels**) or the CLI:

```sh
# List connected channels, status, capabilities, and default marker
palbase payments:channels

# Probe live provider credentials and verify permissions
palbase payments:channels:check iyzico_tr

# Make a channel the fallback default when no routing rule matches
palbase payments:channels:default stripe_global

# Disconnect a channel (existing transactions and ledger entries remain intact)
palbase payments:channels:disconnect iyzico_tr
```

Provider credentials are encrypted at rest inside the Payments module and never returned by any API. Only a non-secret `key_hint`, connection method (`app` or `key`), live capability matrix, and webhook URL are exposed via `GET /payments/channels`.

## Capabilities matrix

Each channel declares its live capabilities (`GET /payments/capabilities`), which `pb.payments.capabilities()` reads so your checkout UI adapts automatically without hardcoding provider names:

- `three_ds`: 3D Secure authentication support
- `installments`: BIN-based Turkish installment tables (`POST /payments/installments`)
- `saved_cards`: The provider keeps cards for your project (`GET /payments/me/methods`). `true` on Stripe, `false` on iyzico
- `subscriptions`: Native recurring billing: a catalog plan sold through [Billing's web checkout](https://palbase.studio/docs/billing/web) renews at the provider
- `subscription_quantity`: A subscription can be of several seats, and the count changed within a period ([Seats](https://palbase.studio/docs/billing/subscriptions#seats)). `true` on Stripe, `false` on iyzico
- `subscription_discount`: A subscription can begin at a percentage off, for its first charge or for some months: how a [Billing offer](https://palbase.studio/docs/billing/offers)'s discount is sold on the web. `true` on Stripe, `false` on iyzico, where a checkout with such an offer is refused (`422 discount_not_supported`) rather than sold at the full price.
- `manual_capture`: Separate authorization and capture (`POST /payments/intents/{intent_id}/capture`)
- `customer_portal`: Provider-hosted self-service billing portal (`POST /payments/me/portal`)
- `currencies`: Supported ISO 4217 currency codes

## Deterministic routing rules

When `POST /payments/intents` runs without an explicit `channel` override, Palbase evaluates your environment's routing rules (`GET /payments/routing-rules`, `PUT /payments/routing-rules`) in ascending `priority` order (lowest integer first). The first enabled rule whose non-null `currency`, `country`, and `payment_kind` match selects the channel; otherwise the default active channel is used. `payment_kind` is `payment`, `top_up` or `billing_web` (Billing's web checkout). A subscription's charges after its first (`subscription_charge`) are never routed: they are charged on their subscription's own channel.

```sh
# Inspect active routing rules
palbase payments:routing

# Replace routing rules from a JSON file
palbase payments:routing:put --file routing-rules.json
```

Example `routing-rules.json`:

```json
{
  "rules": [
    {
      "priority": 10,
      "currency": "TRY",
      "country": "TR",
      "payment_kind": null,
      "channel_key": "iyzico_tr",
      "enabled": true
    },
    {
      "priority": 20,
      "currency": "USD",
      "country": null,
      "payment_kind": "payment",
      "channel_key": "stripe_global",
      "enabled": true
    }
  ]
}
```

Every PaymentIntent records its `channel_key`, `provider`, and `routing_reason` so operators can trace exactly why a channel was selected in Studio (**Payments › Transactions**).

## Project settings, 3DS & velocity controls

Project-wide payment guardrails live at `GET /payments/settings` and `PUT /payments/settings` (Studio: **Payments › Routing & Settings**):

| Setting | Default | What it controls |
|---|---|---|
| `default_currency` | `USD` | Default ISO 4217 currency code. |
| `topup_min` / `topup_max` | `1000` / `500000` | Allowed wallet top-up bounds in minor units. |
| `max_payment_amount` | `1000000` | Ceiling on a single PaymentIntent in minor units. |
| `three_ds_threshold` | `0` | Card amount in minor units at which Palbase starts requesting 3D Secure. Set `0` to request it for every supported card payment. [iyzico Checkout Form](https://palbase.studio/docs/payments/iyzico#3d-secure--authoritative-webhook-verification) controls its own challenge flow. |
| `velocity_max_failures` / `velocity_window_seconds` | `5` / `300` | Sliding failure rate limit per IP/customer before card attempts are throttled. A confirmation your server makes with the secret key for a buyer there with it counts against the `buyer.ip` it names, not against your server's own address — an IPv6 address by its /64, as Palbase counts a buyer's own client; a `buyer.ip` the buyer's own client sends is not used. `buyer.ip` is one address, not a forwarded chain (`400 invalid_buyer_ip`). A Masterpass code your server sends counts against the `buyer.ip` it names in it, and a wallet top-up is limited and counted as a confirmation is. |
| `allow_client_payments` | `false` | Opt-in switch. Keep `false` so only servers with the secret key can create PaymentIntents. |
| `cancel_on_delete` | `true` | The one setting for what becomes of a deleted user at the providers. On: when a user is deleted in Auth, their subscriptions stop renewing at the provider (at the period's end) and their saved cards are taken off the provider's vault; subscriptions sold through [Billing](https://palbase.studio/docs/billing/customers) on the web are among them, and what was bought or saved under a guest's name later merged into the user. A guest Billing merged into a user, deleted on its own, is the user's: a web subscription Billing sold it stays, with the cards and provider record it renews on, until the user is deleted; the guest's own subscriptions go as any deleted user's do. Off: both stay at the provider, while the user's records here are erased all the same: what stayed is managed only from the provider's own dashboard, and the [`payments.customer.left_at_provider`](https://palbase.studio/docs/payments/server-sdk#webhook-events) event tells you what it is, channel by channel, with the provider's ids. Either way the profile written on the provider's customer record is taken off it. Where the provider refuses the channel's keys nothing can be taken off there: the user is erased all the same, and what stays is told the same way. |

## Related

- [Stripe](https://palbase.studio/docs/payments/stripe) · [iyzico](https://palbase.studio/docs/payments/iyzico)
- [Checkout & PaymentSheet](https://palbase.studio/docs/payments/checkout)
