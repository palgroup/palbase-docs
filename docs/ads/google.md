> The full documentation index: https://palbase.studio/llms.txt

# Advertise on Google

Show an ad for your app or your site on Google. You open no Google Ads account and learn no console: write the ad in Studio, send it, and pay its budget. Palbase runs it at Google, and Studio shows what Google says it did.

> **Note:** Ads on Google are being opened to one organization after another. Until they are open to yours, Studio says so where you would start one. Write to support to be among the first.

| | An ad for an app | An ad for a site |
|---|---|---|
| Opens | Its page in the App Store or on Google Play | A page of yours, over `https` |
| Shows | In Google Search, Google Play, YouTube, and other apps and sites | In Google Search |
| Reaches | People Google expects to install it, in the languages you choose | People who search for the words you choose |

## Make the ad

In Studio, open **Ads → Advertise → New ad** and choose **Google**. Paste a link, or choose one of your apps. Palbase reads the page and writes a first draft. An ad you already show in apps has **Show it on Google too**, which starts from its words.

```bash
palbase ads:google:create https://kora.so/teams
palbase ads:google:create --app so.kora
```

One ad opens one page. To advertise an app in both stores, make two.

| Part | What it is |
|---|---|
| Titles | 3 to 5, up to 30 characters each |
| Texts | Up to 90 characters each: 2 to 4 for a site, 2 to 5 for an app |
| Search words | A site's ad: up to 20, each up to 10 words. What people type who should see it |
| Countries | At least one, up to 50 |
| Languages | An app's ad: up to 20, or everyone |
| Budget | $50 to $10,000 in all, over 3 to 90 days, and at least $2 for each day |

Google puts one title with one text as it goes, and shows more often what people tap more. Write each so that it makes sense beside any other.

```bash
palbase ads:google:change <id> \
  --title "Kora for teams" --title "Notes from every meeting" --title "The week, written down" \
  --words "meeting notes app,voice notes" --countries US,GB --budget 300 --days 14
```

`--title` and `--text` are given all together and take the place of the ones there.

## Send it

Send the ad for review on its page in Studio. Palbase looks at it first, under the [ad rules](/legal/ads-rules), and the owners of the organization get an email with the answer. Nothing is charged for a review. As you send it you say that it is not political: Palbase shows no political ads on Google.

## Start it

An approved ad has **Start on Google** on its page. Studio shows every part of the price before you pay:

| Part | What it is |
|---|---|
| Budget | All of it goes to Google |
| Palbase fee | 15% of what Google takes |
| Google's charge | What Google asks on top for ads shown in some countries: 2.25% of what is spent in Türkiye, for one. Palbase adds nothing to it |

```bash
palbase ads:google:price <id> --budget 300 --days 14
```

It is paid at once, with an invoice, from your organization's card or from what its own apps [earned](https://palbase.studio/docs/ads/live-ads#what-you-earn). Only an owner or admin can.

Then Google looks at the ad too, usually within a business day, and it starts by itself. If Google refuses it, the ad's page says which of its rules it met: change the ad and send it again, or end it and get the money back.

## Follow it

The ad's page has what Google counted: how often it was shown, tapped and, for an app, installed, by day and by country, and for a site by search word. The numbers are Google's own, read every hour. Google can lower them for a few days, when it takes out taps that were not real, and the money for those goes back on the ad.

What Google took is shown apart from Palbase's fee, also to the cent in the currency Google takes it, with the number of your account at Google.

```bash
palbase ads:google
palbase ads:google:get <id>
palbase ads:google:money <id>
```

What people did after the tap is under **Brought so far**, as for [an ad in apps](https://palbase.studio/docs/ads/advertise#what-it-brought). It needs Palbase Analytics in what you advertise.

## Change, pause and end it

| What you do | What happens |
|---|---|
| Edit | The new version is reviewed. People see the approved one until then |
| Add to the budget | $20 or more, and more days if you like, paid as the first time |
| Pause | Google stops showing it within minutes. Its last day does not move |
| End | For good. It cannot be started again |

An ad also ends on its last day, or when its budget is spent. Seven days later, when Google's last numbers are in, what Google did not take goes back where it came from, with its share of the fee and of the charge. While an ad runs, its money stays on it: end the ad to get it back.

Google can ask which company is behind an ad. The owners get an email with Google's page, and the date to answer by. When nobody answers, Google stops the ads.

## What a person does, and what a program can

A person signed in to Studio sends an ad for review, pays for it, pauses it and ends it. The terminal, your server and an AI agent can draft an ad, change it, read its price and read its numbers.

```ts
import { createServer } from "palbase/server";

const palbase = createServer({ url: process.env.PALBASE_URL!, secretKey: process.env.PALBASE_SECRET_KEY! });

const { data: ad } = await palbase.ads.createAdCampaign({ body: { channel: "google", link: "https://kora.so/teams" } });
await palbase.ads.changeAdCampaign({ path: { id: ad.id }, body: { countries: ["US", "GB"], budget_micros: 300_000_000, days: 14 } });

const { data } = await palbase.ads.listAdCampaigns();
for (const campaign of data.campaigns) console.log(campaign.content.titles[0], campaign.status, campaign.run?.so_far.shown ?? 0);
```

Google explains what to expect from a company that runs your ads in [its guide to working with third parties](https://support.google.com/adspolicy/answer/16489093).
