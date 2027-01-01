> The full documentation index: https://palbase.studio/llms.txt

# What happens when

A line is cut, an app is closed, the player who hosts goes home, a new version is out. The add-on and our servers handle all of it. This page says what the players see, and the few lines you write for it.

## The connection is lost

The device notices it and comes back by itself, over another network too. Meanwhile:

| How long | On their own screen | For the others |
|---|---|---|
| The first moments | Their character goes on, for 120 ticks: four seconds at 30 a second. Then everything stands still | Their character stands still |
| After 5 seconds | | `player_lost`, and `player.connected` is false |
| They are back in time | The match as it is now | `player_returned` |
| After `hold`, 30 seconds unless the [mode](https://palbase.studio/docs/games/overview#the-ways-to-play) says otherwise | `closed`, with `unknown` | `player_left`. The place is free |

Whoever is back before the five seconds are over was never missed. Tell the player what goes on:

```gdscript
extends NetworkRoom


func _process(_delta: float) -> void:
	$Reconnecting.visible = not is_server and silent > 1.0
	$Reconnecting.text = "Reconnecting… %d" % max(0, hold - silent)
```

`silent` is for how many seconds nothing was heard of the match.

## The app is closed

The player's place is kept for as long as after a lost connection. When the game starts again, the menu asks whether there is a match to go back to:

```gdscript
func _ready() -> void:
	if not pb.games.last_room or await pb.games.rejoin():
		return
	if pb.games.last_error.code == "room_ended":
		print("It is over: ", pb.games.last_error.answer.result)
```

The match opens as after `play`. When it ended without them, they hear what came of it.

The same happens in the editor. Press stop and **Play** again within that time, and you are back in the match from before, whose server copy still runs the scripts from before your change. While you change scripts, leave the call of `rejoin` out: `play` alone begins a new match each time, with the scripts as they are now.

An app in the background is stopped by the phone after some seconds. To the match that is a lost connection, and the player is back when they look at the game again.

## The player who hosts leaves

In a mode with `"hosts": "player"`, the match goes on on the device of another player, the one with the shortest way to our server. It does so when the host leaves, closes the app, looks at another app, or loses the connection.

Your scene is opened there and its `_ready` runs. Only then everything that was in the match is put back, with every field. So **count nothing in `_ready`**, for nothing is there yet: `_physics_process` finds all of it. And **variables that are no field begin anew**: give a field to what must not be lost, and let [the rules look at what is there](https://palbase.studio/docs/games/in-a-match#3-a-winner). `player_ready` does not come again for those who are there already.

When nobody can go on with it for 30 seconds, `closed` says `lost`.

## The server copy fails

Your game stops with an error of the engine's, or needs more memory than it has. In a mode that Palbase hosts, another copy starts and goes on from where the match was, as above. The players see it stand still meanwhile. `npx palbase games:logs` prints what the copy said last.

An error in a script does not end a match. Godot prints it, and the function it happened in returns.

## One of our servers stops

The players and the server copy meet again at the next one, and the match goes on. In our measurements it stood still for less than two seconds.

If the server copy is lost at the same time, nobody knows how the match stood. It begins from its beginning, with the same players: their device opens the scene again, and `pb.games.room_opened` says so.

## The match ends without them

`end_match` waits up to a second for whoever is a little behind, so that everybody sees the last goal. Whoever is away hears the result when they are back.

## Why a match closed

`closed(why, result)` comes once on every device, whatever the reason:

| `why` | What it means |
|---|---|
| `over` | The match ended, and `result` is what came of it |
| `left` | The player left |
| `removed` | The server copy put them out |
| `replaced` | The same player came in on another device |
| `unknown` | They were away for longer than their place is kept |
| `lost` | Nobody could go on with the match |
| `unreachable` | No connection for as long as the place is kept. `rejoin` may still bring them back |
| `no_scene` | The match went on in a scene that this build does not have |
| `other_protocol` | The app is older or newer than our servers: see below |

## A new version of the game is out

Matches that are being played end with the build they began with. Who meets whom afterwards, and how an older app goes on, is [your choice](https://palbase.studio/docs/games/overview#an-app-that-was-not-updated-yet).

The add-on has a version of its own. Our servers play with older ones too, each until a day that is set long before. The Godot editor tells you that day once it is, and so do an export and `games:deploy`. After it, an app with that add-on gets into no match, and its player has to update the game:

```gdscript
func _on_play_pressed() -> void:
	if not await pb.games.play("coins") and pb.games.last_error.code == "other_protocol":
		$PleaseUpdate.show()
```

## The player has no network at all

`play` answers `null`, with `unreachable`. What works without one: [signing in](https://palbase.studio/docs/games/sign-in#without-a-network) and [saves](https://palbase.studio/docs/games/saves).

Next: [your own game on a bad line](https://palbase.studio/docs/games/test-a-match).
