> The full documentation index: https://palbase.studio/llms.txt

# Rankings, friends, invites

Players see where they stand, keep the people they liked to play with, and call them into a match. `pb.social` is that part of the add-on. Everybody it shows is signed in, a guest too.

It is open to selected projects for now: write to us to have it opened for yours.

## A board

A **board** ranks players by a score. Make one in Studio, under **Rankings › New board**, or from your backend:

```sh
curl -s -X PUT "https://<ref>.palbase.studio/social/admin/boards/trophies" \
  -H "apikey: $PALBASE_SECRET_KEY" -H "Content-Type: application/json" \
  -d '{ "keeps": "sum", "period": "season", "season": "spring-2027" }'
```

- **`keeps`** is what stays of a player's scores: the `highest`, the `lowest` (a lap's time), the `latest`, or their `sum`.
- **`period`** is when the board begins again: every `day`, `week` or `month`, at midnight UTC, when you name the next `season`, or never (`forever`). What is over can still be read.

Both stay as they are. The next season begins, empty, with the same call and another name, or with **New season** in Studio.

## Write the scores

A match writes them as it ends. Its server copy says each player's score by their number, and the board does the rest:

<!-- given: var winner: NetworkPlayer -->
<!-- given: var loser: NetworkPlayer -->
```gdscript
func _on_goal() -> void:
	pb.games.room.end_match({
		"winner": winner.number,
		"scores": { "trophies": { winner.number: 30, loser.number: -10 } },
	})
```

They count once, in the period the match ended in. This is for modes that Palbase or your own server hosts: there no player can change what is written. When a score went on no board, because its name is spelled otherwise for example, Studio says so where it shows the match.

### When a player's device hosts

With `"hosts": "player"` the server copy is a player's own phone, and nobody can vouch for what it says. The `scores` such a match ends with go on no board, not even the host's own. **Every player's app writes its own**, as the match ends, the host's too:

```gdscript
extends NetworkRoom

func _ready() -> void:
	if not is_server:
		closed.connect(_on_closed)

func _on_closed(why: String, result: Variant) -> void:
	if why == "over":
		pb.social.rankings.write("waves", result.wave)
```

It is the usual way of a game that friends play together against the game. The board has to be opened to the app: **Who writes scores › The app too** in Studio, `"open": true` from your backend. Whoever changes their app can write any score on such a board, so give nothing of worth for a place on it.

Such a board can also be read to its end, by anybody. The best 1,000 are listed for everyone; whoever writes their own score can put themselves anywhere below them, and `around` shows who stands there, by name and `user_id`.

### From your backend

What is no match's, such as a level played alone and checked by you, your backend writes with the secret key:

```sh
curl -s -X POST "https://<ref>.palbase.studio/social/admin/boards/trophies/scores" \
  -H "apikey: $PALBASE_SECRET_KEY" -H "Content-Type: application/json" -H "Idempotency-Key: $LEVEL_ID" \
  -d '{ "scores": [{ "user_id": "'$USER_ID'", "score": 30 }] }'
```

The same `Idempotency-Key` sent again adds nothing.

## Show a board

<!-- given: func add_line(_rank: int, _who: String, _score: int) -> void: pass -->
```gdscript
func show_board() -> void:
	var best := await pb.social.rankings.top("trophies")
	if not best:
		return print(pb.social.rankings.last_error)
	for place in best.places:
		add_line(place.rank, place.name, place.score)
	if best.me:
		print("You are number ", best.me.rank, " of ", best.people)
```

| | Who is in it |
|---|---|
| `top(board)` | The best, 20 at a time. `{ "after": best }` gives the next ones |
| `around(board)` | The player, and those just above and below |
| `friends(board)` | The player and their friends, ranked among themselves |
| `of(board, user_id)` | One player |

Each takes `{ "period": "previous" }` for the week or season before, or the name of one that `periods(board)` lists. Whoever has the same score has the same rank.

`name` is what the player called themselves with `await pb.social.rename("Ada")`.

A score can carry a **split**, a part of the board that has a ranking of its own: `{ "score": 30, "split": "tr" }` where the scores are written, `{ "split": "tr" }` where they are read. The whole board stays one.

## Friends

Nobody can search for people. Players become friends with a code that one gives the other, or because they were in the same room at the same time, now or in the last 14 days:

<!-- given: var typed := "" -->
```gdscript
func _on_add_pressed() -> void:
	var asked := await pb.social.friends.add_by_code(typed)
	if asked:
		print("You are friends" if asked.friends else "Waiting for %s" % asked.name)
	else:
		print(pb.social.friends.last_error.message)

func show_my_code() -> void:
	print(await pb.social.friends.my_code())

func show_the_last_players() -> void:
	for person in await pb.social.played_with():
		print(person.name, " in ", person.mode)
```

`played_with` has nobody who is a friend already. `friends.add(person.user_id)` asks one of those it has. The other player gets the request, and answers with `friends.accept(user_id)` or `friends.refuse(user_id)`. Who was refused is not told: to them it goes on waiting, and asking again shows nothing. If the one who refused changes their mind, they ask: `friends.add(user_id)` makes the two friends at once, for 30 days after the request.

`await pb.social.friends.list()` has each friend's `name` and `image_url`, whether they are `online` (for a minute or so after they close the game too), and nothing they do not want seen: `friends.let_see("nothing")` hides a player from their friends, and `let_see("room")` also shows the code of the room they play in.

## Being there

One line in the main menu makes a player seen, and lets them hear what others send:

<!-- given: func ask_about(_request: Dictionary) -> void: pass -->
<!-- given: func show_call(_invite: Dictionary) -> void: pass -->
```gdscript
func _ready() -> void:
	pb.social.friends.asked.connect(ask_about)
	pb.social.invites.came.connect(show_call)
	pb.social.online = true
```

What came while the game was closed is told first.

## Call a friend into the game

```gdscript
func call_friend(friend: Dictionary) -> void:
	if not await pb.social.invites.send(friend.user_id):
		print(pb.social.invites.last_error.message)

func answer(invite: Dictionary, yes: bool) -> void:
	if yes:
		await pb.social.invites.accept(invite)
	else:
		await pb.social.invites.refuse(invite)
```

`send` calls them into the player's party, or into the room they are in when they have none. `accept` goes there: the match opens as after `pb.games.join`. A friend whose game is closed gets a push, once your project has [push set up](https://palbase.studio/docs/backend/notifications): at most one a minute from the same friend, and five a minute from all of them. Every invitation is there when they open the game, pushed or not.

## Block and report

`friends.block(user_id)` ends a friendship, and nothing that person sends arrives any more: no request, no invitation, and no chat message where your game has [conversations](https://palbase.studio/docs/messaging/overview). They are not told: you are gone from their friends, and a request they send goes on waiting. It is there for you when you `unblock` them.

The two do not hear each other's [voice](https://palbase.studio/docs/games/voice) either, in no match and no party. Whoever blocked hears the other no more as soon as `block` has answered, and within about five seconds neither hears the other, wherever they play. After `unblock` it takes as long until they do again. A block does not keep them out of the same match: there they see each other as before.

```gdscript
func report(person: Dictionary) -> void:
	if await pb.social.report(person.user_id, "harassment", "Shouts at everybody", person.room):
		print("Thank you. We will look at it.")
```

`person` is one of `played_with()`. For a player of the match that is on, a friend too, the room is `pb.games.room.id`. The words, 1,000 characters at most, and the room can be left out.

The reason is one of `spam`, `harassment`, `hate`, `violence`, `sexual`, `self_harm`, `illegal` and `other`. A cheater is `other`: let the player say in the words what they saw. Any other reason is refused with `invalid_reason`.

Reports reach you by mail and stand in Studio under **Realtime › Reports**, with the match both were in. The reported player never learns of it. Until you decide on a report, whatever else the same player says of the same person is added to it.

## When a player deletes their account

They leave every board, every friend list and every request with it. A report they made stays without their name and words, so that what you decided is still there.

Next: [players talk to each other](https://palbase.studio/docs/games/voice).
