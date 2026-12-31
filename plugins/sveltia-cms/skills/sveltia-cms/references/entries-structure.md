# Entry Collections: Nested Entries, Single-File Collections, Preview Paths and Permalinks

Nested entries, single-file collections, preview paths, permalinks and redirects. For collection options, file formats, slugs and file paths, see `entries.md`. For listing and view options, see `entries-listing.md`. For operation options, see `entries-operations.md`.

Generated from the Sveltia CMS documentation. Do not edit by hand.

## Nested Entries

With the `nested` and `meta` options, you can organize content that has a hierarchical relationship, such as categories and subcategories, and allow editors to create nested entries easily.

**Note for Netlify/Decap CMS users**

In Sveltia CMS, what was previously referred to as a **nested collection** in Netlify/Decap CMS is now called **nested entries**. This change was made to better reflect that the entries are nested in a folder tree within a single collection, rather than collections nested in each other.

Sveltia CMS also fixes a number of long-standing problems with this feature, which remains in beta in Netlify/Decap CMS. These include entry paths, preview paths, media folders, folder labels and i18n support. See [Nested entry enhancements](https://sveltiacms.app/docs/successor-to-netlify-cms#nested-entries) for the details.

The `nested` option turns the collection into a folder tree in the sidebar and lets entries live in subfolders of any depth. The `meta.path` option adds a Path field to the Content Editor, so editors can choose where a new entry goes and move an existing one later.

```yaml YAML
collections:
  - name: pages
    label: Pages
    label_singular: Page
    folder: /content/pages
    nested:
      depth: 100
      summary: '{{title}}'
      subfolders: true
    meta: { path: { index_file: _index } }
    fields:
      - { name: title, label: Title }
      - { name: body, label: Body, widget: markdown }
```

```toml TOML
[[collections]]
name = "pages"
label = "Pages"
label_singular = "Page"
folder = "/content/pages"

[collections.nested]
depth = 100
summary = "{{title}}"
subfolders = true

[collections.meta.path]
index_file = "_index"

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
      "name": "pages",
      "label": "Pages",
      "label_singular": "Page",
      "folder": "/content/pages",
      "nested": {
        "depth": 100,
        "summary": "{{title}}",
        "subfolders": true
      },
      "meta": {
        "path": {
          "index_file": "_index"
        }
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
      name: "pages",
      label: "Pages",
      label_singular: "Page",
      folder: "/content/pages",
      nested: {
        depth: 100,
        summary: "{{title}}",
        subfolders: true,
      },
      meta: {
        path: {
          index_file: "_index",
        },
      },
      fields: [
        { name: "title", label: "Title" },
        { name: "body", label: "Body", widget: "markdown" },
      ],
    },
  ],
}
```

### Nested Entry Options

The `nested` option accepts the following properties:

| Property | Default | Description |
| --- | --- | --- |
| `depth` | Unlimited | The maximum number of path segments below the collection `folder`, counting the filename itself. A file stored deeper than this is not part of the collection. See the notes below. |
| `summary` | The collection’s `summary` value | A [summary template](https://sveltiacms.app/docs/collections/entries/listings#summaries) used to label the folders in the tree. It overrides the collection’s own `summary` option, which continues to be used in the entry list. |
| `subfolders` | `true` | Whether each entry is stored as an index file in its own folder. See below for what changes when it’s `false`. |
| `folders` | — | A list of folders that have their own entry list options. See [Folder Options](#folder-options). |

Notes on `depth`:

- In the default `subfolders` mode, where the last segment is always the index file, `depth: 3` allows up to two folder levels, such as `products/hardware/_index.md`.
- The segments of a [`path`](https://sveltiacms.app/docs/collections/entries/file-paths#using-subfolders) template are part of the count, too.

### Folder Options

Different sections of a site often need different entry lists. A news section may want to show the date of each entry and list the newest first, while other pages are fine sorted by title. The `folders` option changes how entries are listed in specific folders. Each item accepts the following properties:

| Property | Description |
| --- | --- |
| `path` | Required. The folder path relative to the collection `folder`, such as `news` or `products/hardware`. It’s matched as written, without template tags or wildcards, and leading and trailing slashes are ignored. |
| `summary` | The [summary template](https://sveltiacms.app/docs/collections/entries/listings#summaries) for the entries listed in the folder. It’s also used for these entries in other places that show the collection’s `summary`, such as search results. |
| `sortable_fields` | The [sortable fields](https://sveltiacms.app/docs/collections/entries/views#sorting). |
| `view_filters` | The [view filters](https://sveltiacms.app/docs/collections/entries/filtering). |
| `view_groups` | The [view groups](https://sveltiacms.app/docs/collections/entries/views#grouping). |
| `table_columns` | The [columns of the table view](https://sveltiacms.app/docs/collections/entries/views#choosing-columns). |

Here, entries in the `news` folder show their date in the list and are sorted with the newest first:

```yaml YAML
collections:
  - name: pages
    label: Pages
    folder: /content/pages
    nested:
      folders:
        - path: news
          summary: '{{date}} - {{title}}'
          sortable_fields:
            - { field: date, default_sort: desc }
            - title
    meta: { path: { index_file: _index } }
    fields:
      - { name: title, label: Title }
      - { name: date, label: Date, widget: datetime, type: date, required: false }
      - { name: body, label: Body, widget: markdown }
```

```toml TOML
[[collections]]
name = "pages"
label = "Pages"
folder = "/content/pages"
meta = { path = { index_file = "_index" } }

[[collections.nested.folders]]
path = "news"
summary = "{{date}} - {{title}}"
sortable_fields = [
  { field = "date", default_sort = "desc" },
  "title",
]

[[collections.fields]]
name = "title"
label = "Title"

[[collections.fields]]
name = "date"
label = "Date"
widget = "datetime"
type = "date"
required = false

[[collections.fields]]
name = "body"
label = "Body"
widget = "markdown"
```

```json JSON
{
  "collections": [
    {
      "name": "pages",
      "label": "Pages",
      "folder": "/content/pages",
      "nested": {
        "folders": [
          {
            "path": "news",
            "summary": "{{date}} - {{title}}",
            "sortable_fields": [
              { "field": "date", "default_sort": "desc" },
              "title"
            ]
          }
        ]
      },
      "meta": {
        "path": {
          "index_file": "_index"
        }
      },
      "fields": [
        { "name": "title", "label": "Title" },
        { "name": "date", "label": "Date", "widget": "datetime", "type": "date", "required": false },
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
      name: "pages",
      label: "Pages",
      folder: "/content/pages",
      nested: {
        folders: [
          {
            path: "news",
            summary: "{{date}} - {{title}}",
            sortable_fields: [
              { field: "date", default_sort: "desc" },
              "title",
            ],
          },
        ],
      },
      meta: {
        path: {
          index_file: "_index",
        },
      },
      fields: [
        { name: "title", label: "Title" },
        { name: "date", label: "Date", widget: "datetime", type: "date", required: false },
        { name: "body", label: "Body", widget: "markdown" },
      ],
    },
  ],
}
```

The options of a folder work as follows:

- They also apply to its subfolders, such as `news/2026`, unless a subfolder is configured separately. A property that the subfolder leaves out comes from the closest parent folder that has it, then from the collection.
- An entry follows the folder that lists it. In the default `subfolders` mode, `news/_index` is listed in the collection root, so it keeps the root’s summary, while the entries listed under News use the folder’s.
- The folder labels in the sidebar tree don’t change. They follow the `summary` property of the `nested` option, or else the collection’s `summary`.
- Sort and filter choices made in the list are remembered separately for each configured folder.
- A `default_sort` given to a folder takes precedence over the [manual order](https://sveltiacms.app/docs/collections/entries/reordering#reordering-entries) of a collection with the `reorder` option.
- Fields are shared by the whole collection. A field used only in one section, like `date` above, should be optional with `required: false`, so that other entries can be saved without it.
- The settings don’t follow a folder that is renamed or moved. Update the `path` to match.

### Storing Nested Entries

In the default `subfolders` mode, a folder _is_ an entry: each entry is stored as an index file, and the folders below it are its children. This suits [Hugo](https://sveltiacms.app/docs/frameworks/hugo) and [Zola](https://sveltiacms.app/docs/frameworks/zola), which both make a folder a section by putting an `_index.md` file in it, and any other generator that gives a folder a page of its own:

```
.
└─ content/
   └─ pages/
      ├─ _index.md              # Home
      └─ products/
         ├─ _index.md           # Products
         ├─ hardware/
         │  └─ _index.md        # Hardware
         └─ software/
            └─ _index.md        # Software
```

With `subfolders: false`, entries are regular files that keep their own names, and folders are just folders. This suits [Docusaurus](https://sveltiacms.app/docs/frameworks/docusaurus), [VitePress](https://sveltiacms.app/docs/frameworks/vitepress), [Starlight](https://sveltiacms.app/docs/frameworks/starlight), [MkDocs](https://sveltiacms.app/docs/frameworks/mkdocs), as well as the pages of an [Eleventy](https://sveltiacms.app/docs/frameworks/eleventy) or [Jekyll](https://sveltiacms.app/docs/frameworks/jekyll) site, and similar setups, where every file becomes a page at its own path:

```
.
└─ content/
   └─ pages/
      ├─ overview.md            # Overview
      └─ products/
         ├─ hardware.md         # Hardware
         └─ software.md         # Software
```

The mode determines which entries are listed when a folder is selected:

- In the `subfolders` mode, the list shows the entries in the immediate subfolders, plus the collection’s own index file at the root. In the tree above, `Products` lists `Hardware` and `Software`, and the collection root lists `Home` and `Products`.
- Otherwise, the list shows the files stored directly in the selected folder. In the tree above, `products` lists `Hardware` and `Software`, while the root lists `Overview`.

A nested entry is identified by where it sits rather than by a name of its own. Its [slug](https://sveltiacms.app/docs/collections/entries/slugs) is therefore its path below the collection folder — `products/hardware` for the tree above.

Wherever that slug is used to refer to the entry, the filename shared by every entry is left out. This applies to a [preview path](https://sveltiacms.app/docs/collections/entries/previews#preview-paths) and to the value a [Relation field](https://sveltiacms.app/docs/fields/relation#value-field) stores. The collection’s own index file keeps its name, because there would be nothing left of it otherwise.

The root index file is only picked up when it fits the collection’s file paths. With a [`path`](https://sveltiacms.app/docs/collections/entries/file-paths#using-subfolders) option such as `{{slug}}/_index`, a bare `content/pages/_index.md` has no slug folder in front of it, so it’s not part of the collection. To bring it in, use the [`index_file`](https://sveltiacms.app/docs/collections/entries/listings#managing-hugo-s-special-index-file) collection option, which also lets it have fields of its own.

The mode also decides what happens when an entry is filed elsewhere with the [path editor](#moving-entries). In the `subfolders` mode, the entry’s whole folder moves, taking its children along. Otherwise, only the entry’s own file moves, and it keeps its name.

### Nesting Page Bundles

Because the `subfolders` mode gives each entry a folder of its own, a relative [`media_folder`](https://sveltiacms.app/docs/media/internal/folders#using-entry-relative-folders) is enough to turn the collection into a tree of [page bundles](https://sveltiacms.app/docs/collections/entries/file-paths#creating-page-bundles), where each entry keeps its media beside its index file. Adding the `path` option on top restricts the collection to those index files, so that other files stored in the same folders are left alone:

```yaml YAML
collections:
  - name: pages
    label: Pages
    label_singular: Page
    folder: /content/pages
    path: '{{slug}}/_index'
    media_folder: ''
    public_folder: ''
    nested:
      depth: 100
      summary: '{{title}}'
      subfolders: true
    meta: { path: { index_file: _index } }
    fields:
      - { name: title, label: Title }
      - { name: body, label: Body, widget: markdown }
      - { name: image, label: Image, widget: image }
```

```toml TOML
[[collections]]
name = "pages"
label = "Pages"
label_singular = "Page"
folder = "/content/pages"
path = "{{slug}}/_index"
media_folder = ""
public_folder = ""

[collections.nested]
depth = 100
summary = "{{title}}"
subfolders = true

[collections.meta.path]
index_file = "_index"

[[collections.fields]]
name = "title"
label = "Title"

[[collections.fields]]
name = "body"
label = "Body"
widget = "markdown"

[[collections.fields]]
name = "image"
label = "Image"
widget = "image"
```

```json JSON
{
  "collections": [
    {
      "name": "pages",
      "label": "Pages",
      "label_singular": "Page",
      "folder": "/content/pages",
      "path": "{{slug}}/_index",
      "media_folder": "",
      "public_folder": "",
      "nested": {
        "depth": 100,
        "summary": "{{title}}",
        "subfolders": true
      },
      "meta": {
        "path": {
          "index_file": "_index"
        }
      },
      "fields": [
        { "name": "title", "label": "Title" },
        { "name": "body", "label": "Body", "widget": "markdown" },
        { "name": "image", "label": "Image", "widget": "image" }
      ]
    }
  ]
}
```

```js JavaScript
{
  collections: [
    {
      name: "pages",
      label: "Pages",
      label_singular: "Page",
      folder: "/content/pages",
      path: "{{slug}}/_index",
      media_folder: "",
      public_folder: "",
      nested: {
        depth: 100,
        summary: "{{title}}",
        subfolders: true,
      },
      meta: {
        path: {
          index_file: "_index",
        },
      },
      fields: [
        { name: "title", label: "Title" },
        { name: "body", label: "Body", widget: "markdown" },
        { name: "image", label: "Image", widget: "image" },
      ],
    },
  ],
}
```

The `path` option is optional here. For nested entries, it says where an entry sits within the folder holding it, rather than within the collection folder. It therefore takes the same form as in a flat collection, and its last segment — the filename — has to match `meta.path.index_file`.

If you leave it out, the collection takes in every file below its folder. If you set it, only the index files are entries. That’s what you want if the same folders hold other Markdown that isn’t a page.

Either way, entries can be nested to any depth, each with media of its own:

```
.
└─ content/
   └─ pages/
      └─ about/
         ├─ _index.md           # About
         ├─ portrait.jpg
         └─ team/
            ├─ _index.md        # Team
            └─ group-photo.jpg
```

The `depth` option counts path segments the same way as it does without `path`, with the template’s own segments included in the count. Because `{{slug}}/_index` takes two of them, `depth: 3` allows one more folder level, such as `about/team/_index.md`.

### Browsing Nested Entries

The collection appears in the sidebar as a tree. Selecting a folder lists its entries in the main area, and the URL reflects the folder being browsed, so a link to a specific folder can be shared:

```
https://YOUR_DOMAIN/admin/#/collections/COLLECTION_NAME/filter/FOLDER_PATH
```

Such a link keeps working for as long as the folder does. A folder exists while it holds an entry, directly or further down. A folder that has been emptied — or that never existed — shows a Not Found page rather than an empty list. So does a folder path on a collection without the `nested` option.

A folder that still holds an entry but has nothing to list, such as a page with no children, shows an empty list as usual.

In the `subfolders` mode, a folder that has no subfolder of its own is left out of the tree, because such a folder is an entry rather than a container — it’s already listed in its parent folder’s entry list. Set `subfolders: false` if you want every folder to appear in the tree.

Each folder in the tree is labeled with the summary of its index file, falling back to the folder name. With `subfolders: false`, the folder name is always used.

### Choosing a Parent Folder

The `meta.path` option adds a Parent Folder field above the other fields in the Content Editor. It shows the folder the entry is filed in and opens a folder tree for choosing a different one. The option accepts the following property:

| Property | Description |
| --- | --- |
| `index_file` | The filename, without an extension, that every entry in the collection is saved as, such as `_index` or `index`. The `subfolders` mode needs it, because a folder’s own entry has to have a fixed name. Without it, each entry is named after its slug and stored as a regular file in the chosen folder. It has no effect with `subfolders: false`, where entries always keep their own names. |

**Note for Netlify/Decap CMS users**

Netlify offered an [experimental `parent` widget](https://github.com/netlify-labs/netlify-cms-widget-parent) that allowed users to select a parent folder from a dropdown list rather than a string field. However, this feature was never integrated into Netlify CMS itself and is not compatible with Decap CMS. Sveltia CMS has its own built-in folder picker to improve the user experience, so the `widget` option is ignored. The `label` option is also ignored because the field is always labeled “Parent Folder”.

**`index_file` vs `meta.path.index_file`**

These two options look similar but do different things. The [`index_file`](https://sveltiacms.app/docs/collections/entries/listings#managing-hugo-s-special-index-file) collection option includes _one_ special file, Hugo’s `_index.md`, in a regular entry collection and lets it have its own set of fields. The `meta.path.index_file` option names _every_ entry in a collection with nested entries. You can use both in the same collection if the root index file needs different fields than the section pages.

The option has no effect on its own: it needs `nested`, because without a hierarchy there is no folder to choose.

#### Creating Entries in a Folder

When an editor creates an entry while browsing a folder, the field starts on that folder, so the new entry is filed alongside the ones already listed. The tree lists every folder in the collection, and the folder an entry occupies is left out of its own picker so it can’t be filed within itself.

In the `subfolders` mode, a new entry gets a folder of its own within the chosen one, named after its [slug](https://sveltiacms.app/docs/collections/entries/slugs). Creating “Release Notes” while browsing `docs/guides` therefore stores it at `docs/guides/release-notes/_index.md`. Elsewhere, the entry is a regular file named after its slug, so the same page becomes `docs/guides/release-notes.md`.

#### Creating Folders

With `subfolders: false`, creating an entry never creates a folder, so the tree would only ever show folders that already contain a file. The New Folder button below the tree fills that gap. Pick the parent folder, enter a name, and the new folder becomes the parent of the entry you’re creating.

The name is normalized like an [entry slug](https://sveltiacms.app/docs/collections/entries/slugs), so “User Guides” becomes `user-guides`. It’s rejected if it:

- contains a slash
- starts with a dot, which would hide the folder
- has no letters or numbers left after normalization
- is already used by another folder in the same parent, ignoring case

The folder reaches the repository only when you save an entry into it. Git tracks files, not folders, so it can’t commit an empty folder.

The button isn’t shown in the `subfolders` mode, because creating an entry there already creates its folder.

#### Moving Entries

Choosing a different folder for an existing entry moves its file, keeping the name it already has. The Save button is enabled by the folder change alone, so an entry can be moved without touching its content. The CMS rejects a folder that is already taken by another entry.

In the `subfolders` mode, everything below the entry’s folder moves with it in the same commit: its child entries, as well as any [entry-relative media](https://sveltiacms.app/docs/media/internal/folders#using-entry-relative-folders) stored alongside them. A whole section can therefore be reorganized in one save.

To change the entry’s name instead of the folder it sits in, use the [Slug panel](https://sveltiacms.app/docs/ui/content-editor/sidebar#slug-panel). In the `subfolders` mode, it renames the entry’s own folder and takes everything below it along the same way. With `subfolders: false`, it renames the entry’s file, which stays in the same folder. You can also rename an entry and move it to another folder in the same save.

Either way, [links](https://sveltiacms.app/docs/fields/richtext#link-updates) and [Relation field references](https://sveltiacms.app/docs/fields/relation#cascading-updates) to the affected entries are updated.

Source: https://sveltiacms.app/docs/collections/entries/nested

---

## Single-File Collections

An entry collection normally stores each entry in a file of its own. With the `file` option instead of `folder`, all the entries are stored in one JSON file, as an array of objects. This suits sites that read their content from a data file, such as a vanilla JavaScript site fetching a list of team members, products or links, or a static site generator’s data file.

**Tip**

Sveltia CMS can also edit such a file as a single entry, with a [top-level List field](https://sveltiacms.app/docs/fields/list#top-level-list) in a file collection. Use that instead if the list is short and edited as a whole, e.g. a navigation menu, or if the file isn’t in JSON format.

### Creating a Single-File Collection

Here is an example configuration for a list of team members:

```yaml YAML
collections:
  - name: members
    label: Team Members
    label_singular: Team Member
    file: /data/members.json
    identifier_field: name
    fields:
      - { name: id, label: ID }
      - { name: name, label: Name }
      - { name: role, label: Role, required: false }
      - { name: photo, label: Photo, widget: image, required: false }
```

```toml TOML
[[collections]]
name = "members"
label = "Team Members"
label_singular = "Team Member"
file = "/data/members.json"
identifier_field = "name"

[[collections.fields]]
name = "id"
label = "ID"

[[collections.fields]]
name = "name"
label = "Name"

[[collections.fields]]
name = "role"
label = "Role"
required = false

[[collections.fields]]
name = "photo"
label = "Photo"
widget = "image"
required = false
```

```json JSON
{
  "collections": [
    {
      "name": "members",
      "label": "Team Members",
      "label_singular": "Team Member",
      "file": "/data/members.json",
      "identifier_field": "name",
      "fields": [
        { "name": "id", "label": "ID" },
        { "name": "name", "label": "Name" },
        { "name": "role", "label": "Role", "required": false },
        { "name": "photo", "label": "Photo", "widget": "image", "required": false }
      ]
    }
  ]
}
```

```js JavaScript
{
  collections: [
    {
      name: "members",
      label: "Team Members",
      label_singular: "Team Member",
      file: "/data/members.json",
      identifier_field: "name",
      fields: [
        { name: "id", label: "ID" },
        { name: "name", label: "Name" },
        { name: "role", label: "Role", required: false },
        { name: "photo", label: "Photo", widget: "image", required: false },
      ],
    },
  ],
}
```

The file then looks like this, with one object for each entry:

```json
[
  { "id": "alice", "name": "Alice", "role": "Chair" },
  { "id": "bob", "name": "Bob", "role": "Treasurer" }
]
```

The `file` option is a path to a `.json` file, relative to the repository’s root directory. JSON is the only supported format, so the `format` option can only be `json`, if set. The `folder` and `file` options can’t be used together.

The file doesn’t have to exist yet: it’s created when the first entry is saved.

### How It Works

- Each object in the array is an entry. The entries are listed in the order of the array.
- A new entry is added to the end of the array.
- Deleting an entry removes its object from the array.
- The entries can always be [reordered](https://sveltiacms.app/docs/collections/entries/reordering#reordering-entries) with the drag-and-drop UI, without the `reorder` option. The objects are moved within the array, and no `order` field is written.
- Saving an entry rewrites the whole file, but only the object of that entry changes. Items that aren’t objects, and properties that aren’t defined as fields, are kept as they are.

Other entry collection options, such as `create`, `delete`, `duplicate`, `limit`, `filter`, `summary`, `sortable_fields`, `view_filters`, `view_groups`, `bulk_edit` and `media_folder`, work as usual. A relative `media_folder` is relative to the folder of the file. Images are not deleted along with an entry, because all the entries share that folder and can use any image in it.

### Unsupported Options

The following entry collection options assume one file per entry, so they can’t be used with the `file` option, and the configuration is reported as invalid if they are:

- `extension`, `path` and `slug`
- `nested` and `meta`
- `index_file`
- `reorder`, as the entries can always be reordered

Editorial Workflow is not supported either. The collection can’t use the `editorial_workflow` or `preview` [publish mode](https://sveltiacms.app/docs/workflows/editorial), and Open Authoring can’t be enabled. If Editorial Workflow is enabled for the whole site, set the collection’s `publish_mode` option to `simple`. For the same reason, a Relation field in the collection can’t refer to a collection that uses Editorial Workflow. Renaming or deleting an entry there would update the references to it in a pull request.

### Internationalization

With [i18n](https://sveltiacms.app/docs/i18n) enabled for the collection, each object holds all the translations, like a file with the [`single_file` structure](https://sveltiacms.app/docs/i18n/structures/entry-collections#single-file) does, whatever structure is configured for the site:

```json
[
  {
    "en": { "name": "Alice", "role": "Chair" },
    "fr": { "name": "Alice", "role": "Direction" }
  }
]
```

If the [`single_file_default_root` structure](https://sveltiacms.app/docs/i18n/structures/entry-collections#single-file-default-root) is configured, the default locale’s fields are stored at the top level of each object instead. The `{{locale}}` placeholder can’t be used in the file path.

### Identifying Entries

An entry is identified by its position in the array, which serves as its slug: `0` for the first entry, `1` for the second, and so on. The position changes when the entries are reordered or one is deleted, so the slug can’t be used to refer to an entry from elsewhere:

- A [Relation field](https://sveltiacms.app/docs/fields/relation) referring to the collection must store a field value with the `value_field` option, preferably a field with a unique value like `id` in the example above. The default `{{slug}}` value is reported as invalid.
- The `preview_path` and `thumbnail` options can’t contain the `{{slug}}` tag. Use a field instead, e.g. `/team/{{id}}`.
- The URL of an entry in the CMS points to its position, so a bookmarked entry may open another one after a reorder.
- Unsaved changes are not backed up in the browser, as a backup could otherwise be restored to another entry.

The commit author and date of an entry are those of the file’s last commit, which may be about another entry, so the entries can’t be sorted by them.

### Editing at the Same Time

**Risk of data loss**

All the entries are stored in one file, and Sveltia CMS doesn’t lock entries while someone edits them. Keep the following in mind when several people edit the same collection.

Before saving, Sveltia CMS checks the repository for changes made by someone else, then applies only the user’s change to the file as it is now. A colleague’s change to another entry is kept.

The save is refused if, in the meantime:

- the entry being edited has been changed or deleted, or
- another entry has moved to its position because entries were added, deleted or reordered.

The user is then asked to cancel editing and open the entry again from the list to make the edits. Unlike an entry stored in a file of its own, the user can’t save over the other change, as the entry at the same position may be a different one. Deleting or reordering entries is refused the same way.

There is still a short window between the check and the commit itself:

- With GitHub, the commit is rejected if someone else has committed in between, and the user can save again.
- With Gitea/Forgejo, the commit is rejected if the file has changed in between.
- With GitLab, the other commit is overwritten, and the change made in it is lost. If several people edit a large file frequently, consider taking turns, or split the content into several collections.

As the file changes with every save, its commit history covers all the entries, and the History panel in the Content Editor’s sidebar lists every commit made to the file.

Source: https://sveltiacms.app/docs/collections/entries/single-file

---

## Preview Paths

The `preview_path` option tells Sveltia CMS where an entry lives on your site. The CMS uses the path to link to the entry’s page, and [several other features](#features-using-preview-paths) rely on it too, including [permalinks and redirects](https://sveltiacms.app/docs/collections/entries/permalinks).

### Defining Preview Paths

Set the `preview_path` option on a collection to define the URL path of its entries. It’s a string with [template tags](#template-tags), which are replaced with each entry’s own values.

The example below shows how to configure a blog posts collection with a custom preview URL structure:

```yaml YAML
collections:
  - name: posts
    label: Blog Posts
    folder: /content/posts
    preview_path: '/blog/{{year}}/{{month}}/{{slug}}'
    preview_path_date_field: created_at
    fields:
      - { name: title, label: Title }
      - { name: created_at, label: Created At, widget: datetime }
      - { name: body, label: Body, widget: richtext }
```

```toml TOML
[[collections]]
name = "posts"
label = "Blog Posts"
folder = "/content/posts"
preview_path = "/blog/{{year}}/{{month}}/{{slug}}"
preview_path_date_field = "created_at"
[[collections.fields]]
name = "title"
label = "Title"
[[collections.fields]]
name = "created_at"
label = "Created At"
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
      "preview_path": "/blog/{{year}}/{{month}}/{{slug}}",
      "preview_path_date_field": "created_at",
      "fields": [
        { "name": "title", "label": "Title" },
        { "name": "created_at", "label": "Created At", "widget": "datetime" },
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
      preview_path: "/blog/{{year}}/{{month}}/{{slug}}",
      preview_path_date_field: "created_at",
      fields: [
        { name: "title", label: "Title" },
        { name: "created_at", label: "Created At", widget: "datetime" },
        { name: "body", label: "Body", widget: "richtext" },
      ],
    },
  ],
}
```

With the above configuration, a blog post created on June 15, 2025, with the title “My First Post” will have a preview URL of `/blog/2025/06/my-first-post`.

The path is appended to your site’s own address, or to the address of a build made for the entry when your repository is connected to a CI/CD provider. See [Deploy Previews](https://sveltiacms.app/docs/deployments/previews) for how those are found.

In a [file collection](https://sveltiacms.app/docs/collections/files#preview-path), set the `preview_path` and `preview_path_date_field` options on each file instead. The collection-level options have no effect there.

### Template Tags

The following template tags are supported in the `preview_path` option:

| Tag | Description |
| --- | --- |
| `{{slug}}` | The entire slug of the entry, not just the slugified entry identifier. With the [`slug_field` option](https://sveltiacms.app/docs/i18n/slugs#keeping-the-same-filename), it’s the localized slug rather than the filename. |
| `{{year}}`, `{{month}}`, `{{day}}`, `{{hour}}`, `{{minute}}`, `{{second}}` | The parts of the entry’s date. See [Date and Time Tags](#date-and-time-tags). |
| `{{dirname}}` | The directory name of the entry file relative to the collection `folder`, without the locale folder of an [i18n structure](https://sveltiacms.app/docs/i18n/structures) with a folder per locale. Useful when the `path` option creates subfolders. |
| `{{filename}}` | The filename of the entry without the extension. |
| `{{extension}}` | The file extension of the entry. |
| `{{locale}}` | The locale code of the entry when using [i18n support](https://sveltiacms.app/docs/i18n/slugs#preview-paths). |
| `{{fields.name}}` | The value of a field, where `name` is any field name defined in the collection’s `fields` option. |

The `fields.` prefix can be omitted, like `{{title}}`, unless the field’s name matches a predefined tag listed above or in the [slug template tags](https://sveltiacms.app/docs/collections/entries/slugs#slug-template-tags), such as `slug`, `year` or `uuid`.

You can use [string transformations](https://sveltiacms.app/docs/string-transformations) with these template tags.

**Warning**

Don’t use the unique identifier tags available for slugs, such as `{{uuid}}`. They generate a new random value each time the path is filled in, so the link wouldn’t match the entry’s page. If your slugs contain such an identifier, use `{{slug}}`.

### Date and Time Tags

The date and time tags are based on the entry’s [DateTime field](https://sveltiacms.app/docs/fields/datetime). By default, the CMS uses the first DateTime field in the collection. To use a different top-level DateTime field, specify its name with the `preview_path_date_field` option.

If the collection has no such field, a `preview_path` with date and time tags is ignored. A configuration warning is shown so the missing link doesn’t go unexplained.

### Where Links Appear

The link appears in the entry editor toolbar as **View on Live Site**, or **View Preview** when it leads to a deploy preview. It’s also offered:

- in each locale pane’s options menu of a multilingual entry, so every translation links to its own page
- on the cards of the [Editorial Workflow page](https://sveltiacms.app/docs/workflows/editorial/ui#dashboard)
- as an icon button at the end of each row in the entry list, so you can view an entry’s page without opening it in the editor

See [Where Links Appear](https://sveltiacms.app/docs/deployments/previews#where-links-appear) on the Deploy Previews page for details.

### Entries without a Link

An entry has no preview link if its `preview_path` can’t be filled in, such as when:

- the path contains date and time tags, but the entry’s date is empty
- the path refers to a field that has no value stored in the entry

Without the `preview_path` option, the CMS can’t tell where an entry lives, so the link depends on the entry’s status:

- A published entry has no preview link.
- An unpublished entry in [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial) links to the root of its [deploy preview](https://sveltiacms.app/docs/deployments/previews). The deploy preview’s address changes with each pull request, so the link is the easiest way to find it.

### Hiding Preview Links

Some entries have no page of their own, such as authors who only appear in the bylines of blog posts. To hide the preview links for such a collection, set its `show_preview_links` option to `false`.

This applies to links to both the live site and deploy previews, including the link to the root of a deploy preview that an unpublished entry gets without `preview_path`.

```yaml YAML
collections:
  - name: authors
    label: Authors
    folder: /content/authors
    show_preview_links: false
    fields:
      - { name: name, label: Name }
      - { name: bio, label: Bio, widget: text }
```

```toml TOML
[[collections]]
name = "authors"
label = "Authors"
folder = "/content/authors"
show_preview_links = false
[[collections.fields]]
name = "name"
label = "Name"
[[collections.fields]]
name = "bio"
label = "Bio"
widget = "text"
```

```json JSON
{
  "collections": [
    {
      "name": "authors",
      "label": "Authors",
      "folder": "/content/authors",
      "show_preview_links": false,
      "fields": [
        { "name": "name", "label": "Name" },
        { "name": "bio", "label": "Bio", "widget": "text" }
      ]
    }
  ]
}
```

```js JavaScript
{
  collections: [
    {
      name: "authors",
      label: "Authors",
      folder: "/content/authors",
      show_preview_links: false,
      fields: [
        { name: "name", label: "Name" },
        { name: "bio", label: "Bio", widget: "text" },
      ],
    },
  ],
}
```

The option can be set at several levels, and the most specific value wins:

1. A [singleton](https://sveltiacms.app/docs/collections/singletons) or a file of a [file collection](https://sveltiacms.app/docs/collections/files#preview-path)
2. The collection
3. The [top level](https://sveltiacms.app/docs/deployments/previews#configuration), where the default is `true`

To hide every link, set the top-level option to `false`. You can then turn the links back on for certain collections with `true`.

Hiding the links doesn’t disable the `preview_path` option. The [other features](#features-using-preview-paths) that rely on it, such as redirects, link suggestions and link updates, still work.

### Features Using Preview Paths

The `preview_path` option does more than link to the live site. Once it’s set, the following features use it too:

- [Live preview](https://sveltiacms.app/docs/ui/content-editor/live-preview): The Preview Pane shows the entry’s real page as it’s edited, once you turn on the `editor.live_preview` option.
- [Deploy previews](https://sveltiacms.app/docs/deployments/previews): An unpublished entry links to its own page on the build made for it, rather than to the root of the build.
- [Link suggestions](https://sveltiacms.app/docs/fields/richtext#link-suggestions): The rich text editor suggests the pages of your site when you add or edit a link. The [`link_path`](https://sveltiacms.app/docs/fields/richtext#customizing-the-link-path) option can replace the path suggested.
- [Link updates](https://sveltiacms.app/docs/fields/richtext#link-updates): When the URL of a page changes, the links to it in other entries are updated.
- [Redirects](https://sveltiacms.app/docs/collections/entries/permalinks#redirects): When you change an entry’s slug, its previous path is recorded, so your framework can keep old links working.
- [History](https://sveltiacms.app/docs/ui/content-editor/sidebar#history-panel): The commits made before an entry was renamed are still listed, as long as the entry redirects from its earlier URL and the `preview_path` contains the `{{slug}}` tag. [Comments](https://sveltiacms.app/docs/additions/collaboration#conversation-panel) on an entry renamed outside the CMS are found the same way.
- [SEO fields](https://sveltiacms.app/docs/fields/seo#preview): The search result preview shows the URL of the page.

[Permalinks](https://sveltiacms.app/docs/collections/entries/permalinks#permalinks) use it as well, to tell your framework where to build an entry, but you need to turn them on with the `permalink_field` option.

Redirects and permalinks are only available for entry collections.

Source: https://sveltiacms.app/docs/collections/entries/previews

---

## Permalinks and Redirects

Sveltia CMS can write an entry’s URL path to its front matter for your framework to use:

- [Permalinks](#permalinks) store the current path, so your site is built at the path the CMS links to.
- [Redirects](#redirects) store the previous paths, so old links keep working after an entry’s URL changes.

Both need the [`preview_path` option](https://sveltiacms.app/docs/collections/entries/previews), which tells the CMS where an entry lives on your site. They’re only available for entry collections.

### Permalinks

Some frameworks read an entry’s output path from a front matter property. Sveltia CMS can fill that property from the [`preview_path` option](https://sveltiacms.app/docs/collections/entries/previews), so your site is built at the same path the CMS links to. You don’t have to reproduce the framework’s slug rules in `preview_path` or add the slug to each entry by hand.

This is turned off by default. Set the `permalink_field` option on an entry collection to enable it:

- `true`: use the `permalink` property.
- a string: use a property of that name, such as `url`.
- `false`: leave the property alone.

The example below stores the path in the `permalink` property, which [Eleventy](https://www.11ty.dev/docs/permalinks/) reads:

```yaml YAML
collections:
  - name: portfolio
    label: Portfolio
    folder: /content/portfolio
    preview_path: 'portfolio/{{slug}}/'
    permalink_field: true
```

```toml TOML
[[collections]]
name = "portfolio"
label = "Portfolio"
folder = "/content/portfolio"
preview_path = "portfolio/{{slug}}/"
permalink_field = true
```

```json JSON
{
  "collections": [
    {
      "name": "portfolio",
      "label": "Portfolio",
      "folder": "/content/portfolio",
      "preview_path": "portfolio/{{slug}}/",
      "permalink_field": true
    }
  ]
}
```

```js JavaScript
{
  collections: [
    {
      name: "portfolio",
      label: "Portfolio",
      folder: "/content/portfolio",
      preview_path: "portfolio/{{slug}}/",
      permalink_field: true,
    },
  ],
}
```

Saving an entry titled “Hello World” then results in the following front matter:

```yaml YAML
---
permalink: /portfolio/hello-world/
title: Hello World
---
```

```toml TOML
+++
permalink = "/portfolio/hello-world/"
title = "Hello World"
+++
```

```json JSON
{
  "permalink": "/portfolio/hello-world/",
  "title": "Hello World"
}
```

#### Supported Frameworks

These frameworks set a page’s whole output path from a front matter property. Use the `permalink_field` value that matches yours:

| Framework | `permalink_field` value | Notes |
| --- | --- | --- |
| [Eleventy](https://www.11ty.dev/docs/permalinks/) | `true` | The path must end with a slash or a file extension. Otherwise, the build fails. |
| [Hexo](https://hexo.io/docs/front-matter) | `true` | The path must end with a slash or `.html`. |
| [Hugo](https://gohugo.io/content-management/urls/#url) | `url` | On a multilingual site, include the `{{locale}}` tag in `preview_path` where the language prefix belongs. |
| [Jekyll](https://jekyllrb.com/docs/permalinks/) | `true` |  |
| [Lume](https://lume.land/docs/creating-pages/urls/) | `url` | A path without a trailing slash or file extension creates a file without an extension. |
| [VuePress](https://vuepress.vuejs.org/reference/frontmatter.html) | `true` |  |
| [Zola](https://www.getzola.org/documentation/content/page/#front-matter) | `path` |  |

[Docusaurus](https://docusaurus.io/docs/create-doc) is different: its `slug` property is relative to the plugin’s route base path, such as `/docs`. Set `permalink_field` to `slug` only if `preview_path` leaves that base path out, which means the preview links won’t include it either.

Frameworks that define routes in code, such as Astro, Next.js and SvelteKit, have no such property, but you can read one in your own route code.

#### How the Property Is Updated

- The path is filled in each time an entry is saved, for both new and existing entries, because it can depend on the slug and on any field.
- An existing entry gets the property the next time it’s saved. The CMS doesn’t update entries in bulk when you enable the option.
- [Bulk editing](https://sveltiacms.app/docs/collections/entries/reordering#bulk-editing-entries), [relation updates](https://sveltiacms.app/docs/fields/relation#cascading-updates) and moving a folder of [nested entries](https://sveltiacms.app/docs/collections/entries/nested) also update the entries they rewrite. Renaming an asset and reordering entries don’t, so an entry whose path depends on an asset or its order is updated the next time it’s saved.
- The path always starts with a slash, whether or not `preview_path` does. The rest is kept as written, so a trailing slash has to come from `preview_path`.
- If the path can’t be filled in, such as when an entry’s date is empty, the property is removed so an outdated path can’t remain.

The CMS leaves the property alone in these cases:

- Its value isn’t a string, such as Eleventy’s `permalink: false`, which keeps a page from being built.
- The `preview_path` option isn’t defined.
- A field with the same name is defined in the `fields` option. The property is then left to the editor to manage.
- The entry is the collection’s [index file](https://sveltiacms.app/docs/collections/entries/listings#managing-hugo-s-special-index-file).

The option replaces any other string in the property, including a template you wrote by hand for your framework.

**Warning**

The path is stored exactly as filled in. Eleventy renders a `permalink` value as a template, so a template tag that an editor types in a field referenced by `preview_path` would run at build time. Prefer `{{slug}}`, which can’t contain curly braces, over free-text fields such as `{{fields.title}}`.

### Redirects

When an entry’s URL changes, typically because its slug is edited, existing links to it break. Sveltia CMS [updates the links in your other entries](https://sveltiacms.app/docs/fields/richtext#link-updates), but it can’t change those in your site’s templates, on other sites or in search results. To keep them working, it can also record the entry’s previous path in its data, so your framework can redirect visitors from the old URL to the new one.

This requires the [`preview_path` option](https://sveltiacms.app/docs/collections/entries/previews), because that option is what tells the CMS where an entry lives on your live site. Once it’s set, saving an entry whose path has changed adds the previous path to its `aliases` property:

- If the property doesn’t exist yet, it’s created as a list with a single item.
- If the property already exists as a list, the previous path is appended to it, so redirects accumulate as the path changes over time.

A redirect is recorded in these cases:

- The slug is edited in the [Slug panel](https://sveltiacms.app/docs/ui/content-editor/sidebar#slug-panel) of the Content Editor’s sidebar.
- A field that `preview_path` refers to is edited, such as `{{fields.category}}` or the entry’s date. This includes [bulk editing](https://sveltiacms.app/docs/collections/entries/reordering#bulk-editing-entries) and [relation updates](https://sveltiacms.app/docs/fields/relation#cascading-updates).
- A [nested entry](https://sveltiacms.app/docs/collections/entries/nested) is moved to another folder. The entries below it get a redirect too.

On a multilingual site, each locale has its own list and only gets a redirect if its own path changes.

For example, if the `preview_path` is `/blog/{{year}}/{{month}}/{{slug}}`, as in the [Preview Paths example](https://sveltiacms.app/docs/collections/entries/previews#preview-paths), renaming a June 2025 blog post from `my-first-post` to `hello-world` results in the following front matter:

```yaml
---
aliases:
  - /blog/2025/06/my-first-post
title: Hello World
created_at: 2025-06-15T09:00:00.000Z
---
```

The `aliases` property is supported out of the box by [Hugo](https://gohugo.io/content-management/urls/#aliases) and [Zola](https://www.getzola.org/documentation/content/page/#front-matter), which generate the redirects for you. Other frameworks may expect a different property name or require a plugin.

#### When No Redirect Is Recorded

The property isn’t updated in these cases:

- The entry has never been published. With [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial), the published path is recorded, not the paths a draft has had in the meantime.
- The previous path can’t be filled in, such as when a field that `preview_path` refers to was empty.
- The `preview_path` option has a random tag, such as `{{uuid}}`, which gives a different path each time.
- The entry is the collection’s [index file](https://sveltiacms.app/docs/collections/entries/listings#managing-hugo-s-special-index-file).

#### Customizing the Redirect Property

You can store the previous paths in a property other than `aliases` using the `aliases_field` option. For example, [Jekyll](https://jekyllrb.com/) sites using the [`jekyll-redirect-from`](https://github.com/jekyll/jekyll-redirect-from) plugin expect a `redirect_from` property:

```yaml YAML
collections:
  - name: posts
    label: Blog Posts
    folder: /content/posts
    preview_path: '/blog/{{year}}/{{month}}/{{slug}}'
    aliases_field: redirect_from
```

```toml TOML
[[collections]]
name = "posts"
label = "Blog Posts"
folder = "/content/posts"
preview_path = "/blog/{{year}}/{{month}}/{{slug}}"
aliases_field = "redirect_from"
```

```json JSON
{
  "collections": [
    {
      "name": "posts",
      "label": "Blog Posts",
      "folder": "/content/posts",
      "preview_path": "/blog/{{year}}/{{month}}/{{slug}}",
      "aliases_field": "redirect_from"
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
      preview_path: "/blog/{{year}}/{{month}}/{{slug}}",
      aliases_field: "redirect_from",
    },
  ],
}
```

#### Disabling Redirects

If your framework doesn’t support redirects defined in entry data, set the `aliases_field` option to `false`. The CMS will then leave the property untouched, and no redirects will be generated.

```yaml YAML
collections:
  - name: posts
    label: Blog Posts
    folder: /content/posts
    preview_path: '/blog/{{year}}/{{month}}/{{slug}}'
    aliases_field: false
```

```toml TOML
[[collections]]
name = "posts"
label = "Blog Posts"
folder = "/content/posts"
preview_path = "/blog/{{year}}/{{month}}/{{slug}}"
aliases_field = false
```

```json JSON
{
  "collections": [
    {
      "name": "posts",
      "label": "Blog Posts",
      "folder": "/content/posts",
      "preview_path": "/blog/{{year}}/{{month}}/{{slug}}",
      "aliases_field": false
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
      preview_path: "/blog/{{year}}/{{month}}/{{slug}}",
      aliases_field: false,
    },
  ],
}
```

The same applies if you define a field with the same name as the redirect property in the `fields` option. The CMS assumes that the redirects are to be managed in the Content Editor, so it won’t write to the property on its own. This is the way to go to curate the list by hand while still being able to see and edit it in the CMS.

Source: https://sveltiacms.app/docs/collections/entries/permalinks
