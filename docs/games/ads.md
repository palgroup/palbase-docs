> The full documentation index: https://palbase.studio/llms.txt

# Ads in a game

An ad between two rounds, or one that gives a player 50 coins for watching it: `pb.ads` shows both over a Godot game on an iPhone and on Android. Studio says which ad a placement shows, how often and to whom. Palbase alone gives what it pays.

<!-- given: func start_next_round() -> void: pass -->
```gdscript
func _ready() -> void:
	pb.ads.rewarded.connect(func(_placement: String, reward: Dictionary) -> void: $Thanks.show_for(reward.name))
	# Offer it only when there is one.
	$WatchForCoins.visible = await pb.ads.load("coins")

func _on_watch_for_coins_pressed() -> void:
	get_tree().paused = true
	await pb.ads.show("coins")
	get_tree().paused = false
	$Coins.text = str(pb.palpay.monetization.credits.get("coins", 0))

func _on_round_over() -> void:
	await pb.ads.show("round")
	start_next_round()
```

Make the two placements first:

```sh
npx palbase ads:create coins --format rewarded --credit coins --amount 50 --per-day 10
npx palbase ads:create round --format interstitial
```

- **`load(placement)`** gets the ad ready and answers whether there is one. `show` does it by itself when you did not.
- **`show(placement)`** shows it and answers once it is closed: `true` when the player saw it. For an ad that pays, `true` means they watched it to its end and have what it pays.
- **`rewarded`** comes once for each reward. It comes later when the network was lost at the end, in another run of the game too. So thank the player there.

The game goes on under the ad. Pause what must not go on, but not a match: the others play on.

An ad starts without sound, so the player's own music is not stopped. Your game's sound goes on as well: turn it down if you want to.

## When there is none

`false` from `load` or `show` is no failure to tell the player about. `last_error.code` is one of the [reasons](https://palbase.studio/docs/ads/overview#when-there-is-no-ad) of every platform, or:

| Code | What it means |
|---|---|
| `closed` | The player closed an ad that pays before its end. They were asked first |
| `pending` | They watched it, and Palbase has not given it yet. `rewarded` comes when it has |
| `no_phone` | The game runs on a computer or in a browser, where the add-on shows no ads |

A player with a [subscription or another entitlement](https://palbase.studio/docs/ads/overview#subscribers-see-no-ads) sees none. A credit is an account's, so nobody gets one before `pb.auth` has signed them in, as a guest or otherwise. Your backend [hears of every reward](https://palbase.studio/docs/ads/rewards) with `ads.reward.granted`.

## What it does not do

- The add-on has no banners. A placement of that format answers `wrong_format`.
- It shows Palbase's own ads, and none of [other networks](https://palbase.studio/docs/ads/live-ads).

## Set it up

In the Android export preset, turn on **Gradle Build › Use Gradle Build**. An iPhone needs nothing.

Tell the App Store and Google Play in their privacy forms that your game shows ads: advertising data, linked to the player and not used for tracking. The add-on asks for no permission and reads no advertising ID.

Next: [what happens when](https://palbase.studio/docs/games/what-happens-when) a line is cut, an app is closed or a host leaves.
