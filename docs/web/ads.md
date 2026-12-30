> The full documentation index: https://palbase.studio/llms.txt

# Ads

`pb.ads` shows the ads of your [placements](https://palbase.studio/docs/ads/overview#make-a-placement) on a page. Nothing to install and no script of an ad company: it is in `palbase/web`.

## A banner

```tsx
// src/components/Home.tsx
import { AdBanner } from "palbase/web/react";
import { pb } from "../../palbase/shop-web";

export function Home() {
  return <AdBanner client={pb} placement="home_banner" />;
}
```

It is as wide as the element around it and 60 pixels high, or 90 from 728 pixels wide in a window at least 600 high. With no ad it takes no room. A new ad comes by itself, only while the banner is in view and nothing covers it.

Without React, `pb.ads.banner(element, "home_banner")` draws the same in an element of yours. Its `destroy()` takes it away.

## A full screen

```ts
// src/session.ts
import { pb } from "../palbase/shop-web";

export async function endSession(showResults: () => void) {
  await pb.ads.show("session_end");
  showResults();
}
```

`show` answers once the ad is gone, or at once when there is none. It never throws, so what comes after it always runs. Call it between two parts of the app, never in the middle of one.

## An ad for a reward

```ts
// src/hint.ts
import { pb } from "../palbase/shop-web";

/** Offers the ad only when there is one to watch. */
export async function offerHint(button: HTMLButtonElement, giveHint: () => void) {
  button.hidden = !(await pb.ads.load("one_hint"));
  button.onclick = async () => {
    const ad = await pb.ads.show("one_hint");
    if (ad.rewarded) giveHint();
  };
}
```

`load` gets the ad and its video ready, and says whether there is one. The video starts without sound; the person turns it on. [Ad rewards](https://palbase.studio/docs/ads/rewards) says who gives the reward and how it is given once.

| Field | What it says |
|---|---|
| `shown` | The ad was on the screen |
| `rewarded` | The person watched it to the end: the reward is theirs |
| `reason` | Why there was no ad, or no reward: [the list](https://palbase.studio/docs/ads/overview#when-there-is-no-ad) |
| `reward` | The reward as Palbase gave it: `name`, and for credits `credit` and `amount`. Missing when the network dropped at the end; it is claimed later |

The buttons and questions around an ad are in the languages of the browser: English, Turkish, German, Spanish, French, Italian, Portuguese, Dutch and Japanese.

## A site you advertise

When your ad opens your site, the address says which ad it was. A site that uses [Palbase Analytics](https://palbase.studio/docs/web/analytics) tells it with the first page view, once the visitor [allows](https://palbase.studio/docs/web/consent) `ads_measurement`. Before that nothing of it is kept. [What an ad brought](https://palbase.studio/docs/ads/advertise#what-it-brought) says what you see of it in Studio.

## The client

`pb` is the client of [the generated module](https://palbase.studio/docs/web/backend-calls#the-generated-module). An app without a backend makes it with `createClient`.

```ts
// palbase/shop-web.ts
import { createClient } from "palbase/web";

export const pb = createClient({ url: "https://<ref>.palbase.studio", publishableKey: "pb_<ref>_c…" });
```
