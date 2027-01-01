# JavaScript API: Preview Templates and Styles, and UI Customization

Custom preview templates and preview styles, plus admin UI customization: site URLs, branding (title, logo, colors and fonts), field styles and a custom mount element. For showing the real pages of a site in the Preview Pane, see `live-preview.md`.

Generated from the Sveltia CMS documentation. Do not edit by hand.

## Custom Preview Templates

A custom preview template allows you to define how content entries are displayed in the CMS preview pane. By registering a custom preview template, you can create a more tailored and user-friendly editing experience for content editors. If you’d rather show your site’s real page, use [live preview](https://sveltiacms.app/docs/ui/content-editor/live-preview). Editors can then also [preview entries at different screen sizes](https://sveltiacms.app/docs/ui/content-editor/previews#previewing-at-different-screen-sizes).

**Compatibility Note**

Because there is little [Netlify/Decap CMS documentation](https://decapcms.org/docs/customization/#registerpreviewtemplate) on this topic, Sveltia CMS may not be fully compatible with existing preview templates. Our implementation does not include any undocumented component props.

The [`data`, `renderField`, `getReference`, `locale` and `setValue` props](#component-props) are additions: Netlify/Decap CMS doesn’t pass them to preview templates.

### Overview

To register a custom preview template, use the `registerPreviewTemplate` method on the [`CMS` object](https://sveltiacms.app/docs/api#accessing-the-cms-object):

```js
CMS.registerPreviewTemplate(name, component);
```

#### Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | string | Required | The name of the [entry collection](https://sveltiacms.app/docs/collections/entries), or the name of the file in a [file collection](https://sveltiacms.app/docs/collections/files) or [singleton collection](https://sveltiacms.app/docs/collections/singletons), for which the preview template is being registered. Registering a template with the same name again replaces the previous one. |
| `component` | React component | Required | A [React component](https://sveltiacms.app/docs/api/react-components) that defines the preview template. This component receives the entry data as props and should render the preview accordingly. You can write the component with [HTM](https://sveltiacms.app/docs/api/react-components#using-htm), JSX or `h()` calls — see the [Writing React Components](https://sveltiacms.app/docs/api/react-components) section for more details. |

### Component Props

The component you register receives the following props during render. The `data`, `renderField` and `getReference` props work with plain JavaScript values, so you don’t need to know [Immutable](https://immutable-js.com/) to use them.

| Prop | Type | Description |
| --- | --- | --- |
| `data` | object | The content of the language being previewed, as a plain nested object. It’s `{}` when there’s no content. It’s the same as `entry.get('data').toJS()`. |
| `renderField` | function | Takes a field’s key path, e.g. `title` or `authors.0.description`, and returns a React element with the built-in preview of the field, or `null` if the key path isn’t a configured field. It’s the same as `widgetFor`. |
| `getReference` | function | Takes a [Relation](https://sveltiacms.app/docs/fields/relation) field’s key path and returns the content of the referenced entry. See [Getting Referenced Entries](#getting-referenced-entries) below. |
| `locale` | string or `undefined` | The locale code of the content being previewed, e.g. `en`. It’s `undefined` when the collection or file doesn’t use [i18n](https://sveltiacms.app/docs/i18n). |
| `getAsset` | function | Takes a file path and returns an asset object, or `undefined` if no matching asset is found. The path is typically a File or Image field value, including the temporary `blob:` URL the field holds for a file that hasn’t been saved yet. See [Asset Object](#asset-object) below. |
| `getCollection` | function | Async function that returns entries from a specified collection. Each entry is an Immutable Map with the same structure as `entry`, where `data` holds the default locale’s content. See [`getCollection` Parameters](#getcollection-parameters) below. |
| `setValue` | function | Changes the value of a field of the entry being edited: `setValue(keyPath, value)`. See [Changing Field Values](#changing-field-values) below. |
| `entry` | [Immutable Map](https://immutable-js.com/docs/v5/Map/) | The entry itself. You need it for the `slug`, `path`, other languages (`i18n`) and `mediaFiles`. See [Entry Structure](#entry-structure) below. |
| `document` | Document | The preview pane iframe’s Document object. Use this instead of the global `document` to manipulate the preview DOM. |
| `window` | Window | The preview pane iframe’s Window object. Use this instead of the global `window` to access the preview window context. |

The other props are listed under [Netlify/Decap CMS Compatibility](#netlifydecap-cms-compatibility).

Don’t modify `data` or a `getReference` result in place, e.g. with `sort()` or `push()`. Use methods that return a copy, such as `toSorted()`, or [`setValue`](#changing-field-values) to change the entry.

#### Entry Structure

The `entry` prop contains the entry data with the following structure:

```js
{
  data: { ... },      // Data of the locale being previewed
  i18n: {             // Data of the other locales (if i18n is enabled)
    [locale]: {
      data: { ... }
    }
  },
  slug,               // Entry slug, or an empty string for a new entry
  path,               // Entry file path, or an empty string for a new entry
  newRecord,          // Always `false` in a preview
  collection,         // Collection name, or `_singletons` for a singleton
  mediaFiles,         // Array of all the media files in the collection's media folder
}
```

#### Getting Referenced Entries

`getReference(keyPath)` returns the content of the entry that a [Relation](https://sveltiacms.app/docs/fields/relation) field refers to, as a plain nested object. The content is in the language being previewed, or in the default language of the referenced collection if there’s no translation. Fields that aren’t translated are included in every language. An entry created or edited from the Relation field is available even before it’s saved.

The result depends on the field’s `multiple` option:

| `multiple` | Result | With no value |
| --- | --- | --- |
| `false` | The entry content, or `undefined` if no entry matches. | `undefined` |
| `true` | An array in the order of the values, leaving out the values with no matching entry. | `[]` |

To get a single item of a field with `multiple`, add its index to the key path, e.g. `authors.0`. The key path can be nested, e.g. `details.author` or `books.0.author`. For a List field named `tags` with a single Relation `field`, use `tags.0`.

The function also works with the [`collections`](https://sveltiacms.app/docs/fields/relation#collections) option. It returns `undefined` for anything that isn’t a Relation field.

For example, with a Relation field named `author` and another with `multiple` named `editors`:

```js
const PostPreview = ({ data, getReference }) => {
  const author = getReference('author');
  const editors = getReference('editors');

  return html`
    <article>
      <h1>${data.title}</h1>
      <p>By ${author?.name}</p>
      <p>Edited by ${editors.map((editor) => editor.name).join(', ')}</p>
    </article>
  `;
};
```

#### Asset Object

The asset object returned by `getAsset` has the following properties:

| Property | Type | Description |
| --- | --- | --- |
| `url` | string | A URL to display the file in the preview, typically a `blob:` URL. The public path is used until the blob URL is available. |
| `path` | string | The public path of the file, or the temporary `blob:` URL of a file that hasn’t been saved yet. |
| `fileObj` | `File` or `undefined` | The file selected by the user, if the file hasn’t been saved yet. |
| `field` | `undefined` | Always `undefined`. It’s included only for compatibility with Netlify/Decap CMS. |
| `toString()` | function | Returns `url`, so Netlify/Decap CMS code like `getAsset(path).toString()` keeps working. Use optional chaining (`getAsset(path)?.toString()`) to handle a missing asset. |
| `toBase64()` | function | Async function that resolves to the file content as a Base64-encoded string, without the `data:` URL prefix. It rejects with an error if the file can’t be retrieved. |

#### `getCollection` Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `collectionName` | string | Required | Name of the collection to query. Use `_singletons` for [singletons](https://sveltiacms.app/docs/collections/singletons#referencing-singleton-files). The Promise is rejected if the collection is not found. |
| `slug` | string | — | Entry slug to fetch a specific entry, or the filename in a file collection or the singleton collection. If omitted, returns all entries. If no entry matches, an entry with empty `data` and `slug` is returned. |

#### Netlify/Decap CMS Compatibility

The following props work as they do in Netlify/Decap CMS, so your existing templates keep working. They’re not deprecated, but in new templates, the `data`, `renderField` and `getReference` props above are simpler to use.

| Prop | Type | Description |
| --- | --- | --- |
| `widgetFor` | function | Returns a React element rendering a Svelte field preview for a given field key path. Useful for rendering individual field previews. |
| `widgetsFor` | function | Returns widget data for a given field key path, e.g. `authors` or `about.links`: an array of Immutable Maps for a List field, a single Immutable Map for an Object field or the raw value for any other field. See [`widgetsFor` Return Value](#widgetsfor-return-value) below. |
| `fieldsMetaData` | Immutable Map | Metadata for each field keyed by the field’s name, as in Netlify/Decap CMS. Useful for accessing related entry data from relation fields: `fieldsMetaData.getIn([fieldName, collectionName, value])` returns the referenced entry’s content. See [`fieldsMetaData` Paths](#fieldsmetadata-paths) below. |

##### `widgetsFor` Return Value

Each Map returned by `widgetsFor` has:

```js
{
  data: { ... },              // Raw values of the list item or object
  widgets: { ... }            // Immutable Map of React preview elements keyed by subfield name
}
```

`widgets` is empty for a list item that is a primitive value, such as a string.

The key path can point to a field at any depth. For example, if an Object field named `about` contains a List field named `links`, you can read the list with `about.links`:

```js
const links = widgetsFor('about.links') ?? [];

// The field previews of the link titles
const titles = links.map((link) => link.getIn(['widgets', 'title']));
```

For a field within a list item, include the item’s index, starting from 0, e.g. `sections.0.items`. A key path ending with an index, e.g. `about.links.0`, returns that item alone: a single Map, or the raw value if the item is a primitive value.

The result is `undefined` if there’s no value at the key path, e.g. when a list item doesn’t exist, or `null` if the value is `null`. Handle both cases before calling `map()` or `getIn()`, as the example above does with `?? []`.

##### `fieldsMetaData` Paths

For a field inside an Object or List field, start the path with the names of the parent fields. List item indexes are not part of the path, so the metadata of all the items is merged. Examples of paths for a relation field referencing the `authors` collection:

- `['author', 'authors', value]` for a top-level field, with or without the `multiple` option
- `['details', 'author', 'authors', value]` for a field nested in an Object field named `details`
- `['books', 'author', 'authors', value]` for one in the items of a List field named `books`
- `['tags', 'tag', 'authors', value]` for the single `field` named `tag` of a List field named `tags`

A relation field with the [`collections`](https://sveltiacms.app/docs/fields/relation#collections) option can refer to several collections. The metadata of each value is under the collection its entry comes from, e.g. `['credit', 'people', value]` or `['credit', 'organizations', value]`.

The metadata of a nested field is also available under its key path without a trailing index, e.g. `details.author`, `books.0.author` or `tags` for the single `field` of a List field, for compatibility with earlier versions of Sveltia CMS. These keys are deprecated and will be removed in a future release.

##### Working with Immutable Data

The `entry` and `fieldsMetaData` props are [Immutable Map](https://immutable-js.com/docs/v5/Map/) objects. Use their methods to safely access nested data:

- `entry.getIn(['data', 'fieldName'])` — Access field values
- `entry.get('i18n')` — Access internationalization data
- `.toJS()` — Convert to a plain JavaScript object

For more information on working with Immutable data structures, see the [Immutable.js documentation](https://immutable-js.com/docs/v5/Map/).

### Styling the Preview

The preview pane is a sandboxed `<iframe>` with its own document, so it doesn’t inherit any stylesheets from the admin page. That includes CSS that your bundler emits for the template or for a component library it uses.

Register the styles the template depends on with [`CMS.registerPreviewStyle()`](https://sveltiacms.app/docs/api/preview-styles), either as a file path or as a raw CSS string:

```js
import css from './preview.css?inline'; // Vite

CMS.registerPreviewStyle('/admin/preview.css');
CMS.registerPreviewStyle(css, { raw: true });
```

If you render a [Svelte](https://svelte.dev/) component inside the template, you can compile it with `css: "injected"` instead. Set it either per component with [`<svelte:options>`](https://svelte.dev/docs/svelte/svelte-options) or for the whole bundle with the `compilerOptions` of `@sveltejs/vite-plugin-svelte`. Svelte then appends the component’s styles to the document it’s mounted in, which is the preview iframe:

```svelte
<svelte:options css="injected" />
```

[Vue](https://vuejs.org/) has no equivalent. The `<style>` block of a single-file component always goes through the bundler’s CSS pipeline, so it ends up in the admin page. Keep the styles of a Vue preview component in a separate CSS file and register it as shown above.

#### Using CSS-in-JS Libraries

A CSS-in-JS library adds its styles to the admin page by default, so the preview appears unstyled. Point the library at the preview iframe with the `document` prop:

```jsx styled-components
import styled, { StyleSheetManager } from 'styled-components';

const Title = styled.h1`
  color: red;
`;

const PostPreview = ({ data, document }) => (
  <StyleSheetManager target={document.head}>
    <Title>{data.title}</Title>
  </StyleSheetManager>
);

CMS.registerPreviewTemplate('posts', PostPreview);
```

```jsx Emotion
import createCache from '@emotion/cache';
import { CacheProvider } from '@emotion/react';
import styled from '@emotion/styled';
import { useMemo } from 'react';

const Title = styled.h1`
  color: red;
`;

const PostPreview = ({ data, document }) => {
  const cache = useMemo(
    () => createCache({ key: 'preview', container: document.head }),
    [document],
  );

  return (
    <CacheProvider value={cache}>
      <Title>{data.title}</Title>
    </CacheProvider>
  );
};

CMS.registerPreviewTemplate('posts', PostPreview);
```

These libraries use [React hooks](https://sveltiacms.app/docs/api/react-components#using-hooks), so they have to share the copy of React bundled with Sveltia CMS. Otherwise, the preview fails with an error like “Cannot read properties of null (reading 'useContext')”. If you load Sveltia CMS from a CDN and build your template with Vite 8, replace `react` with `CMS.React` in the build:

```js vite.config.js
import { defineConfig } from 'vite';

export default defineConfig({
  define: { 'process.env.NODE_ENV': '"production"' },
  build: {
    lib: { entry: 'src/preview.jsx', name: 'preview', formats: ['iife'] },
    rolldownOptions: {
      external: ['react'],
      output: { globals: { react: 'CMS.React' } },
    },
  },
});
```

Load the built file after the CMS script.

### Running Scripts in the Preview

Scripts loaded on the admin page don’t reach the preview iframe either. If your markup relies on one, e.g. a UI library that makes accordions work or defines web components, add it to the iframe from the template:

```js
const { useEffect } = CMS.React;

const PostPreview = ({ entry, document }) => {
  useEffect(() => {
    const script = document.createElement('script');

    script.src = '/assets/js/accordion.js';
    document.head.append(script);
  }, [document]);

  return h('div', {}, entry.getIn(['data', 'title']));
};

CMS.registerPreviewTemplate('posts', PostPreview);
```

The script runs each time the preview is opened. By then, the page has already loaded, so a script that waits for the `DOMContentLoaded` or `load` event needs to be initialized another way, such as by calling its setup function in the script’s `load` event handler. A script that only sets up the elements it finds at first also has to be run again when the template adds more.

### Linking to the Edit Pane

The default preview supports [Scroll Synchronization and Click-to-Highlight](https://sveltiacms.app/docs/ui/content-editor). Scrolling one pane scrolls the other to the same field, and clicking a field in the preview highlights it in the Edit Pane.

A custom preview template gets both features by marking its elements with the `data-key-path` attribute. Its value is the key path of the field the element displays:

- A top-level field uses its name, e.g. `title`.
- A field nested in an Object field adds its name with a dot, e.g. `details.author`.
- A field in a List item adds the item’s zero-based index, e.g. `sections.0.heading` for the `heading` subfield of the first item in the `sections` List field.

Clicking a marked element, or anything inside it, highlights the field of the innermost marked element. The Edit Pane expands any collapsed List or Object field containing it, scrolls it into view and focuses it.

To let keyboard users do the same, make the element focusable with `tabindex="0"`. Pressing Enter on it then highlights the field.

Controls keep the focus, so they can be used to [change field values](#changing-field-values):

- Clicking a text box, checkbox or other input never highlights a field.
- Clicking a button inside a marked element doesn’t either, unless the button itself is marked.

For any other element, such as a link, an event handler in the template can call `event.preventDefault()` to stop a click or Enter key press from highlighting a field.

```js HTM
html`
  <article>
    <h1 data-key-path="title" tabindex="0">${data.title}</h1>
    <div data-key-path="sections">
      ${data.sections?.map(
        (section, index) => html`
          <section key=${index}>
            <h2 data-key-path="sections.${index}.heading">${section.heading}</h2>
          </section>
        `,
      )}
    </div>
  </article>
`;
```

```jsx JSX
<article>
  <h1 data-key-path="title" tabIndex={0}>
    {data.title}
  </h1>
  <div data-key-path="sections">
    {data.sections?.map((section, index) => (
      <section key={index}>
        <h2 data-key-path={`sections.${index}.heading`}>{section.heading}</h2>
      </section>
    ))}
  </div>
</article>
```

```js h()
h(
  'article',
  {},
  h('h1', { 'data-key-path': 'title', tabIndex: 0 }, entry.getIn(['data', 'title'])),
  h(
    'div',
    { 'data-key-path': 'sections' },
    entry
      .getIn(['data', 'sections'])
      ?.map((section, index) =>
        h(
          'section',
          { key: index },
          h('h2', { 'data-key-path': `sections.${index}.heading` }, section.get('heading')),
        ),
      ),
  ),
);
```

The field previews that `renderField`, `widgetFor` and `widgetsFor` return are already marked.

#### Showing Linked Elements

The preview shows users which elements are linked to a field:

- While the pointer is over marked elements, the innermost one gets a light blue tint, since that’s the one a click highlights. A marked heading inside a marked section is shaded without the section around it.
- A marked element that has keyboard focus, e.g. one with `tabindex="0"`, gets a focus ring.

The tint isn’t shown on touch screens, where the hover state would stick after a tap.

The built-in styles for these hints have zero specificity, so any rule in your [preview styles](https://sveltiacms.app/docs/api/preview-styles) overrides them. For example, to use your site’s own color and turn off the fade:

```css
[data-key-path]:hover:not(:has([data-key-path]:hover)) {
  background-color: rgb(255 200 0 / 15%);
}

[data-key-path] {
  transition: none;
}
```

The `:has()` part limits the color to the innermost element under the pointer, as the built-in tint does.

### Changing Field Values

A template can change the entry with the `setValue` prop, so users can edit content right in the Preview Pane, e.g. by dragging elements of a page layout. The Edit Pane and the preview are updated right away, and the change is saved along with the entry.

The function takes these arguments:

| Parameter | Type | Description |
| --- | --- | --- |
| `keyPath` | string | The key path of the field, in the same format as [`data-key-path`](#linking-to-the-edit-pane), e.g. `title`, `details.author` or `sections.0.heading`. |
| `value` | any | The new value. It can be an [Immutable](https://immutable-js.com/docs/v5/Map/) collection, but not a `Date` or another class instance. |

The following example lets users check off the items of a List field named `tasks`, which has `label` (String) and `done` (Boolean) subfields:

```js HTM
const ChecklistPreview = ({ data, setValue }) => html`
  <ul>
    ${data.tasks?.map(
      (task, index) => html`
        <li key=${index}>
          <label>
            <input
              type="checkbox"
              checked=${!!task.done}
              onChange=${(event) => setValue(`tasks.${index}.done`, event.target.checked)}
            />
            ${task.label}
          </label>
        </li>
      `,
    )}
  </ul>
`;

CMS.registerPreviewTemplate('checklists', ChecklistPreview);
```

```jsx JSX
const ChecklistPreview = ({ data, setValue }) => (
  <ul>
    {data.tasks?.map((task, index) => (
      <li key={index}>
        <label>
          <input
            type="checkbox"
            checked={!!task.done}
            onChange={(event) => setValue(`tasks.${index}.done`, event.target.checked)}
          />
          {task.label}
        </label>
      </li>
    ))}
  </ul>
);

CMS.registerPreviewTemplate('checklists', ChecklistPreview);
```

```js h()
const ChecklistPreview = ({ entry, setValue }) =>
  h(
    'ul',
    {},
    entry.getIn(['data', 'tasks'])?.map((task, index) =>
      h(
        'li',
        { key: index },
        h(
          'label',
          {},
          h('input', {
            type: 'checkbox',
            checked: !!task.get('done'),
            onChange: (event) => setValue(`tasks.${index}.done`, event.target.checked),
          }),
          task.get('label'),
        ),
      ),
    ),
  );

CMS.registerPreviewTemplate('checklists', ChecklistPreview);
```

Call `setValue` in response to a user action, such as a click, rather than while rendering. Each call renders the template again, so calling it during rendering can cause an endless loop. If you call it after an asynchronous task, such as an API request, keep in mind that the value replaces anything the user has typed in the field since.

#### Restrictions

The function can only change what the user could change in the Edit Pane. Otherwise, nothing is changed and a warning with the reason is logged in the browser console. For example, a value is rejected if:

- the entry is read-only, or the user has opened another entry in the meantime
- the field doesn’t exist, or it’s in a list item or object that hasn’t been added
- the field is read-only, computed or hidden, including by a [condition](https://sveltiacms.app/docs/conditional-fields)
- the field’s value is set automatically on save

#### Changing a List or Object

Pass the whole value to add, remove or reorder list items:

```js
const [first, ...rest] = data.items;

// Move the first item to the end
setValue('items', [...rest, first]);
```

The value replaces the current one, so include every subfield you want to keep. The subfields’ own options, such as `readonly`, aren’t checked in this case. Carry over existing values like a UUID, and give a new item its own.

#### Multiple Languages

With [i18n](https://sveltiacms.app/docs/i18n), the value is written in the language being previewed. The other languages follow the field’s [`i18n` option](https://sveltiacms.app/docs/i18n/fields), as they do when the user types in the Edit Pane: a value duplicated from the default language can only be changed there.

A few changes are rejected because they could mix up or overwrite translations:

- adding, removing or reordering the items of a List field that holds both translated values and values shared between languages
- replacing a whole duplicated List or Object field that has translatable subfields
- changing the keys of a KeyValue field with the `duplicate_keys` option in a language other than the default

### Examples

**HTM, JSX or `h()`**

Each example below comes in three versions:

- [HTM](https://sveltiacms.app/docs/api/react-components#using-htm), which runs in the browser as is and is the recommended way
- [JSX](https://sveltiacms.app/docs/api/react-components#using-jsx), which requires a build step to transpile it to JavaScript
- [`h()`](https://sveltiacms.app/docs/api/react-components#using-h), which is compatible with Netlify/Decap CMS

The HTM and JSX versions use the `data`, `renderField` and `getReference` props. The `h()` versions use the `entry`, `widgetFor`, `widgetsFor` and `fieldsMetaData` props, as Netlify/Decap CMS templates do.

The HTM versions use function components, while the others use class components. See [Writing React Components](https://sveltiacms.app/docs/api/react-components) for more details.

#### Basic Entry Preview

Display a simple blog post preview with a title and featured image:

```js HTM
const PostPreview = ({ data, renderField, getAsset }) => {
  const { image } = data;
  const imageAsset = image ? getAsset(image) : null;

  return html`
    <div style="padding: 20px; font-family: sans-serif">
      <h1>${data.title}</h1>
      ${
        imageAsset &&
        html`<img src=${imageAsset.url} alt="Featured" style="max-width: 100%; height: auto" />`
      }
      <div style="margin-top: 20px">${renderField('body')}</div>
    </div>
  `;
};

CMS.registerPreviewTemplate('posts', PostPreview);
```

```jsx JSX
export default class PostPreview extends React.Component {
  render() {
    const { data, renderField, getAsset } = this.props;
    const { image } = data;
    const imageAsset = image ? getAsset(image) : null;

    return (
      <div style={{ padding: '20px', fontFamily: 'sans-serif' }}>
        <h1>{data.title}</h1>
        {imageAsset && (
          <img src={imageAsset.url} alt="Featured" style={{ maxWidth: '100%', height: 'auto' }} />
        )}
        <div style={{ marginTop: '20px' }}>{renderField('body')}</div>
      </div>
    );
  }
}

CMS.registerPreviewTemplate('posts', PostPreview);
```

```js h()
const PostPreview = createClass({
  render: function () {
    const { entry, widgetFor, getAsset } = this.props;
    const image = entry.getIn(['data', 'image']);
    const imageAsset = image ? getAsset(image) : null;

    return h(
      'div',
      { style: { padding: '20px', fontFamily: 'sans-serif' } },
      h('h1', {}, entry.getIn(['data', 'title'])),
      imageAsset &&
        h('img', {
          src: imageAsset.url,
          alt: 'Featured',
          style: { maxWidth: '100%', height: 'auto' },
        }),
      h('div', { style: { marginTop: '20px' } }, widgetFor('body')),
    );
  },
});

CMS.registerPreviewTemplate('posts', PostPreview);
```

#### List Fields

Preview a collection entry with a list of authors:

```js HTM
const AuthorsPreview = ({ data, renderField }) => {
  return html`
    <div style="padding: 20px">
      <h2>Authors</h2>
      ${
        data.authors?.map(
          (author, index) => html`
            <div key=${index} style="margin-bottom: 20px; border-bottom: 1px solid #eee">
              <strong>${author.name}</strong>
              <p>${author.description}</p>
              ${renderField(`authors.${index}.description`)}
            </div>
          `,
        )
      }
    </div>
  `;
};

CMS.registerPreviewTemplate('team', AuthorsPreview);
```

```jsx JSX
export default class AuthorsPreview extends React.Component {
  render() {
    const { data, renderField } = this.props;

    return (
      <div style={{ padding: '20px' }}>
        <h2>Authors</h2>
        {data.authors?.map((author, index) => (
          <div key={index} style={{ marginBottom: '20px', borderBottom: '1px solid #eee' }}>
            <strong>{author.name}</strong>
            <p>{author.description}</p>
            {renderField(`authors.${index}.description`)}
          </div>
        ))}
      </div>
    );
  }
}

CMS.registerPreviewTemplate('team', AuthorsPreview);
```

```js h()
const AuthorsPreview = createClass({
  render: function () {
    const { widgetsFor } = this.props;
    const authors = widgetsFor('authors');

    return h(
      'div',
      { style: { padding: '20px' } },
      h('h2', {}, 'Authors'),
      Array.isArray(authors) &&
        authors.map(function (author, index) {
          return h(
            'div',
            { key: index, style: { marginBottom: '20px', borderBottom: '1px solid #eee' } },
            h('strong', {}, author.getIn(['data', 'name'])),
            h('p', {}, author.getIn(['data', 'description'])),
            author.getIn(['widgets', 'description']),
          );
        }),
    );
  },
});

CMS.registerPreviewTemplate('team', AuthorsPreview);
```

#### Object Fields

Preview settings stored as an object structure:

```js HTM
const SiteSettingsPreview = ({ data }) => {
  const settings = data.site_config ?? {};

  return html`
    <div style="padding: 20px; background-color: #f5f5f5; border-radius: 4px">
      <h2>${data.title}</h2>
      <dl>
        <dt>Posts per page:</dt>
        <dd>${settings.posts_per_page}</dd>

        <dt>Site tagline:</dt>
        <dd>${settings.tagline}</dd>

        <dt>Enable comments:</dt>
        <dd>${settings.enable_comments ? 'Yes' : 'No'}</dd>
      </dl>
    </div>
  `;
};

CMS.registerPreviewTemplate('settings', SiteSettingsPreview);
```

```jsx JSX
export default class SiteSettingsPreview extends React.Component {
  render() {
    const { data } = this.props;
    const settings = data.site_config ?? {};

    return (
      <div style={{ padding: '20px', backgroundColor: '#f5f5f5', borderRadius: '4px' }}>
        <h2>{data.title}</h2>
        <dl>
          <dt>Posts per page:</dt>
          <dd>{settings.posts_per_page}</dd>

          <dt>Site tagline:</dt>
          <dd>{settings.tagline}</dd>

          <dt>Enable comments:</dt>
          <dd>{settings.enable_comments ? 'Yes' : 'No'}</dd>
        </dl>
      </div>
    );
  }
}

CMS.registerPreviewTemplate('settings', SiteSettingsPreview);
```

```js h()
const SiteSettingsPreview = createClass({
  render: function () {
    const { entry, widgetsFor } = this.props;
    const settings = widgetsFor('site_config');

    return h(
      'div',
      { style: { padding: '20px', backgroundColor: '#f5f5f5', borderRadius: '4px' } },
      h('h2', {}, entry.getIn(['data', 'title'])),
      h(
        'dl',
        {},
        h('dt', {}, 'Posts per page:'),
        h('dd', {}, settings.getIn(['data', 'posts_per_page'])),

        h('dt', {}, 'Site tagline:'),
        h('dd', {}, settings.getIn(['data', 'tagline'])),

        h('dt', {}, 'Enable comments:'),
        h('dd', {}, settings.getIn(['data', 'enable_comments']) ? 'Yes' : 'No'),
      ),
    );
  },
});

CMS.registerPreviewTemplate('settings', SiteSettingsPreview);
```

#### Accessing Metadata & Relations

Display entry data with a related entry, using [`getReference`](#getting-referenced-entries), or `fieldsMetaData` in the `h()` version:

```js HTM
const ArticlePreview = ({ data, getReference, renderField }) => {
  const author = getReference('author');

  return html`
    <article style="padding: 20px; max-width: 600px">
      <h1>${data.title}</h1>

      ${
        author &&
        html`
          <div style="margin-bottom: 20px; font-style: italic; color: #666">
            By <strong>${author.name}</strong>
          </div>
        `
      }

      <div style="margin-top: 20px">${renderField('content')}</div>

      <footer style="margin-top: 40px; padding-top: 20px; border-top: 1px solid #eee">
        <small>Published: ${data.date}</small>
      </footer>
    </article>
  `;
};

CMS.registerPreviewTemplate('posts', ArticlePreview);
```

```jsx JSX
export default class ArticlePreview extends React.Component {
  render() {
    const { data, getReference, renderField } = this.props;
    const author = getReference('author');

    return (
      <article style={{ padding: '20px', maxWidth: '600px' }}>
        <h1>{data.title}</h1>

        {author && (
          <div style={{ marginBottom: '20px', fontStyle: 'italic', color: '#666' }}>
            By <strong>{author.name}</strong>
          </div>
        )}

        <div style={{ marginTop: '20px' }}>{renderField('content')}</div>

        <footer style={{ marginTop: '40px', paddingTop: '20px', borderTop: '1px solid #eee' }}>
          <small>Published: {data.date}</small>
        </footer>
      </article>
    );
  }
}

CMS.registerPreviewTemplate('posts', ArticlePreview);
```

```js h()
const ArticlePreview = createClass({
  render: function () {
    const { entry, fieldsMetaData, widgetFor } = this.props;
    const authorSlug = entry.getIn(['data', 'author']);
    const authorData = fieldsMetaData.getIn(['author', 'authors', authorSlug])?.toJS();

    return h(
      'article',
      { style: { padding: '20px', maxWidth: '600px' } },
      h('h1', {}, entry.getIn(['data', 'title'])),

      authorData &&
        h(
          'div',
          { style: { marginBottom: '20px', fontStyle: 'italic', color: '#666' } },
          'By ',
          h('strong', {}, authorData.name),
        ),

      h('div', { style: { marginTop: '20px' } }, widgetFor('content')),

      h(
        'footer',
        { style: { marginTop: '40px', paddingTop: '20px', borderTop: '1px solid #eee' } },
        h('small', {}, `Published: ${entry.getIn(['data', 'date'])}`),
      ),
    );
  },
});

CMS.registerPreviewTemplate('posts', ArticlePreview);
```

#### Using `getAsset`

Display multiple images from a gallery field with proper asset resolution:

```js HTM
const GalleryPreview = ({ data, getAsset }) => {
  const images = data.gallery ?? [];

  return html`
    <div style="padding: 20px">
      <h2>Image Gallery</h2>
      <div style="display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px">
        ${images.map((imagePath, index) => {
          const asset = getAsset(imagePath);

          return asset
            ? html`
                <img
                  key=${index}
                  src=${asset.url}
                  alt="Gallery image ${index + 1}"
                  style="width: 100%; height: auto; border-radius: 4px"
                />
              `
            : null;
        })}
      </div>
    </div>
  `;
};

CMS.registerPreviewTemplate('portfolio', GalleryPreview);
```

```jsx JSX
export default class GalleryPreview extends React.Component {
  render() {
    const { data, getAsset } = this.props;
    const images = data.gallery ?? [];

    return (
      <div style={{ padding: '20px' }}>
        <h2>Image Gallery</h2>
        <div style={{ display: 'grid', gridTemplateColumns: 'repeat(3, 1fr)', gap: '10px' }}>
          {images.map((imagePath, index) => {
            const asset = getAsset(imagePath);
            return asset ? (
              <img
                key={index}
                src={asset.url}
                alt={`Gallery image ${index + 1}`}
                style={{ width: '100%', height: 'auto', borderRadius: '4px' }}
              />
            ) : null;
          })}
        </div>
      </div>
    );
  }
}

CMS.registerPreviewTemplate('portfolio', GalleryPreview);
```

```js h()
const GalleryPreview = createClass({
  render: function () {
    const { entry, getAsset } = this.props;
    const images = entry.getIn(['data', 'gallery']) ?? [];

    return h(
      'div',
      { style: { padding: '20px' } },
      h('h2', {}, 'Image Gallery'),
      h(
        'div',
        { style: { display: 'grid', gridTemplateColumns: 'repeat(3, 1fr)', gap: '10px' } },
        images.map(function (imagePath, index) {
          const asset = getAsset(imagePath);
          return asset
            ? h('img', {
                key: index,
                src: asset.url,
                alt: `Gallery image ${index + 1}`,
                style: { width: '100%', height: 'auto', borderRadius: '4px' },
              })
            : null;
        }),
      ),
    );
  },
});

CMS.registerPreviewTemplate('portfolio', GalleryPreview);
```

#### Using `getCollection`

Display related entries from another collection:

```js HTM
const { useEffect, useState } = CMS.React;

const ProductPreview = ({ data, getCollection }) => {
  const [relatedProducts, setRelatedProducts] = useState([]);

  useEffect(() => {
    const relatedSlugs = data.related_products ?? [];

    // Fetch all products and filter for related ones
    getCollection('products').then((products) => {
      const related = products.filter((product) => {
        const slug = product.get('slug');
        return relatedSlugs.includes(slug);
      });
      setRelatedProducts(related);
    });
  }, []);

  return html`
    <div style="padding: 20px">
      <h1>${data.title}</h1>
      <p>${data.description}</p>

      ${
        relatedProducts.length > 0 &&
        html`
          <div style="margin-top: 30px; border-top: 1px solid #ddd; padding-top: 20px">
            <h3>Related Products</h3>
            <ul>
              ${relatedProducts.map(
                (product, index) => html`<li key=${index}>${product.getIn(['data', 'title'])}</li>`,
              )}
            </ul>
          </div>
        `
      }
    </div>
  `;
};

CMS.registerPreviewTemplate('products', ProductPreview);
```

```jsx JSX
export default class ProductPreview extends React.Component {
  constructor(props) {
    super(props);
    this.state = { relatedProducts: [] };
  }

  componentDidMount() {
    const { data, getCollection } = this.props;
    const relatedSlugs = data.related_products ?? [];

    // Fetch all products and filter for related ones
    getCollection('products').then((products) => {
      const related = products.filter((product) => {
        const slug = product.get('slug');
        return relatedSlugs.includes(slug);
      });
      this.setState({ relatedProducts: related });
    });
  }

  render() {
    const { data } = this.props;
    const { relatedProducts } = this.state;

    return (
      <div style={{ padding: '20px' }}>
        <h1>{data.title}</h1>
        <p>{data.description}</p>

        {relatedProducts.length > 0 && (
          <div style={{ marginTop: '30px', borderTop: '1px solid #ddd', paddingTop: '20px' }}>
            <h3>Related Products</h3>
            <ul>
              {relatedProducts.map((product, index) => (
                <li key={index}>{product.getIn(['data', 'title'])}</li>
              ))}
            </ul>
          </div>
        )}
      </div>
    );
  }
}

CMS.registerPreviewTemplate('products', ProductPreview);
```

```js h()
const ProductPreview = createClass({
  getInitialState: function () {
    return { relatedProducts: [] };
  },

  componentDidMount: function () {
    const { getCollection } = this.props;
    const relatedSlugs = this.props.entry.getIn(['data', 'related_products']) ?? [];

    getCollection('products').then((products) => {
      const related = products.filter(function (product) {
        const slug = product.get('slug');
        return relatedSlugs.includes(slug);
      });
      this.setState({ relatedProducts: related });
    });
  },

  render: function () {
    const { entry } = this.props;
    const { relatedProducts } = this.state;

    return h(
      'div',
      { style: { padding: '20px' } },
      h('h1', {}, entry.getIn(['data', 'title'])),
      h('p', {}, entry.getIn(['data', 'description'])),

      relatedProducts.length > 0 &&
        h(
          'div',
          { style: { marginTop: '30px', borderTop: '1px solid #ddd', paddingTop: '20px' } },
          h('h3', {}, 'Related Products'),
          h(
            'ul',
            {},
            relatedProducts.map(function (product, index) {
              return h('li', { key: index }, product.getIn(['data', 'title']));
            }),
          ),
        ),
    );
  },
});

CMS.registerPreviewTemplate('products', ProductPreview);
```

#### Using a Template Engine

If you’d rather write the markup in a template language such as [LiquidJS](https://liquidjs.com/), register a small component that passes `data` to the engine and displays the resulting HTML:

```js
import { Liquid } from 'liquidjs';

// Escape all output
const engine = new Liquid({ outputEscape: 'escape' });

const template = `
  <article>
    <h1>{{ title }}</h1>
    <ul>
      {% for author in authors %}
        <li>{{ author.name }}</li>
      {% endfor %}
    </ul>
  </article>
`;

const PostPreview = ({ data }) => {
  const __html = engine.parseAndRenderSync(template, data);

  return html`<div dangerouslySetInnerHTML=${{ __html }} />`;
};

CMS.registerPreviewTemplate('posts', PostPreview);
```

**Escape the Output**

Entry content inserted with `dangerouslySetInnerHTML` can run scripts, which is a cross-site scripting (XSS) risk. LiquidJS doesn’t escape output by default, so set the [`outputEscape`](https://liquidjs.com/tutorials/escaping.html) option as shown, and only use the `raw` filter on content you trust. Escaping doesn’t check URLs, so take care with values used in attributes such as `href`, which could hold a `javascript:` link.

This approach has some limits:

- You can’t use `renderField` inside the template string, as it returns a React element rather than HTML.
- Templates from your site generator that rely on its own data, tags or filters won’t work as is.

#### Using Other Frameworks

The registered component must be a React component, but it can mount a component written in another framework into the preview document. These examples wrap a [Svelte 5](https://svelte.dev/) or [Vue 3](https://vuejs.org/) component, updating its props in place on each render instead of remounting it.

- Keep the Svelte wrapper in a `.svelte.js` file so the `$state` rune compiles.
- The Vue wrapper renders the component from a render function so that changes to the reactive props are picked up. The `rootProps` argument of `createApp()` is not reactive.

See [Styling the Preview](#styling-the-preview) for how to get the component’s CSS into the preview.

```js Svelte
import { mount, unmount } from 'svelte';
import NewsletterPreview from './newsletter-preview.svelte';

const NewsletterPreviewWrapper = createClass({
  componentDidMount: function () {
    const { document, entry, getAsset } = this.props;

    // `$state` can only initialize a variable, not an object property
    const svelteProps = $state({ entry, getAsset });

    this.svelteProps = svelteProps;
    // Mount into the preview iframe’s document, not the global `document`
    this.svelteComponent = mount(NewsletterPreview, {
      target: document.body,
      props: svelteProps,
    });
  },

  componentDidUpdate: function () {
    const { entry, getAsset } = this.props;

    Object.assign(this.svelteProps, { entry, getAsset });
  },

  componentWillUnmount: function () {
    unmount(this.svelteComponent);
  },

  render: function () {
    // Svelte renders directly into the document, so React has nothing to render
    return null;
  },
});

CMS.registerPreviewTemplate('newsletters', NewsletterPreviewWrapper);
```

```js Vue
import { createApp, h, reactive } from 'vue';
import NewsletterPreview from './NewsletterPreview.vue';

const NewsletterPreviewWrapper = createClass({
  componentDidMount: function () {
    const { document, entry, getAsset } = this.props;

    this.vueProps = reactive({ entry, getAsset });
    this.vueApp = createApp({ render: () => h(NewsletterPreview, this.vueProps) });
    // Mount into the preview iframe’s document, not the global `document`
    this.vueApp.mount(document.body);
  },

  componentDidUpdate: function () {
    const { entry, getAsset } = this.props;

    Object.assign(this.vueProps, { entry, getAsset });
  },

  componentWillUnmount: function () {
    this.vueApp.unmount();
  },

  render: function () {
    // Vue renders directly into the document, so React has nothing to render
    return null;
  },
});

CMS.registerPreviewTemplate('newsletters', NewsletterPreviewWrapper);
```

### Showcase

Real-world examples of custom preview templates can be found in our [showcase](https://sveltiacms.app/showcase?feature=preview-templates).

Source: https://sveltiacms.app/docs/api/preview-templates

---

## Custom Preview Styles

Sveltia CMS comes with built-in styles for the Preview Pane. You can also register your own preview styles to make the preview look like your site. Users can then [preview entries at different screen sizes](https://sveltiacms.app/docs/ui/content-editor/previews#previewing-at-different-screen-sizes) to check your responsive styles.

### Overview

To register a custom preview style, use the `registerPreviewStyle` method on the [`CMS` object](https://sveltiacms.app/docs/api#accessing-the-cms-object):

```js
CMS.registerPreviewStyle(filePath);
```

```js
CMS.registerPreviewStyle(cssString, { raw: true });
```

You can provide either the path to a CSS file or a raw CSS string. For a raw CSS string, set the `raw` option to `true`.

#### Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `filePath` | string | — | The path to the CSS file containing the custom styles. Use this or `cssString`. This file should be accessible from the CMS admin interface. It can be a relative path, which is resolved against the current page URL, or an absolute URL. |
| `cssString` | string | — | A string containing the raw CSS styles to be applied to the Preview Pane. Use this or `filePath`. |
| `options` | object | — | An options object that can contain the properties below. |

The `options` object can contain the following properties:

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `raw` | boolean | `false` | Set this to `true` if you are providing a raw CSS string. |
| `collection` | string | — | The name of the collection whose entries the style applies to. Use `_singletons` for [singletons](https://sveltiacms.app/docs/collections/singletons#referencing-singleton-files). If omitted, the style applies to all collections. |
| `file` | string | — | The name of the file the style applies to, in the file collection or singleton collection given with the `collection` option. If omitted, the style applies to all the files in the collection. This option requires `collection`. |

The function throws a `TypeError` if a parameter is invalid, e.g. if `filePath` is not a valid URL or file path, or if `file` is given without `collection`.

### Examples

#### Registering a Preview Style from a File

To register a preview style from a CSS file, simply provide the file path as an argument to the `registerPreviewStyle` function.

```js
CMS.registerPreviewStyle('/path/to/your/custom-style.css');
```

#### Registering a Preview Style from a Raw CSS String

You can also register a preview style by providing a raw CSS string. Make sure to set the `raw` option to `true` in the options object.

```js JavaScript
const customCSS = `
  body {
    background-color: lightgoldenrodyellow;
  }
`;

CMS.registerPreviewStyle(customCSS, { raw: true });
```

#### Registering Multiple Preview Styles

You can register multiple preview styles by calling the `registerPreviewStyle` function multiple times. The styles will be applied in the order they were registered.

```js
CMS.registerPreviewStyle('/path/to/first-style.css');
CMS.registerPreviewStyle('/path/to/second-style.css');
```

This allows you to layer styles and create complex customizations for the entry preview.

#### Applying Preview Styles to Specific Collections or Files

By default, a preview style applies to the entries of all collections. To apply it to the entries of a specific collection only, use the `collection` option. To apply it to a specific file in a [file collection](https://sveltiacms.app/docs/collections/files) or a [singleton](https://sveltiacms.app/docs/collections/singletons), use the `file` option along with `collection`.

```js
// All entries
CMS.registerPreviewStyle('/path/to/common-style.css');
// Entries in the `posts` entry collection
CMS.registerPreviewStyle('/path/to/post-style.css', { collection: 'posts' });
// The `about` file in the `pages` file collection
CMS.registerPreviewStyle('/path/to/about-style.css', { collection: 'pages', file: 'about' });
// The `home` singleton
CMS.registerPreviewStyle('/path/to/home-style.css', { collection: '_singletons', file: 'home' });
```

The styles that apply to an entry are combined in the order they were registered. In this example, the preview of the `about` file uses both `common-style.css` and `about-style.css`. An entry that no preview style applies to is previewed with the built-in styles only.

### Styling Specific Fields

The default preview marks each field with three attributes that identify it, which your preview styles can use to target specific fields:

- `data-field-type`: The field’s type, i.e. its `widget` option, e.g. `string`, `markdown` or the name of a [custom field type](https://sveltiacms.app/docs/api/field-types).
- `data-key-path`: The field’s key path. For example, `title` for a top-level field, `details.author` for a field in an Object field or `sections.0.heading` for a subfield of the first item in a List field.
- `data-typed-key-path`: The same path with every List item index replaced with an asterisk, e.g. `sections.*.heading`. One selector then matches the subfield in all the items. For a List or Object field with [variable types](https://sveltiacms.app/docs/fields/list#variable-type), the type name follows in angle brackets, e.g. `blocks.*<image>.src`.

```css
[data-key-path='title'] p {
  font-size: 2em;
}

[data-typed-key-path='sections.*.body'] p {
  font-family: serif;
}

[data-field-type='markdown'] {
  line-height: 1.8;
}
```

A [custom preview template](https://sveltiacms.app/docs/api/preview-templates#linking-to-the-edit-pane) has these attributes only where it adds them itself, apart from the field previews that `widgetFor` and `widgetsFor` return.

The field under the pointer is shaded to show which one a click would highlight in the Edit Pane. See [Showing Linked Elements](https://sveltiacms.app/docs/api/preview-templates#showing-linked-elements) to restyle the shading.

The fields in the Edit Pane have the same attributes, so you can also style them with CSS on your admin page. Once a preview style applies to the entry, the preview is rendered in an iframe. Your admin page styles then don’t affect the preview, and your preview styles don’t affect the Edit Pane.

The attributes are primarily for internal use. The rest of the markup, such as class names and element structure, may change in any release, so keep your selectors as simple as possible.

**Why “key path”?**

The term comes from the [IndexedDB API](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API/Basic_Terminology#key_path), where a key path is a dot-separated path to a value in an object. Sveltia CMS handles entry data as a flattened object keyed by these paths, so the term is used throughout the app and its API, e.g. in the `widgetFor` prop of a [custom preview template](https://sveltiacms.app/docs/api/preview-templates#component-props).

### Overriding the Built-In Styles

Along with your preview styles, the default preview keeps the basic look of the built-in field previews:

- the borders around objects and list items
- the borders of KeyValue tables and the padding of their body cells
- the background of Code and Map field values
- the small, lighter field labels
- the large, bold text of a top-level field named `title`

The colors are based on your text color, so they work with both light and dark designs, whichever theme the user has selected in the CMS.

These styles are in a [cascade layer](https://developer.mozilla.org/en-US/docs/Web/CSS/@layer) that comes before your styles, so any rule of yours overrides them, however simple its selector is:

```css
h4 {
  color: darkgreen;
}

td {
  padding: 4px;
}
```

A CSS reset overrides them too. For example, `* { border: 0; }` also removes the borders around list items.

Everything else, such as the font, text color and background of the page, is left to your styles. The built-in look isn’t added to a [custom preview template](https://sveltiacms.app/docs/api/preview-templates), even for the field previews that `widgetFor` and `widgetsFor` return.

### Showcase

Real-world examples of custom preview styles can be found in our [showcase](https://sveltiacms.app/showcase?feature=preview-styles).

Source: https://sveltiacms.app/docs/api/preview-styles

---

## Customization

Sveltia CMS offers various customization options to tailor the admin interface and functionality to your specific needs. This guide provides an overview of the available customization features in Sveltia CMS.

### Site URL

The `site_url` configuration option allows you to specify the URL of the published site. It’s used for:

- the link to the live site in the admin interface
- entry preview links generated with the [`preview_path`](https://sveltiacms.app/docs/collections/entries/previews) option
- public asset URLs
- [pre-built asset thumbnails](https://sveltiacms.app/docs/media/internal/thumbnails) given as a path

If omitted, it defaults to the origin of the CMS page (`location.origin`). It must be an absolute URL.

To link the admin interface to a different URL than the one used for previews and assets, use the [`display_url`](#display-url) option.

```yaml YAML
site_url: https://example.com
```

```toml TOML
site_url = "https://example.com"
```

```json JSON
{
  "site_url": "https://example.com"
}
```

```js JavaScript
{
  site_url: 'https://example.com',
}
```

### Display URL

The `display_url` configuration option allows you to specify the URL opened by the link to the live site in the admin interface. That link is available in the account menu and on the custom logo in the application header. Unlike `site_url`, it doesn’t affect preview links or asset URLs. If omitted, it defaults to the `site_url` option value.

The value can be an absolute URL or a path relative to the CMS origin.

```yaml YAML
site_url: https://example.com
display_url: https://www.example.com/blog/
```

```toml TOML
site_url = "https://example.com"
display_url = "https://www.example.com/blog/"
```

```json JSON
{
  "site_url": "https://example.com",
  "display_url": "https://www.example.com/blog/"
}
```

```js JavaScript
{
  site_url: 'https://example.com',
  display_url: 'https://www.example.com/blog/',
}
```

### Logout Redirect URL

The `logout_redirect_url` configuration option allows you to specify a custom URL to which users will be redirected after they log out of the Sveltia CMS admin interface. This can be useful for directing users back to the main website or a specific landing page. If omitted, users stay on the CMS sign-in page after logging out.

```yaml YAML
logout_redirect_url: https://example.com/logged-out
```

```toml TOML
logout_redirect_url = "https://example.com/logged-out"
```

```json JSON
{
  "logout_redirect_url": "https://example.com/logged-out"
}
```

```js JavaScript
{
  logout_redirect_url: 'https://example.com/logged-out',
}
```

### Branding

You can replace the title and logo of the admin interface with your own, and change its colors, fonts and corners to match your brand. See [Branding](https://sveltiacms.app/docs/customization/branding) for details.

### Styling Fields

Every field in the Edit Pane has the `data-field-type`, `data-key-path` and `data-typed-key-path` attributes, so you can style specific fields with CSS on your admin page:

```html
<style>
  [data-key-path='title'] input {
    font-size: 1.5em;
  }
</style>
```

The default Preview Pane marks each field with the same attributes. See [Styling Specific Fields](https://sveltiacms.app/docs/api/preview-styles#styling-specific-fields) for what the attributes contain and how to style the preview.

### Custom Mount Element

Sveltia CMS mounts the admin interface to the `<body>` element by default. However, you can specify a custom mount element by adding a `<div>` with a specific ID in your HTML. This way, you can embed the CMS admin interface within a specific section of your webpage, with a navigation bar or other content alongside the CMS.

The ID of the custom mount element is `nc-root`.

```html
<div id="nc-root"></div>
```

Make sure to properly style the custom mount element to ensure the CMS interface displays correctly within your layout. You may need to set dimensions, overflow properties or other CSS styles depending on your design requirements. Otherwise, the admin interface may not render as expected.

Sveltia CMS will automatically detect the presence of the `nc-root` element and mount the admin interface there instead of the default `<body>` element.

**Tip**

`nc-root` is short for “Netlify CMS Root,” a naming convention carried over from Netlify/Decap CMS to maintain familiarity for users transitioning between the two systems.

### JavaScript API

Sveltia CMS offers a comprehensive API that enables developers to extend and customize its features. You can register custom field types, preview templates, editor components and more to enhance the content management experience.

For detailed information on how to use the API, please refer to the [JavaScript API guide](https://sveltiacms.app/docs/api).

### Sveltia CMS Additions

[Sveltia CMS Additions](https://sveltiacms.app/docs/additions) provides additional features, primarily for multi-user scenarios, including user management, entry locks and shared credentials. These features are useful for teams working collaboratively on content, as they ensure that users can manage their access and contributions effectively.

### Modifying Source Code

Sveltia CMS is an open source project licensed under the [MIT License](https://choosealicense.com/licenses/mit/), and its source code is available on [GitHub](https://github.com/sveltia/sveltia-cms). Advanced users and developers can fork the repository and modify the source code to implement custom features or changes that are not available through the standard customization options.

However, please note that our source code is under active development with significant refactoring and improvements happening regularly. We also plan to reevaluate the UI framework, currently [Svelte](https://svelte.dev/), at some point. Direct modifications to the source code may lead to compatibility issues with future updates.

Source: https://sveltiacms.app/docs/customization

---

## Branding

You can give Sveltia CMS your own title, logo, favicon, colors and fonts. They apply to everyone who uses the CMS, starting from the sign-in page.

This isn’t a white-label solution, so the Sveltia CMS name remains visible in some places. With a custom title, a small “Powered by Sveltia CMS” label also appears in the footer of the sign-in page.

**Using a Private Configuration File**

If you use a [private configuration file](https://sveltiacms.app/docs/config-basics/private), put the options on this page in the public one. Otherwise, the sign-in page shows the default title, logo, favicon and theme.

### Application Title

The `app_title` option replaces the default “Sveltia CMS” title on the sign-in page and in the browser tab. It’s also the name of the app when it’s [installed](https://sveltiacms.app/docs/ui#installing-as-an-app). Use your company name, for example, or a title that describes the site.

```yaml YAML
app_title: Acme Inc. Site Admin
```

```toml TOML
app_title = "Acme Inc. Site Admin"
```

```json JSON
{
  "app_title": "Acme Inc. Site Admin"
}
```

```js JavaScript
{
  app_title: 'Acme Inc. Site Admin',
}
```

### Logo

The `logo` option replaces the Sveltia CMS logo with your own. It accepts an object with the following properties:

| Property | Default | Description |
| --- | --- | --- |
| `src` | The Sveltia CMS logo | The URL or path of your logo image. |
| `show_in_header` | `true` | Whether to display the logo in the header. It has no effect without a custom logo. |

Configuration example:

```yaml YAML
logo:
  src: /path/to/your/logo.png
  show_in_header: true
```

```toml TOML
[logo]
src = "/path/to/your/logo.png"
show_in_header = true
```

```json JSON
{
  "logo": {
    "src": "/path/to/your/logo.png",
    "show_in_header": true
  }
}
```

```js JavaScript
{
  logo: {
    src: '/path/to/your/logo.png',
    show_in_header: true,
  },
}
```

The older `logo_url` option is deprecated. It still works if `logo.src` is omitted, but use `logo.src` instead.

**Breaking change from Netlify/Decap CMS**

In Sveltia CMS, the `show_in_header` option defaults to `true`, so your logo appears in the header without extra configuration. In Decap CMS, the logo is shown in the header only when the option is explicitly set to `true`. To hide the logo from the header, set `show_in_header` to `false`.

#### Where the Logo Appears

- Sign-in page
- Header of the admin interface, unless `show_in_header` is `false`
- Browser tab (favicon), unless the [`favicon`](#favicon) option is set
- Application icon when [installed as an app](https://sveltiacms.app/docs/ui#installing-as-an-app) on desktop and mobile devices

#### Logo Image Requirements

- Use a raster (PNG, WebP or JPEG) or vector (SVG) image.
- A square image works best. The recommended size is 512 × 512 pixels, and it’s scaled down to fit the interface.
- A transparent background is recommended, especially for users of the dark theme.

### Favicon

The `favicon` option sets the icon shown in the browser tab, which is the [logo](#logo) by default. Use it if your logo is too detailed to read at a small size. It accepts the URL or absolute path of an image, such as your site’s own favicon.

```yaml YAML
favicon: /favicon.ico
```

```toml TOML
favicon = "/favicon.ico"
```

```json JSON
{
  "favicon": "/favicon.ico"
}
```

```js JavaScript
{
  favicon: '/favicon.ico',
}
```

This option only changes the browser tab. The icon of the [installed app](https://sveltiacms.app/docs/ui#installing-as-an-app) is still made from the logo.

### Theme

The `theme` option changes the colors, fonts and corners of the admin interface. It accepts an object with the following options, all of which are optional:

| Option | Default | Description |
| --- | --- | --- |
| `colors` | — | The [colors](#colors) of the interface. |
| `fonts` | — | The [fonts](#fonts) of the interface. |
| `border_radius` | `4` (`5` on touch devices) | How round the corners of buttons, fields, menus and dialogs are, as a number of pixels without a unit. Use `0` for square corners. |

Configuration example:

```yaml YAML
theme:
  colors:
    accent: '#7c3aed'
    neutral: '#78716c'
    background: '#1e1b4b'
  fonts:
    body: Inter
    heading: Georgia, serif
    monospace: JetBrains Mono
  border_radius: 8
```

```toml TOML
[theme]
border_radius = 8

[theme.colors]
accent = "#7c3aed"
neutral = "#78716c"
background = "#1e1b4b"

[theme.fonts]
body = "Inter"
heading = "Georgia, serif"
monospace = "JetBrains Mono"
```

```json JSON
{
  "theme": {
    "colors": {
      "accent": "#7c3aed",
      "neutral": "#78716c",
      "background": "#1e1b4b"
    },
    "fonts": {
      "body": "Inter",
      "heading": "Georgia, serif",
      "monospace": "JetBrains Mono"
    },
    "border_radius": 8
  }
}
```

```js JavaScript
{
  theme: {
    colors: {
      accent: '#7c3aed',
      neutral: '#78716c',
      background: '#1e1b4b',
    },
    fonts: {
      body: 'Inter',
      heading: 'Georgia, serif',
      monospace: 'JetBrains Mono',
    },
    border_radius: 8,
  },
}
```

If a color or font isn’t valid, e.g. because of a typo, the default is used instead and a warning is shown in the browser console.

#### Colors

| Option | Default | Description |
| --- | --- | --- |
| `accent` | Blue | The color of primary buttons, links, selected controls and so on. |
| `neutral` | Slightly blue | The tint of the grays used for text, backgrounds and borders. Only its hue and saturation matter, and the saturation is limited to 15%, so even a vivid color gives a subtle tint. |
| `background` | A shade of gray | The color behind the header, the sidebar and the sign-in page. The page content keeps its own background. The title bar of the browser or the installed app has this color as well, if the browser supports it. |

Each color can be in any CSS format, such as `#7c3aed` or `rgb(124 58 237)`. Use opaque colors, because transparency isn’t taken into account when the text color is chosen.

The CMS derives the other colors from these and keeps enough contrast for the text to be readable. For example, the label of a primary button is black or white, whichever is easier to read on the accent color.

With a custom background, the primary buttons placed directly on it, such as **Save** in the header, are black or white instead of the accent color, which could be hard to see there.

**Warning**

In YAML, put hex colors in quotes. Otherwise, `#` starts a comment, the option is left without a value and the CMS shows a configuration error.

##### Light and Dark Themes

A color applies to both the light and dark [themes](https://sveltiacms.app/docs/ui#themes). To use a different color in each, set an object with the `light` and `dark` options instead. Both are required.

```yaml YAML
theme:
  colors:
    accent:
      light: '#7c3aed'
      dark: '#a78bfa'
```

```toml TOML
[theme.colors.accent]
light = "#7c3aed"
dark = "#a78bfa"
```

```json JSON
{
  "theme": {
    "colors": {
      "accent": {
        "light": "#7c3aed",
        "dark": "#a78bfa"
      }
    }
  }
}
```

```js JavaScript
{
  theme: {
    colors: {
      accent: {
        light: '#7c3aed',
        dark: '#a78bfa',
      },
    },
  },
}
```

#### Fonts

| Option | Default | Description |
| --- | --- | --- |
| `body` | Source Sans 3 | The fonts used throughout the interface. |
| `heading` | The `body` value | The fonts used for headings. |
| `monospace` | Noto Sans Mono | The fonts used for code. |

Each option is a font name, or a list of them separated by commas, as in the CSS `font-family` property. If none of the fonts is available, the default is used. A generic name like `sans-serif` is always available, so leave it out if you’d rather fall back to the default.

The CMS doesn’t load custom fonts for you. Unless every user has them installed, load them on your admin page, e.g. with a link to a style sheet:

```html
<link rel="stylesheet" href="/fonts/inter.css" />
```

If your site has a [Content Security Policy](https://sveltiacms.app/docs/security/csp), make sure it allows the style sheet and the font files.

Source: https://sveltiacms.app/docs/customization/branding
