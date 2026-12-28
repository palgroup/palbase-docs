> The full documentation index: https://palbase.studio/llms.txt

# Videos

`PalbaseVideoUI` plays the videos of a bucket that has them [made ready to play](https://palbase.studio/docs/backend/videos), on iPhone, iPad and Mac. It is the system's own player: its controls, the full screen, AirPlay, the picture that stays over other apps, captions. The SDK brings the cover, the address, the feed and the videos a person keeps.

## Quick example

Say once whose videos they are, at the root. Then a stored file is a view:

```swift
import Palbase
import PalbaseStorage
import PalbaseVideoUI
import SwiftUI

struct ClipsApp: View {
    let clip: StoredFile

    var body: some View {
        NavigationStack {
            VideoView(clip, options: .init(title: "Cappadocia at dawn"))
        }
        .palbaseVideo(pb)
    }
}
```

`VideoView` takes the stored file, or the `ref` you kept of it: with the whole file its place has its shape at once. A public video and a private one are the same to write. The player:

- **asks for a private video's address** as the signed-in user, and has it go on for as long as they may see it;
- **waits for a video that is still being made ready**, and opens by itself;
- **goes on by itself** when the connection is back;
- **plays what the person [kept on the phone](#videos-kept-on-the-phone)** from the phone;
- **says how it played**: [how many, how fast, what failed](https://palbase.studio/docs/backend/videos#how-it-plays).

Add the capability **Background Modes › Audio, AirPlay, and Picture in Picture** to the app's target for the picture over other apps and the sound with the phone locked.

## Options

| `VideoOptions` | What it does |
|---|---|
| `autoPlay` | Plays by itself while it is on the screen, and is held while it is not |
| `muted` | Without sound. A video that plays by itself is, unless you say otherwise, so that the music the person listens to goes on. |
| `loop` | Begins again at its end |
| `captions` | The language its captions are shown in from the start, `"en"`. Nil: what the person chose for the whole phone. They can change it. |
| `title` | What it is called, on the lock screen and for a person who does not see it |

`VideoView(clip, fit: .cover, controls: false)` fills a place of its own size and shows no controls. Without `fit` the video is as wide as its place, in the picture's own shape. The words over the picture are English until you give yours: `.videoLabels(labels)`.

## A feed

`VideoFeed` plays the video on the screen, has the next two and the one before ready, and lets the rest go:

```swift
import Palbase
import PalbaseStorage
import PalbaseVideoUI
import SwiftUI

struct FeedView: View {
    let clips: [StoredFile]
    @State private var feed = VideoFeed(client: pb)

    var body: some View {
        ScrollView {
            LazyVStack(spacing: 0) {
                ForEach(clips, id: \.ref) { clip in
                    VideoView(clip, in: feed).containerRelativeFrame([.horizontal, .vertical])
                }
            }
        }
        .scrollTargetBehavior(.paging)
        .ignoresSafeArea()
        .onChange(of: clips, initial: true) { feed.files = clips }
        .overlay(alignment: .topTrailing) {
            Button(feed.isMuted ? "Sound on" : "Sound off") { feed.isMuted.toggle() }.padding()
        }
    }
}
```

The sound is one choice for the whole feed, and it begins without. The addresses of the private ones are asked for together, in one request.

## Buttons of your own

Hold a `VideoPlayback`, show it without controls, and draw over it. Its `player` is the `AVPlayer`, for everything it does not name itself:

```swift
import AVKit
import Palbase
import PalbaseStorage
import PalbaseVideoUI
import SwiftUI

struct BareClip: View {
    @State private var playback: VideoPlayback

    init(clip: StoredFile) { _playback = State(initialValue: VideoPlayback(clip, client: pb)) }

    var body: some View {
        VideoView(playback, controls: false)
            .overlay(alignment: .bottom) {
                HStack {
                    Button(playback.isPlaying ? "Pause" : "Play") { playback.isPlaying ? playback.pause() : playback.play() }
                    Button("Back 10 s") { playback.player.seek(to: playback.player.currentTime() - CMTime(seconds: 10, preferredTimescale: 600)) }
                }
            }
    }
}
```

`playback.status` is `.loading`, `.preparing` (just stored, and still being made ready), `.ready` or `.failed`:

| `.failed` | What it means |
|---|---|
| `.denied` | It is gone, closed, or not this person's to see |
| `.unplayable` | The file is not a video that can be played. `playback.error` says why. |
| `.network` | It did not come. It is tried again when the connection is back, or by `retry()`. |

## Where your server decides

When a bucket is closed to the app's users and [your own server says who watches](https://palbase.studio/docs/backend/videos#who-may-watch), give the playback its answer in place of a file. It is asked again as the links end:

```swift
import Palbase
import PalbaseStorage
import PalbaseVideoUI
import Palbe
import SwiftUI

struct LessonView: View {
    @State private var playback: VideoPlayback

    init(lesson id: String) {
        _playback = State(initialValue: VideoPlayback(client: pb) { try await pb.backend.call("lessons/\(id)/links") })
    }

    var body: some View { VideoView(playback) }
}
```

## Videos kept on the phone

`pb.videoDownloads` keeps videos to watch without a connection. They go on downloading while the app is in the background, and a `VideoView` of one plays what is kept:

```swift
import Palbase
import PalbaseStorage
import PalbaseVideoUI
import SwiftUI

struct KeptClips: View {
    let clip: StoredFile

    var body: some View {
        List(pb.videoDownloads.videos) { video in
            switch video.state {
            case .downloading(let done): ProgressView(video.title, value: done)
            case .ready: VideoView(video.ref)
            case .failed: Text("\(video.title) did not come")
            @unknown default: EmptyView()   // a state a later SDK adds
            }
        }
        Button("Keep it") { Task { try? await pb.videoDownloads.keep(clip, title: "Cappadocia at dawn", maxResolution: 720) } }
        Button("Delete it") { pb.videoDownloads.remove(clip.ref) }
    }
}
```

- **They are the person's who kept them.** Once they sign out, or somebody else signs in, they are deleted. One whose session merely ran out finds them when they sign in again.
- **One the person may no longer see is deleted** the next time the app is online. A private one plays for 30 days without that being asked.
- **Its captions come with it**, and the largest quality up to `maxResolution`.
- **iOS downloads nothing of this kind in the Simulator:** try it on a phone.

## Captions, and reporting a video

`pb.storage.file(ref).setCaptions("tr", webVTT)` gives a video captions, and `report(_:note:)` says that something is wrong with it. Both are in full on the [backend's page](https://palbase.studio/docs/backend/videos#captions).

```swift
import Palbase
import PalbaseStorage

func report(_ clip: StoredFile) async throws {
    try await pb.storage.file(clip.ref).report(.spam, note: "The same clip ten times")
}
```

## Related

- [Videos](https://palbase.studio/docs/backend/videos) — the bucket's setting, covers, captions, how they play, reports
- [Storage](https://palbase.studio/docs/ios/storage) — sending a video, smaller and in the background
