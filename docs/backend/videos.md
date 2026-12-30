> The full documentation index: https://palbase.studio/llms.txt

# Videos

A video from a phone is large, in a format some players do not read, and one size for every connection. Tell a bucket once, and every video put in it from then on is made ready to play. The app uploads it as any other file and hands the answer to a player that is already written, on the web, iOS and Android.

## Quick example

Open a bucket for clips the app's users upload and everybody signed in may watch:

```sh
palbase storage:buckets:set clips --users-read users --users-write owner --user-quota 5GB \
  --types video/* --max-size 2GB --video 1080
```

The page uploads one and plays it, with no backend between:

```ts
// src/palbase.ts
import { createClient } from "palbase/web";

export const pb = createClient({ url: "https://k3xq81w4m.palbase.studio", publishableKey: "pb_k3xq81w4m_cZ8yX7wV6uT5" });
```

```tsx
// src/new-clip.tsx
import { useState } from "react";
import type { StoredFile } from "palbase/web";
import { Video } from "palbase/web/react";
import { pb } from "./palbase";

export function NewClip() {
  const [clip, setClip] = useState<StoredFile>();
  if (clip) return <Video client={pb} file={clip} />;
  return <input type="file" accept="video/*" onChange={async (e) => setClip(await pb.storage.bucket("clips").upload(e.target.files![0]!))} />;
}
```

The answer comes as soon as the file is kept. The player says that the video is being made ready, and opens by itself once its first quality plays: a clip of half a minute takes seconds. The players in full: [Web](https://palbase.studio/docs/web/videos), [iOS](https://palbase.studio/docs/ios/videos), [Android](https://palbase.studio/docs/android/videos), [Flutter](https://palbase.studio/docs/flutter/videos), [React Native](https://palbase.studio/docs/react-native/videos).

What is made of a video:

- **Qualities a player goes between** as the connection changes: 360, 540, 720 and 1080 pixels on the shorter side, up to the one the bucket names. A video is never enlarged.
- **A cover**, among the file's `variants` as `cover`, and every rendition the bucket declares, made of that cover. A grid of videos needs no code of its own: `picture(clip, { variant: "cover" })` shows one.
- **One MP4** to keep or share.

It plays the same on every phone and browser: H.264 and AAC, upright, in ordinary colours also when it was recorded in HDR. The place and the device it was recorded with are left out. The original stays as it was sent, and is what the file's `url` reads: show people the video, not the original, where a location in it matters.

## How far it is

Keep a clip's `ref` in your table, and ask for the file when you show it. `file.video` says how far it is:

| Field | What it is |
|---|---|
| `state` | `preparing`: nothing plays yet. `playable`: the first quality plays, and the others are being made. `ready`: all of it is there. `failed`: it will not play. |
| `url` | What a player of your own is given (HLS, an `.m3u8`). `null` until it plays, and in a private bucket. A video that is `ready` has another `url` than it had while it was `playable`, and a player that began by the first goes on. |
| `downloadUrl`, `downloadSize` | The MP4. `null` until the video is `ready`, and in a private bucket. |
| `duration`, `width`, `height`, `hasAudio` | What it is, once it plays. |
| `captions` | The languages it has [captions](#captions) in, each `{ language, label, automatic }`. |
| `transcription` | How far what is said in it is [written down](#captions-by-themselves): `{ state, errorCode }`, in a bucket that has it done. |
| `errorCode` | Why it failed, or why it stays in the one quality it has. |

Show a clip to others as soon as it is `playable`. Your backend is told of each step, and needs to ask nothing:

```ts
// src/modules/clips/clip-events.ts
import { Injectable, Log, On, type PlatformEvent } from "palbase/backend";

@Injectable()
export class ClipEvents {
  @On("file.video.playable", { bucket: "clips" })
  plays(event: PlatformEvent<"file.video.playable">): void {
    // Show the clip to others now: write it to your own table, or tell its followers.
    Log.info("a clip plays", { path: event.data.path, seconds: event.data.duration });
  }
}
```

## Who may watch

The bucket's rule says it, as of any file ([The app's users](https://palbase.studio/docs/backend/storage#the-apps-users)). The players ask for a private video's address by themselves, and have it go on for as long as the person may see it. Taking the file's links back, moving it out of their reach or ending their session stops it within a minute, also for someone already watching.

Where your own server decides, somebody who bought the course for instance, keep the bucket closed (`--users-read none`) and answer with links:

```ts
// src/modules/lessons/lessons.controller.ts
import { Controller, Param, Post, Storage, User, type UserT } from "palbase/backend";
import { LessonsService } from "./lessons.service";

@Controller("lessons")
export class LessonsController {
  constructor(private readonly lessons: LessonsService) {}

  /** What the player is given, asked again as it ends. */
  @Post(":id/links")
  async links(@Param("id") id: string, @User() user: UserT) {
    const { data, error } = await Storage.file(await this.lessons.bought(id, user.id)).links({ expiresIn: "10m" });
    if (!data) throw new Error(`the lesson could not be opened: ${error?.message}`);
    return data;
  }
}
```

```ts
// src/modules/lessons/lessons.service.ts
import { Injectable, NotFound, type PalbaseFileRef } from "palbase/backend";

@Injectable()
export class LessonsService {
  /** The lesson's file, for who bought it. */
  async bought(id: string, userId: string): Promise<PalbaseFileRef> {
    // Your own table says it.
    throw new NotFound(`no lesson ${id} of ${userId}`);
  }
}
```

The players take such an answer in place of a file: `links` on the [web](https://palbase.studio/docs/web/videos#where-your-server-decides), [iOS](https://palbase.studio/docs/ios/videos#where-your-server-decides), [Android](https://palbase.studio/docs/android/videos#where-your-server-decides), [Flutter](https://palbase.studio/docs/flutter/videos#where-your-server-decides) and [React Native](https://palbase.studio/docs/react-native/videos#where-your-server-decides).

## The cover

One is chosen for it: the most telling picture of its first seconds. To choose the moment yourself, say it in seconds with the upload, or later:

```ts
// src/clip-cover.ts
import type { StoredFile } from "palbase/web";
import { pb } from "./palbase";

export const addWithCover = (video: File, seconds: number) => pb.storage.bucket("clips").upload(video, { coverAt: seconds });

export const moveCover = (clip: StoredFile, seconds: number) => pb.storage.file(clip.ref).prepareVideo({ coverAt: seconds });
```

A cover that moves has another address, and the one before it answers until the new one is there. `file.output.ready` tells your backend.

## Captions

Give a video captions in up to 32 languages, each a WebVTT file of 1 MiB at most, from the file's panel in Studio, the terminal or your code. Every player offers them in its menu:

```sh
palbase storage:files:captions clips:users/42/tatil.mov tr ./tatil.vtt
palbase storage:files:captions clips:users/42/tatil.mov tr --remove
```

```ts
// src/captions.ts
import type { StoredFile } from "palbase/web";
import { pb } from "./palbase";

export const addCaptions = (clip: StoredFile, language: string, webvtt: string, label?: string) =>
  pb.storage.file(clip.ref).setCaptions(language, webvtt, { label });
```

- **The language** is as a browser names it: `en`, `tr`, `pt-BR`. `label` is what the menu calls it, the language's own name when absent.
- **Who may** is who may write the file, and your backend.
- **The video has another address from then on.** One that is playing goes on without the change.
- **A copy of the file has none.** Give them to it again.

### Captions by themselves

A bucket has what is said in its videos written down, in the language it is said in:

```sh
palbase storage:buckets:set clips --video 1080 --transcribe on
```

It goes for every video put in the bucket from then on that has sound. The video plays as soon as it always did, and its captions come some minutes later: ten minutes of speech take about one. Nothing changes in your app, for every player offers them.

- **They are `automatic`** among the video's `captions`: nobody has read them. Names and words spoken over loud music or noise come out wrong. Correct them by giving the video captions in that language yourself: yours take their place, and what is heard never takes the place of yours.
- **`video.transcription`** is `preparing`, `ready` or `failed`. `ready` with no automatic captions: nothing is said in the video. `file.video.transcribed` tells your backend, with the `language`, or with the `error_code`.
- **What it costs:** the length of the sound, at the price of speech to text on your project's [AI usage](https://palbase.studio/docs/backend/ai). A video is written down once, however often it is asked for; a copy of it is a video of its own.
- **A video that has an owner is taken from that user's AI allowance**, however it got into the bucket: the allowance their chats share ([Whose work it is](https://palbase.studio/docs/backend/ai#whose-work-it-is)). Give your users a daily amount, and nobody runs up your bill by uploading.
- **`ai_limit_reached`** is your project's AI limit or balance, `user_ai_limit_reached` the owner's. `prepareVideo()` goes on from where it stopped: asked by the owner, once there is room; asked by your backend or by `palbase storage:files:video`, at your project's cost and not the user's. The same asks for a video that was there before you turned it on.
- **Why it failed** is told to the video's owner and to your backend. Anybody else who may watch it sees `failed` alone.
- **Off again, it stops** where it is, also for the videos on their way. A video you [close](#reports-and-closing-a-file) stops too, and goes on once you open it.
- **The sound goes to an AI provider**, and the pictures do not. Say so in your app's privacy policy where people send videos of themselves.

## How it plays

The players say when the first picture came, how long the video was watched, how long it was waited for and what failed. Studio draws it, under **Plays** in the bucket and in each file's panel. Read it by bucket or by file, in all, by platform and by day:

```sh
palbase storage:plays clips --days 7
palbase storage:plays clips:users/42/tatil.mov
```

```ts
// src/modules/clips/clip-plays.ts
import { Injectable, Log, Storage } from "palbase/backend";

@Injectable()
export class ClipPlays {
  async week(): Promise<void> {
    const { data } = await Storage.bucket("clips").plays({ days: 7 });
    if (!data) return;
    const { plays, watchedSeconds, stalledSeconds, firstPictureP95Ms, failures } = data.totals;
    Log.info("clips this week", { plays, watchedSeconds, stalled: stalledSeconds / Math.max(watchedSeconds, 1), firstPictureP95Ms, failures });
  }
}
```

Days are UTC, today included, 90 at most. Nothing says who watched: it is counted by file, platform and day.

## Reports, and closing a file

Let people say that something is wrong with a file, and decide on it in your backend. This goes for every file, a picture too:

```ts
// src/report.ts
import type { FileReportReason, StoredFile } from "palbase/web";
import { pb } from "./palbase";

export const report = (clip: StoredFile, reason: FileReportReason, note?: string) => pb.storage.file(clip.ref).report({ reason, note });
```

`reason` is `nudity`, `violence`, `hate`, `harassment`, `self_harm`, `child_safety`, `spam`, `copyright` or `other`. One person counts once for a file, and can say it better by reporting it again. Your backend hears of each, with how many reports of the file wait so far:

```ts
// src/modules/moderation/moderation.ts
import { Injectable, On, Storage, type PlatformEvent } from "palbase/backend";

@Injectable()
export class Moderation {
  /** Closes what three people reported, until somebody has looked at it. */
  @On("file.reported", { bucket: "clips" })
  async reported(event: PlatformEvent<"file.reported">): Promise<void> {
    const file = event.metadata?.storage?.ref;
    if (!file || event.data.reports < 3) return;
    const { error } = await Storage.file({ objectId: file.object_id, version: file.version }).block({ reason: "reported by several people" });
    if (error) throw new Error(`the file could not be closed: ${error.message}`);
  }
}
```

- **`block()`** closes the file to everybody at once: every address and link it has stops within a minute, a public one's too. Its owner sees that it is closed (`file.blocked`), and may delete it. What is written in its place is another file, and open.
- **Your backend still opens a closed file**, for the person who decides about it: `Storage.file(ref).links({ includeBlocked: true })`. Whoever has such a link reads the file until it ends or you close the file once more. Asked without it, the answer is `file_blocked`.
- **`unblock()`** opens it again. The links it had before stay closed.
- **`Storage.reports()`** lists what waits for a decision, the last reported first: the file, how many reports, their reasons and last notes. Studio lists the same under **Storage › Reports**, where a person closes a file or dismisses what was said of it.
- **`dismissReports()`** leaves the file as it is: it is off the list, and the same people cannot bring it up again.
- **`file.blocked` and `file.unblocked`** tell your backend of a decision made elsewhere, in Studio or from the terminal:

```sh
palbase storage:reports clips
palbase storage:files:block clips:users/42/tatil.mov --reason "not ours to show"
palbase storage:reports:dismiss clips:users/42/tatil.mov
```

## Have files checked

A bucket can have every picture and video put in it looked at for nudity, violence and self-harm. It is off unless you turn it on, in the bucket's settings in Studio (**Automatic check**) or from the terminal:

```sh
palbase storage:buckets:set clips --moderation report    # what is found waits for you
palbase storage:buckets:set clips --moderation block     # and is closed until you decide
palbase storage:buckets:set clips --moderation off
```

What is found is one more report of the file: it comes to `file.reported`, `Storage.reports()` and **Storage › Reports** beside what people said, with `automatic: true`, the reason, and for a video the moment it was seen at. A bucket set to `block` closes the file as well (`file.blocked`, also `automatic`), and it stays closed until you open it with `unblock()` or leave it so with `dismissReports()`. Either way the file is not brought up again.

What to know before you turn it on:

- **The pictures leave Palbase.** Each is made small and sent to an AI provider, which looks at it. Say so in your privacy policy.
- **It goes for what is uploaded from then on**, and looks a few seconds after the upload. Until then the file opens as any other. If nobody can look at that moment, the file waits and is looked at later.
- **A video is looked at in 4 to 30 of its pictures**: the first, and one from each equal part of its length. Its cover is looked at each time it has another. A moving picture (GIF, WebP) is looked at in up to 16 of its frames, the first and the last among them. Something short can fall between two of them. Sound and text are not looked at. What a file is, its bytes say, not the type it was sent with.
- **It makes mistakes, both ways.** Keep the button that lets people report a file.
- **It is not a search for child abuse material.** Where the law asks you to look for that, this does not do it.

What cannot be looked at comes to the same list with the reason `other`, and is never closed by itself: a damaged file or one that is [too large](#what-is-not-made-ready), an SVG or an animated PNG, and a video that holds a second one beside the one that plays.

## A video that was there before

Turning `video` on goes for what is uploaded from then on. Ask for one that is already there, from your code or the CLI. The same call tries again one that failed with `unavailable`:

```ts
// src/older-clip.ts
import type { StoredFile } from "palbase/web";
import { pb } from "./palbase";

/** How far it is right after the ask: "preparing", most often. */
export async function makePlayable(clip: StoredFile): Promise<string> {
  return (await pb.storage.file(clip.ref).prepareVideo()).state;
}
```

```sh
palbase storage:files:video clips:users/42/tatil.mov
```

Who may ask is who may write the file.

## What is not made ready

The file is kept in each case, and `video.errorCode` says why it does not play:

| `errorCode` | Why |
|---|---|
| `video_too_long` | It is longer than 15 minutes |
| `video_too_large` | It is over 4 GiB, 4096 pixels on its longer side, or 4K at 120 frames a second |
| `unreadable_video` | There is no picture in it that can be read |
| `video_quota_exceeded` | The project has used its free minutes of the month. Ask again with `prepareVideo()` once the month turns, or on Pro |
| `user_quota_exceeded` | What is made of it has no room in its user's quota |
| `client_access_denied` | Its user may no longer upload to the bucket |
| `unavailable` | Something on Palbase's side stopped it: ask again with `prepareVideo()` |

A `playable` video with an `errorCode` goes on in the one quality it has.

What is made of a video is counted as [stored data](https://palbase.studio/docs/getting-started/usage-and-limits#what-is-metered) and in its user's quota, as a picture's renditions are, and its length once, however many qualities are made of it.

## A player of your own

`video.url` is an HLS address: Safari, `AVPlayer`, ExoPlayer and `hls.js` read it as it is. A private video's is `links()`'s `video.url`, and it ends as every link does. `pb.storage.renewVideo(url)` has the same address go on, for whom it was made and while they may read the file, so that the player need not begin again. `pb.storage.reportPlay(url, …)` counts its plays with the others.

## Related

- [Web player](https://palbase.studio/docs/web/videos), [iOS player](https://palbase.studio/docs/ios/videos), [Android player](https://palbase.studio/docs/android/videos), [Flutter player](https://palbase.studio/docs/flutter/videos), [React Native player](https://palbase.studio/docs/react-native/videos)
- [Storage](https://palbase.studio/docs/backend/storage) — buckets, who reads and writes them, links and the CDN
- [Large files](https://palbase.studio/docs/backend/storage#large-files) — an upload that goes on after the connection broke
- [Event Hooks](https://palbase.studio/docs/backend/hooks) — `@On("file.video.ready")` in your backend
