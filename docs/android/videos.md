> The full documentation index: https://palbase.studio/llms.txt

# Videos

`studio.palbase:palbase-video-ui` plays the videos of a bucket that has them [made ready to play](https://palbase.studio/docs/backend/videos). It is Android's own player, Media3, in Compose: its controls, the full screen, the picture that stays over other apps, and captions. The SDK brings the cover, the address, the feed and the videos a person keeps.

```kotlin title="app/build.gradle.kts"
dependencies {
    implementation("studio.palbase:palbase-video-ui")
}
```

## Quick example

A stored file is a composable:

```kotlin
import androidx.compose.runtime.Composable
import studio.palbase.storage.StoredFile
import studio.palbase.video.ui.VideoOptions
import studio.palbase.video.ui.VideoView

@Composable
fun Clip(clip: StoredFile) = VideoView(pb, clip, options = VideoOptions(title = "Cappadocia at dawn"))
```

`VideoView` takes the stored file, or the `ref` you kept of it: with the whole file its place has its shape at once. A public video and a private one are the same to write. The player:

- **asks for a private video's address** as the signed-in user, and has it go on for as long as they may see it;
- **waits for a video that is still being made ready**, and opens by itself;
- **goes on by itself** when the connection is back;
- **plays what the person [kept on the phone](#videos-kept-on-the-phone)** from the phone;
- **stays where it was** as the phone turns, and as a list moves on and back;
- **says how it played**: [how many, how fast, what failed](https://palbase.studio/docs/backend/videos#how-it-plays).

In the full screen, leaving the app keeps the video in a small window over the others. In your own screens, call your activity's `enterPictureInPictureMode()` where you want the same.

## Options

| `VideoOptions` | What it does |
|---|---|
| `autoPlay` | Plays by itself while it is on the screen, and is held while it is not |
| `muted` | Without sound. A video that plays by itself is, unless you say otherwise, so that the music the person listens to goes on. |
| `loop` | Begins again at its end |
| `captions` | The language its captions are shown in from the start, `"en"`. Null: what the person chose for the whole device. They can change it. |
| `title` | What it is called, on the lock screen and for a person who does not see it |

`VideoView(pb, clip, Modifier.size(160.dp), fit = VideoFit.COVER, controls = false)` fills a place of its own size and shows no controls. Without `fit` the video is as wide as its place, in the picture's own shape. The words over the picture are English until you give yours: `labels = VideoLabels(…)`.

## A feed

`VideoFeed` plays the video on the screen, has the next two and the one before ready, and lets the rest go:

```kotlin
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.pager.VerticalPager
import androidx.compose.foundation.pager.rememberPagerState
import androidx.compose.material3.Text
import androidx.compose.material3.TextButton
import androidx.compose.runtime.Composable
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.remember
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import studio.palbase.storage.StoredFile
import studio.palbase.video.ui.VideoFeed
import studio.palbase.video.ui.VideoView

@Composable
fun Feed(clips: List<StoredFile>) {
    val feed = remember { VideoFeed(pb) }
    LaunchedEffect(clips) { feed.files = clips }

    Box {
        VerticalPager(rememberPagerState { clips.size }, key = { clips[it].ref.objectId }) { page ->
            VideoView(clips[page], feed, Modifier.fillMaxSize())
        }
        TextButton({ feed.isMuted = !feed.isMuted }, Modifier.align(Alignment.TopEnd)) { Text(if (feed.isMuted) "Sound on" else "Sound off") }
    }
}
```

The sound is one choice for the whole feed, and it begins without. The addresses of the private ones are asked for together, in one request.

## Buttons of your own

Hold a `VideoPlayback`, show it without controls, and draw over it. Its `player` is the Media3 `Player`, for everything it does not name itself, and null until the video was first needed:

```kotlin
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.material3.Text
import androidx.compose.material3.TextButton
import androidx.compose.runtime.Composable
import androidx.compose.runtime.remember
import studio.palbase.storage.StoredFile
import studio.palbase.video.ui.VideoPlayback
import studio.palbase.video.ui.VideoView

@Composable
fun BareClip(clip: StoredFile) {
    val playback = remember(clip.ref) { VideoPlayback(pb, clip) }
    Column {
        VideoView(playback, controls = false)
        Row {
            TextButton({ if (playback.isPlaying) playback.pause() else playback.play() }) { Text(if (playback.isPlaying) "Pause" else "Play") }
            TextButton({ playback.player?.seekBack() }) { Text("Back") }
        }
    }
}
```

`playback.status` is `Loading`, `Preparing` (just stored, and still being made ready), `Ready` or `Failed`:

| `failure` | What it means |
|---|---|
| `DENIED` | It is gone, closed, or not this person's to see |
| `UNPLAYABLE` | The file is not a video that can be played. `playback.error` says why. |
| `NETWORK` | It did not come. It is tried again when the connection is back, or by `retry()`. |

## Where your server decides

When a bucket is closed to the app's users and [your own server says who watches](https://palbase.studio/docs/backend/videos#who-may-watch), give the playback its answer in place of a file. It is asked again as the links end:

```kotlin
import androidx.compose.runtime.Composable
import androidx.compose.runtime.remember
import studio.palbase.backend.call
import studio.palbase.generated.*
import studio.palbase.video.ui.VideoPlayback
import studio.palbase.video.ui.VideoView

@Composable
fun Lesson(id: String) = VideoView(remember(id) { VideoPlayback(pb) { pb.backend.call("lessons/$id/links") } })
```

## Videos kept on the phone

`pb.videoDownloads` keeps videos to watch without a connection. They go on downloading while the app is in the background, and a `VideoView` of one plays what is kept:

```kotlin
import androidx.compose.foundation.layout.Column
import androidx.compose.material3.LinearProgressIndicator
import androidx.compose.material3.Text
import androidx.compose.material3.TextButton
import androidx.compose.runtime.Composable
import androidx.compose.runtime.collectAsState
import androidx.compose.runtime.getValue
import androidx.compose.runtime.rememberCoroutineScope
import kotlinx.coroutines.launch
import studio.palbase.storage.StoredFile
import studio.palbase.video.ui.VideoDownloads
import studio.palbase.video.ui.VideoView
import studio.palbase.video.ui.videoDownloads

@Composable
fun KeptClips(clip: StoredFile) = Column {
    val scope = rememberCoroutineScope()
    val videos by pb.videoDownloads.videos.collectAsState()
    for (video in videos) when (val state = video.state) {
        is VideoDownloads.State.Downloading -> LinearProgressIndicator({ state.done.toFloat() })
        VideoDownloads.State.Ready -> VideoView(pb, video.ref)
        is VideoDownloads.State.Failed -> Text("${video.title} did not come")
    }
    TextButton({ scope.launch { pb.videoDownloads.keep(clip, title = "Cappadocia at dawn", maxResolution = 720) } }) { Text("Keep it") }
    TextButton({ scope.launch { pb.videoDownloads.remove(clip.ref) } }) { Text("Delete it") }
}
```

- **They are the person's who kept them.** Once they sign out, or somebody else signs in, they are deleted. One whose session merely ran out finds them when they sign in again.
- **One the person may no longer see is deleted** the next time the app is online. A private one plays for 30 days without that being asked.
- **Its captions come with it**, and the largest quality up to `maxResolution`.

## Captions, and reporting a video

`pb.storage.file(ref).setCaptions("tr", webVTT)` gives a video captions, and `report(reason, note)` says that something is wrong with it. Both are in full on the [backend's page](https://palbase.studio/docs/backend/videos#captions).

```kotlin
import studio.palbase.storage.FileReportReason
import studio.palbase.storage.StoredFile
import studio.palbase.storage.storage

suspend fun report(clip: StoredFile) = pb.storage.file(clip.ref).report(FileReportReason.SPAM, note = "The same clip ten times")
```

## Related

- [Videos](https://palbase.studio/docs/backend/videos) — the bucket's setting, covers, captions, how they play, reports
- [Storage](https://palbase.studio/docs/android/storage) — sending a video, smaller and in the background
