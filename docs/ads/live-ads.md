> The full documentation index: https://palbase.studio/llms.txt

# Live ads

A new app shows test ads. Turn live ads on, and the same placements show the ads of other Palbase customers. You open no ad account, change no code and release no new version.

> **Note:** Live ads earn nothing yet: advertisers do not pay, and nobody is paid. Before that changes you are told how earnings are counted, and you agree to it first.

## Turn them on

Live ads are turned on for one app at a time, in the production environment. In Studio, open **Ads → Live ads**, choose the app and answer three things:

1. **Its page.** Palbase finds an iPhone app in the App Store by its bundle and an Android app in Google Play by its package. For a site it is the site's address. Paste the link when it is not found.
2. **Who it is for.** 13 and older, or children too, as its store page says.
3. **The [publisher terms](/legal/ads-publisher).** Your organization's invoice details are asked once, for the day live ads earn.

In the terminal:

```bash
palbase ads:apps
palbase ads:live:on so.kora.app --audience 13+
```

`ads:live:on` shows the terms and asks for your yes. A script gives it with `--agree` and the version it names. An app has to be registered first: [apps](https://palbase.studio/docs/apps/overview).

Palbase looks at every app before it shows live ads. It keeps showing test ads until then. The owners of the organization get an email with the answer, and with the reason when it is no; you can change what it says and send the app again.

An iPhone or Android app is known by its own key, the one [`palbase apps:sync`](https://palbase.studio/docs/apps/sync) writes into it. Built with the project's key, it goes on showing test ads. A site is known by its address as well, whichever key it was built with.

## Which ad is shown

Palbase chooses among the ads that fit the placement, the platform and the country, and gives the one the person has seen least. A project's own ads are never shown in its own apps. When no ad fits, `show` answers `no_ad` and a banner takes no room: a live app shows no test ads in their place.

- A banner shows an ad's icon and title.
- A full-screen spot shows a picture that fits the way the screen is held, or a video.
- A rewarded spot shows only ads that have a video.

## Apps for children

An iPhone app or a site that is for children too gets only the ads Palbase marked as fit for children. An Android app that is for children too keeps its test ads: Google Play lets it show ads of the services on Google's own list alone, and Palbase is not on it yet.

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

An ad says it is one. Palbase reads no advertising ID, builds no profile and follows nobody across apps. The advertiser sees how often its ad was shown and tapped by day, platform and country. It sees neither your app's name nor who saw it. Say in your privacy policy that the app shows ads.
