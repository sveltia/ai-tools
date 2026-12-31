# Field Types: Rich Text, MDX and Code

The RichText/Markdown and Code field types, plus editing MDX files and adding forms for their JSX components. For custom editor components, see `api-editor-components.md`.

Generated from the Sveltia CMS documentation. Do not edit by hand.

## RichText Field

The RichText field type provides a rich text editor for Markdown, [MDX](https://sveltiacms.app/docs/mdx) and HTML content. It allows content editors to format text, add links, images and other media, making it a versatile choice for creating rich content.

**Note for Netlify/Decap CMS users**

For backward compatibility with Netlify/Decap CMS, the [Markdown](https://sveltiacms.app/docs/fields/markdown) field type remains available as an alias of the RichText field type. You can use either `richtext` or `markdown` as the `widget` value in your field configuration.

### User Interface

#### Editor

A [Lexical](https://lexical.dev/)-based rich text editor, including headings, lists, links, images, code blocks and more. It provides a user-friendly interface for writing and formatting content.

The built-in toolbar includes buttons for common formatting options, which can be customized using the `buttons` option. The editor also supports different modes, including a raw Markdown or HTML editing mode, which can be configured using the `modes` option. Additional editor components can be added to enhance the editing experience using the `editor_components` option.

Tables and text alignment are disabled by default. Enable them with the [`table`](#editor-components) editor component and, for HTML content, the [`underline` and `align`](#buttons) buttons.

**Paragraphs and Line Breaks**

In the editor, pressing Enter inserts a new paragraph, while pressing Shift+Enter inserts a line break within the current paragraph.

**Breaking change from Netlify/Decap CMS**

Remark plugins are not supported because Sveltia CMS uses the Lexical framework instead of Slate. The `CMS.registerRemarkPlugin` API method is a no-op in Sveltia CMS.

##### Links

Links are edited in a floating link editor:

- Placing the cursor in a link shows its URL along with buttons to edit or remove the link.
- Selecting text and clicking the Link button or pressing `Ctrl+K`/`Command+K` opens the editor to enter a URL for the text.
- Without a selection, the Link button opens a dialog to insert a link along with its text.

The URL field can also [suggest the pages of your site](#link-suggestions).

With the `html` [format](#format), both the floating link editor and the dialog offer an “Open in New Tab” option, which adds `target="_blank"` to the link.

##### Link Suggestions

When you add or edit a link, the URL field suggests the pages of your site, so you can link to an entry without looking up its path. This also works in the `raw` mode, except with the `html` [format](#format).

Suggestions are on by default, with no option needed. They’re available once at least one collection, collection file or singleton has the [`preview_path`](https://sveltiacms.app/docs/collections/entries/previews#preview-paths) option, which tells the CMS where its entries live on the site, or the [`link_path`](#customizing-the-link-path) option, which does the same for links only.

Type a few words of a page’s title or path to list the matching pages, then pick one with the arrow keys and Enter, or with a click. Its path is filled in for you.

While you’re typing a title, the first match is already highlighted. Press Enter to fill in its path, or click the button that inserts the link to use the page right away.

Any other URL can still be entered. If what you want to enter happens to match a title, press Escape to close the list first.

Keep the following in mind:

- By default, the link is the path filled from `preview_path`, with a leading slash, like `/blog/hello-world`. With [`link_path`](#customizing-the-link-path), it’s the path filled from that option as it is. It doesn’t include anything from `site_url`, so if your site is served from a subfolder, your framework has to add the subfolder to the link.
- In a multilingual entry, the links lead to the pages in the language you’re editing. If a page isn’t available in that language, the link leads to the one in the default language.
- In the dialog, picking a page also fills in the link text with its title, unless you’ve entered your own.
- Entries that haven’t been published yet aren’t listed. Neither are entries in a [hidden collection](https://sveltiacms.app/docs/collections/entries/operations#hiding-the-collection), nor those whose path can’t be filled in, e.g. because the date is empty, unless you’re [linking to source files](#linking-to-source-files).
- Up to 50 pages are listed at once. Type more to narrow them down.

###### Linking to Source Files

Set the [`link_format`](#link-format) option to `file` to fill in the path of the entry’s source file instead, relative to the file you’re editing, such as `./team.md` or `../pages/team.md`. Such links can be followed on GitHub and other Git services, as well as in a code editor, and your static site generator can turn them into the URLs of the pages. Make sure that yours does: Eleventy needs the [`InputPathToUrlTransformPlugin`](https://www.11ty.dev/docs/plugins/inputpath-to-url/), while Docusaurus and VitePress support relative Markdown links as they are.

```yaml
field_defaults:
  richtext:
    link_format: file
```

- As with URLs, only entries in a collection, collection file or singleton with the `link_path` or `preview_path` option are suggested. A Markdown or HTML entry is listed even if its path can’t be filled in.
- A link to an entry stored in a data file, such as a YAML or JSON file, uses the path on the site. So do all links added while you’re editing such a file, as site generators don’t turn relative links in data into URLs.
- You can search by title, path on the site or file path.
- Unlike [links by URL](#link-updates), these links aren’t updated when a file is moved or renamed, whether it’s the linked file or the one containing the link.
- In a new entry, if the collection’s [`path`](https://sveltiacms.app/docs/collections/entries/file-paths) option uses a field, fill that field in before adding links, as it decides which folder the entry is saved to.
- A relative link can’t be opened from the link popup or the preview pane in the CMS, as only your site generator can turn it into a URL.
- Eleventy looks for a path like `./team.md` in its input directory before the folder of the current file, so a file of the same name at the top of the input directory takes precedence.

###### Customizing the Link Path

Link suggestions use the `preview_path` of each collection. If your site resolves links differently, e.g. a Hugo site that adds the locale by itself, set the `link_path` option on the collection, collection file or singleton instead. It takes the same tags as `preview_path`, and the result is used as written, with no leading slash added. Other features, such as preview links and redirects, still use `preview_path`.

```yaml
collections:
  - name: posts
    folder: content/posts
    preview_path: "{{locale}}/blog/{{slug}}"
    # Hugo resolves this in the current language
    link_path: /blog/{{slug}}
```

A [Zola internal link](https://www.getzola.org/documentation/content/linking/) works too, e.g. `link_path: "@/blog/{{slug}}.md"`.

##### Link Updates

When the URL of a page changes, the links to it in your entries are updated in the same commit, so they keep working. There’s no option to turn on. The CMS only needs to know the URL of each page, so set the [`preview_path`](https://sveltiacms.app/docs/collections/entries/previews#preview-paths) or [`link_path`](#customizing-the-link-path) option on the collection, collection file or singleton. If both are set, links in either form are updated.

A URL changes when:

- an entry is renamed in the [Slug panel](https://sveltiacms.app/docs/ui/content-editor/sidebar#slug-panel)
- a [nested entry](https://sveltiacms.app/docs/collections/entries/nested#moving-entries) is moved or renamed, in which case the links to the pages that move along with it are updated as well
- a field used in the path is edited, such as the date or category

Links are updated in every RichText and Markdown field, including inline links, reference definitions such as `[ref]: /blog/hello-world`, and HTML `<a>` elements. Only the path is replaced. The link text, title, query, fragment and trailing slash stay the same. In a multilingual entry, each link follows the page in the language of the text it’s in.

###### Links That Aren’t Updated

The following links are left as they are:

- [relative links to source files](#linking-to-source-files), such as `./team.md`
- full URLs starting with `https://`, even those of your own site
- links in other field types, such as String fields
- anything in code, comments or template tags, and image URLs
- links to a URL that two entries share, or one made from a random tag like `{{uuid}}`
- links in unpublished changes to other entries

Links are also left alone in entries the CMS can’t update along with the page:

- [read-only](https://sveltiacms.app/docs/collections/entries/operations#making-content-read-only) entries
- entries in a collection with [`external_review`](https://sveltiacms.app/docs/workflows/editorial/publishing#reviewing-on-the-git-service), unless the page’s own collection has the option too
- entries [stored together in a single file](https://sveltiacms.app/docs/collections/entries/single-file), if the page’s collection uses Editorial Workflow

[Bulk editing](https://sveltiacms.app/docs/collections/entries/reordering#bulk-editing-entries) entries and [updating your content](https://sveltiacms.app/docs/ui/config-editor#updating-your-content) from the Configuration Editor don’t update links either.

To cover these links, as well as those on other sites, have your framework [redirect the old URL](https://sveltiacms.app/docs/collections/entries/permalinks#redirects).

##### Pasting and Dropping Images

Local/remote images can be pasted or dropped into the editor to insert them. Note: pasting multiple images is [not supported in Firefox](https://bugzilla.mozilla.org/show_bug.cgi?id=864052).

This also works in the `raw` mode, except with the `html` [format](#format). The image’s Markdown is inserted, like `![](/uploads/photo.jpg)`, and a dropped image goes where it’s dropped. Text copied or dragged along with an image, like a passage from a web page or cells from a spreadsheet, is inserted as text instead.

##### Pasting Text

Pasted text keeps the formatting it was copied with, except what the field can’t hold: underlines in a Markdown field, as Markdown has no syntax for them, and task lists without the [`task-list`](#buttons) button, which become bulleted lists. Text copied from a code editor or a terminal becomes a code block, and Markdown copied as plain text, like `- item`, is inserted as literal text.

To paste text as Markdown instead, converting it to formatted content such as a list, use the browser’s shortcut to paste plain text: `Ctrl+Shift+V` (Windows/Linux) or `Command+Shift+V` (macOS). In Safari, use `Command+Option+Shift+V`. If the text has code that can run on your site, you’re [asked whether to keep it](#changes-that-would-add-code).

##### Changes That Would Add Code

A change made in the rich text mode is checked before it’s passed on to the entry. It’s held back if it would add something that can run or load code on your site, such as:

- a `<script>` or `<iframe>` element
- an event handler attribute, such as `onclick`
- a link with a `javascript:` URL
- an expression, a tag or an `import` statement in [MDX](https://sveltiacms.app/docs/mdx)

This mainly happens when you paste text as Markdown. A tag you type is saved as text, so it’s not affected. Code that’s already in the content isn’t either.

A message above the text tells you about the change. You can:

- Click **Edit in Markdown** or **Edit in HTML** to see the source, then remove the code.
- Click **Keep Code** to accept it. The button is available for pasted text, and while the source is shown. Only use it if you trust where the code came from.
- Undo the change.

Until then, the field keeps its last good value, and the entry can’t be saved, not even as an Editorial Workflow draft. Your text stays in the editor and is included in the [draft backup](https://sveltiacms.app/docs/ui/content-editor/drafts#auto-saving-drafts).

Code typed in the `raw` mode isn’t checked, as it’s added on purpose. The check doesn’t replace [other security measures](https://sveltiacms.app/docs/security#what-you-can-do), such as reviewing contributions and setting up a Content Security Policy.

##### Moving Blocks

Blocks, such as paragraphs, lists, images and editor components, can be reordered in two ways:

- **Handle:** Drag the handle that appears beside a block, or click it and choose Move Up or Move Down, which also works on a touch screen.
- **Keyboard:** Press `Alt+Up`/`Down` (`Option+Up`/`Down` on macOS) to move the current block. In a code block, these keys move lines instead.

The handle and shortcuts aren’t available with the [`minimal`](#minimal) option or in a [single-line](#multiline) field.

##### Fullscreen Mode

To write with fewer distractions, or to have more room for long text, click the Fullscreen button at the end of the toolbar. The editor then fills the whole page. To go back to the form, click the Exit Fullscreen button that replaces it, or press the Escape key. Your changes, cursor position and undo history are kept.

The button isn’t available with the [`minimal`](#minimal) option or in a [single-line](#multiline) field.

##### Emoji Autocomplete

Emoji autocomplete is enabled by default. Typing a colon followed by one or more characters, such as `:smi`, brings up a list of matching emojis, the same way it works on GitHub, Slack and other apps. Use the arrow keys to move through the list, the Enter or Tab key to insert the selected emoji, and the Escape key to dismiss the list. This can be turned off with the `use_emoji_autocomplete` option.

##### Equations

With the [`math`](#math) option, content can have [TeX](https://en.wikipedia.org/wiki/TeX) equations between dollar signs. Put an equation that’s part of a sentence between single dollar signs. Put a block equation between double dollar signs, on lines of their own:

```markdown
The area of a circle is $\pi r^2$.

$$
\int_0^1 x^2 \, dx = \frac{1}{3}
$$
```

Amounts of money, like `$5 and $10`, aren’t taken as equations. A dollar sign after a backslash, `\$`, is always an ordinary character.

The equations are saved exactly as written, so characters that mean something in Markdown, such as `_`, `*` and `\`, aren’t escaped or removed.

In the rich text mode, an equation is shown as its TeX. There are two ways to write one:

- Click the Insert Equation button on the toolbar. In the dialog, type the TeX without dollar signs, choose Inline or Block, and check the result below. Text selected in the editor is filled in as the TeX.
- Type it in the text along with its dollar signs, such as `$x^2$`. It becomes an equation when you type the closing dollar sign, unless [`use_markdown_shortcuts`](#use-markdown-shortcuts) is `false`.

Click an equation to change it in the same dialog. The button also works in `raw` mode, where it inserts the equation’s Markdown, or changes the equation the cursor is in.

The preview pane typesets equations with [Temml](https://temml.org/). See its [list of supported functions](https://temml.org/docs/en/supported). It’s only loaded when a field needs it.

**Your Site Has to Render Them Too**

The CMS saves the TeX, not the typeset result, so your framework needs math support to show equations on your website. See, for example, the guides for [Hugo](https://gohugo.io/content-management/mathematics/) and [Docusaurus](https://docusaurus.io/docs/markdown-features/math-equations), or the [remark-math](https://github.com/remarkjs/remark-math) plugin. Check that your renderer reads the dollar sign delimiters.

#### Preview

A read-only view of the rich text content, rendered as HTML.

### Data Type

The value is a string in the format set with the [`format`](#format) option: Markdown, MDX or HTML. See the [Markdown Syntax](https://sveltiacms.app/docs/data-output/markdown) documentation for details on the Markdown syntax used by Lexical.

If the `required` option is set to `false` and the field is left empty, the value will be an empty string.

When using the Markdown format, you need to parse the Markdown string using a Markdown parser in your framework to convert it to HTML for rendering on your website. Some frameworks have built-in support for Markdown, while others may require additional libraries. Please refer to your framework’s documentation on how to handle Markdown content. See also the [how-to](https://sveltiacms.app/docs/how-tos#rendering-soft-line-breaks-as-hard-line-breaks-in-markdown) for advice on handling line breaks in Markdown.

When using the HTML format, the value can be rendered on your website as is. Make sure to sanitize it first if untrusted users can edit the content.

The following features are only available with the HTML format, as Markdown has no syntax for them:

- **Underline**: Text can be underlined with the [`underline`](#buttons) button, which is saved as a `<u>` element.
- **Text alignment**: Paragraphs, headings, block quotes and list items can be aligned to the left, center or right, or justified, with the [`align`](#buttons) button. The alignment is saved as a `style` attribute, like `<p style="text-align: center;">`, which is the only style kept in the HTML.
- **Link targets**: A link can be set to open in a new tab, which is saved as `target="_blank"`. A link with another target, like `_top`, keeps it unless the option is changed.

### Data Validation

- If the `required` option is set to `true`, the rich text content must not be an empty string.
- If the `pattern` option is provided, the rich text content must match the specified regular expression pattern.
- There must be no [change held back](#changes-that-would-add-code) because it would add code.

### Options

In addition to the [common field options](https://sveltiacms.app/docs/field-options), the RichText field supports the following options:

#### Required Options

##### `widget`

- **Type**: `string`
- **Default**: `string`

Must be set to `richtext`.

#### Optional Options

**Breaking changes from Netlify/Decap CMS**

Sveltia CMS has changed the default value of the `sanitize_preview` option to `true` for improved security. In Netlify CMS and Decap CMS prior to 3.13.0, the default is `false`, which may expose users to XSS vulnerabilities.

Also, Sveltia CMS does not support the deprecated camelCase `editorComponents` option. Use `editor_components` instead.

##### `format`

- **Type**: `string`
- **Default**: `mdx` for the body of an `.mdx` file, the [registered syntax](https://sveltiacms.app/docs/api/editor-syntaxes) that lists the file’s extension for the body of such a file, or `markdown` otherwise

Specifies the data format of the content. Possible values are `markdown`, `mdx`, `html` and the name of a [registered editor syntax](https://sveltiacms.app/docs/api/editor-syntaxes). This option is not available for the [Markdown](https://sveltiacms.app/docs/fields/markdown) field type, which saves MDX in the body of an `.mdx` file and Markdown anywhere else.

With the name of a registered syntax, such as Hugo shortcodes or Liquid tags, its code is kept as written. The value is still Markdown.

With the `mdx` format, JSX components, expressions and `import` and `export` statements are kept as they are, and any other `{` or `<` in the text is escaped. See [MDX](https://sveltiacms.app/docs/mdx) for details.

With the `html` format, the editor works as follows:

- The `raw` mode shows the HTML source with syntax highlighting. The formatting buttons and editor components are hidden in this mode, as they insert Markdown.
- Only the [editor components](#editor-components) that support HTML are available. All the built-in components do, so images can be inserted, pasted and dropped as usual, while a [custom component](https://sveltiacms.app/docs/api/editor-components#supporting-html) needs the `htmlSelector`, `fromBlockHTML` and `toBlockHTML` properties.
- The [`underline` and `align`](#buttons) buttons and the “Open in New Tab” option of the link editor are available. See [Data Type](#data-type) for details.
- HTML containing an element the rich text editor cannot handle, such as `<video>` without a component for it, can only be edited in the `raw` mode.
- An existing value is kept as is until the content is changed in the rich text mode. Then the editor writes HTML in its own style, such as `<strong>` for `<b>`, and attributes it doesn’t use, such as `class`, are dropped.

##### `default`

- **Type**: `string`
- **Default**: `""`

The default content for the field, written in Markdown, MDX or HTML depending on the [`format`](#format) option.

##### `minimal`

- **Type**: `boolean`
- **Default**: `false`

Whether to make the editor compact. When set to `true`, the editor starts at the height of a single line rather than several, grows with the content and stops at 240 pixels, where a scrollbar appears.

##### `multiline`

- **Type**: `boolean`
- **Default**: `true`

Whether the content can span multiple paragraphs and lines. Set it to `false` for short text with inline formatting that should stay on one line, such as a title or caption. The editor then works as follows:

- The Enter key doesn’t start a new paragraph or line, in both the rich text and `raw` modes.
- Pasted text is joined into a single line, with a space where each paragraph or line break was.
- Only the inline formatting [buttons](#buttons) (`bold`, `italic`, `underline`, `strikethrough`, `code` and `link`) and inline [editor components](#editor-components), such as `image`, are available. Any other button or component listed in the `buttons` or `editor_components` option is ignored, with a warning in the browser console.
- Horizontal rules and tables in Markdown are kept as plain text.
- With the `html` [format](#format), the `raw` mode is not available, as the HTML source could hold several paragraphs on one line.
- An existing value with several paragraphs is kept as is until the content is changed. Then the paragraphs are joined into one.

The editor also starts at the height of a single line, as with the [`minimal`](#minimal) option.

##### `modes`

- **Type**: `array`
- **Default**: `[rich_text, raw]`

The modes available in the editor. Possible values are `rich_text` and `raw`. The `raw` mode allows users to edit the raw Markdown or HTML text.

The following configurations are possible:

- Default modes: `[rich_text, raw]`
- Turn on raw mode by default: `[raw, rich_text]`
- Rich text only: `[rich_text]`
- Raw mode only: `[raw]`

If multiple modes are enabled, the first one is selected initially, and users can switch between them using a mode selector in the editor toolbar.

The `raw` mode comes with syntax highlighting for Markdown, including the code in fenced code blocks, while keeping the Markdown syntax characters visible. The toolbar buttons and editor components also work in this mode, inserting Markdown into the text. See the [`buttons`](#buttons) and [`editor_components`](#editor-components) options below for details. With the `html` [format](#format), the `raw` mode shows the HTML source with syntax highlighting instead.

##### `buttons`

- **Type**: `array`
- **Default**: all available buttons except `underline`, `align` and `task-list` (see below)

The button names to display in the editor toolbar.

The following `buttons` are available in the rich text editor toolbar:

- Inline formatting: `bold`, `italic`, `underline`, `strikethrough`, `code`, `link`
- Block types: `heading-one`, `heading-two`, `heading-three`, `heading-four`, `heading-five`, `heading-six`, `bulleted-list`, `numbered-list`, `task-list`, `quote`
- Text alignment: `align`

By default, all buttons except `underline`, `align` and `task-list` are enabled. You can customize the toolbar by specifying the desired buttons in the `buttons` option.

The `underline` button underlines the selected text, which is saved as a `<u>` element. It’s only available with the `html` [format](#format), because Markdown has no syntax for underlines. In a Markdown field, it’s not displayed even if it’s listed.

With the `underline` button enabled, the `Ctrl+U`/`Command+U` keyboard shortcut also underlines text. Without it, the shortcut only removes an existing underline, such as one in pasted text.

The `task-list` button turns the selected paragraphs into a [task list](https://github.github.com/gfm/#task-list-items-extension-), a GitHub Flavored Markdown extension. Each item has a checkbox, which can be checked or unchecked with a click. It’s not enabled by default, because not every Markdown renderer supports task lists. Without it, a task list is shown as a bulleted list whose items start with `[ ]` or `[x]`, and saved as written.

A task list is saved as `- [ ] item` and `- [x] item` in Markdown. With the `html` [format](#format), it’s saved the way GitHub renders it, as a list with disabled checkboxes:

```html
<ul class="contains-task-list">
  <li class="task-list-item"><input type="checkbox" disabled="" checked=""> Done</li>
  <li class="task-list-item"><input type="checkbox" disabled=""> To do</li>
</ul>
```

The `align` button shows a menu to align the selected paragraphs, headings, block quotes or list items to the left, center or right, or to justify them. The button shows the current alignment. It’s only available with the `html` [format](#format), because Markdown has no syntax for alignment. In a Markdown field, it’s not displayed even if it’s listed. See the [example](#text-alignment-in-html) below.

**Note for Netlify/Decap CMS users**

Unlike Netlify/Decap CMS, all the block type buttons are available under the block type selector in Sveltia CMS. Users can select the block type from a dropdown menu rather than having separate buttons for each block type.

In `raw` mode, the buttons insert Markdown instead:

- The inline formatting buttons wrap the selected text with the corresponding Markdown syntax, such as `**` for bold, or remove it if the text is already formatted. The `Ctrl+B`/`Command+B` and `Ctrl+I`/`Command+I` keyboard shortcuts are also available.
- The `link` button opens a dialog to insert a Markdown link, using the selected text as the link text. The `Ctrl+K`/`Command+K` keyboard shortcut is also available.
- The block type selector changes the selected lines to headings, lists, a quote or a code block, and shows the block type of the line where the cursor is.

These edits can be undone with the browser’s standard undo command, just like typing.

##### `editor_components`

- **Type**: `array`
- **Default**: `[code-block, image]` plus the names of all the registered [custom components](https://sveltiacms.app/docs/api/editor-components). The `table`, `hr` and `more` components are not included.

The editor component names to include in the rich text editor.

Editor components are custom blocks that can be inserted into the content. Sveltia CMS includes built-in components and also allows for custom components.

Sveltia CMS includes the following built-in editor components for the RichText field:

- `code-block`: Allows users to insert and format code blocks with syntax highlighting.
- `image`: Enables users to add images to their content, with support for uploading and selecting images from the media storage. The Image button opens the Select Image dialog first and inserts an image for each one selected there. The image can be linked or unlinked based on the `linked_images` option, and it can have a caption unless `captioned_images` is `false`. See [Image Captions](#image-captions) below for details. The size, focal point, CSS class and other properties can be added with the `image_fields` option. See [Image Properties](#image-properties).
- `table`: Allows users to insert and edit tables. See [Tables](#tables) below for details.
- `hr`: Allows users to insert a horizontal rule (thematic break), saved as `***` in Markdown or `<hr>` in HTML. A horizontal rule can be selected with a click and removed with the Backspace or Delete key.
- `more`: Allows users to insert a More Tag, which marks where the excerpt of an entry ends. See [More Tag](#more-tag) below for details.

The `code-block` and `image` components are enabled by default. You can disable them by omitting them from the `editor_components` option. The `table`, `hr` and `more` components are disabled by default. To enable them, list them in the option along with the other components you want. See the [example](#enabling-tables-and-horizontal-rules) below.

Editor components, including custom ones, can also be inserted in `raw` mode. Clicking a component button or menu item inserts the component’s Markdown at the cursor, so users can fill in the values directly in the text. The Image button asks for the image first, as in the rich text mode, and inserts its Markdown, like `![](/uploads/photo.jpg)`. This is not available with the `html` [format](#format).

With the `html` format, the built-in `image` component is saved as an `<img>` element. It’s wrapped with an `<a>` element if it’s linked, and placed in a `<figure>` element along with a `<figcaption>` element if it has a caption. Custom components need to [support HTML](https://sveltiacms.app/docs/api/editor-components#supporting-html) to be available.

**Multiple Images**

The built-in `image` component holds a single image. Selecting several images with the Image button inserts one component for each. There is no option for a component holding multiple images because there is no standard Markdown syntax for it. To enable multiple images, use a custom component to achieve the desired output, as shown in [this example](https://sveltiacms.app/docs/api/editor-components#multiple-images-with-caption).

**Note for Netlify/Decap CMS users**

Unlike Netlify/Decap CMS, the `code-block` component in Sveltia CMS is implemented as a block type. Users can insert it using the block type selector rather than the insert button. Also, the `image` component is displayed as a separate button in the toolbar for easier access.

###### More Tag

The `more` component adds a More Tag item to the Insert menu, like the [More block](https://wordpress.com/support/wordpress-editor/blocks/more-block/) in WordPress. Many static site generators, including [Hugo](https://gohugo.io/content-management/summaries/), [Hexo](https://hexo.io/docs/tag-plugins#Post-Excerpt) and [Zola](https://www.getzola.org/documentation/content/page/#summary), use the text before it as the summary of a page, for example in a list of blog posts.

```yaml
- name: body
  label: Body
  widget: richtext
  editor_components: [code-block, image, more]
```

The tag is shown as a divider in the editor and hidden in the preview. To remove it, click the divider and press the Backspace or Delete key. A new tag is saved as `<!--more-->` on a line of its own, or as `{/* more */}` in [MDX](#format), which has no HTML comments. A tag already in the content is kept as written, such as `<!-- more -->`.

The following are left as text:

- A tag within a line, a list, a quote, a code block or an HTML block or comment
- The `{/* more */}` form outside MDX
- A tag with a custom link text, like WordPress’s `<!--more Keep reading-->`

The component is not available with the `html` [format](#format). Some generators look for another marker: Docusaurus uses `<!-- truncate -->` by default, so either change its `truncateMarker` option or use a [custom component](https://sveltiacms.app/docs/api/editor-components).

###### Image Captions

The built-in `image` component has an optional Caption field, in addition to Source, Alt Text, Title and, unless `linked_images` is `false`, Link. The caption is written as HTML, so it can contain links and text formatting.

Markdown has no syntax for a caption, so an image with a caption is saved as an HTML `<figure>` element on a single line:

```html
<figure><img src="/uploads/dome.jpg" alt="The dome"><figcaption>Photo by <a href="https://example.com/jane">Jane Doe</a></figcaption></figure>
```

A linked image is wrapped with an `<a>` element within the `<figure>` element. Without a caption, the image is saved in the usual Markdown syntax, e.g. `![The dome](/uploads/dome.jpg)`.

A `<figure>` element is loaded as the component when it’s on a single line, its attributes use double quotes, and it holds nothing but an image, optionally linked, followed by a `<figcaption>` element. Any other `<figure>` element is kept as HTML.

When a [stock photo](https://sveltiacms.app/docs/integrations/stock-photos#photo-credits) is selected for the component, its credit can be inserted into the caption with a click.

If your framework or theme doesn’t support the `<figure>` element in Markdown, or you don’t want editors to write HTML, set the [`captioned_images`](#captioned-images) option to `false` to remove the Caption field.

###### Image Properties

With the [`image_fields`](#image-fields) option, the `image` component can hold more than the source, alt text, title, link and caption. The properties are the same as those of the [Image field](https://sveltiacms.app/docs/fields/image#image-properties), plus `link` and `class`. They’re filled in the same way when an image is inserted or replaced.

An image is saved in the usual Markdown syntax as long as Markdown has a syntax for all its properties. Otherwise, it’s saved as an HTML `<img>` element on a single line:

```html
<img src="/uploads/dome.jpg" alt="The dome" class="align-left" width="1600" height="900" style="object-position: 30% 70%" />
```

The properties are written as follows:

| Property                 | HTML                                                      |
| ------------------------ | --------------------------------------------------------- |
| `src`, `alt`, `title`    | Attribute of the same name                                |
| `class`                  | `class` attribute                                         |
| `width`, `height`        | Attribute of the same name                                |
| `focus`                  | `object-position` in the `style` attribute                |
| `credit`                 | `data-credit` attribute                                   |
| `description`            | `data-description` attribute                              |
| `created_date`           | `data-created-date` attribute                             |
| `latitude`, `longitude`  | `data-latitude` and `data-longitude` attributes           |
| `link`                   | `<a>` element around the image                            |
| `caption`                | `<figure>` and `<figcaption>` elements around the image   |

**Images Saved as HTML**

The size is filled in for nearly every new image. If you list `width` or `height`, almost all new images are therefore saved as HTML rather than Markdown.

Before listing them, make sure your framework allows HTML in Markdown. Some frameworks leave it out by default. Hugo, for example, needs the [`unsafe`](https://gohugo.io/configuration/markup/#rendererunsafe) option.

Features that only apply to the Markdown image syntax, such as Hugo’s [image render hooks](https://gohugo.io/render-hooks/images/) or the image optimization built into some frameworks, don’t work with these images either.

Other properties only turn an image into HTML when they have a value.

Existing Markdown content is treated as follows:

- A Markdown image stays in Markdown until it gets a property that needs HTML.
- An `<img>` element is loaded as the component when it’s on a single line, its attributes use double quotes, and it has no attribute other than those in the table above. It stays in HTML after it’s edited, with its attributes in a fixed order.
- An `<img>` element with any other attribute, like `loading`, is kept as HTML, and so is one with a size, focal point, date or coordinates that aren’t listed in the option.
- The text, link and class an image already has are kept even if those properties aren’t listed.

With the [`html` format](#format), an image is always saved as an `<img>` element, and attributes the component can’t hold are dropped once the content is changed.

When an image file is edited or replaced, the size and focal point in the body are [updated](https://sveltiacms.app/docs/fields/image#updating-an-image), as with the Image field.

###### Tables

The `table` component adds an Insert Table button to the toolbar, which opens a dialog to choose the number of rows and columns. The new table has a header row, with the cursor in its first cell. The Tab and Shift+Tab keys move between the cells, several cells can be selected at once, and a wide table can be scrolled horizontally.

The rows and columns can be inserted and deleted with the table menu, which is opened with the button on the cell where the cursor is, or with the table button on the toolbar. The menu offers:

- Insert Row Above, Insert Row Below
- Insert Column Left, Insert Column Right
- Delete Row, Delete Column, Delete Table

Tables are saved in the [GitHub Flavored Markdown](https://github.github.com/gfm/#tables-extension-) syntax, or as `<table>` elements with the `html` format. In `raw` mode, the Insert Table button inserts an empty Markdown table.

A Markdown table has some limitations:

- It always has a single header row on top. When a row is inserted above the header row, or the header row is deleted, the first row becomes the header row.
- A cell can only have inline content, so the block type selector, horizontal rules and block-level editor components are not available in a cell.

Inline components can be inserted into a cell and are kept when the table is saved. These include the built-in `image` component and [custom components](https://sveltiacms.app/docs/api/editor-components) whose `pattern` matches a single line. A pipe (`|`) in their Markdown is escaped as `\|` so it doesn’t end the cell.

Merged cells and cell background colors are not supported. Tables can be read from Markdown and HTML even without the `table` component, but they can only be edited cell by cell then.

Developers can create [custom editor components](https://sveltiacms.app/docs/api/editor-components) to extend the functionality of the rich text editor. Custom components can be registered globally in Sveltia CMS.

##### `toolbar_menus`

- **Type**: `array`
- **Default**: none

Custom menus on the editor toolbar. Use them to group a long list of editor components, or to move rarely used buttons out of the way. Each menu is an object with the following options:

| Option | Default | Description |
| --- | --- | --- |
| `label` | Required | The label of the menu button. |
| `icon` | — | A [Material Symbols](https://fontsource.org/fonts/material-symbols-outlined/glyphs) icon name. The button then shows the icon instead of the label. |
| `items` | Required | The names of the buttons and editor components in the menu, in order. |

The following items can be placed in a menu:

- Inline formatting buttons: `bold`, `italic`, `underline`, `strikethrough`, `code` and `link`
- `math`: the Insert Equation button of the [`math`](#math) option. A custom component with the `id` `math` takes its place.
- Built-in editor components: `image`, `table`, `hr` and `more`
- [Custom editor components](https://sveltiacms.app/docs/api/editor-components), by their `id`

Block type buttons, such as headings and lists, and `code-block` stay in the block type selector, and `align` has its own menu.

A menu only changes where an item appears, so the item still has to be enabled with the [`buttons`](#buttons), [`editor_components`](#editor-components) or [`math`](#math) option. An item listed in a menu is moved there from its usual place, even if it’s a custom component with the `trigger` option set to `button`. Any other item stays where it is.

The menus are placed in the given order, before the Insert button. A menu with no available item is hidden, and so is the Insert button once all its items have been moved. If an item is listed more than once, only the first one is used. Such an item, or one that can’t be placed in a menu, is reported with a warning in the browser console.

Keyboard shortcuts still work for the buttons moved into a menu. See the [example](#grouping-toolbar-items-into-menus) below.

##### `allow_nested_components`

- **Type**: `boolean | 'exclude_self'`
- **Default**: `true`

Whether to allow nested rich text editor components within editor components.

- `true` (default): Allows all nested components, including nesting a component inside itself.
- `false`: Disables all nested components.
- `'exclude_self'`: Allows nested components but excludes the parent component itself. For example, if you have a “Note” component with a rich text field, you can insert other components inside it, but not another “Note” component. This prevents potential issues with regex pattern matching when a component is nested inside itself.

**Regex Matching Considerations**

When nesting a component inside itself (enabled with `allow_nested_components: true`), ensure your component’s regex `pattern` can correctly handle nested instances. Simple patterns may incorrectly match the opening tag of the parent with the closing tag of the nested child. To avoid this, add the [`delimiters`](https://sveltiacms.app/docs/api/editor-components#nesting-a-component-in-itself) property to the component.

##### `linked_images`

- **Type**: `boolean`
- **Default**: `true`

Whether to allow linking images in the editor. When set to `true`, users can add links to images. When set to `false`, images will be inserted without links.

##### `captioned_images`

- **Type**: `boolean`
- **Default**: `true`

Whether the built-in `image` component has a Caption field. When set to `true`, users can add a caption to an image, which is saved as an HTML `<figure>` element. See [Image Captions](#image-captions) for details. When set to `false`, the Caption field is removed, and a `<figure>` element is no longer loaded as an image component. It’s kept as HTML in Markdown, while with the [`html` format](#format), a value containing one can only be edited in the `raw` mode.

##### `image_fields`

- **Type**: `array`
- **Default**: `src`, `alt` and `title`, along with `link` and `caption` depending on the `linked_images` and `captioned_images` options

The [properties](#image-properties) the built-in `image` component can hold. Each item is either the name of a property or an object with the following options:

| Option | Default | Description |
| --- | --- | --- |
| `name` | Required | The name of the property, e.g. `alt`. |
| `property` | — | The property to edit. It can be omitted if `name` is a property name. |
| `label` | The localized property name | The label of the input. |
| `hint` | — | A help message displayed below the input. |
| `required` | `false` | Whether the property has to be filled in. |
| `readonly` | `false` | Whether to prevent users from editing the property. It’s still filled in when an image is selected. |
| `use_ai` | `false` | Whether to show a button that [generates the property with AI](https://sveltiacms.app/docs/fields/image#generating-properties-with-ai). It’s for `alt`, `description` and `focus` only. The button isn’t shown for a read-only property. |
| `pattern` | — | The validation format of a text property, as an array of a regular expression and an error message. |
| `format` | ISO 8601 | The storage format of `created_date`, written in [Day.js tokens](https://day.js.org/docs/en/display/format). |
| `options` | — | The values to choose from, for `class` only, in the same format as the [`options`](https://sveltiacms.app/docs/fields/select#options) of the Select field. Without it, users can enter any class names. |

The list must include `src`. It takes the place of the `linked_images` and `captioned_images` options, so list `link` and `caption` to keep those fields. If you set either option as well, it’s ignored with a warning in the browser console.

See the [example](#image-size-and-alignment) below.

##### `link_format`

- **Type**: `string`
- **Default**: `url`

What a [link suggestion](#link-suggestions) fills in the URL field with: `url` for the path of the page on your site, such as `/about/team`, or `file` for the path of its source file relative to the file being edited, such as `../pages/team.md`. See [Linking to Source Files](#linking-to-source-files).

##### `math`

- **Type**: `boolean`
- **Default**: `false`

Whether the content can have TeX equations, written between dollar signs. See [Equations](#equations) for details. The option has no effect with the `html` [format](#format).

A RichText field within an [editor component](#editor-components) follows the field it’s in, unless it sets the option itself.

##### `use_emoji_autocomplete`

- **Type**: `boolean`
- **Default**: `true`

Whether to enable emoji autocomplete in the editor. When set to `true`, typing a colon followed by one or more characters, such as `:smi`, brings up a list of matching emojis that can be inserted into the content.

The colon must be at the beginning of a line or preceded by a space or an opening bracket. A colon in the middle of a word, as in `12:34`, does not trigger the suggestions. This works in both the rich text and raw Markdown editing modes.

##### `use_markdown_shortcuts`

- **Type**: `boolean`
- **Default**: `true`

Whether to enable Markdown shortcuts while typing in the editor. When set to `true`, typing `-` or `*` at the start of a line creates a bulleted list, `1.` creates a numbered list, `>` creates a blockquote and `#`, `##` and `###` create headings. Standard keyboard shortcuts such as `Ctrl/Cmd+B` for bold and `Ctrl/Cmd+I` for italic are still enabled even when this option is `false`.

##### `sanitize_preview`

- **Type**: `boolean`
- **Default**: `true`

Whether to sanitize the preview content to prevent [cross-site scripting](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/XSS) (XSS) attacks. The sanitization process uses [DOMPurify](https://github.com/cure53/DOMPurify) to remove potentially harmful HTML tags and attributes from the content before rendering the preview.

The preview of a new entry opened with a link that fills in field values is always sanitized, even if this option is set to `false`, because anyone can create such a link.

**Security Risk**

Setting the `sanitize_preview` option to `false` can expose your CMS to XSS vulnerabilities if untrusted users have access to the CMS, especially when using [Open Authoring](https://sveltiacms.app/docs/workflows/open). Malicious users could inject harmful scripts into the content, which would then be executed in the browsers of anyone viewing the preview. With Open Authoring, that includes maintainers [reviewing a contribution](https://sveltiacms.app/docs/workflows/open/reviewing#reviewing-in-sveltia-cms) from their Editorial Workflow board, whose sign-in has write access to the repository.

We recommend keeping this option enabled unless disabling it fixes a broken preview and you fully trust all users of your CMS or you’re the sole user.

### Global Field Defaults

You can define default options for all RichText and [Markdown](https://sveltiacms.app/docs/fields/markdown) fields globally using the `field_defaults.richtext` option at the root of your CMS configuration. This allows you to set common configurations for all RichText and Markdown fields in your CMS without having to specify them in each field definition.

The following options can be defined globally:

- `format` (RichText field type only)
- `default`
- `minimal`
- `multiline`
- `modes`
- `buttons`
- `editor_components`
- `toolbar_menus`
- `allow_nested_components`
- `linked_images`
- `captioned_images`
- `image_fields`
- `math`
- `use_emoji_autocomplete`
- `use_markdown_shortcuts`
- `sanitize_preview`

The following example configures all RichText and Markdown fields to use `minimal: true`, disables Markdown shortcuts and enables only the `bold`, `italic` and `link` buttons by default.

```yaml YAML
field_defaults:
  richtext:
    minimal: true
    use_markdown_shortcuts: false
    buttons: [bold, italic, link]
```

```toml TOML
[field_defaults.richtext]
minimal = true
use_markdown_shortcuts = false
buttons = ["bold", "italic", "link"]
```

```json JSON
{
  "field_defaults": {
    "richtext": {
      "minimal": true,
      "use_markdown_shortcuts": false,
      "buttons": ["bold", "italic", "link"]
    }
  }
}
```

```js JavaScript
{
  field_defaults: {
    richtext: {
      minimal: true,
      use_markdown_shortcuts: false,
      buttons: ["bold", "italic", "link"],
    },
  },
}
```

### Examples

#### Standard Markdown Field

This example shows a basic Markdown editor with default settings.

```yaml YAML
- name: body
  label: Body
  widget: richtext
```

```toml TOML
[[fields]]
name = "body"
label = "Body"
widget = "richtext"
```

```json JSON
{
  "name": "body",
  "label": "Body",
  "widget": "richtext"
}
```

```js JavaScript
{
  name: "body",
  label: "Body",
  widget: "richtext",
}
```

#### Standard HTML Field

This example shows a rich text editor that saves content in HTML format.

```yaml YAML
- name: body
  label: Body
  widget: richtext
  format: html
```

```toml TOML
[[fields]]
name = "body"
label = "Body"
widget = "richtext"
format = "html"
```

```json JSON
{
  "name": "body",
  "label": "Body",
  "widget": "richtext",
  "format": "html"
}
```

```js JavaScript
{
  name: "body",
  label: "Body",
  widget: "richtext",
  format: "html",
}
```

#### Basic Markdown Field with Limited Buttons

This example shows a minimal Markdown editor with only bold, italic and link buttons.

```yaml YAML
- name: content
  label: Content
  widget: richtext
  default: To get started, write your **Markdown** content here.
  minimal: true
  buttons: [bold, italic, link]
```

```toml TOML
[[fields]]
name = "content"
label = "Content"
widget = "richtext"
default = "To get started, write your **Markdown** content here."
minimal = true
buttons = ["bold", "italic", "link"]
```

```json JSON
{
  "name": "content",
  "label": "Content",
  "widget": "richtext",
  "default": "To get started, write your **Markdown** content here.",
  "minimal": true,
  "buttons": ["bold", "italic", "link"]
}
```

```js JavaScript
{
  name: "content",
  label: "Content",
  widget: "richtext",
  default: "To get started, write your **Markdown** content here.",
  minimal: true,
  buttons: ["bold", "italic", "link"],
}
```

#### Field with Equations

This example turns on [equations](#equations) for a body field.

```yaml YAML
- name: body
  label: Body
  widget: richtext
  math: true
```

```toml TOML
[[fields]]
name = "body"
label = "Body"
widget = "richtext"
math = true
```

```json JSON
{
  "name": "body",
  "label": "Body",
  "widget": "richtext",
  "math": true
}
```

```js JavaScript
{
  name: 'body',
  label: 'Body',
  widget: 'richtext',
  math: true,
}
```

#### Single-Line Field with Inline Formatting

This example shows a title field that allows bold and italic text and links, but no paragraph or line breaks. The empty `editor_components` list turns off the editor components, including `image`.

```yaml YAML
- name: title
  label: Title
  widget: richtext
  multiline: false
  buttons: [bold, italic, link]
  editor_components: []
```

```toml TOML
[[fields]]
name = "title"
label = "Title"
widget = "richtext"
multiline = false
buttons = ["bold", "italic", "link"]
editor_components = []
```

```json JSON
{
  "name": "title",
  "label": "Title",
  "widget": "richtext",
  "multiline": false,
  "buttons": ["bold", "italic", "link"],
  "editor_components": []
}
```

```js JavaScript
{
  name: "title",
  label: "Title",
  widget: "richtext",
  multiline: false,
  buttons: ["bold", "italic", "link"],
  editor_components: [],
}
```

#### Disabling Code Block Component

This example shows how to disable the `code-block` editor component.

```yaml YAML
- name: content
  label: Content
  widget: richtext
  editor_components: [image]
```

```toml TOML
[[fields]]
name = "content"
label = "Content"
widget = "richtext"
editor_components = ["image"]
```

```json JSON
{
  "name": "content",
  "label": "Content",
  "widget": "richtext",
  "editor_components": ["image"]
}
```

```js JavaScript
{
  name: "content",
  label: "Content",
  widget: "richtext",
  editor_components: ["image"],
}
```

#### Enabling Tables and Horizontal Rules

This example enables the `table` and `hr` editor components along with the default ones.

```yaml YAML
- name: content
  label: Content
  widget: richtext
  editor_components: [code-block, image, table, hr]
```

```toml TOML
[[fields]]
name = "content"
label = "Content"
widget = "richtext"
editor_components = ["code-block", "image", "table", "hr"]
```

```json JSON
{
  "name": "content",
  "label": "Content",
  "widget": "richtext",
  "editor_components": ["code-block", "image", "table", "hr"]
}
```

```js JavaScript
{
  name: "content",
  label: "Content",
  widget: "richtext",
  editor_components: ["code-block", "image", "table", "hr"],
}
```

#### Grouping Toolbar Items into Menus

This example enables tables and horizontal rules, and adds three menus: one for block components, one for section components, and one for less frequently used items. It assumes that custom components named `note`, `youtube` and `hero` have been [registered](https://sveltiacms.app/docs/api/editor-components).

```yaml YAML
- name: content
  label: Content
  widget: richtext
  editor_components: [code-block, image, table, hr, note, youtube, hero]
  toolbar_menus:
    - label: Blocks
      items: [note, youtube]
    - label: Sections
      icon: view_agenda
      items: [hero]
    - label: More
      items: [strikethrough, code, table, hr]
```

```toml TOML
[[fields]]
name = "content"
label = "Content"
widget = "richtext"
editor_components = ["code-block", "image", "table", "hr", "note", "youtube", "hero"]
toolbar_menus = [
  { label = "Blocks", items = ["note", "youtube"] },
  { label = "Sections", icon = "view_agenda", items = ["hero"] },
  { label = "More", items = ["strikethrough", "code", "table", "hr"] },
]
```

```json JSON
{
  "name": "content",
  "label": "Content",
  "widget": "richtext",
  "editor_components": ["code-block", "image", "table", "hr", "note", "youtube", "hero"],
  "toolbar_menus": [
    { "label": "Blocks", "items": ["note", "youtube"] },
    { "label": "Sections", "icon": "view_agenda", "items": ["hero"] },
    { "label": "More", "items": ["strikethrough", "code", "table", "hr"] }
  ]
}
```

```js JavaScript
{
  name: "content",
  label: "Content",
  widget: "richtext",
  editor_components: ["code-block", "image", "table", "hr", "note", "youtube", "hero"],
  toolbar_menus: [
    { label: "Blocks", items: ["note", "youtube"] },
    { label: "Sections", icon: "view_agenda", items: ["hero"] },
    { label: "More", items: ["strikethrough", "code", "table", "hr"] },
  ],
}
```

#### Image Size and Alignment

This example lets users align an image with a CSS class and saves the size along with it. The alt text is required, and images can still have a link and a caption.

```yaml YAML
- name: body
  label: Body
  widget: richtext
  image_fields:
    - src
    - { name: alt, required: true }
    - link
    - caption
    - { name: width, readonly: true }
    - { name: height, readonly: true }
    - name: class
      label: Alignment
      options:
        - { label: Left, value: align-left }
        - { label: Center, value: align-center }
        - { label: Right, value: align-right }
        - { label: Full Width, value: full-width }
```

```toml TOML
[[fields]]
name = "body"
label = "Body"
widget = "richtext"
image_fields = [
  "src",
  { name = "alt", required = true },
  "link",
  "caption",
  { name = "width", readonly = true },
  { name = "height", readonly = true },
  { name = "class", label = "Alignment", options = [
    { label = "Left", value = "align-left" },
    { label = "Center", value = "align-center" },
    { label = "Right", value = "align-right" },
    { label = "Full Width", value = "full-width" },
  ] },
]
```

```json JSON
{
  "name": "body",
  "label": "Body",
  "widget": "richtext",
  "image_fields": [
    "src",
    { "name": "alt", "required": true },
    "link",
    "caption",
    { "name": "width", "readonly": true },
    { "name": "height", "readonly": true },
    {
      "name": "class",
      "label": "Alignment",
      "options": [
        { "label": "Left", "value": "align-left" },
        { "label": "Center", "value": "align-center" },
        { "label": "Right", "value": "align-right" },
        { "label": "Full Width", "value": "full-width" }
      ]
    }
  ]
}
```

```js JavaScript
{
  name: "body",
  label: "Body",
  widget: "richtext",
  image_fields: [
    "src",
    { name: "alt", required: true },
    "link",
    "caption",
    { name: "width", readonly: true },
    { name: "height", readonly: true },
    {
      name: "class",
      label: "Alignment",
      options: [
        { label: "Left", value: "align-left" },
        { label: "Center", value: "align-center" },
        { label: "Right", value: "align-right" },
        { label: "Full Width", value: "full-width" },
      ],
    },
  ],
}
```

An image aligned to the left is saved like this:

```html
<img src="/uploads/dome.jpg" alt="The dome" class="align-left" width="1600" height="900" />
```

The CMS only writes the class names, so add the matching rules to your site’s style sheet.

#### Text Alignment in HTML

This example enables the `align` button in an HTML field, along with a few other buttons.

```yaml YAML
- name: content
  label: Content
  widget: richtext
  format: html
  buttons: [bold, italic, link, heading-two, bulleted-list, align]
```

```toml TOML
[[fields]]
name = "content"
label = "Content"
widget = "richtext"
format = "html"
buttons = ["bold", "italic", "link", "heading-two", "bulleted-list", "align"]
```

```json JSON
{
  "name": "content",
  "label": "Content",
  "widget": "richtext",
  "format": "html",
  "buttons": ["bold", "italic", "link", "heading-two", "bulleted-list", "align"]
}
```

```js JavaScript
{
  name: "content",
  label: "Content",
  widget: "richtext",
  format: "html",
  buttons: ["bold", "italic", "link", "heading-two", "bulleted-list", "align"],
}
```

Source: https://sveltiacms.app/docs/fields/richtext

---

## Markdown Field

The Markdown field type is an alias of the RichText field type, available for backward compatibility with Netlify/Decap CMS. It provides a rich text editor that allows content editors to create and format content using Markdown syntax.

The `widget` property for this field type is `markdown`.

See the [RichText field documentation](https://sveltiacms.app/docs/fields/richtext) for details on the UI, data type and available options.

Note that the [`format`](https://sveltiacms.app/docs/fields/richtext#format) option is not available for the Markdown field type. It saves [MDX](https://sveltiacms.app/docs/mdx) in the body of an `.mdx` file and Markdown anywhere else. Use the RichText field type to save HTML, or to use MDX in other places.

### Examples

#### Standard Markdown Field

This example shows a basic Markdown editor with default settings.

```yaml YAML
- name: body
  label: Body
  widget: markdown
```

```toml TOML
[[fields]]
name = "body"
label = "Body"
widget = "markdown"
```

```json JSON
{
  "name": "body",
  "label": "Body",
  "widget": "markdown"
}
```

```js JavaScript
{
  name: 'body',
  label: 'Body',
  widget: 'markdown',
}
```

Output example:

```markdown Markdown
# Welcome to the Markdown Field

This is a sample paragraph in **Markdown** format.

- Item 1
- Item 2
```

```yaml YAML
body: |
  # Welcome to the Markdown Field

  This is a sample paragraph in **Markdown** format.

  - Item 1
  - Item 2
```

```toml TOML
body = """
# Welcome to the Markdown Field

This is a sample paragraph in **Markdown** format.

- Item 1
- Item 2
"""
```

```json JSON
{
  "body": "# Welcome to the Markdown Field\n\nThis is a sample paragraph in **Markdown** format.\n\n- Item 1\n- Item 2\n"
}
```

We have included a Markdown example output along with YAML, TOML and JSON representations because a field named `body` with the Markdown field type would be stored outside of the front matter in a Markdown file. If the name of the field were different, the content would be stored in the front matter instead. This behavior can be configured using the [`body_field` option](https://sveltiacms.app/docs/collections/entries/formats#body-field-for-front-matter-formats) for collections and collection files.

Source: https://sveltiacms.app/docs/fields/markdown

---

## MDX

[MDX](https://mdxjs.com/) is Markdown with JSX components, JavaScript expressions and `import` and `export` statements. Frameworks like Astro, Docusaurus and Next.js can use it for pages that need more than plain Markdown.

Sveltia CMS lets your editors change the text of an MDX file while everything else in it stays as it was written. You can also [register your components](#adding-forms-for-your-components), so editors can fill them in with a form.

The CMS never runs the code in your content. It only reads the syntax to keep it intact.

### Enabling MDX

Set the [`extension`](https://sveltiacms.app/docs/collections/entries/formats#extension) of your collection to `mdx`. The `body` field, which holds the content below the front matter, is then treated as MDX automatically:

```yaml YAML
collections:
  - name: docs
    label: Docs
    folder: /src/content/docs
    extension: mdx
    fields:
      - { name: title, label: Title }
      - { name: body, label: Body, widget: richtext }
```

```toml TOML
[[collections]]
name = "docs"
label = "Docs"
folder = "/src/content/docs"
extension = "mdx"

[[collections.fields]]
name = "title"
label = "Title"

[[collections.fields]]
name = "body"
label = "Body"
widget = "richtext"
```

```json JSON
{
  "collections": [
    {
      "name": "docs",
      "label": "Docs",
      "folder": "/src/content/docs",
      "extension": "mdx",
      "fields": [
        { "name": "title", "label": "Title" },
        { "name": "body", "label": "Body", "widget": "richtext" }
      ]
    }
  ]
}
```

```js JavaScript
{
  collections: [
    {
      name: "docs",
      label: "Docs",
      folder: "/src/content/docs",
      extension: "mdx",
      fields: [
        { name: "title", label: "Title" },
        { name: "body", label: "Body", widget: "richtext" },
      ],
    },
  ],
}
```

This works with both the [RichText](https://sveltiacms.app/docs/fields/richtext) and [Markdown](https://sveltiacms.app/docs/fields/markdown) field types.

A collection uses one file extension, so manage `.md` and `.mdx` files in the same folder with two separate collections.

#### Using MDX in Other Fields and Files

Set the [`format`](https://sveltiacms.app/docs/fields/richtext#format) option of a RichText field to `mdx` if the CMS can’t tell from the extension, for example when:

- your framework reads `.md` files as MDX, as Docusaurus does by default
- a field in the front matter or a data file holds MDX

```yaml YAML
- name: body
  label: Body
  widget: richtext
  format: mdx
```

```toml TOML
[[fields]]
name = "body"
label = "Body"
widget = "richtext"
format = "mdx"
```

```json JSON
{
  "fields": [
    {
      "name": "body",
      "label": "Body",
      "widget": "richtext",
      "format": "mdx"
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
      format: "mdx",
    },
  ],
}
```

To treat the body of an `.mdx` file as plain Markdown instead, set the option to `markdown`.

### Editing MDX

#### Rich Text Mode

The following syntax is shown as code in the text:

- tags, such as `<Tabs>` and `</Tabs>`
- expressions, such as `{props.name}`, and comments, such as `{/* Note */}`
- `import` and `export` statements

Each piece can be cut, pasted, formatted or removed as a whole, but its code can’t be edited here. The text between an opening and a closing tag is edited as usual.

Editors can’t add code by accident. A brace or a tag typed here is text, so it’s escaped when the entry is saved, e.g. `\{` for `{`. To add or change code, use the raw mode.

If you paste text as Markdown and it has MDX code in it, you’re [asked whether to keep the code](https://sveltiacms.app/docs/fields/richtext#changes-that-would-add-code), because it could do anything on your site.

#### Raw Mode

The `raw` mode shows the MDX source, where everything can be edited. To let editors start in this mode, or to offer nothing else, use the [`modes`](https://sveltiacms.app/docs/fields/richtext#modes) option.

#### Warnings

A mistake in MDX usually makes the build of your site fail. The CMS shows a warning below the editor, with the line number, if:

- a tag isn’t closed, or has no opening tag
- an opening tag and its closing tag aren’t in the same paragraph, list item or quote
- the syntax can’t be read, such as an expression without its closing brace

The entry can still be saved. If the syntax can’t be read, the field can only be edited in the raw mode until it’s fixed.

### Preview

The Preview Pane shows the content without running any code:

- Text is shown with its formatting as usual, also between the tags of a component.
- HTML elements, such as `<div className="note">`, are shown as HTML. Attributes that need JavaScript are left out.
- Expressions, and components without any content, are shown as code.
- `import` and `export` statements and comments are hidden.

Your own components aren’t rendered, because the CMS doesn’t have their code. Register a component to give it a preview, as described below, or use [preview links](https://sveltiacms.app/docs/deployments/previews) to see the actual page.

### Adding Forms for Your Components

Register a [custom editor component](https://sveltiacms.app/docs/api/editor-components) for each component your editors should be able to add or change. It then appears in the Insert menu of the editor, and existing instances open as a form instead of code.

With the `jsx` option, you only have to name the element. The CMS reads and writes the JSX for you, so you don’t need the `pattern`, `fromBlock` and `toBlock` options. It’s the MDX counterpart of the [`tag` option](https://sveltiacms.app/docs/api/editor-components#supporting-other-syntaxes) for other syntaxes.

#### Component without Content

Each field is an attribute with the same name. This example adds a form for `<Tweet id="…" />`:

```js
CMS.registerEditorComponent({
  id: 'tweet',
  label: 'Tweet',
  icon: 'chat',
  jsx: {
    name: 'Tweet',
    import: "import Tweet from '../../components/Tweet.astro'",
  },
  fields: [{ name: 'id', label: 'Tweet ID' }],
  toPreview: ({ id = '' }) => {
    const element = document.createElement('p');

    element.className = 'tweet';
    element.textContent = `Tweet ${id}`;

    return element;
  },
});
```

The `toPreview` function is optional. Without it, the component is shown in the [preview](#preview) like any other. The function can also return a [React element](https://sveltiacms.app/docs/api/editor-components#using-react-for-preview) or mount a component of [another framework](https://sveltiacms.app/docs/api/editor-components#using-a-framework-component-for-preview). If your own component can run in the browser, you can load it on the CMS page and use it there.

#### Component with Content

A field named `children` holds the content between the tags. This example adds a form for a `<Callout>` component that wraps other content. The content has a rich text editor of its own, which also treats it as MDX:

```js
CMS.registerEditorComponent({
  id: 'callout',
  label: 'Callout',
  icon: 'campaign',
  jsx: { name: 'Callout' },
  fields: [
    {
      name: 'type',
      label: 'Type',
      widget: 'select',
      options: ['info', 'warning'],
      default: 'info',
    },
    { name: 'children', label: 'Content', widget: 'richtext' },
  ],
  toPreview: ({ type = 'info', children = '' }) => {
    const element = document.createElement('aside');

    element.className = `callout ${type}`;
    CMS.renderRichText(element, children, { fieldConfig: { format: 'mdx' } });

    return element;
  },
});
```

A component can contain other components, including another instance of itself. The `format` option passed to [`CMS.renderRichText()`](https://sveltiacms.app/docs/api/rendering-markdown) makes the preview handle any MDX within the content. Don’t include the content in a string returned by `toPreview`, as any expressions, comments and JSX tags in it would be shown as they’re written.

#### Options

The `jsx` option is an object with the following properties:

| Property | Default | Description |
| --- | --- | --- |
| `name` | Required | A string for the name of the element, such as `Callout` or `Tabs.Item`. |
| `import` | — | A string for the `import` statement the element needs, on a single line. See [Importing Components](#importing-components) below. |
| `inline` | `false` | A boolean for whether the element is part of the text, like a badge or icon, rather than a block on lines of its own. The content of an inline element is limited to a single line. |

Each field name must be a valid attribute name, so it can’t have a space or start with a number.

The `children` field can be a RichText, Markdown, Text or String field. In a Text or String field, braces, tags and code blocks are escaped, while other Markdown, such as `**bold**` or inline code, still works.

#### How Elements Are Read and Written

An element opens as a form only if all of it can be edited there. Otherwise, it’s shown as code like any other tag, so nothing is lost.

An attribute can be a string, number, boolean, array or object. The element stays as code if:

- it has an attribute without a field of the same name, or `{...props}`
- the value of an attribute is any other expression, such as `{items.length}`
- the value doesn’t suit the field type, such as `size="5"` for a Number field, which holds `size={5}`
- it has content, but there is no `children` field
- its closing tag has anything besides the name, such as a comment
- it’s a block, but its tags aren’t on lines of their own
- it’s a block that is indented, or within a list item or quote
- it’s an inline element that runs over more than one line
- its content is indented and has a string that runs over several lines, as the indentation is part of the string

An element you haven’t edited is saved as written. If you only change its content, its opening tag is kept. Otherwise, the attributes are written in the order of the fields. Empty values are left out, and so is `false`, unless the `default` of the field is `true`.

If you need a syntax of your own, use the `pattern`, `fromBlock` and `toBlock` options instead. The output of `toBlock` is saved as is, so it has to be valid MDX.

#### Importing Components

If you set the `import` property, the statement is added to the top of the field when an editor inserts the component, unless the name is imported or declared there already. Keep the following in mind:

- The statement is the same for every entry. A relative path only works if all entries are at the same depth, so use an alias like `@components/Tweet.astro` if your framework supports it.
- The statement stays when the component is removed.
- The statement also stays if you insert a component within another one and then cancel its dialog.
- No statement is added in the raw mode, when a component is pasted from another entry, or in a field with the [`multiline`](https://sveltiacms.app/docs/fields/richtext#multiline) option disabled.

You can also provide a component to all MDX files in your framework, so they don’t need an `import` statement. In that case, leave out the `import` property. See the guides for [Astro](https://docs.astro.build/en/guides/integrations-guide/mdx/#passing-components-to-mdx-content), [Docusaurus](https://docusaurus.io/docs/markdown-features/react#mdx-component-scope) and [Next.js](https://nextjs.org/docs/app/guides/mdx#using-custom-styles-and-components).

### Good to Know

- **An unchanged body is saved as is.** Once the content is changed in the rich text mode, the editor writes Markdown in its own style, such as `_text_` for `*text*`, but MDX syntax shown as code keeps its source. Only a line break within it may be replaced with a space, where MDX would otherwise read the next line as a new block.
- **Pasting the same `import` statement twice is an error in MDX.** The CMS doesn’t warn about it, so watch out when you copy the top of a page and paste it into the same page.
- **Nested quotes and lists need care.** A list in a quote, for example, is shown as Markdown source in the rich text mode. If it has MDX in it, edit it in the raw mode.
- **Moving an image updates Markdown images and HTML tags like `<img src="…" />`**, but not a path in an attribute of your component, an expression or an `import` statement.
- **Google Cloud Translation breaks MDX syntax.** Use one of the AI services to [translate](https://sveltiacms.app/docs/integrations/ai/translation) the body, and check the result.

Source: https://sveltiacms.app/docs/mdx

---

## Code Field

The Code field type provides a code editor with syntax highlighting for various programming languages. It allows users to write and edit code snippets easily within the CMS.

### User Interface

#### Editor

A [Lexical](https://lexical.dev/)-based code editor with syntax highlighting and line numbers. The highlighting comes from Lexical’s [Shiki](https://shiki.style/) integration, which supports [more than 240 languages](https://shiki.style/languages). Users can pick the language from a dropdown list, unless the [`allow_language_selection`](#allow-language-selection) option is `false`.

**Breaking change from Netlify/Decap CMS**

Sveltia CMS does not support the theme and keymap inline settings, along with support for some languages, as we have moved away from CodeMirror to Lexical. We may add user settings for themes in the future.

#### Preview

A read-only view of the code snippet with syntax highlighting.

### Data Type

An object with the following structure:

```json
{ "code": "string", "lang": "string" }
```

The object keys can be customized using the `keys` option.

If the `output_code_only` option is set to `true`, the data type will be a string containing only the code.

### Data Validation

- If the `required` option is set to `true`, the code must not be an empty string.
- If the `pattern` option is provided, the code must match the specified regular expression pattern.

### Options

In addition to the [common field options](https://sveltiacms.app/docs/field-options), the Code field supports the following options:

#### Required Options

##### `widget`

- **Type**: `string`
- **Default**: `string`

Must be set to `code`.

#### Optional Options

**Breaking change from Netlify/Decap CMS**

Sveltia CMS uses [Shiki](https://shiki.style/) for syntax highlighting. Therefore, the list of supported languages differs from that of Netlify/Decap CMS, which uses [CodeMirror](https://codemirror.net/).

This affects the `default_language` option and the language used in the `default` option, along with the language selection dropdown in the UI.

##### `default`

- **Type**: `object` or `string`
- **Default**: `{ code: "", lang: "" }`

The default value for the field, where `code` is a code snippet and `lang` is any valid programming language supported by [Shiki](https://shiki.style/languages). If the [`keys`](#keys) option is set, use its property names instead.

If `output_code_only` is `true`, this should be a string containing the default code. A string is also accepted otherwise, in which case it’s taken as the code with no language.

An object default with a property that isn’t one of the [`keys`](#keys), or an object default with `output_code_only` set to `true`, is reported as a config validation error on the login screen, because the value would otherwise be dropped.

##### `keys`

- **Type**: `object`
- **Default**: `{ code: "code", lang: "lang" }`

An object that defines the keys used in the data object. The default keys are `code` for the code snippet and `lang` for the programming language.

If `output_code_only` is `true`, this option is ignored.

##### `output_code_only`

- **Type**: `boolean`
- **Default**: `false`

If set to `true`, the field will store and return only the code as a string, instead of an object containing both code and language.

##### `allow_language_selection`

- **Type**: `boolean`
- **Default**: `true`

If set to `false`, the language selection dropdown will be hidden, and the language will default to an empty string or the value specified in the `default` option.

**Note for Netlify/Decap CMS users**

The [Netlify/Decap CMS document](https://decapcms.org/docs/widgets/#Code) says the default value for the `allow_language_selection` option is `false`, but it’s actually `true`. The default value in Sveltia CMS is also `true`.

##### `default_language`

- **Type**: `string`
- **Default**: `""`

The default programming language for the code editor. See the [list of supported languages](https://shiki.style/languages) on the Shiki website for valid values.

##### `wrap`

- **Type**: `boolean`
- **Default**: `false`

Whether to wrap long lines in the code editor. The line numbers stay aligned with the lines they belong to. Users can still turn wrapping on or off with the switch on the editor’s toolbar, which only changes the view, not the saved value.

### Examples

#### Basic Example

The simplest configuration of a Code field:

```yaml YAML
- widget: code
  label: Code Snippet
  name: code_snippet
```

```toml TOML
[[fields]]
name = "code_snippet"
label = "Code Snippet"
widget = "code"
```

```json JSON
{
  "name": "code_snippet",
  "label": "Code Snippet",
  "widget": "code"
}
```

```js JavaScript
{
  name: "code_snippet",
  label: "Code Snippet",
  widget: "code",
}
```

Output example:

```yaml YAML
code_snippet:
  code: |
    function greet() {
      console.log("Hello, World!");
    }
  lang: js
```

```toml TOML
[code_snippet]
code = """function greet() {
  console.log("Hello, World!");
}"""
lang = "js"
```

```json JSON
{
  "code_snippet": {
    "code": "function greet() {\n  console.log(\"Hello, World!\");\n}",
    "lang": "js"
  }
}
```

#### Code Only Output

This example configures the field to output only the code as a string:

```yaml YAML
- widget: code
  label: Code Only
  name: code_only
  output_code_only: true
```

```toml TOML
[[fields]]
name = "code_only"
label = "Code Only"
widget = "code"
output_code_only = true
```

```json JSON
{
  "name": "code_only",
  "label": "Code Only",
  "widget": "code",
  "output_code_only": true
}
```

```js JavaScript
{
  name: "code_only",
  label: "Code Only",
  widget: "code",
  output_code_only: true,
}
```

Output example:

```yaml YAML
code_only: |
  function greet() {
    console.log("Hello, World!");
  }
```

```toml TOML
code_only = """function greet() {
  console.log("Hello, World!");
}"""
```

```json JSON
{
  "code_only": "function greet() {\n  console.log(\"Hello, World!\");\n}"
}
```

#### Custom Keys and Default Value

This example customizes the keys used in the data object and sets a default value, with language selection disabled:

```yaml YAML
- widget: code
  label: Custom Code
  name: custom_code
  allow_language_selection: false
  keys:
    code: source_code
    lang: language
  default:
    source_code: "console.log('Hello, World!');"
    language: js
```

```toml TOML
[[fields]]
name = "custom_code"
label = "Custom Code"
widget = "code"
allow_language_selection = false
[keys]
code = "source_code"
lang = "language"
[default]
source_code = "console.log('Hello, World!');"
language = "js"
```

```json JSON
{
  "name": "custom_code",
  "label": "Custom Code",
  "widget": "code",
  "allow_language_selection": false,
  "keys": {
    "code": "source_code",
    "lang": "language"
  },
  "default": {
    "source_code": "console.log('Hello, World!');",
    "language": "js"
  }
}
```

```js JavaScript
{
  name: "custom_code",
  label: "Custom Code",
  widget: "code",
  allow_language_selection: false,
  keys: {
    code: "source_code",
    lang: "language",
  },
  default: {
    source_code: "console.log('Hello, World!');",
    language: "js",
  },
}
```

Output example:

```yaml YAML
custom_code:
  source_code: "console.log('Hello, World!');"
  language: js
```

```toml TOML
[custom_code]
source_code = "console.log('Hello, World!');"
language = "js"
```

```json JSON
{
  "custom_code": {
    "source_code": "console.log('Hello, World!');",
    "language": "js"
  }
}
```

Source: https://sveltiacms.app/docs/fields/code
