> The full documentation index: https://palbase.studio/llms.txt

# Packages

A package is a build your [devices](https://palbase.studio/docs/simulators/overview) open. No App Store or Google Play account is needed.

| File | Opens on |
|---|---|
| A phone's `.ipa` | iOS. It is made one a simulator runs |
| Xcode's simulator `.app`, or a zip of it | iOS |
| `.apk` | Android |
| `.aab` | Android. An APK is made of it |
| The folder a web build came out in, or a zip of it | A browser, at the address of one of your sites |

A build you hand to the stores through [App Distribution](https://palbase.studio/docs/distribution/overview) arrives here by itself.

## From a terminal or a build machine

```sh
palbase sim:upload build/MyApp.ipa
palbase sim:upload build/Debug-iphonesimulator/MyApp.app
palbase sim:upload app/build/outputs/bundle/release/app-release.aab --owner acme
palbase sim:upload ./dist
```

The command waits until a device can open the build, and fails with the reason when none can. `--no-wait` ends once the file arrived. `palbase sim:packages` lists the builds and `palbase sim:packages:delete <id>` deletes one.

On a build machine, set `PALBASE_TOKEN` to an [access token](https://palbase.studio/docs/getting-started/access-tokens).

## A web build

A web build opens at your site's own address, so sign-in and your API work in it as they do on the site. Only that device sees it: the site itself does not change. It takes the place of the site called `web`, or of the one you name with `--site` (`site` in code).

The folder needs an `index.html` at its top. An address with no file of its own answers `404.html` when the build has one, and `index.html` when it does not. A build has at most 20,000 files.

## From your server

```ts
import { openAsBlob } from "node:fs";
import { createServer, SimulatorPackageRefused } from "palbase/server";

const palbase = createServer({ url: process.env.PALBASE_URL!, secretKey: process.env.PALBASE_SECRET_KEY! });

const added = await palbase.sim.packages.upload(await openAsBlob("build/MyApp.ipa"), { platform: "ios", owner: "acme" });
try {
  const ready = await palbase.sim.packages.ready(added.id);
  console.log(ready.name, ready.version);
} catch (e) {
  if (e instanceof SimulatorPackageRefused) console.log(e.package.refusal?.message);
  else throw e;
}
```

## From a person's browser or phone

The ready-made list has a button to add a build. Your backend makes the package and says when its file arrived; the file goes straight from the person's device to your project's storage.

```ts
// src/modules/simulators/packages.controller.ts
import { Body, Controller, Forbidden, Get, Palbase, Param, Post, QueryParams, User, z, type UserT } from "palbase/backend";
import type { SimulatorPackage, SimulatorPackagePage } from "palbase/server";

const AddBuild = z.object({ platform: z.enum(["ios", "android", "web"]) });
type AddBuild = z.infer<typeof AddBuild>;

const Page = z.object({ cursor: z.string().optional() });
type Page = z.infer<typeof Page>;

@Controller("/packages")
export class PackagesController {
  @Get("")
  list(@QueryParams(Page) { cursor }: Page, @User() user: UserT): Promise<SimulatorPackagePage> {
    return Palbase.sim.packages.page({ owner: user.id, cursor });
  }

  @Post("")
  create(@Body(AddBuild) { platform }: AddBuild, @User() user: UserT): Promise<SimulatorPackage> {
    return Palbase.sim.packages.create({ platform, owner: user.id });
  }

  @Post("/{id}/complete")
  async complete(@Param("id") id: string, @User() user: UserT): Promise<SimulatorPackage> {
    const added = await Palbase.sim.packages.get(id);
    if (added.owner !== user.id) throw new Forbidden("This build is someone else's");
    return Palbase.sim.packages.complete(id);
  }
}
```

## Whose it is

A package with an `owner` opens on that customer's devices alone. One without opens on any device of the project. To say whose a build from the stores is, call `palbase.sim.packages.fromDistribution(id, { owner })`.

## How long it stays

A package stays until you delete it. One that no device opened for 90 days, and no share link opens, is deleted by itself. One a device has open cannot be deleted: `package_in_use`.

## When a build cannot be opened

The package is `refused`, and `refusal.message` says why in a sentence.

| `refusal.code` | What to do |
|---|---|
| `not_an_app` | The file does not hold one app of its platform, or a web build has no `index.html`. Send the `.ipa`, `.app`, `.apk`, `.aab` or the web build's folder itself |
| `encrypted` | It came from the App Store. Export the build from Xcode |
| `no_arm64` | It has no 64-bit ARM code. Build for `arm64` |
| `not_convertible` | A phone's build no simulator can run. Build the app for the simulator and send its `.app` |

A phone's `.ipa` can hold graphics code no simulator runs. The build opens, and `unsupported_shaders` names what will not draw. A build made for the simulator has none of this.
