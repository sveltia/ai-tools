# Admin User Interface

The admin UI overview, themes, localization, keyboard shortcuts, offline support and accessibility, plus the content library and config editor. For the content editor, see `admin-ui-content-editor.md`; for the asset library, see `admin-ui-asset-library.md`.

Generated from the Sveltia CMS documentation. Do not edit by hand.

## Admin UI Overview

This section provides an overview of the application user interface (UI) of Sveltia CMS. It covers the main features and components of the UI, including navigation, content editing, asset management and customization options.

![The Sveltia CMS interface, with the global navigation bar at the top, the collection list on the left and a list of blog posts on the right](https://sveltiacms.app/images/landing/entry-list-light.webp?20261229)

### Accessing the Admin UI

The Sveltia CMS admin user interface is accessed by navigating to the URL where the `index.html` file in the static files folder is deployed. For example, if the site is deployed to `https://example.com` and Sveltia CMS is placed in the `admin` folder, it is available at `https://example.com/admin/`.

### Main Components

#### Login Screen

The login screen allows users to authenticate with the configured backend using the regular OAuth flow or an access token. See each [backend documentation](https://sveltiacms.app/docs/backends) for more details on authentication methods.

When working locally, the [local workflow](https://sveltiacms.app/docs/workflows/local) option is also available, allowing users to select a local folder for storing content.

Users can sign in using the OAuth flow even locally. The OAuth client should allow `http://localhost` as a valid redirect URI for this to work.

#### Navigation

The Sveltia CMS UI features a global navigation bar at the top of the screen, providing easy access to key sections of the application listed below. It also includes a user menu for account settings and preferences.

There is also the Quick Add button (`+` icon) in the navigation bar, which allows users to quickly create a new entry or upload new assets from anywhere in the CMS.

After you save or publish a change, the navigation bar also shows the [build status of the live site](https://sveltiacms.app/docs/deployments/previews#live-site-status), if your CI/CD provider reports it.

#### Main Pages

The Sveltia CMS UI consists of several main pages:

- [Content Library](https://sveltiacms.app/docs/ui/content-library): Manage and organize content entries.
- [Content Editor](https://sveltiacms.app/docs/ui/content-editor): Create and edit content entries.
- [Asset Library](https://sveltiacms.app/docs/ui/asset-library): Manage and upload media assets.
- [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial/ui#dashboard): Manage entries before they are published or deleted. This page only appears when the advanced workflow is enabled.
- [Administration](https://sveltiacms.app/docs/additions/administration): Manage users, roles, sign-in options, domains, the connection to the Git host and other settings. These sections only appear when [Sveltia CMS Additions](https://sveltiacms.app/docs/additions) is installed and the user has the admin role. The page also has the [Configuration Editor](https://sveltiacms.app/docs/ui/config-editor) when working with a local repository or in [Developer Mode](#developer-mode), and a Site Settings section for [admin-only files](https://sveltiacms.app/docs/collections/singletons#admin-only-files).

#### Account Menu

The account menu is accessible from the user avatar in the navigation bar. It provides access to:

- A link to the user’s profile page (if supported by the backend).
- A link to the live site. It points to the [`display_url`](https://sveltiacms.app/docs/customization#display-url) or [`site_url`](https://sveltiacms.app/docs/customization#site-url) configuration option value, in that order of precedence.
- User Settings, including appearance, language, Content Editor preferences and Developer Mode.
- Keyboard shortcuts reference.
- Sign In with Mobile option, which shows a QR code for passwordless sign-in on mobile devices.
- Sign Out option to log out of the CMS.

#### Settings Dialog

Users can personalize the application with various settings, including appearance and language. Developer Mode can also be enabled in the Developer tab, which enables certain features and displays the CMS version number. When [working with a local repository](https://sveltiacms.app/docs/workflows/local), the Developer tab also lets you turn on [Git commits](https://sveltiacms.app/docs/workflows/local#git-commits).

With [Sveltia CMS Additions](https://sveltiacms.app/docs/additions), the Account tab lets users change their name and password. See [Your Account](https://sveltiacms.app/docs/additions/users#your-account).

The Data Management tab has a Clear Data section:

- **Clear File Cache** deletes the locally cached file contents and image thumbnails.
- **Erase All Data** removes everything the CMS keeps in the user’s browser, including unsaved drafts, settings and the sign-in state.

Neither affects anything already saved to the repository.

### General Features

Content editing in Sveltia CMS is designed to be intuitive and efficient. Key features include:

#### Themes

Users can switch between light and dark themes in the CMS interface. The theme setting is **Automatic** by default, meaning the CMS follows the system’s light or dark appearance and switches with it right away. Users can pick Dark or Light at any time in the application settings.

Developers can change the colors, fonts and corners of the interface with the [`theme`](https://sveltiacms.app/docs/customization/branding#theme) configuration option.

#### Localization

The CMS interface is available in various languages. The language setting is **Automatic** by default, meaning the CMS uses the [default UI language](#default-ui-language) of the site if there is one. Otherwise, it follows the language set in the browser — and switches as soon as it changes, without a page reload. If the browser’s language isn’t available, the CMS uses English (US).

Users can pick a specific language at any time in the application settings, and the CMS will remember the choice for future sessions.

If the CMS is available in the browser’s language but shown in another one, it offers to switch after the user signs in. This happens when the site’s default language is different, or when the user picked a language before their own became available. If the user dismisses the offer, they can still change the language in the application settings.

##### Default UI Language

By default, each user sees the CMS in their browser’s language. To start everyone in the same language instead, set the top-level `locale` configuration option. Users can still pick another language in the application settings.

```yaml YAML
locale: fr
```

```toml TOML
locale = "fr"
```

```json JSON
{
  "locale": "fr"
}
```

```js JavaScript
{
  locale: "fr",
}
```

The value is a language code, such as `fa`, `pt-BR` or `zh-CN`, for one of the [available languages](#available-languages). Without a region, `en` means English (US), `es` means Spanish (Spain) and `pt` means Portuguese (Brazil). The codes used in Netlify/Decap CMS also work, including `nb_no`, `zh_Hans`, `zh_Hant`, `gr` (Greek) and `ua` (Ukrainian).

If the language isn’t available, the CMS logs a warning in the browser console and uses the browser’s language.

This option only affects the CMS interface. The languages of your content are set with the [`i18n`](https://sveltiacms.app/docs/i18n) option. If you use a [private configuration file](https://sveltiacms.app/docs/config-basics/private), put `locale` in the public one, so that the sign-in page uses it too.

##### Available Languages

Currently, the following languages are available:

<div class="list-columns two-columns">

- Arabic (`ar`)
- Bulgarian (`bg`)
- Catalan (`ca`)
- Chinese (China) (`zh-CN`)
- Chinese (Taiwan) (`zh-TW`)
- Croatian (`hr`)
- Czech (`cs`)
- Danish (`da`)
- Dutch (`nl`)
- English (Canada) (`en-CA`)
- English (South Africa) (`en-ZA`)
- English (UK) (`en-GB`)
- English (US) (`en-US`)
- Finnish (`fi`)
- French (`fr`)
- German (`de`)
- Greek (`el`)
- Hebrew (`he`)
- Hindi (`hi`)
- Hungarian (`hu`)
- Italian (`it`)
- Japanese (`ja`)
- Korean (`ko`)
- Norwegian Bokmål (`nb-NO`)
- Persian (`fa`)
- Polish (`pl`)
- Portuguese (Brazil) (`pt-BR`)
- Portuguese (Portugal) (`pt-PT`)
- Romanian (`ro`)
- Russian (`ru`)
- Slovak (`sk`)
- Spanish (Colombia) (`es-CO`)
- Spanish (Spain) (`es-ES`)
- Swedish (`sv`)
- Turkish (`tr`)
- Ukrainian (`uk`)
- Vietnamese (`vi`)

</div>

**Compatibility Note**

These languages supported in Decap CMS are not yet available in Sveltia CMS: Lithuanian, Macedonian, Norwegian Nynorsk, Serbian (Cyrillic), Slovenian, Thai

Unlike Netlify CMS and Decap CMS, Sveltia CMS doesn’t require developers to configure the UI locale, and users can change it at any time. The [`locale`](#default-ui-language) option only sets the initial language. The `CMS.registerLocale` API method is a no-op, because the CMS loads the UI strings automatically.

**CSP Consideration**

If the site uses a strict Content Security Policy (CSP), you may need to add the `connect-src` directive with the value `https://unpkg.com` to the CSP header. This allows the CMS to retrieve locale files for the admin interface other than English (US). See [Content Security Policy](https://sveltiacms.app/docs/security/csp) for more details.

**Localizers Wanted**

Interested in contributing to Sveltia CMS localization? We welcome contributions from the community! Contributors can help translate the CMS interface into their language. Check out the [localization guide](https://github.com/sveltia/sveltia-cms/blob/main/src/lib/locales/README.md) for instructions on how to get started.

#### Keyboard Shortcuts

The following keyboard shortcuts are available in the Sveltia CMS UI:

- View the Content Library: `Alt+1`
- View the Asset Library: `Alt+2`
- Search for entries and assets: `Ctrl+F` (Windows/Linux) or `Command+F` (macOS)
- Go to the next page of a [paginated entry list](https://sveltiacms.app/docs/collections/entries/views#pagination): `Alt+N`
- Go to the previous page of a paginated entry list: `Alt+P`
- Create a new entry: `Ctrl+E` (Windows/Linux) or `Command+E` (macOS)

Shortcuts are ignored while text is being composed with an input method editor (IME), so pressing Enter or Escape to confirm or cancel a conversion doesn’t trigger them.

On macOS, holding the Option key in a text field types a special character. So `Alt` shortcuts like `Alt+1` don’t work while a text field has focus.

#### Mobile Support

The Sveltia CMS UI is fully responsive and optimized for mobile devices, providing a seamless experience across different screen sizes, including smartphones and tablets.

When a user opens the CMS for the first time on desktop, it shows a notification suggesting that they try it on mobile for the best experience, along with a QR code for passwordless sign-in. The user’s settings are automatically copied when they sign in via the QR code.

If the user dismisses the notification, the mobile login option will still be available in the user menu.

#### Installing as an App

Sveltia CMS is a [progressive web app](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps) (PWA), which means users can [install it](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Installing) on their device and use it like a native application. It can even start without an internet connection if you [turn that on](https://sveltiacms.app/docs/ui/offline#starting-the-cms-offline) for your site.

The application logo and title can be [customized](https://sveltiacms.app/docs/customization/branding) with the `logo` and `app_title` configuration options. The default title is “Sveltia CMS”.

**CSP Consideration**

If the site uses a strict Content Security Policy (CSP), you may need to add the `manifest-src` directive with the value `blob:` to the CSP header. This allows the CMS to be installed as an app. See [Content Security Policy](https://sveltiacms.app/docs/security/csp) for more details.

#### Working Offline

If the connection is lost while the CMS is open, users can keep editing and save their changes once they’re back online. With the `service_worker` option, they can also start the CMS without an internet connection. See [Working Offline](https://sveltiacms.app/docs/ui/offline) for details.

#### Developer Mode

Developer Mode can be enabled in the Developer tab of the Settings dialog. When enabled, it provides additional features useful for developers, such as:

- Displays the Help menu in the navigation bar, including a link to the release notes with the current CMS version number.
- Additional debugging information in the browser console.
- The browser’s native context menu.
- **View on GitHub** (or the equivalent for your Git service) in the Content Editor’s options menu for an entry with a pull request.
- The [Configuration Editor](https://sveltiacms.app/docs/ui/config-editor) on the Administration page.
- The **Re-save All Content** button in the Developer tab, which [applies configuration changes to all your files](https://sveltiacms.app/docs/data-output/re-saving).

### Accessibility

Sveltia CMS is meant to be usable by everyone who edits content, whether they use a keyboard, a screen reader, voice control, a touchscreen or a mouse. See [Accessibility](https://sveltiacms.app/docs/ui/accessibility) for our goals, the supported features and how to report an issue.

### Supported Browsers

Sveltia CMS works with all modern browsers. It relies on some recent JavaScript features, so the following versions or later are required:

- Chrome and Edge 140
- Firefox 133
- Safari 18.4

An older browser is detected when the CMS loads, and an error message asking the user to update the browser is shown instead of the sign-in page.

There are also a few limitations because Sveltia CMS utilizes some new web technologies:

- The [local workflow](https://sveltiacms.app/docs/workflows/local) requires a Chromium-based browser, including Chrome, Edge and Brave.
- Safari: The [Test backend](https://sveltiacms.app/docs/backends/test) requires version 26 or later; [image optimization](https://sveltiacms.app/docs/media/features#image-optimization) is slower than in other browsers.
- Firefox Extended Support Release (ESR) and its derivatives, including Tor Browser and Mullvad Browser, are not officially supported, although they may still work.

Make sure to use the latest version of the browser for the best experience.

Source: https://sveltiacms.app/docs/ui

---

## Working Offline

If the connection is lost while the CMS is open, users can keep working. You can also let them [start the CMS offline](#starting-the-cms-offline).

### Losing the Connection

While the browser is offline:

- A notice appears at the top of the app and the Content Editor. Once dismissed, it stays hidden until the next time the connection is lost.
- Users can keep editing, but changes can’t be saved to a Git backend. If they try, an error message appears and the changes stay in the editor. If the page is closed, they’re kept as [unsaved drafts](https://sveltiacms.app/docs/ui/content-editor/drafts#unsaved-drafts) in the entry list.
- The CMS stops checking for other people’s changes, service incidents and updates.
- Features that rely on an online service, such as maps and translation, aren’t available.

#### Reconnecting

Once the browser is back online, the CMS checks the repository for changes right away. Any part of the page that failed to load because of the lost connection is loaded again. Unsaved drafts aren’t saved automatically. Users have to open each one from the list and save it.

#### When the Git Service Can’t Be Reached

If the Git service can’t be reached when the CMS starts, users stay signed in and can click **Try Again**. The CMS also tries again automatically when the browser is back online.

To use another account or the [local workflow](https://sveltiacms.app/docs/workflows/local) instead, click **Other Sign-In Options**.

### Starting the CMS Offline

With the `service_worker` option, users can open the CMS without an internet connection. They see the content from their last visit, can edit entries, and save them once they’re back online.

#### Setting Up the Service Worker

The option works with any Git backend. It relies on a [service worker](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API), which browsers only accept from your own site, so you need to add a small file:

1. Add a `sw.js` file next to the admin page, e.g. `/admin/sw.js`, that loads the service worker of Sveltia CMS:

   ```js
   importScripts('https://unpkg.com/@sveltia/cms/dist/sveltia-cms-sw.js');
   ```

2. Add the path to your configuration. If it doesn’t start with a slash, it’s relative to the admin page.

```yaml YAML
service_worker: sw.js
```

```toml TOML
service_worker = "sw.js"
```

```json JSON
{
  "service_worker": "sw.js"
}
```

```js JavaScript
{
  service_worker: 'sw.js',
}
```

If your host serves the admin page without a trailing slash, e.g. at `/admin`, put `sw.js` at the root of your site and set the option to `/sw.js`. The service worker still only handles the admin page, not the rest of your site.

**CSP Consideration**

If the site uses a strict Content Security Policy (CSP), check the policy sent with the `sw.js` file as well. The service worker requests the app files and fonts on behalf of the page, so the policy has to allow `https://unpkg.com` in `script-src`, and both `https://unpkg.com` and `https://cdn.jsdelivr.net` in `connect-src`. See [Content Security Policy](https://sveltiacms.app/docs/security/csp) for more details.

#### Signing In and Syncing

Users have to sign in online once before they can start the CMS offline. The stored content is only shown to the user who loaded it, and only until they sign out.

Once the browser is back online, the CMS checks the user’s access and loads the latest content. An open entry stays as it is, but nothing can be saved until this is done.

- If someone else has changed the entry in the meantime, the CMS [asks before overwriting it](https://sveltiacms.app/docs/ui/content-editor/saving#conflict-resolution).
- If the user no longer has access, the content is hidden and they’re asked to sign in again.

#### Limitations

Starting offline has some limits:

- Entries in a collection with [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial) can be viewed but not edited, because their pull requests aren’t stored on the device.
- Images and other files can’t be opened. The Asset Library only shows thumbnails created on an earlier visit.
- A site with a [private configuration](https://sveltiacms.app/docs/config-basics/private) can’t be started offline.

#### Turning It Off

To turn off offline start, remove the `service_worker` option, but keep the `sw.js` file for a while. The service worker and the files it stored are removed the next time each user opens the CMS online.

Source: https://sveltiacms.app/docs/ui/offline

---

## Accessibility

Sveltia CMS is meant to be usable by everyone who edits content, however they work: with a keyboard, a screen reader, voice control, a touchscreen or a mouse.

We work toward [WCAG 2.2](https://w3c.github.io/wcag/guidelines/22/) Level AA. This is our target, not a claim of conformance: we have conducted an automated self-audit, which can’t find every barrier, and we’ll continue to test and improve the application.

Our [accessibility statement](https://github.com/sveltia/sveltia-cms/blob/main/ACCESSIBILITY.md) covers supported environments, known limitations and how we respond to reports.

### Keyboard Navigation

- Navigate through UI elements using the Tab, Space, Enter and arrow keys.
- [Keyboard shortcuts](https://sveltiacms.app/docs/ui#keyboard-shortcuts) are also available for common actions.
- Mouse interactions, such as drag-and-drop, have keyboard alternatives.
- Our [custom UI component library](https://github.com/sveltia/sveltia-ui) is built with keyboard use in mind.

### Screen Reader Support

- The UI uses [WAI-ARIA](https://w3c.github.io/aria/) roles and labels to support screen readers like NVDA and VoiceOver.
- Announcements are read out when the user navigates to another page.

### Rich Text Editor

The rich text editor is built with [Lexical](https://lexical.dev/), which follows accessibility best practices and includes [Dragon NaturallySpeaking support](https://lexical.dev/docs/packages/lexical-dragon).

### Visual Design

- We aim for sufficient contrast between foreground text and background colors.
- Links are underlined by default for easy recognition (configurable in the Accessibility tab of the Settings dialog).

### System Preferences

The CMS honors the operating system’s [reduced motion](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion), [reduced transparency](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-transparency) and [increased contrast](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-contrast) settings.

### Reporting Issues

If you encounter any accessibility issues, please report them by [creating an issue](https://github.com/sveltia/sveltia-cms/issues/new?type=bug) on our GitHub repository or by emailing [hello@sveltia.dev](mailto:hello@sveltia.dev).

Source: https://sveltiacms.app/docs/ui/accessibility

---

## Content Library

Manage entries and files in one place. The Content Library provides a centralized location to organize, search and manage all content efficiently.

![The Content Library showing blog posts in grid view, with sort, filter and group options](https://sveltiacms.app/images/landing/entry-grid-light.webp?20261229)

### Features

#### Collection List

Displays all [collections](https://sveltiacms.app/docs/collections) with entry counts for quick access. [Singletons](https://sveltiacms.app/docs/collections/singletons) are marked distinctly to differentiate them from regular collections. A collection’s [index file](https://sveltiacms.app/docs/collections/entries/listings#managing-hugo-s-special-index-file) isn’t included in its count, because it stands for the collection’s own page rather than for one of the entries in it.

Customization options include:

- Collection labels can be defined using the `label` option in the collection configuration.
- Collection icons can be set using the [`icon` option](https://sveltiacms.app/docs/collections#icons) in the collection configuration.
- Dividers can be added between collections using the [`divider` option](https://sveltiacms.app/docs/collections#dividers) in the collection configuration.
- Collections and singletons can be put under headings of their own with the [`collection_groups` option](https://sveltiacms.app/docs/collections#groups).

[Admin-only files](https://sveltiacms.app/docs/collections/singletons#admin-only-files) aren’t listed here. They’re on the Administration page instead.

#### Entry List

To access the Entry List, navigate to the Content Library and select a collection from the Collection List. Entries within a selected collection are displayed in a user-friendly, customizable list.

##### Entry Summaries

To customize the information displayed for each entry in the Entry List, a [summary field](https://sveltiacms.app/docs/collections/entries/listings#summaries) can be defined in the entry collection configuration. This allows highlighting specific fields that are most relevant to the workflow. For file collections, the filename is used as the summary.

##### Creating Entries

The Create button opens a new entry. If the collection has [entry templates](https://sveltiacms.app/docs/collections/entries/templates), the button’s dropdown menu lets users choose a blank entry or a template, and [rename or delete the templates](https://sveltiacms.app/docs/collections/entries/templates#managing-templates).

##### View Modes

Users can switch between table, list and grid views for better visualization of entries.

The [table view](https://sveltiacms.app/docs/collections/entries/views#table-view), the default on a large screen, shows the values of several fields in columns. Click a column header to sort by it.

The grid view is especially useful when entries have associated images. If no Image field is present, the grid view is not available, unless the collection has a [custom entry summary](https://sveltiacms.app/docs/api/entry-summaries).

##### Sorting, Filtering and Grouping

Entry collections can be sorted, filtered and grouped based on various criteria to help users find specific entries quickly:

- **Sorting**: by fields such as date created, date modified, title or any custom field defined in the collection.
- **Filtering**: narrows down entries based on specific field values, with preset filters or by [choosing from the values](https://sveltiacms.app/docs/collections/entries/filtering#choosing-from-existing-values) the entries have, such as an author or a category.
- **Grouping**: organizes entries into categories for easier navigation.

See [Entry Views](https://sveltiacms.app/docs/collections/entries/views) and [Entry Filtering](https://sveltiacms.app/docs/collections/entries/filtering) for how to configure these options.

##### Pagination

The list uses infinite scrolling by default. With the [`pagination` option](https://sveltiacms.app/docs/collections/entries/views#pagination), it’s split into pages, with a footer for moving between them.

##### Unsaved Drafts

Drafts that are only stored in the browser are listed above the saved entries, so users can open them again and save them. See [Unsaved Drafts](https://sveltiacms.app/docs/ui/content-editor/drafts#unsaved-drafts) for details.

##### Associated Assets

Assets stored in a [collection media folder](https://sveltiacms.app/docs/media/internal/folders#collection-level-configuration) are displayed alongside their respective entries for easy identification.

##### Bulk Actions

Users can select multiple entries to delete them at once, streamlining content management tasks.

Entries referencing any of them through a [Relation field](https://sveltiacms.app/docs/fields/relation) are updated in the same commit. The deletion is refused if that would leave one of those fields invalid, or if a reference in an [editor component](https://sveltiacms.app/docs/fields/relation#references-in-editor-components) can’t be removed safely; see [Cascading Deletions](https://sveltiacms.app/docs/fields/relation#cascading-deletions).

With the [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial), each selected entry that has been published gets a deletion pull request of its own, and one that has never been published has its pull request closed. See [Deleting Several Entries at Once](https://sveltiacms.app/docs/workflows/editorial/publishing#deleting-several-entries-at-once).

With [pagination](https://sveltiacms.app/docs/collections/entries/views#pagination), the Select All checkbox selects the current page, and a banner lets users select every matching entry.

#### Content Search

Instant full-text search helps you find content quickly. A search covers all your content, and the results are listed in two groups:

- **The collection you started from**, e.g. **Posts Collection**, or **Files** for [singletons](https://sveltiacms.app/docs/collections/singletons)
- **Other Collections**, with the rest of the matches

Each group is sorted by relevance, with the best matches first. Click a group’s heading to collapse it. A group without any matches is hidden. An entry that matches in several collections has a row for each of them.

To narrow the search, use the dropdown next to the **Search Results** heading (above the results on small screens) to pick a collection or **Files**. The results are then no longer grouped. If nothing matches, a **Search All Contents** button appears to widen the search.

The collection you pick is kept in the URL, so it survives a page reload and is included in a shared link. It’s reset once you clear the search terms.

The collection you started from isn’t kept in the URL, so the results aren’t grouped after a reload or when opened from a shared link. They aren’t grouped either when you search from the collection list on a small screen.

##### Limiting the Searched Fields

By default, the search looks into every text and number field of an entry, along with its [summary](https://sveltiacms.app/docs/collections/entries/listings#summaries). If matches in long body text clutter the results, use the `search_fields` option to list the fields to search in an entry collection:

```yaml YAML
collections:
  - name: releases
    label: Releases
    folder: /content/releases
    search_fields: [product, channel, version]
    fields:
      - { name: product, label: Product }
      - { name: channel, label: Channel }
      - { name: version, label: Version }
      - { name: notes, label: Notes, widget: richtext }
```

```toml TOML
[[collections]]
name = "releases"
label = "Releases"
folder = "/content/releases"
search_fields = ["product", "channel", "version"]

[[collections.fields]]
name = "product"
label = "Product"

[[collections.fields]]
name = "channel"
label = "Channel"

[[collections.fields]]
name = "version"
label = "Version"

[[collections.fields]]
name = "notes"
label = "Notes"
widget = "richtext"
```

```json JSON
{
  "collections": [
    {
      "name": "releases",
      "label": "Releases",
      "folder": "/content/releases",
      "search_fields": ["product", "channel", "version"],
      "fields": [
        { "name": "product", "label": "Product" },
        { "name": "channel", "label": "Channel" },
        { "name": "version", "label": "Version" },
        { "name": "notes", "label": "Notes", "widget": "richtext" }
      ]
    }
  ]
}
```

```js JavaScript
{
  collections: [
    {
      name: "releases",
      label: "Releases",
      folder: "/content/releases",
      search_fields: ["product", "channel", "version"],
      fields: [
        { name: "product", label: "Product" },
        { name: "channel", label: "Channel" },
        { name: "version", label: "Version" },
        { name: "notes", label: "Notes", widget: "richtext" },
      ],
    },
  ],
}
```

Only what you list is searched. The collection name and [companion files](https://sveltiacms.app/docs/collections/entries/companion-files) no longer match, and the entry summary only does if you list `_summary`. The list can contain:

- field names, including nested ones like `author.name`
- subfields of List items with a `*` wildcard, like `authors.*.name`
- Object and List field names, which cover everything inside those fields
- `_summary` for the entry summary
- `slug` for the entry slug

The search looks at stored values. A [Relation](https://sveltiacms.app/docs/fields/relation) or [Select](https://sveltiacms.app/docs/fields/select) field is therefore matched by its value, not the label shown for it.

The option isn’t available for file collections or singletons. A Hugo [index file](https://sveltiacms.app/docs/collections/entries/listings#managing-hugo-s-special-index-file) with its own fields is searched in full.

Source: https://sveltiacms.app/docs/ui/content-library

---

## Configuration Editor

The Configuration Editor lets you change the CMS configuration file without leaving the CMS, from the global options to collections and their fields, and save it back to your repository.

It’s meant for developers setting up a site. With a Git backend, it only appears in [Developer Mode](https://sveltiacms.app/docs/ui#developer-mode), so content editors don’t come across it.

![The Configuration Editor showing the fields of the Posts collection and the options of its Cover Image field](https://sveltiacms.app/images/landing/config-editor-light.webp?20261229)

### Opening the Editor

Select **Administration** in the toolbar, then **CMS Configuration** in the sidebar. The section is available, with or without [Sveltia CMS Additions](https://sveltiacms.app/docs/additions):

- when you [work with a local repository](https://sveltiacms.app/docs/workflows/local), if the [configuration file is found](#finding-the-file) in it
- with any backend, once you turn on [Developer Mode](https://sveltiacms.app/docs/ui#developer-mode)

### Requirements

The configuration can be edited when it comes from a single YAML, TOML or JSON file in the repository. It’s read-only, with the reason shown, if:

- it’s passed to the [`CMS.init()` method](https://sveltiacms.app/docs/api/initialization), as a whole or in part, or to the [Astro plugin](https://sveltiacms.app/docs/frameworks/astro/plugin#writing-the-cms-configuration-in-javascript)
- it’s loaded from [more than one file](https://sveltiacms.app/docs/config-basics#multiple-configuration-files)
- it uses a [private configuration file](https://sveltiacms.app/docs/config-basics/private)
- it’s a YAML file with [aliases](https://sveltiacms.app/docs/config-basics#anchors-and-aliases), including merge keys, which would be lost when the file is written back
- you can’t make changes to the repository, e.g. you’re on a locked branch, you’re an [Open Authoring](https://sveltiacms.app/docs/workflows/open) contributor, or you don’t have the admin role in [Sveltia CMS Additions](https://sveltiacms.app/docs/additions/users)

If the aliases are only used to share fields, you can replace them with [fieldsets](https://sveltiacms.app/docs/fieldsets).

With a local repository, the section is hidden if the configuration doesn’t come from a file at all. Turn on Developer Mode to view it.

### Finding the File

The CMS knows the URL its configuration is served from, but not where the file lives in your repository. The editor looks in the [common static folders](https://sveltiacms.app/docs/start#manual-installation), such as `public` and `static`, and picks the file whose content matches what the site serves.

If the file isn’t found, enter its path relative to the project’s root folder, e.g. `site/static/admin/config.yml`, and select **Open**. With a local repository, turn on Developer Mode first to show the section. The path is remembered once you save the file.

If the file differs from the configuration the site serves, the editor asks you to confirm before editing. With a Git backend, a change may not have been deployed yet. Locally, make sure you’ve opened the right file, not a copy in your build output.

### Editing the Configuration

The editor has five tabs:

- **Global Settings:** the top-level options, such as `site_url`, `i18n` and `editor`.
- **Assets:** the folders, the Asset Library and the media libraries. See [Asset Options](#asset-options).
- **Collections:** the collections and singletons. See [Collections and Singletons](#collections-and-singletons).
- **Fieldsets:** the reusable sets of fields. See [Fieldsets](#fieldsets).
- **Backend:** the `backend` options. See [Backend Options](#backend-options).

Each option is labeled with its name in the configuration, with a red asterisk if it’s required. In a multi-line input, enter one value per line. Some options have a dropdown to choose the kind of value:

- **Default** leaves the option out, so its default applies.
- **Custom** shows a set of options to fill in, e.g. for the `i18n` option of a collection.
- **Text**, **Number** and **List** show an input for that kind of value.

The editor keeps options it can’t show as they are, so edit them in the file. These are options whose value doesn’t fit their input, as well as:

- the `pattern` of a field
- the `default` of a Select or List field, and Select options with labels
- localized labels like `label_localized`
- the free-form `config` of Cloudinary, ImageKit and Uploadcare

#### Lists of Items

Collections, fields and options like `table_columns` are edited as lists that work the same way. Select an item to edit it, drag it or use the arrow buttons to move it within its list, and use the trash button to delete it.

If an item can be just a name, like a collection in the [`collections`](https://sveltiacms.app/docs/fields/relation#collections) option of a Relation field, choose **Custom** in the dropdown next to the name to give it options.

#### Asset Options

The **Assets** tab starts with the folder and Asset Library options. The [media library options](https://sveltiacms.app/docs/media#configuration) follow, in groups named after their place in the file:

- **`media_libraries.default.config`:** the [internal media storage](https://sveltiacms.app/docs/media/internal), e.g. `max_file_size` and `transformations`. The group is called **`media_library.config`** if your site uses that legacy option for the internal storage, and is hidden if the [internal storage is disabled](https://sveltiacms.app/docs/media/internal#disabling-internal-media-storage).
- **`media_libraries.all`:** the [options shared](https://sveltiacms.app/docs/media/features) by the internal media storage and most cloud storage services.
- **`media_libraries`:** each [cloud storage service](https://sveltiacms.app/docs/media/cloud), along with `stock_assets` and [`image_creation`](https://sveltiacms.app/docs/ui/image-creation).

An option set only in `media_libraries.all` isn’t offered in the first group, because a value there would replace the whole shared value. Edit it in the second group.

#### Collections and Singletons

Select **Add** to add an entry collection, a file collection, a singleton, a divider or a [collection group](#collection-groups). A new collection or singleton starts with a Title field.

Deleting a collection doesn’t delete its content files.

The selected item’s options are in these tabs:

- **Settings:** the collection or singleton options.
- **Fields:** the [fields](#fields), as a tree. For a file collection, the tab is called **Files** and lists the files, each with its own settings and fields.
- **Index File:** the fields of an entry collection’s [index file](https://sveltiacms.app/docs/collections/entries/listings#managing-hugo-s-special-index-file), if the `index_file` option is set to **Custom**. Until you add a field, the index file uses the fields of the collection.
- **Companion Files:** the [companion files](https://sveltiacms.app/docs/collections/entries/companion-files) of an entry collection, each with its own settings and fields. The tab isn’t shown for a collection that can’t have any, such as one with nested entries. Deleting a companion file doesn’t delete its content files.

##### Collection Groups

To add a [group](https://sveltiacms.app/docs/collections#groups), select **Add** > **Collection Group**. New items go to the group that’s selected or contains the selected item.

- To move an item to another group, choose it in the item’s **Collection Group** dropdown. Dragging only works within a list.
- To rename, move or delete a group, select **Group Settings** under its heading. Deleting a group also deletes everything in it, but not the content files.
- To remove a group but keep its items, select **Ungroup** below the group’s options.

#### Fields

Fields are shown as a tree, with subfields and [variable types](https://sveltiacms.app/docs/fields/list#variable-type) under their parent field. A field can’t be dragged into another field.

- **Add Field** adds a field next to the selected one.
- **Add Subfield** adds a subfield to the selected List, Object or SEO field. For a field with variable types, it reads **Add Variable Type**.
- **Extract to Fieldset** [moves fields to a new fieldset](#extracting-fields-to-a-fieldset).

Changing the **Field Type** removes the options the new type doesn’t take and adds those it requires, which you then fill in. Subfields are kept when the new type can have them. If you rename or delete a field, you can [update the content files](#updating-your-content) when you save.

##### Field Groups

You can split fields into [field groups](https://sveltiacms.app/docs/field-groups), shown as tabs in the Content Editor:

- **Group Fields**, the button with the tab icon above the tree, puts all the fields in a first group. It then reads **Add Field Group** and adds an empty group.
- **Ungroup Fields** removes the groups and their options, but keeps the fields.
- To move a field to another group, choose it in the field’s **Field Group** dropdown.
- Deleting a group also deletes its fields.

To group the subfields of an Object field, a List field or a variable type, select it and use the same buttons above its options. The top-level fields of a fieldset can’t be grouped.

##### Conditions

The [`condition`](https://sveltiacms.app/docs/conditional-fields) option, shown after a field’s other options, displays the field only when other fields have certain values. Select **Add Rule**, then choose a field to check, an operator and a value. With two or more rules, choose whether `all` of them have to match or `any` is enough.

To enter a field name that isn’t listed, choose **Text**. You’ll need this in a [fieldset](#fieldsets) to refer to a field outside it.

A condition the editor can’t show, such as one with a rule that has several operators, is kept as it is. Edit it in the file, or use a rule for each operator under `all`, e.g. one with `gte` and one with `lt`.

##### Image and SEO Properties

These options hold a list of properties to save, such as `alt` or `title`:

- the `fields` option of an [Image](https://sveltiacms.app/docs/fields/image#image-properties), [Video](https://sveltiacms.app/docs/fields/video#video-properties) or [SEO](https://sveltiacms.app/docs/fields/seo#properties) field
- the [`image_fields`](https://sveltiacms.app/docs/fields/richtext#image-fields) option of a RichText or Markdown field

You edit the list among the field’s other options, not in the field tree. To give a property options, such as `required` or `use_ai`, choose **Custom** in the dropdown next to its name.

The first property you add comes with the required `src`, or with the default `title` and `description` for an SEO field.

The list of an SEO field also shows its [ordinary fields](https://sveltiacms.app/docs/fields/seo#other-fields), so you can arrange them among the properties. Add and edit the ordinary fields in the field tree.

#### Fieldsets

The **Fieldsets** tab lists your [fieldsets](https://sveltiacms.app/docs/fieldsets). You edit their fields the same way as those of a collection.

- **Rename** also updates every include of the fieldset.
- Deleting a fieldset first copies its fields to the places that include it, so no collection loses a field. If a fieldset includes itself, remove its includes elsewhere first.

##### Including a Fieldset

Select **Add Field**, **Add Subfield** or **Add Variable Type**, then **Fieldset**, and choose one from the list. A fieldset isn’t offered if it:

- is already included in the same list
- has a field with the same name as another one in the list
- would end up directly in its own list of fields
- has anything but Object fields with subfields, when you’re adding a variable type

To go to the fields of an included fieldset, select the include in the field tree, then **Edit Fieldset**.

A fieldset can also be included [in itself](https://sveltiacms.app/docs/fieldsets#nesting-a-fieldset-in-itself) within a List or Object field. The `max_depth` option is set to 3 at first.

##### Extracting Fields to a Fieldset

To turn existing fields into a fieldset:

1. Select one of the fields in the field tree.
2. Select **Extract to Fieldset**, the button with the stack icon above the tree.
3. Enter a name, and check any other fields in the same list you want to move.
4. Select **Extract**.

An include takes the place of the first field you moved. The same fields in other collections stay as they are, so include the new fieldset there yourself.

Variable types can be extracted as well, as long as they have subfields and no `description`.

### Backend Options

The `backend` options tell the CMS which repository to use and how to sign in. A mistake there can keep everyone from signing in, or send their sign-in to another site. That’s why the options only appear once you select **Edit Backend Options** and confirm.

The `name` and `private_config` options can’t be changed here. With a Git backend, changed backend options [wait for the deployment](#applying-the-changes).

### Saving

Select **Save** to write the file, or **Discard** to throw away your changes. The configuration is validated first, and isn’t saved while it has errors, which are listed above the tabs.

- **Git backends:** the change is committed and always triggers a deployment, even when [`skip_ci`](https://sveltiacms.app/docs/deployments/manual#skipping-automatic-deployments) is enabled.
- **Local repository:** the file is saved to your project folder, and committed if you’ve turned on [Git commits](https://sveltiacms.app/docs/workflows/local#git-commits).

The file keeps its format, indentation and order of top-level options, except that `singletons`, `collections` and `collection_groups` always come last.

**Warning**

Comments in YAML and TOML files are lost, except a `$schema` comment on the first line. The editor asks before saving a file that has any.

#### Updating Your Content

When you rename, delete or add a field, your existing content files no longer match the configuration. If they can be updated, the **Update Content** dialog opens when you save, and you choose which changes to make:

| Group | What it does | Selected at first |
| --- | --- | --- |
| **Renamed Fields** | Moves the values to the new field name. | Yes |
| **Renamed Variable Types** | Changes the type name stored in the items of a List or Object field. | Yes |
| **Delete Values of Removed Fields** | Deletes the values of the fields you’ve deleted. | No |
| **Add Default Values of New Fields** | Adds the `default` value of each new field to the files that don’t have the field yet. | No |

The changes also apply to subfields, included [fieldsets](https://sveltiacms.app/docs/fieldsets) and every locale. [Entry templates](https://sveltiacms.app/docs/collections/entries/templates) are updated too, but don’t get default values.

The dialog shows how many files would change in each collection. Select **Save and Update Content** to save everything together, or **Save Configuration Only** to leave the content files as they are.

**Warning**

Deleted values can’t be restored in the CMS. To get them back, revert the commit in your repository.

A new field is only listed if it has a `default` value that’s the same for every entry. That rules out:

- a default with a template tag
- values generated for each entry, such as those of Compute and UUID fields
- fields with a [`condition`](https://sveltiacms.app/docs/conditional-fields) or the [`on_demand`](https://sveltiacms.app/docs/field-options#on-demand) option

##### References in the Configuration

Options that refer to a renamed field, such as `summary`, `sortable_fields` or the `value_field` of a Relation field, are always updated with the new name. The dialog lists them for review.

##### Files Left as They Are

If a file can’t be updated safely, it’s left as it is, and the dialog says why:

- A value already exists under the new name. Existing values are never overwritten.
- Another collection using the same file still has the field.
- The change involves the body of the file, e.g. the Markdown below the front matter.
- The file is [read-only](https://sveltiacms.app/docs/collections/entries/operations#making-content-read-only).
- Saving the file again would lose some of its data.
- The file couldn’t be checked. See the browser console for details.

##### What to Check Yourself

- Your site’s templates, custom preview templates and event hooks may still use the old names.
- Unsaved drafts aren’t updated.
- With [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial), the changes are written to the configured branch directly. Unpublished entries aren’t updated, and their pull requests may have merge conflicts afterward.
- Most comments in the updated files are removed, as they are [whenever an entry is saved](https://sveltiacms.app/docs/data-output/conventions#existing-data).
- Changing a field’s type or a collection’s name doesn’t change the content.
- If you rename a field in the file itself, not in the editor, update the content yourself.

#### Unsaved Changes

Your changes are kept while you visit other parts of the CMS, unless the file changes in the meantime. They’re lost when the page is reloaded or closed, so the browser asks first.

### Applying the Changes

Once the file is saved, the CMS reloads and uses the new configuration:

- **Local repository:** your development server usually serves the saved file right away. If the browser asks, select the project folder again.
- **Git backends:** the site keeps serving the old file until your change is deployed. In the meantime, the CMS uses the saved configuration in your browser only, and a notice says so. The browser stops using it once the site serves the new file, if the file is changed some other way, or after 24 hours.

If you’ve changed the backend options, none of the saved changes are used until they’re deployed, and a notice tells you so.

Source: https://sveltiacms.app/docs/ui/config-editor
