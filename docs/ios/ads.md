> The full documentation index: https://palbase.studio/llms.txt

# Ads

`PalbaseAds` shows the ads of your [placements](https://palbase.studio/docs/ads/overview#make-a-placement) in an iPhone or iPad app. Add the product from [the Swift package](https://palbase.studio/docs/ios/overview). It brings no other company's SDK.

## A banner

```swift
import PalbaseAds
import SwiftUI

struct HomeScreen: View {
    var body: some View {
        VStack(spacing: 0) {
            List { Text("Today") }
            AdBanner(pb, placement: "home_banner")
        }
    }
}
```

It is as wide as its place and 60 points high, or 90 on an iPad from 728 points wide. With no ad it takes no room. A new ad comes by itself, only while the banner is on the screen and nothing covers it.

## A full screen

```swift
import PalbaseAds

func endSession(showResults: () -> Void) async {
    await pb.ads.show("session_end")
    showResults()
}
```

The ad covers the app, whatever is on the screen, a sheet included. `show` answers once it is gone, or at once when there is none, and never throws. Call it between two parts of the app, never in the middle of one.

## An ad for a reward

```swift
import PalbaseAds
import SwiftUI

struct HintButton: View {
    let giveHint: () -> Void
    @State private var hasAd = false

    var body: some View {
        Button("Watch an ad for a hint") {
            Task {
                let ad = await pb.ads.show("one_hint")
                if ad.rewarded { giveHint() }
            }
        }
        .disabled(!hasAd)
        .task { hasAd = await pb.ads.load("one_hint") }
    }
}
```

`load` gets the ad and its video ready, and says whether there is one. The video starts without sound, and the music of another app plays on; the person turns the sound on. [Ad rewards](https://palbase.studio/docs/ads/rewards) says who gives the reward and how it is given once.

`ad.reason` says why there was no ad or no reward: `.subscriber`, `.capped`, `.closed` and [the others](https://palbase.studio/docs/ads/overview#when-there-is-no-ad). `ad.reward` is the reward as Palbase gave it.

## Taps that pay

In an app with [live ads](https://palbase.studio/docs/ads/live-ads), a tap pays when the phone showed that it is a real iPhone with your app on it. The SDK does that with Apple's App Attest once Palbase asks for it. You change nothing. The simulator cannot show it: ads appear there and earn nothing.

## An app you advertise

When your ad opens an App Store page, Apple tells what it brought, days later and without saying who. Your app takes part when it uses [Palbase Analytics](https://palbase.studio/docs/ios/analytics) and the person allows `ads_measurement`: the SDK tells Apple that the app was opened, that an account was opened, and that something was bought through PalPay. It never tells how much was paid.

Only one tool in an app should tell Apple this. If you use another one for it, turn Palbase's off:

```swift
import Palbase

nonisolated let pb = PalbaseClient(try! .environment.with(analytics: AnalyticsOptions(adConversions: false)))
```

[What an ad brought](https://palbase.studio/docs/ads/advertise#what-it-brought) says what you see of it in Studio.

## Info.plist

```bash
palbase ads:setup
```

Run it once in the app's folder. It writes the ad networks Palbase works with into Info.plist, so that Apple can tell an advertiser which ad an install came from. Test ads need none. The ads ask for no tracking permission.
