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
| Leave out people who have an account | A site's ad: Google shows it to people you do not have yet. See [below](#leave-out-people-who-have-an-account) |
| Budget | $50 to $10,000 in all, over 3 to 90 days, and at least $2 for each day |

Google puts one title with one text as it goes, and shows more often what people tap more. Write each so that it makes sense beside any other.

```bash
palbase ads:google:change <id> \
  --title "Kora for teams" --title "Notes from every meeting" --title "The week, written down" \
  --words "meeting notes app,voice notes" --countries US,GB --budget 300 --days 14
```

`--title` and `--text` are given all together and take the place of the ones there.

## Have Palbase AI write it

**Write with AI** on the ad's page reads the page it opens and proposes all of it at once:

- the titles and texts, in the page's language, which say only what the page or you said
- for a site, what to show it beside: searches people really make in the ad's countries, with how often they make them
- a budget, with its reason: what a tap on those searches costs, and about how many people a day it brings

Say what the ad should say if you like, take out a search word that does not fit, and ask for changes. The ad stays as it was until you use the proposal, and you can still change every word before you send it. An ad that is paid for gets new words, never a new budget. It is asked by a person signed in to Studio or the terminal, up to 30 times an hour, and costs you nothing.

```bash
palbase ads:google:write <id> --note "for small teams"
```

## Leave out people who have an account

A site's ad can be kept from people who already have an account in your project, so that its budget goes to new ones.

- Only people who allowed you to share their data with ad companies can be left out: those whose latest choice of [`ads_personalization`](https://palbase.studio/docs/web/consent) is yes, with a confirmed email address. Test users are not counted.
- Google gets a one-way code (SHA-256) of each email address, never the address. Google matches the codes with its own accounts, so it knows some of these people, not all.
- Google needs at least 100 people. You can switch it on before that: they are left out once there are enough. A new account at Google may not take a list yet. The ad still runs, and Palbase asks again each day.
- The list is made anew each day while the ad runs. A person who takes the permission back or deletes their account is off it within seven days.

Say in your privacy policy that you share a code of the email address with Google to choose who sees your ads. Google's [customer match policy](https://support.google.com/adspolicy/answer/6299717) applies.

```bash
palbase ads:google:change <id> --leave-out-users yes
```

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

It is paid at once, with an invoice, from your organization's card or from what its own apps [earned](https://palbase.studio/docs/ads/live-ads#what-you-earn). Where VAT is due, it and the total are shown before you pay. Only an owner or admin can.

Then Google looks at the ad too, usually within a business day, and it starts by itself. If Google refuses it, the ad's page says which of its rules it met: change the ad and send it again, or end it and get the money back.

## Follow it

The ad's page has what Google counted: how often it was shown, tapped and, for an app, installed, by day and by country over 7, 30 or 90 days, and for a site by search word. The days download as a CSV file. The numbers are Google's own, read every hour. Google can lower them for a few days, when it takes out taps that were not real, and the money for those goes back on the ad.

What Google took is shown apart from Palbase's fee, also to the cent in the currency Google takes it, with the number of your account at Google.

```bash
palbase ads:google
palbase ads:google:get <id>
palbase ads:google:money <id>
```

What people did after the tap is under **Brought so far**, as for [an ad in apps](https://palbase.studio/docs/ads/advertise#what-it-brought). It needs Palbase Analytics in what you advertise.

### Google learns who signs up and who buys

Google shows a site's ad to the people likeliest to tap it. Palbase also tells it which taps became a sign-up or a sale, so that it can look for people likelier to do that. There is nothing to turn on. **Learns from** on the ad's page counts what Google was told in the last 30 days.

- Your site needs `palbase` 0.203.0 or later, with [Palbase Analytics](https://palbase.studio/docs/web/analytics) in it. Sales are those paid through PalPay.
- Google is told of a visitor only when they [allowed](https://palbase.studio/docs/web/consent) `ads_measurement` themselves. What a site starts with before anybody chose does not count.
- It gets its own number of the tap, that it became a sign-up or a sale, when, and what the sale was worth in US dollars. It gets no name, no address and nothing of what was bought.
- It is told a day after the tap or later.

From 15 a month that Google itself counted, the ad goes to the people likeliest to sign up or buy. Before that it goes for the most taps your budget buys. Say in your site's privacy policy that Google is told this.

When your own sales say that the ad should show in another country, only in some, not in one of them, or not at all, its page has [Suggestions](https://palbase.studio/docs/ads/advertise#what-to-change-of-it) too.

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
