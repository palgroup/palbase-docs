> The full documentation index: https://palbase.studio/llms.txt

# App Distribution

App Distribution takes the builds your build machine makes to your testers: an iOS app's to TestFlight, an Android app's to Google Play's testing tracks, and either straight to the testers' own phones, with no store in between ([Direct Install](https://palbase.studio/docs/distribution/direct-install)). A Mac app's go to everyone, from an address of the project's ([Mac Apps](https://palbase.studio/docs/distribution/mac-apps)). Your build machine makes an unsigned build with a build number the environment gives it and uploads it. Palbase signs it, hands it to Apple or Play with your own account, follows it until testers can install it, and gives it to the groups you name. No signing certificate, provisioning profile or keystore lives on the build machine, and no Apple ID signs in there.

It is the environment's stores module. Studio shows it under **App Distribution**, and the CLI's `stores` commands do the same: `palbase stores:deliver`, `palbase stores:groups`, …

## How a build reaches testers

1. **Register the app** and set it in the environment: [Client Apps](https://palbase.studio/docs/apps/overview).
2. **Connect the store**, once per environment: an App Store Connect API key ([TestFlight](https://palbase.studio/docs/distribution/testflight#connect-app-store-connect)), or a Google sign-in by an admin of your Play Console ([Google Play](https://palbase.studio/docs/distribution/google-play#connect-google-play)).
3. **Link the app to its store** (`palbase stores:apps:link <app id>`). An iOS app's bundle id is registered with Apple and its App Store Connect record looked up; an Android app gets the upload key Palbase signs its builds with; a Mac app gets the address it is downloaded from.
4. **Make a package** (`palbase stores:packages:create`). It answers the build number to build with and a token to upload the build.
5. **Build and upload it** (`palbase stores:packages:upload`): the unsigned `.ipa`, the `.aab`, for a direct install the Android APK, or the Mac app, zipped.
6. **Deliver it** (`palbase stores:deliver`). It is signed, handed to Apple or Play, processed, and given to the testers.

Steps 1 to 3 are done once. A build machine runs 4 to 6 on every build.

## From a build machine

### In Pipelines

A workflow of the repository builds both apps on every push to `main` and hands them to their testers. [Pipelines](https://palbase.studio/docs/machines/pipelines) has the Mac that builds the iPhone app and the Linux machine that builds the Android one, and a job that names `stores:deploy` [is given a key](https://palbase.studio/docs/machines/pipelines#a-key-to-the-project): there is no token to make or keep.

```yaml
# .palbase/workflows/testers.yml
version: 1
name: Testers

on:
  push: { branches: [main] }

env:
  IPHONE_APP: 4f6c2d10-…     # palbase apps:get shop --json prints it
  ANDROID_APP: 7d21e9b4-…

jobs:
  iphone:
    runner: mac
    permissions: { palbase: [stores:deploy] }
    outputs: [PACKAGE]
    steps:
      - name: Take a build number
        run: |
          npx palbase stores:packages:create "$IPHONE_APP" --command-id "$PALBASE_SHA" \
            --entitlements-file entitlements.json --yes --json > /tmp/build.json
          echo "PACKAGE=$(jq -r .id /tmp/build.json)" >> "$PALBASE_OUTPUT"
      - name: Build
        run: |
          xcodebuild archive -project Shop.xcodeproj -scheme Shop -configuration Release \
            -destination 'generic/platform=iOS' -archivePath build/Shop.xcarchive \
            CURRENT_PROJECT_VERSION="$(jq -r .build_number /tmp/build.json)" CODE_SIGNING_ALLOWED=NO
          mkdir -p build/Payload
          cp -R build/Shop.xcarchive/Products/Applications/Shop.app build/Payload/
          cd build && zip -qry Shop.ipa Payload
      - name: Upload
        run: |
          PALBASE_UPLOAD_TOKEN=$(jq -r .upload.token /tmp/build.json) \
            npx palbase stores:packages:upload "$(jq -r .id /tmp/build.json)" --file build/Shop.ipa --yes

  android:
    runner: linux
    permissions: { palbase: [stores:deploy] }
    outputs: [PACKAGE]
    cache:
      paths: [~/.gradle/caches, ~/.gradle/wrapper]
      key: [gradle/wrapper/gradle-wrapper.properties, gradle/libs.versions.toml]
    steps:
      - name: Take a build number
        run: |
          npx palbase stores:packages:create "$ANDROID_APP" --command-id "$PALBASE_SHA" \
            --yes --json > /tmp/build.json
          echo "PACKAGE=$(jq -r .id /tmp/build.json)" >> "$PALBASE_OUTPUT"
      - name: Build
        run: ./gradlew :app:bundleRelease -PbuildNumber="$(jq -r .build_number /tmp/build.json)"
      - name: Upload
        run: |
          PALBASE_UPLOAD_TOKEN=$(jq -r .upload.token /tmp/build.json) \
            npx palbase stores:packages:upload "$(jq -r .id /tmp/build.json)" \
            --file app/build/outputs/bundle/release/app-release.aab --yes

  testers:
    runner: linux
    needs: [iphone, android]
    permissions: { palbase: [stores:deploy] }
    steps:
      - name: TestFlight
        run: |
          npx palbase stores:deliver "$NEEDS_IPHONE_PACKAGE" --groups Beta \
            --what-to-test "$(git log -1 --format=%s)" --follow --yes
      - name: Google Play
        run: npx palbase stores:deliver "$NEEDS_ANDROID_PACKAGE" --follow --yes
```

- **Neither job signs anything**, and neither holds a certificate: Palbase signs what they upload. [TestFlight](https://palbase.studio/docs/distribution/testflight#make-the-build) and [Google Play](https://palbase.studio/docs/distribution/google-play#make-the-build) say how each build takes its number.
- **`--follow` waits for the store's answer**: the job is green when the testers have the build, and red with the store's reason when it refuses one. Without it the job ends as soon as Palbase has the delivery.
- **The commit is the command id**, so a job that failed asks for the same package when it runs again, and builds with the same number. Run again what failed and what needs it, `palbase workflows:retry <run> --failed`: a package takes its build once, and an app that has arrived is not built a second time.
- **A Mac app** is built by a job like `iphone`, and sent the same way: [Mac Apps](https://palbase.studio/docs/distribution/mac-apps#make-the-build) has its two commands.
- **Which testers got which commit** is on the run's page and in `palbase workflows:deliveries`: [Where it went](https://palbase.studio/docs/machines/pipelines#where-it-went).
- **Google Play's production track and the App Store** are not a job's to publish to: a person confirms those, in Studio or with the CLI.

### On another CI

A job elsewhere does the same with an organization's [access token](https://palbase.studio/docs/getting-started/access-tokens) of the admin role as `PALBASE_TOKEN`:

```sh
set -euo pipefail
APP_ID=4f6c2d10-…   # palbase apps:get shop --json prints it

pkg=$(npx palbase stores:packages:create "$APP_ID" --command-id "$CI_RUN_ID" --notes "$GIT_SHA" \
  --entitlements-file entitlements.json -E main -y --json)
PACKAGE=$(echo "$pkg" | jq -r .id)
BUILD_NUMBER=$(echo "$pkg" | jq -r .build_number)
export PALBASE_UPLOAD_TOKEN=$(echo "$pkg" | jq -r .upload.token)

# Your build, unsigned, with that number: CFBundleVersion on iOS, versionCode on Android.
# TestFlight and Google Play below show one each.
./build-unsigned.sh "$BUILD_NUMBER"   # writes build/Shop.ipa

npx palbase stores:packages:upload "$PACKAGE" --file build/Shop.ipa -E main -y
npx palbase stores:deliver "$PACKAGE" --groups "Beta" --what-to-test "$(git log -1 --format=%s)" --follow -E main -y
```

- **The command id** names the request: the CI run's id. The same id again answers the same package, with a new upload token while it still waits for its build, so a job that is run again does not use up another build number.
- **The upload token** is printed once, works for six hours and no longer than the access token, and only the newest one handed out works. `PALBASE_UPLOAD_TOKEN` keeps it out of the process list. The file goes straight to the environment's address with it; a second upload of the same build counts as uploaded.
- **`-y`** confirms a change to the project's production environment, `main`, without asking. Every command that changes it asks first, and in a job that cannot answer it refuses (`confirmation_needed`).

Reading the module is a member's; making a package, uploading, delivering and every other change is an admin's. The few steps Apple cannot undo wait for a person: see [Actions](#actions).

## Packages

A package is one build of one app: the build number the environment handed out, the build once it arrived, and its deliveries.

| Field | What it is |
|---|---|
| `build_number` | Above every build number App Store Connect or Play has for the app, and every one the environment handed out for it, unless you [asked for one](#a-number-of-your-own). The build must say it: an iOS or a Mac build's `CFBundleVersion`, an Android build's `versionCode`. |
| `status` | `awaiting_upload` until the build arrives, then `uploaded` |
| `version` | What the build says it is, once it arrived: `CFBundleShortVersionString`, or the Android `versionName`. A package asked for with a version has it from the start |
| `bundles` | An iOS build's app and each extension, App Clip and watch app in it, by bundle id |
| `sha256`, `size` | The uploaded file's |
| `notes` | What `--notes` kept with it: a commit, a branch |
| `deliveries` | Where it went, and where each delivery is now |

A package is made for a linked app (`404 app_not_linked` otherwise). The highest build number is read from App Store Connect, or from Play once the environment is connected to it. A Mac app's builds are counted from 1. An iOS app with no App Store Connect record gets its numbers from the environment's own count, and its packages reach testers by [Direct Install](https://palbase.studio/docs/distribution/direct-install) alone: TestFlight refuses them (`409 app_record_missing`) until the record is made and the app linked again.

An upload is refused, and the package keeps waiting for the right file, when the build is not the app's (another bundle id or package, `wrong_bundle`), says another build number (`wrong_build_number`), or another version than the package was asked for with (`wrong_version`). An `.ipa`, or a Mac app's zip, is 2 GiB at most. One upload of a package runs at a time, and two of an environment's at once; the CLI waits and sends again when the module says it is busy. An upload ends within an hour and keeps up 256 KiB a second on average after its first minute.

A build is kept 90 days, as long as TestFlight keeps one. `palbase stores:packages` lists the newest packages (`--app` for one app's), and `palbase stores:packages:get <package id>` shows one.

### A number of your own

To give the same work one number in several apps, an iPhone app and its Android one, say the package's version and build number as you make it, with `POST /stores/apps/{app_id}/packages`:

```json
{ "command_id": "run-812", "version": "1.0.0", "build_number": 1 }
```

`version` is one to three numbers with dots, and `build_number` comes with one (`400 version_required`). A `version` alone gets the next build number.

- **An iOS app** takes any version and build number it has not had, so a version may start over at 1. One a package of the app or a build at App Store Connect has already is `409 build_number_taken`: ask for the version's next.
- **An Android or a Mac app's** build numbers only go up, whatever the version. One the app is past is `409 build_number_behind`, and the answer's `lowest_build_number` is the lowest it can take.

A package made without one still gets a number above all of them.

## Deliveries

`palbase stores:deliver <package id>` sends a package to its app's channel: `testflight` for an iOS app, `play_internal` for an Android app, `download` for a Mac app, unless `--channel` names another of [Google Play's tracks](https://palbase.studio/docs/distribution/google-play#send-it-to-testers). It answers at once; `palbase stores:deliveries <package id>` and Studio say where it is. With `--follow` it says so itself until the delivery ends, and fails when the delivery does.

| Status | What is happening |
|---|---|
| `queued` | Waiting its turn: an environment's builds are signed and handed over one at a time |
| `signing` | Palbase signs the build |
| `uploading` | Palbase hands it to App Store Connect, to Play, or to Apple's notary service |
| `processing` | Apple processes it |
| `compliance` | Apple waits for the build's [export compliance](https://palbase.studio/docs/distribution/testflight#export-compliance) answer |
| `ready` | Testers can install it: TestFlight gave it to the groups named, or Play took it on the track named. A Mac app is at its address |
| `failed` | It stopped. `error_code` says why and `error` what to do |

Sending a package again restarts a delivery that failed and changes nothing about one under way. An environment has 10 deliveries under way at most (`429 too_many_deliveries`).

What stops a delivery, by `error_code`, is on [TestFlight](https://palbase.studio/docs/distribution/testflight#when-a-delivery-fails), [Google Play](https://palbase.studio/docs/distribution/google-play#when-a-delivery-fails) and [Mac Apps](https://palbase.studio/docs/distribution/mac-apps#when-a-delivery-fails). Beside those:

| `error_code` | What to do |
|---|---|
| `build_changed` | The kept build is not the one uploaded: upload it again as a new package. |
| `build_gone` | The build is no longer kept (90 days): upload it again as a new package. |
| `step_timed_out` | Signing or handing it over took more than 45 minutes: send it again. |
| `gave_up` | Several tries in a row failed; `error` names the reference the cause is kept under. |

## Actions

What changes something at Apple or on Google Play for good is planned first and runs only when a person confirms it: sending a build to Beta App Review, answering a build's export compliance question, expiring a build, and on the [App Store](https://palbase.studio/docs/distribution/app-store) writing an app's page, sending its version to App Review, withdrawing it, releasing it and changing its phased release; on [Google Play](https://palbase.studio/docs/distribution/google-play#give-it-out-on-google-play), giving a build out, to more people, or to nobody new. A plan holds a summary of exactly what it does and a hash of it.

```sh
palbase stores:beta-review <package id>        # plans it, prints its id and hash
palbase stores:actions --status planned
palbase stores:actions:confirm <action id> --hash <hash>
palbase stores:actions:decline <action id>
```

A confirmation names the hash of the plan that was shown, runs it once, and only within a day of planning. It is a person's: a signed-in CLI or Studio's **App Distribution › Actions**, where planned actions wait under **Waiting for you**. An access token, an environment token or the secret key alone is refused (`403 person_required`), so a build machine plans and a person confirms. The CLI shows what the action does and asks before it runs, in every environment; `-y` confirms without asking. Declining needs no person.

A platform whose own users have no Palbase account — a product studio that runs its customers' stores from its own pages — confirms for them with its organization's access token, once an owner or an admin of the organization turns on **Confirms for people** for that token (Studio's **Organization › Access tokens**); a `member` token is enough. Each confirmation then names the person it is for in the `Palbase-For` header (1 to 128 of letters, digits and `. _ : @ -`, such as `yourplatform:user_42`), and the action keeps them as its decider, beside the token. A token without it that names anyone is refused (`403 token_does_not_confirm`); one with it that names no one confirms nothing. In `palbase/cloud`, give the client a `fetch` that sets the header for the person who clicked.

## In Studio

**App Distribution**, under **Release** in an environment:

| Tab | What it holds |
|---|---|
| Overview | The Apple account with its Developer ID, and the Google Play connection (connect, check again, disconnect), the linked apps (**Link an app**), and packages made per week |
| Packages | Every package, newest first. A package's page sends it (**Send to TestFlight**, **Send to a testing track**, **Put up for download**, **Send again**), follows its deliveries, gives it to a group (**Give to a group**), changes what testers read (**Edit what to test**), plans **Send to Beta App Review**, **Answer export compliance** and **Expire the build**, and downloads an Android package's **Signed bundle** |
| Groups | An iOS app's groups of testers: make, rename, delete, set their testers |
| Actions | What waits for a person's yes, and what was done, declined or failed |
| TestFlight | An iOS app's test information for Beta App Review, and what testers sent back |
| Health | An iOS app's App Store Connect webhook (**Ping**, **Make again**), testers' crashes and screenshots, and the App Store's crash data; an Android app's Play vitals ([App Health](https://palbase.studio/docs/distribution/health)) |
| App Store | An iOS app's App Store page (each language's text, its categories and screenshots), planned and confirmed, and the version App Review gets: what is missing, **Send to App Review**, **Withdraw from App Review**, **Release** and the phased release |
| Google Play | An Android app's tracks: what each gives out, to how many people and how far its review is; **Start a release**, **Change the share**, **Give to everyone**, **Halt** and **Resume**, each planned and confirmed |

## Events

Every change emits a `stores.*` event to the environment's [webhooks](https://palbase.studio/docs/server/webhooks) and to a backend's [`@On` handlers](https://palbase.studio/docs/backend/hooks):

| Event | When |
|---|---|
| `stores.apple.changed` | The Apple account was connected, checked (and Apple's answer changed), refused (Apple refused a call for the team's agreements, or refused the key) or disconnected. Never the key. |
| `stores.google.changed` | The Play connection was made, let in by a Google sign-in, checked (and Play's answer changed) or disconnected |
| `stores.app.changed` | An app was linked to its store, or its App Store Connect record made or removed with the [Apple ID](https://palbase.studio/docs/distribution/app-store#an-apple-id) |
| `stores.package.changed` | A package was made, or its build arrived |
| `stores.delivery.requested` | A delivery was sent, or sent again |
| `stores.delivery.changed` | A delivery moved: `queued`, `signing`, `uploading`, `processing`, `compliance`, `ready` or `failed`; a direct install's also `waiting`, with the phones it is signed for (`signed_devices`) |
| `stores.invitation.changed` | A person was invited to install a package directly, opened the link, registered a phone, took the build, was mailed, or was revoked. Never their address. |
| `stores.device.changed` | A phone registered for direct installs, Apple took it, is processing it, or refused it. Never its UDID. |
| `stores.group.changed` | A group was made, renamed or deleted, its testers set, or a build given to it |
| `stores.action.changed` | An action was planned, done, declined or failed |
| `stores.version.changed` | An app's App Store version came to a new state: sent to App Review, in review, approved, rejected, withdrawn, released. `source` says who told it: `apple_webhook`, `poll` or `action` |
| `stores.apple.session.changed` | An [Apple ID](https://palbase.studio/docs/distribution/app-store#an-apple-id) was signed in, or signed out. Never the session. |
| `stores.apple.session.expired` | Apple ended the Apple ID's session: sign in again |
| `stores.review.message` | App Review wrote in the app's Resolution Center: the text, the guidelines it names, its attachments (with an Apple ID signed in) |

What the stores tell of an app — its App Store Connect webhook, its build uploads, Beta App Review, testers' feedback, its in-app purchases' review, its Play releases and its crash data — is on [App Health](https://palbase.studio/docs/distribution/health#the-events).

```ts
// src/modules/releases/release-events.ts
import { Log, On, type PlatformEvent } from "palbase/backend";

export class ReleaseEvents {
  @On("stores.delivery.changed")
  moved(event: PlatformEvent<"stores.delivery.changed">): void {
    const { package_id, channel, status, error_code, error } = event.data;
    if (status === "failed") Log.warn("a delivery stopped", { package_id, channel, error_code, error });
    if (status === "compliance") Log.info("a build waits for its export compliance answer", { package_id });
  }
}
```

```ts
// src/modules/releases/releases.module.ts
import { Module } from "palbase/backend";
import { ReleaseEvents } from "./release-events";

@Module({ providers: [ReleaseEvents] })
export class ReleasesModule {}
```

## From a server

The module's API is the environment's, at its address under `/stores`, with the secret key: `createServer(…).stores` in any server, `Palbase.stores` in a `palbase/backend` app, the same calls the CLI makes (`listPackages`, `getPackage`, `deliver`, `listDeliveries`, …). Confirming an action is the one call it cannot make: that is a person's.

## Related

- [TestFlight](https://palbase.studio/docs/distribution/testflight): the Apple account, signing, groups, Beta App Review
- [Direct Install](https://palbase.studio/docs/distribution/direct-install): a build on testers' own phones, with no store in between
- [App Store](https://palbase.studio/docs/distribution/app-store): the App Store page, the version, App Review and the release
- [Google Play](https://palbase.studio/docs/distribution/google-play): the Play connection, the upload key, the testing tracks, a release on Google Play
- [App Health](https://palbase.studio/docs/distribution/health): the App Store Connect webhook, testers' crashes, the stores' crash data and their events
- [Test Apple Purchases](https://palbase.studio/docs/billing/testing-apple): sandbox testers and purchases in TestFlight
- [CLI reference: `stores`](https://palbase.studio/docs/cli/reference#stores)
