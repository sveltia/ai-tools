# Admin User Interface

The admin UI overview, themes, localization, keyboard shortcuts, offline support and accessibility, plus the content library, asset library and config editor. For the content editor, see `admin-ui-content-editor.md`.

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
- [Administration](https://sveltiacms.app/docs/additions/administration): Manage users, roles, sign-in options, domains, the connection to the Git host and other settings. These sections only appear when [Sveltia CMS Additions](https://sveltiacms.app/docs/additions) is installed and the user has the admin role. The page also has the [Configuration Editor](https://sveltiacms.app/docs/ui/config-editor) when working with a local repository or in [Developer Mode](#developer-mode).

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

#### Entry List

To access the Entry List, navigate to the Content Library and select a collection from the Collection List. Entries within a selected collection are displayed in a user-friendly, customizable list.

##### Entry Summaries

To customize the information displayed for each entry in the Entry List, a [summary field](https://sveltiacms.app/docs/collections/entries/listings#summaries) can be defined in the entry collection configuration. This allows highlighting specific fields that are most relevant to the workflow. For file collections, the filename is used as the summary.

##### Creating Entries

The Create button opens a new entry. If the collection has [entry templates](https://sveltiacms.app/docs/collections/entries/templates), the button’s dropdown menu lets users choose a blank entry or a template, and [rename or delete the templates](https://sveltiacms.app/docs/collections/entries/templates#managing-templates).

##### View Modes

Users can switch between table, list and grid views for better visualization of entries.

The [table view](https://sveltiacms.app/docs/collections/entries/views#table-view), the default on a large screen, shows the values of several fields in columns. Click a column header to sort by it.

The grid view is especially useful when entries have associated images. If no Image field is present, the grid view is not available.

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

## Asset Library

Sveltia CMS’s Asset Library allows users to efficiently manage and organize media files, including images, videos and documents. It serves as a centralized hub for all digital assets, making it easy to upload, categorize and retrieve files as needed.

Files can be stored in the Git repository with the [internal media storage](https://sveltiacms.app/docs/media/internal), or on an [external media storage provider](https://sveltiacms.app/docs/media/cloud) such as Amazon S3, Cloudflare R2 or Uploadcare.

![The Asset Library showing a grid of photos and the details of a selected image](https://sveltiacms.app/images/landing/asset-library-light.webp?20261016)

### Features

The Asset Library includes the following features:

#### Folders

The sidebar lists every folder the CMS can reach, in the repository and on cloud storage services, and you can browse them folder by folder. See [Folders](https://sveltiacms.app/docs/ui/asset-library/folders) for the locations, subfolders and read-only folders.

#### Asset List

Thumbnails are displayed for image, video and PDF files for easy identification. Users can switch between grid and list views, sort assets by name and filter them by file type.

With a Git backend, you can also sort assets by the author and date of their last commit. When [working with a local repository](https://sveltiacms.app/docs/workflows/local), the CMS doesn’t read the Git history, so you can sort assets by the date each file was last modified on your disk instead.

The modification date comes from your file system, not from Git, so it can differ from the date of the last commit. For example, cloning the repository gives every file the date of the clone, and switching branches does the same for the files that differ between the branches.

Thumbnails of entries are also displayed in both grid and list views, making it easier to navigate and identify the assets needed.

##### Unused Assets

To find the assets no entry or [entry template](https://sveltiacms.app/docs/collections/entries/templates) uses, open the **Type** menu in the toolbar and check **Not Used in Entries**. It works together with the file type filter, so you can list the unused images only, for example. The option is only offered for repository folders, not for [external locations](https://sveltiacms.app/docs/ui/asset-library/folders#external-locations).

An asset counts as used when an entry or entry template refers to it in one of the places the Info pane’s **Used in** list checks:

- in a File or Image field
- as an image or other media embedded in a Markdown or RichText field

Every entry is searched, including the ones in hidden collections. The entry templates of all collections are searched as well.

In a folder with [subfolders](https://sveltiacms.app/docs/ui/asset-library/folders#subfolders), the filter applies to the files in the folder you’re viewing, and the subfolders are still listed. Select **All Assets** in the sidebar to check every file at once.

To clean up the library, select all the listed assets and delete them. The usual [confirmation dialog](#asset-management) opens.

**Warning**

Check the list before you delete anything. A file is listed as unused when the CMS can’t see where it’s used, for example when it’s:

- linked from a Markdown body, e.g. `[Download the PDF](/uploads/guide.pdf)`
- written in a field of another type, such as a String or Hidden field
- used by the site’s layout templates, stylesheets or scripts
- used only by an [unpublished entry](https://sveltiacms.app/docs/workflows/editorial) waiting in the Editorial Workflow

If the entries can’t be checked, an error appears above the list, and no asset is shown as unused.

#### Asset Upload

Upload multiple assets at once by browsing or dragging and dropping files directly into the library, including files in nested folders. When an entry or asset file is deleted, the empty folder that contains it is also automatically deleted, so there is no need to clean it up manually.

The CMS prevents the same file from being uploaded twice by comparing file hashes and selecting an existing asset instead.

With [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial/assets) or Preview Workflow, uploads, deletions and metadata edits are saved to a pull request and have to be published, from the file’s details or the Editorial Workflow page, before they take effect, unless the `direct_asset_changes` option is enabled.

To add an image without having a file, click **New** next to the **Upload** button and [create one](https://sveltiacms.app/docs/ui/image-creation): a QR code, a photo, a screenshot or an AI-generated image.

#### Asset Search

Use the search to find specific assets quickly. A search covers all your assets, and the results are listed in two groups:

- **The folder you started from**, including its subfolders
- **Other Folders**, with the rest of the matches

Click a group’s heading to collapse it. A group without any matches is hidden.

To narrow the search, use the dropdown next to the **Search Results** heading (above the results on small screens) to pick a folder. The results are then no longer grouped. If nothing matches, a **Search All Assets** button appears to widen the search.

The folder you pick is kept in the URL, so it survives a page reload and is included in a shared link. It’s reset once you clear the search terms.

The folder you started from isn’t kept in the URL, so the results aren’t grouped after a reload or when opened from a shared link. They aren’t grouped either when you search from **All Assets** or an [external location](https://sveltiacms.app/docs/ui/asset-library/folders#external-locations).

Assets can also be filtered by name or file type to narrow down results. The search also matches an asset’s [metadata](https://sveltiacms.app/docs/media/internal#asset-metadata), such as the credit, alternative text, description, tags and custom properties.

The search matches the text written next to a file in your entries, too: the other text fields in the same list item or object, such as a caption or alternative text. A photo named `pxl_20260822_223047295.webp` can therefore be found by the words in its caption. For a file in a top-level field, such as a cover image, only the entry’s title is matched. Unpublished entries in an Editorial Workflow or Preview Workflow aren’t searched. When the filename alone doesn’t explain a result, the matching text is shown below it.

Files on [external locations](https://sveltiacms.app/docs/ui/asset-library/folders#external-locations) are searched with the search box in the location’s own toolbar instead.

#### Asset Details

Preview image, audio, video, text and PDF files directly in the Asset Library. Check the site’s Content Security Policy (CSP) if the preview doesn’t work as expected.

View comprehensive asset details including:

- File size and dimensions
- Commit author and date information, or the modification date of a file in a [local repository](https://sveltiacms.app/docs/workflows/local)
- A list of entries that use the selected asset
- For a file with a change waiting for [review](https://sveltiacms.app/docs/workflows/editorial/assets), the status of the pull request and what it changes, with buttons to publish or discard it
- Exif metadata when available, including creation date and GPS coordinates displayed on a map
- [Asset metadata](https://sveltiacms.app/docs/media/internal#asset-metadata) such as the credit, alternative text, license, tags and the [focal point](https://sveltiacms.app/docs/media/internal/metadata#image-focal-point) of an image, editable with the **Edit Metadata** button when the `metadata` option is enabled

#### Asset Management

You can copy, download, move, rename, replace, edit and delete assets. See [Managing Assets](https://sveltiacms.app/docs/ui/asset-library/managing) for the full list, including how to move assets between locations and edit images.

### Making the Asset Library Read-Only

You can make the Asset Library read-only with the `asset_library.readonly` option. Editors can still browse, search, preview, copy and download assets, but they can’t change anything there. They can still upload files while editing an entry, through fields such as [File](https://sveltiacms.app/docs/fields/file) and [Image](https://sveltiacms.app/docs/fields/image).

This is useful if you want:

- assets to be reviewed along with the entries using them in [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial), because changes made in the Asset Library are committed straight to the configured branch
- uploaded files to end up in the right folder, such as a [collection media folder](https://sveltiacms.app/docs/media/internal/folders#collection-level-configuration) whose path contains template tags

```yaml YAML
asset_library:
  readonly: true
```

```toml TOML
[asset_library]
readonly = true
```

```json JSON
{
  "asset_library": {
    "readonly": true
  }
}
```

```js JavaScript
{
  asset_library: {
    readonly: true,
  },
}
```

A message at the top of the Asset Library says that it’s read-only. The option disables:

- uploading, editing, replacing, renaming, moving and deleting assets, and editing their [metadata](https://sveltiacms.app/docs/media/internal#asset-metadata)
- creating, renaming and deleting folders

This applies to [cloud storage services](https://sveltiacms.app/docs/ui/asset-library/folders#cloud-storage-services) as well as repository folders. Cloudinary and ImageKit are the exceptions, as their files are managed in their own widgets.

The option also disables the following actions outside the Asset Library, as they’re committed to the repository separately from an entry:

- uploading assets from the Create menu in the global toolbar
- dropping files on the asset list next to a collection’s entries
- creating a repository folder in the Select File or Select Image dialog

To lock the entries as well, use the [`readonly` option](https://sveltiacms.app/docs/collections/entries/operations#making-content-read-only), which can be set for the whole CMS, a collection or a file.

**Not a security measure**

The `asset_library.readonly` option only affects the Sveltia CMS interface. Anyone with write access to the repository can still change the files through Git or the Git hosting service.

Source: https://sveltiacms.app/docs/ui/asset-library

---

## Asset Library Folders

The sidebar of the [Asset Library](https://sveltiacms.app/docs/ui/asset-library) lists every location that holds assets. This page describes how to browse them.

### Folder List

The sidebar displays a list of all folders in the repository’s global media folder, as well as any collection-specific media folders. If any [cloud storage services](https://sveltiacms.app/docs/media/cloud) are configured, they are also listed in the sidebar under **External Locations**.

#### Internal Locations

Navigate between the global media folder and collection-specific media folders. This allows organizing assets at both the global level and within individual collections for more granular asset management. Within each of these folders, users can also [browse and manage subfolders](#subfolders).

#### External Locations

Assets in external locations are listed under **External Locations** in the sidebar. This includes any configured cloud storage services, as well as a special location for linked files.

##### Cloud Storage Services

Every [cloud storage service](https://sveltiacms.app/docs/media/cloud) configured with the `media_libraries` option is listed under **External Locations** in the sidebar, at `#/assets/-/{service}` — for example `#/assets/-/uploadcare`. Select a service to browse the files stored there, using the same grid or list views, sorting, type filter and Info pane as a repository folder. A search box narrows the list down by filename.

[Cloudinary](https://sveltiacms.app/docs/media/cloudinary) and [ImageKit](https://sveltiacms.app/docs/media/imagekit) are the exceptions: their APIs can’t be called from the browser, so the page only has a button that opens the service’s own Media Library widget. Users sign in, browse, upload and manage files there, and the toolbar actions and Info pane aren’t shown.

The user is prompted for the service’s secret key or SAS token the first time, just like in the [File](https://sveltiacms.app/docs/fields/file) and [Image](https://sveltiacms.app/docs/fields/image) field picker. The credential is stored in the browser only, and can be changed later under **Settings > Media**.

Files can be uploaded, downloaded, renamed, replaced and deleted directly on the service, subject to what its API allows:

| Service | Upload | Delete | Rename | Replace |
| --- | --- | --- | --- | --- |
| [Amazon S3](https://sveltiacms.app/docs/media/amazon-s3), [Backblaze B2](https://sveltiacms.app/docs/media/backblaze-b2), [Bunny Storage](https://sveltiacms.app/docs/media/bunny-storage), [Cloudflare R2](https://sveltiacms.app/docs/media/cloudflare-r2), [DigitalOcean Spaces](https://sveltiacms.app/docs/media/digitalocean-spaces), [Neon Object Storage](https://sveltiacms.app/docs/media/neon-object-storage), [Scaleway Object Storage](https://sveltiacms.app/docs/media/scaleway-object-storage), [Supabase Storage](https://sveltiacms.app/docs/media/supabase-storage) | Yes | Yes | Yes | Yes |
| [Azure Blob Storage](https://sveltiacms.app/docs/media/azure-blob-storage) | Yes | Yes | Yes | Yes |
| [Uploadcare](https://sveltiacms.app/docs/media/uploadcare) | Yes | Yes | No | No |
| [Cloudinary](https://sveltiacms.app/docs/media/cloudinary) | Cloudinary’s own Media Library widget is opened instead |  |  |  |
| [ImageKit](https://sveltiacms.app/docs/media/imagekit) | ImageKit’s own Media Library widget is opened instead |  |  |  |

The controls for operations a service doesn’t support are hidden. Files can also be [moved](https://sveltiacms.app/docs/ui/asset-library/managing#moving-assets) to another folder on the same service, to another service or to the repository.

Renaming a file on an S3-compatible service or Azure Blob Storage copies it to the new name and then deletes the original. Make sure the bucket’s CORS policy allows the `DELETE` method and all request headers, and that the credential has the delete permission. See the setup instructions of each service for details.

As with repository assets, the entries linking to a renamed file, or to the files in a renamed folder, are updated with the new URLs in one commit, so their links keep working. The Rename dialog says how many entries will be updated. The rename is refused up front if one of those entries is read-only, or if the changes can’t be committed, as is the case for an [Open Authoring](https://sveltiacms.app/docs/workflows/open) contributor. If the entries can’t be saved, the file is renamed back.

Entries linking to a deleted external file are not updated, though, because the file URL is stored as is.

The file list of a large bucket or container is fetched in pages, up to a limit. If the service holds more files than are listed, a notice says that some of them are left out.

**Info**

Files on external services are previewed straight from the service’s URL. So the details view can show a text or Markdown file only if the service allows cross-origin requests.

The Info pane shows the file size, the dimensions and duration of media files, the public URL, the file path on the service and the entries using the file. It doesn’t show the Exif metadata, which can’t be read without downloading the file.

The Copy menu offers the public URL, the file path relative to the configured prefix, the service’s file ID (an object key or a UUID) and the file data.

These files are not included in the global search.

##### Linked Files

The last item under External Locations, **Linked Files** at `#/assets/-/linked`, gathers every file that a [File](https://sveltiacms.app/docs/fields/file) or [Image](https://sveltiacms.app/docs/fields/image) field links to by URL. That could be a picture hosted on another site, a document on a shared drive, or an avatar served by a third-party API. You can see them all in one place and check where each one is used.

The list is built from the entries themselves, so it needs no configuration and stays in sync as entries are saved. A URL used by several entries is listed once.

Files that live in the repository or on a configured cloud storage service have their own locations, so they aren’t listed here, even when an entry stores them as an absolute URL. Images embedded in Markdown or rich text bodies aren’t scanned either.

Since these files are hosted elsewhere, they can only be browsed: there is no upload, rename, replace or delete.

The Info pane shows the kind, the dimensions or duration of a media file, the URL and the entries using the file. The file size isn’t available. The Copy menu offers the URL and, where the host allows cross-origin requests, the file data.

A URL without a file extension, such as an avatar endpoint, is treated as an image when it comes from an Image field.

A long list is easier to go through host by host: choose **Domain** from the **Group** menu in the toolbar to group the files by the domain of their URL. The choice is remembered for this location.

The CMS also checks whether each file can still be loaded. A file that can’t be — because it was deleted, moved or is on a host that is gone — is marked with an **Unavailable** badge, so a broken link stands out. A missing non-media file on a host that doesn’t allow cross-origin requests can’t be detected, though.

### Subfolders

A repository folder is browsed folder by folder, the way a file manager works. The subfolders of the current folder are listed ahead of its assets, as compact tiles in the grid view or as rows in the list view. Double-click one to open it, or use a single click or tap on a touch screen or a small screen.

A breadcrumb in the toolbar shows the current location and leads back to any parent folder. The browser’s Back button works as well, since each folder has its own URL, such as `#/assets/static/images/2024/summer`.

The **All Assets** location lists every asset at once instead.

Click the empty area of the list, or select a folder with a single click or the keyboard, to see the folder’s path and what it holds in the Info pane.

Folders can be managed like assets:

- **Create** a folder with the **New Folder** button in the toolbar. A Git repository can’t hold an empty folder, so the CMS commits a `.gitkeep` placeholder file to keep it in the repository until something is uploaded to it. The name is sanitized like a filename, and [slugified](https://sveltiacms.app/docs/media/features#slugification-of-filenames) as well if that option is enabled. It’s rejected if it:
  - contains a slash
  - starts with a dot, which would hide the folder, even if slugification would remove the dot
  - has nothing usable left after sanitization
  - is `admin` or `cms`, the folders the CMS itself is usually served from
  - is already used by another file or folder in the current folder, ignoring case
- **Upload** files into the current folder: both the Upload button and drag and drop save the files there.
- **Rename** a folder from its options menu. The new name follows the same rules as a new folder’s. Every asset in the folder, at any depth, is moved along in the same commit, and the File and Image fields and Markdown images that reference them are updated with the new paths.
- **Delete** a folder and everything in it from its options menu. As with [deleting assets](https://sveltiacms.app/docs/ui/asset-library#asset-management), the entries referencing any of the assets are updated in the same commit, and the confirmation dialog says how many. The deletion is refused if clearing a reference would break a field’s validation rules.

Subfolder browsing applies to any global, collection or [asset collection](https://sveltiacms.app/docs/media/internal#asset-collections) folder with a fixed path.

Some folders don’t have a single tree to walk, so their assets are listed all at once as before:

- a [collection media folder](https://sveltiacms.app/docs/media/internal/folders#collection-level-configuration) whose path contains a template tag such as `{{slug}}`
- an [entry-relative folder](https://sveltiacms.app/docs/media/internal/folders#using-entry-relative-folders)

A collection media folder nested inside the global media folder is its own location in the sidebar, rather than a subfolder of the global one.

When [working with a local repository](https://sveltiacms.app/docs/workflows/local), a folder that is left empty by a move or deletion is removed from the disk. This way, the local checkout matches what a Git commit would leave.

[Open Authoring](https://sveltiacms.app/docs/workflows/open) contributors can browse folders but can’t create, rename or delete them, or move assets, as those changes are committed straight to the branch.

#### Read-Only Folders

The files in a folder the CMS itself may be served from are listed but read-only. That’s a folder named `admin` or `cms`, or named like the folder of the admin page you’re using, located either:

- at the top of the repository
- right below the folder the site is served from: `static` or `public`, or the folder the global `media_folder` and `public_folder` options point to

This protects the CMS itself. With a media folder at the root of the public folder, the CMS’s own admin page and configuration file — `static/admin/index.html` and `static/admin/config.yml`, for example — would otherwise appear as assets. Replacing them would hand the next user’s sign-in to whoever wrote the new page.

A folder with the same name deeper down, like a page bundle at `content/posts/cms`, is a regular folder. Only an `index.html` or `config.yml` file in it (also `.yaml`, `.toml` or `.json`) is protected, as it could still be an admin page.

In a read-only folder:

- The files can’t be replaced, edited, renamed, moved or deleted.
- Nothing can be uploaded to such a folder, and no folder can be created in it.
- The folder itself can’t be renamed or deleted, and a new or renamed folder can’t be called `admin` or `cms`.

The same applies to the picker of the [File](https://sveltiacms.app/docs/fields/file) and [Image](https://sveltiacms.app/docs/fields/image) fields, and to the [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial/publishing#checks-before-publishing). A pull request that changes a file in such a folder as an asset isn’t published from the CMS. Make changes to the admin page in the repository directly.

Deployment configuration files such as `_redirects` aren’t affected, and can still be edited through a file collection; see [Editing Site Deployment Configuration Files](https://sveltiacms.app/docs/how-tos#editing-site-deployment-configuration-files).

#### Folders on External Locations

[Amazon S3](https://sveltiacms.app/docs/media/amazon-s3) and the S3-compatible providers, as well as [Azure Blob Storage](https://sveltiacms.app/docs/media/azure-blob-storage), store files at paths. So they are browsed folder by folder the same way, with the same breadcrumb, Info pane, **New Folder** button and folder menu.

Object storage has no folders of its own. The CMS reads the folders off the file paths, and keeps an empty folder with a zero-byte placeholder object named after the folder with a trailing slash. That’s what the consoles of these services do too.

The services can’t move a file, so renaming a folder copies each file to its new path and deletes the original, one file at a time. Deleting a folder deletes each file in it. The entries link to the files on these services by URL, so once every file has been moved, the entries using them are updated with the new URLs in one commit. If a file can’t be moved or the entries can’t be saved, the files moved so far are moved back.

The search box in the location’s toolbar looks through every folder, listing the matches with their paths.

An uploaded file’s name may already be taken in the folder, or by another file in the same upload, such as `photo.jpg` and `photo.png` both converted to WebP. The file is then given a number suffix like `photo-1.webp`, as in the repository, instead of overwriting the file on the service.

[Uploadcare](https://sveltiacms.app/docs/media/uploadcare) has no folders, and [Cloudinary](https://sveltiacms.app/docs/media/cloudinary) and [ImageKit](https://sveltiacms.app/docs/media/imagekit) handle them in their own widgets, so they aren’t affected.

Source: https://sveltiacms.app/docs/ui/asset-library/folders

---

## Managing Assets

Manage assets with a variety of operations:

- **Rename** existing assets. If the asset is used in any entries, the File and Image fields will be automatically updated with the new file path.
- **Move** one or more selected assets to another folder, in the repository or on a cloud storage service. See [Moving Assets](#moving-assets) below.
- **Replace** existing assets with new versions. The asset’s [metadata](https://sveltiacms.app/docs/media/internal#asset-metadata) is kept, unless you check the box to clear it in the confirmation dialog.
- **Edit** plain text assets, including Markdown, JSON, SVG files and other text-based content using the built-in editor. You can also crop, rotate and resize JPEG, PNG and WebP images. See [Editing Images](#editing-images) below.
- **Copy** the public URL, file path, text data or image data of a selected asset to the clipboard.
- **Download** one or more selected assets at once.
- **Delete** one or more selected assets at once. If an asset is used in any entries, those entries are updated in the same commit so that no reference is left dangling:

  - A File or Image field holding the asset is cleared, or loses that item if it holds several files.
  - An image embedding it in a Markdown or RichText field is removed.

  The confirmation dialog says how many entries will be updated. The deletion is refused, though, if clearing a reference would break a field’s own validation rules:

  - a `required` Image field with nothing left
  - a multi-file field with fewer than `min` files
  - a required body with nothing but the image

  The dialog then lists the entries and fields in the way, so that they can be updated first. To see what an asset is used by before deleting it, check the Info pane’s **Used in** list. To find the assets nothing uses, see [Unused Assets](https://sveltiacms.app/docs/ui/asset-library#unused-assets).

### Moving Assets

Select one or more assets, then choose **Move** from the Edit Options menu in the toolbar, or from the details view. You can also drag the assets onto a folder or a cloud storage service in the sidebar, or onto a subfolder in the list. Either way, the Move dialog opens, listing the repository folders and the [cloud storage services](https://sveltiacms.app/docs/ui/asset-library/folders#cloud-storage-services) you’ve entered credentials for, each with its subfolders. A folder you dropped the assets on is already selected. The dialog says how many entries use the assets; those entries are updated to point at the new locations, so no link is broken.

Assets can be moved:

- **Between repository folders**, including subfolders. The files and the entries using them are updated in one commit. The move is refused if a file of the same name is already in the destination folder. An asset stored next to an entry, in an [entry-relative folder](https://sveltiacms.app/docs/media/internal/folders#using-entry-relative-folders), can be moved out of it, and the entry’s relative path is replaced with the asset’s new path. Entry-relative folders and folders whose path contains a template tag can’t be destinations, as an asset’s path there depends on the entry.
- **From the repository to a cloud storage service.** The files are uploaded, then deleted from the repository in the same commit that points the entries at their URLs on the service. If the commit fails, the uploaded files are deleted again.
- **From a cloud storage service to the repository.** The files are downloaded and saved to the folder like uploads, along with the updated entries, then deleted from the service. Downloading requires the service to allow cross-origin requests.
- **Between cloud storage services**, or to another folder on the same service. A move within a service uses the service’s own copy-and-delete operation; a move to another service downloads and uploads each file.

A file moved to or within a cloud storage service, or from one to the repository, is given a number suffix like `photo-1.jpg` if its name is already taken in the destination folder, as an upload is.

An asset’s [metadata](https://sveltiacms.app/docs/media/internal#asset-metadata) moves along with it between repository folders. It’s deleted when the asset is moved to a cloud storage service, which has no place to keep it.

The originals are only deleted once the files are in place and the entries have been saved, so a failure along the way never leaves an entry pointing at a missing file. If only deleting the originals from a service fails, the move still counts as done, and a warning says the originals were left behind.

The move is refused if any entry using the assets is read-only. Assets in a [read-only folder](https://sveltiacms.app/docs/ui/asset-library/folders#read-only-folders) can’t be moved, and [Open Authoring](https://sveltiacms.app/docs/workflows/open) contributors can only move assets while a [change set](https://sveltiacms.app/docs/workflows/editorial/change-sets#change-sets-from-contributors) is open.

### Editing Images

To crop, rotate or resize a JPEG, PNG or WebP image, select it and choose **Edit** from the Edit Options menu.

An image can also be edited before it’s uploaded. In the file selection dialog of a [File](https://sveltiacms.app/docs/fields/file#editor) or Image field, click the pencil button on an unsaved image.

In the image editor, you can:

- **Crop** the image. Drag an edge or corner of the crop area to resize it, or drag the area itself to move it. To keep it in a certain shape, choose an aspect ratio such as 1:1, 4:3 or 16:9, or lock the current ratio. You can also swap the width and height.
- **Rotate** the image by dragging anywhere outside the crop area. Hold the Shift key to rotate it in steps of 15 degrees.
- **Resize** the image. Lock the aspect ratio, then enter a new width or height. An image can’t be made larger than the original. While the ratio is unlocked, entering a size crops the image instead.
- **Zoom** with the slider, by pinching, or by holding the Ctrl or Command key and using the mouse wheel. Click **Fit to Screen** to see the whole image again.

Click **Crop** to apply the crop and rotation and continue editing, or **Reset** to go back to the original image. You don’t have to click **Crop** before **Save**, which applies any pending changes.

You can also use the keyboard. Press Tab to focus the crop area or the rotation control, then use the arrow keys:

- The crop area moves by 1 pixel, or by 10 pixels with the Shift key held.
- The image rotates by 1 degree, or by 15 degrees with the Shift key held.

An edited image keeps its name and format, so the entries using it don’t need to be updated. Its [metadata](https://sveltiacms.app/docs/media/internal#asset-metadata) is kept too, and its [focal point](https://sveltiacms.app/docs/media/internal/metadata#image-focal-point) is updated to match the new image.

Entries can also hold the size and focal point of an image, with the [`fields`](https://sveltiacms.app/docs/fields/image#updating-an-image) option of the Image field or the [`image_fields`](https://sveltiacms.app/docs/fields/richtext#image-properties) option of the RichText field. These values are updated in the same commit.

Some images can’t be edited, and some data is lost:

- AVIF, GIF and HEIC images can’t be edited, because browsers can’t save images in these formats. SVG images open in the text editor instead.
- Animated images can’t be edited, because only the first frame would be kept.
- Files on [external locations](https://sveltiacms.app/docs/ui/asset-library/folders#external-locations) can’t be edited.
- Exif metadata, such as the date and location of a photo, and the color profile are removed from an edited image.

**Future Plans**

More advanced digital asset management (DAM) features are planned for future updates.

Source: https://sveltiacms.app/docs/ui/asset-library/managing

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
- A multi-line input for a list of strings, one value per line, e.g. the `options` of a Select field or the [`collections`](https://sveltiacms.app/docs/fields/relation#collections) of a Relation field. If the list also holds objects, edit it in the file.
- A list with more choices for an option that takes more than one kind of value:
  - **Custom** shows a set of options to fill in, e.g. for the `i18n` option of a collection.
  - **Text** shows a text input, e.g. for a template in the `slug` option of a collection.
  - **List** shows a multi-line input, e.g. for the locales in which a field is `required`.
- A list to add, reorder and delete properties:
  - [Image properties](#image-properties), for the [`fields`](https://sveltiacms.app/docs/fields/image#image-properties) option of an Image field and the [`image_fields`](https://sveltiacms.app/docs/fields/richtext#image-fields) option of a RichText or Markdown field.
  - [SEO properties](#seo-properties), for the [`fields`](https://sveltiacms.app/docs/fields/seo#properties) option of an SEO field.
- A list of rules for the [`condition`](https://sveltiacms.app/docs/conditional-fields) option of a field. See [Conditions](#conditions).

Options the editor can’t show, such as other lists of objects and [theme colors with a light and a dark version](https://sveltiacms.app/docs/customization/branding#light-and-dark-themes), are kept as they are. Edit them in the file.

#### Asset Options

The **Assets** tab starts with the `media_folder`, `public_folder` and `asset_library` options. The [media library options](https://sveltiacms.app/docs/media#configuration) follow, in groups named after their place in the file:

- **`media_libraries.default.config`:** the options of the [internal media storage](https://sveltiacms.app/docs/media/internal), such as `max_file_size` and `transformations`. For example, expand `transformations`, then `raster_image`, to set the [size and fit](https://sveltiacms.app/docs/media/features#image-fit) of uploaded images.
- **`media_libraries.all`:** the [options shared](https://sveltiacms.app/docs/media/features) by the internal media storage and most cloud storage services.
- **`media_libraries`:** the `stock_assets` option for stock photos and videos, and the `image_creation` option for [creating images](https://sveltiacms.app/docs/ui/image-creation).

What’s in the first group depends on your configuration, so that editing an option doesn’t undo another setting:

- An option set only in `media_libraries.all` isn’t offered in the first group, because a value there would replace the whole shared value, e.g. all the `transformations`. Edit it in the second group.
- If your site uses the legacy `media_library` option for the internal media storage, the first group is **`media_library.config`** instead.
- If the [internal media storage is disabled](https://sveltiacms.app/docs/media/internal#disabling-internal-media-storage), the first group isn’t shown.

The options of cloud storage services, such as Cloudinary and Amazon S3, can’t be edited here, and neither can the image transformations of a single field. Edit them in the file.

#### Collections and Singletons

Select **Add** to add an entry collection, a file collection, a singleton or a divider. Except for a divider, you’re asked for a name, a label and the folder or file the content is stored in. A new collection or singleton starts with a Title field.

Drag an item to move it within its list, or use the arrow buttons to move the selected item up or down. The trash button deletes the selected item. Deleting a collection only removes it from the configuration: its content files stay in the repository.

The selected item’s options are in two tabs:

- **Settings:** the collection or singleton options.
- **Fields:** the fields, as a tree. For a file collection, the tab is called **Files** and lists the files, each with its own settings and fields.

#### Fields

The field tree shows each field with its type. List and Object fields have their subfields or [variable types](https://sveltiacms.app/docs/fields/list#variable-type) under them, and SEO fields have any [ordinary fields](https://sveltiacms.app/docs/fields/seo#other-fields).

- **Add Field** adds a field next to the selected one, or at the top level if none is selected.
- **Add Subfield** adds a subfield to the selected List, Object or SEO field. For a field with variable types, it reads **Add Variable Type**.
- **Extract to Fieldset** moves fields to a new fieldset. See [Extracting Fields to a Fieldset](#extracting-fields-to-a-fieldset).
- Drag a field to move it within its list, or use the arrow buttons to move the selected field up or down. A field can’t be dragged into another field.
- The trash button deletes the selected field. Values already entered in it stay in the content files.

Select a field to edit its options. Changing its **Field Type** removes the options the new type doesn’t take and adds those it requires, which you then fill in. Subfields are kept when the new type can have them. The help button next to a built-in type opens its documentation.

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

The [`fields`](https://sveltiacms.app/docs/fields/image#image-properties) option of an Image field and the [`image_fields`](https://sveltiacms.app/docs/fields/richtext#image-fields) option of a RichText or Markdown field list the properties saved along with an image, such as `alt`. You edit the list among the field’s other options, not in the field tree:

- **Add** offers the properties not in the list yet. The first one you add comes with `src`, which is required.
- Drag a property to move it, or use the arrow buttons. The trash button deletes the selected one.
- To give the selected property options, such as `required` or `use_ai`, choose **Custom** in the dropdown next to its name. **Default** removes them, including a custom `name`.

##### SEO Properties

The [`fields`](https://sveltiacms.app/docs/fields/seo#properties) option of an SEO field is edited like the [image properties](#image-properties), with a few differences:

- The list is empty at first, which means the default properties, `title` and `description`. The first property you add comes with both. Delete any you don’t need.
- The list also shows any [ordinary fields](https://sveltiacms.app/docs/fields/seo#other-fields) and fieldsets, so you can arrange them among the properties. To add or edit them, use the field tree.
- If you change an Object or List field to an SEO field, its subfields are kept as ordinary fields, even those named like a property. To use the property instead, delete the subfield and add the property.
- The [`length`](https://sveltiacms.app/docs/fields/seo#length) option isn’t shown. Edit it in the file.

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

The file is written in its original format, keeping its style where the editor can tell: the indentation of a JSON file, how the lists of a YAML file are indented, and the line breaks. The top-level options stay in their order, new ones are added after them, and `singletons` and `collections`, usually the longest, always come last.

YAML and TOML files are written out anew, so their comments are lost. The editor asks before saving a file that has any. A `$schema` comment on the first line is kept.

With a Git backend, the change is committed with the message “Update CMS configuration”. The commit always triggers a deployment, even when [`skip_ci`](https://sveltiacms.app/docs/deployments/manual#skipping-automatic-deployments) is enabled. With a local repository, the file is saved to your project folder, and committed if you’ve turned on [Git commits](https://sveltiacms.app/docs/workflows/local#git-commits).

Select **Discard** to throw away your changes.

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
