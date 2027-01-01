# Field Types: Simple Input

The simple input field types: String, Text, Number, Boolean, Select, Color and Hidden. For the options shared by every field type, see `fields.md`.

Generated from the Sveltia CMS documentation. Do not edit by hand.

## String Field

The String field type allows users to input and manage short to medium-length text strings within the CMS entry form.

**Alternative for longer or multiple strings**

If you need to handle longer text content, consider using the [Text](https://sveltiacms.app/docs/fields/text) or [RichText](https://sveltiacms.app/docs/fields/richtext) field type instead.

If you need to manage multiple strings, consider using the simple [List](https://sveltiacms.app/docs/fields/list) field type instead.

### User Interface

#### Editor

Single-line text input field for entering short to medium-length strings. It supports standard text input features like copy-paste, undo-redo and basic keyboard shortcuts.

Additional text can be displayed before or after the input field using the `before_input` and `after_input` options.

A character counter can be displayed if the `minlength` or `maxlength` option is set, and a user-friendly validation message will appear if the input does not meet the specified length requirements. The counter only counts what the user types: the `prefix` and `suffix` are not included.

Emoji autocomplete is enabled by default, unless the `type` option is `url` or `email`. Typing a colon followed by one or more characters, such as `:smi`, brings up a list of matching emojis, the same way it works on GitHub, Slack and other apps. Use the arrow keys to move through the list, the Enter or Tab key to insert the selected emoji, and the Escape key to dismiss the list. This can be turned off with the `use_emoji_autocomplete` option.

#### Preview

A read-only view of the entered string. If the `prefix` or `suffix` options are set, they will be displayed along with the string in the preview.

If the string is a YouTube video URL, it will be automatically embedded in the preview for better visualization.

If the string is a regular URL, it will be displayed as a clickable link that opens in a new browser tab.

**CSP**

You may need to update your Content Security Policy (CSP) to allow embedding YouTube videos. See the [CSP documentation](https://sveltiacms.app/docs/security/csp) for more details.

### Data Type

A string. If the `required` option is set to `false` and the field is left empty, the value will be an empty string.

### Data Validation

- If the `required` option is set to `true`, the string must not be empty.
- If the `minlength` and/or `maxlength` options are specified, the string length must be within the defined limits. The length doesn’t include the `prefix` and `suffix`, or leading and trailing whitespace, and an emoji counts as a single character.
- If the `type` option is `url` or `email`, the string must be a valid URL or email address, checked without the `prefix` and `suffix`. An email address must also have a dot in its domain name.
- If the `pattern` option is provided, the string must match the specified regular expression pattern.

### Options

In addition to the [common field options](https://sveltiacms.app/docs/field-options), the String field supports the following options:

#### Optional Options

##### `widget`

- **Type**: `string`
- **Default**: `string`

Must be set to `string`, but is optional since it is the default field type.

##### `default`

- **Type**: `string`
- **Default**: `""`

The default value for the field. It’s used when creating a new entry, and when opening an existing entry that doesn’t have the field, such as one written before the field was added to the configuration.

##### `type`

- **Type**: `string`
- **Default**: `""`

The value type, either `url` or `email`. This option shows the matching keyboard on mobile devices, and also enables basic validation for URL or email format.

##### `prefix`

- **Type**: `string`
- **Default**: `""`

Strings to be prepended to the value when saving or displaying it. If the value is empty, the prefix will not be added.

##### `suffix`

- **Type**: `string`
- **Default**: `""`

Strings to be appended to the value when saving or displaying it. If the value is empty, the suffix will not be added.

##### `minlength`

- **Type**: `integer`
- **Default**: `0`

Minimum length of the string, not counting the `prefix` and `suffix`. This enables a character counter in the UI and validation.

##### `maxlength`

- **Type**: `integer`
- **Default**: `Infinity`

Maximum length of the string, not counting the `prefix` and `suffix`. This enables a character counter in the UI and validation.

##### `before_input`

- **Type**: `string`
- **Default**: `""`

Text to display before the input field.

##### `after_input`

- **Type**: `string`
- **Default**: `""`

Text to display after the input field.

##### `use_emoji_autocomplete`

- **Type**: `boolean`
- **Default**: `true`, unless the `type` option is `url` or `email`

Whether to enable emoji autocomplete in the text input. When set to `true`, typing a colon followed by one or more characters, such as `:smi`, brings up a list of matching emojis that can be inserted into the field.

The colon must be at the beginning of the input or preceded by a space or an opening bracket. A colon in the middle of a word, as in `12:34`, does not trigger the suggestions.

### Examples

#### Basic String Field

The following example demonstrates a basic String field for entering a title. Note that the `widget` option is optional since `string` is the default field type.

```yaml YAML
- name: title
  label: Title
```

```toml TOML
[[fields]]
name = "title"
label = "Title"
```

```json JSON
{
  "name": "title",
  "label": "Title"
}
```

```js JavaScript
{
  name: "title",
  label: "Title",
}
```

Output example:

```yaml YAML
title: My First Post
```

```toml TOML
title = "My First Post"
```

```json JSON
{
  "title": "My First Post"
}
```

#### Minimum and Maximum Length

The following example demonstrates a String field with `minlength` and `maxlength` options set to enforce input length constraints. It also includes a `default` value.

```yaml YAML
- name: title
  label: Title
  widget: string
  default: 'Enter your title here.'
  minlength: 5
  maxlength: 100
```

```toml TOML
[[fields]]
name = "title"
label = "Title"
widget = "string"
default = "Enter your title here."
minlength = 5
maxlength = 100
```

```json JSON
{
  "name": "title",
  "label": "Title",
  "widget": "string",
  "default": "Enter your title here.",
  "minlength": 5,
  "maxlength": 100
}
```

```js JavaScript
{
  name: "title",
  label: "Title",
  widget: "string",
  default: "Enter your title here.",
  minlength: 5,
  maxlength: 100,
}
```

Output example:

```yaml YAML
title: My Second Post
```

```toml TOML
title = "My Second Post"
```

```json JSON
{
  "title": "My Second Post"
}
```

#### URL Field

The following example demonstrates a String field configured for URL input. Validation will ensure that the entered value is a properly formatted URL.

```yaml YAML
- name: website
  label: Website
  widget: string
  type: url
```

```toml TOML
[[fields]]
name = "website"
label = "Website"
widget = "string"
type = "url"
```

```json JSON
{
  "name": "website",
  "label": "Website",
  "widget": "string",
  "type": "url"
}
```

```js JavaScript
{
  name: "website",
  label: "Website",
  widget: "string",
  type: "url",
}
```

Output example:

```yaml YAML
website: https://example.com
```

```toml TOML
website = "https://example.com"
```

```json JSON
{
  "website": "https://example.com"
}
```

#### Email Field with Prefix and Suffix

Some use cases may require adding specific text before or after the input value, such as `mailto:` for email links or query parameters. The following example demonstrates a String field configured for email input with `prefix` and `suffix` options.

```yaml YAML
- name: contact_email_link
  label: Contact Email Link
  widget: string
  type: email
  prefix: 'mailto:'
  suffix: '?subject=Inquiry'
```

```toml TOML
[[fields]]
name = "contact_email_link"
label = "Contact Email Link"
widget = "string"
type = "email"
prefix = "mailto:"
suffix = "?subject=Inquiry"
```

```json JSON
{
  "name": "contact_email_link",
  "label": "Contact Email Link",
  "widget": "string",
  "type": "email",
  "prefix": "mailto:",
  "suffix": "?subject=Inquiry"
}
```

```js JavaScript
{
  name: "contact_email_link",
  label: "Contact Email Link",
  widget: "string",
  type: "email",
  prefix: "mailto:",
  suffix: "?subject=Inquiry",
}
```

Output example:

```yaml YAML
contact_email_link: mailto:contact@example.com?subject=Inquiry
```

```toml TOML
contact_email_link = "mailto:contact@example.com?subject=Inquiry"
```

```json JSON
{
  "contact_email_link": "mailto:contact@example.com?subject=Inquiry"
}
```

Alternatively, you can use a Compute field to generate the full email link based on a separate email String field, as shown in the [Compute field documentation](https://sveltiacms.app/docs/fields/compute#email-link).

#### Hashtag Field

The following example demonstrates a String field configured for entering hashtags, with a `#` symbol displayed before the input field and a hint to guide users. Unlike the `prefix` option, which adds text to the saved value, the `before_input` option only affects the UI display, not the stored data.

```yaml YAML
- name: hashtag
  label: Hashtag
  widget: string
  before_input: '#'
  hint: 'Enter a hashtag without the # symbol.'
```

```toml TOML
[[fields]]
name = "hashtag"
label = "Hashtag"
widget = "string"
before_input = "#"
hint = "Enter a hashtag without the # symbol."
```

```json JSON
{
  "name": "hashtag",
  "label": "Hashtag",
  "widget": "string",
  "before_input": "#",
  "hint": "Enter a hashtag without the # symbol."
}
```

```js JavaScript
{
  name: "hashtag",
  label: "Hashtag",
  widget: "string",
  before_input: "#",
  hint: "Enter a hashtag without the # symbol.",
}
```

Output example:

```yaml YAML
hashtag: travel
```

```toml TOML
hashtag = "travel"
```

```json JSON
{
  "hashtag": "travel"
}
```

Source: https://sveltiacms.app/docs/fields/string

---

## Text Field

The Text field type provides a multi-line text area for users to input longer strings of text within the CMS.

**Alternative for shorter or rich text**

If you need to handle shorter text content, consider using the [String](https://sveltiacms.app/docs/fields/string) field type instead.

If you need rich text formatting, consider using the [RichText](https://sveltiacms.app/docs/fields/richtext) field type instead.

### User Interface

#### Editor

Multi-line text area for entering longer strings of text. It supports standard text input features like copy-paste, undo-redo and basic keyboard shortcuts.

A character counter can be displayed if the `minlength` or `maxlength` option is set, and a user-friendly validation message will appear if the input does not meet the specified length requirements.

Emoji autocomplete is enabled by default. Typing a colon followed by one or more characters, such as `:smi`, brings up a list of matching emojis, the same way it works on GitHub, Slack and other apps. Use the arrow keys to move through the list, the Enter or Tab key to insert the selected emoji, and the Escape key to dismiss the list. This can be turned off with the `use_emoji_autocomplete` option.

#### Preview

A read-only view of the entered text.

### Data Type

A string with possible line breaks (`\n` characters) representing the entered text. If the `required` option is set to `false` and the field is left empty, the value will be an empty string.

### Data Validation

- If the `required` option is set to `true`, the text must not be empty.
- If the `minlength` and/or `maxlength` options are specified, the text length must be within the defined limits.
- If the `pattern` option is provided, the text must match the specified regular expression pattern.

### Options

In addition to the [common field options](https://sveltiacms.app/docs/field-options), the Text field supports the following options:

#### Required Options

##### `widget`

- **Type**: `string`
- **Default**: `string`

Must be set to `text`.

#### Optional Options

##### `default`

- **Type**: `string`
- **Default**: `""`

The default value for the field. It’s used when creating a new entry, and when opening an existing entry that doesn’t have the field, such as one written before the field was added to the configuration.

##### `minlength`

- **Type**: `integer`
- **Default**: `0`

Minimum length of the string. This enables a character counter in the UI and validation.

##### `maxlength`

- **Type**: `integer`
- **Default**: `Infinity`

Maximum length of the string. This enables a character counter in the UI and validation.

##### `use_emoji_autocomplete`

- **Type**: `boolean`
- **Default**: `true`

Whether to enable emoji autocomplete in the text area. When set to `true`, typing a colon followed by one or more characters, such as `:smi`, brings up a list of matching emojis that can be inserted into the field.

The colon must be at the beginning of a line or preceded by a space or an opening bracket. A colon in the middle of a word, as in `12:34`, does not trigger the suggestions.

### Examples

#### Basic Text Field

This example shows a simple Text field without any additional options.

```yaml YAML
- name: description
  label: Description
  widget: text
```

```toml TOML
[[fields]]
name = "description"
label = "Description"
widget = "text"
```

```json JSON
{
  "name": "description",
  "label": "Description",
  "widget": "text"
}
```

```js JavaScript
{
  name: "description",
  label: "Description",
  widget: "text",
}
```

Output example:

```yaml YAML
description: "This is a sample description.\nIt can span multiple lines."
```

```toml TOML
description = """This is a sample description.
It can span multiple lines."""
```

```json JSON
{
  "description": "This is a sample description.\nIt can span multiple lines."
}
```

#### Default Text Field with Length Restrictions

This example shows a Text field with a default value and length restrictions. The field requires a minimum of 10 characters and allows a maximum of 500 characters.

```yaml YAML
- name: description
  label: Description
  widget: text
  default: 'Enter your description here.'
  minlength: 10
  maxlength: 500
```

```toml TOML
[[fields]]
name = "description"
label = "Description"
widget = "text"
default = "Enter your description here."
minlength = 10
maxlength = 500
```

```json JSON
{
  "name": "description",
  "label": "Description",
  "widget": "text",
  "default": "Enter your description here.",
  "minlength": 10,
  "maxlength": 500
}
```

```js JavaScript
{
  name: "description",
  label: "Description",
  widget: "text",
  default: "Enter your description here.",
  minlength: 10,
  maxlength: 500,
}
```

Output example:

```yaml YAML
description: 'Enter your description here.'
```

```toml TOML
description = "Enter your description here."
```

```json JSON
{
  "description": "Enter your description here."
}
```

Source: https://sveltiacms.app/docs/fields/text

---

## Number Field

The Number field type allows users to input numeric values using a specialized input field that supports incrementing and decrementing values.

### User Interface

#### Editor

A text input field that only accepts numeric values. It includes up and down arrows for incrementing or decrementing the value, as well as support for decimal points and negative numbers.

Additional text can be displayed before or after the input field using the `before_input` and `after_input` options.

When both the [`min`](#min) and [`max`](#max) options are set, a slider is also shown for picking a number. It moves in increments of [`step`](#step), starting from `min`, and a number that falls between two increments can still be typed in the input field. There is no slider in the following cases:

- The range has fewer than 2 or more than 1,000 increments, e.g. `0` to `1` with the default `step`.
- Stepping is disabled with `step: -1`.
- The [`value_type`](#value-type) takes integers, and `min`, `max` or `step` has a fraction.
- The [`auto_increment`](#auto-increment) option is enabled.
- The field is in the [bulk editor](https://sveltiacms.app/docs/collections/entries/reordering#bulk-editing-entries), or is shown within a line of text in a rich text editor component.

A field with the [`auto_increment`](#auto-increment) option is read-only, as its value is assigned automatically. The field is hidden while a new entry is being created.

#### Preview

A localized string representation of the number, formatted according to the preview locale. All the decimal places of the value are shown, without rounding.

### Data Type

A number if the `value_type` option is set to `int` (default) or `float`. If the `required` option is set to `false` and the field is left empty, the value will be `null`.

If `value_type` is other than `int` or `float`, the value will be stored as a string.

### Data Validation

- If the `required` option is set to `true`, the number value must not be `null` (i.e. the field must not be left empty).
- The number value must be within the range defined by the `min` and `max` options, if specified.
- The number value must conform to the type defined by the `value_type` option.
- The input must be a number the field can store. Text that isn’t a number, such as `abc`, an infinite number and, with `value_type: int`, an integer beyond the range JavaScript can represent exactly (2<sup>53</sup>) are reported as invalid rather than being saved as an empty value.
- If the [`unique`](https://sveltiacms.app/docs/field-options#unique) option is set to `true`, the number must not be used in the same field of any other entry in the collection.

A field with the [`auto_increment`](#auto-increment) option is not validated, as its value is assigned automatically.

### Options

In addition to the [common field options](https://sveltiacms.app/docs/field-options), the Number field supports the following options:

#### Required Options

##### `widget`

- **Type**: `string`
- **Default**: `string`

Must be set to `number`.

#### Optional Options

**Breaking change from Netlify/Decap CMS**

Sveltia CMS does not support the deprecated camelCase `valueType` option. Use `value_type` instead.

##### `default`

- **Type**: `number` or `string`
- **Default**: `null`

The default value for the field. It has to be a number of the [`value_type`](#value-type): an integer for `int` and `int/string`, any number for `float` and `float/string`. A string is parsed as a number. A value that can’t be parsed is reported as a config validation error on the login screen, because the field would otherwise come up empty.

##### `value_type`

- **Type**: `string`
- **Default**: `int`

The type of value to store. Can be one of the following:

- `int`: The UI only accepts integer input, and the value is stored as an integer.
- `float`: The UI accepts decimal input, and the value is stored as a floating-point number.
- `int/string`: The UI only accepts integer input, but the value is stored as a string.
- `float/string`: The UI accepts decimal input, but the value is stored as a string.

**Note for Netlify/Decap CMS users**

The [Netlify/Decap CMS document](https://decapcms.org/docs/widgets/#Number) says the `value_type` option accepts any type other than `int` and `float`, which results in the value being stored as a string. However, this doesn’t actually work in Decap CMS. So, Sveltia CMS officially supports only `int` and `float`, along with the new `int/string` and `float/string` types. For backward compatibility, other types are treated like `int/string`: the UI only accepts integer input, and the value is stored as a string.

##### `min`

- **Type**: `number`
- **Default**: `-Infinity`

The minimum allowed value for the field. This enables validation to ensure that users enter a value greater than or equal to this minimum.

Setting it to `0` or higher also brings up a numeric keypad on mobile devices. Without it, the full keyboard is shown, because the numeric keypad on iOS has no minus key for entering a negative number.

##### `max`

- **Type**: `number`
- **Default**: `Infinity`

The maximum allowed value for the field. This enables validation to ensure that users enter a value less than or equal to this maximum.

##### `step`

- **Type**: `number`
- **Default**: `1`

The increment/decrement step for the input field. This determines the amount by which the value changes when using the up and down arrows.

Set it to `-1` to hide the up and down buttons and disable stepping with the arrow keys. This is useful for a number that isn’t meant to be stepped, like an ID copied from another system.

##### `auto_increment`

- **Type**: `boolean`
- **Default**: `false`

Whether to number the entries automatically when they’re saved, like an `AUTO_INCREMENT` column in a relational database. This is useful for an invoice number, a podcast episode number or any other sequential ID. See the [example](#sequential-number) below.

- A new entry is given the integer after the highest number any entry in the collection has, including the unpublished entries with [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial). The first entry is numbered `1`, or the [`min`](#min) value if it’s set, so `min: 1000` starts the numbering from `1000`, and `min: 0` from `0`.
- The number is assigned when the entry is saved, before its slug is created, so it can be used in the collection’s [`slug`](https://sveltiacms.app/docs/collections/entries/slugs) template.
- An existing entry keeps its number. An entry saved before the option was enabled is given one the next time it’s saved.
- A duplicated entry is given a new number.
- With a [`value_type`](#value-type) that stores the value as a string, such as `int/string`, the number is stored as a string.

If the number is only used as the slug and doesn’t need to be stored in the entry, use the collection’s [`slug.auto_increment`](https://sveltiacms.app/docs/collections/entries/slugs#numbering-slugs-automatically) option instead.

The option is only available in an [entry collection](https://sveltiacms.app/docs/collections/entries). It’s ignored in a [file collection](https://sveltiacms.app/docs/collections/files) and the [Hugo’s special index file](https://sveltiacms.app/docs/collections/entries/listings#managing-hugo-s-special-index-file), as well as for a field in a [List](https://sveltiacms.app/docs/fields/list) field or a rich text editor component.

**Warning**

Unlike a database, Sveltia CMS doesn’t keep a counter: the next number is worked out in the browser from the entries that exist when an entry is saved. This has two consequences:

- Deleted entries aren’t tracked, so a number can be reused. If the entry with the highest number is deleted, the next new entry is given the same number, even though it’s a different entry. Avoid deleting numbered entries if the numbers must never be reused, e.g. when they’re referenced from outside the site.
- If two users save new entries at the same moment, the entries may end up with the same number.

##### `before_input`

- **Type**: `string`
- **Default**: `""`

Additional text to display before the input field.

##### `after_input`

- **Type**: `string`
- **Default**: `""`

Additional text to display after the input field.

### Examples

#### Basic Number Field

This example demonstrates a simple Number field configuration that allows users to input integer values.

```yaml YAML
- name: quantity
  label: Quantity
  widget: number
```

```toml TOML
[[fields]]
name = "quantity"
label = "Quantity"
widget = "number"
```

```json JSON
{
  "name": "quantity",
  "label": "Quantity",
  "widget": "number"
}
```

```js JavaScript
{
  name: 'quantity',
  label: 'Quantity',
  widget: 'number',
}
```

Output example:

```yaml YAML
quantity: 5
```

```toml TOML
quantity = 5
```

```json JSON
{
  "quantity": 5
}
```

#### Price Field

This example demonstrates a Number field configured to store floating-point values, suitable for representing prices. It includes a dollar sign before the input field and sets a default value.

```yaml YAML
- name: price
  label: Price
  widget: number
  value_type: float
  before_input: $
  default: 9.99
```

```toml TOML
[[fields]]
name = "price"
label = "Price"
widget = "number"
value_type = "float"
before_input = "$"
default = 9.99
```

```json JSON
{
  "name": "price",
  "label": "Price",
  "widget": "number",
  "value_type": "float",
  "before_input": "$",
  "default": 9.99
}
```

```js JavaScript
{
  name: 'price',
  label: 'Price',
  widget: 'number',
  value_type: 'float',
  before_input: '$',
  default: 9.99,
}
```

Output example:

```yaml YAML
price: 19.99
```

```toml TOML
price = 19.99
```

```json JSON
{
  "price": 19.99
}
```

#### Sequential Number

This example numbers invoices automatically, starting from `1000`, and names each invoice file after its number, e.g. `content/invoices/1000.md`:

```yaml YAML
collections:
  - name: invoices
    label: Invoices
    folder: content/invoices
    create: true
    slug: '{{number}}'
    identifier_field: customer
    fields:
      - name: number
        label: Invoice Number
        widget: number
        auto_increment: true
        min: 1000
      - name: customer
        label: Customer
```

```toml TOML
[[collections]]
name = "invoices"
label = "Invoices"
folder = "content/invoices"
create = true
slug = "{{number}}"
identifier_field = "customer"

[[collections.fields]]
name = "number"
label = "Invoice Number"
widget = "number"
auto_increment = true
min = 1000

[[collections.fields]]
name = "customer"
label = "Customer"
```

```json JSON
{
  "collections": [
    {
      "name": "invoices",
      "label": "Invoices",
      "folder": "content/invoices",
      "create": true,
      "slug": "{{number}}",
      "identifier_field": "customer",
      "fields": [
        {
          "name": "number",
          "label": "Invoice Number",
          "widget": "number",
          "auto_increment": true,
          "min": 1000
        },
        {
          "name": "customer",
          "label": "Customer"
        }
      ]
    }
  ]
}
```

```js JavaScript
collections: [
  {
    name: 'invoices',
    label: 'Invoices',
    folder: 'content/invoices',
    create: true,
    slug: '{{number}}',
    identifier_field: 'customer',
    fields: [
      {
        name: 'number',
        label: 'Invoice Number',
        widget: 'number',
        auto_increment: true,
        min: 1000,
      },
      {
        name: 'customer',
        label: 'Customer',
      },
    ],
  },
],
```

Output example of the first invoice:

```yaml YAML
number: 1000
customer: Acme
```

```toml TOML
number = 1000
customer = "Acme"
```

```json JSON
{
  "number": 1000,
  "customer": "Acme"
}
```

Source: https://sveltiacms.app/docs/fields/number

---

## Boolean Field

The Boolean field type allows users to select a true/false value using a toggle switch interface.

### User Interface

#### Editor

A toggle switch. It can be turned on or off by clicking or tapping it, like a checkbox.

Additional text can be displayed before or after the switch using the `before_input` and `after_input` options.

#### Preview

The preview shows the boolean value as `true` or `false`.

### Data Type

A boolean. If the `required` option is set to `false` and the field is left empty, the value will be `false`.

An existing entry may store the value as a string or a number instead, as files written for a YAML 1.1 parser like Jekyll’s often do. Sveltia CMS reads such a value the way that parser does, ignoring case:

- `yes`, `on`, `y` and `1`, as well as `true`, are read as `true`.
- `no`, `off`, `n` and `0`, as well as `false`, are read as `false`.

The value is then saved as a real boolean. Any other value is replaced with the [default value](#default).

### Data Validation

No special validation is performed for Boolean fields as the value will always be either `true` or `false`.

### Options

In addition to the [common field options](https://sveltiacms.app/docs/field-options), the Boolean field supports the following options:

#### Required Options

##### `widget`

- **Type**: `string`
- **Default**: `string`

Must be set to `boolean`.

#### Optional Options

##### `default`

- **Type**: `boolean`
- **Default**: `false`

The default value for the field. It’s used when creating a new entry, and when opening an existing entry that doesn’t have the field, such as one written before the field was added to the configuration.

##### `before_input`

- **Type**: `string`
- **Default**: `""`

Text to display before the toggle switch. It’s placed at the `false` position.

##### `after_input`

- **Type**: `string`
- **Default**: `""`

Text to display after the toggle switch. It’s placed at the `true` position.

### Examples

#### Basic Boolean Field

Configuration example:

```yaml YAML
- name: draft
  label: Draft
  widget: boolean
  default: true
```

```toml TOML
[[fields]]
name = "draft"
label = "Draft"
widget = "boolean"
default = true
```

```json JSON
{
  "name": "draft",
  "label": "Draft",
  "widget": "boolean",
  "default": true
}
```

```js JavaScript
{
  name: "draft",
  label: "Draft",
  widget: "boolean",
  default: true,
}
```

Output example:

```yaml YAML
draft: true
```

```toml TOML
draft = true
```

```json JSON
{
  "draft": true
}
```

Source: https://sveltiacms.app/docs/fields/boolean

---

## Select Field

The Select field type allows users to choose one or more options from a predefined list within the CMS entry form.

**Alternative for dynamic or boolean selects**

The options in a Select field are meant to be a static list of a small number of choices defined in the configuration file. If you need dynamic options based on other collections, consider using the [Relation](https://sveltiacms.app/docs/fields/relation) field type instead. See also our [how-to guide](https://sveltiacms.app/docs/how-tos#using-entry-tags-for-categorization) on using entry tags for categorization.

For a simple true/false choice, consider using the [Boolean](https://sveltiacms.app/docs/fields/boolean) field type. A Select field with `true` and `false` option values is useful when the choice needs custom labels or a third state, such as `null`. See the [example](#boolean-and-null-values) below.

### User Interface

#### Editor

Radio buttons (single select) or checkboxes (multi select) for choosing options. If there are many entries, a dropdown with search functionality will be used instead. Use the `dropdown_threshold` option to customize when to switch to the dropdown UI.

For multi-select options with many entries, a tag input UI will be used instead of checkboxes to save space. Items can be reordered by dragging and dropping or using the right/left arrow keys. Items can also be removed by clicking the ✕ icon on each item.

#### Preview

A string or a list of strings representing the selected option(s).

### Data Type

It depends on the `options`. Usually a string or an array of strings, depending on whether the `multiple` option is set to `true` or `false`, but can also be a number, boolean or `null`, or an array of them, if the options are defined as such.

If the `required` option is set to `false` and no option is selected, the value will be an empty array for multi select. For single select, it will be an empty string if the options are strings, or `null` if they are numbers or booleans.

### Data Validation

- If the `required` option is set to `true`, at least one option must be selected. An option with the value `null` or an empty string counts as a selection.
- If the `multiple` option is enabled, the number of selected options must be between the `min` and `max` limits, if specified.
- If the [`pattern`](https://sveltiacms.app/docs/field-options#pattern) option is provided, the selected option value must match the regular expression. Numbers are tested as strings, and the pattern is not tested while nothing is selected.
  - For multi select, the selected values joined with commas, e.g. `foo,bar,baz`, must match instead. As with Decap CMS, the pattern is tested against the whole selection, not against each value. To accept lowercase values only, use `^[a-z]+(,[a-z]+)*$` rather than `^[a-z]+$`.

### Options

In addition to the [common field options](https://sveltiacms.app/docs/field-options), the Select field supports the following options:

#### Required Options

##### `widget`

- **Type**: `string`
- **Default**: `string`

Must be set to `select`.

##### `options`

- **Type**: `array`

An array of options for the select field. Each option can be defined as a string, number, boolean or `null`, or as an object with `label` and `value` properties. These options will be presented to the user in the UI. An empty list or a list with duplicate values is reported as a config validation error on the login screen.

TOML doesn’t support `null`, so an option with the value `null` can’t be defined in a TOML configuration file. In a TOML data file, a field with the value `null` is omitted.

The following are valid examples of the `options` configuration:

```yaml YAML
options:
  - London
  - Paris
  - New York
```

```toml TOML
options = ["London", "Paris", "New York"]
```

```json JSON
{
  "options": ["London", "Paris", "New York"]
}
```

```js JavaScript
options: ['London', 'Paris', 'New York'],
```

```yaml YAML
options: [1, 2, 3]
```

```toml TOML
options = [1, 2, 3]
```

```json JSON
{
  "options": [1, 2, 3]
}
```

```js JavaScript
options: [1, 2, 3],
```

```yaml YAML
options:
  - { label: Toronto, value: YYZ }
  - { label: Vancouver, value: YVR }
  - { label: Montreal, value: YUL }
```

```toml TOML
[[options]]
label = "Toronto"
value = "YYZ"
[[options]]
label = "Vancouver"
value = "YVR"
[[options]]
label = "Montreal"
value = "YUL"
```

```json JSON
{
  "options": [
    { "label": "Toronto", "value": "YYZ" },
    { "label": "Vancouver", "value": "YVR" },
    { "label": "Montreal", "value": "YUL" }
  ]
}
```

```js JavaScript
options: [
  { label: 'Toronto', value: 'YYZ' },
  { label: 'Vancouver', value: 'YVR' },
  { label: 'Montreal', value: 'YUL' },
],
```

```yaml YAML
options:
  - { label: Red, value: 1 }
  - { label: Green, value: 2 }
  - { label: Blue, value: 3 }
```

```toml TOML
[[options]]
label = "Red"
value = 1
[[options]]
label = "Green"
value = 2
[[options]]
label = "Blue"
value = 3
```

```json JSON
{
  "options": [
    { "label": "Red", "value": 1 },
    { "label": "Green", "value": 2 },
    { "label": "Blue", "value": 3 }
  ]
}
```

```js JavaScript
options: [
  { label: 'Red', value: 1 },
  { label: 'Green', value: 2 },
  { label: 'Blue', value: 3 },
],
```

#### Optional Options

##### `default`

- **Type**: `string`, `number`, `boolean`, `null`, an object with `label` and `value` properties, or an array of them
- **Default**: an empty string, `null` or `[]`

The default value for the field. Should be a string, number, boolean or `null` for single select, or an array of them for multi select, depending on the `multiple` option. An option can also be copied as is from the `options` list, as an object with `label` and `value` properties. In that case, only its `value` is saved.

The following are reported as a config validation error on the login screen:

- a value that isn’t one of the `options`
- an array with `multiple` off
- a single value with `multiple` on

##### `dropdown_threshold`

- **Type**: `integer`
- **Default**: `5`

The number of options at which to switch from radio buttons/checkboxes to a dropdown UI. If the number of options exceeds this threshold, a dropdown with search functionality will be used.

##### `multiple`

- **Type**: `boolean`
- **Default**: `false`

Whether to allow selecting multiple options.

##### `min`

- **Type**: `integer`
- **Default**: `0`

The minimum number of options required. This enables validation to ensure that users select at least this many options. Ignored if `multiple` is set to `false`.

##### `max`

- **Type**: `integer`
- **Default**: `Infinity`

The maximum number of options allowed. This enables validation to prevent users from selecting more than this many options. Ignored if `multiple` is set to `false`.

### Examples

#### Single Select

The following example shows a basic single select field for choosing a country.

```yaml YAML
- name: country
  label: Country
  widget: select
  options:
    - USA
    - Canada
    - Mexico
```

```toml TOML
[[fields]]
name = "country"
label = "Country"
widget = "select"
options = ["USA", "Canada", "Mexico"]
```

```json JSON
{
  "fields": [
    {
      "name": "country",
      "label": "Country",
      "widget": "select",
      "options": ["USA", "Canada", "Mexico"]
    }
  ]
}
```

```js JavaScript
{
  fields: [
    {
      name: 'country',
      label: 'Country',
      widget: 'select',
      options: ['USA', 'Canada', 'Mexico'],
    },
  ],
}
```

Output example when “Canada” is selected:

```yaml YAML
country: Canada
```

```toml TOML
country = "Canada"
```

```json JSON
{
  "country": "Canada"
}
```

#### Custom Labels and Values

The `options` can be defined with custom labels and values. The following example shows a select field for choosing a color with specific hex values.

```yaml YAML
- name: color
  label: Color
  widget: select
  options:
    - { label: Red, value: '#FF0000' }
    - { label: Green, value: '#00FF00' }
    - { label: Blue, value: '#0000FF' }
```

```toml TOML
[[fields]]
name = "color"
label = "Color"
widget = "select"
[[options]]
label = "Red"
value = "#FF0000"
[[options]]
label = "Green"
value = "#00FF00"
[[options]]
label = "Blue"
value = "#0000FF"
```

```json JSON
{
  "fields": [
    {
      "name": "color",
      "label": "Color",
      "widget": "select",
      "options": [
        { "label": "Red", "value": "#FF0000" },
        { "label": "Green", "value": "#00FF00" },
        { "label": "Blue", "value": "#0000FF" }
      ]
    }
  ]
}
```

```js JavaScript
{
  fields: [
    {
      name: 'color',
      label: 'Color',
      widget: 'select',
      options: [
        { label: 'Red', value: '#FF0000' },
        { label: 'Green', value: '#00FF00' },
        { label: 'Blue', value: '#0000FF' },
      ],
    },
  ],
}
```

Output example when “Green” is selected:

```yaml YAML
color: '#00FF00'
```

```toml TOML
color = "#00FF00"
```

```json JSON
{
  "color": "#00FF00"
}
```

#### Boolean and Null Values

Option values can be booleans or `null`, which is useful when a choice needs custom labels or a third state. The following example shows a required field with “Yes”, “No” and “Not relevant” options, stored as `true`, `false` and `null`. Since `null` is one of the options, it counts as a selection and passes the `required` validation.

TOML doesn’t support `null`, so this example is only available in YAML, JSON and JavaScript.

```yaml YAML
- name: accessible
  label: Wheelchair Accessible
  widget: select
  options:
    - { label: 'Yes', value: true }
    - { label: 'No', value: false }
    - { label: Not relevant, value: null }
  default: null
```

```json JSON
{
  "fields": [
    {
      "name": "accessible",
      "label": "Wheelchair Accessible",
      "widget": "select",
      "options": [
        { "label": "Yes", "value": true },
        { "label": "No", "value": false },
        { "label": "Not relevant", "value": null }
      ],
      "default": null
    }
  ]
}
```

```js JavaScript
{
  fields: [
    {
      name: 'accessible',
      label: 'Wheelchair Accessible',
      widget: 'select',
      options: [
        { label: 'Yes', value: true },
        { label: 'No', value: false },
        { label: 'Not relevant', value: null },
      ],
      default: null,
    },
  ],
}
```

Output example when “No” is selected:

```yaml YAML
accessible: false
```

```toml TOML
accessible = false
```

```json JSON
{
  "accessible": false
}
```

**Quote `Yes` and `No` in YAML**

In YAML 1.1, unquoted `yes` and `no` can be read as booleans by some parsers, so it’s safer to quote them when they are used as labels, as shown above.

#### Multi Select with Limits

The following example shows a multi select field for choosing fruits, with a minimum of 1 and a maximum of 3 selections.

```yaml YAML
- name: fruits
  label: Fruits
  widget: select
  options:
    - Apple
    - Banana
    - Cherry
    - Date
  multiple: true
  min: 1
  max: 3
```

```toml TOML
[[fields]]
name = "fruits"
label = "Fruits"
widget = "select"
options = ["Apple", "Banana", "Cherry", "Date"]
multiple = true
min = 1
max = 3
```

```json JSON
{
  "fields": [
    {
      "name": "fruits",
      "label": "Fruits",
      "widget": "select",
      "options": ["Apple", "Banana", "Cherry", "Date"],
      "multiple": true,
      "min": 1,
      "max": 3
    }
  ]
}
```

```js JavaScript
{
  fields: [
    {
      name: 'fruits',
      label: 'Fruits',
      widget: 'select',
      options: ['Apple', 'Banana', 'Cherry', 'Date'],
      multiple: true,
      min: 1,
      max: 3,
    },
  ],
}
```

Output example when “Apple” and “Cherry” are selected:

```yaml YAML
fruits:
  - Apple
  - Cherry
```

```toml TOML
fruits = ["Apple", "Cherry"]
```

```json JSON
{
  "fruits": ["Apple", "Cherry"]
}
```

Source: https://sveltiacms.app/docs/fields/select

---

## Color Field

The Color field type allows users to select and input colors using a color picker interface.

### User Interface

#### Editor

The browser’s native color picker.

If the `enableAlpha` option is set to `true`, a slider for selecting the alpha (transparency) channel will also be displayed.

If the `allowInput` option is set to `true`, users can manually enter color values as text.

**Future Plans**

We plan to enhance the UI with a custom color picker in the future.

#### Preview

A small color swatch showing the selected color, along with its RGB(A) hex value and `rgb()` function notation.

### Data Type

A string representing the color in RGB format, e.g. `#RRGGBB`. The value is stored in uppercase letters.

If the `enableAlpha` option is set to `true`, the color will be stored in RGBA format, e.g. `#RRGGBBAA`.

If the `required` option is set to `false` and the field is left empty, the value will be an empty string.

### Data Validation

- If the `required` option is set to `true`, the color value must not be an empty string.
- The color value must be a valid hex color code, either in RGB (`#RRGGBB`) or RGBA (`#RRGGBBAA`) format, depending on the `enableAlpha` option.
- If the `pattern` option is provided, the color value must match the specified regular expression pattern.

### Options

In addition to the [common field options](https://sveltiacms.app/docs/field-options), the Color field supports the following options:

#### Required Options

##### `widget`

- **Type**: `string`
- **Default**: `string`

Must be set to `color`.

#### Optional Options

**Tip**

Unlike most other config options, `enableAlpha` and `allowInput` are camelCased.

##### `default`

- **Type**: `string`
- **Default**: `""` (empty string)

The default color value for the field, e.g. `#FF0000` for red. If `enableAlpha` is `true`, the default value should include the alpha channel, e.g. `#FF0000FF` for opaque red.

##### `enableAlpha`

- **Type**: `boolean`
- **Default**: `false`

If set to `true`, the color picker will allow selection of the alpha (transparency) channel, and the color value will be stored in RGBA format.

##### `allowInput`

- **Type**: `boolean`
- **Default**: `false`

If set to `true`, users can manually enter color values as text in addition to using the color picker.

### Examples

#### Basic Color Field

This example shows a simple Color field configuration.

```yaml YAML
- name: background_color
  label: Background Color
  widget: color
```

```toml TOML
[[fields]]
name = "background_color"
label = "Background Color"
widget = "color"
```

```json JSON
{
  "name": "background_color",
  "label": "Background Color",
  "widget": "color"
}
```

```js JavaScript
{
  name: "background_color",
  label: "Background Color",
  widget: "color",
}
```

Output example:

```yaml YAML
background_color: '#FFFFFF'
```

```toml TOML
background_color = "#FFFFFF"
```

```json JSON
{
  "background_color": "#FFFFFF"
}
```

#### Color Field with Alpha and Input Allowed

This example shows a Color field configuration with alpha channel enabled, manual input allowed and a default value set.

```yaml YAML
- name: overlay_color
  label: Overlay Color
  widget: color
  enableAlpha: true
  allowInput: true
  default: '#00000080'
```

```toml TOML
[[fields]]
name = "overlay_color"
label = "Overlay Color"
widget = "color"
enableAlpha = true
allowInput = true
default = "#00000080"
```

```json JSON
{
  "name": "overlay_color",
  "label": "Overlay Color",
  "widget": "color",
  "enableAlpha": true,
  "allowInput": true,
  "default": "#00000080"
}
```

```js JavaScript
{
  name: "overlay_color",
  label: "Overlay Color",
  widget: "color",
  enableAlpha: true,
  allowInput: true,
  default: "#00000080",
}
```

Output example:

```yaml YAML
overlay_color: '#00000080'
```

```toml TOML
overlay_color = "#00000080"
```

```json JSON
{
  "overlay_color": "#00000080"
}
```

Source: https://sveltiacms.app/docs/fields/color

---

## Hidden Field

The Hidden field type is used to store values that should not be visible or editable by users in the entry form. It is typically used for metadata or system-generated values.

### User Interface

None. A hidden field does not render any UI components in the entry form.

### Data Type

Any value assigned programmatically or via default settings.

### Data Validation

No specific data validation is applied to the Hidden field, as its value is not user-editable.

### Options

In addition to the [common field options](https://sveltiacms.app/docs/field-options), the Hidden field supports the following options:

#### Required Options

##### `widget`

- **Type**: `string`
- **Default**: `string`

Must be set to `hidden`.

##### `default`

- **Type**: `any`
- **Default**: `""`

The default value for the hidden field. It’s used when creating a new entry, and when opening an existing entry that doesn’t have the field, such as one written before the field was added to the configuration. It isn’t updated when the entry is saved later, so the date and author tags give the creation date and creator. To store the last-modified date or last editor instead, see [Creation or Last Save](https://sveltiacms.app/docs/fields/compute#creation-or-last-save).

Any data type is accepted (string, number, boolean, object, array, etc.) as long as it can be serialized to the collection’s data format (YAML, JSON, TOML, etc.).

TOML does not support `null` values, so avoid using `null` as the default value when the collection’s data format is set to TOML.

A string `default` value supports the following template tags, which are filled in when a new entry draft is created:

- `{{locale}}`: The current locale code when [i18n support](https://sveltiacms.app/docs/i18n) is enabled, e.g. `en` or `fr`. The tag requires i18n support for the collection or file; otherwise, a configuration error is reported, since there is no locale to fill it with.
- `{{datetime}}`: The current date/time in [ISO 8601 format](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date#date_time_string_format).
- `{{uuid}}`, `{{uuid_short}}` and `{{uuid_shorter}}`: A random UUID or its shorter version, just like the [slug template tags](https://sveltiacms.app/docs/collections/entries/slugs#slug-template-tags).
- `{{author-email}}`, `{{author-login}}` and `{{author-name}}`: The signed-in user’s email, login name and display name, respectively, just like [commit message tags](https://sveltiacms.app/docs/backends/commit-messages). These tags don’t work with the [local development workflow](https://sveltiacms.app/docs/workflows/local) because the user is not authenticated via a Git backend.

The default value is also applied again in the following cases:

- When an entry is duplicated, or a [List](https://sveltiacms.app/docs/fields/list) item holding the field is duplicated or pasted, the field gets its default value again, with any tags filled in anew, so the copy doesn’t share a UUID or a date with its original. If a [default value provider](https://sveltiacms.app/docs/api/default-values#when-providers-run) gives the field a value, a duplicated entry gets that instead. A field without the `default` option keeps its value in the copy, as there is no default to go back to. If each value has to be unique, use a [UUID field](https://sveltiacms.app/docs/fields/uuid) or a default with a `{{uuid}}` tag instead.
- When a locale is enabled for an existing entry, a translatable field (`i18n: true`) whose default contains a tag gets the tags filled in for the new locale, e.g. `{{locale}}` becomes the new locale code. If the default has no tag, the value is copied from the default locale like any other field’s.

[String transformations](https://sveltiacms.app/docs/string-transformations) can be applied in this option. Any other tag, such as `{{title}}`, `{{slug}}`, `{{year}}` or `{{fields.title}}`, is replaced with an empty string and reported as a configuration warning. For part of the date, such as the year, use `{{datetime | date('YYYY')}}`. To use the value of another field, use a [Compute field](https://sveltiacms.app/docs/fields/compute). The slug isn’t known until the entry is saved, so to store a path containing it, use the [`permalink_field` option](https://sveltiacms.app/docs/collections/entries/permalinks#permalinks). To keep a template tag for your static site generator, [escape it](https://sveltiacms.app/docs/string-transformations#escaping-template-tags) with a backslash. See the [example below](#passing-a-template-to-a-static-site-generator).

If the tags aren’t enough, e.g. to get a value from an API, register a [default value provider](https://sveltiacms.app/docs/api/default-values).

### Editorial Workflow

As editors can’t see the field, a change to its value is [listed before the entry is approved](https://sveltiacms.app/docs/workflows/editorial/publishing#confirming-an-approval) with the [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial).

A value that’s added, e.g. in a new entry, isn’t listed if it’s what the CMS writes:

- the `default` value
- a date or UUID from a template tag without a [transformation](https://sveltiacms.app/docs/string-transformations)
- the name, username or email address of the person who opened the pull request, from an author tag

Any other value is listed, such as one set from a URL or by an [event hook](https://sveltiacms.app/docs/api/events). If your collection uses these, editors see the list each time they mark a new entry as Ready.

The value of an author tag is also listed if the Git service doesn’t share that information, or if an app opened the pull request on the person’s behalf, as [Sveltia CMS Additions](https://sveltiacms.app/docs/additions) may do.

### Examples

#### Embedding UUID in a Hidden Field

This example shows how to create a hidden field that automatically generates and stores a UUID for each entry. This can be useful for uniquely identifying entries.

```yaml YAML
- name: unique_id
  label: Unique ID
  widget: hidden
  default: '{{uuid}}'
```

```toml TOML
[[fields]]
name = "unique_id"
label = "Unique ID"
widget = "hidden"
default = "{{uuid}}"
```

```json JSON
{
  "name": "unique_id",
  "label": "Unique ID",
  "widget": "hidden",
  "default": "{{uuid}}"
}
```

```js JavaScript
{
  name: 'unique_id',
  label: 'Unique ID',
  widget: 'hidden',
  default: '{{uuid}}',
}
```

#### Embedding the Author’s Name in a Hidden Field

This example shows how to create a hidden field that automatically captures the name of the user creating the entry.

```yaml YAML
- name: author_name
  label: Author Name
  widget: hidden
  default: '{{author-name}}'
```

```toml TOML
[[fields]]
name = "author_name"
label = "Author Name"
widget = "hidden"
default = "{{author-name}}"
```

```json JSON
{
  "name": "author_name",
  "label": "Author Name",
  "widget": "hidden",
  "default": "{{author-name}}"
}
```

```js JavaScript
{
  name: 'author_name',
  label: 'Author Name',
  widget: 'hidden',
  default: '{{author-name}}',
}
```

#### Passing a Template to a Static Site Generator

This example shows how to store an [Eleventy permalink](https://www.11ty.dev/docs/permalinks/) template that Eleventy fills in at build time. The backslash before the curly braces keeps Sveltia CMS from processing the template tag, and is removed from the saved value, which is `portfolio/{{ title | slugify }}/index.html`.

```yaml YAML
- name: permalink
  label: Permalink
  widget: hidden
  default: 'portfolio/\{{ title | slugify }}/index.html'
```

```toml TOML
[[fields]]
name = "permalink"
label = "Permalink"
widget = "hidden"
default = "portfolio/\\{{ title | slugify }}/index.html"
```

```json JSON
{
  "name": "permalink",
  "label": "Permalink",
  "widget": "hidden",
  "default": "portfolio/\\{{ title | slugify }}/index.html"
}
```

```js JavaScript
{
  name: 'permalink',
  label: 'Permalink',
  widget: 'hidden',
  default: 'portfolio/\\{{ title | slugify }}/index.html',
}
```

**Tip**

If you want the path to use the slug generated by the CMS, you can use the [`permalink_field` collection option](https://sveltiacms.app/docs/collections/entries/permalinks#permalinks) instead of a Hidden field. It fills the `permalink` property from the `preview_path` option each time an entry is saved, so the site is built at the same path the CMS links to. Remove the `permalink` field from the `fields` option in that case, because the CMS leaves the property alone when a field of the same name is defined.

Source: https://sveltiacms.app/docs/fields/hidden
