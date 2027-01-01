> The full documentation index: https://palbase.studio/llms.txt

# Advertise on Instagram and Facebook

Show an ad for your site on Instagram and Facebook. You open no ad account at Meta and learn no console: Palbase takes the words and the picture from your page, you send the ad and pay its budget. Palbase runs it at Meta, and Studio shows what Meta says it did.

> **Note:** Ads on Instagram and Facebook are being opened to one organization after another. Until they are open to yours, Studio says so where you would start one. Write to support to be among the first.

The ad is a post with a picture, among the posts people look at. It opens a page of your site, over `https`. For an ad that opens an app's page in a store, see [Advertise on Google](https://palbase.studio/docs/ads/google).

## Make the ad

In Studio, open **Ads → Advertise → New ad**, choose **Instagram and Facebook**, and give the address of the page. Palbase reads it and writes a first draft, with the page's own picture. An ad you already show in apps that opens a site has **Show it on Instagram and Facebook too**, which starts from its words.

```bash
palbase ads:meta:create https://kora.so/teams
```

| Part | What it is |
|---|---|
| Picture | One, wider than tall: PNG, JPEG or WebP, 600 to 4096 pixels a side, up to 5 MB |
| Titles | 3 to 5, up to 30 characters each |
| Texts | 2 to 4, up to 90 characters each |
| Countries | At least one, up to 50 |
| People like your users | Meta looks for them. See [below](#people-like-your-users) |
| Leave out people who have an account | Meta shows it to people you do not have yet. See [below](#people-like-your-users) |
| Budget | $50 to $10,000 in all, over 3 to 90 days, and at least $2 for each day |

Meta puts one title with one text as it goes, and shows more often what people tap more. Write each so that it makes sense beside any other. The button always says "Learn more". Meta shows the ad to people of 18 and older.

```bash
palbase ads:meta:change <id> --picture team.jpg --countries US,GB --budget 300 --days 14
```

## Have Palbase AI make it

**Write with AI** on the ad's page reads the page it opens and proposes the titles, the texts and a budget. It says only what the page or you said. **Make with AI**, beside the picture, draws two from the page's own icon and pictures. They carry no words, since the title, the text and the button come beside them. The ad stays as it was until you use what was made, and you can ask for changes.

```bash
palbase ads:meta:write <id> --note "For small teams."
palbase ads:meta:draw <id> --note "A team at a table."
```

## People like your users

Two switches go by the people who have an account in your project:

- **Show it to people like your users**: Meta looks for people who are like them. Until it has found them, everybody in the countries sees the ad.
- **Leave out people who have an account**: the budget goes to people you do not have yet.

Both go by some of your users only:

- Only people who allowed you to share their data with ad companies count: those whose latest choice of [`ads_personalization`](https://palbase.studio/docs/web/consent) is yes, with a confirmed email address. Test users are not counted.
- Meta gets a one-way code (SHA-256) of each email address, never the address. Meta matches the codes with its own accounts, so it knows some of these people, not all.
- Meta needs at least 100 people. You can switch either on before that: it holds once there are enough.
- The list is brought up to date each day. A person who takes the permission back or deletes their account is off it within seven days. When no ad of yours goes by the list any more, Palbase has Meta delete it.

Say in your privacy policy that you share a code of the email address with Meta to choose who sees your ads. [Meta's customer list terms](https://www.facebook.com/legal/terms/customaudience) apply.

## Send it and start it

Send the ad for review on its page in Studio. Palbase looks at it first, under the [ad rules](/legal/ads-rules), and the owners of the organization get an email with the answer. Nothing is charged for a review. As you send it you say that it is not political: Palbase shows no political ads on Instagram and Facebook.

An approved ad has **Start on Instagram and Facebook** on its page. Studio shows every part of the price before you pay:

| Part | What it is |
|---|---|
| Budget | All of it goes to Meta |
| Palbase fee | 15% of what Meta takes |
| Meta's charge | What Meta asks on top for ads shown in some countries. Palbase adds nothing to it |

```bash
palbase ads:meta:price <id> --budget 300 --days 14
```

It is paid at once, with an invoice, from your organization's card or from what its own apps [earned](https://palbase.studio/docs/ads/live-ads#what-you-earn). Where VAT is due, it and the total are shown before you pay. Only an owner or admin can.

Then Meta looks at the ad too, usually within a day, and it starts by itself. If Meta refuses it, the ad's page says why: change the ad and send it again, or end it and get the money back.

## Follow, change and end it

The ad's page has what Meta counted, by day and by country over 7, 30 or 90 days, read every hour. The days download as a CSV file. Meta can lower the numbers for a few days, when it takes out taps that were not real, and the money for those goes back on the ad. What Meta took is shown apart from Palbase's fee.

```bash
palbase ads:meta
palbase ads:meta:get <id>
palbase ads:meta:money <id>
```

What people did after the tap is under **Brought so far**, as for [an ad in apps](https://palbase.studio/docs/ads/advertise#what-it-brought), and what your own sales would change of the ad is under [Suggestions](https://palbase.studio/docs/ads/advertise#what-to-change-of-it). Both need Palbase Analytics on your site.

### Meta learns who signs up and who buys

Meta shows an ad to the people likeliest to tap it. Palbase also tells it which taps became a sign-up or a sale, so that it can look for people likelier to do that. There is nothing to turn on. **Learns from** on the ad's page counts what Meta was told in the last 30 days.

- Your site needs `palbase` 0.203.2 or later, with [Palbase Analytics](https://palbase.studio/docs/web/analytics) in it. Sales are those paid through PalPay.
- Meta is told of a visitor only when they [allowed](https://palbase.studio/docs/web/consent) both `ads_measurement` and `ads_personalization` themselves. It asks for more than Google does because Meta may also use what it is told to choose the ads of others. What a site starts with before anybody chose does not count.
- It gets its own number of the tap, that it became a sign-up or a sale, when, what the sale was worth in US dollars, the page your ad opens and the name and version of the person's browser. It gets no name, no address and nothing of what was bought.
- It is told a day after the tap or later, and once: a later purchase or a refund does not change it.

From 50 in one week that Meta itself counted, the ad goes to the people likeliest to buy, or to sign up when the sales are fewer. Meta looks at the ad again as it changes over, and the ad needs at least a week left to run. Before that it goes for the most taps your budget buys. Say in your site's privacy policy that Meta is told this. [Meta's business tools terms](https://www.facebook.com/legal/businesstech) apply.

Editing, adding to the budget, pausing and ending work as for [an ad on Google](https://palbase.studio/docs/ads/google#change-pause-and-end-it). An ad ends on its last day too, or when its budget is spent, and seven days later what Meta did not take goes back where it came from.

In the European Union, people who ask why they see the ad are told that it is for your organization, and that PALLASITE OÜ, the company behind Palbase, paid Meta for it.
