> The full documentation index: https://palbase.studio/llms.txt

# Storage

`pb.storage` reads and writes the project's files from the app. Which of them it may touch is yours to say: a bucket opened to the app's people takes the signed-in person's own files, an address your backend signed takes one upload or one download, and an [upload route](https://palbase.studio/docs/flutter/backend-calls#uploads) of your backend decides on each file. A public bucket's files are anyone's to read.

## Quick example

Open the bucket once, in Studio's **Storage › Buckets** or from the CLI:

```sh
palbase storage:buckets:set photos --public --users-read users --users-write owner --user-quota 500MB --types image/* --max-size 10MB
```

<!-- given: photo: String -->

```dart
// Read from the device as it is sent, not into memory.
final stored = await pb.storage.bucket('photos').upload(PalbaseFile.path(photo));

final picture = FadeInImage(
  placeholder: stored.placeholder!,
  image: NetworkImage(stored.picture(width: 400).url!),
);
```

`upload` answers a `StoredFile`, the same object in every Palbase SDK and on your backend: `ref`, `bucket`, `path`, `url`, `variants`, `size`, `contentType`, `width`, `height`, `thumbhash` and more ([its fields](https://palbase.studio/docs/backend/storage#a-stored-file)). `toJson` and `StoredFile.fromJson` keep it and read it back.

## A bucket's files

| Method of `pb.storage.bucket(name)` | What it does |
|---|---|
| `upload(file, path:, createOnly:, outputs:, checksumSha256:, idempotencyKey:)` | Stores a `PalbaseFile`: one on the device, or bytes the app holds. [Large files](#large-files) and [videos](#smaller-videos) have more to it. |
| `list(prefix:, limit:, cursor:)` | The person's own files, newest first: `files`, and `nextCursor`, null on the last page |
| `delete(path)` | Deletes the person's own file at a path |

A `path` is under the person's own id (`'$userId/avatar.jpg'`), and a file already there is replaced unless `createOnly`. Without a path the file gets one no other has.

The app decides when to send a file again. Keep an `idempotencyKey` with it until the upload is answered, and give the same one on the next try:

```dart
/// Null: not now. Keep the photo and try again later, with the same key.
Future<StoredFile?> send(String photo, String key) async {
  try {
    return await pb.storage.bucket('photos').upload(PalbaseFile.path(photo), idempotencyKey: key);
  } on PalbaseException catch (e) {
    if (e.storageFailure == StorageFailure.temporary) return null;
    rethrow;
  }
}
```

## Large files

A file over 16 MiB goes in parts, with nothing to change in your code. A connection that breaks costs one part, and the same file sent again goes on where it was, for six days. It goes on while the app is in the background, and after it was closed; `background: false` turns that off.

`onProgress` says how much was sent, and a `PalbaseUploadControl` holds the upload, lets it go on or ends it:

```dart
import 'package:material_ui/material_ui.dart';
import 'package:palbase_flutter/palbase_flutter.dart';
import 'package:palbase_project/palbase.dart';

class VideoUpload extends StatefulWidget {
  const VideoUpload(this.video, {super.key});

  /// Where it is on the device.
  final String video;

  @override
  State<VideoUpload> createState() => _VideoUploadState();
}

class _VideoUploadState extends State<VideoUpload> {
  final _control = PalbaseUploadControl();
  double _fraction = 0;

  Future<void> _send() async {
    await pb.storage
        .bucket('videos')
        .upload(PalbaseFile.path(widget.video), control: _control, onProgress: (sent) => setState(() => _fraction = sent.fraction));
  }

  @override
  Widget build(BuildContext context) => Column(
    children: [
      LinearProgressIndicator(value: _fraction),
      TextButton(onPressed: _send, child: const Text('Send')),
      TextButton(
        onPressed: () => setState(_control.isPaused ? _control.resume : _control.pause),
        child: Text(_control.isPaused ? 'Go on' : 'Pause'),
      ),
      TextButton(onPressed: _control.cancel, child: const Text('Cancel')),
    ],
  );
}
```

- **`cancel()` leaves nothing behind.** What was sent is deleted, and `upload` throws a `PalbaseException` with the code `upload_cancelled`.
- **A file of 16 MiB or less goes in one request.** `pause()` does not hold it once it is on its way; `cancel()` ends it.
- **What a person sends stays theirs.** When they sign out, or somebody else signs in, their unfinished uploads end and nothing of their files stays with the SDK. One whose session merely ran out finds them when they sign in again.
- **The bucket says how large.** Without a size limit it takes 5 GiB, and up to 256 GiB when it names one ([Large files](https://palbase.studio/docs/backend/storage#large-files)).

## Smaller videos

A minute a phone takes in 4K is some 300 MB or more. `compress` makes a smaller video of it on the device and sends that. It is in the package [`palbase_video`](https://palbase.studio/docs/flutter/videos):

```dart
import 'package:flutter/foundation.dart';
import 'package:palbase_flutter/palbase_flutter.dart';
import 'package:palbase_project/palbase.dart';
import 'package:palbase_video/palbase_video.dart';

Future<StoredFile> post(String video) => pb.storage
    .bucket('videos')
    .upload(
      PalbaseFile.path(video),
      compress: VideoCompression(onProgress: (made) => debugPrint('Preparing: ${(made * 100).round()}%')),
      onProgress: (sent) => debugPrint('Sending: ${(sent.fraction * 100).round()}%'),
    );
```

- **What is made** is an MP4 with H.264 video and AAC sound, which every screen plays. Its shorter side is 1080 pixels at most, and `VideoCompression(maxResolution: 720)` makes it smaller still. An HDR video is turned into the colours every screen shows. Where and when it was taken is not sent.
- **What goes as it is:** a file that is no video, one that would not get at least a fifth smaller, and one the device could not make smaller. Nothing fails because of `compress`. Such a file keeps what the camera wrote in it, where it was taken included.
- **It is made while the app is open.** A video the app left before it was ready is begun again once the app is back. From then on it is sent like any [large file](#large-files).
- **The stored file is the smaller one.** Its type is `video/mp4`, and a path the SDK gave it ends in `.mp4`. A `path` you name is kept as you wrote it, so name one that ends in `.mp4`. `checksumSha256` says what your file is, and is not used for the smaller one.

Leave `compress` out where the original matters, as in an editing app.

## Videos

A bucket that has [videos made ready to play](https://palbase.studio/docs/backend/videos) gives each one a `video`, and `palbase_video` has a [player for it](https://palbase.studio/docs/flutter/videos): `VideoView(pb, clip)`. It waits for one that is still being made ready.

- **Its cover is a picture like any other:** `clip.picture(variant: 'cover', width: 540)`, and the bucket's own renditions are made of it. `coverAt:` on an upload chooses the moment it shows.
- **`video.downloadUrl`** is one MP4 to keep or share, once the state is `ready`.
- **`pb.storage.file(ref).prepareVideo()`** has a video made ready that was there before the bucket's setting, and `prepareVideo(coverAt: const Duration(seconds: 12))` moves its cover.

## Showing a picture

`picture(width:)` gives the smallest of the file's sizes that fills `width` pixels, with its own `width` and `height` to lay out by. Give it the logical width times the screen's ratio. `placeholder` is a blurred `ImageProvider` made from the file's `thumbhash`, with nothing downloaded; it is null for a file that is no picture. `picture(variant: 'square')` keeps one rendition's shape.

<!-- given: stored: StoredFile -->

```dart
class Photo extends StatelessWidget {
  const Photo(this.file, {super.key});

  final StoredFile file;

  @override
  Widget build(BuildContext context) {
    final picture = file.picture(width: (300 * MediaQuery.devicePixelRatioOf(context)).round());
    return AspectRatio(
      aspectRatio: (picture.width ?? 1) / (picture.height ?? 1),
      child: picture.url == null ? null : Image.network(picture.url!),
    );
  }
}
```

## Private files

A private file has no address of its own. `links` makes ones that end:

```dart
/// A list of private photos, opened with one request: null for one that is gone, or not this person's to read.
Future<List<String?>> open(List<StoredFile> photos) async {
  final links = await pb.storage.links([for (final photo in photos) photo.ref], expiresIn: const Duration(minutes: 15));
  return [for (final (i, photo) in photos.indexed) links[i] == null ? null : photo.picture(links: links[i]).url];
}
```

A link opens the file for whoever holds it until it ends. `pb.storage.download(url)` reads the bytes at a link, a file's `url` or one of its variants.

## One file

Keep a file's `ref` to ask about it later. `pb.storage.file(ref)` is that version of it:

| Method | What it does |
|---|---|
| `get()` | The file as it is now |
| `output(request, wait:)`, `outputs()` | Makes a picture of it, and lists the ones made |
| `prepareVideo(coverAt:)`, `setCaptions(language, webVtt)`, `removeCaptions(language)` | For a [video](https://palbase.studio/docs/flutter/videos) |
| `report(reason, note:)` | Tells your team that something is wrong with it |
| `revokeLinks()` | Ends every link of it given out until now |
| `delete()` | Deletes this version |

<!-- given: ref: FileRef -->

```dart
const wide = PictureRequest(name: 'banner', width: 1600, aspect: '16:9');
final banner = await pb.storage.file(ref).output(wide);
debugPrint('${banner.state}: ${banner.url}');
```

## An address your backend signed

<!-- given: bytes: Uint8List, uploadUrl: String -->

```dart
// uploadUrl: what a route of your backend answered, from Palbase.storage.createUploadUrl.
final avatar = await pb.storage.uploadTo(uploadUrl, PalbaseFile.bytes(bytes, name: 'me.jpg', contentType: 'image/jpeg'));
```

`PalbaseFile.path` sends a file on the device, read as it is sent, and the call takes `compress`, `coverAt`, `onProgress`, `control` and `background` as a bucket's `upload` does.

Everything the address allows is covered by its signature, so one changed on the device opens nothing ([Direct Uploads](https://palbase.studio/docs/backend/direct-uploads)).

## When a call is refused

A refusal is a `PalbaseException`, and its `storageFailure` says what it means for the app ([what to do about each](https://palbase.studio/docs/backend/storage#when-a-call-is-refused)):

| `StorageFailure` | For example |
|---|---|
| `denied` | No one is signed in, or the bucket does not let people write |
| `expired` | A link that ended |
| `notFound` | The file was deleted or replaced |
| `conflict` | `createOnly`, and a file is there |
| `tooLarge` | The file is larger than the bucket takes, or the person's room is used up |
| `temporary` | No network, or too many requests |
| `unsupported` | A type the bucket does not take |
| `invalid` | A picture that cannot be read |

## Related

- [Storage in your backend](https://palbase.studio/docs/backend/storage): buckets, who reads and writes them, renditions and links
- [Direct Uploads](https://palbase.studio/docs/backend/direct-uploads): signing an address, and upload routes
- [Videos](https://palbase.studio/docs/flutter/videos): a stored video's player, feeds, and videos kept on the phone
