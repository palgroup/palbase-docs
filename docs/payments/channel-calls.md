> The full documentation index: https://palbase.studio/llms.txt

# Calling a Channel's Own API

Payments has three layers, the same for every channel:

1. **What every channel has in common** — a payment, a refund, a saved card, a subscription: the calls of `payments` itself ([Server & Backend SDK](https://palbase.studio/docs/payments/server-sdk)). One call, whichever channel takes it.
2. **Every endpoint of the channel's own API, typed** — `await payments.stripe(channelKey)` is Stripe's official client for a Stripe channel.
3. **Any call of it written by hand** — `payments.channel(channelKey).custom(method, path, params)`.

All three go through Palbase. The channel's credentials stay there: your server never holds the Stripe key. Every call is written down. And an object Palbase keeps a record of — a payment it opened, a subscription it runs — is not changed behind that record.

## Stripe's client

```ts
import { createServer } from "palbase/server";

const server = createServer({ url: process.env.PALBASE_URL!, secretKey: process.env.PALBASE_SECRET_KEY! });

export async function makeProduct(name: string) {
  const stripe = await server.payments.stripe("stripe_global");
  const product = await stripe.products.create({ name });
  const prices = await stripe.prices.list({ product: product.id, limit: 10 });
  return { id: product.id, prices: prices.data.length };
}
```

`stripe` is the client of Stripe's own `stripe` package, as Stripe's documentation writes it: the same methods, the same types, the same errors. It comes with `palbase` — nothing else is installed — and is loaded when `payments.stripe` is first called. In a `palbase/backend` app it is `Palbase.payments.stripe("stripe_global")`.

What the client is given in place of a key is not one, and is never sent: Palbase makes each call with the channel's own. The second argument takes Stripe's client options (`apiVersion`, `maxNetworkRetries`, `timeout`, `appInfo`); the key, the host and the account are the channel's.

## A call written by hand

For an endpoint the client does not have yet, or a script:

```ts
import { createServer } from "palbase/server";

const server = createServer({ url: process.env.PALBASE_URL!, secretKey: process.env.PALBASE_SECRET_KEY! });

export async function recentCustomers() {
  const stripe = server.payments.channel("stripe_global");
  const answer = await stripe.custom<{ data: { id: string; email: string | null }[] }>("GET", "/v1/customers", { limit: 3 });
  if (!answer.ok) throw new Error(`Stripe answered ${answer.status}: ${answer.body}`);
  return answer.data?.data ?? [];
}
```

`custom` answers what the provider answered, whatever its status: `status`, `ok` (a 2xx), `headers`, `body` as it came, and `data` when the body is JSON. Parameters are written the provider's way — a `GET`'s and a `DELETE`'s in the query, a `POST`'s as its body (`{ metadata: { order: "7" } }` is `metadata[order]=7`). Its options take `idempotencyKey`, `headers` (`Stripe-Version`) and `signal`.

## What a call may change

A read always passes. A write passes unless it is one of three things, each refused before the provider is asked:

| Refused | Error | Why |
|---|---|---|
| A card's number or code (`card[number]`, `card[cvc]`, `payment_method_data[card][number]`, a `source` or `external_account` written out as a card), and an issued card's number asked back | `422 card_data_not_allowed` | A card number never enters your app or Palbase. Collect the card on the provider's own page or element — a payment's hosted page, a [card page](https://palbase.studio/docs/payments/invoices) — and name its token or payment method. |
| Palbase's own marks at the provider: metadata named `palbase_…`, coupons named `palbase-…`, transfer groups named `intent_…` | `422 palbase_mark_reserved` | They are how Palbase tells its own objects from yours. Your own metadata, coupons and groups pass. |
| A change of an object Palbase keeps a record of that the record would not follow | `422 tracked_object` | The record would say one thing and the provider another. The error's `instead` names the Palbase call that makes the change and keeps the record. |

An object is Palbase's when Palbase made it: a payment opened with `createIntent`, a subscription billing sold at its checkout, an invoice, a payer's customer record, a marketplace sale's transfer, the channel's own webhook endpoint. Palbase knows them by the ids it keeps, and by the mark it leaves on them at the provider: an object a write names that Palbase keeps no id of is read there once to tell (a call's line says how many were, in `checks`) — so what another environment of yours made on the same Stripe account is not changed from this one either. What you make yourself through a call — a product, a price, a payment link, a customer of your own, a subscription of your own — is yours, and every write of it passes.

On an object of Palbase's, what passes is what Palbase hears of and writes down:

| Passes: the record follows | Refused: call this instead |
|---|---|
| A refund of a payment (`amount`, `reason`), and a pending refund's cancellation | A payment's amount, currency or customer → open a new payment |
| A subscription's cancellation, its renewal turned off or on (`cancel_at_period_end`), a paused one resumed | A payment's capture, cancellation or confirmation → `captureIntent`, `cancelIntent`, `confirmIntent` |
| An invoice paid with a card of the customer's, voided, or marked uncollectible | A subscription's seats, price, pause, trial end, or an end set inside a period → billing's `changeSubscriptionQuantity` and `extendSubscription` ([Subscriptions](https://palbase.studio/docs/billing/subscriptions)) |
| A hosted page closed (`expire`) | A payer's customer record changed or deleted, its tax ids, an invoice or a pending line of your own for it → `putPayer`, `deletePayer`, `createPayerInvoice` |
| A dispute answered (`evidence`, `submit`) or closed | An invoice's lines changed, the invoice sent, finalized or deleted → Palbase's own invoice calls |
| A seller's account updated, its onboarding link | A sale's transfer made, changed or reversed, a seller's bank account → `approveSplit`, `disapproveSplit`, `refundSplit`, `upsertSubMerchant` |
| A card attached to a payer's customer; a portal session, a payment or a subscription of your own made for it | The channel's webhook endpoint changed or deleted → connect the channel again |

A write that passes passes with the parameters its proof covers: a refund that also asks Stripe to reverse a transfer, or a cancellation that also asks for a proration, is refused the same way.

A refund made through a call reaches Palbase a moment later, when the provider tells of it: it is written once, counted against what is left of the payment, and told as `payments.refund.succeeded`. Until then `getIntent` shows the payment as it was.

## Errors

A refusal of the provider's is the provider's own. Through Stripe's client it is Stripe's error class — `StripePermissionError` for an endpoint the channel's key may not call, `StripeCardError` for a declined card. Through `custom` it is the answer, with its `status`.

A refusal of Palbase's own is a `ChannelCallError` (a `PalbaseError`): its `code`, its `status`, and for `tracked_object` its `instead`. `custom` throws it. Stripe's client raises one of its own errors for it, so one `catch` holds both, and `channelRefusal(e)` gives the `ChannelCallError` behind it:

```ts
import { channelRefusal, createServer } from "palbase/server";

const server = createServer({ url: process.env.PALBASE_URL!, secretKey: process.env.PALBASE_SECRET_KEY! });

export async function lowerAmount(paymentIntent: string, amount: number) {
  const stripe = await server.payments.stripe("stripe_global");
  try {
    return await stripe.paymentIntents.update(paymentIntent, { amount });
  } catch (e) {
    const refused = channelRefusal(e);
    if (refused?.code === "tracked_object") {
      // A payment Palbase opened: refused.instead says how.
      throw new Error(`not through Stripe: ${refused.instead}`);
    }
    throw e; // Stripe's own refusal, or anything else
  }
}
```

| Code | Status | What happened |
|---|---|---|
| `card_data_not_allowed`, `palbase_mark_reserved`, `tracked_object` | 422 | A rule above. Nothing was asked of the provider. |
| `invalid_call`, `invalid_call_path`, `header_not_allowed` | 400 | The call is not one: a method other than `GET`, `POST`, `DELETE`; a path that is not the provider's API; a body Palbase cannot read the way the provider would (a parameter said twice; JSON where the API takes a form, or a form where it takes JSON); a header other than `Stripe-Version` and `Idempotency-Key`. |
| `too_many_calls` | 429 | More calls at once, or a second, than a project makes (below). Nothing was asked: ask again in a moment. |
| `provider_calls_unsupported` | 422 | The channel's provider takes no calls of its own API yet (iyzico). |
| `call_not_recorded`, `channel_access_unsaved` | 503 | The call could not be written down, so the provider was not asked. Nothing was made: ask again. |
| `provider_unreachable`, `provider_timeout` | 502, 504 | The provider did not answer. Whether it made the call is not known: read it at the provider, or ask again under the same `Idempotency-Key`. |
| `provider_answer_too_large` | 502 | The answer is over 4 MiB and was not passed on. The provider made the call: ask for less at a time. |
| `tracked_check_failed` | 502 | Whether an object the write names is Palbase's could not be read at the provider. Nothing was made: ask again. |
| `tracked_check_limit` | 422 | The write names more than twelve objects Palbase would have to read at the provider: name fewer in a call. |

A refusal of Palbase's is not sent again, but for the ones that say nothing was made and to ask again (`call_not_recorded`, `too_many_calls`), which Stripe's client retries as it does a rate limit. Stripe's client sends a call again as it always does — a connection that failed, a `Stripe-Should-Retry` — under the same `Idempotency-Key`, which the provider keeps: Palbase stores no answer of a call.

## The calls, written down

Every call is a line before the provider is asked, and its end once it answers:

```ts
import { createServer } from "palbase/server";

const server = createServer({ url: process.env.PALBASE_URL!, secretKey: process.env.PALBASE_SECRET_KEY! });

export async function lastCalls() {
  const page = await server.payments.channel("stripe_global").calls({ limit: 20 });
  return page.calls.map((c) => `${c.asked_at} ${c.method} ${c.path} ${c.state} ${c.provider_status ?? "-"} ${c.rule}`);
}
```

A line says what was called (`method`, `path`), who called (`actor`), the rule that let it through or stopped it (`read`, `untracked`, `followed:refund`, `card_data`, `tracked_object`, …), how it ended (`answered`, `refused`, `failed`, or `unanswered` when no answer was written), the provider's status and its request id (`req_…`, to find the call in Stripe's own log), how long the provider took, and how many of the objects it named were read at the provider to tell whose they are (`checks`). It never holds a body, a query or a key. Lines are kept thirty days.

## Who calls, and what a channel can reach

- **The project's secret key calls**: your server (`palbase/server`), your `palbase/backend` app, a member in Studio. A publishable key and a signed-in user do not (`403 secret_key_required`). An environment's token (an AI agent's) does not either, in any environment (`403 token_out_of_scope`): a call can make a payment link, a portal link, a webhook's signing secret, and each outlives the token.
- **A channel reaches what its connection was given.** A channel connected with a restricted key reaches what the key's permissions allow: add a permission to the key in Stripe's dashboard and the call passes. A channel connected with Palbase's Stripe App reaches what the App was installed with — customers, Checkout, PaymentIntents, subscriptions, invoices, refunds, disputes. Anything else answers Stripe's own `StripePermissionError`. For the whole of Stripe's API, connect the account [with a restricted key](https://palbase.studio/docs/payments/stripe#option-2-restricted-api-key).
- **Limits**: a call is at most 1 MiB, its answer 4 MiB, and it has 24 seconds in all. An environment's calls are limited — around 10 a second (a burst of 50) and 8 at once, counted by each instance of the payments service; past that a call answers `429 too_many_calls`: nothing was asked, ask again in a moment.

Not called through Palbase yet: iyzico's own API, Stripe's file uploads and downloads (`files.stripe.com`), and a call on a connected account (`Stripe-Account`).

## Related

- [Channels & Routing](https://palbase.studio/docs/payments/channels)
- [Stripe](https://palbase.studio/docs/payments/stripe)
- [Server & Backend SDK](https://palbase.studio/docs/payments/server-sdk)
- [Refunds & Disputes](https://palbase.studio/docs/payments/refunds-disputes)
