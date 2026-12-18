# Media Storage

The `media_libraries` option and the features shared by all storage providers: image optimization, file size limits, filename templates and creating images in the CMS. For media folders and asset metadata, see `media-internal.md`. For third-party services, see `media-external.md` and `media-s3.md`.

Generated from the Sveltia CMS documentation. Do not edit by hand.

## Media Storage

Sveltia CMS supports multiple media storage providers for managing media assets such as images and files. You can choose from the built-in internal media storage that saves files directly in your Git repository, or integrate with popular cloud-based media storage services for enhanced capabilities.

**Note for Netlify/Decap CMS users**

In Sveltia CMS, the term “media storage provider” is used instead of “media library” to avoid confusion with Sveltia CMS’s [Asset Library feature](https://sveltiacms.app/docs/ui/asset-library) that lets users manage media assets from multiple sources in one place. There is no change in functionality or configuration; it’s simply a terminology update.

### Internal Storage

The [internal media storage](https://sveltiacms.app/docs/media/internal) allows you to store media files directly in your Git repository along with your content files. It supports various configuration options for organizing and managing media files effectively.

### External Storage

Sveltia CMS supports integrations with popular cloud-based media storage providers for enhanced capabilities such as automatic image transformations, CDN delivery and more. Sveltia CMS currently supports the following external media storage providers:

- [Amazon S3](https://sveltiacms.app/docs/media/amazon-s3) and S3-compatible providers:
  - [Backblaze B2](https://sveltiacms.app/docs/media/backblaze-b2)
  - [Bunny Storage](https://sveltiacms.app/docs/media/bunny-storage)
  - [Cloudflare R2](https://sveltiacms.app/docs/media/cloudflare-r2)
  - [DigitalOcean Spaces](https://sveltiacms.app/docs/media/digitalocean-spaces)
  - [Neon Object Storage](https://sveltiacms.app/docs/media/neon-object-storage)
  - [Scaleway Object Storage](https://sveltiacms.app/docs/media/scaleway-object-storage)
  - [Supabase Storage](https://sveltiacms.app/docs/media/supabase-storage)
  - Any other S3-compatible service, including self-hosted servers such as [Garage](https://garagehq.deuxfleurs.fr/) and [MinIO](https://www.min.io/), through the Amazon S3 integration’s `endpoint` option. See [Self-Hosted Storage](https://sveltiacms.app/docs/media/amazon-s3#self-hosted-storage) for details.
- [Azure Blob Storage](https://sveltiacms.app/docs/media/azure-blob-storage)
- [Cloudinary](https://sveltiacms.app/docs/media/cloudinary)
- [ImageKit](https://sveltiacms.app/docs/media/imagekit)
- [Uploadcare](https://sveltiacms.app/docs/media/uploadcare)

Unlike backends, you can use multiple storage providers simultaneously in Sveltia CMS. Each media storage provider integration includes its own configuration instructions.

**Breaking changes from Netlify/Decap CMS**

Sveltia CMS does not support the deprecated **Netlify Large Media** service. If you’re using it with Netlify/Decap CMS, you will need to migrate your assets to one of the supported providers mentioned above.

Also, Sveltia CMS does not support the undocumented custom media storage provider API. The `CMS.registerMediaLibrary` method is a no-op in Sveltia CMS. We may add support for custom storage providers in future releases, though compatibility with existing Netlify/Decap CMS custom media libraries is not guaranteed.

**Future Plans**

More integration options may be added in the future.

### Configuration

Relevant configuration options can be set in the `media_folder`, `public_folder` and `media_libraries` options of your CMS configuration file. The `media_library` option from Netlify/Decap CMS is also supported for backward compatibility.

The following example demonstrates how to configure multiple providers in Sveltia CMS:

```yaml YAML
# Default media storage paths
media_folder: /public/media
public_folder: /media

# Media provider features
media_libraries:
  default:
    config:
      max_file_size: 1024000 # default: Infinity
      slugify_filename: true # default: false
      # transformations: # See the documentation for details
  cloudinary:
    config:
      cloud_name: YOUR_CLOUD_NAME
      api_key: YOUR_API_KEY
    output_filename_only: true
  uploadcare:
    config:
      publicKey: YOUR_PUBLIC_KEY
    settings:
      autoFilename: true
      defaultOperations: '/resize/800x600/'
```

```toml TOML
# Default media storage paths
media_folder = "/public/media"
public_folder = "/media"

# Media provider features
[media_libraries.default]
[media_libraries.default.config]
max_file_size = 1024000 # default: Infinity
slugify_filename = true # default: false
# transformations: See the documentation for details

[media_libraries.cloudinary]
output_filename_only = true

[media_libraries.cloudinary.config]
cloud_name = "YOUR_CLOUD_NAME"
api_key = "YOUR_API_KEY"

[media_libraries.uploadcare]
[media_libraries.uploadcare.config]
publicKey = "YOUR_PUBLIC_KEY"

[media_libraries.uploadcare.settings]
autoFilename = true
defaultOperations = "/resize/800x600/"
```

```json JSON
{
  "media_folder": "/public/media",
  "public_folder": "/media",
  "media_libraries": {
    "default": {
      "config": {
        "max_file_size": 1024000,
        "slugify_filename": true
      }
    },
    "cloudinary": {
      "config": {
        "cloud_name": "YOUR_CLOUD_NAME",
        "api_key": "YOUR_API_KEY"
      },
      "output_filename_only": true
    },
    "uploadcare": {
      "config": {
        "publicKey": "YOUR_PUBLIC_KEY"
      },
      "settings": {
        "autoFilename": true,
        "defaultOperations": "/resize/800x600/"
      }
    }
  }
}
```

```js JavaScript
{
  media_folder: "/public/media",
  public_folder: "/media",
  media_libraries: {
    default: {
      config: {
        max_file_size: 1024000,
        slugify_filename: true,
      },
    },
    cloudinary: {
      config: {
        cloud_name: "YOUR_CLOUD_NAME",
        api_key: "YOUR_API_KEY",
      },
      output_filename_only: true,
    },
    uploadcare: {
      config: {
        publicKey: "YOUR_PUBLIC_KEY",
      },
      settings: {
        autoFilename: true,
        defaultOperations: "/resize/800x600/",
      },
    },
  },
}
```

See the individual media storage provider documentation for specific configuration options and details.

The `media_libraries` option can also be defined for a [File](https://sveltiacms.app/docs/fields/file) or [Image](https://sveltiacms.app/docs/fields/image) field. The options of each provider are merged over the same provider’s top-level options. This includes the internal media storage (`default`), the stock photo providers (`stock_assets`), [image creation](https://sveltiacms.app/docs/ui/image-creation) (`image_creation`) and the shared `all` options. A field therefore only needs to set the options it changes, or `false` to make the provider unavailable for the field. Providers not defined at the field level fall back to the top-level configuration.

The options are merged as follows:

- A nested object such as `config` is merged key by key, but only one level deep.
- Other values, including arrays such as the `providers` list, are replaced.
- The `all` options are merged shallowly, too.

As a result, a field-level `transformations` map, under `all` or `default.config`, replaces the top-level one as a whole rather than being merged format by format.

**Legacy `media_library` Option**

Sveltia CMS supports the legacy `media_library` option for backward compatibility with Netlify/Decap CMS. For new configurations, use the `media_libraries` option instead.

With the legacy option, only a single media storage provider can be configured. If both options define the same provider, `media_libraries` takes precedence. Netlify/Decap CMS requires the `name`, but Sveltia CMS applies a legacy option without a `name` to the internal media storage.

Here is an example of configuring Cloudinary using the legacy option:

```yaml
media_library:
  name: cloudinary
  config:
    cloud_name: YOUR_CLOUD_NAME
    api_key: YOUR_API_KEY
  output_filename_only: true
```

### Storage Opened First

The Select File and Select Image dialogs open on the first repository folder, such as Global Assets, even when an external storage provider is configured. If your editors usually upload files to an external provider, set that provider’s `default` option to `true`. The dialogs then open on it, so files don’t end up in your repository by mistake.

```yaml YAML
media_libraries:
  aws_s3:
    access_key_id: YOUR_ACCESS_KEY_ID
    bucket: my-website-assets
    region: us-east-1
    default: true
```

```toml TOML
[media_libraries.aws_s3]
access_key_id = "YOUR_ACCESS_KEY_ID"
bucket = "my-website-assets"
region = "us-east-1"
default = true
```

```json JSON
{
  "media_libraries": {
    "aws_s3": {
      "access_key_id": "YOUR_ACCESS_KEY_ID",
      "bucket": "my-website-assets",
      "region": "us-east-1",
      "default": true
    }
  }
}
```

```js JavaScript
{
  media_libraries: {
    aws_s3: {
      access_key_id: 'YOUR_ACCESS_KEY_ID',
      bucket: 'my-website-assets',
      region: 'us-east-1',
      default: true,
    },
  },
}
```

The option is available for Amazon S3 and the S3-compatible providers, Azure Blob Storage, Cloudinary, ImageKit, Uploadcare and the internal media storage (`default`). Editors can still pick any other location in the dialog.

The option can also be set in the `media_libraries` option of a File or Image field:

- **Field over site:** A provider marked in the field takes precedence over one marked at the top level.
- **Clearing the mark:** Set `default: false` on a provider in the field to clear its top-level mark.
- **Back to the repository:** Set `default: true` on the internal media storage, i.e. `media_libraries.default.default`, to make a field open the repository folder again.
- **Unavailable providers:** A marked provider that isn’t offered is skipped. For example, it may be disabled for the field, or the field may [select a folder](https://sveltiacms.app/docs/fields/file#selecting-a-folder), which can only be picked from the repository. The next marked provider opens instead, or the first repository folder if there’s none.
- **Several marks:** Mark only one provider. If more are marked, the first one offered is used, in the order they’re listed.

The option only applies to the dialogs. The Asset Library still opens on All Assets, and files dropped directly on a File or Image field aren’t affected. The legacy `media_library` option doesn’t support it.

### Creating Images

Instead of uploading a file, users can create an image in the CMS: a QR code, a photo, a screenshot or an AI-generated image. See [Creating Images](https://sveltiacms.app/docs/ui/image-creation) for details, including how to turn this off.

### Additional Features

A couple of additional features are available to enhance media management. These features apply to the internal media storage and to files uploaded to external storage providers, except for Cloudinary and ImageKit, which use their own Media Library widgets.

The configuration goes in the `media_libraries` option, under the `all` key. For the internal media storage, these options can be overridden by the same options in `media_libraries.default.config`. A File or Image field can also have its own `media_libraries.all` options, which are merged into the global ones.

For the internal media storage, the options are applied in this order, each overriding the previous ones:

1. the top-level `all`
1. the top-level `default.config`
1. the field-level `all`
1. the field-level `default.config`

So a field-level `all` option takes precedence over the same option in the top-level `default.config`.

#### Image Optimization

You can enable automatic image optimization by configuring the `transformations` option in the `media_libraries` configuration. This allows you to specify how uploaded images should be processed and optimized before being stored.

For example, you can convert raster images to WebP format, resize them to a maximum dimension and optimize SVG files.

```yaml YAML
media_libraries:
  all:
    transformations:
      raster_image: # original format
        format: webp # new format, only `webp` is supported
        quality: 85 # integer between 0 and 100, default: 85
        width: 2048 # default: original size
        height: 2048 # default: original size
      svg:
        optimize: true # default: false
```

```toml TOML
[media_libraries.all]
[media_libraries.all.transformations]
[media_libraries.all.transformations.raster_image]
format = "webp"
quality = 85
width = 2048
height = 2048
[media_libraries.all.transformations.svg]
optimize = true
```

```json JSON
{
  "media_libraries": {
    "all": {
      "transformations": {
        "raster_image": {
          "format": "webp",
          "quality": 85,
          "width": 2048,
          "height": 2048
        },
        "svg": {
          "optimize": true
        }
      }
    }
  }
}
```

```js JavaScript
{
  media_libraries: {
    all: {
      transformations: {
        raster_image: {
          format: "webp",
          quality: 85,
          width: 2048,
          height: 2048,
        },
        svg: {
          optimize: true,
        },
      },
    },
  },
}
```

Then, whenever a user selects images to upload, those images are automatically optimized, all within the browser. Raster images such as JPEG and PNG are converted to WebP format and resized if necessary. If the `optimize` option is `true`, SVG images are minified using the [SVGO](https://github.com/svg/svgo) library, which removes unnecessary data such as comments and editor metadata.

In case you’re not aware, [WebP](https://developers.google.com/speed/webp) offers better compression than conventional formats and is now [widely supported](https://caniuse.com/webp) across major browsers. So there is no reason not to use WebP on the web.

- `raster_image` applies to any supported raster image format: `avif`, `gif`, `heic`, `jpeg`, `png` and `webp`. If you like, you can use a specific format as key instead of `raster_image`, or in addition to it to give one format different options.
- The `width` and `height` options are the maximum width and height in pixels, respectively. If an image is larger than the specified dimension, it will be scaled down, keeping the aspect ratio. Smaller images will not be scaled up. To change this behavior, e.g. to crop every image to the same aspect ratio, use the [`fit` option](#image-fit).
- If the browser can’t encode WebP, the image may be saved in PNG format instead, with the file extension changed accordingly.
- File processing is a bit slow on Safari because [native WebP encoding](https://caniuse.com/mdn-api_htmlcanvaselement_toblob_type_parameter_webp) is [not supported](https://bugs.webkit.org/show_bug.cgi?id=183257) and the [jSquash](https://github.com/jamsinclair/jSquash) library is used instead.
- AVIF conversion is not supported because no browser has native AVIF encoding support ([Chromium won’t fix it](https://issues.chromium.org/issues/40848792)) and the third-party library (and AVIF encoding in general) is very slow.
- This feature is not intended for creating image variants in different formats and sizes. It should be done with a framework during the build process. Popular frameworks like [Astro](https://docs.astro.build/en/guides/images/), [Eleventy](https://www.11ty.dev/docs/plugins/image/), [Hugo](https://gohugo.io/content-management/image-processing/), [Next.js](https://nextjs.org/docs/pages/api-reference/components/image) and [SvelteKit](https://svelte.dev/docs/kit/images) have built-in image processing capabilities.
- Animated GIF, WebP and PNG images are uploaded as they are, without conversion, resizing or cropping, because only their first frame would be kept otherwise.
- Exif metadata is stripped from raster images to reduce file size. If you want to keep it, upload the original files without optimization and use the framework to process them later.

##### Image Fit

By default, images are only scaled down to fit within the `width` and `height`. Use the `fit` option of a raster image transformation to resize or crop them in another way. The values work like those of [Cloudflare Images](https://developers.cloudflare.com/images/optimization/features/#fit). In the table, the target size is the `width` and `height` you set.

| Value | Result | Crops | Scales Up |
| --- | --- | --- | --- |
| `scale-down` (default) | A larger image is scaled down to fit within the target size. A smaller one keeps its size. | No | No |
| `contain` | Same as `scale-down`, but a smaller image is scaled up to fit. | No | Yes |
| `scale-up` | A smaller image is scaled up to fit within the target size. A larger one keeps its size. | No | Yes |
| `cover` | The image is scaled to fill the target size, and anything outside is cropped. The result always has the exact size. | Yes | Yes |
| `crop` | Same as `cover`, but an image is never scaled up, so a smaller one keeps its size and aspect ratio. | Yes | No |
| `aspect-crop` | Same as `crop`, but a smaller image is also cropped to the aspect ratio of the target size. | Yes | No |
| `pad` | Same as `scale-down`, but transparent space is added around the image to make up the exact size. | No | No |
| `squeeze` | The image is stretched or squashed to the exact size, which can distort it. | No | Yes |

To change the aspect ratio, set both `width` and `height`. If you set only one, the other follows from the original aspect ratio, so nothing is cropped or padded.

For example, the following Image field crops uploaded images to 16:9 without enlarging small ones:

```yaml YAML
- name: cover
  label: Cover Image
  widget: image
  media_libraries:
    all:
      transformations:
        raster_image:
          width: 1600
          height: 900
          fit: aspect-crop
```

```toml TOML
[[fields]]
name = "cover"
label = "Cover Image"
widget = "image"
[fields.media_libraries.all.transformations.raster_image]
width = 1600
height = 900
fit = "aspect-crop"
```

```json JSON
{
  "name": "cover",
  "label": "Cover Image",
  "widget": "image",
  "media_libraries": {
    "all": {
      "transformations": {
        "raster_image": {
          "width": 1600,
          "height": 900,
          "fit": "aspect-crop"
        }
      }
    }
  }
}
```

```js JavaScript
{
  name: "cover",
  label: "Cover Image",
  widget: "image",
  media_libraries: {
    all: {
      transformations: {
        raster_image: {
          width: 1600,
          height: 900,
          fit: "aspect-crop",
        },
      },
    },
  },
}
```

Images are cropped around their center. To keep another part, users can first crop the image to the same aspect ratio with the [image editor](https://sveltiacms.app/docs/ui/asset-library#editing-images), so that there’s nothing left to crop automatically.

Only new uploads are transformed. An existing asset selected for the field keeps its own size and aspect ratio.

##### HEIC Photos

Photos taken on an iPhone or a recent Android phone are often saved in HEIC (HEIF) format, which only Safari can display. When the `raster_image` or `heic` transformation is configured, HEIC photos are accepted by Image fields and the Asset Library, and converted on upload like any other raster image:

- The photo is decoded within the browser using [libheif](https://github.com/strukturag/libheif) compiled to WebAssembly. The decoder, [`@discourse/heic`](https://www.npmjs.com/package/@discourse/heic), is a build from the [jSquash](https://github.com/jamsinclair/jSquash) project and is downloaded from UNPKG on first use (about 300 KB). Decoding runs in a Web Worker so the interface stays responsive. It takes about half a second for a 12-megapixel photo on a recent laptop. Photos are decoded one at a time. Safari decodes HEIC natively, so nothing is downloaded there.
- A HEIC photo saved with a `.jpg` extension is detected by its content and converted as well. This happens when a photo is renamed rather than converted. Without HEIC conversion, such a file is rejected as unusable, because browsers other than Safari can’t display it.
- A HEIC photo that can’t be decoded is rejected rather than uploaded as is.
- Use the `heic` key to give HEIC photos their own options, such as a smaller maximum dimension, since they’re typically full-resolution camera shots.
- If your site adopts a [Content Security Policy](https://sveltiacms.app/docs/security#setting-up-content-security-policy), add `blob:` to the `worker-src` directive so that the decoder can run in a Web Worker. The decoder falls back to the main thread otherwise, which freezes the interface during decoding.

Without HEIC conversion, Image fields don’t offer HEIC photos in the file picker, while `.heic` files uploaded to the Asset Library are stored as they are.

Thumbnails of HEIC photos already in the repository are generated with the same decoder regardless of the configuration.

**Future Plans**

We may add more transformation options in the future.

#### File Size Limits

To restrict the maximum file size for uploads, set the `max_file_size` option (in bytes) in the `media_libraries` configuration, either at the top level or in a File/Image field. The default value is `Infinity`, meaning there is no limit. The legacy field-level `media_library.config.max_file_size` option from Netlify/Decap CMS is also supported for the internal media storage.

For example, to set a maximum file size of 1 MB for all uploads, add the following to your `config.yml`:

```yaml YAML
media_libraries:
  all:
    max_file_size: 1024000
```

```toml TOML
[media_libraries.all]
max_file_size = 1024000
```

```json JSON
{
  "media_libraries": {
    "all": {
      "max_file_size": 1024000
    }
  }
}
```

```js JavaScript
{
  media_libraries: {
    all: {
      max_file_size: 1024000,
    },
  },
}
```

#### Slugification of Filenames

Some frameworks and static site generators have restrictions on filenames, such as not allowing spaces or special characters. To ensure compatibility, you can enable filename slugification by setting the `slugify_filename` option to `true` in the `media_libraries` configuration.

```yaml YAML
media_libraries:
  all:
    slugify_filename: true
```

```toml TOML
[media_libraries.all]
slugify_filename = true
```

```json JSON
{
  "media_libraries": {
    "all": {
      "slugify_filename": true
    }
  }
}
```

```js JavaScript
{
  media_libraries: {
    all: {
      slugify_filename: true,
    },
  },
}
```

Once enabled, any uploaded file will have its filename converted to a URL-friendly format, according to the [global slug options](https://sveltiacms.app/docs/collections/entries/slugs#global-slug-options). The same applies to a file renamed in the [Asset Library](https://sveltiacms.app/docs/ui/asset-library), or in a [File](https://sveltiacms.app/docs/fields/file) or [Image](https://sveltiacms.app/docs/fields/image) field before the entry is saved. The resulting filename is shown below the input. For example, `Blog Photo 1.jpg` is saved as `blog-photo-1.jpg`.

#### Renaming Uploaded Files

Files are uploaded with their original names by default, which are often meaningless, like `IMG_1234.jpg`, or may reveal private information. To give uploaded files consistent names, set the `filename_template` option to a template for the new filename.

```yaml YAML
media_libraries:
  all:
    filename_template: '{{year}}{{month}}{{day}}-{{uuid_short}}'
```

```toml TOML
[media_libraries.all]
filename_template = "{{year}}{{month}}{{day}}-{{uuid_short}}"
```

```json JSON
{
  "media_libraries": {
    "all": {
      "filename_template": "{{year}}{{month}}{{day}}-{{uuid_short}}"
    }
  }
}
```

```js JavaScript
{
  media_libraries: {
    all: {
      filename_template: "{{year}}{{month}}{{day}}-{{uuid_short}}",
    },
  },
}
```

With this configuration, a photo named `IMG_1234.jpg` uploaded on September 29, 2026, would be saved as something like `20260929-392bdcf3b642.jpg`.

The template supports the same [template tags](https://sveltiacms.app/docs/collections/entries/slugs#slug-template-tags) and [string transformations](https://sveltiacms.app/docs/string-transformations) as the entry `slug` option, plus the following tags for the original file:

- `{{filename}}`: The original filename without the extension, e.g. `IMG_1234`.
- `{{extension}}`: The original file extension, e.g. `jpg`.

Keep these points in mind:

- The file extension is always appended to the new filename, so don’t include it in the template. If the file is converted to another format by [image optimization](#image-optimization), the new extension is used.
- The value of each tag is slugified according to the [global slug options](https://sveltiacms.app/docs/collections/entries/slugs#global-slug-options), while the rest of the template is used as is, except for characters that are not allowed in filenames. Enable the [`slugify_filename`](#slugification-of-filenames) option as well to slugify the whole filename.
- If a file with the same name already exists in the folder, a number is appended to the new filename, like `20260929-392bdcf3b642-1.jpg`.
- A file that replaces an existing asset keeps the name of that asset.

When a file is added to a [File](https://sveltiacms.app/docs/fields/file) or [Image](https://sveltiacms.app/docs/fields/image) field in the internal media storage, it’s renamed when the entry is saved. So you can also use the tags that refer to the entry, like `{{slug}}` for the entry slug and `{{fields.title}}` for a field value.

Before the entry is saved, the field shows the file with its new filename, and the name follows any changes to the entry. For example, with the `{{slug}}-{{filename}}` template, a photo named `IMG_1234.jpg` added to an entry with the `summer-trip` slug would be saved as `summer-trip-img-1234.jpg`.

In a multilingual entry, the tags are filled with the content of the default locale, so a file used in several locales has the same name everywhere. If the user renames the file by hand before saving the entry, the template no longer applies to the file.

A file uploaded from an entry to an external storage provider is renamed right away with the entry’s values at that time, and its name doesn’t follow later changes. Fill in the fields the template depends on first: a tag with no value yet is replaced with a random value.

A file uploaded in the [Asset Library](https://sveltiacms.app/docs/ui/asset-library) has no entry, so only the date/time tags, the unique identifier tags, `{{filename}}` and `{{extension}}` make sense there. Any other tag is replaced with a random value.

The option can also be set for a specific File or Image field, under the field’s `media_libraries` option. For example, to name the cover images of blog posts after the entry:

```yaml
collections:
  - name: posts
    fields:
      - name: cover
        label: Cover Image
        widget: image
        media_libraries:
          default:
            config:
              filename_template: '{{slug}}-cover'
```

### Cloud Storage Options

The following options apply to Amazon S3, S3-compatible providers and Azure Blob Storage.

#### Custom Storage Name

Each cloud storage provider appears in the CMS under its own name. To show another name, set the `label` option. This is useful when the [Amazon S3 integration](https://sveltiacms.app/docs/media/amazon-s3#self-hosted-storage) connects to a self-hosted server, where “Amazon S3” would mislead your editors.

```yaml YAML
media_libraries:
  aws_s3:
    label: Garage
    endpoint: https://s3.example.com
    region: garage
    access_key_id: YOUR_ACCESS_KEY_ID
    bucket: my-website-assets
```

```toml TOML
[media_libraries.aws_s3]
label = "Garage"
endpoint = "https://s3.example.com"
region = "garage"
access_key_id = "YOUR_ACCESS_KEY_ID"
bucket = "my-website-assets"
```

```json JSON
{
  "media_libraries": {
    "aws_s3": {
      "label": "Garage",
      "endpoint": "https://s3.example.com",
      "region": "garage",
      "access_key_id": "YOUR_ACCESS_KEY_ID",
      "bucket": "my-website-assets"
    }
  }
}
```

```js JavaScript
{
  media_libraries: {
    aws_s3: {
      label: 'Garage',
      endpoint: 'https://s3.example.com',
      region: 'garage',
      access_key_id: 'YOUR_ACCESS_KEY_ID',
      bucket: 'my-website-assets',
    },
  },
}
```

The name appears in the Asset Library, the Select File and Select Image dialogs, and the Settings dialog. The `label` option isn’t localized, and it’s only read from the top-level options, so it’s ignored in the `media_libraries` option of a field.

#### Entry-Based Folders

A File or Image field can use template tags in the `prefix` option to keep the files of each entry in a folder of their own. Editors then don’t have to create the folder themselves. For example, the following field stores its files in a folder named after the entry’s `release` field, such as `12/`:

```yaml YAML
fields:
  - name: release
    label: Episode Number
    widget: number
    value_type: int
  - name: audio
    label: Audio
    widget: file
    media_libraries:
      aws_s3:
        prefix: '{{fields.release}}/'
```

```toml TOML
[[fields]]
name = "release"
label = "Episode Number"
widget = "number"
value_type = "int"

[[fields]]
name = "audio"
label = "Audio"
widget = "file"

[fields.media_libraries.aws_s3]
prefix = "{{fields.release}}/"
```

```json JSON
{
  "fields": [
    {
      "name": "release",
      "label": "Episode Number",
      "widget": "number",
      "value_type": "int"
    },
    {
      "name": "audio",
      "label": "Audio",
      "widget": "file",
      "media_libraries": {
        "aws_s3": {
          "prefix": "{{fields.release}}/"
        }
      }
    }
  ]
}
```

```js JavaScript
{
  fields: [
    {
      name: 'release',
      label: 'Episode Number',
      widget: 'number',
      value_type: 'int',
    },
    {
      name: 'audio',
      label: 'Audio',
      widget: 'file',
      media_libraries: {
        aws_s3: {
          prefix: '{{fields.release}}/',
        },
      },
    },
  ],
}
```

The other options of the provider, including the required ones such as `bucket`, are taken from the top-level `media_libraries` option, so the field only needs to set `prefix`.

Keep the following in mind:

- **Tags:** Use `{{fields.name}}` for a field value. The `{{slug}}` tag and date/time tags such as `{{year}}` work too, as do [string transformations](https://sveltiacms.app/docs/string-transformations). A tag can’t refer to the list item a file belongs to, so a field in a list item needs its full path, e.g. `{{fields.episodes.0.release}}`.
- **Field level only:** The top-level `prefix` option can’t contain template tags, because there’s no entry to read the values from. The CMS shows a warning if they’re used there.
- **Values:** Each value is slugified, so it always stands for a single folder. For example, `Season 1/Pilot` becomes `season-1-pilot`.
- **Empty fields:** Until the fields used in the prefix have values, the dialog asks the editor to fill them in, and files can’t be listed or uploaded. This keeps files from ending up in the wrong folder.
- **Browsing:** The dialog only lists the files under the prefix, so an editor can’t pick a file from another entry’s folder there. The Asset Library has no entry to read from, so it uses the provider’s top-level options.
- **Later changes:** Changing a field value doesn’t move files that have already been uploaded. Their URLs stay valid, and new uploads go to the new folder.
- **Not access control:** The prefix organizes files, but it doesn’t restrict them. An editor’s credentials still have the access you gave them.

Source: https://sveltiacms.app/docs/media

---

## Creating Images

Users don’t always have an image file ready to upload. Sveltia CMS lets them create one on the spot, without another app:

- [AI](#ai): generates an image from a description.
- [Camera](#camera): takes a photo.
- [Screenshot](#screenshot): captures a screen, window or browser tab.
- [QR Code](#qr-code): turns text or a URL into a QR code.

All of them are offered by default, as long as the browser supports them. You can [choose which ones to offer](#configuration), or turn them all off.

### Where to Create Images

#### In the Select Image Dialog

When you select an image for an [Image](https://sveltiacms.app/docs/fields/image) field, or click the Image button of a [RichText](https://sveltiacms.app/docs/fields/richtext) field, the dialog lists the options under **New Image**, below the stock photos.

Once you click **Done**, the image is added to the location that a file dropped onto the field would go to, and selected. Click **Insert** to use it.

It has to be clear where the image goes, so **New Image** isn’t listed when:

- no location can store the image, e.g. because the only folder is read-only
- several locations can, e.g. the repository and Amazon S3, and none is marked with the [`default` option](https://sveltiacms.app/docs/media#storage-opened-first)

[Cloudinary](https://sveltiacms.app/docs/media/cloudinary) and [ImageKit](https://sveltiacms.app/docs/media/imagekit) only take files through their own widgets, so they don’t count as a location.

#### In the Asset Library

Click **New** next to the **Upload** button in the [Asset Library](https://sveltiacms.app/docs/ui/asset-library). On a small screen, it’s a floating button without a label.

Once you click **Done**, the image is uploaded to the folder or cloud storage service you’re browsing. For a repository folder, you’re asked to confirm the upload first.

### Creation Methods

#### AI

Pick a model, describe the image, choose a format, then click **Generate**. This can take a couple of minutes, and you can cancel it in the meantime.

Each request generates one image, which can be edited like a photo. Click **Generate Again** to get another one, which replaces the current image.

The first time you use a provider, the panel asks for its API key.

The image is saved in WebP format by default. You can choose PNG or JPEG instead, even after the image is generated: it’s converted when you click **Done**, so you don’t have to pay for another one.

See [Image Generation](https://sveltiacms.app/docs/integrations/ai/images#image-generation) for the supported models, the cost and other things to keep in mind.

#### Camera

The camera starts when the panel opens, once the user has allowed the browser to use it. Click **Take Photo**, then:

- click the pencil button to [crop, rotate or resize](https://sveltiacms.app/docs/ui/asset-library#editing-images) the photo
- click **Retake** to take another one
- click **Done** to use it

On a device with more than one camera, a button switches between them, e.g. the front and back cameras of a phone.

Photos are saved in JPEG format by default. For smaller files, choose WebP before you take the photo.

#### Screenshot

Click **Select** and pick a screen, window or tab in the browser’s dialog. Then click **Take Screenshot**. Like a photo, a screenshot can be edited or taken again.

Screenshots are saved in PNG format by default. For smaller files, choose WebP before you take the screenshot. Both formats are lossless, which keeps text sharp.

Most mobile browsers can’t capture the screen, so this option isn’t offered there.

#### QR Code

Enter text or a URL, choose SVG, PNG or WebP, then click **Generate**. If you change the text or format, generate the QR code again.

In any format, the image is 1024 pixels wide, large enough for print, and includes the blank margin that QR code scanners need. WebP images are as sharp as PNG ones, and typically much smaller.

The QR code is generated in the browser, so the text isn’t sent to any service.

### Requirements

#### Browser Permissions

Browsers only let a site use the camera or capture the screen over HTTPS or on `localhost`. Otherwise, these options aren’t offered.

If your site sends a [`Permissions-Policy`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Permissions-Policy) header, make sure it allows `camera` and `display-capture` on the page that serves the CMS:

```http
Permissions-Policy: camera=(self), display-capture=(self)
```

For example, `camera=()` blocks the camera even if the user allows the CMS to use it.

#### CSP

If your site uses a Content Security Policy (CSP), you may need to update it to allow requests to the AI providers. See the [CSP documentation](https://sveltiacms.app/docs/security#setting-up-content-security-policy) for more details.

### Configuration

No configuration is required. Use the `image_creation` option in `media_libraries` to change what’s offered.

#### Choosing the Methods

List the methods to offer in the `methods` option: `ai`, `camera`, `screenshot` and `qr_code`. They’re always shown in this order. For example, this leaves out AI:

```yaml YAML
media_libraries:
  image_creation:
    methods:
      - camera
      - screenshot
      - qr_code
```

```toml TOML
[media_libraries.image_creation]
methods = ["camera", "screenshot", "qr_code"]
```

```json JSON
{
  "media_libraries": {
    "image_creation": {
      "methods": ["camera", "screenshot", "qr_code"]
    }
  }
}
```

```js JavaScript
{
  media_libraries: {
    image_creation: {
      methods: ["camera", "screenshot", "qr_code"],
    },
  },
}
```

#### Turning It Off

Set `image_creation` to `false` to remove the **New Image** section from the Select Image dialog and the **New** button from the Asset Library:

```yaml YAML
media_libraries:
  image_creation: false
```

```toml TOML
[media_libraries]
image_creation = false
```

```json JSON
{
  "media_libraries": {
    "image_creation": false
  }
}
```

```js JavaScript
{
  media_libraries: {
    image_creation: false,
  },
}
```

#### Setting It for a Field

An [Image](https://sveltiacms.app/docs/fields/image) field can have its own `image_creation` option under `media_libraries`. It takes precedence over the top-level one, so a field can offer fewer methods, or offer some even if they’re turned off for the rest of the site. The Asset Library always follows the top-level option.

For example, this field only offers QR codes:

```yaml YAML
- name: qr_code
  label: QR Code
  widget: image
  media_libraries:
    image_creation:
      methods:
        - qr_code
```

```toml TOML
[[fields]]
name = "qr_code"
label = "QR Code"
widget = "image"
[fields.media_libraries.image_creation]
methods = ["qr_code"]
```

```json JSON
{
  "name": "qr_code",
  "label": "QR Code",
  "widget": "image",
  "media_libraries": {
    "image_creation": {
      "methods": ["qr_code"]
    }
  }
}
```

```js JavaScript
{
  name: "qr_code",
  label: "QR Code",
  widget: "image",
  media_libraries: {
    image_creation: {
      methods: ["qr_code"],
    },
  },
}
```

### File Processing

An image created in the CMS is handled like an uploaded file, so the [additional features](https://sveltiacms.app/docs/media#additional-features) apply to it, including image optimization and filename templates.

If an image exceeds the [file size limit](https://sveltiacms.app/docs/media#file-size-limits), it stays on the panel, so you can crop or resize it, or create another one. If [image optimization](https://sveltiacms.app/docs/media#image-optimization) applies to the image, its size is checked after it’s optimized instead, as for an uploaded file.

The [`accept` option](https://sveltiacms.app/docs/fields/file#accept) of a field applies as well. For example, a QR code in SVG format is rejected by a field that only accepts PNG images, so choose PNG instead. The AI panel only offers the formats the field accepts.

Source: https://sveltiacms.app/docs/ui/image-creation
