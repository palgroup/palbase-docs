> The full documentation index: https://palbase.studio/llms.txt

# Players talk to each other

A match has a voice, `voice` of its room, and so has a party, `pb.games.party.voice`. Both are off until your game turns them on. Whoever is in a match and in a party can have both: there is one microphone, and nobody is heard twice.

Say first why the game wants the microphone, in **Project Settings › Palbase › Games › Microphone**. An iPhone and a Mac show it when they ask the player. A game that says nothing there has no microphone, and its players only listen.

## In a match

```gdscript
extends NetworkRoom

func _ready() -> void:
	if is_server:
		return
	voice.on = true
	# The action of the button they hold to talk, from Project Settings > Input Map.
	voice.push_to_talk = "talk"
	voice.microphone_refused.connect(func(why: String) -> void: print("Nobody hears you: ", why))

func _process(_delta: float) -> void:
	for player in players:
		if player.speaking:
			print(player.name, " speaks, this loud from 0 to 1: ", player.voice_level)
```

Players hear their team, and everybody in a mode without teams. The player is asked for the microphone when they first speak and somebody else is there, not before.

The microphone is open only while somebody could hear them. It is let go two seconds after they let the button go, so a quick answer loses no word. When voices are turned off, the player leaves, the match ends, or nobody else is there who may hear them, it is let go at once, and other apps have their sound back.

`microphone_refused` says why nobody hears them:

| Reason | What it means |
|---|---|
| `denied` | They did not let the game have the microphone. The system's settings are where they change that |
| `no_microphone` | There is none, or it has given no sound for three seconds, which a wireless headset may need to begin. They are heard as soon as it does, and one they plug in later is taken by itself |
| `silent` | It gives not the slightest noise: it is switched off, or the system keeps it from the game |
| `no_reason` | The project does not say why it wants one |

### A button, or an open microphone

`push_to_talk` is the name of an input action, and the voice looks after its button by itself. The player is heard while they hold it, also into the next scene. When the game is paused or loses the focus, they are not heard any more until they press it again, so no microphone stays open that its player does not know of. A letter they type into a text field is no press.

On a touch screen, make the button a `TouchScreenButton` with the same action. It lets go of itself when its scene does. `Input.action_press()` from a script opens no microphone.

With `voice.open_mic = true` they are heard whenever they speak, without a button. That is a choice for your settings screen: it stays while the game is paused or behind another window. Nothing is recorded while the game is in a phone's background or its page is hidden in a browser, nor while the game stands still for more than two seconds.

## Who hears whom

The match's server copy decides that, never a player's device. What a player may not hear is not sent to them, so a changed app hears no more.

```gdscript
extends NetworkRoom

func _on_player_died(player: NetworkPlayer) -> void:
	if is_server:
		player.voice_groups = ["ghosts"]

func _on_joined_a_squad(player: NetworkPlayer, squad: int) -> void:
	if is_server:
		player.voice_groups = [squad, "commanders"] if player.data.commands else [squad]
```

Whoever has a group in common hears each other. `null` is the team again, and `[]` nobody. Groups are an array of names or numbers: anything else is an error in the log, and the player keeps the groups they had. `player.muted = true` on the server copy keeps a player from being heard by anybody in this match.

### A voice from a character

Give the player's scene an `AudioStreamPlayer3D`, or a 2D one, and set it as **Voice** of its `NetworkObject`. Whoever is near hears them from there, also those of the other team, and more softly the farther they are. The node's **Max Distance** is how far a voice reaches, and past it nothing is sent. The server copy may change it at any time, for a whisper or a megaphone. Godot hears from where the camera is, so the scene needs one.

A character that a player is not shown is not heard from there either: a voice in the fog would tell where somebody is.

At most eight people are heard at once: the nearest and the loudest.

## In a party

```gdscript
func _on_party_opened() -> void:
	pb.games.party.voice.on = true
	pb.games.party.voice.open_mic = true

func _process(_delta: float) -> void:
	for member in pb.games.party.members:
		if pb.games.party.voice.is_speaking(member.user):
			print(member.name, " speaks")
```

A party's voice has a line of its own. It goes on from the menu into a match and back, also while a scene loads. A player whose game draws nothing is soon not heard until it does, after half a second if they hold the button and after two if their microphone is open: load a large scene with `ResourceLoader.load_threaded_request()`.

## Mute and report

Give every player both, beside each name. `player.muted = true` on a device, or `voice.mute(user_id)`, keeps somebody silent there in every match and party until the game is closed. The others go on hearing them, and nobody is told. To be rid of somebody for good, [block](https://palbase.studio/docs/games/social#block-and-report) them: then neither hears the other, on any device.

```gdscript
func report(player: NetworkPlayer) -> void:
	player.muted = true
	await pb.social.report(player.id, "harassment", "What they said")
```

Voices are not recorded, so ask the player what was said: their words are all a report has. It reaches you like [every other one](https://palbase.studio/docs/games/social#block-and-report).

## What it takes

Each voice that a player hears takes about 25 kbit a second of their line. On a line too narrow for all of them, voices give way to the match: fewer people are heard, and the player's own keys work as before. [Limits](https://palbase.studio/docs/games/limits#the-network) has the numbers. What is lost on the way is made up for and not sent again.

Voices are played through Godot's own sound. `voice.bus` is the bus of whoever is heard without a place in the world, and a character's voice is on that of its own node. So a slider for voices is a bus of yours.

The add-on puts what a phone or a Mac asks for into the export: the reason for the microphone, and on Android its permission. A browser asks the player by itself.

Next: [sell in a game](https://palbase.studio/docs/games/purchases).
