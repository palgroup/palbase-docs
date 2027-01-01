> The full documentation index: https://palbase.studio/llms.txt

# Test a match

On your own computer the network is perfect, and so is every game. Before your players find out, see yours on a bad line, look at what it sends, and play a match that went wrong once more. All of it is in the Godot editor, while the game runs from it.

Open **Debugger** at the bottom of the editor. Every window you started has a tab there, and so has the server copy. In each of them is one called **Palbase**.

## A bad line

Under **Network of this window** you make the line of one player bad while they play. The others keep theirs.

| | |
|---|---|
| Delay | Each packet takes so long, each way |
| Jitter | And up to so much longer |
| Loss | So many in a hundred never come. With 100 it is a network that lets no UDP out: start the game with it, and it plays over a WebSocket |
| Bandwidth | So much comes through in a second, and what is more waits. 0: any amount |
| Freeze | For so long in every half second nothing comes through |

A phone with a weak signal is about a **Delay** of 60 and a **Bandwidth** of 128. A home's Wi-Fi is often a **Freeze** of 80. Play like that for a minute, as the one who has it and as somebody who watches them. This works for matches on your own computer. In the live project the line is the real one.

## What a match sends

The table shows for every kind of object, and for each of its fields, how often it was sent and what that took. Open a row to see the objects one by one. When a match takes more than you thought, the field at fault is here: most often one that changes in every tick and need not, or one that everybody is told and [not everybody may see](https://palbase.studio/docs/games/in-a-match#fields).

What is too much for a player's line stands under [Limits](https://palbase.studio/docs/games/limits#the-network).

## When a character jumps back

A device plays its own player ahead of the server copy, and is put right when the two do not agree. **Put right in ten seconds** says how often that was, and which field was wrong. A few times on a bad line is normal. When it goes on and on with a good line, `_tick` does not do the same in both places. Look there for:

- time or dice of your own, instead of [`net.now` and `net.rng`](https://palbase.studio/docs/games/in-a-match#_tick)
- a variable that is no field and changes what `_tick` does
- an `await`, or a `Tween` that moves the character

Start Godot with `--verbose`, and it prints each field that was put right, with its value here and on the server copy.

Under **Debugger › Monitors › Palbase** there are graphs of the ping, of what goes and comes, of how often this window was put right, and of the longest tick.

Your game can read the numbers of the last ten seconds itself, from `room.stats()`. The ping is not among them: it is `room.ping`.

| `room.stats()` | |
|---|---|
| `checked`, `corrected` | So many states of the server copy were held against what this device had played ahead, and so many of them put it right |
| `corrected_by` | Which field of what that was, and how often each |
| `corrected_for_inputs` | How many of them came of a key that was late at the server copy: that is the line, and not your `_tick` |
| `corrected_mm` | How far the largest one moved something, in millimeters. 64 pixels of a flat game are a meter |
| `behind_ms` | How far the others are shown behind the newest that came of them. The way there is not in it |
| `inputs`, `inputs_late` | On the server copy alone: the keys that came, and those that came too late for their tick |
| `took_us`, `took_us_p99` | What the add-on and every `_tick` took in a tick, in microseconds: as a rule, and at the longest |
| `unlike` | States that do not fit the scene here. The two sides are not of one build of the game |

## Play it once more

The last twenty matches you played from the editor are kept under **Recorded matches**. Choose one and press **Play Back**: the game opens as that player had it. The bar at the bottom stops it, slows it down to a tenth and goes to any moment. Your breakpoints work, so stop just before it went wrong.

What was recorded is what came to the player and what they pressed. So you can change a script and look at the same match with it. After an update of the add-on an older match may not open any more.

## Start the server yourself

The editor starts `games-dev` for you, the program that carries matches on your computer. It is in the add-on, one for each system: `games-dev.macos`, `games-dev.linux.x86_64` and `games-dev.windows.x86_64.exe`. Start it yourself, before you press **Play**, for what the editor does not ask:

```sh
addons/palbase/bin/games-dev.macos . --owns dragon,pass -- /Applications/Godot.app/Contents/MacOS/Godot --headless --path .
```

- **`--owns dragon,pass`** gives every player those two of what [you sell](https://palbase.studio/docs/games/purchases#what-a-player-owns-in-a-match), without a store.
- **`--at 192.168.1.20`**, the address of your computer on its network, lets other devices there play. Until you are done, `project.godot` has the address it prints as [`url`](https://palbase.studio/docs/games/overview#the-app-your-players-have), and as `url.template` for the app you export.
- What stands after `--` starts a server copy. Without it that is `godot --headless --path .`.
- `--help` lists the rest.

Next: [what a match can hold](https://palbase.studio/docs/games/limits), in numbers.
