# Live Preview, Astro Plugin and Eleventy Plugin

Showing the real page of an entry in the Preview Pane: the `editor.live_preview` option, the official Astro plugin with its content loader, the official Eleventy plugin, and the protocol for supporting live preview on a site built with any other framework. For setting up those frameworks without a plugin, see `frameworks-js.md`. For custom preview templates, see `api-previews.md`.

Generated from the Sveltia CMS documentation. Do not edit by hand.

## Live Preview

With live preview, the [Preview Pane](https://sveltiacms.app/docs/ui/content-editor/previews) shows the page your site would make from the entry you’re editing, instead of a plain list of its fields. The page has your site’s own layout, components and styles, and is updated as you type, before anything is saved.

The feature is off by default because your site has to support it.

### Requirements

Sveltia CMS doesn’t know how your site is built, so something else has to turn a draft into a page. How that works depends on your framework:

| Site | How it works |
| --- | --- |
| Astro | Our [Astro plugin](https://sveltiacms.app/docs/frameworks/astro/plugin) renders your pages, with no changes to the pages themselves. |
| Eleventy | Our [Eleventy plugin](https://sveltiacms.app/docs/frameworks/eleventy/plugin) does the same, but only on the development server. |
| Any other framework | A page on your site receives the draft from the CMS and updates itself. You add a small script to the page; see [Live Preview Protocol](https://sveltiacms.app/docs/api/live-preview). |

If a plugin and a script are both set up, the plugin is used.

### Enabling Live Preview

Set the `editor.live_preview` option to `true`, and tell the CMS where each entry’s page is with the [`preview_path`](https://sveltiacms.app/docs/collections/entries/previews) option:

```yaml YAML
editor:
  live_preview: true
collections:
  - name: posts
    label: Posts
    folder: /src/content/posts
    preview_path: /blog/{{slug}}
    fields:
      - { name: title, label: Title }
      - { name: body, label: Body, widget: richtext }
```

```toml TOML
[editor]
live_preview = true
[[collections]]
name = "posts"
label = "Posts"
folder = "/src/content/posts"
preview_path = "/blog/{{slug}}"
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
  "editor": {
    "live_preview": true
  },
  "collections": [
    {
      "name": "posts",
      "label": "Posts",
      "folder": "/src/content/posts",
      "preview_path": "/blog/{{slug}}",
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
  editor: {
    live_preview: true,
  },
  collections: [
    {
      name: "posts",
      label: "Posts",
      folder: "/src/content/posts",
      preview_path: "/blog/{{slug}}",
      fields: [
        { name: "title", label: "Title" },
        { name: "body", label: "Body", widget: "richtext" },
      ],
    },
  ],
}
```

Like the [`preview` option](https://sveltiacms.app/docs/ui/content-editor/previews#disabling-previews), `live_preview` can also be set on a specific collection, a file in a file collection or a [Hugo index file](https://sveltiacms.app/docs/collections/entries/listings#managing-hugo-s-special-index-file). The most specific one wins.

Content without a `preview_path`, such as a data file, keeps the built-in preview.

### Using the Preview

The preview is updated shortly after each change, including uploaded images that haven’t been saved yet. With [i18n support](https://sveltiacms.app/docs/i18n), it shows the page in the language of the pane.

You can also [check the page at different screen sizes](https://sveltiacms.app/docs/ui/content-editor/previews#previewing-at-different-screen-sizes).

If the page can’t be updated, the last good version stays in place and a message explains why. For example, the entry may have a value your site doesn’t accept, or the address of a new entry’s page may depend on a field you haven’t filled in yet.

The built-in preview, or your [custom preview template](https://sveltiacms.app/docs/api/preview-templates), is shown while the page is loading and whenever live preview isn’t available. See [Troubleshooting](#troubleshooting).

#### Linking the Page to the Fields

To let users click a part of the page to highlight its field in the Edit Pane, add the `data-key-path` attribute to elements in your site’s templates:

```html
<h1 data-key-path="title">…</h1>
<p data-key-path="author.name">…</p>
```

The value is the key path of the field, in the [same format as in custom preview templates](https://sveltiacms.app/docs/api/preview-templates#linking-to-the-edit-pane). Scroll synchronization uses the attribute as well, to line up the page with the field being edited.

The attribute is optional. With our plugins, links and forms in the preview are turned off, so you can click anywhere on the page.

### Security

A draft can contain HTML and scripts written by someone else, such as an [Open Authoring](https://sveltiacms.app/docs/workflows/open) contributor. The preview keeps them away from your sign-in:

- With our plugins, scripts never run in the preview.
- With other frameworks, the page’s scripts do run, as they update the page. The page is sandboxed, so they can’t reach the CMS or your access token. See [Handling Untrusted Content](https://sveltiacms.app/docs/api/live-preview#handling-untrusted-content) for what the page itself should do.

Unsaved changes are only sent to the page or plugin that shows them, not to Sveltia CMS or any other service.

#### Content Security Policy

If your admin page has a [Content Security Policy](https://sveltiacms.app/docs/security/csp), it may need changes:

- **Astro and Eleventy plugins**: The preview follows the policy of the admin page, not that of your site. Allow the images, fonts and styles your pages load from other origins, e.g. `font-src https://fonts.gstatic.com;`.
- **Other frameworks**: Add your site’s origin to `frame-src`, or `'self'` if the CMS is on the same origin. Your site must also allow the CMS to show it in a frame, which the `X-Frame-Options` header or the `frame-ancestors` directive can prevent.

### Troubleshooting

When live preview isn’t available, a note above the built-in preview says so, and your browser’s console may have more details. Check the following:

- **No note at all**: The entry’s collection or file has no `preview_path`, or `live_preview` is overridden at a more specific level. The console shows a configuration warning if the option is on but no path is set.
- **Astro**: The admin page needs a [link to the preview renderer](https://sveltiacms.app/docs/frameworks/astro/plugin#using-your-own-admin-page). On the live site, the preview also has to be [turned on](https://sveltiacms.app/docs/frameworks/astro/plugin#live-site-preview).
- **Eleventy**: The preview only works on the development server, in a browser on the same computer. It also shows an error for some [template code in drafts](https://sveltiacms.app/docs/frameworks/eleventy/plugin#template-code-in-drafts).
- **Other frameworks**: The page has five seconds to tell the CMS that it’s ready. Open the page by itself to see whether it has errors, then check the [notes on origins](https://sveltiacms.app/docs/api/live-preview#same-or-different-origin).
- **“The site has no page for this entry”**: The `preview_path` doesn’t match the page’s real path.

Source: https://sveltiacms.app/docs/ui/content-editor/live-preview

---

## Astro Plugin

[`@sveltia/cms-astro`](https://github.com/sveltia/sveltia-cms-integrations/tree/main/packages/astro) is our official [Astro](https://astro.build/) integration. It offers:

- [Live preview](https://sveltiacms.app/docs/ui/content-editor/live-preview) of your real pages in the Content Editor, with your own layouts, components and styles
- An admin page, made for you if your site doesn’t have one
- A [content loader](https://sveltiacms.app/docs/frameworks/astro/content-loader) that reads your CMS configuration, so you don’t have to describe your collections twice

**Info**

The plugin is new and depends on parts of Astro that aren’t a public API, so an Astro update can break the preview. Your site itself isn’t affected: if the preview can’t be made, or your version of Astro isn’t supported, the build goes on without it and tells you why.

### Requirements

- Astro 7
- Node.js 22.23.4 or later
- The latest version of Sveltia CMS
- macOS or Linux (the plugin hasn’t been tested on Windows)

### Setup

Install the package:

```bash npm
npm install @sveltia/cms-astro
```

```bash yarn
yarn add @sveltia/cms-astro
```

```bash pnpm
pnpm add @sveltia/cms-astro
```

```bash bun
bun add @sveltia/cms-astro
```

Add it to your Astro configuration:

```js astro.config.mjs
import sveltiaCMS from '@sveltia/cms-astro';
import { defineConfig } from 'astro/config';

export default defineConfig({
  site: 'https://www.example.com',
  integrations: [sveltiaCMS()],
});
```

```ts astro.config.ts
import sveltiaCMS from '@sveltia/cms-astro';
import { defineConfig } from 'astro/config';

export default defineConfig({
  site: 'https://www.example.com',
  integrations: [sveltiaCMS()],
});
```

Then turn on live preview in your CMS configuration, with the path of each entry’s page:

```yaml public/admin/config.yml
editor:
  live_preview: true
collections:
  - name: blog
    label: Blog
    folder: src/content/blog
    preview_path: /blog/{{slug}}
    # …
```

Start the development server with `astro dev`, open `/admin/`, and edit an entry. The Preview Pane shows its page.

#### Writing the CMS Configuration in JavaScript

Instead of `config.yml`, you can pass the [CMS configuration](https://sveltiacms.app/docs/config-basics) to the plugin as an object:

```js astro.config.mjs
import sveltiaCMS from '@sveltia/cms-astro';
import { defineConfig } from 'astro/config';

export default defineConfig({
  site: 'https://www.example.com',
  integrations: [
    sveltiaCMS({
      /** @type {import('@sveltia/cms').CmsConfig} */
      config: {
        backend: { name: 'github', repo: 'user/repo' },
        media_folder: 'public/uploads',
        editor: { live_preview: true },
        collections: [
          {
            name: 'blog',
            label: 'Blog',
            folder: 'src/content/blog',
            preview_path: '/blog/{{slug}}',
            fields: [{ name: 'title', label: 'Title', widget: 'string' }],
          },
        ],
      },
    }),
  ],
});
```

```ts astro.config.ts
import type { CmsConfig } from '@sveltia/cms';
import sveltiaCMS from '@sveltia/cms-astro';
import { defineConfig } from 'astro/config';

const config: CmsConfig = {
  backend: { name: 'github', repo: 'user/repo' },
  media_folder: 'public/uploads',
  editor: { live_preview: true },
  collections: [
    {
      name: 'blog',
      label: 'Blog',
      folder: 'src/content/blog',
      preview_path: '/blog/{{slug}}',
      fields: [{ name: 'title', label: 'Title', widget: 'string' }],
    },
  ],
};

export default defineConfig({
  site: 'https://www.example.com',
  integrations: [sveltiaCMS({ config })],
});
```

The admin page then starts the CMS with that object, as with the [`CMS.init()` method](https://sveltiacms.app/docs/api/initialization), and the [content loader](https://sveltiacms.app/docs/frameworks/astro/content-loader) uses it too.

The `CmsConfig` type is optional. It gives you autocompletion and type checking in your code editor, and requires the `@sveltia/cms` package as a development dependency.

**Warning**

The [Configuration Editor](https://sveltiacms.app/docs/ui/config-editor) can’t edit a configuration passed this way, as it only works with a file. If you want to change the configuration within the CMS, use `config.yml` instead.

Keep these points in mind as well:

- The object is written to the admin page, so **anyone can read it**. Don’t put a private environment variable in it.
- It can hold data and regular expressions, but not functions.
- An existing `config.yml` is ignored.
- The plugin has to make the admin page. If your site has its own, the build stops with an error. Remove the page, or set `generateAdminPage` to `false` and call `CMS.init()` there yourself.
- The admin page has an inline script. If your site has a [Content Security Policy](https://sveltiacms.app/docs/security/csp), it has to allow the script.

#### Using Your Own Admin Page

If your site has its own admin page, such as `public/admin/index.html`, the plugin leaves it alone. Add this line to its `<head>`:

```html
<link rel="cms-preview-renderer" href="/admin/cms-preview/worker.js" />
```

If your site uses Astro’s [`base`](https://docs.astro.build/en/reference/configuration-reference/#base) option, put the base path first, e.g. `/docs/admin/cms-preview/worker.js`. Astro shows a warning with the exact line to add if it’s missing.

You can keep the line even if you don’t use the live site preview. The plugin removes it from the built page when there’s no renderer to link to.

### Development Server Preview

The preview works on the development server as soon as the plugin is installed. Drafts are rendered by the server itself, so changes to your templates show up too.

Other entries and images are read from your disk. If you use a remote [backend](https://sveltiacms.app/docs/backends) rather than the [local workflow](https://sveltiacms.app/docs/workflows/local), run `git pull` to get content saved elsewhere.

#### MDX

MDX files can contain code, and compiling a draft would run that code on your computer. By default, you can preview changes to the front matter of a saved MDX entry, but not to its body or layout, nor a new MDX entry.

To preview those as well, set the `allowMDXCode` option to `true`. Only do so if you trust everyone who can propose changes to your content, as well as every program and user on your computer: any of them can then run code through the development server. The option has no effect in a browser on another device or through a tunnel.

#### Using Another Device

By default, only your own computer can use the preview, at `localhost`. To use it from another device, such as a phone, or through a tunnel, add the host name you open the server with to the `devHosts` option. The names in the `server.allowedHosts` option of Astro don’t count.

**Warning**

Any device that can reach the server can then use the preview, whatever host names you list. Only set this option on a network you trust.

### Live Site Preview

By default, the preview only works on the development server. To give editors the same preview on your live site, turn on the `deployedPreview` option:

```js astro.config.mjs
integrations: [
  sveltiaCMS({
    deployedPreview: true,
  }),
],
```

Your build then adds a preview renderer to the admin folder. It runs in the editor’s browser, so you don’t need a server, and drafts stay in the browser. It uses your templates as of the last build.

#### What Becomes Public

The renderer is a set of files on your site, so **anyone can download it**, even without signing in to the CMS. It has:

- the compiled code of your pages and components, including the scripts in their front matter
- what that code imports, such as packages and the values in your `package.json`
- what your Astro configuration and integrations put in the code while they’re set up, such as the result of a request or the name of the build machine
- public environment variables

It doesn’t contain:

- entries, data files or the names of content files: the CMS supplies them after the user signs in
- private environment variables

To make sure of this, the plugin builds the renderer from a temporary copy of your project that only has code, and with public environment variables only. It then checks the result. If anything looks wrong, the renderer isn’t published, and your site is built without it.

Before you turn on the option, make sure that:

- **No secret is written in your code.** An API key in a page or component would be published. Read it from a private environment variable instead.
- **Your code can be public.** Code comments are removed, but texts, URLs, HTML comments and logic in your templates can be read.
- **You trust your dependencies.** The temporary copy keeps private files out of the way of ordinary tools, but it isn’t a sandbox: a malicious package could still read your project or use the network, as it could in any build.

#### Private Environment Variables

A page that uses a private environment variable is rendered without its value. If a page needs one and the value may be public, name the variable in the `allowedEnv` option.

Variables that start with `PUBLIC_`, those declared public in [`env.schema`](https://docs.astro.build/en/guides/environment-variables/#type-safe-environment-variables) and those that GitHub Actions, Netlify, Vercel and Cloudflare Pages set to describe a build, such as `CONTEXT` or `VERCEL_ENV`, are always available.

#### Limitations

The live site preview can’t show everything the development server can:

- **MDX**: Pages that use MDX entries show an error.
- **Pages rendered on demand**: Only [prerendered](https://docs.astro.build/en/guides/on-demand-rendering/) pages can be previewed. Live content collections aren’t supported either.
- **Custom content loaders**: Their entries appear to be missing, as the CMS can’t supply them. List the collections in `embedCollections` to include their data as of the last build. All of it becomes public, except entries marked as drafts.
- **Markdown plugins**: Markdown is rendered without your remark or rehype plugins. To use them, export your Markdown processor from a module and name it in the `markdownProcessor` option. It has to run in a browser.
- **Node.js modules**: A page that uses modules such as `node:fs` while it’s rendered shows an error.
- **Code ignored by Git**: Generated code in your `.gitignore` isn’t included, so pages that need it can’t be previewed.
- **GitLab and Gitea/Forgejo**: Entries other than the one being edited are formatted by the CMS, so the page may differ slightly if a file was edited by hand.
- **Cloudflare**: Set `prerenderEnvironment: 'node'` in the options of the Cloudflare adapter. Pages prerendered in Cloudflare’s own runtime can’t be previewed.
- **JavaScript configuration**: If you pass the CMS configuration to `CMS.init()` on your own admin page, the renderer isn’t made. Use a file or the [`config` option](#writing-the-cms-configuration-in-javascript) instead.

In both kinds of preview, scripts don’t run, so interactive components appear as they do before their scripts load.

#### Effects on Your Build

The code of your site is built a second time for the renderer, so the build takes longer, and the renderer can add over 10 MB to its output. Only editors download it. Your Astro configuration and the setup of your integrations also run twice, including any requests they make.

The build needs a temporary folder it can write to, which hosting services normally provide.

### Options

All options are optional.

| Option | Default | Description |
| --- | --- | --- |
| `adminPath` | `/admin` | The path of the admin page. |
| `config` | — | The [CMS configuration as an object](#writing-the-cms-configuration-in-javascript), used instead of `config.yml`. The Configuration Editor can’t edit it. |
| `generateAdminPage` | See description | Whether to make the admin page. By default, the plugin makes one unless your site has its own. With `true`, or with the `config` option, it’s an error if there is one. |
| `deployedPreview` | `false` | Whether to add the [live site preview](#live-site-preview). |
| `allowedEnv` | `[]` | Names of [private environment variables](#private-environment-variables) that the live site preview can use. **Their values can become public.** |
| `embedCollections` | `[]` | Names of Astro collections to include in the live site preview because the CMS can’t supply them. **All their data becomes public**, except entries marked as drafts. |
| `markdownProcessor` | — | The path of a module, relative to the project root, whose default export is your Markdown processor. Used by the live site preview. |
| `devHosts` | `[]` | Host names, other than `localhost`, that can [use the development server preview](#using-another-device). |
| `allowMDXCode` | `false` | Whether to [compile edited MDX](#mdx) on the development server. **It lets any program on your computer run code through the server.** |

Source: https://sveltiacms.app/docs/frameworks/astro/plugin

---

## Astro Content Loader

An Astro site normally describes its content twice: in the CMS configuration, and as a [content collection](https://docs.astro.build/en/guides/content-collections/) with a [Zod](https://zod.dev/) schema. If the two differ, an entry saved with the CMS can break your build.

The content loader in our [Astro plugin](https://sveltiacms.app/docs/frameworks/astro/plugin) avoids this. It reads your CMS configuration, finds the files of a collection and generates its schema and TypeScript types.

You can use it without the live preview, and for some of your collections only.

### Setup

[Install the plugin](https://sveltiacms.app/docs/frameworks/astro/plugin#setup), then use `sveltiaLoader` with the name of a CMS collection or singleton:

```ts src/content.config.ts
import { defineCollection } from 'astro:content';
import { sveltiaLoader } from '@sveltia/cms-astro/loader';

export const collections = {
  blog: defineCollection({ loader: sveltiaLoader('blog') }),
  authors: defineCollection({ loader: sveltiaLoader('authors') }),
};
```

There’s no `schema` or folder to write. Use the collections with `getCollection()` and `getEntry()` as usual.

The loader reads `public/admin/config.yml`, or the files your `public/admin/index.html` [links to](https://sveltiacms.app/docs/config-basics#custom-configuration-file-path). If you [pass the configuration to `sveltiaCMS()`](https://sveltiacms.app/docs/frameworks/astro/plugin#writing-the-cms-configuration-in-javascript), the loader uses that. If it’s elsewhere, use the loader’s own [`config` option](#options). Restart the development server after changing the CMS configuration.

### Generated Schema

Each field becomes a property with a matching type:

| Field Type | Value in Astro |
| --- | --- |
| Boolean | A boolean, `false` if nothing was saved. |
| Code | An object with the code and language, or a string with `output_code_only`. |
| DateTime | A `Date`. A time-only field, or one saved as written with `date_format: false`, is a string. |
| Image | The metadata of an image in `src` that [Astro can optimize](https://docs.astro.build/en/guides/images/), or a string for a file in the `public` folder or a URL. |
| KeyValue | An object with string values, empty if nothing was saved. |
| List, and any field with `multiple: true` | An array, empty if nothing was saved. |
| Number | A number, unless `value_type` says otherwise. |
| Object | An object. With [variable types](https://sveltiacms.app/docs/fields/object#types), a union of them. |
| Relation | A [reference](https://docs.astro.build/en/guides/content-collections/#defining-collection-references) to the entry. See [Relation Fields](#relation-fields). |
| Select | One of the options. |
| SEO, and DateTime, Image or Video with the `fields` option | An object with the properties you listed. |
| Color, File, Map, RichText, String, Text, UUID and Video | A string. |

The value of a Hidden field, or of a [custom field type](https://sveltiacms.app/docs/api/field-types), may not have a specific type. Use the [`schema` option](#extending-the-schema) to add one.

If a collection has the `preview_path` option, the properties that the CMS writes for [`aliases_field` and `permalink_field`](https://sveltiacms.app/docs/collections/entries/permalinks) are included as well.

An optional field that was left empty is `undefined`, however the CMS saved it, so you don’t need the [`omit_empty_optional_fields`](https://sveltiacms.app/docs/data-output#controlling-data-output) option.

The body of a Markdown file isn’t part of the data. Render it with `render()` as usual.

A property in a file that isn’t in the CMS configuration is left out, with a warning. Add it with the [`schema` option](#extending-the-schema).

#### Entry IDs

An entry has the same ID as with Astro’s `glob()` loader, e.g. `my-first-post` for `my-first-post.md`.

With [i18n support](https://sveltiacms.app/docs/i18n), the ID starts with the locale, e.g. `fr/my-first-post`. If you load a single language with the `locale` option, the locale is left out.

#### Relation Fields

A Relation field becomes a reference that you can pass to `getEntry()`, provided that:

- the related collection is a single entry collection that’s also loaded with `sveltiaLoader`
- the field stores the slug, which is the default [`value_field`](https://sveltiacms.app/docs/fields/relation#value-field), or `{{locale}}/{{slug}}` if the related collection has i18n support

Otherwise, the saved value is kept as it is.

If the same CMS collection is loaded into more than one Astro collection, say which one to refer to with the `references` option:

```ts
sveltiaLoader('blog', { references: { authors: 'authors' } });
```

### Extending the Schema

To add or change properties, pass a function to the `schema` option. It receives the generated schema, along with Zod as `z` and Astro’s `image` helper:

```ts src/content.config.ts
import { defineCollection } from 'astro:content';
import { sveltiaLoader } from '@sveltia/cms-astro/loader';

export const collections = {
  blog: defineCollection({
    loader: sveltiaLoader('blog', {
      schema: (schema, { z }) => schema.extend({ readingTime: z.number().default(3) }),
    }),
  }),
};
```

#### Using Your Own Loader

If you only want the schema, use `sveltiaSchema` with any other loader:

```ts src/content.config.ts
import { defineCollection } from 'astro:content';
import { glob } from 'astro/loaders';
import { sveltiaSchema } from '@sveltia/cms-astro/loader';

export const collections = {
  blog: defineCollection({
    loader: glob({ pattern: '**/*.md', base: './src/content/blog' }),
    schema: sveltiaSchema('blog'),
  }),
};
```

`sveltiaSchema` takes the same options as `sveltiaLoader`, except `schema`.

### Options

Pass options as the second argument. All of them are optional.

| Option | Default | Description |
| --- | --- | --- |
| `config` | See [Setup](#setup) | The CMS configuration: the path of a file, a list of paths or an object. Paths are relative to `root`. |
| `file` | — | The name of a file in a [file collection](https://sveltiacms.app/docs/collections/files). Required if the files of the collection have different fields. |
| `indexFile` | `false` | Whether to load the [index file](https://sveltiacms.app/docs/collections/entries/listings#managing-hugo-s-special-index-file) of the collection instead of its entries. |
| `locale` | — | Loads one language only, without the locale in the entry IDs. |
| `references` | — | An object that maps the name of a related CMS collection to that of an Astro collection, or to `false` to keep the saved value. See [Relation Fields](#relation-fields). |
| `repoRoot` | `root` | The folder that the paths in the CMS configuration start from, relative to `root`. In a monorepo, it’s usually the root of the repository, e.g. `../..`. |
| `root` | The working directory | The root of the Astro project. |
| `schema` | — | A function that [extends or replaces the generated schema](#extending-the-schema). |

Source: https://sveltiacms.app/docs/frameworks/astro/content-loader

---

## Eleventy Plugin

[`@sveltia/cms-eleventy`](https://github.com/sveltia/sveltia-cms-integrations/tree/main/packages/eleventy) is our official [Eleventy](https://www.11ty.dev/) plugin. It offers:

- [Live preview](https://sveltiacms.app/docs/ui/content-editor/live-preview) of your real pages in the Content Editor, with your own layouts and styles
- An optional admin page, made for you

The preview only works on the development server. On your live site, the CMS shows the built-in preview instead.

**Info**

The plugin is new and depends on parts of Eleventy that aren’t a public API, so an Eleventy update can break the preview. Your builds don’t depend on it.

### Requirements

- Eleventy 3.2 or later (the version 4 alpha is also tested)
- Node.js 22.23.4 or later
- The latest version of Sveltia CMS
- macOS or Linux (the plugin hasn’t been tested on Windows)

### Setup

Install the package:

```bash npm
npm install @sveltia/cms-eleventy
```

```bash yarn
yarn add @sveltia/cms-eleventy
```

```bash pnpm
pnpm add @sveltia/cms-eleventy
```

```bash bun
bun add @sveltia/cms-eleventy
```

Add it to your Eleventy configuration:

```js ESM
import sveltiaCMS from '@sveltia/cms-eleventy';

export default function (eleventyConfig) {
  eleventyConfig.addPlugin(sveltiaCMS);
}
```

```js CommonJS
const { default: sveltiaCMS } = require('@sveltia/cms-eleventy');

module.exports = function (eleventyConfig) {
  eleventyConfig.addPlugin(sveltiaCMS);
};
```

```ts TypeScript
import sveltiaCMS from '@sveltia/cms-eleventy';

export default function (eleventyConfig: any) {
  eleventyConfig.addPlugin(sveltiaCMS);
}
```

Eleventy 3 doesn’t look for a TypeScript configuration file, so pass the filename to each command, e.g. `npx @11ty/eleventy --config=eleventy.config.ts`. Eleventy 4 finds `eleventy.config.ts` by itself.

Then turn on live preview in your CMS configuration, with the path of each entry’s page:

```yaml admin/config.yml
editor:
  live_preview: true
collections:
  - name: posts
    label: Posts
    folder: posts
    preview_path: /posts/{{slug}}/
    # …
```

Start the development server with `npx @11ty/eleventy --serve`, open `/admin/` on `localhost`, and edit an entry. The Preview Pane shows its page.

If your site already has an [admin page](https://sveltiacms.app/docs/frameworks/eleventy#adding-the-admin-page), there’s nothing to add to it. The plugin connects it to the preview on the development server, and your built page stays the same.

#### Generating the Admin Page

If your site has no admin page, the plugin can make one. Set the `generateAdminPage` option to `true`:

```js eleventy.config.js
eleventyConfig.addPlugin(sveltiaCMS, { generateAdminPage: true });
```

Put `config.yml` in the `admin` folder of your input folder. The plugin copies it to the output, so you don’t need a passthrough file copy for it.

The page loads the latest version of Sveltia CMS from [UNPKG](https://unpkg.com/). The plugin never replaces a page of your site: if there’s already one at that path, the build stops with an error.

#### Writing the CMS Configuration in JavaScript

Instead of `config.yml`, you can pass the [CMS configuration](https://sveltiacms.app/docs/config-basics) to the plugin as an object:

```js eleventy.config.js
import sveltiaCMS from '@sveltia/cms-eleventy';

export default function (eleventyConfig) {
  eleventyConfig.addPlugin(sveltiaCMS, {
    /** @type {import('@sveltia/cms').CmsConfig} */
    config: {
      backend: { name: 'github', repo: 'user/repo' },
      media_folder: 'images',
      editor: { live_preview: true },
      collections: [
        {
          name: 'posts',
          label: 'Posts',
          folder: 'posts',
          preview_path: '/posts/{{slug}}/',
          fields: [{ name: 'title', label: 'Title', widget: 'string' }],
        },
      ],
    },
  });
}
```

```ts eleventy.config.ts
import type { CmsConfig } from '@sveltia/cms';
import sveltiaCMS from '@sveltia/cms-eleventy';

const config: CmsConfig = {
  backend: { name: 'github', repo: 'user/repo' },
  media_folder: 'images',
  editor: { live_preview: true },
  collections: [
    {
      name: 'posts',
      label: 'Posts',
      folder: 'posts',
      preview_path: '/posts/{{slug}}/',
      fields: [{ name: 'title', label: 'Title', widget: 'string' }],
    },
  ],
};

export default function (eleventyConfig: any) {
  eleventyConfig.addPlugin(sveltiaCMS, { config });
}
```

The plugin then makes the admin page, which starts the CMS with that object, as with the [`CMS.init()` method](https://sveltiacms.app/docs/api/initialization).

The `CmsConfig` type is optional. It gives you autocompletion and type checking in your code editor, and requires the `@sveltia/cms` package as a development dependency.

**Warning**

The [Configuration Editor](https://sveltiacms.app/docs/ui/config-editor) can’t edit a configuration passed this way, as it only works with a file. If you want to change the configuration within the CMS, use `config.yml` instead.

Keep these points in mind as well:

- The object is written to the admin page, so **anyone can read it**. Don’t put a private environment variable in it.
- It can hold data and regular expressions, but not functions.
- An existing `config.yml` is ignored.
- If your site has its own admin page, the build stops with an error. Remove the page or the option.
- The admin page has an inline script. If your site has a [Content Security Policy](https://sveltiacms.app/docs/security/csp), it has to allow the script.

### How Drafts Are Rendered

Eleventy itself renders each draft with your layouts, data and plugins, in a separate process. Changes to your templates show up too, and the draft isn’t written to your project.

Other entries and images are read from your disk. If you use a remote [backend](https://sveltiacms.app/docs/backends) rather than the [local workflow](https://sveltiacms.app/docs/workflows/local), run `git pull` to get content saved elsewhere.

#### Template Code in Drafts

Eleventy templates can run any code on your computer, and a draft may come from someone else, such as an [Open Authoring](https://sveltiacms.app/docs/workflows/open) contributor. By default, the preview doesn’t run template code that a draft adds or changes:

- **Edited body**: Shortcodes and other Liquid or Nunjucks tags show as text. They work as usual once the entry is saved.
- **Front matter values**: Tags show as text as well, even in values that haven’t changed.
- **Special properties**: The preview shows an error if a draft changes [computed data](https://www.11ty.dev/docs/data-computed/) or the [template language](https://www.11ty.dev/docs/languages/), adds template code to a permalink, adds [pagination](https://www.11ty.dev/docs/pagination/) with an alias, or uses a layout outside the layouts folder.
- **Other template languages**: The preview shows an error for an edited body rendered with something other than Liquid or Nunjucks, or with custom tags. If the site processes its pages with WebC, no draft can be previewed.

A body that hasn’t been edited is rendered as usual, including its shortcodes, unless the entry is moved to another folder.

To run template code in drafts, set the `allowTemplateCode` option to `true`:

```js eleventy.config.js
eleventyConfig.addPlugin(sveltiaCMS, { allowTemplateCode: true });
```

**Danger**

A draft can then run **any code on your computer**, which could read, change or send your files. Only turn on this option if you trust everyone who can propose changes to your content.

#### Limitations

- **Your computer only**: The preview only works in a browser on the computer that runs the development server, at `localhost`. Don’t share the server through a tunnel, as others could then use the preview.
- **Large sites**: The whole site is rendered for each update, so the preview is slower on a large site. An update that takes more than 25 seconds is canceled.
- **Unsaved images**: An uploaded image shows up before it’s saved, including with the [image transform](https://www.11ty.dev/docs/plugins/image/) of Eleventy Image. A shortcode that processes the image file gives an error until the file is on your disk.
- **New data files**: Changes to an existing data file show up, but a new one only does once it’s on your disk.
- **Files read by your own code**: A file your code reads by itself, e.g. with `fs`, appears as last saved.
- **Events**: Your code for the `eleventy.before` event runs for each update, as your pages may need it. Code for `eleventy.after` doesn’t.
- **Scripts**: Scripts on your pages don’t run in the Preview Pane.

### Options

All options are optional.

| Option | Default | Description |
| --- | --- | --- |
| `adminPath` | `/admin` | The path of the admin page. It has to be a folder. |
| `config` | — | The [CMS configuration as an object](#writing-the-cms-configuration-in-javascript), used instead of `config.yml`. The Configuration Editor can’t edit it. |
| `generateAdminPage` | See description | Whether to [make the admin page](#generating-the-admin-page). The default is `true` with the `config` option and `false` otherwise. |
| `allowTemplateCode` | `false` | Whether to [run template code in drafts](#template-code-in-drafts). **It lets a draft run any code on your computer.** |

Source: https://sveltiacms.app/docs/frameworks/eleventy/plugin

---

## Live Preview Protocol

With [live preview](https://sveltiacms.app/docs/ui/content-editor/live-preview), the Preview Pane shows the real page of an entry as it’s edited. This page explains how to support it on a site built with any framework, by adding a script that receives drafts from the CMS.

If your site uses Astro, you don’t need this. Use the [Astro plugin](https://sveltiacms.app/docs/frameworks/astro/plugin) instead. For Eleventy, our [plugin](https://sveltiacms.app/docs/frameworks/eleventy/plugin) covers the development server, but not your live site.

### Overview

1. The CMS loads the entry’s page in the Preview Pane. Its URL is the origin of your [`site_url`](https://sveltiacms.app/docs/customization#site-url), or of the admin page if that’s not set, followed by the [`preview_path`](https://sveltiacms.app/docs/collections/entries/previews).
2. The page tells the CMS that it’s ready.
3. The CMS sends the draft, and sends it again after each change.
4. The page updates itself with the new values.

The page has to exist for this to work, and a new entry doesn’t have one until it’s saved and deployed. To preview new entries as well, make your site answer their URLs with an empty version of the page, for example with a dynamic route or a fallback page.

### Adding the Script

Load this script on the pages to be previewed. Set `CMS_ORIGIN` to the origin of your admin page, and write an `update` function that puts the values on the page:

```js
const CMS_ORIGIN = 'https://www.example.com';

/** Show the draft on the page. */
const update = ({ data }) => {
  document.querySelector('[data-key-path="title"]').textContent = data.title ?? '';
};

// Do nothing for the visitors of the site
if (window.parent !== window) {
  const { port1: port, port2 } = new MessageChannel();

  port.onmessage = ({ data: message }) => {
    switch (message.type) {
      case 'sveltia-cms:entry':
        update(message);
        break;

      case 'sveltia-cms:ping':
        port.postMessage({ type: 'sveltia-cms:pong' });
        break;

      case 'sveltia-cms:scroll-to':
        document
          .querySelector(`[data-key-path="${CSS.escape(message.keyPath)}"]`)
          ?.scrollIntoView({ block: 'center' });
        break;
    }
  };

  // Highlight the field in the editor when its element is clicked
  document.addEventListener('click', ({ target }) => {
    const keyPath = target.closest('[data-key-path]')?.dataset.keyPath;

    if (keyPath) {
      port.postMessage({ type: 'sveltia-cms:focus', keyPath });
    }
  });

  // Let the Escape key leave the fullscreen mode of the Preview Pane
  document.addEventListener('keydown', (event) => {
    if (
      event.isTrusted &&
      event.key === 'Escape' &&
      !event.isComposing &&
      !event.defaultPrevented
    ) {
      port.postMessage({ type: 'sveltia-cms:escape' });
    }
  });

  window.parent.postMessage({ type: 'sveltia-cms:ready', version: 1 }, CMS_ORIGIN, [port2]);
}
```

With a component framework, keep the page’s data in a state variable and replace it in `update`. The framework then renders the page again with your own components.

**Warning**

Answering `sveltia-cms:ping` is required. Without an answer for about 10 seconds, the CMS considers the page gone and loads it again. After several attempts within two minutes, it shows the built-in preview instead.

### Messages

The `sveltia-cms:ready` message is sent to the parent window, along with one end of a [`MessageChannel`](https://developer.mozilla.org/en-US/docs/Web/API/MessageChannel). All other messages go through that channel, in both directions. Ignore any message type or property you don’t know, as more may be added.

#### From the Page to the CMS

| Type | Properties | Description |
| --- | --- | --- |
| `sveltia-cms:ready` | `version` | The page can receive drafts. Send it once, within five seconds after the CMS starts loading the page. `version` is `1`. |
| `sveltia-cms:pong` | — | The answer to `sveltia-cms:ping`. |
| `sveltia-cms:focus` | `keyPath` | Highlights a field in the Edit Pane, e.g. `title` or `authors.0.name`. |
| `sveltia-cms:escape` | — | Leaves [fullscreen mode](https://sveltiacms.app/docs/ui/content-editor/previews#fullscreen-mode). Send it when the user presses the Escape key, which the CMS can’t detect while the focus is in your page. It’s ignored if the focus is elsewhere. |

#### From the CMS to the Page

| Type | Properties | Description |
| --- | --- | --- |
| `sveltia-cms:entry` | See [Draft Properties](#draft-properties) | The draft. Sent once the page is ready, then after each change. |
| `sveltia-cms:ping` | — | Checks that the page is still there. Sent every two seconds. |
| `sveltia-cms:scroll-to` | `keyPath` | The user has focused a field in the Edit Pane while Sync Scrolling is on. |

#### Draft Properties

| Property | Type | Description |
| --- | --- | --- |
| `version` | number | The version of the protocol: `1`. |
| `collection` | string | The name of the collection. |
| `file` | string | The name of the file in a file or singleton collection. Not included for an entry collection. |
| `locale` | string | The locale shown in the pane. It’s `_default` without i18n support. |
| `slug` | string | The slug the entry would be saved with. |
| `path` | string | The path of the entry file in the repository. |
| `isNew` | boolean | Whether the entry hasn’t been saved yet. |
| `data` | object | The field values in the shown locale, as a plain object. |
| `files` | array | What saving the draft would write to the repository, as `{ path, content }` objects. It covers every locale. `content` is `null` for a file that would be deleted. |
| `assets` | array | Files that haven’t been uploaded yet, as `{ path, url, file }` objects. See [Unsaved Images](#unsaved-images). |

Use `data` if your page takes its values from the front matter, or `files` if you’d rather run the saved text through your own Markdown or data parser. A RichText field’s value in `data` is Markdown, not HTML.

#### Unsaved Images

An image the user has just added has no address on your site yet. Until it’s saved, its value in `data` is a temporary `blob:` URL that belongs to the CMS, so the browser won’t load it on your page. Instead, find the item in `assets` whose `url` is that value, and make a URL of your own from its `file`:

```js
const urls = new Map();

/** Get an image URL that works on this page. */
const getImageURL = (value, assets) => {
  const file = assets.find(({ url }) => url === value)?.file;

  if (!file) {
    return value;
  }

  if (!urls.has(value)) {
    urls.set(value, URL.createObjectURL(file));
  }

  return urls.get(value);
};
```

In a RichText field, the URLs are inside the Markdown text, so replace them there.

### Same or Different Origin

The page runs in a sandboxed frame, and what it can do depends on where it is:

- **The same origin as the CMS**, e.g. `/admin/` and `/blog/` on one site: The page is cut off from its own origin, so that it can’t reach the CMS. It can’t use cookies or storage such as `localStorage`, and the browser treats its requests as coming from another site. Module scripts (`<script type="module">`) and fonts are only loaded if your server sends the `Access-Control-Allow-Origin: *` header with them.
- **A different origin**, e.g. `cms.example.com` and `www.example.com`: The page works as usual. Your [`site_url`](https://sveltiacms.app/docs/customization#site-url) has to be the address the site is really served from. If it redirects to the CMS’s own origin, the preview is turned off.

### Handling Untrusted Content

A draft can come from anyone who can propose a change to your repository, before anyone has reviewed it. If your page inserts values as HTML, including HTML made from Markdown, sanitize them first with a library such as [DOMPurify](https://github.com/cure53/DOMPurify).

A script in a draft can’t reach the CMS or the user’s access token. Without sanitizing, it would still run on your page and could read the draft.

Make sure that `preview_path` never leads to a page that redirects to another site, which could then receive the draft.

### Rendering without a Page

Our plugins work in another way: a web worker makes the HTML, and the CMS shows it in a frame where scripts can’t run. You can write such a renderer for another framework too. The messages are described in the [full protocol](https://github.com/sveltia/sveltia-cms-integrations/blob/main/docs/protocol.md) in the plugins’ repository.

Source: https://sveltiacms.app/docs/api/live-preview
