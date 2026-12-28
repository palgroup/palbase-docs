> The full documentation index: https://palbase.studio/llms.txt

# Storage

`pb.storage` (`studio.palbase:palbase-storage`) reads and writes the project's files from the app. Which of them it may touch is yours to say, in one of three ways:

- **The bucket's rule.** A bucket [opened to the app's users](https://palbase.studio/docs/backend/storage#the-apps-users) takes the signed-in user's own files, with no backend between. This page's quick example.
- **A URL your backend signed**, for one upload or one download ([below](#a-url-your-backend-signed)).
- **An upload route** of your backend that takes the file and can refuse it ([Calling Your Backend](https://palbase.studio/docs/android/backend-calls#uploads)).

A public bucket's files are anyone's to read.

## Quick example

Open the bucket once, in Studio's **Storage › Buckets** or from the CLI:

```sh
palbase storage:buckets:set photos --public --users-read users --users-write owner --user-quota 500MB --types image/* --max-size 10MB
```

The app uploads what the photo picker gave it, and shows what came back:

<!-- given: photo: Uri -->

```kotlin
import studio.palbase.storage.storage

// Read from the picked file as it goes out, not into memory.
val stored = pb.storage.bucket("photos").upload(photo)
println("${stored.url}: ${stored.width} x ${stored.height}")
```

A `StoredFile` is the same object everywhere, with the same names in its JSON: `url` and `variants["medium"]` are whole HTTPS addresses to keep in your database and show later, on any platform. [Its fields](https://palbase.studio/docs/backend/storage#a-stored-file) are the backend's: `ref`, `bucket`, `path`, `url`, `variants`, `variantDetails`, `size`, `contentType`, `checksum`, `width`, `height`, `thumbhash`, `video`, `ownerId`, `createdAt`, `updatedAt`. It is `@Serializable`, so your own backend's answers can carry one.

## A bucket's files

`pb.storage.bucket(name)` is one bucket as the signed-in user sees it. The name is any string, chosen as the app runs.

| Function | What it does |
|---|---|
| `upload(uri, path, options)` | Stores what a content `Uri` names, as a file of the user's own |
| `upload(file, path, options)`, `upload(data, path, options)` | The same for a `File` and a `ByteArray` |
| `list(prefix, limit, cursor)` | The user's own files, newest first, a page at a time: `files` and `nextCursor`, which the last page lacks. `prefix` is matched from the start of the path, the user's ID included |
| `delete(path)` | Deletes the user's own file at a path |

`path` is under the user's own ID (`"$userId/avatar.jpg"`), and a file already there is replaced. Without it the file gets a path no other has. `UploadOptions` takes:

| Option | What it does |
|---|---|
| `contentType` | Used only where the bytes cannot say what they are (HEIC). A `Uri` brings its own. |
| `createOnly` | Refuses to replace a file |
| `outputs` | Pictures to make with it, beside the bucket's renditions: 8 at most ([Pictures](https://palbase.studio/docs/backend/storage#pictures)) |
| `coverAt` | The second of a video its [cover](#videos) shows |
| `checksumSha256` | The bytes' SHA-256 in hex: bytes that do not match are refused |
| `idempotencyKey` | The same key for the same file sent again: it is stored once, at one path |
| `onProgress` | Told how much has gone, as an `UploadProgress`: `loaded`, `total`, `fraction` |
| `compress` | `VideoCompression()` has a [video made smaller](#smaller-videos) on the device before it is sent |
| `control` | An `UploadControl` that pauses, resumes or cancels it |
| `background` | Whether a [large file](#large-files) goes on while the app is in the background and after it was closed: `true` unless you say otherwise |

A file of 16 MiB or less is sent once, and the app decides when to send it again. Keep an `idempotencyKey` with the file until the upload is answered, and give the same one on the next try:

```kotlin
import studio.palbase.runtime.PalbaseError
import studio.palbase.storage.StorageFailure
import studio.palbase.storage.StoredFile
import studio.palbase.storage.UploadOptions
import studio.palbase.storage.storageFailure

/** null: not now. Keep the photo and try again later, with the same key. */
suspend fun send(photo: Uri, key: String): StoredFile? = try {
    pb.storage.bucket("photos").upload(photo, options = UploadOptions(idempotencyKey = key))
} catch (e: PalbaseError) {
    if (e.storageFailure == StorageFailure.TEMPORARY) null else throw e
}
```

## Large files

A file over 16 MiB goes in parts, with nothing to change in your code. A connection that breaks costs one part, and the upload goes on by itself when the network is back. It goes on:

- **while the app is in the background**, and after the system closed it, when Android gives the app its next turn. No service, permission or notification is needed;
- **once the app is opened again**, from what was sent;
- **after an error**, when the app sends the same file again within six days, with a URL signed anew too.

Follow it and steer it with two options, which a [signed URL](#a-url-your-backend-signed) and an [upload route](https://palbase.studio/docs/android/backend-calls#uploads) take too:

```kotlin
import kotlinx.coroutines.flow.MutableStateFlow
import studio.palbase.UploadControl

class VideoUpload {
    val fraction = MutableStateFlow(0.0)

    /** The screen's buttons call its pause(), resume() and cancel(). */
    val control = UploadControl()

    /** The same video to the same path goes on with an upload the app's last run left, or answers at once when it is done. */
    suspend fun send(video: Uri, path: String): StoredFile =
        pb.storage.bucket("videos").upload(video, path, UploadOptions(control = control, onProgress = { fraction.value = it.fraction }))
}
```

- **`cancel()` leaves nothing behind.** What was sent is deleted, and `upload` throws a `PalbaseError` with the code `upload_cancelled`. Cancelling the coroutine only stops waiting: the next try goes on.
- **A file of 16 MiB or less goes in one request.** `pause()` does not hold it once it is on its way; `cancel()` ends it.
- **The file has to be there until the upload is done.** The SDK reads a `File` where it is. What a `Uri` names it goes on reading when its keeper allows that (the photo picker and the file picker do), and copies otherwise when the device has the room.
- **What a person sends stays theirs.** When they sign out, or somebody else signs in, their unfinished uploads end and nothing of their files stays with the SDK. One whose session merely ran out finds them when they sign in again.
- **The bucket says how large.** Without a size limit it takes 5 GiB, and up to 256 GiB when it names one ([Large files](https://palbase.studio/docs/backend/storage#large-files)).

## Smaller videos

A minute a phone takes in 4K is some 300 MB. `compress` makes a smaller video of it on the device and sends that, about 50 MB. It is an artifact of its own, so an app without videos does not carry it:

```kotlin title="app/build.gradle.kts"
dependencies {
    implementation("studio.palbase:palbase-video")
}
```

```kotlin
import studio.palbase.video.VideoCompression

suspend fun post(video: Uri): StoredFile = pb.storage.bucket("videos").upload(
    video,
    options = UploadOptions(
        compress = VideoCompression { made -> println("Preparing: ${(made * 100).toInt()}%") },
        onProgress = { sent -> println("Sending: ${(sent.fraction * 100).toInt()}%") },
    ),
)
```

- **What is made** is an MP4 with H.264 video and AAC sound, which every screen plays. Its shorter side is 1080 pixels at most, and `VideoCompression(maxResolution = 720)` makes it smaller still. An HDR video is turned into the colours every screen shows (Android 10 and later). Where and when it was taken is not sent.
- **What goes as it is:** a file that is no video, one that would not get at least a fifth smaller, and one the device could not make smaller. Nothing fails because of `compress`. Such a file keeps what the camera wrote in it, where it was taken included.
- **It is made while the app runs.** When the app is closed before it was ready, nothing was sent yet, and the app sends the video again. From then on it is sent like any [large file](#large-files), in the background too, and it is not made a second time when the upload goes on.
- **The stored file is the smaller one.** Its type is `video/mp4`, and a path the SDK gave it ends in `.mp4`. A `path` you name is kept as you wrote it, so name one that ends in `.mp4`. `checksumSha256` says what your file is, and is not used for the smaller one.

Leave `compress` out where the original matters, as in an editing app.

## Videos

A bucket that has [videos made ready to play](https://palbase.studio/docs/backend/videos) gives each one a `video`, and `studio.palbase:palbase-video-ui` has a [player for it](https://palbase.studio/docs/android/videos): `VideoView(pb, clip)`. It waits for one that is still being made ready.

- **Its cover is a picture like any other:** `clip.picture("cover", width = 540)`, and the bucket's own renditions are made of it.
- **`video.downloadUrl`** is one MP4 to keep or share, once the state is `READY`.
- **`pb.storage.file(ref).prepareVideo()`** has a video made ready that was there before the bucket's setting, and `prepareVideo(coverAt = 12.0)` moves its cover.

## Showing a picture

`picture(variant, width, links)` gives the smallest of the file's sizes that fills the place it is shown in, `width` pixels wide, with the dimensions to reserve for it. `placeholder` is a blurred `Bitmap` drawn from the file's `thumbhash`, with nothing downloaded:

<!-- given: stored: StoredFile -->

```kotlin
import android.graphics.Bitmap
import studio.palbase.storage.picture
import studio.palbase.storage.placeholder

val picture = stored.picture(width = 540)
val address: String? = picture.url // for Coil, Glide or your own loader
val ratio: Float = (picture.width ?: 1).toFloat() / (picture.height ?: 1)
val blurred: Bitmap? = stored.placeholder
```

Name a rendition to have its shape instead of the picture's own: `stored.picture("square", width = 540)` is the smallest square size that fills 540 pixels.

## One file

Keep a file's `ref` to ask about it later. `pb.storage.file(ref)` is that version of it, wherever it was moved:

```kotlin
import studio.palbase.storage.FileRef
import studio.palbase.storage.PictureRequest
import studio.palbase.storage.StorageAPI

/** A private file's address, for a quarter of an hour. Ask again once it ends. */
suspend fun open(ref: FileRef): String = pb.storage.file(ref).links(expiresIn = 900).url

/** A list of private photos, opened with one request: null for one that is gone, or not this user's to read. */
suspend fun open(photos: List<StoredFile>): List<String?> =
    photos.zip(pb.storage.links(photos.map { it.ref })) { photo, links -> links?.let { photo.picture(links = it).url } }

/** A wide picture of a photo that was uploaded long ago. Made once, however many ask. */
suspend fun banner(photo: StoredFile): String? {
    val wide = PictureRequest(name = "banner", width = 1600, aspect = "16:9", format = StorageAPI.OutputRequest.Format.WEBP)
    return pb.storage.file(photo.ref).output(wide).url
}
```

| Function | What it does |
|---|---|
| `get()` | The file as it is now |
| `links(expiresIn)` | Where the file and its renditions are read, for an hour at most. `expiresIn` is the longest they live, in seconds: they may end up to a quarter of it sooner, and `expiresAt` says when. `pb.storage.links(refs)` asks for up to 100 files at once. |
| `revokeLinks()` | Ends every link of the file given out until now |
| `output(request, wait)`, `outputs()` | A picture made of the file now, and the ones it was asked for |
| `prepareVideo(coverAt)` | Has its video made ready to play, and answers how far it is ([Videos](#videos)) |
| `setCaptions(language, webVTT, label)`, `removeCaptions(language)` | Its video's captions in one language ([Captions](https://palbase.studio/docs/backend/videos#captions)) |
| `report(reason, note)` | Says that something is wrong with the file ([Reports](https://palbase.studio/docs/backend/videos#reports-and-closing-a-file)) |
| `delete()` | Deletes this version, and no later one |

Give a link to your image loader, or read the bytes with `pb.storage.download(url)`. It takes a file's `url` and its `variants` too.

A link opens the file for whoever holds it, and ends sooner when the user signs out or its owner calls `revokeLinks()`: `storageFailure` says `EXPIRED`, and `links()` gives another. The link of a file that was replaced or deleted says `NOT_FOUND` ([Links to private files](https://palbase.studio/docs/backend/storage#links-to-private-files)).

## A URL your backend signed

When your code decides about each upload, a route of your backend signs a URL for it (`Palbase.storage.createUploadUrl`, [Direct Uploads](https://palbase.studio/docs/backend/direct-uploads)). The app sends the bytes to it:

<!-- given: bytes: ByteArray, grantUrl: String -->

```kotlin
// grantUrl: what your backend's route answered, an upload URL it signed.
val avatar = pb.storage.upload(bytes, signedUrl = grantUrl, contentType = "image/jpeg")
println("${avatar.bucket}: ${avatar.size} bytes, ${avatar.contentType}")
```

`upload` takes a `File` and a `Uri` the same way, and `coverAt`, `compress`, `control`, `background` and `onProgress` as a bucket's does.

The URL's conditions (the bucket, the path, the expiry, the ceiling, the types, the owner) are all covered by its signature, so a URL changed on the device opens nothing.

A private object is read the same way, with a download URL the backend signed (`Palbase.storage.createSignedUrl`):

<!-- given: signedUrl: String -->

```kotlin
val downloaded: ByteArray = pb.storage.download(signedUrl)
```

A signed upload URL is taken only at the project's own address, the configuration's `url`. An address to read is taken there and at the project's [CDN address](https://palbase.studio/docs/backend/storage#the-cdn), which most of them name: hand it to `download` as it was given. A URL that names another host, or another project at the CDN, is refused before anything is sent (`foreign_signed_url`), so a URL from somewhere else never takes the user's request away from the project. A URL that is neither a file's address nor a signed one is `invalid_signed_url`.

## Public buckets by path

Whatever is at a path of a public bucket now needs no user and no URL of the backend's:

```kotlin
val logo: ByteArray = pb.storage.publicObject("public-assets", "logo.png")

// The address itself, for an image loader or a share sheet:
val shared: java.net.URI = pb.storage.publicUrl("public-assets", "logo.png")
```

`publicUrl` is `https://<ref>.palbase.studio/storage/public/{bucket}/{path}`, with each part encoded as one path segment. A file's own `url` is the better address to keep: it never shows other bytes.

## When a call is refused

A refusal is a `PalbaseError`, and its `storageFailure` says what it means for the app, in the same words as every other SDK ([what to do about each](https://palbase.studio/docs/backend/storage#when-a-call-is-refused)):

| `StorageFailure` | For example |
|---|---|
| `DENIED` | No one is signed in, the bucket does not let users write, or a signed URL no longer holds |
| `EXPIRED` | A link that ended |
| `NOT_FOUND` | The file was deleted or replaced |
| `CONFLICT` | `createOnly`, and a file is there |
| `TOO_LARGE` | The file is larger than the bucket takes, or the user's room is used up |
| `TEMPORARY` | No network, or too many requests |
| `UNSUPPORTED` | A type the bucket does not take, or a call the project's storage does not know |
| `INVALID` | A picture that cannot be read |

## Related

- [Storage in your backend](https://palbase.studio/docs/backend/storage): buckets, who reads and writes them, renditions, links and the CDN
- [Direct Uploads](https://palbase.studio/docs/backend/direct-uploads): signing an upload URL, and upload routes
- [Calling Your Backend](https://palbase.studio/docs/android/backend-calls): the route that answers the URL
