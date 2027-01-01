# Data Output

How content is written to files: data output options and conventions, empty values and Markdown output, plus re-saving all content or checking it in a script or CI job after a configuration change. For the configuration file itself, see `config.md`.

Generated from the Sveltia CMS documentation. Do not edit by hand.

## Data Output

Content in Sveltia CMS is stored in static files, which can be in various formats such as Markdown, YAML, TOML or JSON. The format used for storing content can be configured on a per-collection basis.

In most cases, you don’t need to worry about the details of data output. Sveltia CMS and the tools that consume your content, like your frameworks, static site generators (SSGs) or parser libraries, handle it seamlessly. However, understanding how data is output can help you avoid unexpected issues, especially when using strict type validations or manually editing data files.

### File Formats

#### Standard Formats

Sveltia CMS supports the following data output formats for content files out of the box:

- Markdown with YAML, TOML or JSON front matter
- YAML
- TOML
- JSON
- Raw text files, such as plain text, JSON, XML or CSV files

To customize the format for each collection, see the [Entry Collection File Formats](https://sveltiacms.app/docs/collections/entries/formats) and [File Collection](https://sveltiacms.app/docs/collections/files#file-format-and-extension) documentation.

#### Custom Formats

Sveltia CMS allows you to define custom data output formats using the API. You can create your own format handlers to meet specific requirements for your project. For more information on how to create custom formats, please refer to the [Custom File Formats API reference](https://sveltiacms.app/docs/api/file-formats).

### How Data Is Saved

The following pages explain what ends up in your files:

- [Conventions](https://sveltiacms.app/docs/data-output/conventions): field order, whitespace, format-specific rules, and exceptions for the `body` and List fields
- [Empty and Unset Values](https://sveltiacms.app/docs/data-output/empty-values): what’s saved for an optional field without a value
- [Markdown Syntax](https://sveltiacms.app/docs/data-output/markdown): the Markdown style the rich text editor writes
- [Re-saving All Content](https://sveltiacms.app/docs/data-output/re-saving): how to apply a configuration change to all your files at once

### Controlling Data Output

You can control data output, including JSON and YAML formatting, with the `output` option at the root level of the configuration file. Here are the default options:

```yaml YAML
output:
  omit_empty_optional_fields: false
  unset_optional_fields: false
  encode_file_path: false # true to URL-encode file paths for File/Image fields
  json:
    indent_style: space # or tab
    indent_size: 2
  yaml:
    quote: none # or single or double
    indent_size: 2
    indent_sequences: true # false for compact style
    block_quote: true # or literal, folded or false
```

```toml TOML
[output]
omit_empty_optional_fields = false
unset_optional_fields = false
encode_file_path = false # true to URL-encode file paths for File/Image fields
[output.json]
indent_style = "space" # or "tab"
indent_size = 2
[output.yaml]
quote = "none" # or "single" or "double"
indent_size = 2
indent_sequences = true # false for compact style
block_quote = true # or "literal", "folded" or false
```

```json JSON
{
  "output": {
    "omit_empty_optional_fields": false,
    "unset_optional_fields": false,
    "encode_file_path": false,
    "json": {
      "indent_style": "space",
      "indent_size": 2
    },
    "yaml": {
      "quote": "none",
      "indent_size": 2,
      "indent_sequences": true,
      "block_quote": true
    }
  }
}
```

```js JavaScript
{
  output: {
    omit_empty_optional_fields: false,
    unset_optional_fields: false,
    encode_file_path: false,
    json: {
      indent_style: 'space',
      indent_size: 2,
    },
    yaml: {
      quote: 'none',
      indent_size: 2,
      indent_sequences: true,
      block_quote: true,
    },
  },
}
```

#### General Options

| Option | Default | Description |
| --- | --- | --- |
| `omit_empty_optional_fields` | `false` | Whether to leave out fields with `required: false` and an empty value from data output. See [Empty Values](https://sveltiacms.app/docs/data-output/empty-values#empty-values). |
| `unset_optional_fields` | `false` | Whether an optional field can be left without a property in the entry. See [Unset Values](https://sveltiacms.app/docs/data-output/empty-values#unset-values). |
| `encode_file_path` | `false` | Whether to URL-encode the file path in File and Image fields, e.g. `Hello World (1).webp` becomes `Hello%20World%20%281%29.webp`. |
| `json` | — | [JSON options](#json-options). |
| `yaml` | — | [YAML options](#yaml-options). |

Leave `encode_file_path` off in most cases. A File or Image field should hold the original file path, and web-specific encoding is best done in your front-end code. Turn it on only if a path with special characters, such as spaces and parentheses, must be URL-encoded in the data.

#### JSON Options

| Option | Default | Description |
| --- | --- | --- |
| `indent_style` | `space` | The indent style: `space` or `tab`. |
| `indent_size` | `2` for `space`, `1` for `tab` | The number of spaces or tabs per indent level. |

#### YAML Options

| Option | Default | Description |
| --- | --- | --- |
| `quote` | `none` | The quote type for string values. `none` leaves strings unquoted unless quotes are required, while `single` and `double` wrap them in single or double quotes. |
| `indent_size` | `2` | The number of spaces per indent level. |
| `indent_sequences` | `true` | Whether to indent block sequences under their key. Set it to `false` for the compact style. |
| `block_quote` | `true` | How to write a string with line breaks when `quote` is `none`: `true` or `literal`, `folded` or `false`. See [Multi-Line Strings in YAML](#multi-line-strings-in-yaml). |

#### Multi-Line Strings in YAML

The `block_quote` option for YAML controls how a string with line breaks is written. It only applies when `quote` is `none`. With `single` or `double`, multi-line strings are quoted like any other string.

- `true` or `literal` (default): a literal block scalar (`|`), which keeps line breaks as they are.
- `folded`: a folded block scalar (`>`). A single line break in a folded scalar is read as a space, so each line break in the value is written as a blank line. Long lines still aren’t wrapped, as [string folding](https://sveltiacms.app/docs/data-output/conventions#yaml) is disabled.
- `false`: a quoted string, with a blank line for each line break. It’s single-quoted, unless the string contains a single quote, in which case it’s double-quoted.

For example, a value with two paragraphs is written as follows:

```yaml true
about: |-
  First paragraph.

  Second paragraph.
```

```yaml folded
about: >-
  First paragraph.


  Second paragraph.
```

```yaml false
about: 'First paragraph.


  Second paragraph.'
```

The block chomping indicator after `|` or `>` can’t be configured, because it depends on the value: `-` if the value has no trailing line break, no indicator if it has one, and `+` if it has more.

Source: https://sveltiacms.app/docs/data-output

---

## Data Output Conventions

Sveltia CMS follows the conventions below when it saves an entry. Some of them can be changed with the [output options](https://sveltiacms.app/docs/data-output#controlling-data-output). For optional fields without a value, see [Empty and Unset Values](https://sveltiacms.app/docs/data-output/empty-values). For the output of the rich text editor, see [Markdown Syntax](https://sveltiacms.app/docs/data-output/markdown).

### General Conventions

- **Field Order**: Fields are saved as key-value pairs in the order they are defined in the configuration, which keeps Git diffs clean and consistent. Some [exceptions](#understanding-exceptions) apply.
- **Line Breaks**: Line breaks are LF (`\n`) across all formats. A newline is added at the end of the file to prevent unnecessary changes.
- **Time Format**: A standard time is formatted as `HH:mm:ss` instead of `HH:mm` for better framework compatibility, including Hugo.

#### Whitespace

Unnecessary whitespace in string values is automatically removed when an entry is saved. No configuration option is required for this behavior.

- [Code](https://sveltiacms.app/docs/fields/code) field values are saved as they are, because any whitespace, such as the indentation of the first line or a final newline, can be significant in code.
- [Text](https://sveltiacms.app/docs/fields/text), [Markdown](https://sveltiacms.app/docs/fields/markdown) and [rich text](https://sveltiacms.app/docs/fields/richtext) field values keep their leading whitespace, such as the indentation of a code block on the first line. Only trailing whitespace is removed.
- Leading and trailing whitespace is removed from any other string value.

#### Existing Data

Values the CMS reads from an existing file are written back unchanged unless they are edited:

- Object keys containing a dot, such as `example.com` in a [KeyValue](https://sveltiacms.app/docs/fields/keyvalue) field or in data not covered by the configuration, are kept as they are rather than being split into nested objects.
- Object keys that look like numbers, such as `2024`, stay object keys rather than turning the object into a list.
- Integers too large for JavaScript to represent exactly (beyond 2<sup>53</sup>, such as a 19-digit ID) are written back exactly as they appear in the file.
- Floats that are whole numbers, such as `10.0` or `1e3`, stay floats rather than becoming integers like `10`. This way, tools that tell the two apart, such as Hugo’s `eq`, see the same type. This applies to YAML, JSON and TOML.
- Native TOML dates and times, such as `2024-01-01T10:00:00Z` or `12:30:00`, are written back as they appear in the file. This applies to any field, not just DateTime fields, and to data not covered by the configuration.

Formatting details, such as the quote style of a YAML string, aren’t kept. Neither are comments, except those at the top of a YAML or TOML file. See [YAML](#yaml) and [TOML](#toml) for details.

### Format-Specific Conventions

#### YAML

- **Indentation**: 2 spaces by default. Sequences are indented under their key. Both are configurable in the [output options](https://sveltiacms.app/docs/data-output#controlling-data-output).
- **Line Width**: Long strings aren’t wrapped, as string folding (maximum line width) is disabled for better framework compatibility.
- **Quoting**: Strings can be unquoted, single-quoted or double-quoted (configurable). Even when unquoted, a string that a YAML 1.1 parser would read as a boolean or a number is always quoted. This way, tools still using YAML 1.1, such as Jekyll and older Hugo releases, read it as a string. This covers:
  - values like `yes`, `no`, `on`, `off`, `y` and `n` in any of their usual capitalizations
  - numbers with underscores or commas, like `1_000`
  - sexagesimal numbers like `1:20`, which a YAML 1.1 parser reads as `80`

  Dates aren’t quoted, so they are still read as dates.

- **Multi-Line Strings**: A string with line breaks is written as a literal block scalar (`|`) by default (configurable). See [Multi-Line Strings in YAML](https://sveltiacms.app/docs/data-output#multi-line-strings-in-yaml) for details.
- **Special Line Breaks**: The Unicode characters U+0085, U+2028 and U+2029 are written as escape sequences in a double-quoted string, because YAML 1.1 parsers take them as line breaks while newer ones don’t.
- **Comments**: When an entry is saved, comments at the top of an existing file or front matter block are kept, as long as a blank line separates them from the first key. Other comments aren’t kept, because the CMS writes the whole file from the entry data. To add a comment before a field, use the [`comment` field option](https://sveltiacms.app/docs/field-options#comment).

  ```yaml
  # Kept
  # Also kept

  # Not kept: directly above the first key
  title: Hello
  ```

#### TOML

- **Comments**: As with YAML, when an entry is saved, comments at the top of an existing file or front matter block are kept, as long as a blank line separates them from the first key or table. Other comments aren’t kept, and the `comment` field option isn’t supported.
- **Empty List Items**: TOML has no `null` value, so an empty item in a list, such as a cleared optional [Number field](https://sveltiacms.app/docs/fields/number) in a simple list, is left out of a TOML file or TOML front matter. YAML and JSON keep it as `null`.
- **DateTime Values**: DateTime field values in ISO 8601 format are stored in native date/time format instead of quoted strings. This applies to TOML files and TOML front matter, including entries with TOML front matter in a collection using the `frontmatter` format. It doesn’t apply if the field has a custom `format` option. A value that isn’t a valid date or time, such as `TBD`, is kept as a string.

#### JSON

- **Indentation**: 2 spaces by default. The indent style (spaces or tabs) and size are configurable in the [output options](https://sveltiacms.app/docs/data-output#controlling-data-output).

### Understanding Exceptions

Content is generally saved as key-value pairs in a file, where the key is the field name and the value is the field value. However, there are some exceptions you should be aware of.

#### The `body` Field

If the format is front matter, the `body` field is saved outside of the front matter block:

```markdown
---
title: My Post
date: 2025-01-01
---

This is the body of my post.
```

instead of

```yaml
---
title: My Post
date: 2025-01-01
body: This is the body of my post.
---
```

If there is only the `body` field, the front matter block is omitted altogether:

```markdown
This is the body of my post.
```

This behavior can be configured using the [`body_field` option](https://sveltiacms.app/docs/collections/entries/formats#body-field-for-front-matter-formats) for collections and collection files.

When i18n is enabled with the `single_file` structure, this behavior doesn’t apply at all. In this case, the `body` field is saved as part of key-value pairs under each locale in the front matter block:

```yaml
---
en:
  title: My Post
  date: 2025-01-01
  body: This is the body of my post.
fr:
  title: Mon article
  date: 2025-01-01
  body: C’est le corps de mon article.
---
```

#### List Field

There are two exceptional cases for the List field:

##### `field` vs. `fields` Option

When the `fields` (plural) option is used, each item is saved as an object with key-value pairs. For example, the following configuration:

```yaml YAML
- name: images
  label: Images
  widget: list
  fields:
    - { name: image, label: Image, widget: image }
```

```toml TOML
[[fields]]
name = "images"
label = "Images"
widget = "list"
[[fields.fields]]
name = "image"
label = "Image"
widget = "image"
```

```json JSON
{
  "fields": [
    {
      "name": "images",
      "label": "Images",
      "widget": "list",
      "fields": [
        { "name": "image", "label": "Image", "widget": "image" }
      ]
    }
  ]
}
```

```js JavaScript
{
  fields: [
    {
      name: "images",
      label: "Images",
      widget: "list",
      fields: [
        { name: "image", label: "Image", widget: "image" },
      ],
    },
  ],
}
```

will produce the output:

```yaml YAML
images:
  - image: https://example.com/image1.jpg
  - image: https://example.com/image2.jpg
```

```toml TOML
[[images]]
image = "https://example.com/image1.jpg"
[[images]]
image = "https://example.com/image2.jpg"
```

```json JSON
{
  "images": [
    { "image": "https://example.com/image1.jpg" },
    { "image": "https://example.com/image2.jpg" }
  ]
}
```

On the other hand, when the `field` (singular) option is used, the `name` property is omitted from the output.

```yaml YAML
- name: images
  label: Images
  widget: list
  field: { name: image, label: Image, widget: image }
```

```toml TOML
[[fields]]
name = "images"
label = "Images"
widget = "list"
[fields.field]
name = "image"
label = "Image"
widget = "image"
```

```json JSON
{
  "fields": [
    {
      "name": "images",
      "label": "Images",
      "widget": "list",
      "field": { "name": "image", "label": "Image", "widget": "image" }
    }
  ]
}
```

```js JavaScript
{
  fields: [
    {
      name: "images",
      label: "Images",
      widget: "list",
      field: { name: "image", label: "Image", widget: "image" },
    },
  ],
}
```

The output will be:

```yaml YAML
images:
  - https://example.com/image1.jpg
  - https://example.com/image2.jpg
```

```toml TOML
images = ["https://example.com/image1.jpg", "https://example.com/image2.jpg"]
```

```json JSON
{
  "images": ["https://example.com/image1.jpg", "https://example.com/image2.jpg"]
}
```

##### `root` Option

When the [`root` option](https://sveltiacms.app/docs/fields/list#top-level-list) is set to `true`, the List field is saved as a top-level list without a field name:

```yaml YAML
- name: John Doe
  id: 12345
- name: Jane Smith
  id: 67890
```

```json JSON
[
  { "name": "John Doe", "id": 12345 },
  { "name": "Jane Smith", "id": 67890 }
]
```

instead of

```yaml YAML
members:
  - name: John Doe
    id: 12345
  - name: Jane Smith
    id: 67890
```

```json JSON
{
  "members": [
    { "name": "John Doe", "id": 12345 },
    { "name": "Jane Smith", "id": 67890 }
  ]
}
```

This `root` option doesn’t work with the TOML format, as TOML doesn’t support top-level arrays.

Source: https://sveltiacms.app/docs/data-output/conventions

---

## Empty and Unset Values

An optional field without a value can be saved as an empty value, omitted or left without a property. This page explains the default behavior and the two options that change it.

### Empty Values

Sveltia CMS saves proper values for all fields, such as an empty string, an empty array or `null`, instead of omitting them. This differs from Netlify/Decap CMS, which often omits optional and empty fields.

- `required: false` makes data input optional, but doesn’t make data output optional.
- To omit empty optional fields from data output, use `omit_empty_optional_fields: true` in the [output options](https://sveltiacms.app/docs/data-output#controlling-data-output). This is useful if you have data type validations that expect `undefined`.
- That option never omits a List item. An item whose subfields are all empty is kept as an empty object (`{}`), so the other items keep their positions.

If your site needs to tell a missing property apart from an empty value, see [Unset Values](#unset-values).

### Unset Values

Set the `unset_optional_fields` [output option](https://sveltiacms.app/docs/data-output#controlling-data-output) to `true` to let an optional field, with `required: false`, have no property at all. Use it when a missing property means something different from an empty one, e.g. on a Hugo site that uses `merge` to inherit values.

```yaml YAML
output:
  unset_optional_fields: true
collections:
  - name: posts
    folder: content/posts
    fields:
      - { name: title, label: Title }
      - { name: subtitle, label: Subtitle, required: false }
      - { name: featured, label: Featured, widget: boolean, required: false }
      - { name: comments, label: Comments, widget: boolean, required: false, default: true }
```

```toml TOML
[output]
unset_optional_fields = true

[[collections]]
name = "posts"
folder = "content/posts"
fields = [
  { name = "title", label = "Title" },
  { name = "subtitle", label = "Subtitle", required = false },
  { name = "featured", label = "Featured", widget = "boolean", required = false },
  { name = "comments", label = "Comments", widget = "boolean", required = false, default = true },
]
```

```json JSON
{
  "output": {
    "unset_optional_fields": true
  },
  "collections": [
    {
      "name": "posts",
      "folder": "content/posts",
      "fields": [
        { "name": "title", "label": "Title" },
        { "name": "subtitle", "label": "Subtitle", "required": false },
        { "name": "featured", "label": "Featured", "widget": "boolean", "required": false },
        { "name": "comments", "label": "Comments", "widget": "boolean", "required": false, "default": true }
      ]
    }
  ]
}
```

```js JavaScript
{
  output: {
    unset_optional_fields: true,
  },
  collections: [
    {
      name: 'posts',
      folder: 'content/posts',
      fields: [
        { name: 'title', label: 'Title' },
        { name: 'subtitle', label: 'Subtitle', required: false },
        { name: 'featured', label: 'Featured', widget: 'boolean', required: false },
        { name: 'comments', label: 'Comments', widget: 'boolean', required: false, default: true },
      ],
    },
  ],
}
```

With this configuration, a new entry with only a title entered is saved as follows. Without the option, it would also have `subtitle: ''` and `featured: false`.

```yaml YAML
title: Hello
comments: true
```

```toml TOML
title = "Hello"
comments = true
```

```json JSON
{
  "title": "Hello",
  "comments": true
}
```

With the option enabled:

- An optional property missing from an existing entry stays missing when the entry is saved.
- A new entry, object or List item only gets the optional fields that have a `default` value.
- An optional field with no property, other than an Object field, shows “Not set” with a **Set Value** button, and is left out of the Preview Pane. The button fills in the `default` value, or an empty one if there’s none.
- To remove a property again, choose **Unset** from the field menu. There’s no command to unset all fields at once.
- Once a field has a value, an empty string or `false` is saved like any other.

A `null` already in a file is kept, and some empty values are still saved as `null`:

- A [Number](https://sveltiacms.app/docs/fields/number) field that’s set but left empty
- An optional [Object field](https://sveltiacms.app/docs/fields/object) after you uncheck the box that added it. Choose **Unset** to remove the property instead.

Some values can’t be left unset:

- List items, which can only be removed
- Compute, Hidden and UUID fields
- DateTime fields with the `auto_now` option
- Number fields with the `auto_increment` option
- Fields within [editor components](https://sveltiacms.app/docs/api/editor-components) in the rich text editor
- The source of an [Image](https://sveltiacms.app/docs/fields/image#image-properties) or [Video](https://sveltiacms.app/docs/fields/video#video-properties) field with properties, although the field as a whole can be unset
- Properties of an [SEO field](https://sveltiacms.app/docs/fields/seo) other than booleans, which are always left out while empty

An object or List item that’s there but has all its subfields unset is saved as an empty object (`{}`).

The option differs from `omit_empty_optional_fields`, which decides what’s saved based on the value alone:

| | `omit_empty_optional_fields` | `unset_optional_fields` |
| --- | --- | --- |
| What’s left out | Any optional field with an empty value | Only fields that have never been given a value or have been unset |
| Empty string | Left out | Saved |
| Missing property in an existing file | Gets a `default` or empty value, and is left out only if that value is empty | Stays missing, and is shown as “Not set” |
| Editor UI | No change | **Set Value** button and **Unset** menu item |

If you enable both, empty values are still left out, so an empty string entered in a field isn’t saved.

#### Adding Fields on Demand

A long form gets cluttered if every optional field shows “Not set”. Add `on_demand: true` to an optional field to keep it out of the form until it’s needed.

An unset field with the option is listed in the **Add Field** menu at the end of its field list. It appears in its configured position once an editor adds it. In the example below, the alt text and width are left out of the form at first:

```yaml YAML
output:
  unset_optional_fields: true
collections:
  - name: posts
    folder: content/posts
    fields:
      - { name: title, label: Title }
      - name: image
        label: Image
        widget: object
        fields:
          - { name: src, label: Source, widget: image }
          - { name: alt, label: Alt Text, required: false, on_demand: true }
          - { name: width, label: Width, widget: number, required: false, on_demand: true }
```

```toml TOML
[output]
unset_optional_fields = true

[[collections]]
name = "posts"
folder = "content/posts"

[[collections.fields]]
name = "title"
label = "Title"

[[collections.fields]]
name = "image"
label = "Image"
widget = "object"
fields = [
  { name = "src", label = "Source", widget = "image" },
  { name = "alt", label = "Alt Text", required = false, on_demand = true },
  { name = "width", label = "Width", widget = "number", required = false, on_demand = true },
]
```

```json JSON
{
  "output": {
    "unset_optional_fields": true
  },
  "collections": [
    {
      "name": "posts",
      "folder": "content/posts",
      "fields": [
        { "name": "title", "label": "Title" },
        {
          "name": "image",
          "label": "Image",
          "widget": "object",
          "fields": [
            { "name": "src", "label": "Source", "widget": "image" },
            { "name": "alt", "label": "Alt Text", "required": false, "on_demand": true },
            { "name": "width", "label": "Width", "widget": "number", "required": false, "on_demand": true }
          ]
        }
      ]
    }
  ]
}
```

```js JavaScript
{
  output: {
    unset_optional_fields: true,
  },
  collections: [
    {
      name: 'posts',
      folder: 'content/posts',
      fields: [
        { name: 'title', label: 'Title' },
        {
          name: 'image',
          label: 'Image',
          widget: 'object',
          fields: [
            { name: 'src', label: 'Source', widget: 'image' },
            { name: 'alt', label: 'Alt Text', required: false, on_demand: true },
            { name: 'width', label: 'Width', widget: 'number', required: false, on_demand: true },
          ],
        },
      ],
    },
  ],
}
```

If an editor only adds the alt text, the entry is saved without a `width` property:

```yaml YAML
title: Hello
image:
  src: /images/hello.jpg
  alt: A handwritten greeting
```

```toml TOML
title = "Hello"

[image]
src = "/images/hello.jpg"
alt = "A handwritten greeting"
```

```json JSON
{
  "title": "Hello",
  "image": {
    "src": "/images/hello.jpg",
    "alt": "A handwritten greeting"
  }
}
```

- The menu is available for entries, [field groups](https://sveltiacms.app/docs/field-groups), [Object](https://sveltiacms.app/docs/fields/object) fields and [List](https://sveltiacms.app/docs/fields/list) items. Each one lists only its own fields.
- A field that has a value, including a `default` in a new entry, is shown like any other.
- To send a field back to the menu, choose **Unset** from the field menu.
- A field hidden by its [`condition`](https://sveltiacms.app/docs/conditional-fields) isn’t listed until the condition is met.
- An unset field that is also [read-only](https://sveltiacms.app/docs/field-options#readonly) isn’t shown or listed, since no one could fill it in.
- An Object field with [variable types](https://sveltiacms.app/docs/fields/object#variable-type) still needs a type after it’s added. It’s saved as `null` if no type is selected.

Using the option is a configuration error if:

- `unset_optional_fields` isn’t enabled
- the field is required, i.e. `required` is neither `false` nor an array of locale codes
- the field can’t be left unset, as listed in [Unset Values](#unset-values), or is a property of an Image or SEO field
- the field is the single subfield of a List field, given with the `field` option

Source: https://sveltiacms.app/docs/data-output/empty-values

---

## Markdown Syntax

Due to the underlying [Lexical framework](https://lexical.dev/) used in Sveltia CMS, the following Markdown conventions are applied to the output of the [rich text editor](https://sveltiacms.app/docs/fields/richtext).

### Markdown Style

- **Indentation**: 4 spaces for nested lists and code blocks instead of 2 spaces.
- **Unordered List Markers**: A list keeps the markers it was written or typed with, like asterisks (`*`) or plus signs (`+`). Hyphens (`-`) are used for any other unordered list or task list, like one created from the toolbar or pasted from a web page.
- **Task List Items**: A checked task list item is written with a lowercase `x`, like `- [x] item`, even if it was written with an uppercase `X`.
- **Bold Text**: Double asterisks (`**`) are used for bold text instead of double underscores (`__`).
- **Italic Text**: Underscores (`_`) are used for italics instead of asterisks (`*`), except within a word, like `a*b*c`, where underscores don’t work.
- **Headings**: Hash signs (`#`) are used for headings. Headings underlined with `===` or `---` are converted to this style.
- **Code Blocks**: Backticks (`` ` ``) are used to fence new code blocks. A code block already in the content keeps its fence, such as tildes (`~~~`), and isn’t given a language if it has none.
- **Tables**: The delimiter row is written with three hyphens for each column, like `| --- |`. The column alignment is kept, so `:-:` becomes `:---:`.
- **Horizontal Rules**: Three asterisks (`***`) are used for horizontal rules instead of three hyphens (`---`).
- **Line Breaks**: A line break added in the editor is a soft line break (a single line break). Hard line breaks (two or more spaces, escaped line breaks `\` or HTML `<br>` tags) already in the content are kept. In your framework, you may need to [enable the appropriate option](https://sveltiacms.app/docs/how-tos#rendering-soft-line-breaks-as-hard-line-breaks-in-markdown) to render soft line breaks as hard line breaks.
- **Tight Lists**: Blank lines between list items are removed, so a loose list becomes a tight one.
- **Escapes**: Backslash escapes that aren’t needed are removed, like the one in `snake\_case`. So are the ones before square brackets (`\[`, `\]`) and angle brackets (`\<`, `\>`), unless the text would become a link or an HTML tag without them.
- **Character References**: Numeric character references, like `&#169;`, are written as the characters they stand for, like `©`. Named ones, like `&copy;`, are kept.

### Unsupported Syntax

The rich text editor doesn’t support some Markdown syntax. You can still edit content that uses it, but it’s changed as follows once the content is saved in the rich text mode. To keep such content as is, edit it in the `raw` mode instead:

- **Adjacent Lists**: Consecutive lists that only differ in their markers, like a `-` list followed by a `*` list, are merged into one list.
- **Formatting Across Links**: Bold, italic or strikethrough text that spans a link and other text, like `**[text](url) more**`, is split at the link, like `**[text](url)** **more**`. Formatting around a whole link, like `**[text](url)**`, is kept as it is.

### Syntax Kept as Text

Some other syntax the editor can’t edit as such is shown as text and saved as written, so it isn’t changed:

- **Blocks Within Block Quotes and List Items**: A block quote within another one, like `> > text`, a list, heading or code block within a block quote, and a block quote within a list item.
- **Ordered Lists with Parentheses**: An ordered list using a closing parenthesis, like `1)`. Use a period, like `1.`, to edit it as a list.
- **Single-Tilde Strikethrough**: Strikethrough with single tildes, like `~text~`. Use double tildes, like `~~text~~`, to edit it as strikethrough.
- **Abbreviation Definitions**: A line that defines an abbreviation, like `*[HTML]: HyperText Markup Language`, as supported by [kramdown](https://kramdown.gettalong.org/syntax.html#abbreviations) and some other Markdown parsers.
- **Links and Images with Liquid Code**: A link or an image whose URL has Liquid code with spaces, like `[Post]({% link _posts/2026-10-01-hello.md %})` or `![Logo]({{ site.baseurl }}/logo.png)`.

This only applies to syntax that’s already in the content. The same characters typed in the rich text mode are escaped, so they appear on your site as typed. To add such syntax, use the `raw` mode.

Source: https://sveltiacms.app/docs/data-output/markdown

---

## Re-saving All Content

A change to your configuration, such as a new field order or different [output options](https://sveltiacms.app/docs/data-output#controlling-data-output), only reaches a file when its entry is next saved. To apply it to all your content at once:

1. Enable [Developer Mode](https://sveltiacms.app/docs/ui#developer-mode).
2. In the same Developer tab of the Settings dialog, click **Re-save All Content**.
3. Check how many files will be updated in each collection, then click **Re-save**.

All entries, including those in file collections and singletons, are saved in a single commit of the [`resave` type](https://sveltiacms.app/docs/backends/commit-messages). Only the files whose text would change are included.

**Renaming, Removing or Adding Fields**

Re-saving doesn’t move the values of a renamed field to the new name, delete those of a removed field or add the default value of a new one. To do that, change the field in the [Configuration Editor](https://sveltiacms.app/docs/ui/config-editor#updating-your-content), which can update your content in the same commit.

The content itself stays as it is:

- DateTime fields with the `auto_now` option and [Compute fields](https://sveltiacms.app/docs/fields/compute#update-timing) aren’t updated, and `preSave` event hooks aren’t called.
- File paths and slugs don’t change.
- Text in RichText fields isn’t restyled. The one exception is [custom editor components](https://sveltiacms.app/docs/api/editor-components) in Markdown or MDX, which are written with the current output of their `toBlock` function. If a component’s `pattern` matches text that its `fromBlock` function doesn’t read, that text is dropped, as it is when the entry is saved in the editor. The browser console lists it before you confirm.

Some things to keep in mind:

- Most comments in your files are removed, as they are [whenever an entry is saved](https://sveltiacms.app/docs/data-output/conventions#existing-data).
- A file is left as it is if re-saving it would delete content the configuration no longer reads, such as a removed locale in a [single-file i18n](https://sveltiacms.app/docs/i18n) setup. The dialog says how many files are skipped, and the browser console says why.
- An editor component that can’t be rewritten safely is left as it is, and the browser console says which file it’s in. This happens when its values would be lost, or when its new output would change how the text around it is read. For example, Markdown directly below a block-level HTML element isn’t formatted, so add a blank line after the component and re-save again.
- [Read-only](https://sveltiacms.app/docs/collections/entries/operations#making-content-read-only) content is skipped.
- With [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial), the changes are written to the configured branch directly, and unpublished changes aren’t touched. The pull requests holding them may have merge conflicts afterwards.
- With a [local repository](https://sveltiacms.app/docs/workflows/local), if you have edited files outside the CMS, reload it first. Otherwise, those edits are overwritten.

The command isn’t available to users who can’t push to the branch, including [Open Authoring](https://sveltiacms.app/docs/workflows/open) contributors.

Source: https://sveltiacms.app/docs/data-output/re-saving

---

## Validating Content

When you change your configuration, existing files can stop matching it. For example, a field may become required, or an option may be removed from a Select field. Nobody notices until someone edits one of the entries, or the site build fails.

With the `validateContent` method, a script can check your files against the configuration beforehand, e.g. in a CI job that runs on every pull request. The method only reports errors and never changes a file.

### Overview

To check the content of an entry, use the `validateContent` method on the [`CMS` object](https://sveltiacms.app/docs/api#accessing-the-cms-object):

```js
const { valid, errors } = await CMS.validateContent({ config, collection, file, locale, data });
```

#### Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | object | — | The CMS [configuration](https://sveltiacms.app/docs/config-basics). It’s required unless the CMS is running. See [In a Running CMS](#in-a-running-cms). |
| `collection` | string | Required | The name of the collection, or `_singletons` for [singletons](https://sveltiacms.app/docs/collections/singletons). |
| `file` | string | — | The name of a file in a [file collection](https://sveltiacms.app/docs/collections/files), or of a singleton. It’s required for both. |
| `locale` | string | Default locale | The locale code of the content, if [internationalization](https://sveltiacms.app/docs/i18n) is enabled. |
| `data` | object | Required | The parsed content of the entry in one locale. The Markdown body of a file with front matter goes in `body`. |

`data` can hold `Date` objects, which some YAML and TOML parsers return. It can only be an array if the only field of the file is a List field with the [`root`](https://sveltiacms.app/docs/fields/list#root) option.

If your files keep all the locales [in one file](https://sveltiacms.app/docs/i18n), call the method for each locale with its part of the content.

#### Return Value

The method returns a Promise that resolves to an object with these properties:

| Property | Type | Description |
| --- | --- | --- |
| `valid` | boolean | `true` if there are no errors. |
| `errors` | array | The errors, each with a `keyPath`, a `type` and a `message`. |

`keyPath` is the [key path](https://sveltiacms.app/docs/api/validators#key-paths) of the field, such as `title` or `speakers.0.name`. It’s an empty string for an error about the whole entry. `message` is in English, or in the user’s language in a running CMS. `type` is one of the following:

| Type | Description |
| --- | --- |
| `valueMissing` | A required value is missing or empty. |
| `typeMismatch` | The value has the wrong type or format, e.g. text in a Number field, an invalid date or an invalid URL. |
| `optionMismatch` | The value isn’t one of the options of a Select field, or the item has an unknown [variable type](https://sveltiacms.app/docs/fields/list#variable-type). |
| `tooShort`, `tooLong` | The text is shorter than `minlength` or longer than `maxlength`. |
| `rangeUnderflow`, `rangeOverflow` | The number, date or number of items is below `min` or above `max`. |
| `patternMismatch` | The value doesn’t match the `pattern`. |
| `mapKeyDuplicate`, `mapKeyNumeric` | The key of a list item saved as a map is used twice, or is a whole number. |
| `customError` | A [custom validator](https://sveltiacms.app/docs/api/validators) reported the error. |

The Promise is rejected if the configuration is invalid, or if the collection, file or locale doesn’t exist.

### What Is Checked

The same [rules](https://sveltiacms.app/docs/field-validation) apply as in the Content Editor, including the [custom validators](https://sveltiacms.app/docs/api/validators) you’ve registered. Fields hidden by a [condition](https://sveltiacms.app/docs/conditional-fields) are skipped.

The method also reports problems in a file that the editor fixes or accepts without an error:

- missing values that the editor fills in, such as a required Boolean field with a `default` value
- values of the wrong type that the editor converts, such as a number in a String field
- values that aren’t among the options of a Select field
- dates that can’t be read

These are not checked:

- [unique values](https://sveltiacms.app/docs/field-validation#unique-values), because that requires the other entries
- the [`isValid` method](https://sveltiacms.app/docs/api/field-types#custom-validation) of custom field types
- the values inside [rich text editor components](https://sveltiacms.app/docs/api/editor-components)
- the slug and path of the entry
- properties that don’t belong to any field

### In a Node.js Script

Install the CMS and [happy-dom](https://github.com/capricorn86/happy-dom), which provides the browser features the CMS needs:

```bash npm
npm install --save-dev @sveltia/cms happy-dom yaml
```

```bash yarn
yarn add --dev @sveltia/cms happy-dom yaml
```

```bash pnpm
pnpm add --save-dev @sveltia/cms happy-dom yaml
```

```bash bun
bun add --dev @sveltia/cms happy-dom yaml
```

The following script checks every Markdown file in the `posts` collection with the [`yaml`](https://eemeli.org/yaml/) package, and fails if there are any errors. It requires Node.js 22 or later for the `glob` function.

The browser features have to be set up before the CMS is imported, so use `await import()` rather than an `import` statement:

```js scripts/check-content.js
import { glob, readFile } from 'node:fs/promises';

import { Window } from 'happy-dom';
import { parse } from 'yaml';

// Add what a browser has but Node.js doesn’t
const window = new Window({ url: 'http://localhost/' });

Object.entries(Object.getOwnPropertyDescriptors(window)).forEach(([key, descriptor]) => {
  if (!(key in globalThis)) {
    Object.defineProperty(globalThis, key, { ...descriptor, configurable: true });
  }
});

globalThis.window = globalThis;
// Hide the configuration the CMS logs for debugging
console.debug = () => {};

const { default: CMS } = await import('@sveltia/cms');
const config = parse(await readFile('static/admin/config.yml', 'utf8'));

for await (const path of glob('content/posts/**/*.md')) {
  const text = await readFile(path, 'utf8');
  const [, frontMatter, body] = text.match(/^---\r?\n(.*?)\r?\n---(?:\r?\n(.*))?$/s) ?? [];

  if (frontMatter === undefined) {
    console.error(`${path}: no front matter found`);
    process.exitCode = 1;
    continue;
  }

  const data = { ...parse(frontMatter), body: body ?? '' };
  const { errors } = await CMS.validateContent({ config, collection: 'posts', data });

  errors.forEach(({ keyPath, message }) => {
    console.error(`${path}: ${keyPath || 'entry'}: ${message}`);
    process.exitCode = 1;
  });
}
```

The output looks like this:

```text
content/posts/hello.md: title: This field is required.
content/posts/hello.md: status: The value is not one of the options.
```

Don’t call `CMS.init()` in a script. Pass the same `config` object each time, so that it’s only parsed once.

To apply your [custom validators](https://sveltiacms.app/docs/api/validators) as well, register them before the first check. They always receive `false` for `isNew`, and an empty string for `slug` in an entry collection, because the method only knows the content.

#### GitHub Actions

This workflow runs the script on every pull request, so you know if a change to the configuration or content leaves invalid files:

```yaml .github/workflows/check-content.yml
name: Check content
on: pull_request
permissions:
  contents: read
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 24
      - run: npm ci
      - run: node scripts/check-content.js
```

### In a Running CMS

Once `CMS.init()` has been called, the method uses the configuration of the CMS, and the `config` parameter can’t be used. The Promise is rejected if the configuration hasn’t been loaded yet.

```js
const { valid } = await CMS.validateContent({ collection: 'posts', data: { title: 'Hello' } });
```

Source: https://sveltiacms.app/docs/api/content-validation
