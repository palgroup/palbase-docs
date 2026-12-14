> The full documentation index: https://palbase.studio/llms.txt

# Wallets & QR Spend Tokens

Palbase includes built-in **closed-loop double-entry wallets** (`fiat` store balance or `points`) with FIFO lot expiration, two-phase holds, instant P2P transfers, real-time balance broadcasts, and single-use **QR spend tokens** (`pst_...`) for POS, cafe, transit, or kiosk payments.

## Defining wallets

Create wallet definitions in Studio (**Wallets**) or via the CLI (`POST /wallet/wallets`, `GET /wallet/wallets`):

```sh
# List configured wallets
palbase wallet:wallets

# Create or update a TRY closed-loop wallet
palbase wallet:wallets:put \
  --key try \
  --name "TRY Wallet" \
  --kind fiat \
  --currency TRY \
  --min 1000 \
  --max 500000
```

Each customer's balance tracks five accounting numbers in minor units:

- **`posted`**: Total settled ledger balance (`available + held - debt`).
- **`held`**: Funds currently reserved by active two-phase holds.
- **`available`**: Spendable balance (`max(0, posted - held)`).
- **`debt`**: Uncovered chargeback debt (automatically freezes spending until settled or forgiven).
- **`frozen`**: When `true`, all spends and holds are blocked (`PUT /wallet/customers/{customer_id}/{wallet_key}/freeze`).

## Customer top-ups & live balance updates

Customers top up their wallet via `pb.wallet.topUp()` (`POST /wallet/me/top-up`) or the drop-in `mountWalletTopUpSheet()` component from `palbase/web/wallet-ui`.

Subscribe to live balance updates over Realtime (the customer's own `wallet:<ref>:<uid>` channel, where `wallet.balance_changed` and `wallet.hold_changed` are told) with zero polling:

```ts
import { createClient } from "palbase/web";

const pb = createClient({
  url: "https://k3xq81w4m.palbase.studio",
  publishableKey: "pb_k3xq81w4m_cZ8yX7wV6uT5",
});

const stop = pb.wallet.onChange((balances) => {
  if (!balances) return;
  for (const b of balances) {
    console.log(b.wallet_key, b.available, b.held, b.frozen);
  }
});

void stop;
```

### Optional Pay with iyzico funding

Check [iyzico approval](https://palbase.studio/docs/payments/iyzico) specifically for wallet top-ups. Commerce approval alone leaves this option disabled. In an eligible TRY wallet, provide `iyzicoIdempotencyKey` on the top-up sheet. Persist a unique key per top-up until its outcome is known.

For a custom screen read `pb.payments.iyzicoSession({ purpose: "top_up" })` first. Only when `available` is true, let the buyer choose a new or last method. Display the full funding amount before confirmation. Reuse the same key and choice after an interruption. Show the credited balance after the server reports it.

```ts
import type { IyzicoChoice, PalbaseClient } from "palbase/web";

async function fundApproved(pb: PalbaseClient, walletKey: string, amount: number, choice: IyzicoChoice, key: string) {
  const intent = await pb.wallet.topUp({
    walletKey, amount, currency: "TRY", iyzico: choice, idempotencyKey: key,
  });
  return pb.payments.present(intent);
}
```

## Two-phase holds (`withWalletHold`)

For rides, food delivery, or metered AI/compute jobs where the final price is known only after work finishes, reserve funds up front with `withWalletHold` from `palbase/server`. If your callback throws, the hold is automatically released; if the final amount is less than reserved, return `settleWalletHold(actualAmount, result)` to commit only what was used and instantly unlock the remainder:

```ts
import { createServer, settleWalletHold, withWalletHold } from "palbase/server";

const palbase = createServer({
  url: process.env.PALBASE_URL!,
  secretKey: process.env.PALBASE_SECRET_KEY!,
});

export async function runMeteredRide(customerId: string, rideId: string) {
  return withWalletHold(
    palbase,
    {
      customerId,
      walletKey: "try",
      amount: 30000, // Reserve up to 300.00 TRY
      idempotencyKey: `ride-hold:${rideId}`,
      ttlSeconds: 1800,
      reference: rideId,
    },
    async (hold) => {
      const actualFare = 18500; // Final metered fare: 185.00 TRY
      return settleWalletHold(actualFare, { rideId, holdId: hold.id, charged: actualFare });
    },
  );
}
```

### A hold's time, and its commit

A hold lives `ttl_seconds`: 60 to 86400, ten minutes when left out (another is `400` on `ttl_seconds`). Give an open hold more time with `POST /wallet/holds/{hold_id}/extend {"ttl_seconds": 600}`. Its time is Palbase's database clock, never your server's.

- **Commit** (`POST /wallet/holds/{hold_id}/commit`) takes the whole hold, or `{"amount": …, "currency": …}` of it: the ledger writes what was taken, and the rest goes back to the wallet in a release of its own. The same commit sent again answers the commit made; another amount is `409 hold_already_committed` with `committed_amount`.
- **After its time** the hold's money is the buyer's again: the next charge, hold or transfer of the wallet lets it go, and the balance counts it as available. A commit then is `409 hold_expired` with `available_now`. Take the amount again from what the wallet has now with `POST /wallet/holds/{hold_id}/retake` — refused `409 insufficient_wallet_balance` as any spend when it is no longer there.
- A payment's hold — its wallet share while the payment is authorized, or a capture or a cancellation of it waits for its answer — is never let go of by its own time: the payment's end commits or releases it.

Extend and retake are your backend's in production: an environment's token makes them in a development environment only (`403 token_out_of_scope` in production).

## Single-use QR spend tokens (`pst_...`)

For in-person POS or kiosk scanning, the customer's app mints a short-lived single-use spend token (`POST /wallet/me/spend-tokens`, default 60 s TTL, max 300 s) and displays it as a QR code using `mountSpendQRView()` from `palbase/web/wallet-ui`:

```ts
import { createClient } from "palbase/web";
import { mountSpendQRView } from "palbase/web/wallet-ui";

const pb = createClient({
  url: "https://k3xq81w4m.palbase.studio",
  publishableKey: "pb_k3xq81w4m_cZ8yX7wV6uT5",
});

export function showCheckoutQr(container: HTMLElement) {
  return mountSpendQRView(container, pb.wallet, {
    walletKey: "try",
    maxAmount: 50000,
    ttlSeconds: 60,
    autoRefresh: true,
    onBalance: (b) => console.log("Live available:", b.available),
  });
}
```

Your POS or merchant backend scans the `pst_...` token and charges it atomically with `POST /wallet/charge` (requiring an `Idempotency-Key`):

```ts
import { createServer } from "palbase/server";

const palbase = createServer({
  url: process.env.PALBASE_URL!,
  secretKey: process.env.PALBASE_SECRET_KEY!,
});

export async function chargeQrToken(spendToken: string, receiptId: string, amountMinor: number) {
  const { data } = await palbase.wallet.chargeWallet({
    headers: { "Idempotency-Key": `pos:${receiptId}` },
    body: {
      spend_token: spendToken,
      amount: amountMinor,
      reference: receiptId,
      reason: "pos_purchase",
    },
  });
  return data;
}
```

## Rewards, adjustments & P2P transfers

- **Credit rewards or goodwill**: `POST /wallet/credit` (requires `Idempotency-Key`, optional `expires_at`).
- **Direct server debit**: `POST /wallet/charge` by `customer_id` or `spend_token` (requires `Idempotency-Key`).
- **Deadlock-free P2P transfer**: `POST /wallet/transfer` atomically moves balance from `from_customer_id` to `to_customer_id` with ordered row locking (requires `Idempotency-Key`).

## Amounts, currencies and keys

- **An amount is read one way.** It is a JSON whole number of the currency's smallest unit (`1000` for 10.00 TRY), 1 to 10¹². `1000.00`, `1e3`, `"1000"`, `null`, a negative number, a member written twice or written in another case (`AMOUNT`) is refused with `400 invalid_amount` and the member's pointer in `field` — nothing moves.
- **Send the currency with the amount.** Credit, charge, hold, commit (with an amount), transfer and spend tokens with `max_amount` take `currency`; one other than the wallet's is refused (`422 currency_mismatch`, with `expected` and `got`). A call without it is still taken in this contract and answered with `Palbase-Deprecated: currency-missing`; the project setting `strict_money` refuses it at once (`400 currency_required`), and so does the contract's next major version. A signed-in user's top-up (`POST /wallet/me/top-up`) and spend token (`POST /wallet/me/spend-tokens` with `max_amount`) name their wallet and so their currency: one sent without it is taken even under `strict_money`, so an app installed with an older SDK keeps working.
- **Too little in the wallet says what is there.** `409 insufficient_wallet_balance` carries `available`, `required`, `missing`, `currency` and `decimals`, so your app can ask the rest by card or say how much more to load.
- **A key is one operation for good.** The same `Idempotency-Key` with the same body is the same operation at any age; with another amount, person or operation it is refused (`422 idempotency_key_reused`; on a credit, a charge or a transfer the answer's `original` says what the key made). A refusal that moved nothing (too little money, a wallet that does not exist yet, a busy wallet) is not the key's answer: top up and send the same key again. Keys beginning with `palbase:` are the module's own and are refused (`400 reserved_idempotency_key`); any other key is yours, `refund:<order>` included.
- **A busy wallet is asked again.** Two changes to one wallet at once answer the second `503 wallet_busy` with `Retry-After: 1`; nothing was done, and retrying with the same key is safe.

## A company's ceilings

A wallet can carry ceilings your company sets, all off unless set: `load_max` (the most one credit may put in), `load_daily_max` (the most one person may be loaded in a day, UTC) and `batch_total_max` (the most one batch load may put in). A credit past one is refused `422 load_limit` with `limit` and `would_be`, and nothing is loaded. Set them on `POST /wallet/wallets` with a number from 1 to 10¹² — 0 is never "no limit", and `null` is refused. Turn one off by naming it in `clear`: `{"key":"try", …, "clear":["load_max"]}`. A save that does not name a ceiling leaves it as it is, so renaming a wallet keeps its ceilings. A single credit carries no second figure to check against, so these ceilings are what holds a credit sent with the wrong unit (100 times too much).

## Related

- [Ledger, Drift & Audit Export](https://palbase.studio/docs/payments/audit)
- [Refunds & Disputes](https://palbase.studio/docs/payments/refunds-disputes)
- [Web SDK](https://palbase.studio/docs/payments/web-sdk)
