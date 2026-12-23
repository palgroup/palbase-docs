> The full documentation index: https://palbase.studio/llms.txt

# Content collections

Use a content collection for a blog, a help centre or anything else you keep adding entries to. You describe the fields once in a file. Each entry then has its own draft, translations, publication and history. For a fixed set of titles, buttons and images, use [translations](https://palbase.studio/docs/cli/remote-config#publish-a-translation) instead.

Collections are managed from the CLI and the project's management API. The app SDKs do not read published entries yet.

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

A field with `localized` has a value for each language. Every language shares the others. A required field can stay empty in a draft and is checked when you publish. `id`, `locale`, `revision`, `publishedAt` and `updatedAt` are on every entry already, so leave them out.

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

## Generate types

```sh
palbase types:pull --include content --from palbase/content/schema.json --target typescript
palbase types:pull --include content --from palbase/content/schema.json --target swift --file Sources/ContentTypes.swift
palbase types:pull --include content --from palbase/content/schema.json --target kotlin --package com.example.content --file ContentTypes.kt
```

A misspelled field is then a compile error. With `--from` the command needs no network. Leave it out to use the environment's active schema. Add `--check` in CI to fail when the file is out of date.

See [Remote Config](https://palbase.studio/docs/cli/remote-config) or the [command reference](https://palbase.studio/docs/cli/reference#remote).
