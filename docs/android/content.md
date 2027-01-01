> The full documentation index: https://palbase.studio/llms.txt

# Content collections

Your blog, help center or catalogue in your app. You [describe the collections](https://palbase.studio/docs/cli/content-collections) once and publish entries one language at a time. `pb.config.content` reads what is published, and `pb.config.content.editor` lets the people you choose edit it inside your app.

## Quick example

Write the types of your collections into your app. Run the command again when the schema changes:

```sh
palbase types:pull --include content --target kotlin --package com.example.content --file app/src/main/kotlin/com/example/content/ContentTypes.kt
```

The file needs the `org.jetbrains.kotlin.plugin.serialization` plugin, as [the backend's clients](https://palbase.studio/docs/android/backend-calls) do.

```kotlin
import com.example.content.Posts
import com.example.content.PostsEntry
import studio.palbase.flags.config

/** The ten newest posts in the reader's language. */
suspend fun newest(): List<PostsEntry> =
    pb.config.content.collection(Posts).orderBy(Posts.publishedAt).limit(10).get().items

/** One post, or null when it is not published in this language. */
suspend fun postAt(slug: String): PostsEntry? = pb.config.content.collection(Posts).bySlug(slug)
```

A Markdown field arrives as the text its editor wrote.

## Build a query

A query reads nothing until `get()`, `byId()` or `bySlug()`.

| Member | What it does |
|---|---|
| `orderBy(field, direction)` | Orders the list. A time goes newest first and everything else ascending, unless you say `ASC` or `DESC`. |
| `where(field, comparison, value)` | Narrows the list with `EQ`, `GT`, `GTE`, `LT` or `LTE`. Give a collection of values in place of the last two to match any of them. The schema needs an index for it. |
| `limit(count)` | Entries of a page: 20 unless you say, 100 at most. |
| `include(reference)` | Brings the entry behind a reference along, under `included`. |
| `fields<Type>(names)` | Only these fields, decoded as a smaller type of yours. |
| `locale(tag)` / `fallbackLocale(tag)` | A language for this query, and the one to use for an entry that is not published in the first. |
| `after(cursor)` | Continues from a page's `nextCursor`. |
| `cacheFirst()` | Answers with the page this device read last and reads the current one behind it. |

Without `locale` a query uses the app's language. An entry that is not published in the language asked for is left out of a list. `byId` and `bySlug` answer `null`.

An old address still finds an entry whose slug changed. Its `slug` holds the current one.

## Show a list that grows

`pager()` keeps every page read so far as one list. Keep it in a `ViewModel` so a rotation does not start over:

```kotlin
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material3.Button
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import kotlinx.coroutines.launch

class PostsModel : ViewModel() {
    private val posts = pb.config.content.collection(Posts).orderBy(Posts.publishedAt).cacheFirst().pager()
    val state = posts.state

    init { more() }

    fun more() { viewModelScope.launch { posts.loadMore() } }
}

@Composable
fun PostList(model: PostsModel) {
    val state by model.state.collectAsState()
    LazyColumn {
        items(state.items, key = { it.id }) { Text(it.title) }
        if (state.error != null) item { Text("Could not load. Try again.") }
        if (state.hasMore) item { Button(onClick = model::more, enabled = !state.isLoading) { Text("Show more") } }
    }
}
```

- Two calls at once are one request, and no entry appears twice.
- When a page fails, the ones before it stay. `loadMore()` tries it again.
- When someone publishes meanwhile, the list starts over from the first page.
- When the account or the language changes, the list empties at once and starts over.

Without a pager, `page.next()` reads the page after this one and answers `null` after the last.

## Follow what is published

```kotlin
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.map

fun newestTitle(): Flow<String?> =
    pb.config.content.collection(Posts).orderBy(Posts.publishedAt).limit(1).updates().map { it.items.firstOrNull()?.title }
```

`updates()` answers with the page now and after every publication that changes it. `updates(id)` follows one entry. After a lost connection the last page stays and the flow catches up by itself. It fails when there is nothing to show yet, or when the person may not read the collection any more.

## Test two versions of an entry

The code above stays as it is. While [an experiment](https://palbase.studio/docs/cli/content-collections#test-two-versions-of-an-entry) runs on an entry, each signed-in person gets one version of it in lists, by id, by slug and inside the entries that include it. A layout or a button of the same experiment comes from the same variant.

Count the person once the entry is on screen:

```kotlin
import java.util.UUID
import studio.palbase.flags.config

suspend fun introDidAppear(postId: String, eventId: UUID): Boolean =
    pb.config.reportVisible("reader_intro_visible", target = "entry:posts/$postId", eventId = eventId)
```

`updates()`, `updates(id)` and `pager()` read again when the experiment starts, ends or gets a winner. A person who is not signed in and a language named with `.locale()` get the published entry. [Reporting a view](https://palbase.studio/docs/android/flags#shared-trials) works as for any shared trial.

## Let people edit

The people you choose edit signed in with [their account of your app](https://palbase.studio/docs/android/auth). They need no Palbase account. You say who may do what:

```sh
palbase remote:content:access:grant --user deniz@example.com --collection posts --locale tr --role publisher -E staging
```

An `editor` saves drafts. A `publisher` also publishes, unpublishes and restores.

```kotlin
import com.example.content.PostsDraft
import studio.palbase.flags.DraftAction

suspend fun saveTitle(id: String, title: String): Long {
    val posts = pb.config.content.editor.collection(Posts)
    val draft = posts.get(id, "tr")
    return posts.update(id, "tr", ifRevision = draft.revision, fields = PostsDraft(title = title)).revision
}

/** What keeps the draft from being published, or nothing once it is. */
suspend fun publish(id: String, revision: Long): List<String> {
    val posts = pb.config.content.editor.collection(Posts)
    val review = posts.review(id, "tr", DraftAction.Publish(revision))
    if (!review.isReady) return review.issues.map { it.message }
    posts.publish(id, "tr", revision, review.id)
    return emptyList()
}
```

`editor.capabilities()` answers every collection and language the person was given. `update` changes the fields you set. To empty one, name it in `clearing`. Show `review.changes` before you publish: after any edit the review is refused with `review_stale`.

The server checks the right on every call. When you take it back with `remote:content:access:revoke`, a screen that is already open cannot save or publish any more. The [web page](https://palbase.studio/docs/web/content#let-your-customers-edit) lists every member and error code. They are the same here.

## Related

- [Content collections in the CLI](https://palbase.studio/docs/cli/content-collections)
- [Remote Config](https://palbase.studio/docs/android/flags)
