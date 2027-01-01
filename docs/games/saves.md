> The full documentation index: https://palbase.studio/llms.txt

# Saves

What a player has reached, their settings, their world: `pb.saves` keeps it on the device, at once and without a network, and brings it to the player's other devices as soon as there is one. It works with nobody signed in, and in a game that is never played together.

Saves are open to selected projects for now: write to us to have them opened for yours.

```gdscript
var progress: Dictionary = pb.saves.read("main", { "level": 1, "at": Vector3.ZERO })

func _on_level_done() -> void:
	progress.level += 1
	pb.saves.write("main", progress)
```

`"main"` is a **slot**. A player has up to 20 of them, named as you like: one for each game they began, one for the settings. `read` gives what was last written there, or your second argument when nothing was.

You may write in every frame. The disk is written beside the game, never in its way, and what goes over the network goes some seconds after the last write, or as soon as the player looks at another app. A game that is closed, or a phone whose battery ends in the middle of a write, still has the save from before it.

`await pb.saves.write(...)` answers `true` once the save is on the disk. In a browser it takes up to a second more: a page closed within that second opens with the save before.

While you play on your own computer, nothing takes the saves to another device: each window keeps its own, and the output says so as the game starts. `write` and `read` are the same there. To see two devices with one save, play [in the live project](https://palbase.studio/docs/games/overview#the-app-your-players-have), on two devices that are [signed in to the same account](https://palbase.studio/docs/games/sign-in#offer-a-second-way-in): a guest is another player on each.

## What can be saved

Any value of the game that is not an object: numbers, text, arrays and dictionaries, and Godot's own such as `Vector3`, `Color` or `Array[int]`. Each comes back as what it was. A node, a resource or a `Callable` is refused where you write it, and the error says where in the value it stands.

A save is JSON on its way, so your backend can read it. For a world of many thousand tiles, write bytes: `pb.saves.write("world", var_to_bytes(tiles))` takes less room and less time.

| Limit | |
|---|---|
| One save | 4 MiB of JSON, 3 MB as bytes |
| All of a player's saves | 8 MiB |
| Slots | 20 |
| Older saves | 30 days, the last 10 of a slot; over all slots 200, and 32 MiB |

Pictures and recordings belong in [storage](https://palbase.studio/docs/backend/storage), with their path in the save.

## Whose saves they are

Until somebody signs in, the saves are the device's. Whoever signs in takes them along:

- **The account has nothing in that slot:** the device's save becomes the account's.
- **The account has a save there:** the account's goes on, however new the device's is. Five minutes on a new phone never replace a year of play. The device's save is kept in the slot's [history](#bring-an-older-save-back), or the player is asked which one, when your game asks.

Whoever signs out finds what they played last on their other devices: `await pb.auth.sign_out()` sends it first, and takes three seconds at most for that. Without a network it stays on this device, and goes up when that player signs in here again. Meanwhile it is not shown, and another player who signs in there never sees it.

## Two devices

Somebody plays on the tablet without a network, and on the phone meanwhile. Now there are two saves, and neither was made from the other. (A tablet that was only opened again has nothing to choose from: it takes the phone's save.) By default the newer one goes on and the other is in the history. A game whose saves are worth a question asks:

<!-- given: var progress := {} -->
```gdscript
func _ready() -> void:
	pb.saves.changed.connect(_load)
	pb.saves.must_choose.connect(_ask)

func _load(slot: String) -> void:
	if slot == "main":
		progress = pb.saves.read("main")

func _ask(_slot: String, mine: Variant, theirs: Variant) -> void:
	$Choice.show_both(mine.data, mine.saved_at, theirs.data, theirs.saved_at, theirs.device)
	var picked: Variant = await $Choice.picked # one of the two
	pb.saves.choose(picked)
```

`changed` says that a save came from another device, or that another player is there now: read the slot again. It is not emitted for what this device writes.

What the game writes goes on from what it last read in that slot, or wrote there. When another device's save came since and the game did not read it, there are two saves, as above, and none is written over. So read a slot before you write to it, also when a new game begins there.

Connect `must_choose` in the first scene. A save that goes up before the game listens is not asked about: the newer one goes on, and the other is in the history. Until the player chose, the game goes on with `mine`. The save that was not chosen is in the history. When the two had parted less than an hour before, it keeps [one such save from each hour](#bring-an-older-save-back).

## Bring an older save back

```gdscript
var older: Array = await pb.saves.history("main")
for save in older:
	print(Time.get_datetime_string_from_unix_time(int(save.saved_at)), " ", save.device)

await pb.saves.bring_back(older[0])
```

Older saves are kept for 30 days: each one the player went on without, because another was chosen, the slot was emptied or an older one was brought back, and one from each hour of play. Of what two devices wrote within an hour of each other, one from each hour is kept too. This asks Palbase, so it needs a network.

A slot has 10 older saves at most. Of more than ten, what was replaced, or lost after less than an hour apart, goes first, and then what has been in the history longest. So a week without a network is not pushed out by minutes of play. One case is different: a slot remembers 40 syncs back, and a device that wrote a minute over something older than that counts as long apart. It loses no save of its own, but in a full history it can push out the oldest one.

When a player writes to you that their progress is gone, bring it back for them. In Studio, open the player under **Auth > Users** and press **Show saves**: every slot with its older saves, and what each holds. **Bring this save back** puts it in use again, and what the player had until then is kept with the older ones. The game hears of it as of a save from another device, also when it is open and saves on meanwhile. A tablet that was off for weeks does not put the lost one back over it. Your backend does the same with `POST /saves/users/{user}/history/user/{slot}/{id}/restore`.

## A game that changed

The project setting `palbase/saves/version` is the version of your saves, 1 to begin with. Raise it when the older app could not read what the new one writes. An older app then leaves the newer save alone, and `pb.saves.needs_update` tells it to ask the player to update. What that player writes in the meantime stays on the device, and is brought along by the update.

The newer app is given the older save as it is. `pb.saves.find("main").version` says of which version it is.

## What only your server writes

Gold and trophies are not for the game to write: whoever changes the app would give themselves more. Your backend writes them, with the secret key, and the game reads them:

```sh
curl -s -X PUT "https://<ref>.palbase.studio/saves/users/$USER_ID/server/wallet" \
  -H "apikey: $PALBASE_SECRET_KEY" -H "Content-Type: application/json" \
  -d '{ "id": "5f0c2d6b-1a9e-4f7d-8c3b-2a1908f7e6d5", "version": 1, "data": { "gold": 120 } }'
```

<!-- given: func _show_gold(_slot: String) -> void: pass -->
```gdscript
var wallet: Dictionary = pb.saves.server.read("wallet", { "gold": 0 })
pb.saves.server.changed.connect(_show_gold)
```

- `id` is new for each write. The same write sent again changes nothing, so a retry is safe.
- To add to what is there, read it first and say its id as `based_on`. When somebody else wrote meanwhile, the answer is `409 save_changed` with the save that stands: work out the new sum from that one, and write again.
- The game hears of it the next time it syncs. After a match, or after [a call of your backend](https://palbase.studio/docs/games/backend-calls) that wrote something, `await pb.saves.sync()` asks at once.

What a guest was given belongs to that guest. It stays theirs when they [make an account of it](https://palbase.studio/docs/auth/overview), and does not move when they sign in to another account they already had.

For items, trades or a ranking over all players, use [your own database](https://palbase.studio/docs/backend/database): a save is one player's, and cannot be searched.

## When something is wrong

`write`, `remove`, `choose`, `bring_back` and `sync` give `false`, and `pb.saves.last_error` says why:

| `last_error.code` | What happened |
|---|---|
| `invalid_data` | The value cannot be saved: the message says what in it |
| `invalid_slot` | A slot's name is 1 to 64 letters, digits, dots, dashes and underscores |
| `save_too_large`, `saves_too_large`, `too_many_slots` | Over a limit |
| `update_app` | A newer version of the game wrote what is in the slot |
| `quota_exceeded` | Your project's [storage](https://palbase.studio/docs/backend/storage) is full, so large saves do not go up. They stay on the device, and go up once there is room |
| `disk_full`, `disk_failed` | The device did not take it. After `write` the game goes on with it, and it still goes up. `remove`, `choose` and `bring_back` leave the slot as it is when its save is on this device alone and there is no room to keep it for the history |
| `disk_failed` for a slot that `read` gives nothing for | The device cannot read just now what is in the slot, as an iPhone that was not unlocked since it started. Nothing was written over it: `read` the slot again, or wait for `changed`, before you write. `sync` gives this too for as long as one of the saves cannot be read |
| `unreachable`, `signed_out` | `sync`, `history` and `bring_back` only: no network, or the player who asked is not signed in any more |

`write` does not fail for want of a network. A save that Palbase refuses stays on the device, and the other slots go up without it. It is tried again after 15 minutes, or sooner when the game writes there again or is opened anew. So `sync` gives `true` only when nothing is left here.

Should Palbase's database ever have to come back from a backup, the devices still have what was played since. Each sends its own again the next time the game is open, and nobody is asked to choose. What your server wrote in that time is in no device: write it again. Of some older saves nobody can tell any more how long they were apart. A slot keeps up to 10 of these beside its other 10. They push out none of those, and go after 30 days like the rest.

## What stays of a save that is gone

`pb.saves.remove("main")` empties a slot. What was in it is an older save for 30 days, and then it is gone. Palbase remembers that the slot was emptied, with the ids and the times of the last 40 saves there and nothing of what was in them. Without that, a tablet that was off for a year would fill the slot again. All of it is deleted with the player's account, and with your project. Palbase's own backups have it for about two weeks longer.

## Without the add-on

The same saves are open to every app over HTTP, with the publishable key and the person's token: `POST /saves/sync` tells what the device has and wrote, and answers with what stands in every slot. Every call and field is in the API reference.

Next: [rankings, friends and invites](https://palbase.studio/docs/games/social).
