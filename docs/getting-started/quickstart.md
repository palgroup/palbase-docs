> The full documentation index: https://palbase.studio/llms.txt

# Quickstart

In this guide one command puts a backend with a database live. Then you give it a web page, whose list updates itself and works without a network, and you change the backend and put it live again. All of it is done from a terminal; Studio shows the same project as you go.

## Before you start

| You need | Why |
|---|---|
| **A Palbase account** | where the project lives — Palbase is opening step by step: [request access](/signup) |
| **Node.js 22** or newer | the CLI and the web app |
| **Bun 1.4** — [bun.sh](https://bun.sh) | only to run the backend and its tests on your own computer |

## 1. Put a backend live

```bash
npx palbase init notes --db --deploy
```

The first time, it opens your browser to sign you in. Then it writes a backend into `notes/`, makes a project for it with a database and a [machine](https://palbase.studio/docs/machines/overview), sends the code, has it built and tested, and prints where it answers:

```text
Live at https://<ref>.app.palbase.studio
  project    acme › notes › Production (main), made for it
  database   main, opened for it
  machine    backend, version 1
```

It takes a minute or two, and up to four when nothing was built for a while: a builder is started for you first.

`<ref>` is the environment's own: use yours wherever this page writes it. Ask the backend something:

```bash
curl https://<ref>.app.palbase.studio/health
# {"ok":true}

curl https://<ref>.app.palbase.studio/notes
# {"error":"unauthorized","error_description":"This route needs a signed-in user","status":401,"request_id":"…"}
```

A route needs a signed-in user unless it says otherwise. The page of step 3 signs one in.

## 2. What it wrote

```text
notes/
├── AGENTS.md                      what a coding agent needs to know here
├── Dockerfile
├── package.json
├── tsconfig.json
├── palbase/palbase-env.d.ts       the tables' types
├── src/
│   ├── main.ts                    starts the app
│   ├── app.module.ts              lists its controllers
│   ├── health.controller.ts
│   ├── db/public.ts               the tables, and who may read them
│   └── notes/notes.controller.ts  the routes
└── tests/
```

The table says who reads and writes a row. A note is its owner's, whatever a route forgets:

```ts
// src/db/public.ts
import { defineSchema, defineTable, index, ownedByUser, policy, text, timestamp, uuid } from "palbase/backend";

const notes = defineTable("notes", {
  columns: {
    id: uuid().primaryKey().defaultRandom(),
    owner: ownedByUser(),
    title: text(),
    created_at: timestamp().defaultNow(),
  },
  policies: (p) => [policy("notes_own").for("all").to("authenticated").using(p.col("owner").eq(p.auth.uid())).withCheck(p.col("owner").eq(p.auth.uid()))],
  indexes: (p) => [index("notes_owner_created").on(p.col("owner"), p.col("created_at"))],
});

const schema = defineSchema("public", { tables: [notes] });
export default schema;
```

The routes are the methods of a class. `offline: true` has them work on a device with no network:

```ts
// src/notes/notes.controller.ts
import { Body, Controller, Database, Delete, Get, NotFound, Param, Patch, Post, User, z, type UserT } from "palbase/backend";
import type { Tables } from "palbase/backend/env";

/** What the apps' clients call it as well. */
type Note = Tables["notes"]["row"];

// The app makes the id: a note written with no network can be changed before it is sent.
const CreateNote = z.object({ id: z.string().uuid(), title: z.string().min(1).max(200) });
type CreateNote = z.infer<typeof CreateNote>;
const UpdateNote = z.object({ title: z.string().min(1).max(200) });
type UpdateNote = z.infer<typeof UpdateNote>;

@Controller("/notes", { offline: true })
export class NotesController {
  @Get("")
  list(): Promise<Note[]> {
    return Database.public.notes.findMany({ orderBy: { column: "created_at", direction: "desc" }, limit: 200 });
  }

  @Post("")
  create(@Body(CreateNote) body: CreateNote, @User() user: UserT): Promise<Note> {
    return Database.public.notes.insert({ ...body, owner: user.id });
  }

  @Patch("/{id}")
  async update(@Param("id") id: string, @Body(UpdateNote) body: UpdateNote): Promise<Note> {
    const note = await Database.public.notes.update({ where: { id }, set: body });
    if (!note) throw new NotFound("note not found");
    return note;
  }

  @Delete("/{id}")
  async remove(@Param("id") id: string): Promise<void> {
    await Database.public.notes.delete(id);
  }
}
```

Nothing in it says how an app hears of a change: any `GET` route can be shown live. The rest is in [Architecture](https://palbase.studio/docs/getting-started/architecture) and [Project Structure](https://palbase.studio/docs/getting-started/project-structure).

## 3. Give it a web page

Beside `notes/`, start a React app and add the SDK:

```bash
npm create vite@latest notes-web -- --template react-ts
cd notes-web
npm install palbase
```

Its `package.json` now names it:

```json
{
  "dependencies": {
    "palbase": "^0.198.1"
  }
}
```

Tell the project about the app and where its pages are served from, and have its client written:

```bash
npx palbase use notes/main
npx palbase apps:create web notes-web
npx palbase apps:env:set notes-web --origin http://localhost:5173 -y
npx palbase apps:sync notes-web
```

`palbase/notes-web.ts` is the app's own client: the project's address and publishable key, and a typed method for each route of your backend. `-y` confirms a change to a production environment, as `main` is.

The page signs a person up or in, and shows their notes:

<!-- fragment: palbase/notes-web.ts is written by apps:sync -->

```tsx
// src/App.tsx
import { useEffect, useState, type FormEvent } from "react";
import { PalbaseError } from "palbase/web";
import { useLive } from "palbase/web/react";
import { pb } from "../palbase/notes-web";

export default function App() {
  const [signedIn, setSignedIn] = useState<boolean>();
  useEffect(() => {
    void pb.auth.currentSession().then((session) => setSignedIn(session !== null));
    return pb.auth.onAuthStateChange((_event, session) => setSignedIn(session !== null));
  }, []);
  if (signedIn === undefined) return null;
  return signedIn ? <Notes /> : <SignIn />;
}

function Notes() {
  const { data, error, offline, pending } = useLive(pb.backend.notes.list);

  function add(event: FormEvent<HTMLFormElement>) {
    event.preventDefault();
    const title = String(new FormData(event.currentTarget).get("title"));
    event.currentTarget.reset();
    pb.backend.notes.create({ id: crypto.randomUUID(), title });
  }

  return (
    <main>
      <form onSubmit={add}>
        <input name="title" placeholder="A note" required maxLength={200} />
        <button>Add</button>
      </form>
      {offline && <p>No connection. What you write is sent once there is one.</p>}
      {error && !offline && <p>{error.message}</p>}
      <ul>
        {pending.map((write) => <li key={write.id}>{write.input.title} (waiting)</li>)}
        {data?.map((note) => (
          <li key={note.id}>
            {note.title} <button onClick={() => pb.backend.notes.remove(note.id)}>Delete</button>
          </li>
        ))}
      </ul>
      <button onClick={() => void pb.auth.signOut()}>Sign out</button>
    </main>
  );
}

function SignIn() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [said, setSaid] = useState("");

  async function attempt(work: () => Promise<unknown>) {
    try {
      await work();
    } catch (e) {
      setSaid(e instanceof PalbaseError ? e.message : String(e));
    }
  }

  return (
    <main>
      <input value={email} onChange={(e) => setEmail(e.target.value)} placeholder="email" type="email" />
      <input value={password} onChange={(e) => setPassword(e.target.value)} placeholder="password (15+ characters)" type="password" />
      <button onClick={() => void attempt(() => pb.auth.signUp({ email, password }))}>Sign up</button>
      <button onClick={() => void attempt(() => pb.auth.signIn(email, password))}>Sign in</button>
      <p>{said}</p>
    </main>
  );
}
```

```bash
npm run dev
```

Open `http://localhost:5173` in two windows, sign up in one and in with the same account in the other, and write a note. It is in both at once. Turn the network off, write two more, and turn it on again: they are on the screen the whole time, and in the other window a moment after the network is back. Sign up as somebody else, and the list is empty.

You wrote no sign-in server, no channel, no cache and no queue. An [iPhone](https://palbase.studio/docs/ios/backend-calls), [Android](https://palbase.studio/docs/android/backend-calls) or React Native app gets the same from the same routes.

## 4. Change it

A new column is a line in the table. In `notes/src/db/public.ts`:

<!-- fragment: the columns of the table above -->

```ts
  columns: {
    id: uuid().primaryKey().defaultRandom(),
    owner: ownedByUser(),
    title: text(),
    pinned: boolean().default(false),
    created_at: timestamp().defaultNow(),
  },
```

with `boolean` among the names imported from `palbase/backend`. Then, in `notes/`:

```bash
npx palbase db:types     # the types follow the table
npx palbase deploy -y    # send it, build it, test it, put it live
```

The new version starts beside the old one, the database is brought to its new shape, the tests in `tests/` run against it as two people made for the run, and only then does it take the traffic. If any of that fails, the old version goes on answering and the command says why. The page you have open stays open through it.

## 5. Run it on your computer

```bash
bun install
npx palbase run --db main -y -- bun dev
```

The backend answers on `http://localhost:8080` and restarts as you save. It is on the project's real database, so what you write there is really written. For a database to try things in, make another environment: `npx palbase envs:create staging`, then `npx palbase deploy -E staging`.

## 6. Where next

- **A secret.** `npx palbase secrets:set STRIPE_KEY < key.txt` gives the app a third party's key, read as `process.env.STRIPE_KEY`: [Secrets](https://palbase.studio/docs/backend/secrets).
- **What it writes.** `npx palbase machines:logs backend --since 10m`, or **Logs** in Studio: [Logs](https://palbase.studio/docs/getting-started/logs).
- **Files, email, push, payments, AI** are the project's own, called from the backend as `Palbase.storage`, `Palbase.notify` and so on: [Introduction](https://palbase.studio/docs/getting-started/introduction).
- **A deploy on every push.** Connect GitHub, and each push to a branch is built, with previews of your pull requests: [Connecting GitHub](https://palbase.studio/docs/machines/github).
- **Screens and devices in full.** What runs again and when, and how a write waits: [Live Answers](https://palbase.studio/docs/backend/live).

## Related

- [Introduction](https://palbase.studio/docs/getting-started/introduction) — the modules, the keys, and environments
- [Project Structure](https://palbase.studio/docs/getting-started/project-structure) — every file of a backend
- [Builds, Logs & Rollback](https://palbase.studio/docs/machines/builds) — what a deploy does, and how to go back
- [Calling Your Backend](https://palbase.studio/docs/web/backend-calls) — the web client in full
- [CLI](https://palbase.studio/docs/cli/overview) — every command
