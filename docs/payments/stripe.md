> The full documentation index: https://palbase.studio/llms.txt

# Stripe

Connect your environment's own Stripe account to accept international cards, 3D Secure payments, Apple Pay / Google Pay through Checkout, saved cards, recurring subscriptions, refunds, disputes, and the Stripe Customer Portal — as well as web checkouts for [Billing](https://palbase.studio/docs/billing/web).

> **Note:** Payments takes no new environments: one with no account in Payments yet connects it to [PalPay](https://palbase.studio/docs/palpay/overview#connect-your-own-account).

## Connecting Stripe

### Option 1: One-click Palbase Stripe App (recommended)

Install Palbase's Stripe App with OAuth — no API key is created or pasted manually.

- **In Studio**: Open **Payments › Channels**, click **Connect Stripe App**, choose where to install it — a **Sandbox**, an account's **Test mode**, or **Live** — and open the one-time install link. Choose the same place on Stripe's page: select the account, then at the end of the page click its mode next to its name and pick the sandbox (or test mode) the link was made for. A link for a sandbox does not connect test mode.
- **In the CLI**:

```sh
# Test mode (default)
palbase payments:stripe:install

# A sandbox
palbase payments:stripe:install --sandbox --channel stripe_sandbox

# Live mode (real payments)
palbase payments:stripe:install --live --channel stripe_global
```

Under the hood, Palbase calls `POST /payments/stripe/app/grants`, mints a single-use 30-minute link, and receives the connected account's events once Stripe completes OAuth.

While the App is in Stripe's review, a live install answers `409 stripe_app_in_review`: connect a live account with a restricted key (below). Sandboxes and test mode connect through the App meanwhile.

A Stripe account the App is already installed for in another Palbase project is refused. A member of that project is told which one — its name, its environment, the channel — and the command that disconnects it there (`palbase payments:channels:disconnect <channel> -P <ref>`); anyone else is told it belongs to a project they are not a member of, and that the account's owner can remove the Palbase app in the Stripe Dashboard (**Settings › Installed apps**).

The App asks for invoice write access, so that a channel it connects makes [invoices](https://palbase.studio/docs/payments/invoices): an account that installed an earlier version of the App accepts the new permission in its Stripe Dashboard (**Settings › Installed apps**, where Stripe asks it), and until then the channel answers an invoice with `409 invoice_permission_required`.

The App calls Stripe through Stripe Connect, which [Managed Payments](https://docs.stripe.com/payments/managed-payments) does not support: to sell Billing's web checkouts with `web_tax` managed ([Tax](https://palbase.studio/docs/billing/web#tax)), connect the account with a restricted key (Option 2). While `web_tax` is managed, an App channel is not made the default, a routing rule's or installed where web checkouts would go to it (`409 managed_payments_needs_key`); behind a rule that sends them to a key's channel, it may.

### Option 2: Restricted API key

Ask the environment for a single-use link, and make the key in Stripe as it says:

```sh
palbase payments:stripe:grant
```

Without `--channel`, the link connects the environment's Stripe channel — a live key connects over the test key of a channel going live — or, with none, a channel named `stripe`; with several, name one (`--channel stripe_global`, else `409 channel_key_required`). It prints the channel, and the permissions the key is made with. In the Stripe Dashboard: **Developers › API keys › Create secret key** (in live mode for a live key), then **Sharing with a third-party service › Custom permissions**. Give the key each permission below — search its code in the key's list — and leave every other at None, but what your project's own calls through the channel need (`/payments/channels/{key}/calls`), if it makes any:

| Permission | Access | What the module does with it |
|---|---|---|
| `checkout_session_write` | write | opens Stripe Checkout for a payment, a subscription or a card to save, reads what was paid, and expires one left open |
| `customer_write` | write | makes the Stripe customer of each buyer, keeps their details and tax IDs, and deletes them when their account is |
| `payment_intent_write` | write | charges a saved card, captures or cancels a held payment, and reads a payment |
| `payment_method_write` | write | lists a buyer's saved cards and removes one |
| `setup_intent_read` | read | reads the card a buyer saved |
| `charge_write` | write | refunds a payment, and reads its charge and refunds |
| `dispute_read` | read | reads a dispute, to hold back what a lost one took |
| `subscription_write` | write | reads, changes (seats, a trial) and cancels subscriptions |
| `invoice_write` | write | issues, sends, collects and voids [invoices](https://palbase.studio/docs/payments/invoices), and reads a subscription's |
| `customer_portal_write` | write | opens the customer portal for a buyer |
| `coupon_write` | write | makes the coupon an offer's discount is, and reads it back |
| `webhook_write` | write | makes the endpoint the account's events are sent to, keeps its events, and removes it when the channel is disconnected |

A project that pays sellers their share (a marketplace, with Stripe Connect) gives these too: `connected_account_write` (a seller's connected account), `account_link_write` (a seller's onboarding) and `transfer_write` (a seller's share, and taking it back on a refund). The list is the module's own: every call it makes with the key needs one of them, and `--json` has it (`permissions`, `marketplace_permissions`). A key with read access alone where write is listed still connects; what needs write answers `409 invoice_permission_required` (an invoice) or `409 capture_permission_required` (a [manual capture](https://palbase.studio/docs/payments/checkout); its cancellation waits as `cancel_pending`). A key with full access (`sk_...`) is refused.

`POST /payments/channels/grants` returns a single-use browser form (`GET /payments/connect`) hosted directly by your environment's Payments module so your key never passes through Studio. The page asks for its provider's fields alone — a Stripe link for the restricted key (test or live is read from the key), with the Dashboard's path and the permission table; an iyzico link (`kind: iyzico_key`) for its API and secret keys and the mode — never a channel's name, which is the link's. It answers with a page naming the channel it connected and its mode, or why nothing was, with its code and a way back while the link lasts; a program that posts the form with `Accept: application/json` is answered the channel as JSON. One made with an [environment token](https://palbase.studio/docs/getting-started/access-tokens) sets up a project's first channel only: where a channel was connected before — still connected or not — it answers `409 channel_exists`, and a person signed in to Studio adds the next one or changes a channel's keys.

## Webhooks & authoritative verification

Palbase registers a dedicated webhook endpoint at `POST /payments/webhooks/stripe` (or `POST /payments/webhooks/stripe-app` for Stripe App installations) and verifies every delivery's `Stripe-Signature` header.

Before mutating any PaymentIntent, refund, subscription, or dispute, Palbase records the webhook in an idempotent inbox and verifies authoritative state directly against Stripe's API — preventing spoofing and out-of-order race conditions.

## Capabilities on Stripe channels

- **Checkout & 3DS**: Automatic hosted Checkout redirect or off-session saved-card confirmation with 3DS fallback.
- **Saved cards**: Customer card vaulting (`save_method: true` or `POST /payments/me/methods`) without handling PANs on your servers.
- **Manual capture**: Set `capture_method: "manual"` on `POST /payments/intents`, then call `POST /payments/intents/{intent_id}/capture` or `POST /payments/intents/{intent_id}/cancel`.
- **Self-service Billing Portal**: Call `pb.payments.portal(returnUrl)` (`POST /payments/me/portal`) to send signed-in subscribers to Stripe's Customer Portal.
- **Refunds & Disputes**: Full/partial card refunds (`destination: "original"`) or instant closed-loop wallet refunds (`destination: "wallet"`), plus automatic dispute ingestion.

## Live sandbox verification

Run an end-to-end test-mode check against your Stripe test channel using the built-in CLI probe:

```sh
palbase payments:sandbox:verify
```

## Related

- [Channels & Routing](https://palbase.studio/docs/payments/channels)
- [Checkout & PaymentSheet](https://palbase.studio/docs/payments/checkout)
- [Refunds & Disputes](https://palbase.studio/docs/payments/refunds-disputes)
