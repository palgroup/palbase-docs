> The full documentation index: https://palbase.studio/llms.txt

# Live ads

A new app shows test ads. Turn live ads on, and the same placements show ads that pay: those of other Palbase customers and of other ad networks. You open no ad account, change no code and release no new version. 70% of what they bring is yours.

> **Note:** Earning is being opened to one organization after another. Until it is open to yours, an app with live ads on shows Palbase's own ads alone, which earn nothing. Studio says so under **Ads → Live ads**. Write to support to be among the first.

## Turn them on

Live ads are turned on for one app at a time, in the production environment. In Studio, open **Ads → Live ads**, choose the app and answer three things:

1. **Its page.** Palbase finds an iPhone app in the App Store by its bundle and an Android app in Google Play by its package. For a site it is the site's address. Paste the link when it is not found.
2. **Who it is for.** 13 and older, or children too, as its store page says.
3. **The [publisher terms](/legal/ads-publisher).** Your organization's invoice details are asked once: what the app earns is paid under them.

In the terminal:

```bash
palbase ads:apps
palbase ads:live:on so.kora.app --audience 13+
```

`ads:live:on` shows the terms and asks for your yes. A script gives it with `--agree` and the version it names. An app has to be registered first: [apps](https://palbase.studio/docs/apps/overview).

When the terms change, an app that is on shows only Palbase's own ads until you agree to the new ones, under **Ads → Live ads** or with `palbase ads:live:agree <app>`. It is not looked at again.

Palbase looks at every app before it shows live ads. It keeps showing test ads until then. The owners of the organization get an email with the answer, and with the reason when it is no; you can change what it says and send the app again.

An iPhone or Android app is known by its own key, the one [`palbase apps:sync`](https://palbase.studio/docs/apps/sync) writes into it. Built with the project's key, it goes on showing test ads. A site is known by its address as well, whichever key it was built with.

## Which ad is shown

Palbase chooses among the ads that fit the placement, the platform and the country, and gives the one that brings the most. A customer's ad brings its price for a tap, so what counts is that price and how often people tap the ad. In an iPhone or Android app, other ad networks are asked at the same time what they pay, and the highest price wins; **Ads → Live ads** names them. A person does not get the same ad again and again. An organization's own ads are never shown in its apps, and Palbase's own ads show where no other fits. When there is none either, `show` answers `no_ad` and a banner takes no room: a live app shows no test ads in their place.

- A banner shows an ad's icon and title.
- A full-screen spot shows a picture that fits the way the screen is held, or a video.
- A rewarded spot shows only ads that have a video.

## Leave ads out

**Ads → Ads shown** lists every live ad your apps showed in the last 7 or 30 days: who advertises it, what it opens, how often it was shown and tapped, and what it brought. An ad of another network is named by the site it opens.

- **Block** beside an ad keeps its advertiser out of all your apps, whatever else they advertise. Of another network's ad it blocks the site.
- **Block a site** does the same for a site you name, with its subdomains. No ad that opens it is shown, whoever advertises it.
- **Kinds you do not want** leaves out ads about whole subjects: business, dating, education, entertainment, food, games, health, money, news, religion, shopping, technology and travel. Once you choose one, an ad that does not say what it is about is left out too.

It holds from the next ad on, in every app of the environment, and **Unblock** takes it back. The fewer ads may show, the less a placement can earn.

## What you earn

| The ad | What it brings | What you get |
|---|---|---|
| Another customer's | The price of a tap, for each tap that counts | 70% |
| Another network's | What the network pays for showing it | 70%, once the network has paid |
| Palbase's own | Nothing | Nothing |

Some taps earn nothing: the same person's again, one made before the ad could be seen, one from a test device, and one whose phone or browser did not show it is a real one with your app on it. **Ads → Earnings** shows how many there were, and why. Under **Where it came from** it splits a month by app, placement, country or day, and downloads the split as a CSV file.

- An iPhone app proves itself through App Attest and needs nothing from you.
- An Android app needs its [signing certificate](https://palbase.studio/docs/apps/overview) in **Apps**. Without one its ads show and earn nothing.

A month is counted in UTC and closed on the 5th of the next one. Under your organization's **Ad earnings** an owner or admin chooses where the earnings go: off the Palbase bill, to ads of your own, or to a bank account on the 21st, from $50 on.

A payment to a bank account leaves in euros, at the European Central Bank's rate of that day, and arrives in the currency of the account, less what the bank takes for it. The account is the organization's own, named exactly as the bank knows it. A bank in Switzerland or Liechtenstein also asks for the city and the country the holder is in, and one in Israel for the whole address.

```bash
palbase ads:earnings            # month by month
palbase ads:earnings 2027-01    # one month: its apps, and why some taps did not count
palbase orgs:ads:payout bill    # or ads, or bank
```

## Your site's app-ads.txt

Ad buyers check that whoever sells an app's ads may do so. They read a file named `app-ads.txt` on the site that the app's store page names. Without the lines Palbase gives you there, many networks offer less or nothing. A site or a web app needs no such file.

**Ads → Live ads** shows the lines and whether your site has them. Add them to the file you have: it holds the lines of every service that sells your ads, and each keeps its own. When the site runs on Palbase and has no such file, one click there makes it answer with Palbase's.

```bash
palbase ads:app-ads so.kora.app
palbase hosting:sites:update web --app-ads
```

## Apps for children

An iPhone app or a site that is for children too gets only the ads Palbase marked as fit for children, and none of another network's. An Android app that is for children too keeps its test ads: Google Play lets it show ads of the services on Google's own list alone, and Palbase is not on it yet.

## Your own phone

Do not tap live ads in your own app. Make your phone a **test device** first: it gets test ads in the live app too, and nothing it does is counted. Open the app on it and show an ad, then pick it under **Ads → Settings**, or:

```bash
palbase ads:devices
palbase ads:devices:add <id> --name "My phone"
```

`ads:devices` lists who asked for an ad in the last hour, the newest first, with the id to add.

## Turn them off

**Stop live ads** in Studio, or `palbase ads:live:off <app>`, brings the test ads back. Turning live ads on again needs a new look. To show nothing at all for a while, [pause the ads](https://palbase.studio/docs/ads/overview#pause-ads) instead: the app stays approved.

## What the app's people are told

An ad says it is one. Palbase reads no advertising ID, builds no profile and follows nobody across apps. An advertiser sees how often its ad was shown and tapped by day, platform and country. It sees neither your app's name nor who saw it.

Other ad networks are told the app's name and store page, the size of the spot, the phone's make, model, system version, language and country, and the first part of its internet address. They are not told who the person is or the whole address. An ad of theirs then loads from their own servers, as a web page does, and those see the phone's address.

Say in your privacy policy that the app shows ads. In the App Store's privacy answers and Google Play's Data safety form, count what the networks see as collected for third-party advertising.
