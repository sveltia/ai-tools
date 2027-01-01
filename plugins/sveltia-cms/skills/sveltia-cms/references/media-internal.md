# Internal Media Storage

Storing media files in the Git repository: `media_folder` and `public_folder` at each level, asset collections, asset metadata, tags and focal points, and pre-built asset thumbnails. For image optimization and other media features shared by all storage providers, see `media.md`.

Generated from the Sveltia CMS documentation. Do not edit by hand.

## Internal Media Storage

The internal media storage in Sveltia CMS uses the repository’s file system to store and manage media assets such as images and files. It provides a simple and effective way to handle media uploads directly within the CMS interface. Some additional features, such as image optimization and file size limits, are also available to enhance the media management experience. You can also keep [metadata](#asset-metadata) for each asset, such as the photo credit, alternative text and tags, and provide [pre-built thumbnails](#asset-thumbnails) so that large libraries load faster.

**Considerations**

The internal storage (Git repository) may not be suitable for a large number of media files or very large files, because they can cause performance issues with Git operations. This is particularly true for the [GitHub backend](https://sveltiacms.app/docs/backends/github), which does not support Git LFS (Large File Storage) at this time. In such cases, consider using [cloud storage](https://sveltiacms.app/docs/media/cloud).

### Requirements

No special requirements are needed to use the internal media storage, as it works with any backend supported by Sveltia CMS.

### Configuring Folder Paths

You can configure the folder paths for storing and accessing media files in the internal media storage at four levels: top-level, collection-level, file-level and field-level. The settings at each level override the ones at the previous level.

#### Top-Level Configuration

Define the internal media storage settings in your `config.yml` file using the `media_folder` and `public_folder` options at the root level.

```yaml YAML
media_folder: /public/uploads
public_folder: /uploads
```

```toml TOML
media_folder = "/public/uploads"
public_folder = "/uploads"
```

```json JSON
{
  "media_folder": "/public/uploads",
  "public_folder": "/uploads"
}
```

```js JavaScript
{
  media_folder: "/public/uploads",
  public_folder: "/uploads",
}
```

##### Media Folder

The `media_folder` option specifies the folder in the repository where media files will be stored. Check your framework’s static assets handling to choose an appropriate folder.

**Common static folder names**

Here’s a quick reference for various frameworks:

| Framework / SSG | Static Folder Name |
| --- | --- |
| Eleventy, Jekyll, Lume | `/` (root) |
| Pelican, Quartz | `/content` |
| Docsify, MkDocs | `/docs` |
| Rspress, VitePress | `/docs/public`¹ |
| Nikola | `/files` |
| Angular, Astro, Fumadocs, HonoX, Next.js, Nextra, Nuxt, Qwik, React Router (Remix), SolidStart, TanStack Start, UmiJS, Vite | `/public` |
| Hexo, Middleman | `/source` |
| Bridgetown, mdBook | `/src` |
| Analog | `/src/public` |
| Docusaurus, Fresh, Gatsby, Gridsome, Hugo, Nuxt 2, SvelteKit, Zola | `/static` |
| VuePress | `/docs/.vuepress/public`¹ |

¹ The `public` folder is placed under the source folder, which is often named `docs`. If your site’s Markdown files are in the root folder, use `/public` (VitePress) or `/.vuepress/public` (VuePress) instead.

Some frameworks process HTML or YAML files in these folders instead of copying them as is, so the admin folder needs extra configuration:

- **Eleventy**: Add `eleventyConfig.addPassthroughCopy('admin')` to the configuration file. Otherwise, `index.html` is rendered as a template and `config.yml` is not copied at all.
- **Hexo**: Add `skip_render: admin/**` to `_config.yml` so the theme layout is not applied to the admin page.
- **Lume**: Add `site.copy('admin')` to `_config.ts`.
- **Middleman**: Add `page '/admin/*', layout: false` to `config.rb` so the site layout is not applied to the admin page.
- **Pelican**: Add `'admin'` to `STATIC_PATHS`, and to `ARTICLE_EXCLUDES` and `PAGE_EXCLUDES`, so the admin page is copied instead of being read as an article.
- **Sphinx**: Put the admin folder in a folder listed in the `html_extra_path` option, such as `_extra`, so it’s copied to the root of the output folder.

If you’re unsure about your framework’s static files folder, please refer to its official documentation.

A few notes about this option:

- It must be an absolute path relative to the root of the repository.
- Although the leading slash can be omitted, it is recommended to include it for clarity.
- To use the repository’s root folder, set this option to a slash (`/`), a period (`.`) or an empty string (`''`).

##### Public Folder

The `public_folder` option defines the public URL path that corresponds to the `media_folder`. The leading slash is added automatically if omitted, but it is recommended to include it for clarity. If `public_folder` is not specified, it will default to the value of `media_folder` with a leading slash.

With the above configuration, if a media file is stored in `/public/uploads/image.jpg` and your site is hosted at `https://example.com`, the public URL to access the image would be `https://example.com/uploads/image.jpg`.

**Breaking change from Netlify/Decap CMS**

Sveltia CMS does not support absolute URLs in the `public_folder` option. Use relative paths starting with a slash (`/`) instead.

##### Disabling Internal Media Storage

If you only want to use an [external media storage provider](https://sveltiacms.app/docs/media/cloud) and do not need the internal media storage, you can omit the `media_folder` option to disable it. Otherwise, this option is required.

Note that some of the [stock photo providers](https://sveltiacms.app/docs/integrations/stock-photos) may still require a `media_folder` to function properly. They don’t allow direct linking to their CDN URLs, so the images have to be copied to the local repository instead. Stock videos can be linked with the [`video_output: url`](https://sveltiacms.app/docs/integrations/stock-photos#video-output) option.

You can also [disable the internal media storage for specific fields](https://sveltiacms.app/docs/media/internal/folders#disabling-internal-media-storage-for-a-field).

Options that set the folder for a collection, a file or a field are described on the [Folder Paths](https://sveltiacms.app/docs/media/internal/folders) page.

### Additional Features

You can organize shared files, keep information about each asset, speed up large libraries and process files as they’re uploaded.

#### Asset Collections

Besides the global media folder and the folders of each content collection, you can define separate media folders that are available across the site, such as one for logos and one for documents. See [Asset Collections](https://sveltiacms.app/docs/media/internal/collections) for how to set them up.

#### Asset Metadata

Sveltia CMS can keep information about each asset in the repository, such as the photographer’s credit, alternative text, a description, the license, tags and properties of your own. See [Asset Metadata](https://sveltiacms.app/docs/media/internal/metadata) for how to turn it on and use it.

#### Asset Thumbnails

By default, the CMS makes thumbnails in the browser from the full-size files, which can be slow in a library with many photos. See [Asset Thumbnails](https://sveltiacms.app/docs/media/internal/thumbnails) for how to provide pre-built ones from your site.

#### Upload Options

For backward compatibility, the [additional media storage features](https://sveltiacms.app/docs/media/features) can be configured specifically for the internal media storage. This configuration goes in the `media_libraries` option, under the `default` → `config` key. This key applies only to the internal media storage provider, unlike the `all` key, which also applies to files uploaded to external storage providers. Options set here override the same options under the `all` key at the same level.

```yaml YAML
media_libraries:
  default:
    config:
      transformations:
        raster_image: # original format
          format: webp # new format, only `webp` is supported
          quality: 85 # default: 85
          width: 2048 # default: original size
          height: 2048 # default: original size
        svg:
          optimize: true
```

```toml TOML
[media_libraries.default]
[media_libraries.default.config]
[media_libraries.default.config.transformations]
[media_libraries.default.config.transformations.raster_image]
format = "webp"
quality = 85
width = 2048
height = 2048

[media_libraries.default.config.transformations.svg]
optimize = true
```

```json JSON
{
  "media_libraries": {
    "default": {
      "config": {
        "transformations": {
          "raster_image": {
            "format": "webp",
            "quality": 85,
            "width": 2048,
            "height": 2048
          },
          "svg": {
            "optimize": true
          }
        }
      }
    }
  }
}
```

```js JavaScript
{
  media_libraries: {
    default: {
      config: {
        transformations: {
          raster_image: {
            format: "webp",
            quality: 85,
            width: 2048,
            height: 2048,
          },
          svg: {
            optimize: true,
          },
        },
      },
    },
  },
}
```

```yaml YAML
media_libraries:
  default:
    config:
      max_file_size: 1024000
```

```toml TOML
[media_libraries.default]
[media_libraries.default.config]
max_file_size = 1024000
```

```json JSON
{
  "media_libraries": {
    "default": {
      "config": {
        "max_file_size": 1024000
      }
    }
  }
}
```

```js JavaScript
{
  media_libraries: {
    default: {
      config: {
        max_file_size: 1024000,
      },
    },
  },
}
```

```yaml YAML
media_libraries:
  default:
    config:
      slugify_filename: true
```

```toml TOML
[media_libraries.default]
[media_libraries.default.config]
slugify_filename = true
```

```json JSON
{
  "media_libraries": {
    "default": {
      "config": {
        "slugify_filename": true
      }
    }
  }
}
```

```js JavaScript
{
  media_libraries: {
    default: {
      config: {
        slugify_filename: true,
      },
    },
  },
}
```

### Accessing the Storage

There are two main ways to use the internal media storage in Sveltia CMS:

#### File and Image Fields

When editing content entries, users can use [File](https://sveltiacms.app/docs/fields/file) and [Image](https://sveltiacms.app/docs/fields/image) fields to upload and select media assets directly within the entry editor. Clicking the Browse button opens the media picker. There, users can select existing assets or upload new ones. They can also browse the [subfolders](https://sveltiacms.app/docs/ui/asset-library/folders#subfolders) of the media folder and create new ones as needed. These fields also support drag-and-drop functionality for easy uploads.

#### Standalone Asset Library

The Asset Library is accessible from the main navigation menu in the CMS interface. Here, users can view, upload and manage all media assets in one place. Assets can be viewed in a grid or list format. Users can browse and organize them in [subfolders](https://sveltiacms.app/docs/ui/asset-library/folders#subfolders), search for specific files, and view asset details such as file size, dimensions and a list of entries using the asset.

Source: https://sveltiacms.app/docs/media/internal

---

## Asset Collections

In addition to the [global media folder](https://sveltiacms.app/docs/media/internal#top-level-configuration) and [collection-specific media folders](https://sveltiacms.app/docs/media/internal/folders#collection-level-configuration), Sveltia CMS supports defining separate asset collections that can be used across multiple [content collections](https://sveltiacms.app/docs/collections). This allows you to organize your media assets in a more structured way and reuse them in different contexts.

To define an asset collection, add a new entry to the `asset_collections` array in your `config.yml` file. Each asset collection has the following properties:

| Property | Default | Description |
| --- | --- | --- |
| `name` | Required | Unique identifier for the asset collection. It must be unique across all collections. |
| `label` | The value of `name` | Human-readable name for the asset collection, displayed in the media picker. |
| `icon` | — | An icon for the asset collection, as a [Material Symbols](https://fontsource.org/fonts/material-symbols-outlined/glyphs) icon name. |
| `media_folder` | Required | The folder in the repository where media files for this collection will be stored. It must be an absolute path relative to the root of the repository. A leading slash can be omitted, but it is recommended to include it for clarity. |
| `public_folder` | The value of `media_folder` | The public URL path that corresponds to the `media_folder`. |
| `readonly` | `false` | When `true`, the asset collection is read-only, so assets can’t be uploaded to, changed in or deleted from it. See [Making Content Read-Only](https://sveltiacms.app/docs/collections/entries/operations#making-content-read-only). |

Configure your asset collections like this:

```yaml YAML
asset_collections:
  - name: images
    label: Images
    icon: image
    media_folder: /public/uploads/images
    public_folder: /uploads/images
  - name: logos
    label: Logos
    icon: brand_family
    media_folder: /public/uploads/logos
    public_folder: /uploads/logos
  - name: documents
    label: Documents
    icon: description
    media_folder: /public/uploads/documents
    public_folder: /uploads/documents
```

```toml TOML
[[asset_collections]]
name = "images"
label = "Images"
icon = "image"
media_folder = "/public/uploads/images"
public_folder = "/uploads/images"

[[asset_collections]]
name = "logos"
label = "Logos"
icon = "brand_family"
media_folder = "/public/uploads/logos"
public_folder = "/uploads/logos"

[[asset_collections]]
name = "documents"
label = "Documents"
icon = "description"
media_folder = "/public/uploads/documents"
public_folder = "/uploads/documents"
```

```json JSON
{
  "asset_collections": [
    {
      "name": "images",
      "label": "Images",
      "icon": "image",
      "media_folder": "/public/uploads/images",
      "public_folder": "/uploads/images"
    },
    {
      "name": "logos",
      "label": "Logos",
      "icon": "brand_family",
      "media_folder": "/public/uploads/logos",
      "public_folder": "/uploads/logos"
    },
    {
      "name": "documents",
      "label": "Documents",
      "icon": "description",
      "media_folder": "/public/uploads/documents",
      "public_folder": "/uploads/documents"
    }
  ]
}
```

```js JavaScript
{
  asset_collections: [
    {
      name: "images",
      label: "Images",
      icon: "image",
      media_folder: "/public/uploads/images",
      public_folder: "/uploads/images",
    },
    {
      name: "logos",
      label: "Logos",
      icon: "brand_family",
      media_folder: "/public/uploads/logos",
      public_folder: "/uploads/logos",
    },
    {
      name: "documents",
      label: "Documents",
      icon: "description",
      media_folder: "/public/uploads/documents",
      public_folder: "/uploads/documents",
    },
  ],
}
```

Source: https://sveltiacms.app/docs/media/internal/collections

---

## Folder Paths

Beyond the [top-level media and public folders](https://sveltiacms.app/docs/media/internal#top-level-configuration), you can set folder paths for a collection, a file or a field. Each level overrides the previous one.

### Collection-Level Configuration

You can override the internal media storage settings for each collection by specifying the `media_folder` and `public_folder` options in the collection configuration.

```yaml YAML
collections:
  - name: products
    label: Products
    folder: content/products
    media_folder: /public/uploads/products
    public_folder: /uploads/products
```

```toml TOML
[[collections]]
name = "products"
label = "Products"
folder = "content/products"
media_folder = "/public/uploads/products"
public_folder = "/uploads/products"
```

```json JSON
{
  "collections": [
    {
      "name": "products",
      "label": "Products",
      "folder": "content/products",
      "media_folder": "/public/uploads/products",
      "public_folder": "/uploads/products"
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
      folder: "content/products",
      media_folder: "/public/uploads/products",
      public_folder: "/uploads/products",
    },
  ],
}
```

If `public_folder` is not specified, it will default to the value of the collection-level `media_folder`.

**Absolute vs. Relative Paths**

The collection-level and field-level `media_folder` option must start with a slash (`/`) to indicate an absolute path from the root of the repository, while a leading slash can be omitted in the top-level `media_folder` option.

If you use a relative path, Sveltia CMS treats it as relative to the collection `folder` (and `path`, if defined).

A [file collection](https://sveltiacms.app/docs/collections/files) has no folder of its own. There, the path is relative to the folder of each file that doesn’t have a `media_folder` option of its own. For example, with `media_folder: images`, the media for `content/pages/about.md` goes to `content/pages/images`. See the [Using entry-relative folders](#using-entry-relative-folders) section below for details.

A collection’s `folder` can be the root of the repository, as with `folder: .`. In that case, only the files in the relative media folder, such as `images` and the folders below it, are listed as the collection’s assets. This way, the rest of the repository isn’t mistaken for media.

For such a collection, a relative media folder that can’t be told apart from the other files in the repository lists no assets. This includes the root itself (`media_folder: ''`) and a folder starting with a placeholder like `{{slug}}`.

We recommend using absolute paths for better clarity and to avoid confusion, unless you specifically want to organize media files within the content folders.

**Note for Netlify/Decap CMS users**

The absolute path setup is not documented in the official Netlify/Decap CMS documentation, but it has been supported at least since 2020. Sveltia CMS continues to support this behavior for compatibility and better usability.

#### Using Placeholders

The following placeholder variables can be used in the `media_folder` and `public_folder` options, in addition to [slug template tags](https://sveltiacms.app/docs/collections/entries/slugs#slug-template-tags):

| Tag | Description |
| --- | --- |
| `{{dirname}}` | The name of the directory containing the entry file, relative to the collection `folder`. It never includes the locale folder of an [i18n structure](https://sveltiacms.app/docs/i18n/structures) with a folder per locale, so it’s the same in every locale. |
| `{{filename}}` | The entry filename without the extension. (Not the media filename.) |
| `{{extension}}` | The entry file extension. (Not the media file extension.) |
| `{{media_folder}}` | Refers to the top-level `media_folder` setting. |
| `{{public_folder}}` | Refers to the top-level `public_folder` setting. |

The following example is the same as the previous one, but using placeholders:

```yaml YAML
collections:
  - name: products
    label: Products
    folder: content/products
    media_folder: '{{media_folder}}/products'
    public_folder: '{{public_folder}}/products'
```

```toml TOML
[[collections]]
name = "products"
label = "Products"
folder = "content/products"
media_folder = "{{media_folder}}/products"
public_folder = "{{public_folder}}/products"
```

```json JSON
{
  "collections": [
    {
      "name": "products",
      "label": "Products",
      "folder": "content/products",
      "media_folder": "{{media_folder}}/products",
      "public_folder": "{{public_folder}}/products"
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
      folder: "content/products",
      media_folder: "{{media_folder}}/products",
      public_folder: "{{public_folder}}/products",
    },
  ],
}
```

#### Using Entry-Relative Folders

Some frameworks and static site generators support organizing content and media files together in the same folder. One example is [Hugo’s page bundles](https://gohugo.io/content-management/page-bundles/), where each content entry can have its own folder containing the content file and associated media files.

Assets stored in entry-relative folders are only accessible by the associated entry and not available for other entries. Therefore, Sveltia CMS automatically deletes these assets when the associated entry is deleted. When you’re [working with a local repository](https://sveltiacms.app/docs/workflows/local), the empty enclosing folder is also deleted.

This only applies when the entry has a folder of its own, for example with a `path` option like `{{slug}}/index` or `{{year}}/{{month}}/{{slug}}`. When entries are files sharing one folder, the media files in that folder can belong to any of them, so they are left alone when an entry is deleted.

In a collection with [nested entries](https://sveltiacms.app/docs/collections/entries/nested#nesting-page-bundles), the folders below an entry hold entries of their own, so the media in them is left alone: deleting a page never touches the media of the pages beneath it.

Because these assets belong to the entry, they follow it: renaming an entry, or filing it under a different parent in a collection with [nested entries](https://sveltiacms.app/docs/collections/entries/nested#nesting-page-bundles), moves the whole folder in the same commit.

To configure Sveltia CMS to use entry-relative paths for media files, set the `media_folder` and `public_folder` options to empty strings (`''`) in your collection configuration. This tells Sveltia CMS to store media files in each entry’s own folder.

This only makes each entry’s media its own if the entry has a folder of its own to keep it in. Two options give it one:

- the [`path`](https://sveltiacms.app/docs/collections/entries/file-paths#using-subfolders) option, as in the example below
- the `subfolders` mode of a collection with [nested entries](https://sveltiacms.app/docs/collections/entries/nested#nesting-page-bundles)

Without either, entries are files sharing one folder. A relative `media_folder` then resolves to the collection folder, and the media is shared as well.

Where the entry’s folder is depends on how the `path` option ends:

- **A fixed filename**, as in `{{slug}}/index`, gives the entry file a folder of its own. The media is stored in that folder, beside the file, e.g. `content/posts/my-post/cover.png` for `content/posts/my-post/index.md`.
- **A template tag**, as in `{{year}}/{{month}}/{{slug}}`, puts the entry file in subfolders it shares with other entries. The media is stored in a folder named after the entry file, next to it, e.g. `content/posts/2025/06/my-post/cover.png` for `content/posts/2025/06/my-post.md`. An existing file next to the entry file, e.g. one saved by an earlier version, is still found.

**Tip**

When a collection has the `path` option but no `media_folder` option of its own, its `media_folder` defaults to an empty string, and `public_folder` follows it. The entry-relative setup below is therefore implied. This applies when the [global `media_folder`](https://sveltiacms.app/docs/media/internal#media-folder) option is defined. Set the collection-level `media_folder` explicitly to store the media elsewhere.

```yaml YAML
collections:
  - name: posts
    label: Blog Posts
    folder: /content/posts
    path: '{{slug}}/index'
    media_folder: ''
    public_folder: ''
    fields:
      - { name: title, label: Title }
      - { name: cover, label: Cover Image, widget: image }
      - { name: body, label: Body, widget: richtext }
```

```toml TOML
[[collections]]
name = "posts"
label = "Blog Posts"
folder = "/content/posts"
path = "{{slug}}/index"
media_folder = ""
public_folder = ""

[[collections.fields]]
name = "title"
label = "Title"

[[collections.fields]]
name = "cover"
label = "Cover Image"
widget = "image"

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
      "path": "{{slug}}/index",
      "media_folder": "",
      "public_folder": "",
      "fields": [
        { "name": "title", "label": "Title" },
        { "name": "cover", "label": "Cover Image", "widget": "image" },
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
      path: "{{slug}}/index",
      media_folder: "",
      public_folder: "",
      fields: [
        { name: "title", label: "Title" },
        { name: "cover", label: "Cover Image", widget: "image" },
        { name: "body", label: "Body", widget: "richtext" },
      ],
    },
  ],
}
```

This configuration allows you to structure your content and media files like this:

```
.
└─ content/
   └─ posts/
      └─ my-first-post/
         ├─ index.md
         └─ image1.jpg
```

And the `cover` image field in the `index.md` file will omit the folder path when referencing the image:

```yaml
---
title: My First Post
cover: image1.jpg
---
Content goes here...
```

##### Multilingual Entries

With [i18n](https://sveltiacms.app/docs/i18n) enabled, an entry-relative file that every locale uses is stored once, not once per locale.

The `multiple_files` and `single_file` structures keep every locale’s content in the folder holding the entry, so the media already sits beside all of them. This is how [Hugo’s page bundles](https://gohugo.io/content-management/page-bundles/) are usually organized:

```yaml
content/posts/my-first-post/index.en.md   # cover: image1.jpg
content/posts/my-first-post/index.de.md   # cover: image1.jpg
content/posts/my-first-post/image1.jpg
```

The `multiple_folders` and `multiple_root_folders` structures give each locale a folder of its own. Where a file is saved then depends on the field’s [`i18n` option](https://sveltiacms.app/docs/i18n/fields):

- A file in a field with `i18n: duplicate` or `i18n: sync`, which holds the same value in every locale, is saved once, in the default locale’s folder. Every locale’s entry refers to it by the same relative path, so the media is never duplicated.
- A file uploaded to a translatable field, with `i18n: true`, is saved in the folder of the locale it’s uploaded in, as each locale can have a file of its own.

For example, with a `cover` field set to `i18n: duplicate`:

```yaml
content/posts/en/my-first-post/index.md   # cover: image1.jpg
content/posts/de/my-first-post/index.md   # cover: image1.jpg
content/posts/en/my-first-post/image1.jpg
```

Sveltia CMS looks for the file in the locale’s own folder first, then in the default locale’s, so the image appears in the Content Editor whichever locale the user is editing.

Your framework may not do the same. Taken literally from the German entry’s own folder, `image1.jpg` points at a file that isn’t there. Hugo resolves it for page bundles, where [a bundle inherits the resources of its translated pages](https://gohugo.io/content-management/multilingual/), as long as the two are linked as translations. If your framework has no such mechanism, prefer the `multiple_files` structure, which keeps the media next to every locale’s file.

##### Media Subfolders

If you want to organize media files in a subfolder within each entry folder, you can specify the subfolder name in the `media_folder` and `public_folder` options.

```yaml YAML
collections:
  - name: posts
    label: Blog Posts
    folder: /content/posts
    path: '{{slug}}/index'
    media_folder: 'images'
    public_folder: 'images'
```

```toml TOML
[[collections]]
name = "posts"
label = "Blog Posts"
folder = "/content/posts"
path = "{{slug}}/index"
media_folder = "images"
public_folder = "images"
```

```json JSON
{
  "collections": [
    {
      "name": "posts",
      "label": "Blog Posts",
      "folder": "/content/posts",
      "path": "{{slug}}/index",
      "media_folder": "images",
      "public_folder": "images"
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
      media_folder: "images",
      public_folder: "images",
    },
  ],
}
```

Then the folder structure would look like this:

```
.
└─ content/
   └─ posts/
      └─ my-first-post/
         ├─ index.md
         └─ images/
            └─ image1.jpg
```

And the `cover` image field in the `index.md` file would reference the image like this:

```yaml
---
title: My First Post
cover: images/image1.jpg
---
Content goes here...
```

### File-Level Configuration

Each file in a [file collection](https://sveltiacms.app/docs/collections/files) can also have its own media folder settings by specifying the `media_folder` and `public_folder` options in the file configuration, which override both the top-level and collection-level settings.

```yaml YAML
collections:
  - name: pages
    label: Pages
    files:
      - name: about
        label: About Page
        file: content/pages/about.md
        media_folder: /public/uploads/about
        public_folder: /uploads/about
```

```toml TOML
[[collections]]
name = "pages"
label = "Pages"

[[collections.files]]
name = "about"
label = "About Page"
file = "content/pages/about.md"
media_folder = "/public/uploads/about"
public_folder = "/uploads/about"
```

```json JSON
{
  "collections": [
    {
      "name": "pages",
      "label": "Pages",
      "files": [
        {
          "name": "about",
          "label": "About Page",
          "file": "content/pages/about.md",
          "media_folder": "/public/uploads/about",
          "public_folder": "/uploads/about"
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
      name: "pages",
      label: "Pages",
      files: [
        {
          name: "about",
          label: "About Page",
          file: "content/pages/about.md",
          media_folder: "/public/uploads/about",
          public_folder: "/uploads/about",
        },
      ],
    },
  ],
}
```

The same [placeholder variables](#using-placeholders) mentioned above can be used in file-level `media_folder` and `public_folder` options.

A file without a `media_folder` option of its own inherits the collection’s. A relative collection-level `media_folder` is then resolved against that file’s own folder, along with the collection’s `public_folder`. Each such file appears as its own folder in the Asset Library.

### Field-Level Configuration

You can also configure media storage settings for individual File or Image fields within a collection. This allows you to specify different media folders for different fields, overriding both the top-level and collection-level settings.

```yaml YAML
fields:
  - name: thumbnail
    label: Thumbnail Image
    widget: image
    media_folder: /public/uploads/thumbnails
    public_folder: /uploads/thumbnails
```

```toml TOML
[[fields]]
name = "thumbnail"
label = "Thumbnail Image"
widget = "image"
media_folder = "/public/uploads/thumbnails"
public_folder = "/uploads/thumbnails"
```

```json JSON
{
  "fields": [
    {
      "name": "thumbnail",
      "label": "Thumbnail Image",
      "widget": "image",
      "media_folder": "/public/uploads/thumbnails",
      "public_folder": "/uploads/thumbnails"
    }
  ]
}
```

```js JavaScript
{
  fields: [
    {
      name: "thumbnail",
      label: "Thumbnail Image",
      widget: "image",
      media_folder: "/public/uploads/thumbnails",
      public_folder: "/uploads/thumbnails",
    },
  ],
}
```

The same [placeholder variables](#using-placeholders) mentioned above can be used in field-level `media_folder` and `public_folder` options.

Field-level `media_folder` and `public_folder` options can also be set to empty strings (`''`) or subfolder names to use entry-relative paths, just like in the collection-level configuration.

#### Disabling Internal Media Storage for a Field

If you have enabled an [external media storage provider](https://sveltiacms.app/docs/media/cloud), you can disable the internal media storage for a specific field. Add the `media_libraries` option to the field configuration, with the `default` library set to `false`. This will prevent the media picker from showing the internal media library and only allow selecting from the external provider.

```yaml YAML
fields:
  - name: cover
    label: Cover Image
    widget: image
    media_libraries:
      default: false
```

```toml TOML
[[fields]]
name = "cover"
label = "Cover Image"
widget = "image"
[fields.media_libraries]
default = false
```

```json JSON
{
  "fields": [
    {
      "name": "cover",
      "label": "Cover Image",
      "widget": "image",
      "media_libraries": {
        "default": false
      }
    }
  ]
}
```

```js JavaScript
{
  fields: [
    {
      name: "cover",
      label: "Cover Image",
      widget: "image",
      media_libraries: {
        default: false,
      },
    },
  ],
}
```

#### Limiting the Folders Offered by a Field

By default, the media picker of a File or Image field offers every repository folder that applies to the field: Field Assets, Entry Assets, File Assets, Collection Assets, Global Assets and the [asset collections](https://sveltiacms.app/docs/media/internal/collections). To offer only some of them, list them in the `folders` option, under the `media_libraries` → `default` → `config` key. This keeps users from picking a file that’s not valid for the field.

For example, an Astro site can keep images under `src/` so components can import them, and downloadable files under `public/` so they’re copied to the build output as is. The following field offers only its own folder, so the images in the global media folder can’t be picked for a download link:

```yaml YAML
fields:
  - name: download
    label: Download
    widget: file
    media_folder: /public/files
    public_folder: /files
    media_libraries:
      default:
        config:
          folders: [field]
```

```toml TOML
[[fields]]
name = "download"
label = "Download"
widget = "file"
media_folder = "/public/files"
public_folder = "/files"
[fields.media_libraries.default.config]
folders = ["field"]
```

```json JSON
{
  "fields": [
    {
      "name": "download",
      "label": "Download",
      "widget": "file",
      "media_folder": "/public/files",
      "public_folder": "/files",
      "media_libraries": {
        "default": {
          "config": {
            "folders": ["field"]
          }
        }
      }
    }
  ]
}
```

```js JavaScript
{
  fields: [
    {
      name: "download",
      label: "Download",
      widget: "file",
      media_folder: "/public/files",
      public_folder: "/files",
      media_libraries: {
        default: {
          config: {
            folders: ["field"],
          },
        },
      },
    },
  ],
}
```

The list can contain the following folder names:

- `field`: Field Assets, the folder set with the field’s own `media_folder` option.
- `entry`: Entry Assets, the [entry-relative folder](#using-entry-relative-folders) or the folder with [placeholders](#using-placeholders) holding the entry’s assets.
- `file`: File Assets, the folder set with the `media_folder` option of a [file](#file-level-configuration) in a file collection.
- `collection`: Collection Assets, the folder set with the collection’s `media_folder` option.
- `global`: Global Assets, the [global media folder](https://sveltiacms.app/docs/media/internal#top-level-configuration).
- `assets:` followed by the name of an [asset collection](https://sveltiacms.app/docs/media/internal/collections), such as `assets:logos`.

A few notes about this option:

- A listed folder that doesn’t apply to the field isn’t offered. For example, `field` offers nothing unless the field has its own `media_folder` option. An unknown folder name is reported as a configuration warning.
- The folders are shown in the usual order, whatever their order in the list. New files, including those dropped or pasted onto the field, go to the first folder offered.
- A folder with placeholders, such as `{{media_folder}}/{{year}}`, is the exception. Its files are usually browsed under Global Assets, but new files still go to it as long as `entry` is listed and the field offers no Field Assets. When Global Assets is left out, the folder is offered as Entry Assets instead. For a new entry, it stays empty until the entry is saved, because the placeholders can’t be filled in before then.
- The option can also be set at the top level, in the global `media_libraries` option, to apply to every field. A field-level list replaces the top-level one rather than adding to it.
- To hide every repository folder, [disable the internal media storage](#disabling-internal-media-storage-for-a-field) for the field instead of giving an empty list.

Source: https://sveltiacms.app/docs/media/internal/folders

---

## Asset Metadata

Sveltia CMS can keep information about each asset stored in the repository, such as the photographer’s credit, alternative text, a description, the license, tags and properties of your own. The metadata lives in the repository along with the asset, so every user sees the same information. It’s also used to find assets and to fill in fields when an asset is picked again.

To save metadata, set the `metadata` option to `true` in `media_libraries.default.config`:

```yaml YAML
media_libraries:
  default:
    config:
      metadata: true
```

```toml TOML
[media_libraries.default.config]
metadata = true
```

```json JSON
{
  "media_libraries": {
    "default": {
      "config": {
        "metadata": true
      }
    }
  }
}
```

```js JavaScript
{
  media_libraries: {
    default: {
      config: {
        metadata: true,
      },
    },
  },
}
```

Once enabled:

- The credit, source page and license of a [stock photo](https://sveltiacms.app/docs/integrations/stock-photos) are saved when it’s inserted from the Content Editor.
- An **Edit Metadata** button appears at the bottom of the Info pane of the [Asset Library](https://sveltiacms.app/docs/ui/asset-library), and on each image or file in a [File](https://sveltiacms.app/docs/fields/file) or [Image](https://sveltiacms.app/docs/fields/image) field of the Content Editor. It opens a dialog to edit an asset’s metadata.

The option is off by default, as it writes extra files to your repository. Metadata already in the repository is shown either way. It also moves or is deleted along with its asset, even with the option off, so no metadata is left behind that no longer matches an asset.

### Metadata Files

The metadata of each asset is stored in a JSON file of its own in the `.sveltia/media` folder at the root of the repository. The folder mirrors the asset’s path, so the metadata of `static/images/photo.jpg` is saved as `.sveltia/media/static/images/photo.jpg.json`. Keeping the files outside the media folder means your framework doesn’t publish them, and they’re never taken for entries or assets.

A metadata file looks like this:

```json .sveltia/media/static/images/photo.jpg.json
{
  "credit": "<a href=\"https://www.pexels.com/photo/123456/\">Photo by Jane Doe on Pexels</a>",
  "source": {
    "service": "pexels",
    "id": "123456",
    "url": "https://www.pexels.com/photo/123456/"
  },
  "license": {
    "name": "Pexels License",
    "url": "https://www.pexels.com/license/"
  },
  "alt": {
    "en": "A red barn in a snowy field",
    "ja": "雪原に建つ赤い納屋"
  },
  "description": {
    "en": "The barn of the Smith family farm, built in 1902."
  },
  "tags": ["farm", "winter"],
  "focus": {
    "x": 30,
    "y": 70
  },
  "fields": {
    "location": "Hokkaido",
    "year": 2024
  }
}
```

Every property is optional:

| Property | Description |
| --- | --- |
| `credit` | The attribution as HTML, containing only text and links. |
| `source` | The stock photo service the asset comes from, with the photo’s ID and page URL. |
| `license` | The name of the license the asset can be used under, with an optional link to its text. |
| `alt` | The alternative text of an image, keyed by locale. On a site without [i18n](https://sveltiacms.app/docs/i18n), the key is `_default`. |
| `description` | A longer description, e.g. to explain what a chart shows, keyed by locale like `alt`. |
| `tags` | The asset’s [tags](#asset-tags). |
| `focus` | The [focal point](#image-focal-point) of an image, as percentages from its top left corner. |
| `fields` | The values of the [custom properties](#custom-asset-properties). |

Your framework or a build script can read these files too, e.g. to show the credit under a photo on your site. The files can also be edited by hand. Properties Sveltia CMS doesn’t know about are kept when the metadata is edited in the CMS, and so is the text in a locale the site no longer has.

The metadata file follows its asset:

- When an asset is renamed or moved to another repository folder, the metadata file is moved in the same commit.
- When an asset is deleted, or moved to a cloud storage service, the metadata file is deleted.
- When an asset is replaced with a new file, the metadata is kept, as the new file is often the same photo cropped or optimized. The confirmation dialog has a checkbox to clear the metadata instead.
- When an entry with an [entry-relative media folder](https://sveltiacms.app/docs/media/internal/folders#using-entry-relative-folders) of its own is duplicated, its images are copied for the new entry along with their metadata, so a copied stock photo keeps its credit. The same goes for an image copied along with a list item pasted into another entry.

### Editing Metadata

The metadata can be edited in the Asset Library or in the Content Editor. Either way, the **Edit Metadata** dialog offers these inputs:

- **Alternative Text** and **Description**: One text box for each of the site’s locales, labeled with the language name.
- **Tags**: The asset’s tags, as described in [Asset Tags](#asset-tags).
- **Focal Point**: For an image, the part to keep in view when it’s cropped, as described in [Image Focal Point](#image-focal-point).
- **Credit**: The attribution as HTML. Only text and links are kept.
- **License Name** and **License URL**: The URL must be a web page, starting with `https://` or `http://`, and needs a license name.
- One input for each [custom property](#custom-asset-properties), if any are defined.

#### Generating Metadata with AI

For an image, the dialog has a Generate button with a sparkle icon next to the Alternative Text, Description, Tags and Focal Point labels. Click it to have an AI model fill in the item:

- The text is written for all the locales at once.
- Up to five tags are added to the ones the asset has. Tags already used for other assets are preferred. If your tags come from a [collection](#asset-tags), only those are used.

To do it all in one go, click **Generate All with AI** at the bottom of the dialog. It only fills in what’s empty: the text in the locales without any, the tags if the asset has none, and the focal point if it’s at the center. The button is disabled when nothing is missing.

Nothing is sent to the AI service until you click a button. You need an API key for the service, unless an admin has shared one. See [Image Description](https://sveltiacms.app/docs/integrations/ai/images#image-description) for details.

#### In the Asset Library

Select an asset in the Asset Library to see its metadata in the Info pane, then click **Edit Metadata** to change it. The changes are committed straight to the branch when you click **Save**, like any other change to an asset. The commit message uses the [`updateMedia` template](https://sveltiacms.app/docs/backends/commit-messages#commit-message-templates), which is `Update "{{path}}"` by default, with the asset’s path.

Metadata can’t be edited here by an [Open Authoring](https://sveltiacms.app/docs/workflows/open) contributor, by a user who can’t push to the branch, or for an asset in a [read-only folder](https://sveltiacms.app/docs/ui/asset-library/folders#read-only-folders).

#### In the Content Editor

Each image or file in a File or Image field has an **Edit Metadata** button before **Replace** and **Remove**. In the dialog, click **Done** to keep the changes with the entry. They’re saved along with the entry, in the same commit. Until then, they’re part of the draft, so a [draft backup](https://sveltiacms.app/docs/ui/content-editor/drafts#auto-saving-drafts) keeps them as well. This also works for a file you’ve just uploaded and haven’t saved yet.

The button isn’t shown:

- in a read-only field
- for an image linked by URL from another site
- for an asset in a read-only folder
- in an entry created from a [Relation field](https://sveltiacms.app/docs/fields/relation), which is saved along with another entry

With the [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial), only the metadata of an asset that the entry’s pull request uploads can be edited in the Content Editor, e.g. a photo added to the unpublished entry. The changes go to the pull request and are published along with the entry.

The metadata of a published asset can then only be edited in the Asset Library. Reviewers don’t see metadata changes, and an asset’s metadata applies wherever the asset is used, so it isn’t changed along with an entry.

The metadata is also searchable. The search box in the Asset Library and in the Select File dialog matches the credit, alternative text, description, license name, tags and the text of custom properties, along with the filename and the [text written next to the file in entries](https://sveltiacms.app/docs/ui/asset-library#asset-search), such as a caption.

### Asset Tags

Tags help group and find assets. By default, any tag can be entered in the **New Tag** box of the Edit Metadata dialog, and the tags already given to other assets are suggested.

To choose tags from a fixed list instead, set the `tags` option to a collection whose entries are the tags. It takes the same options as a [Relation field](https://sveltiacms.app/docs/fields/relation): `collection`, `file`, `value_field`, `display_fields` and `search_fields`. Only the collection’s entries can then be given as tags, and their labels are shown and searchable.

```yaml YAML
media_libraries:
  default:
    config:
      metadata: true
      tags:
        collection: tags
        value_field: '{{slug}}'
        display_fields: ['{{title}}']
```

```toml TOML
[media_libraries.default.config]
metadata = true

[media_libraries.default.config.tags]
collection = "tags"
value_field = "{{slug}}"
display_fields = ["{{title}}"]
```

```json JSON
{
  "media_libraries": {
    "default": {
      "config": {
        "metadata": true,
        "tags": {
          "collection": "tags",
          "value_field": "{{slug}}",
          "display_fields": ["{{title}}"]
        }
      }
    }
  }
}
```

```js JavaScript
{
  media_libraries: {
    default: {
      config: {
        metadata: true,
        tags: {
          collection: 'tags',
          value_field: '{{slug}}',
          display_fields: ['{{title}}'],
        },
      },
    },
  },
}
```

The values of the entries’ `value_field` are stored in the metadata file as strings. A tag that’s no longer in the collection is still shown in the dialog, so it can be removed.

### Custom Asset Properties

To store information of your own, such as where a photo was taken or the year it was made, define custom properties with the `fields` option. Each property is shown and edited along with the credit and alternative text, and its value is stored under `fields` in the metadata file.

```yaml YAML
media_libraries:
  default:
    config:
      metadata: true
      fields:
        - name: location
          label: Location
          i18n: true
        - name: year
          label: Year
          widget: number
        - name: featured
          label: Featured
          widget: boolean
        - name: orientation
          label: Orientation
          widget: select
          options: [landscape, portrait, square]
```

```toml TOML
[media_libraries.default.config]
metadata = true

[[media_libraries.default.config.fields]]
name = "location"
label = "Location"
i18n = true

[[media_libraries.default.config.fields]]
name = "year"
label = "Year"
widget = "number"

[[media_libraries.default.config.fields]]
name = "featured"
label = "Featured"
widget = "boolean"

[[media_libraries.default.config.fields]]
name = "orientation"
label = "Orientation"
widget = "select"
options = ["landscape", "portrait", "square"]
```

```json JSON
{
  "media_libraries": {
    "default": {
      "config": {
        "metadata": true,
        "fields": [
          { "name": "location", "label": "Location", "i18n": true },
          { "name": "year", "label": "Year", "widget": "number" },
          { "name": "featured", "label": "Featured", "widget": "boolean" },
          {
            "name": "orientation",
            "label": "Orientation",
            "widget": "select",
            "options": ["landscape", "portrait", "square"]
          }
        ]
      }
    }
  }
}
```

```js JavaScript
{
  media_libraries: {
    default: {
      config: {
        metadata: true,
        fields: [
          { name: 'location', label: 'Location', i18n: true },
          { name: 'year', label: 'Year', widget: 'number' },
          { name: 'featured', label: 'Featured', widget: 'boolean' },
          {
            name: 'orientation',
            label: 'Orientation',
            widget: 'select',
            options: ['landscape', 'portrait', 'square'],
          },
        ],
      },
    },
  },
}
```

Each property takes these options:

| Option | Default | Description |
| --- | --- | --- |
| `name` | Required | The key of the value in the `fields` object of the metadata file. |
| `label` | The value of `name` | The label shown in the UI. |
| `widget` | `string` | The type of the value, as listed below. |
| `i18n` | `false` | Whether a `string` or `text` value is written in each of the site’s locales, like the alternative text. |
| `options` | — | The options of a `select` property. Each option is a string, or an object with a `value` and an optional `label`, e.g. `{ label: Landscape, value: landscape }`. |

The `widget` option accepts these types:

| Type | Description |
| --- | --- |
| `string` | A single line of text. |
| `text` | Multiple lines of text. |
| `number` | A number. Only a decimal number is accepted. |
| `boolean` | A switch, saved as `true` or `false`. |
| `select` | One of the `options`. |

The text of `string`, `text` and `select` properties is searchable, including the labels of the `select` options.

Custom properties are a simple list, not [fields](https://sveltiacms.app/docs/fields) of a collection, so field options such as `required` or `pattern` don’t apply. If you change a property later, values already saved in another shape are kept until they’re edited. For example, text saved before `i18n` was turned on is shown in the box of the first locale.

### Image Focal Point

The focal point marks the part of an image to keep in view when your site crops it, e.g. a face in a photo shown as a square thumbnail or a wide banner. It needs no configuration: whenever the `metadata` option is enabled, the **Edit Metadata** dialog shows the image below the tags. Click the image where the point should be, or drag the marker. Once the image has focus, the arrow keys also move the marker, by 1% at a time or by 10% with the Shift key held. **Reset to Center** puts it back in the middle.

The point is saved in the metadata file as percentages of the image’s width and height from its top left corner, rounded to one decimal place:

```json
{
  "focus": {
    "x": 30,
    "y": 70
  }
}
```

Percentages stay correct when the image is resized, optimized or converted to another format, so the point doesn’t need to be set again. If you crop or rotate the image with the [image editor](https://sveltiacms.app/docs/ui/asset-library/managing#editing-images), the point is updated to stay on the same spot. If that spot is cropped out, the point goes back to the center. An image without a focal point is treated as centered, so the center (`50` and `50`) isn’t saved: treat a missing `focus` the same way. The Info pane of the Asset Library shows the point, e.g. “30% from the left, 70% from the top”.

The values can be used as is with the CSS [`object-position`](https://developer.mozilla.org/en-US/docs/Web/CSS/object-position) property, along with `object-fit: cover`, or with [`background-position`](https://developer.mozilla.org/en-US/docs/Web/CSS/background-position) for a background image. For example, in a Node.js build script, where an image may have no metadata file at all:

```js
import { readFile } from 'node:fs/promises';

/**
 * Get the CSS that crops an image around its focal point.
 * @param {string} path Path of the image in the repository, e.g. `static/images/photo.jpg`.
 * @returns {Promise<string>} CSS declarations.
 */
const getCropStyle = async (path) => {
  let focus;

  try {
    ({ focus } = JSON.parse(await readFile(`.sveltia/media/${path}.json`, 'utf8')));
  } catch {
    // No metadata file
  }

  const { x, y } = focus ?? { x: 50, y: 50 };

  return `object-fit: cover; object-position: ${x}% ${y}%;`;
};
```

The focal point can’t be set for an image the browser can’t display, such as a TIFF file: the dialog leaves it out.

To save the focal point in an entry, where your site can read it along with the image, use the [`fields`](https://sveltiacms.app/docs/fields/image#image-properties) option of the Image field.

### Reusing Metadata

When an asset with metadata is picked again in a File or Image field, or with the Image button of a RichText field, Sveltia CMS reuses its metadata:

- The credit is offered in the [Photo Credit dialog](https://sveltiacms.app/docs/integrations/stock-photos#photo-credits), as for a newly inserted stock photo, so it can be inserted into the entry.
- The alternative text fills an empty `alt` field next to the image. That’s the `alt` field of an [image editor component](https://sveltiacms.app/docs/fields/richtext#editor-components), or a String or Text field named `alt` in the same Object field or List item. A field that already has a value is left as it is. An image inserted with the Image button gets the alternative text right away.
- With the [`fields`](https://sveltiacms.app/docs/fields/image#image-properties) option of the Image field or the [`image_fields`](https://sveltiacms.app/docs/fields/richtext#image-properties) option of the RichText field, the description, credit and focal point are filled in as well.

Source: https://sveltiacms.app/docs/media/internal/metadata

---

## Asset Thumbnails

By default, the CMS downloads each full-size file from your Git service to make its thumbnail in the browser. The thumbnail is then cached, but the first visit to a library with many photos can be slow for each user and browser.

To speed this up, build the thumbnails along with your site and tell the CMS where to find them with the `thumbnail` option in `media_libraries.default.config`:

```yaml YAML
media_libraries:
  default:
    config:
      thumbnail: /thumbnails/{{sha}}.webp
```

```toml TOML
[media_libraries.default.config]
thumbnail = "/thumbnails/{{sha}}.webp"
```

```json JSON
{
  "media_libraries": {
    "default": {
      "config": {
        "thumbnail": "/thumbnails/{{sha}}.webp"
      }
    }
  }
}
```

```js JavaScript
{
  media_libraries: {
    default: {
      config: {
        thumbnail: "/thumbnails/{{sha}}.webp",
      },
    },
  },
}
```

### URL Template

The value is either an absolute path or a complete `https:` URL. A path is resolved against the origin of your [`site_url`](https://sveltiacms.app/docs/customization#site-url), so if your site is in a subfolder, include the subfolder in the path. The value must contain `{{sha}}`, which is the only template tag supported.

`{{sha}}` is the file’s Git blob hash, as listed by `git ls-tree -r HEAD`, which differs from a plain SHA-1 hash of the content. A replaced file gets a new hash, so an old thumbnail is never shown for it.

The thumbnails are used throughout the CMS, including in the Asset Library, entry lists, File and Image fields, and the Select File/Image dialog. The option is only available at the site level. If you add it to a field or `media_libraries.all`, it’s ignored with a configuration warning. It also works in the legacy `media_library.config` option.

### Generating Thumbnails

Thumbnails must be AVIF, GIF, JPEG, PNG or WebP images. The CMS’s own thumbnails fit within 512×512 pixels, so yours don’t need to be any larger. You can also provide thumbnails for videos and PDF files, but the script below only handles images.

The following Node.js script uses [sharp](https://sharp.pixelplumbing.com/) (`npm install -D sharp`) to make thumbnails of the images committed to your media folders. It skips those that already exist:

```js scripts/make-thumbnails.mjs
// Usage: node scripts/make-thumbnails.mjs <output folder> <media folder>...
import { execFileSync } from 'node:child_process';
import { existsSync, mkdirSync } from 'node:fs';
import { join } from 'node:path';
import sharp from 'sharp';

const [output, ...mediaFolders] = process.argv.slice(2);

if (!output || !mediaFolders.length) {
  console.error('Usage: node scripts/make-thumbnails.mjs <output folder> <media folder>...');
  process.exit(1);
}

// Each record is `<mode> <type> <hash>\t<path>`, separated by NUL characters
const records = execFileSync('git', ['ls-tree', '-r', '-z', 'HEAD', '--', ...mediaFolders], {
  encoding: 'utf8',
  maxBuffer: Infinity,
})
  .split('\0')
  .filter(Boolean);

mkdirSync(join(output, 'thumbnails'), { recursive: true });

for (const record of records) {
  const tab = record.indexOf('\t');
  const [mode, type, sha] = record.slice(0, tab).split(' ');
  const path = record.slice(tab + 1);
  const target = join(output, 'thumbnails', `${sha}.webp`);

  // Skip symlinks, submodules, other file types and thumbnails made earlier
  if (
    type !== 'blob' ||
    mode === '120000' ||
    !/\.(avif|gif|jpe?g|png|tiff?|webp)$/i.test(path) ||
    existsSync(target)
  ) {
    continue;
  }

  try {
    await sharp(path)
      .autoOrient()
      .resize({ width: 512, height: 512, fit: 'inside', withoutEnlargement: true })
      .webp()
      .toFile(target);
  } catch (error) {
    console.warn(`Skipped ${path}: ${error.message}`);
  }
}
```

Run it from the root of the repository as part of your site’s build. The output folder is the one published as the root of your site. For example, if your framework publishes the `public` folder and your media folder is `public/uploads`:

```bash
node scripts/make-thumbnails.mjs public public/uploads
```

The thumbnails don’t need to be committed, so you can add the `thumbnails` folder to `.gitignore`.

For a file tracked with Git LFS, `{{sha}}` is the hash of its pointer file, which is what the script uses. Make sure your build downloads the LFS files first, or the script can’t read the images.

### How the CMS Uses Thumbnails

If a thumbnail is missing, e.g. because your site hasn’t been rebuilt yet, or isn’t a usable image, the CMS makes its own. It always does so for unsaved files, files in a [local repository](https://sveltiacms.app/docs/workflows/local) and files on an [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial) branch.

Make sure your site responds with a 404 error, not a placeholder image, when a thumbnail doesn’t exist. Otherwise, the placeholder is cached as the file’s thumbnail.

If a request fails because of a network or CORS error, or takes longer than 5 seconds, the CMS stops looking for thumbnails on your site until the page is reloaded.

Thumbnails already cached in a browser aren’t replaced. Users can delete them with **Clear File Cache** in the [Settings dialog](https://sveltiacms.app/docs/ui#settings-dialog).

**Thumbnails on another origin**

If the CMS and the thumbnails are on different origins, such as `www.example.com` and `example.com`, the thumbnails must be served with an `Access-Control-Allow-Origin` header. If your CMS page uses a [Content Security Policy](https://sveltiacms.app/docs/security/csp), allow their origin in `connect-src`.

Source: https://sveltiacms.app/docs/media/internal/thumbnails
