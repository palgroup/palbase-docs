> The full documentation index: https://palbase.studio/llms.txt

# PalPay on Android

Add `studio.palbase:palbase-palpay` under the [Palbase BOM](https://palbase.studio/docs/android/overview). The artifact includes Google Play Billing. During the pilot, the [PalPay sandbox](https://palbase.studio/docs/palpay/overview) runs in the designated test environment. Reuse the signed-in `PalbaseClient` and collect the data on your own screens.

## Observe access, credits and orders

```kotlin
import studio.palbase.PalbaseClient
import studio.palbase.palpay.PalPayCheckout
import studio.palbase.palpay.palpay

class Membership(private val client: PalbaseClient) {
    private val pay = client.palpay
    val customer = pay.state.snapshot
    val access = pay.state.access("pro")
    val tokens = pay.state.credits("tokens")
    val menu = pay.monetization.offerings("upgrade", currency = "EUR", locale = "en")

    fun order(checkout: PalPayCheckout) = pay.payments.observe(checkout)
    suspend fun confirm(checkout: PalPayCheckout) = pay.payments.start(checkout)
}
```

`customer`, `menu` and the result of `order` are `StateFlow` instances. Collect them while the screen is visible. In Compose, use `collectAsStateWithLifecycle` from the lifecycle Compose library. `access` and `tokens` are derived flows. Use `PalPayAccess.LOADING` and `null` as their initial values. Observe a checkout when the order opens. Call `confirm` on an explicit tap and resume the same order after a return from the bank.

Show a sales prompt only for `INACTIVE` and no pending order for the membership. In `customer.value.data?.purchases` check for `PENDING` or `REVIEW` on offers whose `entitlements` include the requested access. A pending credit pack should leave the membership state unchanged. `LOADING`, `SIGNED_OUT` and `UNAVAILABLE` each need a separate screen state. The customer feed reflects purchases on other devices and clears previous data on sign-out. Recheck access on the server before fulfilling a protected request.

## Present Google Play pricing

In an app that sells through PalPay, call `pb.palpay.monetization.resumePurchases()` at startup. Pass the current menu's `data` to `products` when available. It matches the exact product, base plan and offer in Play. Display the localized price, billing period and cycle count for every phase in `plan.phases`. If the selected offer is unavailable, ask the buyer to review a new selection.

PalPay checks the final recurring phase against the catalog period. A discounted first month can be followed by a yearly renewal. Only a yearly plan matches that renewal. The SDK also checks that every phase has a localized price in the same currency.

```kotlin
import android.app.Activity
import studio.palbase.PalbaseClient
import studio.palbase.palpay.PalPayAPI
import studio.palbase.palpay.PalPayPurchaseResult
import studio.palbase.palpay.PalPayStorePlan
import studio.palbase.palpay.palpay

class PlayOrders(client: PalbaseClient) {
    private val sales = client.palpay.monetization
    val activityState = sales.store

    suspend fun products(menu: PalPayAPI.Offerings) = sales.products(menu)

    suspend fun buy(plan: PalPayStorePlan, activity: Activity, reference: String): String =
        when (sales.purchase(plan, activity, reference)) {
            PalPayPurchaseResult.Cancelled -> "No purchase made"
            PalPayPurchaseResult.Pending -> "Waiting for confirmation"
            is PalPayPurchaseResult.Purchased -> "Purchase verified"
        }

    suspend fun restore() = sales.restore()
}
```

Pass the current activity only on a buyer action. Keep one reference for the attempt across retries. Disable the button while `activityState.value.isPresenting` is true. Show a retry or restore action for a delivery error. A pending payment alone never grants access. The server verifies a completed purchase and records the grant before acknowledging or consuming it.

The restore action checks owned purchases. Your server keeps the balance for consumable packs that Play has already consumed. A repeated report of the same purchase cannot issue a second credit.

## Present a published purchase screen

For the optional Compose renderer, include `studio.palbase:palbase-ui` under the same BOM. Use the Palbase CLI to [publish a placement](https://palbase.studio/docs/palpay/purchase-screens). Here the signed-in client resolves `workshop`.

```kotlin
import androidx.compose.foundation.layout.safeDrawingPadding
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.platform.LocalConfiguration
import studio.palbase.PalbaseClient
import studio.palbase.PurchaseScreenSource
import studio.palbase.palpay.palpay
import studio.palbase.ui.PurchaseScreen

@Composable
fun Workshop(client: PalbaseClient, dismiss: () -> Unit) {
    val language = LocalConfiguration.current.locales[0].toLanguageTag()
    PurchaseScreen(
        client.palpay.monetization.purchaseScreen("workshop", currency = "EUR", locale = language),
        modifier = Modifier.safeDrawingPadding(),
        onClose = dismiss,
        onResult = { if (it == PurchaseScreenSource.Result.PURCHASED) dismiss() },
    )
}
```

The screen uses the app’s current Compose configuration to choose its language. Use the same language tag for placement targeting. The store supplies the displayed price and currency.

Call `resumePurchases()` on startup as described above. The screen follows new publications while visible. It uses the device's Google Play products, handles eligible offers and reports the displayed edition. Provide your terms and privacy URLs when the design includes those links. Use the restore action to check existing purchases. For a pending result, wait for the server to verify the transaction. Collect `client.palpay.state.snapshot` for access. To render your own screen, collect `client.palpay.monetization.placement` directly.

## Check a license-test purchase

[Register the Android app](https://palbase.studio/docs/android/overview) with the package name and signing certificate for the build under test. Use the same package when [connecting Google Play from the CLI](https://palbase.studio/docs/palpay/cli#connect-a-new-app). Keep the publisher credential on the server.

Use a [Play license tester](https://developer.android.com/google/play/billing/test/setup) on a device with Google Play. Sign in to the app with a Palbase test account. Check the package, the product ID, the base plan and any eligible offer. A device without a matching product must leave that choice unavailable. Open the placement, confirm that the Play sheet shows a test purchase and select the test payment method. Verify `palpay:customers:state` and the access on a second client. Restore on the same account and check that the grant stayed unique. Check that pending, cancellation, refund and revocation produce the expected access on both clients.

The account can also receive a temporary grant from `palpay:customers:access:grant`. Revoke that grant before testing the purchase so that it cannot conceal a missing Play grant.
