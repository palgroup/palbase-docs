> The full documentation index: https://palbase.studio/llms.txt

# PalPay on iOS

Add `PalbasePalPay` to the app target from the same [Palbase package](https://palbase.studio/docs/ios/overview). Every environment has the [PalPay sandbox](https://palbase.studio/docs/palpay/overview). Use the app's existing `PalbaseClient`. Keep your views and your own navigation.

## Show the signed-in customer's access

Read `client.palpay` inside the SwiftUI view. Observation tracks the values the view uses. A purchase on another device, a renewal or a refund changes them after the server confirms it. The example catalog uses `pro` for access and `tokens` for usage credits.

```swift
import Palbase
import PalbasePalPay
import SwiftUI

@MainActor
struct Membership: View {
    let client: PalbaseClient

    var body: some View {
        let pay = client.palpay
        switch pay.access("pro") {
        case .loading:
            ProgressView()
        case .signedOut:
            Text("Sign in to see your plan")
        case .unavailable:
            Text("We couldn't check your membership")
        case .inactive:
            if let customer = pay.customer {
                let waiting = customer.subscriptions.contains { subscription in
                    subscription.offer.product == "pro" &&
                        (subscription.state == .pending || subscription.state == .review)
                }
                let needsPayment = customer.subscriptions.contains {
                    $0.offer.product == "pro" && $0.state == .pastDue
                }
                if waiting {
                    Text("Waiting for confirmation")
                } else if needsPayment {
                    Text("Check your renewal")
                } else {
                    Text("See available plans")
                }
            }
        case .active:
            Text("Pro is active")
            if let credits = pay.credits("tokens") {
                Text("Credits remaining  \(credits.balance)")
            }
        @unknown default:
            Text("Check your membership status")
        }
    }
}
```

Only show an upgrade when access is inactive and there is no pending order for this membership. If several plans can unlock Pro, check whether `offer.entitlements` contains `"pro"`. A pending credit pack should leave the membership state unchanged. Check the entitlement again on the server for protected operations. When the customer signs out, the same model clears their data.

## Let the buyer choose a StoreKit offer

Call `pb.palpay.monetization.resumePurchases()` once when your app starts if it sells through PalPay. It listens for unfinished purchases, family approval, refunds and changes to auto-renewal. It never presents a sheet on its own.

```swift
import Palbase
import PalbasePalPay

@MainActor
func plans(_ client: PalbaseClient) async throws -> [PalPayStorePlan] {
    let sales = client.palpay.monetization
    let menu = try await sales.offerings("upgrade", currency: "EUR", locale: "en").refresh()
    return try await sales.products(menu)
}

@MainActor
func buy(_ choice: PalPayStorePlan, reference: String, client: PalbaseClient) async throws -> String {
    let sales = client.palpay.monetization
    switch try await sales.purchase(choice, reference: reference) {
    case .cancelled:
        return "No purchase made"
    case .pending:
        return "Waiting for approval"
    case .purchased:
        return "Purchase verified"
    case .scheduled:
        return "Your plan changes at the next renewal"
    @unknown default:
        return "Check your purchases"
    }
}
```

PalPay checks the product type and the regular subscription period against the catalog. For example, a yearly StoreKit product linked to a monthly plan stays hidden. Check the product ID and renewal period in both catalogs before offering that plan again.

Use `name` and `displayPrice` from the store. `price` and `currency` are the same price as a number, to compare plans by. When `offer` is present, show its price, period, count and payment mode alongside the recurring terms. Hide unavailable products. If a promised offer is missing, stop and let the buyer review the options again.

A signed [App Store promotion](https://developer.apple.com/help/app-store-connect/manage-subscriptions/set-up-promotional-offers-for-auto-renewable-subscriptions/) must match the quoted offer ID, payment mode, duration and number of periods. PalPay compares the two StoreKit prices in the buyer’s storefront. If a local price point makes a discount cost as much as the renewal, the plan stays hidden. A trial must be free for the promised duration. StoreKit checks introductory eligibility separately.

Start `buy` from the purchase button. Persist one reference for that attempt, including retries. While `sales.store.isPresenting` is true, disable the action. If `sales.store.deliveryError` is present, let the buyer check the previous attempt. A plan change that the App Store applies at the renewal returns `.scheduled`: the current plan keeps its access until then, and the purchase's `nextPlan` names the coming one. The SDK finishes a transaction after server verification. A pending transaction grants no access on its own. Offer `try await sales.restore()` on a Restore Purchases action. It may require App Store authentication.

`sales.pendingPurchases` lists the requests that returned `.pending` during this sign-in, the latest one for each plan. SwiftUI follows it, so one view can show them all:

```swift
import Palbase
import PalbasePalPay
import SwiftUI

struct WaitingPurchases: View {
    let client: PalbaseClient

    var body: some View {
        let sales = client.palpay.monetization
        ForEach(sales.pendingPurchases) { request in
            HStack {
                Text("Waiting for approval  \(request.product)")
                Spacer()
                Button("Dismiss") { sales.dismissPendingPurchase(reference: request.reference) }
            }
        }
    }
}
```

A verified purchase removes its request. StoreKit may not report a declined one, so let the buyer dismiss the message. Dismissing it cancels nothing: a later approval is still delivered. The list never proves a purchase and does not block a new attempt.

On a shared device, the App Store account may hold purchases for more than one Palbase user. If all the receipts belong to another user, `restore()` throws a `PalbaseError` with code `store_other_account`. Ask the buyer to sign in with the account they used for the purchase. When a restore also verifies this user's receipts, it returns their updated state. A verification or network failure still reaches the caller.

## Sell on the web from a Mac or an iPhone app

`openWebCheckout` opens a web plan's payment page in the browser for the signed-in buyer. Apple decides where an app may do that. An App Store app may in the United States storefront, beside In-App Purchase ([App Review Guideline 3.1.1(a)](https://developer.apple.com/app-store/review/guidelines/#in-app-purchase)). A Mac app you hand out yourself may everywhere. Show the button only while `canOpenWebCheckout()` is true.

```swift
import Palbase
import PalbasePalPay

@MainActor
func webPlans(_ client: PalbaseClient) async throws -> [PalPayAPI.OfferingPlan] {
    let sales = client.palpay.monetization
    guard await sales.canOpenWebCheckout() else { return [] }
    return try await sales.offerings("upgrade", currency: "EUR", channel: .web).refresh().plans
}

@MainActor
func buyOnTheWeb(_ plan: PalPayAPI.OfferingPlan, reference: String, client: PalbaseClient) async throws {
    try await client.palpay.monetization.openWebCheckout(plan, reference: reference)
}
```

The browser brings the buyer back at `<bundle>://palbase/checkout?result=success`, or `result=canceled` when they turned back. Add the app's bundle id as a URL scheme in Xcode, and register the app in the project. Coming back proves nothing: the view above shows the access as soon as PalPay has confirmed the payment, whether or not the buyer returns.

Keep one reference for an attempt and its retries. A sale of the simulator has no page: confirm it from the [terminal](https://palbase.studio/docs/palpay/cli#try-a-membership-in-the-simulator). To let buyers change their cards or billing details, open the address of `client.palpay.payments.portal(currency: "EUR", returnURL:)` and name an address of the same scheme there.

## List the customer's invoices

`invoices` reads one page, newest first. Pass the page's `nextCursor` as `cursor` for the next one, until it is `nil`. Add `purchaseId` to read a single subscription's invoices. An invoice's `mode` tells a live sale from a store test.

```swift
import Palbase
import PalbasePalPay

@MainActor
func allInvoices(_ client: PalbaseClient) async throws -> [PalPayAPI.Invoice] {
    var invoices: [PalPayAPI.Invoice] = []
    var cursor: String?
    repeat {
        let page = try await client.palpay.monetization.invoices(cursor: cursor, limit: 50)
        invoices += page.data
        cursor = page.nextCursor
    } while cursor != nil
    return invoices
}
```

## Present a published purchase screen

Add the optional `PalbaseUI` product from the same package. [Publish a paywall and attach it to a placement](https://palbase.studio/docs/palpay/purchase-screens) with the Palbase CLI. The example uses `workshop` and the same signed-in client as the rest of the app.

```swift
import Palbase
import PalbasePalPay
import PalbaseUI
import SwiftUI

struct Workshop: View {
    let client: PalbaseClient
    @Environment(\.dismiss) private var dismiss
    @Environment(\.locale) private var locale

    var body: some View {
        PurchaseScreenView(
            client.palpay.monetization.purchaseScreen("workshop", currency: "EUR", locale: locale.identifier(.bcp47)),
            onClose: { dismiss() },
            onResult: { if $0 == .purchased { dismiss() } }
        )
    }
}
```

The screen uses the SwiftUI locale to choose its language. Use the same language tag for placement targeting. StoreKit supplies the displayed price and currency.

Start `resumePurchases()` at app launch as described above. A visible screen follows new publications, reads the matching products and introductory terms from StoreKit, and reports the displayed edition. Provide your terms and privacy URLs when the design includes those links. Handle `.pending` by waiting for a verified update. The restore action checks the buyer's purchases. Observe `client.palpay` for access after a purchase, a restoration or a refund. For a custom interface, read `client.palpay.monetization.placement` directly.

Keep observing access while the screen is open. Dismiss it when the customer gains access, including after a purchase on another device. Closing a refund request leaves access unchanged. Use the verified customer state to decide when to show a refund or remove the benefit.

When `onResult` receives `.scheduled`, keep the current plan active and let the screen explain when the plan changes. Include `.scheduled` in exhaustive switches over `PurchaseScreenSource.Result`. The screen also explains `already_subscribed` and `store_other_account` in Turkish and English. The original error is available in `onError`.

## Create the products in App Store Connect

[Let PalPay write the published catalog](https://palbase.studio/docs/palpay/cli#write-the-catalog-to-the-stores), or create each product in App Store Connect yourself. Each plan, a one-time product's too, is a product whose ID is the product key and the plan key with a dot between them, such as `pro.month` or `coins.pack`.

## Check a sandbox build

For an iOS app, [register the test bundle](https://palbase.studio/docs/ios/overview#connect-the-app-to-the-project) and run `palbase apps:sync` followed by `palbase apps:sync --check` for that app. Use the same environment and bundle when [connecting the store from the CLI](https://palbase.studio/docs/palpay/cli#connect-a-new-app). App registration gives the client its public configuration. The separate store connection lets PalPay check transactions on the server.

First sign in to a Palbase test account. Observe the membership on two clients, grant a short test entitlement with `palpay:customers:access:grant` and revoke it with `palpay:customers:access:revoke`. This checks the signed-in account and SwiftUI updates independently of StoreKit.

For [Apple sandbox testing](https://developer.apple.com/help/app-store-connect/test-in-app-purchases/overview-of-testing-in-sandbox/), use a development-signed build on a physical device. Choose a scheme without a local StoreKit configuration file. Sign in to the test store with the sandbox account and open the published placement. Compare the product, price and offer with the system purchase sheet. After purchase, check the same customer with `palpay:customers:state`. Restore on the same account and check that the entitlement was granted once. Check a refund or revocation on the other client too.

To test a returning subscriber, let the first subscription end. Follow the campaign link, ask the buyer to apply the code and check both prices before purchase. After a new purchase of the same plan, check the new invoice, the coupon’s usage count and the previous invoices with the [PalPay CLI](https://palbase.studio/docs/palpay/cli). Restoring the purchase should leave all three unchanged.

## Try the same catalog in Simulator

Use [`palpay:storekit`](https://palbase.studio/docs/palpay/cli#try-native-purchases-on-a-simulator) to generate a StoreKit configuration from the published iOS plans. Use `--revision` to reproduce a specific catalog. Run `--check` without a revision to compare the file with the latest catalog.

Choose the generated file in the [local Xcode scheme](https://developer.apple.com/documentation/xcode/setting-up-storekit-testing-in-xcode). Start with one product. Check that StoreKit returns its identifier and localized price and can complete a local purchase. If `SKTestSession` fails to save the configuration, check the scheme and simulator runtime before changing the server connection.

For server verification on an isolated local Palbase sandbox, pin the public certificate for that test setup with `palpay:storekit:certificate`. If the signing certificate changes on a new simulator, check the new certificate and update the local connection before retrying. Keep the hosted sandbox scheme set to **None** under **StoreKit Configuration**. A local purchase checks the app and local server. Check Apple's delivery separately in the [sandbox build](#check-a-sandbox-build).

## Track a shop order

For an order using a server checkout, decode the checkout as `PalPayCheckout`. The model is observable. Keep it for the life of the screen.

```swift
import Palbase
import PalbasePalPay

@MainActor
func order(_ checkout: PalPayCheckout, client: PalbaseClient) throws -> PalPayPayments.Model {
    try client.palpay.payments.observe(checkout)
}
```

Read `model.value`, `model.error` and `model.isLoading`. Only the buyer's confirmation calls `try await client.palpay.payments.start(checkout)`. Returning to the app resumes the same order. Follow the [order flow](https://palbase.studio/docs/palpay/overview) to confirm the final outcome. Never put a checkout token or a signed App Store transaction in a return URL or in analytics.

Read `model.value?.mode` to label the order in SwiftUI. Use “Simulation” for `.simulator` and “Provider test” for `.providerTest`. Show a live payment label only for `.live`. Leave missing and unfamiliar values unclassified. Use the order status to decide whether the buyer has paid.
