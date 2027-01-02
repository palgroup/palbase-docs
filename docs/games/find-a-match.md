> The full documentation index: https://palbase.studio/llms.txt

# Find a match

A menu with a name, a **Play** button and a way to call it off, and what decides who plays with whom. This goes on from [Inside a match](https://palbase.studio/docs/games/in-a-match), in the same project.

## 1. How long to look

This takes the place of `games.json`. Up to four play now, and nobody waits for the fourth for ever:

<!-- file: games.json -->
```json
{
  "coins": {
    "scene": "res://coins.tscn",
    "players": { "least": 2, "most": 4 },
    "search": { "seconds": 5, "then": "start" }
  }
}
```

A match begins at once when it is full. After five seconds it begins with those there, if they are at least two. Is there only one, the search ends without a match.

## 2. The menu

```ini
; menu.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://menu.gd" id="1"]

[node name="Menu" type="VBoxContainer"]
offset_left = 426.0
offset_top = 200.0
offset_right = 726.0
script = ExtResource("1")

[node name="PlayerName" type="LineEdit" parent="."]
placeholder_text = "Your name"

[node name="Play" type="Button" parent="."]
disabled = true
text = "Play"

[node name="Cancel" type="Button" parent="."]
visible = false
text = "Cancel"

[node name="Status" type="Label" parent="."]

[connection signal="pressed" from="Play" to="." method="_on_play_pressed"]
[connection signal="pressed" from="Cancel" to="." method="_on_cancel_pressed"]
```

```gdscript
# menu.gd
extends VBoxContainer


func _ready() -> void:
	$Play.disabled = not await pb.auth.sign_in_quietly()
	if $Play.disabled:
		$Status.text = pb.auth.last_error.message


func _on_play_pressed() -> void:
	is_looking(true)
	if await pb.games.play("coins", {"player": {"name": $PlayerName.text}}):
		return
	is_looking(false)
	match pb.games.last_error.code:
		"cancelled": $Status.text = ""
		"nobody_found": $Status.text = "Nobody else is here right now."
		_: $Status.text = pb.games.last_error.message


func _on_cancel_pressed() -> void:
	pb.games.cancel()


func is_looking(yes: bool) -> void:
	$Play.visible = not yes
	$Cancel.visible = yes
	$Status.text = "Looking for others…" if yes else ""
```

`play` answers with the room once the match is on the screen, and with `null` when there is none. Then `pb.games.last_error` says why: its `code` is for your game, its `message` for you. **Every call of the add-on answers like this.**

`player` is what the others see of this one: a `name`, and in `data` whatever your game needs, such as the look of their character. The match has it as `player.name` and `player.data`.

Press **Play** in the editor, then **Play** in both windows. After five seconds the match begins, with a name over each head.

## Who plays with whom

Whoever waited longest is served first. They meet players

- **of the same mode**, with [the same version of the game](https://palbase.studio/docs/games/overview#an-app-that-was-not-updated-yet);
- **near by.** The add-on measures how far each of our regions is. A player waits for the nearest first, and takes one that is farther the longer they wait;
- **as good as they are**, if you want that.

For the last, give the search a number, and tell the mode how far apart two may be:

```gdscript
func _on_ranked_pressed() -> void:
	var trophies: int = pb.saves.read("main", {}).get("trophies", 0)
	await pb.games.play("ranked", {"rating": trophies})
```

```json
"search": { "range": 100, "widen": 10, "seconds": 60, "then": "give_up" }
```

Two players up to 100 apart meet at once, and for each second they wait it may be 10 more. The number comes from the player's device, so somebody who changes their app can choose easy opponents. Give nothing away for it that you would regret.

**`play` begins a new match with those who are looking.** It does not fill up one that is being played, and a list of rooms does not show the matches it made: whoever comes later needs the `code` of the room. For a match that anybody may drop into at any time, let players make rooms with `create_room` and show [a list of the open ones](https://palbase.studio/docs/games/play-with-friends#a-list-of-open-rooms). `join` goes into a room while its match is being played, as long as there is a place.

## Server-verified ratings

Use `search.ratings` to score each player from their active PalPay entitlements. The game backend grants levels or divisions. A player can choose a class in `player.data`, but cannot set its score.

```json
{
  "search": {
    "range": 1,
    "seconds": 20,
    "then": "give_up",
    "ratings": {
      "field": "class",
      "choices": {
        "scout": { "base": 1, "grants": { "scout_silver": 2, "scout_gold": 3 } },
        "healer": { "grants": { "healer_silver": 2 } }
      }
    }
  }
}
```

The server uses the highest eligible score for the chosen class and the strongest member's score for the party. A base score makes the class available to everyone. To use one table for all players, omit `field` and give the only choice the empty name `""`. Omit `ratings` to accept a device rating.

An unknown selection or a missing grant without a base returns `rating_unavailable`. When the server cannot verify entitlements, the whole search fails with `ratings_unavailable`. Retry after verification recovers. Changing a table ends pending searches for that version and mode. Matches in progress continue. For local tests, use the same mode file with the entitlements passed to `games-dev --owns`.

## Pick a scene for each new room

Ship the scenes in the app and its server copy. In `games.json`, give the mode a list of choices under `config`. Create a string in Remote Config with the key `arena.release` and set its default to `classic` before deploying this mode.

```json
{
  "coins": {
    "scene": "res://coins.tscn",
    "players": { "least": 2, "most": 4 },
    "config": {
      "key": "arena.release",
      "scenes": {
        "classic": "res://coins.tscn",
        "spring": "res://coins_spring.tscn"
      }
    }
  }
}
```

Change the default to `spring` to open the new scene in subsequent matches. Direct edits take effect immediately when publishing is off. With publishing on, publish the draft first. The game server reads the live default once for a room or batch of matches. Conditions, experiments, personal overrides and player data have no effect on this choice.

Players joining late or reconnecting get the original scene. Replays open the scene recorded at the start. Keep released scene paths and their resources available and unchanged in every compatible build. Use a new game version if older builds lack a scene.

The list accepts 1 to 16 choices named like modes. A missing key, unavailable service, wrong value type or unknown choice stops room creation with `config_unavailable`. Searches can reach their time limit while the configuration is unavailable. Modes without `config` continue to open their usual scene without a lookup.

The project's `games.match.ended` event and match history include a top-level `config` with `key`, `version`, `choice` and `scene`. The version identifies the selected definition. Keep using the match host and matchmaking information when deciding which results earn rewards.

For a local match, save `{"sync_version":"1","values":{"arena.release":"classic"}}` in `.godot/games-dev/flags.json`. Change the value before the next room to test both scenes.

## Teams

`"teams": 2` shares the places out: `player.team` is 1 or 2, and 0 in a mode without teams. A [party](https://palbase.studio/docs/games/play-with-friends#a-party) is never split: it plays in one team.

## Bots for those who are missing

With `"least": 1` and `"then": "start"` nobody is turned away. The match fills up with players of its own:

```gdscript
extends NetworkRoom

var bots := []


func _ready() -> void:
	if is_server:
		bots = players.filter(func(player: NetworkPlayer) -> bool: return player.is_bot)
		player_joined.connect(_make_room)
		get_tree().create_timer(3.0).timeout.connect(_fill_up)


func _fill_up() -> void:
	while players.size() < max_players:
		bots.append(add_bot(["Rusty", "Bolt", "Gizmo"].pick_random()))


func _make_room(player: NetworkPlayer) -> void:
	if bots and not player.is_bot and players.size() > max_players:
		kick(bots.pop_back())


func _on_think_timeout() -> void:
	for bot in bots:
		bot.action_release("ui_left" if randf() < 0.5 else "ui_right")
		bot.action_press(["ui_left", "ui_right"].pick_random())
```

A bot is a player like any other: `player_ready` comes for it, and its character runs the same `_tick`. Your script presses its keys. A bot takes no place, so somebody who comes later, with the room's code, still gets in, and `_make_room` takes a bot out for them.

**Keep a list of the bots, as `bots` here.** One that you `kick` stays in `players` for a moment, until its `player_left`. Whoever looks for a bot there may kick the same one twice, and a loop that kicks until `players` is short enough never ends.

## Show what goes on

`pb.games.search_changed` tells of every search, also one that the leader of a party began: `searching`, then `found`, `given_up`, `cancelled` or `failed`.

| `last_error.code` | What it means |
|---|---|
| `cancelled` | `cancel()` was called |
| `nobody_found` | The time of the search is over |
| `busy` | This player is in a match already, or on their way into one |
| `mode_not_found` | `games.json` has no such mode, or it was not [deployed](https://palbase.studio/docs/games/overview#put-it-live) for this version of the game |
| `no_build` | Palbase hosts this mode, and nothing was deployed that plays it |
| `unreachable` | No network |
| `other_protocol` | The app is too old for our servers, or a few minutes too new: [what to do](https://palbase.studio/docs/games/what-happens-when#a-new-version-of-the-game-is-out) |

Next: [playing with friends](https://palbase.studio/docs/games/play-with-friends).
