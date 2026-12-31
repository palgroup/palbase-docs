> The full documentation index: https://palbase.studio/llms.txt

# Ads

Show ads in your app. You open no ad account, sign no contract and paste no key: Palbase brings the ads. A new project shows them at once.

The first ads are **test ads**. They look and behave like live ones, cost nothing and earn nothing. When your app is ready, turn [live ads](https://palbase.studio/docs/ads/live-ads) on: the same code shows them, and you get 70% of what they bring. To show an ad of yours in other apps, see [Advertise](https://palbase.studio/docs/ads/advertise). To show one outside Palbase's apps, see [Advertise on Google](https://palbase.studio/docs/ads/google) and [Advertise on Instagram and Facebook](https://palbase.studio/docs/ads/meta).

## Make a placement

A **placement** is a spot in your app where an ad shows. Your app asks for the ad by the placement's name, and the name does not change later. Make one in Studio, under **Ads → Placements**, or in the terminal:

```bash
palbase ads:create home_banner --format banner
```

| Format | What the person sees | What you set |
|---|---|---|
| `banner` | A strip in your layout. A new ad comes by itself | How often: every 30 seconds to 10 minutes. 30 seconds unless you say |
| `interstitial` | A full screen between two parts of the app | The least time between two ads for one person: 30 seconds to a day. 1 minute unless you say |
| `rewarded` | A video they choose to watch, to get something | [The reward](https://palbase.studio/docs/ads/rewards), and how many a day for each person: 1 to 100. 10 unless you say |

A project has up to 100 placements. Each environment has its own.

## Show it in your app

```tsx
// src/components/Home.tsx
import { createClient } from "palbase/web";
import { AdBanner } from "palbase/web/react";

const pb = createClient({ url: "https://<ref>.palbase.studio", publishableKey: "pb_<ref>_c…" });

export function Home() {
  return <AdBanner client={pb} placement="home_banner" />;
}
```

The full-screen formats are one call, `pb.ads.show("session_end")`. The pages for each platform have the rest: [Web](https://palbase.studio/docs/web/ads), [iOS](https://palbase.studio/docs/ios/ads), [Android](https://palbase.studio/docs/android/ads) and [Flutter](https://palbase.studio/docs/ads/flutter).

An iPhone app names the ad networks it shows ads of in its Info.plist. One command writes them:

```bash
palbase ads:setup
```

Run it in the app's folder, and again when Palbase adds a network. It can say there is nothing to add yet. Android and web apps need nothing.

## When there is no ad

An app asks for an ad more often than it shows one. Your app does not need to handle this: a banner takes no room, and `show` answers why and never throws.

| `reason` | What it means |
|---|---|
| `subscriber` | The person has what you sell, and sees no ads |
| `capped` | They have seen as many as the placement allows for now |
| `paused` | The placement, or every ad, is paused |
| `sign_in_required` | The reward is credits, and nobody is signed in to get them |
| `no_ad` | [Live ads](https://palbase.studio/docs/ads/live-ads) are on, and none fits now |
| `unavailable` | The network kept the ad away |
| `placement_not_found` | The environment has no placement of that name |
| `wrong_format` | The name is a banner's and the app asked for a full screen, or the other way around |
| `busy` | Another ad is on the screen |
| `closed` | The person closed a rewarded ad before its end |
| `overlapped` | They were given the reward of another ad that ran at the same time |

## Subscribers see no ads

Whoever has an entitlement in [PalPay](https://palbase.studio/docs/palpay/overview) sees no ads. You write no code for it. When Palbase cannot tell whether a person has one, it shows no ad.

Under **Ads → Settings** you choose which entitlements hide ads, or let everyone see them. In the terminal:

```bash
palbase ads:settings:set 'entitlements=["pro"]'
palbase ads:settings:set hide_from_subscribers=false
```

An app that sells with [Billing](https://palbase.studio/docs/billing/overview) moves its subscribers [to PalPay](https://palbase.studio/docs/palpay/from-billing) first: ads read PalPay alone.

## Pause ads

**Pause all ads** in Studio stops them in every app of the environment from the next ad on, with no release of yours. `palbase ads:settings:set show_ads=false` does the same, and `palbase ads:pause home_banner` pauses one placement.

## What you see in Studio

For each placement, over the last 7 days: how often apps asked, how many ads were shown, tapped and watched to the end, and why the others were not shown. `palbase ads` prints the same.

## From your server

`palbase.ads` holds everything Studio does:

```ts
import { createServer } from "palbase/server";

const palbase = createServer({ url: process.env.PALBASE_URL!, secretKey: process.env.PALBASE_SECRET_KEY! });

await palbase.ads.createAdPlacement({ body: { name: "session_end", format: "interstitial", seconds_apart: 120 } });
const { data } = await palbase.ads.listAdPlacements();
for (const p of data.placements) console.log(p.name, p.last_7_days.shown);
```

## What is kept about a person

Ads read no advertising ID and ask for no permission. What other ad networks are told is under [live ads](https://palbase.studio/docs/ads/live-ads#what-the-apps-people-are-told). Palbase knows a signed-in person by their user id, and anyone else by an id of this installation that no other project sees. Which ad a person saw is kept for 2 days, for the limits above. The rewards they were given are kept for 90.
