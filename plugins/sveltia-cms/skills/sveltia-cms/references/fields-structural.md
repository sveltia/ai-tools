# Field Types: Object, KeyValue and SEO

The Object and KeyValue field types that group or map values, plus the SEO field type for search engine metadata. For the List field type, see `fields-list.md`. For rich text and code editing, see `fields-richtext.md`.

Generated from the Sveltia CMS documentation. Do not edit by hand.

## Object Field

The Object field type allows users to create and manage nested objects within the CMS entry form. It provides a structured way to group related fields together.

### User Interface

#### Editor

The Object field type has two different UI modes, depending on the configuration. You can have conditional subfields using either the `fields` option or the `types` option.

- With the `fields` or `field_groups` option: A group of subfield editors is shown within a collapsible section. If `required` is set to `false`, a checkbox to add or remove the object is displayed.
- With the `types` option: A type selector is shown, along with the corresponding subfield editors for the selected type. This configuration is called a **variable type** object. It’s useful for creating flexible content structures like page builders.

When an optional object is removed with its checkbox, or a variable type object with its Remove button, a notice with a Restore button is shown in its place. Restore brings back the subfield values as they were, in every locale they were removed from. Adding the object again discards the removed values.

#### Preview

A read-only view of the object’s content, displaying the values of its nested fields in a structured format.

### Data Type

An object containing nested fields as defined in the configuration.

If the `required` option is set to `false` and subfields are not added, the value will be `null`.

### Data Validation

- If the `required` option is set to `true`, the object must not be `null` (i.e. a type must be selected if using variable types).

### Options

In addition to the [common field options](https://sveltiacms.app/docs/field-options), the Object field supports the following options:

#### Required Options

##### `widget`

- **Type**: `string`
- **Default**: `string`

Must be set to `object` to use the Object field type.

##### `fields`

- **Type**: `array` of [field definitions](https://sveltiacms.app/docs/fields)

Exactly one of `fields`, `field_groups` or `types` must be provided.

##### `field_groups`

- **Type**: `array` of [field groups](https://sveltiacms.app/docs/field-groups#group-options)

Use this in place of `fields` to split the subfields into tabs. The saved data doesn’t change. See [List and Object fields](https://sveltiacms.app/docs/field-groups#list-and-object-fields) for an example.

##### `types`

- **Type**: `array` of variable type definitions

Exactly one of `fields`, `field_groups` or `types` must be provided.

Each type definition is an object with the following properties:

- `name` (string, required): The unique identifier for the type.
- `label` (string, optional): The display label for the type. Defaults to `name`.
- `widget` (string, optional): The field type for this type. It must be `object` if not omitted. Another field type is reported as a config validation error on the login screen.
- `description` (string, optional): A short description of the type, displayed below its label in the Add button’s dropdown menu. Markdown is not supported.
- `hint` (string, optional): A help message displayed above the subfields of this type, like a field’s [`hint`](https://sveltiacms.app/docs/field-options#hint). Limited Markdown formatting is supported: bold, italic, strikethrough, inline code and links. A line break can be given as `\n`. The hint is not displayed while the field is read-only.
- `summary` (string, optional): A template for the summary shown when the object of this type is collapsed. Overrides the field-level [`summary`](#summary).
- `fields` (array of field definitions, optional): The subfields for this type.
- `field_groups` (array of [field groups](https://sveltiacms.app/docs/field-groups), optional): The subfields for this type, split into tabs. Use it in place of `fields`.

#### Optional Options

##### `default`

- **Type**: `object`
- **Default**: `{}`

The default value for the object field: an object whose keys are the subfield names. For an object with `types`, it must also include the [`typeKey`](#typekey) property (`type` by default) to identify the variable type, and its other keys are the names of that type’s subfields.

The default doesn’t have to cover every subfield. A subfield it leaves out gets its own `default` value, if any, just like in a new List item.

A property that isn’t a subfield name, a missing type key or a type name that isn’t one of the `types` is reported as a config validation error on the login screen, because it would otherwise be saved to the entry as-is or leave the object empty.

##### `collapsed`

- **Type**: `boolean` or `auto`
- **Default**: `false`

Whether the object field is initially collapsed in the UI. If set to `auto`, the UI is collapsed if the object has any filled subfields and expanded if all the subfields are empty.

##### `summary`

- **Type**: `string`
- **Default**: `""`

A string template used to generate a summary of the object’s content when it is collapsed in the UI. The template can include placeholders for subfield values using the syntax `{{fieldName}}`. [String transformations](https://sveltiacms.app/docs/string-transformations) can be applied in this option. [Select](https://sveltiacms.app/docs/fields/select) and [Relation](https://sveltiacms.app/docs/fields/relation) subfields are shown by their labels, and [other related values](https://sveltiacms.app/docs/collections/entries/listings#referencing-related-values) can be shown too, e.g. `{{author.@name}}`.

See the [Using Summary and Thumbnail](#using-summary-and-thumbnail) example below for details.

##### `thumbnail`

- **Type**: `string`
- **Default**: `""`

The name of an [Image](https://sveltiacms.app/docs/fields/image) or [File](https://sveltiacms.app/docs/fields/file) subfield to be used as the thumbnail of the object when it is collapsed in the UI. The thumbnail is displayed next to the summary. A File subfield holding an image, video or PDF gets a thumbnail; other kinds of files are not shown. If omitted, no thumbnail will be displayed.

A subfield of a nested object can be referenced with dot notation, e.g. `mobile.src`. Like the `summary` template tags, the name can be prefixed with `fields.`. A name that doesn’t point to an Image or File subfield is reported as a config validation error on the login screen. With `types`, a name shared by the subfields of several types is accepted as long as one of them is an Image or File field.

See the [Using Summary and Thumbnail](#using-summary-and-thumbnail) example below for details.

##### `typeKey`

- **Type**: `string`
- **Default**: `"type"`

The key used to store the selected type name in a variable type object. The default key is `type`.

You cannot use a key that conflicts with any of the subfield names defined in the object.

**Tip**

Unlike most other config options, `typeKey` is camelCased.

### Examples

#### Standard Object

The following example defines an Object field named `author` with two subfields: `name` (a string) and `bio` (a text area).

```yaml YAML
- name: author
  label: Author
  widget: object
  fields:
    - name: name
      label: Name
      widget: string
    - name: bio
      label: Biography
      widget: text
```

```toml TOML
[[fields]]
name = "author"
label = "Author"
widget = "object"

[[fields.fields]]
name = "name"
label = "Name"
widget = "string"

[[fields.fields]]
name = "bio"
label = "Biography"
widget = "text"
```

```json JSON
{
  "name": "author",
  "label": "Author",
  "widget": "object",
  "fields": [
    {
      "name": "name",
      "label": "Name",
      "widget": "string"
    },
    {
      "name": "bio",
      "label": "Biography",
      "widget": "text"
    }
  ]
}
```

```js JavaScript
{
  name: "author",
  label: "Author",
  widget: "object",
  fields: [
    {
      name: "name",
      label: "Name",
      widget: "string",
    },
    {
      name: "bio",
      label: "Biography",
      widget: "text",
    },
  ],
},
```

Output example:

```yaml YAML
author:
  name: Jane Doe
  bio: Jane Doe is a writer and editor with over 10 years of experience.
```

```toml TOML
[author]
name = "Jane Doe"
bio = "Jane Doe is a writer and editor with over 10 years of experience."
```

```json JSON
{
  "author": {
    "name": "Jane Doe",
    "bio": "Jane Doe is a writer and editor with over 10 years of experience."
  }
}
```

#### Nested Object

An object can contain another object as a subfield. The following example defines an Object field named `book` with a nested Object field named `publisher`.

```yaml YAML
- name: book
  label: Book
  widget: object
  fields:
    - name: title
      label: Title
      widget: string
    - name: publisher
      label: Publisher
      widget: object
      fields:
        - name: name
          label: Name
          widget: string
        - name: address
          label: Address
          widget: text
```

```toml TOML
[[fields]]
name = "book"
label = "Book"
widget = "object"
[[fields.fields]]
name = "title"
label = "Title"
widget = "string"
[[fields.fields]]
name = "publisher"
label = "Publisher"
widget = "object"
[[fields.fields.fields]]
name = "name"
label = "Name"
widget = "string"
[[fields.fields.fields]]
name = "address"
label = "Address"
widget = "text"
```

```json JSON
{
  "name": "book",
  "label": "Book",
  "widget": "object",
  "fields": [
    {
      "name": "title",
      "label": "Title",
      "widget": "string"
    },
    {
      "name": "publisher",
      "label": "Publisher",
      "widget": "object",
      "fields": [
        {
          "name": "name",
          "label": "Name",
          "widget": "string"
        },
        {
          "name": "address",
          "label": "Address",
          "widget": "text"
        }
      ]
    }
  ]
}
```

```js JavaScript
{
  name: "book",
  label: "Book",
  widget: "object",
  fields: [
    {
      name: "title",
      label: "Title",
      widget: "string",
    },
    {
      name: "publisher",
      label: "Publisher",
      widget: "object",
      fields: [
        {
          name: "name",
          label: "Name",
          widget: "string",
        },
        {
          name: "address",
          label: "Address",
          widget: "text",
        },
      ],
    },
  ],
},
```

Output example:

```yaml YAML
book:
  title: The Great Gatsby
  publisher:
    name: Scribner
    address: '123 Publisher St, New York, NY'
```

```toml TOML
[book]
title = "The Great Gatsby"
[book.publisher]
name = "Scribner"
address = "123 Publisher St, New York, NY"
```

```json JSON
{
  "book": {
    "title": "The Great Gatsby",
    "publisher": {
      "name": "Scribner",
      "address": "123 Publisher St, New York, NY"
    }
  }
}
```

#### Using Summary and Thumbnail

The following example defines an Object field named `hero` that, when collapsed, shows the `heading` subfield value as the summary along with the image held by the `image` subfield.

```yaml YAML
- name: hero
  label: Hero
  widget: object
  summary: "{{heading}}"
  thumbnail: "image"
  fields:
    - name: heading
      label: Heading
      widget: string
    - name: image
      label: Image
      widget: image
```

```toml TOML
[[fields]]
name = "hero"
label = "Hero"
widget = "object"
summary = "{{heading}}"
thumbnail = "image"
[[fields.fields]]
name = "heading"
label = "Heading"
widget = "string"
[[fields.fields]]
name = "image"
label = "Image"
widget = "image"
```

```json JSON
{
  "name": "hero",
  "label": "Hero",
  "widget": "object",
  "summary": "{{heading}}",
  "thumbnail": "image",
  "fields": [
    {
      "name": "heading",
      "label": "Heading",
      "widget": "string"
    },
    {
      "name": "image",
      "label": "Image",
      "widget": "image"
    }
  ]
}
```

```js JavaScript
{
  name: "hero",
  label: "Hero",
  widget: "object",
  summary: "{{heading}}",
  thumbnail: "image",
  fields: [
    {
      name: "heading",
      label: "Heading",
      widget: "string",
    },
    {
      name: "image",
      label: "Image",
      widget: "image",
    },
  ],
}
```

#### Variable Type

The following example defines a variable type Object field named `contentBlock` with three types: `textBlock`, `imageBlock` and `placeholderBlock`. Note that the `placeholderBlock` type does not have any subfields but is still a valid type.

```yaml YAML
- name: contentBlock
  label: Content Block
  widget: object
  types:
    - name: textBlock
      label: Text Block
      fields:
        - name: text
          label: Text
          widget: text
    - name: imageBlock
      label: Image Block
      fields:
        - name: image
          label: Image
          widget: image
    - name: placeholderBlock
      label: Placeholder Block
```

```toml TOML
[[fields]]
name = "contentBlock"
label = "Content Block"
widget = "object"

[[fields.types]]
name = "textBlock"
label = "Text Block"

[[fields.types.fields]]
name = "text"
label = "Text"
widget = "text"

[[fields.types]]
name = "imageBlock"
label = "Image Block"

[[fields.types.fields]]
name = "image"
label = "Image"
widget = "image"

[[fields.types]]
name = "placeholderBlock"
label = "Placeholder Block"
```

```json JSON
{
  "name": "contentBlock",
  "label": "Content Block",
  "widget": "object",
  "types": [
    {
      "name": "textBlock",
      "label": "Text Block",
      "fields": [
        {
          "name": "text",
          "label": "Text",
          "widget": "text"
        }
      ]
    },
    {
      "name": "imageBlock",
      "label": "Image Block",
      "fields": [
        {
          "name": "image",
          "label": "Image",
          "widget": "image"
        }
      ]
    }
    {
      "name": "placeholderBlock",
      "label": "Placeholder Block"
    }
  ]
}
```

```js JavaScript
{
  name: "contentBlock",
  label: "Content Block",
  widget: "object",
  types: [
    {
      name: "textBlock",
      label: "Text Block",
      fields: [
        {
          name: "text",
          label: "Text",
          widget: "text",
        },
      ],
    },
    {
      name: "imageBlock",
      label: "Image Block",
      fields: [
        {
          name: "image",
          label: "Image",
          widget: "image",
        },
      ],
    },
    {
      name: "placeholderBlock",
      label: "Placeholder Block",
    },
  ],
},
```

The output will vary based on the selected type, which is indicated by the `type` key (customizable via the `typeKey` option). If no `fields` are defined for a type, the object will only contain the `type` key, as shown in the `placeholderBlock` example below.

Output example for a `textBlock` type:

```yaml YAML
contentBlock:
  type: textBlock
  text: 'This is a sample text block.'
```

```toml TOML
[contentBlock]
type = "textBlock"
text = "This is a sample text block."
```

```json JSON
{
  "contentBlock": {
    "type": "textBlock",
    "text": "This is a sample text block."
  }
}
```

Output example for an `imageBlock` type:

```yaml YAML
contentBlock:
  type: imageBlock
  image: /images/sample.jpg
```

```toml TOML
[contentBlock]
type = "imageBlock"
image = "/images/sample.jpg"
```

```json JSON
{
  "contentBlock": {
    "type": "imageBlock",
    "image": "/images/sample.jpg"
  }
}
```

Output example for a `placeholderBlock` type:

```yaml YAML
contentBlock:
  type: placeholderBlock
```

```toml TOML
[contentBlock]
type = "placeholderBlock"
```

```json JSON
{
  "contentBlock": {
    "type": "placeholderBlock"
  }
}
```

Source: https://sveltiacms.app/docs/fields/object

---

## KeyValue Field

The KeyValue field type allows users to create and manage a dynamic list of key-value pairs, or dictionary entries, within the CMS entry form.

### User Interface

#### Editor

A dynamic list of key-value pairs, where users can add, edit, reorder and remove entries. Each entry consists of a text input for the key and a text input for the value.

- Pressing Enter moves focus or adds a new row while editing.
- Each pair can be reordered using the drag handle at the start of its row, with the same pointer, keyboard and touch screen behavior as the [List field](https://sveltiacms.app/docs/fields/list#complex-list-field). When there are 3 or more pairs, a menu next to the handle offers Move to Top, Move to Bottom and Move to…. The last one asks for the position to move the pair to. The pairs are saved in the order they are shown.
- A field without pairs shows a blank row, like a [simple List field](https://sveltiacms.app/docs/fields/list#simple-list-field), so there’s always somewhere to type. The blank row isn’t saved until its key is filled in, and removing the last pair leaves one in its place.

#### Preview

A table displaying the current key-value pairs in a structured format for easy review.

### Data Type

An object where each key corresponds to a user-defined key and each value corresponds to the associated value.

If the `required` option is set to `false` and the field is left empty, the value will be an empty object.

### Data Validation

- If the `required` option is set to `true`, at least one key-value pair must be present. A blank pair, with neither a key nor a value, doesn’t count.
- Keys must be unique and non-empty strings. A key can contain dots (`.`), such as `example.com`; it’s saved as it is rather than being split into nested objects.
- If the `min` and/or `max` options are specified, the number of key-value pairs must be within the defined limits.

### Options

In addition to the [common field options](https://sveltiacms.app/docs/field-options), the KeyValue field supports the following options:

#### Required Options

##### `widget`

- **Type**: `string`
- **Default**: `string`

Must be set to `keyvalue`.

#### Optional Options

##### `default`

- **Type**: `object`
- **Default**: `{}`

The default value for the field. It’s used when creating a new entry, and when opening an existing entry that doesn’t have the field, such as one written before the field was added to the configuration.

##### `key_label`

- **Type**: `string`
- **Default**: `"Key"` or its localized equivalent

The label for the key input field.

##### `value_label`

- **Type**: `string`
- **Default**: `"Value"` or its localized equivalent

The label for the value input field.

##### `label_singular`

- **Type**: `string`
- **Default**: The value of the `label` option

A label used for a single key-value pair, e.g. “Setting” for a field labeled “Settings”. It will be displayed on the Add button, just like the [`label_singular` option for the List field](https://sveltiacms.app/docs/fields/list#label-singular).

##### `min`

- **Type**: `integer`
- **Default**: `0`

The minimum number of key-value pairs required. This enables validation to ensure that users add at least this many entries.

##### `max`

- **Type**: `integer`
- **Default**: `Infinity`

The maximum number of key-value pairs allowed. This enables validation to prevent users from adding more than this many entries.

##### `root`

- **Type**: `boolean`
- **Default**: `false`

If set to `true`, the key-value pairs will be stored at the root level of the entry data instead of nested under the field name. This is similar to how the [`root` option for the List field](https://sveltiacms.app/docs/fields/list#root) works. The option is ignored unless the field is the only field in the collection or file.

See the [Top-Level key-value pairs](#top-level-key-value-pairs) example below for details.

##### `i18n`

- **Type**: `boolean`, `duplicate` or `duplicate_keys`
- **Default**: `false`

In addition to the [common `i18n` option values](https://sveltiacms.app/docs/i18n/fields), the KeyValue field accepts the `duplicate_keys` value, which is useful for dictionaries whose keys are shared across locales while their values are translated:

- The keys are copied from the default locale to the other locales, where they are read-only. Keys can only be added, renamed or removed in the default locale, and any such change is immediately reflected in the other locales.
- The values can be edited separately for each locale. When a key is renamed in the default locale, the other locales keep the value they had under the old name; a newly added key starts with an empty value in the other locales.
- The order of the keys follows the default locale as well: reordering the pairs there reorders them in the other locales, which keep their own values.

See the [Translated Values with Shared Keys](#translated-values-with-shared-keys) example below for details.

### Examples

#### Basic Key-Value Field

This example demonstrates a simple KeyValue field configuration:

```yaml YAML
- name: settings
  label: Settings
  widget: keyvalue
```

```toml TOML
[[fields]]
name = "settings"
label = "Settings"
widget = "keyvalue"
```

```json JSON
{
  "name": "settings",
  "label": "Settings",
  "widget": "keyvalue"
}
```

```js JavaScript
{
  name: 'settings',
  label: 'Settings',
  widget: 'keyvalue',
}
```

Output example:

```yaml YAML
settings:
  theme: dark
  notifications: enabled
```

```toml TOML
[settings]
theme = "dark"
notifications = "enabled"
```

```json JSON
{
  "settings": {
    "theme": "dark",
    "notifications": "enabled"
  }
}
```

#### Translated Values with Shared Keys

This example demonstrates how to use the `duplicate_keys` i18n strategy so that the same keys are used in all locales while the values are translated. This requires i18n to be [enabled](https://sveltiacms.app/docs/i18n) for the collection:

```yaml YAML
- name: labels
  label: Labels
  widget: keyvalue
  i18n: duplicate_keys
```

```toml TOML
[[fields]]
name = "labels"
label = "Labels"
widget = "keyvalue"
i18n = "duplicate_keys"
```

```json JSON
{
  "name": "labels",
  "label": "Labels",
  "widget": "keyvalue",
  "i18n": "duplicate_keys"
}
```

```js JavaScript
{
  name: 'labels',
  label: 'Labels',
  widget: 'keyvalue',
  i18n: 'duplicate_keys',
}
```

Output example, with English as the default locale and the `single_file` i18n structure:

```yaml YAML
en:
  labels:
    submit: Submit
    cancel: Cancel
ja:
  labels:
    submit: 送信
    cancel: キャンセル
```

```toml TOML
[en.labels]
submit = "Submit"
cancel = "Cancel"

[ja.labels]
submit = "送信"
cancel = "キャンセル"
```

```json JSON
{
  "en": {
    "labels": {
      "submit": "Submit",
      "cancel": "Cancel"
    }
  },
  "ja": {
    "labels": {
      "submit": "送信",
      "cancel": "キャンセル"
    }
  }
}
```

#### Top-Level Key-Value Pairs

This example demonstrates how to use the `root` option to store key-value pairs at the root level of the entry data:

```yaml YAML
- name: settings
  label: Settings
  widget: keyvalue
  root: true
```

```toml TOML
[[fields]]
name = "settings"
label = "Settings"
widget = "keyvalue"
root = true
```

```json JSON
{
  "name": "settings",
  "label": "Settings",
  "widget": "keyvalue",
  "root": true
}
```

```js JavaScript
{
  name: 'settings',
  label: 'Settings',
  widget: 'keyvalue',
  root: true,
}
```

Output example:

```yaml YAML
theme: dark
notifications: enabled
```

```toml TOML
theme = "dark"
notifications = "enabled"
```

```json JSON
{
  "theme": "dark",
  "notifications": "enabled"
}
```

Source: https://sveltiacms.app/docs/fields/keyvalue

---

## SEO Field

The SEO field type lets users edit how a page appears in search results: its title and description, along with an image, a canonical URL and other properties if you need them. As users type, they see how long each text is and what the search result could look like.

### User Interface

#### Editor

A collapsible group with an input for each [property](#properties). If `required` is set to `false`, a checkbox to add or remove the whole group is displayed, as with an [Object field](https://sveltiacms.app/docs/fields/object).

Below the title and description, a bar compares the length with the [recommended range](#length), e.g. “A bit too short – 26 of 50–60 characters”. This is only advice: users can still save a text that is too short or too long.

If the title or description is left empty, the input shows the text your site uses instead, such as the title of the entry, as a placeholder. The bar then measures that text. This doesn’t apply to a required or read-only property. See [Fallbacks](#fallbacks).

#### Preview

A mock search result with the site name, URL, title and description of the page. Long text is cut off, much like in a real search result. If the page is hidden with `noindex`, a message is shown instead.

The URL comes from the [`site_url`](https://sveltiacms.app/docs/customization#site-url) option and the [`preview_path`](https://sveltiacms.app/docs/collections/entries/previews#preview-paths) option of the collection. Without `preview_path`, only the address of the site is shown.

The image, canonical URL, keywords and any [other fields](#other-fields) aren’t part of the preview. Search engines may also show a different title or description from the ones you provide, so treat it as a guide.

#### Generating Text with AI

With the `use_ai` option, a Generate button with a sparkle icon appears next to the label of the `title` or `description`, so users can have an AI model write it from the content of the entry:

```yaml YAML
fields:
  - { name: title, label: Title }
  - { name: body, label: Body, widget: richtext }
  - name: seo
    label: SEO
    widget: seo
    fields:
      - { name: title, use_ai: true }
      - { name: description, use_ai: true }
```

```toml TOML
[[fields]]
name = "title"
label = "Title"

[[fields]]
name = "body"
label = "Body"
widget = "richtext"

[[fields]]
name = "seo"
label = "SEO"
widget = "seo"
fields = [
  { name = "title", use_ai = true },
  { name = "description", use_ai = true },
]
```

```json JSON
{
  "fields": [
    { "name": "title", "label": "Title" },
    { "name": "body", "label": "Body", "widget": "richtext" },
    {
      "name": "seo",
      "label": "SEO",
      "widget": "seo",
      "fields": [
        { "name": "title", "use_ai": true },
        { "name": "description", "use_ai": true }
      ]
    }
  ]
}
```

```js JavaScript
{
  fields: [
    { name: 'title', label: 'Title' },
    { name: 'body', label: 'Body', widget: 'richtext' },
    {
      name: 'seo',
      label: 'SEO',
      widget: 'seo',
      fields: [
        { name: 'title', use_ai: true },
        { name: 'description', use_ai: true },
      ],
    },
  ],
}
```

The button is enabled once both of the following are filled in:

- **Title:** the [identifier field](https://sveltiacms.app/docs/collections/entries/slugs#specifying-an-identifier-field) of the collection, which is `title` unless you change it.
- **Body:** a [Markdown](https://sveltiacms.app/docs/fields/markdown) or [RichText](https://sveltiacms.app/docs/fields/richtext) field. The field named `body` is preferred. If it’s missing or empty, the first of the others that’s filled in is used.

Otherwise, there’s nothing to base the text on, so the button stays disabled. The text is written in the language of the locale you’re editing, with the [recommended length](#length) in mind. It replaces the current text, and you can edit it before saving. If you edit the title, the body or the property itself while waiting, the result is ignored.

Nothing is sent until someone clicks the button. The CMS then sends the AI provider the title and the beginning of the body, and nothing else from the entry. The provider charges the owner of the API key for each request. It’s the same key as the one used for [other AI features](https://sveltiacms.app/docs/integrations/ai), and you can choose the model under **Default Model for SEO** in the Contents panel of the Settings dialog. Until you do, the CMS uses the smallest model of the first provider it has an API key for. If there’s no key yet, it asks for one when you click the button.

AI can make mistakes, so check the result before publishing.

### Data Type

An object holding the properties that have a value:

```yaml YAML
seo:
  title: Why We Chose Astro
  description: Less complexity, better websites.
```

```toml TOML
[seo]
title = "Why We Chose Astro"
description = "Less complexity, better websites."
```

```json JSON
{
  "seo": {
    "title": "Why We Chose Astro",
    "description": "Less complexity, better websites."
  }
}
```

Empty optional properties are never saved, whether or not the [`omit_empty_optional_fields`](https://sveltiacms.app/docs/data-output#controlling-data-output) option is enabled. If there’s nothing to save, the whole object is left out. This way, a template can fall back to another value with an expression like `seo.title ?? title`, which wouldn’t work with an empty string.

The `noindex` property is different: like any [Boolean field](https://sveltiacms.app/docs/fields/boolean), it’s saved as `false` when it’s turned off. If you list it, the object is usually saved even if the other properties are empty.

### Data Validation

- If the `required` option of a property is set to `true`, the property must be filled in.
- If the `pattern` option of a property is set, its value must match the pattern.
- The [`length`](#length) option only affects the bar. It never causes a validation error.

### Properties

List the properties you need in the [`fields`](#fields) option. The default is `title` and `description`.

| Property      | Value                                                       | Input            |
| ------------- | ----------------------------------------------------------- | ---------------- |
| `title`       | Title shown in search results                               | Single-line text |
| `description` | Description shown in search results                         | Multi-line text  |
| `image`       | Image shown when the page is shared on social media         | Image            |
| `canonical`   | Preferred URL of the page, if it has more than one          | Single-line text |
| `noindex`     | `true` to hide the page from search engines, `false` if not | Toggle switch    |
| `keywords`    | Array of keywords                                           | List             |

Sveltia CMS only saves these values. Your site has to add the matching tags to the page. See [Using the Values](#using-the-values).

#### Fallbacks

Most sites use the title and description of the entry unless the page has separate ones for search engines. The field shows them in the placeholders and the preview, so users can tell when there’s nothing to add.

By default, the properties fall back to these fields of the entry:

- `title`: the [identifier field](https://sveltiacms.app/docs/collections/entries/slugs#specifying-an-identifier-field) of the collection, which is `title` unless you change it
- `description`: the `description` field

If your site works differently, set the `fallback` option to the name of another field, or to a list of names to use the first one that isn’t empty. Set it to `false` if there’s no fallback.

```yaml YAML
- name: seo
  label: SEO
  widget: seo
  fields:
    - { name: title, fallback: [short_title, title] }
    - { name: description, fallback: summary }
```

```toml TOML
[[fields]]
name = "seo"
label = "SEO"
widget = "seo"
fields = [
  { name = "title", fallback = ["short_title", "title"] },
  { name = "description", fallback = "summary" },
]
```

```json JSON
{
  "name": "seo",
  "label": "SEO",
  "widget": "seo",
  "fields": [
    { "name": "title", "fallback": ["short_title", "title"] },
    { "name": "description", "fallback": "summary" }
  ]
}
```

```js JavaScript
{
  name: 'seo',
  label: 'SEO',
  widget: 'seo',
  fields: [
    { name: 'title', fallback: ['short_title', 'title'] },
    { name: 'description', fallback: 'summary' },
  ],
}
```

The fallback text is never saved, so make sure your templates fall back to the same fields.

#### Other Fields

To save something that isn’t one of the properties, add an ordinary [field](https://sveltiacms.app/docs/fields) to the `fields` option. The `widget` option is required here, even for a String field, because an item without it is treated as a property:

```yaml YAML
- name: seo
  label: SEO
  widget: seo
  fields:
    - title
    - description
    - name: changefreq
      label: Change Frequency
      widget: select
      options: [daily, weekly, monthly]
      required: false
```

```toml TOML
[[fields]]
name = "seo"
label = "SEO"
widget = "seo"
fields = [
  "title",
  "description",
  { name = "changefreq", label = "Change Frequency", widget = "select", options = ["daily", "weekly", "monthly"], required = false },
]
```

```json JSON
{
  "name": "seo",
  "label": "SEO",
  "widget": "seo",
  "fields": [
    "title",
    "description",
    {
      "name": "changefreq",
      "label": "Change Frequency",
      "widget": "select",
      "options": ["daily", "weekly", "monthly"],
      "required": false
    }
  ]
}
```

```js JavaScript
{
  name: 'seo',
  label: 'SEO',
  widget: 'seo',
  fields: [
    'title',
    'description',
    {
      name: 'changefreq',
      label: 'Change Frequency',
      widget: 'select',
      options: ['daily', 'weekly', 'monthly'],
      required: false,
    },
  ],
}
```

You can also [include a fieldset](https://sveltiacms.app/docs/fieldsets). In a fieldset, String fields don’t need the `widget` option.

### Options

In addition to the [common field options](https://sveltiacms.app/docs/field-options), the SEO field supports the following options:

#### Required Options

##### `widget`

- **Type**: `string`
- **Default**: `string`

Must be set to `seo`.

**Custom field types named `seo`**

A [custom field type](https://sveltiacms.app/docs/api/field-types) can’t have the name of a built-in one. If your site already registers one named `seo`, rename it. Otherwise, an error is thrown.

#### Optional Options

##### `fields`

- **Type**: `array`
- **Default**: `[title, description]`

The [properties](#properties) to save. Each item is the name of a property, an [ordinary field](#other-fields), or an object with the following options:

| Option | Default | Description |
| --- | --- | --- |
| `name` | Required | The key the property is saved under, e.g. `metaTitle`. |
| `property` | — | The property to save, e.g. `title`. It can be omitted if `name` is a property name. |
| `label` | The localized property name | The label of the input. |
| `hint` | — | A help message displayed below the input. |
| `required` | `false` | Whether the property has to be filled in. Ignored for a read-only property. |
| `readonly` | `false` | Whether to prevent users from editing the property. |
| `i18n` | That of the SEO field | The [i18n strategy](https://sveltiacms.app/docs/i18n/fields) of the property. |
| `pattern` | — | The validation format of a text property, as an array of a regular expression and an error message. |
| `length` | — | The recommended length of the `title` or `description`. See [below](#length). |
| `use_ai` | `false` | Whether to show a button that [generates the text with AI](#generating-text-with-ai). It’s for `title` and `description` only. The button isn’t shown for a read-only property. |
| `fallback` | — | The fields your site uses when the `title` or `description` is empty. See [Fallbacks](#fallbacks). |
| `fields`, `media_folder`, `public_folder` | — | The same as the options of the [Image field](https://sveltiacms.app/docs/fields/image), for the `image` property only. For example, `fields: [src, alt]` saves the alt text along with the image. |

The `label_localized` and `hint_localized` [options](https://sveltiacms.app/docs/i18n/fields#localized-field-options) are also available. A property can’t be listed more than once.

###### `length`

- **Type**: `array` of two integers, or `false`
- **Default**: `[50, 60]` for `title`, `[120, 160]` for `description`

The recommended minimum and maximum numbers of characters, e.g. `[30, 70]`. Set it to `false` to hide the bar.

Full-width characters, such as Chinese, Japanese and Korean ones, count as two because they take up about twice the space.

To prevent users from saving a text that is too long, use the `pattern` option of the property, e.g. `['^.{0,60}$', 'Use 60 characters or fewer.']`.

##### `site_name`

- **Type**: `string`
- **Default**: the hostname of `site_url`

The name of your site to show in the preview.

##### `default`

- **Type**: `object`
- **Default**: none

The default values, as an object with the same keys as the saved one.

##### `collapsed`

- **Type**: `boolean` or `auto`
- **Default**: `false`

Whether to collapse the field by default. If set to `auto`, the field is collapsed if any property is filled in and expanded if all of them are empty.

### Examples

#### Basic Example

This example adds a title and description for search engines to blog posts. The preview shows their URL because the collection has the `preview_path` option.

```yaml YAML
collections:
  - name: posts
    label: Blog Posts
    folder: content/posts
    preview_path: blog/{{slug}}
    fields:
      - { name: title, label: Title }
      - { name: description, label: Description, widget: text }
      - { name: body, label: Body, widget: richtext }
      - name: seo
        label: SEO
        widget: seo
```

```toml TOML
[[collections]]
name = "posts"
label = "Blog Posts"
folder = "content/posts"
preview_path = "blog/{{slug}}"

[[collections.fields]]
name = "title"
label = "Title"

[[collections.fields]]
name = "description"
label = "Description"
widget = "text"

[[collections.fields]]
name = "body"
label = "Body"
widget = "richtext"

[[collections.fields]]
name = "seo"
label = "SEO"
widget = "seo"
```

```json JSON
{
  "collections": [
    {
      "name": "posts",
      "label": "Blog Posts",
      "folder": "content/posts",
      "preview_path": "blog/{{slug}}",
      "fields": [
        { "name": "title", "label": "Title" },
        { "name": "description", "label": "Description", "widget": "text" },
        { "name": "body", "label": "Body", "widget": "richtext" },
        { "name": "seo", "label": "SEO", "widget": "seo" }
      ]
    }
  ]
}
```

```js JavaScript
{
  collections: [
    {
      name: 'posts',
      label: 'Blog Posts',
      folder: 'content/posts',
      preview_path: 'blog/{{slug}}',
      fields: [
        { name: 'title', label: 'Title' },
        { name: 'description', label: 'Description', widget: 'text' },
        { name: 'body', label: 'Body', widget: 'richtext' },
        { name: 'seo', label: 'SEO', widget: 'seo' },
      ],
    },
  ],
}
```

#### Custom Property Names

This example saves the properties under different names, along with the alt text of the image. It’s useful if your site already reads such an object, e.g. one edited with an [Object field](https://sveltiacms.app/docs/fields/object). As long as the names match, existing entries don’t have to be changed.

```yaml YAML
- name: meta
  label: SEO
  widget: seo
  fields:
    - { name: metaTitle, property: title }
    - { name: metaDescription, property: description }
    - { name: metaImage, property: image, fields: [src, alt] }
    - { name: canonicalURL, property: canonical }
```

```toml TOML
[[fields]]
name = "meta"
label = "SEO"
widget = "seo"
fields = [
  { name = "metaTitle", property = "title" },
  { name = "metaDescription", property = "description" },
  { name = "metaImage", property = "image", fields = ["src", "alt"] },
  { name = "canonicalURL", property = "canonical" },
]
```

```json JSON
{
  "name": "meta",
  "label": "SEO",
  "widget": "seo",
  "fields": [
    { "name": "metaTitle", "property": "title" },
    { "name": "metaDescription", "property": "description" },
    { "name": "metaImage", "property": "image", "fields": ["src", "alt"] },
    { "name": "canonicalURL", "property": "canonical" }
  ]
}
```

```js JavaScript
{
  name: 'meta',
  label: 'SEO',
  widget: 'seo',
  fields: [
    { name: 'metaTitle', property: 'title' },
    { name: 'metaDescription', property: 'description' },
    { name: 'metaImage', property: 'image', fields: ['src', 'alt'] },
    { name: 'canonicalURL', property: 'canonical' },
  ],
}
```

### Using the Values

How you read the values depends on your framework. The examples below assume the field is named `seo`.

#### Blume

[Blume](https://useblume.dev/docs/discoverability/metadata#per-page-overrides) reads a `seo` object from the front matter of each page, with the same keys as the property names. You only need to list the properties:

```yaml YAML
- name: seo
  label: SEO
  widget: seo
  fields: [title, description, image, canonical, noindex]
```

```toml TOML
[[fields]]
name = "seo"
label = "SEO"
widget = "seo"
fields = ["title", "description", "image", "canonical", "noindex"]
```

```json JSON
{
  "name": "seo",
  "label": "SEO",
  "widget": "seo",
  "fields": ["title", "description", "image", "canonical", "noindex"]
}
```

```js JavaScript
{
  name: 'seo',
  label: 'SEO',
  widget: 'seo',
  fields: ['title', 'description', 'image', 'canonical', 'noindex'],
}
```

#### Astro

Add the object to the schema of your [content collection](https://docs.astro.build/en/guides/content-collections/). Make the object and its properties optional, because empty ones aren’t saved:

```js src/content.config.js
const posts = defineCollection({
  // …
  schema: z.object({
    title: z.string(),
    seo: z
      .object({
        title: z.string().optional(),
        description: z.string().optional(),
        noindex: z.boolean().optional(),
      })
      .optional(),
  }),
});
```

Then use the values in the `<head>` of your layout:

```astro src/layouts/Post.astro
---
const { title, description, seo } = Astro.props;
---

<title>{seo?.title ?? title}</title>
<meta name="description" content={seo?.description ?? description} />
{seo?.noindex && <meta name="robots" content="noindex" />}
```

#### Hugo

Read the object from the page parameters in your `<head>` partial. The `default` function prevents an error on pages without the object:

```html layouts/partials/head.html
{{ $seo := .Params.seo | default dict }}
<title>{{ or $seo.title .Title }}</title>
<meta name="description" content="{{ or $seo.description .Description }}">
{{ if $seo.noindex }}
  <meta name="robots" content="noindex">
{{ end }}
```

#### Eleventy

Use the `default` filter in your layout. This example is for Nunjucks:

```html _includes/layout.njk
<title>{{ seo.title | default(title) }}</title>
<meta name="description" content="{{ seo.description | default(description) }}">
{% if seo.noindex %}<meta name="robots" content="noindex">{% endif %}
```

In Liquid, the syntax is `{{ seo.title | default: title }}`.

#### Nuxt

With [Nuxt Content](https://content.nuxt.com/), pages have a `seo` object you can pass to `useSeoMeta`. It expects the image as `ogImage`, and a `robots` string, e.g. `noindex, nofollow`, in place of `noindex`:

```yaml YAML
- name: seo
  label: SEO
  widget: seo
  fields:
    - title
    - description
    - { name: ogImage, property: image }
    - { name: robots, label: Robots, widget: string, required: false }
```

```toml TOML
[[fields]]
name = "seo"
label = "SEO"
widget = "seo"
fields = [
  "title",
  "description",
  { name = "ogImage", property = "image" },
  { name = "robots", label = "Robots", widget = "string", required = false },
]
```

```json JSON
{
  "name": "seo",
  "label": "SEO",
  "widget": "seo",
  "fields": [
    "title",
    "description",
    { "name": "ogImage", "property": "image" },
    { "name": "robots", "label": "Robots", "widget": "string", "required": false }
  ]
}
```

```js JavaScript
{
  name: 'seo',
  label: 'SEO',
  widget: 'seo',
  fields: [
    'title',
    'description',
    { name: 'ogImage', property: 'image' },
    { name: 'robots', label: 'Robots', widget: 'string', required: false },
  ],
}
```

#### Frameworks with Top-Level Properties

Docusaurus, Starlight, VitePress and the [jekyll-seo-tag](https://github.com/jekyll/jekyll-seo-tag) plugin only read `title` and `description` at the top level of the front matter. They ignore a nested object unless you customize the theme.

With these, use ordinary [String](https://sveltiacms.app/docs/fields/string) and [Text](https://sveltiacms.app/docs/fields/text) fields instead. Their `minlength` and `maxlength` options show a character counter but, unlike the SEO field, prevent users from saving a text outside the limits.

**Jekyll**

The jekyll-seo-tag plugin uses an object named `seo` for structured data. If you use the SEO field with your own Jekyll templates, give it another name, such as `meta`.

Source: https://sveltiacms.app/docs/fields/seo
