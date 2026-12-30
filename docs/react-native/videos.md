> The full documentation index: https://palbase.studio/llms.txt

# Videos

`<Video>` plays the videos of a bucket that has them [made ready to play](https://palbase.studio/docs/backend/videos), on iPhone, iPad and Android. It is the system's own player on each: its controls, the full screen, the picture that stays over other apps, captions. The package brings the cover, the address, the feed and the videos a person keeps.

The player is the phone's own, so the app is built with that part ([The phone's own parts](https://palbase.studio/docs/react-native/overview#the-phones-own-parts)):

```json
{ "expo": { "plugins": [["palbase", { "video": true }]] } }
```

## Quick example

A stored file is a component:

```tsx
// src/clip.tsx
import { Video, type StoredFile } from "palbase/react-native";
import { pb } from "../palbase";

export function Clip({ clip }: { clip: StoredFile }) {
  return <Video client={pb} file={clip} title="Cappadocia at dawn" />;
}
```

`file` is the stored file, or the `ref` you kept of it: with the whole file its place has its shape at once. A public video and a private one are the same to write. The player:

- **asks for a private video's address** as the signed-in user, and has it go on for as long as they may see it;
- **waits for a video that is still being made ready**, and opens by itself;
- **goes on by itself** when the connection is back;
- **plays what the person [kept on the phone](#videos-kept-on-the-phone)** from the phone;
- **is held while it is out of sight**: another screen over it, or a list that moved on;
- **says how it played**: [how many, how fast, what failed](https://palbase.studio/docs/backend/videos#how-it-plays).

For the picture over other apps and the sound with an iPhone locked, say so in `app.json`. On Android, leaving the app from the full screen keeps the video in a small window.

```json
{ "expo": { "ios": { "infoPlist": { "UIBackgroundModes": ["audio"] } } } }
```

## How it plays

| Prop | What it does |
|---|---|
| `autoPlay` | Plays by itself while it is on the screen, and is held while it is not |
| `muted` | Without sound. A video that plays by itself is, unless you say otherwise, so that the music the person listens to goes on |
| `loop` | Begins again at its end |
| `captions` | The language its captions are shown in from the start, `"en"`. By default, what the person chose for the whole phone. They can change it |
| `title` | What it is called, on the lock screen and for a person who does not see it |
| `startAt` | Where it starts, in seconds |
| `fit` | How it fills the place `style` gives it: whole (`contain`), or with its edges cut (`cover`). Without it the video is as wide as its place, in the picture's own shape |
| `controls` | Whether the system's controls are over it |
| `labels` | The words over the picture, English until you give yours: `{{ tryAgain: "Tekrar dene" }}` |

## A feed

`useVideoFeed` plays the video on the screen, has the ones around it ready, and lets the rest go:

```tsx
// src/feed.tsx
import { useVideoFeed, Video, type StoredFile } from "palbase/react-native";
import { Button, FlatList, useWindowDimensions, View } from "react-native";
import { pb } from "../palbase";

export function Feed({ clips, nearEnd }: { clips: StoredFile[]; nearEnd: () => void }) {
  const { height } = useWindowDimensions();
  const feed = useVideoFeed(pb, clips); // a longer list, as the person nears its end
  return (
    <View style={{ flex: 1 }}>
      <FlatList
        data={clips}
        keyExtractor={(clip) => `${clip.bucket}/${clip.path}`}
        renderItem={({ item }) => <Video feed={feed} file={item} style={{ height }} />}
        pagingEnabled
        onEndReached={nearEnd}
      />
      <Button title={feed.muted ? "Sound on" : "Sound off"} onPress={() => feed.setMuted(!feed.muted)} />
    </View>
  );
}
```

The sound is one choice for the whole feed, and it begins without. The addresses of the private ones are asked for together, in one request.

## Buttons of your own

Show it without controls, and act on its `ref`:

```tsx
// src/bare-clip.tsx
import { Video, type MountedVideo, type StoredFile } from "palbase/react-native";
import { useRef, useState } from "react";
import { Button, Text, View } from "react-native";
import { pb } from "../palbase";

export function BareClip({ clip }: { clip: StoredFile }) {
  const video = useRef<MountedVideo>(null);
  const [playing, setPlaying] = useState(false);
  const [at, setAt] = useState(0);
  return (
    <View>
      <Video ref={video} client={pb} file={clip} controls={false} onPlaying={setPlaying} onTime={(seconds) => setAt(Math.floor(seconds))} />
      <Button title={playing ? "Pause" : "Play"} onPress={() => (playing ? video.current?.pause() : video.current?.play())} />
      <Button title="From the start" onPress={() => video.current?.seek(0)} />
      <Text>{at} s</Text>
    </View>
  );
}
```

`onEnded` is told each time it reaches its end. `onStatus` is told what is shown: `loading`, `preparing` (just stored, and still being made ready), `ready` or `failed`, and a failed one's `reason`:

| `reason` | What it means |
|---|---|
| `denied` | It is gone, closed, or not this person's to see |
| `unplayable` | The file is not a video that can be played. `error` says why |
| `network` | It did not come. It is tried again when the connection is back, or by `retry()` |

## Where your server decides

When a bucket is closed to the app's users and [your own server says who watches](https://palbase.studio/docs/backend/videos#who-may-watch), give the player its answer in place of a file. It is asked again as the links end:

```tsx
// src/lesson.tsx
import { Video, type FileLinks } from "palbase/react-native";
import { pb } from "../palbase";

/** `lessonLinks` asks your backend, which answers with what `links` of the file gave it there. */
export function Lesson({ id, lessonLinks }: { id: string; lessonLinks: (id: string, signal: AbortSignal) => Promise<FileLinks> }) {
  return <Video client={pb} links={({ signal }) => lessonLinks(id, signal)} />;
}
```

## Videos kept on the phone

`pb.videoDownloads` keeps videos to watch without a connection. They go on downloading while the app is in the background, and a `<Video>` of one plays what is kept:

```tsx
// src/kept-clips.tsx
import { Video, type KeptVideo, type StoredFile } from "palbase/react-native";
import { useEffect, useState } from "react";
import { Button, Text, View } from "react-native";
import { pb } from "../palbase";

export function KeptClips({ clip }: { clip: StoredFile }) {
  const [kept, setKept] = useState<KeptVideo[]>([]);
  useEffect(() => pb.videoDownloads.onChange(setKept), []);
  return (
    <View>
      <Button title="Keep it" onPress={() => void pb.videoDownloads.keep(clip, { title: "Cappadocia at dawn", maxResolution: 720 })} />
      {kept.map((video) => (
        <View key={video.ref.objectId}>
          {video.state === "ready" && <Video client={pb} file={video.ref} />}
          {video.state === "downloading" && <Text>{Math.round((video.done ?? 0) * 100)} %</Text>}
          {video.state === "failed" && <Text>{video.title} did not come</Text>}
          <Button title="Delete it" onPress={() => void pb.videoDownloads.remove(video.ref)} />
        </View>
      ))}
    </View>
  );
}
```

- **They are the person's who kept them.** Once they sign out, or somebody else signs in, they are deleted. One whose session merely ran out finds them when they sign in again.
- **One the person may no longer see is deleted** the next time the app is online. A private one plays for 30 days without that being asked.
- **Its captions come with it**, and the largest quality up to `maxResolution`.

## Captions, and reporting a video

`pb.storage.file(ref).setCaptions("tr", webVtt)` gives a video captions, and `report(reason, …)` says that something is wrong with it. Both are in full on the [backend's page](https://palbase.studio/docs/backend/videos#captions).

## Related

- [Videos](https://palbase.studio/docs/backend/videos): the bucket's setting, covers, captions, how they play, reports
- [Files](https://palbase.studio/docs/react-native/files): sending a video, smaller and in the background
