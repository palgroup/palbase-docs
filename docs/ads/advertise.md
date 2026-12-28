> The full documentation index: https://palbase.studio/llms.txt

# Advertise

Show an ad of yours in the apps and sites of other Palbase customers. You open no ad account: paste a link, look at the draft, send it.

> **Note:** Showing an ad costs nothing yet. Before that changes you are told what it costs and choose what to spend. No ad of yours starts to cost by itself.

## Make the ad

In Studio, open **Ads → Advertise → New ad**. Paste a link from the App Store or Google Play or your site's address, or choose one of your apps. Palbase reads the name, the text and the pictures there and writes a first draft. A site that does not let programs read it gives a draft with its link alone: you fill in the rest.

```bash
palbase ads:own:create https://apps.apple.com/app/id6470000001
```

| Part | What it is |
|---|---|
| Advertiser | Who advertises, up to 50 characters |
| Title | Up to 30 characters. A banner shows only this and the icon |
| Text | A sentence, up to 90 characters |
| Button | Get, Open, Play, Learn more or Shop, written in the person's language |
| Icon | A square PNG, JPEG or WebP, 128 pixels or more |
| Tall and wide picture | For a phone held upright and on its side: 600 to 4096 pixels a side, up to 5 MB |
| Video | An MP4 (H.264, AAC) of 5 to 60 seconds, up to 50 MB |
| Links | What it opens on an iPhone, on Android and in a browser |
| Countries | Where it shows. Everywhere unless you choose |

The ad shows where it has what the spot needs: a banner takes the icon and the title, a full-screen spot a picture or a video, a rewarded spot a video. It shows on the platforms it has a link for. Studio draws each as people will see it.

```bash
palbase ads:own:change <id> --title "Talk it out" --countries DE,AT --tall poster.png
```

## Send it

Palbase looks at every ad before anybody sees it, under the [ad rules](/legal/ads-rules), and opens each of its links. An approved ad starts by itself. The owners of the organization get an email with the answer, and with the reason when it is no.

```bash
palbase ads:own:send <id>
```

A change to an ad that is on needs a new look too. People keep seeing the approved version until then. Whether an ad is also fit for apps for children is Palbase's to say.

## Follow it

An ad's page shows how often it was shown and tapped on each of the last 7 days, on which platforms and in which countries. `palbase ads:own:get <id>` prints the same. Each time counts once for you and once for the app that showed it, so both sides read the same number. You do not see the names of those apps.

## Stop it

**Pause** stops an ad: within seconds it is given to nobody, and a phone that had already loaded it may show it for up to 10 more minutes. **Turn on** starts it again without a new look. Deleting an ad deletes its numbers.

```bash
palbase ads:own:pause <id>
```

## From your server

`palbase.ads` has the same calls:

```ts
import { createServer } from "palbase/server";

const palbase = createServer({ url: process.env.PALBASE_URL!, secretKey: process.env.PALBASE_SECRET_KEY! });

const { data: ad } = await palbase.ads.createOwnAd({ body: { link: "https://kora.so/teams" } });
await palbase.ads.changeOwnAd({ path: { id: ad.id }, body: { countries: ["DE", "AT"] } });

const { data } = await palbase.ads.listOwnAds();
for (const own of data.ads) console.log(own.content.title, own.status, own.last_7_days.shown);
```
