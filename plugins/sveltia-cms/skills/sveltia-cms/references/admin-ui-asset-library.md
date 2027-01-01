# Admin User Interface: Asset Library

The asset library: browsing, uploading, organizing and managing assets and their folders. For the rest of the admin UI, see `admin-ui.md`; for configuring media folders and asset metadata, see `media-internal.md`.

Generated from the Sveltia CMS documentation. Do not edit by hand.

## Asset Library

Sveltia CMS’s Asset Library allows users to efficiently manage and organize media files, including images, videos and documents. It serves as a centralized hub for all digital assets, making it easy to upload, categorize and retrieve files as needed.

Files can be stored in the Git repository with the [internal media storage](https://sveltiacms.app/docs/media/internal), or on an [external media storage provider](https://sveltiacms.app/docs/media/cloud) such as Amazon S3, Cloudflare R2 or Uploadcare.

![The Asset Library showing a grid of photos and the details of a selected image](https://sveltiacms.app/images/landing/asset-library-light.webp?20261229)

### Features

The Asset Library includes the following features:

#### Folders

The sidebar lists every folder the CMS can reach, in the repository and on cloud storage services, and you can browse them folder by folder. See [Folders](https://sveltiacms.app/docs/ui/asset-library/folders) for the locations, subfolders and read-only folders.

#### Asset List

Thumbnails are displayed for image, video and PDF files for easy identification. Users can switch between grid and list views, sort assets by name and filter them by file type. To make thumbnails load faster in a large library, you can [provide pre-built ones](https://sveltiacms.app/docs/media/internal/thumbnails).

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

### Preventing Renames and Moves

You can stop editors from renaming or moving files with the `asset_library.rename` and `asset_library.move` options. When a file is renamed or moved, the CMS updates the entries using it, but it can’t see references in your site’s templates, stylesheets or scripts, so those would break.

| Option | Default | Description |
| --- | --- | --- |
| `rename` | `true` | When `false`, the **Rename** menu item is removed for files. |
| `move` | `true` | When `false`, the **Move** menu item is removed, and files can’t be dragged to a folder or a cloud storage service. |

```yaml YAML
asset_library:
  rename: false
  move: false
```

```toml TOML
[asset_library]
rename = false
move = false
```

```json JSON
{
  "asset_library": {
    "rename": false,
    "move": false
  }
}
```

```js JavaScript
{
  asset_library: {
    rename: false,
    move: false,
  },
}
```

If either option is `false`, folders can’t be renamed either, because renaming a folder changes the path of every file in it.

You can still upload, replace, edit and delete files, and create and delete folders. Replacing a file is safe because it keeps its name and path.

The options apply to repository folders and [cloud storage services](https://sveltiacms.app/docs/ui/asset-library/folders#cloud-storage-services), but not to Cloudinary and ImageKit, whose files are managed in their own widgets. Files moved as a result of saving an entry aren’t affected. The [`readonly` option](#making-the-asset-library-read-only) takes precedence, as it disables all changes.

**Limitations**

Editors can still delete a file, which breaks references to it as well, or delete it and upload it again under another name. Like `readonly`, these options only affect the Sveltia CMS interface. Anyone with write access to the repository can still rename or move the files through Git or the Git hosting service.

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
- **Rename** a folder from its options menu. The new name follows the same rules as a new folder’s. Every asset in the folder, at any depth, is moved along in the same commit, and the File and Image fields and Markdown images that reference them are updated with the new paths. This isn’t available if [renaming or moving is turned off](https://sveltiacms.app/docs/ui/asset-library#preventing-renames-and-moves).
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

Renaming or moving a file can break references to it in your site’s templates, stylesheets or scripts, which the CMS can’t update. To prevent this, you can [turn off renaming and moving](https://sveltiacms.app/docs/ui/asset-library#preventing-renames-and-moves).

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

Entries can also hold the size and focal point of an image, with the [`fields`](https://sveltiacms.app/docs/fields/image#updating-an-image) option of the Image field or the [`image_fields`](https://sveltiacms.app/docs/fields/richtext#image-properties) option of the RichText field. These values are updated in the same commit. So are the size and duration of a video, with the [`fields`](https://sveltiacms.app/docs/fields/video#video-properties) option of the Video field.

Some images can’t be edited, and some data is lost:

- AVIF, GIF and HEIC images can’t be edited, because browsers can’t save images in these formats. SVG images open in the text editor instead.
- Animated images can’t be edited, because only the first frame would be kept.
- Files on [external locations](https://sveltiacms.app/docs/ui/asset-library/folders#external-locations) can’t be edited.
- Exif metadata, such as the date and location of a photo, and the color profile are removed from an edited image.

**Future Plans**

More advanced digital asset management (DAM) features are planned for future updates.

Source: https://sveltiacms.app/docs/ui/asset-library/managing
