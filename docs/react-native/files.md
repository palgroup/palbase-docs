> The full documentation index: https://palbase.studio/llms.txt

# Files

`pb.storage` is the person's files. An app on a phone hands over a file as Expo's `File` (`expo-file-system`), which goes up from the disk as it is read: a video of a few gigabytes never sits in memory. The calls are the web SDK's, and [Uploads](https://palbase.studio/docs/web/uploads) has every option and answer.

## Quick example

Open the bucket to the app's users once, in Studio's **Storage › Buckets** or from the CLI:

```sh
palbase storage:buckets:set photos --public --users-read users --users-write owner --user-quota 500MB --types image/* --max-size 10MB
npx expo install expo-file-system expo-image-picker
```

```tsx
// src/photos.tsx
import { File } from "expo-file-system";
import { launchImageLibraryAsync } from "expo-image-picker";
import { picture, storageFailure, type StoredFile } from "palbase/react-native";
import { Image } from "react-native";
import { pb } from "../palbase";

/** Has the person pick a photo and sends it; null when they picked none. */
export async function addPhoto(): Promise<StoredFile | string | null> {
  const picked = await launchImageLibraryAsync({ mediaTypes: ["images"] });
  if (picked.canceled) return null;
  try {
    return await pb.storage.bucket("photos").upload(new File(picked.assets[0]!.uri));
  } catch (e) {
    if (storageFailure(e) === "too_large") return "This photo is too large, or you are out of space.";
    if (storageFailure(e) === "denied") return "Sign in to add a photo.";
    throw e;
  }
}

export function Photo({ photo }: { photo: StoredFile }) {
  const { src, width, height } = picture(photo);
  return src ? <Image source={{ uri: src }} style={{ width: "100%", aspectRatio: width && height ? width / height : 1 }} /> : null;
}
```

`photo.url` and `photo.variants.<name>` are whole HTTPS addresses. Save them in your database with the record they belong to, and use them later as they are. A file whose bucket is private has no address of its own: `pb.storage.file(ref).links()` answers one that ends ([One file](https://palbase.studio/docs/web/uploads#one-file)).

## Following and holding an upload

```tsx
// src/video.tsx
import type { File } from "expo-file-system";
import { storageFailure, UploadControl, type StoredFile } from "palbase/react-native";
import { useState } from "react";
import { Button, Text, View } from "react-native";
import { pb } from "../palbase";

export function SendVideo({ video, sent }: { video: File; sent: (file: StoredFile) => void }) {
  const [control, setControl] = useState<UploadControl>();
  const [share, setShare] = useState(0);
  const [held, setHeld] = useState(false);

  async function send() {
    const control = new UploadControl(); // one is for one upload
    setControl(control);
    setHeld(false);
    try {
      sent(await pb.storage.bucket("videos").upload(video, { control, onProgress: ({ loaded, total }) => setShare(loaded / total) }));
    } catch (e) {
      // Not now. Sent again, it goes on from where it stopped.
      if (!control.cancelled && storageFailure(e) !== "temporary") throw e;
    } finally {
      setControl(undefined);
    }
  }

  function hold() {
    if (held) control?.resume();
    else control?.pause();
    setHeld(!held);
  }

  if (!control) return <Button title="Send" onPress={() => void send()} />;
  return (
    <View>
      <Text>{Math.round(share * 100)} %</Text>
      <Button title={held ? "Go on" : "Hold"} onPress={hold} />
      <Button title="Cancel" onPress={() => control.cancel()} />
    </View>
  );
}
```

A file over 16 MiB goes in parts. A connection that breaks costs one part, and the same file sent again goes on from what was sent, also when the app was closed in between, for six days. A smaller file goes in one request, which `pause()` does not hold once it is on its way.

An app built with [Palbase's plugin](https://palbase.studio/docs/react-native/overview#the-phones-own-parts) goes on sending a file on the disk while the person is in another app. `background: false` turns that off. In Expo Go, and for bytes the app holds in memory, the upload stops soon after the person leaves the app, and goes on when they come back.

What a person sends stays theirs. When they sign out, or somebody else signs in, their unfinished uploads end.

## Smaller videos

A phone's videos are large. With the plugin's `video` part, `compress` makes one smaller on the phone before it goes, keeping its sound and its turn:

```ts
// src/send-clip.ts
import type { File } from "expo-file-system";
import type { StoredFile } from "palbase/react-native";
import { pb } from "../palbase";

export function sendClip(clip: File, told: (share: number) => void): Promise<StoredFile> {
  return pb.storage.bucket("clips").upload(clip, {
    compress: { maxResolution: 1080, onProgress: (made) => told(made / 2) },
    onProgress: ({ loaded, total }) => told(0.5 + loaded / total / 2),
  });
}
```

`maxResolution` is the most the picture's shorter side has, 1080 unless given. A video that is smaller already, or cannot be made smaller, goes as it is.

[`<Video>`](https://palbase.studio/docs/react-native/videos) plays what was sent.

## An upload route

A route of your backend that takes a file takes a phone's too, after the route's own input, with the same `compress`, `background`, `onProgress` and `control`:

```ts
// src/avatar.ts
import type { File } from "expo-file-system";
import { pb } from "../palbase";

export async function changeAvatar(photo: File, told: (share: number) => void): Promise<string> {
  const stored = await pb.backend.profile.avatar(photo, { onProgress: ({ loaded, total }) => told(loaded / total) });
  return stored.path;
}
```

The backend's half, and an address your backend signs for one upload, are the web page's: [An upload route](https://palbase.studio/docs/web/uploads#an-upload-route), [A URL your backend signed](https://palbase.studio/docs/web/uploads#a-url-your-backend-signed).

## Related

- [Uploads](https://palbase.studio/docs/web/uploads): every option, large files, links and pictures
- [Videos](https://palbase.studio/docs/react-native/videos): playing a video, and keeping it on the phone
- [Storage](https://palbase.studio/docs/backend/storage): buckets, what the app's users may do, and pictures made on the way
