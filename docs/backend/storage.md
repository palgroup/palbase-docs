> The full documentation index: https://palbase.studio/llms.txt

# Storage

Every project has storage: **buckets** of files. A bucket says who reads its files, who puts files in it, what it takes, and which pictures are made of every picture it gets. Your app's users can upload straight into a bucket you opened to them, with no backend between. Your backend reaches every file.

A stored file is the same object everywhere, in the browser, on iOS and Android, in your backend and on your server. Its `url` and the addresses in its `variants` are whole HTTPS addresses as plain strings, so you can keep them in your database as they are and show them later.

## Quick example

A bucket the app's users upload to, with one rendition made of every picture:

```sh
palbase storage:buckets:set photos --public --users-read users --users-write owner --user-quota 500MB \
  --types image/* --max-size 10MB --variants-file renditions.json
```

```json
[{ "name": "medium", "width": 500, "height": 500, "fit": "cover", "format": "webp" }]
```

The page uploads a file of the signed-in user, and shows what came back:

```ts
// src/photos.ts
import { createClient, picture, type StoredFile } from "palbase/web";

export const pb = createClient({ url: "https://k3xq81w4m.palbase.studio", publishableKey: "pb_k3xq81w4m_cZ8yX7wV6uT5" });

export async function addPhoto(file: File): Promise<StoredFile> {
  return pb.storage.bucket("photos").upload(file);
}

export function show(img: HTMLImageElement, photo: StoredFile): void {
  const { src, srcSet, width, height, placeholder } = picture(photo, { variant: "medium" });
  if (width && height) [img.width, img.height] = [width, height]; // the page does not move as it loads
  if (placeholder) img.style.backgroundImage = `url(${placeholder})`;
  if (srcSet) img.srcset = srcSet;
  if (src) img.src = src;
}
```

`photo.url` is the original and `photo.variants.medium` the 500 × 500 one. The same two strings come back from `pb.storage.bucket("photos").upload(data)` on [iOS](https://palbase.studio/docs/ios/storage), and on [Android](https://palbase.studio/docs/android/storage).

## Buckets

A bucket is declared, and declaring it again makes it so: from the CLI, in Studio's **Storage › Buckets**, or with `putBucket` from your code.

| Field | Default | What it says |
|---|---|---|
| `public` | `false` | Anyone may read its files by their address. A private bucket's files are read with links that end. |
| `clients` | no one | What the app's signed-in users do in it with their own token ([The app's users](#the-apps-users)). |
| `file_size_limit` | 5 GiB | The largest file it takes, in bytes: 256 GiB at most. |
| `allowed_mime_types` | any | The content types it takes; `image/*` names a family. 64 at most. |
| `variants` | none | The renditions made of every picture put in it ([Pictures](#pictures)); 16 at most. |
| `video` | none | Has every video put in it made ready to play, up to `max_resolution` ([Videos](#videos)). |

A bucket's name is a lowercase letter, then lowercase letters, digits and `-`, 2 to 63 characters. It is an ordinary string in every SDK: there is nothing to generate before you use it.

```ts
// src/modules/avatars/buckets.service.ts
import { Injectable, Palbase } from "palbase/backend";

@Injectable()
export class BucketsService {
  // A provider's onStart() runs at boot, before the app serves: the bucket
  // is as this code says on every machine that runs it.
  async onStart(): Promise<void> {
    await Palbase.storage.putBucket({
      path: { bucket: "avatars" },
      body: {
        public: true,
        file_size_limit: 5 * 1024 * 1024,
        allowed_mime_types: ["image/*"],
        clients: { read: "users", write: "owner" },
        variants: [
          { name: "thumb", width: 128, height: 128, fit: "cover", format: "webp", quality: 80 },
          { name: "large", width: 1024, height: 0, fit: "inside", format: "jpeg", quality: 0 },
        ],
      },
    });
  }
}
```

A declaration that cannot be honoured is refused here (`400`), not at the first upload. One that leaves `clients`, `video` or `moderation` out keeps what the bucket has.

**Two people changing one bucket.** Every change of a bucket's rules gives it another `revision`. Send the one you read in `If-Match`, and a change someone else made meanwhile is refused (`412 bucket_changed`) rather than written over. Studio and the CLI do this by themselves, and `palbase storage:buckets:set … --dry-run` says what would change before anything does.

`GET /storage/buckets` lists the project's buckets, `GET /storage/buckets/{bucket}` reads one, and `DELETE /storage/buckets/{bucket}` deletes an **empty** bucket. One that still holds files is refused with `409 bucket_not_empty`, so no file goes by surprise.

## The app's users

A new bucket lets no user in. `clients` opens it to the people signed in to your app:

| Field | Values | What it says |
|---|---|---|
| `read` | `none`, `owner`, `users` | Which files a user reads with their own token: none, their own, or every file in the bucket. |
| `write` | `none`, `owner` | With `owner` a user adds, replaces and deletes files of their own, and nobody else's. |
| `guests` | `false`, `true` | Whether the same goes for users who have not signed up ([anonymous sign-in](https://palbase.studio/docs/auth/overview)). |
| `max_bytes_per_user` | 1 GiB when absent | The most one user's files take in the bucket. |

- **A user's files are at paths under their own ID** (`<user id>/…`). Without a path the file gets one no other has. A path under someone else's ID is refused.
- **A user lists their own files only**, also where they may read every file.
- **Whose a file is stays private.** A user who reads another user's file is not told its path or its owner.
- **A user does not replace a file your backend put under their ID**, unless it was stored as theirs (`ownerId`).
- **Each file counts as 4 KiB at least**, however small, so a quota also bounds how many there are. What a user deletes makes room at once.
- **When a user is deleted**, their files go with them.

When you need a decision for each file, use an [upload route](https://palbase.studio/docs/backend/direct-uploads#upload-routes): your code sees the file before it is kept, and can refuse it.

## A stored file

| Field | What it is |
|---|---|
| `ref` | `{ objectId, version }`: one version of a file, wherever it is moved. Keep it to ask about the file later. It opens nothing by itself. |
| `bucket`, `path` | Where it is. |
| `url` | Where anyone reads it, for as long as the file is there and its bucket public. `null` in a private bucket. |
| `variants` | Where anyone reads each rendition: `variants.medium` is a string. Empty in a private bucket. |
| `variantDetails` | What each rendition is: `width`, `height`, `size`, `contentType`. |
| `size`, `contentType` | Its bytes, and the type they were read as. |
| `checksum` | The bytes' SHA-256, hex. |
| `width`, `height`, `thumbhash` | A picture's size as it is seen, and its placeholder. |
| `video` | How far a video is made ready to play, and where it plays ([Videos](#videos)). Absent for what is no video. |
| `ownerId` | The user it belongs to, if any. |
| `createdAt`, `updatedAt` | When a file was first stored at the path, and when its bytes or path last changed. |

A file's address names one version of it, and the bytes behind it never change. A replaced file has another address; the old one stops answering. A rendition's address names how it was made, so changing the bucket's `medium` leaves the addresses you already stored as they were.

## Large files

Every SDK sends a file over 16 MiB in parts, with the `upload` you already call: from the app, from your backend, to a signed URL, to an `@Upload` route and with `palbase storage:cp`.

| When | What happens |
|---|---|
| The connection breaks or changes | It costs the part that was on its way. The upload waits and goes on by itself. It gives up when nothing could be sent for five minutes. |
| The same file is sent again | It goes on from what was sent, for six days. |
| The app was closed | An iPhone or Android app goes on by itself once it is opened. In a browser the person picks the file again. |
| The last answer was lost | Nothing is stored twice: one file, one [event](#reacting-to-storage-events), charged once. |
| Nobody comes back to it | What was sent is deleted after six days. It is never charged. |

`onProgress` says how much was sent, and an `UploadControl` pauses, resumes or cancels an upload: on [the web](https://palbase.studio/docs/web/uploads#large-files), [iOS](https://palbase.studio/docs/ios/storage#large-files) and [Android](https://palbase.studio/docs/android/storage#large-files).

- **Say how large a file may be.** A bucket takes 5 GiB when it does not say, and up to 256 GiB when it does: `file_size_limit`, or `--max-size 20GB` from the CLI. What a user may keep in it is `max_bytes_per_user`.
- **An unfinished upload takes room** in the user's quota until it is done, cancelled or given up. One user has at most 100 unfinished uploads at once, of 256 GiB together, and a visitor who did not sign in as many. A project has at most 10,000. The next one answers `429 too_many_uploads`.
- **A page with a `Content-Security-Policy`** adds `https://cdn.palbase.studio` to `connect-src`: the parts go there.

## Links to private files

A private file has no address of its own. Ask for a link when somebody may see it:

```ts
// src/documents.ts
import type { FileRef } from "palbase/web";
import { pb } from "./photos";

/** A page of documents, opened with one request: null for one that is gone, or not this user's to read. */
export async function open(refs: FileRef[]): Promise<(string | null)[]> {
  const links = await pb.storage.links(refs);
  return links.map((l) => l?.url ?? null);
}
```

- **One request opens up to 100 files**, each with its renditions, in the order you asked.
- **A user gets links to what the bucket lets them read.** Any other file is `null`, the same as one that is not there.
- **`expiresIn` is the longest a link lives**, an hour at most when a user asked for it and 7 days when your backend did. It may end up to a quarter of that sooner: links the same reader asks for within the same quarter end together and are the same address. Asked for 300 seconds, a link lives between 225 and 300. `expiresAt` says when.
- **A link ends early**, within a minute, when the file is replaced, deleted, moved to another bucket or given to another user, when the bucket stops letting that user read, and when the user's session ends.
- **`revokeLinks()`** ends every link of a file given out until now.
- **A file that is not there and one the caller may not have get the same answer**, `404 object_not_found` (`storageFailure` says `not_found`): a user learns nothing about another's files.
- **When a link has ended** the address answers `403 link_expired`: ask for a new one with the same `ref`. It answers `404` once that version of the file is gone. An address without a link answers `404` too, as if there were no file.

Whoever holds a link reads the file, so your backend asks only for the files its caller may see.

## In your backend

`Storage` from `palbase/backend` works on the project's files with no key in your code. Each call answers `{ data, error, status }` and never throws for the platform's sake: a refusal is its `error` (`{ code, message }`), and a platform that could not be reached is `status: 0`.

| Call | What it does |
|---|---|
| `Storage.bucket(name).upload(path, file, { contentType?, upsert?, ownerId?, outputs? })` | Stores the file. Without `upsert` it only creates: a file already there is `409 already_exists`. |
| `.download(path)` | The file's bytes, as a `Blob` |
| `.list(prefix?, { limit?, offset? })` | Its files whose path starts with `prefix`, newest first (100 when no `limit`) |
| `.remove(paths)` | Deletes each, in order; the first refusal ends it |
| `.move(from, to)`, `.copy(from, to)` | Within the bucket |
| `Storage.links(refs, { expiresIn? })` | Links to up to 100 files, `"1h"` when absent and `"7d"` at most |
| `Storage.file(ref).get()` | The file, wherever it was moved |
| `Storage.file(ref).links({ expiresIn? })`, `.revokeLinks()` | One file's links, and the end of all of them |
| `Storage.file(ref).output(recipe)`, `.outputs()` | A picture made of it now, and those it was asked for |
| `Storage.file(ref).prepareVideo()`, `.setCaptions(language, webvtt)`, `.plays()` | A [video](https://palbase.studio/docs/backend/videos) made ready, its captions, and how it played |
| `Storage.file(ref).block({ reason? })`, `.unblock()`, `.dismissReports()`, `Storage.reports()` | [What people reported](https://palbase.studio/docs/backend/videos#reports-and-closing-a-file), and closing a file |
| `Storage.file(ref).delete()` | Deletes this version, and no later one |
| `Storage.capabilities()` | What the project's storage serves, and its limits |

```ts
// src/modules/avatars/avatars.service.ts
import { Injectable, Storage } from "palbase/backend";

export interface Avatar {
  url: string | null;
  thumb: string | undefined;
}

@Injectable()
export class AvatarsService {
  /** Stores the picture as the user's: it goes when they are deleted. The addresses are plain strings, to keep as they are. */
  async save(userId: string, png: Blob): Promise<Avatar> {
    const { data, error } = await Storage.bucket("avatars").upload(`${userId}/avatar.png`, png, { contentType: "image/png", upsert: true, ownerId: userId });
    if (!data) throw new Error(`the avatar was not stored: ${error?.message}`);
    return { url: data.url, thumb: data.variants.thumb };
  }
}
```

`Storage.buckets.<name>` is the same bucket with its renditions' names in the type, once `palbase/palbase-env.d.ts` declares them. From any other server the calls are on `createServer({ url, secretKey }).storage` (`bucket`, `file`, `links`), and they throw a `PalbaseError` where these answer an `error`.

## Pictures

### Renditions of every picture

A bucket's `variants` are made of every picture put in it, inside the upload, and kept beside the original:

| Field | Values | When absent |
|---|---|---|
| `name` | a lowercase letter, then lowercase letters, digits and `_` (32 at most) | — |
| `width`, `height` | pixels, 8192 at most; `0` derives one from the other and the picture's shape | — |
| `fit` | `cover` fills the box and crops; `contain` and `inside` keep the whole picture inside it (`inside` never enlarges) | `inside` |
| `aspect` | a width and a height, `"16:9"`: works out the side left out, and fills it (`cover`) | the picture's |
| `crop` | the part used, in shares of the picture: `{ x, y, width, height }`, each 0 to 1 | all of it |
| `focus` | what a filled box keeps in sight, `{ x, y }` in the same shares | the middle |
| `format` | `jpeg`, `png`, `webp` | `jpeg`, or `webp` with `motion: "keep"` |
| `quality` | 1 to 100 for jpeg and webp | the format's own |
| `motion` | `keep`: a moving GIF or WebP keeps moving, as a WebP | its first frame, still |

What comes out is upright, in the right colours, and without where it was taken: a phone's rotation is applied, a wide colour profile is converted, and location and camera data are left out. Transparency is kept in `png` and `webp`. HEIC, JPEG, PNG, GIF and WebP pictures are read.

A copy carries the original's renditions with it. Changing a bucket's `variants` is for later uploads; a file already there gets the new one when you ask for it, as below.

### A size nobody asked for in advance

Ask a stored file for a picture, and keep using the one original. An event's poster is shown whole on its own page and square in a list. Months later a banner needs a third size, and nobody uploads anything again:

```ts
// src/poster.ts
import type { StoredFile } from "palbase/web";
import { pb } from "./photos";

/** The poster as it is uploaded: its own shape, and a square one made with it. */
export async function addPoster(file: File): Promise<StoredFile> {
  return pb.storage.bucket("posters").upload(file, {
    outputs: [{ name: "square", width: 600, aspect: "1:1", focus: { x: 0.5, y: 0.2 }, format: "webp" }],
  });
}

/** The banner, asked for when it is first needed. */
export async function banner(poster: StoredFile): Promise<string | null> {
  const output = await pb.storage.file(poster.ref).output({ name: "banner", width: 1600, aspect: "16:9", format: "webp" });
  if (output.state === "failed") throw new Error(`the banner was not made: ${output.errorCode}`);
  return output.url;
}
```

- **Made once.** The same recipe asked for again, by however many people at once, is the same picture at the same address. It is made and counted once.
- **`output()` waits** up to two minutes. A picture still `preparing` after that is made all the same: `file(ref).outputs()` says when it is `ready`, or why it `failed`. Your backend gets `file.output.ready` too.
- **With a `name`** the file's own `variants` have it from then on. `{ variant: "medium" }` asks for a rendition the bucket declares now, for a file stored before it did.
- **An upload takes up to 8** `outputs`, and a file has up to 32 in all.
- **Who may ask** is who may write the file: its owner where the bucket lets users write, and your backend.

### Showing it

`picture(file, { variant?, width?, links? })` from `palbase/web` reads the file you stored and gives an `<img>` its `src`, a `srcSet` of every size of the same shape for the browser to choose from, the `width` and `height` that keep the page still, and a `placeholder` drawn from the file's `thumbhash`. It makes no request. Give it a private file's `links`. iOS and Android have the same call.

## Videos

A video from a phone is large, in a format some players do not read, and one size for every connection. Tell the bucket once, and every video put in it from then on is made ready to play:

```sh
palbase storage:buckets:set clips --public --users-read users --users-write owner --video 1080
```

It is uploaded as any other file, and its `video` says how far it is, where it plays and which MP4 to download. Its cover is among the file's `variants`, as `cover`. There is a player for it on the web, iOS and Android, with captions, a feed and videos kept on the phone: [Videos](https://palbase.studio/docs/backend/videos).

## Keeping a file in a table

Keep what a file answered with: its `url` strings for a public file, its `ref` for a private one. `fileRef()` is the column that holds a reference:

```ts
// src/db/public.ts
import { defineSchema, defineTable, fileRef, ownedByUser, policy, uuid, type TablesOf } from "palbase/backend";

export const contracts = defineTable("contracts", {
  columns: { id: uuid().primaryKey().defaultRandom(), owner: ownedByUser(), file: fileRef().notNull() },
  policies: (p) => [policy("the owner reads").for("select").using(p.col("owner").eq(p.auth.uid()))],
});

const schema = defineSchema("public", { tables: [contracts] });
export default schema;

declare module "palbase/backend/env" {
  interface Tables extends TablesOf<typeof schema> {}
}
```

```ts
// src/modules/contracts/contracts.service.ts
import { Database, Injectable, NotFound, Storage, storageFailure } from "palbase/backend";

@Injectable()
export class ContractsService {
  /** The row decides who sees the file; the reference alone opens nothing. */
  async open(id: string): Promise<{ url: string; expiresAt: string | null }> {
    const [row] = await Database.public.contracts.findMany({ where: { id }, limit: 1 });
    if (!row) throw new NotFound("No such contract", "no_contract");
    const links = await Storage.file(row.file).links({ expiresIn: "5m" });
    if (storageFailure(links) === "not_found") throw new NotFound("This file was deleted or replaced", "file_gone");
    if (!links.data) throw new Error(`the contract could not be opened: ${links.error?.message}`);
    return { url: links.data.url, expiresAt: links.data.expiresAt };
  }
}
```

- **The reference names one version.** When the file is replaced, the old reference is `not_found`: it never opens what came after it.
- **No foreign key reaches Storage.** Delete the file (`Storage.file(ref).delete()`) where you delete the row.

### A file several people may open

Let [Access](https://palbase.studio/docs/access/overview) say who sees the row. The service above stays as it is: whoever may not see the row gets the 404 of a contract that is not there, and Storage is never asked.

```text
// src/db/access.schema
type contract
  table contracts
  relation owner: user from owner
  relation reader: user
  permission view = owner + reader
```

```ts
// src/db/public.ts
import { defineSchema, defineTable, fileRef, ownedByUser, policy, uuid } from "palbase/backend";

export const contracts = defineTable("contracts", {
  columns: { id: uuid().primaryKey().defaultRandom(), owner: ownedByUser(), file: fileRef().notNull() },
  policies: (p) => [policy("who may view it reads").for("select").using(p.can("view"))],
});

export default defineSchema("public", { tables: [contracts] });
```

A list needs one statement and one request to Storage, however many files it has: `Storage.links(rows.map((row) => row.file))`.

Whoever loses their place may still hold a link. End it with the place:

```ts
// src/modules/contracts/sharing.service.ts
import { Database, Injectable, NotFound, Storage, storageFailure, type UserT } from "palbase/backend";

@Injectable()
export class SharingService {
  async stop(id: string, reader: string, user: UserT): Promise<void> {
    const [row] = await Database.public.contracts.findMany({ where: { id, owner: user.id }, limit: 1 });
    if (!row) throw new NotFound("No such contract", "no_contract");
    // Committed on its own, before the links end: no request can find the old place and hand out a new link.
    await Database.$asService().$atomic((db) => db.$access.revoke({ type: "contract", id }, "reader", reader));
    const ended = await Storage.file(row.file).revokeLinks();
    if (ended.error && storageFailure(ended) !== "not_found") throw new Error(`the links were not ended: ${ended.error.message}`);
  }
}
```

- **Every link of the file ends**, the other readers' too: their screens ask for new ones.
- **A request already under way** when the place is taken may still answer with a link. Give links the few minutes a screen needs (`expiresIn: "5m"`), and that one ends by itself.

## When a call is refused

`storageFailure(error)` says what a refusal means, in the same words in every SDK, so that your code need not know each code. In a backend it reads the answer: `storageFailure(answer)`.

| `storageFailure` | What it means | What to do |
|---|---|---|
| `denied` | Signed out, a bucket that lets no one in, or a signed URL that no longer holds | Sign in, or ask your backend for another URL |
| `expired` | A link that ended, or an upload that took too long | Ask for another |
| `not_found` | No such file, that version is gone, or it is not this user's to have | Drop it, or read it again |
| `conflict` | Something else is there, or it changed meanwhile | Read it again and decide |
| `too_large` | The file, the user's room or the project's plan has no place for it | Tell the user |
| `temporary` | The same request can succeed later | Wait and send it again, an upload with its key |
| `unsupported` | A type the bucket does not take, a picture asked of a file that is none, or a call the project's storage does not know | Tell the user, or do without |
| `invalid` | A picture that cannot be read, or a request that is wrong as it is | Try another file, or fix the code |

An upload that failed can be sent again with the same `idempotencyKey`: it is stored once, at one path, however many times it is sent. In a browser and on a server `bucket(name).upload` sends it again by itself, up to three times in all, when storage was busy or the connection dropped, and a file read from a stream is sent once. On a phone the app decides when to send it again: the SDK sends a file once.

## Every way a file is read

| Address | Who may read it | Where it comes from |
|---|---|---|
| `https://cdn.palbase.studio/<ref>/files/…` | Anyone, while its bucket is public. A video's, or a file's over 25 MiB, ends in `?t=public` | `url`, `variants` |
| `https://cdn.palbase.studio/<ref>/files/…?t=…` | Whoever holds the link, until it ends | `links` |
| `https://<ref>.palbase.studio/storage/public/{bucket}/{path}` | Anyone, while its bucket is public | Nothing to make. It reads whatever is at the path now, and `?variant=thumb` a rendition. |
| `https://cdn.palbase.studio/<ref>/signed/{bucket}/{path}?…&sig=…` | Whoever holds the URL, until it expires (7 days at most) or the file is replaced. It cannot be taken back: use `links` where it may have to be. A video's, or a file's over 25 MiB, has the shape of the row above. | `createSignedUrl` |
| `GET /storage/buckets/{bucket}/objects/{path}` | Your backend with the secret key, and a user the bucket lets read | — |

Use the addresses as they are given: adding or editing a query field makes them open nothing. In a URL that names a path, the path is **one** percent-encoded segment: `a/b.jpg` is `a%2Fb.jpg`.

An AI chat message holds to the same: a client attaches only a public bucket's file, and a private one is attached by your server ([AI](https://palbase.studio/docs/backend/ai)).

## The CDN

Every file is read at `cdn.palbase.studio`, a public one and a private one's link alike, whatever its size: a picture, a PDF, a video of several gigabytes. Its bytes are kept near whoever reads it and read again there, and a player that jumps into a video is sent the part it jumps to.

- **Who may read is asked every time.** A private file's bytes may be near the reader, but its link opens them only while your project says so. A link that ends or is taken back, a file deleted or replaced and a bucket made private stop opening within a minute, and a download under way is cut off within that minute too.
- **A long download outlasts its link.** One that began while the link was good goes on to its end after the link's time has passed. Taking the link back does stop it.
- **A public file is kept for 60 seconds**, browsers included, and then asked for again. Palbase has the CDN drop its copy sooner when the file changes. A refusal is never kept.
- **A video read by its path is redirected.** `/storage/public/…` and a signed URL at a domain of your own answer a video, or a file over 25 MiB, with a `302` to its address at the CDN. The addresses `url`, `variants`, `links` and `createSignedUrl` give are read with no redirect.
- **No credential.** `GET` and `HEAD` alone, and no key or token sent there is read.
- **What is counted.** A private file, a video and a file over 25 MiB count in full each time they are read, as [files through the CDN](https://palbase.studio/docs/getting-started/usage-and-limits#what-is-metered). Any other public file counts only when the CDN asks your project for it: a read answered from its copy is free.

## With the storage contract

`Palbase.storage` is the client generated from storage's contract, for what the calls above do not cover: headers, streams, and each operation by its name. `createServer(…).storage` has the same calls. Its answers use the contract's own names (`content_type`, `created_at`).

### Writing an object

`putObject` stores its body at the path, replacing what is there.

```ts
// src/modules/reports/reports.service.ts
import { Injectable, Palbase } from "palbase/backend";

@Injectable()
export class ReportsService {
  async publish(month: string, csv: string) {
    const written = await Palbase.storage.putObject({
      path: { bucket: "reports", path: `monthly/${month}.csv` },
      headers: { "If-None-Match": "*" }, // create only: an object already there is 412
      body: csv,
      contentType: "text/csv",
    });
    return written.data; // the StorageObject: path, size, content_type, checksum_sha256 …
  }
}
```

- **Its type is sniffed from the bytes**, not taken from `contentType`, which is used only when the bytes cannot tell (HEIC, say). The bucket's ceiling and its types are enforced while the bytes stream in (`413 payload_too_large`, `415 unsupported_media_type`).
- **`owner_id`** ties the file to a user. Use a stable user ID. Once Storage processes a deletion, it removes that user's files and refuses new writes with the same owner ID. It retains a project-specific fingerprint of the erased ID until the project is purged.
- **`If-None-Match: *`** creates only (`412 object_exists`); **`X-Checksum-Sha256`** (hex) refuses bytes that do not match (`400 checksum_mismatch`), keeping nothing.
- **A picture** gets its `width`, `height`, a `thumbhash` placeholder and the bucket's renditions, made inside the upload — the object answered is complete.
- **It emits `file.uploaded`** to the project's webhook ([Webhooks](https://palbase.studio/docs/server/webhooks)).

A route of a `palbase/backend` app reads its body as JSON, a megabyte by default, so a client's file does not come through your backend to get here: the client PUTs it straight to storage at a URL your backend signed. See [Direct Uploads](https://palbase.studio/docs/backend/direct-uploads).

### Reading an object

`getObject` answers the bytes as the `Response` itself, so a large file is never read into memory unless you do so:

```ts
// src/modules/reports/download.service.ts
import { Injectable, NotFound, Palbase } from "palbase/backend";

@Injectable()
export class DownloadService {
  async text(path: string): Promise<string> {
    const reply = await Palbase.storage.getObject({ path: { bucket: "reports", path } });
    if (reply.status === 304 || !reply.data) throw new NotFound(`no report at ${path}`);
    return reply.data.text();
  }

  async thumbnail(path: string): Promise<ArrayBuffer> {
    const reply = await Palbase.storage.getObject({ path: { bucket: "avatars", path }, query: { variant: "thumb" } });
    if (reply.status === 304 || !reply.data) throw new NotFound(`no avatar at ${path}`);
    return reply.data.arrayBuffer();
  }
}
```

A missing object is a `404` refusal (a `PalbaseError`). `Range` (one byte range, answered `206`) and `If-None-Match` (answered `304`, with no body) are honoured, and `headObject` reads the headers without the bytes. A read with the secret key names the object's owner in `X-Owner-Id`; a public or signed URL never does. What is served is made inert — `nosniff`, a sandboxing CSP, and a download for any type a browser does not render safely — and every read that reaches storage counts toward the project's egress ([The CDN](#the-cdn)).

### Many transfers at once

A project has room for 512 downloads and at least 70 uploads under way at the same time, up to 256 uploads when the files are small. An upload that finds large files in its way waits for its turn, 30 seconds at most.

Past that room Storage answers `429 rate_limited` with `Retry-After`: wait that many seconds and send the request again, an upload with the same `Idempotency-Key`. A download counts until it is read to its end or its connection is closed, so cancel the ones you no longer need. The room is your project's own, so another project's transfers seldom slow yours. When Storage itself has no room left, an upload gets the same `429` and a download `503 storage_unavailable`, both with `Retry-After`.

### Listing, copying, moving, deleting

```ts
// src/modules/reports/archive.service.ts
import { Injectable, Palbase } from "palbase/backend";
import { pages } from "palbase/server";

@Injectable()
export class ArchiveService {
  /** Every report of a year, newest first, a page at a time. */
  async year(year: string): Promise<string[]> {
    const paths: string[] = [];
    for await (const page of pages((cursor) =>
      Palbase.storage.listObjects({ path: { bucket: "reports" }, query: { prefix: `monthly/${year}-`, limit: 1000, cursor } }),
    )) {
      paths.push(...page.objects.map((o) => o.path));
    }
    return paths;
  }

  async retire(path: string): Promise<void> {
    await Palbase.storage.moveObject({ path: { bucket: "reports" }, body: { from: path, to: `retired/${path}` } });
  }

  async duplicate(path: string, to: string): Promise<void> {
    await Palbase.storage.copyObject({ path: { bucket: "reports" }, body: { from: path, to, overwrite: true } });
  }

  async remove(path: string): Promise<void> {
    await Palbase.storage.deleteObject({ path: { bucket: "reports", path } });
  }
}
```

Both move and copy refuse an existing destination (`409 object_exists`) unless you set `overwrite: true`.

- **A move** keeps both fields of `ref` and changes the path. Overwriting a destination retires the object previously there. A move emits `file.moved`.
- **A copy** writes the original's bytes and renditions at the destination. A new destination gets its own `object_id`. An overwrite keeps the destination's `object_id` and increments its version. A copy emits `file.uploaded`.
- **A delete** removes the object and its renditions from the API and emits `file.deleted`. A subsequent upload at that path gets a new `object_id`.

## A file deleted by mistake

A deleted object is gone from the API at once: no call lists, reads or serves it, and a public file's copy at the CDN lapses within 60 seconds. Palbase keeps its bytes and what it was (its bucket, path and type) for **7 days**, and within them **support can put it back** where it was: write to support with the project and the path, or the folder, and roughly when. What comes back is the latest file deleted at each path, unless a file is there now, its bucket is gone, or its bucket was private then and is public now. Any other setting of the bucket may have changed since.

Kept is what your project deleted, and only that. These are never brought back:
- the earlier bytes an overwrite replaced, whether by an upload, a copy or a move onto a taken path;
- a deleted user's files (`owner_id`) and a deleted project's, because those deletions are erasures.

Seven days after a file's deletion its bytes are gone, and what it was leaves the platform's own backups within three weeks. Putting a file back emits no event.

## Reacting to storage events

Handle a file event with `@On("file.uploaded")` in a `palbase/backend` app ([Event Hooks](https://palbase.studio/docs/backend/hooks)). On another server, verify the delivery with `palbase/server` ([Webhooks](https://palbase.studio/docs/server/webhooks)).

| Event | `event.data` |
|---|---|
| `file.uploaded`, `file.deleted` | `{ bucket, path, size, content_type, owner_id }` |
| `file.moved` | `{ bucket, from, to, owner_id }` |
| `file.output.ready` | `{ bucket, path, owner_id, output_id, names, content_type, size, width, height }`: a picture asked of a stored file can be read, or a video's cover moved |
| `file.video.playable`, `file.video.ready` | `{ bucket, path, owner_id, duration, width, height, has_audio }`: a [video](#videos) plays, and then has all its qualities and its MP4 |
| `file.video.failed` | `{ bucket, path, owner_id, error_code, playable }`: a video will not play, or with `playable` stays in the one quality it has |
| `file.video.transcribed` | `{ bucket, path, owner_id, language, error_code }`: what is said in a video is [written down](https://palbase.studio/docs/backend/videos#captions-by-themselves) in `language`, `null` where nothing is said, or is not, and `error_code` says why |
| `file.reported` | `{ bucket, path, owner_id, reason, reports }`: a person [reported a file](https://palbase.studio/docs/backend/videos#reports-and-closing-a-file), one of `reports` who did |
| `file.blocked`, `file.unblocked` | `{ bucket, path, owner_id }`: a file was closed to everybody, with the `reason` that was given, and opened again |

The signed `event.metadata.storage.ref` identifies the affected file within the project. Compare both `object_id` and `version` with the reference you saved. Keep the version as a decimal string to preserve its precision. A delayed deletion can arrive after a new upload has taken the same path. Only clear a record that still matches the deleted reference. Moves can arrive out of order, so check the current destination before updating a saved path.

Deduplicate deliveries by `event.id`. When present, `event.metadata.storage.upload_id` links an upload to the application's decision. Copies, moves and deletes have no upload attempt.

## From the CLI

```sh
palbase storage:buckets:set avatars --public --max-size 5MB --types image/*
palbase storage:buckets:set clips --users-read owner --users-write owner --user-quota 2GiB --dry-run
palbase storage:buckets:set clips --video 1080                  # every video put in it is made ready to play
palbase storage:buckets:set clips --moderation report           # and looked at: what is found waits for you
palbase storage:buckets:list
palbase storage:cp ./avatar.png avatars:users/42/avatar.png   # up; bucket:path names a file
palbase storage:cp avatars:users/42 ./backup -r                # down, every file under the prefix
palbase storage:ls avatars:users/
palbase storage:files:get avatars:users/42/avatar.png           # its addresses, its renditions, and why one was not made
palbase storage:files:video clips:users/42/tatil.mov --cover-at 2.5 # one that was there before, or another cover
palbase storage:plays clips --days 7                            # how its videos played
palbase storage:reports                                         # what was reported, and nobody has decided on
palbase storage:files:block clips:users/42/tatil.mov            # closed to everybody at once; storage:files:unblock opens it
palbase storage:url documents:invoices/7.pdf --expires 600      # a signed download URL
palbase storage:capabilities                                    # what the project's storage serves
palbase storage:rm avatars:tmp/ -r
```

What `storage:buckets:set` is not given stays as it was; a new bucket is private, closed to the app's users, takes any type, keeps its videos as they are (`--video off`), has nobody look at its files (`--moderation off`) and has no renditions until `--variants-file` gives them. The change goes onto the rules it read, so one made by someone else meanwhile is refused and not written over. With `--json` a refusal carries its `failure`, in the words of the table above. `storage:buckets:delete` removes an empty bucket only. See the [CLI reference](https://palbase.studio/docs/cli/reference#storage).

## Related

- [Direct Uploads](https://palbase.studio/docs/backend/direct-uploads) — when your backend decides about each upload
- [Web Uploads](https://palbase.studio/docs/web/uploads), [iOS](https://palbase.studio/docs/ios/storage), [Android](https://palbase.studio/docs/android/storage) — the app's side
- [Server SDK Overview](https://palbase.studio/docs/server/overview) — calls, refusals, retries and paging
- [Event Hooks](https://palbase.studio/docs/backend/hooks) — `@On("file.uploaded")` in your backend
