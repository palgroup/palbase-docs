> The full documentation index: https://palbase.studio/llms.txt

# Customers

A **customer** is a user of the project — a guest included — and the customer's id is the user's id. There is nothing to create: a user becomes a customer when something is theirs, a purchase, a grant or credits, or when their app first reads what they have. What they have is the same answer in every app and on your server, whatever store they bought in ([Entitlements, Credits & Limits](https://palbase.studio/docs/billing/entitlements#what-a-customer-has)).

## Finding a customer

A person writing in rarely has their user id. In Studio, **Purchases › Customers**, find them by what they do have:

- their user id;
- an id their store gave a purchase: Apple's original transaction id or any transaction id from their receipt, a Google Play order id (`GPA.…`, a renewal's `..0` or not), a Stripe subscription, payment intent, invoice or customer id;
- the email a buyer with no account gave at checkout on the web, written whole (case and spaces around it do not matter). The address itself is not kept: an HMAC of it under the project's key is, so it is found by the whole address and by nothing less. A purchase whose link no one has redeemed yet is found too, as no one's.

One customer found opens them; several are listed. From a terminal:

```sh
palbase billing:customers 2000000873521946 -E production
palbase billing:customers buyer@example.com -E production
```

From your server, `GET /billing/customers?q=…` answers the same list (`customer_id`, `matched_by`, the store and product of the purchase found).

## Where customers stand

A list of people reads where each of them stands in one call: `GET /billing/customers/standing?ids=usr_1,usr_2` (up to 100 customer ids; a user's id is their customer id) answers each customer asked, in the order asked, with the `subscription` that gives them access now — a store's real one before a test one — or, with none, the one that ended last (`null`: never one), and what they `paid` for what is theirs: by currency, the one they paid in most often first, in millionths of the unit (`amount_micros`), net of what a refund took back. It is counted as the revenue charts count it: a store's test purchase, a free trial's order and what Family Sharing gave pay nothing, and a test subscription gives access only to whom the project lets it. Studio's **People** shows each person's plan and what they paid from it.

## Looking a customer up

Their record shows their entitlements and where each is managed, their subscriptions, one-time purchases, credits and quota, test purchases marked. From a terminal:

```sh
palbase billing:customer:get 3f6c2a1e-8d4b-4c1a-9b7e-2a5d8c0f1b3e -E production
```

From your server, `getCustomer`:

```ts
// server/support.ts
import { createServer } from "palbase/server";

const palbase = createServer({ url: process.env.PALBASE_URL!, secretKey: process.env.PALBASE_SECRET_KEY! });

export async function describe(userId: string): Promise<string[]> {
  const { data } = await palbase.billing.getCustomer({ path: { customer_id: userId } });
  return Object.entries(data.entitlements).map(
    ([key, e]) => `${key}: ${e.active ? "on" : "off"} (${e.store}${e.is_sandbox ? ", test" : ""}) until ${e.expires_at ?? "for life"}`,
  );
}
```

A guest merged into an account reads as the account. A user never seen here reads as a customer with nothing, and the read writes nothing.

## What happened to them

Their **History**, the newest first, a page at a time: each payment and renewal (and seats added to a web subscription within its period, by what they were charged), a refund (and its kind: refund, chargeback, family sharing), the subscription's renewal turned off or back on, a failed charge, its end, the grants given and taken back, the credits given, taken back, expired and forgiven, the purchases that moved to or from them, what support did at a store (`extension`, `refund_issued`, `cancel_requested`, with its days, the expiry it left, the refund's kind and support's note), and a refund they asked the App Store for (`refund_requested`, with what Apple was told: `answer`) — each with when, who did it (`store`, `customer`, the developer whose Studio or CLI call it was as `developer:…`, or the key as `key:…`) and why. Credits spent are the credits' own entries (**Credits** on the record, or `GET …/credits/entries`).

```sh
palbase billing:customer:history <user id> -E production
```

`GET /billing/customers/{customer_id}/history` answers it to your server; `next_cursor`, sent back as `cursor`, is the next page.

## Giving an entitlement

Support gives one of the catalog's entitlements — for a promotion, a support case, a tester — for a while or for life, saying why:

```sh
palbase billing:customer:grant <user id> pro --reason "Ticket 4821: billing mix-up" --for 30d -E production
```

The reason is the record (500 characters at most). Without `--for` or `--until` the grant is for life. Nothing is charged in any store, and a customer not seen before is made. Every grant a customer was given — active, ended and revoked, with who gave it, why, and who revoked it — is listed with its id, which ends it:

```sh
palbase billing:customer:grants <user id> -E production
palbase billing:customer:revoke <user id> <grant id> -E production
```

What the customer bought is not touched: the entitlement stays on while a purchase still gives it. Studio's **Purchases › Customers** lists, gives and revokes grants too — **Revoke** on a grant of the list; from a server they are `GET /billing/customers/{customer_id}/grants`, `grantEntitlement` and `revokeGrant`.

In Studio every member of the project reads a customer, their history and their grants; giving or revoking a grant and giving credits is an admin's or the owner's. A grant shows as `store: "promotional"`, `period_type: "promotional"`; turning the entitlement on or off emits `billing.entitlement.changed`.

Credits and quota are given the same way, saying why — [Entitlements, Credits & Limits › Giving credits](https://palbase.studio/docs/billing/entitlements#giving-credits).

## A subscription, at its store

Support moves a subscription's renewal later, refunds it or turns its renewal off from the customer's page (the buttons on a row of **Subscriptions**), from a terminal, or from your server with the secret key. The subscription's id is the one the record lists (`subscriptions[].id`). The store is asked to do it, then read again: the answer is the subscription as its store holds it after, and the history keeps what was done, by whom, and the note.

| | App Store | Google Play | Web (Stripe) |
|---|---|---|---|
| **Extend** (1–90 days, for free) | Apple's renewal-date extension: a paid, active subscription, at most twice a year | The next renewal deferred | The next charge moved later |
| **Refund** (the latest payment, in full or what is left of its period) | Apple decides: `409 store_decides_refunds` | Revoked, refunded | The newest payment for a period — the last renewal's, or the first payment when it never renewed — refunded in full at Stripe, then the subscription ended at once. In full only (`409 refund_in_full_only` for `prorated`); one nothing was charged for yet, a free trial, `409 nothing_to_refund`: cancel it. On iyzico, refunded at iyzico: `409 refund_unavailable` |
| **Turn the renewal off** | The customer's, in their Apple account: `409 customer_cancels` | Cancelled at the period's end | Cancelled at the period's end |

A refund ends the subscription and the customer's access as it answers; turning the renewal off leaves them the period they paid for. A web subscription's refund is the payment of the period the customer is in, as RevenueCat's web billing does it: seats added within the period are not that payment, and asked again — its answer lost — it finds the refund made and gives nothing back twice. Asked again after the subscription could not be ended, and a renewal was paid in between, that renewal's payment is refunded in full too: the subscription ends before the customer has any of that period.

A web subscription's payment refunded or lost to a dispute at Stripe itself — from its dashboard — reaches the customer's record too, renewals and seats added within a period as well as the first payment: the money is taken back from the purchase it paid for (the charts count it), and the customer loses access when it was the payment of the period they are in, in full. A renewal before the latest, a part of a payment, or seats added within the period take the money back and leave the access as it was. Stripe keeps the subscription running after a refund at its dashboard: what it tells of it after gives no access back, and its next renewal, paid, does.

```sh
palbase billing:customer:get <user id> -E production            # the subscription's id
palbase billing:customer:extend <user id> <subscription id> --days 7 --reason service_issue --note "Outage of the 21st" -E production
palbase billing:customer:refund <user id> <subscription id> --mode prorated -E production   # a web subscription's: --mode full
palbase billing:customer:cancel <user id> <subscription id> -E production
```

`--reason` is `customer_satisfaction`, `service_issue` or `other`, as Apple asks it. From your server they are `extendSubscription`, `refundSubscription` and `cancelSubscription` (`POST /billing/customers/{customer_id}/subscriptions/{subscription_id}/extend|refund|cancel`), each under an `Idempotency-Key`: sent again with it, it is done once. A store that refuses answers `409 store_refused` with what it said; one that cannot be reached, `502 store_unreachable` — sending again with the same key is safe.

## A refund the customer asks the App Store for

In the App Store the customer asks Apple for a refund (in the app with `Transaction.beginRefundRequest`, or at reportaproblem.apple.com). Apple then asks the app, within 12 hours, what they had of the purchase, and weighs the answer. The environment answers it for you — whether it gave what was bought, whether a free trial came first, how much of a pack of credits was spent — and says nothing of its own wish: the decision is Apple's.

It answers only for a customer who allowed it in the app; Apple takes no answer without that. Ask them once, where your app speaks of refunds or privacy, and record what they said:

```ts
// app/settings.ts
import { createClient } from "palbase/web";

const pb = createClient({ url: "https://<ref>.palbase.studio", publishableKey: "pb_<ref>_c…" });

export async function rememberRefundChoice(allowed: boolean): Promise<void> {
  await pb.billing.setRefundDataConsent(allowed); // PUT /billing/me/refund-data-consent
}
```

On iOS it is `pb.billing.setRefundDataConsent(true)`, on Android `pb.billing.setRefundDataConsent(true)`; the latest word counts, for every app of the project. Never asked, or `false`: Apple is told nothing. The customer's page shows what they said and when (`refund_data_consent` on the record), and the history every question Apple asked, with its `answer`: `sent`, `pending`, `not_consented`, or `expired` when Apple could not be reached in its 12 hours.

## Credit entries, debts and limits

The customer's page lists every move of their credits — given, spent, taken back by a refund, expired, forgiven — with who did each and why (`GET /billing/customers/{customer_id}/credits/entries`). A refund of credits already spent leaves a debt, paid first from what they get next; support forgives it, all of it or an amount, saying why. A limit's maximum is set for one customer — above or below the catalog's, for a while or until cleared — and more of it given for its current period:

```sh
palbase billing:customer:credits <user id> -E production
palbase billing:customer:credits:give <user id> tokens 50 --reason "Ticket 4821" -E production
palbase billing:customer:credits:forgive <user id> tokens --reason "Goodwill" -E production
palbase billing:customer:limit:set <user id> ai_requests 500 --reason "Pilot" --for 30d -E production
palbase billing:customer:limit:give <user id> ai_requests 20 --reason "A failed job" -E production
palbase billing:customer:limit:clear <user id> ai_requests -E production
```

In Studio every member reads these; extending, refunding or cancelling a subscription, giving or forgiving credits and setting or giving a limit is an admin's or the owner's.

## Guests

A guest — a user signed in with no account, on one device — buys like anyone else: in the App Store, on Google Play, on the web, with a coupon. What a guest buys is theirs, and goes with them:

- **The guest becomes an account** (it signs up, adds a passkey, links a provider): it keeps its id, and everything it bought with it. Nothing to do.
- **The guest signs in to an account that already exists:** its purchases are handed over in two calls. With the guest's session, before signing in, the app asks for a proof (`POST /billing/me/merge-grant`, good for 5 minutes); with the account's session, after, it spends it (`POST /billing/me/merge`).

```ts
// app/sign-in.ts
import { createClient } from "palbase/web";

const pb = createClient({ url: "https://<ref>.palbase.studio", publishableKey: "pb_<ref>_c…" });

export async function signInKeepingPurchases(email: string, password: string): Promise<void> {
  const info = await pb.billing.me();
  const grant = info.guest ? await pb.billing.mergeGrant() : null;
  await pb.auth.signIn(email, password);
  if (grant) await pb.billing.merge(grant); // the guest's subscriptions, purchases, grants, credits and quota use
}
```

The merge is one step and cannot be undone; asked again with the same proof, it is the same merge. From then on the guest's id points to the account: its session reads `409 customer_merged`. It emits `billing.customer.merged`. The store ids the guest bought with — its `appAccountToken`, its obfuscated account id — go with it, so the stores' later notifications reach the account.

A guest may restore purchases, but never takes an account's (`403 restore_account_owned`): it signs in to that account instead. A grant offer is an account's unless a coupon opened it, and a coupon may be for signed-in customers alone.

## Restores and moved purchases

A store purchase stays the customer's it was bought by. Two things move it:

- **A new purchase on it by another customer.** When the app's accounts share one store account (a family's iPhone), a subscription follows who paid: in the App Store, a new purchase on it (a switch of plan, a resubscription, an offer bought) made with another customer's account token moves it to that customer, with the offer it was bought with. On Google Play every new purchase is a purchase of its own, so it is its buyer's from the start.
- **Restore purchases**, the customer's own action in the app, moves the store account's purchases to whoever restores, so a purchase made while signed in to another of the app's accounts follows the person. In the App Store this works only from the device StoreKit signed the purchase for, and never moves a purchase from an account to a guest.

One purchase moves at most 3 times in 30 days, the two counted together. Each move emits `billing.ownership.transferred`. The project's backend reads a customer's moves, newest first, with what they have (`GET /billing/customers/{customer_id}`, its `transfers`: who had the purchase, who has it since, how and when), and Studio shows them on the customer's page under **Purchases › Customers**. The customer's own apps never read them: `GET /billing/me` names no other customer. See [App Store](https://palbase.studio/docs/billing/app-store#what-the-environment-does-with-a-transaction) and [Google Play](https://palbase.studio/docs/billing/google-play#what-the-environment-does-with-a-purchase).

## When a user is deleted

The user's purchases record is erased — with the guests merged into them and the customers linked to them — and their ids are never customers again (`billing.customer.erased`, `by: "user_deleted"`). Their renewing web subscriptions stop renewing, keeping the period they paid, unless the settings say otherwise. A subscription bought in the App Store or Google Play is the store's: it goes on until the person cancels it there.

A guest merged into a user (it signed in) is that user. Deleted on its own, nothing of it is erased and no `billing.customer.erased` is sent for it: what it bought is the user's, and its id still names them. It goes when the user is deleted.

## A customer that belongs to a user

A customer your server names — `customer_id` on a checkout — is nobody's user: a team, a company. When a person buys for a team as their own customer (`<team>.<person>`, by the seat), name the user it belongs to, and it is erased with them as their own customer is: what the payment provider keeps of it as the settings say, every record of it, its id never a customer again.

```ts
// server/team-seat.ts
import { createServer } from "palbase/server";

const palbase = createServer({ url: process.env.PALBASE_URL!, secretKey: process.env.PALBASE_SECRET_KEY! });

export async function linkSeat(team: string, userId: string) {
  // At checkout: the customer named, and the user it belongs to.
  const { data } = await palbase.billing.createCheckout({
    body: { product: "pro", plan: "monthly", customer_id: `${team}.${userId}`, user_id: userId, quantity: 3,
      success_url: "https://app.example.com/thanks", cancel_url: "https://app.example.com/pricing" },
  });
  // Or later, for a customer that exists (null unlinks it).
  await palbase.billing.setCustomerUser({ path: { customer_id: `${team}.${userId}` }, body: { user_id: userId } });
  return data;
}
```

`GET /billing/customers/{customer_id}` says whose it is (`user_id`). A checkout does not move a customer another user's (`409 customer_linked_elsewhere`): `PUT /billing/customers/{customer_id}/user` does. A deleted user is refused (`410 user_deleted`).

## Deleting a customer

`DELETE /billing/customers/{customer_id}` (secret key) deletes a customer and the payer behind it — one your server named, or a user's own record:

```ts
// server/delete-team.ts
import { createServer } from "palbase/server";

const palbase = createServer({ url: process.env.PALBASE_URL!, secretKey: process.env.PALBASE_SECRET_KEY! });

export async function deleteTeam(team: string) {
  // 409 while the team owes or holds money: settle it first, nothing is deleted meanwhile.
  return palbase.billing.deleteCustomer({ path: { customer_id: team } });
}
```

| What it has | What happens |
| --- | --- |
| A subscription not ended | Its renewal stops at the provider as the settings say (at the period's end); its access ends now. |
| Saved cards, a profile at the provider | They go as a deleted user's do. |
| An open invoice, money in a wallet (held or owed) | Refused: `409 customer_has_open_invoices`, `409 customer_has_wallet_balance`. Nothing is deleted. |

Every record of it goes, the guests merged into it with it, and `billing.customer.erased` is sent (`by: "project"`). The id is not barred: named again, it is a new customer. Deleted again, it is `404 customer_not_found`.

## Settings

The project's choices for its customers' purchases, in Studio under **Purchases › Settings**, or with the secret key:

```ts
// server/settings.ts
import { createServer } from "palbase/server";

const palbase = createServer({ url: process.env.PALBASE_URL!, secretKey: process.env.PALBASE_SECRET_KEY! });

// Only the team's testers get anything from test purchases here; quotas' days begin in Istanbul.
await palbase.billing.updateSettings({
  body: { sandbox_access: "allowlist", sandbox_allowlist: ["3f6c2a1e-8d4b-4c1a-9b7e-2a5d8c0f1b3e"], time_zone: "Europe/Istanbul" },
});
```

| Setting | Default | What it says |
|---|---|---|
| `sandbox_access` | `everyone` | Whether test purchases — the App Store's sandbox (where TestFlight and App Review buy), Xcode's, Google Play's license testers', Stripe's test mode — open entitlements and credits: for `everyone`, only the customers on `sandbox_allowlist` (`allowlist`, 1,000 at most), or `nobody`. App Review buys in the sandbox: limit them only while no build of the app is in review against this environment. |
| `web_tax` | `none` | How the web's sales are taxed: `none`, no tax worked out, or `managed`, through Stripe Managed Payments, Stripe the merchant of record ([Web › Tax](https://palbase.studio/docs/billing/web#tax)). |
| `time_zone` | `UTC` | Where the quotas' calendar days and months begin: an IANA name such as `Europe/Istanbul`. |
| `reporting_currency`, `store_commission`, `web_fee_bps`, `web_fee_fixed_micros`, `web_fee_fixed_currency`, `app_store_link_fee_bps`, `app_store_link_attribution_days` | `USD`, `standard`, 2.9% + 0.30 USD, 0%, 7 days | How the charts count money: see [Charts › Settings](https://palbase.studio/docs/billing/charts#settings). |

`getSettings` reads them; a change touches only the fields it gives.

What becomes of a deleted user's renewing web subscriptions is not an IAP setting: they are Payments' subscriptions, and Payments' [`cancel_on_delete`](https://palbase.studio/docs/payments/channels#project-settings-3ds--velocity-controls) decides for every one of them, those bought under a guest's name later merged into the user too. When IAP erases the user it has Payments forget the guests merged into them, their saved cards included, and tells it of each web subscription. A guest merged into the user and deleted on its own keeps, at Payments, the web subscription IAP sold it — with the cards and provider record it renews on — for the user; its own Payments subscriptions go as any deleted user's do.

## Related

- [Entitlements, Credits & Limits](https://palbase.studio/docs/billing/entitlements): what a customer has, and spending it
- [Charts](https://palbase.studio/docs/billing/charts): what customers bought, over time
- CLI: [`billing:customer:get`](https://palbase.studio/docs/cli/reference#palbase-billingcustomerget), [`billing:customer:grant`](https://palbase.studio/docs/cli/reference#palbase-billingcustomergrant), [`billing:customer:revoke`](https://palbase.studio/docs/cli/reference#palbase-billingcustomerrevoke), [`billing:customer:extend`](https://palbase.studio/docs/cli/reference#palbase-billingcustomerextend), [`billing:customer:refund`](https://palbase.studio/docs/cli/reference#palbase-billingcustomerrefund), [`billing:customer:cancel`](https://palbase.studio/docs/cli/reference#palbase-billingcustomercancel)
