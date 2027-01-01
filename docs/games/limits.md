> The full documentation index: https://palbase.studio/llms.txt

# Limits

What a match can hold, what it takes on the network, and how much of it we have measured. Where a game goes over a limit in the editor, the error there names it.

## A match

| | |
|---|---|
| Players | 500 |
| Bots | 500 |
| Teams | 255, all of one size |
| Ticks a second | 1 to 128. Measured: 60 with 100 players, 30 with 500 |
| Objects, with a `NetworkObject` | About 8,000 at once, made from 256 scenes |
| Synced fields of one object | 34 numbers for a character, 54 for a thing without a `_tick`. An `int` or a `bool` counts as two, a vector as one for each part |
| One text, array or dictionary under `Sync` | 4 KiB. Each 240 bytes of it count as one object more |
| Actions of the input map | 16: your own by name, and behind them seven of [Godot's](https://palbase.studio/docs/games/in-a-match#_tick) as far as there is room |
| Numbers and vectors under `Input` | 15 numbers for all objects of a player together, and two more for each object |
| `net.cooldown` | 8 names waiting at once on one object |
| `net.effect` | The last 4 of an object are shown to whoever hears late of them |
| A shot looks back | Half a second at most: whoever is on a slower line than that has to aim ahead |
| What a player's device foresees | 120 ticks |
| `room.data`, `player.data` | 4 KiB and 1 KiB of JSON |
| The result of `end_match` | 16 KiB of JSON |
| A call of a player | 4,000 bytes, 50 a second |

## A server copy that we host

| | |
|---|---|
| Memory | 512 MiB. A game that needs more is ended |
| Processor | A tenth of a core is always its own, and up to one core while there is room beside it |
| At once | 20 for a project, those that wait for the next match among them. When all are playing, a match that would need another says `copies_full` |
| A build | 512 MiB, packed |
| What it prints | Kept for a week |

How much a match takes depends on your game. In our own trial, a light map with 100 players at 60 ticks took a fifth of a core, and one with 500 players at 30 ticks nearly half. A match of 500 is one for [a server of your own](https://palbase.studio/docs/games/overview#the-ways-to-play), until you have measured yours.

## The network

Measured with a shooter whose players all run about in one place, headers included, on a line that loses 5% of its packets:

| Players | Ticks a second | To each device |
|---|---|---|
| 10 | 60 | 53 kbit a second |
| 100 | 60 | 127 kbit a second |
| 200 | 30 | 94 kbit a second |
| 500 | 30 | 150 kbit a second |

- **A device is never sent more than 256 kbit a second.** On a narrower line it is told of far things less often, and near things go first.
- **A player's line can be as narrow as 64 kbit.** What they see of the others is then about a tenth of a second later.
- **128 kbit is the least for a phone that hosts.** One that hosts ten players sends 106 to 138 kbit a second. Below 128, let Palbase host.
- **What we add to the way itself** is under a millisecond for a match of ten, and 3 to 4 ms for one of 500.
- **Voices** take [about 25 kbit a second more](https://palbase.studio/docs/games/voice#what-it-takes) for each one a player hears at the moment, eight at most. A line of 192 kbit has room for a match and three who talk: we could measure no difference. On 128 kbit the same three took 13 to 19 of the 60 states a second, and the player saw the others 22 ms later.
- **A party that talks while the line falls away**, from 1 Mbit to 64 kbit, hears one word late: by up to 1.3 seconds with three who talk at once, and 2.9 with eight. After that fewer of them are heard, and in time.
- **In a match that a player hosts**, 80 ms away, the first word of somebody who joins is heard about a tenth of a second later than in one that Palbase hosts. The host says who hears whom, and that takes the way there and back.

Two things a player can see that are not so:

- **A shot that goes and comes again, or goes for good.** Their device showed it at once, but the server copy did not hear of the key in time. In 20 matches we measured, each over good and bad lines at once, it happened in 2, on a line that lost a fifth of its packets and was up to 80 ms late. On the lines that lost nothing it did not happen.
- **A shot that is there twice**, for about a tenth of a second and half a second at most, when they shoot in the very moment in which the match goes over to another host. The match counts one. We have seen it in a simulation only, never in a match. Where Palbase hosts, a player who leaves does not cause it. Only a server copy that breaks off could.

A network that lets no UDP out is played through all the same, over a WebSocket. A lost packet holds up those after it there, so a fast game is less smooth.

## Rooms and searches

| | |
|---|---|
| Rooms a player has made | 10 at once |
| A party | 50 players, and as many as one team of the mode has |
| A search | 1 to 600 seconds |
| `hold`, `empty` | Up to an hour each |
| Modes | 1,000, all versions of the game together |

## Rankings and friends

| | |
|---|---|
| Boards | 100 in a project |
| A player reads a board | Down to place 1,000. Your backend reads all of it |
| Scores in one write of your backend | 200 people |
| Scores a player writes, on a board opened to the app | 10 at once, then one every 2 seconds |
| What is kept | 60 days, 53 weeks, 3 years of months. Seasons until you delete the board |
| Friends | 500 |
| Requests that wait | 100 of a player, 30 days each |
| Invitations | 30 at once, then one every 10 seconds. Each stands for 5 minutes, or for 30 seconds to an hour if you say so |
| Players they were in a match with | 14 days |
| Reports | 10 at once, then one every 10 minutes |

What a player can save is on [the page about saves](https://palbase.studio/docs/games/saves#what-can-be-saved).

## What it does not do

- **C#.** The add-on is for GDScript, and Godot's .NET build is not tried.
- **Godot's `MultiplayerSpawner` and `MultiplayerSynchronizer`** are not needed, and their nodes tell nobody anything where `seen_by` is used. `@rpc` is Godot's own.
- **Things with physics of their own**, a ball or a car made of a `RigidBody`, move on the server copy, and everybody sees them a little later. Only what moves by its `_tick` is there at once.
- **One world without borders** for thousands of players: a match holds 500.
