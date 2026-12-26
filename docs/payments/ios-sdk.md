> The full documentation index: https://palbase.studio/llms.txt

# iOS SDK

`PalbasePayments` and `PalbasePaymentsUI` bring provider-agnostic card checkout (Stripe and iyzico), 3D Secure (`ASWebAuthenticationSession` + `WKWebView`), saved cards, BIN installments and the billing portal to iOS 18+ and macOS 15+ apps. A customer's closed-loop wallets, with CoreImage QR spend tokens, are `PalbaseWallet`'s and `PalbaseWalletUI`'s; a customer's subscriptions are `pb.billing`'s ([Billing](https://palbase.studio/docs/ios/billing)).

## Checkout state

Handle `PaymentResult.authorized` separately in exhaustive switches. It means the intent requires capture. Only `.completed` represents a successful payment. A change of buyer clears the current checkout. After an uncertain confirmation, the sheet checks the intent before another attempt. See [Checkout recovery](https://palbase.studio/docs/payments/checkout).

## Install

Add `https://github.com/palgroup/palbase-swift` (0.78.0 or later) and link `PalbasePayments` for headless checkout, plus `PalbasePaymentsUI` when you want Palbase's optional drop-in SwiftUI sheets; link `PalbaseWallet` and `PalbaseWalletUI` when the app shows the customer's wallets:

```swift
.package(url: "https://github.com/palgroup/palbase-swift", from: "0.78.0")
```

Attach `.palbasePayments(pb.payments)` (and, for the wallet's views, `.palbaseWallet(pb.wallet)`) once at the root of your SwiftUI hierarchy and forward payment return URLs via `.onOpenURL`:

```swift
import Palbase
import PalbasePayments
import PalbasePaymentsUI
import PalbaseWallet
import PalbaseWalletUI
import SwiftUI

struct ShopRootView: View {
    var body: some View {
        CheckoutScreen()
            .palbasePayments(pb.payments)
            .palbaseWallet(pb.wallet)
            .onOpenURL { url in
                _ = pb.payments.handleReturnURL(url)
            }
    }
}

struct CheckoutScreen: View {
    @State private var showCheckout = false
    @State private var status = ""

    var body: some View {
        VStack(spacing: 16) {
            Button("Pay Now") { showCheckout = true }
            if !status.isEmpty { Text(status) }
        }
        .paymentSheet(
            intentId: "pi_example",
            clientSecret: nil,
            isPresented: $showCheckout
        ) { result in
            switch result {
            case .authorized(let intent): status = "Awaiting capture \(intent.id)"
            case .completed(let intent): status = "Paid \(intent.id)"
            case .canceled: status = "Canceled"
            case .failed(_, _, _, let message): status = message
            case .processing(let intent): status = "Processing \(intent.id)"
            @unknown default: break
            }
        }
    }
}
```

## Headless API (`pb.payments`)

| Surface | Methods / Properties | What it does |
|---|---|---|
| Discovery | `capabilities(currency:channel:)`, `installments(amount:currency:bin:methodId:channel:)` | Reads active channel feature flags and Turkish BIN installment tables. |
| Checkout | `getIntent(_:clientSecret:)`, `confirm(_:options:)`, `submitOtp(_:challengeId:otp:clientSecret:saveMethod:)`, `present(_:options:)`, `waitForIntent(_:clientSecret:timeout:)` | Confirms server-created PaymentIntents, executes canonical `NextAction` (`redirect`, `embed`, `otp`), and awaits settlement over `payment_intent:<ref>:<id>` with zero polling. |
| Return links | `handleReturnURL(_:)`, `Payments.parseReturnURL(_:)` | Resumes in-flight `ASWebAuthenticationSession` or deep-link redirects. |
| Saved cards | `methods.list()`, `methods.add(channel:vault:phone:returnURL:cancelURL:)`, `methods.remove(_:)` | Lists, vaults (on a Stripe channel), and removes tokenized cards. |
| Billing profile | `profile.get()`, `profile.update(_:)` | Reads and updates buyer identity and address fields required by Turkish card processors. |
| Billing portal | `portal(returnURL:channel:)` | Opens a self-service billing portal session. A customer's subscriptions are `pb.billing`'s (PalbaseBilling): `customerInfo().subscriptions`, `cancelSubscription(_:)`. |
| Plugins | `register(_:)`, `unregisterPlugin(id:)` | Optional `PaymentMethodPlugin` extension slot for native wallets. |

Read `pb.wallet.balances`, `pb.wallet.isLoaded` or `pb.wallet.balance(for: "try")` inside a SwiftUI view. They share the current customer's wallet channel. While a new account loads, `isLoaded` is false and the balance list is empty. An empty list with `isLoaded` true means the customer has no wallets.

Use `balances()` or `balance(_:)` to fetch the latest amounts. Present the payment intent from `topUp(_:)` with `pb.payments.present`. The module also provides `createSpendToken(walletKey:maxAmount:currency:ttlSeconds:)`, `balancesUpdates` and `events`.

```swift
import Palbase
import PalbasePayments

func confirmAndPresent(intentId: String, clientSecret: String?) async throws -> PaymentResult {
    let caps = try await pb.payments.capabilities(currency: "TRY")
    let intent = try await pb.payments.confirm(
        intentId,
        options: ConfirmIntentOptions(clientSecret: clientSecret, saveMethod: caps.capabilities.savedCards)
    )
    return try await pb.payments.present(intent, options: PresentIntentOptions(clientSecret: clientSecret))
}
```

## Pay with iyzico

Check [merchant eligibility](https://palbase.studio/docs/payments/iyzico) first. For an approved Commerce channel, set `allowPayWithIyzico: true` on `PaymentSheet` or read `try await pb.payments.iyzicoSession(purpose: .commerce, channel: intent.channelKey)`. Offer `.link` to choose or change a method and `.reuse(sessionId: method.sessionId)` only for the method the buyer selected. Use `try await pb.payments.unlinkIyzicoSession(channel: channel)` to disconnect it.

Pass the reviewed snapshot and persist its approval key across retries. Call this function from the buyer's confirmation button after displaying the total, wallet share and remainder.

```swift
import Palbase
import PalbasePayments

func payApproved(_ reviewed: Payments.IntentView, choice: IyzicoChoice, key: String) async throws -> PaymentResult {
    let intent = try await pb.payments.confirm(reviewed, iyzico: choice, idempotencyKey: key)
    return try await pb.payments.present(intent)
}
```

Wallet funding needs its own approval. Query `.topUp` separately and pass `iyzicoIdempotencyKey` to `WalletTopUpSheet` only for an eligible top-up.

## Drop-in SwiftUI components (`PalbasePaymentsUI`)

Every component in `PalbasePaymentsUI` and `PalbaseWalletUI` keeps the card number and security code out of your app: the buyer types them in a form of the provider. Your bank decides which PCI DSS self-assessment applies to you. Each is styled with `PaymentAppearance` (`.paymentAppearance(...)`). The wallet's views — `SpendQRView`, `WalletTopUpSheet` — are `PalbaseWalletUI`'s, reading `pb.wallet` (PalbaseWallet):

```swift
import Palbase
import PalbasePayments
import PalbasePaymentsUI
import PalbaseWallet
import PalbaseWalletUI
import SwiftUI

struct WalletHubView: View {
    @State private var showTopUp = false

    var body: some View {
        VStack(spacing: 20) {
            if let wallet = pb.wallet.balance(for: "try") {
                Text("Available: \(PaymentFormatting.format(minorUnits: wallet.available, currency: wallet.currency))")
            }
            SpendQRView(walletKey: "try", ttlSeconds: 60)
            SavedCardsView()
            Button("Top Up") { showTopUp = true }
        }
        .sheet(isPresented: $showTopUp) {
            WalletTopUpSheet(walletKey: "try", currency: "TRY", presetAmounts: [10000, 25000, 50000]) { _ in
                showTopUp = false
            }
        }
        .paymentAppearance(PaymentAppearance(accent: .primary, cornerRadius: 12))
    }
}
```

## Related

- [Checkout & PaymentSheet](https://palbase.studio/docs/payments/checkout) · [Wallets & QR Spend Tokens](https://palbase.studio/docs/wallet/overview)
- [iOS SDK Overview](https://palbase.studio/docs/ios/overview) · [iOS Billing](https://palbase.studio/docs/ios/billing)
