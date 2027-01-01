> The full documentation index: https://palbase.studio/llms.txt

# Content collections

Your blog, help center or catalogue in your own site and app. You [describe the collections](https://palbase.studio/docs/cli/content-collections) once and publish entries one language at a time. `pb.config.content` reads what is published, and `pb.config.content.editor` lets the people you choose edit it in a panel of your own.

## Quick example

Write the types of your collections. Run the command again when the schema changes:

```sh
palbase types:pull --include content --target typescript --file palbase/content/types.ts
```

The file has an entry and a draft type for each collection. A shortened one:

```ts
// palbase/content/types.ts
import type {} from "palbase/content";
import type { EntryMetadata } from "palbase/web";

export interface PostsEntry extends EntryMetadata {
  readonly title: string;
  readonly slug: string;
  readonly body: string;
  readonly featured: boolean;
}

export interface PostsDraft {
  title?: string | null;
  slug?: string | null;
  body?: string | null;
  featured?: boolean | null;
}

export interface ContentCollections {
  posts: { entry: PostsEntry; draft: PostsDraft; sort: "publishedAt"; filter: "featured" | "publishedAt"; reference: never };
}

declare module "palbase/content" {
  interface ContentTypes extends ContentCollections {}
}
```

```ts
// src/palbase.ts
import { createClient } from "palbase/web";

export const pb = createClient({ url: "https://k3xq81w4m.palbase.studio", publishableKey: "pb_k3xq81w4m_cZ8yX7wV6uT5" });
```

```ts
// src/blog.ts
import { pb } from "./palbase";

/** The ten newest posts in the reader's language. */
export async function newest() {
  const page = await pb.config.content.collection("posts").orderBy("publishedAt").limit(10).get();
  return page.items.map((post) => ({ title: post.title, href: `/blog/${post.slug}` }));
}

/** One post, or null when it is not published in this language. */
export const post = (slug: string) => pb.config.content.collection("posts").bySlug(slug);
```

A Markdown field arrives as the text its editor wrote. Turn raw HTML off in your Markdown renderer, so a text cannot bring code into your page.

## Build a query

A query reads nothing until `get()`, `byId()` or `bySlug()`.

| Member | What it does |
|---|---|
| `orderBy(field, direction?)` | Orders the list. A time goes newest first and everything else ascending, unless you say `"asc"` or `"desc"`. |
| `where(field, comparison, value)` | Narrows the list with `eq`, `in`, `gt`, `gte`, `lt` or `lte`. The schema needs an index for it. |
| `limit(count)` | Entries of a page: 20 unless you say, 100 at most. |
| `include(reference)` | Brings the entry behind a reference along, under `included`. |
| `fields(...names)` | Only these fields, beside the entry's own `id`, `locale`, `revision`, `publishedAt` and `updatedAt`. |
| `locale(tag)` / `fallbackLocale(tag)` | A language for this query, and the one to use for an entry that is not published in the first. |
| `after(cursor)` | Continues from a page's `nextCursor`, in another process for example. |
| `cacheFirst()` | Answers with the page this device read last and reads the current one behind it. |

Without `locale` a query uses the page's language, and it reads again when that changes. An entry that is not published in the language asked for is left out of a list. `byId` and `bySlug` answer `null`.

An old address still finds an entry whose slug changed. Compare `post.slug` with the one you asked for and redirect when they differ.

## Show a list that grows

`pager()` keeps every page read so far as one list:

```tsx
// src/posts.tsx
import { useEffect, useState, useSyncExternalStore } from "react";
import { pb } from "./palbase";

export function Posts() {
  const [posts] = useState(() => pb.config.content.collection("posts").orderBy("publishedAt").pager());
  const { items, hasMore, isLoading, error } = useSyncExternalStore(posts.subscribe, posts.state, posts.state);
  useEffect(() => void posts.loadMore(), [posts]);

  return (
    <>
      <ul>{items.map((post) => <li key={post.id}>{post.title}</li>)}</ul>
      {error && <p role="alert">Could not load. Try again.</p>}
      {hasMore && <button disabled={isLoading} onClick={() => void posts.loadMore()}>Show more</button>}
    </>
  );
}
```

- Two calls at once are one request, and no entry appears twice.
- When a page fails, the ones before it stay. `loadMore()` tries it again.
- When someone publishes meanwhile, the list starts over from the first page.
- When the account or the language changes, the list empties at once and starts over.

Without a pager, `await page.next()` reads the page after this one and answers `null` after the last.

## Follow what is published

```ts
// src/live.ts
import { pb } from "./palbase";

export function newestTitle(element: HTMLElement) {
  return pb.config.content.collection("posts").orderBy("publishedAt").limit(1).watch(({ items }) => {
    element.textContent = items[0]?.title ?? "";
  });
}
```

`watch` calls you with the page now and after every publication that changes it. `watchById` follows one entry. Call the function they return when the element goes away. After a lost connection the last page stays and the watch catches up by itself.

## Test two versions of an entry

The code above stays as it is. While [an experiment](https://palbase.studio/docs/cli/content-collections#test-two-versions-of-an-entry) runs on an entry, each signed-in person gets one version of it in lists, by id, by slug and inside the entries that include it. A layout or a button of the same experiment comes from the same variant.

Count the person once the entry is on screen:

```ts
// src/reader-intro.ts
import { pb } from "./palbase";

export function introDidAppear(postId: string, eventId: string) {
  return pb.config.reportVisible("reader_intro_visible", { target: `entry:posts/${postId}`, eventId });
}
```

`watch`, `watchById` and `pager` read again when the experiment starts, ends or gets a winner. A visitor who is not signed in, a static site and a language named with `.locale()` get the published entry. [Reporting a view](https://palbase.studio/docs/web/flags#shared-trials) works as for any shared trial.

## Read on a server

A page made on a server reads as the person who asked for it. Use the client of [`palbase/web/ssr`](https://palbase.studio/docs/web/nextjs) and name the language, since a server has no page to take it from:

```ts
// src/server-blog.ts
import { createServerClient, type CookieMethods } from "palbase/web/ssr";

export async function postOf(slug: string, locale: string, cookies: CookieMethods) {
  const pb = createServerClient({ url: "https://k3xq81w4m.palbase.studio", publishableKey: "pb_k3xq81w4m_cZ8yX7wV6uT5", cookies });
  return pb.config.content.collection("posts").locale(locale).bySlug(slug);
}
```

`palbase/server` has the same `config.content.collection`. It reads with the secret key, so it also sees the collections only signed-in people may read.

## Build a static site

`snapshot()` holds every read to one state of the content, so the pages of a site agree with each other:

```ts
// build/content.ts
import type { EntryPage } from "palbase/web";
import type { PostsEntry } from "../palbase/content/types";
import { pb } from "../src/palbase";

export async function everyPost() {
  const content = await pb.config.content.snapshot();
  const posts: PostsEntry[] = [];
  for (const locale of content.locales) {
    const query = content.collection("posts").locale(locale).orderBy("publishedAt").limit(100);
    for (let page: EntryPage<PostsEntry> | null = await query.get(); page; page = await page.next()) posts.push(...page.items);
  }
  return { release: content.release, posts };
}
```

If someone publishes that collection during the build, a read fails with `release_changed`. Take a new snapshot and read again.

To rebuild a [hosted site](https://palbase.studio/docs/machines/hosting) after every publication, make a deploy hook for it and send the publications there:

```sh
HOOK_URL=$(palbase hosting:hooks:create publish --site web --json | jq -r .url)
palbase webhooks:create "$HOOK_URL" --events content.published,content.unpublished,content.restored
```

A build that fails leaves the site as it was. Fix it and run `palbase hosting:build`, or publish again.

## Let your customers edit

Your customers edit in your own app, signed in with [the account they have there](https://palbase.studio/docs/web/auth). They need no Palbase account, and the page holds no management key. You say who may do what:

```sh
palbase remote:content:access:grant --user deniz@example.com --collection posts --locale tr --role publisher -E staging
```

An `editor` saves drafts. A `publisher` also publishes, unpublishes and restores. `--shared` also lets them change the fields every language shows.

```ts
// src/panel.ts
import { PalbaseError } from "palbase/web";
import { pb } from "./palbase";

const { editor } = pb.config.content;
const posts = editor.collection("posts");

/** The collections and languages the signed-in person may edit. */
export const access = () => editor.capabilities();

export async function saveTitle(id: string, title: string) {
  const draft = await posts.get({ id, locale: "tr" });
  return posts.update({ id, locale: "tr", ifRevision: draft.revision, fields: { title } });
}

export async function publish(id: string, revision: number) {
  const review = await posts.review({ id, locale: "tr", revision });
  if (!review.ready) return review.issues;
  await posts.publish({ id, locale: "tr", revision, reviewId: review.id });
  return [];
}

export function explain(error: unknown) {
  if (error instanceof PalbaseError && error.code === "permission_denied") return "You can no longer edit this.";
  if (error instanceof PalbaseError && error.code === "revision_conflict") return "Someone else changed this. Open it again.";
  throw error;
}
```

Show the person `review.changes` before they publish. After any edit the review is refused with `review_stale` and you ask for a new one.

| Member | What it does |
|---|---|
| `editor.capabilities()` | Every collection and language the person was given, with their role. |
| `editor.resources` | The same for [texts and images](https://palbase.studio/docs/cli/remote-config#publish-a-translation) given by their key. |
| `describe({ locale })` | The fields with their types, labels and limits, and which of them the person may change. Build one form for every collection from it. |
| `list({ locale, status? })` | Drafts and published entries. `status: "missing"` lists what this language has no translation of. |
| `get` / `create` / `update` | One draft. `update` changes the fields you give and leaves the rest. |
| `preview({ id, locale })` | The draft as a reader would get it, with what keeps it from being published. |
| `review` / `publish` / `unpublish` | Publication, always with the review the person saw. |
| `history` / `restore` | Earlier versions, and publishing one again. |

The server checks the right on every call. When you take it back with `remote:content:access:revoke`, a tab that is already open cannot save or publish any more.

A call that changes something takes an `idempotencyKey`. Make one for each action of the person and send it again when an answer is lost: the work is done once.

## Errors

| Code | What to do |
|---|---|
| `permission_denied` | The person may not read or edit this. |
| `index_not_ready` | The schema has no index for this order or filter, or it is still being built. |
| `cursor_expired` | The list changed since that page. Read the first page again. A pager does it by itself. |
| `context_changed` | The account or the language changed since that page. Read the first page again. |
| `release_changed` | Something was published after the snapshot. Take a new one. |

## Related

- [Content collections in the CLI](https://palbase.studio/docs/cli/content-collections)
- [Remote Config](https://palbase.studio/docs/web/flags)
- [Webhooks](https://palbase.studio/docs/server/webhooks)
