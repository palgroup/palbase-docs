> The full documentation index: https://palbase.studio/llms.txt

# Uploads

A browser sends a file straight to the project's storage, never through your machine. Who decides about it is up to you:

- **The bucket's rule.** A bucket opened to the app's users takes a signed-in user's file with `pb.storage.bucket(name).upload(file)`, and no backend is involved. This page's quick example.
- **A signed upload URL.** Your backend grants one upload, with its path, size and owner, and the browser sends the file to it with `pb.storage.upload(file, { to: url })`. See [A URL your backend signed](#a-url-your-backend-signed).
- **An upload route.** The app calls your backend's route with the file, storage asks the route first, and your code can refuse what arrived. See [An upload route](#an-upload-route).

Whichever way it came, the file answered is the same object, and the same one [iOS](https://palbase.studio/docs/ios/storage), [Android](https://palbase.studio/docs/android/storage) and your [backend](https://palbase.studio/docs/backend/storage) have.

## Quick example

Open the bucket to the app's users once, in Studio's **Storage › Buckets** or from the CLI:

```sh
palbase storage:buckets:set photos --public --users-read users --users-write owner --user-quota 500MB --types image/* --max-size 10MB
```

The browser uploads, and shows what came back:

```ts
// src/lib/palbase.ts
import { createClient } from "palbase/web";

export const pb = createClient({ url: "https://k3xq81w4m.palbase.studio", publishableKey: "pb_k3xq81w4m_cZ8yX7wV6uT5" });
```

```ts
// src/photos.ts
import { picture, storageFailure, type StoredFile } from "palbase/web";
import { pb } from "./lib/palbase";

export async function addPhoto(file: File): Promise<StoredFile | string> {
  try {
    return await pb.storage.bucket("photos").upload(file);
  } catch (e) {
    if (storageFailure(e) === "too_large") return "This photo is too large, or you are out of space.";
    if (storageFailure(e) === "denied") return "Sign in to add a photo.";
    throw e;
  }
}

export function show(img: HTMLImageElement, photo: StoredFile): void {
  const { src, srcSet, width, height, placeholder } = picture(photo);
  if (width && height) [img.width, img.height] = [width, height];
  if (placeholder) img.style.backgroundImage = `url(${placeholder})`;
  if (srcSet) img.srcset = srcSet;
  if (src) img.src = src;
}
```

`photo.url` and `photo.variants.<name>` are whole HTTPS addresses, plain strings. Save them in your database with the record they belong to, and use them later as they are.

## A bucket's files

`pb.storage.bucket(name)` is one bucket as the signed-in user sees it. The name is any string, chosen as the page runs. What each call may do is the bucket's [`clients` rule](https://palbase.studio/docs/backend/storage#the-apps-users).

| Call | What it does |
|---|---|
| `upload(file, options?)` | Stores a file of the user's own. A `File`, a `Blob` or bytes. |
| `list({ prefix?, limit?, cursor? })` | The user's own files, newest first, a page at a time: `{ files, nextCursor }`. The last page has no `nextCursor`. `prefix` is matched from the start of the path, the user's ID included (`<user id>/2026/`). |
| `delete(path)` | Deletes the user's own file at a path |

| `upload` option | What it does |
|---|---|
| `path` | Where it goes, under the user's own ID (`<user id>/avatar.jpg`). A file already there is replaced. Without it the file gets a path no other has. |
| `createOnly` | Refuses to replace a file. |
| `contentType` | Used only where the bytes cannot say what they are (HEIC). A `File` brings its own. |
| `outputs` | Pictures to make with it, beside the bucket's renditions: 8 at most ([Pictures](https://palbase.studio/docs/backend/storage#pictures)). |
| `coverAt` | The second of a video its cover shows ([Videos](https://palbase.studio/docs/backend/videos)). |
| `idempotencyKey` | The same key for the same file sent again: it is stored once, at one path. |
| `checksumSha256` | The bytes' SHA-256 in hex. Bytes that do not match are refused. |
| `onProgress` | Told `{ loaded, total }` as the bytes go: from zero, and only more. |
| `control` | An `UploadControl` that pauses, resumes or cancels it. |
| `signal` | An `AbortSignal` that stops it. What was sent of a [large file](#large-files) stays for the next try. |

`upload` sends the file again by itself, up to three times in all, when storage was busy or the connection dropped, and it is stored once.

## Large files

A file over 16 MiB goes in parts, with nothing to change in your code. A connection that breaks costs one part, and the same file sent again goes on from what was sent: after an error, and also when the page was closed and the person picked the file again, for six days.

Follow it and steer it with two options, which a [signed URL](#a-url-your-backend-signed) and an [upload route](#an-upload-route) take too:

```ts
// src/video.ts
import { storageFailure, UploadControl, type StoredFile } from "palbase/web";
import { pb } from "./lib/palbase";

/** One is for one upload: the page's buttons call its pause(), resume() and cancel(). */
export const control = new UploadControl();

/** null: not now. Offer to send it again: it goes on from where it stopped. */
export async function addVideo(video: File, bar: HTMLProgressElement): Promise<StoredFile | null> {
  try {
    return await pb.storage.bucket("videos").upload(video, {
      control,
      onProgress: ({ loaded, total }) => { bar.value = loaded / total; },
    });
  } catch (e) {
    if (control.cancelled || storageFailure(e) === "temporary") return null;
    throw e;
  }
}
```

- **`cancel()` leaves nothing behind.** What was sent is deleted, and `upload` rejects with the code `upload_cancelled`. A `signal` only stops waiting: the next try goes on.
- **A file of 16 MiB or less goes in one request.** `pause()` does not hold it once it is on its way; `cancel()` ends it.
- **A page with a `Content-Security-Policy` of its own** adds `https://cdn.palbase.studio` to `connect-src`: the parts go there.
- **The bucket says how large.** Without a size limit it takes 5 GiB, and up to 256 GiB when it names one ([Large files](https://palbase.studio/docs/backend/storage#large-files)).

```ts
// src/library.ts
import type { StoredFile } from "palbase/web";
import { pb } from "./lib/palbase";

/** Every file the user has in the bucket, a page at a time. */
export async function* library(bucket: string): AsyncGenerator<StoredFile[]> {
  let cursor: string | undefined;
  do {
    const page = await pb.storage.bucket(bucket).list({ limit: 50, ...(cursor ? { cursor } : {}) });
    yield page.files;
    cursor = page.nextCursor;
  } while (cursor);
}
```

## One file

Keep a file's `ref`, `{ objectId, version }`, to ask about it later. `pb.storage.file(ref)` is that version of it, wherever it was moved:

```ts
// src/files.ts
import type { FileRef, StoredFile } from "palbase/web";
import { pb } from "./lib/palbase";

/** A private file's address, for a quarter of an hour at most. Ask again once it ends. */
export async function open(ref: FileRef): Promise<string> {
  const { url } = await pb.storage.file(ref).links({ expiresIn: 900 });
  return url;
}

/** Ends every link of the file given out until now. The file stays, and its owner may ask for another link. */
export async function stopSharing(ref: FileRef): Promise<void> {
  await pb.storage.file(ref).revokeLinks();
}

/** What a list of private files shows, with one request: null for a file that is gone, or not this user's to read. */
export async function thumbnails(refs: FileRef[]): Promise<(string | null)[]> {
  return (await pb.storage.links(refs)).map((l) => l?.variants.thumb ?? l?.url ?? null);
}

/** A wide picture of a file that was uploaded long ago. Made once, however many ask. */
export async function banner(photo: StoredFile): Promise<string | null> {
  const output = await pb.storage.file(photo.ref).output({ name: "banner", width: 1600, aspect: "16:9", format: "webp" });
  return output.url;
}
```

Put a link in an `<img>`, or read the bytes with `pb.storage.download(url)`, which answers a `Response`. It takes a file's `url` and its `variants` too.

A link opens the file for whoever holds it, for an hour at most. `expiresIn` is the longest it lives and it may end up to a quarter of that sooner: `expiresAt` says when, as an ISO 8601 string. It ends early when the user signs out or its owner calls `revokeLinks()`. The address then answers `403 link_expired` (`storageFailure` says `expired`): ask for another. The link of a file that was replaced or deleted answers `404`. See [Links to private files](https://palbase.studio/docs/backend/storage#links-to-private-files).

## A URL your backend signed

When your code decides about each upload (its path, its size, whose it is), a route of yours grants it:

```ts
// server/src/uploads/uploads.controller.ts
import { Body, Controller, Palbase, Post, User, z, type UserT } from "palbase/backend";

const UploadRequest = z.object({ name: z.string().min(1).max(200) });
type UploadRequest = z.infer<typeof UploadRequest>;

@Controller("/uploads")
export class UploadsController {
  @Post("/avatar")
  async avatar(@Body(UploadRequest) body: UploadRequest, @User() user: UserT): Promise<{ url: string; path: string }> {
    const path = `${user.id}/${crypto.randomUUID()}-${body.name}`;
    const grant = await Palbase.storage.createUploadUrl({
      path: { bucket: "avatars" },
      // Ten minutes, 5 MB at most, and the object is the user's: it goes when they are deleted.
      body: { path, expires_in: 600, max_bytes: 5_000_000, owner_id: user.id },
    });
    return { url: grant.data.url, path };
  }
}
```

```ts
// server/src/app.module.ts
import { Module } from "palbase/backend";
import { UploadsController } from "./uploads/uploads.controller";

@Module({ controllers: [UploadsController] })
export class AppModule {}
```

The browser asks for the URL and sends the file to it:

```ts
// src/upload.ts
import type { StoredFile } from "palbase/web";
import { pb } from "./lib/palbase";

const BACKEND = "https://k3xq81w4m.app.palbase.studio";

export async function uploadAvatar(file: File): Promise<StoredFile> {
  const token = (await pb.auth.currentSession())?.accessToken ?? "";
  const asked = await fetch(`${BACKEND}/uploads/avatar`, {
    method: "POST",
    headers: { authorization: `Bearer ${token}`, "content-type": "application/json" },
    body: JSON.stringify({ name: file.name }),
  });
  if (!asked.ok) throw new Error(`the backend refused the upload: ${asked.status}`);
  const { url } = (await asked.json()) as { url: string };
  return pb.storage.upload(file, { to: url, createOnly: true });
}
```

`upload` takes a URL of this project's alone: one that names another host is refused before anything is sent. A file of 16 MiB or less is sent once. A [larger one](#large-files) goes on by itself, also with a URL your backend signed anew for the same path. Its other options are `contentType`, `checksumSha256`, `idempotencyKey`, `onProgress`, `control` and `signal`, as above. `pb.storage.download(url)` reads a [download URL](https://palbase.studio/docs/backend/storage#every-way-a-file-is-read) your backend signed as it reads a link.

### What the grant pins

`POST /storage/buckets/{bucket}/upload-urls` takes the secret key, so it is made by your backend (`Palbase.storage.createUploadUrl` on a machine, `createServer(…).storage.createUploadUrl` anywhere else):

| Field | What it pins |
|---|---|
| `path` | The object's path in the bucket. Your code chooses it: put the user's id in it, never a name the browser chose alone. |
| `expires_in` | Seconds the URL works, 1 to 604800 (7 days). |
| `max_bytes` | A ceiling below the bucket's own. |
| `owner_id` | The user the object belongs to. It is deleted with them. |

The content types are the bucket's. A bucket declared to take `image/*` refuses a PDF whatever the grant says. Declare buckets in Studio's Storage screens, or with `Palbase.storage.putBucket` from a server. See [Storage](https://palbase.studio/docs/backend/storage).

What comes back is `{ url, expires_at }`. The URL is `https://<ref>.palbase.studio/storage/signed/{bucket}/{path}?…`, and every parameter in its query is covered by its signature: change one and storage answers 403. The object's path is one percent-encoded segment (`a/b.jpg` is `a%2Fb.jpg`), so pass the URL on as it is. It takes one upload: ask for a new one for every file ([Direct Uploads](https://palbase.studio/docs/backend/direct-uploads) says what a repeated `PUT` answers).

### Without the client

Any code can make the request `pb.storage.upload` makes for a small file, up to 5 GiB: `PUT /storage/signed/{bucket}/{path}` needs no key, the signature is the credential. A `PUT` with a file's content type is preflighted by the browser, and the project's address answers the preflight from a page on any site, so the browser sends the bytes to the URL as it is. See [Overview](https://palbase.studio/docs/web/overview#calling-the-project-from-a-browser).

| Header | Effect |
|---|---|
| `content-type` | What the bytes are. Storage also sniffs the type from the bytes and keeps that one. |
| `if-none-match: *` | Create only: an object already at the path is refused with 412. |
| `x-checksum-sha256` | The bytes' SHA-256 in hex: bytes that do not match are refused and nothing is kept. |

The answer is the stored object: `201` when it was created, `200` when it replaced one. It is `{ bucket, path, size, content_type, checksum_sha256, owner_id?, width?, height?, thumbhash?, variants, created_at, updated_at, ref }`, with a picture's size, its placeholder (ThumbHash) and the renditions the bucket made of it. Keep `ref.object_id` and `ref.version` together. The version is a decimal string. An upload emits `file.uploaded` to the project's webhook, so your backend can [react to it](https://palbase.studio/docs/backend/hooks).

## An upload route

An `@Upload` route in `palbase/backend` defines a bucket and a path template such as `{userId}/{uploadId}-{filename}`. Send the file after the route’s input. Storage receives both at `POST /storage/upload/<machine>/<route>` and checks the caller’s permission with the backend. It stages the file privately, checks the bucket’s size and type rules and sends verified metadata to the handler. Only a successful decision followed by a Storage commit exposes the file. See [Upload routes](https://palbase.studio/docs/backend/direct-uploads#upload-routes).

The backend half:

```ts
// server/src/profile/profile.controller.ts
import { Controller, Upload, UploadedObject, User, type UserT } from "palbase/backend";

@Controller("/profile")
export class ProfileController {
  // Into the avatars bucket, under a folder of the user's.
  @Upload("/avatar", { bucket: "avatars", pathTemplate: "{userId}/{uploadId}-{filename}" })
  avatar(@UploadedObject() file: UploadedObject, @User() user: UserT): { path: string; size: number; contentType: string } {
    console.log(`${user.id} uploaded ${file.size} bytes`);
    return { path: file.path, size: file.size, contentType: file.contentType };
  }
}
```

The browser half, with what `palbase apps:sync` writes for that route:

```ts
// palbase/shop-web.ts
// Code generated by palbase apps:sync — DO NOT EDIT. (Cut to this page's route.)
import { createClient, type BackendBase, type PalbaseClient, type UploadOptions } from "palbase/web";
import { __registerBackend } from "palbase/web/palbe";

export interface ProfileAvatarResponse {
  path: string;
  size: number;
  contentType: string;
}

__registerBackend("https://k3xq81w4m.palbase.studio", "backend", "backend", "https://k3xq81w4m.app.palbase.studio", {
  profile: {
    avatar: { method: "POST", path: "/profile/avatar", input: "none", upload: true },
  },
});

export interface Backend extends BackendBase {
  profile: {
    avatar(file: Blob, options?: UploadOptions): Promise<ProfileAvatarResponse>;
  };
}

export const pb = createClient({ url: "https://k3xq81w4m.palbase.studio", publishableKey: "pb_k3xq81w4m_cZ8yX7wV6uT5" }) as PalbaseClient & { backend: Backend };
```

```ts
// src/avatar.ts
import { isBackendError } from "palbase/web";
import { pb } from "../palbase/shop-web";

export async function changeAvatar(file: File, bar: HTMLProgressElement): Promise<string> {
  try {
    // Told as the bytes go out, and once more when the answer is in.
    const stored = await pb.backend.profile.avatar(file, { onProgress: ({ loaded, total }) => { bar.value = loaded / total; } });
    return `saved as ${stored.path}`;
  } catch (e) {
    if (isBackendError(e)) return `not saved: ${e.code}`;
    throw e;
  }
}
```

| Argument | What it is |
|---|---|
| path parameters, input | As the route takes them ([Calling Your Backend](https://palbase.studio/docs/web/backend-calls#the-generated-module)). The input goes as JSON beside the file. |
| `file` | A `Blob`; a `File` is one, and its name is the template's `{filename}`. |
| `onProgress` | Told `{ loaded, total }` as the bytes go out, through `XMLHttpRequest` where the page has one. |
| `control` | An `UploadControl` that pauses, resumes or cancels the upload ([Large files](#large-files)). |
| `idempotencyKey` | The same key for the same file sent again: your handler runs once. |
| `signal` | An `AbortSignal` that stops the upload. |

If the connection drops, the handler may already have run. Reuse the same `Idempotency-Key` for a retry of the same upload, including after renewing a signed URL. Start a new key for each new user action. Storage keeps completed results for 24 hours and checks the caller’s permission again. A refusal rejects with a `BackendError`. The bucket returns `413` for an oversized file or `415` for a type it does not accept. See [Retrying a transfer](https://palbase.studio/docs/backend/direct-uploads#retrying-a-transfer).

## What can go wrong

A refusal rejects with a `PalbaseError`. `storageFailure(error)` says what to do about it, in the same words in every SDK ([the table](https://palbase.studio/docs/backend/storage#when-a-call-is-refused)); the status and code say why:

| Status | Why |
|---|---|
| 401 `user_required` | A bucket's upload with no one signed in. |
| 403 `client_access_denied` | The bucket does not let this user write, or the path is not under their own ID. |
| 403 `forbidden` | A signed URL that does not hold: expired, edited, another project's, or a download URL used for an upload. Ask the backend for a new one. |
| 412 | `createOnly` and a file is already at the path. |
| 413 `payload_too_large` | Larger than the bucket or the URL allows. |
| 413 `user_quota_exceeded` | The user's files take all the room the bucket gives one user. |
| 415 | A content type the bucket does not take. |
| 400 `checksum_mismatch` | The bytes did not match the checksum. Nothing was kept. |
| 422 `unreadable_picture` | A picture storage cannot decode: truncated, or a format it does not read. |
| 429 | The project's storage quota or request rate. Honour `Retry-After`. |

Check the size and type in the browser first, so the user is told at once. What the bucket and the URL say is what storage enforces.

## Showing what was uploaded

- **A public bucket's file:** `file.url` and `file.variants.<name>`, in an `<img src>` or anywhere a URL goes. They come from [the CDN](https://palbase.studio/docs/backend/storage#the-cdn).
- **A private bucket's file:** ask for `links` when the page is shown, and give them to `picture(file, { links })` for an image.
- **`picture(file, { variant?, width?, links? })`** makes no request. It answers `src`, a `srcSet` of the sizes that have the same shape, the `width` and `height` to reserve, and a `placeholder` to show until the picture is there. `width` is how wide you draw it, in CSS pixels.

## Playing a video

A bucket that has [videos made ready to play](https://palbase.studio/docs/backend/videos) gives each one a `file.video`, and `palbase/web` has a [player for it](https://palbase.studio/docs/web/videos): `<Video client={pb} file={clip} />`. It waits for one that is still being made ready.

## Related

- [Storage](https://palbase.studio/docs/backend/storage) — buckets, who reads and writes them, renditions, links and the CDN
- [Direct Uploads](https://palbase.studio/docs/backend/direct-uploads) — the grant and upload routes, in full
- [Calling Your Backend](https://palbase.studio/docs/web/backend-calls) — the generated module, and the call that asks for the grant
- [Overview](https://palbase.studio/docs/web/overview) — what the project's address answers a browser
