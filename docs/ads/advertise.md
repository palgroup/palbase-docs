> The full documentation index: https://palbase.studio/llms.txt

# Advertise

Show an ad of yours in the apps and sites of other Palbase customers. You open no ad account: paste a link, look at the draft, send it, and put money on it. You pay for taps, never for being shown.

To reach people outside Palbase's apps, see [Advertise on Google](https://palbase.studio/docs/ads/google) and [Advertise on Instagram and Facebook](https://palbase.studio/docs/ads/meta).

> **Note:** Ads are being sold to one organization after another. Until they are sold to yours, you can make an ad and have it looked at, and Studio says so where you would add money. Write to support to be among the first.

## Make the ad

In Studio, open **Ads → Advertise → New ad** and choose **Apps of Palbase customers**. Paste a link from the App Store or Google Play or your site's address, or choose one of your apps. Palbase reads the name, the text and the pictures there and writes a first draft. A site that does not let programs read it gives a draft with its link alone: you fill in the rest.

```bash
palbase ads:own:create https://apps.apple.com/app/id6470000001
```

| Part | What it is |
|---|---|
| Advertiser | Who advertises, up to 50 characters |
| Title | Up to 30 characters. A banner shows only this and the icon |
| Text | A sentence, up to 90 characters |
| Button | Get, Open, Play, Learn more or Shop, written in the person's language |
| What it is about | One of 14 subjects, such as games, health or money. An app's owner can leave out whole subjects. Palbase fills it in for an app from its store page and checks it in the review |
| Icon | A square PNG, JPEG or WebP, 128 pixels or more |
| Tall and wide picture | For a phone held upright and on its side: 600 to 4096 pixels a side, up to 5 MB |
| Video | An MP4 (H.264, AAC) of 5 to 60 seconds, up to 50 MB |
| Links | What it opens on an iPhone, on Android and in a browser |
| Countries | Where it shows. Everywhere unless you choose |

The ad shows where it has what the spot needs: a banner takes the icon and the title, a full-screen spot a picture or a video, a rewarded spot a video. It shows on the platforms it has a link for. Studio draws each as people will see it.

```bash
palbase ads:own:change <id> --title "Talk it out" --countries DE,AT --tall poster.png
```

## Have Palbase AI write it

**Write with AI** on a draft's page reads the page the ad opens and writes three versions of its title and text, each with another reason to tap. Say what it should say if you like, pick one, and ask for changes until it fits. It says only what the page or you said: a number, a price or an award that is in neither is left out.

For an ad that never ran it also proposes a price for a tap and a daily limit. The price is the middle of what others' ads in the same countries pay now, or the $0.25 every ad starts with while too few are there to go by.

**Make with AI**, beside the pictures, draws two pictures from the app's icon and its store pictures, or from your site's own, for a phone held upright or on its side. They carry no words, because the ad's title, text and button come on top.

Nothing of the ad changes until you use what came, and it is still a draft then: you save it, and send it for review like any other. Palbase AI writes for a person signed in to Studio or the terminal, not for a key of your server, and for each person up to 30 texts and 20 pictures an hour. It costs you nothing.

```bash
palbase ads:own:write <id> --note "for people who are too shy to speak"
palbase ads:own:draw <id> tall
```

Each asks whether what came goes into the draft.

## Send it

Palbase looks at every ad before anybody sees it, under the [ad rules](/legal/ads-rules), and opens each of its links. An approved ad starts once it has money. The owners of the organization get an email with the answer, and with the reason when it is no.

```bash
palbase ads:own:send <id>
```

A change to an ad that is on needs a new look too. People keep seeing the approved version until then. Whether an ad is also fit for apps for children is Palbase's to say.

## Pay for it

An ad's page in Studio has its money:

| What you set | What it is |
|---|---|
| Price of a tap | $0.05 to $20. $0.25 unless you say. A higher price is shown more |
| Most in a day | Up to $10,000, and at least the price of one tap. $5 unless you say. The day is in UTC |

**Add money** puts $20 or more on the ad from your organization's card, with an invoice, or $1 or more from what its own apps [earned](https://palbase.studio/docs/ads/live-ads#what-you-earn). Only an owner or admin of the organization can. Where VAT is due on it, Studio shows the VAT and the total before you pay, worked out from your organization's billing address; the whole amount you typed goes on the ad. Money from earnings carries none. The price and the limit can be changed at any time, without a new look.

The ad never spends more than it has, or than its day allows. When its money ends it stops within seconds. A phone that had already loaded it may show it for up to 10 more minutes, and those taps cost nothing. Taps that are not a person's own doing are counted and cost nothing either: the same person's again, one made before the ad could be seen, one in an app of your own.

**Get money back** returns what is left to where it came from. Deleting the ad or its project does the same.

```bash
palbase ads:own:price <id> --tap 0.40 --day 25
palbase ads:own:add-money <id> 50
palbase ads:own:money <id>
palbase ads:own:money-back <id>
```

`ads:own:add-money` charges the card only after a person at the terminal says yes: a script cannot. `ads:own:money` lists every move of the ad's money.

## Follow it

An ad's page shows how often it was shown and tapped, on which platforms and in which countries, over the last 7, 30 or 90 days. The button beside the chart downloads the days as a CSV file. `palbase ads:own:get <id>` prints the same. Each time counts once for you and once for the app that showed it, so both sides read the same number. You do not see the names of those apps.

## What it brought

An ad's page also says what became of the people who came by it, under **Brought so far**:

| | What it is |
|---|---|
| People | How many came by the ad |
| Sign-ups | How many of them opened an account in your app. A guest is not one |
| Buyers | How many bought something through PalPay |
| Paid, Given back | What they paid and what was refunded, in US dollars |

- **Your site.** It needs Palbase Analytics, and the visitor has to allow `ads_measurement`: [web](https://palbase.studio/docs/web/ads#a-site-you-advertise).
- **Android.** The app you advertise needs Palbase Analytics, and the person has to allow `ads_measurement`. Google Play then tells the app which ad brought it: [Android](https://palbase.studio/docs/android/ads#an-app-you-advertise).
- **iPhone.** Apple tells it, for the whole ad and not for a person, some days after the install. It never tells the amounts. This starts once Apple has registered Palbase as an ad network; until then an ad to an App Store page shows only its taps. [iPhone](https://palbase.studio/docs/ios/ads#an-app-you-advertise) says what the app needs.

What a person does counts for the ad that brought them last, for 30 days after they came. Numbers are counted again every hour. What was paid in a currency Palbase has no rate for is counted as a sale, and left out of the sum.

## What to change of it

Your own numbers can say that an ad should change. Its page then has **Suggestions** at the top, each with the numbers behind it and a button that does it:

| It says | When |
|---|---|
| Show it in a country too | People there bring at least 10% of what your project earned in the last 90 days, and the ad does not show there |
| Show it only in some countries | It shows everywhere, and at most five countries bring 80% of what you earn |
| Leave a country out | Enough people came from there in 60 days for a few to have bought, going by the rest, and nobody did |
| Pause it | It has cost $20 or more and nobody it brought bought, while your other ads for the same app or site bring buyers |
| Raise its daily limit | It reached the limit on 4 of the last 7 days or more, and the people it brought paid you more than it spent |

A country goes into the ad's draft, and you send the draft like any other change. Pausing and the limit hold at once. **Not now** puts a suggestion away for 60 days. `palbase ads:own:get <id>` ends with the suggestions too, each with the command that does it.

Suggestions need Palbase Analytics and sales through PalPay. They come from your project's numbers alone, counted by country and never by person. A country with fewer than 5 buyers is never named, and people who did not allow ads to be measured are not counted. While too few people have bought there is nothing to suggest, and the page says nothing.

## Stop it

**Pause** stops an ad: within seconds it is given to nobody, and a phone that had already loaded it may show it for up to 10 more minutes. **Turn on** starts it again without a new look. Deleting an ad deletes its numbers and gives back the money left on it.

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
