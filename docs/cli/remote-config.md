> The full documentation index: https://palbase.studio/llms.txt

# Remote Config

Use the `remote:*` commands to change values and translations for one environment. Start in staging. Check `palbase status` before any write. Give scripts both `-P` and `-E` and use `--json --non-interactive`. A production write also requires confirmation. Keep management credentials on a trusted machine.

## Set a value and check who gets it

```sh
palbase remote:set downloads.limit 20 --type number --condition "client.platform == 'ios' && client.app_version >= '4.2.0' => 30" -E staging
palbase remote:get downloads.limit -E staging
palbase remote:users:set "$USER_ID" downloads.limit 100 --ttl 2h --reason "Support session" -E staging
palbase remote:preview downloads.limit --user "$USER_ID" --explain -E staging
palbase remote:users:unset "$USER_ID" downloads.limit -E staging
```

Without an override the matching iOS build gets 30 and other builds get 20. That one account gets 100 until expiry or removal. An older app that cannot enforce the deadline keeps its normal value. If a server refuses a timed write, keep the deadline and check `supports_override_expiry`. Removing the deadline would grant a permanent exception.

Use `palbase remote:users:list --key downloads.limit` to inspect active exceptions. Use `palbase remote:history` to review changes. Include the key when removing a single override. Omitting it from `remote:users:unset` clears **all** overrides for that user. If publishing is enabled, definition changes enter a shared draft. Review with `palbase remote:publish` and use `palbase remote:versions` to find a prior version for `palbase remote:rollback`.

## Keep another editor's changes

For a new live key, pass `--revision 0` to `remote:set`. To change an existing live key, use the `version` from `remote:get downloads.limit --json -E staging`. Environments with publishing enabled use shared draft review.

For a personal value, `remote:users:set --revision 0` creates an override only when none is active. To update or remove one, copy the exact `override.version` string for that key from `remote:preview downloads.limit --user "$USER_ID" --json -E staging`. Keep the version even when the value is `false`. If the command reports `stale_revision`, read the latest change and review it before retrying.

## Bundle public defaults

```sh
palbase remote:defaults:pull --key downloads.limit -E staging
palbase remote:defaults:check
```

The first pull selects keys for `palbase/remote.defaults.json`. Subsequent pulls reuse that selection and keep the app's activation groups and local resource bindings. The file contains general defaults with platform safety switches off. Keep account data, secrets and signed URLs out of the app. Run the offline check during the build and include the file in the app package.

## Publish a translation

```sh
palbase remote:content:languages --add tr -E staging
palbase remote:content:set home.title "Home" --locale en --publish -E staging
palbase remote:content:set home.title "Ana sayfa" --locale tr -E staging
palbase remote:content:review --key home.title --locale tr --reason "Home title" --json -E staging > review.json
palbase remote:content:publish --review review.json -E staging
palbase remote:content:get home.title --locale tr-TR --explain -E staging
```

With `--publish`, the edit publishes only this key and language. Without it, inspect the saved review before publishing. Reviews bind the selected draft revisions and their base release to one environment. A concurrent edit requires a fresh review. Find a previously published revision with `palbase remote:content:releases` and check it with `palbase remote:content:rollback "$RELEASE" --dry-run`.

A translation can also be personal. Use `palbase remote:content:set home.title "Merhaba" --locale tr --user "$USER_ID" --ttl 2h`. Remove that one value with `palbase remote:content:unset home.title --locale tr --user "$USER_ID"`. The published translation is still there. Check missing translations with `palbase remote:content:missing --locale tr` and generate typed accessors with `palbase remote:content:types`.

To edit one account's Turkish text, read the stored translation without language fallback. Set `REVISION` to the returned `revision` before running the second command, even when the value has expired. An empty translation can have a nonzero revision.

```sh
palbase remote:content:get home.title --locale tr --user "$USER_ID" --override --json -E staging
palbase remote:content:set home.title "Tekrar hoş geldin" --locale tr --user "$USER_ID" --revision "$REVISION" --ttl 2h --reason "Welcome test" -E staging
palbase remote:content:history --limit 10 -E staging
```

If a response is lost, check the history for the author, user, key, locale and reason. Read the stored revision again before removing a value with `remote:content:unset --revision`.

## Inspect experiments

`palbase remote:experiments:catalog` lists existing tests by source. A failure in one source leaves the others visible and sets `complete` to `false`. In JSON, check `available`, `error` and `http_status` on that source. A connection failure has no HTTP status. For `palpay_unavailable`, 404 means the environment has no PalPay access. A 503 means the service could not load the project key. Use `--source palpay` to get the individual error. Keep the source and ID together. A cursor belongs to the source that returned it.

For a shared experiment, run `palbase remote:experiments:validate --file trial.json` before `palbase remote:experiments:start --file trial.json --request-id "$UUID"`. If the start response is lost, retry with the same file and UUID. Running trials reserve their targets against conflicting edits.

Use `palbase remote:experiments:results "$TRIAL_ID"` to distinguish assignments, actual viewers and verified conversions. A zero-view report has no conversion rate. `palbase remote:experiments:stop "$TRIAL_ID"` keeps existing measurement windows open. `palbase remote:experiments:cancel "$TRIAL_ID"` closes them. Shared trials require a participating delivery integration. Starting one alone does not change an app's UI.

## Migrate existing scripts

Replace `palbase flags:list` with `palbase remote:list`. The same prefix change works for `set`, `delete`, `publishing:enable`, `publish`, `versions`, `rollback` and the `users:get`, `users:set` and `users:unset` commands. The old names are deprecated for a 90-day migration period. The deprecated names are supported through 2027-03-20. The first breaking release on or after 2027-03-21 will remove them. Their outputs still use the same JSON schema. New commands are available only under `remote:*`.

See [Web](https://palbase.studio/docs/web/flags), [iOS](https://palbase.studio/docs/ios/flags), [Android](https://palbase.studio/docs/android/flags), [backend](https://palbase.studio/docs/backend/flags) or the [command reference](https://palbase.studio/docs/cli/reference#remote).
