# Field Types: Common Options and Fieldsets

The list of built-in field types and how to create custom ones, options shared by every field type, and fieldsets (reusable field sets). For the simple input types, see `fields-input.md`.

Generated from the Sveltia CMS documentation. Do not edit by hand.

## Field Types

A field type determines how a field is rendered and interacted with in the CMS. Each field type has its own set of options, behaviors, validations and data formats.

**Note for Netlify/Decap CMS users**

In Sveltia CMS, what was previously referred to as a **widget** in Netlify/Decap CMS is now called a **field type**. This change was made to better align with common content management terminology, as originally [proposed](https://github.com/decaporg/decap-cms/issues/3719) by Netlify CMS maintainers themselves.

The functionality and configuration options remain the same. The `widget` property is still used in the configuration for backward compatibility.

### Built-in Field Types

Sveltia CMS includes the following field types out of the box:

- [Boolean](https://sveltiacms.app/docs/fields/boolean): A toggle switch for true/false values.
- [Code](https://sveltiacms.app/docs/fields/code): A code editor for various programming languages.
- [Color](https://sveltiacms.app/docs/fields/color): A color picker.
- [Compute](https://sveltiacms.app/docs/fields/compute): A read-only field that computes its value based on other fields.
- [DateTime](https://sveltiacms.app/docs/fields/datetime): A date and time picker.
- [File](https://sveltiacms.app/docs/fields/file): A file uploader and selector.
- [Hidden](https://sveltiacms.app/docs/fields/hidden): A hidden field that is not displayed in the UI.
- [Image](https://sveltiacms.app/docs/fields/image): A variant of [File](https://sveltiacms.app/docs/fields/file) with image-specific features.
- [KeyValue](https://sveltiacms.app/docs/fields/keyvalue): A field for storing key-value pairs.
- [List](https://sveltiacms.app/docs/fields/list): A list of items, which can be of any field type.
- [Map](https://sveltiacms.app/docs/fields/map): A geo-location picker.
- [Markdown](https://sveltiacms.app/docs/fields/markdown): An alias of [RichText](https://sveltiacms.app/docs/fields/richtext) with no HTML support.
- [Number](https://sveltiacms.app/docs/fields/number): A numeric input field.
- [Object](https://sveltiacms.app/docs/fields/object): A field for storing nested objects.
- [Relation](https://sveltiacms.app/docs/fields/relation): A field for creating relationships between entries in different collections.
- [RichText](https://sveltiacms.app/docs/fields/richtext): A rich text editor with Markdown and HTML support.
- [Select](https://sveltiacms.app/docs/fields/select): A dropdown or multi-select field.
- [SEO](https://sveltiacms.app/docs/fields/seo): A group of inputs for search engines, such as the title and description, with a search result preview.
- [String](https://sveltiacms.app/docs/fields/string): A single-line text input.
- [Text](https://sveltiacms.app/docs/fields/text): A multi-line text input.
- [UUID](https://sveltiacms.app/docs/fields/uuid): A field that generates a unique identifier.

**Breaking change from Netlify CMS**

The deprecated Date widget is not supported in Sveltia CMS (and Decap CMS). Use the DateTime field instead.

### Custom Field Types

Developers can create [custom field types](https://sveltiacms.app/docs/api/field-types) to extend the functionality of Sveltia CMS.

See [Fields](https://sveltiacms.app/docs/fields) for the options shared by every field type, validation and design tips.

Source: https://sveltiacms.app/docs/field-types

---

## Fields

Each collection requires a `fields` property that defines the structure of the content within the collection. Fields specify the type of data to be collected, such as text, images, dates or custom types.

### Field Types

A field type determines how a field is rendered and interacted with in the CMS. Set it with the [`widget`](#widget) option. See [Field Types](https://sveltiacms.app/docs/field-types) for the list of [built-in field types](https://sveltiacms.app/docs/field-types#built-in-field-types) and how to create [custom ones](https://sveltiacms.app/docs/field-types#custom-field-types).

### Fieldsets

A [fieldset](https://sveltiacms.app/docs/fieldsets) is a set of fields you define once and include in any collection, file or singleton, or in a List, Object or SEO field. It saves you from repeating the same fields, such as a title, description and image for search engines, in every collection.

### Designing Fields

When designing fields for a collection, consider the following best practices:

- Use appropriate [field types](https://sveltiacms.app/docs/field-types) for the data being collected to ensure a good user experience.
- Provide clear labels and hints to guide users in entering data correctly.
- Utilize default values where applicable to streamline data entry.
- Organize fields logically, especially when using nested objects or lists.
- Use [fieldsets](https://sveltiacms.app/docs/fieldsets) to reuse the same fields across collections instead of repeating them.
- Leverage the [relation field](https://sveltiacms.app/docs/fields/relation) to create connections between different collections, enhancing data integrity and usability.
- Consider the use of [i18n](https://sveltiacms.app/docs/i18n) for fields that require localization.
- Take advantage of [field validation](#field-validation) to enforce data integrity.
- Plan for scalability by anticipating future data requirements and structuring fields accordingly.
- Regularly review and update field configurations to adapt to changing content needs.
- Test field configurations thoroughly to ensure they meet user requirements and function as expected.

See also the [Content Modeling Guide](https://sveltiacms.app/docs/content-modeling) for more in-depth advice on designing content structures.

### Common Options

In addition to field-specific options, all field types support the following common options.

An exception is the Hidden field type that only supports `name`, `widget`, `default` and `i18n` options since it has no UI.

#### Required Options

##### `name`

- **Type**: `string`

The unique identifier for the field among its sibling fields. This option is required for all field types, including the [Hidden](https://sveltiacms.app/docs/fields/hidden) field type. It’s used as the key in the output data and to reference the field in various contexts, such as in [Compute](https://sveltiacms.app/docs/fields/compute) and [Relation](https://sveltiacms.app/docs/fields/relation) fields as well as an [entry collection](https://sveltiacms.app/docs/collections/entries)’s `identifier_field`, `summary`, `sortable_fields` and so on.

The naming convention for field names is typically `snake_case` or `camelCase` — the choice is yours, but keep the style consistent. However, it cannot contain spaces, periods (`.`), asterisks (`*`), colons (`:`) or angle brackets (`<`, `>`).

There are two special field names to be aware of:

- A field named `title` is treated as the default `identifier_field` for an [entry collection](https://sveltiacms.app/docs/collections/entries), meaning it will be used as the entry title and slug unless another field is explicitly set as the `identifier_field`.
- A field named `body` is treated as the main content of the entry, and its value will be placed below the front matter if the collection uses a front matter format like YAML, TOML or JSON. This behavior can be configured using the [`body_field` option](https://sveltiacms.app/docs/collections/entries/formats#body-field-for-front-matter-formats) for collections and collection files.

#### Optional Options

##### `widget`

- **Type**: `string`
- **Default**: `string`

A field type. It’s one of the lowercase names of the [built-in field types](https://sveltiacms.app/docs/field-types#built-in-field-types) or a registered [custom field type](https://sveltiacms.app/docs/api/field-types) name. If not specified, it defaults to `string`, which is a single-line text input.

##### `label`

- **Type**: `string`
- **Default**: value of the `name` option

The human-readable label for the field. It’s displayed in the UI as the field’s title.

##### `label_localized`

- **Type**: `object`

Labels for specific locales, keyed by locale code, taking precedence over `label`. See [Localized Field Options](https://sveltiacms.app/docs/i18n/options#localized-field-options) for details.

##### `comment`

- **Type**: `string`
- **Default**: `""`

A comment to be added before the field in the output file. It’s only supported for the `yaml` format and front matter in YAML. Other formats, such as JSON and TOML, ignore this option. The comment is not displayed in the UI; use the [`hint`](#hint) option to show a description to users. A line break can be given as `\n`.

For example, with the following field definition:

```yaml
- name: title
  label: Title
  comment: The title of the post, used in the page header
```

The output file will look like this:

```yaml
# The title of the post, used in the page header
title: My First Post
```

Comments on subfields of an [Object](https://sveltiacms.app/docs/fields/object) field are also added before the corresponding keys, while comments on subfields of a [List](https://sveltiacms.app/docs/fields/list) field or a [variable-type](https://sveltiacms.app/docs/fields/object#variable-type) Object field are ignored.

##### `hint`

- **Type**: `string`
- **Default**: `""`

A short description or hint for the field value, which provides additional context to users. It’s displayed below the field input in the UI, but not while the field is [read-only](#readonly). Basic Markdown formatting is supported, including bold, italics, strikethrough, links and inline code.

To add a line break, use a literal backslash followed by `n`. In a plain or single-quoted YAML string, that’s `\n`. In JSON or a double-quoted YAML/TOML string, escape the backslash: `\\n`. A real newline is rendered as a space.

##### `hint_localized`

- **Type**: `object`

Hints for specific locales, keyed by locale code, taking precedence over `hint`. See [Localized Field Options](https://sveltiacms.app/docs/i18n/options#localized-field-options) for details.

##### `required`

- **Type**: `boolean` or array of locale codes
- **Default**: `true`

A boolean indicating whether **data input** is required for the field. Unless explicitly set to `false`, fields are required by default, meaning users must provide a value when creating or editing an entry.

If [i18n](https://sveltiacms.app/docs/i18n) is enabled, the option accepts an array of locale codes to specify which locales require input. For example, `required: [en, fr]` means that input is required for English and French locales only.

With [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial) enabled, an entry in draft can be saved with its required fields left empty, so unfinished work isn’t held up. They’re enforced again once the entry moves on from the drafting stage. See [Required Fields](https://sveltiacms.app/docs/workflows/editorial#required-fields).

If the `omit_empty_optional_fields` [output option](https://sveltiacms.app/docs/data-output#controlling-data-output) is enabled, this option affects **data output** as well. The default value is `true`, meaning optional fields left empty will be omitted from the output. If set to `false`, optional fields left empty will be included in the output with a value of `null`, empty string or empty array/object, depending on the field type.

##### `pattern`

- **Type**: `array` of `string` (or `RegExp` in JavaScript API)

An array containing a [regular expression](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Regular_expressions) pattern and an error message to validate the field’s value. The regular expression can be provided in one of the following formats:

- A string representing the regex pattern without delimiters, e.g. `'^[A-Za-z0-9]+$'`.
- A string representing the regex pattern with delimiters and flags, e.g. `'/^[a-z0-9]+$/i'`. The delimiters must be slashes `/`.
- A `RegExp` object when using the [JavaScript API](https://sveltiacms.app/docs/api/initialization).

For example, to restrict a string field to only alphanumeric characters, you can use the following configuration:

```yaml YAML
pattern:
  - '^[A-Za-z0-9]+$'
  - 'Only alphanumeric characters are allowed.'
```

```toml TOML
pattern = [ "^[A-Za-z0-9]+$", "Only alphanumeric characters are allowed." ]
```

```json JSON
"pattern": [
  "^[A-Za-z0-9]+$",
  "Only alphanumeric characters are allowed."
]
```

```js JavaScript
pattern: [/^[A-Za-z0-9]+$/, 'Only alphanumeric characters are allowed.'];
```

##### `unique`

- **Type**: `boolean`
- **Default**: `false`

Whether the field’s value must be different from the value of the same field in every other entry of the collection, like a `UNIQUE` constraint in a relational database. An entry whose value is already used by another entry can’t be saved until the value is changed. This is useful for a product code, an ISBN or an email address that has to be distinct.

The option is available for the [String](https://sveltiacms.app/docs/fields/string), [Text](https://sveltiacms.app/docs/fields/text), [Number](https://sveltiacms.app/docs/fields/number), [Color](https://sveltiacms.app/docs/fields/color), [DateTime](https://sveltiacms.app/docs/fields/datetime), [Markdown](https://sveltiacms.app/docs/fields/markdown) and [RichText](https://sveltiacms.app/docs/fields/richtext) fields, as well as the [File](https://sveltiacms.app/docs/fields/file), [Image](https://sveltiacms.app/docs/fields/image), [Relation](https://sveltiacms.app/docs/fields/relation) and [Select](https://sveltiacms.app/docs/fields/select) fields taking a single value.

```yaml YAML
- name: sku
  label: SKU
  unique: true
```

```toml TOML
[[fields]]
name = "sku"
label = "SKU"
unique = true
```

```json JSON
{
  "name": "sku",
  "label": "SKU",
  "unique": true
}
```

```js JavaScript
{
  name: 'sku',
  label: 'SKU',
  unique: true,
}
```

How values are compared:

- The value is compared with the value of the same field in the same locale of the other entries in the collection, including the unpublished entries with [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial). The entries the collection’s [`filter`](https://sveltiacms.app/docs/collections/entries/listings#filtering-entries) option leaves out don’t count.
- Leading and trailing whitespace is ignored, and the comparison is case-sensitive, except for a Color field, where `#FF0000` and `#ff0000` are the same color. A Number field value is compared numerically, so `1` and `01` are the same number.
- An empty value is never a duplicate. A field with `required: false` can therefore be left empty in any number of entries.
- A file just uploaded to a File or Image field is a new file, so it’s never a duplicate.

The option is only available in an [entry collection](https://sveltiacms.app/docs/collections/entries). It’s ignored in:

- a [file collection](https://sveltiacms.app/docs/collections/files)
- the [Hugo’s special index file](https://sveltiacms.app/docs/collections/entries/listings#managing-hugo-s-special-index-file)
- a field taking multiple values
- a field in a [List](https://sveltiacms.app/docs/fields/list) field or a rich text editor component, because it can appear more than once in an entry

**Tip**

If entries already share a value when the option is added, each of them has to be given a distinct value before it can be saved again.

##### `readonly`

- **Type**: `boolean`
- **Default**: `false` (except for UUID fields, which default to `true`)

A boolean indicating whether the field is read-only. It’s useful for fields with a default value that should not be modified by users.

On a [List](https://sveltiacms.app/docs/fields/list) or [Object](https://sveltiacms.app/docs/fields/object) field, the subfields are read-only as well, and no subfield can opt out. On a [RichText](https://sveltiacms.app/docs/fields/richtext) field, the editor components in the value can’t be changed or removed either, and no image can be dropped or pasted into it.

##### `preview`

- **Type**: `boolean`
- **Default**: `true`

Whether to show a preview of the field’s value in the entry’s preview pane. This is useful for fields with large content, such as rich text or code fields, where a preview may not be necessary.

##### `i18n`

- **Type**: `boolean`, `translate`, `duplicate`, `sync`, `duplicate_if_empty` or `none`
- **Default**: `false`, or the parent field’s option for a subfield whose parent uses `duplicate` or `sync`

Indicates whether the field supports internationalization (i18n). The values are:

- `true` (or `translate`): The field is enabled in all locales.
- `false` (or `none`): The field is enabled in the default locale only.
- `duplicate`: The field is read-only in non-default locales, and the default locale’s value is copied to them.
- `sync`: The field can be edited in every locale, and a change made in any locale is copied to the other locales, so every locale keeps the same value.
- `duplicate_if_empty`: The default locale’s value is copied only to the non-default locales where the field is empty. The field can still be edited there. This value is available for the Code, DateTime, File, Image, Number, Relation, RichText, Select, String and Text field types.

A subfield without its own `i18n` option follows its parent’s `duplicate` or `sync` strategy. Under a parent with `true`, such a subfield is hidden in non-default locales. See the [i18n documentation](https://sveltiacms.app/docs/i18n/options#field-level-configuration) for more details.

### Field Validation

All visible fields support various validation options to ensure data integrity. Common validation options include:

- By default, fields are required to be filled out unless the `required` option is explicitly set to `false`. If i18n is enabled for a field, all localized versions of the field are required unless [specified otherwise](https://sveltiacms.app/docs/i18n/options#field-level-configuration).
- String-type and some other simple array-type fields support the `pattern` option, which allows you to define a regular expression that the field’s value must match. This is useful for enforcing specific formats.
- String, Number and several other single-value fields support the [`unique`](#unique) option, which makes sure the value isn’t used in the same field of any other entry in the collection.
- Some fields support minimum and maximum values/items/lengths or value types, depending on the field type. For example:
  - The [String](https://sveltiacms.app/docs/fields/string) field supports `minlength` and `maxlength` options as well as the `type` option that can enforce formats like `email` or `url`.
  - The [Number](https://sveltiacms.app/docs/fields/number) field supports `min`, `max` and `value_type` options.
  - Other multi-value fields like [List](https://sveltiacms.app/docs/fields/list) and [KeyValue](https://sveltiacms.app/docs/fields/keyvalue) support `min` and `max` options.
- Validation options other than `required` describe a value, so they only apply to a field that has one. An optional field left empty is valid even when a `pattern`, `minlength`, `min` or similar option is set on it — those rules take effect as soon as something is entered.

If more complicated validation logic is needed, consider creating a [custom field type](https://sveltiacms.app/docs/api/field-types) that implements the desired validation behavior.

### Examples

#### Blog Post Fields

Here is an example configuration for fields in a blog post collection:

```yaml YAML
fields:
  - name: title
    label: Title
    widget: string
    hint: The title of the blog post
    default: Untitled Post
  - name: published
    label: Published
    widget: boolean
    required: false
    default: false
  - name: date
    label: Publication Date
    widget: datetime
    default: '{{now}}'
  - name: body
    label: Body
    widget: richtext
```

```toml TOML
[[fields]]
name = "title"
label = "Title"
widget = "string"
hint = "The title of the blog post"
default = "Untitled Post"

[[fields]]
name = "published"
label = "Published"
widget = "boolean"
required = false
default = false

[[fields]]
name = "date"
label = "Publication Date"
widget = "datetime"
default = "{{now}}"

[[fields]]
name = "body"
label = "Body"
widget = "richtext"
```

```json JSON
{
  "fields": [
    {
      "name": "title",
      "label": "Title",
      "widget": "string",
      "hint": "The title of the blog post",
      "default": "Untitled Post"
    },
    {
      "name": "published",
      "label": "Published",
      "widget": "boolean",
      "required": false,
      "default": false
    },
    {
      "name": "date",
      "label": "Publication Date",
      "widget": "datetime",
      "default": "{{now}}"
    },
    {
      "name": "body",
      "label": "Body",
      "widget": "richtext"
    }
  ]
}
```

```js JavaScript
fields: [
  {
    name: 'title',
    label: 'Title',
    widget: 'string',
    hint: 'The title of the blog post',
    default: 'Untitled Post',
  },
  {
    name: 'published',
    label: 'Published',
    widget: 'boolean',
    required: false,
    default: false,
  },
  {
    name: 'date',
    label: 'Publication Date',
    widget: 'datetime',
    default: '{{now}}',
  },
  {
    name: 'body',
    label: 'Body',
    widget: 'richtext',
  },
];
```

Output data for a blog post using the above configuration might look like this:

```md Markdown
---
title: My First Blog Post
published: true
date: 2024-06-15T10:00:00Z
---

# Welcome to my blog

This is the content of my first blog post.
```

```yaml YAML
title: My First Blog Post
published: true
date: 2024-06-15T10:00:00Z
body: |
  # Welcome to my blog

  This is the content of my first blog post.
```

```toml TOML
title = "My First Blog Post"
published = true
date = 2024-06-15T10:00:00Z
body = '''# Welcome to my blog

This is the content of my first blog post.
'''
```

```json JSON
{
  "title": "My First Blog Post",
  "published": true,
  "date": "2024-06-15T10:00:00Z",
  "body": "# Welcome to my blog\n\nThis is the content of my first blog post."
}
```

Source: https://sveltiacms.app/docs/fields

---

## Fieldsets

A fieldset is a set of fields you define once and include wherever you need it. It saves you from repeating the same fields, such as a title, description and image for search engines, in every collection.

Fieldsets work the same way in every configuration format. They also have some advantages over [YAML anchors and aliases](https://sveltiacms.app/docs/config-basics#anchors-and-aliases):

- You can add a whole set of fields to a list that has other fields.
- They work across [multiple configuration files](https://sveltiacms.app/docs/config-basics#multiple-configuration-files).
- You can manage them in the [Configuration Editor](https://sveltiacms.app/docs/ui/config-editor#fieldsets), which can’t edit a file that uses YAML aliases.

### Defining and Including a Fieldset

Define your fieldsets in the top-level `fieldsets` option, which maps each name to a list of [fields](https://sveltiacms.app/docs/fields). Then add an item with the `include` option to the `fields` list of a collection. The fields of the fieldset take the place of that item, in the same order.

```yaml YAML
fieldsets:
  seo:
    - { name: description, label: Description, widget: text }
    - { name: image, label: Social Image, widget: image, required: false }

collections:
  - name: posts
    label: Posts
    folder: content/posts
    fields:
      - { name: title, label: Title }
      - { name: body, label: Body, widget: richtext }
      - include: seo
```

```toml TOML
[[fieldsets.seo]]
name = "description"
label = "Description"
widget = "text"

[[fieldsets.seo]]
name = "image"
label = "Social Image"
widget = "image"
required = false

[[collections]]
name = "posts"
label = "Posts"
folder = "content/posts"

[[collections.fields]]
name = "title"
label = "Title"

[[collections.fields]]
name = "body"
label = "Body"
widget = "richtext"

[[collections.fields]]
include = "seo"
```

```json JSON
{
  "fieldsets": {
    "seo": [
      { "name": "description", "label": "Description", "widget": "text" },
      { "name": "image", "label": "Social Image", "widget": "image", "required": false }
    ]
  },
  "collections": [
    {
      "name": "posts",
      "label": "Posts",
      "folder": "content/posts",
      "fields": [
        { "name": "title", "label": "Title" },
        { "name": "body", "label": "Body", "widget": "richtext" },
        { "include": "seo" }
      ]
    }
  ]
}
```

```js JavaScript
{
  fieldsets: {
    seo: [
      { name: 'description', label: 'Description', widget: 'text' },
      { name: 'image', label: 'Social Image', widget: 'image', required: false },
    ],
  },
  collections: [
    {
      name: 'posts',
      label: 'Posts',
      folder: 'content/posts',
      fields: [
        { name: 'title', label: 'Title' },
        { name: 'body', label: 'Body', widget: 'richtext' },
        { include: 'seo' },
      ],
    },
  ],
}
```

The result is the same as writing the fields in the collection, so nothing changes in the Content Editor or in your files. Options that refer to fields, such as `summary` and `sortable_fields`, can use the included fields by name.

You can include a fieldset in the `fields` option of:

- an [entry collection](https://sveltiacms.app/docs/collections/entries) and its `index_file`
- a file of a [file collection](https://sveltiacms.app/docs/collections/files), and a [singleton](https://sveltiacms.app/docs/collections/singletons)
- a [List](https://sveltiacms.app/docs/fields/list) or [Object](https://sveltiacms.app/docs/fields/object) field, and a variable type of either

### Using the Same Fields Under Different Names

An include only takes the name of the fieldset. To give each use a name, label or other options of its own, put the shared subfields in a fieldset, then include it in an Object or List field:

```yaml YAML
fieldsets:
  link:
    - { name: text, label: Text }
    - { name: url, label: URL }

singletons:
  - name: home
    label: Home
    file: content/home.yml
    fields:
      - name: cta
        label: Call to Action
        widget: object
        required: false
        fields:
          - include: link
      - name: menu
        label: Menu
        widget: list
        fields:
          - include: link
          - { name: new_tab, label: Open in New Tab, widget: boolean }
```

```toml TOML
[[fieldsets.link]]
name = "text"
label = "Text"

[[fieldsets.link]]
name = "url"
label = "URL"

[[singletons]]
name = "home"
label = "Home"
file = "content/home.yml"

[[singletons.fields]]
name = "cta"
label = "Call to Action"
widget = "object"
required = false

[[singletons.fields.fields]]
include = "link"

[[singletons.fields]]
name = "menu"
label = "Menu"
widget = "list"

[[singletons.fields.fields]]
include = "link"

[[singletons.fields.fields]]
name = "new_tab"
label = "Open in New Tab"
widget = "boolean"
```

```json JSON
{
  "fieldsets": {
    "link": [
      { "name": "text", "label": "Text" },
      { "name": "url", "label": "URL" }
    ]
  },
  "singletons": [
    {
      "name": "home",
      "label": "Home",
      "file": "content/home.yml",
      "fields": [
        {
          "name": "cta",
          "label": "Call to Action",
          "widget": "object",
          "required": false,
          "fields": [{ "include": "link" }]
        },
        {
          "name": "menu",
          "label": "Menu",
          "widget": "list",
          "fields": [
            { "include": "link" },
            { "name": "new_tab", "label": "Open in New Tab", "widget": "boolean" }
          ]
        }
      ]
    }
  ]
}
```

```js JavaScript
{
  fieldsets: {
    link: [
      { name: 'text', label: 'Text' },
      { name: 'url', label: 'URL' },
    ],
  },
  singletons: [
    {
      name: 'home',
      label: 'Home',
      file: 'content/home.yml',
      fields: [
        {
          name: 'cta',
          label: 'Call to Action',
          widget: 'object',
          required: false,
          fields: [{ include: 'link' }],
        },
        {
          name: 'menu',
          label: 'Menu',
          widget: 'list',
          fields: [
            { include: 'link' },
            { name: 'new_tab', label: 'Open in New Tab', widget: 'boolean' },
          ],
        },
      ],
    },
  ],
}
```

### Sharing Variable Types

A fieldset can also be included in the `types` option of a [List](https://sveltiacms.app/docs/fields/list#variable-type) or [Object](https://sveltiacms.app/docs/fields/object#variable-type) field, which is useful for a page builder. Each Object field in the fieldset becomes a variable type:

```yaml YAML
fieldsets:
  blocks:
    - name: hero
      label: Hero
      widget: object
      fields:
        - { name: heading, label: Heading }
        - { name: image, label: Image, widget: image }
    - name: quote
      label: Quote
      widget: object
      fields:
        - { name: text, label: Text, widget: text }

collections:
  - name: pages
    label: Pages
    folder: content/pages
    fields:
      - { name: title, label: Title }
      - name: sections
        label: Sections
        widget: list
        types:
          - include: blocks
```

```toml TOML
[[fieldsets.blocks]]
name = "hero"
label = "Hero"
widget = "object"

[[fieldsets.blocks.fields]]
name = "heading"
label = "Heading"

[[fieldsets.blocks.fields]]
name = "image"
label = "Image"
widget = "image"

[[fieldsets.blocks]]
name = "quote"
label = "Quote"
widget = "object"

[[fieldsets.blocks.fields]]
name = "text"
label = "Text"
widget = "text"

[[collections]]
name = "pages"
label = "Pages"
folder = "content/pages"

[[collections.fields]]
name = "title"
label = "Title"

[[collections.fields]]
name = "sections"
label = "Sections"
widget = "list"

[[collections.fields.types]]
include = "blocks"
```

```json JSON
{
  "fieldsets": {
    "blocks": [
      {
        "name": "hero",
        "label": "Hero",
        "widget": "object",
        "fields": [
          { "name": "heading", "label": "Heading" },
          { "name": "image", "label": "Image", "widget": "image" }
        ]
      },
      {
        "name": "quote",
        "label": "Quote",
        "widget": "object",
        "fields": [{ "name": "text", "label": "Text", "widget": "text" }]
      }
    ]
  },
  "collections": [
    {
      "name": "pages",
      "label": "Pages",
      "folder": "content/pages",
      "fields": [
        { "name": "title", "label": "Title" },
        {
          "name": "sections",
          "label": "Sections",
          "widget": "list",
          "types": [{ "include": "blocks" }]
        }
      ]
    }
  ]
}
```

```js JavaScript
{
  fieldsets: {
    blocks: [
      {
        name: 'hero',
        label: 'Hero',
        widget: 'object',
        fields: [
          { name: 'heading', label: 'Heading' },
          { name: 'image', label: 'Image', widget: 'image' },
        ],
      },
      {
        name: 'quote',
        label: 'Quote',
        widget: 'object',
        fields: [{ name: 'text', label: 'Text', widget: 'text' }],
      },
    ],
  },
  collections: [
    {
      name: 'pages',
      label: 'Pages',
      folder: 'content/pages',
      fields: [
        { name: 'title', label: 'Title' },
        {
          name: 'sections',
          label: 'Sections',
          widget: 'list',
          types: [{ include: 'blocks' }],
        },
      ],
    },
  ],
}
```

You can mix includes with variable types defined in the same list. Every field in a fieldset used this way must be an Object field with the `fields` option.

### Including a Fieldset in Another One

A fieldset can include other fieldsets, at any depth:

```yaml YAML
fieldsets:
  link:
    - { name: text, label: Text }
    - { name: url, label: URL }
  card:
    - { name: title, label: Title }
    - { name: image, label: Image, widget: image }
    - include: link
```

```toml TOML
[[fieldsets.link]]
name = "text"
label = "Text"

[[fieldsets.link]]
name = "url"
label = "URL"

[[fieldsets.card]]
name = "title"
label = "Title"

[[fieldsets.card]]
name = "image"
label = "Image"
widget = "image"

[[fieldsets.card]]
include = "link"
```

```json JSON
{
  "fieldsets": {
    "link": [
      { "name": "text", "label": "Text" },
      { "name": "url", "label": "URL" }
    ],
    "card": [
      { "name": "title", "label": "Title" },
      { "name": "image", "label": "Image", "widget": "image" },
      { "include": "link" }
    ]
  }
}
```

```js JavaScript
{
  fieldsets: {
    link: [
      { name: 'text', label: 'Text' },
      { name: 'url', label: 'URL' },
    ],
    card: [
      { name: 'title', label: 'Title' },
      { name: 'image', label: 'Image', widget: 'image' },
      { include: 'link' },
    ],
  },
}
```

A fieldset can’t include itself, directly or through another one, so blocks can’t be nested indefinitely.

### Limitations

- The options of a field can’t be changed where its fieldset is included. To set options for each use, see [Using the Same Fields Under Different Names](#using-the-same-fields-under-different-names).
- Field names must be unique within a list. You can’t include the same fieldset twice in a list, or a fieldset that has a field with the same name as another field in the list.
- A fieldset can’t be used as the single `field` of a List field. Use the `fields` option instead.
- Includes aren’t supported in the fields of [custom editor components](https://sveltiacms.app/docs/api/editor-components), which are defined in JavaScript. Use a JavaScript variable to share fields there.
- Fieldsets hold fields only. Use [YAML anchors and aliases](https://sveltiacms.app/docs/config-basics#anchors-and-aliases) to share anything else, such as the `options` of Select fields.

Source: https://sveltiacms.app/docs/fieldsets
