> The full documentation index: https://palbase.studio/llms.txt

# Sell in a game

Gems, a skin that stays, a season pass: `pb.palpay.monetization` sells them for real money, with the App Store on an iPhone and Google Play on Android. The player pays the store. Palbase checks the purchase with the store and writes what the player gets, and only then does the store hear that it is done.

<!-- given: func show_message(_text: String) -> void: pass -->
```gdscript
@onready var shop: Node = pb.palpay.monetization

func _ready() -> void:
	shop.changed.connect(_show_what_they_have)
	shop.purchased.connect(func(id: String) -> void: $Thanks.show_for(id))
	for product in await shop.products():
		if product.can_be_bought:
			$Shop.add(product.id, product.name, product.price)
	_show_what_they_have()

func _show_what_they_have() -> void:
	$Gems.text = str(shop.credits.get("gems", 0))
	$Dragon.visible = "dragon" in shop.entitlements

func _on_buy_pressed(id: String) -> void:
	if not await shop.purchase(id) and shop.last_error.code not in ["cancelled", "pending"]:
		show_message(shop.last_error.message)
```

| Name | What it is |
|---|---|
| `products(placement)` | What your catalog sells, with the prices of this player's own store. `placement` is `"shop"` unless you say otherwise |
| `purchase(id)` | Opens the store's sheet. `true` once the player has what they bought |
| `restore()` | What was bought before with this store account |
| `manage_subscriptions()` | The store's own page of the player's subscriptions |
| `entitlements` | What the player has: `["dragon", "pass"]` |
| `credits` | What they can spend: `{"gems": 500}` |
| `subscriptions` | Those that run, each with `id`, `state`, `renews` and `ends_at` |
| `spend(currency, amount, reference)` | Takes credits. Your catalog says which kinds a device may spend |
| `refresh()` | Reads all of it again, after your own server gave something |

A product is what you make it: gems are a consumable that gives credits, a skin is a non-consumable that gives an entitlement, and one product can [give several things at once](https://palbase.studio/docs/palpay/overview#decide-what-a-product-gives). What an entitlement or a credit does in the game is the game's business. Credits that no device may spend are spent by your backend, and the game [asks it to](https://palbase.studio/docs/games/backend-calls).

Your backend can also give an entitlement that nobody bought: `customers.grant` does it, by [PalPay's own id of the player](https://palbase.studio/docs/palpay/from-billing#change-your-server). The entitlement has to be in the catalog you published: any other is refused with `invalid_request`.

## Set it up

1. Make the catalog in Studio, under **PalPay**, and publish it with a placement named `shop`.
2. Create the same products in [App Store Connect](https://palbase.studio/docs/ios/palpay#create-the-products-in-app-store-connect) and in the [Play Console](https://palbase.studio/docs/android/palpay#create-the-products-in-play-console).
3. In the Android export preset, turn on **Gradle Build › Use Gradle Build**. Google Play's library comes with the add-on, and only that build takes it in.

Nothing is sold for real until you open it: a sandbox tester of Apple's or a license tester of Google's pays nothing. On a computer and in a browser nothing can be bought, so `can_be_bought` is `false` there. The player still has what they bought on their phone.

## A purchase that is cut short

The network is lost after the player paid, the game is closed, a parent approves tomorrow. You write nothing for it: the add-on finishes every purchase at the next start, or while the game runs, and `purchased` says so, once for each purchase and only to the player who made it. So give the reward's fanfare from `purchased`, not from the button.

`purchase` answers `false` with `last_error.code` `pending` meanwhile. It is no failure: say that the purchase is on its way.

| Code | What it means |
|---|---|
| `cancelled` | The player closed the store's sheet. Say nothing |
| `pending` | It waits for a payment, for somebody's approval or for the network. `purchased` comes when it is there |
| `already_subscribed` | The player has a running plan of this product |
| `store_already_owned` | Google Play has not finished with the last one yet, and nothing was sold. Let them try again in a moment |
| `store_other_account` | The purchase belongs to another account of your game |
| `store_offer_used` | The player used this offer before, and gets nothing for this purchase. `last_error.message` says how the money comes back. Google Play cancels the purchase and returns it at once, and a player who was switching plans keeps the old one until the day it was paid to. Apple returns it when the player [asks for it](https://support.apple.com/118223), and renews the subscription until they cancel it with `manage_subscriptions()`: the first period paid in full gives the plan |
| `credits_insufficient` | `spend` asked for more than there is |
| `unreachable` | No network |

## What a player owns, in a match

A device can be changed by whoever holds it, so a match does not believe it. The match's server copy has what each player owns from Palbase:

<!-- given: func give_dragon(_player: NetworkPlayer) -> void: pass -->
<!-- given: func update_look(_player: NetworkPlayer) -> void: pass -->
```gdscript
extends NetworkRoom

func _ready() -> void:
	if is_server:
		player_ready.connect(_on_player_ready)
		entitlements_changed.connect(_on_entitlements_changed)

func _on_player_ready(player: NetworkPlayer) -> void:
	if "dragon" in player.entitlements:
		give_dragon(player)

func _on_entitlements_changed(player: NetworkPlayer) -> void:
	# They bought something during the match, had their money back, or it ended.
	update_look(player)
```

What a player buys during a match, or your backend gives them, is in `player.entitlements` a few seconds later, in the same match, and `entitlements_changed` says so. Whoever enters a match afterwards has it in `player_ready`.

`player.entitlements` is empty on a device. Show the others what the server copy decided, with a synced field or `player.data`.

It holds in matches that Palbase hosts, and on servers of your own. In a mode with `"hosts": "player"` the match runs on a player's device: that player can see what the others own, and can claim to own what they do not. Use it there for looks, not for what decides a ranked match.

On your own machine nobody has bought anything: [start the server yourself](https://palbase.studio/docs/games/test-a-match#start-the-server-yourself) and say what they own.

## A guest who buys

A guest can buy. When they sign in to a new account it is the same player, and nothing changes. When they go on in an account they already had, [everything they paid for comes along](https://palbase.studio/docs/games/sign-in#the-guest-who-is-left).

A store restores a skin and a subscription, never gems: those are the account's. So offer a way to sign in before the first purchase, or a lost phone takes the gems with it.

## What the stores ask of your shop

Read on 30 December 2026 in Apple's [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/#in-app-purchase) and Google Play's [payments](https://support.google.com/googleplay/android-developer/answer/9858738) and [subscriptions](https://support.google.com/googleplay/android-developer/answer/9900533) policies:

- **A restore button.** Apple wants one for everything that can be restored. Call `restore()` from it, and only from it: iOS may ask for the password.
- **Gems that do not run out.** Apple does not let credits that were bought expire. Those of a pack never do; give those of a subscription `"rollover": "all"` in your catalog.
- **The odds of a loot box**, shown before the player buys, in both stores.
- **On the screen of a subscription:** its name, how long a period is, what it gives, and the whole price of a period as the largest price. Say how long a trial lasts and what is paid after it: `product.intro` has both. Apple wants links to your terms of use and your privacy policy in the app too.
- **A way to cancel.** Google wants it easy to find in the app. `manage_subscriptions()` opens the store's page.
- **The store's own payment.** Digital goods of a game are sold with it. Links to a cheaper price elsewhere are allowed in some countries, under programs of each store that you join first.
- **A purchase from elsewhere** may be used on an iPhone when the same thing is for sale in the app there too.

Next: [ads](https://palbase.studio/docs/games/ads), if your game shows any.
