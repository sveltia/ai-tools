# Entry Collections: Formats, Slugs and File Paths

Entry collections in depth: collection options, file formats, slugs, file paths with subfolders and page bundles, and companion files. For nested entries, single-file collections, preview paths, permalinks and redirects, see `entries-structure.md`. For listing and view options, see `entries-listing.md`. For operation options, see `entries-operations.md`.

Generated from the Sveltia CMS documentation. Do not edit by hand.

## Entry Collections

An entry collection contains multiple entries of the same type. Editors can usually create, edit and delete entries within the collection. Typical use cases for entry collections include blog posts, tags, products or events. Each entry in the collection is represented by a separate file, or all the entries can be stored in a [single JSON file](https://sveltiacms.app/docs/collections/entries/single-file).

**Note for Netlify/Decap CMS users**

In Sveltia CMS, what was previously referred to as a **folder collection** in Netlify/Decap CMS is now called an **entry collection**. This change was made to better reflect the purpose and functionality of these collections within the CMS.

### Creating an Entry Collection

Here is an example configuration defining a simple blog posts collection:

```yaml YAML
collections:
  - name: blog
    label: Blog Posts
    label_singular: Blog Post
    folder: content/blog
    fields:
      - { name: title, label: Title }
      - { name: body, label: Body, widget: richtext }
```

```toml TOML
[[collections]]
name = "blog"
label = "Blog Posts"
label_singular = "Blog Post"
folder = "content/blog"

[[collections.fields]]
name = "title"
label = "Title"

[[collections.fields]]
name = "body"
label = "Body"
widget = "richtext"
```

```json JSON
{
  "collections": [
    {
      "name": "blog",
      "label": "Blog Posts",
      "label_singular": "Blog Post",
      "folder": "content/blog",
      "fields": [
        { "name": "title", "label": "Title" },
        { "name": "body", "label": "Body", "widget": "richtext" }
      ]
    }
  ]
}
```

```js JavaScript
{
  collections: [
    {
      name: "blog",
      label: "Blog Posts",
      label_singular: "Blog Post",
      folder: "content/blog",
      fields: [
        { name: "title", label: "Title" },
        { name: "body", label: "Body", widget: "richtext" },
      ],
    },
  ],
}
```

#### Options

The following options are commonly used when defining an entry collection:

| Option | Default | Description |
| --- | --- | --- |
| `name` | Required | A unique identifier for the collection. Should not contain spaces or special characters. |
| `label` | The `name` value | A human-readable name for the collection. |
| `label_singular` | The `label` value | A human-readable singular name for the collection. Used in some parts of the UI like the “Create new” button. |
| `description` | — | A brief description of the collection, displayed in the UI. Basic Markdown formatting is supported, including bold, italic, strikethrough, code and links. |
| `folder` | Required unless `file` is used | The folder path where the entries are stored, relative to the repository’s root directory. It can be an empty string (or `.` or `/`) to store entries in the root folder. With i18n enabled, it can contain the `{{locale}}` placeholder as a folder name, e.g. `content/{{locale}}/posts`, to say where the locale folder goes. See [Custom Locale Folder Placement](https://sveltiacms.app/docs/i18n/structures/entry-collections#custom-locale-folder-placement). |
| `file` | — | The path to a JSON file storing all the entries as an array of objects, used instead of `folder`. See [Single-File Collections](https://sveltiacms.app/docs/collections/entries/single-file). |
| `fields` | Required | An array defining the [fields](https://sveltiacms.app/docs/fields) for each entry in the collection. Each field has a `name`, `label` and optional `widget` type. |
| `companion_files` | — | Other files of each entry, each with its own fields, edited in tabs. See [Companion Files](https://sveltiacms.app/docs/collections/entries/companion-files). |
| `default_template` | — | The ID of the [entry template](https://sveltiacms.app/docs/collections/entries/templates) applied to a new entry when no template is chosen. |
| `pagination` | `false` | Whether to split the entry list into pages. See [Pagination](https://sveltiacms.app/docs/collections/entries/views#pagination). |

### Configuration Guides

The remaining entry collection options are documented on the following pages:

- [File Formats](https://sveltiacms.app/docs/collections/entries/formats): Choose between Markdown with front matter, YAML, JSON and TOML, and customize the file extension, front matter delimiter and body field.
- [Entry Slugs](https://sveltiacms.app/docs/collections/entries/slugs): Generate entry slugs from fields and template tags, and make them editable.
- [File Paths](https://sveltiacms.app/docs/collections/entries/file-paths): Organize entries into subfolders and page bundles, and see how file paths are constructed.
- [Companion Files](https://sveltiacms.app/docs/collections/entries/companion-files): Store one entry in several files, each with its own fields, format and i18n settings.
- [Nested Entries](https://sveltiacms.app/docs/collections/entries/nested): Manage hierarchical content in a folder tree that editors can browse and organize.
- [Single-File Collections](https://sveltiacms.app/docs/collections/entries/single-file): Store all the entries in one JSON file, as an array of objects.
- [Preview Paths](https://sveltiacms.app/docs/collections/entries/previews): Point the CMS at an entry’s URL on your site, so it can link to the live site and deploy previews.
- [Permalinks and Redirects](https://sveltiacms.app/docs/collections/entries/permalinks): Store each entry’s path in its front matter, and record redirects when slugs change.
- [Entry Operations](https://sveltiacms.app/docs/collections/entries/operations): Disable creation, deletion or duplication, limit the entry count, make content read-only and hide the collection.
- [Reordering and Bulk Editing](https://sveltiacms.app/docs/collections/entries/reordering): Let editors arrange entries manually and change many entries at once in a table.
- [Entry Templates](https://sveltiacms.app/docs/collections/entries/templates): Pre-fill new entries with templates stored in your repository.
- [Entry Listings](https://sveltiacms.app/docs/collections/entries/listings): Customize entry summaries and thumbnails, manage Hugo’s index file, and include or exclude entries.
- [Entry Views](https://sveltiacms.app/docs/collections/entries/views): Configure the table view, sorting, grouping and pagination for the listing view.
- [Entry Filtering](https://sveltiacms.app/docs/collections/entries/filtering): Define view filters that narrow down the listing.
- [Content Search](https://sveltiacms.app/docs/ui/content-library#limiting-the-searched-fields): Choose the fields to search with the `search_fields` option.

Source: https://sveltiacms.app/docs/collections/entries

---

## File Formats

Sveltia CMS supports various file formats for entry collections, including Markdown, YAML, JSON and TOML. The default format is Markdown with YAML front matter.

The example below defines a simple blog posts collection:

```yaml YAML
collections:
  - name: posts
    label: Blog Posts
    folder: /content/posts
    fields:
      - { name: title, label: Title }
      - { name: date, label: Date, widget: datetime }
      - { name: body, label: Body, widget: richtext }
```

```toml TOML
[[collections]]
name = "posts"
label = "Blog Posts"
folder = "/content/posts"

[[collections.fields]]
name = "title"
label = "Title"

[[collections.fields]]
name = "date"
label = "Date"
widget = "datetime"

[[collections.fields]]
name = "body"
label = "Body"
widget = "richtext"
```

```json JSON
{
  "collections": [
    {
      "name": "posts",
      "label": "Blog Posts",
      "folder": "/content/posts",
      "fields": [
        { "name": "title", "label": "Title" },
        { "name": "date", "label": "Date", "widget": "datetime" },
        { "name": "body", "label": "Body", "widget": "richtext" }
      ]
    }
  ]
}
```

```js JavaScript
{
  collections: [
    {
      name: "posts",
      label: "Blog Posts",
      folder: "/content/posts",
      fields: [
        { name: "title", label: "Title" },
        { name: "date", label: "Date", widget: "datetime" },
        { name: "body", label: "Body", widget: "richtext" },
      ],
    },
  ],
}
```

By default, entry collections use the `title` field as the slug (filename). If neither the `format` nor the `extension` option is set, entries are Markdown files with the `md` extension, and new entries are saved with YAML front matter. See [Default Format and Extension](#default-format-and-extension) for details. A Markdown field named `body` is treated as the main content of the file, while other fields are stored in the front matter. This behavior can be configured using the [`body_field` option](#body-field-for-front-matter-formats) in the collection definition.

If you create a blog post with the title “My First Post”, the file will be saved at `content/posts/my-first-post.md`, with the following content:

```md my-first-post.md
---
title: My First Post
date: 2024-06-01T12:00:00Z
---

This is the body of my first post.
```

You can customize the file format using the `format` property of the collection. The example below shows how to use JSON for the file format:

```yaml YAML
collections:
  - name: posts
    label: Blog Posts
    folder: /content/posts
    format: json
```

```toml TOML
[[collections]]
name = "posts"
label = "Blog Posts"
folder = "/content/posts"
format = "json"
```

```json JSON
{
  "collections": [
    {
      "name": "posts",
      "label": "Blog Posts",
      "folder": "/content/posts",
      "format": "json"
    }
  ]
}
```

```js JavaScript
{
  collections: [
    {
      name: "posts",
      label: "Blog Posts",
      folder: "/content/posts",
      format: "json",
    },
  ],
}
```

The output file for a post created with this configuration would look like this:

```json my-first-post.json
{
  "title": "My First Post",
  "date": "2024-06-01T12:00:00Z",
  "body": "This is the body of my first post."
}
```

### Format

The following file formats are supported for entry collections. You can specify the desired format using the `format` option to define how entries are parsed and saved. If omitted, the format is determined by the extension, as explained in [Default Format and Extension](#default-format-and-extension).

| Format | Extension | Delimiter | Description |
| --- | --- | --- | --- |
| `yml` or `yaml` | `yml` | — | YAML files. |
| `toml` | `toml` | — | TOML files. |
| `json` | `json` | — | JSON files. |
| `yaml-frontmatter` | `md` | `---` | Markdown files with YAML front matter. |
| `toml-frontmatter` | `md` | `+++` | Markdown files with TOML front matter. |
| `json-frontmatter` | `md` | `{` / `}` | Markdown files with JSON front matter. |
| `frontmatter` | `md` | `---` | Markdown files with front matter in any of the supported formats. The format is automatically detected based on the front matter delimiters, and an existing entry is saved back in the format it was read in. However, when creating new entries, the format defaults to `yaml-frontmatter`. |
| `raw` | `txt` | — | Raw text files. When using this format, make sure to have only one field named `body` with the `widget` type set to `code`, `markdown`, `richtext` or `text`. This is useful for a file collection that manages plain text files without any front matter, such as JSON, XML or CSV files. |

The extension and delimiter shown are the defaults.

The JSON and YAML formats can be customized via the [global `output` option](https://sveltiacms.app/docs/data-output#controlling-data-output).

If you want to use a different file format, register a custom format using the [Custom File Formats API](https://sveltiacms.app/docs/api/file-formats) and specify its name in the `format` option.

### Extension

You can customize the file extension using the `extension` property of the collection. The default extensions for each format are explained above, but you can change them as needed. For example, to use the `markdown` extension for Markdown files with YAML front matter:

```yaml YAML
collections:
  - name: posts
    label: Blog Posts
    folder: /content/posts
    extension: markdown
```

```toml TOML
[[collections]]
name = "posts"
label = "Blog Posts"
folder = "/content/posts"
extension = "markdown"
```

```json JSON
{
  "collections": [
    {
      "name": "posts",
      "label": "Blog Posts",
      "folder": "/content/posts",
      "extension": "markdown"
    }
  ]
}
```

```js JavaScript
{
  collections: [
    {
      name: "posts",
      label: "Blog Posts",
      folder: "/content/posts",
      extension: "markdown",
    },
  ],
}
```

You can use any valid file extension, such as `html`, `txt` or `mdx`. Just make sure that the file format and extension are compatible. If there is an obvious mismatch, Sveltia CMS will raise a validation error. For example, if you use the `json` format with the `md` extension, it will result in an error because JSON files should have a `json` extension.

With the `mdx` extension, the body is edited as [MDX](https://sveltiacms.app/docs/mdx), so JSX components and expressions are kept intact.

The front matter formats (`yaml-frontmatter`, `toml-frontmatter`, `json-frontmatter` and `frontmatter`) work with any extension that isn’t tied to another format, such as `html`, `liquid`, `njk` or `txt`, just like in Netlify/Decap CMS, where the `format` option takes precedence over the extension. The exceptions are the following:

- `yml`, `yaml`, `toml` and `json` only work with the front matter format of the same language, e.g. `toml-frontmatter` with `toml`.
- `astro` doesn’t work with any of them, because the front matter of an Astro component is JavaScript, not YAML. Use the `raw` format instead.
- The Markdown extensions, such as `md` and `markdown`, can’t be used with the `yaml`, `toml` and `json` formats.

### Default Format and Extension

The `format` and `extension` options are both optional. When one or both of them are omitted, Sveltia CMS determines the missing values as follows:

- **Neither option is set**: The extension is `md` and the format is `frontmatter`, meaning the front matter format of existing entries is detected automatically, and new entries are saved with YAML front matter.
- **Only `format` is set**: The extension is the default one for the format, as listed in the [Format](#format) section above.
- **Only `extension` is set**: The format is determined by the extension:
  - `yml` or `yaml`: `yaml`
  - `toml`: `toml`
  - `json`: `json`
  - `astro`: `raw`
  - `md`, `markdown`, `mdx`, `mdown`, `mdwn`, `mkd`, `mkdn` or `html.md`: `frontmatter`
  - Any other extension: `yaml-frontmatter`

**Warning**

The CMS does not look at the existing files in the collection folder to guess the extension. Only files with the configured extension are listed as entries, and the extension defaults to `md`. If your collection folder contains JSON, YAML or TOML files, you must set the `extension` or `format` option. Otherwise, no entries will appear. The same applies to Netlify/Decap CMS.

### Front Matter Delimiter

The front matter delimiter can be customized using the `frontmatter_delimiter` option. It accepts either a string or an array of two strings representing the opening and closing delimiters. For example, to use `~~~` as the delimiter for TOML front matter:

```yaml YAML
collections:
  - name: posts
    label: Blog Posts
    folder: /content/posts
    format: toml-frontmatter
    frontmatter_delimiter: ~~~ # or [~~~, ~~~]
```

```toml TOML
[[collections]]
name = "posts"
label = "Blog Posts"
folder = "/content/posts"
format = "toml-frontmatter"
frontmatter_delimiter = "~~~"
```

```json JSON
{
  "collections": [
    {
      "name": "posts",
      "label": "Blog Posts",
      "folder": "/content/posts",
      "format": "toml-frontmatter",
      "frontmatter_delimiter": "~~~"
    }
  ]
}
```

```js JavaScript
{
  collections: [
    {
      name: "posts",
      label: "Blog Posts",
      folder: "/content/posts",
      format: "toml-frontmatter",
      frontmatter_delimiter: "~~~",
    },
  ],
}
```

### Body Field for Front Matter Formats

By default, a Markdown field named `body` is treated as the main content of the file, while other fields are stored in the front matter. This behavior can be configured using the `body_field` option in the collection definition. The `body_field` option allows you to specify a different field name for the main content or to store the body content directly in the front matter.

#### Body Field Name

If you want to use a different field name for the main content, you can specify it using the `key` property of the `body_field` option. For example, to use a field named `content` as the body field:

```yaml YAML
collections:
  - name: posts
    label: Blog Posts
    folder: /content/posts
    format: yaml-frontmatter
    body_field:
      key: content
    fields:
      - { name: title, label: Title }
      - { name: content, label: Content, widget: markdown }
```

```toml TOML
[[collections]]
name = "posts"
label = "Blog Posts"
folder = "/content/posts"
format = "yaml-frontmatter"
body_field.key = "content"

[[collections.fields]]
name = "title"
label = "Title"

[[collections.fields]]
name = "content"
label = "Content"
widget = "markdown"
```

```json JSON
{
  "collections": [
    {
      "name": "posts",
      "label": "Blog Posts",
      "folder": "/content/posts",
      "format": "yaml-frontmatter",
      "body_field": {
        "key": "content"
      },
      "fields": [
        { "name": "title", "label": "Title" },
        { "name": "content", "label": "Content", "widget": "markdown" }
      ]
    }
  ]
}
```

```js JavaScript
{
  collections: [
    {
      name: "posts",
      label: "Blog Posts",
      folder: "/content/posts",
      format: "yaml-frontmatter",
      body_field: {
        key: "content",
      },
      fields: [
        { name: "title", label: "Title" },
        { name: "content", label: "Content", widget: "markdown" },
      ],
    },
  ],
}
```

#### Inline Body Field

You can set `inline: true` in the `body_field` option to store the body content directly in the front matter instead of the file body, while using the `body` field name for the main content. This is useful when you want to keep all the entry data in the front matter without any content in the file body.

```yaml YAML
collections:
  - name: posts
    label: Blog Posts
    folder: /content/posts
    format: yaml-frontmatter
    body_field:
      inline: true
    fields:
      - { name: title, label: Title }
      - { name: body, label: Body, widget: markdown }
```

```toml TOML
[[collections]]
name = "posts"
label = "Blog Posts"
folder = "/content/posts"
format = "yaml-frontmatter"
body_field.inline = true

[[collections.fields]]
name = "title"
label = "Title"

[[collections.fields]]
name = "body"
label = "Body"
widget = "markdown"
```

```json JSON
{
  "collections": [
    {
      "name": "posts",
      "label": "Blog Posts",
      "folder": "/content/posts",
      "format": "yaml-frontmatter",
      "body_field": {
        "inline": true
      },
      "fields": [
        { "name": "title", "label": "Title" },
        { "name": "body", "label": "Body", "widget": "markdown" }
      ]
    }
  ]
}
```

```js JavaScript
{
  collections: [
    {
      name: "posts",
      label: "Blog Posts",
      folder: "/content/posts",
      format: "yaml-frontmatter",
      body_field: {
        inline: true,
      },
      fields: [
        { name: "title", label: "Title" },
        { name: "body", label: "Body", widget: "markdown" },
      ],
    },
  ],
}
```

With `inline: false` (the default), the output file would look like this:

```yaml
---
title: My Post
---
This is the body of my post.
```

With `inline: true`, the output file for a post created with the above configuration would look like this:

```yaml
---
title: My Post
body: This is the body of my post.
---
```

Source: https://sveltiacms.app/docs/collections/entries/formats

---

## Entry Slugs

An entry’s slug is its filename. This page describes the options for customizing it. To organize entries into folders under the collection’s `folder`, see [File Paths](https://sveltiacms.app/docs/collections/entries/file-paths).

### Global Slug Options

The `slug` option defined at the top level of the configuration file applies to all collections, including the names of entry folders created or renamed in a collection with [nested entries](https://sveltiacms.app/docs/collections/entries/nested). It also applies to the names of uploaded asset files and new asset folders when [filename slugification](https://sveltiacms.app/docs/media/features#slugification-of-filenames) is enabled. The default settings are as follows:

```yaml YAML
slug:
  encoding: unicode
  clean_accents: false
  sanitize_replacement: '-'
  trim: true
  lowercase: true
  timezone: utc
```

```toml TOML
[slug]
encoding = "unicode"
clean_accents = false
sanitize_replacement = "-"
trim = true
lowercase = true
timezone = "utc"
```

```json JSON
{
  "slug": {
    "encoding": "unicode",
    "clean_accents": false,
    "sanitize_replacement": "-",
    "trim": true,
    "lowercase": true,
    "timezone": "utc"
  }
}
```

```js JavaScript
{
  slug: {
    encoding: "unicode",
    clean_accents: false,
    sanitize_replacement: "-",
    trim: true,
    lowercase: true,
    timezone: "utc",
  },
}
```

The available options are:

| Option | Default | Description |
| --- | --- | --- |
| `encoding` | `unicode` | The encoding method for slugs, `unicode` or `ascii`. See the notes below. |
| `clean_accents` | `false` | Whether to remove accents from characters in slugs. If enabled, accented characters are converted to their unaccented equivalents (e.g. `é` becomes `e`). Also, certain characters like German umlauts are [transliterated](https://en.wikipedia.org/wiki/Transliteration) to their ASCII equivalents (e.g. `ß` becomes `ss`). See the notes below. |
| `transliterate_locale` | — | A locale code, such as `sv` or `de-AT`, whose transliteration rules `clean_accents` uses for a slug that has no locale of its own. That’s the case on a site or in a collection without [i18n support](https://sveltiacms.app/docs/i18n), and for a slug shared by every locale. It also applies to uploaded filenames slugified with the [`slugify_filename` option](https://sveltiacms.app/docs/media/features#slugification-of-filenames). It has no effect unless `clean_accents` is enabled, and an entry’s own locale takes precedence. If not set, the library’s generic rules are used. |
| `sanitize_replacement` | `-` | A string used to substitute invalid characters. See the notes below for what it can contain. |
| `maxlength` | — | The maximum number of characters in a generated slug. A longer slug is truncated, then any dots and `sanitize_replacement` characters left at the end are removed, though the replacement characters are kept if `trim` is `false`. This is useful for CI/CD services or filesystems that impose filename length restrictions. Without it, a slug is limited to 200 bytes in UTF-8 instead. See the notes below. |
| `trim` | `true` | Whether to trim leading and trailing `sanitize_replacement` characters from the slug. Leading and trailing dots are always removed, whatever this option is set to: a leading dot would make a hidden file, and a Git branch name can’t end with a dot. |
| `lowercase` | `true` | Whether to convert the slug to lowercase. Changing this to `false` preserves the original casing of the title or identifier field. |
| `timezone` | `utc` | The timezone to use when generating date-based slugs with [template tags](#slug-template-tags) like `{{day}}` and `{{hour}}`. Set it to `local` to use the local timezone of the user. It applies to the [entry date](#slug-template-tags) taken from a DateTime field as well, unless the field stores a date only. |

Some options need more explanation:

- `encoding` values:
  - `unicode`: Allows Unicode characters in slugs, preserving non-Latin scripts.
  - `ascii`: Sanitizes slugs to ASCII characters only. The allowed characters are 0-9, a-z, A-Z, hyphen (`-`), underscore (`_`) and tilde (`~`). Other characters are replaced with the value specified in the `sanitize_replacement` option.
- `clean_accents`:
  - See the `transliterate` library’s [replacements list](https://github.com/sindresorhus/transliterate/blob/main/replacements.js) for details on how specific characters are transliterated. [Additional rules](https://github.com/sindresorhus/transliterate/blob/main/locale-replacements.js) are applied for [specific locales](https://github.com/sindresorhus/transliterate#supported-locales): an entry’s locale when [i18n support](https://sveltiacms.app/docs/i18n) is enabled, or the `transliterate_locale` option.
  - The CDN version of Sveltia CMS loads the library from [UNPKG](https://unpkg.com/) when the option is enabled. If it can’t be loaded, e.g. because a [Content Security Policy](https://sveltiacms.app/docs/security/csp) blocks UNPKG, accents are still removed, but other characters, such as `ß`, aren’t transliterated, and an error is logged in the browser console. The [npm package](https://sveltiacms.app/docs/installation#npm-package) includes the library.
- `transliterate_locale`:
  - For example, with `transliterate_locale: sv`, `Björk` becomes `bjork` rather than `bjoerk`.
  - Only the [supported locales](https://github.com/sindresorhus/transliterate#supported-locales) have rules of their own. A locale with a region, like `de-AT`, uses the rules for its language. Other locales are ignored.
- `sanitize_replacement`:
  - The replacement can’t contain a character that slugs can’t have, such as a slash (`/`) or a question mark (`?`), because it would end up in every slug.
  - The only exception is a plain space. It keeps the words of a filename apart for people and tools that read filenames rather than URLs, e.g. `Sourdough focaccia.md` for an [Obsidian](https://obsidian.md/) vault that links to entries by filename. Combine it with `lowercase: false` to keep the original casing. When the replacement contains a space, users can also type spaces when [editing a slug](#making-slugs-editable).
  - Filenames with spaces aren’t URL-friendly. If you use the `{{slug}}` template tag in the [`preview_path`](https://sveltiacms.app/docs/collections/entries/previews#preview-paths) option, make sure your site builds the same URL.
- `maxlength`:
  - Without the option, the 200-byte limit, like Decap CMS, keeps the filename within the 255-byte limit of most filesystems and the [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial) branch name valid. The limit is lower if the collection name is very long.
  - A Chinese, Japanese or Korean character takes 3 bytes, so a slug written in one of these languages can have about 66 characters. Existing entries are never renamed.

### How Slugs Are Generated

By default, Sveltia CMS uses the `title` field as the slug (filename) for entries in a collection.

If a collection only has the Markdown `body` field, an entry slug will be generated from a header in the `body`, if one exists. This aims to support a typical [VitePress](https://sveltiacms.app/docs/frameworks/vitepress) or [Docusaurus](https://sveltiacms.app/docs/frameworks/docusaurus) setup. If no title or header is found, a part of a random UUID will be used to ensure uniqueness.

If the generated slug is already used by another entry in the same collection, a number is added to the end to make it unique, e.g. `hello-world-1`, as in Netlify/Decap CMS. The [Slug panel](https://sveltiacms.app/docs/ui/content-editor/sidebar#slug-panel) shows the slug the entry will be saved with, along with a note explaining why the number is added. Users can type another slug instead, unless the [`editable` option](#making-slugs-editable) prevents editing the slug on creation.

### Specifying an Identifier Field

If you want to use a different field as the entry identifier for generating slugs and filenames, you can specify it using the `identifier_field` option in the collection definition. This is useful when your entries have a unique identifier field other than `title`, such as `name` or `id`. For example, to use a `product_name` field as the identifier:

```yaml YAML
collections:
  - name: products
    label: Products
    folder: /content/products
    identifier_field: product_name
    fields:
      - { name: product_name, label: Product Name }
      - { name: description, label: Description, widget: richtext }
```

```toml TOML
[[collections]]
name = "products"
label = "Products"
folder = "/content/products"
identifier_field = "product_name"

[[collections.fields]]
name = "product_name"
label = "Product Name"

[[collections.fields]]
name = "description"
label = "Description"
widget = "richtext"
```

```json JSON
{
  "collections": [
    {
      "name": "products",
      "label": "Products",
      "folder": "/content/products",
      "identifier_field": "product_name",
      "fields": [
        { "name": "product_name", "label": "Product Name" },
        { "name": "description", "label": "Description", "widget": "richtext" }
      ]
    }
  ]
}
```

```js JavaScript
{
  collections: [
    {
      name: "products",
      label: "Products",
      folder: "/content/products",
      identifier_field: "product_name",
      fields: [
        { name: "product_name", label: "Product Name" },
        { name: "description", label: "Description", widget: "richtext" },
      ],
    },
  ],
}
```

### Defining Entry Slugs

The `slug` option allows you to define a custom template for generating entry slugs using various [template tags](#slug-template-tags) and field names.

For example, to create slugs that include the year and month of the entry date along with the entry slug, you can use the following configuration:

```yaml YAML
collections:
  - name: posts
    label: Blog Posts
    folder: /content/posts
    slug: '{{year}}-{{month}}-{{slug}}'
```

```toml TOML
[[collections]]
name = "posts"
label = "Blog Posts"
folder = "/content/posts"
slug = "{{year}}-{{month}}-{{slug}}"
```

```json JSON
{
  "collections": [
    {
      "name": "posts",
      "label": "Blog Posts",
      "folder": "/content/posts",
      "slug": "{{year}}-{{month}}-{{slug}}"
    }
  ]
}
```

```js JavaScript
{
  collections: [
    {
      name: "posts",
      label: "Blog Posts",
      folder: "/content/posts",
      slug: "{{year}}-{{month}}-{{slug}}",
    },
  ],
}
```

Any field name defined in the collection’s `fields` option can be used as a template tag in the `slug` option. For example, if you have a `date` field in the collection, you can use `{{date}}` in the `slug` option to include the date in the slug. For nested fields, use dot notation, e.g. `{{author.name}}`.

If a field’s name matches one of the [predefined template tags](#slug-template-tags), such as `slug`, `year` or `uuid`, you need to prefix it with `fields.`, like `{{fields.slug}}`, to avoid confusion with the tag itself.

You can use [string transformations](https://sveltiacms.app/docs/string-transformations) with these template tags as well. For example, to create slugs that include the full date in `YYYY-MM-DD` format along with a custom `slug` field, you can use the following configuration:

```yaml YAML
collections:
  - name: posts
    label: Blog Posts
    folder: /content/posts
    slug: "{{date | date('YYYY-MM-DD')}}-{{fields.slug}}"
```

```toml TOML
[[collections]]
name = "posts"
label = "Blog Posts"
folder = "/content/posts"
slug = "{{date | date('YYYY-MM-DD')}}-{{fields.slug}}"
```

```json JSON
{
  "collections": [
    {
      "name": "posts",
      "label": "Blog Posts",
      "folder": "/content/posts",
      "slug": "{{date | date('YYYY-MM-DD')}}-{{fields.slug}}"
    }
  ]
}
```

```js JavaScript
{
  collections: [
    {
      name: "posts",
      label: "Blog Posts",
      folder: "/content/posts",
      slug: "{{date | date('YYYY-MM-DD')}}-{{fields.slug}}",
    },
  ],
}
```

**Tip**

The `slug` option value should not contain slashes (`/`). If you need to create a nested folder structure for entries, use the [`path` option](https://sveltiacms.app/docs/collections/entries/file-paths#using-subfolders) instead.

A slash inside the argument of a [string transformation](https://sveltiacms.app/docs/string-transformations) is fine, as in `{{date | date('DD/MM/YYYY')}}`, because the value of a template tag is slugified, which replaces the slash.

The `slug` option can also be an object, whose `template` option specifies the template, along with the options to [make slugs editable](#making-slugs-editable).

### Slug Template Tags

The following template tags are supported in the `slug` option:

| Tag | Description |
| --- | --- |
| `{{slug}}` | The slugified version of the entry’s `title` field (or the field defined with the [`identifier_field` option](#specifying-an-identifier-field)). |
| `{{year}}` | 4-digit year of the entry date. |
| `{{month}}` | 2-digit month of the entry date. |
| `{{day}}` | 2-digit day of the entry date. |
| `{{hour}}` | 2-digit hour of the entry date. |
| `{{minute}}` | 2-digit minute of the entry date. |
| `{{second}}` | 2-digit second of the entry date. |

The entry date is the value of the first DateTime field named `date`, `publishDate` or `publish_date`, so a backdated post is named after its own date. In a multilingual collection, the value in the default locale is used. If the collection has no such field, or it’s left empty, the date and time the entry is first saved are used instead. The slug is only generated when the entry is first saved, so changing the date later doesn’t rename the file.

By default, the entry date is based on the UTC timezone for compatibility with Netlify/Decap CMS. To use the local timezone of the user instead, set the `timezone` option to `local` in the [global slug options](#global-slug-options). A DateTime field that stores a date only, without a time, gives that date as is in either case.

Additionally, the following unique identifier tags are available. These tags generate random values for each entry, ensuring uniqueness. This is particularly useful when the entry title may change later or when the title contains characters that are not suitable for filenames, such as non-Latin scripts.

| Tag | Description |
| --- | --- |
| `{{uuid}}` | A random UUID v4, e.g. `4fc0917c-8aea-4ad5-a476-392bdcf3b642`. |
| `{{uuid_short}}` | The last 12 characters of a random UUID v4, e.g. `392bdcf3b642`. |
| `{{uuid_shorter}}` | The first 8 characters of a random UUID v4, e.g. `4fc0917c`. |

### Making Slugs Editable

Entry slugs are shown and edited in the [Slug panel](https://sveltiacms.app/docs/ui/content-editor/sidebar#slug-panel) of the Content Editor’s sidebar. By default, users can edit the slug both while creating an entry and once it has been saved:

- In a new entry, the panel shows the slug the entry will be saved with, which follows the `slug` template as the entry is edited. The pencil button lets users change it, and emptying it goes back to the template.
- In a saved entry, the pencil button renames the entry. When the entry is saved, its file is moved, and the references and [links](https://sveltiacms.app/docs/fields/richtext#link-updates) to it are updated. See [Slug Panel](https://sveltiacms.app/docs/ui/content-editor/sidebar#slug-panel) for details.

To control this, set the `slug` option to an object instead of a template string. The object accepts the following options:

| Option | Default | Description |
| --- | --- | --- |
| `template` | The [identifier field](#specifying-an-identifier-field), like `{{title}}` | The [slug template](#defining-entry-slugs), which is what a string `slug` option specifies. |
| `editable` | `true` | Whether users can edit the slug. `true` allows it both when an entry is created and once it has been saved, and `false` allows neither. An array picks the stages: `[create]` for new entries only, or `[update]` for saved entries only. |
| `hint` | — | A short description shown in the Slug panel, e.g. to explain what the slug is used for. |
| `pattern` | — | A regular expression the slug has to match, along with an error message, e.g. `['^[a-z-]+$', 'Use lowercase letters and hyphens only']`. It works like the [`pattern` field option](https://sveltiacms.app/docs/field-options#pattern) and applies to a slug typed in by the user. |
| `i18n` | `duplicate` | Whether each locale has a slug of its own. See [Localizing Entry Slugs](https://sveltiacms.app/docs/i18n/slugs#making-slugs-editable). |
| `auto_increment` | `false` | Whether to number new entries automatically instead of filling the template. See [Numbering Slugs Automatically](#numbering-slugs-automatically). |

For example, to let users give a new blog post a slug of its own while keeping saved posts at their original URLs:

```yaml YAML
collections:
  - name: posts
    label: Blog Posts
    folder: /content/posts
    slug:
      template: '{{year}}-{{month}}-{{day}}-{{slug}}'
      editable: [create]
```

```toml TOML
[[collections]]
name = "posts"
label = "Blog Posts"
folder = "/content/posts"

[collections.slug]
template = "{{year}}-{{month}}-{{day}}-{{slug}}"
editable = ["create"]
```

```json JSON
{
  "collections": [
    {
      "name": "posts",
      "label": "Blog Posts",
      "folder": "/content/posts",
      "slug": {
        "template": "{{year}}-{{month}}-{{day}}-{{slug}}",
        "editable": ["create"]
      }
    }
  ]
}
```

```js JavaScript
{
  collections: [
    {
      name: "posts",
      label: "Blog Posts",
      folder: "/content/posts",
      slug: {
        template: "{{year}}-{{month}}-{{day}}-{{slug}}",
        editable: ["create"],
      },
    },
  ],
}
```

**Locking entry URLs**

Renaming an entry changes its URL on your live site, unless your framework [redirects the old URL](https://sveltiacms.app/docs/collections/entries/permalinks#redirects). If your editors shouldn’t change the slug once an entry has been published, set `editable` to `[create]`, or to `false` to have the slug always generated from the template.

#### Having Users Type the Slug

When the slug can’t be derived from the entry’s content, e.g. when the filename is the only place a value is stored, you can have users type the slug themselves. Set the `editable` option to allow editing on creation, without a `template`. The slug is then required. The Slug panel opens by itself when a new entry is created, and the entry can’t be saved until a slug has been entered.

For example, a collection of languages whose filenames are [BCP 47](https://en.wikipedia.org/wiki/IETF_language_tag) language codes, such as `en.json` or `pt-br.json`, can guide users with the `hint` and `pattern` options:

```yaml YAML
collections:
  - name: languages
    label: Languages
    folder: /content/languages
    format: json
    slug:
      editable: true
      hint: A BCP 47 language code, like en or pt-br
      pattern: ['^[a-z]{2,3}(-[a-z0-9]+)*$', 'Must be a BCP 47 language code']
    fields:
      - { name: native_name, label: Native Name }
```

```toml TOML
[[collections]]
name = "languages"
label = "Languages"
folder = "/content/languages"
format = "json"

[collections.slug]
editable = true
hint = "A BCP 47 language code, like en or pt-br"
pattern = ["^[a-z]{2,3}(-[a-z0-9]+)*$", "Must be a BCP 47 language code"]

[[collections.fields]]
name = "native_name"
label = "Native Name"
```

```json JSON
{
  "collections": [
    {
      "name": "languages",
      "label": "Languages",
      "folder": "/content/languages",
      "format": "json",
      "slug": {
        "editable": true,
        "hint": "A BCP 47 language code, like en or pt-br",
        "pattern": ["^[a-z]{2,3}(-[a-z0-9]+)*$", "Must be a BCP 47 language code"]
      },
      "fields": [{ "name": "native_name", "label": "Native Name" }]
    }
  ]
}
```

```js JavaScript
{
  collections: [
    {
      name: "languages",
      label: "Languages",
      folder: "/content/languages",
      format: "json",
      slug: {
        editable: true,
        hint: "A BCP 47 language code, like en or pt-br",
        pattern: ["^[a-z]{2,3}(-[a-z0-9]+)*$", "Must be a BCP 47 language code"],
      },
      fields: [{ name: "native_name", label: "Native Name" }],
    },
  ],
}
```

Without the `editable` option, a collection without a `template` generates the slug from the identifier field as usual, and users can still change it in the Slug panel if they like.

A slug can also be given to a new entry with the `_slug` query parameter when [linking to the Content Editor](https://sveltiacms.app/docs/ui/content-editor/links#entry-slug).

#### Numbering Slugs Automatically

For entries named after a sequential number, such as `1.md`, `2.md` and `3.md`, set the `auto_increment` option to `true`. A new entry’s slug is then the integer after the highest one among the slugs of the collection’s entries, like an `AUTO_INCREMENT` column in a relational database. Unlike the Number field’s [`auto_increment`](https://sveltiacms.app/docs/fields/number#auto-increment) option, it doesn’t need a field to hold the number.

- The first entry is numbered `1`. Only slugs made of digits count, so an entry named `about` doesn’t affect the numbering.
- The unpublished entries with [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial) count too, as do the slugs of every locale.
- The number is assigned when the entry is saved, so the Slug panel shows the next number while a new entry is being edited.
- When the slug is editable on creation, users can type a slug of their own in the Slug panel, which takes over from the number. The `pattern` option applies to it.
- With [localized slugs](https://sveltiacms.app/docs/i18n/slugs), every locale shares the number unless a slug is typed in for it.
- The `template` option is ignored, and a warning is shown if it’s set.

For example, a collection of articles numbered automatically, whose slugs can only be changed to another number:

```yaml YAML
collections:
  - name: articles
    label: Articles
    folder: /content/articles
    slug:
      auto_increment: true
      hint: A sequential number used as the article slug, e.g. 1
      pattern: ['^[0-9]+$', 'Must contain only numbers']
    fields:
      - { name: title, label: Title }
```

```toml TOML
[[collections]]
name = "articles"
label = "Articles"
folder = "/content/articles"

[collections.slug]
auto_increment = true
hint = "A sequential number used as the article slug, e.g. 1"
pattern = ["^[0-9]+$", "Must contain only numbers"]

[[collections.fields]]
name = "title"
label = "Title"
```

```json JSON
{
  "collections": [
    {
      "name": "articles",
      "label": "Articles",
      "folder": "/content/articles",
      "slug": {
        "auto_increment": true,
        "hint": "A sequential number used as the article slug, e.g. 1",
        "pattern": ["^[0-9]+$", "Must contain only numbers"]
      },
      "fields": [{ "name": "title", "label": "Title" }]
    }
  ]
}
```

```js JavaScript
{
  collections: [
    {
      name: "articles",
      label: "Articles",
      folder: "/content/articles",
      slug: {
        auto_increment: true,
        hint: "A sequential number used as the article slug, e.g. 1",
        pattern: ["^[0-9]+$", "Must contain only numbers"],
      },
      fields: [{ name: "title", label: "Title" }],
    },
  ],
}
```

**Warning**

As with the Number field option, Sveltia CMS doesn’t keep a counter. The next number is worked out in the browser from the entries that exist when an entry is saved. This means:

- If the entry with the highest number is deleted, the next new entry is given the same number.
- Two users saving new entries at the same moment may get the same number.
- Any slug made of digits also counts, so a date-like slug such as `20260114` makes the numbering continue from there.

The option is ignored in a collection that stores all its entries in a [single file](https://sveltiacms.app/docs/collections/entries/single-file), whose entries have no slugs.

**Breaking Change**

In earlier versions, setting the collection’s `delete` option to `false` prevented a saved entry’s slug from being edited. This is no longer the case; use `editable: [create]` or `editable: false` instead.

Source: https://sveltiacms.app/docs/collections/entries/slugs

---

## File Paths

An entry’s file path is where its file is stored under the collection’s `folder`. By default, the file sits directly in that folder, named after its [slug](https://sveltiacms.app/docs/collections/entries/slugs).

### Using Subfolders

By default, Sveltia CMS saves entries directly under the specified `folder` using the slug as the filename. However, you can organize entries into subfolders using the `path` option.

Just like the [`slug` option](https://sveltiacms.app/docs/collections/entries/slugs#defining-entry-slugs) described above, the `path` option can use template tags to create dynamic folder structures. The [slug template tags](https://sveltiacms.app/docs/collections/entries/slugs#slug-template-tags) and [string transformations](https://sveltiacms.app/docs/string-transformations) can be used in the `path` option, along with any field names defined in the collection’s `fields` option. For nested fields, use dot notation, e.g. `{{author.name}}`.

For example, to save blog posts in subfolders based on the year and month of the [entry date](https://sveltiacms.app/docs/collections/entries/slugs#slug-template-tags), you can use the following configuration:

```yaml YAML
collections:
  - name: posts
    label: Blog Posts
    folder: /content/posts
    path: '{{year}}/{{month}}/{{slug}}'
```

```toml TOML
[[collections]]
name = "posts"
label = "Blog Posts"
folder = "/content/posts"
path = "{{year}}/{{month}}/{{slug}}"
```

```json JSON
{
  "collections": [
    {
      "name": "posts",
      "label": "Blog Posts",
      "folder": "/content/posts",
      "path": "{{year}}/{{month}}/{{slug}}"
    }
  ]
}
```

```js JavaScript
{
  collections: [
    {
      name: "posts",
      label: "Blog Posts",
      folder: "/content/posts",
      path: "{{year}}/{{month}}/{{slug}}",
    },
  ],
}
```

With the above configuration, a blog post created on June 15, 2025, with the title “My First Post” will be saved at `content/posts/2025/06/my-first-post.md`.

If the collection uses [entry-relative media folders](https://sveltiacms.app/docs/media/internal/folders#using-entry-relative-folders), the post’s media files are stored in a folder named after the entry file, next to it: `content/posts/2025/06/my-first-post/`.

#### Creating Page Bundles

You can create nested structures like Hugo’s [page bundles](https://gohugo.io/content-management/page-bundles/), or Zola’s [asset colocation](https://www.getzola.org/documentation/content/overview/#asset-colocation), which uses the same `index.md` convention, using the `path`, [`media_folder` and `public_folder` options](https://sveltiacms.app/docs/media/internal/folders#using-entry-relative-folders) together. For example, to create a leaf bundle for each blog post, you can use the following configuration:

```yaml YAML
collections:
  - name: posts
    label: Blog Posts
    folder: /content/posts
    path: '{{slug}}/index'
    media_folder: ''
    public_folder: ''
```

```toml TOML
[[collections]]
name = "posts"
label = "Blog Posts"
folder = "/content/posts"
path = "{{slug}}/index"
media_folder = ""
public_folder = ""
```

```json JSON
{
  "collections": [
    {
      "name": "posts",
      "label": "Blog Posts",
      "folder": "/content/posts",
      "path": "{{slug}}/index",
      "media_folder": "",
      "public_folder": ""
    }
  ]
}
```

```js JavaScript
{
  collections: [
    {
      name: "posts",
      label: "Blog Posts",
      folder: "/content/posts",
      path: "{{slug}}/index",
      media_folder: "",
      public_folder: "",
    },
  ],
}
```

With the above configuration, a blog post with the title “My First Post” will be saved at `content/posts/my-first-post/index.md`, and its media files will be stored in the same folder.

Since the collection has the `path` option, the `media_folder: ''` and `public_folder: ''` lines can be omitted when the global `media_folder` option is defined: in that case, the collection-level `media_folder` [defaults to an empty string](https://sveltiacms.app/docs/media/internal/folders#using-entry-relative-folders).

The same options can be combined with the `nested` option to build a tree of page bundles, where each entry has both its own media folder and its own child entries. See [Nesting Page Bundles](https://sveltiacms.app/docs/collections/entries/nested#nesting-page-bundles).

With [companion files](https://sveltiacms.app/docs/collections/entries/companion-files#file-paths), `{{slug}}` is required in the `path` option and is the only template tag allowed.

### Constructing File Paths

A folder collection’s file path is determined by multiple factors: the `i18n`, `folder`, `path`, `slug` and `extension` options. The configuration can be complex, especially with i18n support, so let’s break it down.

- The [`i18n`](https://sveltiacms.app/docs/i18n) global or collection option (optional)
  - It can be configured to add internationalization (i18n) support to your site.
  - The `structure` and `omit_default_locale_from_file_path` options affect the entry file path.
- The `folder` collection option (required)
  - It specifies the folder where the collection entries are stored, relative to the repository’s root directory.
  - It can contain slashes to create a nested folder structure.
  - With i18n enabled, it can contain the `{{locale}}` placeholder as a folder name to say where the locale folder goes, which takes precedence over the `structure` i18n option. See [Custom Locale Folder Placement](https://sveltiacms.app/docs/i18n/structures/entry-collections#custom-locale-folder-placement).
- The [`path`](#using-subfolders) collection option (optional)
  - It defaults to `{{slug}}`, which is the `slug` collection option value.
  - It can contain template tags.
  - It can also contain slashes to create a nested folder structure.
- The [`slug`](https://sveltiacms.app/docs/collections/entries/slugs) collection option (optional)
  - It defaults to `{{title}}`, which is the entry’s `title` field value’s slugified version.
  - It can contain template tags but _cannot_ contain slashes, except inside the argument of a string transformation.
- The [`extension`](https://sveltiacms.app/docs/collections/entries/formats#extension) collection option (optional)
  - It defaults to `md`.

Looking at the above options, the entry file path can be constructed as follows:

- With i18n disabled:
  ```yaml
  /<folder>/<path>.<extension>
  ```
- With the `single_file` i18n structure:
  ```yaml
  /<folder>/<path>.<extension>
  ```
- With the `multiple_files` i18n structure:
  ```yaml
  /<folder>/<path>.<locale>.<extension>
  ```
  When the `omit_default_locale_from_file_path` i18n option is set to `true`, the path depends on the locale:
  ```yaml
  /<folder>/<path>.<extension> # default locale
  /<folder>/<path>.<locale>.<extension> # other locales
  ```
- With the `multiple_folders` i18n structure:
  ```yaml
  /<folder>/<locale>/<path>.<extension>
  ```
  When the `omit_default_locale_from_file_path` i18n option is set to `true`, the path depends on the locale:
  ```yaml
  /<folder>/<path>.<extension> # default locale
  /<folder>/<locale>/<path>.<extension> # other locales
  ```
- With the `multiple_root_folders` i18n structure:
  ```yaml
  /<locale>/<folder>/<path>.<extension>
  ```
  When the `omit_default_locale_from_file_path` i18n option is set to `true`, the path depends on the locale:
  ```yaml
  /<folder>/<path>.<extension> # default locale
  /<locale>/<folder>/<path>.<extension> # other locales
  ```
- With the `{{locale}}` placeholder in the `folder` option, e.g. `content/{{locale}}/posts`, whatever the i18n structure:
  ```yaml
  /<folder with the locale filled in>/<path>.<extension>
  ```
  When the `omit_default_locale_from_file_path` i18n option is set to `true`, the path depends on the locale:
  ```yaml
  /<folder without the locale>/<path>.<extension> # default locale
  /<folder with the locale filled in>/<path>.<extension> # other locales
  ```

Source: https://sveltiacms.app/docs/collections/entries/file-paths

---

## Companion Files

Companion files let one entry of an [entry collection](https://sveltiacms.app/docs/collections/entries) be stored in several files. Each file has its own fields, format and [i18n settings](#internationalization), and is edited in its own tab, but editors still work with a single entry.

Use them when your site expects some of an entry’s data in a separate file, such as a Markdown page with front matter and a YAML data file next to it. To split a long form into tabs while keeping everything in one file, use [field groups](https://sveltiacms.app/docs/field-groups) instead.

### Defining Companion Files

Add the `companion_files` option to an entry collection. The collection’s own `fields` option still defines the **main file**, and each item of `companion_files` defines another file of the entry.

In the following example, each application has an `index.md` file with front matter and a `validity.yaml` data file:

```yaml YAML
collections:
  - name: applications
    label: Applications
    label_singular: Application
    folder: content/applications
    # The main file
    path: '{{slug}}/index'
    fields:
      - { name: title, label: Title }
      - { name: body, label: Body, widget: richtext }
    companion_files:
      - name: validity
        label: Validity
        path: '{{slug}}/validity'
        extension: yaml
        format: yaml
        fields:
          - { name: office, label: Office }
          - { name: expiry, label: Expiry Date, widget: datetime, type: date }
```

```toml TOML
[[collections]]
name = "applications"
label = "Applications"
label_singular = "Application"
folder = "content/applications"
# The main file
path = "{{slug}}/index"

[[collections.fields]]
name = "title"
label = "Title"

[[collections.fields]]
name = "body"
label = "Body"
widget = "richtext"

[[collections.companion_files]]
name = "validity"
label = "Validity"
path = "{{slug}}/validity"
extension = "yaml"
format = "yaml"

[[collections.companion_files.fields]]
name = "office"
label = "Office"

[[collections.companion_files.fields]]
name = "expiry"
label = "Expiry Date"
widget = "datetime"
type = "date"
```

```json JSON
{
  "collections": [
    {
      "name": "applications",
      "label": "Applications",
      "label_singular": "Application",
      "folder": "content/applications",
      "path": "{{slug}}/index",
      "fields": [
        { "name": "title", "label": "Title" },
        { "name": "body", "label": "Body", "widget": "richtext" }
      ],
      "companion_files": [
        {
          "name": "validity",
          "label": "Validity",
          "path": "{{slug}}/validity",
          "extension": "yaml",
          "format": "yaml",
          "fields": [
            { "name": "office", "label": "Office" },
            { "name": "expiry", "label": "Expiry Date", "widget": "datetime", "type": "date" }
          ]
        }
      ]
    }
  ]
}
```

```js JavaScript
{
  collections: [
    {
      name: "applications",
      label: "Applications",
      label_singular: "Application",
      folder: "content/applications",
      // The main file
      path: "{{slug}}/index",
      fields: [
        { name: "title", label: "Title" },
        { name: "body", label: "Body", widget: "richtext" },
      ],
      companion_files: [
        {
          name: "validity",
          label: "Validity",
          path: "{{slug}}/validity",
          extension: "yaml",
          format: "yaml",
          fields: [
            { name: "office", label: "Office" },
            { name: "expiry", label: "Expiry Date", widget: "datetime", type: "date" },
          ],
        },
      ],
    },
  ],
}
```

With this configuration, two entries titled “Jane Doe” and “John Smith” are stored like this:

```
content/applications/
├── jane-doe/
│   ├── index.md
│   └── validity.yaml
└── john-smith/
    ├── index.md
    └── validity.yaml
```

#### Options

Each item of the `companion_files` list takes the following properties:

| Property | Default | Description |
| --- | --- | --- |
| `name` | Required | Unique identifier for the file within the collection, without special characters. |
| `label` | The `name` value | Label of the file’s tab. |
| `path` | Required | File path relative to the collection’s `folder`, without a file extension. See [File Paths](#file-paths). |
| `extension` | Based on `format`, or `md` | [File extension](https://sveltiacms.app/docs/collections/entries/formats#extension). It isn’t inherited from the collection. |
| `format` | Based on `extension` | [File format](https://sveltiacms.app/docs/collections/entries/formats). It isn’t inherited from the collection. |
| `frontmatter_delimiter` | — | Delimiters of the front matter, as for a collection. |
| `body_field` | — | Options for the field that holds the Markdown body, as for a collection. |
| `i18n` | `false` | Whether the file is localized. See [Internationalization](#internationalization). |
| `fields` | Required | [Fields](https://sveltiacms.app/docs/fields) of the file. Field names only need to be unique within the file. |
| `field_groups` | — | [Field groups](https://sveltiacms.app/docs/field-groups) of the file, used instead of `fields`. |

Other options, such as `create`, `delete`, `publish`, `readonly`, `hide`, `publish_mode`, `commit_messages` and `editor`, are set on the collection and apply to the whole entry.

#### File Paths

The `{{slug}}` template tag stands for the slug of the entry, so the files of an entry share it. With `companion_files`, both the collection’s [`path`](https://sveltiacms.app/docs/collections/entries/file-paths) option and each companion file’s `path` option follow these rules:

- `{{slug}}` is required. The collection’s `path` can still be left out, as it defaults to `{{slug}}`.
- No other template tags are allowed. The `slug` option itself can still use any [slug template tags](https://sveltiacms.app/docs/collections/entries/slugs#slug-template-tags).

The `path` of a companion file must also:

- be relative to the collection’s `folder`, without `.` or `..` segments
- have no file extension, as the `extension` or `format` option sets it
- not lead to the same file as the main file or another companion file

If a file in the repository matches the path pattern of both the main file and a companion file, it’s read as the companion file.

### Editing Entries

An entry with companion files has a tab for each file at the top of the Content Editor. The main file comes first, labeled with the collection’s `label_singular` value, or its `label` or `name` if that’s not set. In the example above, the tabs are “Application” and “Validity”.

- **Saving** covers all the files. The changed files are committed together in one commit.
- **Validation** covers all the files. If a save fails, the tabs with errors are marked, and one of them is shown.
- **Unsaved changes** in any file count as changes to the entry.
- **Renaming** an entry by editing its slug moves all its files.
- **Deleting** an entry deletes all its files.
- **Duplicating** an entry copies all its files.

A new entry is created with all its files, so check every tab for required fields.

The [content search](https://sveltiacms.app/docs/ui/content-library) also looks in companion files, and a match leads to the entry. If the collection has the [`search_fields`](https://sveltiacms.app/docs/ui/content-library#limiting-the-searched-fields) option, companion files aren’t searched.

#### Existing Entries

You can add `companion_files` to a collection that already has entries. When an entry doesn’t have a companion file yet, its tab shows the fields with their default values. The file is only created once you edit something in that tab, and it isn’t validated until then.

A companion file whose main file doesn’t exist isn’t listed anywhere in the CMS. A new entry can’t use the same slug, so it doesn’t take over that file.

### Internationalization

Each companion file has its own `i18n` option, which works like the [file-level option](https://sveltiacms.app/docs/i18n/options#file-level-configuration) of a file collection. It’s `false` by default, so a companion file isn’t localized even if the main file is.

- Set it to `true` to localize the file with the collection’s i18n settings, or to an object to override some of them.
- It has no effect unless i18n is also enabled at the top level and on the collection.
- As usual, set `i18n` on each field to be translated or duplicated. See [Field Localization](https://sveltiacms.app/docs/i18n/fields).
- If the collection’s `folder` contains the `{{locale}}` placeholder, every companion file needs the `i18n` option.

For example, with the `multiple_files` [structure](https://sveltiacms.app/docs/i18n/structures/entry-collections), a localized main file and a companion file that isn’t localized are stored like this:

```
content/applications/
└── jane-doe/
    ├── index.en.md
    ├── index.fr.md
    └── validity.yaml
```

The locale switcher follows the selected tab, so the “Validity” tab in this example has none.

### Editorial Workflow

With [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial), there’s one pull request for each entry, holding the changes to all its files. A pull request that only changes a companion file is listed as the entry the file belongs to.

Publishing an entry, or moving it to any stage other than Draft, validates every file that exists. If a companion file in the pull request can’t be read or [shown in full](https://sveltiacms.app/docs/workflows/editorial/publishing#entry-files-not-shown-in-full), the entry can’t be published until the file is fixed.

The [Review dialog](https://sveltiacms.app/docs/workflows/editorial/reviews#reviewing-an-entry) shows the changes in each file under the file’s name, so reviewers can comment on the fields of any file.

### Limitations

The following features only work with the main file:

- the [Preview Pane](https://sveltiacms.app/docs/ui/content-editor/previews), [live preview](https://sveltiacms.app/docs/ui/content-editor/live-preview) and preview links
- [entry summaries and thumbnails](https://sveltiacms.app/docs/collections/entries/listings), [sorting, grouping](https://sveltiacms.app/docs/collections/entries/views) and [filtering](https://sveltiacms.app/docs/collections/entries/filtering)
- [bulk editing and reordering](https://sveltiacms.app/docs/collections/entries/reordering)
- [entry templates](https://sveltiacms.app/docs/collections/entries/templates)
- change history, and comparing with or restoring [earlier revisions](https://sveltiacms.app/docs/ui/content-editor/drafts)
- the [AI Assistant](https://sveltiacms.app/docs/ui/content-editor/sidebar#ai-assistant-panel)
- [event hooks](https://sveltiacms.app/docs/api/events), [custom validators](https://sveltiacms.app/docs/api/validators), [default value providers](https://sveltiacms.app/docs/api/default-values) and the [`CMS.validateContent()`](https://sveltiacms.app/docs/api/content-validation) method
- [Relation fields](https://sveltiacms.app/docs/fields/relation), which can’t refer to values in a companion file

An entry that’s added from a Relation field only gets its main file. Edit a companion tab of the entry later to create the other file.

Using the `companion_files` option with any of the following is reported as a configuration error:

- [nested entries](https://sveltiacms.app/docs/collections/entries/nested) or the `meta.path` option
- [single-file collections](https://sveltiacms.app/docs/collections/entries/single-file), which use the `file` option
- [file collections](https://sveltiacms.app/docs/collections/files) and [singletons](https://sveltiacms.app/docs/collections/singletons)

The [index file](https://sveltiacms.app/docs/collections/entries/listings#managing-hugo-s-special-index-file) of a collection has no companion files.

Source: https://sveltiacms.app/docs/collections/entries/companion-files
