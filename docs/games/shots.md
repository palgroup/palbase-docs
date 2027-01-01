> The full documentation index: https://palbase.studio/llms.txt

# Shots

A ball that flies, hits, and hurts. Whoever has no health left lies down for three seconds and comes back. This goes on from [Inside a match](https://palbase.studio/docs/games/in-a-match), in the same project: hold the space bar, and you shoot to where the mouse is.

A shot that is there in the same moment, such as a rifle's, needs none of this: [one `net.raycast`](https://palbase.studio/docs/games/in-a-match#_tick) in the player's `_tick` is all of it.

## 1. The ball

It is a thing of the match, so it has a `NetworkObject`:

```ini
; shot.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://shot.gd" id="1"]

[node name="Shot" type="Node2D"]
script = ExtResource("1")

[node name="NetworkObject" type="NetworkObject" parent="."]
```

```gdscript
# shot.gd
extends Node2D

const SPEED := 600.0
const FIELD := Rect2(0, 0, 1152, 648)

@onready var net: NetworkObject = $NetworkObject


func _tick(_input: NetworkInput, delta: float) -> void:
	var from := position
	position += transform.x * SPEED * delta
	var hit := net.raycast_2d(from, position)
	if net.is_server and hit and hit.node is Player:
		hit.node.is_hit()
	if hit or not FIELD.has_point(position):
		queue_free()


func _draw() -> void:
	draw_circle(Vector2.ZERO, 6.0, Color.TOMATO)
```

It flies the way it is turned. In each tick it looks along the piece it has just flown, so it passes through nobody, however fast it is. It ends at the first thing in its way, or outside of the field.

## 2. Who shoots, and who is hit

This takes the place of `player.gd`:

```gdscript
# player.gd
class_name Player
extends NetworkCharacter2D

const SHOT := preload("res://shot.tscn")

@export_group("Sync")
@export var coins := 0
@export var hp := 100
@export var down := false
@export_group("")

@onready var net: NetworkObject = $NetworkObject


func _process(_delta: float) -> void:
	if net.is_mine:
		net.room.aim_2d = position.direction_to(get_global_mouse_position())


func _tick(input: NetworkInput, _delta: float) -> void:
	if down:
		if net.time_in("down") >= 3.0:
			down = false
			hp = 100
			position = Vector2(net.rng.randf_range(50, 1100), net.rng.randf_range(50, 600))
		return
	velocity = input.get_vector("ui_left", "ui_right", "ui_up", "ui_down") * 300.0
	move_and_slide()
	position = position.clamp(Vector2.ZERO, Vector2(1152, 648))
	if input.is_action_pressed("ui_accept") and net.cooldown("shot", 0.4):
		var shot := net.spawn(SHOT)
		shot.position = position + input.aim_2d * 32.0
		shot.rotation = input.aim_2d.angle()


# On the server copy.
func is_hit() -> void:
	hp = maxi(hp - 25, 0)
	down = hp == 0


func _on_coins_changed(_before: int, _now: int) -> void:
	queue_redraw()


func _on_hp_changed(_before: int, _now: int) -> void:
	queue_redraw()


func _on_down_changed(_before: bool, _now: bool) -> void:
	queue_redraw()


func _draw() -> void:
	var color := Color.GOLD if net.is_mine else Color.STEEL_BLUE
	draw_circle(Vector2.ZERO, 24.0, Color.DIM_GRAY if down else color)
	draw_rect(Rect2(-24, 30, 48.0 * hp / 100, 5), Color.LIME_GREEN)
	draw_string(ThemeDB.fallback_font, Vector2(-24, -32), "%s %d" % [net.player.name, coins])
```

Press **Play**, point at the other player and hold the space bar. Four hits, and they lie down.

## What happens where

- **Where the player aims is said twice.** `_process` on their own device writes it into `room.aim_2d`. It travels with the keys, and `_tick` reads it from `input.aim_2d`, the same in both places. The mouse itself is only on one of the two.
- **`net.spawn` puts the shot under the room**, not under who shot it. So its `position` is one in the match. Give it what it begins with at once, as above.
- **Its `_tick` runs from the next tick on, on two machines**: the device of who shot, where it flies at once, and the server copy. All others are only told where it is. Something else it has to know, how strong it is for example, goes under `Sync`.
- **It hits what its player saw it hit.** In the `_tick` of a shot, `net.raycast_2d` finds the others where they stood on the screen of who shot, as it does in the `_tick` of the player. In a game with depth it is `net.raycast`.
- **Only the server copy takes health.** The shot ends in both places, but `is_hit` is called behind `net.is_server`: a device cannot decide that it hit somebody.
- **`net.player` of a shot is who shot it.** Give them a point for it, or spare their own team: `hit.node.net.player.team != net.player.team`.
- **Whoever is down is only a field.** `_tick` looks at it first, and `net.time_in("down")` says for how long it is so. Nothing waits and no timer runs, so a player comes back on another server copy too.

Next: [the menu before the match](https://palbase.studio/docs/games/find-a-match), where players find each other.
