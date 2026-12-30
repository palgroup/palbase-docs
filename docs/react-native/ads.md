> The full documentation index: https://palbase.studio/llms.txt

# Ads

`pb.ads` and `<AdBanner>` show the ads of your [placements](https://palbase.studio/docs/ads/overview#make-a-placement) in the app. They bring no other company's SDK.

The ads are the phone's own, so the app is built with that part ([The phone's own parts](https://palbase.studio/docs/react-native/overview#the-phones-own-parts)):

```json
{ "expo": { "plugins": [["palbase", { "ads": true }]] } }
```

Then run this in the app's folder. It writes the ad networks Palbase works with into `app.json`, so that Apple can tell an advertiser which ad an install came from:

```sh
palbase ads:setup
```

Test ads need none. The ads ask for no tracking permission.

## A banner

```tsx
// src/home.tsx
import { AdBanner } from "palbase/react-native";
import { Text, View } from "react-native";
import { pb } from "../palbase";

export function Home() {
  return (
    <View style={{ flex: 1 }}>
      <Text style={{ flex: 1 }}>Today</Text>
      <AdBanner client={pb} placement="home_banner" />
    </View>
  );
}
```

It is as wide as its place and 60 points high, or 90 from 728 points wide. With no ad it takes no room. A new ad comes by itself, only while the banner is on the screen and nothing covers it.

## A full screen

```ts
// src/session.ts
import { pb } from "../palbase";

export async function endSession(showResults: () => void): Promise<void> {
  await pb.ads.show("session_end");
  showResults();
}
```

The ad covers the app, whatever is on the screen. `show` answers once it is gone, or at once when there is none. Call it between two parts of the app, never in the middle of one.

## An ad for a reward

```tsx
// src/hint.tsx
import { useEffect, useState } from "react";
import { Button } from "react-native";
import { pb } from "../palbase";

export function HintButton({ giveHint }: { giveHint: () => void }) {
  const [hasAd, setHasAd] = useState(false);
  useEffect(() => void pb.ads.load("one_hint").then(setHasAd), []);

  async function watch() {
    const ad = await pb.ads.show("one_hint");
    if (ad.rewarded) giveHint();
  }

  return <Button title="Watch an ad for a hint" disabled={!hasAd} onPress={() => void watch()} />;
}
```

`load` gets the ad and its video ready, and says whether there is one. The video starts without sound, and the music of another app plays on; the person turns the sound on. [Ad rewards](https://palbase.studio/docs/ads/rewards) says who gives the reward and how it is given once.

`ad.reason` says why there was no ad or no reward: `subscriber`, `capped`, `closed` and [the others](https://palbase.studio/docs/ads/overview#when-there-is-no-ad). `ad.reward` is the reward as Palbase gave it.

An app built without the part goes on without ads: `load` answers `false`, `show` says `unavailable`, and the banner draws nothing.

## Related

- [Ads](https://palbase.studio/docs/ads/overview): placements, who sees an ad, and what it earns
- [Ad rewards](https://palbase.studio/docs/ads/rewards): giving the reward once
