# Backends: Common Options, Commit Messages and Test Backend

The supported backends and the options they share: branches, monorepos, content in a separate repository, authentication methods and the OAuth endpoint, plus commit messages and the Test backend that works without a repository. For the setup and sign-in of each Git host, see `backends-git-hosts.md`.

Generated from the Sveltia CMS documentation. Do not edit by hand.

## Backends

A backend defines where content is stored and how Sveltia CMS interacts with it. Sveltia CMS primarily supports Git-based backends, allowing seamless integration with popular Git hosting services.

### Supported Backends

Sveltia CMS supports [GitHub](https://sveltiacms.app/docs/backends/github), [GitLab](https://sveltiacms.app/docs/backends/gitlab) and [Gitea/Forgejo](https://sveltiacms.app/docs/backends/gitea-forgejo), plus a [Test backend](https://sveltiacms.app/docs/backends/test) for trying the CMS without a repository. See [Supported Backends](https://sveltiacms.app/docs/backends/supported) for their requirements and a feature comparison.

### Configuration

All the configuration options for backends can be set in the `backend` option of the CMS configuration file. Here is a basic example of configuring the GitHub backend:

```yaml YAML
backend:
  name: github
  repo: user/repo
```

```toml TOML
[backend]
name = "github"
repo = "user/repo"
```

```json JSON
{
  "backend": {
    "name": "github",
    "repo": "user/repo"
  }
}
```

```js JavaScript
{
  backend: {
    name: "github",
    repo: "user/repo",
  },
}
```

See the specific backend guides for detailed configuration instructions.

The following sections describe some common configuration options available for all Git-based backends.

#### Branches

Sveltia CMS uses the repository’s default branch unless you set the `branch` option. To let users switch to other branches, such as one for staging, enable the `other_branches` option. See [Branches](https://sveltiacms.app/docs/backends/branches) for details.

#### Repository Structure

If your site lives in a subdirectory of a monorepo, set the `root_dir` option to that directory. If your content lives in a repository of its own, set `repo` to that repository. See [Repository Structure](https://sveltiacms.app/docs/backends/repository-structure) for details.

#### Authentication Methods

By default, Sveltia CMS allows users to sign in using either OAuth or an access token. You can restrict the available sign-in methods by setting the `auth_methods` option to an array containing only the methods to allow:

| Value   | Description                                |
| ------- | ------------------------------------------ |
| `oauth` | OAuth sign-in (e.g. “Sign In with GitHub”) |
| `token` | Access token sign-in                       |

For example, to allow only OAuth sign-in and disable access token authentication:

```yaml YAML
backend:
  name: github
  repo: user/repo
  auth_methods: [oauth]
```

```toml TOML
[backend]
name = "github"
repo = "user/repo"
auth_methods = ["oauth"]
```

```json JSON
{
  "backend": {
    "name": "github",
    "repo": "user/repo",
    "auth_methods": ["oauth"]
  }
}
```

```js JavaScript
{
  backend: {
    name: "github",
    repo: "user/repo",
    auth_methods: ["oauth"],
  },
}
```

To allow only access token sign-in and disable OAuth:

```yaml YAML
backend:
  name: github
  repo: user/repo
  auth_methods: [token]
```

```toml TOML
[backend]
name = "github"
repo = "user/repo"
auth_methods = ["token"]
```

```json JSON
{
  "backend": {
    "name": "github",
    "repo": "user/repo",
    "auth_methods": ["token"]
  }
}
```

```js JavaScript
{
  backend: {
    name: "github",
    repo: "user/repo",
    auth_methods: ["token"],
  },
}
```

The `auth_methods` array must contain at least one method. An empty array will result in a configuration error.

#### OAuth Endpoint

When a user signs in with OAuth, Sveltia CMS opens an authorization URL made of the `base_url` and `auth_endpoint` options joined with a slash. Leading and trailing slashes are ignored. The token URL is derived from the same URL by replacing `/authorize` with the backend’s token path. The defaults are:

| Backend       | `base_url`                | `auth_endpoint`         |
| ------------- | ------------------------- | ----------------------- |
| GitHub        | `https://api.netlify.com` | `auth`                  |
| GitLab        | `https://api.netlify.com` | `auth`                  |
| Gitea/Forgejo | `https://gitea.com`       | `login/oauth/authorize` |

With [PKCE authorization](https://sveltiacms.app/docs/backends/gitlab#pkce-authorization) (`auth_type: pkce`), the GitLab defaults are `https://gitlab.com` and `oauth/authorize` instead, because the CMS talks to GitLab directly.

With the [`forgejo` backend name](https://sveltiacms.app/docs/backends/gitea-forgejo#forgejo-backend-name), the default `base_url` is derived from `api_root` instead, e.g. `https://codeberg.org` from `https://codeberg.org/api/v1`.

You usually only need to change `base_url`. Set `auth_endpoint` if your OAuth client or Git service serves the authorization page at a different path:

```yaml YAML
backend:
  name: gitlab
  repo: owner/repo
  base_url: https://auth.example.com
  auth_endpoint: gitlab/oauth/authorize
```

```toml TOML
[backend]
name = "gitlab"
repo = "owner/repo"
base_url = "https://auth.example.com"
auth_endpoint = "gitlab/oauth/authorize"
```

```json JSON
{
  "backend": {
    "name": "gitlab",
    "repo": "owner/repo",
    "base_url": "https://auth.example.com",
    "auth_endpoint": "gitlab/oauth/authorize"
  }
}
```

```js JavaScript
{
  backend: {
    name: "gitlab",
    repo: "owner/repo",
    base_url: "https://auth.example.com",
    auth_endpoint: "gitlab/oauth/authorize",
  },
}
```

**Breaking change from Netlify/Decap CMS**

The `auth_endpoint` option must be a path relative to `base_url`, not a full URL. The Decap CMS documentation shows a full URL like `https://gitea.example.com/login/oauth/authorize` for the Gitea backend, which results in an invalid authorization URL in Sveltia CMS. Put the origin in `base_url` and the path in `auth_endpoint` instead, or omit `auth_endpoint` to use the default path.

#### Site Domain

With the [authorization code flow](https://sveltiacms.app/docs/backends/github#authorization-code-flow) on GitHub and GitLab, Sveltia CMS sends the site’s domain to the OAuth client as the `site_id` query parameter. Netlify uses it to find the site that holds the OAuth app credentials, and [Sveltia CMS Authenticator](https://github.com/sveltia/sveltia-cms-auth) can check it against its list of allowed domains. PKCE authorization and access token sign-in don’t use it.

By default, the domain is the current hostname, or `cms.netlify.com` if the CMS is running on `localhost`. To send a different domain, set the `site_domain` option. You might need this when the CMS is served from a preview URL that isn’t registered with the OAuth client:

```yaml YAML
backend:
  name: github
  repo: user/repo
  site_domain: www.example.com
```

```toml TOML
[backend]
name = "github"
repo = "user/repo"
site_domain = "www.example.com"
```

```json JSON
{
  "backend": {
    "name": "github",
    "repo": "user/repo",
    "site_domain": "www.example.com"
  }
}
```

```js JavaScript
{
  backend: {
    name: "github",
    repo: "user/repo",
    site_domain: "www.example.com",
  },
}
```

When Netlify is the OAuth client, an internationalized domain name is converted to Punycode before it’s sent.

#### Commit Messages

You can customize the Git commit messages made by Sveltia CMS with templates, ask users to write their own, or sign off commits. See [Commit Messages](https://sveltiacms.app/docs/backends/commit-messages) for details.

#### Including Credentials in API Requests

By default, Sveltia CMS does not include cookies in API requests to the Git hosting service. If your self-hosted Git service instance requires authentication via cookies, you can set the `include_credentials` option to `true`:

```yaml YAML
backend:
  name: gitea
  repo: user/repo
  include_credentials: true
```

```toml TOML
[backend]
name = "gitea"
repo = "user/repo"
include_credentials = true
```

```json JSON
{
  "backend": {
    "name": "gitea",
    "repo": "user/repo",
    "include_credentials": true
  }
}
```

```js JavaScript
{
  backend: {
    name: "gitea",
    repo: "user/repo",
    include_credentials: true,
  },
}
```

Your server must also set the [`Access-Control-Allow-Credentials`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Access-Control-Allow-Credentials) header in API responses for this to work.

Source: https://sveltiacms.app/docs/backends

---

## Supported Backends

Sveltia CMS works with GitHub, GitLab, Gitea and Forgejo, plus a Test backend that needs no repository. If your site’s repository is already on one of these services, use the matching backend. You can only configure one backend at a time.

### Available Backends

Set the `name` option in the [`backend`](https://sveltiacms.app/docs/backends#configuration) section of the configuration file to one of these values:

| Backend | `name` | Requirements |
| --- | --- | --- |
| [GitHub](https://sveltiacms.app/docs/backends/github) | `github` | GitHub.com or [GitHub Enterprise](https://sveltiacms.app/docs/backends/github#github-enterprise) |
| [GitLab](https://sveltiacms.app/docs/backends/gitlab) | `gitlab` | GitLab.com or a [self-hosted instance](https://sveltiacms.app/docs/backends/gitlab#self-hosted-gitlab-instances) running GitLab 16.3 or later |
| [Gitea/Forgejo](https://sveltiacms.app/docs/backends/gitea-forgejo) | `gitea` or [`forgejo`](https://sveltiacms.app/docs/backends/gitea-forgejo#forgejo-backend-name) | Gitea 1.24 or later, or Forgejo 12.0 or later |
| [Test](https://sveltiacms.app/docs/backends/test) | `test-repo` | None. Content is stored in the browser. |

**Breaking changes from Netlify/Decap CMS**

For performance reasons, Sveltia CMS does not support the **Azure DevOps**, **Bitbucket** and **Git Gateway** backends. Please note that [Git Gateway](https://docs.netlify.com/manage/security/secure-access-to-sites/git-gateway/) has officially been deprecated by Netlify. If you’re using one of these backends with Netlify/Decap CMS, consider switching to GitHub, GitLab, Gitea or Forgejo before migrating to Sveltia CMS.

Also, Sveltia CMS does not support the undocumented custom backend API. The `CMS.registerBackend` method is a no-op in Sveltia CMS. We may add support for custom backends in future releases, though compatibility with existing Netlify/Decap CMS custom backends is not guaranteed.

### Feature Comparison

The Git-based backends share most features, including all the [content management workflows](https://sveltiacms.app/docs/workflows). They differ in the following:

| Feature | GitHub | GitLab | Gitea/Forgejo |
| --- | --- | --- | --- |
| Access token sign-in | [Yes](https://sveltiacms.app/docs/backends/github#access-token) | [Yes](https://sveltiacms.app/docs/backends/gitlab#access-token) | [Yes](https://sveltiacms.app/docs/backends/gitea-forgejo#access-token) |
| OAuth sign-in with PKCE, without an OAuth client server | [Not yet](https://sveltiacms.app/docs/backends/github#pkce-authorization) | [Yes](https://sveltiacms.app/docs/backends/gitlab#pkce-authorization) | [Yes](https://sveltiacms.app/docs/backends/gitea-forgejo#pkce-authorization) |
| OAuth sign-in through an OAuth client server | [Yes](https://sveltiacms.app/docs/backends/github#authorization-code-flow) | [Yes, legacy](https://sveltiacms.app/docs/backends/gitlab#authorization-code-flow) | No |
| API | GraphQL | GraphQL | REST |
| Git LFS | [No](https://sveltiacms.app/docs/backends/github#git-lfs) | [Yes](https://sveltiacms.app/docs/backends/gitlab#git-lfs) | [Yes](https://sveltiacms.app/docs/backends/gitea-forgejo#git-lfs) |
| Commit signing | [Automatic](https://sveltiacms.app/docs/backends/github#commit-signing) | [Self-hosted only](https://sveltiacms.app/docs/backends/gitlab#commit-signing) | [Depends on the server](https://sveltiacms.app/docs/backends/gitea-forgejo#commit-signing) |
| Service status checking | GitHub.com only | GitLab.com only | No |

The Test backend doesn’t require sign-in credentials and only supports the [Simple Workflow](https://sveltiacms.app/docs/workflows/simple).

Source: https://sveltiacms.app/docs/backends/supported

---

## Branches

Sveltia CMS works on one branch of your repository at a time. You can choose that branch, and let users switch to others. The options on this page go in the [`backend`](https://sveltiacms.app/docs/backends#configuration) section of the configuration file.

### Branch Selection

By default, Sveltia CMS interacts with the repository’s default branch (usually `main` or `master`). You can specify a different branch using the `branch` option in the backend configuration:

```yaml YAML
backend:
  name: github
  repo: user/repo
  branch: develop
```

```toml TOML
[backend]
name = "github"
repo = "user/repo"
branch = "develop"
```

```json JSON
{
  "backend": {
    "name": "github",
    "repo": "user/repo",
    "branch": "develop"
  }
}
```

```js JavaScript
{
  backend: {
    name: "github",
    repo: "user/repo",
    branch: "develop",
  },
}
```

### Working on Several Branches

By default, everyone edits the [configured branch](#branch-selection), so a site with a staging and a production environment would commit to the same branch from both. To let each environment, or each editor, work on its own branch, enable the `other_branches` option. Use `true` to allow any branch, or list the allowed branches. A name can contain `*` as a wildcard that matches any characters, including slashes. The branch set with `branch` is always allowed and remains the default.

Setting `branch` explicitly is recommended. Without it, the repository’s default branch is only detected after you sign in, so opening it by name, e.g. `?branch=main`, counts as working on another branch.

```yaml YAML
backend:
  name: github
  repo: user/repo
  branch: main
  other_branches: [staging, "release/*"]
```

```toml TOML
[backend]
name = "github"
repo = "user/repo"
branch = "main"
other_branches = ["staging", "release/*"]
```

```json JSON
{
  "backend": {
    "name": "github",
    "repo": "user/repo",
    "branch": "main",
    "other_branches": ["staging", "release/*"]
  }
}
```

```js JavaScript
{
  backend: {
    name: "github",
    repo: "user/repo",
    branch: "main",
    other_branches: ["staging", "release/*"],
  },
}
```

The CMS then shows a branch menu in the toolbar, or a Branch section on the Menu page on small screens, listing the allowed branches that exist in the repository. You can also open the CMS on a branch with the `branch` URL parameter, e.g. `/admin/?branch=staging`, so each environment can link to the branch it is built from. Choosing another branch loads the page again, and you stay signed in.

A branch that isn’t allowed is ignored and the configured branch is used instead, with a notice. The CMS doesn’t remember the last branch, so opening `/admin/` without the parameter always starts on the configured one.

While another branch is open, the branch button in the toolbar is highlighted, or a banner names the branch on a small screen, and:

- [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial) branches are named after the base branch, e.g. `cms/=staging/posts/hello-world`, and their pull requests target it. The same entry can have a draft on each branch.
- Draft backups are kept for each branch.
- The [configuration editor](https://sveltiacms.app/docs/ui/config-editor) is unavailable, because the site serves the configuration of its own deployed branch, not the one being edited.
- The deployment status of the branch’s latest commit is shown as a preview, not as production.
- With GitHub Actions and GitLab CI/CD, [Publish Changes](https://sveltiacms.app/docs/deployments/manual#deploying-other-branches) runs for the open branch. A [deploy hook](https://sveltiacms.app/docs/deployments/manual#other-ci-cd-providers) isn’t called, as it would build another branch.
- The link to a published entry points to the branch’s own deploy preview, if the provider reports one, not to the live site.

#### Limitations

- The option isn’t available with [Open Authoring](https://sveltiacms.app/docs/workflows/open) or the local and test backends.
- The configuration always comes from the site, so only the content depends on the branch. A [private configuration file](https://sveltiacms.app/docs/config-basics/private) doesn’t depend on it either: it’s always read from the configured branch, or from the default branch if none is set.
- A collection whose name starts with `@` can’t be used with Editorial Workflow while the option is on.
- `other_branches: true` lets anyone with a link open the CMS on any branch they can already write to, except the Editorial Workflow ones. A link can be followed by mistake, so prefer a list for a production site. The branch name must also be a valid Git branch name, as `git check-ref-format` defines it, and at most 255 characters long.
- The CMS keeps the files of one branch at a time in the browser, so opening another branch loads its files again.

Source: https://sveltiacms.app/docs/backends/branches

---

## Repository Structure

Your site doesn’t have to be at the root of its repository, and its content doesn’t have to be in the same repository. The options on this page go in the [`backend`](https://sveltiacms.app/docs/backends#configuration) section of the configuration file.

### Monorepos

If your repository holds more than one site, or the site lives in a subdirectory along with other code, set the `root_dir` option to the directory of the site.

Sveltia CMS then treats that directory as the root of the repository. Every path in the configuration, such as a collection’s `folder` or the `media_folder`, is relative to it, and nothing outside it shows up in the CMS.

The option is available for all the Git-based backends and the [Test Backend](https://sveltiacms.app/docs/backends/test).

For example, with a site in `apps/blog`, a collection whose files live in `apps/blog/content/posts` is configured with `folder: content/posts`:

```yaml YAML
backend:
  name: github
  repo: user/repo
  root_dir: apps/blog
collections:
  - name: posts
    folder: content/posts
```

```toml TOML
[backend]
name = "github"
repo = "user/repo"
root_dir = "apps/blog"

[[collections]]
name = "posts"
folder = "content/posts"
```

```json JSON
{
  "backend": {
    "name": "github",
    "repo": "user/repo",
    "root_dir": "apps/blog"
  },
  "collections": [{ "name": "posts", "folder": "content/posts" }]
}
```

```js JavaScript
{
  backend: {
    name: "github",
    repo: "user/repo",
    root_dir: "apps/blog",
  },
  collections: [{ name: "posts", folder: "content/posts" }],
}
```

The path is relative to the repository root, and it can’t climb out of the repository with `..`. Likewise, the other paths in the configuration can’t lead outside the directory with `..`, because the CMS doesn’t list the files there. If the directory doesn’t exist on the branch, the CMS says so after you sign in.

With [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial), the path also becomes part of branch names. Git doesn’t allow certain characters in a branch name, so no part of the path can:

- start with a dot
- end with `.lock`
- contain a space or any of `~^:?*[\` or `@{`

#### Multiple Sites

Each site in the monorepo can have its own CMS with its own `root_dir`, and they don’t get in each other’s way:

- Only the files in the directory are listed when the CMS loads, which saves listing the whole of a big monorepo.
- A commit made to another part of the repository doesn’t make the CMS reload its content, because only the directory is checked for changes. The [deployment status](https://sveltiacms.app/docs/deployments) also stays on the last commit that changed the directory, as a build for such a commit is usually skipped.
- With [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial), the directory is part of the branch name, e.g. `cms/apps/blog/posts/hello-world`. Two sites with a collection of the same name therefore don’t share branches or list each other’s unpublished entries.
  - An entry saved before you set the option keeps its branch and stays on the board, as long as all its files are in the directory.
  - An entry whose pull request also changes a file outside the directory can’t be published from the CMS, because the change can’t be shown.
- Each site gets a local cache of its own in the browser.

Commits are still made to the repository as a whole. The `{{path}}` [template tag](https://sveltiacms.app/docs/backends/commit-messages#available-template-tags) in commit messages is the path from the repository root, e.g. `apps/blog/content/posts/hello-world.md`. To tell the sites apart in the Git history, you can also put the site name in the [commit messages](https://sveltiacms.app/docs/backends/commit-messages).

With the [local workflow](https://sveltiacms.app/docs/workflows/local), select the root directory of the repository, not the directory of the site, when the CMS asks for it. The CMS finds the site’s directory within it.

If the sites are deployed separately, for example as several Netlify sites built from the same repository, set the [`preview_context`](https://sveltiacms.app/docs/deployments/previews#specifying-a-status-context) option so the CMS links to the right [deploy preview](https://sveltiacms.app/docs/deployments/previews). A build that was canceled or skipped because the commit didn’t touch the site is ignored either way.

**Warning**

The `root_dir` option only limits what the CMS shows and edits. Users still need write access to the whole repository, and the Git hosting service doesn’t stop them from changing other parts of it. To restrict access to a site, keep it in a repository of its own.

### Content in a Separate Repository

The repository set with `repo` doesn’t have to be the one that holds your site. If the content lives in a repository of its own, for example because several sites share it as a [Git submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules), point the CMS at that repository.

**Tip**

If you’re starting a new project, a [monorepo](#monorepos) is usually simpler. The sites and their content share one repository, so there are no submodules to keep up to date.

Sveltia CMS doesn’t follow submodules. If `repo` is the site’s repository, the files in a submodule aren’t listed and can’t be edited, because the site’s repository only stores a reference to a commit in the submodule’s repository.

For example, say `user/shared-content` is added to each site as a submodule at `content`. The configuration file stays with each site, but its paths are relative to the content repository. The collection’s `folder` is therefore `posts`, not `content/posts`:

```yaml YAML
backend:
  name: github
  repo: user/shared-content
media_folder: /images
collections:
  - name: posts
    folder: posts
```

```toml TOML
media_folder = "/images"

[backend]
name = "github"
repo = "user/shared-content"

[[collections]]
name = "posts"
folder = "posts"
```

```json JSON
{
  "backend": {
    "name": "github",
    "repo": "user/shared-content"
  },
  "media_folder": "/images",
  "collections": [{ "name": "posts", "folder": "posts" }]
}
```

```js JavaScript
{
  backend: {
    name: "github",
    repo: "user/shared-content",
  },
  media_folder: "/images",
  collections: [{ name: "posts", folder: "posts" }],
}
```

If your site serves the images from a path other than `/images`, set it with the [`public_folder`](https://sveltiacms.app/docs/media/internal#public-folder) option.

#### Rebuilding the Sites

Saving an entry commits it to the content repository only. The sites aren’t rebuilt, and their submodules still point to an earlier commit. To publish the change:

1. Trigger a build of each site when the content repository is updated, e.g. with a CI/CD workflow in that repository that calls each site’s deploy hook.
1. Get the latest content at the start of each build, before the site is generated:

   ```bash
   git submodule update --init --remote content
   ```

   This uses the content repository’s default branch, unless `.gitmodules` names another one.

If the content repository is private, the build also needs read access to it.

#### Limitations

- The CMS works with one repository, so it can’t also edit files in the site’s repository.
- [Deploy previews](https://sveltiacms.app/docs/deployments/previews) and the [deployment status](https://sveltiacms.app/docs/deployments) are looked up in the content repository. Builds of the sites don’t show up in the CMS unless your CI/CD reports their status there.
- With the [local workflow](https://sveltiacms.app/docs/workflows/local), select the submodule’s directory, not the root directory of the site. Check out a branch in the submodule before you start, because Git doesn’t do that by default. The CMS can’t commit to a submodule, so commit the changes yourself.

Source: https://sveltiacms.app/docs/backends/repository-structure

---

## Commit Messages

There are a couple of options to customize the Git commit messages generated by Sveltia CMS when saving content.

### Commit Message Templates

The `commit_messages` option allows you to define templates for various actions. Here’s the default configuration:

```yaml YAML
backend:
  commit_messages:
    create: 'Create {{collection}} "{{slug}}"'
    update: 'Update {{collection}} "{{slug}}"'
    delete: 'Delete {{collection}} "{{slug}}"'
    uploadMedia: 'Upload "{{path}}"'
    updateMedia: 'Update "{{path}}"'
    deleteMedia: 'Delete "{{path}}"'
    saveTemplate: 'Save entry template "{{path}}"'
    deleteTemplate: 'Delete entry template "{{path}}"'
    resave: 'Re-save content with the current configuration'
    openAuthoring: '{{message}}'
```

```toml TOML
[backend.commit_messages]
create = "Create {{collection}} \"{{slug}}\""
update = "Update {{collection}} \"{{slug}}\""
delete = "Delete {{collection}} \"{{slug}}\""
uploadMedia = "Upload \"{{path}}\""
updateMedia = "Update \"{{path}}\""
deleteMedia = "Delete \"{{path}}\""
saveTemplate = "Save entry template \"{{path}}\""
deleteTemplate = "Delete entry template \"{{path}}\""
resave = "Re-save content with the current configuration"
openAuthoring = "{{message}}"
```

```json JSON
{
  "backend": {
    "commit_messages": {
      "create": "Create {{collection}} \"{{slug}}\"",
      "update": "Update {{collection}} \"{{slug}}\"",
      "delete": "Delete {{collection}} \"{{slug}}\"",
      "uploadMedia": "Upload \"{{path}}\"",
      "updateMedia": "Update \"{{path}}\"",
      "deleteMedia": "Delete \"{{path}}\"",
      "saveTemplate": "Save entry template \"{{path}}\"",
      "deleteTemplate": "Delete entry template \"{{path}}\"",
      "resave": "Re-save content with the current configuration",
      "openAuthoring": "{{message}}"
    }
  }
}
```

```js JavaScript
{
  backend: {
    commit_messages: {
      create: 'Create {{collection}} "{{slug}}"',
      update: 'Update {{collection}} "{{slug}}"',
      delete: 'Delete {{collection}} "{{slug}}"',
      uploadMedia: 'Upload "{{path}}"',
      updateMedia: 'Update "{{path}}"',
      deleteMedia: 'Delete "{{path}}"',
      saveTemplate: 'Save entry template "{{path}}"',
      deleteTemplate: 'Delete entry template "{{path}}"',
      resave: 'Re-save content with the current configuration',
      openAuthoring: '{{message}}',
    },
  },
}
```

#### Available Commit Types

| Commit Type | Description |
| --- | --- |
| `create`, `update`, `delete` | Used when creating, updating or deleting entries in collections. |
| `uploadMedia`, `deleteMedia` | Used when uploading or deleting media assets. |
| `updateMedia` | Used when only the [metadata](https://sveltiacms.app/docs/media/internal#asset-metadata) of a media asset is edited. `{{path}}` is the path of the asset, not of its metadata file. |
| `saveTemplate`, `deleteTemplate` | Used when saving, renaming or deleting an [entry template](https://sveltiacms.app/docs/collections/entries/templates). |
| `resave` | Used when [all the content is re-saved](https://sveltiacms.app/docs/data-output/re-saving) with the current configuration. |
| `openAuthoring` | Wraps the message generated by one of the types above when the commit is made by an [Open Authoring](https://sveltiacms.app/docs/workflows/open) contributor, so you can record who wrote it. `{{message}}` is that generated message. The default template is `{{message}}` on its own, which changes nothing. |

**Tip**

Unlike most other config options, the commit message keys are camelCased.

#### Available Template Tags

You can use the following template tags in commit messages:

| Tag | Description |
| --- | --- |
| `{{collection}}` | The `label_singular` or `label` of the collection. |
| `{{slug}}` | The slug of the entry. In a [single-file collection](https://sveltiacms.app/docs/collections/entries/single-file), it’s the value of the `identifier_field`, `title`, `name` or `label` field, or the entry’s position in the file if none of them has a value. |
| `{{path}}` | The file path of the entry, media asset or entry template, relative to the repository root, even with the [`root_dir`](https://sveltiacms.app/docs/backends/repository-structure#monorepos) option. |
| `{{message}}` | The commit message generated for the change, wrapped by the `openAuthoring` template. |
| `{{author-email}}` | The email of the signed-in user, if available. |
| `{{author-login}}` | The login name of the signed-in user, if available. |
| `{{author-name}}` | The display name of the signed-in user, if available. |
| `{{fields.*}}` | The value of an entry field, e.g. `{{fields.title}}`. See [Field Tags](#commit-message-field-tags). |

The following table summarizes which tags are supported for each commit type:

| Commit Type | Supported Tags |
| --- | --- |
| `create`, `update`, `delete` | `collection`, `slug`, `path`, `fields.*`, `author-email`, `author-login`, `author-name` |
| `uploadMedia`, `updateMedia`, `deleteMedia` | `path`, `author-email`, `author-login`, `author-name` |
| `resave` | `author-email`, `author-login`, `author-name` |
| `openAuthoring` | `message`, `author-email`, `author-login`, `author-name` |

#### Field Tags

The `create`, `update` and `delete` templates can include the entry’s values with field tags. The `fields.` prefix is required; a bare tag like `{{title}}` is left in the message as is. Nested fields, such as `{{fields.address.city}}`, references into Relation and Select fields, such as `{{fields.author.@name}}`, and [transformations](https://sveltiacms.app/docs/string-transformations), such as `{{fields.date | date('YYYY')}}`, work as they do in [entry summaries](https://sveltiacms.app/docs/collections/entries/listings#summaries).

- Values are taken from the default locale and formatted as in summaries, so a Select or Relation field shows its label. Markdown and HTML are kept as plain text.
- An empty or missing field leaves nothing in the message.
- When a commit changes several entries, the values come from the first one. The number of other files changed is added at the end of the message, e.g. `+2`.
- When an entry is deleted, the values are those it had before the deletion.

Each value is cleaned up so that an entry can’t change what a commit does:

- Line breaks and repeated spaces become single spaces.
- The brackets of a [skip CI marker](https://sveltiacms.app/docs/deployments/manual#skipping-automatic-deployments) like `[skip ci]` are removed.
- A value longer than 100 characters is cut.

The same message is used as the title of an [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial) pull request, where it’s cut to fit within 255 characters, the limit of Git providers.

**Tip**

Field tags work best for values that identify the entry, like its title or product code. To let users describe each change, use the [`prompt_commit_messages`](#prompting-for-commit-messages) option instead. A field for change notes would be saved with the content and still hold the old note the next time the entry is edited.

#### Collection-Level Commit Messages

A collection can have its own `commit_messages` option with the `create`, `update` and `delete` keys. Each key overrides the backend’s template of the same name; a key you leave out falls back to the backend’s template, or to the default. The option isn’t available for singletons or individual files in a file collection, but field tags in the backend’s templates work for them too.

In an entry collection, a field tag that refers to an undefined field is reported as a configuration error. Tags in file collections and in the backend’s templates are not checked, because the fields can differ from one file or collection to another.

```yaml YAML
collections:
  - name: catalog
    folder: content/catalog
    commit_messages:
      update: 'Update {{collection}} "{{fields.product_name}}" ({{fields.sku | upper}})'
```

```toml TOML
[[collections]]
name = "catalog"
folder = "content/catalog"
[collections.commit_messages]
update = "Update {{collection}} \"{{fields.product_name}}\" ({{fields.sku | upper}})"
```

```json JSON
{
  "collections": [
    {
      "name": "catalog",
      "folder": "content/catalog",
      "commit_messages": {
        "update": "Update {{collection}} \"{{fields.product_name}}\" ({{fields.sku | upper}})"
      }
    }
  ]
}
```

```js JavaScript
{
  collections: [
    {
      name: 'catalog',
      folder: 'content/catalog',
      commit_messages: {
        update: 'Update {{collection}} "{{fields.product_name}}" ({{fields.sku | upper}})',
      },
    },
  ],
}
```

#### Localizing Commit Messages

You can localize the commit messages into your language by changing the templates. For example, to use French messages:

```yaml YAML
backend:
  commit_messages:
    create: 'Créer {{collection}} « {{slug}} »'
    update: 'Mettre à jour {{collection}} « {{slug}} »'
    delete: 'Supprimer {{collection}} « {{slug}} »'
    uploadMedia: 'Téléverser « {{path}} »'
    updateMedia: 'Mettre à jour « {{path}} »'
    deleteMedia: 'Supprimer « {{path}} »'
    resave: 'Réenregistrer le contenu avec la configuration actuelle'
    openAuthoring: '{{message}}'
```

```toml TOML
[backend.commit_messages]
create = "Créer {{collection}} « {{slug}} »"
update = "Mettre à jour {{collection}} « {{slug}} »"
delete = "Supprimer {{collection}} « {{slug}} »"
uploadMedia = "Téléverser « {{path}} »"
updateMedia = "Mettre à jour « {{path}} »"
deleteMedia = "Supprimer « {{path}} »"
resave = "Réenregistrer le contenu avec la configuration actuelle"
openAuthoring = "{{message}}"
```

```json JSON
{
  "backend": {
    "commit_messages": {
      "create": "Créer {{collection}} « {{slug}} »",
      "update": "Mettre à jour {{collection}} « {{slug}} »",
      "delete": "Supprimer {{collection}} « {{slug}} »",
      "uploadMedia": "Téléverser « {{path}} »",
      "updateMedia": "Mettre à jour « {{path}} »",
      "deleteMedia": "Supprimer « {{path}} »",
      "resave": "Réenregistrer le contenu avec la configuration actuelle",
      "openAuthoring": "{{message}}"
    }
  }
}
```

```js JavaScript
{
  backend: {
    commit_messages: {
      create: 'Créer {{collection}} "{{slug}}"',
      update: 'Mettre à jour {{collection}} "{{slug}}"',
      delete: 'Supprimer {{collection}} "{{slug}}"',
      uploadMedia: 'Téléverser "{{path}}"',
      updateMedia: 'Mettre à jour "{{path}}"',
      deleteMedia: 'Supprimer "{{path}}"',
      resave: 'Réenregistrer le contenu avec la configuration actuelle',
      openAuthoring: '{{message}}',
    },
  },
}
```

### Prompting for Commit Messages

The messages generated from the templates are often the same for every change to an entry, which makes the Git history hard to follow. Set the `prompt_commit_messages` option to ask users for a commit message every time they save. They can use it, for example, to describe the change or to tie it to an issue in your project tracker:

- `true`: Users can write the whole message. The text box is filled in with the message generated from the template, so they can edit it or keep it as is.
- `prefix`: Users can enter a note, such as an issue number, that is added before the generated message, with a space in between. A preview shows the message as it will be recorded.
- `suffix`: Same as `prefix`, but the note is added after the generated message.

```yaml YAML
backend:
  name: github
  repo: user/repo
  prompt_commit_messages: prefix
```

```toml TOML
[backend]
name = "github"
repo = "user/repo"
prompt_commit_messages = "prefix"
```

```json JSON
{
  "backend": {
    "name": "github",
    "repo": "user/repo",
    "prompt_commit_messages": "prefix"
  }
}
```

```js JavaScript
{
  backend: {
    name: 'github',
    repo: 'user/repo',
    prompt_commit_messages: 'prefix',
  },
}
```

With the above configuration, a user who enters `JIRA-123:` when updating a blog post commits the change as `JIRA-123: Update Post "hello-world"`.

How the prompt works:

- Users are asked every time a change is committed: when an entry is saved, deleted or reordered, and when assets or folders are uploaded, deleted, renamed or moved.
- The text box can be left empty, in which case the generated message is used as is.
- With `prefix` and `suffix`, the note entered last is filled in again for the next commit, because several changes in a row often belong to the same issue. It’s kept until the page is reloaded.
- Canceling the dialog cancels the save, deletion or upload, and nothing is committed. In the Content Editor, the changes are kept so you can save them again.
- With the [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial), the message is also used as the title of the pull request when it’s opened, and the merge commit takes that title when the entry is published. Deleting several entries at once asks only once.
- The [`openAuthoring`](#available-commit-types) template and the [`[skip ci]` prefix](#skipping-ci-cd) are applied to the message the user enters as well.
- The [History panel](https://sveltiacms.app/docs/ui/content-editor/sidebar#history-panel) of the Content Editor shows the first line of each commit’s message, so the history of an entry can be followed at a glance.
- With the [local development workflow](https://sveltiacms.app/docs/workflows/local), users are only asked when [Git commits](https://sveltiacms.app/docs/workflows/local#git-commits) are turned on.

The default is `false`, which commits the generated messages without asking. The option is not available with the [Test Backend](https://sveltiacms.app/docs/backends/test).

### Signing Off Commits

Some projects require every commit to be signed off under the [Developer Certificate of Origin](https://developercertificate.org/) (DCO). Set the `signoff_commits` option to `true` to add a `Signed-off-by` trailer with the name and email of the signed-in user to each commit made with Sveltia CMS:

```yaml YAML
backend:
  name: github
  repo: user/repo
  signoff_commits: true
```

```toml TOML
[backend]
name = "github"
repo = "user/repo"
signoff_commits = true
```

```json JSON
{
  "backend": {
    "name": "github",
    "repo": "user/repo",
    "signoff_commits": true
  }
}
```

```js JavaScript
{
  backend: {
    name: 'github',
    repo: 'user/repo',
    signoff_commits: true,
  },
}
```

With the above configuration, a commit message looks like this:

```
Update Post “hello-world”

Signed-off-by: Jane Doe <jane@example.com>
```

How it works:

- The trailer is added after a blank line, or to the trailers the message already ends with. If the message already has a sign-off with the user’s email, for example from a [commit message template](#commit-message-templates), no second one is added.
- The name is the user’s display name on the Git hosting service, or their username if no display name is set.
- The email comes from the user’s profile on the Git hosting service. If it’s not available, for example on GitHub when the user hasn’t made their email public, the commit is made without the trailer and a warning is shown in the browser console.
- With the [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial), the merge commit made when an entry is published doesn’t get the trailer.

The default is `false`. The option is available with the GitHub, GitLab and Gitea/Forgejo backends. It doesn’t apply to [Git commits](https://sveltiacms.app/docs/workflows/local#git-commits) made with the local development workflow.

### Skipping CI/CD

It’s also possible to add the `[skip ci]` prefix to commit messages to prevent triggering CI/CD pipelines. See [Manual Deployments](https://sveltiacms.app/docs/deployments/manual) for more details.

Source: https://sveltiacms.app/docs/backends/commit-messages

---

## Test Backend

The Test backend is a simple backend for testing and local development. It stores entries and assets in a virtual file system in the browser, allowing developers to test the Sveltia CMS setup without needing a repository.

The Test backend also powers our [demo site](https://demo.sveltiacms.app/), where anyone can try Sveltia CMS with sample content, without an account or a repository.

### Configuration

The configuration for the Test backend is straightforward. You only need to specify the backend name in your Sveltia CMS configuration file. No repository name or authentication details are required.

```yaml YAML
backend:
  name: test-repo
```

```toml TOML
[backend]
name = "test-repo"
```

```json JSON
{
  "backend": {
    "name": "test-repo"
  }
}
```

```js JavaScript
{
  backend: {
    name: "test-repo",
  },
}
```

### How It Works

The Test backend saves entries and assets in the browser’s [origin private file system](https://web.dev/articles/origin-private-file-system) (OPFS) so that changes are not discarded when the browser tab is closed or reloaded. The persistent storage support works with [all modern browsers](https://developer.mozilla.org/en-US/docs/Web/API/FileSystemFileHandle/createWritable#browser_compatibility). Safari requires version 26 or later.

Since it’s not connected to any remote or local repository, the Test backend does not read existing content on initialization. Instead, it starts with an empty state, allowing you to create new entries and assets from scratch, unless you provide seed content as described below.

### Seeding Content

To make the Test backend start with some entries and assets, for example on a demo site, add a `<link>` element pointing to a seed manifest to the `<head>` of the admin page:

```html
<link rel="cms-seed-url" href="/seed/manifest.json" />
```

The manifest is a JSON file listing the paths of the files to be copied to the virtual file system. Each path is relative to the repository root, and the file is fetched from the same path relative to the manifest. Text and binary files, such as images, are both supported.

```json
{
  "files": [
    "content/posts/hello-world.md",
    "content/posts/second-post.md",
    "static/images/hello-world.jpg"
  ]
}
```

In the above example, `content/posts/hello-world.md` is fetched from `/seed/content/posts/hello-world.md`.

When a seed manifest is linked, the sign-in button reads Start Demo instead of Work with Test Repository. The files are copied when the user signs in for the first time.

Once the virtual file system exists, it’s left untouched, so the user’s changes are kept across reloads. If the user deletes the virtual file system with the Clear File Cache or Erase All Data button in the Data Management tab of the Settings dialog, the content is seeded again on the next sign-in.

A file that cannot be fetched is skipped with a warning in the browser console. Paths containing empty, `.` or `..` segments are ignored.

This is how our [demo site](https://demo.sveltiacms.app/) gets its sample posts, pages and images.

**Note for Netlify/Decap CMS users**

The `window.repoFiles` object used to populate the Test backend in Netlify/Decap CMS is not supported. Use the seed manifest instead.

If you want to test the CMS with a local Git repository, you can use the [Local Development Workflow](https://sveltiacms.app/docs/workflows/local) instead. It lets you make changes to local files with Sveltia CMS while it’s running on a local development server.

### Workflows

Only the [Simple Workflow](https://sveltiacms.app/docs/workflows/simple) is supported with the Test backend.

Source: https://sveltiacms.app/docs/backends/test
