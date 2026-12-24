# JavaScript API: Editor Syntaxes and Markdown Rendering

Editor syntaxes for template code such as shortcodes, and how to render Markdown in previews. For custom editor components, see `api-editor-components.md`.

Generated from the Sveltia CMS documentation. Do not edit by hand.

## Editor Syntaxes

Many static site generators let you write template code in Markdown, such as [Hugo shortcodes](https://gohugo.io/content-management/shortcodes/) or [Liquid tags](https://shopify.github.io/liquid/). The rich text editor doesn’t know that code, so it may escape or reformat it.

With `CMS.registerEditorSyntax()`, you can tell the editor where that code starts and ends. It’s then handled like [MDX](https://sveltiacms.app/docs/mdx), which is built in:

- the code is shown as source in the rich text mode, where it can be removed but not edited
- it’s saved as written
- a warning is shown if a tag isn’t closed
- its tags can be edited with [forms](#editing-tags-with-forms)

### Using a Syntax

Register the syntax with a name, then set the [`format`](https://sveltiacms.app/docs/fields/richtext#format) option of a RichText field to that name:

```yaml YAML
- name: body
  label: Body
  widget: richtext
  format: shortcodes
```

```toml TOML
[[fields]]
name = "body"
label = "Body"
widget = "richtext"
format = "shortcodes"
```

```json JSON
{
  "fields": [
    {
      "name": "body",
      "label": "Body",
      "widget": "richtext",
      "format": "shortcodes"
    }
  ]
}
```

```js JavaScript
{
  fields: [
    {
      name: "body",
      label: "Body",
      widget: "richtext",
      format: "shortcodes",
    },
  ],
}
```

To use it in every RichText field, set the option in the [global field defaults](https://sveltiacms.app/docs/fields/richtext#global-field-defaults).

You can register a syntax at any time before the field is shown. A field whose `format` isn’t registered is edited as plain Markdown, and the browser console says so.

The names `markdown`, `mdx`, `html`, `hugo`, `mdsvex` and `liquid` are reserved.

### Registering a Syntax

This example reads shortcodes in the style of Hugo, such as `{{< video "abc" >}}`, along with paired ones like `{{< note >}}…{{< /note >}}`. It’s shortened for clarity, so test it with your own content before relying on it:

```js
const PAIRED = ['note'];
const TAG = /\{\{<\s*(\/)?([\w-]+)((?:"(?:\\.|[^"\\\n])*"|(?!\}\})[^"])*?)\s*>\}\}/y;
const ARGUMENT = /\s*(?:(\w+)=)?("(?:\\.|[^"\\\n])*"|-?\d+\b)/y;

CMS.registerEditorSyntax('shortcodes', {
  label: 'Shortcode',
  startCharacters: '{',
  escapeCharacters: '{',
  allowSplitTags: true,

  readToken: (text, index) => {
    if (!text.startsWith('{{', index)) {
      return null;
    }

    TAG.lastIndex = index;

    const [source, isClose, name] = TAG.exec(text) ?? [];

    if (!source) {
      return undefined;
    }

    return {
      type: 'tag',
      start: index,
      end: index + source.length,
      name,
      kind: isClose ? 'close' : PAIRED.includes(name) ? 'open' : 'self-closing',
    };
  },

  formatTag: (name, kind) => `{{< ${kind === 'close' ? '/' : ''}${name} >}}`,
});
```

#### Properties

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `startCharacters` | string | Required | The characters a piece of code can start with, such as `<{`. |
| `readToken` | function | Required | Reads the code at an index of the text. It receives the text, the index and `{ isBlockStart }`, which is `true` at the start of a block. See below for what it returns. |
| `label` | string | The registered name | The name shown in messages. |
| `escapeCharacters` | string | — | Characters that are escaped with a backslash when an editor types them as text. |
| `escape` | function | — | Escapes what a backslash can’t. It receives the Markdown of a piece of text that has a start or escape character, and returns it escaped. |
| `formatTag` | function | — | Returns a tag as shown in warnings, from its name, `open` or `close`, and variant. |
| `hasHtml` | boolean | `true` | Whether a `<` in the Markdown can start HTML. |
| `allowSplitTags` | boolean | `false` | Whether an opening tag and its closing tag can be in different paragraphs. |
| `readsLinkDestinations` | boolean | `false` | Whether a link or an image can have code as its destination, such as `[Guide]({{< ref "guide.md" >}})`. |
| `extensions` | array | — | File extensions, without a dot, whose body gets the syntax without the `format` option, such as `['svx']`. Data file extensions such as `yaml` can’t be used. |
| `onInsertComponent` | function | — | Adds what a component needs to the field. See [Adding Statements](#adding-statements). |
| `tags` | object | — | How to read and write a tag. See [Editing Tags with Forms](#editing-tags-with-forms). |

The `readToken` function returns one of:

- a token, as described below
- `null` if there is no code at the index
- `undefined` if there is code that can’t be read, such as a tag without its closing bracket. The field can then only be edited in the raw mode. Throwing an error has the same effect.

A token is an object with the following properties:

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | string | Required | `statement` for a block such as an `import` line, `expression` for inline code, `comment` or `tag`. |
| `start` | number | Required | The index of the first character, which must be the one passed to `readToken`. |
| `end` | number | Required | The index after the last character. |
| `name` | string | — | The name of a tag. |
| `kind` | string | — | `open`, `close` or `self-closing`, for a tag. |
| `variant` | string | — | The form of a tag, if the syntax has more than one, such as `<` and `%` in Hugo. |

Code within code blocks and inline code isn’t read.

### Editing Tags with Forms

Add a `tags` object to the syntax to let [custom editor components](https://sveltiacms.app/docs/api/editor-components) read and write its tags:

- `read(source)` returns `{ name, kind, attributes, content, variant }` for a whole element, or `undefined` if it can’t be edited. `kind` is `open` for an element with a closing tag, or `self-closing`. A parameter without a name is keyed by its position, starting with `0`. `content` is the source between the tags.
- `write({ name, attributes, children, inline, variant })` returns the source.
- `escapeContent(text, { inline })` and `unescapeContent(text)` are optional, for content edited as plain text.

For the example above, the object looks like this:

```js
const tags = {
  read: (source) => {
    TAG.lastIndex = 0;

    const [open, isClose, name, args] = TAG.exec(source) ?? [];

    if (!open || isClose) {
      return undefined;
    }

    const attributes = {};
    let index = 0;
    let position = 0;

    while (args.slice(index).trim()) {
      ARGUMENT.lastIndex = index;

      const [match, key, value] = ARGUMENT.exec(args) ?? [];

      if (!match) {
        return undefined;
      }

      attributes[key ?? position] = JSON.parse(value);
      position += key ? 0 : 1;
      index += match.length;
    }

    if (open === source) {
      return { name, kind: 'self-closing', attributes };
    }

    const close = `{{< /${name} >}}`;

    return source.endsWith(close)
      ? { name, kind: 'open', attributes, content: source.slice(open.length, -close.length) }
      : undefined;
  },

  write: ({ name, attributes, children, inline }) => {
    const args = Object.entries(attributes)
      .filter(([, value]) => value !== undefined)
      .map(([key, value]) => (/^\d+$/.test(key) ? '' : `${key}=`) + JSON.stringify(value));

    const open = `{{< ${[name, ...args].join(' ')} >}}`;
    const close = `{{< /${name} >}}`;

    if (!children) {
      return PAIRED.includes(name) ? `${open}${close}` : open;
    }

    return inline ? `${open}${children}${close}` : `${open}\n${children}\n${close}`;
  },
};
```

Then register a component with the `tag` property in place of `pattern`, `fromBlock` and `toBlock`. Each field is an attribute with the same name, and a field named `children` is the content between the tags:

```js
CMS.registerEditorComponent({
  id: 'video',
  label: 'Video',
  tag: { syntax: 'shortcodes', name: 'video', positional: ['id'] },
  fields: [{ name: 'id', label: 'Video ID' }],
});
```

The `tag` object has the following properties:

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `syntax` | string | Required | The name of the syntax. The component is only offered in fields with that syntax. |
| `name` | string | Required | The name of the tag. |
| `inline` | boolean | `false` | Whether the tag is part of a line of text. |
| `variant` | string | — | The form a new tag is written in. A tag already in the content keeps its own. Set it for a syntax whose `read` always returns a variant, or its tags can’t be opened as forms. |
| `positional` | array | — | Names of the fields written as parameters without a name, in their order. It can’t be used with `mdx`. |

A tag opens as a form only if all of it can be edited there. Otherwise it stays as code, so nothing is lost. A component can contain other components, including another instance of itself.

A tag you haven’t edited is saved as written. If you only change its content, its opening tag is kept.

### Adding Statements

Some components need a statement in the field, like an `import` line. The `onInsertComponent` function is called when a component is inserted into a multi-line field. It receives the `component` definition and `statements`, the source of each `statement` block at the top level of the field.

Return the source of every block there should be, or `undefined` to change nothing. The blocks are matched by position, so keep the existing ones in order and add new ones at the end:

```js
onInsertComponent: ({ component, statements }) => {
  const statement = '{{ use note }}';

  if (component.tag?.name !== 'note' || statements.includes(statement)) {
    return undefined;
  }

  return [...statements, statement];
},
```

For this to work, `readToken` has to return a `statement` token for such a line, only at the start of a block. For the example above, add `{ isBlockStart }` as the third parameter of `readToken`, then add this before `TAG.lastIndex = index`:

```js
const statement = /\{\{ use [\w-]+ \}\}/y;

statement.lastIndex = index;

if (isBlockStart && statement.test(text)) {
  return { type: 'statement', start: index, end: statement.lastIndex };
}
```

Undoing the insertion removes the statement too.

### Errors

If `escape`, a `tags` function or `onInsertComponent` throws an error, it’s logged to the browser console, and the rest of the field keeps working:

- a tag that can’t be read stays as code
- text that `escape` fails on only gets the backslashes of `escapeCharacters`
- an edited component that can’t be written keeps its old source
- a component whose statements can’t be added is still inserted

A newly inserted component that can’t be written has no old source, so it’s left out of the saved file.

### Preview

The Preview Pane doesn’t run any code. Statements and comments are hidden, and tags and expressions are shown as code, or as `#` in the destination of a link or an image. Use the `toPreview` option of a [component](https://sveltiacms.app/docs/api/editor-components#preview-output) to show what it looks like.

Source: https://sveltiacms.app/docs/api/editor-syntaxes

---

## Rendering Markdown

The value of a [RichText](https://sveltiacms.app/docs/fields/richtext) or [Markdown](https://sveltiacms.app/docs/fields/markdown) field is a Markdown string. You may render such a value yourself, for example in:

- a [Custom Preview Template](https://sveltiacms.app/docs/api/preview-templates)
- the [preview output](https://sveltiacms.app/docs/api/editor-components#preview-output) of a [Custom Editor Component](https://sveltiacms.app/docs/api/editor-components)
- a [Custom Field Type](https://sveltiacms.app/docs/api/field-types)

In that case, the string is used as is, so text like `**bold**` appears verbatim unless you convert it to HTML.

### Overview

Sveltia CMS offers two ways to do that. Both are available as soon as the CMS is loaded, whether you use the CDN build or the npm package. No additional dependency is necessary:

- `CMS.renderRichText()` renders the value into a DOM element you provide, exactly like the built-in Preview Pane — custom editor components, images and sanitization included. Use it whenever you have an element to render into.
- `marked` and `DOMPurify` are the parser and sanitizer the CMS uses internally, exposed on the `window` object. Use them when you need an HTML string, such as for a React component.

### Using `renderRichText`

The `CMS.renderRichText()` method renders a Markdown string into a DOM element you provide, using the same pipeline as the Preview Pane of a RichText field:

- Custom editor components are rendered with their own `toPreview` output, including components nested in the value, recursively
- Markdown is parsed into HTML, with a single line break becoming a `<br>`
- Code blocks are syntax-highlighted
- Internal image paths are replaced with blob URLs, so uploaded images appear in the preview
- The resulting HTML is sanitized

It takes the target element, the Markdown string and an optional options object. It returns a function that removes the rendered content and destroys any component previews within it:

```js
const destroy = CMS.renderRichText(element, markdown, options);
```

The content is rendered asynchronously. The target element doesn’t have to be attached to the document yet when you call the method. For example, it can be an element created in `toPreview` that the CMS inserts into the Preview Pane afterwards.

The `options` object accepts the following property:

- `fieldConfig` — [RichText field](https://sveltiacms.app/docs/fields/richtext) options to be applied, such as [`editor_components`](https://sveltiacms.app/docs/fields/richtext#editor-components) to restrict the available components and [`sanitize_preview`](https://sveltiacms.app/docs/fields/richtext#sanitize-preview) to disable sanitization. Options not given here fall back to the [`field_defaults`](https://sveltiacms.app/docs/fields/richtext#global-field-defaults) configuration. The exception is `sanitize_preview`: the output is sanitized unless it’s explicitly set to `false` here. Even then, it’s always sanitized for an entry opened with a link that fills in field values.

The method is designed for an editor component whose `toPreview` returns a DOM element. There, the value of a nested RichText field would otherwise be displayed verbatim.

Call the returned `destroy` function once the CMS dispatches the `Unmount` event on the element, so that the nested previews are destroyed along with your component:

```js Svelte
import { registerEditorComponent } from '@sveltia/cms';
import { mount, unmount } from 'svelte';
import Warning from '$lib/components/Warning.svelte';

registerEditorComponent({
  id: 'warning',
  label: 'Warning',
  icon: 'warning',
  fields: [{ name: 'body', label: 'Body', widget: 'richtext' }],
  pattern: /<Warning>\s*(?<body>[\s\S]*?)\s*<\/Warning>/,
  toBlock: ({ body = '' }) => `<Warning>\n\n${body}\n\n</Warning>`,
  toPreview: ({ body = '' }) => {
    const element = document.createElement('div');
    const component = mount(Warning, { target: element, props: { body } });

    element.addEventListener('Unmount', () => unmount(component), { once: true });

    return element;
  },
});
```

```js Vanilla JS
CMS.registerEditorComponent({
  id: 'warning',
  label: 'Warning',
  icon: 'warning',
  fields: [{ name: 'body', label: 'Body', widget: 'richtext' }],
  pattern: /<Warning>\s*(?<body>[\s\S]*?)\s*<\/Warning>/,
  toBlock: ({ body = '' }) => `<Warning>\n\n${body}\n\n</Warning>`,
  toPreview: ({ body = '' }) => {
    const element = document.createElement('div');
    const destroy = CMS.renderRichText(element, body);

    element.className = 'bg-red-100';
    element.addEventListener('Unmount', destroy, { once: true });

    return element;
  },
});
```

In the Svelte example, the component itself calls the method with an [attachment](https://svelte.dev/docs/svelte/@attach), which runs the returned `destroy` function automatically when the component is unmounted:

```svelte
<script>
  import { renderRichText } from '@sveltia/cms';

  let { body } = $props();
</script>

<div class="bg-red-100" {@attach (element) => renderRichText(element, body)}></div>
```

The nested value goes through the same component matching as the field itself. A component can therefore contain other components, or even another instance of itself. This works as long as the [`pattern`](https://sveltiacms.app/docs/api/editor-components#required-properties) of each component can match its own block within the parent’s. Any nested component preview is rendered in place, whether it returns a string, a DOM element or a React element.

**Raw values for nested fields**

The value of a nested RichText field is passed to `toPreview` as is, including the syntax of any component within it. It’s never partially rendered, regardless of the order in which components are registered, so you can always pass it to `renderRichText` or process it yourself.

### Using `marked` and `DOMPurify`

You may need an HTML string rather than a rendered element, for example to pass it to a React component’s `dangerouslySetInnerHTML` prop. For that, Sveltia CMS exposes the two libraries it uses internally, so you don’t need to add a dependency of your own:

- `marked` — The [Marked](https://marked.js.org/) parser, which converts a Markdown string to an HTML string
- `DOMPurify` — The [DOMPurify](https://github.com/cure53/DOMPurify) sanitizer, which strips scripts and other dangerous markup from an HTML string

These are available on the `window` object when Sveltia CMS is loaded, whether you use the CDN build or the npm package. No additional imports are necessary to use them.

```js
const html = DOMPurify.sanitize(marked.parse(markdown));
```

The CMS renders the Preview Pane with the `breaks` option enabled, meaning a single line break becomes a `<br>`. Pass the same option if you want your output to match:

```js
const html = DOMPurify.sanitize(marked.parse(markdown, { breaks: true }));
```

Note that, unlike `renderRichText`, this approach doesn’t render custom editor components or resolve internal image paths. The value is converted as plain Markdown.

**Security Risk**

Always sanitize the HTML before inserting it into the DOM, as the examples above do. Markdown allows raw HTML, so skipping the sanitizer can expose your CMS to [cross-site scripting](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/XSS) (XSS) attacks if untrusted users have access to the CMS. The risk is especially high with [Open Authoring](https://sveltiacms.app/docs/workflows/open), because entries can be written by anybody.

**Shared parser instance**

`marked` is the very parser the CMS uses to render the Preview Pane, so any extension you add with [`marked.use()`](https://marked.js.org/using_pro) also changes how the CMS itself renders Markdown. Prefer passing [options](https://marked.js.org/using_advanced) to `marked.parse()` for one-off customization.

Source: https://sveltiacms.app/docs/api/rendering-markdown
