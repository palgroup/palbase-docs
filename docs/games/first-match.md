> The full documentation index: https://palbase.studio/llms.txt

# Your first match

From an empty Godot project to two windows in which two players see each other move. It takes about ten minutes, on your own computer: no account, and nothing goes online.

You need [Godot 4.8](https://godotengine.org/download) or newer, the usual build and not the .NET one, and [Node.js 22](https://nodejs.org) or newer for the `palbase` command.

## 1. Add Palbase to the project

Make a new project in Godot, close it, and run this in its folder:

```sh
npx palbase games:add
```

It puts the add-on in `addons/palbase` and turns it on. From now on every script of the game has `pb`: `pb.games` for playing together, `pb.auth` for who plays, `pb.saves` for what they keep.

## 2. Say how it is played

Save this beside `project.godot`, as `games.json`:

<!-- file: games.json -->
```json
{
  "coins": {
    "scene": "res://coins.tscn",
    "players": { "least": 2, "most": 2 }
  }
}
```

It is one **mode** of the game: a way to play it, with a name, the scene it is played in, and how many players it has.

## 3. A player

Two files make the character that each player moves. The first is its scene, `player.tscn`:

```ini
; player.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://player.gd" id="1"]

[sub_resource type="CircleShape2D" id="circle"]
radius = 24.0

[node name="Player" type="NetworkCharacter2D"]
motion_mode = 1
script = ExtResource("1")

[node name="Shape" type="CollisionShape2D" parent="."]
shape = SubResource("circle")

[node name="NetworkObject" type="NetworkObject" parent="."]
```

You can make the same in the editor: a `NetworkCharacter2D` with a collision shape and a `NetworkObject` under it. **`NetworkObject` is what makes a node the same for everybody.** The second file is its script:

```gdscript
# player.gd
extends NetworkCharacter2D


func _tick(input: NetworkInput, _delta: float) -> void:
	velocity = input.get_vector("ui_left", "ui_right", "ui_up", "ui_down") * 300.0
	move_and_slide()
	position = position.clamp(Vector2.ZERO, Vector2(1152, 648))


func _draw() -> void:
	draw_circle(Vector2.ZERO, 24.0, Color.GOLD if $NetworkObject.is_mine else Color.STEEL_BLUE)
```

It is the script of a `CharacterBody2D`, with one difference: `_tick` stands where `_physics_process` would, and the keys come from its `input`. That is what lets it run twice, at once on the player's own device and again where the match is decided. Nobody waits for the network to move, and nobody can cheat by moving.

`ui_left` and the other three are Godot's own actions: the arrow keys, and a gamepad's stick. For other keys add actions of your own under **Project › Project Settings › Input Map**, and ask for them by their names.

## 4. The match

The scene of the mode has a `NetworkRoom` at its root. `coins.tscn`:

```ini
; coins.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://coins.gd" id="1"]

[node name="Coins" type="NetworkRoom"]
script = ExtResource("1")
```

```gdscript
# coins.gd
extends NetworkRoom

const PLAYER := preload("res://player.tscn")


func _ready() -> void:
	if is_server:
		player_ready.connect(_on_player_ready)
		player_left.connect(_on_player_left)


func _on_player_ready(player: NetworkPlayer) -> void:
	var character := PLAYER.instantiate()
	character.name = str(player.number)
	character.position = Vector2(300 * player.number, 324)
	give(character, player)
	add_child(character)


func _on_player_left(player: NetworkPlayer) -> void:
	get_node(str(player.number)).queue_free()
```

Every match has a **server copy**: your own game once more, without a window. It is where `is_server` is true. What it adds appears on every device, and `give` says whose keys move it.

A `NetworkRoom` is a plain `Node`: it has no place and draws nothing. What is drawn, or asks where the mouse is, goes on a `Node2D` or a `Control` under it.

## 5. The way in

The scene the game starts with, `menu.tscn`, looks for a match:

```ini
; menu.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://menu.gd" id="1"]

[node name="Menu" type="Label"]
text = "Looking for another player…"
script = ExtResource("1")
```

```gdscript
# menu.gd
extends Label


func _ready() -> void:
	await pb.auth.sign_in_quietly()
	if not await pb.games.play("coins"):
		text = pb.games.last_error.message
```

Whoever plays is somebody, so that a lost connection does not cost them their place. `sign_in_quietly` makes a guest of whoever is new, and asks them nothing. `play` waits until enough players are found, and then puts the match's scene in place of the menu. Tell Godot to start here: right-click `menu.tscn` in the FileSystem dock and choose **Set as Main Scene**.

## 6. Two windows

Open the project in Godot. Under **Debug › Customize Run Instances…** turn on **Enable Multiple Instances** and set it to 2. Then press **Play**.

Two windows open, find each other, and show two circles. The golden one is yours: move it with the arrow keys, and watch the blue one do the same in the other window. Each window is a player of its own, with a name and saves of their own, and it is the same two again the next time you press **Play**. The editor started everything a match needs beside them: the part of Palbase that carries it, and the server copy, whose prints and errors stand in the editor's output with the rest.

The same scenes and scripts go [live](https://palbase.studio/docs/games/overview#put-it-live) later.

## When it does not run

| What you see | Why |
|---|---|
| `Identifier "pb" not declared` | The add-on is not on: **Project › Project Settings › Plugins**, Palbase. When it is ticked there already, because its line was written into `project.godot` by hand, take the tick away and set it again |
| `… is no action of the project's input map` | A `_tick` asks for an action that is not there: add it under **Project › Project Settings › Input Map** |
| "Looking for another player…" and nothing more | Only one window runs: see step 6 |
| `give: … has no NetworkObject under it` | The scene you give to a player needs a `NetworkObject` node |

Next: [coins to gather, a score and a winner](https://palbase.studio/docs/games/in-a-match).
