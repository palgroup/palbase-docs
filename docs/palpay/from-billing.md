> The full documentation index: https://palbase.studio/llms.txt

# Moving from Billing

An environment runs [Billing](https://palbase.studio/docs/billing/overview) and PalPay side by side, and an app uses the one its code calls. Set PalPay up while your released app goes on with Billing, then release the app and server that call PalPay. Your catalog and purchase screens come over as they are. People who subscribed in the App Store or Google Play keep their subscription and are not asked to buy again.

What a customer has is kept in each of the two on its own. Read [what does not come over](#what-does-not-come-over) before you choose the day.

## Set PalPay up beside Billing

1. Connect your own [Stripe or iyzico account](https://palbase.studio/docs/palpay/overview#connect-your-own-account) if you sell on the web. Test payments work without one.
2. Publish the catalog. The file is the same. PalPay wants its four lists present, empty ones too.

   ```sh
   palbase billing:catalog:get --out catalog.json -E staging
   jq '{base_revision: 0, catalog: ({entitlements: [], credits: [], limits: [], products: []} + .)}' catalog.json > publish.json
   palbase palpay:catalog:publish --file publish.json --idempotency-key "$(uuidgen)" -E staging
   ```

   Keep every key and every store id. They are how PalPay recognizes a product the stores already sell. On Google Play an offer cannot have the key `intro`, which PalPay keeps for a plan's introductory price.

   Then say who may take each offer in the catalog's `offers`. Billing gives an offer without an `audience` to everyone. PalPay asks for a code until you choose, so a free trial would stop being offered.

   ```sh
   echo '{"offer": "trial", "rule": "all"}' | palbase palpay:offers:rules:set --file - --idempotency-key "$(uuidgen)" -E staging
   ```

   `rule` is `all`, `first_purchase`, `win_back` or `code`. An offer with an `audience` always needs a code in PalPay.

   If Stripe pays your web tax in Billing (`palbase billing:settings` shows `web_tax` as `managed`), [choose it in PalPay too](https://palbase.studio/docs/palpay/overview#have-stripe-pay-it). It is a setting of the environment and does not come over with the catalog.
3. Bring the purchase screens. A design's file is the same too, except for its pictures, fonts and videos: upload those with `palpay:paywalls:assets:upload` and put the new ids in the file.

   ```sh
   palbase billing:paywalls:get "$PAYWALL" --out screen.json -E staging
   palbase palpay:paywalls:put upgrade --file screen.json --revision 0 --idempotency-key "$(uuidgen)" -E staging
   ```

   Publish it and [attach it to a placement](https://palbase.studio/docs/palpay/purchase-screens#save-publish-and-attach) of the name your app uses.
4. Connect the App Store and Google Play [apps](https://palbase.studio/docs/palpay/cli#connect-a-new-app).

Repeat this in each environment, then try a purchase in the simulator before you change any code.

## Change your server

`createServer().billing` becomes `createServer().palpay`, and `Palbase.billing` in a backend becomes `Palbase.palpay`. PalPay names a customer by its own id. Get it from the name you use today: `user` with a person's user ID, or `company` with your own name for a team or an account.

```ts
import { createServer } from "palbase/server";

const { palpay } = createServer({ url: process.env.PALBASE_URL!, secretKey: process.env.PALBASE_SECRET_KEY! });

export async function mayExport(userId: string) {
  const customer = await palpay.customers.ensure({ kind: "user", reference: userId });
  const { grants } = await palpay.customers.state(customer.id);
  return grants.some((grant) => grant.entitlement === "pro" && grant.active);
}

export async function sellToTeam(team: string, order: string) {
  const customer = await palpay.customers.ensure({ kind: "company", reference: team });
  return palpay.customers.sell(customer.id, {
    product: "pro",
    plan: "monthly",
    currency: "EUR",
    quantity: 5,
    reference: order,
    return_url: "https://app.example.com/thanks",
    cancel_url: "https://app.example.com/pricing",
  }, { idempotencyKey: order });
}
```

`sell` answers `redirect_url`, the page the customer pays on. The provider makes that page, so the first answer can come without it: read `customers.purchase(customer.id, purchase.id)` until it is there. Before you connect an account, the address opens a test page of PalPay's: choose a card that pays or one that is declined there. It asks for no real card, charges nothing and leads back to your `return_url`.

| With Billing | With PalPay |
| --- | --- |
| `getCustomer`, `isEntitled` | `customers.state(id)` and its `grants` |
| `searchCustomers` | `customers.list` with `q`. It takes a purchase or invoice ID too, but not an email address, and of Apple's transactions only the original one. |
| `createCheckout` | `customers.sell` |
| `changeSubscriptionQuantity` | `monetization.manage(id, { action: "seats", quantity })`, or `seats_now` to add seats within the period |
| None | `monetization.manage(id, { action: "plan", product, plan })`, or `plan_now` to begin at once, [moves a web subscription to another plan](https://palbase.studio/docs/palpay/overview#move-a-subscriber-to-another-plan) |
| `cancelSubscription` | `monetization.manage(id, { action: "cancel" })`, or `end` to end it at once |
| `extendSubscription` | `monetization.manage(id, { action: "extend", days })`, with a `reason` for the App Store |
| `refundSubscription` | On Google Play `monetization.manage(id, { action: "refund", mode })`. On the web `payments.refund` of the period's payment, then `manage` with `end`. [What each allows](https://palbase.studio/docs/palpay/overview#help-a-subscriber) |
| `grantEntitlement`, `revokeGrant` | `customers.grant`, `customers.revoke` |
| `spend`, `holdSpend`, `commitSpend`, `releaseSpend`, `extendHold`, `reverseSpend` | `monetization.usage.spend`, `hold`, `commit`, `release`, `extend`, `reverse` |
| `grantCredits`, `forgiveCredits`, `listCreditEntries` | `monetization.usage.grantCredits`, `forgive`, `entries` |
| `setCustomerLimit`, `clearCustomerLimit`, `grantLimit` | `monetization.usage.override`, `clearOverride`, `grantQuota` |
| `saveCatalog` | `monetization.publish` |
| `planCatalog`, `confirmCatalogPlan` | `monetization.stores.lacking`, `monetization.stores.write` |
| `createCoupon`, `revokeCoupon`, `listCouponCodes` | `monetization.coupons.create`, `revoke`, `codes` |
| `startExperiment`, `getExperimentResults`, `stopExperiment`, `declareExperimentWinner` | `monetization.experiments.start`, `results`, `stop`, `choose` |
| `getChart`, `getChartsOverview` | `monetization.reports.chart`, `overview` |
| `connectAppleKey`, `connectGoogle` | `monetization.stores.connect`, or `stores.delegate` for a page where the key's owner enters it. A Google Play app needs no key once [Google Play is connected](https://palbase.studio/docs/palpay/cli#connect-a-new-app) to the environment. |
| `payments.createStripeAppGrant` | `connections.delegate`: a one-time page where the account's owner enters a restricted key. PalPay does not connect through the Stripe App. |
| `deleteCustomer` | `customers.retire` |

Each write takes an `idempotencyKey` you keep for its retries. `manage` also takes the subscription's current `version` and an `event_ref` of yours, so that two people changing one subscription at once cannot undo each other.

## Change your apps

| With Billing | With PalPay on the web |
| --- | --- |
| `billing.me()`, `onCustomerInfo` | `palpay.snapshot`, `palpay.subscribe`. `palpay.access("pro")` answers for one entitlement. |
| `billing.offerings()` | `palpay.monetization.offerings(placement)` |
| `billing.paywall(placement)` | `palpay.monetization.placement(placement)` |
| `billing.checkout({ successUrl, cancelUrl })` | `palpay.monetization.purchase(plan, { returnUrl, cancelUrl })`, then open the `redirect_url` or the order's page |
| `billing.portal(returnUrl)` | `palpay.payments.portal(currency, { returnUrl })` |
| `billing.cancelSubscription(id)` | `palpay.monetization.manage(purchase, "cancel")` |
| `billing.offers()`, `offerShown`, `claimOffer`, `redeemCoupon` | `palpay.monetization.offers()`, `view`, `claim`, `redeem` |
| `billing.redemptionLink()`, `redeem` | `palpay.monetization.prepareRedemption()`, `redeemPurchase` |
| `billing.mergeGrant()`, `merge` | `palpay.monetization.prepareGuestLink()`, `linkGuest` |
| `billing.setRefundDataConsent()` | `palpay.monetization.shareConsumptionWithApple()` |

`portal` opens the page the buyer needs at Stripe:

1. The page of a subscription whose payment failed. They change its card there, and can pay the open invoice.
2. Otherwise the page of their saved cards, default card and billing details.
3. Where they saved none, the page of their newest subscription, with its card and invoices.

They can also cancel a subscription there at the end of its period. PalPay makes the page's settings itself, so there is nothing to save in Stripe's dashboard, and your own settings for that page do not apply to it. What the buyer changes comes back to PalPay: `palpay.customer.changed` follows for saved cards and billing details, and `palpay.purchase.changed` when a subscription is paid or canceled. A buyer with neither at Stripe is answered 404, and a guest 403 `account_required`: they sign in first. It is the same for a company's page your backend opens.

The payment page and this one lead back to your app when you name an address. It has to be a page of a web app registered in the project, or a native app's own scheme. PalPay refuses any other with `return_url_not_allowed`.

In a Mac or an iPhone app, `billing.openWebCheckout(product:plan:)` is `palpay.monetization.openWebCheckout(plan)`, with a plan of `offerings(placement, channel: .web)`. A Mac app you hand out yourself may open it in every country. [Sell on the web from a Mac or an iPhone app](https://palbase.studio/docs/ios/palpay#sell-on-the-web-from-a-mac-or-an-iphone-app) shows it.

The [iOS](https://palbase.studio/docs/ios/palpay) and [Android](https://palbase.studio/docs/android/palpay) SDKs use the same names. A release calls one of the two: remove Billing's client in the release that starts PalPay's, so that a purchase is reported once.

## Listen to PalPay's events

| With Billing | With PalPay |
| --- | --- |
| `billing.customer.changed`, `billing.entitlement.changed`, `billing.customer.merged`, `billing.customer.erased` | `palpay.customer.changed`. It names the customer and not the entitlement, so read `customers.state` again. `palpay.access.changed` is about access your server gives or takes back by hand, and nothing else. |
| `billing.purchase.completed`, `billing.subscription.changed` | `palpay.purchase.changed` |
| `billing.refund.changed` | `palpay.refund.created`, `palpay.refund.succeeded`, `palpay.refund.failed` |
| `billing.credits.low`, `billing.credits.depleted` | `palpay.credits.low`, `palpay.credits.depleted` |
| `billing.quota.threshold`, `billing.quota.exhausted` | `palpay.quota.threshold`, `palpay.quota.exhausted` |
| `billing.coupon.redeemed`, `billing.offer.redeemed` | `palpay.coupon.activated`, `palpay.offer.used` |
| `billing.catalog.changed`, `billing.paywall.published`, `billing.store.changed` | `palpay.catalog.published`, `palpay.paywall.published`, `palpay.store.changed` |
| `billing.catalog.applied` | None. `monetization.stores.writeResult` answers what each store said. |
| `billing.ownership.transferred` | None. A store subscription stays with the first person who reported it. |

Listen to both until no customer is left with Billing. A journey or a campaign that starts at a Billing event needs a second one for PalPay's.

## Subscribers of the App Store and Google Play

Their store goes on charging them, whoever reads the purchase. When a subscriber opens the release that uses PalPay and signs in, the SDK reports what their store account holds. PalPay asks the store, gives them the access your catalog says and follows each renewal, plan change and refund from then on.

- The published catalog must sell the product. A retired one is fine. One it does not name is refused as `store_product_unknown`: add it with its store id and the next start of the app reports it again.
- A subscription goes to the first person who reports it, and stays with them. On a phone several people share, that is whoever signs in first, so have the person who subscribed sign in first.
- A subscription that ended before the move gives nothing. Neither do credits from an App Store pack bought before it, because Apple does not say whether they were already given. Give those that were not spent from your server.

Each store sends its notifications to one address. Enter [PalPay's](https://palbase.studio/docs/palpay/cli#check-delivery) in App Store Connect and Play Console on the day you release. Billing hears of a renewal late, or not at all, from that day on. Ask people who are still on the old release to update.

## What does not come over

| | What to do |
| --- | --- |
| A subscription sold on the web | It stays with Billing, which goes on charging it. Turn its renewal off there and sell the plan again with PalPay when its period ends, or refund and end it. While it runs, count it as access too. |
| Saved cards | The customer enters theirs again with their first payment. |
| Credits not spent, and access you gave by hand | Give them from your server with `grantCredits` and `customers.grant`. Use one reference for each customer, and the same request again gives nothing twice. |
| Coupons and their codes | Create them again. A code can be the same. |
| Guests | Their purchases stay with Billing until they sign in. A purchase in the App Store or Google Play is reported again as above. |
| Payments, invoices and reports from before | They stay in Billing and Payments. PalPay's reports start with its first purchase, and count a store subscription from the period that was running. |

## Check the move

1. In a [test environment](https://palbase.studio/docs/palpay/cli#try-a-membership-in-the-simulator), buy, renew, cancel and refund with your new code.
2. Install the released app with a store test account, subscribe, then install the new build over it. The same access is there after sign-in, and **PalPay → Purchases** has one purchase.
3. Release. Watch **PalPay → Purchases** and your server's errors on the first day.
4. When Billing's page of subscriptions has no web subscription that renews, remove the `billing` calls and listeners.
