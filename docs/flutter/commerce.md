> The full documentation index: https://palbase.studio/llms.txt

# Commerce

`pb.commerce` is the project's store in the app: its catalog, the shopper's cart, a guest's too, and what they bought. It is a package of its own, `palbase_commerce`. How the store is set up, and how an order is paid and given back, is in [Commerce](https://palbase.studio/docs/commerce/overview).

```sh
flutter pub add palbase_commerce
```

## Quick example

```dart
import 'package:palbase_commerce/palbase_commerce.dart';

final found = await pb.commerce.api.storefrontListProducts(q: 'espresso');
final offer = found.products.first.buybox!;

final cart = await pb.commerce.createCart(currency: offer.currency, shippingCountry: 'TR');
final view = pb.commerce.cart(cart.id!, storeId: offer.storeId!);
final filled = await view.add(offer.listingId!, quantity: 2);
debugPrint('${filled.totalAmount} ${filled.currency}');
```

Amounts are in the currency's minor units, and every total is the server's.

## The cart on the screen

`pb.commerce.cart` is a `ValueListenable` that Flutter's own builder draws now and whenever the cart, a price or the stock changes. It is followed for as long as it is drawn, and there is nothing to dispose of.

```dart
import 'package:palbase_commerce/palbase_commerce.dart';

class Cart extends StatelessWidget {
  const Cart({super.key, required this.cart, required this.buy});

  final CartView cart;
  final void Function(CommerceCart shown) buy;

  @override
  Widget build(BuildContext context) => ValueListenableBuilder(
    valueListenable: cart,
    builder: (context, state, _) => ListView(
      children: [
        if (state.failure ?? state.liveFailure case final failure?)
          TextButton(onPressed: cart.refresh, child: Text('${failure.message} Try again')),
        for (final line in state.cart?.lines ?? const <CommerceCartLine>[])
          ListTile(
            title: Text('${line.quantity} × ${line.title}'),
            trailing: TextButton(onPressed: () => cart.removeLine(line.id!), child: const Text('Remove')),
          ),
        if (state.cart case final shown?)
          FilledButton(onPressed: () => buy(shown), child: Text('Buy for ${shown.totalAmount} ${shown.currency}')),
      ],
    ),
  );
}
```

| Member of the view | What it does |
|---|---|
| `value.cart` | The cart. While it cannot be read again, it is what it was |
| `value.failure` | Why it could not be read |
| `value.liveFailure` | Why the store's changes do not come by themselves |
| `add(listingId, quantity: …)` | Puts a listing in |
| `changeLine(lineId, quantity: …, selected: …)` | How many there are, or whether the line is bought with the others |
| `removeLine(lineId)` | Takes it out |
| `applyPromoCode(code)`, `removePromoCode(code)` | A promo code. One that does not apply is not refused: it is not in the cart's `promoCodes` |
| `selectShipping(optionId)` | How the store sends it: an option's id, which your server gives the app from `GET /commerce/shipping-options`. `store` names another store of the cart's |
| `update(email: …, shippingAddress: …, …)` | Who buys, and where it goes. Only what is given changes |
| `refresh()` | Reads it again |

Each change answers the cart after it, and what the server refuses is thrown: `insufficient_inventory` when there are not that many, `listing_unavailable` when it is not sold any more.

## A guest's cart

A cart opened with nobody signed in comes with its `guestToken`, given once. Keep it with the cart's id, in the device's secure storage, and take the cart up again after the app was closed:

<!-- given: cartId: String, guestToken: String -->

```dart
import 'package:palbase_commerce/palbase_commerce.dart';

final cart = await pb.commerce.resumeGuestCart(cartId, guestToken: guestToken);
```

While the app runs, the SDK keeps the token itself. When the guest signs in, give the cart to them. The answer is the cart to go on with: their own, with the guest's lines in it, when they had one.

<!-- given: cartId: String -->

```dart
import 'package:palbase_commerce/palbase_commerce.dart';

final theirs = await pb.commerce.mergeCart(cartId);
debugPrint('Go on with ${theirs.id}');
```

## Buying

A purchase is of the cart as the shopper saw it, so pass the one that was on the screen when they tapped:

<!-- given: shown: CommerceCart, askAgain: void Function() -->

```dart
import 'package:palbase_commerce/palbase_commerce.dart';

final purchase = pb.commerce.purchase(shown, returnUrl: Uri.parse('myapp://orders'));
try {
  final order = await purchase.place();
  debugPrint('Order ${order.orderNumber}: ${order.status}');
} on PalbaseException catch (e) {
  if (e.code != 'cart_changed') rethrow;
  // Nothing was bought: show the new total, and ask again.
  askAgain();
}
```

It buys once. Keep `purchase` until its outcome is known, and `place()` it again after an answer that was lost or an order that is still `creating`: it answers the order that was made. When anything of it changes, make another.

| Argument | What it says |
|---|---|
| `method` | `CartPaymentMethod.card` unless told otherwise, `wallet`, `cashOnDelivery` or `bankTransfer`. The last two are taken where the project sells that way ([How an order is paid](https://palbase.studio/docs/commerce/overview#how-an-order-is-paid)) |
| `walletKey`, `walletAmount` | The wallet that pays: all of it by `wallet`, or `walletAmount` of it with the rest by card |
| `returnUrl` | Where a payment page leads back to |
| `contact` | The buyer's details, for a payment that is refused with `payment_contact_required` |

### Taking the payment

What is left to pay is in `order.checkout`. With PalPay, its session goes to [`palbase_palpay`](https://palbase.studio/docs/flutter/palpay#an-order-of-your-servers):

<!-- given: order: CommerceCheckoutResponse -->

```dart
import 'package:palbase_commerce/palbase_commerce.dart';
import 'package:palbase_palpay/palbase_palpay.dart';

if (order.checkout?.palpay case final session?) {
  final payment = await pb.palpay.payments.confirm(PalPayCheckout.fromJson(session.toJson()));
  debugPrint('Open ${payment.nextAction?.url}');
}
```

## Orders, returns and the rest

`pb.commerce.api` has every call of the module's API:

```dart
import 'package:palbase_commerce/palbase_commerce.dart';

final orders = await pb.commerce.api.listMyOrders(limit: 20);
for (final order in orders.orders) {
  debugPrint('${order.orderNumber}: ${order.status}');
}
```

| Call | What it does |
|---|---|
| `storefrontListProducts(…)`, `storefrontSearchProducts(…)`, `storefrontSuggest(…)` | The catalog, searched and filtered |
| `storefrontGetProduct(id)` | A product, its variants and its offers |
| `getMyOrder(id)`, `getMyOrderDownloads(id)` | One order, and what it lets the person download |
| `getGuestOrder(orderNumber, xCommerceGuestToken: …)` | A guest's order, with the `guestAccessToken` its purchase answered |
| `issuePickupCode(storeOrderId, …)` | The code that hands an order over at the counter |
| `requestMyReturn(storeOrderId, …)`, `listMyReturns()` | Giving something back |
| `createProductReview(id, …)`, `voteReview(id, …)` | Reviews |
| `sellerListStoreOrders(storeId)` and the other `seller…` calls | What a store's member does in their own store |

## Related

- [Commerce](https://palbase.studio/docs/commerce/overview): stores, payment, returns
- [Promotions](https://palbase.studio/docs/commerce/promotions): what a promo code does
- [Wallet](https://palbase.studio/docs/flutter/wallet): paying from a wallet
