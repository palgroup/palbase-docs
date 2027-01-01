> The full documentation index: https://palbase.studio/llms.txt

# Content collections

Your blog, help center or catalogue in your app. You [describe the collections](https://palbase.studio/docs/cli/content-collections) once and publish entries one language at a time. `pb.config.content` reads what is published, and `pb.config.content.editor` lets the people you choose edit it inside your app.

## Quick example

Write the types of your collections into your target. Run the command again when the schema changes:

```sh
palbase types:pull --include content --target swift --file Sources/ContentTypes.swift
```

```swift
import PalbaseFlags

/// The ten newest posts in the reader's language.
func newest() async throws -> [PostsEntry] {
    try await pb.config.content.collection(.posts).orderBy(.publishedAt).limit(10).get().items
}

/// One post, or nil when it is not published in this language.
func post(at slug: String) async throws -> PostsEntry? {
    try await pb.config.content.collection(.posts).bySlug(slug)
}
```

A Markdown field arrives as the text its editor wrote.

## Build a query

A query reads nothing until `get()`, `byId(_:)` or `bySlug(_:)`.

| Member | What it does |
|---|---|
| `orderBy(_:_:)` | Orders the list. A time goes newest first and everything else ascending, unless you say `.asc` or `.desc`. |
| `where(_:_:_:)` | Narrows the list with `.eq`, `.gt`, `.gte`, `.lt` or `.lte`, or with `in:` and several values. The schema needs an index for it. |
| `limit(_:)` | Entries of a page: 20 unless you say, 100 at most. |
| `include(_:)` | Brings the entry behind a reference along, under `included`. |
| `fields(_:as:)` | Only these fields, decoded as a smaller type of yours. |
| `locale(_:)` / `fallbackLocale(_:)` | A language for this query, and the one to use for an entry that is not published in the first. |
| `after(_:)` | Continues from a page's `nextCursor`. |
| `cacheFirst()` | Answers with the page this device read last and reads the current one behind it. |

Without `locale` a query uses the app's language. An entry that is not published in the language asked for is left out of a list. `byId` and `bySlug` answer `nil`.

An old address still finds an entry whose slug changed. Its `slug` holds the current one.

## Show a list that grows

`pager()` keeps every page read so far as one list, and SwiftUI follows it:

```swift
struct Posts: View {
    @State private var posts = pb.config.content.collection(.posts).orderBy(.publishedAt).cacheFirst().pager()

    var body: some View {
        List {
            ForEach(posts.items) { Text($0.title) }
            if posts.error != nil { Text("Could not load. Try again.") }
            if posts.hasMore {
                Button("Show more") { Task { await posts.loadMore() } }.disabled(posts.isLoading)
            }
        }
        .task { await posts.loadMore() }
        .refreshable { await posts.refresh() }
    }
}
```

- Two calls at once are one request, and no entry appears twice.
- When a page fails, the ones before it stay. `loadMore()` tries it again.
- When someone publishes meanwhile, the list starts over from the first page.
- When the account or the language changes, the list empties at once and starts over.

Without a pager, `try await page.next()` reads the page after this one and answers `nil` after the last.

## Follow what is published

```swift
struct Newest: View {
    @State private var title = ""

    var body: some View {
        Text(title).task {
            do {
                for try await page in pb.config.content.collection(.posts).orderBy(.publishedAt).limit(1).updates() {
                    title = page.items.first?.title ?? ""
                }
            } catch {
                title = "Could not load."
            }
        }
    }
}
```

`updates()` answers with the page now and after every publication that changes it. `updates(for:)` follows one entry. After a lost connection the last page stays and the stream catches up by itself. It ends with an error when there is nothing to show yet, or when the person may not read the collection any more.

## Test two versions of an entry

The code above stays as it is. While [an experiment](https://palbase.studio/docs/cli/content-collections#test-two-versions-of-an-entry) runs on an entry, each signed-in person gets one version of it in lists, by id, by slug and inside the entries that include it. A layout or a button of the same experiment comes from the same variant.

Count the person once the entry is on screen:

```swift
func introDidAppear(postID: String, eventID: UUID) async throws -> Bool {
    try await pb.config.reportVisible("reader_intro_visible", target: "entry:posts/\(postID)", eventID: eventID)
}
```

`updates()`, `updates(for:)` and `pager()` read again when the experiment starts, ends or gets a winner. A person who is not signed in and a language named with `.locale(_:)` get the published entry. [Reporting a view](https://palbase.studio/docs/ios/flags#shared-trials) works as for any shared trial.

## Let people edit

The people you choose edit signed in with [their account of your app](https://palbase.studio/docs/ios/auth). They need no Palbase account. You say who may do what:

```sh
palbase remote:content:access:grant --user deniz@example.com --collection posts --locale tr --role publisher -E staging
```

An `editor` saves drafts. A `publisher` also publishes, unpublishes and restores.

```swift
func saveTitle(_ title: String, of id: String) async throws -> Int {
    let posts = pb.config.content.editor.collection(.posts)
    let draft = try await posts.get(id: id, locale: "tr")
    return try await posts.update(id: id, locale: "tr", ifRevision: draft.revision, fields: PostsDraft(title: title)).revision
}

/// What keeps the draft from being published, or nothing once it is.
func publish(_ id: String, revision: Int) async throws -> [String] {
    let posts = pb.config.content.editor.collection(.posts)
    let review = try await posts.review(id: id, locale: "tr", .publish(revision: revision))
    guard review.isReady else { return review.issues.map(\.message) }
    _ = try await posts.publish(id: id, locale: "tr", revision: revision, reviewId: review.id)
    return []
}
```

`editor.capabilities()` answers every collection and language the person was given. `update` changes the fields you set. To empty one, name it in `clearing`. Show `review.changes` before you publish: after any edit the review is refused with `review_stale`.

The server checks the right on every call. When you take it back with `remote:content:access:revoke`, a screen that is already open cannot save or publish any more. The [web page](https://palbase.studio/docs/web/content#let-your-customers-edit) lists every member and error code. They are the same here.

## Related

- [Content collections in the CLI](https://palbase.studio/docs/cli/content-collections)
- [Remote Config](https://palbase.studio/docs/ios/flags)
