> The full documentation index: https://palbase.studio/llms.txt

# Sign players in

A game opens at once: nobody types an address before they have played. The Godot add-on signs a new player in by itself, and one call ties their progress to Game Center, Google Play Games, Apple or Google, so that a new phone has it back.

<!-- given: func load_progress(_id: String) -> void: pass -->
<!-- given: func show_message(_text: String) -> void: pass -->
```gdscript
extends Control

func _ready() -> void:
	# Whoever is new here, and whenever they go on in another account.
	pb.auth.signed_in.connect(func(user: Dictionary) -> void: load_progress(user.id))
	if pb.auth.is_signed_in:
		load_progress(pb.auth.user.id)
	# Asks the player nothing.
	if await pb.auth.sign_in_quietly():
		if pb.auth.can_switch_account:
			$SavedGame.popup()
	elif pb.auth.last_error.code != "user_banned":
		# Nobody can say just now whether they have an old game.
		$PlayAsGuest.show()

func _on_play_as_guest_pressed() -> void:
	$PlayAsGuest.visible = not await pb.auth.sign_in_anonymously()

# The dialog says: "You already have a saved game. Continue with it, or stay in this one?"
func _on_saved_game_confirmed() -> void:
	await pb.auth.switch_account()

# "Save my progress", in the settings.
func _on_google_pressed() -> void:
	if await pb.auth.sign_in_with_google():
		show_message("Saved.")
	elif pb.auth.can_switch_account:
		$SavedGame.popup()
	elif pb.auth.last_error.code != "cancelled":
		show_message(pb.auth.last_error.message)
```

`sign_in_quietly` is for the start of the game. A player who is signed in to the phone's game service is in the account that belongs to it, on a new phone too, with all their progress. Whoever uses no such service, or plays on a computer, is a [guest](https://palbase.studio/docs/auth/providers#guests). They stay the same player at every start, [on that device](#how-long-a-guest-stays).

| Call | Where |
|---|---|
| `sign_in_quietly()` | Everywhere: Game Center on iOS, Play Games on Android, otherwise a guest |
| `sign_in_anonymously()` | Everywhere: a guest, without asking the game service |
| `sign_in_with_game_center()` | iOS |
| `sign_in_with_play_games()` | Android |
| `sign_in_with_apple()` | iOS on Apple's own sheet, elsewhere in the browser |
| `sign_in_with_google()` | iOS on Google's page, Android on Google's own sheet, elsewhere in the browser |
| `switch_account()` | Whenever `can_switch_account` is true: the player has another game of theirs |
| `cancel()` | Stops waiting for a player who is in the browser |
| `sign_out()` | Everywhere. A guest is lost by it: nobody can sign in as them again |

Every call answers `true` or `false`. `pb.auth.user` is who plays: `id`, `is_anonymous` and the rest.

## What a sign-in does

`sign_in_with_…` is one call for three cases:

- **Nobody is signed in.** The player is in the account they have, or a new one is made.
- **A guest plays, and the provider is new to Palbase.** The guest becomes an account. The `id` stays, and all that is saved and bought under it.
- **A guest plays, and the provider belongs to another account.** That is a player with an old account who has played a little on a new phone. Nothing happens yet: the call answers `false` and `can_switch_account` is `true`. Ask the player which of the two they want.

### Offer a second way in

Give the settings a button for Google or Apple beside the game service. An account can have more than one way in, and there are two reasons for it:

- **Google asks for it.** A game must not have Play Games as its [primary identity](https://palbase.studio/docs/auth/providers#game-center-and-google-play-games). Offer `sign_in_with_google()`.
- **Players change phones.** Whoever goes from an iPhone to an Android phone leaves Game Center behind.

A game on Apple Arcade cannot use Game Center here: Apple signs another ID of the player for it, and Palbase refuses that. Its players are guests until they sign in with Apple or Google.

## Without a network

Show the menu at once, and let `sign_in_quietly` go on behind it. It takes 20 seconds at the most, whatever does not answer.

- **Whoever has played on this phone** is signed in, with a network or without: their session is on the device.
- **A new player** is nobody yet, and the call answers `false`. No guest is made, because this may be an old player on a new phone: as a guest they would begin a second game. The same holds whenever the game service or Palbase fails. `last_error` says why.

Let that player play alone. [`pb.saves`](https://palbase.studio/docs/games/saves) works for them: it keeps their progress on the device, and it goes up once they are signed in. Call `sign_in_quietly` again when they want to play online, and offer them to play as a guest: `sign_in_anonymously`. That call ends a `sign_in_quietly` that is still under way.

## How long a guest stays

A guest has no way in but the session on their device.

| The device | How long |
|---|---|
| iPhone, iPad, Android phone | For good, also after a year without playing. The session is bound to a key of the phone's: without that key a copy of it opens nothing, and ends nothing. If you set [`refresh_token_ttl_seconds`](https://palbase.studio/docs/auth/overview#sessions-and-tokens), that holds |
| Computer, browser, a phone that can make no such key | 30 days without playing, or your `refresh_token_ttl_seconds` |

A guest from an add-on that did not bind sessions yet stays signed in after the update, and their session stays unbound: on a phone, too, it ends after 30 days without playing. They keep their game once they add another way in.

**On a new phone** the guest goes on where the key comes along: from iPhone to iPhone, set up from the old one directly or with iCloud Keychain. An Android phone's key never leaves it. A game restored there starts with a new player, and the old phone goes on as before. So offer guests [a way to save their progress](#offer-a-second-way-in).

iCloud may bring the key later than the game. The add-on keeps the guest until then:

- **Nobody has played yet:** the guest is signed in at the first start that finds the key.
- **The player has begun again meanwhile,** as a new guest or in an account: they stay who they are, and `can_switch_account` is `true` from that start on. `switch_account` goes on as the guest of before, and goes back again the same way. Neither game is lost. Each has the saves that Palbase keeps for it, and what a guest bought stays with that guest until they go on in an account.

Deleting the game and `sign_out` end a guest's session, and nobody can sign in as them again.

### When you ban a guest

While the [ban](https://palbase.studio/docs/auth/users#banning) stands, the phone signs in neither as that guest nor as a new one, and `last_error` is `user_banned`. Lift it, and the next `sign_in_quietly` or `sign_in_anonymously` on that phone opens the same guest, with all that Palbase keeps for them. The player does nothing for it.

- **It takes the key of the phone.** On a computer, in a browser and on a phone that makes no such key, a ban ends the guest for good: once it is lifted, the next start makes a new one.
- **It takes less than a year.** A guest whose ban stands longer does not come back.
- **It takes a ban that left them the way back.** A guest you banned before Palbase had one does not come back.
- **With your own `refresh_token_ttl_seconds`,** the player has that long to come back, counted from the day you lift the ban.

## The guest who is left

`switch_account` goes on in the player's older account. Then:

- **What the guest bought comes along.** The add-on moves what [PalPay](https://palbase.studio/docs/palpay/overview) keeps for the guest to the account. If the game is closed halfway, it finishes at the next start, and `signed_in` tells you when it is done. A purchase that is still being paid moves too, and is there once it is paid.
- **Everything else stays with the guest**, under the guest's `id`: nothing is merged, and nothing is deleted. Your backend can still read it.
- **Nobody can play as that guest again.** A guest has no way in but the session on the phone, and that has ended. So tell the player which progress they leave.

`switch_account` answers `true` also when the purchases could not come along yet, and `last_error` then says why. The add-on tries again at every start until PalPay has moved them.

Staying takes no call: the guest plays on. The next start of the game finds the older account again, so keep the player's answer if you do not want to ask them every time.

### When the guest's session has ended

If the guest's session ends before their purchases have moved, the add-on cannot ask for them any more: you signed the guest out, or the phone has lost the key. `last_error` is then `guest_is_lost` at every start until they have moved, with the guest's ID in `last_error.answer.guest`. Whatever they bought is still theirs, and the add-on cannot see whether they bought anything. PalPay has no call for support that moves it, so your server does it as the two users, with a [custom token](https://palbase.studio/docs/auth/openid-provider#signing-in-with-your-own-server) for each:

```ts
// server/move-purchases.ts
import { createServer } from "palbase/server";

const url = process.env.PALBASE_URL!;
const palbase = createServer({ url, secretKey: process.env.PALBASE_SECRET_KEY! });

/** Only after you have made sure that both are the same person. */
export async function movePurchases(guest: string, account: string): Promise<void> {
  const { grant } = await postAs(guest, "/palpay/me/guest-claims");
  await postAs(account, "/palpay/me/link-guest", { grant });
}

async function postAs(user: string, path: string, body?: { grant: string }): Promise<{ grant: string }> {
  const ticket = await palbase.auth.adminCreateCustomToken({ body: { user_id: user, expires_in: 60 } });
  const { data: session } = await palbase.auth.exchangeCustomToken({ body: { custom_token: ticket.data.custom_token } });
  if (!("access_token" in session)) throw new Error(`${user} has a second factor: only they can sign in`);
  const answer = await fetch(url + path, {
    method: "POST",
    headers: {
      apikey: process.env.PALBASE_PUBLISHABLE_KEY!,
      authorization: `Bearer ${session.access_token}`,
      "content-type": "application/json",
    },
    body: body && JSON.stringify(body),
  });
  if (!answer.ok) throw new Error(await answer.text());
  return answer.json();
}
```

At the next start the add-on finds the purchases moved: `guest_is_lost` is not said again, and `signed_in` is emitted. If you banned the guest, lift the ban instead: the add-on then moves the purchases by itself at the next start, as long as [the guest can come back](#when-you-ban-a-guest). Do not delete the guest before that start: PalPay names no deleted user, so the add-on could not find out, and a guest deleted before the move has no purchases any more.

## Set it up

1. Turn guests on: `npx palbase auth:settings:set anonymous_sign_ins=true`.
2. In Studio, under **Auth › Providers**, turn on the providers you want, each with a client for every platform of your game. [What each needs](https://palbase.studio/docs/auth/providers#what-each-needs) says what to enter.
3. In Godot, under **Project › Project Settings › Palbase › Auth**, write the clients' application key into **Application**, and their variant into **Variant** if it is not `release`.
4. Set up the export presets:

| | In the export preset | At the provider |
|---|---|---|
| Game Center | iOS: turn on **Entitlements › Game Center** | Game Center turned on for the app in App Store Connect |
| Apple on iOS | iOS: in **Entitlements › Additional**, the lines below | **Sign in with Apple** turned on for the App ID |
| Play Games | Android: turn on **Gradle Build › Use Gradle Build**, and write the game's ID into **Palbase › Play Games ID**. It is the project ID in the Play Console, under **Play Games Services** | An Android credential for each key your builds are signed with, Google Play's own too |
| Google on Android | Android: **Use Gradle Build** | An Android client with the package name and the signing certificate |

```xml
<key>com.apple.developer.applesignin</key>
<array><string>Default</string></array>
```

### In the browser

Where a provider has no sheet of its own, the add-on opens the player's browser. It uses a browser client, and comes back to a **Return URI** you add to that client:

| The game runs | Platform of the client | Return URI |
|---|---|---|
| On a computer | `web` | `http://127.0.0.1:47000/`, or another free port. The game listens there while it waits, and shows the player a page that says to go back |
| On a page | `web` | The page's own address, such as `https://play.example.com/` |
| On Android, with Apple | `android` | Your package name as the scheme, such as `com.example.game://signed-in` |

On a page the browser leaves the game, which begins anew when the player is back. No call answers there: `signed_in` tells you. An Android package name with an underscore cannot be a scheme, so a game with one has no Apple sign-in on Android.

Players on Windows, macOS and Linux sign in in the browser too: the add-on has no Game Center on a Mac.

### Many new players behind one address

A phone carrier puts thousands of phones behind one address, and an address opens [300 guests an hour](https://palbase.studio/docs/auth/providers#guests-behind-one-address). A phone goes past that once it proves that it runs your app, and the add-on does so by itself where the project uses [App Attest](https://palbase.studio/docs/auth/overview#app-attest):

1. Register the app: `npx palbase apps:env:set`.
2. Turn it on: `npx palbase auth:settings:set app_attest_mode=monitor`.
3. For iOS, put this into **Entitlements › Additional** too. A build from the App Store or TestFlight uses Apple's production service whatever the value says.

```xml
<key>com.apple.developer.devicecheck.appattest-environment</key>
<string>development</string>
```

## When it does not work

`pb.auth.last_error` has a `code` for your game and a `message` for you:

| Code | What it means |
|---|---|
| `cancelled` | The player closed the sheet or the browser. Say nothing |
| `turned_off` | iOS does not ask this player about Game Center any more. They turn it on in the phone's Settings, under Game Center |
| `unreachable` | No network, or the provider does not answer. A new player [plays alone](#without-a-network) |
| `rate_limited`, `maintenance` | Palbase has no time just now. Ask again later, as [without a network](#without-a-network) |
| `disk_failed` | The phone cannot read just now who plays on it, for example because nobody has unlocked it since it was started. It signs nobody in in their place. Ask again later |
| `invalid_identity_token` | Palbase does not take Apple's or Google's word for this player. Try again once. If it stays, look at the bundle ID of the client in Studio |
| `user_banned` | You banned this player. [A banned guest](#when-you-ban-a-guest) is no new guest on the same phone until they delete the game |
| `auth_client_not_configured` | Something of the setup is missing. The message says what |
| `identity_already_linked` | The provider belongs to another account. For a guest, `can_switch_account` is `true` |
| `reauthentication_required` | The player signed in too long ago for a new way in to be added. Have them sign in again, then add it |
| `mfa_required` | The account asks for a second factor, and the add-on has no screen for one |
| `guest_is_lost` | A guest was left, and [their session ended](#when-the-guests-session-has-ended) before what they bought came along |
| `rate_limit_exceeded` | Many new players came from this address in a short time. Ask again later. A phone gets past the limit for guests with [App Attest](#many-new-players-behind-one-address) |

Next: [what a player keeps](https://palbase.studio/docs/games/saves), on this device and the next.
