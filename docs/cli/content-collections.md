> The full documentation index: https://palbase.studio/llms.txt

# Content collections

Use a content collection for a blog, a help centre or anything else you keep adding entries to. You describe the fields once in a file. Each entry then has its own draft, translations, publication and history. For a fixed set of titles, buttons and images, use [translations](https://palbase.studio/docs/cli/remote-config#publish-a-translation) instead.

This page manages collections from the CLI. Your app reads the published entries on the [web](https://palbase.studio/docs/web/content), [iOS](https://palbase.studio/docs/ios/content) and [Android](https://palbase.studio/docs/android/content), and the people you choose can edit them in a panel of your own.

Start in staging. Give scripts both `-P` and `-E` and use `--json --non-interactive`. Developers can save and review drafts. Applying a schema, publishing, unpublishing, restoring and archiving need an administrator.

## Describe the content

```sh
palbase remote:content:init --locales en,tr
palbase remote:content:schema:check
palbase remote:content:schema:diff -E staging
palbase remote:content:schema:apply --if-version 0 -E staging
```

`remote:content:init` writes `palbase/content/schema.json` with blog posts and help articles. Keep it in your repository and edit it to fit. The first language is the default one.

```json
{
  "format": 1,
  "defaultLocale": "en",
  "locales": ["en", "tr"],
  "collections": {
    "posts": {
      "label": "Posts",
      "read": "public",
      "fields": {
        "title": { "type": "text", "localized": true, "required": true, "maxLength": 120 },
        "slug": { "type": "slug", "localized": true, "required": true },
        "body": { "type": "markdown", "localized": true, "required": true },
        "cover": { "type": "image", "localized": true },
        "featured": { "type": "boolean", "required": true }
      }
    }
  }
}
```

A field with `localized` has a value for each language. Every language shares the others. A required field can stay empty in a draft and is checked when you publish. `id`, `locale`, `revision`, `publishedAt` and `updatedAt` are on every entry already, so leave them out. `included` is taken too.

`schema:diff` shows the active version, which you pass to `--if-version`. If a colleague applied another schema in the meantime, your file is refused and theirs stays. Applying the same file twice changes nothing.

Each change has a level. `safe` applies as it is. `review` leaves some drafts incomplete and asks for confirmation. `blocked` would break published content and never applies. Fix the entries first and compare again. Removing a field hides its stored values. They return with the field.

## Write a draft

```sh
palbase remote:content:entries:create posts --locale en --file post.en.json -E staging
palbase remote:content:entries:update posts "$ENTRY_ID" --locale tr --file post.tr.json --if-revision 1 -E staging
palbase remote:content:entries:preview posts "$ENTRY_ID" --locale tr --revision 2 -E staging
```

The file holds the fields to change, such as `{"title": "Read offline"}`. `null` clears one. Saving a draft never touches what is published.

`--if-revision` is the revision you edited. When someone saved the entry after you opened it, your edit is refused with `revision_conflict` and names the fields that changed. Read the entry again, keep the text you want and save it on the new revision.

## Review and publish

```sh
palbase remote:content:entries:review posts "$ENTRY_ID" --locale en --revision 2 --json -E staging
palbase remote:content:entries:publish posts "$ENTRY_ID" --locale en --revision 2 --review "$REVIEW" -E staging
```

`REVIEW` is the `review` value of the first command. It covers exactly the languages and content you looked at. After an edit it is refused with `review_stale`. Here English goes live and the Turkish draft stays hidden.

When `ready` is `false`, `issues` names each language and field that stops the publication.

| Code | What to do |
| --- | --- |
| `validation_failed` | Fill in the required field or correct the value |
| `slug_taken` | Choose another slug. A published entry of this collection uses it in this language |
| `reference_unavailable` | Publish the related entry in this language first |
| `asset_not_ready` | Upload the image to a public bucket again. It is missing or has changed since it was selected |
| `shared_locale_required` | A shared field also changes in another published language. Name it with `--shared-locale` |

If a response is lost, run the same `publish` command again. It takes effect once and returns the same release.

## Test two versions of an entry

Publish the entry first. Then save the other version as a draft in every published language and keep it as a candidate:

```sh
palbase remote:content:entries:review posts "$ENTRY_ID" --locale en,tr --revision 6 --json -E staging
palbase remote:content:entries:prepare posts "$ENTRY_ID" --locale en,tr --revision 6 --review "$REVIEW" --json -E staging
```

Readers keep getting the published entry. The answer holds the numbers an experiment asks for. `published` goes under variant `a`, `candidate` under `b`, and `published.revision` is also `expected_revision`:

```json
{
  "key": "reader_intro",
  "unit": "user",
  "variants": [{ "key": "a", "weight": 50 }, { "key": "b", "weight": 50 }],
  "targets": [
    { "type": "entry", "collection": "posts", "id": "5b0f3b0e-8a39-4c2b-9d8e-2f6a1c7d4e10", "expected_revision": 4,
      "values": {
        "a": { "release": 7, "revision": 4 },
        "b": { "release": "9c1d5a52-6e0b-4d8f-a1c3-7b2e4f6a8d90", "revision": 6 }
      } }
  ],
  "exposure": "reader_intro_visible",
  "goal": { "event": "article_saved", "window_days": 7 }
}
```

Add a parameter or a translated text to `targets` and each person gets all of it from one variant. Check, start and read the results as for [a plan and its button](https://palbase.studio/docs/cli/remote-config#change-a-plan-and-its-button-together).

- The candidate needs every published language and the same slug. Order, filters and dates stay those of the published entry.
- While the experiment runs you can edit drafts. Publishing, restoring and unpublishing the entry are refused until it is stopped.
- After you publish the entry again, prepare the candidate again.
- An entry target is always Live. It cannot be in an experiment with a Next launch group.
- An app needs `palbase` 0.208.0, palbase-swift 0.95.0 or palbase-android 0.77.0. An earlier version shows what is published for every target of the experiment.

## Take back a publication

```sh
palbase remote:content:entries:history posts "$ENTRY_ID" --locale en -E staging
palbase remote:content:entries:restore posts "$ENTRY_ID" --locale en --release 4 --dry-run -E staging
palbase remote:content:entries:restore posts "$ENTRY_ID" --locale en --release 4 -E staging
palbase remote:content:entries:unpublish posts "$ENTRY_ID" --locale en -E staging
```

Restoring publishes an earlier release again in the languages you name. Drafts, other languages and other entries stay as they are. Fields shared between languages keep their published values while another language is live. The last 20 releases of a language can always be restored, and older ones for 90 days.

If the response to `restore` or `unpublish` is lost, the error names a `--review`. Run the same command with it to get the original receipt.

A published entry that others require cannot be unpublished. Once every language is unpublished, `entries:archive` takes the entry out of the lists. `entries:archive --undo` brings it back.

## Let users of your app edit

```sh
palbase remote:content:access:grant --user ece@example.com --collection posts --locale en --role editor -E staging
palbase remote:content:access:list --collection posts -E staging
palbase remote:content:access:revoke --user ece@example.com --collection posts --locale en -E staging
```

The user has an account in your app and none in Palbase. An address they have not confirmed is refused with `email_not_confirmed`, because anyone could have signed up with it. An `editor` saves drafts in that language. A `publisher` also publishes, unpublishes and restores. Add `--shared` to let them change the fields every language shows. `--resource` in place of `--collection` gives one [translated text or image](https://palbase.studio/docs/cli/remote-config#publish-a-translation) by its key.

A revoked right is refused from the next call on, in tabs that are already open too. [Build the panel](https://palbase.studio/docs/web/content#let-your-customers-edit) in your own app.

## Move entries

```sh
palbase remote:content:entries:export posts --out posts.json -E staging
palbase remote:content:entries:import posts --file posts.json --dry-run -E main
palbase remote:content:entries:import posts --file posts.json --plan "$PLAN" -E main
```

The file holds the current drafts in every language. The dry run shows what each entry would become and prints a `plan`. Importing with it does exactly that, and is refused if the file or the environment changed since. The entries arrive as drafts with the same ids. Nothing is published or deleted.

A draft that says something else in the target is left alone and reported. `--update` replaces it. The file names images by their place in Storage: copy the files with `palbase storage:cp`.

You can write such a file from another system. Its own ids always stand for the same entry, so importing again updates the entries it made.

## Generate types

```sh
palbase types:pull --include content --from palbase/content/schema.json --target typescript
palbase types:pull --include content --from palbase/content/schema.json --target swift --file Sources/ContentTypes.swift
palbase types:pull --include content --from palbase/content/schema.json --target kotlin --package com.example.content --file ContentTypes.kt
```

A misspelled field is then a compile error. With `--from` the command needs no network. Leave it out to use the environment's active schema. Add `--check` in CI to fail when the file is out of date.

See [Remote Config](https://palbase.studio/docs/cli/remote-config) or the [command reference](https://palbase.studio/docs/cli/reference#remote).
