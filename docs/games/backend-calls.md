> The full documentation index: https://palbase.studio/llms.txt

# Call your backend

What a device says can be changed by whoever holds it. So what is worth something, gold for a level or an item that two players trade, is decided by a program of your own that no player has: your [backend](https://palbase.studio/docs/backend/overview). The game calls it with one line, and the backend is told who plays.

You need a backend for this, on a machine named `backend` of the same project: [the quickstart](https://palbase.studio/docs/getting-started/quickstart) makes one. What came of a match needs no call: your backend [hears of it by itself](https://palbase.studio/docs/games/overview#reward-a-match).

## A call

A route of the backend says what a finished level is worth:

```ts
// src/runs/runs.controller.ts
import { Body, Controller, Log, PalError, Post, User, z, type UserT } from "palbase/backend";

const Run = z.object({ level: z.number().int().min(1).max(50), seconds: z.number() });
type Run = z.infer<typeof Run>;

@Controller("/runs")
export class RunsController {
  @Post("/finish")
  finish(@Body(Run) run: Run, @User() user: UserT): { gold: number } {
    if (run.seconds < 10) throw new PalError(422, "too_fast", "Nobody is that fast", { least: 10 });
    Log.info("a level is done", { user: user.id, level: run.level });
    return { gold: run.level * 10 };
  }
}
```

The game calls it by its path, here from a button whose `pressed` is connected to the script:

```gdscript
# finish.gd
extends Button


func _on_pressed() -> void:
	var run: Variant = await pb.backend.call_route("runs/finish", {"level": 4, "seconds": 61.5})
	if pb.backend.last_error:
		text = pb.backend.last_error.message
	else:
		text = "+%d gold" % run.gold
```

Write `var run: Variant =` and not `:=`: a route may answer anything, and Godot does not guess that type.

A call is a POST, and its second value goes along as JSON. Any other method is said in the third:

```gdscript
var best: Variant = await pb.backend.call_route("runs", {"level": 4}, {"method": "GET"})
```

`method` is `GET`, `PUT`, `PATCH` or `DELETE`. The values of a GET go in the address, `runs?level=4`, and the route reads them as text, with [`@QueryParams`](https://palbase.studio/docs/backend/validation). `headers` adds headers of yours. A value in the path goes through `uri_encode()`, and one that a player typed is better in the input: a path with a `/` too many is refused.

## What comes back

What the route returns: a `Dictionary`, an `Array`, a text, a number. `null` is one of two things: the route returned nothing, or the call failed. So look at `last_error`, which is `null` after every call that went well.

| `pb.backend.last_error` | |
|---|---|
| `code` | For your game: `too_fast` above |
| `message` | For whoever reads it: `Nobody is that fast` |
| `status` | The answer's HTTP status, `422` above, and 0 when none came |
| `answer.data` | What your error carries: `{"least": 10}` above |

| Code | What it means |
|---|---|
| your own | Your route refused, with [an error it threw](https://palbase.studio/docs/backend/errors) |
| `bad_request` | What the game sent is not what the route takes. `answer.data.fields` says which |
| `unauthorized` | The route wants a player, and nobody is signed in |
| `invalid_token` | The backend does not know this player. On your own computer that is [as it should be](#on-your-own-computer) |
| `not_found` | There is no such route. Is the method the right one? |
| `unreachable` | No network. What is no GET may have been done all the same: ask before it is done again |
| `not_configured` | The project does not say where its backend is |

A GET that got no answer, or that the backend had no time for, is asked up to three times by itself. Anything else is sent once.

## Who calls

The player's token goes along, so `user.id` in the route is `pb.auth.user.id` in the game. That holds for [a guest](https://palbase.studio/docs/games/sign-in) too. A route wants a player unless it says otherwise: one with [`auth: false`](https://palbase.studio/docs/backend/authentication#the-auth-value) answers a game in which nobody is signed in yet.

It says who plays, not that they play fair. A changed app can call the same route with any level, as often as it likes. So look in the route at what can be true, and let [the match's server copy](https://palbase.studio/docs/games/overview#reward-a-match) say what happened in a match.

The project's key is not sent, and the secret key has no place in the game at all.

## On your own computer

While you write a route, run the backend beside the game, as [the quickstart does](https://palbase.studio/docs/getting-started/quickstart#5-run-it-on-your-computer), and say where it is:

<!-- file: project.godot -->
```ini
[palbase]

backend/url.editor="http://localhost:8080"
```

`editor` is Godot's own feature of a game you start with **Play**. The app you export knows nothing of this line and calls the machine `backend` of [its project](https://palbase.studio/docs/games/overview#the-app-your-players-have). Without `.editor` the line sets another address for all of them, which begins with `https://`.

The players of **Play** are made up on your computer, and no backend takes their token. A route that wants a player answers `invalid_token`, and one with `auth: false` sees nobody. Try what needs a player [in the live project](https://palbase.studio/docs/games/overview#the-app-your-players-have): its `url` and `key` without `.template`, and the backend still beside the game.

## In a browser

A game that you export for the web asks from the address of its page. The backend has to name that one under [`cors`](https://palbase.studio/docs/backend/controllers#cors), or the browser lets no answer through.

What the other SDKs do beyond a call is not there in Godot: live answers, uploads, encrypted fields, and routes that ask for proof of the app with `attest: true`.
