> The full documentation index: https://palbase.studio/llms.txt

# Ad rewards

A rewarded ad is a video people choose to watch to get something: more minutes, a hint, one more export. The placement says what it gives. Palbase counts the time on its own clock, and gives the reward once.

## Credits, given by PalPay

Choose a credit of your [PalPay](https://palbase.studio/docs/palpay/overview) catalog and how much of it an ad gives:

```bash
palbase ads:create extra_minutes --format rewarded --credit voice --amount 5 --per-day 10
```

Palbase adds the credits to the person's balance. Your app and your server write nothing. The credits go to an account, so people who are not signed in do not see this ad: `show` answers `sign_in_required`.

## Something of your app's own

```bash
palbase ads:create one_hint --format rewarded --reward "1 hint" --per-day 3
```

The words are what the person reads in the ad: "1 hint in 6 s". Your app gives it when `rewarded` is true, signed in or not:

```ts
import { createClient } from "palbase/web";

const pb = createClient({ url: "https://<ref>.palbase.studio", publishableKey: "pb_<ref>_c…" });

export async function hintForAnAd(giveHint: () => void) {
  const ad = await pb.ads.show("one_hint");
  if (ad.rewarded) giveHint();
}
```

`rewarded` is said on the person's device, and is true without the network too. Someone who changes the app can make it say anything. Give a reward worth something from your server: it hears of every reward as `ads.reward.granted`, once PalPay added the credits or Palbase saw your app's ad end:

```ts
// src/modules/hints/ad-rewards.ts
import { Injectable, Log, On, type WebhookEvent } from "palbase/backend";
import type { EarnedAdReward } from "palbase/server";

@Injectable()
export class AdRewards {
  @On("ads.reward.granted")
  granted(event: WebhookEvent<EarnedAdReward>): void {
    const reward = event.data;
    if (reward.given_by !== "app") return;
    // The reward's id is the same however often the event arrives: give once for each id.
    Log.info("an ad was watched to the end", { reward: reward.id, placement: reward.placement, user: reward.user_id });
  }
}
```

`user_id` is missing when nobody was signed in; `installation_id` then says which installation watched. A server that is not a `palbase/backend` app takes the same event as [a webhook](https://palbase.studio/docs/server/webhooks), and `isAdsEvent` of `palbase/server` recognizes it.

## Given once

- The ad has to run its whole time, counted from when it came on the screen. Closing it early gives nothing: the person is asked first, and the video waits for the answer.
- One ad gives one reward, however often it is asked for.
- A person gets at most `--per-day` rewards a day from a placement. A day starts at midnight UTC. Credits a person got as a guest count too, once the guest is [linked to their account](https://palbase.studio/docs/palpay/overview#bring-a-guests-purchases-to-their-account).
- One ad at a time. Of two ads run side by side, one gives its reward.
- If the network drops at the end, `rewarded` is still true. The app claims the reward again the next time ads are used, for up to 2 days.

## See what was given

**Ads → Rewards** in Studio lists every reward of the last 90 days, by person. Search by email or by the reward's id. `palbase ads:rewards --user <id>` prints one person's.

| State | What it means |
|---|---|
| `given` | PalPay added the credits, or the reward is your app's and the ad ended |
| `waiting` | PalPay has not answered yet. Palbase keeps trying, and adds the credits once |
| `refused` | The credits cannot be added: the catalog has the credit no longer, the person's account is gone, or they had the day's rewards as a guest before |

Your server reads the same list:

```ts
import { createServer } from "palbase/server";

const palbase = createServer({ url: process.env.PALBASE_URL!, secretKey: process.env.PALBASE_SECRET_KEY! });

export async function adRewardsOf(userId: string) {
  const { data } = await palbase.ads.listAdRewards({ query: { user_id: userId } });
  return data.rewards;
}
```
