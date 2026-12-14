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

Show a sales prompt only for `INACTIVE` and no pending purchase. `LOADING`, `SIGNED_OUT` and `UNAVAILABLE` each need a separate screen state. The customer feed reflects purchases on other devices and clears previous data on sign-out. Recheck access on the server before fulfilling a protected request.

## Present Google Play pricing

In an app that sells through PalPay, call `pb.palpay.monetization.resumePurchases()` at startup. Pass the current menu's `data` to `products` when available. It matches the exact product, base plan and offer in Play. Display the localized price, billing period and cycle count for every phase in `plan.phases`. If the selected offer is unavailable, ask the buyer to review a new selection.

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
