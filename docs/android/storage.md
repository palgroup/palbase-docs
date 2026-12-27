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

A `StoredFile` is the same object everywhere, with the same names in its JSON: `url` and `variants["medium"]` are whole HTTPS addresses to keep in your database and show later, on any platform. [Its fields](https://palbase.studio/docs/backend/storage#a-stored-file) are the backend's: `ref`, `bucket`, `path`, `url`, `variants`, `variantDetails`, `size`, `contentType`, `checksum`, `width`, `height`, `thumbhash`, `ownerId`, `createdAt`, `updatedAt`. It is `@Serializable`, so your own backend's answers can carry one.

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
| `checksumSha256` | The bytes' SHA-256 in hex: bytes that do not match are refused |
| `idempotencyKey` | The same key for the same file sent again: it is stored once, at one path |

A file is sent once, and the app decides when to send it again. Keep an `idempotencyKey` with the file until the upload is answered, and give the same one on the next try:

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
