> The full documentation index: https://palbase.studio/llms.txt

# Ads

`palbase-ads` shows the ads of your [placements](https://palbase.studio/docs/ads/overview#make-a-placement) in an Android app. It brings no other company's SDK.

```kotlin
// app/build.gradle.kts
dependencies {
    implementation(platform("studio.palbase:palbase-bom:0.68.1"))
    implementation("studio.palbase:palbase-ads")
}
```

## A banner

```kotlin
import androidx.compose.foundation.layout.Column
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import studio.palbase.ads.AdBanner

@Composable
fun HomeScreen() {
    Column {
        Text("Today", Modifier.weight(1f))
        AdBanner(pb, placement = "home_banner")
    }
}
```

It is as wide as its place and 60 dp high, or 90 on a tablet from 728 dp wide. With no ad it takes no room. A new ad comes by itself, only while the banner is on the screen and nothing covers it.

A screen made of views adds the same banner as a view:

```kotlin
import android.view.ViewGroup
import studio.palbase.ads.AdBannerView

fun addBanner(place: ViewGroup) {
    place.addView(AdBannerView(place.context, pb, "home_banner"))
}
```

## A full screen

```kotlin
import android.app.Activity
import studio.palbase.ads.ads

suspend fun endSession(activity: Activity, showResults: () -> Unit) {
    pb.ads.show(activity, "session_end")
    showResults()
}
```

The ad covers the app. `show` answers once it is gone, or at once when there is none, and never throws. Call it between two parts of the app, never in the middle of one.

## An ad for a reward

```kotlin
import androidx.activity.compose.LocalActivity
import androidx.compose.material3.Button
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.rememberCoroutineScope
import androidx.compose.runtime.setValue
import kotlinx.coroutines.launch
import studio.palbase.ads.ads

@Composable
fun HintButton(giveHint: () -> Unit) {
    val activity = LocalActivity.current ?: return
    val scope = rememberCoroutineScope()
    var hasAd by remember { mutableStateOf(false) }
    LaunchedEffect(Unit) { hasAd = pb.ads.load("one_hint") }
    Button(
        { scope.launch { if (pb.ads.show(activity, "one_hint").rewarded) giveHint() } },
        enabled = hasAd,
    ) { Text("Watch an ad for a hint") }
}
```

`load` gets the ad and its video ready, and says whether there is one. The video starts without sound; the person turns it on. [Ad rewards](https://palbase.studio/docs/ads/rewards) says who gives the reward and how it is given once.

On a tablet or a foldable, Android may rebuild your screen while the ad is up. To hear the answer then, call `show` from a scope that outlives the screen, such as a view model's.

The answer's `reason` says why there was no ad or no reward: `AdReason.SUBSCRIBER`, `AdReason.CAPPED`, `AdReason.CLOSED` and [the others](https://palbase.studio/docs/ads/overview#when-there-is-no-ad). Its `reward` is the reward as Palbase gave it.

An Android app needs nothing in its manifest, and the ads ask for no permission.
