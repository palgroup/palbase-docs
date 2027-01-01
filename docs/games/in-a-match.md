> The full documentation index: https://palbase.studio/llms.txt

# Inside a match

Coins to gather, a score over each head, and a winner. This goes on from [your first match](https://palbase.studio/docs/games/first-match), in the same project. After it comes the rest of what a match is made of: shots, sounds, doors, secrets.

## 1. A coin

`coin.tscn` is a thing of the match, so it has a `NetworkObject`. It belongs to nobody:

```ini
; coin.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://coin.gd" id="1"]

[sub_resource type="CircleShape2D" id="circle"]
radius = 12.0

[node name="Coin" type="Area2D"]
script = ExtResource("1")

[node name="Shape" type="CollisionShape2D" parent="."]
shape = SubResource("circle")

[node name="NetworkObject" type="NetworkObject" parent="."]

[connection signal="body_entered" from="." to="." method="_on_body_entered"]
```

```gdscript
# coin.gd
extends Area2D


func _on_body_entered(body: Node2D) -> void:
	if $NetworkObject.is_server and body is Player:
		body.coins += 1
		queue_free()


func _draw() -> void:
	draw_circle(Vector2.ZERO, 12.0, Color.GOLDENROD)
```

A coin is touched on every device, each a little earlier or later than the others. **Only the server copy says who had it**: that is the `is_server`. It takes the coin away with `queue_free`, and with that it is gone for everybody.

## 2. A score

The player gets a field. This takes the place of `player.gd`:

```gdscript
# player.gd
class_name Player
extends NetworkCharacter2D

@export_group("Sync")
@export var coins := 0
@export_group("")


func _tick(input: NetworkInput, _delta: float) -> void:
	velocity = input.get_vector("ui_left", "ui_right", "ui_up", "ui_down") * 300.0
	move_and_slide()
	position = position.clamp(Vector2.ZERO, Vector2(1152, 648))


func _on_coins_changed(_before: int, _now: int) -> void:
	queue_redraw()


func _draw() -> void:
	draw_circle(Vector2.ZERO, 24.0, Color.GOLD if $NetworkObject.is_mine else Color.STEEL_BLUE)
	draw_string(ThemeDB.fallback_font, Vector2(-24, -32), "%s %d" % [$NetworkObject.player.name, coins])
```

**What stands under the heading `Sync` is the same for everybody.** The server copy changes it like any variable, and every device has the new value. If the script has a function called `_on_<field>_changed`, it is called there when that happens.

The players have no names yet: the next page's menu asks for them.

## 3. A winner

The match lays out coins, looks who has enough, and ends. This takes the place of `coins.gd`:

```gdscript
# coins.gd
extends NetworkRoom

const PLAYER := preload("res://player.tscn")
const COIN := preload("res://coin.tscn")
const TO_WIN := 5


func _ready() -> void:
	set_physics_process(is_server)
	if is_server:
		player_ready.connect(_on_player_ready)
		player_left.connect(_on_player_left)
	else:
		closed.connect(_on_closed)


func _physics_process(_delta: float) -> void:
	while $Floor.get_child_count() < 3:
		var coin := COIN.instantiate()
		coin.position = Vector2(randf_range(50, 1100), randf_range(50, 600))
		$Floor.add_child(coin)
	for player in players:
		var character := get_node_or_null(str(player.number))
		if character and character.coins >= TO_WIN:
			end_match({"winner": player.number})
			set_physics_process(false)


func _on_player_ready(player: NetworkPlayer) -> void:
	var character := PLAYER.instantiate()
	character.name = str(player.number)
	character.position = Vector2(300 * player.number, 324)
	give(character, player)
	add_child(character)


func _on_player_left(player: NetworkPlayer) -> void:
	get_node(str(player.number)).queue_free()


# On each device.

func _on_closed(why: String, result: Variant) -> void:
	$Over.show()
	if why == "over":
		$Over.text = "You won!" if result.winner == me.number else "You lost."
	else:
		$Over.text = "The match is gone."


func _on_over_pressed() -> void:
	get_tree().change_scene_to_file("res://menu.tscn")
```

Its scene has a place for the coins, and a button to go back to the menu with. It shows when the match is over, above the players (`z_index`):

```ini
; coins.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://coins.gd" id="1"]

[node name="Coins" type="NetworkRoom"]
script = ExtResource("1")

[node name="Floor" type="Node2D" parent="."]

[node name="Over" type="Button" parent="."]
visible = false
z_index = 1
offset_left = 476.0
offset_top = 300.0
offset_right = 676.0
offset_bottom = 348.0

[connection signal="pressed" from="Over" to="." method="_on_over_pressed"]
```

**`end_match` ends it for everybody**, and what you give it comes to every device in `closed`. Your backend [hears it too](https://palbase.studio/docs/games/overview#reward-a-match).

**The rules look at what is there**, how many coins and who has five, and do not count what happened. That is worth keeping to: when the machine a match runs on fails, another one goes on with it. It has every thing and every field, but no variable of yours.

Press **Play**. Gather five coins in one window: it says that you won, the other that you lost, and both go back to the menu.

## What to make it with

| It is | Make it with |
|---|---|
| Something that lasts: health, a score, an open door | A field under `Sync` |
| Something new in the match: a coin, a monster | `add_child` on the server copy, `queue_free` to take it away |
| Something a player's keys do at once: a step, a shot | `_tick`, and `net.spawn` in it |
| Something seen or heard once: a flash, a bang | `net.effect` in `_tick` |
| Something a player asks for: play this card, open that chest | An `@rpc` function |

A device adds nothing by itself: what it adds, no one else has.

In the samples below, `net` is the object's `NetworkObject`:

```gdscript
extends NetworkCharacter3D

@onready var net: NetworkObject = $NetworkObject
```

## `_tick`

A match moves on in ticks, 30 a second unless its [mode](https://palbase.studio/docs/games/overview#the-ways-to-play) says otherwise. `_tick` runs for what a player was given: on their own device at once, and on the server copy with the same keys. When the two do not agree, the device takes what the server copy says and plays the last ticks again. So:

- **What `_tick` does follows from its `input` and its fields**, and from nothing else. Take the time from `net.now` and dice from `net.rng`: they are the same in both places.
- **Never `await` in it.** To wait, remember a moment: `net.cooldown("dash", 2.0)` is true once every two seconds, and `net.time_in("mode")` says for how long a field has its value.
- **What touches somebody else is for the server copy**: take health from another player behind `if net.is_server:`.
- What nobody was given, a monster for example, has a `_tick` too. It runs on the server copy alone, and its `input` is empty.

```gdscript
class_name Warrior
extends NetworkCharacter3D

@export var arrow: PackedScene

enum Mode { WALK, DASH }

@export_group("Sync")
@export var hp := 100
@export var mode := Mode.WALK
@export_group("")

@onready var net: NetworkObject = $NetworkObject


func _tick(input: NetworkInput, delta: float) -> void:
	var way := input.get_vector("left", "right", "up", "down") * (18.0 if mode == Mode.DASH else 6.0)
	velocity = Vector3(way.x, velocity.y, way.y)
	if not is_on_floor():
		velocity += get_gravity() * delta
	elif input.is_action_just_pressed("jump"):
		velocity.y = 5.0
	move_and_slide()

	if input.is_action_just_pressed("dash") and net.cooldown("dash", 2.0):
		mode = Mode.DASH
	if mode == Mode.DASH and net.time_in("mode") >= 0.3:
		mode = Mode.WALK

	if input.is_action_just_pressed("fire") and net.cooldown("fire", 0.2):
		net.effect(_flash)
		# As the player saw it: the others stand where they stood on their screen.
		var hit := net.raycast(global_position, global_position + input.aim * 50.0)
		if net.is_server and hit and hit.node is Warrior:
			hit.node.hp -= 20
	if input.is_action_just_pressed("bow") and net.cooldown("bow", 1.0):
		net.spawn(arrow).position = position + input.aim


func _flash() -> void:
	$Flash.restart()
```

`input` is asked as Godot's `Input` is, for the actions of your input map. Of Godot's own it knows the seven a character goes by: `ui_accept`, `ui_select`, `ui_cancel`, `ui_left`, `ui_right`, `ui_up` and `ui_down`. All of a game's `_tick`s move by the same `get_vector` or `get_axis`.

`input.aim` is where the player aims, a direction. Their device says it in `_process`, `room.aim = -camera.global_basis.z`, and `_tick` reads it in both places. In a flat game it is `room.aim_2d` and `input.aim_2d`. What is on a touch screen and no action, a steering wheel for example, is an exported number or vector under the heading `Input`: the player's device writes it, and it goes with their keys.

A shot that `net.spawn` makes is there at once on the device of who shot it. [Shots](https://palbase.studio/docs/games/shots) makes one from start to end, with the health it takes and the player who comes back.

### What players stand on

A lift, a floor that moves or a gate is nobody's, so everybody sees it a little later than it is, and whoever stands on it sinks into it a little, or floats above it when the line is bad. Turn on **Predicted** on its `NetworkObject`, and its `_tick` runs on every device too, as early as the player's own:

```gdscript
extends AnimatableBody3D

@export_group("Sync")
@export_custom(PROPERTY_HINT_NONE, "moment") var leaves_at := 0.0
@export_group("")

@onready var net: NetworkObject = $NetworkObject


func _tick(_input: NetworkInput, _delta: float) -> void:
	if leaves_at:
		position.y = 6.0 * clampf((net.now - leaves_at) / 2.0, 0.0, 1.0)


func _on_button_body_entered(body: Node3D) -> void:
	if net.is_server and body is NetworkCharacter3D and not leaves_at:
		leaves_at = net.now + 1.0
```

- **`"moment"` is for a field that holds a time**, something of `net.now`: it is told to the tick. A plain `float` is rounded on its way, and the lift would leave a tick later on some devices than on the server copy.
- **Say it ahead.** In the second before it leaves, every device hears of it.
- **Only what goes its way by its fields and `net.now` can be predicted.** A device does not know what the others press, so leave a monster that hunts them as it is.

## Fields

- **Every kind of value can stand under `Sync`**: numbers, vectors, texts, arrays, dictionaries. No nodes and no resources.
- **`Sync Owner`** goes to the player the object was given to alone: the cards in their hand, their ammunition. **`Sync Team`** goes to their team.
- **Where a thing is needs no field.** The place and the turn of what has a `NetworkObject` are told as they are.
- **Say how fine a number is**, and it costs less: `@export_range(0, 1, 0.01)` goes in steps of a hundredth. A `float` without a range goes in steps of 1/256, and one that holds a time is [a `"moment"`](#what-players-stand-on).

What a player must not even know of, a thief in the dark, is not sent to them. Set `seen_by` in the `_ready` of what the server copy adds:

```gdscript
extends NetworkCharacter3D

@onready var net: NetworkObject = $NetworkObject


func _ready() -> void:
	if net.is_server:
		net.seen_by = func(player: NetworkPlayer) -> bool:
			return player == net.player or in_the_light(player)


func in_the_light(_player: NetworkPlayer) -> bool:
	return $Lamp.visible
```

## Calls

A call is Godot's own `@rpc`. A player's device calls the server copy, which looks first who asks, and whether they may:

```gdscript
extends Node3D

@export_group("Sync")
@export var turn := 1
@export var table: Array[int] = []
@export_group("")

var room := pb.games.room


func _on_card_pressed(card: int) -> void:
	play.rpc_id(1, card)


@rpc("any_peer", "call_local")
func play(card: int) -> void:
	var who := room.sender()
	if not room.is_server or who.number != turn:
		return
	table.append(card)
	turn = turn % room.players.size() + 1
```

- **Write `"call_local"` too.** The server copy may be on the device of a player, who then calls themselves.
- **Never believe what a call says.** Anybody can change their app: check it as above.
- **What has to last is a field.** A call that is made in the moment a connection is cut may not arrive, and nobody is told.

`player.peer` is what `rpc_id` calls one player by.

## Players and the room

The script at the root of the match is the room itself. Any other script takes it once, as it is made, and keeps it: `var room := pb.games.room`. A device that hosts a match has two rooms, its player's and the server copy's, and this way each script has its own.

`room.players` are those who have a place, each with a `number`, a `name`, a `team`, `connected`, and `data`, what everybody knows of them. `room.me` is the player of this device. `room.data` is what everybody knows of the room. The server copy changes both kinds of `data`.

`room.id` says which match it is: the same on every device and on the server copy, and what your backend is told as `room` [when the match is over](https://palbase.studio/docs/games/overview#reward-a-match). Keep it if you need it after the match, for outside a room it is `""`.

Whoever is there already when the scene opens is in `players`. `player_joined` tells of those who come later, and `player_left` of those who go for good. What they leave behind stays theirs until the server copy takes it out: `net.player` is still them. On a device that comes later it is `null`, as a coin's is. So a device shows `players` first, and again with each signal:

```gdscript
extends NetworkRoom


func _ready() -> void:
	player_joined.connect(_show_players.unbind(1))
	player_left.connect(_show_players.unbind(1))
	_show_players()


func _show_players() -> void:
	$Names.text = "\n".join(players.map(func(player: NetworkPlayer) -> String: return player.name))
```

What each player gets, the server copy gives in `player_ready`. That comes for everybody, once in every map, also for those who were there first.

| On the server copy | |
|---|---|
| `room.give(node, player)` | Whose keys move it, from now on. `null`: nobody's |
| `room.data.begun = true` | What your game has to say to everybody, here that the match has begun: `data_changed` comes on every device, and whoever comes later finds it in `room.data` |
| `room.open = false` | Nobody else comes in |
| `room.change_map("res://cave.tscn")` | Everybody goes on in another scene, with the same room and the same `data` |
| `room.add_bot("Rusty", 2)` | A player that your game plays, in team 2 |
| `room.kick(player)`, `room.ban(player)` | Puts them out, until they come back or for good |
| `room.end_match(result)` | Everybody's match is over |

`room.leave()` on a device leaves for good. Closing the scene does the same.

Next: [the menu before the match](https://palbase.studio/docs/games/find-a-match), where players find each other.
