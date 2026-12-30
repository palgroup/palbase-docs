> The full documentation index: https://palbase.studio/llms.txt

# PalPay

`pb.palpay` is what the app sells and what its people have bought: in the App Store on iPhone and iPad, in Google Play on Android, and on the web. The catalog, its prices and the screens that sell it are the project's, in [PalPay](https://palbase.studio/docs/palpay/overview). It is a package of its own, `palbase_palpay`.

```sh
flutter pub add palbase_palpay
```

## Quick example

<!-- given: widget Editor -->

```dart
import 'package:material_ui/material_ui.dart';
import 'package:palbase_palpay/palbase_palpay.dart';

class EditorPage extends StatelessWidget {
  const EditorPage({super.key});

  @override
  Widget build(BuildContext context) => ValueListenableBuilder(
    valueListenable: pb.palpay.customer,
    builder: (context, customer, _) => switch (customer.access('pro')) {
      PalPayAccess.active => const Editor(),
      PalPayAccess.inactive => FilledButton(
        onPressed: () =>
            pb.palpay.showPurchaseScreen('pro_wall', entitlement: 'pro'),
        child: const Text('Get Pro'),
      ),
      PalPayAccess.signedOut => const Text('Sign in to see your plan'),
      PalPayAccess.unavailable => const Text('We could not check your plan'),
      PalPayAccess.loading => const CircularProgressIndicator(),
    },
  );
}
```

`pro` is an entitlement of the project's catalog, and `pro_wall` a placement a screen is published at.

## As the app starts

An app that sells calls `resumePurchases()` once at every launch. It hears of purchases made outside the app, of a family's approval, of renewals and refunds, and reports those that did not reach the project before. It never shows anything.

```dart
import 'dart:async';

import 'package:palbase_palpay/palbase_palpay.dart';

Future<void> main() async {
  await pb.start();
  unawaited(pb.palpay.resumePurchases());
  runApp(const Placeholder());
}
```

A purchase belongs to the person signed in when it is made. An app without accounts signs them in as a guest first, with `pb.auth.signInAnonymously()` ([Auth](https://palbase.studio/docs/flutter/auth)).

## What the person has

`pb.palpay.customer` is a `ValueListenable` that follows the project: a purchase on another device, a renewal or a refund changes it, and signing out empties it.

| Read | What it is |
|---|---|
| `customer.access('pro')` | Whether they have an entitlement: `active`, `inactive`, `signedOut`, `loading` or `unavailable` |
| `customer.credits('tokens')` | Their balance of a credit |
| `customer.quota('exports')` | What is left to them of a limit |
| `customer.coupon('winter')` | A coupon of theirs |
| `customer.value` | All of it: purchases, invoices, grants and balances |
| `customer.failure` | Why it could not be read just now. It is read again by itself |

Sell only where the access is `inactive`. With `unavailable` they may well have it: say so, and do not sell it to them again. A purchase that is `pending` or in `review` is on its way:

```dart
import 'package:palbase_palpay/palbase_palpay.dart';

bool waitsForPro(PalPayState<PalPayCustomerState> customer) =>
    customer.value?.purchases.any(
      (purchase) =>
          purchase.offer.entitlements.contains('pro') &&
          (purchase.state == PalPayPurchaseState.pending ||
              purchase.state == PalPayPurchaseState.review),
    ) ??
    false;
```

What the app shows goes by this. What your server gives goes by the server's own check of the entitlement, never by what the app says.

## The screen the project designed

`showPurchaseScreen` opens the screen [published at a placement](https://palbase.studio/docs/palpay/purchase-screens), drawn by the platform over the app, with the store's own prices. It sells, restores and says what went wrong, and closes itself once the person bought.

```dart
import 'package:palbase_palpay/palbase_palpay.dart';

final result = await pb.palpay.showPurchaseScreen(
  'pro_wall',
  entitlement: 'pro',
  terms: Uri.parse('https://example.com/terms'),
  privacy: Uri.parse('https://example.com/privacy'),
);

if (result == PalPayScreenResult.pending) {
  debugPrint('It opens once it is approved.');
}
```

With `entitlement` it closes as soon as they have that, bought here or on another device, and does not open for one who has it already. `terms` and `privacy` are the pages its links open.

| Result | What happened |
|---|---|
| `purchased` | They bought |
| `scheduled` | Their subscription moves to the plan they chose at its next renewal |
| `restored` | They have it already, or their earlier purchases were given back |
| `pending` | They bought, and it waits for someone's approval or for the payment |
| `dismissed` | They closed it |

The result is for what the app says next. The access is read from `customer`.

The screen speaks the phone's language where the design has it. Pass `locale` for an app with its own language setting. `attributes` go to the placement's rules, to choose the screen by what the app knows.

## A screen of your own

`offerings` are the plans sold at a placement, and `products` what this phone's store says of them: names and prices in the buyer's own currency.

```dart
import 'package:material_ui/material_ui.dart';
import 'package:palbase_palpay/palbase_palpay.dart';

class Plans extends StatelessWidget {
  const Plans({super.key, required this.plans});

  final List<PalPayStorePlan> plans;

  static Future<List<PalPayStorePlan>> read() async =>
      pb.palpay.products(await pb.palpay.offerings('pro_wall').load());

  @override
  Widget build(BuildContext context) => Column(
    children: [
      for (final plan in plans)
        ListTile(
          title: Text(plan.name),
          subtitle: Text(
            plan.offer == null
                ? plan.displayPrice
                : '${plan.offer!.displayPrice}, then ${plan.displayPrice}',
          ),
          onTap: () => pb.palpay.buy(plan),
        ),
    ],
  );
}
```

A plan's `phases` are its prices in the order they are billed, each with its `displayPrice`, `period` (`P1M`) and `cycles`. `offer` is the first of them when the plan begins with a trial or a lower price. Show both: the stores ask for the price it goes on at.

A plan the store does not have, or sells on other terms than the catalog's, is left out of `products`. [What each store needs](#in-the-stores) says how the two are kept the same.

`buy` opens the store's sheet, so call it when the person taps, never by itself:

<!-- given: plan: PalPayStorePlan, orderReference: String -->

```dart
import 'package:palbase_palpay/palbase_palpay.dart';

final said = switch (await pb.palpay.buy(plan, reference: orderReference)) {
  PalPayBought() => 'You have Pro',
  PalPayScheduled() => 'Your plan changes at the next renewal',
  PalPayAwaiting() => 'Waiting for approval',
  PalPayCancelled() => null,
};
```

Give all the tries of one purchase the same `reference`, and it is bought once. A purchase is finished in the store only after the project has checked it.

What goes on in the store is `pb.palpay.store`, a `ValueListenable`:

| Read | What it is |
|---|---|
| `isPresenting` | A purchase or a restore is under way: the buttons wait |
| `failure` | A purchase of this phone did not reach the project yet. It is tried again by itself |
| `waiting` | The purchases that wait for approval or for the payment |

`dismissPending(reference)` hides one that waits. It cancels nothing: the purchase is still theirs if it is approved.

### Restoring

Both stores ask for a button that gives earlier purchases back:

```dart
import 'package:palbase_palpay/palbase_palpay.dart';

try {
  await pb.palpay.restore();
} on PalbaseException catch (e) {
  if (e.code == 'store_other_account') {
    debugPrint('These purchases belong to another account of the app.');
  }
}
```

### A placement's own design

An app that draws the published screen itself reads `pb.palpay.placement('pro_wall')`, and tells the project it was seen with `recordView`. `showPurchaseScreen` does both.

## Subscriptions

`subscriptionPage` is the store's own page for a subscription bought on this phone's store, and null for any other. One bought on the web is cancelled and taken back in the app:

<!-- given: purchase: PalPayPurchase, void openInBrowser(Uri page) -->

```dart
import 'package:palbase_palpay/palbase_palpay.dart';

if (await pb.palpay.subscriptionPage(purchase) case final page?) {
  openInBrowser(page);
} else if (purchase.offer.channel == PalPayOfferingPlanChannel.web) {
  await pb.palpay.manage(purchase, PalPayMySubscriptionActionAction.cancel);
}
```

A cancelled subscription stays theirs to the end of the period it is paid for.

`invoices()` gives a page of what they paid, newest first. Its `nextCursor` is the next page's `cursor`.

## Credits

```dart
import 'package:palbase_palpay/palbase_palpay.dart';

final receipt = await pb.palpay.spend('tokens', 5, reference: 'export-42');
```

A retry with the same `reference` spends once. Credits that pay for something your server does are spent by your server.

## Offers and coupons

| Call | What it does |
|---|---|
| `offers()` | The offers the person may take |
| `claim(offer)` | Takes one, by its key |
| `redeem(code)` | Uses a coupon's code |
| `campaignCode(link)` | The coupon a link that opened the app carries, without using it |
| `viewOffer(offer, placement: …, reference: …)` | They saw an offer |

After either is taken, `offerings` gives the new price.

## Selling on the web from the app

A plan sold on the web is paid for on a page in the browser. Apple says where an iPhone app may lead there: in the United States' App Store, beside In-App Purchase ([App Review Guideline 3.1.1(a)](https://developer.apple.com/app-store/review/guidelines/#in-app-purchase)). `canOpenWebCheckout()` says whether this buyer's store is one of those. On Android it is always false.

```dart
import 'package:palbase_palpay/palbase_palpay.dart';

if (await pb.palpay.canOpenWebCheckout()) {
  final sold = await pb.palpay.offerings('pro_wall', web: true).load();
  await pb.palpay.openWebCheckout(sold.plans.first, reference: 'web-01');
}
```

The browser leads back to `<bundle id>://palbase/checkout`. Add the app's bundle id as a URL scheme in Xcode. Coming back proves nothing: `customer` says what they have.

## An order of your server's

For what your own server sells, it [opens a checkout](https://palbase.studio/docs/palpay/overview) and gives it to the app. `watch` follows it and charges nothing. `confirm` is the person agreeing to pay:

<!-- given: answer: Object, void openInBrowser(Uri page) -->

```dart
import 'package:palbase_palpay/palbase_palpay.dart';

final checkout = PalPayCheckout.fromJson(answer);
final payment = await pb.palpay.payments.confirm(checkout);
if (payment.nextAction?.url case final page?) {
  openInBrowser(Uri.parse(page));
}
```

What the bank or the provider asks of them is in `nextAction`. Keep watching the same checkout when they come back: its `status` says whether it is paid. A checkout's token goes in no link and in no event.

`pb.palpay.payments` has the rest of paying: instalments, a top-up of the person's own wallet, their saved cards, their receipt details, and `portal`, the provider's page for them.

## When a call fails

A refusal is a `PalbaseException` ([Errors](https://palbase.studio/docs/flutter/overview#errors)). Those of a purchase's own:

| `code` | What it says |
|---|---|
| `sign_in_required` | No one is signed in |
| `already_subscribed` | They have a plan of this product already, bought elsewhere. Nothing is charged; it is managed where it was bought |
| `store_other_account` | What this store account bought belongs to another account of the app |
| `store_cancelled` | On an iPhone: the person closed the App Store's sign-in as they restored. Nothing failed, so say nothing |
| `store_busy` | A purchase or a restore is still under way |
| `web_checkout_not_allowed` | The app may not lead this buyer to pay on the web |
| `no_screen` | The app is not in front, so there is no screen to show the store's sheet on |

## In the stores

[Let PalPay write the published catalog to both stores](https://palbase.studio/docs/palpay/cli#write-the-catalog-to-the-stores), or make each product yourself as [iOS](https://palbase.studio/docs/ios/palpay#create-the-products-in-app-store-connect) and [Android](https://palbase.studio/docs/android/palpay#create-the-products-in-play-console) name them. Each app is [connected to its store](https://palbase.studio/docs/palpay/cli#connect-a-new-app) once.

## Trying it

A purchase is tried with a sandbox account of Apple's on a real iPhone, and with a license tester's account on an Android phone with Google Play. [iOS](https://palbase.studio/docs/ios/palpay#check-a-sandbox-build) and [Android](https://palbase.studio/docs/android/palpay#check-a-license-test-purchase) say how. On an iPhone simulator, a local StoreKit file written by [`palpay:storekit`](https://palbase.studio/docs/palpay/cli#try-native-purchases-on-a-simulator) gives the prices and the sheet: choose it in the Runner scheme and run the app from Xcode, since `flutter run` does not read the scheme's.

Access needs no store to try: `palpay:customers:access:grant` gives a test account an entitlement, and the app shows it at once.

## Related

- [PalPay](https://palbase.studio/docs/palpay/overview): the catalog, and selling on the web
- [Purchase screens](https://palbase.studio/docs/palpay/purchase-screens): designing and publishing them
- [Auth](https://palbase.studio/docs/flutter/auth): who the purchase belongs to
