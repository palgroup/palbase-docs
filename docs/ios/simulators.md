> The full documentation index: https://palbase.studio/llms.txt

# Simulators

Show a live device in your iOS or macOS app. `PalbaseSimulators` has three SwiftUI views: `Simulator`, `SimulatorPicker` and `SimulatorPackages`. Add it from [the Swift package](https://palbase.studio/docs/ios/overview). It needs no other Palbase product, and talks to your own backend: write [its controller](https://palbase.studio/docs/simulators/overview#the-backend) first.

## Show a device

```swift
import PalbaseSimulators
import SwiftUI

struct DeviceScreen: View {
    let id: String

    var body: some View {
        Simulator(device: id) { ask in
            try await SimulatorScreen(pb.backend.simulators.screen(id: id, .init(machine: ask.machine, version: ask.version, viewer: ask.viewer)))
        }
    }
}
```

It says the device's place in the line, that the app is being installed, then shows the live picture with the device's buttons; a web device has a browser's: back, forward, reload and the address. When the connection drops it says so and comes back by itself. At the end it says why the device closed.

`SimulatorScreen(_:)` reads the type `palbase apps:sync` made. An app that reads the JSON itself decodes `SimulatorScreen` with its own `JSONDecoder`.

For buttons of your own, keep a session and leave the ready ones out:

```swift
import PalbaseSimulators
import SwiftUI

struct OwnButtons: View {
    @State var phone: SimulatorSession

    var body: some View {
        Simulator(phone, controls: false)
        Button("Home") { Task { try await phone.press(.home) } }
    }
}
```

`phone.status` is what the screen shows now: `waiting`, `connecting`, `live`, `lost` or `over`.

`fills: true` lets the picture fill its place and cuts what is left over. `captions: false` leaves out the words over it ("Connecting…"), for an app that says them itself. `phone.onTouch` is called when a person touches the device.

A session follows its device while a `Simulator` shows it. To have the picture at once when a screen comes back, follow it yourself, for as long as the task runs:

```swift
import PalbaseSimulators
import SwiftUI

struct KeepsPicture: View {
    @State var phone: SimulatorSession
    let isShown: Bool

    var body: some View {
        ZStack { if isShown { Simulator(phone) } }
            .task { await phone.follow() }
    }
}
```

## What the app shows

`look()` says the app's theme and language. `previews()` lists the `#Preview`s in the app's debug build, and `show(preview:)` opens one over the running app; `nil` takes it away. `snapshot()` is a picture of the screen:

```swift
import PalbaseSimulators
import SwiftUI

struct AppPreviews: View {
    let phone: SimulatorSession
    @State private var previews: [SimulatorSession.Preview] = []
    @State private var picture: CGImage?

    var body: some View {
        List(previews) { preview in
            Button(preview.name) { Task { try await phone.show(preview: preview.id) } }
        }
        .task { previews = (try? await phone.previews()) ?? [] }
        Button("Back to the app") { Task { try await phone.show(preview: nil) } }
        Button("Take a picture") { Task { picture = await phone.snapshot() } }
    }
}
```

Call them while `phone.status` is `live`. The last picture stays in the device's place until the next one shows.

## A web device's tabs

`tabs()` lists the pages that are open. `browse` goes back, forward or to an address, and opens, picks and closes a tab; it answers the tabs as they are then. `resize` gives the page another size:

```swift
import PalbaseSimulators
import SwiftUI

struct Pages: View {
    let browser: SimulatorSession
    @State private var pages: SimulatorSession.Tabs?

    var body: some View {
        ForEach(pages?.all ?? []) { tab in
            Button(tab.path) { Task { pages = try await browser.browse(.tab(tab.id)) } }
        }
        .task { pages = try? await browser.tabs() }
        Button("New tab") { Task { pages = try await browser.browse(.newTab) } }
        Button("Phone width") { Task { try await browser.resize(width: 390, height: 844) } }
    }
}
```

## Pick a device

```swift
import PalbaseSimulators
import SwiftUI

struct PickDevice: View {
    @State private var choice: SimulatorChoice?
    let onOpen: (SimulatorChoice) -> Void

    var body: some View {
        SimulatorPicker(selection: $choice) {
            try await pb.backend.simulators.models().map { try SimulatorModel($0) }
        }
        Button("Open") { if let choice { onOpen(choice) } }.disabled(choice == nil)
    }
}
```

`platform: .ios` shows one platform's devices alone: the one of the build to open.

## List and add builds

```swift
import PalbaseSimulators
import SwiftUI

struct Builds: View {
    let onOpen: (SimulatorPackage) -> Void

    var body: some View {
        ScrollView {
            SimulatorPackages(onOpen: onOpen, upload: SimulatorUpload(
                create: { try await SimulatorPackage(pb.backend.packages.create(.init(platform: $0.platform == .ios ? .ios : $0.platform == .web ? .web : .android))) },
                complete: { try await SimulatorPackage(pb.backend.packages.complete(id: $0)) }
            )) { cursor in
                try await SimulatorPackagePage(pb.backend.packages.list(query: .init(cursor: cursor)))
            }
        }
    }
}
```

Leave `upload` out for a list alone. `onDelete` adds a button to delete a build. The backend's half is on [Packages](https://palbase.studio/docs/simulators/packages#from-a-persons-browser-or-phone).

## Colors and words

```swift
import PalbaseSimulators
import SwiftUI

struct Branded: View {
    let phone: SimulatorSession

    private var look: SimulatorsAppearance {
        var look = SimulatorsAppearance()
        look.accent = .indigo
        look.cornerRadius = 20
        return look
    }

    private var words: SimulatorLabels {
        var words = SimulatorLabels()
        words.home = "Ana ekran"
        return words
    }

    var body: some View {
        Simulator(phone, labels: words).simulatorsAppearance(look)
    }
}
```
