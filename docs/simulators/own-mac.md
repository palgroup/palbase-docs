> The full documentation index: https://palbase.studio/llms.txt

# A Customer's Own Mac

A customer can add their own Mac, and you open devices there for that customer alone: iPhones and iPads with the Xcode they have, Android devices with their Android SDK, and browsers. The program that opens them is part of your own Mac app. Those devices are not counted in the customer's minutes.

| Where | What it needs |
|---|---|
| Your Mac app | macOS 15 or newer, no App Sandbox: it is given out with a Developer ID, outside the App Store ([Mac Apps](https://palbase.studio/docs/distribution/mac-apps)) |
| Your server | `palbase` 0.182.0 or newer, and your app's client written again by `palbase apps:sync` after it |
| The customer's Mac | Apple silicon. For iPhones, Xcode with an iOS Simulator runtime. For Android, the Android SDK with a `google_apis` system image. For browsers, nothing |

## The backend

An invitation is a code one machine joins with, once. Your server asks for it, for the customer who is signed in:

```ts
// src/modules/macs/macs.controller.ts
import { Body, Controller, Delete, Palbase, Param, Post, User, z, type UserT } from "palbase/backend";

const Invitation = z.object({ pool_url: z.string(), code: z.string() });
type Invitation = z.infer<typeof Invitation>;

const Open = z.object({ platform: z.enum(["ios", "android", "web"]), sha256: z.string().optional(), address: z.string().optional() });
type Open = z.infer<typeof Open>;

@Controller("/macs")
export class MacsController {
  @Post("/invite")
  async invite(@User() user: UserT): Promise<Invitation> {
    const { pool_url, code } = (await Palbase.sim.inviteMachine({ body: { owner: user.id } })).data;
    return { pool_url, code };
  }

  /** Opens a device on this person's Mac: a machine of someone else's is not found. */
  @Post("/{id}/open")
  async open(@Param("id") id: string, @Body(Open) { platform, sha256, address }: Open, @User() user: UserT): Promise<{ id: string }> {
    const device = await Palbase.sim.open({ platform, owner: user.id, machine: id, build: sha256 ? { sha256 } : undefined, address });
    return { id: device.id };
  }

  @Delete("/{id}")
  async remove(@Param("id") id: string, @User() user: UserT): Promise<void> {
    await Palbase.sim.removeMachine({ path: { machine_id: id }, query: { owner: user.id } });
  }
}
```

The device's screen, and closing it, are the routes [every device has](https://palbase.studio/docs/simulators/overview#the-backend).

## Put the program in your app

Add a **Run Script** phase to the Mac app's target, after the others:

```sh
export PATH="/opt/homebrew/bin:/usr/local/bin:$PATH"
npx --yes palbase sim:embed
```

In the phase, take the tick off **Based on dependency analysis**, and add one line to **Output Files**. With it, Xcode signs the app again after a new version:

```
$(TARGET_BUILD_DIR)/$(CONTENTS_FOLDER_PATH)/Resources/simstream-host/embedded.json
```

In the target's build settings, set **User Script Sandboxing** and **App Sandbox** to No, and keep **Hardened Runtime** on.

The command fetches the newest version Palbase signed, lays it into the app and signs it as the app is signed, so notarizing the app needs nothing more. It is fetched once a version: a build without a network uses the one the Mac has. `npx --yes palbase sim:embed --web` adds the browser of web devices, about 370 MB. An app that opens none leaves it out.

## Start it

Add `PalbaseSimulatorMac` from [the Swift package](https://palbase.studio/docs/ios/overview), and `PalbaseSimulators`, which shows a device. Start the program when the person signs in:

<!-- macos -->
```swift
import PalbaseSimulatorMac
import SwiftUI

struct OwnMac: View {
    let person: String
    @State private var mac = SimulatorMac()
    @State private var problem: String?

    var body: some View {
        Group {
            switch mac.status {
            case .off: Text(problem ?? "This Mac opens no devices")
            case .starting: ProgressView("Getting this Mac ready")
            case .on(let machine): Text("Devices open on this Mac (\(machine))")
            case .ended: Button("Start again") { Task { await start() } }
            @unknown default: EmptyView()
            }
        }
        .task(id: person) { await start() }
    }

    private func start() async {
        do {
            try await mac.start(for: person) { try await SimulatorMac.Invitation(pb.backend.macs.invite()) }
        } catch {
            problem = error.localizedDescription
        }
    }
}
```

`start(for:invite:)` answers the machine's id, which your server names when it opens a device there. The invitation is asked for the first time only: from then on this Mac is that person's machine, and starts by itself. The program ends with your app, or when you call `mac.stop()`.

As many devices run at once as the Mac's memory takes. `SimulatorMac(devices: 1)` says how many yourself.

The devices are seen on that Mac, and their picture does not leave it. `SimulatorMac(watchedElsewhere: true)` shows them to a person who is elsewhere too, the picture carried over Palbase.

## Open your build there

That Mac fetches nothing. Your app hands it the build and gets a digest, and your server opens the device with it:

<!-- macos -->
<!-- given: mac: SimulatorMac, machine: String -->
```swift
import PalbaseSimulatorMac

func open(_ app: URL) async throws -> String {
    let sha256 = try await mac.add(app: app)
    return try await pb.backend.macs.open(id: machine, .init(platform: .ios, sha256: sha256)).id
}
```

| The build | What to give |
|---|---|
| An iPhone app | `mac.add(app:)`: an `.app` built for the simulator, or a zip of it |
| An Android app | `mac.add(app:)`: an `.apk` |
| A web site | `mac.add(site:)`: a zip with `index.html` at its root. Your server opens it at the `site` or the `address` it names |

The Mac keeps every build it is given. Take one back once a newer one stands in its place, by the digest `add` answered: `mac.remove(app: sha256)`, or `mac.remove(site: sha256)` for a web site. No open names it from then on, and its files go once no device runs it.

Show the device with [`Simulator`](https://palbase.studio/docs/ios/simulators), as any other. What the screen asks names the Mac it is on, `ask.machine`. Pass it on with the rest. The answer then says that the picture comes straight from the Mac. A server or a client from before 0.182.0 drops one of the two words, and the screen stays at "Connecting…".

### A server the person runs

A browser also opens a server the person runs on that Mac, once your app has allowed it:

<!-- macos -->
<!-- given: mac: SimulatorMac, machine: String -->
```swift
import PalbaseSimulatorMac

let server = URL(string: "http://localhost:5173")!
try await mac.allow(server)
let device = try await pb.backend.macs.open(id: machine, .init(address: server.absoluteString, platform: .web))
```

That page is the person's: what your server asks of the device is refused, unless your app let agents in with `mac.allow(server, agent: true)`. Allow it again each time the program starts, and take it back with `mac.disallow(server)` once the server has stopped: another program may listen on its port next.

## What a Mac can open

`palbase.sim.listModels({ query: { machine, owner } })` lists what that Mac can open, and `requires: ["camera.image"]` keeps the ones that can do what you need.

`palbase.sim.listMachines({ query: { owner } })` lists a customer's Macs, and whether each is connected now.

## A device that is kept

With a `profile` name a device is kept on the Mac: opened again under it, what was on it is still there.

```ts
import { createServer } from "palbase/server";

const palbase = createServer({ url: process.env.PALBASE_URL!, secretKey: process.env.PALBASE_SECRET_KEY! });

export async function openKept(owner: string, machine: string, sha256: string) {
  return palbase.sim.open({ platform: "ios", owner, machine, profile: "daily", build: { sha256 } });
}
```

A build can be for that device alone. `getProfileScope()` answers what names it, your app gives it to `mac.add(app:for:)`, and your server opens the device with `build: { sha256, bound: true }`. Ask for it before each open.

`deleteProfile()` erases a kept device.

## Take a Mac out

When the person signs out, have your server call `removeMachine()`, then clear what the Mac holds for them. `machine(of:)` names their machine whether or not the program runs:

<!-- macos -->
<!-- given: mac: SimulatorMac, person: String -->
```swift
import PalbaseSimulatorMac

if let machine = mac.machine(of: person) { try await pb.backend.macs.remove(id: machine) }
try await mac.leave(person)
```

`leave()` deletes their simulators, builds and logs. It throws while something is left, as a phone that is not connected to be put back: call it again later. An app that is thrown away without it leaves its simulators on the Mac.

`removeMachine()` and `deleteProfile()` answer at once. A Mac that is away does its part when it is back.

## When it does not start

| `SimulatorMacError` | What to do |
|---|---|
| `notCarried` | The app was built without `sim:embed` |
| `sandboxed` | Take App Sandbox off the target |
| `invitationRefused` | The code was used or is too old: `start` asks for another |
| `didNotStart` | Its text says why. The program's log is `Simulators/<person>/host.log` in your app's Application Support folder |

## Next

- [Simulators](https://palbase.studio/docs/simulators/overview): the backend, limits and driving a device from code
- [In a Mac or iOS app](https://palbase.studio/docs/ios/simulators): the device's screen
