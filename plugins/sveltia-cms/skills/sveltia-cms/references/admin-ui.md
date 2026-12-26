# Admin User Interface

The admin UI overview, themes, localization, keyboard shortcuts, offline support and accessibility, plus the content library and config editor. For the content editor, see `admin-ui-content-editor.md`; for the asset library, see `admin-ui-asset-library.md`.

Generated from the Sveltia CMS documentation. Do not edit by hand.

## Admin UI Overview

This section provides an overview of the application user interface (UI) of Sveltia CMS. It covers the main features and components of the UI, including navigation, content editing, asset management and customization options.

![The Sveltia CMS interface, with the global navigation bar at the top, the collection list on the left and a list of blog posts on the right](https://sveltiacms.app/images/landing/entry-list-light.webp?20261016)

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

The CMS interface is available in various languages. The language setting is **Automatic** by default, meaning the CMS follows the language set in the browser — and switches as soon as it changes, without a page reload. Users can pick a specific language at any time in the application settings, and the CMS will remember the choice for future sessions.

Currently, the following languages are available:

<div class="list-columns">

- Arabic
- Bulgarian
- Catalan
- Chinese (China)
- Chinese (Taiwan)
- Croatian
- Czech
- Danish
- Dutch
- English (Canada)
- English (South Africa)
- English (UK)
- English (US)
- Finnish
- French
- German
- Greek
- Hebrew
- Hindi
- Hungarian
- Italian
- Japanese
- Korean
- Norwegian Bokmål
- Persian
- Polish
- Portuguese (Brazil)
- Portuguese (Portugal)
- Romanian
- Russian
- Slovak
- Spanish (Colombia)
- Spanish (Spain)
- Swedish
- Turkish
- Ukrainian
- Vietnamese

</div>

If a user has picked a specific language and the browser’s language later becomes available, the CMS will prompt the user to switch to it. The prompt doesn’t appear on the Automatic setting, which already follows the browser. If the user dismisses it, they can still change the language in the application settings.

**Compatibility Note**

These languages supported in Decap CMS are not yet available in Sveltia CMS: Lithuanian, Macedonian, Norwegian Nynorsk, Serbian (Cyrillic), Slovenian, Thai

Unlike Netlify CMS and Decap CMS, Sveltia CMS does not require developers to configure the app UI locale. The CMS automatically detects and applies the user’s preferred language based on their browser settings. The `CMS.registerLocale` API method is a no-op and the `locale` configuration option is ignored in Sveltia CMS.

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

![The Content Library showing blog posts in grid view, with sort, filter and group options](https://sveltiacms.app/images/landing/entry-grid-light.webp?2026101612)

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

Entries referencing any of them through a [Relation field](https://sveltiacms.app/docs/fields/relation) are updated in the same commit. The deletion is refused if that would leave one of those fields invalid; see [Cascading Deletions](https://sveltiacms.app/docs/fields/relation#cascading-deletions).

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

Only what you list is searched. The collection name no longer matches, and the entry summary only does if you list `_summary`. The list can contain:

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

The Configuration Editor lets you change the CMS configuration file without leaving the CMS. You can edit the global options, add and arrange collections and singletons, build their fields, and save the result back to your repository.

It’s meant for developers setting up a site. With a Git backend, it only appears in [Developer Mode](https://sveltiacms.app/docs/ui#developer-mode), so content editors don’t come across it.

![The Configuration Editor showing the fields of the Posts collection](https://sveltiacms.app/images/landing/config-editor-light.webp?20261205)

### Opening the Editor

Select **Administration** in the toolbar, then **CMS Configuration** in the sidebar. The section is available:

- when you [work with a local repository](https://sveltiacms.app/docs/workflows/local), if the [configuration file is found](#finding-the-file) in it
- with any backend, once you turn on [Developer Mode](https://sveltiacms.app/docs/ui#developer-mode)

In both cases, the Administration page appears in the toolbar, with or without [Sveltia CMS Additions](https://sveltiacms.app/docs/additions).

Some sites have no configuration file to edit, because the configuration is generated at build time or passed entirely to the [`CMS.init()` method](https://sveltiacms.app/docs/api/initialization). With a local repository, the section is hidden for these sites. You can still view the loaded configuration by turning on Developer Mode.

### Requirements

The configuration can be edited when it comes from a single YAML, TOML or JSON file in the repository. Otherwise, if the section is available, it shows the loaded configuration without letting you edit it, and says why. This is the case if:

- the configuration is passed to the [`CMS.init()` method](https://sveltiacms.app/docs/api/initialization), as a whole or in part
- it’s loaded from [more than one file](https://sveltiacms.app/docs/config-basics#multiple-configuration-files)
- it uses a [private configuration file](https://sveltiacms.app/docs/config-basics/private)
- you can’t make changes to the repository, e.g. you’re on a locked branch, you’re an [Open Authoring](https://sveltiacms.app/docs/workflows/open) contributor, or you don’t have the admin role in [Sveltia CMS Additions](https://sveltiacms.app/docs/additions/users)

A YAML file that uses [aliases](https://sveltiacms.app/docs/config-basics#anchors-and-aliases), including merge keys, can’t be edited either, because the aliases couldn’t be kept when the file is written back. Edit such a file in a text editor, or replace the aliases with [fieldsets](https://sveltiacms.app/docs/fieldsets) if they’re only used to share fields.

### Finding the File

The CMS knows the URL its configuration is served from, e.g. `/admin/config.yml`, but not where that file lives in your repository. The editor looks for it in the [common static folders](https://sveltiacms.app/docs/start#manual-installation), such as `public`, `static` and `docs/public`, and picks the one whose content matches what the site serves.

If the file isn’t found, turn on Developer Mode to open the section if it’s hidden, then enter the file’s path relative to the project’s root folder, e.g. `site/static/admin/config.yml`, and select **Open**. Once you save the file, the path is remembered, and a local repository no longer needs Developer Mode.

If the file in the repository differs from the configuration the site serves, the editor tells you so and asks you to confirm before editing. With a Git backend, this usually means a change hasn’t been deployed yet. Locally, make sure you’ve opened the right file, not a copy in your build output.

### Editing the Configuration

The editor has five tabs:

- **Global Settings:** the top-level options, such as `site_url` and `app_title`. Options that contain other options, like `i18n`, `slug` and `editor`, can be expanded.
- **Assets:** the asset-related options, such as `media_folder` and `asset_library`, and the media library options, including image transformations. See [Asset Options](#asset-options).
- **Collections:** the collections and singletons. See [Collections and Singletons](#collections-and-singletons).
- **Fieldsets:** the reusable sets of fields. See [Fieldsets](#fieldsets).
- **Backend:** the `backend` options. See [Backend Options](#backend-options).

Each option is labeled with its name in the configuration, marked with a red asterisk if it’s required, and has an input that matches its type:

- A text or number input for text and numbers.
- A list to choose from for booleans and options with a fixed set of values. **Default** leaves the option out, so its default applies.
- A list of the collection’s [entry templates](https://sveltiacms.app/docs/collections/entries/templates) for `default_template`. If the collection has none yet, enter a template ID instead.
- A multi-line input for a list of strings, one value per line, e.g. the `options` of a Select field or the `search_fields` of a collection. If the options of a Select field have labels, edit them in the file.
- A list with more choices for an option that takes more than one kind of value:
  - **Custom** shows a set of options to fill in, e.g. for the `i18n` option of a collection.
  - **Text** shows a text input, e.g. for a template in the `slug` option of a collection.
  - **List** shows a multi-line input, e.g. for the locales in which a field is `required`.
  - **Number** shows a number input, e.g. for a value in a view filter.
- Two number inputs for a pair of numbers, e.g. the `center` of a Map field.
- A list of values, each with its type, e.g. the `values` of a [Relation field filter](https://sveltiacms.app/docs/fields/relation#filters). The type tells the text `2024` apart from the number `2024`.
- A list of items to add, reorder and delete, e.g. the `preview_sizes` in the `editor` options or the `collections` of a Relation field. See [Lists of Items](#lists-of-items).
- A list to add, reorder and delete properties:
  - [Image properties](#image-properties), for the [`fields`](https://sveltiacms.app/docs/fields/image#image-properties) option of an Image field, the [`fields`](https://sveltiacms.app/docs/fields/video#video-properties) option of a Video field and the [`image_fields`](https://sveltiacms.app/docs/fields/richtext#image-fields) option of a RichText or Markdown field.
  - [SEO properties](#seo-properties), for the [`fields`](https://sveltiacms.app/docs/fields/seo#properties) option of an SEO field.
- A list of rules for the [`condition`](https://sveltiacms.app/docs/conditional-fields) option of a field. See [Conditions](#conditions).

Changing an option from **Custom** to another choice removes its set of options. If any of them has a value, the editor asks first.

The editor can’t show some options, such as the `pattern` of a field, the `default` of a Select or List field, localized labels like `label_localized`, and the free-form `config` of Cloudinary, ImageKit and Uploadcare. It also hides an option whose value doesn’t fit its input. All of these are kept as they are. Edit them in the file.

#### Lists of Items

An option holding a list of items, such as `table_columns`, `toolbar_menus` or `asset_collections`, has a toolbar and a list. Select an item to edit its options below the list.

- **Add** adds an item with its required options, which you then fill in.
- Drag an item to move it, or use the arrow buttons. The trash button deletes the selected one.
- If an item can be just a name, like a collection in the [`collections`](https://sveltiacms.app/docs/fields/relation#collections) option of a Relation field, a new one starts that way. To give it options, choose **Custom** in the dropdown next to its name. **Default** turns it back into a name. The dropdown isn’t shown once the item has other options, because they would be lost.

The `sortable_fields`, `view_filters` and `view_groups` options of a collection take either a list or a set of options that includes the list. Choose **List** for the list alone, or **Custom** to set the other options as well, such as `default`. The items are kept when you switch between the two. If switching would lose any other options, the editor asks first.

#### Asset Options

The **Assets** tab starts with the `media_folder`, `public_folder`, `asset_collections` and `asset_library` options. The [media library options](https://sveltiacms.app/docs/media#configuration) follow, in groups named after their place in the file:

- **`media_libraries.default.config`:** the options of the [internal media storage](https://sveltiacms.app/docs/media/internal), such as `max_file_size` and `transformations`. For example, expand `transformations`, then `raster_image`, to set the [size and fit](https://sveltiacms.app/docs/media/features#image-fit) of uploaded images.
- **`media_libraries.all`:** the [options shared](https://sveltiacms.app/docs/media/features) by the internal media storage and most cloud storage services.
- **`media_libraries`:** the options of each [cloud storage service](https://sveltiacms.app/docs/media/cloud), such as `cloudinary` or `aws_s3`, along with `stock_assets` for stock photos and videos and `image_creation` for [creating images](https://sveltiacms.app/docs/ui/image-creation).

What’s in the first group depends on your configuration, so that editing an option doesn’t undo another setting:

- An option set only in `media_libraries.all` isn’t offered in the first group, because a value there would replace the whole shared value, e.g. all the `transformations`. Edit it in the second group.
- If your site uses the legacy `media_library` option for the internal media storage, the first group is **`media_library.config`** instead.
- If the [internal media storage is disabled](https://sveltiacms.app/docs/media/internal#disabling-internal-media-storage), the first group isn’t shown.

To override the media library options for a single field, use the `media_libraries` option of the field in the [field tree](#fields).

#### Collections and Singletons

Select **Add** to add an entry collection, a file collection, a singleton, a divider or a [collection group](#collection-groups). For a collection or singleton, you’re asked for a name, a label and the folder or file the content is stored in. A new collection or singleton starts with a Title field.

Drag an item to move it within its list, or use the arrow buttons to move the selected item up or down. The trash button deletes the selected item. Deleting a collection only removes it from the configuration: its content files stay in the repository.

The selected item’s options are in these tabs:

- **Settings:** the collection or singleton options.
- **Fields:** the fields, as a tree. For a file collection, the tab is called **Files** and lists the files, each with its own settings and fields.
- **Index File:** the fields of an entry collection’s [index file](https://sveltiacms.app/docs/collections/entries/listings#managing-hugo-s-special-index-file). The tab only appears when the `index_file` option in the **Settings** tab is set to **Custom**. Until you add a field, the index file uses the fields of the collection.

##### Collection Groups

The [groups](https://sveltiacms.app/docs/collections#groups) of collections and singletons are listed between the other collections and the other singletons, as in the Content Library.

- **Add** > **Collection Group** asks for a name and an optional label, and adds an empty group.
- With a group, or something in it, selected, a new collection, singleton or divider is added to that group.
- To move a collection, singleton or divider to another group, select it and choose the group in the **Collection Group** dropdown, or **None** to take it out of its group. Dragging only moves an item within its own list.
- Select **Group Settings** under a group’s heading to edit its name and label, or to move the whole group up or down.
- **Ungroup**, below the group’s options, takes everything out of the group and removes the group once you confirm.
- The trash button deletes the selected group along with everything in it. The content files stay in the repository.

#### Fields

The field tree shows each field with its type. List and Object fields have their subfields or [variable types](https://sveltiacms.app/docs/fields/list#variable-type) under them, and SEO fields have any [ordinary fields](https://sveltiacms.app/docs/fields/seo#other-fields).

- **Add Field** adds a field next to the selected one, or at the top level if none is selected.
- **Add Subfield** adds a subfield to the selected List, Object or SEO field. For a field with variable types, it reads **Add Variable Type**.
- **Extract to Fieldset** moves fields to a new fieldset. See [Extracting Fields to a Fieldset](#extracting-fields-to-a-fieldset).
- Drag a field to move it within its list, or use the arrow buttons to move the selected field up or down. A field can’t be dragged into another field.
- The trash button deletes the selected field. Values already entered in it stay in the content files, unless you choose to delete them [when you save](#updating-your-content).

Select a field to edit its options. If you change its `name`, the content files can be [updated to match](#updating-your-content) when you save. Changing its **Field Type** removes the options the new type doesn’t take and adds those it requires, which you then fill in. Subfields are kept when the new type can have them. The help button next to a built-in type opens its documentation.

##### Field Groups

The fields of a collection, collection file or singleton can be split into [field groups](https://sveltiacms.app/docs/field-groups), shown as tabs in the Content Editor. In the field tree, the fields are shown under their group.

- **Group Fields**, the button with the tab icon above the tree, asks for a name and an optional label, and puts all the fields in a first group. Once the fields are grouped, the same button reads **Add Field Group** and adds an empty group.
- **Ungroup Fields** takes the fields out of their groups once you confirm, which removes the groups and their options.
- With a group selected, **Add Field** adds a field to it. With nothing selected, the field goes to the last group. Its name must be unique across the groups.
- To move a field to another group, select it and choose the group in its **Field Group** dropdown. Dragging only moves a field within its group.
- Select a group to edit its name, label, `hidden` and `readonly` options.
- The trash button deletes the selected group along with its fields. Once the last group is deleted, the collection goes back to a plain list of fields, which is empty.

The subfields of an Object field, a List field or a variable type can be grouped as well. Select the field or type, or one of its groups, and use the **Group Fields**, **Add Field Group** and **Ungroup Fields** buttons above its options. The buttons above the tree always apply to the top-level fields. If the selected field has groups, **Add Subfield** adds a subfield to the last one.

The top-level fields of a fieldset can’t be grouped, but the subfields of its List and Object fields can.

##### Conditions

The [`condition`](https://sveltiacms.app/docs/conditional-fields) option comes last among a field’s options. It shows the field only when other fields have certain values:

- **Add Rule** adds a rule, which has a field to check, an operator and a value. The value input matches the field and operator, e.g. `true` and `false` for a Boolean field, or one value per line for `in`.
- With two or more rules, choose whether `all` of them have to match or `any` is enough.
- The field list offers the names a rule can refer to. To enter another one, choose **Text**. You’ll need this in a [fieldset](#fieldsets) to refer to a field outside it.
- The trash button deletes the rule next to it.

A condition the editor can’t show, such as one with a rule that has several operators, is kept as it is. Edit it in the file. For a range of values, you can also use two rules under `all`, e.g. one with `gte` and one with `lt`.

##### Image Properties

The [`fields`](https://sveltiacms.app/docs/fields/image#image-properties) option of an Image field, the [`fields`](https://sveltiacms.app/docs/fields/video#video-properties) option of a Video field and the [`image_fields`](https://sveltiacms.app/docs/fields/richtext#image-fields) option of a RichText or Markdown field list the properties saved along with an image or a video, such as `alt`. You edit the list among the field’s other options, not in the field tree:

- **Add** offers the properties not in the list yet. The first one you add comes with `src`, which is required.
- Drag a property to move it, or use the arrow buttons. The trash button deletes the selected one.
- To give the selected property options, such as `required` or `use_ai`, choose **Custom** in the dropdown next to its name. **Default** removes them, including a custom `name`.

##### SEO Properties

The [`fields`](https://sveltiacms.app/docs/fields/seo#properties) option of an SEO field is edited like the [image properties](#image-properties), with a few differences:

- The list is empty at first, which means the default properties, `title` and `description`. The first property you add comes with both. Delete any you don’t need.
- The list also shows any [ordinary fields](https://sveltiacms.app/docs/fields/seo#other-fields) and fieldsets, so you can arrange them among the properties. To add or edit them, use the field tree.
- If you change an Object or List field to an SEO field, its subfields are kept as ordinary fields, even those named like a property. To use the property instead, delete the subfield and add the property.

#### Fieldsets

The **Fieldsets** tab lists your [fieldsets](https://sveltiacms.app/docs/fieldsets). Select one to edit its fields the same way as those of a collection.

- **Add Fieldset** asks for a name and creates an empty fieldset.
- **Rename** changes the name of the selected fieldset and updates every include of it.
- The trash button deletes the selected fieldset. If it’s included anywhere, its fields are copied there first, so no collection loses a field. A fieldset that includes itself can’t be deleted while it’s included elsewhere, so remove those includes first.

##### Including a Fieldset

Select **Add Field**, **Add Subfield** or **Add Variable Type**, then **Fieldset**, and choose one from the list. The **Fieldset** choice only appears if there’s a fieldset you can include there. A fieldset is left out if it:

- is already included in the same list
- has a field with the same name as another one in the list
- would end up directly in its own list of fields
- has anything but Object fields with subfields, when you’re adding a variable type

An include appears in the field tree under the name of the fieldset. To go to its fields, select the include, then **Edit Fieldset**.

You can also include a fieldset [in itself](https://sveltiacms.app/docs/fieldsets#nesting-a-fieldset-in-itself), directly or through another one, within a List or Object field. The include is added with the `max_depth` option set to 3. Select it to change the depth.

##### Extracting Fields to a Fieldset

You can turn existing fields into a fieldset:

1. Select one of the fields in the field tree.
2. Select **Extract to Fieldset**, the button with the stack icon above the tree.
3. Enter a name for the fieldset, and check any other fields in the same list you want to move.
4. Select **Extract**.

An include takes the place of the first field you moved. The same fields in other collections stay as they are, so include the new fieldset there yourself.

Variable types can be extracted as well, as long as they have subfields and no `description`, which a field can’t have.

### Backend Options

The `backend` options tell the CMS which repository to use and how to sign in. A mistake there can keep everyone from signing in, or send their sign-in to another site. That’s why the options only appear once you select **Edit Backend Options** and confirm. The `name` and `private_config` options can’t be changed here.

With a Git backend, a saved configuration with changed backend options isn’t used until the site serves it, and neither are the other changes saved with it. See [Applying the Changes](#applying-the-changes).

### Saving

Select **Save** to write the file. The configuration is checked the same way the CMS checks it when loading, and isn’t saved while it has errors, which are listed above the tabs.

The file is written in its original format, keeping its style where the editor can tell: the indentation of a JSON file, how the lists of a YAML file are indented, and the line breaks. The top-level options stay in their order, new ones are added after them, and `singletons`, `collections` and `collection_groups`, usually the longest, always come last.

YAML and TOML files are written out anew, so their comments are lost. The editor asks before saving a file that has any. A `$schema` comment on the first line is kept.

With a Git backend, the change is committed with the message “Update CMS configuration”. The commit always triggers a deployment, even when [`skip_ci`](https://sveltiacms.app/docs/deployments/manual#skipping-automatic-deployments) is enabled. With a local repository, the file is saved to your project folder, and committed if you’ve turned on [Git commits](https://sveltiacms.app/docs/workflows/local#git-commits).

Select **Discard** to throw away your changes.

#### Updating Your Content

When you rename, delete or add a field, your existing content files no longer match the configuration. If they can be updated, the **Update Content** dialog opens when you save. The files are updated in the same commit as the configuration, and you choose which changes to make:

| Group | What it does | Selected at first |
| --- | --- | --- |
| **Renamed Fields** | Moves the values to the new field name. | Yes |
| **Renamed Variable Types** | Changes the type name stored in the items of a List or Object field. | Yes |
| **Delete Values of Removed Fields** | Deletes the values of the fields you’ve deleted. | No |
| **Add Default Values of New Fields** | Adds the `default` value of each new field to the files that don’t have the field yet. | No |

The changes also apply to subfields, to the fields of a [fieldset](https://sveltiacms.app/docs/fieldsets) wherever it’s included, and to every locale. [Entry templates](https://sveltiacms.app/docs/collections/entries/templates) are updated too, except that default values aren’t added to them.

The dialog shows how many files would change in each collection. Then select one of these buttons:

- **Save and Update Content** saves the configuration and the content files together.
- **Save Configuration Only** leaves the content files as they are.

**Warning**

Deleted values can’t be restored in the CMS. To get them back, revert the commit in your repository.

A new field is only listed if it has a `default` value that’s the same for every entry. That rules out:

- a default with a template tag
- values generated for each entry, such as those of Compute and UUID fields
- fields with a [`condition`](https://sveltiacms.app/docs/conditional-fields) or the [`on_demand`](https://sveltiacms.app/docs/field-options#on-demand) option

##### References in the Configuration

Options that refer to a renamed field, such as `summary`, `sortable_fields` or the `value_field` of a Relation field, are updated with the new name, whether or not you update the content. The dialog lists them. It also opens when there’s nothing else to update, so you can review them before saving.

##### Files Left as They Are

Existing values are never overwritten. If a file can’t be updated safely, it’s left as it is, and the dialog says why:

- A value already exists under the new name.
- Another collection using the same file still has the field.
- The change involves the body of the file, e.g. the Markdown below the front matter.
- The file is [read-only](https://sveltiacms.app/docs/collections/entries/operations#making-content-read-only).
- Saving the file again would lose some of its data.
- The file couldn’t be checked. See the browser console for details.

##### What to Check Yourself

- Your site’s templates, custom preview templates and event hooks may still use the old names. Update them along with the configuration.
- Unsaved drafts aren’t updated.
- With [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial), the changes are written to the configured branch directly, and unpublished entries aren’t updated. The pull requests holding them may have merge conflicts afterwards.
- The updated files are written out anew, so most comments in them are removed, as they are [whenever an entry is saved](https://sveltiacms.app/docs/data-output/conventions#existing-data).
- Changing a field’s type or a collection’s name doesn’t change the content.
- Only changes made in the editor are followed. If you rename a field in the file itself, update the content yourself.

#### Unsaved Changes

Your changes are kept while you visit other parts of the CMS, and restored when you come back to the section, unless the file has changed in the meantime. They’re only kept until the page is reloaded or closed, and the browser asks before you reload or close a page with unsaved changes.

### Applying the Changes

Once the file is saved, the CMS reloads and uses the new configuration:

- **Local repository:** your development server usually serves the file you’ve just saved, so the CMS uses it right away. If the browser asks, select the project folder again.
- **Git backends:** the site keeps serving the old file until your change is deployed. In the meantime, the CMS uses the saved configuration in your browser only, and a notice says so.

With a Git backend, the browser stops using the saved configuration:

- once the site serves the new file
- if the file is changed some other way in the meantime
- after 24 hours

A saved configuration that changes the backend options isn’t used until it’s deployed, so nothing kept in the browser can point the CMS at another repository or sign-in server. A notice tells you that the changes are waiting.

Source: https://sveltiacms.app/docs/ui/config-editor
