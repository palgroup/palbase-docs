> The full documentation index: https://palbase.studio/llms.txt

# Google Play

An Android app's builds go to Google Play's testing tracks, for the testers Play Console lists for each, and from there to everyone, to a share of the people at a time. Your build machine uploads the Android App Bundle (`.aab`). Palbase signs it with the app's upload key, which it made and keeps, uploads it to Play, puts it on the track you name and commits the release. Play then signs what devices install with Google's app signing key, as it does for every app enrolled in Play App Signing. No keystore lives on the build machine, and no Google key changes hands.

## Connect Google Play

```sh
palbase stores:google:connect -E main
```

Palbase provisions a dedicated Google Play service account for the environment, then opens a page where the owner of your Play Console account, or an admin of it, lets that account in by signing in with Google. In Studio, **App Distribution › Overview › Connect Google Play** does the same. If someone else runs your Play Console, send them the link: it works once, for 30 minutes.

On the page they:

1. paste the address of any page of your Play Console, which names the developer account;
2. choose which apps Palbase reaches: the ones [linked](#link-the-app) to this project, or every app of the developer account, including the ones you make later;
3. tick **Read and manage orders and subscriptions too** if Palbase handles the app's Google Play purchases;
4. sign in with Google.

Palbase uses the sign-in once, to add the service account to the developer account's users, and gives it back to Google. No private key file is exported or shared, and you can remove the account in Play Console at any time.

### Invite it by hand

`palbase stores:google:connect --by-hand` only prints the service account's address. In Play Console, open **Users and permissions › Invite new users**, invite that address, and give it the app with **Release apps to testing tracks**, and **Release to production, exclude devices, and use Play App Signing** to give builds out on Google Play itself. For the app's Google Play purchases, give it **View financial data** and **Manage orders and subscriptions** too. Then ask Play what the account reaches: `palbase stores:google:check`.

### See the connection

`palbase stores:google` shows it:

| | |
|---|---|
| Status | `invited`: made, and no app answered it yet. `granted_waiting`: someone let it in by signing in with Google, and Google has not let it through yet. `active`: Play answers it for an app. `refused`: it answered once, and no app does any more. |
| Reaches | Per app: `releases` (uploading builds, changing tracks), `products` (reading its subscriptions), or the reason Play gave for not letting it reach the app |

Google says a new permission can take up to 48 hours to reach Play's API. After a sign-in, Palbase keeps asking by itself and sends `stores.google.changed` once Play answers; after an invite by hand, check again yourself. `palbase stores:google:disconnect` deletes the service account at Google, and nothing in Play Console reaches your apps through it any more.

### Ask Play about an app

The app must exist in Play Console, under its package name: Play's API makes none. Ask before you link or build anything:

```sh
palbase stores:google:apps -E main                    # the apps Play lists for the connection
palbase stores:google:apps com.example.shop -E main   # where one package name stands
```

| Status | What it means |
|---|---|
| `ready` | Play has the app and its builds, and lets Palbase in |
| `play_never_uploaded` | Play lets Palbase in, and the app has had no build |
| `play_app_unshared` | Play has the app, and Palbase was not let into it: sign in again and choose it |
| `granted_waiting` | You let Palbase in, and Google has not let it through yet |
| `play_app_missing` | Play has no app by this package name: create it in Play Console. Play may know a new app's package name only once its first build is uploaded |

## Link the app

```sh
palbase stores:apps:link 7d21e9b4-… -E main
```

The app is one of the project's [registered apps](https://palbase.studio/docs/apps/overview), by its id, set in this environment with its package. Linking makes the app's **upload key**: the key Palbase signs its builds with, the first release in Play Console among them. Linking again keeps it, and asks Play about the app again.

```sh
palbase stores:apps:upload-key 7d21e9b4-… --out upload-certificate.pem -E main
```

`stores:apps:upload-key` prints the upload key's SHA-256, as Play Console shows an upload key, and `--out` writes its certificate. Its private key never leaves Palbase.

- **A new app**, never uploaded to Play: its first release, signed by Palbase, makes Palbase's key the app's upload key.
- **An app that has an upload key already**: ask Play to change it to Palbase's, from Play Console's **App signing** page (an upload key reset), with the certificate above. Or keep yours: upload bundles you signed with it, and Palbase hands them to Play as they are.

## Make the build

```sh
pkg=$(palbase stores:packages:create 7d21e9b4-… --command-id "$CI_RUN_ID" -E main -y --json)
```

Its answer holds the package's `id`, its `build_number` and the upload token, as on [the build machine](https://palbase.studio/docs/distribution/overview#from-a-build-machine). The build number is above every version code Play has seen for the app, once the environment is connected to Play, and every one the environment handed out. Build the release bundle with it as `versionCode`:

```kotlin
// app/build.gradle.kts
android {
    defaultConfig {
        versionCode = (findProperty("buildNumber") as String?)?.toInt() ?: 1
    }
}
```

```sh
./gradlew :app:bundleRelease -PbuildNumber="$BUILD_NUMBER"
palbase stores:packages:upload "$PACKAGE" --file app/build/outputs/bundle/release/app-release.aab -E main -y
```

Leave the release build unsigned, or sign it with the app's upload key. The upload is checked before it is taken:

| Refusal | Why |
|---|---|
| `not_an_aab` | Not an Android App Bundle that can be read: build the release bundle (`bundleRelease`) |
| `wrong_bundle` | The bundle is another package's |
| `wrong_build_number` | Its `versionCode` is not the package's build number |
| `wrong_version` | Its `versionName` is not the version the package was [asked for with](https://palbase.studio/docs/distribution/overview#a-number-of-your-own) |
| `bad_signature` | It is signed, but its signature does not hold: upload it unsigned |

A bundle signed by its maker is kept as it came, with its certificate's fingerprint (`signer_fingerprint`), for Play to compare with the app's upload key.

## Send it to testers

```sh
palbase stores:deliver "$PACKAGE" --follow -E main                    # internal testing
palbase stores:deliver "$PACKAGE" --channel play_closed -E main       # closed testing
palbase stores:deliveries "$PACKAGE" -E main
```

| Channel | The track in Play Console |
|---|---|
| `play_internal` | Internal testing. An Android app's package goes here unless you name another |
| `play_closed` | Closed testing, the track Play makes for every app (alpha) |
| `play_closed:<track>` | A closed testing track you made, by its name |
| `play_open` | Open testing (beta) |

A build goes to one track after another as the same package. What Play has already is put on the next track as it is; it is not signed or uploaded again.

The delivery goes `queued`, `signing`, `uploading`, then `ready`, once Play took it: its `play_version_code` is the version code Play took, and its `play_release_status` is `completed` when testers get it, or `draft` on an app never published, which only Play Console rolls out. Groups are TestFlight's: on Play, the testers are the ones Play Console lists for the track. Studio's package page shows the same, and sends it from there.

### The first release

Play may take an app's first release only in Play Console. The delivery then fails with `first_release_manual`: download the bundle as Palbase signed it, and upload it once yourself.

```sh
palbase stores:packages:bundle "$PACKAGE" --out app-signed.aab -E main
```

In Play Console, **Testing › Internal testing › Create new release**, upload that file: it is signed with the app's upload key. The next package is delivered by Palbase. The bundle comes from the environment's address on a link sealed for it, valid 15 minutes; Studio's package page downloads it with **Signed bundle**.

### While Google Play reviews

Play reviews an app's changes together, before testers of a closed or open track or people on Google Play get them. A change sent while others are in review starts that review again. Palbase does not do that unasked: the delivery stops with `play_in_review`, and the review goes on. Send it again once the review ended, or let it start over:

```sh
palbase stores:deliver "$PACKAGE" --channel play_open --restart-review -E main
```

## Where each track stands

```sh
palbase stores:play:tracks 7d21e9b4-… -E main
```

```text
channel          release     builds  given to         review
play_internal    1.5 (41)    41      everyone         published
play_closed      1.5 (41)    41      everyone         in review
play_open
play_production  1.4 (40)    40      50% of people    published
```

Every track is listed with its releases, the empty ones too. Palbase reads Play every 10 minutes, and again after each delivery and each step of a release; the answer says when it last did. A release somebody has to do something about in Play Console says what. `stores.play_release.changed` tells each change to your [webhooks](https://palbase.studio/docs/distribution/health#the-events).

## Give it out on Google Play

A build reaches everyone on Google Play as a release that grows: to a share of the people first, then to more of them, then to all. The build has to be on a testing track before.

```sh
palbase stores:play:rollout 7d21e9b4-… start --build 41 --percent 20 -E main
```

The command prints what will happen, and nothing happens until you confirm it, as with every [action](https://palbase.studio/docs/distribution/overview#actions) that changes a store for good. A build machine can plan it; a person confirms it. A track that changed after the plan was made fails it, and you plan again.

| Step | What it does |
|---|---|
| `start --build <n>` | Gives the build out: to `--percent` of the people, or to everyone without it. A release already growing on the track is replaced by it |
| `update --percent <n>` | Gives it to more of the people, or to fewer |
| `halt` | Gives it to nobody new. Whoever has it keeps it. A release everyone has can be halted too |
| `resume` | Goes on with a halted one, to as many as before or to `--percent` |
| `complete` | Gives it to everyone |

`--notes-file notes.json` says what people read of the release, a list of `{ "locale": "en-US", "text": "…" }`; without it the release keeps the notes it had on its testing track. `--channel play_open` does the same on open testing, or on a closed testing track.

A step is refused while Play reviews other changes of the app (`play_in_review`), as a delivery is: `--restart-review` lets that review start over. It is refused while a build of the app is being uploaded (`play_busy`): try again in a few minutes.

## When a delivery fails

| `error_code` | What to do |
|---|---|
| `google_not_connected` | Connect Google Play (`palbase stores:google:connect`), invite the service account, and send again. |
| `google_no_access` | Play Console has not invited the service account with this app: invite it, then send again. |
| `google_not_allowed` | Play lets the account reach the app but not release it. An invite given just now takes a while to reach Play's API: send again in a while; otherwise give it **Release apps to testing tracks** for the app, and for Google Play itself **Release to production, exclude devices, and use Play App Signing**. |
| `google_refused` | Play does not take the build. `error` has its reason in Play's own words, such as a Play Billing Library too old for a new release: fix it, and send a new package. |
| `play_app_missing` | Play has no app by this package that the account may reach: create it in Play Console and invite the account with it. |
| `first_release_manual` | Upload the signed bundle in Play Console once ([The first release](#the-first-release)), then send the next package. |
| `no_upload_key` | The app has no upload key: link it again. |
| `not_an_aab` | The build could not be read to be signed: build it again and upload it as a new package. |
| `google_refused` | Play refused a step; `error` has Play's words. |
| `play_in_review` | Play reviews other changes of the app, and this one would start that review again. Send it after the review, or with `--restart-review` ([While Google Play reviews](#while-google-play-reviews)). |

A package cannot be made at all once Play has seen the highest version code it takes (`409 version_codes_spent`). The general failures (`build_changed`, `build_gone`, `step_timed_out`, `gave_up`) are on the [overview](https://palbase.studio/docs/distribution/overview#deliveries).

## Related

- [App Distribution](https://palbase.studio/docs/distribution/overview): packages, deliveries, actions and events
- [Direct Install](https://palbase.studio/docs/distribution/direct-install): the app's APK on testers' own phones, with no Play track
- [Client Apps](https://palbase.studio/docs/apps/overview): an Android app's package and the certificates its passkeys trust
- [CLI reference: `stores`](https://palbase.studio/docs/cli/reference#stores)
