> The full documentation index: https://palbase.studio/llms.txt

# PalPay on Android

Add `studio.palbase:palbase-palpay` under the [Palbase BOM](https://palbase.studio/docs/android/overview). The artifact includes Google Play Billing. Every environment has the [PalPay sandbox](https://palbase.studio/docs/palpay/overview). Reuse the signed-in `PalbaseClient` and collect the data on your own screens.

## Observe access, credits and orders

```kotlin
import studio.palbase.PalbaseClient
import studio.palbase.palpay.PalPayCheckout
import studio.palbase.palpay.palpay

class Membership(private val client: PalbaseClient) {
    private val pay = client.palpay
    val customer = pay.snapshot
    val access = pay.access("pro")
    val tokens = pay.credits("tokens")
    val menu = pay.monetization.offerings("upgrade", currency = "EUR", locale = "en")

    fun order(checkout: PalPayCheckout) = pay.payments.observe(checkout)
    suspend fun confirm(checkout: PalPayCheckout) = pay.payments.start(checkout)
}
```

`customer`, `menu` and the result of `order` are `StateFlow` instances. Collect them while the screen is visible. In Compose, use `collectAsStateWithLifecycle` from the lifecycle Compose library. `access` and `tokens` are derived flows. Use `PalPayAccess.LOADING` and `null` as their initial values. Observe a checkout when the order opens. Call `confirm` on an explicit tap and resume the same order after a return from the bank.

Keep the flow returned by `order(checkout)` and read `data?.mode` from each snapshot. Label `SIMULATOR` as “Simulation” and `PROVIDER_TEST` as “Provider test”. Show a live payment label only for `LIVE`. Leave missing and unfamiliar values unclassified. Use the order status to decide whether the buyer has paid.

Show a sales prompt only for `INACTIVE` and no pending order for the membership. In `customer.value.data?.purchases` check for `PENDING` or `REVIEW` on offers whose `entitlements` include the requested access. A pending credit pack should leave the membership state unchanged. `LOADING`, `SIGNED_OUT` and `UNAVAILABLE` each need a separate screen state. The customer feed reflects purchases on other devices and clears previous data on sign-out. Recheck access on the server before fulfilling a protected request.

## Create the products in Play Console

[Let PalPay write the published catalog](https://palbase.studio/docs/palpay/cli#write-the-catalog-to-the-stores), or create each Android product in Play Console yourself. PalPay names them by the catalog's keys:

- A subscription's product ID is its product key. Each plan is an auto-renewing base plan whose ID is the plan key, with `-` for `_`: the `pro` subscription has the base plans `month` and `year`. A one-time product's ID is its product key.
- A plan with an `intro` in the catalog needs an offer with the ID `intro` on its base plan. Choose **Developer-determined (in-app)** eligibility and add the phases of the plan's introductory terms, such as a one-week free trial for `free_trial` lasting `P1W`. PalPay names this offer to a customer who has not had the product on any channel, as it gives the web trial. Catalog validation warns with `play_offer_required` for each such plan, so `palpay:stores:doctor` lists them under `catalog_problems`. A catalog offer keyed `intro` is refused for a product sold on Google Play.
- A catalog offer with a discount or a trial needs an offer on each of its base plans. Its ID is the offer key, with `-` for `_`, and its eligibility is also developer-determined. Play sells one offer per purchase, so a customer who received the catalog offer buys it instead of `intro`.

The SDK buys only the offer that PalPay names. When Play does not have that offer, the plan stays unavailable for that customer, and nothing is sold at other terms. A sale of an offer that PalPay did not name for this customer is not accepted.

## Present Google Play pricing

In an app that sells through PalPay, call `pb.palpay.monetization.resumePurchases()` at startup. Pass the current menu's `data` to `products` when available. It matches the exact product, base plan and offer in Play. Display the localized price, billing period and cycle count for every phase in `plan.phases`. If the selected offer is unavailable, ask the buyer to review a new selection.

PalPay checks the final recurring phase against the catalog period. A discounted first month can be followed by a yearly renewal. Only a yearly plan matches that renewal. The SDK also checks that every phase has a localized price in the same currency.

A PalPay campaign has one [pricing phase](https://developer.android.com/reference/com/android/billingclient/api/ProductDetails.PricingPhase) before renewal. The offer ID, period and number of cycles must match the quote. A discount must cost less than the local renewal price and a trial must be free. If the campaign phase is missing or the terms differ, PalPay hides the plan from both `products` and the published screen. Store-defined introductory offers keep their own phases.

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
            is PalPayPurchaseResult.Scheduled -> "Your plan changes at the next renewal"
        }

    suspend fun restore() = sales.restore()
}
```

A plan change that Google Play applies at the renewal returns `Scheduled`: the current plan keeps its access until then, and the purchase's `nextPlan` names the coming one. Pass the current activity only on a buyer action. Keep one reference for the attempt across retries. Disable the button while `activityState.value.isPresenting` is true. Show a retry or restore action for a delivery error. A pending payment alone never grants access. The server verifies a completed purchase and records the grant before acknowledging or consuming it.

Collect `sales.pendingPurchases` to show the checkouts of this sign-in that still wait for Google Play or PalPay. Each one has its `reference`, `product` and `plan`. A checkout leaves the list when Play finishes or cancels it, so read access from `client.palpay.snapshot` and never from the list. `sales.dismissPendingPurchase(reference)` hides one the buyer has seen: it is still theirs if it is approved.

The restore action checks owned purchases. Your server keeps the balance for consumable packs that Play has already consumed. A repeated report of the same purchase cannot issue a second credit.

A Google account holds one subscription per product. On a device where it holds another customer's purchase, for example after a different sign-in, that purchase gives the signed-in customer nothing. Restore fails with `store_other_account` when none of the account's purchases is theirs. A purchase that Play refuses because the product is already owned fails with the same code. The published purchase screen shows its own message for this code.

A customer who already has a plan of the product — bought on the web, in another of your apps, or the same plan — is refused before Google Play's sheet opens, with `already_subscribed`: Play changes only a subscription it sold in this app, and a second sale would charge twice for the same access. Nothing is charged. The plan is managed where it was bought. The published purchase screen shows its own message for this code.

## List the customer's invoices

`invoices` reads one page, newest first. Pass the page's `nextCursor` as `cursor` for the next one, until it is `null`. Add `purchaseId` to read a single subscription's invoices. An invoice's `mode` tells a live sale from a store test.

```kotlin
import studio.palbase.PalbaseClient
import studio.palbase.palpay.PalPayAPI
import studio.palbase.palpay.palpay

suspend fun allInvoices(client: PalbaseClient): List<PalPayAPI.Invoice> {
    val invoices = mutableListOf<PalPayAPI.Invoice>()
    var cursor: String? = null
    do {
        val page = client.palpay.monetization.invoices(cursor = cursor, limit = 50)
        invoices += page.data
        cursor = page.nextCursor
    } while (cursor != null)
    return invoices
}
```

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

Call `resumePurchases()` on startup as described above. The screen follows new publications while visible. It uses the device's Google Play products, handles eligible offers and reports the displayed edition. Provide your terms and privacy URLs when the design includes those links. Use the restore action to check existing purchases. For a pending result, wait for the server to verify the transaction. Collect `client.palpay.snapshot` for access. To render your own screen, collect `client.palpay.monetization.placement` directly.

Keep collecting access in the screen’s parent. When a purchase on another device activates the membership, dismiss the purchase screen and show the new access and balances. Wait for a new action from the buyer before presenting the screen again after expiry.

When Google Play schedules a change for the next renewal, `onResult` receives `PurchaseScreenSource.Result.SCHEDULED`. Include it in exhaustive `when` expressions. Keep the screen open to show the renewal notice and keep using the current plan until the customer's state changes.

## Check a license-test purchase

[Register the Android app](https://palbase.studio/docs/android/overview) with the package name and signing certificate for the build under test. Use the same package when [connecting Google Play from the CLI](https://palbase.studio/docs/palpay/cli#connect-a-new-app). Keep the publisher credential on the server.

Use a [Play license tester](https://developer.android.com/google/play/billing/test/setup) on a device with Google Play. Sign in to the app with a Palbase test account. Check the package, the product ID, the base plan and any eligible offer. A device without a matching product must leave that choice unavailable. Open the placement, confirm that the Play sheet shows a test purchase and select the test payment method. Verify `palpay:customers:state` and the access on a second client. Restore on the same account and check that the grant stayed unique. Check that pending, cancellation, refund and revocation produce the expected access on both clients. The Play Store app on the test device keeps its product list for a while. After you add or change an offer in Play Console, clear the Play Store app's storage on that device so the plan shows the new offer.

The account can also receive a temporary grant from `palpay:customers:access:grant`. Revoke that grant before testing the purchase so that it cannot conceal a missing Play grant.
