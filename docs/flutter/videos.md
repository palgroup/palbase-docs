> The full documentation index: https://palbase.studio/llms.txt

# Videos

`palbase_video` plays the videos of a bucket that has them [made ready to play](https://palbase.studio/docs/backend/videos), on iPhone, iPad and Android. It is the system's own player on each: its controls, the full screen, the picture that stays over other apps, captions. The package brings the cover, the address, the feed and the videos a person keeps.

```sh
flutter pub add palbase_video
```

## Quick example

A stored file is a widget:

<!-- given: clip: StoredFile -->

```dart
import 'package:flutter/widgets.dart';
import 'package:palbase_project/palbase.dart';
import 'package:palbase_video/palbase_video.dart';

final video = VideoView(pb, clip, options: const VideoOptions(title: 'Cappadocia at dawn'));
```

`VideoView` takes the stored file, or with `VideoView.ref` the `ref` you kept of it: with the whole file its place has its shape at once. A public video and a private one are the same to write. The player:

- **asks for a private video's address** as the signed-in user, and has it go on for as long as they may see it;
- **waits for a video that is still being made ready**, and opens by itself;
- **goes on by itself** when the connection is back;
- **plays what the person [kept on the phone](#videos-kept-on-the-phone)** from the phone;
- **is held while it is out of sight**: another page over it, or a list that moved on;
- **says how it played**: [how many, how fast, what failed](https://palbase.studio/docs/backend/videos#how-it-plays).

On iPhone, add the capability **Background Modes › Audio, AirPlay, and Picture in Picture** to the app's target for the picture over other apps and the sound with the phone locked. On Android, leaving the app from the full screen keeps the video in a small window.

## Options

| `VideoOptions` | What it does |
|---|---|
| `autoPlay` | Plays by itself while it is on the screen, and is held while it is not |
| `muted` | Without sound. A video that plays by itself is, unless you say otherwise, so that the music the person listens to goes on. |
| `loop` | Begins again at its end |
| `captions` | The language its captions are shown in from the start, `'en'`. Null: what the person chose for the whole phone. They can change it. |
| `title` | What it is called, on the lock screen and for a person who does not see it |

`VideoView(pb, clip, fit: VideoFit.cover, controls: false)` fills a place of its own size and shows no controls. Without `fit` the video is as wide as its place, in the picture's own shape. The words over the picture are English until you give yours: `labels: const VideoLabels(tryAgain: 'Tekrar dene')`.

## A feed

`VideoFeed` plays the video on the screen, has the next two and the one before ready, and lets the rest go:

```dart
import 'package:material_ui/material_ui.dart';
import 'package:palbase_flutter/palbase_flutter.dart';
import 'package:palbase_project/palbase.dart';
import 'package:palbase_video/palbase_video.dart';

class Feed extends StatefulWidget {
  const Feed(this.clips, {super.key});

  final List<StoredFile> clips;

  @override
  State<Feed> createState() => _FeedState();
}

class _FeedState extends State<Feed> {
  late final _feed = VideoFeed(pb, files: widget.clips);

  @override
  void didUpdateWidget(Feed old) {
    super.didUpdateWidget(old);
    _feed.files = widget.clips; // a longer list, as the person nears its end
  }

  @override
  void dispose() {
    _feed.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) => Stack(
    children: [
      PageView.builder(
        scrollDirection: Axis.vertical,
        itemCount: widget.clips.length,
        itemBuilder: (context, i) => VideoView.inFeed(_feed, widget.clips[i]),
      ),
      SafeArea(
        child: ListenableBuilder(
          listenable: _feed,
          builder: (context, _) => IconButton(
            onPressed: () => _feed.isMuted = !_feed.isMuted,
            icon: Icon(_feed.isMuted ? Icons.volume_off : Icons.volume_up),
          ),
        ),
      ),
    ],
  );
}
```

The sound is one choice for the whole feed, and it begins without. The addresses of the private ones are asked for together, in one request.

## Buttons of your own

Hold a `VideoPlayback`, show it without controls, and draw over it:

```dart
import 'package:material_ui/material_ui.dart';
import 'package:palbase_flutter/palbase_flutter.dart';
import 'package:palbase_project/palbase.dart';
import 'package:palbase_video/palbase_video.dart';

class BareClip extends StatefulWidget {
  const BareClip(this.clip, {super.key});

  final StoredFile clip;

  @override
  State<BareClip> createState() => _BareClipState();
}

class _BareClipState extends State<BareClip> {
  late final _playback = VideoPlayback(pb, widget.clip);

  @override
  void dispose() {
    _playback.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) => Column(
    children: [
      VideoView.playback(_playback, controls: false),
      ValueListenableBuilder(
        valueListenable: _playback,
        builder: (context, state, _) => TextButton(
          onPressed: state.isPlaying ? _playback.pause : _playback.play,
          child: Text(state.isPlaying ? 'Pause' : 'Play'),
        ),
      ),
      StreamBuilder(
        stream: _playback.time,
        builder: (context, time) => Text('${time.data?.position.inSeconds ?? 0} s'),
      ),
    ],
  );
}
```

`playback.seek(position)` moves it, `playback.options` may change while it plays, and `onEnded` is told each time it reaches its end. Its `value.status` is `loading`, `preparing` (just stored, and still being made ready), `ready` or `failed`, and `value.failure` says why:

| `VideoFailure` | What it means |
|---|---|
| `denied` | It is gone, closed, or not this person's to see |
| `unplayable` | The file is not a video that can be played. `value.error` says why. |
| `network` | It did not come. It is tried again when the connection is back, or by `retry()`. |

## Where your server decides

When a bucket is closed to the app's users and [your own server says who watches](https://palbase.studio/docs/backend/videos#who-may-watch), give the playback its answer in place of a file. It is asked again as the links end:

<!-- given: Future<Map<String, Object?>> lessonLinks(String lesson) -->

```dart
import 'package:palbase_flutter/palbase_flutter.dart';
import 'package:palbase_project/palbase.dart';
import 'package:palbase_video/palbase_video.dart';

/// `lessonLinks` is the app's own: it asks your backend, which answers with what `links` of the file gave it there.
VideoPlayback lesson(String id) => VideoPlayback.links(pb, () async => FileLinks.fromJson(await lessonLinks(id)));
```

## Videos kept on the phone

`pb.videoDownloads` keeps videos to watch without a connection. They go on downloading while the app is in the background, and a `VideoView` of one plays what is kept:

```dart
import 'package:material_ui/material_ui.dart';
import 'package:palbase_flutter/palbase_flutter.dart';
import 'package:palbase_project/palbase.dart';
import 'package:palbase_video/palbase_video.dart';

class KeptClips extends StatelessWidget {
  const KeptClips(this.clip, {super.key});

  final StoredFile clip;

  @override
  Widget build(BuildContext context) => Column(
    children: [
      TextButton(
        onPressed: () => pb.videoDownloads.keep(clip, title: 'Cappadocia at dawn', maxResolution: 720),
        child: const Text('Keep it'),
      ),
      TextButton(onPressed: () => pb.videoDownloads.remove(clip.ref), child: const Text('Delete it')),
      Expanded(
        child: ValueListenableBuilder(
          valueListenable: pb.videoDownloads.videos,
          builder: (context, videos, _) => ListView(
            children: [
              for (final video in videos)
                switch (video.state) {
                  KeptVideoState.downloading => LinearProgressIndicator(value: video.done),
                  KeptVideoState.ready => VideoView.ref(pb, video.ref),
                  KeptVideoState.failed => Text('${video.title} did not come'),
                },
            ],
          ),
        ),
      ),
    ],
  );
}
```

- **They are the person's who kept them.** Once they sign out, or somebody else signs in, they are deleted. One whose session merely ran out finds them when they sign in again.
- **One the person may no longer see is deleted** the next time the app is online. A private one plays for 30 days without that being asked.
- **Its captions come with it**, and the largest quality up to `maxResolution`.

## Captions, and reporting a video

`pb.storage.file(ref).setCaptions('tr', webVtt)` gives a video captions, and `report(reason, note:)` says that something is wrong with it. Both are in full on the [backend's page](https://palbase.studio/docs/backend/videos#captions).

```dart
import 'package:palbase_flutter/palbase_flutter.dart';
import 'package:palbase_project/palbase.dart';

Future<void> report(StoredFile clip) => pb.storage.file(clip.ref).report(FileReportReason.spam, note: 'The same clip ten times');
```

## Related

- [Videos](https://palbase.studio/docs/backend/videos): the bucket's setting, covers, captions, how they play, reports
- [Storage](https://palbase.studio/docs/flutter/storage): sending a video, smaller and in the background
