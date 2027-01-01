# Admin User Interface: Content Editor

The content editor: its panes, sidebar panels and keyboard shortcuts, auto-saved drafts, comparing and restoring revisions, linking to the editor with dynamic default values, saving, conflict resolution and deletion, and disabling the second pane or previews. For the rest of the admin UI, see `admin-ui.md`; for live preview, see `live-preview.md`; for custom preview templates, see `api-previews.md`.

Generated from the Sveltia CMS documentation. Do not edit by hand.

## Content Editor

Sveltia CMS provides a powerful Content Editor that allows users to create and modify content entries stored in their Git repository. This page outlines its layout and main features.

![The Content Editor with a blog post in the Edit Pane on the left and a preview on the right](https://sveltiacms.app/images/landing/entry-editor-light.webp?20261229)

The following pages cover the rest of the Content Editor:

- [Sidebar](https://sveltiacms.app/docs/ui/content-editor/sidebar): the validation, history, slug, backlinks and other panels
- [Drafts and Revisions](https://sveltiacms.app/docs/ui/content-editor/drafts): auto-saved drafts, reverting, restoring and clearing fields, and comparing and restoring earlier revisions
- [Saving and Deleting](https://sveltiacms.app/docs/ui/content-editor/saving): save options, conflict resolution and deleting entries
- [Linking to the Editor](https://sveltiacms.app/docs/ui/content-editor/links): opening entries and pre-filling new ones with URL query parameters
- [Preview Pane](https://sveltiacms.app/docs/ui/content-editor/previews): customizing or disabling previews and the second pane, and previewing at different screen sizes
- [Live Preview](https://sveltiacms.app/docs/ui/content-editor/live-preview): showing the real page of an entry as you edit it

### Features

The Content Editor includes the following features to enhance the content creation and editing experience:

#### Two-Pane Interface

If the [Preview Pane](https://sveltiacms.app/docs/ui/content-editor/previews) or [i18n support](#i18n-support) is enabled, the Content Editor interface splits into two panes. By default, the Edit Pane is displayed on the left side and the Preview Pane on the right, so users can see a live preview of the content while editing.

If the UI language is set to a right-to-left (RTL) language, the arrangement is reversed. That’s why the CMS UI calls them the first and second panes rather than the left and right panes.

The two-pane interface includes the following features:

- **Resizable Panes**: Users can adjust the width of each pane by dragging the divider between them, allowing them to customize their workspace according to their preferences.
- **Swappable Panes**: The small swap button in the middle of the divider switches the two panes around, so the Preview Pane can be on the left and the Edit Pane on the right. The arrangement is remembered per collection, along with the pane widths, and stays in effect until the panes are swapped back. So if the panes appear on the “wrong” side, this is why. Click the button again to restore the default order.
- **Scroll Synchronization**: When editing long entries, Sveltia CMS synchronizes the scroll position between the Edit Pane and the Preview Pane. This helps users see how the content will look as they write, without having to manually scroll both sections.
- **Click-to-Highlight**: Clicking on a field in the Preview Pane highlights the corresponding field in the Edit Pane. If the field is collapsed in the Edit Pane, it will automatically expand when clicked in the Preview Pane. This feature makes it easy to locate and edit specific fields based on their appearance in the preview. Moving the pointer over the preview shades the field that a click would highlight, so users can tell which parts of the preview are linked to a field.
- **Live Preview**: On sites that support it, the Preview Pane shows the [real page of the entry](https://sveltiacms.app/docs/ui/content-editor/live-preview), updated as users type.
- **Screen Size Preview**: When live preview, a custom preview style or a custom preview template applies to the entry, users can [preview it at different screen sizes](https://sveltiacms.app/docs/ui/content-editor/previews#previewing-at-different-screen-sizes), such as mobile, tablet and desktop.
- **Optional Second Pane**: Users who prefer to edit at full width can hide the second pane with the Show Second Pane option in the editor menu. The preview is still available then, as a Preview tab in the pane header. The pane layout is remembered and restored when the pane is shown again. See [User Settings](#user-settings) for details. Developers can also turn the second pane off for everyone; see [Disabling the Second Pane](https://sveltiacms.app/docs/ui/content-editor/previews#disabling-the-second-pane).

#### User Settings

End-users can control the editor layout in the CMS UI using the menu located at the top-right corner of the editor interface. These preferences are saved in the browser, allowing users to maintain their preferred layout across sessions.

- **Show Second Pane**: Shows or hides the [second pane](#two-pane-interface), giving the Edit Pane the full width of the editor when it’s off. The option is unavailable when there’s nothing to put in the second pane — that is, when the entry has neither a preview nor a second locale — or when the second pane is [disabled](https://sveltiacms.app/docs/ui/content-editor/previews#disabling-the-second-pane) in the configuration. The pane layout is remembered per collection and restored when the option is turned back on, including any width set by dragging the divider and whether the panes have been swapped.
- **Show Preview**: Chooses whether the preview is shown. It appears in the second pane, or as a Preview tab in the pane header while the second pane is hidden. When [i18n support](#i18n-support) is enabled, turning it off puts another locale’s Edit Pane in the second pane instead.
- **Sync Scrolling**: Turns scroll synchronization between the two panes on or off. This is enabled by default.

Sync Scrolling only takes effect while the second pane is visible, so it’s unavailable when Show Second Pane is turned off.

These are display preferences only. To disable previews or the second pane for everyone, use the configuration options described under [Disabling Previews](https://sveltiacms.app/docs/ui/content-editor/previews#disabling-previews) and [Disabling the Second Pane](https://sveltiacms.app/docs/ui/content-editor/previews#disabling-the-second-pane).

#### Sidebar

The Content Editor includes a sidebar that provides additional information and tools related to the content being edited. It has the following panels:

- [Validation](https://sveltiacms.app/docs/ui/content-editor/sidebar#validation-panel): shows field validation errors
- [History](https://sveltiacms.app/docs/ui/content-editor/sidebar#history-panel): lists the commits that changed the entry
- [Conversation](https://sveltiacms.app/docs/ui/content-editor/sidebar#conversation-panel): holds comments about the entry, with Sveltia CMS Additions
- [Slug](https://sveltiacms.app/docs/ui/content-editor/sidebar#slug-panel): shows the entry’s slug and lets users edit it
- [Backlinks](https://sveltiacms.app/docs/ui/content-editor/sidebar#backlinks-panel): lists the entries that reference this one
- [AI Assistant](https://sveltiacms.app/docs/ui/content-editor/sidebar#ai-assistant-panel): lets users chat with an AI model about the entry

See [Sidebar](https://sveltiacms.app/docs/ui/content-editor/sidebar) for details.

#### I18n Support

If [internationalization](https://sveltiacms.app/docs/i18n) (i18n) is enabled in the Sveltia CMS configuration, the Content Editor provides support for managing translations of the content. Users can switch between different language versions of the content being edited, making it easy to create and maintain multilingual sites.

- **Language Switcher**: A language switcher is available in the editor interface, allowing users to select the desired language for editing and preview. If there are any errors or missing translations, they will be indicated in the switcher.
- **Translate Button**: A Translate button is provided to translate all or specific text-type fields using a third-party [translation service](https://sveltiacms.app/docs/integrations/ai/translation). This feature can help speed up the process of creating translations for the content.
- **Copy Button**: A Copy button is available to copy content from one language version to another, facilitating the translation process.

See also [Editor Pane Locale](https://sveltiacms.app/docs/ui/content-editor/links#editor-pane-locale) for setting the editor pane locale via URL.

#### View on Live Site

The 3-dot menu in the Content Editor includes a View on Live Site option. This allows users to quickly open the live version of the entry being edited, making it easy to check how the current content appears on the actual website.

#### View Source

When Developer Mode is enabled, the 3-dot menu in the Content Editor provides a View Source option. This allows users to quickly open the source file of the entry or asset in the Git repository, making it easy to review or edit the raw content.

#### Keyboard Shortcuts

Sveltia CMS includes several keyboard shortcuts to enhance productivity while editing content.

- Save an entry: `Ctrl+S` (Windows/Linux) or `Command+S` (macOS)
- Cancel entry editing: `Escape`

Standard keyboard shortcuts are also available in the Markdown editor, including `Ctrl+B`/`Command+B` for bold text, `Ctrl+I`/`Command+I` for italics, `Ctrl+K`/`Command+K` to insert a link and `Tab` to indent a list item. The bold, italic and link shortcuts work in both the rich text and raw Markdown editing modes. `Ctrl+Shift+V`/`Command+Shift+V` (`Command+Option+Shift+V` in Safari) [pastes the text on the clipboard as Markdown](https://sveltiacms.app/docs/fields/richtext#editor), converting it to formatted content in the rich text mode.

Source: https://sveltiacms.app/docs/ui/content-editor

---

## Drafts and Revisions

The Content Editor keeps your work safe while you edit and lets you go back to earlier content. Unsaved changes are backed up in the browser, fields can be reverted, restored or cleared, and any earlier revision of an entry can be compared and restored.

### Auto-Saving Drafts

When creating or editing content, Sveltia CMS automatically saves draft backups in the browser. This ensures that work is not lost if the user accidentally navigates away from the page or the browser crashes. Drafts are saved shortly after each change, and can be restored when the user returns.

Backups also work [offline](https://sveltiacms.app/docs/ui/offline).

Auto-saving drafts can be disabled in User Preferences. Unsaved drafts are then no longer listed or restored.

#### Unsaved Drafts

Drafts that haven’t been saved to the repository are listed under **Unsaved Drafts** at the top of their collection’s [entry list](https://sveltiacms.app/docs/ui/content-library#entry-list), with a **Not Saved** badge. The list includes both new entries and changes to existing entries. Hover over the badge to see when the draft was last edited. With Editorial Workflow or Preview Workflow, the drafts are [listed on the workflow page](#unsaved-drafts-in-a-workflow) as well.

- Click a draft to open it and continue where you left off. It stays in the list until you save it.
- Click the trash can button to discard a draft. You’re asked to confirm, because a discarded draft can’t be recovered.

You can work on several new entries at the same time. A new entry always starts blank, and each draft is kept separately. If you reload the page while creating an entry, its draft is restored.

In a file collection, the files are listed as usual, and any file with unsaved changes has the **Not Saved** badge. Singletons in the sidebar don’t have the badge, but their drafts are backed up as well.

Drafts are only stored in the browser they were written in. They aren’t shared with your other devices or with other users: in a browser several people sign in to, each account has its own drafts.

#### Unsaved Drafts in a Workflow

With [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial) or [Preview Workflow](https://sveltiacms.app/docs/workflows/preview), the unsaved drafts of all collections and files are also listed together on the workflow page, so you can see everything you’re working on in one place. On the single-column **Drafts** page of Preview Workflow, they come first, above the drafts saved to the repository. On a board with a column for each stage, they’re listed below the columns.

Click a draft to open it, or click the trash can button to discard it. Closing the editor takes you back to the workflow page.

#### Restoring a Backup

When you open an entry or file with a backup, a dialog asks whether to restore the backup or discard it. The dialog doesn’t hide the entry: you can drag it by its title bar to move it out of the way, then scroll through the entry as it is now to compare it with your backup. The entry is read-only until you answer, so a restore can’t overwrite any new edits. To decide later, close the editor.

If you open a draft from an Unsaved Drafts list, the backup is restored right away without the dialog.

A backup also keeps a change [held back in a rich text field](https://sveltiacms.app/docs/fields/richtext#changes-that-would-add-code), and the folder chosen with the [path editor](https://sveltiacms.app/docs/collections/entries/nested#choosing-a-parent-folder). A new index file has a backup of its own, separate from those of new entries.

If someone else has saved the entry since the backup was made, restoring it doesn’t silently undo their change. The editor tells you about it, and saving asks before overwriting it, as if the draft had been open all along.

If the CMS configuration has changed since the backup was made, the dialog always appears, even for drafts in an Unsaved Drafts list, and includes a warning. Some of the content may be missing or no longer fit the fields. For example, the content of a locale that has been removed is left out. Review the entry before saving it.

### Revert, Restore and Clear

The Content Editor offers three ways to start over, side by side in the 3-dot menus:

- **Revert Changes** discards the unsaved changes, bringing back the last saved values. This is useful for undoing changes made during the current editing session. Revert All Changes also brings back the entry’s folder, slugs and enabled locales, so a locale turned off isn’t deleted on the next save.
- **Restore Default** puts back the values a new entry would have, taking each field’s `default` option into account.
- **Clear** empties the values, ignoring the defaults, so that fields can be filled in from scratch. A List field is left without items and a KeyValue field without pairs. A required field then has to be filled in again before the entry can be saved.

They apply to different parts of the entry depending on the menu:

- The menu of a field applies to that field alone, including the subfields of an [Object](https://sveltiacms.app/docs/fields/object) or [List](https://sveltiacms.app/docs/fields/list) field.
- The content options menu in the header of an editor pane applies to every field in the locale shown in the pane, labeled Revert Changes, Restore Default and Clear All.
- The editor options menu at the top-right corner applies to every field in every locale, labeled Revert All Changes, Restore Default and Clear All.

Because the pane and editor menus change many fields at once, they ask for confirmation first. A field can be reverted to undo a restore or clear, until the entry is saved.

Restoring and clearing leave alone the values a user doesn’t enter:

- [Hidden](https://sveltiacms.app/docs/fields/hidden), [UUID](https://sveltiacms.app/docs/fields/uuid) and [Compute](https://sveltiacms.app/docs/fields/compute) fields
- read-only fields
- the type of a variable type Object field

The items of a [List](https://sveltiacms.app/docs/fields/list) field with the `allow_remove: false` option are kept as well, since clearing or restoring could remove them. So are those of a List field with the `allow_add: false` option when restoring, which could add items. An optional Object field that is collapsed stays collapsed.

With [i18n](https://sveltiacms.app/docs/i18n) enabled, restoring or clearing a field in the default locale does the same in the other locales where the field is duplicated. In another locale, only the fields that can be translated there are changed.

### Comparing and Restoring Revisions

Every commit that changed an entry is a revision of it, whether it was saved in the CMS or not. Click a commit in the [History panel](https://sveltiacms.app/docs/ui/content-editor/sidebar#history-panel) to open the Revisions dialog, where you can see what changed and bring an earlier version back. It works with the GitHub, GitLab, Gitea and Forgejo backends.

#### Comparing Revisions

The dialog opens on the commit you clicked, compared with the revision before it.

- Move between revisions with the slider or the **Previous** and **Next** buttons.
- Turn on **Compare any two revisions** to choose any two with the slider’s two handles: From, the older revision, and To, the newer one.
- The summary shows each revision’s author, date and full commit message. The revision that matches the saved entry is marked **Current revision**.
- If you have unsaved changes, they come last, after the newest saved revision, so you can compare your edits with any revision. They’re already in the editor, so there’s nothing to restore.
- With [Developer Mode](https://sveltiacms.app/docs/ui#developer-mode) enabled, a button next to the restore button, e.g. **View on GitHub**, opens the commit on the Git provider.

#### Revisions of an Unpublished Entry

With [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial), each save of an unpublished entry is a revision too. These revisions are marked **Unpublished**. They’re newer than the published ones, so they come after them on the dialog’s slider and at the top of the History panel.

- Click a save in the History panel to see what it changed. The first save of a published entry is compared with the version the draft was started from.
- To see everything the draft changes, click **Compare with Published** in the [Publish dialog](https://sveltiacms.app/docs/workflows/editorial/publishing#reviewing-before-publishing) or in the notice about [someone else’s draft](https://sveltiacms.app/docs/workflows/editorial/branches#someone-elses-draft). The latest save is shown next to the latest published version, with **Compare any two revisions** turned on if the draft has been saved more than once or the published version has changed since.
- If the draft’s commits can’t be read, the saved draft is shown as a single revision labeled **Unpublished changes**.

The changes are shown side by side, the older revision on the left and the newer one on the right. Each field is listed under its label, with removed words highlighted in red and added words in green.

- Long text, such as Markdown, is compared line by line, then word by word within each changed line. Text in languages written without spaces, such as Japanese and Chinese, is compared word by word too.
- [File](https://sveltiacms.app/docs/fields/file) and [Image](https://sveltiacms.app/docs/fields/image) fields also show a thumbnail of the file on each side, as long as the file is still in the repository.
- Unchanged fields are hidden. Turn on **Show unchanged fields** to see them.
- With [i18n](https://sveltiacms.app/docs/i18n) enabled, each locale is compared separately.

#### Restoring a Revision

Click **Restore This Revision** to load the revision into the editor. When comparing any two revisions, the button reads **Restore “From” Revision** and restores the older one.

The values come back as unsaved changes. Check them in the preview, then save the entry to keep them, or use [Revert All Changes](#revert-restore-and-clear) to back out. Saving makes a new commit, so nothing in the history is lost. Git providers offer no way to revert a single commit, so restoring always works this way.

- If the entry has unsaved changes, you’re asked to confirm first, since restoring replaces them.
- The current revision can’t be restored, as there’s nothing to bring back. Nor can any revision of an entry you can’t edit, e.g. a read-only entry.
- Only the content is restored. The entry’s slug, file path and [manual sort order](https://sveltiacms.app/docs/collections/entries/reordering#reordering-entries) stay as they are now.
- With i18n enabled, a locale the revision has is turned on again if it’s been turned off since. A locale added since keeps its content, except for fields that hold the same value in every locale, which take the restored value.
- In a [single-file collection](https://sveltiacms.app/docs/collections/entries/single-file), an entry is found in an older revision by its `identifier_field` value. If that has changed since, or other entries have the same one, the revision can’t be restored.

#### Configuration Changes

The fields may have changed since a revision was saved. Restoring follows the current configuration, and a notice in the dialog lists the fields affected:

- A field added since keeps its current value, as the revision has none.
- A field whose type has changed keeps its current value if the old value can’t be converted to the new type.
- A value no field holds now, e.g. that of a field or subfield removed or renamed since, isn’t restored, because saving would write it back to the file. The comparison lists it under **No longer in the configuration**, so you can still copy it.

If a revision’s files can’t be read with the current configuration, e.g. after the collection’s file format has changed, the text of the files is compared instead, and the revision can’t be restored.

Source: https://sveltiacms.app/docs/ui/content-editor/drafts

---

## Linking to the Editor

Sveltia CMS supports linking directly to specific states of the Content Editor using URL query parameters. This can be useful for sharing links to specific entries or pre-filling fields when creating new entries.

### Opening Specific Entries

Links can point directly to the Content Editor for a specific entry in an [entry collection](https://sveltiacms.app/docs/collections/entries) using the following URL format:

```
https://YOUR_DOMAIN/admin/#/collections/COLLECTION_NAME/entries/ENTRY_ID
```

Where `ENTRY_ID` is the entry’s file path within the collection folder, without the file extension. The same format works for a [file/singleton collection](https://sveltiacms.app/docs/collections/files), where `ENTRY_ID` is the file’s `name` in the configuration.

**Migrating from Netlify/Decap CMS**

Netlify/Decap CMS also accepts a shorthand for the same link, which it documents alongside its Open Authoring feature:

```
https://YOUR_DOMAIN/admin/#/edit/COLLECTION_NAME/ENTRY_ID
```

Sveltia CMS accepts it too and redirects to the URL above, so any link already shared keeps working. Use the full format for new links.

### Dynamic Default Values

Sveltia CMS supports dynamic default values passed with URL query parameters. This allows pre-filling certain fields when creating new entries in an [entry collection](https://sveltiacms.app/docs/collections/entries).

The URL format for pre-filling fields is as follows:

```
https://YOUR_DOMAIN/admin/#/collections/COLLECTION_NAME/new?field1=value1&field2=value2
```

Where `field1`, `field2`, etc. are the names of the fields to pre-fill with `value1`, `value2`, etc. Some notes on using this feature:

- Make sure to [URL-encode](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURIComponent) the parameter values.
- Use dot notation to target nested fields (e.g. `author.name=John%20Doe`). An optional Object field is created when one of its fields gets a value this way.
- Use a comma-separated list (e.g. `tags=value1,value2`) or multiple query parameters (e.g. `tags=value1&tags=value2`) for multi-select fields. In a List field with a single `field`, each value is converted to the type the subfield takes, e.g. a number for a Number subfield or `true` and `false` for a Boolean subfield.

For example, given the following collection configuration:

```yaml YAML
collections:
  - name: posts
    label: Posts
    folder: /content/posts
    fields:
      - name: title
        label: Title
      - name: author
        label: Author
        widget: object
        fields:
          - name: name
            label: Name
      - name: body
        label: Body
        widget: richtext
```

```toml TOML
[[collections]]
name = "posts"
label = "Posts"
folder = "/content/posts"
[[collections.fields]]
name = "title"
label = "Title"
[[collections.fields]]
name = "author"
label = "Author"
widget = "object"
[[collections.fields.fields]]
name = "name"
label = "Name"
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
      "folder": "/content/posts",
      "fields": [
        { "name": "title", "label": "Title" },
        {
          "name": "author",
          "label": "Author",
          "widget": "object",
          "fields": [{ "name": "name", "label": "Name" }]
        },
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
      name: "posts",
      label: "Posts",
      folder: "/content/posts",
      fields: [
        { name: "title", label: "Title" },
        {
          name: "author",
          label: "Author",
          widget: "object",
          fields: [{ name: "name", label: "Name" }],
        },
        { name: "body", label: "Body", widget: "richtext" },
      ],
    },
  ],
}
```

The following URL will open the new entry editor with the `title`, `author.name` and `body` fields pre-filled:

```
https://example.com/admin/#/collections/posts/new?title=My%20First%20Post&author.name=John%20Doe&body=Hello%2C%20world!
```

These values take precedence over [entry templates](https://sveltiacms.app/docs/collections/entries/templates), [default value providers](https://sveltiacms.app/docs/api/default-values) and the `default` field option.

### Entry Templates

If a collection has [entry templates](https://sveltiacms.app/docs/collections/entries/templates), you can [link to a new entry with a given template](https://sveltiacms.app/docs/collections/entries/templates#linking-to-a-template) using the `_template` query parameter. It can be combined with dynamic default values.

### Editor Pane Locale

By default, Sveltia CMS uses the default locale for the Content Editor pane. However, a different locale can be specified for the editor pane using a URL query parameter when [i18n support](https://sveltiacms.app/docs/i18n) is enabled.

To set the editor pane locale, append the `_locale` query parameter to the CMS URL with the desired locale code. For example, to open the editor pane in French (`fr`), use the following URL:

```
https://YOUR_DOMAIN/admin/#/collections/COLLECTION_NAME/entries/ENTRY_ID?_locale=fr
```

For a new entry:

```
https://YOUR_DOMAIN/admin/#/collections/COLLECTION_NAME/new?_locale=fr
```

The query parameter can be combined with [dynamic default values](#dynamic-default-values) to pre-fill field values via URL.

### Entry Slug

When creating a new entry, a slug can also be given with the `_slug` query parameter. For example:

```
https://YOUR_DOMAIN/admin/#/collections/COLLECTION_NAME/new?title=My%20First%20Post&_slug=2025-06-15-my-first-post
```

The slug is only used if the collection allows users to edit the slug when creating an entry, which is the default. See [Making Slugs Editable](https://sveltiacms.app/docs/collections/entries/slugs#making-slugs-editable).

It shows up in the [Slug panel](https://sveltiacms.app/docs/ui/content-editor/sidebar#slug-panel) like a slug typed by the user, and it’s checked the same way when the entry is saved. If slugs are localized, it applies to the default locale.

Source: https://sveltiacms.app/docs/ui/content-editor/links

---

## Preview Pane

Sveltia CMS offers several options for customizing and controlling the real-time preview feature in the Content Editor. To show your site’s real pages instead, see [Live Preview](https://sveltiacms.app/docs/ui/content-editor/live-preview).

The options on this page apply to everyone. Users can also hide the preview or the second pane for themselves; see [User Settings](https://sveltiacms.app/docs/ui/content-editor#user-settings).

### Customizing Previews

Without customization, the Preview Pane uses the default styles and templates provided by Sveltia CMS. This is because the CMS cannot determine how the site is built due to its framework-agnostic, headless nature. The default preview is a basic rendering of the content and may differ from the live site’s appearance.

Developers can make it match the live site in the following ways:

- [Live Preview](https://sveltiacms.app/docs/ui/content-editor/live-preview): Show the entry’s real page, updated as you type. Astro and Eleventy sites can use our plugins, and other sites need a small script.
- [Custom Preview Styles](https://sveltiacms.app/docs/api/preview-styles): Register custom CSS styles for the Preview Pane, allowing for better visual fidelity with the live site.
- [Custom Preview Templates](https://sveltiacms.app/docs/api/preview-templates): Create custom preview templates for specific collections or files, allowing for tailored preview experiences.

### Fullscreen Mode

To see the preview without the editor next to it, click the Fullscreen button in the Preview Pane header. The preview then fills the whole page, and you can still switch between locales or use the [responsive design mode](#previewing-at-different-screen-sizes). To go back to the editor, click the Exit Fullscreen button in the same place, or press the Escape key.

Normally, clicking a field in the preview highlights it in the editor. In fullscreen mode, it does nothing, as the editor is hidden.

The Fullscreen button isn’t available on small screens, such as phones.

With [live preview](https://sveltiacms.app/docs/ui/content-editor/live-preview), the Escape key may not work while the focus is in the page. If it doesn’t, click the Exit Fullscreen button instead. Developers who use their own script for live preview can make the key work by sending the [`sveltia-cms:escape` message](https://sveltiacms.app/docs/api/live-preview#from-the-page-to-the-cms).

### Previewing at Different Screen Sizes

You can check how an entry looks on a phone, tablet or desktop screen without leaving the Content Editor, much like the responsive design mode in your browser’s developer tools.

To turn it on, click the Responsive Design Mode button in the Preview Pane header. A bar then appears above the preview, where you can:

- choose a size from the size menu
- enter a width and height, or clear the height to fill the pane
- rotate the preview
- set the zoom to Fit, 50%, 75% or 100%

You can also drag the side or bottom edge of the preview, or focus an edge and move it with the arrow keys. Hold the Shift key to move it in larger steps.

Fit scales the preview down to fit the pane but never enlarges it, so you can check a desktop layout even in a narrow pane. At the other zoom levels, a preview larger than the pane can be scrolled.

The built-in sizes are:

| Size | Width × Height (pixels) |
| --- | --- |
| Mobile | 390 × 844 |
| Tablet | 820 × 1180 |
| Desktop | 1440 × 900 |

The mode is off by default. The CMS remembers whether you turned it on, along with the size and zoom.

#### Requirements and Limitations

The button is only available when [live preview](https://sveltiacms.app/docs/ui/content-editor/live-preview), a [custom preview style](https://sveltiacms.app/docs/api/preview-styles) or a [custom preview template](https://sveltiacms.app/docs/api/preview-templates) applies to the entry. Only those previews are rendered in a frame with its own viewport, where CSS media queries and viewport units respond to the size.

The button is also hidden on small screens, such as phones.

Only the size of the viewport changes. Touch input, pixel density and the user agent aren’t emulated.

#### Customizing the Sizes

Developers can replace the built-in sizes with their own using the `editor.preview_sizes` option, which takes a list of objects with these properties:

| Property | Default | Description |
| --- | --- | --- |
| `label` | Required | Name of the size, shown in the size menu. |
| `width` | Required | Width in pixels, a whole number from 50 to 5000. |
| `height` | — | Height in pixels, a whole number from 50 to 5000. Without it, the preview fills the height of the pane. |

A size outside these limits is ignored, with a warning. If none of the sizes is valid, the built-in ones are used.

For example:

```yaml YAML
editor:
  preview_sizes:
    - label: Mobile
      width: 320
    - label: Tablet
      width: 768
      height: 1024
    - label: Email
      width: 600
      height: 800
```

```toml TOML
[[editor.preview_sizes]]
label = "Mobile"
width = 320

[[editor.preview_sizes]]
label = "Tablet"
width = 768
height = 1024

[[editor.preview_sizes]]
label = "Email"
width = 600
height = 800
```

```json JSON
{
  "editor": {
    "preview_sizes": [
      { "label": "Mobile", "width": 320 },
      { "label": "Tablet", "width": 768, "height": 1024 },
      { "label": "Email", "width": 600, "height": 800 }
    ]
  }
}
```

```js JavaScript
{
  editor: {
    preview_sizes: [
      { label: "Mobile", width: 320 },
      { label: "Tablet", width: 768, height: 1024 },
      { label: "Email", width: 600, height: 800 },
    ],
  },
}
```

Like the [`preview` option](#disabling-previews), `preview_sizes` can be set globally or on a specific collection, a file in a file collection or a [Hugo index file](https://sveltiacms.app/docs/collections/entries/listings#managing-hugo-s-special-index-file). The most specific one wins.

### Disabling Previews

Previews are enabled by default. You can disable them at the following levels:

#### Global

Add the following configuration to the top level of the `config.yml` file:

```yaml YAML
editor:
  preview: false
```

```toml TOML
[editor]
preview = false
```

```json JSON
{
  "editor": {
    "preview": false
  }
}
```

```js JavaScript
{
  editor: {
    preview: false,
  },
}
```

#### Collection-Level

Add the same `editor` option to a specific collection in the `config.yml` file:

```yaml YAML
collections:
  - name: blog
    label: Blog
    folder: /content/blog
    editor:
      preview: false
```

```toml TOML
[[collections]]
name = "blog"
label = "Blog"
folder = "/content/blog"
[collections.editor]
preview = false
```

```json JSON
{
  "collections": [
    {
      "name": "blog",
      "label": "Blog",
      "folder": "/content/blog",
      "editor": {
        "preview": false
      }
    }
  ]
}
```

```js JavaScript
{
  collections: [
    {
      name: "blog",
      label: "Blog",
      folder: "/content/blog",
      editor: {
        preview: false,
      },
    },
  ],
}
```

#### File-Level

Add the same `editor` option to a specific file in the `config.yml` file:

```yaml YAML
files:
  - name: about
    label: About Page
    file: /content/about.md
    editor:
      preview: false
```

```toml TOML
[[files]]
name = "about"
label = "About Page"
file = "/content/about.md"
[files.editor]
preview = false
```

```json JSON
{
  "files": [
    {
      "name": "about",
      "label": "About Page",
      "file": "/content/about.md",
      "editor": {
        "preview": false
      }
    }
  ]
}
```

```js JavaScript
{
  files: [
    {
      name: "about",
      label: "About Page",
      file: "/content/about.md",
      editor: {
        preview: false,
      },
    },
  ],
}
```

#### Field-Level

Add the `preview` option to a specific field in the `config.yml` file:

```yaml YAML
fields:
  - name: body
    label: Body
    widget: richtext
    preview: false
```

```toml TOML
[[fields]]
name = "body"
label = "Body"
widget = "richtext"
preview = false
```

```json JSON
{
  "fields": [
    {
      "name": "body",
      "label": "Body",
      "widget": "richtext",
      "preview": false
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
      preview: false,
    },
  ],
}
```

### Disabling the Second Pane

By default, the Content Editor shows a [second pane](https://sveltiacms.app/docs/ui/content-editor#two-pane-interface) next to the Edit Pane whenever there’s something to put in it: the preview, or another locale’s Edit Pane when [i18n support](https://sveltiacms.app/docs/ui/content-editor#i18n-support) is enabled.

To keep the editor to a single pane for everyone, set the `second_pane` option to `false`. Users then can’t turn the second pane on with the Show Second Pane option in the editor menu.

The preview, unless [disabled](#disabling-previews), stays available in the single pane. A Preview tab appears in the pane header, after the locale tabs, or next to an Edit tab if the entry has a single locale. Other locales are edited by switching the pane to them with the [language switcher](https://sveltiacms.app/docs/ui/content-editor#i18n-support).

To turn off the second pane globally, add the following configuration to the top level of the `config.yml` file:

```yaml YAML
editor:
  second_pane: false
```

```toml TOML
[editor]
second_pane = false
```

```json JSON
{
  "editor": {
    "second_pane": false
  }
}
```

```js JavaScript
{
  editor: {
    second_pane: false,
  },
}
```

Like the [`preview` option](#disabling-previews), `second_pane` can also be set on a specific collection, a file in a file collection or a [Hugo index file](https://sveltiacms.app/docs/collections/entries/listings#managing-hugo-s-special-index-file), where it overrides the option set at a higher level. For example, the following configuration turns the second pane off for the `blog` collection only:

```yaml YAML
collections:
  - name: blog
    label: Blog
    folder: /content/blog
    editor:
      second_pane: false
```

```toml TOML
[[collections]]
name = "blog"
label = "Blog"
folder = "/content/blog"
[collections.editor]
second_pane = false
```

```json JSON
{
  "collections": [
    {
      "name": "blog",
      "label": "Blog",
      "folder": "/content/blog",
      "editor": {
        "second_pane": false
      }
    }
  ]
}
```

```js JavaScript
{
  collections: [
    {
      name: "blog",
      label: "Blog",
      folder: "/content/blog",
      editor: {
        second_pane: false,
      },
    },
  ],
}
```

Source: https://sveltiacms.app/docs/ui/content-editor/previews

---

## Saving and Deleting

This page covers what happens when you save or delete an entry in the Content Editor, including how Sveltia CMS keeps one person’s changes from overwriting another’s.

### Save Button

Click **Save** in the toolbar, or press `Ctrl+S` (Windows/Linux) or `Command+S` (macOS). The button is disabled while there’s nothing to save. On a small screen, such as a phone, it’s a paper plane icon without a label.

With the [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial), another button may take its place once the entry is saved, either to move the entry to the [next stage](https://sveltiacms.app/docs/workflows/editorial/branches#changing-the-status) or to publish it.

### Save and Publish Options

When the `skip_ci` backend option is set, the Save button in the Content Editor has a dropdown menu that allows users to choose between two saving options. See [Skipping Automatic Deployments](https://sveltiacms.app/docs/deployments/manual#skipping-automatic-deployments) for more details.

### Auto-Close Editor

When a user saves changes, the Content Editor automatically closes the editing interface and returns to the collection or file list. This streamlines the workflow by reducing the number of clicks needed to return to the main interface after saving. Users who prefer to stay in the editor after saving can change this behavior in User Preferences.

### Conflict Resolution

Several people can work on a site at the same time. Sveltia CMS keeps an eye on the repository so that a change one of them pushes isn’t lost when another saves over it:

- **When a user opens an entry**, the branch is checked for new commits, so they start from the entry as it is, not as it was when they signed in.
- **While a user edits**, the check is repeated every minute and whenever they come back to the tab. It’s a single small request to the backend, and only files that have actually changed are fetched. So the entry and asset lists follow the repository without a reload.

  If someone changes the entry that is open, a notice appears at the top of the editor saying who changed it and when. Reload Entry starts over from their version, after asking if there are unsaved changes. Dismissing the notice lets the user carry on with their own.

- **When a user saves**, the branch is checked once more. If the entry has been changed or deleted since it was opened, a dialog says so, and nothing is written until the user chooses Save Anyway. Saving over a change replaces it with theirs; saving a deleted entry creates it again.
- **On GitHub**, the commit also names the branch head it expects, so a commit against a branch that moved in the last moment is refused by GitHub rather than applied. Sveltia CMS then explains what happened, and saving again picks the other change up first.

Under the [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial), an unpublished entry lives on a branch named after the entry, not after the editor. So two people working on the same entry share it.

That branch is checked when the entry is saved. If the entry has been changed on it since the draft was opened, the same dialog appears, and nothing is written until the user chooses Save Anyway. A push to the branch at the last moment is caught too:

- On GitHub, the commit names the commit the entry was loaded or saved at, so GitHub refuses the save in the same way.
- Gitea and Forgejo can’t be told what to build on. Instead, the CMS checks that the branch still points at that commit right before saving, and refuses the save otherwise. Saving again reads the entry back first.

A conflict with the configured branch itself, if any, is dealt with when the entry is published. Publishing also checks that the pull request holds nothing the CMS hasn’t shown; see [Checks Before Publishing](https://sveltiacms.app/docs/workflows/editorial/publishing#checks-before-publishing).

The checks made while an entry is open watch the configured branch only. So a colleague’s commit to a shared workflow branch is caught at the point of saving, rather than reported in the editor beforehand.

Changes made to the same entry in the [local development workflow](https://sveltiacms.app/docs/workflows/local) aren’t detected at all.

### Deleting an Entry

The Delete Entry option in the 3-dot menu removes a saved entry along with the files in its [entry-relative media folder](https://sveltiacms.app/docs/media/internal/folders#using-entry-relative-folders), if it has one. When entries are files sharing a folder, a file another entry also uses is kept, such as an image a duplicated entry still points to.

Every entry that points at it through a [Relation field](https://sveltiacms.app/docs/fields/relation) is updated in the same commit, so no reference is left dangling. The confirmation dialog says how many entries will be updated. It refuses the deletion if clearing a reference would leave a required field empty or a multi-select field short of its minimum, or if a reference in an [editor component](https://sveltiacms.app/docs/fields/relation#references-in-editor-components) can’t be removed safely. The entries and fields in the way are then listed. See [Cascading Deletions](https://sveltiacms.app/docs/fields/relation#cascading-deletions).

Under the [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial), the deletion is staged in a pull request instead of being committed right away.

The option isn’t offered in [file and singleton collections](https://sveltiacms.app/docs/collections/files), or in collections where [entry deletion is disabled](https://sveltiacms.app/docs/collections/entries/operations#disabling-creation-and-deletion). To delete several entries at once, [select them in the entry list](https://sveltiacms.app/docs/ui/content-library#bulk-actions).

Source: https://sveltiacms.app/docs/ui/content-editor/saving

---

## Sidebar

The Content Editor includes a sidebar that provides additional information and tools related to the content being edited. Users can drag the edge of an open panel to resize it. On a small screen, where the sidebar doesn’t fit, its panels are listed in the 3-dot menu and open in a sheet at the bottom of the screen. It has the following panels, each covered below. More panels may be added in the future.

### Validation Panel

Shows any [field validation](https://sveltiacms.app/docs/field-validation) errors in the content. Clicking an error highlights the corresponding field in the editor. Results appear when an entry is saved. The Validate button in the panel header checks the entry at any time against every rule, including the [required fields](https://sveltiacms.app/docs/workflows/editorial/publishing#required-fields) that an Editorial Workflow draft can be saved without. This way, users can see what’s still missing before the entry can be published.

### History Panel

Shows the commit history of the current content file. Each commit is listed with its author and date, and with the first line of its message when the [`prompt_commit_messages`](https://sveltiacms.app/docs/backends/commit-messages#prompting-for-commit-messages) option is enabled. Without it, the messages the CMS writes for an entry are all the same, so they’re not shown. Clicking a commit opens it in the [Revisions dialog](https://sveltiacms.app/docs/ui/content-editor/drafts#comparing-and-restoring-revisions). For an unpublished entry, the [saves of the draft](https://sveltiacms.app/docs/ui/content-editor/drafts#revisions-of-an-unpublished-entry) are listed first, marked **Unpublished**. Git providers don’t follow a file across a rename, so the commits made before an entry’s slug changed are only listed if the entry redirects from its earlier URL with a [redirect property](https://sveltiacms.app/docs/collections/entries/permalinks#redirects), e.g. `aliases`, which the CMS adds when the slug changes and the collection has the `preview_path` option. This panel is not available while using the [local development workflow](https://sveltiacms.app/docs/workflows/local).

### Review Panel

Shows the reviews and comments on an unpublished entry, and lets users reply, resolve comments and ask for a review. This panel only appears with the [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial). See [Reviews and Comments](https://sveltiacms.app/docs/workflows/editorial/reviews#review-panel) for details.

### Conversation Panel

Holds comments about the entry. This panel only appears when [Sveltia CMS Additions](https://sveltiacms.app/docs/additions) is installed. See [Conversation Panel](https://sveltiacms.app/docs/additions/collaboration#conversation-panel) for details.

### Slug Panel

An entry’s slug is the identifier that appears in its filename and, in most setups, in its URL on the live site. It’s usually [generated from a template](https://sveltiacms.app/docs/collections/entries/slugs), such as the entry’s title.

The Slug panel shows the slug and lets users edit it. It can also be opened with the Edit Slug option in the 3-dot menu.

The slug is shown as read-only text, with a pencil button to edit it. While it’s being edited, it’s checked as the user types. A slug:

- cannot contain slashes or whitespace
- cannot already be in use by another entry in the same collection, including entries awaiting review under the [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial) and any other file stored in the collection folder — such as an entry the collection’s [`filter`](https://sveltiacms.app/docs/collections/entries/listings#filtering-entries) option leaves out, or one belonging to another collection sharing the folder
- must match the collection’s [`pattern` slug option](https://sveltiacms.app/docs/collections/entries/slugs#making-slugs-editable), if any

Press Enter or click the check mark button to apply the slug, or press Escape to cancel. Whatever is typed is normalized with the site’s [global slug options](https://sveltiacms.app/docs/collections/entries/slugs#global-slug-options). If the collection has a [`hint` slug option](https://sveltiacms.app/docs/collections/entries/slugs#making-slugs-editable), it’s shown at the top of the panel.

In a new entry, if the slug generated from the template is already used by another entry, a number is added to it, and a note below the slug says so. Users can edit the slug to choose another one, unless the collection’s [`editable` slug option](https://sveltiacms.app/docs/collections/entries/slugs#making-slugs-editable) prevents it.

If entry slugs are [localized](https://sveltiacms.app/docs/i18n/slugs), the panel has a section for each locale, like the Validation panel. Otherwise, there’s a single slug shared by every locale.

#### New Entries

In a new entry, the panel shows the slug the entry will be saved with. It follows the entry’s content as it is edited.

- A slug containing a date and time, such as `{{year}}-{{month}}-{{day}}-{{slug}}`, is shown with the [entry date](https://sveltiacms.app/docs/collections/entries/slugs#slug-template-tags) once its date field is filled in. Until then, or if the collection has no such field, it’s shown with the current date and time, and gets the date and time of the save.
- A random ID, such as `{{uuid_short}}`, is kept until the entry is saved, so the entry is saved with the slug shown.

Once a user gives a custom slug with the pencil button, it no longer follows the entry’s content. To go back to the generated slug, edit the slug and empty it.

If the collection is configured to [have users type the slug](https://sveltiacms.app/docs/collections/entries/slugs#having-users-type-the-slug), the panel shows a regular text field instead. It opens by itself when a user creates an entry, and the entry can’t be saved until a slug has been entered.

#### Saved Entries

In a saved entry, the pencil button renames the entry. The new slug takes effect when the entry is saved, and saving does the following in a single commit:

- **Renames the file.** The entry moves to the file path matching its new slug. Git records this as a rename, so the file’s history is preserved.

  For a [nested entry](https://sveltiacms.app/docs/collections/entries/nested) stored as an index file, its folder is renamed instead, and everything below it moves along: the entries stored there and, with [entry-relative media](https://sveltiacms.app/docs/media/internal/folders#using-entry-relative-folders), the files of each [page bundle](https://sveltiacms.app/docs/collections/entries/nested#nesting-page-bundles). The entry keeps its place in the tree. Renaming never files it under a different parent; that’s what the [Parent Folder](https://sveltiacms.app/docs/collections/entries/nested#moving-entries) field is for.

- **Adds a redirect.** If the collection has a [`preview_path`](https://sveltiacms.app/docs/collections/entries/previews#preview-paths) option, the entry’s previous URL is recorded in its data so the framework can redirect visitors from the old URL to the new one. See [Redirects](https://sveltiacms.app/docs/collections/entries/permalinks#redirects).
- **Updates references.** Every entry that points at this one through a [Relation field](https://sveltiacms.app/docs/fields/relation) is rewritten to reference the new slug, so no references are left dangling. This includes references in [editor components](https://sveltiacms.app/docs/fields/relation#references-in-editor-components) used in the body. If one of them can’t be updated safely, the rename is refused. The [Backlinks panel](#backlinks-panel) shows which entries will be updated before saving.
- **Updates links.** Links to the entry’s old URL in the text of other entries are changed to the new one. This also needs the `preview_path` or `link_path` option. The linking entries aren’t listed in the Backlinks panel. See [Link Updates](https://sveltiacms.app/docs/fields/richtext#link-updates).

In a collection with [nested entries](https://sveltiacms.app/docs/collections/entries/nested) where every entry is stored as an index file, the folder holding an entry is what identifies it. So the panel shows that folder’s name, rather than the path leading to it, with a Rename Folder button. The folder is shared by every locale unless the slugs are localized.

A name is only in the way if another folder in the same parent already uses it, so the same name can appear elsewhere in the tree. Upper and lower case aren’t told apart in that check, because a repository is often checked out on a file system that treats `Docs` and `docs` as the same folder. The rules differ slightly from a slug’s. Spaces are allowed and become hyphens, while a name is rejected if it:

- starts with a dot, which would hide the folder
- has no letters or numbers left after normalization

With [`subfolders: false`](https://sveltiacms.app/docs/collections/entries/nested#storing-nested-entries), nested entries are regular files, so the panel shows the filename without the path leading to it. Renaming the entry changes that name only: the file stays in its folder, and so do the entries around it. The name can’t be used by another entry in the same folder, but it can appear elsewhere in the tree.

The slug of a saved entry is shown without the pencil button where it can’t meaningfully change:

- in a collection that doesn’t allow it with the [`editable` slug option](https://sveltiacms.app/docs/collections/entries/slugs#making-slugs-editable)
- on an entry awaiting deletion under the Editorial Workflow
- on a nested entry without a name of its own to change:
  - in the default `subfolders` mode, if the collection doesn’t have the [`meta.path.index_file`](https://sveltiacms.app/docs/collections/entries/nested#choosing-a-parent-folder) option
  - with `subfolders: false`, if the entry is a folder’s index file, or the collection’s [`path`](https://sveltiacms.app/docs/collections/entries/file-paths) option doesn’t end with `{{slug}}`

The panel isn’t available for entries in [file and singleton collections](https://sveltiacms.app/docs/collections/files), whose filenames are fixed in the configuration, or for [Hugo’s special index file](https://sveltiacms.app/docs/collections/entries/listings#managing-hugo-s-special-index-file).

### Backlinks Panel

Shows all the content files that reference the current content file via [Relation fields](https://sveltiacms.app/docs/fields/relation), including those of [editor components](https://sveltiacms.app/docs/fields/relation#references-in-editor-components) used in the body. Clicking a backlink opens the referencing content file in the editor. For example, users can see all blog posts that reference a specific author or tag, which can be useful for quickly navigating between related content.

### AI Assistant Panel

Lets users chat with an AI model about the entry, and review and apply the changes it proposes. The model can also [search the web](https://sveltiacms.app/docs/integrations/ai/assistant#searching-the-web). The panel can be [turned off](https://sveltiacms.app/docs/integrations/ai/assistant#turning-it-off). See [AI Assistant](https://sveltiacms.app/docs/integrations/ai/assistant) for details.

Source: https://sveltiacms.app/docs/ui/content-editor/sidebar
