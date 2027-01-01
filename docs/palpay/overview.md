> The full documentation index: https://palbase.studio/llms.txt

# PalPay

PalPay handles orders and subscriptions through your existing Palbase client. Build your own screens and use the project's Palbase credentials. Every environment starts in the sandbox, where no money moves and no payment provider account is needed. The app uses the same calls for every supported payment provider. Existing [Payments](https://palbase.studio/docs/payments/overview), [Billing](https://palbase.studio/docs/billing/overview) and Wallet clients keep their current routes.

| In the app | What to use it for |
| --- | --- |
| `pb.palpay.payments` | Follow an order, start checkout on a tap and show the server's payment result. |
| `pb.palpay.monetization` | Fetch plans for a placement, redeem an offer, purchase a digital product or manage a subscription. |
| `pb.palpay` | Read the signed-in customer's grants, invoices, credits, quotas, coupons and payment profile. |

The examples use the `pro` entitlement, `tokens` credits and a placement called `upgrade`. Use the identifiers in your own catalog. See [iOS](https://palbase.studio/docs/ios/palpay) and [Android](https://palbase.studio/docs/android/palpay) for native store purchases.

Use the [Palbase CLI](https://palbase.studio/docs/palpay/cli) for setup, operations and reports. If you want to publish a paywall without releasing a new app, follow [Purchase screens](https://palbase.studio/docs/palpay/purchase-screens). Apps using custom UI can keep observing the same offer and customer state.

## Create one order on your server

Use your own authenticated order endpoint to calculate the amount, currency and payer. The example takes a server-issued guest reference and a saved idempotency key. The amount is in minor units. In TRY, `100000` means ₺1,000.

```ts
import { createServer } from "palbase/server";

export function shop(
  url: string,
  secretKey: string,
  savePayment: (order: string, payment: string) => Promise<void>,
) {
  const merchant = createServer({ url, secretKey }).palpay;
  return async (orderRef: string, guest: string, idempotencyKey: string) => {
    const { payment, checkout } = await merchant.payments.create({
      order_ref: orderRef,
      currency: "TRY",
      amount: 100000,
      payer: { kind: "guest", reference: guest },
    }, { idempotencyKey });
    await savePayment(orderRef, payment.id);
    return checkout;
  };
}
```

Keep the payment ID with your server's order and send only `checkout` to its buyer. Preserve the same reference and key if the request times out. A different amount needs a new decision by your server and buyer. Keep the checkout private, including in logs and analytics.

## Observe before confirming

Use `palbase apps:sdkconfig "$APP_SLUG" -P "$PROJECT_ID" -E "$ENV_REF" --non-interactive --json` to read your registered app's configuration at build time. Pass `url` and `publishable_key` to `createClient` as `url` and `publishableKey`. Keep the CLI session and all secret keys on the build host. See [terminal setup](https://palbase.studio/docs/palpay/cli) for the project and environment checks.

Call `watchOrder` once when the checkout loads. Connect `start` to the buyer's confirmation button and `close` to the screen's cleanup.

```ts
import { createClient, type PalPayCheckout, type PalPayPaymentState } from "palbase/web";

export function watchOrder(
  pb: ReturnType<typeof createClient>,
  checkout: PalPayCheckout,
  draw: (payment: PalPayPaymentState | undefined, error: unknown) => void,
) {
  const { payments } = pb.palpay;
  const order = payments.observe(checkout);
  const close = order.subscribe(({ data, error }) => draw(data, error));
  return { close, start: () => payments.start(checkout) };
}
```

When the app restarts, have the server return the existing checkout to the same buyer. Keep the order associated with that buyer on your server. Both `payments.start` and `payments.confirm` confirm the order. Choose one for each tap. A redirect is a separate action in your interface.

- Show a loading state until the first result arrives. Treat a read error as an unknown result. Keep the order reference for recovery.
- Label test orders using the checkout response. The `mode` field is `simulator` for a built-in simulation, `provider_test` for a provider sandbox and `live` for a real payment. It follows the original order through retries and refunds. Older servers can omit this field. Leave the mode unknown in that case. Use the payment status to decide whether the charge succeeded.
- Show the buyer the next step from the verified `next_action`. For an HTTPS redirect, let the buyer continue to the hosted page. A return to the shop only resumes the order. Never accept a payment status from the return URL.
- `authorized` reserves funds. `paid` confirms capture. Your backend can read the payment with `merchant.payments.get(id)`. Check the project, order reference, currency and amount before fulfilling once.
- A refund has its own reference and idempotency key. Make it from the server with `merchant.payments.refund(id, { reference, amount }, { idempotencyKey })`. Follow the result to completion. The order's `refunded` field tracks principal. For installments, `installment_returned` tracks the financing charge returned separately. While the buyer's bank disputes the payment, what it holds cannot be refunded: the answer is `409 payment_disputed` until you win the dispute.

## Show card fields in the web shop

For a card order, your server can set `preferences: { presentation: "embedded" }` when it calls `payments.create`. Use `"custom"` to place the contact field, payment field and a button separately when the payment method supports it. A channel that requires a complete form keeps its own controls. With no presentation preference, the browser link remains the default. A simulated order keeps its usual confirmation step.

After the buyer starts checkout, watch for `requires_action` and `next_action.presentation`. Pass empty HTML elements for the provider's fields. Your app chooses the layout and never reads the card number or security code.

```ts
import { createClient, type PalPayCheckout, type PalPayPaymentState } from "palbase/web";

export async function showFields(
  pb: ReturnType<typeof createClient>,
  checkout: PalPayCheckout,
  state: PalPayPaymentState,
  payment: HTMLElement,
  contact: HTMLElement,
  signal: AbortSignal,
  enableButton: (enabled: boolean) => void,
  showPending: () => void,
) {
  if (state.status !== "requires_action" || !state.next_action?.presentation) return;
  return pb.palpay.payments.mount(checkout, state.revision, {
    payment, contact, signal,
    onChange: ({ canSubmit }) => enableButton(canSubmit),
    onSubmitted: showPending,
  });
}
```

- Mount once per payment revision. Abort the signal when the screen closes. The SDK releases the fields on a new revision or account change.
- In a custom layout the `payment` container holds the wallets' buttons (Apple Pay, Google Pay, Link) above the card fields, and hides them on a device with no wallet. A wallet's payment confirms the same order once, without the card fields, and calls `onSubmitted` like your button does.
- Start with a disabled button. Show it only when the returned object has a `submit` method. Call that method on a tap. An embedded form already contains its own button.
- Keep watching the same payment after submission. If the result is unclear, check its latest state before offering another action. Show success only after PalPay confirms it.
- If your page sends a `Content-Security-Policy` header, let it frame the provider. Stripe's fields need `https://js.stripe.com`, `https://*.js.stripe.com`, `https://checkout.stripe.com` and `https://hooks.stripe.com` in `frame-src`. iyzico's form turns into the page of the buyer's own bank for 3D Secure, at any bank's address, so it needs `frame-src https:`.
- When the container is narrower than `minimumWidth` in CSS pixels or a form cannot load, offer the existing `next_action.url`. The buyer can continue the same attempt in the browser, including from a native app. Measure a container whose width stays the same when its contents are hidden. Check it again on rotation.
- Your shop can display the configured logo around the form. Stripe accepts the logo on its hosted page and applies the colors to embedded Checkout. For custom fields, your app controls the surrounding layout and colors.

Apps integrating provider controls directly can use `payments.form(checkout, state.revision)`. Keep this short-lived response in memory. Never send it to logs, analytics or storage.

## Know your part in card security

Whoever sells to people who pay by card has duties under PCI DSS, the card networks' security standard, also when a provider takes the card. Your bank or your payment provider decides which self-assessment you fill in. What you owe depends on where the buyer types the card.

| Where the card is typed | Whose page it is | What it means for you |
| --- | --- | --- |
| A page of Stripe or iyzico the buyer is sent to | The provider's | You host no card field. This usually calls for the shortest self-assessment, SAQ A. |
| Card fields shown inside your own web shop | The fields are the provider's, the page around them is yours | SAQ A also asks you to confirm that your page is protected against script attacks. |
| An iyzico subscription | Palbase's: iyzico's form runs in a page Palbase serves for it alone | You host no card field. Tell your bank that iyzico and Palbase both take part. |
| A field you build yourself, even for the first digits of a card | Yours | Your page handles card data. Expect a longer self-assessment. |

- PalPay takes no card number, expiry date or security code in any request, and none of its records holds one. Records can show a card's brand and last four digits as the provider reports them.
- On a page with card fields, load only the scripts you need, name them in a `Content-Security-Policy` header and watch for changes to them. A browser link to the provider's page avoids this work.
- `payments.installments` accepts the first six or eight digits of a card. Ask for them only in a flow your bank has approved. iyzico's own form shows the installments without it.
- Put no secret in `return_url` or `cancel_url`. Whoever holds the address of a recent payment's return page can follow it.
- Support covers a card number a person writes in a message, a form answer or a note, except for its last four digits. It cannot read one in an attached picture.

## Bill a company from your server

Charge a company you keep an account for: its seats, or what it used in a month. The company goes by your own ID for it, so nobody has to be signed in. Save a card on PalPay's page first, then issue an invoice and ask the card for it at once.

```ts
import { createServer } from "palbase/server";

export function billing(url: string, secretKey: string) {
  const { companies, invoices } = createServer({ url, secretKey }).palpay.customers;
  return {
    // Once, when the company joins: its invoices are made out to this name.
    add: (company: string, name: string, email: string) => companies.updateProfile(company, { name, email }),
    // Send the company's administrator to the address this returns.
    async cardPage(company: string, attempt: string) {
      const { next_action } = await companies.addMethod(company, { currency: "USD" }, { idempotencyKey: attempt });
      return next_action.url;
    },
    // One reference is one invoice, however many times it is asked for.
    charge: (company: string, reference: string, cents: number) =>
      invoices.issueCompany(company, {
        reference,
        currency: "USD",
        lines: [{ description: "Seats", unit_amount: cents }],
        pay: true,
      }, { idempotencyKey: reference }),
  };
}
```

A card that declines, or a company with none, is a 402 whose body carries the open invoice. Ask again with `invoices.pay`. `companies.portal` opens the page where the company changes its cards and reads its invoices.

`currency` picks the account you chose for payments in it. Name one with `channel` instead when you have several. In a test environment with no account connected, PalPay keeps the card and the invoice itself: its page offers a card that pays and one that is declined, so you can try both before you connect anything. Real payments need [an account of yours](#connect-your-own-account) or [a shop Palbase opens](#let-palbase-open-your-shop).

## Take real payments

An environment takes test payments from its first day, and real ones beside them once you open them. Your apps and server run the same code for both, with the same project keys. PalPay decides which a purchase is, so there is no mode to pass and nothing to switch in a release.

Who buys decides it. Everybody pays with real money once it is open, except the people on your **test list**, who go on with test payments in the same app. Add a person's Palbase user ID or PalPay customer ID under **PalPay → Settings → Digital purchases**. A request about an existing order, subscription or customer finds the one it names, whichever it is.

The shortest way is to [have Palbase open your shop](#let-palbase-open-your-shop): real payments open with it. With a Stripe or iyzico account of your own:

1. In Studio open **PalPay → Settings** and choose **Real payments** at the top of the page. [Connect a live account](#connect-your-own-account) there and choose the currencies it takes. An App Store or Google Play app you [connected](https://palbase.studio/docs/palpay/cli#connect-a-new-app) serves both already.
2. Under **Real payments** choose **Start accepting payments**. PalPay asks each live account whether it can take payments first and says what is missing.

The same place says what Palbase takes of your real sales, if anything. It is a line on the project's Palbase bill: nothing comes out of a sale, and what you give back to a buyer takes its part of the commission with it. A sale owes the rate of the moment it is paid, on what the buyer paid with tax. Stripe's, iyzico's and the stores' own fees are separate. A month (UTC) whose sales stay below the free amount named there owes nothing. One that comes to it owes the commission on all of its sales. The amount counts what every way of paying sold in all the project's environments, in US dollars at the European Central Bank's rate of the day.

You open real payments without a card while your months are free. Palbase mails the organization's owners and admins once a month's sales come to 80% of the free amount. A project that has owed a commission, or whose months are not free, needs a card on its organization's payment account: without one, or once a Palbase charge has been unpaid for 7 days, no new real order or subscription starts, and renewals go on.

Nothing you tested is moved or deleted, and your catalog, purchase screens, offers, settings and store apps serve both. What you change in them changes for both at once.

- Reports, payments and customers show the real ones once those are open. Choose **Test payments** at the top of a page to see the others. A server that lists or reports takes `sandbox: true` or `sandbox: false` for the same choice.
- Every event your server receives says which it is of, in `sandbox`. A catalog, screen or setting that changed is of neither and has no such field.
- A live account takes live keys alone and a test account test keys alone. The answer names the mismatch, `test_key_in_live` or `live_key_in_test`. The simulator works on test payments alone.
- Coupons are copied once, unused, when you first open. From then on each side has its own, and so do marketplace sellers.
- App Store and Google Play purchases are recorded as their store signed them. A purchase paid with real money is a real one even when a person on your test list made it, and their app shows its access once they leave the list. A test purchase by App Review or TestFlight carries `sandbox: true` and stays out of your reports.
- To stop, choose **Pause new payments**. No new real order or subscription starts until you resume. Renewals, refunds and results go on.

`merchant.getSettings()` answers with `live_state`: `closed`, `active` or `paused`. It is there to be shown; your code has nothing to decide by it. While `live_blocker` is `live_unavailable`, real payments are not open on Palbase yet and testing works as described here.

## Let Palbase open your shop

You need no account at Stripe or iyzico, no key and no dashboard. Say who sells, and Palbase opens the shop at the provider. The money of every sale goes to the bank account you give.

```sh
palbase palpay:go-live --file - < shop.json
```

`shop.json` says who the business is. `palbase palpay:schema palpay:merchant:apply` prints every field. For a company in Estonia:

```json
{
  "country": "EE",
  "currency": "EUR",
  "business_type": "company",
  "site": "https://shop.example",
  "activity": "Handmade cups, sold online",
  "details": {
    "name": "Workshop",
    "email": "owner@shop.example",
    "phone": "+3725123456",
    "category": "5719",
    "iban": "EE382200221020145685",
    "company": {
      "name": "Workshop OÜ",
      "tax_number": "12345678",
      "address": { "line1": "Telliskivi 60", "city": "Tallinn", "postal_code": "10412", "country": "EE" }
    },
    "people": [{
      "first_name": "Mari", "last_name": "Tamm", "email": "owner@shop.example", "phone": "+3725123456",
      "birth_date": "1990-04-12", "title": "CEO", "representative": true, "director": true, "owner": true, "share": 100,
      "address": { "line1": "Telliskivi 60", "city": "Tallinn", "postal_code": "10412", "country": "EE" }
    }],
    "people_complete": true
  }
}
```

- **The bank account.** `iban` is the account the shop is paid to. In a country without IBANs give `bank_account` instead: `{ "account_number": "000123456789", "routing_number": "110000000" }` in the United States. `routing_number` is the sort code in the United Kingdom, the transit and institution numbers in Canada, and the BSB in Australia.
- **The owner agrees once.** Stripe's page opens. The person who may bind the business enters the code sent to their phone and agrees to Stripe's terms. For a real shop Stripe may also ask who they are: they show an identity document and take a selfie on the same page, so have the document and a phone at hand. What you left out of the file is asked for there. If somebody else is the owner, add `--out <new file>` and send them the address in it: it works once.
- **Then you are live.** Once Stripe has verified the business, the shop takes every payment and subscription no account of yours takes, and real payments open. Your app and server stay as they are. If Stripe needs longer, the shop opens by itself later. Run `palbase palpay:go-live` again to see where it is, or read `palpay:merchant:application`.
- **You are the seller.** The provider's fee, refunds and disputes come out of your shop's money, and the rest is paid to your bank. The buyer's statement names your shop. The tax of a sale is [yours](#know-who-pays-the-tax).
- **The details go to the provider and are not kept by Palbase.** A detail it refuses is named in the answer, such as `/details/iban`: correct it and run the command again.
- **What you left out is named too**, in `missing_details`. Run the command again with the whole file until nothing is missing, or leave the rest to the owner. What you gave and Stripe could not verify is in `unverified_details`: correct a mistake the same way. Where nothing is wrong, sending it again changes nothing, and the owner proves it with a document on their page. Once their page was made, the shop's details are theirs to change: a request with other details answers `shop_details_closed`.
- **The shop lives in Studio.** **PalPay › Shop** shows its owner what Stripe asks for, the business details and the bank account to edit, the balance and Stripe's invoices. Stripe sends a code to the owner's phone before it shows or changes anything: an API key cannot move the shop's money to another account. What Stripe warns of is also at the top of PalPay's overview, and its e-mails to the owner lead to the same page. Answer them there: a shop that does not may be stopped.
- **Try it first.** `--sandbox` opens a test shop in the same steps.

A project has one shop for test payments and one for real ones. When a shop may not sell for a while, new sales stop, and its refunds and disputes go on.

### A shop in Türkiye

Palbase opens test shops in Türkiye, and no real ones yet: ask with `--sandbox`, or `merchant_unavailable` answers. To take real payments there today, [connect an iyzico account of your own](#connect-your-own-account).

For a business in Türkiye, use `"country": "TR"` and `"currency": "TRY"`. The shop is opened at iyzico, at once and with no page for its owner. Everything iyzico asks for has to be in the file:

| Business | `business_type` | What `details` needs beside `email`, `phone` and `iban` |
| --- | --- | --- |
| A company | `company` | `company` with `name`, `tax_number`, `tax_office` and `address` |
| A sole trader | `individual` | `company` with `name`, `tax_office` and `address`, and one of `people` with `first_name`, `last_name` and `identity_number` |
| One person | `individual` | One of `people` with `first_name`, `last_name`, `identity_number` and `address` |

It takes one-time payments in lira, in installments too. iyzico offers subscriptions to its own merchants alone: to sell them, [connect an iyzico account of your own](#connect-your-own-account). To change the bank account of a shop in Türkiye, write to Palbase support.

## Connect your own account

The simulator needs no account: a membership, or a purchase your server starts, opens a test page where you choose a card that pays or one that is declined. To take payments with your own Stripe or iyzico account, open **PalPay → Settings → Payment accounts** in Studio, choose the currencies it takes and choose **Connect**. Test payments take test keys and real payments live ones, each under its own choice at the top of the page. From the terminal:

```sh
palbase palpay:connect stripe
palbase palpay:connect iyzico
```

Both open a page that works once, for 30 minutes. Only the page sees the keys. If someone else holds the account, send them the private link from Studio, or write it to a file with `--out`. Once the keys are confirmed, the account takes payments and subscriptions in the currencies you chose.

- **Stripe.** Choose **Create the key in Stripe** on the page. Stripe's form opens with the permissions below already chosen. Review them, create the key and paste it into the page. PalPay then adds its notification address to your Stripe account.
- **iyzico.** Paste the API key and the secret key from **Firma Ayarları → API Anahtarları**. The page then shows the notification address to enter in the panel. iyzico turns subscriptions on for a merchant apart, as its **Abonelik** service. Without it the account takes payments only, and the page says so. Ask iyzico for the service, then connect the account again.

EUR, GBP and USD go to Stripe and TRY to iyzico unless you choose otherwise. A currency another account already takes stays there until you choose to move it. Orders and subscriptions that are already open always finish on the account they started with.

With your own account you are the seller. The money, the provider's fees, refunds and disputes are between you and the provider, and all of a sale is yours. A commission of Palbase's, where your project has one, is on its [Palbase bill](#take-real-payments).

For new keys of the same account, open the account in Studio and choose **Enter new keys**, or run `palbase palpay:connect stripe --renew <connection id>`. The notification setup and the currencies stay. An account you archived comes back when you connect it again.

### What the Stripe key may do

The page asks Stripe for a restricted key with these permissions. If you make the key yourself, open **Developers → API keys → Create secret key**, choose **Sharing with a third-party service** and then **Custom permissions**. Grant the permissions for the features you use and leave unrelated permissions at None. A key can connect even if a feature has insufficient access. Stripe then refuses the call that needs it when a buyer pays, a period renews or a dispute is answered. The purchase's history shows that work waiting with `reason: account_unavailable`.

Work the provider refused is not lost. PalPay asks for it again by itself, at least every 15 minutes, and at once when you enter new keys. Subscribers keep what they paid for meanwhile. A checkout the provider never opened ends after 30 minutes. `refused_requests` on the connection counts the payments, refunds and subscriptions that wait.

| Permission | Access | Stripe resource | What PalPay does with it |
| --- | --- | --- | --- |
| `connected_account_read` | read | Accounts | Read which account a live key is of, its country and its currency, when it is connected. A live key does not connect without it. |
| `checkout_session_write` | write | Checkout Sessions | Open Stripe Checkout for a payment, a subscription or a card to save, and read what was paid. |
| `customer_write` | write | Customers | Make and keep a buyer's Stripe customer and tax IDs, and the one a sandbox test clock runs for. |
| `setup_intent_read` | read | Setup Intents | Read the card a buyer saved. |
| `customer_portal_write` | write | Customer portal | Open the customer portal for a buyer. |
| `payment_intent_write` | write | PaymentIntents | Capture or cancel a held payment, and read a paid period's payment. |
| `payment_method_write` | write | PaymentMethods | Read the cards a buyer saved, and remove one. |
| `charge_write` | write | Charges and Refunds | Refund a payment, and read its charge and refunds. |
| `balance_read` | read | Balance | Read the fee and net of a payment. |
| `dispute_write` | write | Payment Disputes | Read a payment's disputes and submit evidence. |
| `subscription_write` | write | Subscriptions | Read, change and cancel a subscription. |
| `plan_write` | write | Prices | Make the price of the plan a subscriber moves to. |
| `tax_settings_read` | read | Tax Settings | Optional. Check whether Stripe Tax setup is pending after Stripe rejects an automatic-tax invoice. |
| `invoice_write` | write | Invoices | Read a subscription's periods and issue, pay or void a company's invoice. |
| `coupon_write` | write | Coupons | Make the coupon an offer's discount is. |
| `webhook_write` | write | Webhook Endpoints | Make the endpoint the account's notifications are sent to when it is connected, and keep it up to date. |
| `billing_clock_write` | write | Test Clocks | Move a sandbox subscription through its periods (a test key alone). |

### Recover a blocked invoice

A denied invoice read or write puts the invoice in review and stops automatic retries. Look up the original invoice with `palbase palpay:companies:invoices <company-id> --json`. Match the reference before continuing.

- For `invoice_read_permission_required` or `invoice_write_permission_required`, check the connection's Invoices access in the same Stripe account and mode.
- For `invoice_tax_setup_required`, complete Stripe Tax setup for that account. PalPay reports this code only if Stripe confirms pending setup. Without Tax Settings read access a rejected draft can return `invoice_setup_refused` instead.

After correcting the account, run `palbase palpay:invoices:sync <invoice-id> --idempotency-key <repair-id> --yes --json`. Check the resulting status and payment ID before requesting payment. A sync can finish issuing a draft. If the draft's retry window has expired, reconcile it with Stripe before issuing another invoice.

### Stripe Connect permissions

A marketplace pays its sellers' shares out of its own Stripe account. Set each permission in the indicated column of the restricted key. Enable only the operations you use.

| Stripe column | Permission | Access | Resource | Operation |
|---|---|---|---|---|
| In your account | `connected_account_write` | write | Accounts | Register a seller and read its permissions. |
| In your account | `account_link_write` | write | Account Links | Open hosted onboarding. |
| In your account | `transfer_write` | write | Transfers | Pay a marketplace seller and reverse a transfer on a refund. |
| In connected accounts | `payout_read` | read | Payouts | Read the seller's payouts. |
| In connected accounts | `balance_read` | read | Balance | Match a transfer to a payout through the seller's balance transactions. |

The seller's balance shows `bank_paid` once the transfer matches a payout that Stripe reports as paid. Without a match, the transfer stays `unconfirmed`. For a dispute, [check the original payment and follow the case](https://palbase.studio/docs/palpay/cli#follow-a-stripe-dispute).

An iyzico marketplace needs no additional permissions for payout reporting. PalPay checks iyzico's report every six hours. A seller's share stays `unconfirmed` until the report includes the item's full seller amount. The payout follows the marketplace's schedule after approval.

### Wallets

Stripe offers Apple Pay and Google Pay when the wallet is enabled under **Settings → Payment methods** in the Stripe account and the buyer's device and browser can pay with it; a wallet that is off there is offered nowhere. On Stripe's hosted page that is all it takes. When your web app shows the card form in its own page (`preferences.presentation` `embedded` or `custom`), link the connection with its `publishable_key` and register every domain that shows the form in the Stripe Dashboard under **Settings → Payment method domains**, in the sandbox too: without the registration Stripe offers no Apple Pay, Google Pay or Link there. A custom form shows the wallets' buttons above the card fields. In a [shop Palbase opened](#let-palbase-open-your-shop), wallets are offered on Stripe's hosted page, with nothing to set up. A form in your own page takes cards alone there.

## Know who pays the tax

Who owes the tax on a sale, and who gives the buyer an invoice for it, depends on who sells.

| Sold through | Who charges and pays the tax | The buyer's invoice |
| --- | --- | --- |
| App Store | Apple, in the [countries it lists](https://developer.apple.com/help/app-store-connect/manage-tax-information/provide-tax-information/). You in the others. | Apple's receipt |
| Google Play | Google, in the [countries it lists](https://support.google.com/googleplay/android-developer/answer/138000). You in the others. | Google's receipt |
| Your Stripe account, or a shop Palbase opened at Stripe | You | Yours to issue |
| Your Stripe account, with `web_tax` `managed` | Stripe | Stripe's |
| Your iyzico account, or a shop Palbase opened at iyzico | You | Yours to issue, in Türkiye as an e-Arşiv or e-Fatura |

PalPay issues no tax documents. For the ones you owe, `palpay.payment.paid` tells your server of each payment and **PalPay → Finance** downloads the ledger for your accountant. Ask them what you owe in each country you sell in.

An invoice you send a customer through Stripe is yours too. It carries tax only when you send it with `automatic_tax`, which needs Stripe Tax set up in your account. On Stripe's page a buyer may choose to pay it in their own currency. PalPay's record and refunds stay in the invoice's.

### Have Stripe pay it

With [Managed Payments](https://docs.stripe.com/payments/managed-payments) Stripe is the seller to your web buyers. It works out the tax of the buyer's country, charges it, pays it and sends the invoice. Stripe takes a fee of its own for this, on top of its payment fees.

1. Connect your Stripe account [with a key](#connect-your-own-account). Managed Payments does not work through the Stripe App.
2. Turn it on in the Stripe Dashboard under [**Settings → Managed Payments**](https://dashboard.stripe.com/settings/managed-payments).
3. Give each product sold on the web a tax code Stripe [takes](https://docs.stripe.com/payments/managed-payments/eligibility#product-tax-code-requirements), in the catalog's `channels.web.tax_code`. `txcd_10103000` is software as a service for personal use.
4. Choose **PalPay → Settings → Digital purchases → Tax on web sales → Stripe charges and pays it**. From a server, set `web_tax` to `managed` in the monetization settings.

PalPay refuses a setup that Stripe would refuse at the first sale: `tax_code_missing` names the products without a code, and `managed_payments_needs_key` names a currency your catalog is sold in that goes to iyzico or to an account connected through the Stripe App. Whether Managed Payments is on in your account, only a sale can tell. When Stripe refuses one, nothing is sold and the reason is `managed_payments_refused`: turn it on, or choose another tax code. Try one purchase with your test account first. The simulator works out no tax.

A price says whether the tax is inside it, with `tax_behavior` in the catalog: `inclusive`, the buyer pays the amount, or `exclusive`, the tax is added to it. `tax_behaviors` says it for one currency. A price that says neither follows your Stripe account's setting. An offer carries the same in `tax`, so your page can say what is still to come.

- A payment's `amount` is what the buyer paid. Its `tax` is the part Stripe kept to pay, and is not in your proceeds. A refund gives its share of the tax back. A lost dispute does not.
- One-off orders you create with `POST /palpay/payments` and invoices to customers are not sold this way. They stay yours.
- Stripe may refund a buyer by itself, without asking you.

### Refunds made at Stripe

A refund made in the Stripe Dashboard, or by Stripe itself, is recorded in PalPay as one of the payment's, with `made_at_provider` and Stripe's refund id as its `reference`. It takes back what the sale gave, as a refund made in PalPay does. A person decides about it under **PalPay → Risk** when the sale was shared with a seller, was partly paid from a wallet, or filled a balance that has been spent since.

## Hear the provider's notifications

Every connection has a `webhook_url` (`palbase palpay:connections:get <id>`). [Connecting an account](#connect-your-own-account) sets it up at Stripe and shows it for iyzico. With the provider's notifications arriving there, PalPay learns a payment's outcome within seconds, also when the buyer never comes back to your page. Without them PalPay still reads each payment itself, only later. A notification counts only when it is signed for that connection: any other is answered with `404` and changes nothing. The connection's `last_notification_at` is the newest one PalPay accepted.

- **iyzico.** In the iyzico merchant panel open **Ayarlar → Firma Ayarları → İşyeri Bildirimleri**, turn on **Ödeme bildirimlerini gönder** and enter the `webhook_url`. iyzico signs its notifications (`X-IYZ-SIGNATURE-V3`) only once it has enabled signatures on the account: ask entegrasyon@iyzico.com, for the sandbox account and the live account each. An iyzico account has one notification address, so it notifies one connection. An account that sells subscriptions has a second section there, **İşyeri Abonelik Ödeme Bildirimleri**: turn on the successful (and, if you want them, the failed) subscription payment notifications with the same `webhook_url`, and link the connection with your merchant number (**Üye İşyeri Numarası**, on the same page) as `merchant_id`. iyzico signs a subscription notification with that number but does not send it, so without it PalPay cannot verify them and the subscription route reads `signed_hooks: false`.
- **Stripe.** The connection page adds the endpoint itself when the key has `webhook_write`. Without that permission, give it to the key and enter the key again. A Stripe account holds at most 16 endpoints: when all are taken, the page says so. Delete one you do not use in Stripe and enter the key again. PalPay looks at the endpoint once a day and whenever you enter keys: it adds the events PalPay has come to read since, and makes the endpoint again if it was deleted. To add the endpoint by hand, open the Stripe Dashboard and add a webhook endpoint at the `webhook_url` for events on your account with `checkout.session.*`, `payment_intent.*`, `refund.*`, `invoice.*`, `setup_intent.*`, `payment_method.*`, `customer.updated`, `customer.tax_id.*`, `customer.subscription.*` and `charge.dispute.*`, then link the connection again with its key and the endpoint's signing secret as `webhook_secret`. Events of other integrations on the same account are ignored.

## Show membership on another device

When upgrading the web SDK from 0.165.0 or earlier, replace `pb.palpay.state` with `pb.palpay` for customer reads and subscriptions. For example, call `pb.palpay.access("pro")` to check access. The payment and monetization APIs keep their existing paths.

Subscribe to `pb.palpay` when a view opens and call the returned function when it closes. With React, pass `pb.palpay.subscribe` and `pb.palpay.getSnapshot` to `useSyncExternalStore`. Both functions keep the same identity across account changes.

```ts
import { createClient, type PalPayAccess } from "palbase/web";

export function watchMember(
  pb: ReturnType<typeof createClient>,
  render: (access: PalPayAccess, waiting: boolean, tokens?: number) => void,
) {
  const pay = pb.palpay;
  return pay.subscribe((snapshot) => {
    const waiting = snapshot.status === "ready" && snapshot.data.subscriptions.some(
      ({ offer, state }) =>
        offer.product === "pro" && (state === "pending" || state === "review" || state === "past_due"),
    );
    render(pay.access("pro"), waiting, pay.credits("tokens")?.balance);
  });
}
```

In this catalog the `pro` product grants the `pro` entitlement. Only offer a new plan when `access` is `inactive` and `waiting` is false. If a renewal needs attention, let the customer review that subscription.

The view can display a verified entitlement even when a different device bought it. A pending transaction, a signed-out session or a read error must never trigger a second purchase. Enforce the same entitlement on the server. A refund withdraws rights from its own purchase. Another valid grant can still keep access active.

A provider collects a renewal after the new period has begun, Stripe about an hour later. Until it says how that went, the customer keeps their access, their limits and what is left of their credits, so a grant can end some hours after the period does, three days at most. If the payment fails or the subscription does not renew, they end at once. Meanwhile the subscription takes `cancel`, `resume` and `end`. Other changes answer 409 until the renewal is settled.

On the web, subscribe to `pb.palpay.monetization.offerings("upgrade")`. Present the returned plans with their current prices and terms. On confirmation, pass the selected plan to `pb.palpay.monetization.purchase(plan, { reference })`. Keep that reference for retries. If the payment page opens in your app's own tab, add `returnUrl` and `cancelUrl`: the buyer comes back there once they paid, or when they turned back. Each is a page of a web app registered in the project. Coming back proves nothing, so read the access from PalPay. If a coupon expires or the selected offer changes, stop and ask the buyer to review the new price. A mobile store purchase stays under its store's renewal and refund rules.

Keep the subscription active while the view is visible. Signing in can change which offers a customer sees. Publishing a catalog, editing a placement or publishing a [purchase screen](https://palbase.studio/docs/palpay/purchase-screens#update-an-open-screen) can also refresh a view. Only customer state confirms access.

## Decide what a product gives

A product of any kind can give entitlements, credits, or both, with several kinds of credit in one sale. `credits` holds the first kind and `more_credits` the others, each kind once:

```json
{
  "key": "dragon_chest", "type": "consumable",
  "entitlements": ["dragon_skin"],
  "credits": { "currency": "gems", "amount": 50 },
  "more_credits": [{ "currency": "gold", "amount": 2000 }],
  "plans": [{ "key": "chest", "price": { "currency": "EUR", "amount": 499 } }],
  "channels": { "ios": {}, "android": {} },
  "locales": { "en": { "name": "Dragon chest", "description": "50 gems, 2,000 gold and the dragon" } }
}
```

- **A `consumable`** gives its credits with every purchase. An entitlement it gives is kept, but a store does not restore a consumable: the customer has it back by signing in to the same account.
- **A `non_consumable`** is bought once, gives its credits once and is restored by its store. One the customer bought before your app sold through PalPay gives its entitlements and no credits, because no store says whether they were used.
- **A subscription** gives its credits every period. Each kind has its own `rollover`.
- **A refund** takes back what that sale gave and nothing else. An entitlement another sale gave too stays active. Credits already spent become a debt that the next credits pay first.

- **A sheet keeps its terms for a while.** What a customer saw in the App Store holds for a purchase within 24 hours of it, the time a parent has to approve it, and what they saw in Google Play for one within three days. A purchase the store dates later gives what your catalog says on that day. So does a plan change that waited for the renewal.

Existing [Billing](https://palbase.studio/docs/billing/catalog) projects sell one thing with each product: credits with a consumable, entitlements with a non-consumable, and one kind of credit. Billing refuses a catalog that asks for more.

## Bring a guest's purchases to their account

When a guest signs up, their purchases stay where they are: the account keeps the guest's ID. When a guest signs in to an account that already exists, link the two. Call `prepareGuestLink()` before you leave the guest's session and `linkGuest` once the account is signed in.

Everything the guest paid for moves, also when the account already has the same product. If both had a subscription of one product, both are in `subscriptions` and both renew, so show each with its own way to cancel.

What a guest got for nothing moves too, unless the account had the same. A person has an offer or a trial once, however many guests they were:

- **A free offer the account already used** ends as you link.
- **A trial the account already had** ends as you link, and costs nothing. On the web it is not renewed. A store goes on with it, and it gives its plan from the first payment on.
- **Rewards for ads** count for the person's day, so what is above [`--per-day`](https://palbase.studio/docs/ads/rewards#given-once) ends.

A purchase the guest is still paying is the account's too, from the moment you link. You do not have to wait for it or keep the guest signed in:

- **On the web**, it is in the account's `purchases` with the state `pending` or `review`, and the account can finish it. What it gives arrives when it is paid.
- **In a store**, for example while a parent has to approve it, it arrives when the store reports the payment.
- **In a store, with an offer the account already used**, the purchase is refused with `store_offer_used` and gives nothing. PalPay has Google Play cancel it and return the money at once. Apple returns the money when the buyer [asks for it](https://support.apple.com/118223), and renews the subscription until they cancel it. The first period paid in full then gives the plan, from the day it begins. An account that was switching plans in Google Play keeps the plan it had until the day it was paid to. See [refused purchases](#see-refused-purchases).
- **If the payment fails**, nothing is given.

After the link, a write with the guest's session answers `403 guest_closed`.

## Help a subscriber

Open a subscription under **PalPay**, **Purchases** in Studio, or send the action from your server. Who charges the subscription decides what support can do to it:

| Bought with | Extend | Stop the renewal | Refund and end |
| --- | --- | --- | --- |
| A card at Stripe | 1 to 365 days | `cancel` | Refund the payment, then `end` |
| A card at iyzico | No | `cancel` | Refund the payment, then `end` |
| Google Play | 1 to 365 days | `cancel` | `refund` |
| The App Store | 1 to 90 days | The customer, in their Apple account | The customer asks Apple |

```ts
import type { PalPayServer } from "palbase/server";

export async function giveDays(palpay: PalPayServer, id: string, days: number, event: string) {
  const { purchase } = await palpay.monetization.purchase(id);
  return palpay.monetization.manage(id, {
    action: "extend", days, version: purchase.version, event_ref: event,
  }, { idempotencyKey: event });
}
```

- **An extension is free.** The customer keeps their access, the period's limits and its credits until the new end, and pays for the next period then. A subscription that is ending, or whose payment failed, is not extended. Neither is one at Stripe whose next periods are still discounted, or a free trial from the App Store.
- **The App Store** takes a reason: `customer_satisfaction`, `service_issue` or `other`. Apple extends one customer's subscription at most twice a year.
- **A refund at Google Play** gives back the whole latest payment with `mode: "full"`, or the rest of the period with `mode: "prorated"`. Either ends the subscription at once. The account your Play Console let in needs **View financial data** and **Manage orders and subscriptions**.
- **The answer** is 200 once the provider or the store has done it. A 202 means that it was asked and has not answered yet: read the purchase until the entry in its `history` is no longer `pending`. A 409 says who can do it instead, or what the store refused.

### See refused purchases

A purchase made in a store with an offer its buyer had used gives nothing, so it is in no invoice and no report. **PalPay**, **Purchases** in Studio lists each one, and says what became of its money:

| Money | What it means |
| --- | --- |
| **Being returned** | PalPay asked Google Play to cancel the subscription and return the payment, and asks again until it answers |
| **Returned** | The buyer has the money back, or the free period has ended |
| **Not returned** | Google Play did not do it when asked. The reason is beside it |
| **The buyer asks Apple** | Only the buyer can ask Apple for the money |

The account your Play Console let in needs **View financial data** and **Manage orders and subscriptions** for this too. Without them the purchase is **Not returned**, with **Store permission** beside it. Google Play then cancels it and returns the money by itself after three days, because nobody acknowledged it. Your app must not acknowledge a refused purchase: Google Play then keeps the money until you refund it in Play Console.

A buyer can use the offer to switch from a plan that is still running. Google Play ends the old plan at the switch, also when PalPay refuses the new one. The buyer paid for the old plan, so PalPay keeps it going:

- **Until when**: the day Google Play says it was paid to. It does not renew after that, and nothing more is charged. **Plan kept** in the list names the plan and the day.
- **What goes back**: only what the switch cost. Your reports do not change.
- **What is not kept**: a free trial, a plan whose payment failed, and one that was refunded.
- **If the buyer buys another plan**: that one starts at once and counts alone. The kept plan runs on beneath it, and its day does not move. If the newer plan ends or is refunded before that day, the kept plan counts again until then. The list shows this as **Under a newer plan**.
- **The same plan again**: the buyer cannot buy the kept plan while it counts.
- **To give the old plan's money back**: refund its order in Play Console. The plan then ends at once.

### Move a subscriber to another plan

Your server can move a web subscription to another plan of the same product group. The buyer does not check out again, and the subscription keeps its ID. Two actions do it:

| | `plan` | `plan_now` |
| --- | --- | --- |
| Begins | With the next period | At once, with a full new period |
| Charges | Nothing now | The new plan's price, less what is left of the current period |
| Until then | The customer keeps the current plan. `next_plan` names the one to come | |
| Fits | A cheaper plan, or another period length | A dearer plan |
| Provider | Stripe and iyzico | Stripe |

```ts
import type { PalPayServer } from "palbase/server";

type Plan = { product: string; plan: string; quantity?: number };

export async function movePlan(palpay: PalPayServer, id: string, to: Plan, event: string) {
  const { purchase } = await palpay.monetization.purchase(id);
  return palpay.monetization.manage(id, {
    action: "plan_now", ...to, version: purchase.version, event_ref: event,
  }, { idempotencyKey: event });
}
```

Ask the customer first and show them both prices: `plan_now` charges the card the subscription is paid with.

- **To take a waiting change back,** send `plan` with the plan the subscription is on. While a change waits, seats, extensions and `plan_now` are refused with `plan_change_waiting`.
- **A declined card** answers 402 with `plan_payment_failed` or `plan_payment_requires_action`, and nothing changes.
- **`plan_now` needs a plan that costs more** than what is left of the period. A cheaper one answers `plan_costs_less`: send `plan`.
- **`plan_now` answers `plan_refused`** in a period you extended, or in which a change to a plan of another period was taken back. Stripe takes nothing off for what is left of it. Send `plan`, or wait for the next period.
- **What the earlier plan gave** ends with it: its access, limits and unused credits. Credits with `rollover: "all"` stay, but for those of the period `plan_now` cuts short: its rest is given back. Its invoices stay, and each names the `plan` it was for.
- **The earlier payment** pays for the new period too when `plan_now` took its rest off. Refund it in full, or lose a dispute over it, and the subscription ends. `plan_now` answers `period_refunded` while a payment of the current period is disputed or was given back.
- **A running discount** ends with `plan_now`. With `plan` the answer is `discount_running` until the discounted periods are over.
- **iyzico** moves a subscription only with its next period, and only to a plan of the same length.
- **Stripe** needs **Prices: write** on the connection's key. PalPay makes one price for each plan a subscriber moves to, so the plan appears among the products of your Stripe account. Without the permission the answer is `price_write_permission_required`: add it to the key in Stripe and ask again.

In the App Store and Google Play the customer changes plans in your app or in the store.

## Apply a referral discount

The inviter can read their own available discounts with `pb.commerce.myInvitationRewards()`. Apply a code to that customer's cart, then call `pb.commerce.getCart(id, { previewCheckout: true })`. Show the discount and total before asking the customer to approve.

Pass that cart to `pb.commerce.checkoutApproved` and keep the same idempotency key for retries. If the order is still `creating`, keep the order reference and wait for confirmation. With `cart_changed`, show the updated quote and request approval again. Only open `checkout.palpay` for a confirmed match on amount and currency. Keep the friend's order, contact details and payment session private.

An invitation is worth what the friend's order was. An order paid with test money rewards only an inviter on your test list. Nobody else gets a reward or a message for it.

A PalPay customer ID identifies a payment profile. Use the verified `user_id` on an event when you need an app member. It can be absent for guest or company transactions. Payment and access checks work independently of Analytics.

## Preview your checkout

Use the [terminal setup](https://palbase.studio/docs/palpay/cli) to select a sandbox and define `palpay_demo` and `work`. Read `palpay:settings:get` before writing. Supplying `appearance` replaces the whole design, including the logo. This example checks for a shop with the default design, sets two colors and verifies the saved values. Run it only when you intend to change the shop.

```sh
set -eu
palpay_demo palpay:settings:get > "$work/before-style.json"
jq -e '.sandbox and (.appearance == null)' "$work/before-style.json"
printf '%s\n' '{"appearance":{"accent":"#803B19","background":"#F2DDC9"}}' > "$work/appearance.json"
style_key=$(uuidgen)
palpay_demo palpay:settings:set --file "$work/appearance.json" --idempotency-key "$style_key" --yes > "$work/saved-style.json"
palpay_demo palpay:settings:get > "$work/current-style.json"
jq -e --slurpfile before "$work/before-style.json" '
  .show_brand == $before[0].show_brand and
  .appearance == {"accent":"#803B19","background":"#F2DDC9"}
' "$work/current-style.json"
```

Omit `appearance` to preserve the design when changing `show_brand`. Use `{"appearance":{}}` with a new key to return to the default design. For a public store logo, include a base64 PNG in `appearance.logo_png`. Keep it under 32 KiB with neither side over 512 pixels. Replacing or removing a logo closes its old address.

For an optional visual preview, open **PalPay → Settings → Checkout appearance** in Studio. Review the sample order. Select **Save appearance** to apply your changes, or select **Use defaults** and save to clear the design.

**Powered by PalPay** has a separate switch. Changing it keeps your colors and logo. The app controls its own layout. Stripe may adjust colors on its hosted checkout, and iyzico controls its card form. Required bank notices and verification remain visible.

## Check the result

Run `palpay:payments:get` to inspect attempts and refunds. Use `palpay:finance:summary` and `palpay:finance:ledger` to reconcile the result. You can also open the order in Studio. Compare commissions, provider costs, reversals and payouts in the same currency. A captured payment can still be awaiting settlement. Sandbox balances and test rates do not represent a bank payout or a commercial price.

When a store operator needs to connect a test app, issue a private setup link for its identifier. The link is single-use and scoped to that app. Keep the credentials on the setup page. Use separate sandbox notification endpoints. A local StoreKit test signature works only on the isolated development server.

### After a restore from a backup

If Palbase ever restores your environment's database from a backup, PalPay may no longer know orders and refunds made shortly before. The provider still does. PalPay compares each connected account with the database and starts no new charge until that is done.

- **A payment you hold answers `404`.** Create the order again with the same `order_ref`, amount and currency. PalPay finds the original charge and does not charge the customer again.
- **A refund is missing.** Request the same amount again for the same payment. PalPay finds the original refund and does not send another one.
- **A subscription is missing.** When the customer asks for the same plan again, PalPay looks for the one they already pay for. If it cannot prove that a subscription at iyzico is theirs, the purchase stays in `review` and nobody is charged.

`palpay:finance:ledger:audit` returns the progress in `restores` and everything still missing in `forgotten`. Studio shows both under **Ledger**. If you settle a missing movement at the provider yourself, open it there and remove it from the list. From then on the same order or refund counts as a new one.

## A customer's own data

People can ask what you keep about them, and ask you to delete it. PalPay's record is separate from [what auth holds](https://palbase.studio/docs/auth/users#a-users-own-data), so export both.

```sh
palbase palpay:customers --q usr_01J… --json                 # finds the PalPay customer ID
palbase palpay:customers:profile:get "$CUSTOMER_ID" --out profile.json
palbase palpay:customers:get "$CUSTOMER_ID" --out orders.json
palbase palpay:customers:state "$CUSTOMER_ID" --out access.json
palbase palpay:customers:invoices "$CUSTOMER_ID" --out invoices.json
palbase palpay:customers:methods "$CUSTOMER_ID" --out cards.json
palbase palpay:customers:credits "$CUSTOMER_ID" --out credits.json
```

The profile holds the name, email, phone and billing address. Cards are masked: PalPay never has the full number. Long lists come in pages; pass `next_cursor` as `--cursor` for the next one.

An order paid through iyzico also needs the buyer's identity number and address, which you send in `preferences.contact`. You can send them with every order: PalPay drops them when the account taking the order doesn't ask for them. Otherwise it keeps them encrypted only while the order can still open a payment page, and deletes them once it is paid or canceled. No address returns them.

When a user is deleted in auth, PalPay does the following:

- It deletes their profile, contact details and saved cards.
- It stops renewing their web subscriptions. A period already paid for runs to its end.
- It closes the Stripe payment pages they left open, so nobody can pay on one afterwards. A page at iyzico can't be closed: it ends by itself.
- It deletes the customer it made for them in your Stripe account, with their contact and cards. A payment still under way or a running subscription is waited for first.

Orders, refunds and invoices stay under a customer ID that no longer leads to the person, so your books still add up. What Stripe and iyzico keep about past payments stays in your account with them. Subscriptions bought in the App Store or Google Play are canceled by the customer in the store. For a customer without an account, use `palpay:customers:retire`.

Deleting an environment ends none of its subscriptions: those at your own Stripe or iyzico account go on charging, because you may be moving them elsewhere. If you aren't, end them first with `palpay:subscriptions:manage`. For 7 days Studio's **Environments** page can restore the environment with its payments; after that PalPay's records are gone, and your account with the provider has the only ones.
