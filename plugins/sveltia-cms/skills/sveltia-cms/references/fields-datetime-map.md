# Field Types: DateTime and Map

The DateTime field type for dates and times, including formats and timezones, and the Map field type for geographic data. For the options shared by every field type, see `fields.md`.

Generated from the Sveltia CMS documentation. Do not edit by hand.

## DateTime Field

The DateTime field type allows users to select and input dates and times using a date/time picker interface.

### User Interface

#### Editor

The browser’s native date/time picker. Depending on the configuration, it can handle date-only, time-only or both date and time inputs.

**Future Plans**

We plan to enhance the UI with a custom date/time picker in the future.

A field with the [`auto_now`](#auto-now) option shows its value as text instead, as it can’t be edited. The field is hidden while a new entry is being created.

With the [`fields`](#fields) option, a dropdown next to the picker lets users choose the timezone the date is in.

#### Preview

A string representation of the date and/or time, formatted according to the specified `format`, `date_format` or `time_format` options, or in ISO 8601 format by default.

### Data Type

A string representing the date and/or time in ISO 8601 format by default, or in a custom format if specified. The possible formats are:

- Date-only: `YYYY-MM-DD` (e.g. `2025-08-15`)
- Time-only:
  - With `picker_utc`: `HH:mm:ssZ` (e.g. `14:30:00Z`).
  - Without `picker_utc`: `HH:mm:ss` (e.g. `14:30:00`).
- Date and time:
  - With `picker_utc`: `YYYY-MM-DDTHH:mm:ssZ` (e.g. `2025-08-15T14:30:00Z`).
  - Without `picker_utc`: `YYYY-MM-DDTHH:mm:ss` (e.g. `2025-08-15T14:30:00`).

If the `format`, `date_format` or `time_format` option is specified, the string will follow the custom Day.js format defined.

If the `required` option is set to `false` and the field is left empty, the value will be an empty string.

#### TOML Output

If the output format is TOML, the date-time string will be represented as a native, unquoted TOML date value, time value or date-time value, depending on the configuration, unless a custom `format` is specified. This also applies to TOML front matter.

- A value set or changed in the editor carries millisecond precision, so the examples above are written as `2025-08-15T14:30:00.000` and `14:30:00.000`.
- A value read from an existing file that isn’t edited is written back as it appears there, e.g. `2025-08-15T14:30:00Z`, with any finer precision kept.
- TOML has no offset-time type, so a UTC time-only value loses its `Z` suffix and is written as a local time (e.g. `14:30:00.000`).
- A value that isn’t a valid date or time, such as `TBD` in an existing file, is kept as a quoted string.

With the [`fields`](#fields) option, the value is an object holding the date and time, and optionally its timezone. See [Timezone per Entry](#timezone-per-entry).

### Data Validation

- If the `required` option is set to `true`, the date/time value must not be an empty string.
- The date/time value must be a valid date/time string according to the specified format or ISO 8601.
- If the `pattern` option is provided, the date/time value must match the specified regular expression pattern.

A field with the [`auto_now`](#auto-now) option is not validated, as its value is set automatically.

### Timezone per Entry

By default, every value of a DateTime field is in the timezone set with the [`input_timezone`](#input-timezone) option. If your entries take place in different timezones, such as events around the world, use the [`fields`](#fields) option to let users choose the timezone for each date:

```yaml
- name: start
  label: Start
  widget: datetime
  input_timezone: America/New_York
  fields: [datetime, timezone]
```

The field then saves an object instead of a string:

```yaml
start:
  datetime: 2027-03-01T14:30:00-05:00
  timezone: America/New_York
```

The timezone name is saved because the offset in the date isn’t enough to tell the timezone. For example, many places share the `-05:00` offset, but not the same daylight saving time rules.

#### Choosing a Timezone

- The timezone is filled in when a date is first set. It’s the one from `input_timezone`, or the user’s own timezone if that option isn’t set.
- When a user chooses another timezone, the time stays as entered. For example, 14:30 in New York becomes 14:30 in Tokyo.
- When the date is cleared, the timezone is cleared as well. An [optional](https://sveltiacms.app/docs/field-options) field without a date is saved as `null`.

The date is shown in its own timezone in the preview, entry lists, summaries and slugs. Sorting and filtering compare the actual moments, so 14:30 in Tokyo comes before 14:30 in New York.

With a date-only or time-only field, the timezone is saved next to the value, but the value itself doesn’t depend on it.

#### Naming the Field

Other options can refer to the date with the name of the field. For example, `{{start}}` in a summary, or `start` in `sortable_fields`, works the same as with a plain DateTime field. Use the full name for the timezone, e.g. `{{start.timezone}}`.

To fill in a new entry with [URL parameters](https://sveltiacms.app/docs/ui/content-editor/links#dynamic-default-values), use the full name for both: `?start.datetime=2027-03-01T14:30&start.timezone=Asia/Tokyo`.

#### Existing Entries

You can add the `fields` option to a field that already has content. A date saved as a string is still read, and it’s saved as an object the next time the entry is saved. Such a date has no timezone until a user chooses one, because the CMS doesn’t guess it from the offset.

Until then, the old entries keep the old format. Make sure your site can handle both, or save every entry again.

**Limitations**

- Don’t use the option for a field your framework reads as a date, such as `date` in the front matter of Hugo or Jekyll. They expect a string there, not an object.
- The option can’t be used together with [`auto_now`](#auto-now).
- The field can’t be changed with bulk editing.

### Options

In addition to the [common field options](https://sveltiacms.app/docs/field-options), the DateTime field supports the following options:

#### Required Options

##### `widget`

- **Type**: `string`
- **Default**: `string`

Must be set to `datetime`.

#### Optional Options

**Breaking changes from Netlify/Decap CMS**

Sveltia CMS does not support the deprecated camelCase `dateFormat`, `timeFormat` and `pickerUtc` options. Use `date_format`, `time_format` and `picker_utc` instead.

Also, Sveltia CMS (and Decap CMS 3.1.1) has replaced the Moment.js library with Day.js for date formatting and parsing. Since [Day.js tokens](https://day.js.org/docs/en/display/format) are not 100% compatible with [Moment.js tokens](https://momentjs.com/docs/#/displaying/format/), this could be a breaking change in certain cases. Check your `format`, `date_format` and `time_format` options if you’re migrating from Netlify CMS or earlier versions of Decap CMS.

##### `default`

- **Type**: `string`
- **Default**: `""`

A default date and/or time value for the field in ISO 8601 format or the specified custom format. Use `{{now}}` to set the default value to the current date and time.

##### `auto_now`

- **Type**: `boolean` or `string[]`
- **Default**: `false`

Whether to set the field to the current date and time automatically when an entry is saved. This is useful for keeping track of when an entry was created and last modified, such as the `date` and `lastmod` front matter fields in Hugo. Accepted values:

- `true`: The value is set whenever the entry is saved. Same as `[create, update]`.
- `false` (default): The value is not set automatically.
- An array of the stages at which the value is set:
  - `create`: When the entry is first saved. It also covers a value that hasn’t been set yet, such as one in a List item added to an existing entry, or one in an entry saved before the option was enabled.
  - `update`: Whenever an existing entry is saved.

Use `[create]` for a creation date and `true` for a last modified date.

Unlike `default: '{{now}}'`, which fills in the current date and time when a new entry draft is created, this option sets the value at the time of saving. The value is stored in the same format as other values, with options such as `format`, `input_timezone` and `output_utc` applied, but it includes seconds. All the fields and locales saved together get the same value.

The field is read-only: its value is shown as text rather than an input, and it’s not validated. The field is hidden while a new entry is being created, because it has no value until the entry is saved. All locales get the same date and time; with the [`localize_format`](#localize-format) option, it’s written in each locale’s language.

**Limitations**

The option can’t be used together with [`fields`](#fields). It’s ignored in a field within a [rich text editor component](https://sveltiacms.app/docs/fields/richtext#editor-components), where the field can be edited as usual. Setting the value when an entry is published with the [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial) is not supported yet.

##### `type`

- **Type**: `string`
- **Default**: `"datetime-local"`

The [`type`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/input#input_types) HTML attribute value for the date/time input. Accepted values:

- `"datetime-local"` (default): Accepts both date and time values.
- `"date"`: Accepts date values only; the time part is disabled.
- `"time"`: Accepts time values only; the date part is disabled.

##### `min`

- **Type**: `string`
- **Default**: `undefined`

The [`min`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/min) HTML attribute value for the date/time input. The expected format depends on the `type` option:

- `"datetime-local"`: `YYYY-MM-DDTHH:mm`
- `"date"`: `YYYY-MM-DD`
- `"time"`: `HH:mm`

##### `max`

- **Type**: `string`
- **Default**: `9999-12-31T23:59` for `datetime-local`, `9999-12-31` for `date` and `undefined` for `time`

The [`max`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/max) HTML attribute value for the date/time input. The expected format depends on the `type` option:

- `"datetime-local"`: `YYYY-MM-DDTHH:mm`
- `"date"`: `YYYY-MM-DD`
- `"time"`: `HH:mm`

##### `step`

- **Type**: `number` or `"any"`
- **Default**: `60` for `datetime-local` and `time`; `1` for `date`

The [`step`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/step) HTML attribute value for the date/time input. Accepts a positive integer or `"any"`.

- For `"datetime-local"` and `"time"` inputs, the integer represents the step in seconds (e.g. `300` for 5-minute steps).
- For `"date"` inputs, the integer represents the step in days (e.g. `7` for weekly steps).

##### `picker_utc`

- **Type**: `boolean`
- **Default**: `false`

**Use other options instead**

This option is available for backward compatibility with Netlify/Decap CMS. The newer `input_timezone` and `output_utc` options provide more flexibility and supersede this option. `picker_utc: true` is equivalent to `input_timezone: utc`.

Determines whether the date/time picker uses UTC time or the user’s local timezone. This is particularly useful when using date-only input (`type: date`); without UTC, the stored date may shift depending on the user’s timezone.

If set to `false` (default), the picker will use the local timezone of the user. If the format is date/time or time-only, the stored value will not include timezone information.

If set to `true`, the date/time picker will use UTC time instead of the local timezone. If the format is date/time or time-only, the stored value will include the `Z` suffix to indicate UTC time.

##### `input_timezone`

- **Type**: `'local' | 'utc' | string`
- **Default**: `'local'`

Timezone used by the date/time input. This option supersedes `picker_utc`. Accepted values:

- `local` (default): The browser’s local timezone is used.
- `utc`: UTC is used.
- Custom timezone name: A timezone from the [IANA timezone database](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) can be provided, e.g. `America/New_York`, `Asia/Tokyo`.

If users can choose the [timezone per entry](#timezone-per-entry), this is the one a new date starts with.

View filters, view groups and conditions also use this timezone to read a [date without a time](https://sveltiacms.app/docs/collections/entries/filtering#dates-without-a-time).

##### `output_utc`

- **Type**: `boolean`
- **Default**: `false`

Whether to convert stored values to UTC. This option supersedes `picker_utc`.

If `false` (default), output values preserve the timezone semantics of `input_timezone`:

- `local`: Omits timezone information (e.g. `2025-08-15T14:30:00`).
- `utc`: Appends a `Z` suffix to indicate UTC (e.g. `2025-08-15T14:30:00Z`).
- Custom timezone: Preserves the timezone offset (e.g. `2025-08-15T14:30:00-04:00` for `America/New_York`, Eastern Daylight Time).

If `true`, the input value is converted to UTC for storage. When no custom `format` is specified, a `Z` suffix is appended to the ISO 8601 output. When a custom `format` is used, the value is stored in UTC but formatted according to that pattern — which won’t include an explicit timezone indicator unless the format itself contains `Z`.

Entry lists, summaries and the preview show such a value in the timezone of `input_timezone`, the same as the date/time input. The stored UTC time is shown as is if the format has an escaped UTC marker, such as `[Z]`. [Compute](https://sveltiacms.app/docs/fields/compute) fields, slugs and preview paths always use the stored UTC time.

**UTC Already Implied**

Note that `input_timezone: utc` already implies UTC semantics, so `output_utc` has no additional effect in that case.

**Limited Timezone Support for Time-only Fields**

For time-only fields (`type: time` or `date_format: false`), the only timezone setting that affects the stored value is `input_timezone: utc`, which appends a `Z` suffix (e.g. `14:30:00Z`).

A custom `input_timezone` and `output_utc` are ignored, and the time is stored as entered (e.g. `14:30:00`). This is because converting a wall-clock time to another timezone requires a reference date. Use a date/time field if you need the value converted.

##### `fields`

- **Type**: `array`
- **Default**: none

The properties to save along with the date, which make the value an object. See [Timezone per Entry](#timezone-per-entry). The following properties are available:

- `datetime`: The date and time. The list must include it.
- `timezone`: The [IANA name](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) of the timezone the date is in, or `UTC`.

Each item is either the name of a property or an object with the following options:

| Option     | Default                     | Description                                                                                     |
| ---------- | --------------------------- | ----------------------------------------------------------------------------------------------- |
| `name`     | Required                    | The key the property is saved under, e.g. `tz`.                                                 |
| `property` | —                           | The property to save, e.g. `timezone`. It can be omitted if `name` is a property name.          |
| `options`  | All timezones               | The timezone names users can choose from, for `timezone` only.                                  |
| `label`    | The localized property name | The label of the timezone dropdown, read by screen readers.                                     |
| `hint`     | —                           | A help message displayed below the timezone dropdown.                                           |
| `readonly` | `false`                     | Whether to prevent users from editing the property.                                             |

If the timezone from `input_timezone` isn’t one of the `options`, a new date starts with the first of them.

##### `format`

- **Type**: `string`
- **Default**: `undefined`

A custom format for displaying and storing the date and/or time using [Day.js format tokens](https://day.js.org/docs/en/display/format). If not specified, the field will use ISO 8601 format.

**Format Recommendation**

For data portability, we recommend saving date/time values in ISO 8601 format by omitting the `format` option. Formatting is better handled in your application code. Using custom formats is generally discouraged unless you have a specific need for it, e.g. integrating with a framework that doesn’t support date formatting or requires a specific format.

##### `localize_format`

- **Type**: `boolean` or `string`
- **Default**: `false`

Whether to write the locale-dependent parts of a custom [`format`](#format), such as month names (`MMMM`, `MMM`) and the AM/PM marker (`A`, `a`), in a language other than English. Accepted values:

- `false` (default): English is used, as with Netlify/Decap CMS.
- `true`: The locale of the content is used. With [i18n support](https://sveltiacms.app/docs/i18n) enabled, each locale gets the value in its own language, e.g. `1 March 2026` in English and `1 März 2026` in German.
- A locale code, e.g. `de` or `pt-BR`: That locale is used for every value. This also works without i18n support, e.g. on a German-only site.

Values are read in the same locale, so an existing value is shown in the date/time picker as usual.

With `true`, a value copied to another locale is written again in that locale. A value is copied in these cases:

- with the `duplicate` [i18n strategy](https://sveltiacms.app/docs/i18n/fields)
- when a locale is enabled for an entry
- with bulk editing

The locale also applies to the `date` [string transformation](https://sveltiacms.app/docs/string-transformations), entry summaries, sorting and filtering.

The option has no effect without a custom format, because an ISO 8601 value doesn’t depend on the locale. A locale code Day.js doesn’t [support](https://github.com/iamkun/dayjs/tree/dev/src/locale) falls back to English. Both cases are reported as a warning in the browser console, as is `true` in a collection without i18n support.

The locale data is loaded from the UNPKG CDN when the CMS starts, or bundled with the [npm package](https://sveltiacms.app/docs/installation#npm-package). If it can’t be loaded, values are written in English.

**Limitations**

- Day.js can’t read weekday names (`dddd`, `ddd` and `dd`) in any language, including English. A value written in a format with them can’t be read back, so the date/time picker is left empty.
- A value with a UTC offset (`Z` or `ZZ`) copied to another locale is written in UTC. It refers to the same moment, written differently.

##### `date_format`

- **Type**: `string` or `boolean`
- **Default**: `true`

A date storage format written in [Day.js format tokens](https://day.js.org/docs/en/display/format) if the value is a string and the `format` option is not defined. If `true`, ISO 8601 format is used unless the `format` option is defined. If `false`, date input/output is disabled.

**Use other options instead**

This option is available for backward compatibility with Netlify/Decap CMS. Use the `format` or `type` option instead. `date_format: false` is equivalent to `type: time`.

##### `time_format`

- **Type**: `string` or `boolean`
- **Default**: `true`

A time storage format written in [Day.js format tokens](https://day.js.org/docs/en/display/format) if the value is a string and the `format` option is not defined. If `true`, ISO 8601 format is used unless the `format` option is defined. If `false`, time input/output is disabled.

**Use other options instead**

This option is available for backward compatibility with Netlify/Decap CMS. Use the `format` or `type` option instead. `time_format: false` is equivalent to `type: date`.

### Examples

#### Date and Time

By default, the DateTime field includes both date/time pickers. The output is in ISO 8601 format:

```yaml YAML
- name: eventDateTime
  label: Event Date and Time
  widget: datetime
```

```toml TOML
[[fields]]
name = "eventDateTime"
label = "Event Date and Time"
widget = "datetime"
```

```json JSON
{
  "name": "eventDateTime",
  "label": "Event Date and Time",
  "widget": "datetime"
}
```

```js JavaScript
{
  name: "eventDateTime",
  label: "Event Date and Time",
  widget: "datetime",
}
```

Output example:

```yaml YAML
eventDateTime: 2025-08-15T14:30:00
```

```toml TOML
eventDateTime = 2025-08-15T14:30:00.000
```

```json JSON
{
  "eventDateTime": "2025-08-15T14:30:00"
}
```

#### Date-only

Set `type` to `"date"` to make the input [date only](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/date):

```yaml YAML
- name: startDate
  label: Start Date
  widget: datetime
  type: date
```

```toml TOML
[[fields]]
name = "startDate"
label = "Start Date"
widget = "datetime"
type = "date"
```

```json JSON
{
  "name": "startDate",
  "label": "Start Date",
  "widget": "datetime",
  "type": "date"
}
```

```js JavaScript
{
  name: "startDate",
  label: "Start Date",
  widget: "datetime",
  type: "date",
}
```

Output example:

```yaml YAML
startDate: 2025-08-15
```

```toml TOML
startDate = 2025-08-15
```

```json JSON
{
  "startDate": "2025-08-15"
}
```

#### Time-only

Set `type` to `"time"` to make the input [time only](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/time):

```yaml YAML
- name: startTime
  label: Start Time
  widget: datetime
  type: time
```

```toml TOML
[[fields]]
name = "startTime"
label = "Start Time"
widget = "datetime"
type = "time"
```

```json JSON
{
  "name": "startTime",
  "label": "Start Time",
  "widget": "datetime",
  "type": "time"
}
```

```js JavaScript
{
  name: "startTime",
  label: "Start Time",
  widget: "datetime",
  type: "time",
}
```

Output example:

```yaml YAML
startTime: 14:30:00
```

```toml TOML
startTime = 14:30:00.000
```

```json JSON
{
  "startTime": "14:30:00"
}
```

#### UTC Picker and Default Now

Set `picker_utc` to `true` to use UTC time in the date/time picker. The `default` option is set to `{{now}}` to use the current date and time as the default value:

```yaml YAML
- name: eventDateTimeUtc
  label: Event Date and Time (UTC)
  widget: datetime
  picker_utc: true
  default: '{{now}}'
```

```toml TOML
[[fields]]
name = "eventDateTimeUtc"
label = "Event Date and Time (UTC)"
widget = "datetime"
picker_utc = true
default = "{{now}}"
```

```json JSON
{
  "name": "eventDateTimeUtc",
  "label": "Event Date and Time (UTC)",
  "widget": "datetime",
  "picker_utc": true,
  "default": "{{now}}"
}
```

```js JavaScript
{
  name: "eventDateTimeUtc",
  label: "Event Date and Time (UTC)",
  widget: "datetime",
  picker_utc: true,
  default: '{{now}}',
}
```

Output example:

```yaml YAML
eventDateTimeUtc: 2025-08-15T14:30:00Z
```

```toml TOML
eventDateTimeUtc = 2025-08-15T14:30:00.000Z
```

```json JSON
{
  "eventDateTimeUtc": "2025-08-15T14:30:00Z"
}
```

#### Event in a Chosen Timezone

Use the `fields` option to let users choose the timezone of each event. This example saves the timezone as `tz`, and offers three timezones:

```yaml YAML
- name: start
  label: Start
  widget: datetime
  input_timezone: America/New_York
  fields:
    - datetime
    - name: tz
      property: timezone
      options: [America/New_York, Europe/London, Asia/Tokyo]
```

```toml TOML
[[fields]]
name = "start"
label = "Start"
widget = "datetime"
input_timezone = "America/New_York"
fields = [
  "datetime",
  { name = "tz", property = "timezone", options = ["America/New_York", "Europe/London", "Asia/Tokyo"] },
]
```

```json JSON
{
  "name": "start",
  "label": "Start",
  "widget": "datetime",
  "input_timezone": "America/New_York",
  "fields": [
    "datetime",
    {
      "name": "tz",
      "property": "timezone",
      "options": ["America/New_York", "Europe/London", "Asia/Tokyo"]
    }
  ]
}
```

```js JavaScript
{
  name: 'start',
  label: 'Start',
  widget: 'datetime',
  input_timezone: 'America/New_York',
  fields: [
    'datetime',
    {
      name: 'tz',
      property: 'timezone',
      options: ['America/New_York', 'Europe/London', 'Asia/Tokyo'],
    },
  ],
}
```

Output example:

```yaml YAML
start:
  datetime: 2027-03-01T14:30:00+09:00
  tz: Asia/Tokyo
```

```toml TOML
[start]
datetime = 2027-03-01T14:30:00.000+09:00
tz = "Asia/Tokyo"
```

```json JSON
{
  "start": {
    "datetime": "2027-03-01T14:30:00+09:00",
    "tz": "Asia/Tokyo"
  }
}
```

#### Creation and Modification Dates

Use the `auto_now` option to record when an entry was created and last modified. The `date` field is set when the entry is first saved, and the `lastmod` field whenever it’s saved:

```yaml YAML
fields:
  - name: date
    label: Created
    widget: datetime
    auto_now: [create]
  - name: lastmod
    label: Last Modified
    widget: datetime
    auto_now: true
```

```toml TOML
[[fields]]
name = "date"
label = "Created"
widget = "datetime"
auto_now = ["create"]

[[fields]]
name = "lastmod"
label = "Last Modified"
widget = "datetime"
auto_now = true
```

```json JSON
{
  "fields": [
    {
      "name": "date",
      "label": "Created",
      "widget": "datetime",
      "auto_now": ["create"]
    },
    {
      "name": "lastmod",
      "label": "Last Modified",
      "widget": "datetime",
      "auto_now": true
    }
  ]
}
```

```js JavaScript
fields: [
  {
    name: 'date',
    label: 'Created',
    widget: 'datetime',
    auto_now: ['create'],
  },
  {
    name: 'lastmod',
    label: 'Last Modified',
    widget: 'datetime',
    auto_now: true,
  },
],
```

Output example, after the entry is updated:

```yaml YAML
date: 2025-08-15T14:30:12
lastmod: 2025-09-02T09:05:47
```

```toml TOML
date = 2025-08-15T14:30:12.000
lastmod = 2025-09-02T09:05:47.000
```

```json JSON
{
  "date": "2025-08-15T14:30:12",
  "lastmod": "2025-09-02T09:05:47"
}
```

#### Custom Format

The `format` option allows specifying a custom format for both displaying and storing the date and/or time using [Day.js format tokens](https://day.js.org/docs/en/display/format). For example, to use the format `MM/DD/YYYY HH:mm`:

```yaml YAML
- name: eventDateTime
  label: Event Date and Time
  widget: datetime
  format: MM/DD/YYYY HH:mm
```

```toml TOML
[[fields]]
name = "eventDateTime"
label = "Event Date and Time"
widget = "datetime"
format = "MM/DD/YYYY HH:mm"
```

```json JSON
{
  "name": "eventDateTime",
  "label": "Event Date and Time",
  "widget": "datetime",
  "format": "MM/DD/YYYY HH:mm"
}
```

```js JavaScript
{
  name: "eventDateTime",
  label: "Event Date and Time",
  widget: "datetime",
  format: "MM/DD/YYYY HH:mm",
}
```

Output example:

```yaml YAML
eventDateTime: 08/15/2025 14:30
```

```toml TOML
eventDateTime = "08/15/2025 14:30"
```

```json JSON
{
  "eventDateTime": "08/15/2025 14:30"
}
```

#### Localized Format

Use the `localize_format` option to write month names in the language of each locale. For example, with English and German enabled in the [i18n options](https://sveltiacms.app/docs/i18n), the `duplicate` strategy copies a date picked in English to the German content, written in German:

```yaml YAML
- name: eventDate
  label: Event Date
  widget: datetime
  type: date
  format: D MMMM YYYY
  localize_format: true
  i18n: duplicate
```

```toml TOML
[[fields]]
name = "eventDate"
label = "Event Date"
widget = "datetime"
type = "date"
format = "D MMMM YYYY"
localize_format = true
i18n = "duplicate"
```

```json JSON
{
  "name": "eventDate",
  "label": "Event Date",
  "widget": "datetime",
  "type": "date",
  "format": "D MMMM YYYY",
  "localize_format": true,
  "i18n": "duplicate"
}
```

```js JavaScript
{
  name: "eventDate",
  label: "Event Date",
  widget: "datetime",
  type: "date",
  format: "D MMMM YYYY",
  localize_format: true,
  i18n: "duplicate",
}
```

Output example in English and German:

```yaml English
eventDate: 1 March 2026
```

```yaml German
eventDate: 1 März 2026
```

To write the value in a single language on a site without i18n support, set the option to a locale code instead, e.g. `localize_format: de`.

#### Date with Constraints

Use `min`, `max` and `step` to restrict the allowed date range and increment. For example, to limit a booking date to the first quarter of 2026 with weekly steps:

```yaml YAML
- name: bookingDate
  label: Booking Date
  widget: datetime
  type: date
  min: 2026-01-01
  max: 2026-03-31
  step: 7
```

```toml TOML
[[fields]]
name = "bookingDate"
label = "Booking Date"
widget = "datetime"
type = "date"
min = "2026-01-01"
max = "2026-03-31"
step = 7
```

```json JSON
{
  "name": "bookingDate",
  "label": "Booking Date",
  "widget": "datetime",
  "type": "date",
  "min": "2026-01-01",
  "max": "2026-03-31",
  "step": 7
}
```

```js JavaScript
{
  name: "bookingDate",
  label: "Booking Date",
  widget: "datetime",
  type: "date",
  min: "2026-01-01",
  max: "2026-03-31",
  step: 7,
}
```

Output example:

```yaml YAML
bookingDate: 2026-01-08
```

```toml TOML
bookingDate = 2026-01-08
```

```json JSON
{
  "bookingDate": "2026-01-08"
}
```

#### Time with Step

Use `step` to control the time increment in seconds. For example, to allow 15-minute steps for a time-only input:

```yaml YAML
- name: appointmentTime
  label: Appointment Time
  widget: datetime
  type: time
  min: 09:00
  max: 17:00
  step: 900
```

```toml TOML
[[fields]]
name = "appointmentTime"
label = "Appointment Time"
widget = "datetime"
type = "time"
min = "09:00"
max = "17:00"
step = 900
```

```json JSON
{
  "name": "appointmentTime",
  "label": "Appointment Time",
  "widget": "datetime",
  "type": "time",
  "min": "09:00",
  "max": "17:00",
  "step": 900
}
```

```js JavaScript
{
  name: "appointmentTime",
  label: "Appointment Time",
  widget: "datetime",
  type: "time",
  min: "09:00",
  max: "17:00",
  step: 900,
}
```

Output example:

```yaml YAML
appointmentTime: 10:15:00
```

```toml TOML
appointmentTime = 10:15:00.000
```

```json JSON
{
  "appointmentTime": "10:15:00"
}
```

#### Custom Timezone with `input_timezone`

Use `input_timezone` to make the date/time picker use a specific timezone. For example, to allow users to schedule events in New York time:

```yaml YAML
- name: eventTime
  label: Event Time (New York)
  widget: datetime
  input_timezone: America/New_York
```

```toml TOML
[[fields]]
name = "eventTime"
label = "Event Time (New York)"
widget = "datetime"
input_timezone = "America/New_York"
```

```json JSON
{
  "name": "eventTime",
  "label": "Event Time (New York)",
  "widget": "datetime",
  "input_timezone": "America/New_York"
}
```

```js JavaScript
{
  name: "eventTime",
  label: "Event Time (New York)",
  widget: "datetime",
  input_timezone: "America/New_York",
}
```

Output example (with timezone offset preserved):

```yaml YAML
eventTime: 2025-08-15T14:30:00-04:00
```

```toml TOML
eventTime = 2025-08-15T14:30:00.000-04:00
```

```json JSON
{
  "eventTime": "2025-08-15T14:30:00-04:00"
}
```

#### UTC Conversion with `output_utc`

Use `output_utc: true` to store all date/time values in UTC, regardless of the user’s input timezone. This is useful for ensuring consistent data storage:

```yaml YAML
- name: eventTime
  label: Event Time
  widget: datetime
  input_timezone: America/New_York
  output_utc: true
```

```toml TOML
[[fields]]
name = "eventTime"
label = "Event Time"
widget = "datetime"
input_timezone = "America/New_York"
output_utc = true
```

```json JSON
{
  "name": "eventTime",
  "label": "Event Time",
  "widget": "datetime",
  "input_timezone": "America/New_York",
  "output_utc": true
}
```

```js JavaScript
{
  name: "eventTime",
  label: "Event Time",
  widget: "datetime",
  input_timezone: "America/New_York",
  output_utc: true,
}
```

Output example (converted to UTC with `Z` suffix):

```yaml YAML
eventTime: 2025-08-15T18:30:00Z
```

```toml TOML
eventTime = 2025-08-15T18:30:00Z
```

```json JSON
{
  "eventTime": "2025-08-15T18:30:00Z"
}
```

#### Local Timezone with Custom Format

Combine `input_timezone`, `output_utc` and `format` to store values in a custom format while maintaining timezone awareness:

```yaml YAML
- name: publishTime
  label: Publish Time
  widget: datetime
  input_timezone: local
  output_utc: true
  format: YYYY-MM-DD HH:mm
```

```toml TOML
[[fields]]
name = "publishTime"
label = "Publish Time"
widget = "datetime"
input_timezone = "local"
output_utc = true
format = "YYYY-MM-DD HH:mm"
```

```json JSON
{
  "name": "publishTime",
  "label": "Publish Time",
  "widget": "datetime",
  "input_timezone": "local",
  "output_utc": true,
  "format": "YYYY-MM-DD HH:mm"
}
```

```js JavaScript
{
  name: "publishTime",
  label: "Publish Time",
  widget: "datetime",
  input_timezone: "local",
  output_utc: true,
  format: "YYYY-MM-DD HH:mm",
}
```

Output example (UTC time in custom format):

```yaml YAML
publishTime: 2025-08-15 18:30
```

```toml TOML
publishTime = "2025-08-15 18:30"
```

```json JSON
{
  "publishTime": "2025-08-15 18:30"
}
```

Source: https://sveltiacms.app/docs/fields/datetime

---

## Map Field

The Map field type allows users to select geographic locations using an interactive map interface. It supports selecting single points, lines or polygons, and stores the selected geometry as a GeoJSON string.

### User Interface

#### Editor

An interactive map interface that enables users to select geographic locations visually by clicking on the map. The map supports zooming and panning for better precision. It also includes the following features:

- A search box to find locations by name or address.
- A button to center the map on the user’s current location using the browser’s [Geolocation API](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API).
- A Clear button to remove the selected location(s).

The map UI is built with the [Leaflet](https://leafletjs.com/) and [Terra Draw](https://github.com/JamesLMilner/terra-draw) libraries, utilizing [OpenStreetMap](https://www.openstreetmap.org/) tiles and the [Nominatim](https://nominatim.org/) search API. You don’t need to set up any API keys to use those free services.

**CSP**

You may need to update your Content Security Policy (CSP) to allow loading map tiles and making search API requests. See the [CSP documentation](https://sveltiacms.app/docs/security/csp) for more details.

**Future Plans**

We plan to add support for additional map providers in the future, such as Mapbox and Google Maps, to offer more customization options.

#### Preview

The data output, which is a GeoJSON string, is displayed. See below for details on the data format.

### Data Type

A stringified [GeoJSON](https://geojson.org/) object representing the selected geometry. Depending on the selected `type` option, the GeoJSON will be in one of the following formats:

```
{"type":"Point","coordinates":[lng,lat]}
```

```
{"type":"LineString","coordinates":[[lng1,lat1],[lng2,lat2],...]}
```

```
{"type":"Polygon","coordinates":[[[lng1,lat1],[lng2,lat2],[lng3,lat3],...]]}
```

You need to parse this string to work with the GeoJSON data in your application.

**Coordinate Order**

The coordinates are in the order of longitude first, then latitude, as per the GeoJSON spec. Some libraries use latitude-longitude order, so be cautious when integrating with other mapping tools.

If the `required` option is set to `false` and locations are not selected, the value will be an empty string.

### Data Validation

- If the `required` option is set to `true`, a valid GeoJSON string must be provided.
- The GeoJSON string must conform to the specified geometry `type` (Point, LineString or Polygon).
- Coordinates must be valid latitude and longitude values.

### Options

In addition to the [common field options](https://sveltiacms.app/docs/field-options), the Map field supports the following options:

#### Required Options

##### `widget`

- **Type**: `string`
- **Default**: `string`

Must be set to `map`.

#### Optional Options

##### `default`

- **Type**: `string`
- **Default**: `""`

A default GeoJSON string to prepopulate the field. The string should be a valid GeoJSON representation of the selected geometry. The `type` option should match the geometry type of the default value.

##### `decimals`

- **Type**: `number`
- **Default**: `7`

Number of decimal places for coordinates. Higher values provide more precision but may increase the size of the stored data.

##### `type`

- **Type**: `string`
- **Default**: `Point`

Type of geometry to select. Supported values are:

- `Point`: Allows selecting a single location on the map.
- `LineString`: Allows drawing a line by selecting multiple points.
- `Polygon`: Allows drawing a polygon by selecting multiple points that form a closed shape.

##### `center`

- **Type**: `[number, number]`
- **Default**: `[0, 0]`

Default center coordinates of the map as `[longitude, latitude]`, following the GeoJSON coordinate order. This is used as the initial map view when no value is set. If a value already exists, the map centers on the stored geometry instead.

##### `zoom`

- **Type**: `number`
- **Default**: `2`

Default zoom level of the map when no value is set.

### Examples

#### Basic Map Field

This example shows a simple Map field configuration, which allows users to select a single location on the map.

```yaml YAML
- name: location
  label: Location
  widget: map
```

```toml TOML
[[fields]]
name = "location"
label = "Location"
widget = "map"
```

```json JSON
{
  "name": "location",
  "label": "Location",
  "widget": "map"
}
```

```js JavaScript
{
  name: 'location',
  label: 'Location',
  widget: 'map',
}
```

Output example:

```yaml YAML
location: '{"type":"Point","coordinates":[-122.4194015,37.7749144]}'
```

```toml TOML
location = '{"type":"Point","coordinates":[-122.4194015,37.7749144]}'
```

```json JSON
{
  "location": "{\"type\":\"Point\",\"coordinates\":[-122.4194015,37.7749144]}"
}
```

#### LineString Geometry with Decimals

This example shows a Map field configured to select a LineString geometry with a specified number of decimal places for coordinates.

```yaml YAML
- name: route
  label: Route
  widget: map
  type: LineString
  decimals: 5
```

```toml TOML
[[fields]]
name = "route"
label = "Route"
widget = "map"
type = "LineString"
decimals = 5
```

```json JSON
{
  "name": "route",
  "label": "Route",
  "widget": "map",
  "type": "LineString",
  "decimals": 5
}
```

```js JavaScript
{
  name: 'route',
  label: 'Route',
  widget: 'map',
  type: 'LineString',
  decimals: 5,
}
```

Output example:

```yaml YAML
route: '{"type":"LineString","coordinates":[[-122.41940,37.77490],[-122.41800,37.77550]]}'
```

```toml TOML
route = '{"type":"LineString","coordinates":[[-122.41940,37.77490],[-122.41800,37.77550]]}'
```

```json JSON
{
  "route": "{\"type\":\"LineString\",\"coordinates\":[[-122.41940,37.77490],[-122.41800,37.77550]]}"
}
```

#### Default Center and Zoom

This example shows a Map field configured with a default center and zoom level, so the map opens in a specific region when no value is set.

```yaml YAML
- name: location
  label: Location
  widget: map
  center: [-122.4194, 37.7749]
  zoom: 12
```

```toml TOML
[[fields]]
name = "location"
label = "Location"
widget = "map"
center = [-122.4194, 37.7749]
zoom = 12
```

```json JSON
{
  "name": "location",
  "label": "Location",
  "widget": "map",
  "center": [-122.4194, 37.7749],
  "zoom": 12
}
```

```js JavaScript
{
  name: 'location',
  label: 'Location',
  widget: 'map',
  center: [-122.4194, 37.7749],
  zoom: 12,
}
```

Source: https://sveltiacms.app/docs/fields/map
