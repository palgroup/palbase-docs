> The full documentation index: https://palbase.studio/llms.txt

# Storage

`pb.storage` (the `PalbaseStorage` product) reads and writes the project's files from the app. Which of them it may touch is yours to say, in one of three ways:

- **The bucket's rule.** A bucket [opened to the app's users](https://palbase.studio/docs/backend/storage#the-apps-users) takes the signed-in user's own files, with no backend between. This page's quick example.
- **A URL your backend signed**, for one upload or one download ([below](#a-url-your-backend-signed)).
- **An upload route** of your backend that takes the file and can refuse it ([Calling Your Backend](https://palbase.studio/docs/ios/backend-calls#files)).

A public bucket's files are anyone's to read.

## Quick example

Open the bucket once, in Studio's **Storage › Buckets** or from the CLI:

```sh
palbase storage:buckets:set photos --public --users-read users --users-write owner --user-quota 500MB --types image/* --max-size 10MB
```

The app uploads, and shows what came back:

```swift
import Foundation
import Palbase
import PalbaseStorage

func addPhoto(_ photo: URL) async throws -> StoredFile {
    // Read from the disk as it goes out, not into memory.
    let stored = try await pb.storage.bucket("photos").upload(contentsOf: photo)
    print(stored.url?.absoluteString ?? "private", stored.width ?? 0, stored.height ?? 0)
    return stored
}
```

A `StoredFile` is the same object everywhere, with the same names in its JSON: `url` and `variants["medium"]` are whole HTTPS addresses to keep in your database and show later, on any platform. [Its fields](https://palbase.studio/docs/backend/storage#a-stored-file) are the backend's: `ref`, `bucket`, `path`, `url`, `variants`, `variantDetails`, `size`, `contentType`, `checksum`, `width`, `height`, `thumbhash`, `video`, `ownerId`, `createdAt`, `updatedAt`. It is `Codable`, so your own backend's answers can carry one.

## A bucket's files

`pb.storage.bucket(name)` is one bucket as the signed-in user sees it. The name is any string, chosen as the app runs.

| Method | What it does |
|---|---|
| `upload(_:path:options:)` | Stores `Data` as a file of the user's own |
| `upload(contentsOf:path:options:)` | Stores a file on the device, streamed from the disk |
| `list(prefix:limit:cursor:)` | The user's own files, newest first, a page at a time: `files` and `nextCursor`, which the last page lacks. `prefix` is matched from the start of the path, the user's ID included |
| `delete(path:)` | Deletes the user's own file at a path |

`path` is under the user's own ID (`"\(userId)/avatar.jpg"`), and a file already there is replaced. Without it the file gets a path no other has. `UploadOptions` takes:

| Option | What it does |
|---|---|
| `contentType` | Used only where the bytes cannot say what they are (HEIC, which an iPhone's camera makes) |
| `createOnly` | Refuses to replace a file |
| `outputs` | Pictures to make with it, beside the bucket's renditions: 8 at most ([Pictures](https://palbase.studio/docs/backend/storage#pictures)) |
| `coverAt` | The second of a video its [cover](#videos) shows |
| `checksumSha256` | The bytes' SHA-256 in hex: bytes that do not match are refused |
| `idempotencyKey` | The same key for the same file sent again: it is stored once, at one path |
| `compress` | `VideoCompression()` has a [video made smaller](#smaller-videos) on the device before it is sent |
| `onProgress` | Told how much has gone, as an `UploadProgress`: `loaded`, `total`, `fraction` |
| `control` | An `UploadControl` that pauses, resumes or cancels it |
| `background` | Whether a [large file](#large-files) goes on while the app is in the background and after it was closed: `true` unless you say otherwise |

A file of 16 MiB or less is sent once, and the app decides when to send it again. Keep an `idempotencyKey` with the file until the upload is answered, and give the same one on the next try:

```swift
import Foundation
import Palbase
import PalbaseStorage

struct PendingPhoto: Codable {
    let file: URL
    var key = UUID().uuidString
}

/// nil: not now. Keep the photo and try again later, with the same key.
func send(_ photo: PendingPhoto) async throws -> StoredFile? {
    do {
        return try await pb.storage.bucket("photos").upload(contentsOf: photo.file, options: .init(idempotencyKey: photo.key))
    } catch {
        if StorageFailure(error) == .temporary { return nil }
        throw error
    }
}
```

## Large files

A file over 16 MiB goes in parts, with nothing to change in your code. A connection that breaks costs one part, and the upload goes on by itself when the network is back. It goes on:

- **while the app is in the background**, sent by iOS itself. No capability and no app delegate method is needed;
- **after the app was closed**, once it is opened again, from what was sent;
- **after an error**, when the app sends the same file again within six days, with a URL signed anew too.

Follow it and steer it with two options, which a [signed URL](#a-url-your-backend-signed) and an [upload route](https://palbase.studio/docs/ios/backend-calls#files) take too:

```swift
import Observation
import Palbase
import PalbaseStorage
import SwiftUI

@MainActor @Observable
final class VideoUpload {
    private(set) var fraction = 0.0
    private(set) var stored: StoredFile?
    let control = UploadControl()

    /// The same video to the same path goes on with an upload the app's last run left, or answers at once when it is done.
    func send(_ video: URL, to path: String) async throws {
        stored = try await pb.storage.bucket("videos").upload(contentsOf: video, path: path, options: .init(
            onProgress: { [weak self] sent in Task { @MainActor in self?.fraction = sent.fraction } },
            control: control
        ))
    }
}

struct VideoUploadView: View {
    let upload: VideoUpload
    @State private var paused = false

    var body: some View {
        ProgressView(value: upload.fraction)
        Button(paused ? "Go on" : "Pause") {
            paused.toggle()
            if paused { upload.control.pause() } else { upload.control.resume() }
        }
        Button("Cancel", role: .cancel) { upload.control.cancel() }
    }
}
```

- **`cancel()` leaves nothing behind.** What was sent is deleted, and `upload` throws a `PalbaseError` with the code `upload_cancelled`. Cancelling the task only stops waiting: the next try goes on.
- **A file of 16 MiB or less goes in one request.** `pause()` does not hold it once it is on its way; `cancel()` ends it.
- **The file is the app's to delete once `onProgress` was told.** The SDK keeps its own copy of it until the upload is done, which takes no room on the disk while the two are the same.
- **What a person sends stays theirs.** When they sign out, or somebody else signs in, their unfinished uploads end and nothing of their files stays with the SDK. One whose session merely ran out finds them when they sign in again.
- **The bucket says how large.** Without a size limit it takes 5 GiB, and up to 256 GiB when it names one ([Large files](https://palbase.studio/docs/backend/storage#large-files)).

## Smaller videos

A minute an iPhone takes in 4K at 60 frames a second is some 400 MB. `compress` makes a smaller video of it on the device and sends that, about 70 MB:

```swift
import Foundation
import Palbase
import PalbaseStorage

func post(_ video: URL) async throws -> StoredFile {
    try await pb.storage.bucket("videos").upload(contentsOf: video, options: .init(
        compress: VideoCompression { made in print("Preparing: \(Int(made * 100))%") },
        onProgress: { sent in print("Sending: \(Int(sent.fraction * 100))%") }
    ))
}
```

- **What is made** is an MP4 with H.264 video and AAC sound, which every screen plays. Its shorter side is 1080 pixels at most, and `VideoCompression(maxResolution: 720)` makes it smaller still. An HDR video is turned into the colours every screen shows. Where and when it was taken is not sent.
- **What goes as it is:** a file that is no video, one that would not get at least a fifth smaller, and one the device could not make smaller. Nothing fails because of `compress`. Such a file keeps what the camera wrote in it, where it was taken included.
- **It is made while the app is open.** A video the app left before it was ready is begun again once the app is back. From then on it is sent like any [large file](#large-files), in the background too, and it is not made a second time when the upload goes on.
- **The stored file is the smaller one.** Its type is `video/mp4`, and a path the SDK gave it ends in `.mp4`. A `path` you name is kept as you wrote it, so name one that ends in `.mp4`. `checksumSha256` says what your file is, and is not used for the smaller one.

Leave `compress` out where the original matters, as in an editing app.

## Videos

A bucket that has [videos made ready to play](https://palbase.studio/docs/backend/videos) gives each one a `video`, and `PalbaseVideoUI` has a [player for it](https://palbase.studio/docs/ios/videos): `VideoView(clip)`. It waits for one that is still being made ready.

- **Its cover is a picture like any other:** `clip.picture("cover", width: 540)`, and the bucket's own renditions are made of it.
- **`video.downloadUrl`** is one MP4 to keep or share, once the state is `.ready`.
- **`pb.storage.file(ref).prepareVideo()`** has a video made ready that was there before the bucket's setting, and `prepareVideo(coverAt: 12)` moves its cover.

## Showing a picture

`picture(_:width:links:)` gives the smallest of the file's sizes that fills the place it is shown in, `width` pixels wide, with the dimensions to reserve for it. `placeholder` is a blurred picture drawn from the file's `thumbhash`, with nothing downloaded:

```swift
import Palbase
import PalbaseStorage
import SwiftUI

struct PhotoCell: View {
    let photo: StoredFile
    @Environment(\.displayScale) private var scale

    var body: some View {
        let picture = photo.picture(width: Int(180 * scale))
        AsyncImage(url: picture.url) { image in
            image.resizable()
        } placeholder: {
            if let blurred = photo.placeholder { Image(decorative: blurred, scale: 1).resizable() }
        }
        .aspectRatio(CGFloat(picture.width ?? 1) / CGFloat(picture.height ?? 1), contentMode: .fit)
        .frame(width: 180)
    }
}
```

Name a rendition to have its shape instead of the picture's own: `photo.picture("square", width: 540)` is the smallest square size that fills 540 pixels.

## One file

Keep a file's `ref` to ask about it later. `pb.storage.file(ref)` is that version of it, wherever it was moved:

```swift
import Foundation
import Palbase
import PalbaseStorage

/// A private file's address, for a quarter of an hour. Ask again once it ends.
func open(_ ref: FileRef) async throws -> URL {
    try await pb.storage.file(ref).links(expiresIn: 900).url
}

/// A list of private photos, opened with one request: nil for one that is gone, or not this user's to read.
func open(_ photos: [StoredFile]) async throws -> [Picture?] {
    let links = try await pb.storage.links(photos.map(\.ref))
    return zip(photos, links).map { photo, link in link.map { photo.picture(links: $0) } }
}

/// A wide picture of a photo that was uploaded long ago. Made once, however many ask.
func banner(_ photo: StoredFile) async throws -> URL? {
    try await pb.storage.file(photo.ref).output(.init(aspect: "16:9", format: .webp, name: "banner", width: 1600)).url
}
```

| Method | What it does |
|---|---|
| `get()` | The file as it is now |
| `links(expiresIn:)` | Where the file and its renditions are read, for an hour at most. `expiresIn` is the longest they live, in seconds: they may end up to a quarter of it sooner, and `expiresAt` says when. `pb.storage.links(_:)` asks for up to 100 files at once. |
| `revokeLinks()` | Ends every link of the file given out until now |
| `output(_:wait:)`, `outputs()` | A picture made of the file now, and the ones it was asked for |
| `prepareVideo(coverAt:)` | Has its video made ready to play, and answers how far it is ([Videos](#videos)) |
| `setCaptions(_:_:label:)`, `removeCaptions(_:)` | Its video's captions in one language, as WebVTT ([Captions](https://palbase.studio/docs/backend/videos#captions)) |
| `report(_:note:)` | Says that something is wrong with the file ([Reports](https://palbase.studio/docs/backend/videos#reports-and-closing-a-file)) |
| `delete()` | Deletes this version, and no later one |

Give a link to an `AsyncImage`, or read the bytes with `pb.storage.download(from:)`. It takes a file's `url` and its `variants` too.

A link opens the file for whoever holds it, and ends sooner when the user signs out or its owner calls `revokeLinks()`: `StorageFailure` says `.expired`, and `links()` gives another. The link of a file that was replaced or deleted says `.notFound` ([Links to private files](https://palbase.studio/docs/backend/storage#links-to-private-files)).

## A URL your backend signed

When your code decides about each upload, a route of your backend signs a URL for it ([Direct Uploads](https://palbase.studio/docs/backend/direct-uploads)):

```ts
// src/modules/avatars/avatars.controller.ts
import { Body, Controller, Palbase, Post, User, z, type UserT } from "palbase/backend";

const UploadRequest = z.object({ contentType: z.string().max(100) });
type UploadRequest = z.infer<typeof UploadRequest>;

@Controller("/avatars")
export class AvatarsController {
  // The user asks; the backend decides the path, the ceiling and the owner.
  @Post("/upload-url", { rateLimit: { max: 10, window: 60 } })
  async uploadUrl(@Body(UploadRequest) body: UploadRequest, @User() user: UserT): Promise<{ url: string; path: string }> {
    const ext = body.contentType === "image/png" ? "png" : "jpg";
    const path = `${user.id}/avatar-${Date.now()}.${ext}`;
    const signed = await Palbase.storage.createUploadUrl({
      path: { bucket: "avatars" },
      body: { path, expires_in: 300, max_bytes: 2 * 1024 * 1024, owner_id: user.id },
    });
    return { url: signed.data.url, path };
  }
}
```

The app asks for the URL through its [generated client](https://palbase.studio/docs/ios/backend-calls), then sends the bytes to it:

```swift
import Foundation
import Palbase
import Palbe
import PalbaseStorage

func uploadAvatar(_ png: Data) async throws {
    let grant = try await pb.backend.avatars.uploadUrl(.init(contentType: "image/png"))
    guard let url = URL(string: grant.url) else { return }
    let stored = try await pb.storage.upload(png, to: url, contentType: "image/png")
    print(stored.bucket, stored.size, stored.width ?? 0)
}
```

| Method | What it does |
|---|---|
| `upload(_:to:contentType:)`, `upload(contentsOf:to:contentType:)` | Writes the bytes, or a file on the device, at an upload URL your backend signed, and returns the `StoredFile`. It takes `coverAt`, `onProgress`, `control` and `background` too. |
| `download(from:)` | Reads a file at a download URL your backend signed (`Palbase.storage.createSignedUrl`), as it reads a link |
| `publicObject(bucket:path:)` | Reads whatever is at a path of a public bucket now |
| `publicURL(bucket:path:)` | The address of a path in a public bucket. A file's own `url` is the better one to keep: it never shows other bytes. |

A signed upload URL is taken only at the project's own address. An address to read is taken there and at the project's [CDN address](https://palbase.studio/docs/backend/storage#the-cdn), which most of them name: hand it to `download(from:)` as it was given. A URL that names another host, or another project at the CDN, is refused before anything is sent (`foreign_signed_url`), and one that is neither a file's address nor a signed URL is `invalid_signed_url`.

## When a call is refused

A refusal is a `PalbaseError`, and `StorageFailure(error)` says what it means for the app, in the same words as every other SDK ([what to do about each](https://palbase.studio/docs/backend/storage#when-a-call-is-refused)):

| `StorageFailure` | For example |
|---|---|
| `.denied` | No one is signed in, the bucket does not let users write, or a signed URL no longer holds |
| `.expired` | A link that ended |
| `.notFound` | The file was deleted or replaced |
| `.conflict` | `createOnly`, and a file is there |
| `.tooLarge` | The file is larger than the bucket takes, or the user's room is used up |
| `.temporary` | No network, or too many requests |
| `.unsupported` | A type the bucket does not take, or a call the project's storage does not know |
| `.invalid` | A picture that cannot be read |

Your backend learns of an upload from the `file.uploaded` event ([Event Hooks](https://palbase.studio/docs/backend/hooks)).

## Related

- [Storage in your backend](https://palbase.studio/docs/backend/storage): buckets, who reads and writes them, renditions, links and the CDN
- [Direct Uploads](https://palbase.studio/docs/backend/direct-uploads): what an upload URL grants, and upload routes
- [Calling Your Backend](https://palbase.studio/docs/ios/backend-calls): the generated client the grant comes through
