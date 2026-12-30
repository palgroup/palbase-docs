> The full documentation index: https://palbase.studio/llms.txt

# Wallet

`pb.wallet` is what the signed-in person has in the project's wallets, and how they pay with it at a counter. How a wallet is defined, filled and charged by your server is in [Wallets & QR Spend Tokens](https://palbase.studio/docs/wallet/overview). It needs no part of the phone's own.

## Paying at a counter

`useSpendCode` is a code the cashier scans. It is made when it is drawn, renewed when its time is up, and says when it was charged:

```tsx
// src/pay.tsx
import { SpendCodeImage, useSpendCode } from "palbase/react-native";
import { ActivityIndicator, Button, Text, View } from "react-native";
import { pb } from "../palbase";

export function Pay() {
  const code = useSpendCode(pb, "try", { maxAmount: 50_000, currency: "TRY" });
  switch (code.state) {
    case "loading":
      return <ActivityIndicator />;
    case "shown":
      return (
        <View>
          <SpendCodeImage token={code.token} accessibilityLabel="Payment code" />
          <Text>Another comes in {code.left} seconds</Text>
        </View>
      );
    case "charged":
      return <Button title="Paid. Pay again" onPress={code.refresh} />;
    case "failed":
      return <Button title={`${code.error.message} Try again`} onPress={code.refresh} />;
  }
}
```

A code takes no more than `maxAmount`, in the currency's minor units. It is valid for a minute; `ttlSeconds` says otherwise. No new ones are made while the app is in the background.

`SpendCodeImage` draws the QR code dark on white with its margin, in a dark app too, so a scanner reads it. Your server charges what was scanned with `POST /wallet/charge` ([Single-use QR spend tokens](https://palbase.studio/docs/wallet/overview#single-use-qr-spend-tokens-pst_)).

## What happens in a wallet

```tsx
// src/charges.tsx
import { useEffect } from "react";
import { pb } from "../palbase";

/** Calls `changed` each time a balance of the signed-in person's changes. */
export function useBalanceChanges(changed: () => void) {
  useEffect(() => pb.wallet.onEvent(({ type }) => {
    if (type === "wallet.balance_changed") changed();
  }), [changed]);
}
```

An event that came while the app was closed is not told again, so read the balances again when it is back.

## Related

- [Wallets & QR Spend Tokens](https://palbase.studio/docs/wallet/overview): defining wallets, credits, holds and charges
- [PalPay](https://palbase.studio/docs/react-native/palpay): what the app sells
