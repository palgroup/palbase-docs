> The full documentation index: https://palbase.studio/llms.txt

# Wallet

`pb.wallet` is what the signed-in person has in the project's wallets, and how they pay with it at a counter. It is a package of its own, `palbase_wallet`. How a wallet is defined, filled and charged by your server is in [Wallets & QR Spend Tokens](https://palbase.studio/docs/wallet/overview).

```sh
flutter pub add palbase_wallet
```

## The person's balances

`pb.wallet.balances` is a `ValueListenable` that Flutter's own builder draws now and whenever a balance changes. It is followed for as long as it is drawn, and there is nothing to dispose of. Amounts are in the currency's minor units.

```dart
import 'package:palbase_wallet/palbase_wallet.dart';

class Balance extends StatelessWidget {
  const Balance({super.key});

  @override
  Widget build(BuildContext context) => ValueListenableBuilder(
    valueListenable: pb.wallet.balances,
    builder: (context, state, _) {
      if (state.failure case final failure?) {
        return TextButton(onPressed: pb.wallet.balances.refresh, child: Text('${failure.message} Try again'));
      }
      final balance = state.balance('try');
      return Text('${(balance?.available ?? 0) / 100} TRY');
    },
  );
}
```

| Member of the state | What it is |
|---|---|
| `balances`, `balance(walletKey)` | Each wallet the person has something in: `available`, `held`, `debt`, `frozen` |
| `isLoading` | They are being read for the first time |
| `signedOut` | Nobody is signed in. It goes on with whoever signs in next |
| `failure` | Why they could not be read. `refresh()` tries again |

## Paying at a counter

`pb.wallet.spendCode` is a code the cashier scans. It is made when it is drawn, renewed when its time is up, and says when it was charged:

```dart
import 'package:palbase_wallet/palbase_wallet.dart';

class Pay extends StatelessWidget {
  const Pay({super.key});

  @override
  Widget build(BuildContext context) {
    final code = pb.wallet.spendCode('try', maxAmount: 50000, currency: 'TRY');
    return ValueListenableBuilder(
      valueListenable: code,
      builder: (context, state, _) => switch (state) {
        SpendCodeLoading() => const SizedBox.square(dimension: 240),
        SpendCodeShown(:final token, :final left) => Column(
          children: [SpendCodeImage(token), Text('Another comes in ${left.inSeconds} seconds')],
        ),
        SpendCodeCharged() => TextButton(onPressed: code.refresh, child: const Text('Paid. Pay again')),
        SpendCodeFailed(:final failure) => TextButton(onPressed: code.refresh, child: Text(failure.message)),
      },
    );
  }
}
```

A code takes no more than `maxAmount`. It is valid for a minute; `validFor` says otherwise, up to five. No new ones are made while the app is in the background.

`SpendCodeImage` draws the QR code dark on white with its margin, in a dark app too, so a scanner reads it. Your server charges what was scanned with `POST /wallet/charge` ([Single-use QR spend tokens](https://palbase.studio/docs/wallet/overview#single-use-qr-spend-tokens-pst_)).

To draw a code yourself, `createSpendToken` makes one token, and its `spendToken` is what the cashier scans:

```dart
import 'package:palbase_wallet/palbase_wallet.dart';

final token = await pb.wallet.createSpendToken('try', maxAmount: 50000, currency: 'TRY');
debugPrint('Valid until ${token.expiresAt.toLocal()}');
```

## What happens in a wallet

`pb.wallet.events` tells what happens, as it happens. `event.charged(walletKey)` says whether the wallet was charged:

```dart
import 'package:palbase_wallet/palbase_wallet.dart';

final listening = pb.wallet.events.listen((event) {
  if (event.charged('try')) debugPrint('Charged ${event.payload['amount']}');
});
```

An event that came while the app was closed is not told again. The balances are read again when it is back.

## Putting money in

`pb.palpay.payments.topUp` opens a checkout that fills the person's wallet ([PalPay](https://palbase.studio/docs/flutter/palpay#an-order-of-your-servers)).

## Related

- [Wallets & QR Spend Tokens](https://palbase.studio/docs/wallet/overview): defining wallets, credits, holds and charges
- [Commerce](https://palbase.studio/docs/flutter/commerce): paying for a cart from a wallet
- [PalPay](https://palbase.studio/docs/flutter/palpay): topping up
