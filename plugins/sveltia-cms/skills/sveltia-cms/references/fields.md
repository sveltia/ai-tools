# Fields: Common Options, Validation, Fieldsets, Field Groups and Conditional Fields

The list of built-in field types and how to create custom ones, options shared by every field type, field validation, fieldsets (reusable field sets), field groups (tabs in the Content Editor) and conditional fields. For the simple input types, see `fields-input.md`.

Generated from the Sveltia CMS documentation. Do not edit by hand.

## Fields

Each collection requires a `fields` property that defines the structure of the content within the collection. Fields specify the type of data to be collected, such as text, images, dates or custom types.

### Field Types

A field type determines how a field is rendered and interacted with in the CMS. Set it with the [`widget`](https://sveltiacms.app/docs/field-options#widget) option. See [Field Types](https://sveltiacms.app/docs/field-types) for the list of [built-in field types](https://sveltiacms.app/docs/field-types#built-in-field-types) and how to create [custom ones](https://sveltiacms.app/docs/field-types#custom-field-types).

### Fieldsets

A [fieldset](https://sveltiacms.app/docs/fieldsets) is a set of fields you define once and include in any collection, file or singleton, or in a List, Object or SEO field. It saves you from repeating the same fields, such as a title, description and image for search engines, in every collection.

### Field Groups

[Field groups](https://sveltiacms.app/docs/field-groups) split a long form into tabs in the Content Editor, so editors see one group of fields at a time instead of scrolling through all of them. You can use them in collections, files and singletons, as well as in List and Object fields and editor components. Groups can also be read-only or hidden. They only change how the fields are shown, not where the values are saved.

### Conditional Fields

A [conditional field](https://sveltiacms.app/docs/conditional-fields) is shown only when other fields have certain values, e.g. a “Columns” field that appears only when the “Layout” field is set to “Grid”.

### Designing Fields

When designing fields for a collection, consider the following best practices:

- Use appropriate [field types](https://sveltiacms.app/docs/field-types) for the data being collected to ensure a good user experience.
- Provide clear labels and hints to guide users in entering data correctly.
- Utilize default values where applicable to streamline data entry.
- Organize fields logically, especially when using nested objects or lists.
- Use [fieldsets](https://sveltiacms.app/docs/fieldsets) to reuse the same fields across collections instead of repeating them.
- Use [field groups](https://sveltiacms.app/docs/field-groups) to split a long form into tabs.
- Use [conditions](https://sveltiacms.app/docs/conditional-fields) to hide fields that don’t apply.
- Leverage the [relation field](https://sveltiacms.app/docs/fields/relation) to create connections between different collections, enhancing data integrity and usability.
- Consider the use of [i18n](https://sveltiacms.app/docs/i18n) for fields that require localization.
- Take advantage of [field validation](https://sveltiacms.app/docs/field-validation) to enforce data integrity.
- Plan for scalability by anticipating future data requirements and structuring fields accordingly.
- Regularly review and update field configurations to adapt to changing content needs.
- Test field configurations thoroughly to ensure they meet user requirements and function as expected.

See also the [Content Modeling Guide](https://sveltiacms.app/docs/content-modeling) for more in-depth advice on designing content structures.

### Field Options

Field types share a set of [common options](https://sveltiacms.app/docs/field-options), such as `name`, `label`, `hint` and `required`. Only `name` is required. Each [field type](https://sveltiacms.app/docs/field-types#built-in-field-types) also has options of its own.

### Field Validation

[Validation rules](https://sveltiacms.app/docs/field-validation) make sure content is complete and in the right format. Fields are required by default, and you can also check values against a pattern, limit their length or range, or require them to be unique in the collection.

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

### Nesting a Fieldset in Itself

A fieldset can also include itself within a List or Object field, up to a depth you choose. This lets editors nest blocks in a page builder, or build a tree such as a multilevel menu. Add the `max_depth` option to the include that repeats the fieldset:

```yaml YAML
fieldsets:
  blocks:
    - name: text
      label: Text
      widget: object
      fields:
        - { name: body, label: Body, widget: richtext }
    - name: section
      label: Section
      widget: object
      fields:
        - { name: heading, label: Heading }
        - name: children
          label: Blocks
          widget: list
          required: false
          types:
            - include: blocks
              max_depth: 3

collections:
  - name: pages
    label: Pages
    folder: content/pages
    fields:
      - { name: title, label: Title }
      - name: content
        label: Content
        widget: list
        types:
          - include: blocks
```

```toml TOML
[[fieldsets.blocks]]
name = "text"
label = "Text"
widget = "object"

[[fieldsets.blocks.fields]]
name = "body"
label = "Body"
widget = "richtext"

[[fieldsets.blocks]]
name = "section"
label = "Section"
widget = "object"

[[fieldsets.blocks.fields]]
name = "heading"
label = "Heading"

[[fieldsets.blocks.fields]]
name = "children"
label = "Blocks"
widget = "list"
required = false

[[fieldsets.blocks.fields.types]]
include = "blocks"
max_depth = 3

[[collections]]
name = "pages"
label = "Pages"
folder = "content/pages"

[[collections.fields]]
name = "title"
label = "Title"

[[collections.fields]]
name = "content"
label = "Content"
widget = "list"

[[collections.fields.types]]
include = "blocks"
```

```json JSON
{
  "fieldsets": {
    "blocks": [
      {
        "name": "text",
        "label": "Text",
        "widget": "object",
        "fields": [{ "name": "body", "label": "Body", "widget": "richtext" }]
      },
      {
        "name": "section",
        "label": "Section",
        "widget": "object",
        "fields": [
          { "name": "heading", "label": "Heading" },
          {
            "name": "children",
            "label": "Blocks",
            "widget": "list",
            "required": false,
            "types": [{ "include": "blocks", "max_depth": 3 }]
          }
        ]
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
          "name": "content",
          "label": "Content",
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
        name: 'text',
        label: 'Text',
        widget: 'object',
        fields: [{ name: 'body', label: 'Body', widget: 'richtext' }],
      },
      {
        name: 'section',
        label: 'Section',
        widget: 'object',
        fields: [
          { name: 'heading', label: 'Heading' },
          {
            name: 'children',
            label: 'Blocks',
            widget: 'list',
            required: false,
            types: [{ include: 'blocks', max_depth: 3 }],
          },
        ],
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
          name: 'content',
          label: 'Content',
          widget: 'list',
          types: [{ include: 'blocks' }],
        },
      ],
    },
  ],
}
```

The `max_depth` option is an integer from 2 to 10. It’s the number of times the fieldset can appear within itself, counting the outermost one. In this example, a page can have a section in a section in a section, and the innermost section has no **Blocks** field.

If fieldsets include each other, e.g. `card` includes `link` and `link` includes `card`, add the option to one of the includes. That’s enough for the whole loop.

**Make the nested list optional**

Set `required: false` on a List field that repeats its fieldset, as in the example. A List field is required by default, so every section would need at least one block before the entry can be saved.

#### What Happens at the Limit

The include gives nothing once the limit is reached, so whatever depends on it is left out at the deepest level:

- a field or variable type that has no subfields or types left
- a field whose [`condition`](https://sveltiacms.app/docs/conditional-fields) refers to a field that was left out
- a `default` value or `thumbnail` option that refers to a field that was left out

Content that is already nested deeper than the limit isn’t shown in the Content Editor, but it’s kept when the entry is saved.

#### Limits on Recursion

- The include has to be within a List or Object field. A fieldset can’t include itself directly in its own list of fields.
- Without the `max_depth` option, a fieldset that includes itself is reported as a config validation error.
- Fieldsets that include themselves can produce up to 20,000 fields in total across the configuration. The number grows quickly when a fieldset includes itself in several places, so use a lower `max_depth` in that case.

### Limitations

- The options of a field can’t be changed where its fieldset is included. To set options for each use, see [Using the Same Fields Under Different Names](#using-the-same-fields-under-different-names).
- Field names must be unique within a list. You can’t include the same fieldset twice in a list, or a fieldset that has a field with the same name as another field in the list.
- A fieldset can’t be used as the single `field` of a List field. Use the `fields` option instead.
- Includes aren’t supported in the fields of [custom editor components](https://sveltiacms.app/docs/api/editor-components), which are defined in JavaScript. Use a JavaScript variable to share fields there.
- Fieldsets hold fields only. Use [YAML anchors and aliases](https://sveltiacms.app/docs/config-basics#anchors-and-aliases) to share anything else, such as the `options` of Select fields.

Source: https://sveltiacms.app/docs/fieldsets

---

## Field Groups

Field groups split a long form into tabs. Instead of scrolling past metadata, SEO fields and other settings to reach the content, editors see one group at a time and switch between them with the tabs.

Groups only change how the fields are shown. Every field is saved exactly where it would be if it were listed in the `fields` option, so you can group the fields of an existing collection without touching its content files.

If some fields of an entry need to be saved in a separate file, use [companion files](https://sveltiacms.app/docs/collections/entries/companion-files) instead. Each file can have field groups of its own.

### Defining Field Groups

Use the `field_groups` option in place of `fields`. Each group has a name, a label and its own list of [fields](https://sveltiacms.app/docs/fields):

```yaml YAML
collections:
  - name: posts
    label: Posts
    folder: content/posts
    field_groups:
      - name: content
        label: Content
        fields:
          - { name: title, label: Title }
          - { name: body, label: Body, widget: richtext }
      - name: meta
        label: Metadata
        fields:
          - { name: date, label: Date, widget: datetime }
          - { name: tags, label: Tags, widget: list }
```

```toml TOML
[[collections]]
name = "posts"
label = "Posts"
folder = "content/posts"

[[collections.field_groups]]
name = "content"
label = "Content"

[[collections.field_groups.fields]]
name = "title"
label = "Title"

[[collections.field_groups.fields]]
name = "body"
label = "Body"
widget = "richtext"

[[collections.field_groups]]
name = "meta"
label = "Metadata"

[[collections.field_groups.fields]]
name = "date"
label = "Date"
widget = "datetime"

[[collections.field_groups.fields]]
name = "tags"
label = "Tags"
widget = "list"
```

```json JSON
{
  "collections": [
    {
      "name": "posts",
      "label": "Posts",
      "folder": "content/posts",
      "field_groups": [
        {
          "name": "content",
          "label": "Content",
          "fields": [
            { "name": "title", "label": "Title" },
            { "name": "body", "label": "Body", "widget": "richtext" }
          ]
        },
        {
          "name": "meta",
          "label": "Metadata",
          "fields": [
            { "name": "date", "label": "Date", "widget": "datetime" },
            { "name": "tags", "label": "Tags", "widget": "list" }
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
      name: 'posts',
      label: 'Posts',
      folder: 'content/posts',
      field_groups: [
        {
          name: 'content',
          label: 'Content',
          fields: [
            { name: 'title', label: 'Title' },
            { name: 'body', label: 'Body', widget: 'richtext' },
          ],
        },
        {
          name: 'meta',
          label: 'Metadata',
          fields: [
            { name: 'date', label: 'Date', widget: 'datetime' },
            { name: 'tags', label: 'Tags', widget: 'list' },
          ],
        },
      ],
    },
  ],
}
```

The fields of all the groups are saved together, in the order the groups list them. As a result:

- Field names must be unique across the groups, not just within one.
- Options that refer to fields, such as `summary`, `sortable_fields` and `identifier_field`, use the field names as usual, whichever group a field is in.
- `fields` and `field_groups` can’t be used together. If both are given, that’s reported as an error, and the groups are ignored.

You can use `field_groups` in:

- an [entry collection](https://sveltiacms.app/docs/collections/entries) and its `index_file`
- a file of a [file collection](https://sveltiacms.app/docs/collections/files), and a [singleton](https://sveltiacms.app/docs/collections/singletons)
- an [Object field](https://sveltiacms.app/docs/fields/object) and a [List field](https://sveltiacms.app/docs/fields/list) (see [List and Object Fields](#list-and-object-fields))
- a [variable type](https://sveltiacms.app/docs/fields/list#variable-type) of an Object or List field
- a custom [editor component](#editor-components) in the `block` or `dialog` mode

A group can’t directly hold another group, but an Object or List field in a group can have groups of its own. Image and SEO fields can’t have groups.

### Group Options

| Option | Default | Description |
| --- | --- | --- |
| `name` | Required | Unique identifier for the group among its sibling groups. |
| `label` | The `name` option value | Label shown on the tab. |
| `fields` | Required | Fields of the group. |
| `readonly` | `false` | Whether to make every field in the group read-only. |
| `hidden` | `false` | Whether to hide the group and its fields from the Content Editor. |

A field in a read-only group can’t opt out with `readonly: false`.

A hidden group has no tab, and its fields aren’t shown in the editor or the preview. Otherwise, its fields work as usual:

- Their values are kept when an entry is saved.
- Their default values still apply to new entries.
- They’re not validated, since no one can change them.

This is useful for values that your site or an import script maintains. In the example below, the analytics settings are read-only and the schema version is hidden:

```yaml YAML
singletons:
  - name: settings
    label: Site Settings
    file: content/settings.yml
    field_groups:
      - name: general
        label: General
        fields:
          - { name: title, label: Site Title }
      - name: analytics
        label: Analytics
        readonly: true
        fields:
          - { name: tracking_id, label: Tracking ID, required: false }
      - name: internal
        label: Internal
        hidden: true
        fields:
          - { name: schema_version, label: Schema Version, default: '2' }
```

```toml TOML
[[singletons]]
name = "settings"
label = "Site Settings"
file = "content/settings.yml"

[[singletons.field_groups]]
name = "general"
label = "General"

[[singletons.field_groups.fields]]
name = "title"
label = "Site Title"

[[singletons.field_groups]]
name = "analytics"
label = "Analytics"
readonly = true

[[singletons.field_groups.fields]]
name = "tracking_id"
label = "Tracking ID"
required = false

[[singletons.field_groups]]
name = "internal"
label = "Internal"
hidden = true

[[singletons.field_groups.fields]]
name = "schema_version"
label = "Schema Version"
default = "2"
```

```json JSON
{
  "singletons": [
    {
      "name": "settings",
      "label": "Site Settings",
      "file": "content/settings.yml",
      "field_groups": [
        {
          "name": "general",
          "label": "General",
          "fields": [{ "name": "title", "label": "Site Title" }]
        },
        {
          "name": "analytics",
          "label": "Analytics",
          "readonly": true,
          "fields": [{ "name": "tracking_id", "label": "Tracking ID", "required": false }]
        },
        {
          "name": "internal",
          "label": "Internal",
          "hidden": true,
          "fields": [{ "name": "schema_version", "label": "Schema Version", "default": "2" }]
        }
      ]
    }
  ]
}
```

```js JavaScript
{
  singletons: [
    {
      name: 'settings',
      label: 'Site Settings',
      file: 'content/settings.yml',
      field_groups: [
        {
          name: 'general',
          label: 'General',
          fields: [{ name: 'title', label: 'Site Title' }],
        },
        {
          name: 'analytics',
          label: 'Analytics',
          readonly: true,
          fields: [{ name: 'tracking_id', label: 'Tracking ID', required: false }],
        },
        {
          name: 'internal',
          label: 'Internal',
          hidden: true,
          fields: [{ name: 'schema_version', label: 'Schema Version', default: '2' }],
        },
      ],
    },
  ],
}
```

### List and Object Fields

Use `field_groups` in place of `fields` in an Object or List field, or in a variable type listed in the `types` option. In a List field, each item has its own tabs:

```yaml YAML
- name: members
  label: Members
  widget: list
  field_groups:
    - name: profile
      label: Profile
      fields:
        - { name: name, label: Name }
        - { name: bio, label: Biography, widget: text }
    - name: links
      label: Links
      fields:
        - { name: website, label: Website, required: false }
```

```toml TOML
[[fields]]
name = "members"
label = "Members"
widget = "list"

[[fields.field_groups]]
name = "profile"
label = "Profile"

[[fields.field_groups.fields]]
name = "name"
label = "Name"

[[fields.field_groups.fields]]
name = "bio"
label = "Biography"
widget = "text"

[[fields.field_groups]]
name = "links"
label = "Links"

[[fields.field_groups.fields]]
name = "website"
label = "Website"
required = false
```

```json JSON
{
  "name": "members",
  "label": "Members",
  "widget": "list",
  "field_groups": [
    {
      "name": "profile",
      "label": "Profile",
      "fields": [
        { "name": "name", "label": "Name" },
        { "name": "bio", "label": "Biography", "widget": "text" }
      ]
    },
    {
      "name": "links",
      "label": "Links",
      "fields": [{ "name": "website", "label": "Website", "required": false }]
    }
  ]
}
```

```js JavaScript
{
  name: 'members',
  label: 'Members',
  widget: 'list',
  field_groups: [
    {
      name: 'profile',
      label: 'Profile',
      fields: [
        { name: 'name', label: 'Name' },
        { name: 'bio', label: 'Biography', widget: 'text' },
      ],
    },
    {
      name: 'links',
      label: 'Links',
      fields: [{ name: 'website', label: 'Website', required: false }],
    },
  ],
}
```

The same rules apply as at the top level, with these additions:

- Field names only have to be unique across the groups of the same field or variable type, not the whole entry.
- `field_groups` can’t be used together with `field` or `types` either. With `types`, add the groups to each variable type. With `field`, add them to the Object field used as the subfield.

### Editor Components

A [custom editor component](https://sveltiacms.app/docs/api/editor-components) can take `field_groups` in place of `fields`, in the `block` and `dialog` modes. The `inline` mode only takes a single field, so it has no tabs. If both options are given, the component isn’t registered. The field values are passed to `toBlock` and `toPreview` as usual:

```js
CMS.registerEditorComponent({
  id: 'youtube',
  label: 'YouTube',
  mode: 'dialog',
  field_groups: [
    {
      name: 'video',
      label: 'Video',
      fields: [{ name: 'id', label: 'Video ID' }],
    },
    {
      name: 'playback',
      label: 'Playback',
      fields: [{ name: 'start', label: 'Start Time', required: false }],
    },
  ],
  pattern: /^{{< youtube id="(?<id>.*?)" start="(?<start>.*?)" >}}$/m,
  toBlock: ({ id = '', start = '' }) => `{{< youtube id="${id}" start="${start}" >}}`,
});
```

### Field Groups in the Content Editor

Each group that isn’t hidden and has at least one field gets a tab at the top of the edit pane, which shows the fields of the selected group. With a single group to show, there are no tabs.

- The tabs stay at the top of the pane while you scroll. In a narrow pane, such as on a phone, you can scroll them sideways.
- Both panes show the same group when you edit two locales side by side.
- The built-in preview shows the fields of the selected group. A [custom preview template](https://sveltiacms.app/docs/api/preview-templates) still gets the whole entry.
- The selected group is remembered for the collection or file until you reload the CMS, so the next entry opens on the same tab.
- The folder picker of [nested entries](https://sveltiacms.app/docs/collections/entries/nested) is shown in the first group.
- You can switch groups with the arrow keys once a tab has focus.

A tab is shown in red with a dot when one of its fields is invalid in the pane’s locale. If a save fails, the editor switches to the first group with an error, unless the current group has one. Selecting an error in the [Validation panel](https://sveltiacms.app/docs/ui/content-editor/sidebar#validation-panel) also switches to the group of the field.

#### Nested Tabs

Groups in a List or Object field, a variable type or an editor component work like the top-level ones, with these differences:

- Each List item has its own selected tab, which moves with the item when you reorder the list. A new item starts on the first tab.
- The tabs scroll along with the fields, and the selected tab isn’t remembered for the next entry.
- The built-in preview doesn’t follow nested tabs. It shows all nested fields, except those in hidden groups.

Errors are marked in the same way, and a failed save or selecting an error in the Validation panel switches the tabs at every level.

### Using Fieldsets in a Group

A [fieldset](https://sveltiacms.app/docs/fieldsets) can be included in the fields of a group like in any other list of fields. Its fields belong to the group it’s included in, and a read-only or hidden group applies to them as well.

### Editing Field Groups

The [Configuration Editor](https://sveltiacms.app/docs/ui/config-editor#field-groups) can group top-level and nested fields, add and delete groups, and move fields between them.

### Compatibility

Field groups are a Sveltia CMS feature. Netlify/Decap CMS doesn’t support the `field_groups` option, so a configuration that uses it won’t work there.

Source: https://sveltiacms.app/docs/field-groups

---

## Field Options

The options on this page are shared by the field types. Each type also has options of its own, described on [its page](https://sveltiacms.app/docs/field-types#built-in-field-types). Only [`name`](#name) is required.

Most options work with every field type, except [`pattern`](#pattern) and [`unique`](#unique), which only apply to certain types. Another exception is the [Hidden](https://sveltiacms.app/docs/fields/hidden) field type, which only supports the `name`, `widget`, `default` and `i18n` options since it has no UI.

### Basic Options

These options identify a field and describe it to users.

#### `name`

- **Type**: `string`

The unique identifier for the field among its sibling fields. This option is required for all field types, including the [Hidden](https://sveltiacms.app/docs/fields/hidden) field type. It’s used as the key in the output data and to reference the field in various contexts, such as in [Compute](https://sveltiacms.app/docs/fields/compute) and [Relation](https://sveltiacms.app/docs/fields/relation) fields as well as an [entry collection](https://sveltiacms.app/docs/collections/entries)’s `identifier_field`, `summary`, `sortable_fields` and so on.

The naming convention for field names is typically `snake_case` or `camelCase` — the choice is yours, but keep the style consistent. However, it cannot contain spaces, periods (`.`), asterisks (`*`), colons (`:`) or angle brackets (`<`, `>`).

There are two special field names to be aware of:

- A field named `title` is treated as the default `identifier_field` for an [entry collection](https://sveltiacms.app/docs/collections/entries), meaning it will be used as the entry title and slug unless another field is explicitly set as the `identifier_field`.
- A field named `body` is treated as the main content of the entry, and its value will be placed below the front matter if the collection uses a front matter format like YAML, TOML or JSON. This behavior can be configured using the [`body_field` option](https://sveltiacms.app/docs/collections/entries/formats#body-field-for-front-matter-formats) for collections and collection files.

#### `widget`

- **Type**: `string`
- **Default**: `string`

A field type. It’s one of the lowercase names of the [built-in field types](https://sveltiacms.app/docs/field-types#built-in-field-types) or a registered [custom field type](https://sveltiacms.app/docs/api/field-types) name. If not specified, it defaults to `string`, which is a single-line text input.

#### `label`

- **Type**: `string`
- **Default**: value of the `name` option

The human-readable label for the field. It’s displayed in the UI as the field’s title.

#### `label_localized`

- **Type**: `object`

Labels for specific locales, keyed by locale code, taking precedence over `label`. See [Localized Field Options](https://sveltiacms.app/docs/i18n/fields#localized-field-options) for details.

#### `hint`

- **Type**: `string`
- **Default**: `""`

A short description or hint for the field value, which provides additional context to users. It’s displayed below the field input in the UI, but not while the field is [read-only](#readonly). Basic Markdown formatting is supported, including bold, italics, strikethrough, links and inline code.

To add a line break, use a literal backslash followed by `n`. In a plain or single-quoted YAML string, that’s `\n`. In JSON or a double-quoted YAML/TOML string, escape the backslash: `\\n`. A real newline is rendered as a space.

#### `hint_localized`

- **Type**: `object`

Hints for specific locales, keyed by locale code, taking precedence over `hint`. See [Localized Field Options](https://sveltiacms.app/docs/i18n/fields#localized-field-options) for details.

#### `comment`

- **Type**: `string`
- **Default**: `""`

A comment to be added before the field in the output file. It’s only supported for the `yaml` format and front matter in YAML. Other formats, such as JSON and TOML, ignore this option. The comment is not displayed in the UI. Use the [`hint`](#hint) option to show a description to users. A line break can be given as `\n`.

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

### Validation Options

These options restrict the values a field accepts. See [Field Validation](https://sveltiacms.app/docs/field-validation) for a guide with examples, including the options specific to some field types.

#### `required`

- **Type**: `boolean` or array of locale codes
- **Default**: `true`

A boolean indicating whether **data input** is required for the field. Unless explicitly set to `false`, fields are required by default, meaning users must provide a value when creating or editing an entry.

If [i18n](https://sveltiacms.app/docs/i18n) is enabled, the option accepts an array of locale codes to specify which locales require input. For example, `required: [en, fr]` means that input is required for English and French locales only.

With [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial) enabled, an entry in draft can be saved with its required fields left empty, so unfinished work isn’t held up. They’re enforced again once the entry moves on from the drafting stage.

If the `omit_empty_optional_fields` [output option](https://sveltiacms.app/docs/data-output#controlling-data-output) is enabled, this option affects **data output** as well: a field with `required: false` is left out of the output when it’s empty. Otherwise, an empty optional field is saved as `null`, an empty string or an empty array/object, depending on the field type.

See [Required Fields](https://sveltiacms.app/docs/field-validation#required-fields) for examples.

#### `pattern`

- **Type**: `array` of `string` (or `RegExp` in JavaScript API)

An array containing a [regular expression](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Regular_expressions) pattern used to validate the field’s value and an error message to show when it doesn’t match. The regular expression can be provided in one of the following formats:

- A string representing the regex pattern without delimiters, e.g. `'^[A-Za-z0-9]+$'`.
- A string representing the regex pattern with delimiters and flags, e.g. `'/^[a-z0-9]+$/i'`. The delimiters must be slashes `/`.
- A `RegExp` object when using the [JavaScript API](https://sveltiacms.app/docs/api/initialization).

For example, to restrict a String field to alphanumeric characters, you can use the following configuration:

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

See [Patterns](https://sveltiacms.app/docs/field-validation#patterns) for the field types that support this option, more examples and how values are matched.

#### `unique`

- **Type**: `boolean`
- **Default**: `false`

Whether the field’s value must be different from the value of the same field in every other entry of the collection, like a `UNIQUE` constraint in a relational database. An entry whose value is already used by another entry can’t be saved until the value is changed. This is useful for a product code, an ISBN or an email address that has to be distinct.

The option is available for the [String](https://sveltiacms.app/docs/fields/string), [Text](https://sveltiacms.app/docs/fields/text), [Number](https://sveltiacms.app/docs/fields/number), [Color](https://sveltiacms.app/docs/fields/color), [DateTime](https://sveltiacms.app/docs/fields/datetime), [Markdown](https://sveltiacms.app/docs/fields/markdown) and [RichText](https://sveltiacms.app/docs/fields/richtext) fields, as well as the [File](https://sveltiacms.app/docs/fields/file), [Image](https://sveltiacms.app/docs/fields/image), [Relation](https://sveltiacms.app/docs/fields/relation), [Select](https://sveltiacms.app/docs/fields/select) and [Video](https://sveltiacms.app/docs/fields/video) fields taking a single value.

See [Unique Values](https://sveltiacms.app/docs/field-validation#unique-values) for an example, how values are compared and where the option is ignored.

### Behavior Options

These options control how a field works in the Content Editor.

#### `default`

The initial value of the field in a new entry. It’s available on many field types, and the accepted values depend on the type, so see the page of each [field type](https://sveltiacms.app/docs/field-types).

The value must be fixed, as the configuration can’t contain functions. To compute initial values in JavaScript, register a [default value provider](https://sveltiacms.app/docs/api/default-values).

#### `readonly`

- **Type**: `boolean`
- **Default**: `false` (except for UUID fields, which default to `true`)

A boolean indicating whether the field is read-only. It’s useful for fields with a default value that should not be modified by users.

On a [List](https://sveltiacms.app/docs/fields/list) or [Object](https://sveltiacms.app/docs/fields/object) field, the subfields are read-only as well, and no subfield can opt out. On a [RichText](https://sveltiacms.app/docs/fields/richtext) field, the editor components in the value can’t be changed or removed either, and no image can be dropped or pasted into it.

#### `condition`

- **Type**: `object`

A condition to show the field, based on the values of other fields. While the field is hidden, it’s not validated and its value isn’t saved. See [Conditional Fields](https://sveltiacms.app/docs/conditional-fields) for details.

#### `on_demand`

- **Type**: `boolean`
- **Default**: `false`

Whether to keep an optional field out of the form until it’s needed. While the field is unset, it’s listed in the **Add Field** menu at the end of its field list instead. The option requires `required: false` and the `unset_optional_fields` [output option](https://sveltiacms.app/docs/data-output#controlling-data-output). See [Adding Fields on Demand](https://sveltiacms.app/docs/data-output/empty-values#adding-fields-on-demand) for details.

#### `preview`

- **Type**: `boolean`
- **Default**: `true`

Whether to show a preview of the field’s value in the Preview Pane. This is useful for fields with large content, such as rich text or code fields, where a preview may not be necessary.

#### `i18n`

- **Type**: `boolean`, `translate`, `duplicate`, `sync`, `duplicate_if_empty` or `none`
- **Default**: `false`, or the parent field’s option for a subfield whose parent uses `duplicate` or `sync`

Indicates whether the field supports internationalization (i18n). The values are:

- `true` (or `translate`): The field is enabled in all locales.
- `false` (or `none`): The field is enabled in the default locale only.
- `duplicate`: The field is read-only in non-default locales, and the default locale’s value is copied to them.
- `sync`: The field can be edited in every locale, and a change made in any locale is copied to the other locales, so every locale keeps the same value.
- `duplicate_if_empty`: The default locale’s value is copied only to the non-default locales where the field is empty. The field can still be edited there. This value is available for the Code, DateTime, File, Image, Number, Relation, RichText, Select, String, Text and Video field types.

A subfield without its own `i18n` option follows its parent’s `duplicate` or `sync` strategy. Under a parent with `true`, such a subfield is hidden in non-default locales. See the [i18n documentation](https://sveltiacms.app/docs/i18n/fields) for more details.

Source: https://sveltiacms.app/docs/field-options

---

## Field Validation

Validation rules make sure the content your editors enter is complete and in the format your site expects. An entry with an invalid value can’t be saved until the value is corrected.

You set most rules with field options, and write [your own](#custom-validation) in JavaScript for anything else. The [`required`](https://sveltiacms.app/docs/field-options#required), [`pattern`](https://sveltiacms.app/docs/field-options#pattern) and [`unique`](https://sveltiacms.app/docs/field-options#unique) options are shared by many field types, while others, such as `minlength`, belong to specific ones. For the exact rules of a field type, see the Data Validation section of its page, e.g. [String](https://sveltiacms.app/docs/fields/string#data-validation).

### When Fields Are Validated

An entry is validated when it’s saved. Each invalid field shows an error message, and the [Validation Panel](https://sveltiacms.app/docs/ui/content-editor/sidebar#validation-panel) lists all the errors. From then on, a field is checked again as its value changes. Users can also check an entry at any time with the Validate button in the panel.

Some fields are not validated:

- a field hidden by a [condition](https://sveltiacms.app/docs/conditional-fields#what-happens-to-hidden-fields) or in a hidden [field group](https://sveltiacms.app/docs/field-groups)
- a field that can’t be edited in a given locale because of its [`i18n`](https://sveltiacms.app/docs/field-options#i18n) option
- a DateTime field with the [`auto_now`](https://sveltiacms.app/docs/fields/datetime#auto-now) option or a Number field with the [`auto_increment`](https://sveltiacms.app/docs/fields/number#auto-increment) option, as the value is set automatically

#### Empty Fields

Built-in rules other than `required` describe a value, so they only apply to a field that has one. An optional field left empty is valid even when it has a `pattern`, `minlength`, `min` or similar option. Those rules take effect as soon as something is entered.

### Required Fields

Fields are required by default. To make a field optional, set the `required` option to `false`:

```yaml YAML
- name: subtitle
  label: Subtitle
  required: false
```

```toml TOML
[[fields]]
name = "subtitle"
label = "Subtitle"
required = false
```

```json JSON
{
  "name": "subtitle",
  "label": "Subtitle",
  "required": false
}
```

```js JavaScript
{
  name: 'subtitle',
  label: 'Subtitle',
  required: false,
}
```

A value made up only of whitespace counts as empty. A Boolean field always has a value, either `true` or `false`, so `required` can’t be used to make users turn it on.

#### Requiring Specific Locales

If [i18n](https://sveltiacms.app/docs/i18n/fields#requiring-specific-locales) is enabled for a field, a value is required in every locale by default. To require it in some locales only, pass an array of locale codes. In this example, the title is required in English and French, and optional in any other locale:

```yaml YAML
- name: title
  label: Title
  i18n: true
  required: [en, fr]
```

```toml TOML
[[fields]]
name = "title"
label = "Title"
i18n = true
required = ["en", "fr"]
```

```json JSON
{
  "name": "title",
  "label": "Title",
  "i18n": true,
  "required": ["en", "fr"]
}
```

```js JavaScript
{
  name: 'title',
  label: 'Title',
  i18n: true,
  required: ['en', 'fr'],
}
```

#### Required Fields in Drafts

With [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial) enabled, an entry in draft can be saved with its required fields left empty by default. They’re enforced once the entry moves on from the drafting stage. All the other rules still apply to drafts. See [Required Fields](https://sveltiacms.app/docs/workflows/editorial/publishing#required-fields) in the workflow documentation for details.

### Patterns

Use the `pattern` option to match a value against a regular expression. It takes an array of the expression and the error message to show when the value doesn’t match. This example accepts a product code like `ABC-1234`:

```yaml YAML
- name: sku
  label: SKU
  hint: Three capital letters, a hyphen and four digits
  pattern:
    - '^[A-Z]{3}-\d{4}$'
    - 'Use a format like ABC-1234.'
```

```toml TOML
[[fields]]
name = "sku"
label = "SKU"
hint = "Three capital letters, a hyphen and four digits"
pattern = ['^[A-Z]{3}-\d{4}$', 'Use a format like ABC-1234.']
```

```json JSON
{
  "name": "sku",
  "label": "SKU",
  "hint": "Three capital letters, a hyphen and four digits",
  "pattern": ["^[A-Z]{3}-\\d{4}$", "Use a format like ABC-1234."]
}
```

```js JavaScript
{
  name: 'sku',
  label: 'SKU',
  hint: 'Three capital letters, a hyphen and four digits',
  pattern: [/^[A-Z]{3}-\d{4}$/, 'Use a format like ABC-1234.'],
}
```

Tell users about the expected format in the [`hint`](https://sveltiacms.app/docs/field-options#hint) option as well, so they don’t have to run into the error first.

The option is available for the Code, Color, DateTime, File, Image, Map, Markdown, Number, Relation, RichText, Select, String, Text and Video fields, as well as a [simple List field](https://sveltiacms.app/docs/fields/list#simple-list-field). See [`pattern`](https://sveltiacms.app/docs/field-options#pattern) for the formats a regular expression can be written in.

#### Common Patterns

| Accepted value | Pattern |
| --- | --- |
| Lowercase letters, numbers and single hyphens, e.g. `my-first-post` | `^[a-z0-9]+(-[a-z0-9]+)*$` |
| Version number, e.g. `1.20.3` | `^\d+\.\d+\.\d+$` |
| HTTPS URL | `^https://` |
| Text that doesn’t end with a period | `[^.]$` |
| Text starting with `DOI:` in any letter case | `/^doi:/i` |

**Tip**

A backslash has to be escaped in JSON and in a double-quoted YAML or TOML string, e.g. `"^\\d+$"`. In a single-quoted YAML or TOML string, write it as is: `'^\d+$'`.

#### How Values Are Matched

- The pattern can match any part of the value. Add `^` and `$` to match the whole value.
- Leading and trailing whitespace in the value is ignored.
- A number is tested as a string.
- A file just uploaded to a File, Image or Video field is tested by its name until the entry is saved. After that, its path or URL is tested.
- For a String field with the [`prefix`](https://sveltiacms.app/docs/fields/string#prefix) or [`suffix`](https://sveltiacms.app/docs/fields/string#suffix) option, the pattern is tested against the saved value, which includes them.
- For a field with multiple values, the pattern is tested against all the values joined with commas, e.g. `foo,bar,baz`, rather than against each one. To accept lowercase words only, use `^[a-z]+(,[a-z]+)*$`.

### Lengths, Ranges and Item Counts

Some field types have options to limit the length of the text, the range of the value or the number of items:

| Field type | Options | What’s limited |
| --- | --- | --- |
| [String](https://sveltiacms.app/docs/fields/string#minlength), [Text](https://sveltiacms.app/docs/fields/text#minlength) | `minlength`, `maxlength` | Number of characters |
| [Number](https://sveltiacms.app/docs/fields/number#min) | `min`, `max` | Value |
| [DateTime](https://sveltiacms.app/docs/fields/datetime#min) | `min`, `max` | Date or time |
| [List](https://sveltiacms.app/docs/fields/list#min) | `min`, `max` | Number of items |
| [KeyValue](https://sveltiacms.app/docs/fields/keyvalue#min) | `min`, `max` | Number of key-value pairs |
| [File](https://sveltiacms.app/docs/fields/file#min), [Image](https://sveltiacms.app/docs/fields/image), [Relation](https://sveltiacms.app/docs/fields/relation#min), [Select](https://sveltiacms.app/docs/fields/select#min) | `min`, `max` | Number of selected files, entries or options, if `multiple` is enabled |

This example requires a summary of 50 to 160 characters and a rating from 1 to 5. The tags can be left out, but if there are any, there must be 2 to 5 of them:

```yaml YAML
- name: summary
  label: Summary
  widget: text
  minlength: 50
  maxlength: 160
- name: rating
  label: Rating
  widget: number
  min: 1
  max: 5
- name: tags
  label: Tags
  widget: list
  required: false
  min: 2
  max: 5
```

```toml TOML
[[fields]]
name = "summary"
label = "Summary"
widget = "text"
minlength = 50
maxlength = 160

[[fields]]
name = "rating"
label = "Rating"
widget = "number"
min = 1
max = 5

[[fields]]
name = "tags"
label = "Tags"
widget = "list"
required = false
min = 2
max = 5
```

```json JSON
[
  {
    "name": "summary",
    "label": "Summary",
    "widget": "text",
    "minlength": 50,
    "maxlength": 160
  },
  {
    "name": "rating",
    "label": "Rating",
    "widget": "number",
    "min": 1,
    "max": 5
  },
  {
    "name": "tags",
    "label": "Tags",
    "widget": "list",
    "required": false,
    "min": 2,
    "max": 5
  }
]
```

```js JavaScript
[
  {
    name: 'summary',
    label: 'Summary',
    widget: 'text',
    minlength: 50,
    maxlength: 160,
  },
  {
    name: 'rating',
    label: 'Rating',
    widget: 'number',
    min: 1,
    max: 5,
  },
  {
    name: 'tags',
    label: 'Tags',
    widget: 'list',
    required: false,
    min: 2,
    max: 5,
  },
];
```

A Number field accepts integers only by default. Set its [`value_type`](https://sveltiacms.app/docs/fields/number#value-type) option to `float` to accept decimals.

### Email Addresses and URLs

Set the [`type`](https://sveltiacms.app/docs/fields/string#type) option of a String field to `email` or `url` to accept only a valid email address or URL. You don’t need a pattern for these:

```yaml YAML
- name: contact_email
  label: Contact Email
  type: email
- name: website
  label: Website
  type: url
  required: false
```

```toml TOML
[[fields]]
name = "contact_email"
label = "Contact Email"
type = "email"

[[fields]]
name = "website"
label = "Website"
type = "url"
required = false
```

```json JSON
[
  {
    "name": "contact_email",
    "label": "Contact Email",
    "type": "email"
  },
  {
    "name": "website",
    "label": "Website",
    "type": "url",
    "required": false
  }
]
```

```js JavaScript
[
  {
    name: 'contact_email',
    label: 'Contact Email',
    type: 'email',
  },
  {
    name: 'website',
    label: 'Website',
    type: 'url',
    required: false,
  },
];
```

A URL has to be absolute, including the scheme, e.g. `https://example.com`. To restrict the URL further, e.g. to a certain domain, add a [pattern](#patterns).

### Unique Values

Set the `unique` option to `true` to make sure a value isn’t used in the same field of any other entry in the collection:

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

See [`unique`](https://sveltiacms.app/docs/field-options#unique) for the field types that support the option.

**Tip**

If entries already share a value when the option is added, none of them can be saved again until its value is distinct.

#### How Values Are Compared

- The value is compared with the value of the same field in the same locale of the other entries in the collection, including the unpublished entries with [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial). The entries the collection’s [`filter`](https://sveltiacms.app/docs/collections/entries/listings#filtering-entries) option leaves out don’t count.
- Leading and trailing whitespace is ignored, and the comparison is case-sensitive, except for a Color field, where `#FF0000` and `#ff0000` are the same color. A Number field value is compared numerically, so `1` and `01` are the same number.
- An empty value is never a duplicate. A field with `required: false` can therefore be left empty in any number of entries.
- A file just uploaded to a File, Image or Video field is a new file, so it’s never a duplicate.

#### Where the Option Is Ignored

The option is only available in an [entry collection](https://sveltiacms.app/docs/collections/entries). It’s ignored in:

- a [file collection](https://sveltiacms.app/docs/collections/files)
- [Hugo’s special index file](https://sveltiacms.app/docs/collections/entries/listings#managing-hugo-s-special-index-file)
- a field taking multiple values
- a field in a [List](https://sveltiacms.app/docs/fields/list) field or a rich text editor component, because it can appear more than once in an entry

### Custom Validation

If the built-in options aren’t enough, register a [custom validator](https://sveltiacms.app/docs/api/validators) with JavaScript. It can add rules to built-in fields, compare fields with each other, check an entry against a schema or call an external service.

For example, this validator makes sure an event doesn’t end before it starts:

```js
CMS.registerValidator({
  collection: 'events',
  validate: ({ data: { start_date: start, end_date: end } }) => {
    if (start && end && new Date(end) < new Date(start)) {
      return { end_date: 'The end date must not be earlier than the start date' };
    }

    return undefined;
  },
});
```

If a rule belongs to an input control, create a [custom field type](https://sveltiacms.app/docs/api/field-types) instead. Its `isValid` method validates the value wherever the field type is used. See [Custom Validation](https://sveltiacms.app/docs/api/field-types#custom-validation) for details.

### Checking Files in a Script

These rules apply when an entry is saved. To check files that already exist, such as after a configuration change, use the [`validateContent`](https://sveltiacms.app/docs/api/content-validation) method in a script or CI job.

Source: https://sveltiacms.app/docs/field-validation

---

## Conditional Fields

A conditional field is shown only when other fields have certain values. For example, a “Columns” field can appear only when the “Layout” field is set to “Grid”, so editors don’t see options that don’t apply.

Add the `condition` option to the field to be shown or hidden. The option names the field to check and the value to look for:

```yaml YAML
collections:
  - name: pages
    label: Pages
    folder: content/pages
    fields:
      - { name: title, label: Title }
      - { name: layout, label: Layout, widget: select, options: [grid, stack] }
      - name: columns
        label: Columns
        widget: number
        default: 3
        condition: { field: layout, eq: grid }
```

```toml TOML
[[collections]]
name = "pages"
label = "Pages"
folder = "content/pages"

[[collections.fields]]
name = "title"
label = "Title"

[[collections.fields]]
name = "layout"
label = "Layout"
widget = "select"
options = ["grid", "stack"]

[[collections.fields]]
name = "columns"
label = "Columns"
widget = "number"
default = 3
condition = { field = "layout", eq = "grid" }
```

```json JSON
{
  "collections": [
    {
      "name": "pages",
      "label": "Pages",
      "folder": "content/pages",
      "fields": [
        { "name": "title", "label": "Title" },
        {
          "name": "layout",
          "label": "Layout",
          "widget": "select",
          "options": ["grid", "stack"]
        },
        {
          "name": "columns",
          "label": "Columns",
          "widget": "number",
          "default": 3,
          "condition": { "field": "layout", "eq": "grid" }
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
      name: 'pages',
      label: 'Pages',
      folder: 'content/pages',
      fields: [
        { name: 'title', label: 'Title' },
        {
          name: 'layout',
          label: 'Layout',
          widget: 'select',
          options: ['grid', 'stack'],
        },
        {
          name: 'columns',
          label: 'Columns',
          widget: 'number',
          default: 3,
          condition: { field: 'layout', eq: 'grid' },
        },
      ],
    },
  ],
}
```

On a [List](https://sveltiacms.app/docs/fields/list) or [Object](https://sveltiacms.app/docs/fields/object) field, the condition applies to the whole field, including its subfields. The subfields can have conditions of their own as well.

### What Happens to Hidden Fields

**Hidden values aren’t saved**

A hidden field is left out of the saved file. If you add a condition to a field of an existing collection, the values of the entries that don’t meet it are removed the next time each entry is saved.

While a field is hidden:

- It’s not shown in the Content Editor or the preview.
- It’s not validated, so the entry can be saved even if the field is required and empty.
- It counts as empty in the conditions of other fields.
- Its value isn’t used anywhere else, such as in slugs, [Compute](https://sveltiacms.app/docs/fields/compute) fields or the filters of [Relation](https://sveltiacms.app/docs/fields/relation) fields.

The value is kept while the entry is being edited, so switching the layout to “Stack” and back to “Grid” brings the number of columns back. Once the entry is saved without the value, it’s gone from the file.

### Writing Conditions

You can write a condition in the configuration file, or add it with the [Configuration Editor](https://sveltiacms.app/docs/ui/config-editor#conditions).

A rule has a `field` and at least one of the following options, which are the same as those of [view filters](https://sveltiacms.app/docs/collections/entries/filtering#comparing-values):

| Option | Description |
| --- | --- |
| `eq` | The field value has to be equal to the given value. |
| `ne` | The field value has to be different from the given value. |
| `lt` | The field value has to be less than the given value. |
| `lte` | The field value has to be less than or equal to the given value. |
| `gt` | The field value has to be greater than the given value. |
| `gte` | The field value has to be greater than or equal to the given value. |
| `in` | The field value has to be equal to one of the given values, defined as an array. |
| `not_in` | The field value has to be different from all the given values, defined as an array. |
| `empty` | The field value has to be empty (`true`) or not (`false`). |
| `pattern` | The field value has to match the given regular expression. |

When a rule has several options, all of them have to match. For example, `{ field: price, gte: 10, lt: 100 }` is met by a price from 10 up to, but not including, 100.

Some values need extra care:

- **Fields without a value**, including hidden ones, only meet `ne`, `not_in` and `empty: true`.
- **Boolean fields** without a value count as `false`, since the editor shows them as off. The exception is an optional field while the [`unset_optional_fields`](https://sveltiacms.app/docs/data-output/empty-values#unset-values) output option is enabled.
- **Fields with several values**, such as List fields and Select fields with the `multiple` option, meet a rule if any of the values does. `ne` and `not_in` are the opposite: none of the values can be equal to a given one.
- **DateTime fields** are compared as dates with `lt`, `lte`, `gt` and `gte`. The given value has to be in the same format as the field value, a [date without a time](https://sveltiacms.app/docs/collections/entries/filtering#dates-without-a-time) or a template tag like `{{today}}`. With `eq`, `ne`, `in` and `not_in`, they’re compared as text.

#### Combining Rules

Use `all` to require every rule, or `any` to require at least one of them:

```yaml YAML
fields:
  - { name: layout, label: Layout, widget: select, options: [grid, masonry, stack] }
  - { name: featured, label: Featured, widget: boolean }
  - name: columns
    label: Columns
    widget: number
    condition:
      any:
        - { field: layout, eq: grid }
        - { field: layout, eq: masonry }
  - name: badge
    label: Badge
    condition:
      all:
        - { field: layout, ne: stack }
        - { field: featured, eq: true }
```

```toml TOML
[[fields]]
name = "layout"
label = "Layout"
widget = "select"
options = ["grid", "masonry", "stack"]

[[fields]]
name = "featured"
label = "Featured"
widget = "boolean"

[[fields]]
name = "columns"
label = "Columns"
widget = "number"
condition.any = [
  { field = "layout", eq = "grid" },
  { field = "layout", eq = "masonry" },
]

[[fields]]
name = "badge"
label = "Badge"
condition.all = [
  { field = "layout", ne = "stack" },
  { field = "featured", eq = true },
]
```

```json JSON
{
  "fields": [
    {
      "name": "layout",
      "label": "Layout",
      "widget": "select",
      "options": ["grid", "masonry", "stack"]
    },
    { "name": "featured", "label": "Featured", "widget": "boolean" },
    {
      "name": "columns",
      "label": "Columns",
      "widget": "number",
      "condition": {
        "any": [
          { "field": "layout", "eq": "grid" },
          { "field": "layout", "eq": "masonry" }
        ]
      }
    },
    {
      "name": "badge",
      "label": "Badge",
      "condition": {
        "all": [
          { "field": "layout", "ne": "stack" },
          { "field": "featured", "eq": true }
        ]
      }
    }
  ]
}
```

```js JavaScript
{
  fields: [
    {
      name: 'layout',
      label: 'Layout',
      widget: 'select',
      options: ['grid', 'masonry', 'stack'],
    },
    { name: 'featured', label: 'Featured', widget: 'boolean' },
    {
      name: 'columns',
      label: 'Columns',
      widget: 'number',
      condition: {
        any: [
          { field: 'layout', eq: 'grid' },
          { field: 'layout', eq: 'masonry' },
        ],
      },
    },
    {
      name: 'badge',
      label: 'Badge',
      condition: {
        all: [
          { field: 'layout', ne: 'stack' },
          { field: 'featured', eq: true },
        ],
      },
    },
  ],
}
```

To check one field for several values, `in` is shorter than `any`: `{ field: layout, in: [grid, masonry] }`.

`all` and `any` can’t be nested or used together. The `condition` option can’t be a plain list of rules either, because it wouldn’t be clear whether all or any of them have to be met.

### Referring to Other Fields

The name in a rule is looked up among the fields next to the conditional field first. If it’s not there, each level above is searched, out to the top-level fields. This means that:

- A subfield of a List item can depend on another subfield of the same item, using just its name.
- A subfield can also depend on a top-level field, using just its name.
- If the same name is used at several levels, the closest one wins.

In the example below, each block has its own `layout`, and the `columns` field follows the layout of the block it’s in:

```yaml YAML
fields:
  - name: blocks
    label: Blocks
    widget: list
    types:
      - name: gallery
        label: Gallery
        fields:
          - { name: layout, label: Layout, widget: select, options: [grid, stack] }
          - name: columns
            label: Columns
            widget: number
            condition: { field: layout, eq: grid }
```

```toml TOML
[[fields]]
name = "blocks"
label = "Blocks"
widget = "list"

[[fields.types]]
name = "gallery"
label = "Gallery"

[[fields.types.fields]]
name = "layout"
label = "Layout"
widget = "select"
options = ["grid", "stack"]

[[fields.types.fields]]
name = "columns"
label = "Columns"
widget = "number"
condition = { field = "layout", eq = "grid" }
```

```json JSON
{
  "fields": [
    {
      "name": "blocks",
      "label": "Blocks",
      "widget": "list",
      "types": [
        {
          "name": "gallery",
          "label": "Gallery",
          "fields": [
            {
              "name": "layout",
              "label": "Layout",
              "widget": "select",
              "options": ["grid", "stack"]
            },
            {
              "name": "columns",
              "label": "Columns",
              "widget": "number",
              "condition": { "field": "layout", "eq": "grid" }
            }
          ]
        }
      ]
    }
  ]
}
```

```js JavaScript
{
  fields: [
    {
      name: 'blocks',
      label: 'Blocks',
      widget: 'list',
      types: [
        {
          name: 'gallery',
          label: 'Gallery',
          fields: [
            {
              name: 'layout',
              label: 'Layout',
              widget: 'select',
              options: ['grid', 'stack'],
            },
            {
              name: 'columns',
              label: 'Columns',
              widget: 'number',
              condition: { field: 'layout', eq: 'grid' },
            },
          ],
        },
      ],
    },
  ],
}
```

To refer to a subfield of an Object field from outside, use dot notation, e.g. `{ field: seo.title, empty: false }`.

A field inside the items of a list can’t be referred to from outside the list, not even with a wildcard (`*`) or an item number. You can only check the list as a whole, e.g. `{ field: images, empty: false }`.

If the field in the rule isn’t [localized](https://sveltiacms.app/docs/i18n), its value in the default locale is used in every locale. Otherwise, each locale is checked on its own, so a field can be shown in one locale and hidden in another.

#### Circular References

Conditions can’t depend on each other in a circle, directly or through other fields. This is reported as a configuration error, along with the fields involved, e.g. `columns → display → columns`.

This also applies to two fields that are each shown while the other is empty:

```yaml
# This doesn’t work
- { name: url, label: URL, condition: { field: file, empty: true } }
- { name: file, label: File, widget: file, condition: { field: url, empty: true } }
```

Add a field for the choice instead, and let both fields depend on it:

```yaml
- { name: source, label: Source, widget: select, options: [url, file], default: url }
- { name: url, label: URL, condition: { field: source, eq: url } }
- { name: file, label: File, widget: file, condition: { field: source, eq: file } }
```

### Conditions or Variable Types?

[List](https://sveltiacms.app/docs/fields/list) and [Object](https://sveltiacms.app/docs/fields/object#variable-type) fields also support variable types, where editors pick a type and get a different set of fields for each.

- Use a condition when a few fields depend on a setting and the rest are always there.
- Use variable types when each choice has a set of fields of its own, like the blocks of a page builder.

### Limitations

- Fields with a condition can’t be changed with [bulk editing](https://sveltiacms.app/docs/collections/entries/reordering#bulk-editing-entries).
- The key subfield of a list with the [`map_key_field`](https://sveltiacms.app/docs/fields/list#map-key-field) option can’t have a condition, because each item needs a key.
- The option is ignored on the fields of a [rich text](https://sveltiacms.app/docs/fields/richtext) editor component.
- [Field groups](https://sveltiacms.app/docs/field-groups) can’t have a condition. Add one to each field in the group instead.

### Compatibility

Conditional fields are a Sveltia CMS feature. Netlify/Decap CMS doesn’t support the `condition` option and always shows the field. If you’re coming from Static CMS, see its [migration guide](https://sveltiacms.app/docs/migration/static-cms#widgets) for the differences.

Source: https://sveltiacms.app/docs/conditional-fields

---

## Field Types

A field type determines how a field is rendered and interacted with in the CMS. Each field type has its own set of options, behaviors, validations and data formats.

**Note for Netlify/Decap CMS users**

In Sveltia CMS, what was previously referred to as a **widget** in Netlify/Decap CMS is now called a **field type**. This change was made to better align with common content management terminology, as originally [proposed](https://github.com/decaporg/decap-cms/issues/3719) by Netlify CMS maintainers themselves.

The functionality and configuration options remain the same. The `widget` property is still used in the configuration for backward compatibility.

### Built-in Field Types

Sveltia CMS includes the following field types out of the box:

<CardGroup cols={3}>
  <Card title="Boolean" href="/docs/fields/boolean" icon="toggle-right">
    A toggle switch for true/false values.
  </Card>
  <Card title="Code" href="/docs/fields/code" icon="code">
    A code editor for various programming languages.
  </Card>
  <Card title="Color" href="/docs/fields/color" icon="palette">
    A color picker.
  </Card>
  <Card title="Compute" href="/docs/fields/compute" icon="calculator">
    A read-only field that computes its value based on other fields.
  </Card>
  <Card title="DateTime" href="/docs/fields/datetime" icon="calendar-clock">
    A date and time picker.
  </Card>
  <Card title="File" href="/docs/fields/file" icon="file-up">
    A file uploader and selector.
  </Card>
  <Card title="Hidden" href="/docs/fields/hidden" icon="eye-off">
    A hidden field that is not displayed in the UI.
  </Card>
  <Card title="Image" href="/docs/fields/image" icon="image">
    A variant of File with image-specific features.
  </Card>
  <Card title="KeyValue" href="/docs/fields/keyvalue" icon="list-tree">
    A field for storing key-value pairs.
  </Card>
  <Card title="List" href="/docs/fields/list" icon="list">
    A list of items, which can be of any field type.
  </Card>
  <Card title="Map" href="/docs/fields/map" icon="map-pin">
    A geo-location picker.
  </Card>
  <Card title="Markdown" href="/docs/fields/markdown" icon="file-text">
    An alias of RichText with no HTML support.
  </Card>
  <Card title="Number" href="/docs/fields/number" icon="hash">
    A numeric input field.
  </Card>
  <Card title="Object" href="/docs/fields/object" icon="braces">
    A field for storing nested objects.
  </Card>
  <Card title="Relation" href="/docs/fields/relation" icon="link">
    A field for creating relationships between entries in different collections.
  </Card>
  <Card title="RichText" href="/docs/fields/richtext" icon="pen-line">
    A rich text editor with Markdown and HTML support.
  </Card>
  <Card title="Select" href="/docs/fields/select" icon="list-filter">
    A dropdown or multi-select field.
  </Card>
  <Card title="SEO" href="/docs/fields/seo" icon="search">
    A group of inputs for search engines, such as the title and description, with a search result preview.
  </Card>
  <Card title="String" href="/docs/fields/string" icon="type">
    A single-line text input.
  </Card>
  <Card title="Text" href="/docs/fields/text" icon="align-left">
    A multi-line text input.
  </Card>
  <Card title="UUID" href="/docs/fields/uuid" icon="fingerprint">
    A field that generates a unique identifier.
  </Card>
  <Card title="Video" href="/docs/fields/video" icon="video">
    A video uploader and selector, with YouTube and free stock videos.
  </Card>
</CardGroup>

**Breaking change from Netlify CMS**

The deprecated Date widget is not supported in Sveltia CMS (and Decap CMS). Use the DateTime field instead.

### Custom Field Types

Developers can create [custom field types](https://sveltiacms.app/docs/api/field-types) to extend the functionality of Sveltia CMS.

See [Field Options](https://sveltiacms.app/docs/field-options) for the options shared by every field type, [Field Validation](https://sveltiacms.app/docs/field-validation) for validation rules and [Fields](https://sveltiacms.app/docs/fields#designing-fields) for design tips.

Source: https://sveltiacms.app/docs/field-types
