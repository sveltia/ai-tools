# Field Types: Image, File and Video

The Image, File and Video field types. Media storage itself is covered in `media.md` and `media-internal.md`. For the DateTime and Map field types, see `fields-datetime-map.md`.

Generated from the Sveltia CMS documentation. Do not edit by hand.

## Image Field

The Image field type allows users to upload and manage images within the CMS. It’s basically an alias of the [File](https://sveltiacms.app/docs/fields/file) field type but limited to image files.

The `widget` property for this field type is `image`.

See the [File field documentation](https://sveltiacms.app/docs/fields/file) for details on the UI, data type and available options. Note that the `select_folder` option is not available for the Image field type.

The Image field also has an option of its own, [`fields`](#fields), which saves the alt text, size, focal point and other properties along with the image.

### Image Properties

By default, an Image field saves only the path or URL of the image. With the [`fields`](#fields) option, it saves an object holding the properties you list, and shows an input for each one once an image is selected.

The following properties are available:

| Property       | Value                                                                                                                     | Filled in from                                                                   |
| -------------- | ------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `src`          | Path or URL of the image                                                                                                  | The selected image                                                               |
| `alt`          | Alternative text                                                                                                          | [Asset metadata](https://sveltiacms.app/docs/media/internal#asset-metadata)                            |
| `title`        | Title                                                                                                                     | —                                                                                |
| `caption`      | Caption                                                                                                                   | —                                                                                |
| `description`  | Longer description                                                                                                        | Asset metadata                                                                   |
| `credit`       | Credit, which can contain links in HTML                                                                                   | Asset metadata or a [stock photo](https://sveltiacms.app/docs/integrations/stock-photos#photo-credits) |
| `width`        | Width in pixels                                                                                                           | The image file                                                                   |
| `height`       | Height in pixels                                                                                                          | The image file                                                                   |
| `focus`        | [Focal point](https://sveltiacms.app/docs/media/internal/metadata#image-focal-point), as an object with `x` and `y` percentages from the top left corner | Asset metadata                                                                   |
| `created_date` | Date and time the photo was taken                                                                                         | The Exif data of the file                                                        |
| `latitude`     | Latitude of where the photo was taken, in decimal degrees                                                                 | The Exif data of the file                                                        |
| `longitude`    | Longitude of where the photo was taken, in decimal degrees                                                                | The Exif data of the file                                                        |

Asset metadata is only available when the [`metadata` option](https://sveltiacms.app/docs/media/internal#asset-metadata) is enabled. Without it, users can still enter the text and set the focal point by hand.

**Location Privacy**

Many phones save the exact location in each photo. If you list `latitude` and `longitude`, it’s saved in the entry, even if the Exif data is removed from the image itself by [optimization](https://sveltiacms.app/docs/media/features#image-optimization). Anyone who can see your repository or site data may then find out where a photo was taken, such as someone’s home. Only list these properties if you need them.

#### Selecting an Image

When an image is selected, its properties are filled in as follows:

- The size, focal point, date and coordinates always follow the new image. A value that isn’t known is cleared.
- Text is filled in if the input is empty, or still has the text that came with the previous image. Text the user has written is never replaced.

The focal point is set by clicking the image, the same way as in the [Edit Metadata dialog](https://sveltiacms.app/docs/media/internal/metadata#image-focal-point). It’s saved with the entry and doesn’t change the asset’s own metadata, so the same image can have a different focal point in each entry. The center is saved as `null`.

For an image on an external location, the size is filled in if the image can be loaded, but the date and coordinates are not.

#### Multiple Images

With both the `fields` and [`multiple`](https://sveltiacms.app/docs/fields/file#multiple) options, the field works like a [List](https://sveltiacms.app/docs/fields/list) field, with an image and its properties in each item. The value is an array of objects.

To add images, drop them into the area below the list, or use the Browse or Paste Image button there. You can drop or select several images at once. Each one is added to the end of the list as a separate item, with its properties [filled in](#selecting-an-image). Dropped images are added in the order of their file names. The area is hidden once the list has as many images as the [`max`](https://sveltiacms.app/docs/fields/file#max) option allows.

A file dropped onto an image already in the list replaces that image. If you drop several files there, only the first one is used.

#### Generating Properties with AI

With the `use_ai` option, a Generate button with a sparkle icon appears next to the label of a property, so users can have an AI model fill it in. The option is available for `alt`, `description` and `focus`:

```yaml YAML
- name: cover
  label: Cover
  widget: image
  fields:
    - src
    - { name: alt, required: true, use_ai: true }
    - { name: focus, use_ai: true }
```

```toml TOML
[[fields]]
name = "cover"
label = "Cover"
widget = "image"
fields = [
  "src",
  { name = "alt", required = true, use_ai = true },
  { name = "focus", use_ai = true },
]
```

```json JSON
{
  "name": "cover",
  "label": "Cover",
  "widget": "image",
  "fields": [
    "src",
    { "name": "alt", "required": true, "use_ai": true },
    { "name": "focus", "use_ai": true }
  ]
}
```

```js JavaScript
{
  name: 'cover',
  label: 'Cover',
  widget: 'image',
  fields: [
    'src',
    { name: 'alt', required: true, use_ai: true },
    { name: 'focus', use_ai: true },
  ],
}
```

Nothing is sent to the AI service until a user clicks the button. The user needs an API key for the service, unless an admin has shared one. See [Image Description](https://sveltiacms.app/docs/integrations/ai/images#image-description) for the supported models, what is sent and the limitations.

#### Updating an Image

When an image file is edited or replaced, the entries using it are updated in the same commit:

- **Edited in the [Asset Library](https://sveltiacms.app/docs/ui/asset-library/managing#editing-images)**: The size is updated, and the focal point stays over the same spot.
- **Replaced in the Asset Library or the Content Editor**: The size is updated, and so are the date and coordinates if the new file has them. The focal point is kept, unless it came from metadata the user chose to clear.

Text is left alone in both cases. Only the properties an entry already has are updated, so nothing is added to entries saved before you listed a property.

The following entries are not updated. They keep the old size until the image is selected again:

- Read-only entries
- Entries with changes in an open pull request, if you use the [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial), because a second change could cause a merge conflict
- All other entries, if the entry you replace the image in is saved to a pull request

Related entries you’ve edited from a [Relation](https://sveltiacms.app/docs/fields/relation) field are saved together with the entry, so they’re updated even if they go to a pull request.

#### Existing Entries

You can add the `fields` option to a field that already has content. An image saved as a path or URL is still read, and it’s saved as an object the next time the entry is saved.

Until then, the old entries keep the old format. Make sure your site can handle both, or save every entry again.

#### Localization

If [i18n](https://sveltiacms.app/docs/i18n) is enabled for the field, the text properties can be translated even if the image itself is the same in every locale, as with `i18n: duplicate`. The other properties go with the image. You can change this with the `i18n` option of each property.

### Options

In addition to the [options of the File field](https://sveltiacms.app/docs/fields/file#options), except `select_folder`, the Image field supports the following option:

#### Optional Options

##### `fields`

- **Type**: `array`
- **Default**: none

The [properties](#image-properties) to save along with the image. Each item is either the name of a property or an object with the following options:

| Option | Default | Description |
| --- | --- | --- |
| `name` | Required | The key the property is saved under, e.g. `url`. |
| `property` | — | The property to save, e.g. `src`. It can be omitted if `name` is a property name. |
| `label` | The localized property name | The label of the input. |
| `hint` | — | A help message displayed below the input. |
| `required` | `false` | Whether the property has to be filled in once an image is selected. |
| `readonly` | `false` | Whether to prevent users from editing the property. It’s still filled in when an image is selected. |
| `use_ai` | `false` | Whether to show a button that [generates the property with AI](#generating-properties-with-ai). It’s for `alt`, `description` and `focus` only. The button isn’t shown for a read-only property. |
| `i18n` | See [Localization](#localization) | The [i18n strategy](https://sveltiacms.app/docs/i18n/fields) of the property. |
| `pattern` | — | The validation format of a text property, as an array of a regular expression and an error message. |
| `format` | ISO 8601 | The storage format of `created_date`, written in [Day.js tokens](https://day.js.org/docs/en/display/format). |

Keep the following in mind:

- The list must include `src`, and can’t have the same property twice.
- For the image itself, use the `required`, `pattern`, `label` and `hint` options of the field rather than those of the `src` item.
- The `required` option is ignored for `focus` and for a read-only property.
- The `label_localized` and `hint_localized` [options](https://sveltiacms.app/docs/i18n/fields#localized-field-options) are also available.

For how the option works along with `multiple`, see [Multiple Images](#multiple-images).

### Examples

#### Standard Image Field

This example shows a basic Image field.

```yaml YAML
- name: image
  label: Image
  widget: image
```

```toml TOML
[[fields]]
name = "image"
label = "Image"
widget = "image"
```

```json JSON
{
  "name": "image",
  "label": "Image",
  "widget": "image"
}
```

```js JavaScript
{
  name: 'image',
  label: 'Image',
  widget: 'image',
}
```

Output example:

```yaml YAML
image: /uploads/photo.jpg
```

```toml TOML
image = "/uploads/photo.jpg"
```

```json JSON
{
  "image": "/uploads/photo.jpg"
}
```

#### Image Field with Alt Text

This example saves the alt text along with the image, and requires it for accessibility. See [Image Properties](#image-properties) for details.

```yaml YAML
- name: image
  label: Image
  widget: image
  fields:
    - src
    - { name: alt, required: true }
```

```toml TOML
[[fields]]
name = "image"
label = "Image"
widget = "image"
fields = ["src", { name = "alt", required = true }]
```

```json JSON
{
  "name": "image",
  "label": "Image",
  "widget": "image",
  "fields": ["src", { "name": "alt", "required": true }]
}
```

```js JavaScript
{
  name: 'image',
  label: 'Image',
  widget: 'image',
  fields: ['src', { name: 'alt', required: true }],
}
```

Output example:

```yaml YAML
image:
  src: /uploads/photo.jpg
  alt: A beautiful sunset
```

```toml TOML
[image]
src = "/uploads/photo.jpg"
alt = "A beautiful sunset"
```

```json JSON
{
  "image": {
    "src": "/uploads/photo.jpg",
    "alt": "A beautiful sunset"
  }
}
```

An [Object](https://sveltiacms.app/docs/fields/object) field with an Image subfield named `src` and a String subfield named `alt` saves the same output, so you can replace it with this field without changing your entries.

#### Image Field with Size and Focal Point

This example saves what a site needs to show an image without a layout shift and to crop it around its subject. The source is saved under the `url` key instead of `src`, and the size can’t be edited by hand.

```yaml YAML
- name: cover
  label: Cover
  widget: image
  fields:
    - { name: url, property: src }
    - alt
    - { name: width, readonly: true }
    - { name: height, readonly: true }
    - focus
```

```toml TOML
[[fields]]
name = "cover"
label = "Cover"
widget = "image"
fields = [
  { name = "url", property = "src" },
  "alt",
  { name = "width", readonly = true },
  { name = "height", readonly = true },
  "focus",
]
```

```json JSON
{
  "name": "cover",
  "label": "Cover",
  "widget": "image",
  "fields": [
    { "name": "url", "property": "src" },
    "alt",
    { "name": "width", "readonly": true },
    { "name": "height", "readonly": true },
    "focus"
  ]
}
```

```js JavaScript
{
  name: 'cover',
  label: 'Cover',
  widget: 'image',
  fields: [
    { name: 'url', property: 'src' },
    'alt',
    { name: 'width', readonly: true },
    { name: 'height', readonly: true },
    'focus',
  ],
}
```

Output example:

```yaml YAML
cover:
  url: /uploads/photo.jpg
  alt: A beautiful sunset
  width: 1600
  height: 900
  focus:
    x: 30
    'y': 70
```

```toml TOML
[cover]
url = "/uploads/photo.jpg"
alt = "A beautiful sunset"
width = 1600
height = 900

[cover.focus]
x = 30
y = 70
```

```json JSON
{
  "cover": {
    "url": "/uploads/photo.jpg",
    "alt": "A beautiful sunset",
    "width": 1600,
    "height": 900,
    "focus": {
      "x": 30,
      "y": 70
    }
  }
}
```

The focal point can be used with the CSS [`object-position`](https://developer.mozilla.org/en-US/docs/Web/CSS/object-position) property, along with `object-fit: cover`. Use the center, `50% 50%`, if it’s `null` or missing.

#### Multiple Image Uploads with Restrictions

This example shows how to allow multiple image uploads using the `multiple` option, along with minimum and maximum limits and file type restrictions.

```yaml YAML
- name: gallery
  label: Gallery
  widget: image
  multiple: true
  min: 2
  max: 5
  accept: image/webp
```

```toml TOML
[[fields]]
name = "gallery"
label = "Gallery"
widget = "image"
multiple = true
min = 2
max = 5
accept = "image/webp"
```

```json JSON
{
  "name": "gallery",
  "label": "Gallery",
  "widget": "image",
  "multiple": true,
  "min": 2,
  "max": 5,
  "accept": "image/webp"
}
```

```js JavaScript
{
  name: 'gallery',
  label: 'Gallery',
  widget: 'image',
  multiple: true,
  min: 2,
  max: 5,
  accept: 'image/webp',
}
```

Output example:

```yaml YAML
gallery:
  - /uploads/photo1.webp
  - /uploads/photo2.webp
  - /uploads/photo3.webp
```

```toml TOML
gallery = ["/uploads/photo1.webp", "/uploads/photo2.webp", "/uploads/photo3.webp"]
```

```json JSON
{
  "gallery": ["/uploads/photo1.webp", "/uploads/photo2.webp", "/uploads/photo3.webp"]
}
```

Source: https://sveltiacms.app/docs/fields/image

---

## File Field

The File field type allows users to upload and manage files within the CMS.

**Alternative for images**

If you need to limit uploads to images only, consider using the [Image](https://sveltiacms.app/docs/fields/image) field type instead. For videos, there’s the [Video](https://sveltiacms.app/docs/fields/video) field type.

### User Interface

#### Editor

##### File Selection Dialog

A large upload button is displayed for the File field. When it’s clicked, a file selection dialog with the following features appears:

- Tabs to select files from different sources: field assets, entry assets, file assets, collection assets and global assets (if the [internal media storage](https://sveltiacms.app/docs/media/internal) is enabled).
- [Subfolders](https://sveltiacms.app/docs/ui/asset-library/folders#subfolders) of a repository folder are listed ahead of its files, and can be opened with a click or the Enter key to browse them, with a breadcrumb leading back. The arrow keys move between the subfolders, like between the files. A file uploaded while browsing a subfolder is saved there. A new folder can be created from the dialog, too.
- An option to upload new files by dragging and dropping them into the dialog or by selecting them from the file system.
- An Edit button on each unsaved JPEG, PNG or WebP image to [crop, rotate or resize it](https://sveltiacms.app/docs/ui/asset-library/managing#editing-images) before it’s uploaded. If the image is already attached to the entry, the original is left as it is, because another field may be using it, and an edited copy is added and selected.
- An option to enter a URL to select a file from an external source (if the `choose_url` option is enabled). If the server allows cross-origin requests, the Retrieve if Possible button below the URL field uploads the file to the folder that a dropped file would go to, and selects it.
- Integration with [external media storage providers](https://sveltiacms.app/docs/media/cloud) if configured. The dialog can [open on one of them](https://sveltiacms.app/docs/media#storage-opened-first) instead of a repository folder.
- Integration with [stock photo providers](https://sveltiacms.app/docs/integrations/stock-photos) for easy selection of free images (for Image fields only) and videos (for [Video](https://sveltiacms.app/docs/fields/video) fields).
- Options to [create a new image](https://sveltiacms.app/docs/ui/image-creation), such as a QR code or a photo, instead of uploading one (for Image fields only).
- File type filtering based on the `accept` option.
- A search bar to quickly find existing assets by their filename, [metadata](https://sveltiacms.app/docs/media/internal#asset-metadata) or the [text written next to them in entries](https://sveltiacms.app/docs/ui/asset-library#asset-search).

##### Multiple Files

If the `multiple` option is enabled, users can select multiple files at once. Uploaded files are displayed as a list with options to remove or replace each file.

Reordering:

- **Mouse:** Drag a file by the handle to the left of it.
- **Keyboard:** With the handle focused, the Up and Down arrow keys move a file one position, while Home and End send it to the start or end of the list.
- **Touch screen:** Move Up and Move Down buttons are shown in place of the handle, because drag and drop requires a mouse.
- **Menu:** When there are 3 or more files, a menu next to the handle or buttons offers Move to Top, Move to Bottom and Move to…. The last one asks for the position to move the file to.

This applies to multiple Image fields as well.

##### Pasting and Dropping

Users can paste an image from the clipboard directly into a File or Image field by clicking the Paste button or using the keyboard shortcut (Ctrl+V or Cmd+V). This works on both desktop and mobile devices.

On desktop, users can drag and drop file(s) directly onto the field to attach them without opening the file selection dialog. This is only possible when exactly one location can store them, so it’s clear where they go:

- the [internal media storage](https://sveltiacms.app/docs/media/internal), or
- a single [external storage provider](https://sveltiacms.app/docs/media/cloud) that supports uploads.

A provider that only takes files through its own widget, like [Cloudinary](https://sveltiacms.app/docs/media/cloudinary), doesn’t count. With more than one location, upload the files from the dialog instead. If the provider needs credentials the user hasn’t entered yet, the dialog asks for them, and the dropped files are uploaded once they’re entered.

##### Previews and Renaming

Unsaved files can be renamed.

Each file is shown with a thumbnail if it’s an image, a video, or a PDF document that’s either in the repository or not yet saved. Other files get an icon. For an image, audio, video, PDF or plaintext file, users can click the thumbnail or icon to open the file in a dialog over the editor and check its content without leaving the entry.

The CMS prevents the same file from being uploaded twice. It compares the hashes and selects an existing asset instead.

#### Selecting a Folder

With the [`select_folder`](#select-folder) option, the field takes a folder instead of a file. The dialog then becomes a Select Folder dialog that lists the subfolders alone, and works like a file manager:

- A click or the Space key selects a subfolder, and a double click or the Enter key opens it. The arrow keys move between the subfolders.
- The folder being browsed is selected when no subfolder is. The path to be saved is shown at the bottom of the dialog.
- If the `multiple` option is also enabled, several folders can be selected at once, including from different parent folders: the selection is kept while the user browses.
- A new folder can be created from the dialog, as usual.

Only repository folders with a fixed path can be browsed. The following aren’t available:

- [entry-relative folders](https://sveltiacms.app/docs/media/internal/folders#using-entry-relative-folders)
- folders whose path contains a template tag such as `{{slug}}`
- [external media storage providers](https://sveltiacms.app/docs/media/cloud)
- the URL input

Files can’t be uploaded, dropped or pasted in this dialog.

#### Preview

A list of uploaded filenames with links to access each file. For images, a thumbnail preview is shown.

**CSP**

If your site uses a Content Security Policy (CSP), you may need to update it to display external images properly. See the [CSP documentation](https://sveltiacms.app/docs/security/csp#images-from-any-source) for more details.

### Data Type

A string representing the URL or path to a file, or the public path to a folder if the `select_folder` option is enabled. If the `multiple` option is enabled, it will be an array of strings.

If the `required` option is set to `false` and the field is left empty, the value will be an empty string or an empty array, depending on whether `multiple` is enabled.

By default, Sveltia CMS does not slugify uploaded filenames. If your site generator expects hyphenated filenames, you can enable the [`slugify_filename`](https://sveltiacms.app/docs/media/features#slugification-of-filenames) media storage option. To rename uploaded files automatically, for example after the entry slug, use the [`filename_template`](https://sveltiacms.app/docs/media/features#renaming-uploaded-files) option.

### Data Validation

- If the `required` option is set to `true`, at least one file must be selected.
- If the `multiple` option is enabled, the number of selected files must be between the `min` and `max` limits, if specified.
- The selected file(s) must match the allowed file types specified in the `accept` option, if provided.
- If the [`pattern`](https://sveltiacms.app/docs/field-options#pattern) option is provided, the file path or URL must match the regular expression. A file just uploaded is tested by its name until the entry is saved. The pattern is not tested while no file is selected.
  - If the `multiple` option is enabled, the paths or URLs joined with commas, e.g. `/uploads/a.jpg,/uploads/b.jpg`, must match instead. As with Decap CMS, the pattern is tested against all the files together, not against each one. A pattern like `\.pdf$` would therefore only check the last file. To accept PDF files only, use `^[^,]+\.pdf(,[^,]+\.pdf)*$`.

### Options

In addition to the [common field options](https://sveltiacms.app/docs/field-options), the File field supports the following options:

#### Required Options

##### `widget`

- **Type**: `string`
- **Default**: `string`

Must be set to `file`.

#### Optional Options

**Breaking change from Netlify/Decap CMS**

Sveltia CMS does not support the `allow_multiple` option. It’s a confusing option that defaults to `true`, and there is a separate option called `media_library.config.multiple`. We have added the new `multiple` option instead, which is more intuitive and works with all media storage providers.

##### `default`

- **Type**: `string` or `array of strings`
- **Default**: `''` or `[]`

The default value for the field. Should be a string for single file upload or an array of strings for multiple file uploads. If the `multiple` option is set on the field, a value of the other shape is reported as a config validation error on the login screen.

##### `multiple`

- **Type**: `boolean`
- **Default**: `false`

Whether to allow uploading or selecting multiple files.

For backward compatibility with Netlify/Decap CMS, if this option is not set, the `multiple` option in the media storage `config` is used as a fallback: first `media_libraries.*.config.multiple` or `media_library.config.multiple` on the field, then the same options at the top level. Using the `multiple` option on the field is recommended.

##### `min`

- **Type**: `integer`
- **Default**: `0`

The minimum number of files required. This enables validation to ensure that users upload or select at least this many files. Ignored if `multiple` is set to `false`.

##### `max`

- **Type**: `integer`
- **Default**: `Infinity`

The maximum number of files allowed. This enables validation to prevent users from uploading or selecting more than this many files. Ignored if `multiple` is set to `false`.

##### `choose_url`

- **Type**: `boolean`
- **Default**: `true`

Whether to show the option to choose a file by URL instead of uploading/selecting from the media storage.

##### `select_folder`

- **Type**: `boolean`
- **Default**: `false`

Whether to select a folder instead of a file. The public path of the selected folder, such as `/uploads/gallery`, is saved as the field value. This is useful for a [Hugo shortcode](https://gohugo.io/content-management/shortcodes/) or a component that renders all the images in a folder as a gallery, for example. See [Selecting a Folder](#selecting-a-folder) for how it works. This option is compatible with [Static CMS](https://staticjscms.netlify.app/docs/widget-file).

##### `accept`

- **Type**: `string`
- **Default**: `undefined`

A comma-separated list of allowed file types ([MIME types](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/MIME_types/Common_types) or file extensions) for upload. For example, to allow only PDF files, set this option to `application/pdf` or `.pdf`. To allow only image files, set it to `image/*`. If not specified, all file types are allowed. See the [`accept` attribute](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/accept) documentation on MDN for more details.

The Image field only accepts AVIF, GIF, JPEG, PNG, WebP or SVG images by default. Other image formats like BMP, HEIC, JPEG XL, PSD and TIFF are excluded, with one exception: HEIC photos are accepted when [HEIC conversion](https://sveltiacms.app/docs/media/features#heic-photos) is enabled as part of image optimization. The File field has no default restriction.

##### `media_library`

- **Type**: `object`
- **Default**: `undefined`

Legacy option from Netlify/Decap CMS to configure a single [media storage provider](https://sveltiacms.app/docs/media#configuration) for this field. Its options are merged over those of the top-level `media_library` option.

It applies to the provider set with its own `name`. Without a `name`, it applies to the provider named in the top-level `media_library` option, or to the [internal media storage](https://sveltiacms.app/docs/media/internal) if there is none. In the latter case, `media_library.config.max_file_size` limits the upload size for the field.

This option is supported for backward compatibility only; use `media_libraries` for new configurations. See the [media storage configuration](https://sveltiacms.app/docs/media#configuration) for details.

##### `media_libraries`

- **Type**: `object`
- **Default**: `undefined`

Field-level [media storage provider](https://sveltiacms.app/docs/media#configuration) settings, such as the provider-specific `config` or the `max_file_size` limit, that override the top-level `media_libraries` option for this field.

Each provider’s settings, including those of the internal media storage (`default`), are merged over the same provider’s top-level settings. A nested object such as `config` is merged too, key by key, so you only need to set the options that differ. However, the merge is only one level deep, and the shared `all` options are merged shallowly. A `transformations` map set here therefore replaces the top-level one as a whole. Providers not defined here fall back to the top-level configuration.

This option can also be used to [disable the internal media storage for the field](https://sveltiacms.app/docs/media/internal/folders#disabling-internal-media-storage-for-a-field) by setting the `default` library to `false`. See the field-level configuration sections of each provider, such as [Cloudinary](https://sveltiacms.app/docs/media/cloudinary#field-level-configuration) and [Uploadcare](https://sveltiacms.app/docs/media/uploadcare#field-level-configuration), for examples.

With a cloud storage provider, the `prefix` option set here can contain template tags to keep the files of each entry in a folder of their own. See [Entry-Based Folders](https://sveltiacms.app/docs/media/cloud#entry-based-folders).

##### `media_folder`

- **Type**: `string`
- **Default**: `undefined`

The folder in the repository where files uploaded to this field will be stored, overriding the top-level and collection-level `media_folder` options. Must start with a slash (`/`) to indicate an absolute path from the root of the repository, or be an empty string or subfolder name to use entry-relative paths. See the [field-level configuration](https://sveltiacms.app/docs/media/internal/folders#field-level-configuration) of the internal media storage for details and examples.

##### `public_folder`

- **Type**: `string`
- **Default**: `undefined`

The public URL path that corresponds to the field-level `media_folder` option, overriding the top-level and collection-level `public_folder` options. If not specified, it defaults to the value of the field-level `media_folder`. See the [field-level configuration](https://sveltiacms.app/docs/media/internal/folders#field-level-configuration) of the internal media storage for details and examples.

### Examples

#### Basic File Field

This example demonstrates a basic File field that allows users to upload or select a single file.

```yaml YAML
- name: document
  label: Document
  widget: file
```

```toml TOML
[[fields]]
name = "document"
label = "Document"
widget = "file"
```

```json JSON
{
  "fields": [
    {
      "name": "document",
      "label": "Document",
      "widget": "file"
    }
  ]
}
```

```js JavaScript
{
  fields: [
    {
      name: 'document',
      label: 'Document',
      widget: 'file',
    },
  ],
}
```

Output example:

```yaml YAML
document: /uploads/sample.pdf
```

```toml TOML
document = "/uploads/sample.pdf"
```

```json JSON
{
  "document": "/uploads/sample.pdf"
}
```

#### Multiple File Uploads with Restrictions

This example shows a File field configured to allow multiple file uploads with minimum and maximum limits.

```yaml YAML
- name: flyers
  label: Flyers
  widget: file
  multiple: true
  min: 1
  max: 5
  accept: application/pdf,.pdf
```

```toml TOML
[[fields]]
name = "flyers"
label = "Flyers"
widget = "file"
multiple = true
min = 1
max = 5
accept = "application/pdf,.pdf"
```

```json JSON
{
  "fields": [
    {
      "name": "flyers",
      "label": "Flyers",
      "widget": "file",
      "multiple": true,
      "min": 1,
      "max": 5,
      "accept": "application/pdf,.pdf"
    }
  ]
}
```

```js JavaScript
{
  fields: [
    {
      name: 'flyers',
      label: 'Flyers',
      widget: 'file',
      multiple: true,
      min: 1,
      max: 5,
      accept: 'application/pdf,.pdf',
    },
  ],
}
```

Output example:

```yaml YAML
flyers:
  - /uploads/flyer1.pdf
  - /uploads/flyer2.pdf
```

```toml TOML
flyers = ["/uploads/flyer1.pdf", "/uploads/flyer2.pdf"]
```

```json JSON
{
  "flyers": ["/uploads/flyer1.pdf", "/uploads/flyer2.pdf"]
}
```

#### Folder Selection

This example shows a File field that takes a folder instead of a file, such as a folder of images to be displayed as a gallery.

```yaml YAML
- name: gallery
  label: Gallery
  widget: file
  select_folder: true
```

```toml TOML
[[fields]]
name = "gallery"
label = "Gallery"
widget = "file"
select_folder = true
```

```json JSON
{
  "fields": [
    {
      "name": "gallery",
      "label": "Gallery",
      "widget": "file",
      "select_folder": true
    }
  ]
}
```

```js JavaScript
{
  fields: [
    {
      name: 'gallery',
      label: 'Gallery',
      widget: 'file',
      select_folder: true,
    },
  ],
}
```

Output example:

```yaml YAML
gallery: /uploads/gallery/2024
```

```toml TOML
gallery = "/uploads/gallery/2024"
```

```json JSON
{
  "gallery": "/uploads/gallery/2024"
}
```

Source: https://sveltiacms.app/docs/fields/file

---

## Video Field

The Video field type lets users upload a video, pick one from the media storage, enter its URL, link a [YouTube video](#youtube-videos) or choose a [stock video](#stock-videos).

The `widget` property for this field type is `video`.

**Netlify/Decap CMS users**

Netlify/Decap CMS doesn’t have a Video field type, while Sveltia CMS reserves the name `video` for this one. If your site registers a [custom field type](https://sveltiacms.app/docs/api/field-types) named `video`, [rename it](https://sveltiacms.app/docs/migration/netlify-decap-cms#other-breaking-changes).

### User Interface

#### Editor

The Video field works like the [File](https://sveltiacms.app/docs/fields/file#editor) field, including [multiple files](https://sveltiacms.app/docs/fields/file#multiple-files), drag and drop, renaming unsaved files and reordering. However, it has no Paste button.

Clicking the upload button opens the Select Video dialog, which offers:

- videos in the [internal media storage](https://sveltiacms.app/docs/media/internal) and [external storage providers](https://sveltiacms.app/docs/media/cloud)
- [YouTube](#youtube-videos)
- [free stock videos](#stock-videos)
- a URL input

Each selected video is shown with a thumbnail. A YouTube video also has its title. Clicking the thumbnail of a video file opens it in a dialog over the editor.

#### Preview

A video player for each video. YouTube videos use YouTube’s embedded player in privacy-enhanced mode.

**CSP**

If your site uses a Content Security Policy (CSP), you may need to update it to play videos and use YouTube. See the [CSP documentation](https://sveltiacms.app/docs/security/csp) for more details.

### Data Type

A string holding the path or URL of a video, or a [YouTube value](#youtube-output-formats). If the `multiple` option is enabled, it’s an array of strings.

With the [`fields`](#video-properties) option, each video is an object instead of a string.

If the `required` option is set to `false` and the field is left empty, the value is an empty string, or `null` with the `fields` option. If `multiple` is enabled, it’s an empty array.

### Data Validation

The Video field is validated like the [File field](https://sveltiacms.app/docs/fields/file#data-validation). With the [`unique`](https://sveltiacms.app/docs/field-validation#unique-values) option, the same YouTube video counts as a duplicate even if it’s stored in a different format.

### Options

In addition to the [common field options](https://sveltiacms.app/docs/field-options), the Video field supports the [options of the File field](https://sveltiacms.app/docs/fields/file#options), except `select_folder`.

#### Required Options

##### `widget`

- **Type**: `string`
- **Default**: `string`

Must be set to `video`.

#### Optional Options

##### `accept`

- **Type**: `string`
- **Default**: `video/mp4,video/webm,video/ogg,video/quicktime,video/x-m4v`

A comma-separated list of allowed file types. By default, the field accepts `.mp4`, `.webm`, `.ogv`, `.mov` and `.m4v` files. A browser can’t necessarily play all of them: Firefox, for example, can’t play most `.mov` files. To be safe, you can limit the field to MP4 and WebM with `video/mp4,video/webm`.

##### `choose_url`

- **Type**: `boolean`
- **Default**: `true`

Whether to show the options to link a video rather than store it: the URL input and [YouTube](#youtube-videos). Setting it to `false` removes both.

##### `fields`

- **Type**: `array`
- **Default**: `undefined`

[Properties](#video-properties) to save along with the video. Each item is a property name, or an object with these options: `name`, `property`, `label`, `hint`, `required`, `readonly`, `i18n` and `pattern`. They work as described for the [Image field](https://sveltiacms.app/docs/fields/image#fields). `src` is required in the list.

##### `media_libraries`

- **Type**: `object`
- **Default**: `undefined`

The same as the [`media_libraries` option of the File field](https://sveltiacms.app/docs/fields/file#media-libraries), plus:

| Option | Default | Description |
| --- | --- | --- |
| `youtube` | `{ format: 'url' }` | [YouTube](#youtube-videos) settings. Set it to `false` to remove YouTube from the field. |
| `youtube.format` | `url` | What is saved for a YouTube video: `url`, `embed_url`, `id` or `embed_code`. See [Output Formats](#youtube-output-formats). |
| `stock_assets.video_output` | `file` | Whether a stock video is [downloaded or linked](https://sveltiacms.app/docs/integrations/stock-photos#video-output): `file` or `url`. |

These options can also be set in the top-level `media_libraries` option to apply to every Video field.

### Video Properties

By default, a Video field saves only the path or URL of the video, or a [YouTube value](#youtube-output-formats). With the [`fields`](#fields) option, it saves an object holding the properties you list, and shows an input for each one once a video is selected.

The following properties are available:

| Property | Value | Filled in from |
| --- | --- | --- |
| `src` | The video, as saved without the `fields` option | The selected video |
| `title` | Title | The title of a YouTube video |
| `caption` | Caption | — |
| `description` | Longer description | [Asset metadata](https://sveltiacms.app/docs/media/internal#asset-metadata) |
| `credit` | Credit, which can contain links in HTML | Asset metadata or a [stock video](https://sveltiacms.app/docs/integrations/stock-photos#stock-videos) |
| `width` | Width in pixels | The video file |
| `height` | Height in pixels | The video file |
| `duration` | Length in whole seconds | The video file |

For example:

```yaml YAML
- name: video
  label: Video
  widget: video
  fields:
    - src
    - { name: title, required: true }
    - caption
    - duration
```

```toml TOML
[[fields]]
name = "video"
label = "Video"
widget = "video"
fields = [
  "src",
  { name = "title", required = true },
  "caption",
  "duration",
]
```

```json JSON
{
  "name": "video",
  "label": "Video",
  "widget": "video",
  "fields": [
    "src",
    { "name": "title", "required": true },
    "caption",
    "duration"
  ]
}
```

```js JavaScript
{
  name: 'video',
  label: 'Video',
  widget: 'video',
  fields: [
    'src',
    { name: 'title', required: true },
    'caption',
    'duration',
  ],
}
```

An entry then looks like this:

```yaml
video:
  src: /uploads/intro.mp4
  title: Welcome
  caption: A short tour of our studio
  duration: 42
```

This works the same way as the [`fields` option of the Image field](https://sveltiacms.app/docs/fields/image#image-properties):

- The size and duration are updated whenever another video is selected. A value that isn’t known is saved as `null`, as is always the case for a YouTube video.
- Text is filled in if the input is empty or still has the text that came with the previous video. Text written by the user is never replaced.
- When a video file is [replaced](https://sveltiacms.app/docs/fields/image#updating-an-image) with another one, the size and duration are updated in the entries using it.
- With the `multiple` option, the value is an array of objects, and the field works like a [List](https://sveltiacms.app/docs/fields/list) field.
- You can add the option to a field that [already has content](https://sveltiacms.app/docs/fields/image#existing-entries). A video saved as a string is still read, and it’s saved as an object the next time the entry is saved.
- If [i18n](https://sveltiacms.app/docs/i18n) is enabled for the field, the text properties [can be translated](https://sveltiacms.app/docs/fields/image#localization) even if the video itself is the same in every locale.

### File Size

Videos are large, and a Git repository keeps every version of every file it has ever held. Committing videos can quickly make your repository slow to clone and build, and a Git host may refuse a large file outright: GitHub, for example, rejects files over 100 MB.

- Set the [`max_file_size`](https://sveltiacms.app/docs/media/features#file-size-limits) option to stop large uploads.
- For anything but short clips, use a [cloud storage provider](https://sveltiacms.app/docs/media/cloud), or host videos on a service like YouTube.
- To turn off uploading to the repository for a field, see [Disabling Internal Media Storage for a Field](https://sveltiacms.app/docs/media/internal/folders#disabling-internal-media-storage-for-a-field).

### YouTube Videos

The Select Video dialog has a **YouTube** location, where users can paste a link to a video or [search for one](#searching-youtube). Pasting a link needs no API key or configuration.

The following can be pasted, into either this location or the URL input:

- a video page link, such as `https://www.youtube.com/watch?v=…` or `https://youtu.be/…`
- a Shorts or live stream link
- an embed URL or embed code
- an 11-character video ID (in the YouTube location only)

In the YouTube location, the video is looked up first. It can’t be selected if it doesn’t exist, is private or can’t be embedded.

A link to a playlist itself is not supported, only [a video within one](#playlists-and-start-times). To embed playlists, use a [String](https://sveltiacms.app/docs/fields/string) field, which previews a playlist URL.

#### Output Formats

Use the `format` option to choose what’s saved. Whatever the user pastes is converted to that format.

| `format` | Saved value |
| --- | --- |
| `url` | `https://www.youtube.com/watch?v=VIDEO_ID` |
| `embed_url` | `https://www.youtube-nocookie.com/embed/VIDEO_ID` |
| `id` | `VIDEO_ID` |
| `embed_code` | `<iframe …></iframe>` loading the embed URL |

The `embed_code` value looks like this, on one line:

```html
<iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/VIDEO_ID" title="YouTube video player" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
```

Changing `format` doesn’t rewrite saved entries. The CMS reads all four formats regardless of the option, so existing values keep working, but your templates may see a mix of them.

**Warning**

An embed code has to be output without HTML escaping, e.g. with the `safe` filter in many template languages. Whoever can edit the content files can then put any HTML on your pages, so only use `embed_code` if you trust your editors. The CMS itself never renders a stored embed code; it only reads the video ID from it.

#### Playlists and Start Times

If a pasted link has a playlist or a start time, it’s kept, except in the `id` format. For example, `https://youtu.be/VIDEO_ID?list=PLAYLIST_ID&t=90` is saved like this:

| `format` | Saved value |
| --- | --- |
| `url` | `https://www.youtube.com/watch?v=VIDEO_ID&list=PLAYLIST_ID&t=90s` |
| `embed_url` | `https://www.youtube-nocookie.com/embed/VIDEO_ID?list=PLAYLIST_ID&start=90` |
| `id` | `VIDEO_ID` |
| `embed_code` | `<iframe …></iframe>` loading the embed URL |

With a playlist, the embedded player starts with the linked video and continues with the rest of the playlist.

#### Using Values in Templates

A Video field can hold a file path, a URL or a YouTube value, so your template needs to tell them apart. With the default `url` format, a YouTube video is a value starting with `https://www.youtube.com/watch?v=`, which a file path never does:

```js
const youTubeId = video.match(/^https:\/\/www\.youtube\.com\/watch\?v=([\w-]{11})/)?.[1];
const src = youTubeId ? `https://www.youtube-nocookie.com/embed/${youTubeId}` : video;
// Render an <iframe> if `youTubeId` is set, or a <video> otherwise
```

This drops any [playlist and start time](#playlists-and-start-times). If your site needs them, use the `embed_url` format, which works as the `src` of an `<iframe>` as is.

Use `url` unless you have a reason not to. The `id` format suits a field that only takes [YouTube videos](#youtube-only), because a bare ID is hard to tell from a relative file path.

#### Searching YouTube

Users can search for videos after entering a [YouTube Data API v3](https://developers.google.com/youtube/v3/getting-started) key, which is free to get. A search starts when they press Enter or click the Search button. YouTube’s strict safe search is always on.

To get a key:

1. Create or select a project in the [Google Cloud console](https://console.cloud.google.com/).
2. Enable the [YouTube Data API v3](https://console.cloud.google.com/apis/library/youtube.googleapis.com) for the project.
3. On the [Credentials](https://console.cloud.google.com/apis/credentials) page, select **Create credentials** and then **API key**.
4. [Restrict the key](https://cloud.google.com/docs/authentication/api-keys) to the YouTube Data API v3 and to your CMS’s website.

Enter the key in the YouTube location of the Select Video dialog, or under **YouTube API Key** in the Assets panel of the Settings dialog. It’s stored in the browser’s local storage, so it only has to be entered once per browser. With [Sveltia CMS Additions](https://sveltiacms.app/docs/additions), an admin can enter it once in the [Credentials](https://sveltiacms.app/docs/additions/administration#credentials) section of the Administration page instead.

By default, each Google Cloud project can make 100 searches a day. The quota is shared by everyone using keys of the same project, and Load More counts as another search. Once it’s used up, users can still paste links. Results are kept in memory for up to 24 hours, or until you reload the page, so repeating a recent search usually doesn’t count.

#### Disabling YouTube

Set `youtube` to `false`, either for one field or in the top-level `media_libraries` option:

```yaml YAML
media_libraries:
  youtube: false
```

```toml TOML
[media_libraries]
youtube = false
```

```json JSON
{
  "media_libraries": {
    "youtube": false
  }
}
```

```js JavaScript
{
  media_libraries: {
    youtube: false,
  },
}
```

### Stock Videos

The Select Video dialog also lists free videos from Pexels, Pixabay and Wikimedia Commons. By default, the selected video is downloaded and saved in your repository, so mind the [file size](#file-size). See [Stock Videos](https://sveltiacms.app/docs/integrations/stock-photos#stock-videos) for details, including how to link to a video instead.

### Videos in the Body

The toolbar of the [RichText](https://sveltiacms.app/docs/fields/richtext) field has no video button. To let users put videos in the body, create a [custom editor component](https://sveltiacms.app/docs/api/editor-components) with a Video field. The following component stores an HTML `<video>` element, which works in most Markdown:

```js
CMS.registerEditorComponent({
  id: 'video-file',
  label: 'Video',
  icon: 'movie',
  fields: [
    {
      name: 'src',
      label: 'Video',
      widget: 'video',
      // A YouTube link doesn’t play in a `<video>` element
      media_libraries: { youtube: false },
    },
  ],
  pattern: /^<video src="(?<src>[^"]*)" controls><\/video>$/m,
  toBlock: ({ src }) => `<video src="${src}" controls></video>`,
  toPreview: ({ src }) => `<video src="${src}" controls></video>`,
});
```

For YouTube videos, give the component’s field the `id` format and output what your site generator expects, such as Hugo’s `youtube` shortcode.

### Examples

#### Basic Video Field

```yaml YAML
- name: video
  label: Video
  widget: video
```

```toml TOML
[[fields]]
name = "video"
label = "Video"
widget = "video"
```

```json JSON
{
  "fields": [
    {
      "name": "video",
      "label": "Video",
      "widget": "video"
    }
  ]
}
```

```js JavaScript
{
  fields: [
    {
      name: 'video',
      label: 'Video',
      widget: 'video',
    },
  ],
}
```

Output examples for an uploaded file:

```yaml YAML
video: /uploads/intro.mp4
```

```toml TOML
video = "/uploads/intro.mp4"
```

```json JSON
{
  "video": "/uploads/intro.mp4"
}
```

And for a YouTube video:

```yaml YAML
video: https://www.youtube.com/watch?v=dQw4w9WgXcQ
```

```toml TOML
video = "https://www.youtube.com/watch?v=dQw4w9WgXcQ"
```

```json JSON
{
  "video": "https://www.youtube.com/watch?v=dQw4w9WgXcQ"
}
```

#### YouTube Only

To take only YouTube videos and save their IDs, turn off the internal media storage and stock videos, and check the value with the [`pattern`](https://sveltiacms.app/docs/field-options#pattern) option, as the URL input still accepts other URLs. If you use a [cloud storage provider](https://sveltiacms.app/docs/media/cloud), it’s still offered.

```yaml YAML
- name: youtube_id
  label: YouTube Video
  widget: video
  pattern: ['^[\w-]{11}$', 'Select a YouTube video']
  media_libraries:
    default: false
    stock_assets: false
    youtube:
      format: id
```

```toml TOML
[[fields]]
name = "youtube_id"
label = "YouTube Video"
widget = "video"
pattern = ['^[\w-]{11}$', "Select a YouTube video"]

[fields.media_libraries]
default = false
stock_assets = false

[fields.media_libraries.youtube]
format = "id"
```

```json JSON
{
  "fields": [
    {
      "name": "youtube_id",
      "label": "YouTube Video",
      "widget": "video",
      "pattern": ["^[\\w-]{11}$", "Select a YouTube video"],
      "media_libraries": {
        "default": false,
        "stock_assets": false,
        "youtube": {
          "format": "id"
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
      name: 'youtube_id',
      label: 'YouTube Video',
      widget: 'video',
      pattern: [/^[\w-]{11}$/, 'Select a YouTube video'],
      media_libraries: {
        default: false,
        stock_assets: false,
        youtube: {
          format: 'id',
        },
      },
    },
  ],
}
```

Output example:

```yaml YAML
youtube_id: dQw4w9WgXcQ
```

```toml TOML
youtube_id = "dQw4w9WgXcQ"
```

```json JSON
{
  "youtube_id": "dQw4w9WgXcQ"
}
```

Source: https://sveltiacms.app/docs/fields/video
