> The full documentation index: https://palbase.studio/llms.txt

# Games

A multiplayer game made with Godot, played through Palbase: players are matched or meet with a code, every device sees the same match, and a server decides what happened in it. That server is your own game, the same project your players have, run without a screen. You write no second program for it.

Games is open to selected projects for now: write to us to have it opened for yours. The Godot add-on your game plays through comes with it.

| You write | Palbase does |
|---|---|
| The game, in Godot | Matching players, rooms and their codes, carrying the match between the devices and its server copy |
| `games.json`: the ways to play it | A server copy of your game for each match, started and ended |
| What a match is worth to a player | Telling your backend what came of every match |

## The way through these pages

Each step goes on from the one before, in one project, and ends with something you can play:

1. [Your first match](https://palbase.studio/docs/games/first-match): two windows on your own computer, in one match. Nothing to sign up for.
2. [Inside a match](https://palbase.studio/docs/games/in-a-match): coins, a score and a winner. For a game in which players shoot, [Shots](https://palbase.studio/docs/games/shots) goes on from there.
3. [Find a match](https://palbase.studio/docs/games/find-a-match): a menu, a queue, bots for those who are missing.
4. [Play with friends](https://palbase.studio/docs/games/play-with-friends): a room with a code, and a party.
5. [Sign players in](https://palbase.studio/docs/games/sign-in), [save what they reach](https://palbase.studio/docs/games/saves), let them [talk](https://palbase.studio/docs/games/voice), [rank them](https://palbase.studio/docs/games/social) and [sell to them](https://palbase.studio/docs/games/purchases).
6. [Call your backend](https://palbase.studio/docs/games/backend-calls) for what no device should decide.

Then read [What happens when](https://palbase.studio/docs/games/what-happens-when), about cut lines and closed apps, and see your own game on a bad line in [Test a match](https://palbase.studio/docs/games/test-a-match). What a match can hold is under [Limits](https://palbase.studio/docs/games/limits).

## The ways to play

`games.json` stands beside `project.godot` and names each mode of the game:

```json
{
  "duel": {
    "scene": "res://duel.tscn",
    "players": { "least": 2, "most": 2 },
    "rate": 60
  },
  "teams": {
    "scene": "res://arena.tscn",
    "players": { "least": 4, "most": 8 },
    "teams": 2,
    "search": { "seconds": 20, "then": "start" }
  },
  "friends": {
    "scene": "res://arena.tscn",
    "players": { "least": 1, "most": 8 },
    "hosts": "player"
  }
}
```

| Field | What it says | Left out |
|---|---|---|
| `scene` | The scene a match is played in | It has to be there |
| `players` | How many a match has when it is full, and from how many on it may start | It has to be there |
| `teams` | How many teams share the places | 1: everyone for themselves |
| `rate` | How many times a second the match moves on, up to 128 | 30 |
| `hold` | For how many seconds the place of a player who is gone is kept | 30 |
| `empty` | For how many seconds a room stays in which nobody has a place | 60 |
| `hosts` | Who runs the server copy | `palbase` |
| `search` | How long players are looked for, and what is done then: `start` with those there, or `give_up` | 60 seconds, then `give_up` |

`hosts` is the choice that matters most:

- **`palbase`**: we run it. Nobody who plays can change what it decides.
- **`player`**: it runs on the device of the player who made the room. The other players still reach it through Palbase, never each other's address. That player's device decides what happened, so use it among friends and give nothing of worth for its result.
- **`own`**: you run it, on a server of yours.

## Put it live

In the game's folder:

```sh
npx palbase games:deploy
```

It puts the modes of `games.json` live. When a mode is hosted by Palbase, it also exports the project for Linux with your own Godot, sends it, and waits until a server copy of it plays. Only then do the modes change for your players. When the build does not play, nothing changes, and the command prints the last words the game said.

The project needs an export preset for Linux: add one in Godot under **Project › Export…**, with **Export as dedicated server** so that pictures and sounds stay out of it. `--godot <path>` says where Godot is, and `--exported <folder>` sends an export you made elsewhere, in a CI job for example.

### The app your players have

While you make the game it plays on your own machine. The app you export plays in the live project when `project.godot` says which one that is:

<!-- file: project.godot -->
```ini
[palbase]

url.template="https://<ref>.palbase.studio"
key.template="pb_<ref>_…"
```

`template` is Godot's own [feature](https://docs.godotengine.org/en/stable/tutorials/export/feature_tags.html) of every exported game, so nothing changes when you press **Play**. The key is a **publishable** one, made in Studio under **Settings › API keys & webhooks**: it is safe in an app, and a secret key never is. To play in the live project from the editor too, write both lines without `.template`. You are a new player there, with empty saves: a device keeps who plays for each project apart.

### An app that was not updated yet

Not every player has your newest app on the day you ship it. The project setting `palbase/games/version` is a text of yours, and only players whose apps say the same one meet. Change it when an older app can no longer play with a newer one, and deploy: the older apps go on with their own modes and their own build. That is so when `_tick` does something else than before. An action that only one of the two has in its input map does no harm: the key does nothing where the match does not know it.

A match that is being played ends with the build it began with. To go back, deploy the older commit again.

## See what is played

```sh
npx palbase games:rooms
npx palbase games:logs -f
npx palbase games:builds
```

`games:rooms` lists the rooms that are not over and the last twenty that are, with who hosts each. `games:logs` prints what a server copy printed: with a room's id that room's, without one the newest. It is kept for a week. Studio shows the same on the **Games** page of the project. Every command is in [the CLI reference](https://palbase.studio/docs/cli/reference).

## Reward a match

Your backend hears of every match that is over, with what its server copy said came of it:

```ts
// src/modules/matches/match-rewards.ts
import { Injectable, Log, On, z, type WebhookEvent } from "palbase/backend";
import type { GameMatch } from "palbase/server";

// What your game gives as its result.
const Result = z.object({ winner: z.number().int() });

@Injectable()
export class MatchRewards {
  @On("games.match.ended")
  ended(event: WebhookEvent<GameMatch>): void {
    const match = event.data;
    // A player's own device said what came of this one.
    if (match.hosts === "player" || match.why !== "done") return;
    const { winner } = Result.parse(match.result);
    const player = match.players.find((p) => p.number === winner);
    // The room's id is the same however often the event arrives: give once for each.
    if (player) Log.info("a match was won", { room: match.room, user: player.user });
  }
}
```

`why` says how it ended: `done` when the match was over, `empty` when nobody had a place in it any more, `no_copy` when nothing played it, `stopped` when you ended it, and `lost` when it was no longer heard of. A server that is not a `palbase/backend` app takes the same event as [a webhook](https://palbase.studio/docs/server/webhooks), and `isGamesEvent` of `palbase/server` recognizes it.

What you give comes a moment after the match, not with it. Write the match's `room` beside it, for example in [a slot that only your server writes](https://palbase.studio/docs/games/saves#what-only-your-server-writes). The game keeps [`room.id`](https://palbase.studio/docs/games/in-a-match#players-and-the-room) from the match and asks once a second with `await pb.saves.sync()`, until the `room` in the slot is its own.

## From your server

```ts
import { createServer, pages } from "palbase/server";

const palbase = createServer({ url: process.env.PALBASE_URL!, secretKey: process.env.PALBASE_SECRET_KEY! });

const { rooms } = (await palbase.games.listLiveRooms()).data;
for (const room of rooms) console.log(room.mode, room.state, `${room.players.length}/${room.most}`);

// Every duel that is over, the newest first.
for await (const page of pages((cursor) => palbase.games.listResults({ query: { mode: "duel", cursor } }))) {
  for (const match of page.results) console.log(match.room, match.why, match.result);
}
```

`endRoom` ends a room by hand, `readRoomLogs` reads what its server copy printed, and `putMode` changes a mode without a deploy. For a mode that says `"hosts": "own"`, `makeCopyTicket` gives a server copy of yours its way in to a room. A `palbase/backend` app has the same calls as `Palbase.games`.

The calls a player makes, such as looking for a match, are not here: the game makes them with the player's own session.
