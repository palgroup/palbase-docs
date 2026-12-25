> The full documentation index: https://palbase.studio/llms.txt

# Simulators

Show a live device in your Android app. `palbase-simulators` has three Jetpack Compose components: `Simulator`, `SimulatorPicker` and `SimulatorPackages`. It needs no other Palbase artifact, and talks to your own backend: write [its controller](https://palbase.studio/docs/simulators/overview#the-backend) first.

```kotlin
// app/build.gradle.kts
dependencies {
    implementation(platform("studio.palbase:palbase-bom:0.60.0"))
    implementation("studio.palbase:palbase-simulators")
}
```

## Show a device

```kotlin
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import studio.palbase.generated.*
import studio.palbase.simulators.Simulator
import studio.palbase.simulators.SimulatorScreen

@Composable
fun DeviceScreen(id: String) {
    Simulator(id, Modifier.fillMaxSize()) { ask ->
        SimulatorScreen.of(pb.backend.simulators.screen(id, SimulatorsScreenRequest(version = ask.version, viewer = ask.viewer)))
    }
}
```

It says the device's place in the line, that the app is being installed, then shows the live picture with the device's buttons; a web device has a browser's: back, forward, reload and the address. When the connection drops it says so and comes back by itself. At the end it says why the device closed.

`SimulatorScreen.of` reads the type `palbase apps:sync` made. An app that has the JSON itself calls `SimulatorScreen.parse`.

For buttons of your own, keep a session and leave the ready ones out:

```kotlin
import androidx.compose.material3.Button
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.rememberCoroutineScope
import kotlinx.coroutines.launch
import studio.palbase.simulators.Simulator
import studio.palbase.simulators.SimulatorButton
import studio.palbase.simulators.SimulatorSession

@Composable
fun OwnButtons(phone: SimulatorSession) {
    val scope = rememberCoroutineScope()
    Simulator(phone, controls = false)
    Button({ scope.launch { phone.press(SimulatorButton.HOME) } }) { Text("Home") }
}
```

`phone.status` is a `StateFlow` of what the screen shows now: `Waiting`, `Connecting`, `Live`, `Lost` or `Over`.

## Pick a device

```kotlin
import androidx.compose.material3.Button
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import studio.palbase.simulators.SimulatorChoice
import studio.palbase.simulators.SimulatorModel
import studio.palbase.simulators.SimulatorPicker

@Composable
fun PickDevice(onOpen: (SimulatorChoice) -> Unit) {
    var choice by remember { mutableStateOf<SimulatorChoice?>(null) }
    SimulatorPicker(choice, { choice = it }) { SimulatorModel.listOf(pb.backend.simulators.models()) }
    Button({ choice?.let(onOpen) }, enabled = choice != null) { Text("Open") }
}
```

`platform = SimulatorPlatform.ANDROID` shows one platform's devices alone: the one of the build to open.

## List and add builds

```kotlin
import androidx.compose.runtime.Composable
import studio.palbase.generated.*
import studio.palbase.simulators.SimulatorPackage
import studio.palbase.simulators.SimulatorPackagePage
import studio.palbase.simulators.SimulatorPackages
import studio.palbase.simulators.SimulatorPlatform
import studio.palbase.simulators.SimulatorUpload

@Composable
fun Builds(onOpen: (SimulatorPackage) -> Unit) {
    val upload = SimulatorUpload(
        create = {
            val platform = when (it.platform) {
                SimulatorPlatform.IOS -> PackagesCreateRequestPlatformValue.IOS
                SimulatorPlatform.WEB -> PackagesCreateRequestPlatformValue.WEB
                else -> PackagesCreateRequestPlatformValue.ANDROID
            }
            SimulatorPackage.of(pb.backend.packages.create(PackagesCreateRequest(platform)))
        },
        complete = { SimulatorPackage.of(pb.backend.packages.complete(it)) },
    )
    SimulatorPackages(onOpen, upload = upload) { cursor ->
        SimulatorPackagePage.of(pb.backend.packages.list(PackagesListQuery(cursor)))
    }
}
```

Leave `upload` out for a list alone. `onDelete` adds a button to delete a build. The backend's half is on [Packages](https://palbase.studio/docs/simulators/packages#from-a-persons-browser-or-phone).

## Colors and words

```kotlin
import androidx.compose.runtime.Composable
import androidx.compose.runtime.CompositionLocalProvider
import androidx.compose.ui.graphics.Color
import studio.palbase.simulators.LocalSimulatorsAppearance
import studio.palbase.simulators.Simulator
import studio.palbase.simulators.SimulatorLabels
import studio.palbase.simulators.SimulatorSession
import studio.palbase.simulators.SimulatorsAppearance

@Composable
fun Branded(phone: SimulatorSession) {
    val look = SimulatorsAppearance.Light.copy(accent = Color(0xFF4F46E5), cornerRadiusDp = 20f)
    CompositionLocalProvider(LocalSimulatorsAppearance provides look) {
        Simulator(phone, labels = SimulatorLabels(home = "Ana ekran"))
    }
}
```

Without a look of your own, the parts follow the system's light or dark theme. A phone whose Android System WebView is from before 2020 is asked to update it.
