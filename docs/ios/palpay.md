> The full documentation index: https://palbase.studio/llms.txt

# PalPay on iOS

Add `PalbasePalPay` to the app target from the same [Palbase package](https://palbase.studio/docs/ios/overview). During the pilot, the [PalPay sandbox](https://palbase.studio/docs/palpay/overview) runs in the designated test environment. Use the app's existing `PalbaseClient`. Keep your views and your own navigation.

## Show the signed-in customer's access

Read `state` inside the SwiftUI view. Observation tracks the values the view uses. A purchase on another device, a renewal or a refund changes them after the server confirms it. The example catalog uses `pro` for access and `tokens` for usage credits.

```swift
import Palbase
import PalbasePalPay
import SwiftUI

@MainActor
struct Membership: View {
    let client: PalbaseClient

    var body: some View {
        let state = client.palpay.state
        switch state.access("pro") {
        case .loading:
            ProgressView()
        case .signedOut:
            Text("Sign in to see your plan")
        case .unavailable:
            Text("We couldn't check your membership")
        case .inactive:
            Text("See available plans")
        case .active:
            Text("Pro is active")
            if let credits = state.credits("tokens") {
                Text("Credits remaining  \(credits.balance)")
            }
        @unknown default:
            Text("Check your membership status")
        }
    }
}
```

Only show an upgrade when access is inactive and the customer has no pending purchase. Check the entitlement again on the server for protected operations. When the customer signs out, the same model clears their data.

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
    @unknown default:
        return "Check your purchases"
    }
}
```

Use `name` and `displayPrice` from the store. When `offer` is present, show its price, period, count and payment mode alongside the recurring terms. Hide unavailable products. If a promised offer is missing, stop and let the buyer review the options again.

Start `buy` from the purchase button. Persist one reference for that attempt, including retries. While `sales.store.isPresenting` is true, disable the action. If `sales.store.deliveryError` is present, let the buyer check the previous attempt. The SDK finishes a transaction after server verification. A pending transaction grants no access on its own. Offer `try await sales.restore()` on a Restore Purchases action. It may require App Store authentication.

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
