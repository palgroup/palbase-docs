> The full documentation index: https://palbase.studio/llms.txt

# Mac Apps

A Mac app's builds go to everyone who opens its download address, outside the App Store. Your build machine makes the app unsigned and uploads it zipped. Palbase signs it with your team's Developer ID, has Apple notarize it, and keeps the finished app in the project's [Storage](https://palbase.studio/docs/backend/storage), where one address always answers the newest version. macOS opens what comes from it like any app from an identified developer. No certificate lives on the build machine, and no Apple ID signs in there.

## Set it up once

1. **Connect the Apple account**, as for [TestFlight](https://palbase.studio/docs/distribution/testflight#connect-app-store-connect). The same connection serves both.
2. **Register the app and set its bundle** in the environment:

   ```sh
   palbase apps:create macos "Notes" --slug notes-mac --team-id ABCDE12345
   palbase apps:env:set notes-mac --bundle com.example.notes -E main
   ```

3. **Link it**. Nothing is registered at Apple; the answer says where the app will be downloaded from:

   ```sh
   palbase stores:apps:link 4f6c2d10-… -E main
   ```

4. **Get the Developer ID**, below.

### The Developer ID

Apple gives a team's Developer ID certificate to the team's **Account Holder** alone, on its website. Palbase makes the signing request and keeps its private key sealed; the Account Holder makes the certificate with it, once for the whole Apple account:

```sh
palbase stores:apple:developer-id:request -E main
```

The command writes `developer-id.certSigningRequest` and opens Apple's page. There the Account Holder signs in, chooses **Developer ID Application**, and uploads the file. Nothing has to be downloaded or brought back: Palbase finds the certificate on the team by itself. `palbase stores:apple:developer-id` says where it is:

| Status | What it means |
|---|---|
| `none` | No request was made yet |
| `requested` | Palbase waits for the Account Holder to make the certificate |
| `ready` | Palbase signs with it. Its serial number and its end are shown beside it |

Every environment connected to the same Apple account signs with the same certificate. A Developer ID you made elsewhere is not one Palbase can sign with, as its private key is on the Mac that made it. Apple lets a team hold five.

> **Never revoke a Developer ID to make room.** Every app signed with it stops opening, on every Mac that has it. One that only ends keeps opening what it signed.

## Make the build

```sh
pkg=$(palbase stores:packages:create 4f6c2d10-… --command-id "$PALBASE_SHA" --entitlements-file entitlements.json -E main -y --json)
```

Its answer holds the package's `id`, its `build_number` and the upload token (`upload.token`), read as [the build machine's script](https://palbase.studio/docs/distribution/overview#from-a-build-machine) reads them. Build with the number as `CFBundleVersion`, and zip the app itself:

```sh
xcodebuild archive -project Notes.xcodeproj -scheme Notes -configuration Release \
  -destination 'generic/platform=macOS' -archivePath build/Notes.xcarchive \
  CURRENT_PROJECT_VERSION="$BUILD_NUMBER" CODE_SIGNING_ALLOWED=NO
ditto -c -k --keepParent build/Notes.xcarchive/Products/Applications/Notes.app build/Notes.zip

palbase stores:packages:upload "$PACKAGE" --file build/Notes.zip -E main -y
```

An app made another way, with Electron or Tauri, is uploaded the same: one `.app`, zipped. A signature it already has is replaced.

The upload is refused when the zip is not one Mac app (`not_a_mac_app`), when it is another app (`wrong_bundle`) or another build number (`wrong_build_number`), when it says no version (`no_version`), or another than the package was [asked for with](https://palbase.studio/docs/distribution/overview#a-number-of-your-own) (`wrong_version`). What the app carries inside it, its extensions, helpers and frameworks, may have bundle ids of their own.

`--entitlements-file` says what each bundle asks for, by bundle id, [as on iOS](https://palbase.studio/docs/distribution/testflight#entitlements). What the sandbox and the hardened runtime are told (`com.apple.security.…`) needs nothing at Apple. A bundle that asks for one of Apple's restricted entitlements, such as `keychain-access-groups` or `com.apple.developer.associated-domains`, gets its bundle id registered on the team and a provisioning profile inside it.

## Send it out

```sh
palbase stores:deliver "$PACKAGE" --follow -E main
palbase stores:deliveries "$PACKAGE" -E main
```

The delivery goes `queued`, `signing`, `uploading`, `processing` while Apple's notary service looks at the app, then `ready`. The app is signed with the hardened runtime and Apple's timestamp, and carries its notarization ticket, so a Mac opens it without asking Apple.

From then on, two addresses give it out, with no key:

| Address | What it answers |
|---|---|
| `https://<ref>.palbase.studio/stores/downloads/<app id>` | The newest finished version. Put it behind your page's download button. |
| `https://<ref>.palbase.studio/stores/downloads/<app id>/<build number>` | That version, for as long as it is kept |

`palbase stores:apps` shows the first and `palbase stores:deliveries` the second. A version is given out to everyone as soon as it is `ready`: nobody confirms it, so send only what you mean to release. A job that names `stores:deploy` [does the same in Pipelines](https://palbase.studio/docs/distribution/overview#in-pipelines), on a Mac.

### Where it is kept

The finished apps are files of the project's own, in the private Storage bucket `app-downloads`, and count toward its storage and traffic. To take a version back, delete its file: its own address answers `404 download_not_found`, and the app's address goes back to the version before it.

### A disk image, or an app that updates itself

The channel hands out a zip. An app you give out as a `.dmg`, or one that updates itself from a feed of its own (Sparkle), is made where it is built: a [Mac in Pipelines](https://palbase.studio/docs/machines/pipelines#the-machine) has `codesign`, `notarytool` and `stapler`, and a [secret](https://palbase.studio/docs/machines/pipelines#secrets) keeps your Developer ID.

## When a delivery fails

| `error_code` | What to do |
|---|---|
| `developer_id_missing` | The Apple account has no Developer ID Palbase can sign with: [make it](#the-developer-id), then send again. |
| `not_notarized` | Apple found something in the app it does not let through. `error` names each file and what is wrong with it: mend it and send a new package. |
| `not_a_mac_app` | The file is not one Mac app, zipped: build it again and upload it as a new package. |
| `storage_full` | The project's Storage has no room for the finished app: raise its limit or delete what is no longer needed, then send again. |
| `storage_refused` | The bucket `app-downloads` does not take the file; `error` says why. Undo the bucket's setting, then send again. |

What Apple says of the account and of a bundle id (`apple_agreement`, `apple_role_insufficient`, `manual_step`, …) is on [TestFlight](https://palbase.studio/docs/distribution/testflight#when-a-delivery-fails), and the general ones are on the [overview](https://palbase.studio/docs/distribution/overview#deliveries).

## Related

- [App Distribution](https://palbase.studio/docs/distribution/overview): packages, deliveries and the events they send
- [Pipelines](https://palbase.studio/docs/machines/pipelines): the Mac that builds it
- [A Mac app with the SDK](https://palbase.studio/docs/ios/overview#a-mac-app)
