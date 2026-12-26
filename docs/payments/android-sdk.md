> The full documentation index: https://palbase.studio/llms.txt

# Android SDK

`studio.palbase:palbase-payments` and `studio.palbase:palbase-payments-ui` bring provider-agnostic card checkout (Stripe and iyzico), 3D Secure (Custom Tabs + `WebView` cookie/`JavascriptInterface` bridge), saved cards, BIN installments and the billing portal to Android (`minSdk` 26, Kotlin 2.2+). A customer's closed-loop wallets, with pure-Kotlin ISO/IEC 18004 QR spend tokens, are `studio.palbase:palbase-wallet`'s and `palbase-wallet-ui`'s; a customer's subscriptions are `pb.billing`'s ([Billing](https://palbase.studio/docs/android/billing)).

## Checkout state

Include `PaymentResult.Authorized` in exhaustive `when` expressions. It means the intent requires capture. Only `PaymentResult.Succeeded` represents a successful payment. A change of buyer clears the current checkout. After an uncertain confirmation, the sheet reads status before another attempt. See [Checkout recovery](https://palbase.studio/docs/payments/checkout).

## Install

Add `palbase-payments` for headless checkout and `palbase-payments-ui` for optional drop-in Jetpack Compose screens; `palbase-wallet` and `palbase-wallet-ui` when the app shows the customer's wallets:

```kotlin
// app/build.gradle.kts
dependencies {
    implementation(platform("studio.palbase:palbase-bom:0.64.0"))
    implementation("studio.palbase:palbase")
    implementation("studio.palbase:palbase-payments")
    implementation("studio.palbase:palbase-payments-ui")
    implementation("studio.palbase:palbase-wallet")
    implementation("studio.palbase:palbase-wallet-ui")
}
```

Forward payment return deep links in your activity's `onNewIntent`:

```kotlin
import studio.palbase.payments.payments

class CheckoutActivity : ComponentActivity() {
    override fun onNewIntent(intent: Intent) {
        super.onNewIntent(intent)
        pb.payments.handleRedirectIntent(intent)
    }
}
```

## Headless API (`pb.payments`)

| Surface | Methods / Properties | What it does |
|---|---|---|
| Discovery | `capabilities(currency, channel)`, `installments(amount, currency, bin, methodId, channel)` | Reads active channel capabilities and Turkish BIN installment tables. |
| Checkout | `intent(intentId, clientSecret)`, `confirm(intentId, request, idempotencyKey)`, `submitOtp(intentId, challengeId, otp, clientSecret, saveMethod)`, `present(intent, activity, handlers, timeoutMs)` | Confirms server-created PaymentIntents, executes canonical `NextAction` (`redirect`, `embed`, `otp`), and awaits settlement over `payment_intent:<ref>:<id>` with zero polling. |
| Return links | `handleRedirectIntent(intent)`, `handleRedirectUrl(url)`, `parsePaymentReturnUrl(...)` | Delivers Custom Tab / deep-link callbacks to active `present(...)` flows. |
| Saved cards | `savedMethods()`, `addSavedMethod(request)`, `deleteSavedMethod(methodId)` | Lists, vaults (on a Stripe channel), and removes tokenized cards. |
| Billing profile | `profile()`, `updateProfile(buyer)` | Reads and updates buyer identity and address fields required by Turkish card processors. |
| Billing portal | `billingPortal(returnUrl, channel)` | Opens a self-service billing portal URL. A customer's subscriptions are `pb.billing`'s (palbase-billing): `customerInfo().subscriptions`, `cancelSubscription(id)`. |
| Plugins | `registerPlugin(plugin)`, `unregisterPlugin(id)`, `availablePlugins(context)` | Optional `PaymentMethodPlugin` extension slot for native wallets. |

Collect `pb.wallet.balances` and `pb.wallet.isLoaded` in Compose. The list and the loading flag share the current customer's wallet channel. An empty list with `isLoaded` true means the customer has no wallets. On account change the SDK clears both values before it loads the new balance.

Call `balances()` or `balance(walletKey)` to fetch the latest amounts. Present the payment intent from `topUp(...)` with `pb.payments.present`. The module also provides `createSpendToken(walletKey, maxAmount, currency, ttlSeconds)`, `updates` and `events`.

```kotlin
import studio.palbase.payments.PaymentResult
import studio.palbase.payments.PaymentsAPI
import studio.palbase.payments.payments

suspend fun confirmAndPresent(activity: Activity, intentId: String, clientSecret: String?): PaymentResult {
    val caps = pb.payments.capabilities(currency = "TRY")
    val confirmed = pb.payments.confirm(
        intentId = intentId,
        request = PaymentsAPI.ConfirmIntentRequest(
            clientSecret = clientSecret,
            saveMethod = caps.capabilities.savedCards,
        ),
    )
    return pb.payments.present(confirmed, activity = activity)
}
```

## Pay with iyzico

Check [merchant eligibility](https://palbase.studio/docs/payments/iyzico) first. For an approved Commerce channel, pass `allowPayWithIyzico = true` to `rememberPaymentSheet` or read `pb.payments.iyzicoSession(IyzicoPurpose.COMMERCE, intent.channelKey)`. Offer `IyzicoChoice.Link` to choose or change a method. Use `IyzicoChoice.Reuse(method.sessionId)` only for the method the buyer selected. Use `pb.payments.unlinkIyzicoSession(channel)` to disconnect it.

After the buyer approves the total, store wallet share and remainder, pass the reviewed snapshot to the confirmation call. Keep the same key across interruptions.

```kotlin
import studio.palbase.payments.IyzicoChoice
import studio.palbase.payments.PaymentResult
import studio.palbase.payments.PaymentsAPI
import studio.palbase.payments.payments

suspend fun payApproved(
    activity: Activity,
    reviewed: PaymentsAPI.IntentView,
    choice: IyzicoChoice,
    key: String,
): PaymentResult {
    val intent = pb.payments.confirm(reviewed, iyzico = choice, idempotencyKey = key)
    return pb.payments.present(intent, activity = activity)
}
```

Wallet funding needs its own approval. Query `IyzicoPurpose.TOP_UP` separately and pass `iyzicoIdempotencyKey` to `WalletTopUpSheet` only for an eligible top-up.

## Drop-in Compose components (`palbase-payments-ui`, `palbase-wallet-ui`)

Every component in `palbase-payments-ui` and `palbase-wallet-ui` (the wallet's `SpendQRView` and `WalletTopUpSheet`) keeps the card number and security code out of your app: the buyer types them in a form of the provider. Your bank decides which PCI DSS self-assessment applies to you. Each is styled with `PaymentAppearance` (`LocalPaymentAppearance`):

```kotlin
import studio.palbase.payments.PaymentResult
import studio.palbase.payments.formatMinorAmount
import studio.palbase.payments.payments
import studio.palbase.payments.ui.PaymentAppearance
import studio.palbase.payments.ui.SavedCardsView
import studio.palbase.payments.ui.rememberPaymentSheet
import studio.palbase.wallet.ui.SpendQRView
import studio.palbase.wallet.ui.WalletTopUpSheet
import studio.palbase.wallet.wallet

@Composable
fun PaymentsScreen(intentId: String) {
    val sheet = rememberPaymentSheet(pb, appearance = PaymentAppearance.Default)
    val balances by pb.wallet.balances.collectAsState()
    var status by remember { mutableStateOf("") }

    Column {
        balances.firstOrNull { it.walletKey == "try" }?.let { b ->
            Text("Balance: ${formatMinorAmount(b.available, b.currency)}")
        }
        Button(onClick = {
            sheet.present(intentId) { result ->
                status = when (result) {
                    is PaymentResult.Authorized -> "Awaiting capture ${result.intent.id}"
                    is PaymentResult.Succeeded -> "Paid ${result.intent.id}"
                    PaymentResult.Canceled -> "Canceled"
                    is PaymentResult.Failed -> result.message
                }
            }
        }) {
            Text("Pay Now")
        }
        if (status.isNotEmpty()) Text(status)
        SpendQRView(client = pb, walletKey = "try", ttlSeconds = 60L)
        SavedCardsView(client = pb)
        WalletTopUpSheet(client = pb, walletKey = "try", currency = "TRY") { result ->
            status = when (result) {
                is PaymentResult.Authorized -> "Awaiting capture ${result.intent.id}"
                is PaymentResult.Succeeded -> "Topped up ${result.intent.id}"
                PaymentResult.Canceled -> "Top-up canceled"
                is PaymentResult.Failed -> result.message
            }
        }
    }
}
```

## Related

- [Checkout & PaymentSheet](https://palbase.studio/docs/payments/checkout) · [Wallets & QR Spend Tokens](https://palbase.studio/docs/wallet/overview)
- [Android SDK Overview](https://palbase.studio/docs/android/overview) · [Android Billing](https://palbase.studio/docs/android/billing)
