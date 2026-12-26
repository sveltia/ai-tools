# External Media Storage Providers

The overview of cloud media storage and its options, plus Cloudinary, ImageKit, Uploadcare, Azure Blob Storage and stock photo integrations. For Amazon S3 and S3-compatible object storage, see `media-s3.md`.

Generated from the Sveltia CMS documentation. Do not edit by hand.

## Cloud Media Storage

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

Source: https://sveltiacms.app/docs/media/cloud

---

## Cloudinary Integration

[Cloudinary](https://cloudinary.com/) is a leading cloud-based media management service that offers comprehensive solutions for image and video upload, storage, manipulation and delivery. The Cloudinary integration enables users to efficiently manage media assets within Sveltia CMS by leveraging Cloudinary’s powerful features.

### Requirements

- A Cloudinary account. You can sign up for a free account at [cloudinary.com](https://cloudinary.com/).
- Your Cloudinary cloud name and API key. These can be found in your Cloudinary dashboard under the “Account Details” section.

#### CSP

If your site uses a Content Security Policy (CSP), you may need to update it to allow requests to Cloudinary. See the [CSP documentation](https://sveltiacms.app/docs/security/csp) for more details.

### Configuration

#### Top-Level Configuration

To configure the Cloudinary media storage in Sveltia CMS, add the following configuration to the top level of your CMS configuration file:

```yaml YAML
media_libraries:
  cloudinary:
    config:
      cloud_name: YOUR_CLOUD_NAME
      api_key: YOUR_API_KEY
```

```toml TOML
[media_libraries.cloudinary]
[media_libraries.cloudinary.config]
cloud_name = "YOUR_CLOUD_NAME"
api_key = "YOUR_API_KEY"
```

```json JSON
{
  "media_libraries": {
    "cloudinary": {
      "config": {
        "cloud_name": "YOUR_CLOUD_NAME",
        "api_key": "YOUR_API_KEY"
      }
    }
  }
}
```

```js JavaScript
{
  media_libraries: {
    cloudinary: {
      config: {
        cloud_name: "YOUR_CLOUD_NAME",
        api_key: "YOUR_API_KEY",
      },
    },
  },
}
```

**Legacy `media_library` Option**

Sveltia CMS supports the legacy `media_library` option for backward compatibility with Netlify/Decap CMS. For new configurations, use the `media_libraries` option instead. With the legacy option, only a single media storage provider can be configured. Here is an example of configuring Cloudinary using the legacy option:

```yaml
media_library:
  name: cloudinary
  config:
    cloud_name: YOUR_CLOUD_NAME
    api_key: YOUR_API_KEY
```

The `config` object includes the Cloudinary [Media Library widget options](https://cloudinary.com/documentation/media_library_widget#2_set_the_configuration_options). Here are some important notes regarding the configuration options:

| Option | Default | Description |
| --- | --- | --- |
| `cloud_name` | Required | Your Cloudinary cloud name. |
| `api_key` | Required | Your Cloudinary API key. |
| `default_transformations` | — | Transformations to apply to all uploaded images. Only the first transformation in the array will be applied to uploaded media in Sveltia CMS. See the [Image transformations](#image-transformations) section below for more details on defining transformations. |
| `max_files` | `20` | The maximum number of assets that can be selected at once. The field’s [`max`](https://sveltiacms.app/docs/fields/file#max) option takes precedence if set. |
| `multiple` | — | Whether to allow selecting multiple assets. The field’s [`multiple`](https://sveltiacms.app/docs/fields/file#multiple) option takes precedence. |
| `folder` | — | The folder to open in the widget, with its `path` and, optionally, a `resource_type` to show only one type of asset. Without a `resource_type`, the widget shows images only for an [Image](https://sveltiacms.app/docs/fields/image) field and every type of asset, including videos and raw files, for a [File](https://sveltiacms.app/docs/fields/file) field. |

A [field-level configuration](#field-level-configuration) inherits `cloud_name` and `api_key` from the top-level configuration, so they don’t need to be repeated there. Some options are not applicable in Sveltia CMS and will be ignored if provided, such as `button_caption`.

**Warning**

Do not write your Cloudinary API secret in the configuration file, as it should be kept confidential and not exposed in client-side code. The API key can be used safely for public operations, and Sveltia CMS does not require the API secret for its functionality.

There are two Sveltia CMS-specific configuration options that can be added alongside the `config` object. Both are optional:

| Option | Default | Description |
| --- | --- | --- |
| `output_filename_only` | `false` | When `true`, only the asset’s public ID, which includes its folder, will be stored in the CMS with the file extension, e.g. `blog/photo.jpg`, instead of the full URL. Netlify/Decap CMS leaves out the folder. |
| `use_transformations` | `true` | Whether to use derived transformation URLs for uploaded media. No effect if `output_filename_only` is `true`. |

**Breaking change from Netlify/Decap CMS**

The `use_secure_url` option has been removed in Sveltia CMS. All URLs generated by the Cloudinary media storage will use HTTPS by default to ensure secure delivery of media assets.

The complete configuration with these additional options looks like this:

```yaml YAML
media_libraries:
  cloudinary:
    config:
      cloud_name: YOUR_CLOUD_NAME
      api_key: YOUR_API_KEY
    output_filename_only: false
    use_transformations: true
```

```toml TOML
[media_libraries.cloudinary]
output_filename_only = false
use_transformations = true

[media_libraries.cloudinary.config]
cloud_name = "YOUR_CLOUD_NAME"
api_key = "YOUR_API_KEY"
```

```json JSON
{
  "media_libraries": {
    "cloudinary": {
      "config": {
        "cloud_name": "YOUR_CLOUD_NAME",
        "api_key": "YOUR_API_KEY"
      },
      "output_filename_only": false,
      "use_transformations": true
    }
  }
}
```

```js JavaScript
{
  media_libraries: {
    cloudinary: {
      config: {
        cloud_name: "YOUR_CLOUD_NAME",
        api_key: "YOUR_API_KEY",
      },
      output_filename_only: false,
      use_transformations: true,
    },
  },
}
```

#### Field-Level Configuration

The `media_libraries` configuration can also be specified at the field level for File and Image fields. This allows you to override the top-level configuration for specific fields. The field-level options are merged over the top-level ones, and so is the `config` object, key by key. A field therefore only needs to set the options it changes:

- `cloud_name` and `api_key` don’t need to be repeated.
- An option such as `use_transformations` is inherited unless the field sets it.
- An array such as `default_transformations` is replaced, not combined.

Setting `cloudinary` to `false` makes Cloudinary unavailable for the field.

Here is an example of configuring a File field to use the Cloudinary media storage with custom default transformations and storing only the filename:

```yaml YAML
fields:
  - name: cover_image
    label: Cover Image
    widget: image
    media_libraries:
      cloudinary:
        config:
          default_transformations:
            - - quality: auto
                fetch_format: auto
        output_filename_only: true
```

```toml TOML
[[fields]]
name = "cover_image"
label = "Cover Image"
widget = "image"
[fields.media_libraries.cloudinary]
output_filename_only = true
[fields.media_libraries.cloudinary.config]
default_transformations = [[{quality = "auto", fetch_format = "auto"}]]
```

```json JSON
{
  "fields": [
    {
      "name": "cover_image",
      "label": "Cover Image",
      "widget": "image",
      "media_libraries": {
        "cloudinary": {
          "config": {
            "default_transformations": [
              [
                {
                  "quality": "auto",
                  "fetch_format": "auto"
                }
              ]
            ]
          },
          "output_filename_only": true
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
      name: "cover_image",
      label: "Cover Image",
      widget: "image",
      media_libraries: {
        cloudinary: {
          config: {
            default_transformations: [
              [
                {
                  quality: "auto",
                  fetch_format: "auto",
                },
              ],
            ],
          },
          output_filename_only: true,
        },
      },
    },
  ],
}
```

**Legacy `media_library` Option**

As with the top-level configuration, Sveltia CMS supports the legacy `media_library` option at the field level for backward compatibility. The field-level option applies to the provider set with its `name`. Without a `name`, it applies to the provider named in the top-level `media_library` option, or to the internal media storage if there is none. Its options are merged over the top-level ones in the same way. Here is an example of configuring a File field to use the Cloudinary media storage with the legacy option:

```yaml
media_library:
  name: cloudinary
  config:
    default_transformations:
      - - quality: auto
          fetch_format: auto
  output_filename_only: true
```

### Image Transformations

You can define default image transformations that will be applied to all uploaded images by specifying the `default_transformations` option in the Cloudinary media storage configuration. This option accepts an array of transformation objects, where each object defines a set of transformation parameters. Only the first transformation in the array will be applied to uploaded media in Sveltia CMS.

For example, to resize all uploaded images to a width of 800 pixels and a height of 600 pixels with cropping and automatic gravity, you can configure the `default_transformations` option as follows:

```yaml YAML
media_libraries:
  cloudinary:
    config:
      default_transformations:
        - - width: 800
            height: 600
            crop: fill
            gravity: auto
```

```toml TOML
[media_libraries.cloudinary]
[media_libraries.cloudinary.config]
default_transformations = [[{width = 800, height = 600, crop = "fill", gravity = "auto"}]]
```

```json JSON
{
  "media_libraries": {
    "cloudinary": {
      "config": {
        "default_transformations": [
          [
            {
              "width": 800,
              "height": 600,
              "crop": "fill",
              "gravity": "auto"
            }
          ]
        ]
      }
    }
  }
}
```

```js JavaScript
{
  media_libraries: {
    cloudinary: {
      config: {
        default_transformations: [
          [
            {
              width: 800,
              height: 600,
              crop: "fill",
              gravity: "auto",
            },
          ],
        ],
      },
    },
  },
}
```

See the [Transformation URL API reference](https://cloudinary.com/documentation/transformation_reference) for a complete list of available transformation parameters and their options.

### Accessing the Storage

There are two ways to use Cloudinary in Sveltia CMS:

#### File and Image Fields

When editing content entries, users can use [File](https://sveltiacms.app/docs/fields/file) and [Image](https://sveltiacms.app/docs/fields/image) fields to upload and select media on Cloudinary directly within the entry editor. Uploaded files are stored in the Cloudinary account, and the CMS can take advantage of Cloudinary’s transformation capabilities directly. You can also select existing media from your Cloudinary storage.

Users are required to authenticate with Cloudinary using their username and password when accessing the media storage provider. The authentication process is handled automatically by Sveltia CMS using the provided API key.

#### Asset Library

Cloudinary also appears under **External Locations** in the [Asset Library](https://sveltiacms.app/docs/ui/asset-library). Because the Cloudinary API can’t be called directly from the browser, the CMS opens the Cloudinary Media Library widget instead, where users can browse and manage the files using Cloudinary’s own interface.

### Using Transformations in Page Templates

When the `output_filename_only` option is set to `true`, only the public ID with the file extension, e.g. `blog/photo.jpg`, is stored in your entry data files. To generate the full URL with transformations in your site’s page templates, you can use the [JavaScript SDK](https://cloudinary.com/documentation/javascript_integration) or hardcode [transformed URLs](https://cloudinary.com/documentation/image_transformations) based on your Cloudinary account details. Check the Cloudinary documentation for more information on how to construct URLs with transformations.

Source: https://sveltiacms.app/docs/media/cloudinary

---

## ImageKit Integration

[ImageKit](https://imagekit.io/) is a cloud-based media service for storing, optimizing and delivering images and videos through its own CDN. The ImageKit integration lets users pick files from their ImageKit media library, or upload new ones there, right from Sveltia CMS.

The ImageKit API can’t be called from the browser, so Sveltia CMS embeds ImageKit’s own [Media Library widget](https://github.com/imagekit-developer/embeddable-media-library) instead, as it does for [Cloudinary](https://sveltiacms.app/docs/media/cloudinary). Users browse, search and upload files in ImageKit’s interface, and the URLs of the files they insert are stored in the entry.

### Requirements

- An ImageKit account. You can sign up for a free account at [imagekit.io](https://imagekit.io/).
- Your ImageKit URL endpoint, e.g. `https://ik.imagekit.io/your_imagekit_id`. You can find it on the URL Endpoints page of the ImageKit dashboard.
- Access to that ImageKit account for each person who picks files in the CMS. Users sign in to ImageKit inside the widget, so no API key goes in the configuration.

#### Browser Support

The widget is loaded from ImageKit’s domain, and it keeps the user signed in with a cookie there. Browsers that block third-party cookies may not let users sign in within the widget. ImageKit notes that Chrome’s Incognito mode needs third-party cookies to be allowed.

#### CSP

If your site uses a Content Security Policy (CSP), you may need to update it to allow the widget and the images on ImageKit. See the [CSP documentation](https://sveltiacms.app/docs/security/csp) for more details.

### Configuration

#### Top-Level Configuration

To configure the ImageKit media storage in Sveltia CMS, add the following configuration to the top level of your CMS configuration file:

```yaml YAML
media_libraries:
  imagekit:
    url_endpoint: https://ik.imagekit.io/your_imagekit_id
```

```toml TOML
[media_libraries.imagekit]
url_endpoint = "https://ik.imagekit.io/your_imagekit_id"
```

```json JSON
{
  "media_libraries": {
    "imagekit": {
      "url_endpoint": "https://ik.imagekit.io/your_imagekit_id"
    }
  }
}
```

```js JavaScript
{
  media_libraries: {
    imagekit: {
      url_endpoint: "https://ik.imagekit.io/your_imagekit_id",
    },
  },
}
```

**Legacy `media_library` Option**

Sveltia CMS also supports the legacy `media_library` option, which can configure only a single media storage provider. For new configurations, use the `media_libraries` option instead. Here is an example of configuring ImageKit using the legacy option:

```yaml
media_library:
  name: imagekit
  url_endpoint: https://ik.imagekit.io/your_imagekit_id
```

The configuration has two options:

| Option | Default | Description |
| --- | --- | --- |
| `url_endpoint` | Required | Your ImageKit URL endpoint. It must be an HTTPS URL without a query string. ImageKit isn’t offered in the CMS without a valid one. Sveltia CMS also uses it to tell the files on ImageKit apart from files linked from elsewhere. |
| `config` | — | Settings passed to the Media Library widget as its `mlSettings`. See the next section. |

#### Widget Settings

The `config` object takes the [Media Library widget settings](https://github.com/imagekit-developer/embeddable-media-library#usage), which use ImageKit’s own camelCase names:

| Option | Default | Description |
| --- | --- | --- |
| `initialView` | The root folder of the media library | What the widget shows first. Give only one of the keys listed below. |
| `multiple` | — | Whether to allow selecting multiple files. The field’s [`multiple`](https://sveltiacms.app/docs/fields/file#multiple) option takes precedence. |
| `maxFiles` | `20` | The maximum number of files that can be selected at once. The field’s [`max`](https://sveltiacms.app/docs/fields/file#max) option takes precedence if set. |
| `toolbar` | — | Which toolbar buttons to show, e.g. `{ showLogoutButton: false }`. |
| `loginViaSSO` | — | Whether to start signing in with single sign-on (SSO) right away. |
| `widgetImagekitId` | — | The ImageKit ID of the account to open, for users who belong to more than one. When it’s set, users can’t switch to another account in the widget. |

The `initialView` option takes one of these keys:

- `folderPath`: a folder, e.g. `/blog`
- `searchQuery`: a search
- `fileId`: a single file
- `collection`: a media collection, e.g. `{ id: YOUR_COLLECTION_ID }`
- `fileType`: a type of file, one of `images`, `videos`, `cssJs` or `others`

The widget offers no way to upload files in a `searchQuery` or `fileType` view, which is a search, so use `folderPath` instead if users need to upload.

Here is an example that opens the `/blog` folder and signs in with SSO:

```yaml YAML
media_libraries:
  imagekit:
    url_endpoint: https://ik.imagekit.io/your_imagekit_id
    config:
      initialView:
        folderPath: /blog
      loginViaSSO: true
```

```toml TOML
[media_libraries.imagekit]
url_endpoint = "https://ik.imagekit.io/your_imagekit_id"

[media_libraries.imagekit.config]
loginViaSSO = true
[media_libraries.imagekit.config.initialView]
folderPath = "/blog"
```

```json JSON
{
  "media_libraries": {
    "imagekit": {
      "url_endpoint": "https://ik.imagekit.io/your_imagekit_id",
      "config": {
        "initialView": {
          "folderPath": "/blog"
        },
        "loginViaSSO": true
      }
    }
  }
}
```

```js JavaScript
{
  media_libraries: {
    imagekit: {
      url_endpoint: "https://ik.imagekit.io/your_imagekit_id",
      config: {
        initialView: {
          folderPath: "/blog",
        },
        loginViaSSO: true,
      },
    },
  },
}
```

#### Field-Level Configuration

The `media_libraries` configuration can also be specified at the field level for File and Image fields. The field-level options are merged over the top-level ones, and so is the `config` object, key by key. A field therefore only needs to set the options it changes:

- `url_endpoint` doesn’t need to be repeated.
- An object inside `config`, such as `initialView`, is replaced, not combined.

Setting `imagekit` to `false` makes ImageKit unavailable for the field.

Here is an example of an Image field that opens the widget on the `/products` folder:

```yaml YAML
fields:
  - name: product_photo
    label: Product Photo
    widget: image
    media_libraries:
      imagekit:
        config:
          initialView:
            folderPath: /products
```

```toml TOML
[[fields]]
name = "product_photo"
label = "Product Photo"
widget = "image"
[fields.media_libraries.imagekit.config.initialView]
folderPath = "/products"
```

```json JSON
{
  "fields": [
    {
      "name": "product_photo",
      "label": "Product Photo",
      "widget": "image",
      "media_libraries": {
        "imagekit": {
          "config": {
            "initialView": {
              "folderPath": "/products"
            }
          }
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
      name: "product_photo",
      label: "Product Photo",
      widget: "image",
      media_libraries: {
        imagekit: {
          config: {
            initialView: {
              folderPath: "/products",
            },
          },
        },
      },
    },
  ],
}
```

### Accessing the Storage

There are two ways to use ImageKit in Sveltia CMS:

#### File and Image Fields

When editing content entries, users can select **ImageKit** in the Select File or Select Image dialog of a [File](https://sveltiacms.app/docs/fields/file) or [Image](https://sveltiacms.app/docs/fields/image) field, then click **Open ImageKit** to open the Media Library widget. After signing in, they can pick existing files or upload new ones there. Clicking **Insert** in the widget stores the full URL of each picked file in the field, e.g. `https://ik.imagekit.io/your_imagekit_id/blog/photo.jpg`.

The widget stays loaded after it’s closed, so it opens quickly the next time. It loads again when it’s opened from a field with different settings, such as another folder or a limit on the number of files.

#### Asset Library

ImageKit also appears under **External Locations** in the [Asset Library](https://sveltiacms.app/docs/ui/asset-library). Clicking **Open ImageKit** there opens the Media Library widget, where users can browse and manage the files using ImageKit’s own interface.

### Using Transformations in Page Templates

The URLs are stored without [transformations](https://imagekit.io/docs/transformations), so your site can choose the size and format of each image when it renders a page. Add a `tr` query parameter to the stored URL, e.g. `https://ik.imagekit.io/your_imagekit_id/blog/photo.jpg?tr=w-800,f-auto`, or use one of [ImageKit’s SDKs](https://imagekit.io/docs/integration/javascript).

Source: https://sveltiacms.app/docs/media/imagekit

---

## Uploadcare Integration

[Uploadcare](https://uploadcare.com/) is a powerful media management service that provides robust file uploading, storage and delivery capabilities. The Uploadcare integration allows users to seamlessly upload and manage media files within Sveltia CMS using Uploadcare’s infrastructure.

**Breaking change from Netlify/Decap CMS**

Sveltia CMS uses the Uploadcare API to integrate the service instead of the deprecated [jQuery File Uploader](https://uploadcare.com/docs/uploads/file-uploader/). This change resolves several issues present in Netlify/Decap CMS, including the ability to select existing files from Uploadcare storage and support for signed uploads.

However, some features available in the previous integration, such as external sources, are not currently supported in Sveltia CMS. We’ll consider adding these features in future releases.

Also, in the `config` object, only the `publicKey`, `multiple` and `cdnBase` options are supported at this time. Please refer to the [Configuration](#configuration) section for more details.

### Requirements

- An Uploadcare account. You can sign up for a free account at [uploadcare.com](https://uploadcare.com/).
- Your Uploadcare public and secret API keys. These can be found in your Uploadcare dashboard under the API Keys section. The public key is required for configuration, while the secret key will be manually entered by users in the CMS UI when they use the storage for the first time.

#### CSP

If your site uses a Content Security Policy (CSP), you may need to update it to allow requests to Uploadcare. See the [CSP documentation](https://sveltiacms.app/docs/security/csp) for more details.

### Configuration

#### Top-Level Configuration

To configure the Uploadcare media storage in Sveltia CMS, add the following configuration to the top level of your CMS configuration file:

```yaml YAML
media_libraries:
  uploadcare:
    config:
      publicKey: YOUR_PUBLIC_KEY
```

```toml TOML
[media_libraries.uploadcare]
[media_libraries.uploadcare.config]
publicKey = "YOUR_PUBLIC_KEY"
```

```json JSON
{
  "media_libraries": {
    "uploadcare": {
      "config": {
        "publicKey": "YOUR_PUBLIC_KEY"
      }
    }
  }
}
```

```js JavaScript
{
  media_libraries: {
    uploadcare: {
      config: {
        publicKey: "YOUR_PUBLIC_KEY",
      },
    },
  },
}
```

**Legacy `media_library` Option**

Sveltia CMS supports the legacy `media_library` option for backward compatibility with Netlify/Decap CMS. For new configurations, use the `media_libraries` option instead. With the legacy option, only a single media storage provider can be configured. Here is an example of configuring Uploadcare using the legacy option:

```yaml
media_library:
  name: uploadcare
  config:
    publicKey: YOUR_PUBLIC_KEY
```

The `config` object includes the Uploadcare [jQuery File Uploader options](https://uploadcare.com/docs/uploads/file-uploader-options/). However, only `publicKey`, `multiple` and `cdnBase` are supported in Sveltia CMS at this time, as we don’t actually use the pre-built uploader.

- `publicKey` (string, required): Your Uploadcare public API key. A [field-level configuration](#field-level-configuration) inherits it from the top-level configuration, so it doesn’t need to be repeated there.
- `multiple` (boolean, optional): If set to `true`, allows selecting multiple files at once. Default is `false`. This option is available for backward compatibility. Use the `multiple` option in the File or Image field configuration instead, which takes precedence over this option.
- `cdnBase` (string, optional): The CDN origin used in output URLs, such as a custom CDN domain. Default: the origin of the file URL returned by Uploadcare, typically `https://ucarecdn.com`.

**Warning**

Do not write your Uploadcare secret key in the configuration file, as it should be kept confidential and not exposed in client-side code. Users will be prompted to enter the secret key when they use the storage for the first time. It’s then stored securely in the browser’s local storage.

**Sharing the credentials with your team**

With [Sveltia CMS Additions](https://sveltiacms.app/docs/additions), an admin can enter the secret once in the [Credentials](https://sveltiacms.app/docs/additions/administration#credentials) section of the Administration page instead. Everyone who signs in then uses it without being prompted, unless they enter their own.

There are two Sveltia CMS-specific configuration options you can include under the `settings` object:

- `autoFilename` (boolean): If set to `true`, a filename will be added at the end of the file URL when selecting files, e.g. `https://ucarecdn.com/UUID/filename.jpg`. Default is `false`.
- `defaultOperations` (string): A string of default image transformation operations to be applied to images when they are selected. It must start with a slash, and it’s not added to the URLs of non-image files. For example, `/resize/800x600/` will resize images to fit within 800x600 pixels by default. See the [Uploadcare documentation](https://uploadcare.com/docs/transformations/image/) for available operations.

**Tip**

Unlike most other config options, the setting keys are camelCased. (Not `auto_filename` but `autoFilename`.)

The complete configuration with these additional options looks like this:

```yaml YAML
media_libraries:
  uploadcare:
    config:
      publicKey: YOUR_PUBLIC_KEY
    settings:
      autoFilename: true
      defaultOperations: '/resize/800x600/'
```

```toml TOML
[media_libraries.uploadcare]
[media_libraries.uploadcare.config]
publicKey = "YOUR_PUBLIC_KEY"

[media_libraries.uploadcare.settings]
autoFilename = true
defaultOperations = "/resize/800x600/"
```

```json JSON
{
  "media_libraries": {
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
  media_libraries: {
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

#### Field-Level Configuration

The `media_libraries` configuration can also be specified at the field level for File and Image fields. This allows you to override the top-level configuration for specific fields. The field-level options are merged over the top-level ones, and so are the `config` and `settings` objects, key by key. A field therefore only needs to set the options it changes. For example, `publicKey` doesn’t need to be repeated, and a setting such as `autoFilename` is inherited unless the field sets it.

Setting `uploadcare` to `false` makes Uploadcare unavailable for the field.

Here is an example of configuring a File field to use the Uploadcare media storage with custom default operations:

```yaml YAML
- name: my_image
  label: My Image
  widget: image
  media_libraries:
    uploadcare:
      settings:
        defaultOperations: '/crop/200x200/'
```

```toml TOML
[[fields]]
name = "my_image"
label = "My Image"
widget = "image"
[fields.media_libraries.uploadcare.settings]
defaultOperations = "/crop/200x200/"
```

```json JSON
{
  "name": "my_image",
  "label": "My Image",
  "widget": "image",
  "media_libraries": {
    "uploadcare": {
      "settings": {
        "defaultOperations": "/crop/200x200/"
      }
    }
  }
}
```

```js JavaScript
{
  name: "my_image",
  label: "My Image",
  widget: "image",
  media_libraries: {
    uploadcare: {
      settings: {
        defaultOperations: "/crop/200x200/",
      },
    },
  },
}
```

**Legacy `media_library` Option**

As with the top-level configuration, Sveltia CMS supports the legacy `media_library` option at the field level for backward compatibility. The field-level option applies to the provider set with its `name`. Without a `name`, it applies to the provider named in the top-level `media_library` option, or to the internal media storage if there is none. Its options are merged over the top-level ones in the same way. Here is an example of configuring a File field to use the Uploadcare media storage with the legacy option:

```yaml
media_library:
  name: uploadcare
  settings:
    defaultOperations: '/crop/200x200/'
```

### Signed Uploads

To enhance security, Uploadcare supports [signed uploads](https://uploadcare.com/docs/security/secure-uploads/), which require a secret key to generate upload signatures. Sveltia CMS prompts users to enter the secret key when they use the Uploadcare storage for the first time. The key is securely stored in the browser’s local storage, and all later uploads are automatically signed with it. No configuration is needed in the CMS config file.

### Accessing the Storage

There are two ways to use Uploadcare in Sveltia CMS:

#### File and Image Fields

When editing content entries, users can use [File](https://sveltiacms.app/docs/fields/file) and [Image](https://sveltiacms.app/docs/fields/image) fields to upload and select media on Uploadcare directly within the entry editor. Uploaded files are stored in the Uploadcare account, and the CMS can take advantage of Uploadcare’s transformation capabilities directly. You can also select existing media from your Uploadcare storage.

#### Asset Library

Uploadcare also appears under **External Locations** in the [Asset Library](https://sveltiacms.app/docs/ui/asset-library). There, users can browse, search, sort and filter the files, and upload, download or delete them without leaving the CMS. Files can’t be renamed or replaced, because the Uploadcare REST API doesn’t support renaming, and a re-uploaded file gets a new UUID and therefore a new URL.

Source: https://sveltiacms.app/docs/media/uploadcare

---

## Azure Blob Storage Integration

[Azure Blob Storage](https://azure.microsoft.com/products/storage/blobs/) is Microsoft’s object storage service for unstructured data. Unlike most of the other object storage services Sveltia CMS supports, Blob Storage does not offer an S3-compatible API, so the CMS talks to the [Blob Service REST API](https://learn.microsoft.com/en-us/rest/api/storageservices/blob-service-rest-api) directly. Requests are authorized with a [shared access signature (SAS)](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview) token, and files are uploaded straight from the browser to Azure — no backend proxy is required.

### Requirements

- An Azure storage account with a blob container created.
- A SAS token with the Read, Write, Create, List and Delete permissions on that container (see [Credentials](#credentials) below).
- A CORS rule on the storage account’s Blob service (see [CORS](#cors) below).
- A `public_url` configured, unless the container allows anonymous read access (see [Public Read Access](#public-read-access) below).

#### CSP

If your site uses a Content Security Policy (CSP), you need to allow the Blob service endpoint and your public URL. See [Content Security Policy](#content-security-policy) below for details.

### Setup

#### Credentials

Azure storage account keys can’t be scoped to a single container — they grant full control over the entire storage account — so Sveltia CMS uses a SAS token instead. A SAS is limited to the permissions and expiry you choose, and it’s the only credential the CMS needs.

Create a **service SAS** for the container via **Azure Portal > Storage account > Data storage > Containers > [container] > Shared access tokens**:

- **Signing method**: Account key (or User delegation key; see the note below)
- **Permissions**: Read, Create, Write, List, Delete. The Delete permission is only needed to delete and rename blobs from the [Asset Library](https://sveltiacms.app/docs/ui/asset-library); leave it out if you don’t want editors to remove files
- **Expiry**: as far out as your security policy allows (see [Token Expiry](#token-expiry) below)
- **Allowed protocols**: HTTPS only

Click **Generate SAS token and URL** and copy the **Blob SAS token** — the query string that starts with `sv=`, not the full URL below it.

An **account SAS**, created under **Storage account > Security + networking > Shared access signature**, works as well. It needs **Allowed services**: Blob, **Allowed resource types**: Container and Object, and the same permissions as above.

The token is entered by users in the CMS UI when they access the media library for the first time — it is never stored in config. See [Accessing the Storage](#accessing-the-storage) below.

**Accounts that disallow Shared Key**

If your storage account has **Allow storage account key access** disabled, neither a service SAS nor an account SAS signed with the account key will be accepted. Generate a [user delegation SAS](https://learn.microsoft.com/en-us/rest/api/storageservices/create-user-delegation-sas), which is signed with Microsoft Entra ID credentials instead:

```sh
az storage container generate-sas \
  --account-name mystorageaccount \
  --name my-container \
  --permissions rcwld \
  --expiry 2026-12-31T00:00Z \
  --auth-mode login --as-user \
  --https-only --output tsv
```

A user delegation SAS is valid for a maximum of seven days.

#### Token Expiry

Every SAS token has an expiry date. Once it passes, the media library stops loading with an authorization error, and users need to generate a new token and enter it again in the CMS. Choose an expiry that balances your security policy against how often your editors want to repeat that step.

#### Public Read Access

Blob containers are private by default, and new storage accounts have anonymous access disabled at the account level. This matters because the URL Sveltia CMS writes into your entries can’t contain the SAS token — the token expires, and the URL would break with it.

Two options are available:

**Option A — Anonymous read access on the container:**

1. In **Storage account > Settings > Configuration**, set **Allow blob anonymous access** to **Enabled**.
2. In **Containers > [container] > Change access level**, choose **Blob (anonymous read access for blobs only)**.

Asset URLs are then the blob endpoint URLs, and `public_url` is optional.

**Option B — CDN or custom domain (recommended for production):**

Put [Azure CDN](https://learn.microsoft.com/en-us/azure/cdn/) or [Azure Front Door](https://learn.microsoft.com/en-us/azure/frontdoor/) in front of the container, then set that hostname as `public_url` in your config:

```yaml
public_url: 'https://media.example.com'
```

Asset URLs are constructed as `{public_url}/{blob name}`, using the full blob name, including any `prefix`.

**Previews vs. stored URLs**

When `public_url` is omitted, previews within the CMS still work against a private container, because the SAS token is appended to the preview URL. The URL saved into your entries is the plain blob URL without the token, so it only resolves for your site’s visitors if the container allows anonymous read access.

#### CORS

Configure cross-origin resource sharing under **Storage account > Settings > Resource sharing (CORS) > Blob service**. CORS is required because Sveltia CMS reads and writes blobs directly from the browser, and the `x-ms-blob-type` header it sends on uploads triggers a preflight request.

| Setting | Value |
| --- | --- |
| Allowed origins | `https://your-cms-domain.com` |
| Allowed methods | `GET`, `HEAD`, `OPTIONS`, `PUT`, `DELETE` |
| Allowed headers | `*` (or `x-ms-blob-type,x-ms-copy-source,content-type`) |
| Exposed headers | `*` |
| Max age | `3600` |

The equivalent Azure CLI command:

```sh
az storage cors add \
  --services b \
  --methods GET HEAD OPTIONS PUT DELETE \
  --origins https://your-cms-domain.com \
  --allowed-headers '*' \
  --exposed-headers '*' \
  --max-age 3600 \
  --account-name mystorageaccount
```

CORS rules are set per storage account, not per container, and they apply to the Blob service as a whole.

The `DELETE` method and the `x-ms-copy-source` header are needed to delete and rename blobs from the [Asset Library](https://sveltiacms.app/docs/ui/asset-library). If you configured CORS before these operations became available, add them to your existing rule. Otherwise, the browser will block those requests during the preflight check.

### Configuration

Here’s an example configuration for Azure Blob Storage:

```yaml YAML
media_libraries:
  azure_blob_storage:
    account_name: mystorageaccount
    container: my-container
    public_url: https://media.example.com # Optional
    prefix: cms-uploads/ # Optional
```

```toml TOML
[media_libraries.azure_blob_storage]
account_name = "mystorageaccount"
container = "my-container"
public_url = "https://media.example.com" # Optional
prefix = "cms-uploads/" # Optional
```

```json JSON
{
  "media_libraries": {
    "azure_blob_storage": {
      "account_name": "mystorageaccount",
      "container": "my-container",
      "public_url": "https://media.example.com",
      "prefix": "cms-uploads/"
    }
  }
}
```

```js JavaScript
{
  media_libraries: {
    azure_blob_storage: {
      account_name: 'mystorageaccount',
      container: 'my-container',
      public_url: 'https://media.example.com', // Optional
      prefix: 'cms-uploads/', // Optional
    },
  },
}
```

**Warning**

Do not write your SAS token in the configuration file, as it should be kept confidential and not exposed in client-side code. Users will be prompted to enter the token when they use the storage for the first time. It’s then stored securely in the browser’s local storage.

**Sharing the credentials with your team**

With [Sveltia CMS Additions](https://sveltiacms.app/docs/additions), an admin can enter the secret once in the [Credentials](https://sveltiacms.app/docs/additions/administration#credentials) section of the Administration page instead. Everyone who signs in then uses it without being prompted, unless they enter their own.

#### Configuration Properties

| Property | Default | Description |
| --- | --- | --- |
| `account_name` | Required | The storage account name. Used to construct the Blob service endpoint, `https://{account_name}.blob.core.windows.net`. Not required if `endpoint` is given. |
| `container` | Required | The blob container name. |
| `public_url` | — | Public URL for asset downloads. Required unless the container allows anonymous read access, because the URL stored in your entries can’t contain the SAS token. |
| `prefix` | — | Path prefix within the container, e.g. `uploads/`. A trailing slash is added if missing. In a File or Image field, it can contain [template tags](https://sveltiacms.app/docs/media/cloud#entry-based-folders). |
| `endpoint` | — | Custom Blob service endpoint, including the account path where applicable, e.g. the [Azurite emulator](https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azurite) URL `http://127.0.0.1:10000/devstoreaccount1`. Overrides `account_name`. It must use HTTPS unless it’s on the local computer (`localhost` or a subdomain of it, `127.0.0.1` or `[::1]`), so the SAS token is never sent unencrypted. |
| `label` | — | Name shown for this storage in the CMS. Top-level only. See [Custom Storage Name](https://sveltiacms.app/docs/media/cloud#custom-storage-name). |

### Content Security Policy

Allow the Blob service endpoint for your storage account:

```
connect-src https://mystorageaccount.blob.core.windows.net;
img-src     https://mystorageaccount.blob.core.windows.net;
```

If you serve assets through a CDN or custom domain via `public_url`, add that host to `connect-src` and use it for `img-src` instead:

```
connect-src https://mystorageaccount.blob.core.windows.net
            https://media.example.com;
img-src     https://media.example.com;
```

The asset host must be in `connect-src` because the Download and Copy buttons and the text preview in the [Asset Library](https://sveltiacms.app/docs/ui/asset-library) fetch the file from its public URL. For the same reason, a CDN or custom domain must also send CORS headers that allow the CMS origin. Otherwise, downloads fail.

Replace `mystorageaccount` with your actual storage account name.

See the [CSP documentation](https://sveltiacms.app/docs/security/csp) for more details.

### Accessing the Storage

There are two ways to use Azure Blob Storage in Sveltia CMS:

#### File and Image Fields

When editing content entries, users can use [File](https://sveltiacms.app/docs/fields/file) and [Image](https://sveltiacms.app/docs/fields/image) fields to upload and select media on Azure Blob Storage directly within the entry editor. After entering the SAS token in the CMS UI when prompted — or at any time under **Settings > Media > Cloud Storage Service API Keys** — users can upload new media directly to Azure or select existing media from the container.

When uploading media, files are stored in the container as block blobs, and the CMS can take advantage of Azure’s capabilities directly from the CMS. You can also select existing media from your Blob Storage.

#### Asset Library

Azure Blob Storage also appears under **External Locations** in the [Asset Library](https://sveltiacms.app/docs/ui/asset-library). There, users can browse, search, sort and filter the blobs in your container, and upload, rename, replace, download or delete them without leaving the CMS. Deleting requires a SAS token with the Delete permission. So does renaming, which copies the blob to the new name and then deletes the original.

The blobs are browsed [folder by folder](https://sveltiacms.app/docs/ui/asset-library/folders#folders-on-external-locations) by their virtual directories:

- Subfolders are listed ahead of the blobs.
- Uploads go to the folder being viewed.
- Folders can be created, renamed and deleted. An empty folder is kept with a zero-byte placeholder blob named after it with a trailing slash, and renaming a folder copies and deletes each blob in it.

Source: https://sveltiacms.app/docs/media/azure-blob-storage

---

## Stock Photos and Videos

Sveltia CMS includes built-in support for integrating free stock photo and video services directly into the media storage. This allows content creators to easily search for and insert high-quality images and videos into their content without leaving the CMS interface.

### Supported Services

Currently, Sveltia CMS supports the following free stock providers:

| Provider | Photos | [Videos](#stock-videos) |
| --- | --- | --- |
| [Lorem Picsum](https://picsum.photos/) | Yes | No |
| [Pexels](https://www.pexels.com/) | Yes | Yes |
| [Pixabay](https://pixabay.com/) | Yes | Yes |
| [Wikimedia Commons](https://commons.wikimedia.org/) | Yes | Yes |

**Adult Content**

Search results from Pexels can include nudity, in both photos and videos. Its API has no option to filter it out and doesn’t mark such content, so Sveltia CMS can’t hide it. If that’s a concern, leave `pexels` out of the [`providers`](#configuration) option, either for the whole site or for individual fields.

Pixabay’s safe search is always on.

**Unsplash**

Unsplash is no longer supported, because its [API guidelines](https://help.unsplash.com/en/articles/2511245-unsplash-api-guidelines) don’t allow apps to require users to register for a developer account. Sveltia CMS runs entirely in the browser, so each user or site needed an API key of its own. The alternative Unsplash suggests, a proxy server sharing a single key, doesn’t suit an app without a server.

If the `providers` array in your configuration still lists `unsplash`, it’s ignored and a warning is shown until you remove it. If it’s the only provider listed, no stock photos are available until you add another one.

Photos you’ve already inserted keep working, along with their credits. They’re loaded from Unsplash’s server, so if your site uses a [Content Security Policy](#csp), keep `https://images.unsplash.com` in it.

**Future Plans**

More providers, including paid stock photo services, may be added in future releases.

#### Note on Lorem Picsum

- You don’t need an API key to use Lorem Picsum, so it’s the easiest option to get started with stock photos in Sveltia CMS.
- Their pictures are mainly for placeholder use, so they may not be suitable for all types of content. However, they can be a great option for testing or when you need generic images without specific themes.
- Their pictures are [CC0 licensed](https://github.com/DMarby/picsum-photos/issues/81#issuecomment-1340068800), which means they are free to use without giving credit to the creator.
- You can access 300 random pictures quickly, but you cannot search for specific images using keywords. Due to the nature of the service, the images do not have tags or captions.
- Unfortunately, there is no alternative text for the images because they do not have tags or captions. This makes them inaccessible to some users.

#### Note on Wikimedia Commons

- You don’t need an API key to use Wikimedia Commons. Unlike Lorem Picsum, it can be searched by keyword.
- Each photo has its own license. Sveltia CMS only offers photos in the public domain or under the [CC0](https://creativecommons.org/publicdomain/zero/1.0/) or [CC BY](https://creativecommons.org/licenses/by/4.0/) license. Photos under other licenses, such as CC BY-SA, are left out because they come with more conditions.
- CC BY requires you to credit the author and link to the license. The [photo credit](#photo-credits) includes both.
- Anyone can upload files to Wikimedia Commons, so check the photo’s page to confirm its author and license. Other rights, such as trademarks or the rights of the people shown, may still apply.
- Featured pictures are shown until you search. Only photos wider than 1920 pixels are offered, and they’re downloaded at that width.

#### Non-hotlinking Providers

Pexels and Pixabay don’t allow hotlinking photos, and Wikimedia Commons discourages it, so their photos are always downloaded. All three need the [internal media storage](https://sveltiacms.app/docs/media/internal). They are disabled if the internal media storage is disabled because the configuration lacks the [`media_folder` option](https://sveltiacms.app/docs/media/internal#media-folder). They are also hidden for a field where the internal media storage is [disabled](https://sveltiacms.app/docs/media/internal/folders#disabling-internal-media-storage-for-a-field) with `media_libraries.default: false`.

The exception is a Video field with the [`video_output: url`](#video-output) option, which offers videos without the internal media storage.

### Requirements

Except for Lorem Picsum and Wikimedia Commons, which do not require an API key, you must obtain an API key for each service you wish to use. The same key works for photos and videos. Register for developer accounts at the following links to get your API keys:

- [Pexels API](https://www.pexels.com/api/)
- [Pixabay API](https://pixabay.com/service/about/api/)

**Info**

Pexels isn’t issuing new API keys at the moment.

#### CSP

If your site uses a Content Security Policy (CSP), you may need to update it to allow requests to the providers. See the [CSP documentation](https://sveltiacms.app/docs/security/csp) for more details.

### Configuration

No additional configuration is required to enable the stock providers, as they are included by default. However, developers can customize which providers are available or disable them entirely.

To enable or disable specific providers, you can modify the `providers` array in the `media_libraries` section of your `config.yml` file. For example, to enable only Pexels, you would configure it as follows:

```yaml YAML
media_libraries:
  stock_assets:
    providers:
      - pexels
```

```toml TOML
[media_libraries.stock_assets]
providers = ["pexels"]
```

```json JSON
{
  "media_libraries": {
    "stock_assets": {
      "providers": ["pexels"]
    }
  }
}
```

```js JavaScript
{
  media_libraries: {
    stock_assets: {
      providers: ["pexels"],
    },
  },
}
```

To disable all the providers, you can set the `providers` array to be empty in the `media_libraries` section of your `config.yml` file, as shown below:

```yaml YAML
media_libraries:
  stock_assets:
    providers: []
```

```toml TOML
[media_libraries.stock_assets]
providers = []
```

```json JSON
{
  "media_libraries": {
    "stock_assets": {
      "providers": []
    }
  }
}
```

```js JavaScript
{
  media_libraries: {
    stock_assets: {
      providers: [],
    },
  },
}
```

Setting `stock_assets` to `false` also disables all the providers.

The `stock_assets` option can be set for an individual [Image](https://sveltiacms.app/docs/fields/image) or [Video](https://sveltiacms.app/docs/fields/video) field under its `media_libraries` option as well. The field-level options are merged over the top-level ones, so a field can offer a different set of providers, or none.

### Stock Videos

A [Video](https://sveltiacms.app/docs/fields/video) field offers free videos from Pexels, Pixabay and Wikimedia Commons, under **Stock Videos** in the Select Video dialog. The API keys and the `providers` option are the same as for photos.

Until you search, Pexels shows nature videos, Pixabay shows editors’ choices and Wikimedia Commons shows featured media. Videos are offered in up to 1080p. Those from Wikimedia Commons are WebM files in the public domain or under the CC0 or CC BY license.

Users can click the duration on a video to play it in place of its thumbnail, and click it again to stop. If your site uses a [CSP](https://sveltiacms.app/docs/security/csp), its `media-src` directive has to allow videos from the provider.

The [credit dialog](#photo-credits) appears for videos too, as Video Credit.

#### Video Output

The `video_output` option of `stock_assets` chooses what a Video field saves:

| Value | Description |
| --- | --- |
| `file` | The default. The video is downloaded and saved in your repository or media storage. |
| `url` | The video’s URL on the provider’s server is saved, and nothing is downloaded. |

With `file`, the largest version up to 1080p that fits the [`max_file_size`](https://sveltiacms.app/docs/media/features#file-size-limits) limit is downloaded. If you haven’t set a limit, it’s 100 MB. If no version fits, an error is shown. Videos are large, so see [File Size](https://sveltiacms.app/docs/fields/video#file-size) before committing many of them.

With `url`, your repository stays small, and the videos are offered even if the internal media storage is disabled. In exchange:

- the link can break or change if the provider moves or removes the file
- your visitors’ browsers load the video from a third party, which sees their IP address
- your site’s [CSP](https://sveltiacms.app/docs/security/csp) has to allow the provider

Check the provider’s terms before linking to its videos. This option doesn’t affect photos, which are always downloaded.

```yaml YAML
media_libraries:
  stock_assets:
    video_output: url
```

```toml TOML
[media_libraries.stock_assets]
video_output = "url"
```

```json JSON
{
  "media_libraries": {
    "stock_assets": {
      "video_output": "url"
    }
  }
}
```

```js JavaScript
{
  media_libraries: {
    stock_assets: {
      video_output: 'url',
    },
  },
}
```

The option can also be set for an individual Video field under its `media_libraries` option.

### Using Stock Photos

Stock photos can be accessed directly from the [Image](https://sveltiacms.app/docs/fields/image) field in the Sveltia CMS interface. When opening the Select Images dialog, stock photo options are shown alongside the existing media storage.

Select the desired stock photo provider and provide an API key to enable the service. API keys are stored securely in the browser’s local storage, so users don’t need to enter them every time. Lorem Picsum and Wikimedia Commons don’t require an API key, so they will be available immediately without any configuration.

By default, curated images from each provider are available for quick access. You can also use the search functionality to find specific images based on keywords. Lorem Picsum doesn’t support searching as mentioned earlier, so it will only show random images.

Except for Lorem Picsum, results are kept in memory for up to 24 hours, or until you reload the page. Repeating a recent search usually doesn’t count toward your API usage limit.

Once the desired image is found, simply select it, and it will be inserted into the content just like any other media asset.

Lorem Picsum photos are inserted with their original URL. Photos from the other providers are downloaded to the media storage, as those providers disallow or discourage hotlinking. Sveltia CMS handles this automatically.

#### Photo Credits

Pexels and Pixabay appreciate it when you credit the photographer. After you select a photo from one of them, the Photo Credit dialog shows the credit as HTML, e.g. `<a href="…">Photo by Jane Doe on Pexels</a>`. Lorem Picsum photos need no credit, so the dialog doesn’t appear for them.

The dialog also appears for Wikimedia Commons photos. Their credit includes the license, e.g. `Photo by Jane Doe via <a href="…">Wikimedia Commons</a>, <a href="…">CC BY 4.0</a>`. Keep the credit for a CC BY photo, as the license requires it. The credit is optional for a photo that’s in the public domain or under CC0.

When you select a photo with the Image button of a RichText field, the dialog appears once the image has been inserted.

The dialog offers these buttons:

- **Insert to [field]**, e.g. Insert to Body: Appends the credit as a new paragraph at the end of a Markdown or RichText field of the entry. The credit is written with Markdown links, or as HTML in a field with the `html` [format](https://sveltiacms.app/docs/fields/richtext#format).
- **Insert**: Appears instead when the image is selected in the built-in [`image` editor component](https://sveltiacms.app/docs/fields/richtext#editor-components) of a RichText field, or in an Image or File field with a [credit field](#credit-fields-next-to-images) next to it. It adds the credit to the image’s [caption](https://sveltiacms.app/docs/fields/richtext#image-captions) or to the credit field.
- **Copy**: Copies the credit HTML to the clipboard. Its menu offers Copy as Markdown, which copies the credit with Markdown links instead.

Insert to [field] uses the first top-level Markdown or RichText field that takes multiple lines and can be edited in the current locale. A field within a List or Object field isn’t used. When there’s no such field and no credit field next to the image, or the image is selected in an editor component without a caption, the dialog only offers to copy the credit.

##### Credit Fields Next to Images

An Image or File field within an Object field or a List item can have a field of its own for the credit: a String or Text field named `credit`, or else `caption`, in the same object or item. The Insert button then adds the credit to that field. If the image field takes a single file and is the only Image or File field there, an earlier stock photo credit in that field is replaced. Otherwise, the credit is added after the text already there.

If an Image field has the `credit` property in its [`fields`](https://sveltiacms.app/docs/fields/image#image-properties) option, the credit is filled in automatically and the dialog doesn’t appear. The same goes for a Video field with the property in its [`fields`](https://sveltiacms.app/docs/fields/video#video-properties) option, and for an image inserted or replaced in a RichText field with `credit` in its [`image_fields`](https://sveltiacms.app/docs/fields/richtext#image-fields) option. If you’ve already written a credit of your own, it’s kept and the dialog appears as usual.

##### Image Captions

A [custom editor component](https://sveltiacms.app/docs/api/editor-components#image-with-caption) can take the credit as well. The Insert button appears for an Image or File field in a component that also has a String or Text field named `caption`.

If the caption already holds a stock photo credit, e.g. because the image was swapped for another stock photo, Insert replaces that credit and keeps the rest of the caption.

##### Saving Credits

With the [asset metadata](https://sveltiacms.app/docs/media/internal#asset-metadata) option enabled, the credit, the photo’s page on the service and the photo’s license are also saved in the metadata of a photo stored in the repository. The credit is then offered again whenever the photo is picked from the Asset Library, and the photo can be found by searching for the photographer’s name.

**Multi-user setups**

If your CMS instance is used by multiple users, each of them needs an API key for every stock photo provider that requires one.

With [Sveltia CMS Additions](https://sveltiacms.app/docs/additions), an admin can enter the API keys once in the [Credentials](https://sveltiacms.app/docs/additions/administration#credentials) section of the Administration page, and everyone who signs in uses them. Without it, the administrator needs to distribute the API keys to all users.

Alternatively, each user can provide their own API key. However, this is not recommended for instances with non-technical end users because generating and managing API keys may be challenging for them.

Source: https://sveltiacms.app/docs/integrations/stock-photos
