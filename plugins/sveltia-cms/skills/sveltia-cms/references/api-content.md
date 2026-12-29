# JavaScript API: Validators, Default Values, Summaries, Formats and Transformations

Customizing how content is validated, pre-filled, listed and stored: custom validators, default value providers, custom entry summaries, custom file formats and custom string transformations. For accessing and initializing the `CMS` object, see `api.md`.

Generated from the Sveltia CMS documentation. Do not edit by hand.

## Custom Validators

Built-in [validation rules](https://sveltiacms.app/docs/field-validation) check one field at a time. With a custom validator, you can write your own rules in JavaScript and apply them to an entry:

- add a rule to a built-in field without replacing its input
- compare fields with each other, e.g. an end date with a start date
- check the whole entry against a schema, such as a [Zod](https://zod.dev/) one
- look something up in an external service

If a rule belongs to an input control rather than to a particular collection, use the [`isValid` method](https://sveltiacms.app/docs/api/field-types#custom-validation) of a [custom field type](https://sveltiacms.app/docs/api/field-types) instead. The rule then applies wherever the field type is used.

To set the initial values of a new entry rather than check them, use a [default value provider](https://sveltiacms.app/docs/api/default-values).

### Overview

To register a validator, use the `registerValidator` method on the [`CMS` object](https://sveltiacms.app/docs/api#accessing-the-cms-object):

```js
CMS.registerValidator({ collection, file, validate });
```

You can register multiple validators. All those that match the entry run, and their error messages are shown in the order the validators were registered.

#### Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `collection` | string | — | The name of the collection to validate, or `_singletons` for [singletons](https://sveltiacms.app/docs/collections/singletons). If omitted, the validator applies to all collections. |
| `file` | string | — | The name of a file in a [file collection](https://sveltiacms.app/docs/collections/files), or of a singleton. It requires `collection`. |
| `validate` | function | Required | A function that validates the content. See [Validate Function](#validate-function) below. |

### Validate Function

The `validate` function receives an object and returns the result, or a Promise that resolves to it:

```js
const validate = ({ data, locale, defaultLocale, i18n, slug, isNew, collection, file, signal }) => {
  // Return the errors, if any
};
```

| Property | Type | Description |
| --- | --- | --- |
| `data` | object | The content of the locale being validated, as a plain object with nested objects and arrays. Fields hidden by a [condition](https://sveltiacms.app/docs/conditional-fields) are not included. |
| `locale` | string | The locale code of the content being validated, or `_default` if [internationalization](https://sveltiacms.app/docs/i18n) isn’t enabled. |
| `defaultLocale` | string | The code of the default locale, or `_default` if internationalization isn’t enabled. |
| `i18n` | object | The content of the other enabled locales, as `{ [locale]: { data } }`. |
| `slug` | string | The slug of the saved entry, or an empty string for a new one. |
| `isNew` | boolean | Whether the entry is new. |
| `collection` | string | The collection name, or `_singletons` for a singleton. |
| `file` | string | The file or singleton name. It’s `undefined` for an entry collection. |
| `signal` | [AbortSignal](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal) | Aborted when the result is no longer needed, because validation has been restarted. |

The objects are copies, so changing them doesn’t change the entry.

**Empty values**

An optional field can be missing from `data`, or be empty, e.g. `undefined`, `null` or an empty string. Check that a value exists before you test it.

An image or file that has just been added, but not saved yet, appears in `data` as a temporary [blob URL](https://developer.mozilla.org/en-US/docs/Web/API/URL/createObjectURL_static) rather than its final path.

The values inside [rich text editor components](https://sveltiacms.app/docs/api/editor-components) are not provided separately. They’re only available as part of the text of the field, such as `data.body`.

#### Return Values

| Value | Result |
| --- | --- |
| `undefined`, `null`, `true` or `{}` | The content is valid. |
| An object | Field errors. Each key is a [key path](#key-paths), and each value is an error message or an array of messages. Empty strings and arrays are ignored. |
| A string | An error about the whole entry. |
| `false` | An error about the whole entry, with a generic “invalid value” message. |

An error about the whole entry isn’t attached to any field. It’s shown in the notification when a save fails, and at the top of the [Validation Panel](https://sveltiacms.app/docs/ui/content-editor/sidebar#validation-panel). You can also return one along with field errors by using an empty string as the key:

```js
return {
  '': 'Add either a photo or a video',
  title: 'The title is too generic',
};
```

#### Key Paths

A key path is the name of a field. For a nested field, join the names and list item positions with dots, starting at `0`:

| Key path | Field |
| --- | --- |
| `title` | The `title` field |
| `address.city` | The `city` subfield of the `address` Object field |
| `speakers.0.name` | The `name` subfield of the first item of the `speakers` List field |

A few kinds of values can’t show an error of their own, so the error is shown on the field that contains them:

- an item of a List field without subfields, or of a field with multiple values, e.g. `tags.0` is shown on `tags`
- a pair of a [KeyValue](https://sveltiacms.app/docs/fields/keyvalue) field
- the code or language of a [Code](https://sveltiacms.app/docs/fields/code) field

An error for a field that the CMS [doesn’t validate](https://sveltiacms.app/docs/field-validation#when-fields-are-validated), such as one hidden by a condition or one that can’t be edited in the locale, is ignored. An error for a [Hidden](https://sveltiacms.app/docs/fields/hidden) field is shown as an error about the whole entry, prefixed with the key path, because the field isn’t displayed. The same happens if a key path doesn’t match any field, and a warning is logged to the browser console.

### When Validators Run

Validators run along with the [built-in rules](https://sveltiacms.app/docs/field-validation#when-fields-are-validated), so all the errors are shown at once. They run:

- when an entry is saved
- when the user clicks the Validate button in the [Validation Panel](https://sveltiacms.app/docs/ui/content-editor/sidebar#validation-panel)
- before an [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial) entry is sent for review, marked as ready, scheduled or published
- shortly after each edit, once the entry has been validated

With Editorial Workflow, validators are skipped when an entry in the drafting stage is saved, because a draft can be [incomplete](https://sveltiacms.app/docs/workflows/editorial/publishing#required-fields). To run them on every draft save too, set the `allow_incomplete_drafts` option to `false`.

**Changes made without the editor**

Validators don’t run when entries are changed by [bulk editing](https://sveltiacms.app/docs/collections/entries/reordering#bulk-editing-entries), [re-saving](https://sveltiacms.app/docs/data-output/re-saving) or [automatic reference updates](https://sveltiacms.app/docs/fields/relation#cascading-updates).

#### Locales

With [internationalization](https://sveltiacms.app/docs/i18n) enabled, `validate` is called once for each enabled locale. The errors it returns apply to the locale given in `locale`. Use `i18n` to compare the content with other locales.

### Async Validators

`validate` can be an async function, and saving waits for it to finish. There’s no time limit, so add one of your own if a service may be slow to respond, for example with [`AbortSignal.any()`](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal/any_static) and [`AbortSignal.timeout()`](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal/timeout_static). If the user edits the entry in the meantime, the validators run again with the new content before it’s saved.

While the user is editing, a validator can be started again before the previous run has finished. The result of the previous run is then discarded. Pass `signal` to `fetch()` to cancel its requests as well.

### Errors

If `validate` throws an error or returns a rejected Promise, the entry is considered invalid. The error message is shown as an error about the whole entry, and the error is logged to the browser console.

This means a failed network request blocks saving. If users should be able to save anyway, catch the error in your validator.

### Examples

#### Date Range

The following example makes sure an event doesn’t end before it starts. The error is shown on the end date field:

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

The values of a [DateTime](https://sveltiacms.app/docs/fields/datetime) field are strings in the format they’re saved in. If you use a custom [`format`](https://sveltiacms.app/docs/fields/datetime#format) that `new Date()` can’t read, parse the strings accordingly.

#### Zod Schema

A schema library can check the whole entry. With [Zod](https://zod.dev/), join the `path` of each issue to get the key path, and collect the messages, as one field can have several:

```js
import CMS from '@sveltia/cms';
import { z } from 'zod';

// Treat an empty value as missing
const optional = (schema) =>
  z.preprocess((value) => (value === '' || value === null ? undefined : value), schema.optional());

const eventSchema = z.object({
  code: optional(
    z
      .string()
      .regex(/^[A-Z]*$/, 'Use capital letters only')
      .length(6, 'Use 6 characters'),
  ),
  website: optional(z.url('Enter a valid URL')),
  speakers: z
    .array(z.object({ profile: optional(z.url('Enter a valid URL')) }))
    .nullish(),
});

CMS.registerValidator({
  collection: 'events',
  validate: ({ data }) => {
    const { error } = eventSchema.safeParse(data);
    const errors = {};

    error?.issues.forEach(({ path, message }) => {
      (errors[path.join('.')] ??= []).push(message);
    });

    return errors;
  },
});
```

An issue with an empty `path` becomes an error about the whole entry.

#### API Check

The following example asks an API whether a product code is already taken. It passes `signal` to `fetch()`, and lets users save the entry if the API can’t be reached:

```js
CMS.registerValidator({
  collection: 'products',
  validate: async ({ data: { sku }, slug, signal }) => {
    if (!sku) {
      return undefined;
    }

    const params = new URLSearchParams({ sku, entry: slug });

    try {
      const response = await fetch(`https://api.example.com/skus?${params}`, { signal });

      if (!response.ok) {
        throw new Error(`HTTP ${response.status}`);
      }

      const { taken } = await response.json();

      return taken ? { sku: 'This SKU is already in use' } : undefined;
    } catch (error) {
      console.warn('Could not check the SKU', error);

      return undefined;
    }
  },
});
```

To only check that a value is unique within a collection, you don’t need a validator. Use the [`unique`](https://sveltiacms.app/docs/field-validation#unique-values) field option.

Source: https://sveltiacms.app/docs/api/validators

---

## Default Value Providers

With a default value provider, you can set the initial values of a new entry in JavaScript. It’s for values that can’t be written in the configuration, because they:

- are calculated, e.g. a date two weeks from now
- depend on the signed-in user
- come from an external service
- depend on existing entries

The [`default` field option](https://sveltiacms.app/docs/field-options#default) only takes a fixed value, not a function.

### When You Don’t Need One

Use a built-in feature if it covers your case:

| Value | Feature |
| --- | --- |
| A fixed value | The [`default` field option](https://sveltiacms.app/docs/field-options#default) |
| The current date and time | The [`{{now}}`](https://sveltiacms.app/docs/fields/datetime#default) tag in the `default` option of a DateTime field |
| The current date and time, the signed-in user or a random ID, without showing a field | [Template tags](https://sveltiacms.app/docs/fields/hidden#default) in the `default` option of a Hidden field |
| A unique ID | The [UUID](https://sveltiacms.app/docs/fields/uuid) field |
| A sequential number | The [`auto_increment`](https://sveltiacms.app/docs/fields/number#auto-increment) option of a Number field |
| The initial values of a rich text editor component | The component’s [`onInsert`](https://sveltiacms.app/docs/api/editor-components#optional-properties) function |

### Overview

To register a provider, use the `registerDefaultValueProvider` method on the [`CMS` object](https://sveltiacms.app/docs/api#accessing-the-cms-object):

```js
CMS.registerDefaultValueProvider({ collection, file, getValues });
```

You can register multiple providers. All those that match the entry run. If two of them give a value for the same field, the one registered later wins.

#### Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `collection` | string | — | The name of the collection, or `_singletons` for [singletons](https://sveltiacms.app/docs/collections/singletons). If omitted, the provider applies to all collections. |
| `file` | string | — | The name of a file in a [file collection](https://sveltiacms.app/docs/collections/files), or of a singleton. It requires `collection`. |
| `getValues` | function | Required | A function that returns the values. See [Get Values Function](#get-values-function) below. |

### Get Values Function

The `getValues` function receives an object and returns the values, or a Promise that resolves to them:

```js
const getValues = ({ locale, defaultLocale, collection, file, user, getEntries, signal }) => {
  // Return the values, if any
};
```

| Property | Type | Description |
| --- | --- | --- |
| `locale` | string | The locale code of the content being filled in, or `_default` if [internationalization](https://sveltiacms.app/docs/i18n) isn’t enabled. |
| `defaultLocale` | string | The code of the default locale, or `_default` if internationalization isn’t enabled. |
| `collection` | string | The collection name, or `_singletons` for a singleton. |
| `file` | string | The file or singleton name. It’s `undefined` for an entry collection. |
| `user` | object | The signed-in user, as `{ login, name, email }`. A property is an empty string if it’s unavailable, e.g. with the [local development workflow](https://sveltiacms.app/docs/workflows/local). |
| `getEntries` | function | An async function that returns the entries of a collection. See [Reading Entries](#reading-entries) below. |
| `signal` | [AbortSignal](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal) | Aborted when the user leaves before the values are ready. |

#### Return Values

Return an object that maps field names to values. For a nested field, join the names with dots:

```js
return {
  category: 'news',
  'author.team': 'editorial',
};
```

- A value can also be an array or object, for a field that takes one.
- Fields and subfields you leave out keep their configured defaults.
- An `undefined` value is ignored.
- A `Date` or any other object that isn’t plain data is ignored, and a warning is logged to the browser console. For a [DateTime](https://sveltiacms.app/docs/fields/datetime) field, return a string in the format it’s saved in, as in the [example below](#relative-date).
- A field that doesn’t exist is ignored, and a warning is logged to the browser console.
- Return `undefined` or `null` if there’s nothing to set.

You can give a value to a [UUID](https://sveltiacms.app/docs/fields/uuid) field, but not to a [Compute](https://sveltiacms.app/docs/fields/compute) field. Template tags such as `{{uuid}}` in a returned string are not filled in, so the text is kept as is.

#### Reading Entries

`getEntries(collectionName)` resolves to an array of the entries in a collection. It’s rejected if there is no such collection.

| Property | Type | Description |
| --- | --- | --- |
| `slug` | string | The entry slug. |
| `data` | object | The content of the default locale. |
| `i18n` | object | The content of the other locales, as `{ [locale]: { data } }`. |

For a [file collection](https://sveltiacms.app/docs/collections/files), there is one item for each file, and the `slug` is the file name. To read [singletons](https://sveltiacms.app/docs/collections/singletons), pass `_singletons` as the collection name.

The items are plain copies, so changing them doesn’t change the entries. With [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial), entries that haven’t been published yet are not included.

### Precedence

A field can get an initial value from several sources. From the highest priority to the lowest:

1. [Dynamic default values](https://sveltiacms.app/docs/ui/content-editor/links#dynamic-default-values) in the URL
2. The [entry template](https://sveltiacms.app/docs/collections/entries/templates)
3. A default value provider
4. The field’s `default` option

### When Providers Run

Providers run when the editor prepares:

- a new entry
- a file or singleton that doesn’t exist yet
- a new entry [created from a Relation field](https://sveltiacms.app/docs/fields/relation#creating-related-entries)

They don’t run for existing entries, new [List](https://sveltiacms.app/docs/fields/list) items or [rich text editor components](https://sveltiacms.app/docs/api/editor-components).

When an entry is duplicated, providers run again, but only [Hidden](https://sveltiacms.app/docs/fields/hidden) fields outside list items take the new values. Other fields keep the copied ones, and Hidden fields in list items get the default value from the configuration, or keep the copied one if they have no `default` option.

If a user restores the default values in a new entry, the providers’ values are used again. Providers don’t run again at that point.

The values set by a provider don’t count as unsaved changes.

#### Locales

With [internationalization](https://sveltiacms.app/docs/i18n) enabled, `getValues` is called once for each locale of the collection, including the locales that aren’t enabled for the entry yet. Values are applied in the same way as those of [entry templates](https://sveltiacms.app/docs/collections/entries/templates#how-values-are-applied):

- A field with the [`duplicate` or `sync` strategy](https://sveltiacms.app/docs/i18n/fields) takes the default locale’s value in every locale.
- A field that isn’t localized only gets a value in the default locale.

### Async Providers

`getValues` can be an async function. The editor shows a loading state until the values are ready.

There’s no time limit, so add one of your own if a service may be slow to respond, for example with [`AbortSignal.any()`](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal/any_static) and [`AbortSignal.timeout()`](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal/timeout_static). Pass the signal to `fetch()` to cancel its requests.

### Errors

If `getValues` throws an error or returns a rejected Promise, the error is logged to the browser console and the provider is skipped. The entry still opens, with the values from the other providers and the configured defaults.

### Examples

#### Relative Date

The following example sets the deadline of a new task to two weeks from today. The `deadline` field is a [DateTime](https://sveltiacms.app/docs/fields/datetime) field with `type: date` and no custom format, so the value has to be in the `YYYY-MM-DD` format:

```js
CMS.registerDefaultValueProvider({
  collection: 'tasks',
  getValues: () => {
    const date = new Date();

    date.setDate(date.getDate() + 14);

    const year = date.getFullYear();
    const month = String(date.getMonth() + 1).padStart(2, '0');
    const day = String(date.getDate()).padStart(2, '0');

    return { deadline: `${year}-${month}-${day}` };
  },
});
```

If your field has a custom [`format`](https://sveltiacms.app/docs/fields/datetime#format), return a string in that format.

#### Signed-In User

This example selects a team based on who is creating the post:

```js
const teams = {
  'jane-doe': 'engineering',
  'john-doe': 'support',
};

CMS.registerDefaultValueProvider({
  collection: 'posts',
  getValues: ({ user }) => ({
    // An unknown user gets `undefined`, which is ignored
    'author.team': teams[user.login],
  }),
});
```

#### API Value

The following example gets an exchange rate from an API. It gives up after 5 seconds, and falls back to a fixed value if the request fails:

```js
CMS.registerDefaultValueProvider({
  collection: 'products',
  getValues: async ({ signal }) => {
    try {
      const response = await fetch('https://api.example.com/rates/usd', {
        signal: AbortSignal.any([signal, AbortSignal.timeout(5000)]),
      });

      if (!response.ok) {
        throw new Error(`HTTP ${response.status}`);
      }

      const { rate } = await response.json();

      return { exchange_rate: rate };
    } catch (error) {
      console.warn('Could not get the exchange rate', error);

      return { exchange_rate: 1 };
    }
  },
});
```

#### Value from Existing Entries

This example schedules a new meeting one week after the latest one. The `date` field is stored in the `YYYY-MM-DD` format, so the values can be sorted as strings:

```js
CMS.registerDefaultValueProvider({
  collection: 'meetings',
  getValues: async ({ getEntries }) => {
    const entries = await getEntries('meetings');

    const latest = entries
      .map(({ data }) => data.date)
      .filter(Boolean)
      .sort()
      .at(-1);

    if (!latest) {
      return undefined;
    }

    // A date without a time is read as UTC, so do the math in UTC
    const date = new Date(latest);

    date.setUTCDate(date.getUTCDate() + 7);

    return { date: date.toISOString().slice(0, 10) };
  },
});
```

Source: https://sveltiacms.app/docs/api/default-values

---

## Custom Entry Summaries

A custom entry summary is a [React component](https://sveltiacms.app/docs/api/react-components) that replaces the text of each entry in the entry list, which is otherwise made from the collection’s [`summary` option](https://sveltiacms.app/docs/collections/entries/listings#summaries). Use it for layouts that text can’t express, such as a card with a portrait, a name and a short description.

The `summary` option itself only supports basic formatting, not other HTML such as images.

### Overview

To register a component, use the `registerEntrySummary` method on the [`CMS` object](https://sveltiacms.app/docs/api#accessing-the-cms-object):

```js
CMS.registerEntrySummary({ collection, component });
```

#### Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `collection` | string | Required | The name of an [entry collection](https://sveltiacms.app/docs/collections/entries). [File collections](https://sveltiacms.app/docs/collections/files) and [singletons](https://sveltiacms.app/docs/collections/singletons) aren’t supported. Registering the same collection again replaces the component. |
| `component` | React component | Required | The component that draws the summary of one entry. You can write it with [HTM](https://sveltiacms.app/docs/api/react-components#using-htm), JSX or `h()` calls. |

A `TypeError` is thrown if either parameter is missing or invalid.

### Component Props

| Prop | Type | Description |
| --- | --- | --- |
| `data` | object | The entry content, as a plain nested object. |
| `summary` | string | The text summary the CMS would show otherwise, without formatting. |
| `collection` | string | The collection name. |
| `slug` | string | The entry slug. |
| `locale` | string or `undefined` | The code of the default locale, or of another locale if the entry has no content in the default locale. It’s `undefined` when the collection doesn’t use [i18n](https://sveltiacms.app/docs/i18n). |
| `viewType` | string | The current [view](https://sveltiacms.app/docs/collections/entries/views): `list`, `grid` or `table`. |
| `getAsset` | function | Takes a file path, typically a File or Image field value, and returns an asset object with a `url` property, or `undefined` if the asset isn’t found or [isn’t loaded yet](#loading-images). |

#### Loading Images

`getAsset` returns `undefined` until the entry has come into view, so a long list doesn’t fetch every image at once. The component is then rendered again with the asset.

Always handle the missing asset, e.g. with optional chaining:

```js
const url = getAsset(data.portrait)?.url;
```

### Where It’s Shown

The component is used in:

- the list view
- the grid view
- the summary column of the [table view](https://sveltiacms.app/docs/collections/entries/views#table-view)
- [reorder mode](https://sveltiacms.app/docs/collections/entries/reordering#reordering-entries)
- the unpublished entries in the entry list

The text summary is still used in search results, [bulk editing](https://sveltiacms.app/docs/collections/entries/reordering#bulk-editing-entries), the [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial) board, unsaved drafts, [Relation](https://sveltiacms.app/docs/fields/relation) field options and the row labels read by screen readers. So it’s still worth setting the `summary` option.

#### What the CMS Keeps

The CMS still draws the row or tile itself, along with the checkbox, thumbnail, status and preview link. Your component only replaces the summary.

To have the component draw the whole tile, set the collection’s [`thumbnail` option](https://sveltiacms.app/docs/collections/entries/listings#disabling-thumbnails) to `false`, which hides the built-in thumbnail. The grid view is normally only available with thumbnails, but it’s always offered for a collection with a custom entry summary.

Clicking the summary opens the entry. Links, buttons and form controls inside the component work on their own, without opening it.

### Styling

The component is rendered in the CMS page itself, not in an `<iframe>`. You can style it with inline styles or a stylesheet on the admin page.

The component inherits the text color and font of the CMS. To suit both the light and dark themes, avoid fixed colors, or base them on `currentColor` as in the [example](#styles) below. Give your class names a prefix of your own to avoid clashing with those of the CMS.

### Errors

If the component throws an error, the text summary is shown instead. The error is logged to the browser console, but only once per collection, so a long list doesn’t flood it.

### Security

React escapes the values you render, so entry content is shown as text. If you use `dangerouslySetInnerHTML`, sanitize the HTML first with the `DOMPurify` global:

```js
const Bio = ({ data }) =>
  html`<div dangerouslySetInnerHTML=${{ __html: DOMPurify.sanitize(data.bio ?? '') }} />`;
```

### Performance

The component is rendered for every entry in the list, so keep it light. Avoid expensive calculations and network requests.

### Example

This example shows each person in a `people` collection with a portrait, a full name and an impact statement.

#### Configuration

The `thumbnail: false` option hides the built-in thumbnail, so the component can show the portrait itself. The `summary` option provides the text used elsewhere:

```yaml YAML
collections:
  - name: people
    label: People
    folder: content/people
    identifier_field: full_name
    summary: '{{full_name}}'
    thumbnail: false
    fields:
      - { name: portrait, label: Portrait, widget: image }
      - { name: full_name, label: Full Name }
      - { name: impact, label: Impact, widget: text }
```

```toml TOML
[[collections]]
name = "people"
label = "People"
folder = "content/people"
identifier_field = "full_name"
summary = "{{full_name}}"
thumbnail = false

[[collections.fields]]
name = "portrait"
label = "Portrait"
widget = "image"

[[collections.fields]]
name = "full_name"
label = "Full Name"

[[collections.fields]]
name = "impact"
label = "Impact"
widget = "text"
```

```json JSON
{
  "collections": [
    {
      "name": "people",
      "label": "People",
      "folder": "content/people",
      "identifier_field": "full_name",
      "summary": "{{full_name}}",
      "thumbnail": false,
      "fields": [
        { "name": "portrait", "label": "Portrait", "widget": "image" },
        { "name": "full_name", "label": "Full Name" },
        { "name": "impact", "label": "Impact", "widget": "text" }
      ]
    }
  ]
}
```

```js JavaScript
{
  collections: [
    {
      name: "people",
      label: "People",
      folder: "content/people",
      identifier_field: "full_name",
      summary: "{{full_name}}",
      thumbnail: false,
      fields: [
        { name: "portrait", label: "Portrait", widget: "image" },
        { name: "full_name", label: "Full Name" },
        { name: "impact", label: "Impact", widget: "text" },
      ],
    },
  ],
}
```

#### Component

```js HTM
const PersonSummary = ({ data, summary, viewType, getAsset }) => {
  const portrait = data.portrait ? getAsset(data.portrait)?.url : undefined;

  return html`
    <div class="person-summary person-summary-${viewType}">
      ${portrait
        ? html`<img src=${portrait} alt="" />`
        : html`<span class="person-summary-placeholder" />`}
      <div>
        <strong>${data.full_name ?? summary}</strong>
        <p>${data.impact}</p>
      </div>
    </div>
  `;
};

CMS.registerEntrySummary({ collection: 'people', component: PersonSummary });
```

```jsx JSX
const PersonSummary = ({ data, summary, viewType, getAsset }) => {
  const portrait = data.portrait ? getAsset(data.portrait)?.url : undefined;

  return (
    <div className={`person-summary person-summary-${viewType}`}>
      {portrait ? (
        <img src={portrait} alt="" />
      ) : (
        <span className="person-summary-placeholder" />
      )}
      <div>
        <strong>{data.full_name ?? summary}</strong>
        <p>{data.impact}</p>
      </div>
    </div>
  );
};

CMS.registerEntrySummary({ collection: 'people', component: PersonSummary });
```

```js h()
const PersonSummary = ({ data, summary, viewType, getAsset }) => {
  const portrait = data.portrait ? getAsset(data.portrait)?.url : undefined;

  return h(
    'div',
    { className: `person-summary person-summary-${viewType}` },
    portrait
      ? h('img', { src: portrait, alt: '' })
      : h('span', { className: 'person-summary-placeholder' }),
    h('div', null, h('strong', null, data.full_name ?? summary), h('p', null, data.impact)),
  );
};

CMS.registerEntrySummary({ collection: 'people', component: PersonSummary });
```

#### Styles

Add the following to a stylesheet linked from your admin page, e.g. with `<link rel="stylesheet" href="entry-summaries.css">`:

```css
.person-summary {
  display: flex;
  align-items: center;
  gap: 12px;
}

.person-summary img,
.person-summary-placeholder {
  flex: none;
  width: 48px;
  height: 48px;
  border-radius: 50%;
  object-fit: cover;
  background-color: color-mix(in srgb, currentColor 10%, transparent);
}

.person-summary p {
  margin: 0;
  font-size: 0.875em;
  opacity: 0.75;
}

/* Stack the portrait above the text in the grid view */
.person-summary-grid {
  flex-direction: column;
  text-align: center;
}

.person-summary-grid img,
.person-summary-grid .person-summary-placeholder {
  width: 120px;
  height: 120px;
}
```

Source: https://sveltiacms.app/docs/api/entry-summaries

---

## Custom File Formats

Sveltia CMS comes with built-in support for common file formats like JSON, YAML, TOML and Markdown. However, you can also register your own custom parsers and formatters to handle different file types or formats.

### Overview

To register a custom file format, use the `registerCustomFormat` method on the [`CMS` object](https://sveltiacms.app/docs/api#accessing-the-cms-object):

```js
CMS.registerCustomFormat(name, extension, { fromFile, toFile });
```

#### Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | string | Required | A unique name for the custom format. This name will be used to reference the format in collection configurations. A custom format with the same name as a built-in one, such as `json`, takes precedence over the built-in format. Registering a format with the same name again replaces the previous one. |
| `extension` | string | Required | The file extension associated with this format, without a leading dot (e.g. `json5`, `yaml`, `toml`). |
| `fromFile` | function | — | A parser function that takes a string (the content of the file, trimmed and with line breaks normalized to `\n`) and returns a JavaScript object. Immutable collections in it are converted to plain data. |
| `toFile` | function | — | A formatter function that takes a JavaScript object and returns a string (the content to be saved to the file). The output is trimmed and a trailing line break is added. The function also receives a context object as the second argument. See below. |

The context object has the following property:

| Property | Type | Description |
| --- | --- | --- |
| `serialize` | function | An async function that takes a JavaScript object and returns the content the built-in formatter would save, with the same options, such as the front matter delimiters, field comments and [output options](https://sveltiacms.app/docs/data-output#controlling-data-output). The given object is left unchanged. It’s only available when the format name is a built-in one, such as `yaml` or `yaml-frontmatter`. Otherwise, it throws an error. See [Post-Processing Built-In Output](#post-processing-built-in-output) for an example. |

You can omit either `fromFile` or `toFile` if you only need to customize one direction (parsing or formatting). You must provide at least one of the two functions, or an error is thrown.

If you omit `fromFile`, the CMS will use the built-in parser for the format name, if any, such as `yaml` or `json`. Similarly, if you omit `toFile`, the CMS will use the built-in formatter.

If the format name isn’t a built-in one, provide both functions:

- Without `fromFile`, files in the format can’t be loaded.
- Without `toFile`, saving an entry fails with an error, leaving the file untouched.

The CMS logs a warning to the browser console when such a function is missing.

The functions `fromFile` and `toFile` can also be asynchronous, allowing you to perform async operations if needed.

### Using Custom Formats

Once registered, the custom format can be used in your collection configurations by specifying the `format` property. For example:

```yaml YAML
collections:
  - name: myCollection
    format: json5
    fields:
      - name: item1
        label: Item 1
```

```toml TOML
[[collections]]
name = "myCollection"
format = "json5"

[[collections.fields]]
name = "item1"
label = "Item 1"
```

```json JSON
{
  "collections": [
    {
      "name": "myCollection",
      "format": "json5",
      "fields": [
        {
          "name": "item1",
          "label": "Item 1"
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
      name: "myCollection",
      format: "json5",
      fields: [
        {
          name: "item1",
          label: "Item 1",
        },
      ],
    },
  ],
}
```

You don’t need to specify the file `extension` in the collection configuration. The CMS will automatically use the extension of the registered format. If the collection has an `extension` option, it’s ignored in favor of the registered one.

### Examples

#### YAML with Alternative Library

By default, Sveltia CMS uses the `yaml` library to parse and format YAML files. If you want to use the `js-yaml` library instead, you can register a custom formatter as follows:

```js
import YAML from 'js-yaml';

CMS.registerCustomFormat('yaml', 'yml', {
  fromFile: (text) => YAML.load(text),
  toFile: (data) => YAML.dump(data),
});
```

The file `extension` in the second argument is set to `yml` to match the default extension for YAML files. You can change it to `yaml` if you prefer.

#### JSON5

The following example demonstrates how to register a custom formatter for the JSON5 format using the `json5` library:

```js
import JSON5 from 'json5';

CMS.registerCustomFormat('json5', 'json5', {
  fromFile: (text) => JSON5.parse(text),
  toFile: (data) => JSON5.stringify(data, null, 2),
});
```

#### JSON with Additional Metadata

You can customize the behavior of the formatter functions. For example, you might want to add a timestamp and version number to the JSON file whenever it is saved:

```js
CMS.registerCustomFormat('json', 'json', {
  toFile: (data) => {
    const completeData = {
      ...data,
      last_updated: new Date().toISOString(),
      version: (data.version ?? 0) + 1,
    };

    return JSON.stringify(completeData, null, 2);
  },
});
```

An [event hook](https://sveltiacms.app/docs/api/events) is a better way to add metadata like timestamps, but this example illustrates how you can customize the formatter functions.

`fromFile` is omitted in this example, so the CMS will use the default `JSON.parse` method to parse JSON files.

#### JavaScript Module

The following example demonstrates how to register a custom formatter for JavaScript modules that export data using `export default` syntax and parse it back into a JavaScript object:

```js
CMS.registerCustomFormat('mjs', 'js', {
  fromFile: (text) => JSON.parse(text.replace(/^export default (.+);$/s, '$1')),
  toFile: (data) => `export default ${JSON.stringify(data, null, 2)};`,
});
```

The file extension is set to `js` for demonstration purposes. You can use `mjs` if you prefer.

This example uses a simple regex to extract the JSON object from the `export default` statement. If you need a more robust solution for parsing JavaScript modules, consider using a library like `acorn` or `esbuild` to handle the parsing.

#### Asynchronous Formatter

The parser and formatter functions can also be asynchronous. For example, you might want to format JSON data using a library like Prettier, which returns a promise:

```js
import * as Prettier from 'prettier/standalone';
import * as babelPlugin from 'prettier/plugins/babel';
import * as estreePlugin from 'prettier/plugins/estree';

CMS.registerCustomFormat('json', 'json', {
  toFile: async (data) =>
    Prettier.format(JSON.stringify(data), {
      parser: 'json',
      plugins: [babelPlugin, estreePlugin],
    }),
});
```

If you omit `fromFile`, the CMS will fall back to the built-in parser for the format name. In this case, the standard `JSON.parse` method will be used to parse JSON files.

#### Post-Processing Built-In Output

Instead of formatting the data from scratch, a formatter can call the `serialize` function it receives. This gives it the content the built-in formatter would save, which it can then process further. You keep the CMS’s handling of front matter, field comments and [output options](https://sveltiacms.app/docs/data-output#controlling-data-output) while applying your own code formatter, for example to match the formatting rules of your repository:

```js
import * as Prettier from 'prettier/standalone';
import * as markdownPlugin from 'prettier/plugins/markdown';
import * as yamlPlugin from 'prettier/plugins/yaml';

CMS.registerCustomFormat('frontmatter', 'md', {
  toFile: async (data, { serialize }) =>
    Prettier.format(await serialize(data), {
      parser: 'markdown',
      plugins: [markdownPlugin, yamlPlugin],
      proseWrap: 'always',
      printWidth: 100,
    }),
});
```

The format name must match the `format` option of your collection, which is `frontmatter` in this example. The `frontmatter` format reads YAML, TOML and JSON front matter alike. In such a collection, `serialize` writes an existing file in the front matter format it was read in. `fromFile` is omitted, so the built-in parser is used.

If `serialize` or your code formatter throws an error, the entry isn’t saved and the error is shown to the user, leaving the file untouched.

#### Custom Markdown Parser/Formatter

The following example demonstrates how to register a custom parser and formatter for Markdown files that follow a specific structure:

```js
CMS.registerCustomFormat('custom-markdown', 'md', {
  fromFile: (text) => {
    const regex =
      /^# (?<title>.+)\n\n!\[(?<alt>.*)\]\((?<src>.*)\)\n\n> (?<excerpt>.*)\n\n(?<body>[\s\S]*)$/;

    const {
      title = '',
      alt = '',
      src = '',
      excerpt = '',
      body = '',
    } = text.match(regex)?.groups ?? {};

    return {
      title,
      cover: { src, alt },
      excerpt,
      body,
    };
  },
  toFile: (data) => {
    const {
      title,
      cover: { src, alt },
      excerpt,
      body,
    } = data;

    return `# ${title}\n\n![${alt}](${src})\n\n> ${excerpt}\n\n${body}`;
  },
});
```

The above example uses a regular expression to parse the Markdown content into a structured object with `title`, `cover`, `excerpt` and `body` fields. The formatter function then converts the structured object back into the Markdown format.

An example of a Markdown file that would be parsed by this custom format is as follows:

```markdown
# My First Post

![A beautiful sunrise](sunrise.jpg)

> This is a brief excerpt of my first post.

This is the body of my first post. It can contain multiple paragraphs, lists, and other Markdown elements.
```

The collection configuration for this custom format would look like this:

```yaml YAML
collections:
  - name: posts
    label: Posts
    thumbnail: cover.src
    folder: content/posts
    format: custom-markdown
    fields:
      - name: title
        label: Title
        widget: string
      - name: cover
        label: Cover Image
        widget: object
        fields:
          - name: src
            label: Source
            widget: image
          - name: alt
            label: Alt Text
            widget: string
      - name: excerpt
        label: Excerpt
        widget: text
      - name: body
        label: Body
        widget: richtext
```

```toml TOML
[[collections]]
name = "posts"
label = "Posts"
thumbnail = "cover.src"
folder = "content/posts"
format = "custom-markdown"
[[collections.fields]]
name = "title"
label = "Title"
widget = "string"
[[collections.fields]]
name = "cover"
label = "Cover Image"
widget = "object"
[[collections.fields.fields]]
name = "src"
label = "Source"
widget = "image"
[[collections.fields.fields]]
name = "alt"
label = "Alt Text"
widget = "string"
[[collections.fields]]
name = "excerpt"
label = "Excerpt"
widget = "text"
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
      "label": "Posts",
      "thumbnail": "cover.src",
      "folder": "content/posts",
      "format": "custom-markdown",
      "fields": [
        {
          "name": "title",
          "label": "Title",
          "widget": "string"
        },
        {
          "name": "cover",
          "label": "Cover Image",
          "widget": "object",
          "fields": [
            {
              "name": "src",
              "label": "Source",
              "widget": "image"
            },
            {
              "name": "alt",
              "label": "Alt Text",
              "widget": "string"
            }
          ]
        },
        {
          "name": "excerpt",
          "label": "Excerpt",
          "widget": "text"
        },
        {
          "name": "body",
          "label": "Body",
          "widget": "richtext"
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
      thumbnail: 'cover.src',
      folder: 'content/posts',
      format: 'custom-markdown',
      fields: [
        {
          name: 'title',
          label: 'Title',
          widget: 'string',
        },
        {
          name: 'cover',
          label: 'Cover Image',
          widget: 'object',
          fields: [
            {
              name: 'src',
              label: 'Source',
              widget: 'image',
            },
            {
              name: 'alt',
              label: 'Alt Text',
              widget: 'string',
            },
          ],
        },
        {
          name: 'excerpt',
          label: 'Excerpt',
          widget: 'text',
        },
        {
          name: 'body',
          label: 'Body',
          widget: 'richtext',
        },
      ],
    },
  ],
}
```

### Showcase

Real-world examples of custom file formats can be found in our [showcase](https://sveltiacms.app/showcase?feature=file-formats).

Source: https://sveltiacms.app/docs/api/file-formats

---

## Custom String Transformations

Sveltia CMS comes with built-in [string transformations](https://sveltiacms.app/docs/string-transformations) like `upper`, `truncate` and `date`, which format values in template tags such as `{{title | upper}}`. You can also register your own transformations with JavaScript and use them in the same way.

### Overview

To register a custom string transformation, use the `registerStringTransformation` method on the [`CMS` object](https://sveltiacms.app/docs/api#accessing-the-cms-object):

```js
CMS.registerStringTransformation(name, transform);
```

#### Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | string | Required | The name of the transformation, used in template tags like `{{title \| name}}`. It can contain letters, digits and underscores, and cannot start with a digit. The names of the built-in transformations, such as `upper` and `default`, are reserved and cannot be used. Registering a transformation with the same name again replaces the previous one. |
| `transform` | function | Required | A function that transforms a value. See below for details. |

An error is thrown if the name is invalid or reserved, or if `transform` is not a function.

#### Transform Function

The `transform` function receives two arguments and returns the transformed string:

```js
const transform = (value, { args, locale }) => {
  // Return the transformed value
};
```

| Argument | Type | Description |
| --- | --- | --- |
| `value` | any | The value of the template tag, or the output of the previous transformation if transformations are chained. It’s usually the field’s display value, such as the label of a selected option in a [Select](https://sveltiacms.app/docs/fields/select) or [Relation](https://sveltiacms.app/docs/fields/relation) field. It’s not always a string, though: a [Boolean](https://sveltiacms.app/docs/fields/boolean) field value may come as a boolean, and a missing value as `undefined`. Convert it with `String(value)` if you need a string. |
| `args` | array | An array of the arguments given to the transformation in the template tag. A quoted argument comes as a string, and an unquoted one as a number. For example, `{{title \| pad(10, '-')}}` gives `[10, '-']`. The array is empty if no arguments are given. |
| `locale` | string | The locale code of the entry content being processed, such as `en` or `ja`. It’s useful for locale-aware formatting. It’s `undefined` if [internationalization](https://sveltiacms.app/docs/i18n) is not enabled for the collection. |

The function must return the result synchronously. Async functions are not supported. A return value other than a string is converted to a string, with `null` and `undefined` resulting in an empty string.

If the function throws an error or returns a Promise, the original value is used as is, so a broken transformation doesn’t break the CMS. The error is logged to the browser console the first time it happens for each transformation.

### Using Custom Transformations

Once registered, a custom transformation can be used in [all the contexts](https://sveltiacms.app/docs/string-transformations#available-contexts) where the built-in ones are supported, including the collection `summary`, `slug`, `path` and `preview_path` options, and the Compute field’s `value` option. The same [syntax rules](https://sveltiacms.app/docs/string-transformations#syntax) apply:

- String arguments must be enclosed in single quotes, while numeric arguments should not be quoted. Other kinds of arguments, such as `true` or a field name without quotes, are not supported. The transformation is ignored if it has any of them.
- Custom transformations can be chained with each other and with the built-in ones, e.g. `{{title | reverse | upper | truncate(20)}}`.

As with the `default` and `ternary` transformations, a string argument can contain [nested template tags](https://sveltiacms.app/docs/string-transformations#default) to use other field values, e.g. `{{title | wrap('[', ' {{fields.subtitle}}]')}}`.

A transformation that isn’t registered is ignored, and the value is used as is.

#### Missing Values

Like the built-in `default` transformation, a custom transformation also runs when the field has no value, so it can provide a fallback value.

Without a custom transformation, a template tag that has no value is handled as follows:

- In entry slugs and file paths, it’s usually replaced with a random ID.
- In the `preview_path` option, the preview link is not shown.

With a custom transformation, its result is used instead, unless it’s an empty string.

In List and Object field summaries and editor component summaries, however, a missing value results in an empty string without running any transformations.

#### When to Register

Register custom transformations before or right after the CMS is initialized, in the same script. They are then available when entry summaries and field values are first rendered. Entry summaries are cached, so a transformation registered later, e.g. in a delayed callback, may not be applied to the entries that have already been displayed.

### Examples

#### Simple Transformation

The following example registers a `reverse` transformation that reverses the characters of a string:

```js
CMS.registerStringTransformation('reverse', (value) => [...String(value)].reverse().join(''));
```

It can be used like this:

```yaml
summary: '{{title | reverse}}'
```

#### Transformation with Arguments

The following example registers a `replace` transformation that replaces all occurrences of a string with another string:

```js
CMS.registerStringTransformation('replace', (value, { args: [search, replacement] }) =>
  String(value).replaceAll(search, replacement),
);
```

For example, use it to show a slug-like field value with spaces in the entry summary:

```yaml
summary: "{{fields.code | replace('-', ' ') | upper}}"
```

#### Locale-Aware Formatting

The following example registers a `locale_upper` transformation that converts a string to uppercase using the rules of the entry locale. Unlike the built-in `upper` transformation, it converts the Turkish `i` to `İ` rather than `I` when the locale is `tr`:

```js
CMS.registerStringTransformation('locale_upper', (value, { locale }) =>
  String(value).toLocaleUpperCase(locale),
);
```

```yaml
summary: '{{title | locale_upper}}'
```

#### Fallback Value

The following example registers a `fallback` transformation that works like the built-in `default` transformation, but also treats a value consisting only of whitespace as empty:

```js
CMS.registerStringTransformation(
  'fallback',
  (value, { args: [fallbackValue] }) => String(value ?? '').trim() || fallbackValue,
);
```

```yaml
slug: "{{fields.slug | fallback('{{fields.title}}')}}"
```

#### Compute Field

Custom transformations are especially useful in the [Compute](https://sveltiacms.app/docs/fields/compute) field’s `value` option to save a derived value. The following example saves the initials of the `name` field value:

```js
CMS.registerStringTransformation('initials', (value) =>
  String(value ?? '')
    .split(/\s+/)
    .filter(Boolean)
    .map((word) => word[0].toUpperCase())
    .join(''),
);
```

```yaml
fields:
  - name: name
    label: Name
  - name: initials
    label: Initials
    widget: compute
    value: '{{fields.name | initials}}'
```

Source: https://sveltiacms.app/docs/api/string-transformations
