> The full documentation index: https://palbase.studio/llms.txt

# Play with friends

One player makes a room and reads out its code, the others type it in, and the match begins when everybody is there. This goes on from [Find a match](https://palbase.studio/docs/games/find-a-match), in the same project.

## 1. A mode for friends

A second mode in `games.json`, whose matches run on the device of whoever makes the room:

<!-- file: games.json -->
```json
{
  "coins": {
    "scene": "res://coins.tscn",
    "players": { "least": 2, "most": 4 },
    "search": { "seconds": 5, "then": "start" }
  },
  "friends": {
    "scene": "res://friends.tscn",
    "players": { "least": 1, "most": 8 },
    "hosts": "player"
  }
}
```

## 2. The room they meet in

It shows the code and who is there. Whoever has been there longest starts the match:

```ini
; friends.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://friends.gd" id="1"]

[node name="Friends" type="NetworkRoom"]
script = ExtResource("1")

[node name="Box" type="VBoxContainer" parent="."]
offset_left = 426.0
offset_top = 200.0
offset_right = 726.0

[node name="Code" type="Label" parent="Box"]

[node name="Players" type="Label" parent="Box"]

[node name="Start" type="Button" parent="Box"]
text = "Start"

[node name="Leave" type="Button" parent="Box"]
text = "Leave"

[connection signal="pressed" from="Box/Start" to="." method="_on_start_pressed"]
[connection signal="pressed" from="Box/Leave" to="." method="_on_leave_pressed"]
```

```gdscript
# friends.gd
extends NetworkRoom


func _process(_delta: float) -> void:
	if is_server:
		return
	$Box/Code.text = "The code is " + code
	$Box/Players.text = "\n".join(players.map(func(player: NetworkPlayer) -> String: return player.name))
	$Box/Start.visible = me == players[0]


func _on_start_pressed() -> void:
	start.rpc_id(1)


func _on_leave_pressed() -> void:
	get_tree().change_scene_to_file("res://menu.tscn")


@rpc("any_peer", "call_local")
func start() -> void:
	if is_server and sender() == players[0]:
		open = false
		change_map("res://coins.tscn")
```

`change_map` takes everybody on into the match you already have. The room stays the same, and with `open = false` nobody else comes in.

## 3. The way in

The menu gets a button that makes a room, a field for a code, and one to join:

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

[node name="NewRoom" type="Button" parent="."]
disabled = true
text = "Play with friends"

[node name="Code" type="LineEdit" parent="."]
placeholder_text = "A friend's code"

[node name="Join" type="Button" parent="."]
disabled = true
text = "Join"

[node name="Cancel" type="Button" parent="."]
visible = false
text = "Cancel"

[node name="Status" type="Label" parent="."]

[connection signal="pressed" from="Play" to="." method="_on_play_pressed"]
[connection signal="pressed" from="NewRoom" to="." method="_on_new_room_pressed"]
[connection signal="pressed" from="Join" to="." method="_on_join_pressed"]
[connection signal="pressed" from="Cancel" to="." method="_on_cancel_pressed"]
```

```gdscript
# menu.gd
extends VBoxContainer


func _ready() -> void:
	if await pb.auth.sign_in_quietly():
		for button: Button in [$Play, $NewRoom, $Join]:
			button.disabled = false
	else:
		$Status.text = pb.auth.last_error.message


func _on_play_pressed() -> void:
	is_looking(true)
	show_why_not(await pb.games.play("coins", {"player": who_i_am()}))
	is_looking(false)


func _on_cancel_pressed() -> void:
	pb.games.cancel()


func _on_new_room_pressed() -> void:
	show_why_not(await pb.games.create_room("friends", {"private": true, "player": who_i_am()}))


func _on_join_pressed() -> void:
	show_why_not(await pb.games.join($Code.text, {"player": who_i_am()}))


func who_i_am() -> Dictionary:
	return {"name": $PlayerName.text}


func is_looking(yes: bool) -> void:
	$Play.visible = not yes
	$Cancel.visible = yes


func show_why_not(room: NetworkRoom) -> void:
	if not room:
		$Status.text = pb.games.last_error.message
```

Press **Play** in the editor. One window makes a room, the other types its code. Small letters, spaces and dashes do no harm in a code, and it has no letter that is taken for another.

## Whose device it runs on

With `"hosts": "player"` there is no server of yours or ours that plays the match: a phone does. The others still reach it through Palbase, so nobody has to open a port, and nobody sees another's address.

- **When that player leaves, the match goes on** on the device of another one, from where it was. It has every object with its fields, but no other variable. That is why [the rules look at what is there](https://palbase.studio/docs/games/in-a-match#3-a-winner).
- **That device decides.** Whoever changes the app on it decides what they like. Give nothing of worth for such a match.
- **It sends the match to everybody**, so its connection matters most: [what it needs](https://palbase.studio/docs/games/limits#the-network).

Leave `hosts` out, and we run the match. The scenes and scripts stay as they are.

## A list of open rooms

A room that was made without `private` can be found by everybody. `data` says what kind it is:

```gdscript
func _on_open_a_room_pressed() -> void:
	await pb.games.create_room("friends", {"data": {"map": "desert"}})


func _show_rooms() -> void:
	for found in await pb.games.list_rooms("friends"):
		var button := Button.new()
		button.text = "%s, %d of %d" % [found.data.map, found.players, found.most]
		button.pressed.connect(func() -> void: pb.games.join(found.room))
		$Rooms.add_child(button)
```

## A party

Friends who want to play against strangers, in one team, make a party. It has a code like a room, and it stays together from one match to the next:

```gdscript
func _ready() -> void:
	pb.games.party.changed.connect(_show_party)


func _on_new_party_pressed() -> void:
	if await pb.games.party.create({"name": "Ada"}):
		$PartyCode.text = pb.games.party.code


func _on_join_party_pressed() -> void:
	if not await pb.games.party.join($Code.text, {"name": "Ben"}):
		$Status.text = pb.games.party.last_error.message


func _show_party() -> void:
	$Members.text = "\n".join(pb.games.party.members.map(func(member: Dictionary) -> String: return member.name))
	$Play.visible = pb.games.party.is_leader or not pb.games.party.id
```

The leader calls `play` as before, for all of them. The game of each of the others goes into the match by itself, whatever scene they are in. `party.leave()` leaves it, and `party.left` says that this player is out.

Friends that the game remembers, and calls that reach them when the game is closed, are [Rankings, friends, invites](https://palbase.studio/docs/games/social#call-a-friend-into-the-game).

| `last_error.code` | What it means |
|---|---|
| `room_not_found`, `party_not_found` | Nobody has this code |
| `room_full`, `party_full` | Every place is taken |
| `room_closed` | The match has begun without them |
| `room_ended` | The match is over |
| `banned` | They were put out for good |
| `other_version` | Their app is older or newer than the one the match is played with |
| `not_the_leader` | Only the party's leader looks for a match |
| `party_too_large` | The party has more players than a team of this mode |

Next: [who the player is](https://palbase.studio/docs/games/sign-in), so that they are the same one tomorrow, on this phone and the next.
