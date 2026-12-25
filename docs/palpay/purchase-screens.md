> The full documentation index: https://palbase.studio/llms.txt

# Publish a purchase screen

A placement is a stable name in application code. A paywall is a versioned design. Point the placement at a published design and PalPay resolves the matching version, rules, experiment and offer for the buyer. The same placement works with a custom screen or with the optional renderer in each SDK.

## Start with a catalog

Use the [terminal setup](https://palbase.studio/docs/palpay/cli) to set `PROJECT_ID` and `ENV_REF`. Use a sandbox with monthly and yearly plans, or follow the empty catalog example below. Use unique names for the new paywall and placement.

```sh
set -eu
umask 077
work=$(mktemp -d)
palpay_demo() {
  palbase "$@" -P "$PROJECT_ID" -E "$ENV_REF" --non-interactive --json
}
palpay_demo palpay:settings:get > "$work/settings.json"
jq -e '.sandbox == true' "$work/settings.json"
palpay_demo palpay:catalog:get > "$work/catalog.json"
jq '.revision' "$work/catalog.json"
palpay_demo palpay:paywalls:guide
palpay_demo palpay:paywalls:schema > "$work/paywall.schema.json"
palpay_demo palpay:paywalls:templates
```

For an empty sandbox, the following example publishes a web subscription with the `pro` entitlement. The monthly price is €12 and the annual price is €120. Amounts use cents. Skip this block if you already have a catalog.

```sh
jq -e '.revision == 0' "$work/catalog.json"
palpay_demo palpay:routes > "$work/routes.json"
jq -e '(.rules | length) == 0' "$work/routes.json"
cat > "$work/workshop-catalog.json" <<'JSON'
{
  "base_locale": "en",
  "entitlements": [{"key": "pro", "name": "Workshop Pro"}],
  "credits": [],
  "limits": [],
  "products": [{
    "key": "pro",
    "type": "subscription",
    "group": "workshop",
    "tier": 1,
    "entitlements": ["pro"],
    "locales": {"en": {"name": "Workshop Pro"}},
    "channels": {"web": {}},
    "plans": [
      {"key": "month", "period": "P1M", "price": {"currency": "EUR", "amount": 1200}},
      {"key": "year", "period": "P1Y", "price": {"currency": "EUR", "amount": 12000}}
    ]
  }]
}
JSON
palpay_demo palpay:catalog:validate --file "$work/workshop-catalog.json" > "$work/check-catalog.json"
jq -e '.valid and (.problems | length == 0)' "$work/check-catalog.json"
jq '{base_revision: 0, catalog: .}' "$work/workshop-catalog.json" > "$work/publish-catalog.json"
catalog_key="workshop-$(uuidgen)"
palpay_demo palpay:catalog:publish --file "$work/publish-catalog.json" \
  --idempotency-key "$catalog_key" --dry-run
palpay_demo palpay:catalog:publish --file "$work/publish-catalog.json" \
  --idempotency-key "$catalog_key" --yes
```

Keep the request file and its key together for a retry. A base revision of zero prevents this example from replacing an existing release. To edit a published catalog, retrieve its full document and use the current revision. Inspect `palpay:schema catalog:publish` and `palpay:schema catalog:validate` for the file formats. Link store product identifiers and check the store connection before testing native purchases.

## Create a local file

```sh
name="Workshop"
placement="workshop"
folder="palbase/palpay/paywalls"
file="$folder/workshop.json"
palpay_demo palpay:paywalls:new "$name" --template aurora --out "$file" --yes > "$work/template.json"
jq -e '(.unmapped | length) == 0' "$work/template.json"
```

Inspect `packages` and `unmapped` in the result. If a package cannot be matched, map it to an existing product and plan with `--package`. A template can upload public assets to project storage. For your own image use `palpay:paywalls:assets:upload <file> --kind image --yes` and reference the returned `asset:<id>` in the definition. Keep private files out of the asset bucket.

Edit the local file with your editor or agent. Use `locales` for text and `theme` for styles. Preserve the schema version, node identifiers, supported actions and package keys. Do not write a fixed price into the design. Preview the current terms and actual purchase options on every platform.

```sh
palpay_demo palpay:paywalls:validate --file "$file" --dry-run
palpay_demo palpay:paywalls:validate --file "$file" --publish
palpay_demo palpay:paywalls:preview --file "$file" --platform web --html "$folder/workshop.html"
palpay_demo palpay:paywalls:preview --file "$file" --all --out "$folder/workshop-previews"
palpay_demo palpay:paywalls:check --file "$file" > "$work/check.json"
jq -e '(.problems | length) == 0' "$work/check.json"
```

The HTML preview uses published web prices where available. The `--all` command also renders platforms without a plan. In the JSON output from `preview` and `check`, `sampled_prices` lists the packages shown with sample prices on each platform. `assets_left_out` identifies missing images. A preview can still be written when an image is unavailable. Fix its source and run `check` again before publishing.

```sh
jq '{sampled_prices, assets_left_out, problems, notes}' "$work/check.json"
jq -e '(.assets_left_out | length) == 0 and (.problems | length) == 0' "$work/check.json"
```

Open the HTML file and inspect the PNG images. Check both themes, the largest text setting, different locales and any switch or tab state. For focused checks use `--platform android --appearance dark --text-size largest`. Inspect the JSON findings even if the command returns a nonzero status. Review the `notes` array too. If the checker cannot measure text contrast over a gradient or picture, inspect it in both themes. For content taller than the device, scroll in the HTML preview and confirm the plan can move above the purchase button. Resolve missing assets and any incorrect package mapping. Preview prices can be sampled from the catalog. A native purchase always needs the current price and eligibility from the store.

## Save, publish and attach

Revision zero requests a new resource. Each write uses its own stable key.

```sh
change=$(uuidgen)
palpay_demo palpay:paywalls:put "$name" --file "$file" --revision 0 \
  --idempotency-key "$change-draft" --yes > "$work/draft.json"
screen=$(jq -er '.id' "$work/draft.json")
revision=$(jq -er '.revision' "$work/draft.json")
palpay_demo palpay:paywalls:publish "$screen" --revision "$revision" \
  --idempotency-key "$change-publish" --yes > "$work/version.json"
palpay_demo palpay:placements:set "$placement" --paywall "$screen" --revision 0 \
  --idempotency-key "$change-placement" --yes
palpay_demo palpay:placements:rules:get "$placement" --out "$work/rules.json"
jq -n '{channel:"web", max_schema:2, locale:"en"}' |
  palpay_demo palpay:placements:preview "$placement" --file -
```

A paywall has a draft revision and numbered releases. The placement has a separate revision. For a new design edit, read `palpay:paywalls:get` again, then submit the edited definition using the returned draft revision. A published placement follows the next published version of the same paywall. Keep the app open while changing a title to test the update.

```sh
palpay_demo palpay:paywalls:get "$screen" > "$work/latest.json"
revision=$(jq -er '.revision' "$work/latest.json")
palpay_demo palpay:paywalls:versions "$screen"
palpay_demo palpay:paywalls:get "$screen" --version 1 --out "$folder/workshop-first.json"
```

For a revision conflict, keep your edits, read the new draft and merge the intended change before trying again. To reuse an older edition, validate the exported definition, save it against the current draft revision and publish a new edition. Update placement targeting with `palpay:placements:rules:put` and the revision in the exported rules file. Check `palpay:placements:results` and `palpay:experiments:results` for recorded outcomes.

## Update an open screen

Keep one placement open in the app. Save a draft with a different headline, check that the old headline stays visible, then publish the draft. The open screen should show the new headline without a reload. A draft alone never changes the published screen.

Web, Swift and Android clients listen for changes to published catalogs, screens and placement decisions. This works before sign-in too. The notice carries only a revision. The SDK asks PalPay for the current decision again, using the same placement, customer context and supported schema. An older app can still receive the most recent edition it understands. The SDK also checks again after reconnecting.

For your own screen, observe the [offers](https://palbase.studio/docs/palpay/overview#show-membership-on-another-device) for as long as the screen is visible. Use a stable purchase reference for each customer action. A refreshed offer never starts a purchase. Show the current price and ask the customer to confirm a changed offer.

To try withdrawal, use a temporary placement. Archive it while the view is open. The SDK clears the offer when PalPay confirms the placement is gone. Keep observing the same placement key. If you attach a published screen to that key again, the view receives a fresh decision.

A temporary network failure can leave the last response in memory. In a custom UI, check the resource error before enabling purchase. On the web use a `ready` snapshot. Read the latest store price again before asking for confirmation.

## Show the placement on the web

For your own UI, observe `pb.palpay.monetization.placement`, show the selected offering and report its view once it is visible. For a published screen, mount the optional web renderer in a visible container. This example expects an authenticated buyer, a current attempt reference and a plan that requires no additional contact data. Supply your app's contact flow when the plan requires it.

```ts
import type { PalPay } from "palbase/web";
import { mountPalPayScreen } from "palbase/web/paywall";

export function showWorkshop(host: HTMLElement, sales: PalPay, reference: string, notify: (message: string) => void) {
  const screen = mountPalPayScreen(host, sales, "workshop", {
    locale: "en",
    async preparePurchase(plan) {
      if (sales.access("pro") !== "inactive" || plan.requires_contact) return null;
      return { reference };
    },
    onResult({ purchase, redirect_url }) {
      if (purchase.state === "pending" && redirect_url && new URL(redirect_url).protocol === "https:") {
        window.location.assign(redirect_url);
      }
    },
    onRestored(state) {
      const active = state.grants.some(item => item.entitlement === "pro" && item.active);
      notify(active ? "Workshop access restored" : "No active workshop membership");
    },
    onError() { notify("Check your membership before trying again."); },
  });
  return () => screen.destroy();
}
```

A provider's hosted page, such as Stripe Checkout for a subscription, can be ready only after the purchase answers. The screen then calls `onResult` again, once, with its `redirect_url`. Keep observing [customer state](https://palbase.studio/docs/palpay/overview) for access. Use one reference per purchase attempt and preserve it for a retry. Call the returned cleanup function when the container leaves the page. The renderer reports the visible decision, follows new publications and handles selection. Do not send a second view manually. Web restore refreshes the signed-in account. A customer who already has a plan of the product — bought in a store app, or the same plan — is refused with `already_subscribed` (a `PalbaseError` passed to `onError`) and nothing is charged: tell them the plan is managed where it was bought. An offer that changed after the buyer saw it is refused with `offer_changed`, and nothing is charged either: refresh the offers and show the new terms. An app that was open while you opened real payments gets this once, for an offer it had read before.

If the placement becomes unavailable, keep the membership status and restore action visible in your app. A missing offer tells you nothing about an existing subscription. When the screen returns, use the controls on the current screen. The web renderer disconnects the old buttons when it removes them or when you call `screen.destroy()`.

For native store prices and purchase sheets, see [SwiftUI](https://palbase.studio/docs/ios/palpay) and [Compose](https://palbase.studio/docs/android/palpay). You can also edit the same draft in Studio with layers, theme controls, undo and redo. A draft becomes visible to other devices after publication.
