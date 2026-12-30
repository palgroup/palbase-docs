> The full documentation index: https://palbase.studio/llms.txt

# PalPay

`pb.palpay` is what the app sells and what its people have bought: in the App Store on iPhone and iPad, in Google Play on Android, and on the web. The catalog, its prices and the screens that sell it are the project's, in [PalPay](https://palbase.studio/docs/palpay/overview).

What the customer has needs no part of the phone's own. Selling in the phone's store does ([The phone's own parts](https://palbase.studio/docs/react-native/overview#the-phones-own-parts)):

```json
{ "expo": { "plugins": [["palbase", { "palpay": true }]] } }
```

## Quick example

```tsx
// src/editor-page.tsx
import { useSyncExternalStore, type ReactNode } from "react";
import { ActivityIndicator, Button, Text } from "react-native";
import { pb } from "../palbase";

/** Whether the signed-in person has an entitlement, and as that changes. */
export function useAccess(entitlement: string) {
  useSyncExternalStore(pb.palpay.subscribe, pb.palpay.getSnapshot);
  return pb.palpay.access(entitlement);
}

export function EditorPage({ editor }: { editor: ReactNode }) {
  switch (useAccess("pro")) {
    case "active":
      return editor;
    case "inactive":
      return <Button title="Get Pro" onPress={() => void pb.palpay.monetization.showPurchaseScreen("pro_wall", { entitlement: "pro" })} />;
    case "signedOut":
      return <Text>Sign in to see your plan</Text>;
    case "unavailable":
      return <Text>We could not check your plan</Text>;
    case "loading":
      return <ActivityIndicator />;
  }
}
```

`pro` is an entitlement of the project's catalog, and `pro_wall` a placement a screen is published at.

A purchase belongs to the person signed in when it is made, so sign them in before you sell. Purchases made outside the app, a family's approval, renewals and refunds, and those that did not reach the project before are heard and reported by the package from the app's launch.

## What the person has

`pb.palpay` follows the project: a purchase on another device, a renewal or a refund changes it, and signing out empties it.

| Read | What it is |
|---|---|
| `access("pro")` | Whether they have an entitlement: `active`, `inactive`, `signedOut`, `loading` or `unavailable` |
| `credits("tokens")` | Their balance of a credit |
| `quota("exports")` | What is left to them of a limit |
| `coupon("winter")` | A coupon of theirs |
| `getSnapshot()` | All of it: purchases, grants and balances |

Sell only where the access is `inactive`. With `unavailable` they may well have it: say so, and do not sell it to them again.

What the app shows goes by this. What your server gives goes by the server's own check of the entitlement, never by what the app says.

## The screen the project designed

`showPurchaseScreen` opens the screen [published at a placement](https://palbase.studio/docs/palpay/purchase-screens), drawn by the platform over the app, with the store's own prices. It sells, restores and says what went wrong, and closes itself once the person bought.

```ts
// src/get-pro.ts
import { pb } from "../palbase";

/** What the app says next; null when there is nothing to say. */
export async function getPro(): Promise<string | null> {
  const result = await pb.palpay.monetization.showPurchaseScreen("pro_wall", {
    entitlement: "pro",
    terms: "https://example.com/terms",
    privacy: "https://example.com/privacy",
  });
  return result === "pending" ? "It opens once it is approved." : null;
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

The result is for what the app says next. The access is read from `pb.palpay`.

The screen speaks the phone's language where the design has it. Pass `locale` for an app with its own language setting. `attributes` go to the placement's rules, to choose the screen by what the app knows. `onError` is told what went wrong, which the person is told on the screen itself.

## A screen of your own

`offerings` are the plans sold at a placement, and `products` what this phone's store says of them: names and prices in the buyer's own currency.

```tsx
// src/plans.tsx
import type { PalPayStorePlan } from "palbase/react-native";
import { useEffect, useState, useSyncExternalStore } from "react";
import { Button, View } from "react-native";
import { pb } from "../palbase";

export function Plans({ failed }: { failed: (error: unknown) => void }) {
  const sales = pb.palpay.monetization;
  const [plans, setPlans] = useState<PalPayStorePlan[]>([]);
  const { isPresenting } = useSyncExternalStore(sales.store.subscribe, sales.store.getSnapshot);

  useEffect(() => {
    sales.offerings("pro_wall").refresh().then(sales.products).then(setPlans, failed);
  }, []);

  return (
    <View>
      {plans.map((plan) => (
        <Button
          key={`${plan.plan.product}/${plan.plan.plan}`}
          title={`${plan.name}: ${plan.phases.map((phase) => phase.displayPrice).join(", then ")}`}
          disabled={isPresenting}
          onPress={() => void sales.purchase(plan).catch(failed)}
        />
      ))}
    </View>
  );
}
```

A plan's `phases` are its prices in the order they are billed, each with its `displayPrice`, `period` (`P1M`) and `cycles`. The last one is the regular price. Show them all: the stores ask for the price it goes on at.

A plan the store does not have, or sells on other terms than the catalog's, is left out of `products`. [What each store needs](#in-the-stores) says how the two are kept the same.

`purchase` opens the store's sheet, so call it when the person taps, never by itself. Its `result` is `purchased`, `scheduled`, `pending` or `cancelled`. Give all the tries of one purchase the same `reference`, and it is bought once. A purchase is finished in the store only after the project has checked it.

What goes on in the store is `store`:

| Read | What it is |
|---|---|
| `isPresenting` | A purchase or a restore is under way: the buttons wait |
| `error` | A purchase of this phone did not reach the project yet. It is tried again by itself |
| `waiting` | The purchases that wait for approval or for the payment |

`dismissPendingPurchase(reference)` hides one that waits. It cancels nothing: the purchase is still theirs if it is approved.

### Restoring

Both stores ask for a button that gives earlier purchases back:

```ts
// src/restore.ts
import { PalbaseError } from "palbase/react-native";
import { pb } from "../palbase";

export async function restore(say: (words: string) => void): Promise<void> {
  try {
    await pb.palpay.monetization.restore();
  } catch (e) {
    if (!(e instanceof PalbaseError)) throw e;
    if (e.code === "store_cancelled") return;
    say(e.code === "store_other_account" ? "These purchases belong to another account of the app." : e.message);
  }
}
```

## Subscriptions

`subscriptionPage` is the store's own page for a subscription bought on this phone's store, and nothing for any other. One bought on the web is cancelled and taken back in the app:

```ts
// src/cancel.ts
import type { PalPayPurchase } from "palbase/react-native";
import { Linking } from "react-native";
import { pb } from "../palbase";

export async function cancel(purchase: PalPayPurchase): Promise<void> {
  const page = await pb.palpay.monetization.subscriptionPage(purchase);
  if (page) await Linking.openURL(page);
  else await pb.palpay.monetization.manage(purchase, "cancel");
}
```

A cancelled subscription stays theirs to the end of the period it is paid for. `invoices()` gives a page of what they paid, newest first.

## Credits, offers and coupons

| Call of `pb.palpay.monetization` | What it does |
|---|---|
| `spend("tokens", 5, { reference })` | Spends a credit. A retry with the same `reference` spends once. Credits that pay for something your server does are spent by your server |
| `offers()` | The offers the person may take |
| `claim(offer)` | Takes one, by its key |
| `redeem(code)` | Uses a coupon's code |
| `campaignCode(link)` | The coupon a link that opened the app carries, without using it |
| `view(offer, placement, { reference })` | They saw an offer |

After an offer or a coupon is taken, `offerings` gives the new price.

## Selling on the web from the app

A plan sold on the web is paid for on a page in the browser. Apple says where an iPhone app may lead there: in the United States' App Store, beside In-App Purchase ([App Review Guideline 3.1.1(a)](https://developer.apple.com/app-store/review/guidelines/#in-app-purchase)). `canOpenWebCheckout()` says whether this buyer's store is one of those. On Android it is always false.

```ts
// src/web-checkout.ts
import { pb } from "../palbase";

export async function buyOnTheWeb(): Promise<void> {
  const sales = pb.palpay.monetization;
  if (!(await sales.canOpenWebCheckout())) return;
  const [plan] = (await sales.offerings("pro_wall", { channel: "web" }).refresh()).plans;
  if (plan) await sales.openWebCheckout(plan, { reference: "web-01" });
}
```

The browser leads back to the app by itself. Coming back proves nothing: `pb.palpay` says what they have.

## An order of your server's

For what your own server sells, it [opens a checkout](https://palbase.studio/docs/palpay/overview) and gives it to the app. `pb.palpay.payments` follows and pays it, as on the web ([Observe before confirming](https://palbase.studio/docs/palpay/overview#observe-before-confirming)). The card form and the buttons a page mounts are the browser's, and are not in the app: `confirm` answers the page of the bank or the provider in `next_action`.

## When a call fails

A refusal is a `PalbaseError` ([Errors](https://palbase.studio/docs/react-native/overview#errors)). Those of a purchase's own:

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

A purchase is tried with a sandbox account of Apple's on a real iPhone, and with a license tester's account on an Android phone with Google Play. [iOS](https://palbase.studio/docs/ios/palpay#check-a-sandbox-build) and [Android](https://palbase.studio/docs/android/palpay#check-a-license-test-purchase) say how.

Access needs no store to try: `palpay:customers:access:grant` gives a test account an entitlement, and the app shows it at once.

## Related

- [PalPay](https://palbase.studio/docs/palpay/overview): the catalog, and selling on the web
- [Purchase screens](https://palbase.studio/docs/palpay/purchase-screens): designing and publishing them
- [Auth](https://palbase.studio/docs/react-native/auth): who the purchase belongs to
