> The full documentation index: https://palbase.studio/llms.txt

# Videos

A player for the videos of a bucket that has them [made ready to play](https://palbase.studio/docs/backend/videos). It shows the cover, then the picture with the browser's own controls, in the quality the connection carries, with its captions. In React it is a component, and on any other page one function.

## Quick example

```ts
// src/palbase.ts
import { createClient } from "palbase/web";

export const pb = createClient({ url: "https://k3xq81w4m.palbase.studio", publishableKey: "pb_k3xq81w4m_cZ8yX7wV6uT5" });
```

```tsx
// src/clip.tsx
import type { StoredFile } from "palbase/web";
import { Video } from "palbase/web/react";
import { pb } from "./palbase";

export const Clip = ({ clip }: { clip: StoredFile }) => <Video client={pb} file={clip} title="Cappadocia at dawn" />;
```

Without React, `mountVideo` puts the same player in an element of yours, and `destroy()` takes it away:

```ts
// src/plain.ts
import type { StoredFile } from "palbase/web";
import { mountVideo } from "palbase/web/video-ui";
import { pb } from "./palbase";

export const show = (clip: StoredFile) => mountVideo(document.querySelector<HTMLElement>("#clip")!, pb, { file: clip });
```

`file` is the stored file, or the `ref` you kept of it: with the whole file its place has its shape at once, and the page does not move. A public video and a private one are the same to write. The player:

- **asks for a private video's address** as the signed-in user, and has it go on for as long as they may see it;
- **waits for a video that is still being made ready**, and opens by itself;
- **loads its beginning as it comes near the screen**, so that it starts at once;
- **goes on by itself** when the connection is back;
- **says how it played**: [how many, how fast, what failed](https://palbase.studio/docs/backend/videos#how-it-plays).

## Options

| Option | What it does |
|---|---|
| `autoPlay` | Plays by itself: `true` at once, `"visible"` while it is on the screen. A browser lets it only without sound. |
| `muted` | Without sound. A video that plays by itself is, unless you say otherwise. |
| `loop` | Begins again at its end |
| `controls` | The browser's own (`true`). `false` for [buttons of your own](#buttons-of-your-own). |
| `fit` | The container has a height of its own, and the video fills it: `"contain"` shows the picture whole, `"cover"` cuts its edges. Absent, it is as wide as its container, in the picture's own shape. |
| `title` | What it is called, for a person who does not see it |
| `captions` | The language its captions are shown in from the start, `"en"`. The person can change it. |
| `startAt` | Where it starts, in seconds |
| `preload` | `false` loads nothing before it is played |
| `labels` | The words over the picture. They are English until you give yours. |
| `onStatus`, `onTime`, `onEnded` | What it shows, where it is, and that it came to its end |

## A feed

Give each video `autoPlay="visible"`. Each plays while it is on the screen, and only what is near loads:

```tsx
// src/feed.tsx
import type { StoredFile } from "palbase/web";
import { Video } from "palbase/web/react";
import { pb } from "./palbase";

export const Feed = ({ clips }: { clips: StoredFile[] }) => (
  <main style={{ height: "100dvh", overflowY: "auto", scrollSnapType: "y mandatory" }}>
    {clips.map((clip) => (
      <Video key={clip.ref.objectId} client={pb} file={clip} autoPlay="visible" loop controls={false} fit="cover"
        style={{ height: "100dvh", scrollSnapAlign: "start" }} />
    ))}
  </main>
);
```

The addresses of the private ones on the page are asked for together, in one request.

## Buttons of your own

`controls={false}` leaves the picture bare. The component's `ref` is the player: its `element` is the page's `<video>`, with everything a browser gives one, and `play()` loads it first where it has to:

```tsx
// src/own-buttons.tsx
import { useRef, useState } from "react";
import type { StoredFile } from "palbase/web";
import { Video } from "palbase/web/react";
import type { MountedVideo, VideoStatus } from "palbase/web/video-ui";
import { pb } from "./palbase";

export function BareClip({ clip }: { clip: StoredFile }) {
  const player = useRef<MountedVideo>(null);
  const [status, setStatus] = useState<VideoStatus>({ phase: "loading" });
  const toggle = () => (player.current?.element.paused ? void player.current.play() : player.current?.element.pause());
  return (
    <figure>
      <Video ref={player} client={pb} file={clip} controls={false} onStatus={setStatus} />
      <button onClick={toggle} disabled={status.phase === "failed"}>Play or pause</button>
      <button onClick={() => void player.current?.element.requestPictureInPicture()}>Small window</button>
    </figure>
  );
}
```

`status.phase` is `loading`, `preparing` (just stored, and still being made ready), `ready` or `failed`. A failed one has a `reason`:

| `reason` | What it means |
|---|---|
| `denied` | It is gone, closed, or not this person's to see |
| `unplayable` | The file is not a video that can be played. `error` says why. |
| `unsupported` | This browser plays no such video |
| `network` | It did not come. It is tried again when the connection is back, or by `retry()`. |

The player says each of them over the picture, in your `labels`.

## Where your server decides

When a bucket is closed to the app's users and [your own server says who watches](https://palbase.studio/docs/backend/videos#who-may-watch), give the player its answer in place of a file. It is asked again as the links end:

<!-- fragment: the client is the app's own, as apps:sync writes it -->

```tsx
// src/lesson.tsx
import { Video } from "palbase/web/react";
import { pb } from "../palbase/shop-web"; // the client `palbase apps:sync` wrote

export const Lesson = ({ id }: { id: string }) => <Video client={pb} links={({ signal }) => pb.backend.lessons.links(id, { signal })} />;
```

## On a television

Safari's controls have AirPlay. Chrome sends a tab, the video in it, to a Chromecast from its own menu.

## With a content security policy

A page that has one lets the player reach the files' addresses: `connect-src` and `img-src` with `https://cdn.palbase.studio` and your project's own address, and `media-src` with the same two and `blob:`.

## A link to download it

`file.video.downloadUrl` is one MP4, once the video is `ready`. A private one's is `(await pb.storage.file(clip.ref).links()).video?.downloadUrl`.

## Related

- [Videos](https://palbase.studio/docs/backend/videos) — the bucket's setting, covers, captions, how they play, reports
- [Uploads](https://palbase.studio/docs/web/uploads) — sending a video that goes on after the connection broke
- [Simulators](https://palbase.studio/docs/web/simulators) — the other ready-made components
