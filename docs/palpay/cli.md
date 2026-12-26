> The full documentation index: https://palbase.studio/llms.txt

# Operate PalPay from the terminal

Use the [Palbase CLI](https://palbase.studio/docs/cli/overview) for project setup, payment operations, reporting and [purchase screens](https://palbase.studio/docs/palpay/purchase-screens). The CLI ships with the Palbase npm package. An agent can inspect commands and schemas offline. The following examples use a POSIX shell, `jq` and `uuidgen`.

## Choose the project

Sign in with the Palbase CLI. A CI job can receive a scoped `PALBASE_TOKEN` through its secret store. Use an existing organization or create one with `palbase orgs:create <name>`. To create a new project, set `ORG` to the organization ID and run the following once. For an existing project, skip creation and use its project ID and environment reference.

```sh
set -eu
umask 077
private=$(mktemp -d)
palbase projects:create shop --org "$ORG" --non-interactive --json --yes > "$private/project.json"
PROJECT_ID=$(jq -er '.project.id' "$private/project.json")
ENV_REF=$(jq -er '.environment.ref' "$private/project.json")
```

Keep the project response private. It contains keys. Register an app with `palbase apps:create` and configure its origin or bundle identifier with `palbase apps:env:set` when your app needs it. A new project starts with its own environment. Every environment can use PalPay with test money.

```sh
set -eu
umask 077
work=$(mktemp -d)
palpay_demo() {
  palbase "$@" -P "$PROJECT_ID" -E "$ENV_REF" --non-interactive --json
}
palpay_demo palpay:settings:get > "$work/settings.json"
jq -e '.sandbox == true' "$work/settings.json"
palpay_demo palpay:routes > "$work/routes.json"
jq -e '(.rules | length) == 0' "$work/routes.json"
```

The order example assumes the sandbox simulator. No payment provider account or provider key is needed for that path. Stop here if the selected project already has routes. Keep those routes intact. An approved live configuration uses the same [application calls](https://palbase.studio/docs/palpay/overview).

## Connect a registered app

Set `APP_SLUG` to your web app's slug. Run `palpay_demo apps:sdkconfig "$APP_SLUG" > "$work/app.json"` in the same shell. The build can read `.url` and `.publishable_key` and pass them as `url` and `publishableKey` to [createClient](https://palbase.studio/docs/web/overview). A build that uses the project manifest can use `palbase apps:sync` instead. Keep the operator login, project response and any provider credentials off the device.

For a fresh buyer in an isolated test environment, run `palpay_demo auth:test-users:create --count 1 --yes > "$work/buyer.json"`. Use the generated credentials in `.users[0]` to sign in through the app's normal auth client. This creates a user. Keep the file out of logs and source control and remove it after your test.

## Discover a command before executing it

```sh
palbase palpay:guide --json --non-interactive
palbase palpay:commands --json --non-interactive > "$work/commands.json"
jq '.commands[] | select(.command == "palpay:payments:create")' "$work/commands.json"
palbase palpay:describe payments:create --non-interactive --json
palbase palpay:schema payments:create --non-interactive --json > "$work/order.schema.json"
palbase palpay:schema payments:create --response --non-interactive --json > "$work/result.schema.json"
```

Read `commands` for each API operation, its role, method, path, input and retry requirements. `tools` contains the local authoring and discovery commands. `external` names steps such as opening a browser checkout or receiving a store notification. Use their `start` and `observe` commands to prepare and follow the process. A terminal cannot approve a charge on the buyer's behalf or sign a store receipt.

| Role | Identity |
| --- | --- |
| `project` | Authorized Palbase CLI session or access token. Check `environment_token` on the command before using an environment token. |
| `app` | Set `PALBASE_PUBLISHABLE_KEY` for the selected project. |
| `customer` | Also supply `PALBASE_USER_ACCESS_TOKEN` from the signed-in customer's app session. Use `palpay:me:state` to check the account. |
| `public` | A public resource such as the shop logo. |

Give the job only the credentials for the role it uses. Never paste a customer token, callback payload, private checkout URL or provider key into an agent prompt. For `input: stdin`, use `--file -` and pipe the body from a trusted process. When `--out` is supported, choose an unused path outside the repository. Sensitive responses go into a private file. Ordinary output omits private fields.

## Check the destination and handle timeouts

Use `--dry-run` on a command that lists it in its help. The CLI checks local input and reports `sent: false`. Compare `target.project` and `target.environment` with the selectors you supplied. The CLI follows the directory choice from `palbase use` when it applies. Passing only `-P` leaves the environment unset. A missing selector appears as `null`.

Offline previews always return `target.resolved: false`. A value of `true` for `target.token_bound` means the CLI detected an environment token. The server still has to verify the token, the destination and your permissions. Read `palpay:settings:get` with the same flags and confirm the environment reference and sandbox state before sending a change.

You can preview a paywall template, a public asset upload, a StoreKit file or a local Xcode certificate registration this way. Template availability, catalog mappings and checks that require a project connection run when you execute the command.

Each HTTP request has a 60 second timeout by default. Set `--request-timeout-ms` to change it. With `--json`, a timeout returns `error: "request_timeout"` and exit code 1. A write may already have reached the server. Look up the order or read the current revision before retrying. Keep the original input and idempotency key together. Invalid arguments return exit code 2.

If two requests use the same key at once, the second can return `idempotency_key_in_use`. Wait the number of seconds in `retry_after`, then retry with the same key and unchanged input. A response of `idempotency_key_reused` means the input changed. Check the original order before creating a new one.

A request can be refused before a payment provider was asked, for example because a seller is not approved yet or a field is wrong. Remove the cause, then send it again with the same key. Once a provider has refused, its answer stays with the key for a day. Use a new key after you change the account at the provider.

## Create one sandbox order

Use a unique reference for the order. The example charges TRY 100.00 in minor units. Validate the request locally before sending it. Only pass `--yes` for an intended change.

```sh
order="doku-$(uuidgen)"
jq -n --arg id "$order" '{
  order_ref: $id, amount: 10000, currency: "TRY",
  payer: {kind: "guest", reference: $id}
}' > "$work/order.json"
palpay_demo palpay:payments:create --file "$work/order.json" --idempotency-key "$order" --dry-run \
  > "$work/preview.json"
jq -e --arg project "$PROJECT_ID" --arg env "$ENV_REF" '
  .valid == true and .sent == false and .target.resolved == false and
  .target.project == $project and .target.environment == $env
' "$work/preview.json"
jq -e --arg env "$ENV_REF" '.sandbox == true and .environment == $env' "$work/settings.json"
palpay_demo palpay:payments:create --file "$work/order.json" --idempotency-key "$order" --yes \
  --out "$work/created.json"
payment=$(jq -er '.payment | select(.provider == "simulator") | .id' "$work/created.json")
palpay_demo palpay:payments:get "$payment"
```

Send only `checkout` from the private result to the intended buyer over an authenticated connection. Use the app's `pb.palpay.payments` model. Start payment on a buyer action and keep observing. The example below assumes the simulator has reached `processing` on its first attempt. Check the state first.

```sh
palpay_demo palpay:payments:get "$payment" > "$work/before.json"
jq -e '.payment.status == "processing" and .payment.attempt == 1' "$work/before.json"
jq -n --arg ref "$order-paid" '{event_ref:$ref, attempt:1, outcome:"paid"}' |
  palpay_demo palpay:sandbox:payment "$payment" --file - --idempotency-key "$order-paid" --yes
palpay_demo palpay:payments:get "$payment" > "$work/paid.json"
jq -e '.payment.status == "paid" and .refundable == 10000' "$work/paid.json"
jq -n --arg ref "$order-return" '{reference:$ref, amount:10000}' |
  palpay_demo palpay:payments:refund "$payment" --file - --idempotency-key "$order-return" --yes
palpay_demo palpay:finance:ledger --payment-id "$payment"
palpay_demo palpay:finance:ledger:export --payment-id "$payment" --out "$work/entries.csv"
```

Check the refunded state and the ledger. A closed browser window or a redirect alone cannot establish settlement. Delete temporary private files once you have finished processing the results.

## Try a membership in the simulator

Publish the `workshop` screen from [purchase screens](https://palbase.studio/docs/palpay/purchase-screens) first and set `APP_SLUG` to your registered web app. This creates a test buyer and starts the monthly plan, as your app does when the buyer confirms. The `member` helper gives the buyer's token to the buyer's own commands only.

```sh
palpay_demo apps:sdkconfig "$APP_SLUG" > "$work/app.json"
palpay_demo auth:test-users:create --count 1 --token --yes > "$work/member.json"
member() {
  (
    PALBASE_PUBLISHABLE_KEY=$(jq -er '.publishable_key' "$work/app.json")
    PALBASE_USER_ACCESS_TOKEN=$(jq -er '.users[0].access_token' "$work/member.json")
    export PALBASE_PUBLISHABLE_KEY PALBASE_USER_ACCESS_TOKEN
    palpay_demo "$@"
  )
}
join="member-$(uuidgen)"
jq -n '{channel:"web", max_schema:2, locale:"en"}' |
  member palpay:placements:resolve workshop --file - --yes --out "$work/offer.json"
jq --arg ref "$join" '.offering.plans[] | select(.product == "pro" and .plan == "month") |
  {product, plan, placement, currency, channel, quote, quantity: 1, reference: $ref}
' "$work/offer.json" > "$work/join.json"
member palpay:me:offers:purchase --file "$work/join.json" --idempotency-key "$join" --yes \
  --out "$work/joined.json"
purchase=$(jq -er '.purchase | select(.mode == "simulator") | .id' "$work/joined.json")
```

The purchase stays `pending` and unlocks nothing until its first payment. Confirm it, check the buyer's access, then renew it once. Each event names the version it was made on, so the helper reads the purchase first.

```sh
simulate() {
  version=$(palpay_demo palpay:purchases:get "$purchase" | jq -er '.purchase.version')
  jq -n --arg ref "$join-$1" --argjson version "$version" --arg action "$1" \
    '{event_ref: $ref, version: $version, action: $action}' |
    palpay_demo palpay:sandbox:subscription "$purchase" --file - --idempotency-key "$join-$1" --yes
}
simulate confirm
member palpay:me:state | jq -e 'any(.grants[]; .entitlement == "pro" and .active)'
simulate advance
palpay_demo palpay:subscriptions:invoices --purchase-id "$purchase" > "$work/invoices.json"
jq -e '[.data[] | select(.state == "paid")] | length == 2' "$work/invoices.json"
```

The `simulations` list in `palpay:purchases:get` names the actions the membership takes now. `fail` declines a renewal: the membership turns `past_due` and the access closes. From there `recover` collects the payment and `expire` ends the membership.

Refund the newest invoice in full and check that the access closed.

```sh
jq -er '.data | max_by(.starts_at)' "$work/invoices.json" > "$work/newest.json"
jq --arg ref "$join-return" '{reference: $ref, amount}' "$work/newest.json" |
  palpay_demo palpay:payments:refund "$(jq -er '.payment_id' "$work/newest.json")" --file - \
    --idempotency-key "$join-return" --yes
member palpay:me:state | jq -e 'all(.grants[]; .entitlement != "pro" or (.active | not))'
```

## Read the reports

The summary adds up what was charged, refunded and kept, by currency. The audit compares every payment with the journal: a difference or a pending cost needs a look before you rely on the totals.

```sh
palpay_demo palpay:finance:summary
palpay_demo palpay:finance:ledger:audit > "$work/audit.json"
jq -e 'all(.data[]; .differences == 0 and .pending_costs == 0)' "$work/audit.json"
palpay_demo palpay:subscriptions:overview
```

The overview counts the memberships whose paid period covers today. `advance` moves a membership's dates into the future and leaves today where it is. If you then refund the later period, the first one is still paid and counts until it ends, though the access is closed. To see a refund lower the count at once, refund a membership you have not advanced.

## Handle retries and errors

Keep a write's key, target, caller and exact input file until its outcome is known. Reordering JSON fields can change the request fingerprint. After a lost response, repeat the same command with the original input and key. If the command uses `--out`, select a fresh path. For a different operation, use a new key.

Check the exit code before using stdout. `--json` emits a single document. Keep stderr separate. Exit code 1 covers rejections and validation findings. Exit code 2 covers usage and input errors. Inspect `error`, `request_id` and any validation `problems`. A revision conflict means another writer changed the resource. Read the latest draft, merge the intended edits and validate the new request. Reusing a key with a changed request can return `idempotency_key_reused`.

## Find the next operation

Use `palbase palpay:describe` with any command below. The [CLI reference](https://palbase.studio/docs/cli/reference) lists the arguments and flags.

| Task | Useful commands |
| --- | --- |
| Configure the shop and providers | `palpay:settings:set`, `palpay:connections:check`, `palpay:routes:set`, `palpay:web:readiness` |
| Share a payment request | `palpay:links:policy:get`, `palpay:links:policy:set`, `palpay:links:issue`, `palpay:links:revoke` |
| Check a buyer action | `palpay:checkout:read`, `palpay:checkout:installments`, `palpay:checkout:form` |
| Capture, cancel, refund or reconcile | `palpay:payments:capture`, `palpay:payments:cancel`, `palpay:payments:refund`, `palpay:payments:recheck` |
| Collect an invoice | `palpay:customers:profile:set` (an invoice needs a name, an email address and a billing address), `palpay:customers:invoices:issue`, `palpay:invoices:send`, `palpay:invoices:sync`, `palpay:invoices:void` |
| Manage customers and companies | `palpay:customers:state`, `palpay:customers:profile:set`, `palpay:companies:invoices` |
| Manage sellers, shares and cases | `palpay:sellers:enroll`, `palpay:sellers:onboard`, `palpay:splits:decide`, `palpay:disputes:sync`, `palpay:risk:decide` |
| Review costs and balances | `palpay:finance:summary`, `palpay:finance:ledger:audit`, `palpay:finance:comparisons`, `palpay:finance:wallet:export` |
| Publish products and terms | `palpay:catalog:validate`, `palpay:catalog:publish`, `palpay:monetization:settings:set` |
| Offer memberships and discounts | `palpay:subscriptions:manage`, `palpay:offers:rules:set`, `palpay:coupons:create`, `palpay:customers:coupons:issue` |
| Manage access and credits | `palpay:customers:access:grant`, `palpay:customers:credits:grant`, `palpay:customers:limits:set`, `palpay:customers:spend:hold`, `palpay:finance:usage:audit` |
| Publish and compare screens | `palpay:paywalls:validate`, `palpay:paywalls:publish`, `palpay:placements:set`, `palpay:experiments:results`, `palpay:placements:results` |
| Configure a store | `palpay:stores:grant`, `palpay:stores:connect`, `palpay:stores:check`, `palpay:stores:test-notification`, `palpay:stores:disconnect` |
| Reconcile a Google Play refund | `palpay:subscriptions:invoices`, `palpay:stores:recheck-invoice` |
| Check store delivery | `palpay:me:stores:prepare`, `palpay:me:stores:report`, `palpay:purchases:get` |

Use [the checkout appearance example](https://palbase.studio/docs/palpay/overview) for colors, the public logo and brand visibility. Use the [purchase screen workflow](https://palbase.studio/docs/palpay/purchase-screens) for a local file, previews, revisions and publication. Connecting a store requires its own app identity and credentials. Use the official store or payment provider flow for buyer verification, onboarding and signed events. Keep those steps separate from project configuration.

A connected Wallet is required for Wallet reports. Merchant onboarding, identity verification, store product approval and signed notifications depend on the selected provider. Keep test notifications on the dedicated sandbox endpoints.

## Copy a setup to another environment

Products, prices, the look of the checkout, purchase screens and placements can go from one environment to another as one reviewed publication. Customers, saved cards, payment pages, balances, granted access and provider accounts stay where they are: a plan that names any of them is refused. Real payments need no copy. An environment opens them beside its test payments with the setup it already has.

Set `FROM` and `TO` to the two environments and read both.

```sh
palbase palpay:configuration:get -P "$PROJECT_ID" -E "$FROM" --json --non-interactive > "$work/from.json"
palbase palpay:configuration:get -P "$PROJECT_ID" -E "$TO" --json --non-interactive > "$work/to.json"
jq -n --slurpfile from "$work/from.json" --slurpfile to "$work/to.json" \
  '{environment: $to[0].environment, base_revision: $to[0].revision, catalog: $from[0].catalog, branding: $from[0].branding}' > "$work/plan.json"
palbase palpay:configuration:preview --file "$work/plan.json" -P "$PROJECT_ID" -E "$TO" --json --non-interactive > "$work/preview.json"
```

The preview changes nothing. Read what it would publish, then publish the same plan with its digest.

```sh
jq -n --slurpfile plan "$work/plan.json" --slurpfile preview "$work/preview.json" \
  '{plan: $plan[0], digest: $preview[0].digest}' > "$work/publish.json"
palbase palpay:configuration:publish --file "$work/publish.json" --idempotency-key "$COPY_KEY" -P "$PROJECT_ID" -E "$TO" --json
```

- **Purchase screens.** Read the published definition with `palpay:paywalls:versions:get` and add it to the plan as `paywalls: [{"key": "main", "definition": …}]`. A placement in the same plan shows it as `"paywall_id": "@main"`. Upload the screen's pictures to the target first with `palpay:paywalls:assets:upload` and put their new IDs in the definition.
- **Store products.** Where the target's App Store or Google Play products have other IDs, set `store_ids` on the product's `ios` or `android` channel in the plan. One store product belongs to one plan.
- **Refusals.** `invalid_catalog` and `invalid_screen` name the first problem. `configuration_changed` means somebody published in the target after you read it, or the plan is not the one you previewed. Read the target again and make a new preview. `wrong_environment` means the plan was sent to an environment it does not name.

## Register a shop and check a payout

This walkthrough uses a company selling its own goods through a connected Stripe sandbox account. For a marketplace seller, use the seller commands instead. The shop receives the charge in its connected account. Stripe arranges the payout to the shop's verified bank account. PalPay records the provider fee and the platform fee separately.

Use the `palpay_demo` function and private directory from [Choose the project](#choose-the-project). Use a project member or organization identity with the required permissions. Set `COUNTRY` and `CURRENCY` to the business country and settlement currency. Read the application before requesting an account.

```sh
palpay_demo palpay:settings:get | jq -e --arg ref "$ENV_REF" '.sandbox == true and .environment == $ref'
palpay_demo palpay:merchant:application --country "$COUNTRY" --currency "$CURRENCY" --out "$work/application.json"
jq '.application | {state, missing, pending, revision}' "$work/application.json"
```

If the project already has an application, continue with it. If several platform connections qualify, an authorized operator can reserve the intended one with `palpay:connections:reserve-merchant`. For a new application, set `SITE` to the shop's website and `ACTIVITY` to a short description of the goods or services. Leave identity documents and bank details to the verification form.

```sh
jq -n --arg country "$COUNTRY" --arg currency "$CURRENCY" --arg site "$SITE" --arg activity "$ACTIVITY" \
  '{country: $country, currency: $currency, business_type: "company", site: $site, activity: $activity, sales_model: "own_goods"}' > "$work/shop.json"
palpay_demo palpay:merchant:apply --file "$work/shop.json" --idempotency-key "$APPLY_KEY" --dry-run
```

After reviewing the input, run the last command without `--dry-run`. If the CLI requires confirmation on a production environment, verify the project, environment and sandbox state again before adding `--yes` to that write. Use distinct, saved keys for the application, each new review and the connection. On a transport failure, retry the same operation with the same input and key.

1. Run `palpay_demo palpay:merchant:sync --idempotency-key "$REVIEW_KEY" --out "$work/review.json"` to request the account and read its requirements.
2. If the provider needs information, use `palpay_demo palpay:merchant:onboard --out "$work/verification.json"`. Let only the business representative open the private URL. Keep it out of logs. Request a new link if it expires.
3. After the representative returns, call `palpay:merchant:sync` with a new review key. Read `palpay:merchant:application` into a new file. The return page alone cannot confirm the result.
4. Once the provider has verified the application and enabled card payments, charges and payouts, the connection administrator can use `palpay:merchant:connect --file -` with the application’s `id` as `application_id` and its current `revision` on standard input and its own idempotency key. Review signed notifications and routes separately. Connecting the shop leaves existing routes unchanged.

For a connected shop, set `PAYMENT_ID` to one of its PalPay payment IDs and `REPORT_DATE` to a Stripe automatic payout report day in UTC. Start with a fresh private directory for each check. A payout may be created on a later day than the charge.

```sh
statement=$(mktemp -d)
palpay_demo palpay:merchant:application --out "$statement/shop.json"
jq '.application | {payout_interval, payout_delay_days}' "$statement/shop.json"
account=$(jq -er 'select(.sandbox) | .application | select(.state=="verified") | .connection_id | strings | select(length>0)' "$statement/shop.json")
palpay_demo palpay:merchant:status --connection "$account" > "$statement/status.json"
jq -e --arg id "$account" '.connections[] | select(.id==$id and .scope=="merchant") | {charges, payouts, signed_hooks}' "$statement/status.json"
palpay_demo palpay:payments:get "$PAYMENT_ID" --out "$statement/sale.json"
jq -e --arg id "$account" '.payment | .account_ref==$id and .provider=="stripe"' "$statement/sale.json"
palpay_demo palpay:finance:statement "$PAYMENT_ID" --date "$REPORT_DATE" --verify --out "$statement/report.json"
jq -e --arg day "$REPORT_DATE" --arg id "$PAYMENT_ID" '
  select(.sandbox and .payment_id==$id and .report.date==$day)
  | {charged: .receipt.charged, provider_fee: .proceeds.provider_fee,
     service_fee: .proceeds.service_fee, net: .proceeds.net,
     charge_balance: .receipt.charge_balance, payout: .report.status}
' "$statement/report.json"
```

Amounts use the currency's minor units. For example, a sale of 2,500 cents with a provider fee of 63 cents and a platform fee of 5 cents leaves the shop 2,432 cents before refunds or disputes. Payout permission establishes account eligibility. Check the individual charge against the payout report before marking it paid out. Sandbox transactions never transfer real funds.

Read the [payout schedule](https://docs.stripe.com/connect/manage-payout-schedule) from the last merchant sync. `payout_interval` is how often Stripe schedules payouts. `manual` means a payout requires a separate request. `payout_delay_days` is the settlement delay Stripe reported for the account. Stripe determines how to count the days. Leave missing values unknown.

When Stripe reports the [balance transaction](https://docs.stripe.com/api/balance_transactions/object), `charge_balance` shows the original charge's gross amount, total fee and net amount in its **settlement currency**. The fee already includes any service fee charged to the shop. In the example above it is 68 cents. Check the currency before comparing amounts. Later refunds affect `proceeds` separately. `available_on` and `status` describe availability in the connected account's Stripe balance. Only a matched payout identifies which transfer included the charge.

Keep both open results under review.

- `unconfirmed` means no eligible automatic payout could be matched to this charge for that UTC date. Check later report dates. A manual payout cannot establish an individual sale’s inclusion.
- `incomplete` means some of the report could not be checked. For example, Stripe may still be preparing the [payout breakdown](https://docs.stripe.com/api/payouts/object#payout_object-reconciliation_status). Repeat the same read for that date. Do not create another payment or payout.

For a matched payout, the status describes the provider’s report. Recheck it if the bank later returns funds. Confirm final receipt against the shop’s bank statement.

## Follow a Stripe dispute

Use the project and environment that issued the payment. Set `PAYMENT_ID` to the PalPay payment ID. Use a fresh `CHECK_KEY` for each new check and keep it for retries of that check.

```sh
palpay_demo palpay:disputes:sync "$PAYMENT_ID" --idempotency-key "$CHECK_KEY" --yes > "$work/cases.json"
jq -r '.data[] | [.id, .state, .currency, .amount, .fee] | @tsv' "$work/cases.json"
```

A case may arrive after a successful payment. Choose its PalPay ID as `DISPUTE_ID`. Confirm that the payment, connected account, currency and amount match. Read the deadline and state before submitting evidence.

```sh
palpay_demo palpay:disputes:get "$DISPUTE_ID" > "$work/dispute.json"
jq -e --arg p "$PAYMENT_ID" --arg c "$CONNECTION_ID" '
  .dispute | .payment_id == $p and .account_ref == $c and .state == "needs_response"
' "$work/dispute.json"
```

For a response, use `palpay:disputes:respond` with the case ID, an evidence file in the command's JSON format and its own idempotency key. The [connected account permission](https://palbase.studio/docs/palpay/overview#stripe-connect-permissions) must allow writing. A submission acknowledges the request. Sync again to learn the decision. Check the hold, chargeback and dispute fees separately in `palpay:finance:statement`.

If a response is lost, retry with the same key. A recorded rejection can also replay after the permission changes. Before starting a new submission, confirm the provider rejected the first one, verify the permission on the original account and check that the same case still needs a response. If the outcome is uncertain, reconcile the case first.

## Check the same account on a second device

Keep the signed-in app open and set `CUSTOMER_ID` to its PalPay customer ID. The customer and user IDs serve different purposes. For a signed-in buyer with a payment profile, set `USER_ID` to the buyer's Palbase user ID. Run `palpay_demo palpay:customers --q "$USER_ID"` and choose the entry whose `kind` is `user` and whose `reference` matches `USER_ID`. Keep the results private. This read-only example prints the account revision, the `pro` entitlement and the balance of `tokens`.

```sh
palpay_demo palpay:customers:state "$CUSTOMER_ID" > "$work/account.json"
jq -e --arg right pro --arg unit tokens '{
  revision,
  active: any(.grants[]; .entitlement == $right and .active),
  waiting: any(.purchases[];
    (.state == "pending" or .state == "review") and
    (.offer.entitlements | index($right) != null)),
  balance: ([.credits[] | select(.currency == $unit) | .balance] | add // 0)
}' "$work/account.json"
```

Compare `active` and `balance` with the [web](https://palbase.studio/docs/palpay/overview), [Swift](https://palbase.studio/docs/ios/palpay) or [Android](https://palbase.studio/docs/android/palpay) customer feed. A pending credit pack leaves `waiting` false. A pending plan that grants `pro` sets it to true. Only an active grant unlocks access. A second entitlement source can keep access active after one purchase is refunded.

In the simulator, a web subscription can be pending before its first payment exists. Use `palpay:purchases:get` with the purchase ID. Check that `provider` is `simulator` and use the actions in `simulations` with `palpay:sandbox:subscription`. After confirmation, read `palpay:subscriptions:invoices --purchase-id "$PURCHASE_ID"` for the resulting payment. Use its ID for a payment refund. Check the same customer again and run `palpay:finance:usage:audit "$CUSTOMER_ID"`.

## Check an in-app purchase integration

The sandbox simulator works without a store account. For native purchases, use a dedicated test app. Follow [Apple's sandbox setup](https://developer.apple.com/help/app-store-connect/test-in-app-purchases/overview-of-testing-in-sandbox/) or [Google Play license testing](https://developer.android.com/google/play/billing/test/setup). Keep existing apps and notification destinations unchanged. Use a signed-in developer or an authorized organization token for these project operations.

Use `palpay_demo` from the project setup above. Set `CHANNEL` to `ios` or `android` and `APP_ID` to the exact bundle ID or package name. Start by reading the project.

```sh
set -eu
umask 077
store_work=$(mktemp -d "$work/store.XXXXXXXX")
palpay_demo palpay:stores > "$store_work/apps.json"
jq -r '.data[] | [.channel, .source, .identifier, .connected, .revision] | @tsv' "$store_work/apps.json"
```

### Connect a new app

If a store operator controls the credentials, issue a private, single-use setup link. This example stops if the channel already has a record. Keep `grant.json` private. Share the link only with the intended operator through an authenticated channel.

```sh
jq -e --arg c "$CHANNEL" '(.data | map(select(.channel == $c)) | length) == 0' "$store_work/apps.json"
jq -n --arg c "$CHANNEL" --arg id "$APP_ID" '{channel:$c, identifier:$id, revision:0}' |
  palpay_demo palpay:stores:grant --file - --yes --out "$store_work/grant.json"
jq -er '.expires_at' "$store_work/grant.json"
```

For an entirely terminal-based connection, the authorized operator can pipe the complete `palpay:stores:connect` JSON request from a private credential source. Inspect `palbase palpay:schema stores:connect --json --non-interactive`. Use `source`, `identifier`, `revision` and `credentials`. Set revision to zero only for a new channel. On rotation, first verify the existing app and use its current revision.

| Source | Identifier | Fields in `credentials` |
| --- | --- | --- |
| `apple` | Exact bundle ID | `issuer_id`, `key_id` and `private_key` |
| `google` | Exact package name | `publisher`, `key_id`, `private_key` and `push_identity` |
| `xcode` | Local example bundle ID | `certificate`, the base64-encoded public DER certificate from local StoreKit testing |

The Xcode option works only on a local development host. A device test there cannot deliver an App Store server notification. Keep keys, tokens and transaction proofs out of arguments, source control and terminal logs.

Supply a new `CONNECT_KEY` for this connection and set `PRIVATE_REQUEST` to a protected JSON file. This checks the input offline. After verifying the target and the app, replace `--dry-run` with `--yes --out "$store_work/connection.json"` to connect. For a retry, use the same request and key with a fresh output path.

```sh
palpay_demo palpay:stores:connect --file - --idempotency-key "$CONNECT_KEY" --dry-run < "$PRIVATE_REQUEST"
```

### Connect Google Play without a key

Google Play needs no key from its publisher. Palbase makes an account for the environment, your Play Console invites it, and PalPay reads the app's purchases as that account. Register the Android app and its package first.

```sh
palbase stores:google:connect -P "$PROJECT_ID" -E "$ENV_REF" --non-interactive --json | jq -r '.service_account'
```

In Play Console, open **Users and permissions**, invite that address with the app, **View financial data** and **Manage orders and subscriptions**. Then connect the app. Keep one idempotency key for retries.

```sh
jq -n --arg id "$APP_ID" '{source:"google", identifier:$id, revision:0, credentials:{}}' |
  palpay_demo palpay:stores:connect --file - --yes --idempotency-key "$CONNECT_KEY" --out "$store_work/play.json"
jq '{identifier, connected, service_account, notification_topic, listening}' "$store_work/play.json"
```

`play_not_invited` means that Play does not let the account read the app yet. Google can take some time to apply an invitation. `app_not_registered` means that the environment has no Android app with this package.

### Write the catalog to the stores

PalPay makes the published catalog's products in App Store Connect and Google Play for you. It writes to the connected app of each channel, as the environment's [Apple account](https://palbase.studio/docs/distribution/overview) and as the account your Play Console invited. In Play Console, also give that account **Manage store presence** for the app. First read what each store still lacks. Nothing is written.

```sh
palpay_demo palpay:catalog:stores > "$store_work/lacking.json"
jq '{ios: .ios.steps, android: .android.steps}' "$store_work/lacking.json"
```

Show the steps to the person who decides. A step marked `irreversible` uses an ID that the store never gives back, even after the product is deleted. A product you already made under the same ID is found and kept. Then confirm exactly that comparison by its `digest`.

```sh
jq '{digest}' "$store_work/lacking.json" |
  palpay_demo palpay:catalog:stores:write --file - --yes --out "$store_work/write.json"
palpay_demo palpay:catalog:stores:writes:get "$(jq -r .id "$store_work/write.json")" |
  jq '{state, ios: .ios.result, android: .android.result}'
```

`state` stays `applying` until each store has answered. After `failed`, read the reason under that store's `result`, fix it and compare again: what is missing is listed again. `stores_changed` means that the catalog or a connected app changed since you compared. Each new catalog revision lists only its own changes. In Studio, use **Catalog → App stores → Review store changes**.

A new App Store product also needs its [review screenshot](https://palbase.studio/docs/billing/catalog#review-screenshots), and Apple reviews it with an app version.

### Try native purchases on a simulator

`palpay:stores:doctor` compares the registered app with the published catalog and reports the product and base plan IDs each store must hold. Add `--device` to inspect one running simulator or emulator. It never opens a purchase.

```sh
palpay_demo palpay:stores:doctor --app "$APP_SLUG" > "$work/store-check.json"
jq '{app, revision, issues, catalog_problems}' "$work/store-check.json"
```

For iOS, write an Xcode StoreKit file from the published catalog. Choose a storefront with a price for every iOS plan, such as `DEU` for euros.

```sh
palpay_demo palpay:storekit --app "$APP_SLUG" --storefront DEU --out palbase/Shop.storekit
palpay_demo palpay:storekit --app "$APP_SLUG" --out palbase/Shop.storekit --check | jq -e '.matches'
```

Select the file in Xcode under **Edit Scheme → Run → Options → StoreKit Configuration**. Regeneration keeps the test settings you changed in Xcode. Run `--check` after publishing a catalog to see whether the file is behind. A hosted project accepts only App Store sandbox transactions, so set the configuration to **None** for that run.

To verify simulator purchases on a local development server, use a separate sandbox on `palbase.localhost`. Export the public certificate with **Editor → Save Public Certificate** in Xcode. Set `CERT_FILE` to that file and `STORE_REVISION` to the current iOS store revision from `palpay:stores` or `0` for the first connection. The catalog has its own revision. Keep the same idempotency key and input when retrying.

```sh
PIN_KEY=$(uuidgen)
palpay_demo palpay:storekit:certificate "$CERT_FILE" --app "$APP_SLUG" \
  --revision "$STORE_REVISION" --idempotency-key "$PIN_KEY" |
  jq -e '.source == "xcode" and .connected'
```

For Android, use an emulator with the Google Play Store, install the build whose package is registered in Play Console and sign in as a license tester. Then pass the emulator's serial, for example `--device emulator-5554`.

### Check delivery

After setup, check access and the registered identifier. Keep any notification URL in the private result.

```sh
palpay_demo palpay:stores:check --channel "$CHANNEL" --out "$store_work/checked.json"
jq -e --arg id "$APP_ID" --arg c "$CHANNEL" '.connected and .channel == $c and .identifier == $id' "$store_work/checked.json"
```

For an Apple sandbox app, configure the [sandbox notification URL](https://developer.apple.com/help/app-store-connect/configure-in-app-purchase-settings/enter-server-urls-for-app-store-server-notifications/) from `notification_url` first. Choose distinct idempotency keys for requesting a test and reading the result. Run the status step again with a fresh key and output path if Apple has yet to report a delivery attempt.

```sh
jq -e '.source == "apple" and .connected and (.notification_url | length > 0)' "$store_work/checked.json"
printf '{}\n' | palpay_demo palpay:stores:test-notification --file - --yes \
  --idempotency-key "$REQUEST_KEY" --out "$store_work/requested.json"
jq -ec '{token: .token}' "$store_work/requested.json" |
  palpay_demo palpay:stores:test-notification --file - --yes \
    --idempotency-key "$STATUS_KEY" --out "$store_work/delivery.json"
jq '.attempts' "$store_work/delivery.json"
```

For Google Play connected without a key, wait until `listening` is `true`, enter `notification_topic` in Play Console under **Monetize with Play → Monetization setup** and send a test notification there. For an app connected with its own service account, set up [real-time developer notifications](https://developer.android.com/google/play/billing/getting-ready) with its dedicated push subscription and the configured push identity. For either store, compare `notified_at` from `palpay:stores` before and after the test. A delivery check alone grants no access.

### Verify a purchase and restore

Publish the matching products and plans. Open the placement in the [Swift](https://palbase.studio/docs/ios/palpay) or [Android](https://palbase.studio/docs/android/palpay) app. The SDK gets the localized terms and eligible offers from the store. The buyer confirms the purchase on their device. The SDK delivers the proof and observes access.

For diagnostics, inspect `palpay:me:stores:prepare` and `palpay:me:stores:report` with `palpay:describe`. They require the buyer's signed-in session. Pipe a genuine proof for that buyer via `--file -`. Treat `pending` as unresolved. Check `palpay:me:state` for access and `palpay:purchases` for the project record. Restore in the app, then verify that the same account still has a single purchase. A refund should update access without another purchase or a client-side grant.

To retire a test connection, check the identifier again. Use `palpay:stores:disconnect` with the channel and latest revision. If the stored revision no longer matches, the disconnect can return `not_found`. Read `palpay:stores` again and verify the app identifier, connection status and revision before deciding whether to proceed. Do not automatically retry against a newer binding.

## Check a Google Play refund

If Play Console shows a refund missing from the customer’s PalPay history, look up the **invoice for the affected period**. A renewal has its own invoice. For a one-time product, choose the matching purchase and check its currency and total. Use the same project and environment as the app.

```sh
palpay_demo palpay:subscriptions:invoices --purchase-id "$PURCHASE_ID" |
  jq '.data[] | {id, starts_at, ends_at, currency, amount, refunded, chargebacks, state}'
```

Set `INVOICE_ID` to the matching ID and `CHECK_KEY` to a unique key for this check. This operation reads the original Google order and applies confirmed refunds or chargebacks to the customer’s balance and access. It never requests a refund from Google.

```sh
palpay_demo palpay:stores:recheck-invoice "$INVOICE_ID" \
  --idempotency-key "$CHECK_KEY" --yes |
  jq '{checked_at, order_state, invoice: (.invoice |
    {id, currency, amount, refunded, chargebacks, state, store_refunds})}'
```

`amount`, `refunded` and `chargebacks` use the currency’s minor unit. `refunded` counts completed refunds. Chargebacks appear separately in `chargebacks`, which is absent when zero. Compare the individual events in `store_refunds` by their `occurred_at` times. For a €5.99 purchase, two partial refunds of €1.20 and €0.60 give `amount: 599` and `refunded: 180`. The remaining amount is €4.19.

If the order is `pending_refund`, check again later with a new key. Reuse the same key after a lost response. On your server, `pb.palpay.monetization.stores.recheckInvoice(invoiceId, { idempotencyKey })` returns the same result. Never give the app your server key.
