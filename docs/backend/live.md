> The full documentation index: https://palbase.studio/llms.txt

# Live Answers

Every `GET` route of a `palbase/backend` app can be kept up to date on the screen that shows it. The app asks for `pb.backend.tasks.list.live()` where it would call `pb.backend.tasks.list()`. When a row the route read is written, by this person or another, from the app, a cron job or `psql`, the route runs again as the person who asked, and the app gets what changed. The backend has nothing to add for it: no channel, no broadcast, no list of what to refresh.

With `offline: true`, a route also works without a network: its last answer is there when the app opens, and a write is shown at once and sent when it can be.

## Quick example

The table, whose policy keeps a task its owner's:

```ts
// src/db/public.ts
import { boolean, defineSchema, defineTable, ownedByUser, policy, text, timestamp, uuid } from "palbase/backend";

export const tasks = defineTable("tasks", {
  columns: {
    id: uuid().primaryKey().defaultRandom(),
    owner: ownedByUser(),
    title: text(),
    done: boolean().default(false),
    created_at: timestamp().defaultNow(),
  },
  policies: (p) => [policy("tasks_own").for("all").using(p.col("owner").eq(p.auth.uid())).withCheck(p.col("owner").eq(p.auth.uid()))],
});

export default defineSchema("public", { tables: [tasks] });
```

The routes. Nothing in `list` says it is live:

```ts
// src/modules/tasks/tasks.controller.ts
import { Body, Controller, Database, Get, NotFound, Param, Patch, Post, User, z, type UserT } from "palbase/backend";
import type { Tables } from "palbase/backend/env";

type Task = Tables["tasks"]["row"];

const CreateTask = z.object({ id: z.string().uuid(), title: z.string().min(1).max(200) });
type CreateTask = z.infer<typeof CreateTask>;
const UpdateTask = z.object({ done: z.boolean() });
type UpdateTask = z.infer<typeof UpdateTask>;

@Controller("/tasks", { offline: true })
export class TasksController {
  @Get("")
  list(): Promise<Task[]> {
    return Database.public.tasks.findMany({ orderBy: { column: "created_at", direction: "desc" } });
  }

  @Post("")
  create(@Body(CreateTask) body: CreateTask, @User() user: UserT): Promise<Task> {
    return Database.public.tasks.insert({ ...body, owner: user.id });
  }

  @Patch("/{id}")
  async update(@Param("id") id: string, @Body(UpdateTask) body: UpdateTask): Promise<Task> {
    const task = await Database.public.tasks.update({ where: { id }, set: body });
    if (!task) throw new NotFound("task not found");
    return task;
  }
}
```

The screen, in React, with the client [`palbase apps:sync`](https://palbase.studio/docs/web/backend-calls) writes:

<!-- fragment: the app's own module, palbase/shop-web.ts, is written by apps:sync -->

```tsx
// src/Tasks.tsx
import { useLive } from "palbase/web/react";
import { pb } from "../palbase/shop-web";

export function Tasks() {
  const { data, loading, error } = useLive(pb.backend.tasks.list);
  if (loading) return <p>Loading…</p>;
  if (data === undefined) return <p>{error.message}</p>;
  return (
    <ul>
      {data.map((task) => (
        <li key={task.id}>{task.title}</li>
      ))}
    </ul>
  );
}
```

In SwiftUI, `pb.backend.tasks.list.live()` is read in a view's `body`; in Compose, it is a `StateFlow`; in Flutter, a `ValueListenable`. Each app's side in full: [Web](https://palbase.studio/docs/web/backend-calls#live-answers), [iOS](https://palbase.studio/docs/ios/backend-calls#live-answers), [Android](https://palbase.studio/docs/android/backend-calls#live-answers), [Flutter](https://palbase.studio/docs/flutter/backend-calls#live-answers), [React Native](https://palbase.studio/docs/react-native/backend-calls#live-answers).

## When a route runs again

A route that is live is not asked over and over: it runs again when something it read has changed, usually within a quarter of a second of the write. What it read is known by what its queries asked for, so most writes wake nobody.

| What the route reads | When it runs again |
|---|---|
| Rows with `Database` (`findMany`, `findUnique`, `page`, `count`, `aggregate`, relations) | When a row is written that the query's filter, its page, its columns and the caller's [row-level security](https://palbase.studio/docs/backend/row-level-security) would let into the answer, or out of it. A post by somebody this person does not follow leaves their feed alone. |
| Raw SQL with `$query`, and policies written as SQL | When anything is written to a table it looked in. |
| A filter on the clock: `gte: ago({ hours: 1 })` | At the moment a row passes it, and as above. Time read in raw SQL (`now()`): every 5 seconds. |
| Another service, over HTTP: `fetch`, `Palbase.storage` | Every 30 seconds, while it is on a screen. Nothing tells your backend that another service's data changed. |
| Memory, a file, `Math.random()` | Not by itself. A route that reads nothing else is refused as a live one (`400 not_live`): keep what a screen shows in the database. |

A route that throws is told to the app as its error, and runs again when what it read changes. A `403` from a row that is not shared with this person becomes the answer the moment it is.

**Each run is a request of the person's.** The same guards, the same transaction, the same policies. A person who may no longer read something stops getting it: the next answer is a refusal, and the app drops what it had. A signed-out session's answers end.

**People who ask the same share a run.** When a thousand people have the same list open and may all read it, a write runs the route once for them, not a thousand times. An answer that depends on who asks — `@User()`, `auth.uid()` in a policy, a header the handler reads — is made for each.

**Only what changed is sent.** One new row in a list of 200 is sent as that row.

## Without a network: `offline: true`

`offline: true` on a route, or on its controller for all of its routes, lets the app's device answer for it when there is no network. The app's code stays as it is.

- **A `GET`'s last answer is kept on the device.** It is on the screen when the app opens, before the network is, and is replaced once the backend answers.
- **A write is taken at once.** `pb.backend.tasks.create({ id, title })` returns immediately: the task is on the screen, and is sent when it can be, also after the app was closed. Writes are sent in the order they were made, and each is done once however often it had to be sent.
- **What the backend refuses is taken back** from the screen, and the app can say why.

A web page also needs its own files on the device to open without a network: [Opening the page without a network](https://palbase.studio/docs/web/backend-calls#opening-the-page-without-a-network).

How a write is shown before the backend has it follows from the route:

| The write | On the screen until it is sent |
|---|---|
| `POST /tasks` | In `pending` of the live answers of `GET /tasks`: what was sent, for the app to draw as it likes. |
| `PATCH /tasks/{id}`, `PUT /tasks/{id}` | The body's fields on the task with that `id`, in every live answer that has it: those the task has too, by name and type. |
| `PATCH /me` | The body's fields on the live answer of `GET /me`. |
| `DELETE /tasks/{id}` | The task with that `id` is gone from every live answer. |

What to know before marking a route:

- **A write may arrive hours later.** Leave `offline` off a route whose moment matters: a payment, a booking, a bid. Your schema decides whether a late write still fits: check in the handler what the person could have checked on the screen.
- **Let the app make the `id`.** A row made without a network has no `id` from the database yet, so nothing can name it. Take it in the body, as `CreateTask` does, and the person can change the task they just made before it was ever sent.
- **Give what your routes answer a type with a name**, as `Task` has. An update or a delete finds what it changes on the screen by that name and the `id`, and the apps' own types take it too. `palbase apps:sync` names each write it cannot show for want of one.
- **A write needs the machine's database**, which is what does it once. A route that writes elsewhere cannot promise it.
- **What is kept lies on the device as it is.** A route with an [encrypted field](https://palbase.studio/docs/backend/request-encryption) cannot be `offline: true`, and the build says so. Nor can an upload or a stream.
- **It is one person's.** What a person did not get to send is sent as that person only. Signing out deletes it, with the answers kept for them.

## Limits

| | |
|---|---|
| Live answers of one person | 100 at once on one copy of the machine, all their devices together. One more is refused with `429`. People who are not signed in: 1,000 for each address. |
| Apps connected at once, for all their live answers one connection each | At least 1,600 on Free and 4,000 on Pay as you go; 30,000 where the machine runs ten copies or more ([Usage & limits](https://palbase.studio/docs/getting-started/usage-and-limits#rates)). Past it an app's connection is refused, and it tries again. |
| Live answers of one copy of the machine | As many as fit in 40% of its memory, at 40 KiB each: about 5,000 in 512 MiB. Past it, `503`, and the app tries again. |
| One route's runs | At most ten a second for each screen. Writes that come faster are in the next answer. |
| Kept on a device | The last 200 answers, 20 MB together, for each person. |

A live answer keeps its machine awake, and its database: a machine that [sleeps when idle](https://palbase.studio/docs/machines/overview) does not while somebody has a live screen open.

Deploy whenever you like: each open app connects to the new version first and leaves the old one after, a few hundred a second, and nobody's screen stops.

## Live answers or Realtime

Use a live answer for what is on the screen and in the database: a list, a chat, a counter, an order's status. Use [Realtime](https://palbase.studio/docs/backend/realtime) and [Gateways](https://palbase.studio/docs/backend/gateways) for what is never stored: who is typing, a cursor's place, a game's moves.

## Related

- [Database](https://palbase.studio/docs/backend/database): what a route reads with
- [Controllers & Routing](https://palbase.studio/docs/backend/controllers): the route options
- [Row-Level Security](https://palbase.studio/docs/backend/row-level-security): who is told of what
- [Calling Your Backend](https://palbase.studio/docs/web/backend-calls): the app's side
