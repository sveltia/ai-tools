# Backends: GitHub, GitLab and Gitea/Forgejo

Setting up the GitHub, GitLab and Gitea/Forgejo backends: requirements, self-hosted instances, access tokens, PKCE and OAuth sign-in, and the features and workflows each one supports. For the options shared by every backend, see `backends.md`.

Generated from the Sveltia CMS documentation. Do not edit by hand.

## GitHub Backend

GitHub is one of the most popular Git hosting services, and Sveltia CMS provides first-class support for it. With the GitHub backend, editors can easily manage content stored in GitHub repositories.

### Requirements

- A GitHub account.
- A GitHub repository to store the content.
- Write access to the repository: the Write, Maintain or Admin role, whether granted directly or through an organization team. Users with read-only access can’t sign in, unless [Open Authoring](https://sveltiacms.app/docs/workflows/open) is enabled, which lets them work on a fork instead.
- Sveltia CMS installed in your project.

If the configured branch is [protected](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) and doesn’t allow a user to push, e.g. because it requires a pull request:

- Collections using the [Simple Workflow](https://sveltiacms.app/docs/workflows/simple) and the [Asset Library](https://sveltiacms.app/docs/ui/asset-library) are read-only for that user, because they commit to the branch directly.
- Collections using the [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial) still work, because they commit to branches of their own. GitHub doesn’t tell whether a user can merge a pull request, so the Publish button is still shown. GitHub refuses the merge if the user isn’t allowed to make it.

#### CSP

If your site uses a Content Security Policy (CSP), you may need to update it to allow requests to GitHub. See the [CSP documentation](https://sveltiacms.app/docs/security/csp) for more details.

### Configuration

The base configuration for the GitHub backend is straightforward. You need to specify the `name` of the backend as `github` and provide the `repo` option with the format `owner/repo`, where `owner` is your GitHub username or organization name, and `repo` is the repository name.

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

#### GitHub Enterprise

By default, Sveltia CMS uses the public GitHub instance at `https://github.com`. If you use a self-hosted GitHub Enterprise Server instance, you need to set the `api_root` option in your backend configuration to point to your server’s API endpoint.

```yaml YAML
backend:
  name: github
  repo: owner/repo
  api_root: https://github.example.com/api/v3
```

```toml TOML
[backend]
name = "github"
repo = "owner/repo"
api_root = "https://github.example.com/api/v3"
```

```json JSON
{
  "backend": {
    "name": "github",
    "repo": "owner/repo",
    "api_root": "https://github.example.com/api/v3"
  }
}
```

```js JavaScript
{
  backend: {
    name: "github",
    repo: "owner/repo",
    api_root: "https://github.example.com/api/v3",
  },
}
```

The API version for GitHub Enterprise is `v3`, so the REST API endpoint is `https://HOSTNAME/api/v3`. You can also set `api_root` to just `https://HOSTNAME`, in which case `/api/v3` is appended automatically.

Sveltia CMS uses the GitHub GraphQL API where possible. Its endpoint is inferred from the `api_root` option by replacing the `/api/v3` part with `/api/graphql`, e.g. `https://github.example.com/api/graphql`. If your server’s GraphQL endpoint is at a different URL, set it with the `graphql_api_root` option.

Don’t set the `base_url` option to your GitHub Enterprise Server URL. The `base_url` option specifies the URL of your OAuth client, not the GitHub instance. To sign in with the [authorization code flow](#authorization-code-flow), deploy an OAuth client that supports GitHub Enterprise Server and point `base_url` to it. For example, [Sveltia CMS Authenticator](https://github.com/sveltia/sveltia-cms-auth) supports it with the `GITHUB_HOSTNAME` environment variable. Alternatively, sign in with an [access token](#access-token).

### Authentication

There are multiple ways to authenticate with GitHub when using Sveltia CMS. You can choose the method that best fits your needs. Using an access token is the simplest way to get started. If your CMS instance is used by multiple users or non-technical users, the authorization code flow is recommended, because it’s more user-friendly and secure.

You can use any of these methods wherever your site is hosted. You only need a Netlify account if you choose [Netlify as the OAuth client](#using-netlify).

**Tip**

If you plan to only [work with your local repository](https://sveltiacms.app/docs/workflows/local), you don’t need to set up authentication.

#### Access Token (Quick Start)

If you or a small team of developers are the only users of your CMS instance, you can use a [personal access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) (PAT) for authentication. This method is straightforward and doesn’t require setting up an OAuth app or updating the CMS configuration.

Click the “Sign In with Token” button on the login screen. The prompt dialog provides a link to the token generation page on GitHub with the required permissions pre-selected. Generate a new token, copy it to the clipboard and paste it into the prompt dialog to sign in. The token will be stored in the browser’s local storage and used for subsequent API requests.

If you create a [fine-grained token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-fine-grained-personal-access-token) yourself, give it access to the repository and the following repository permissions:

| Permission | Access | Needed for |
| --- | --- | --- |
| Contents | Read and write | Everything: reading and committing entries and assets |
| Pull requests | Read and write | The [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial), which opens, labels, merges and closes a pull request for each entry |

Metadata (read) is added automatically. A classic token needs the `repo` scope, which covers all of the above.

**Warning**

With the Editorial Workflow, a token needs pull request access as well as content access. Without it, saving an entry gets as far as committing the entry to its workflow branch. It then fails with “Resource not accessible by personal access token” when the CMS tries to open the pull request.

To fix this, edit the token to add the Pull requests permission. The branches already created will be reused the next time each entry is saved.

You can [disable token authentication](https://sveltiacms.app/docs/backends#authentication-methods) if needed.

#### PKCE Authorization

**Unimplemented**

We’re waiting for GitHub to support client-side PKCE authentication for single-page apps. It was [planned for Q4 2025](https://github.com/github/roadmap/issues/1153), but GitHub has [put the project on hold](https://github.com/orgs/community/discussions/15752). We can’t release this feature until GitHub provides this support. In the meantime, please use the other authentication methods described in this document.

#### Sveltia CMS Additions

If your editors don’t have GitHub accounts, use [Sveltia CMS Additions](https://sveltiacms.app/docs/additions), a free service you deploy to Cloudflare Workers. People sign in with a username and password it manages, and get a GitHub token limited to your repository and to their role. It also adds entry locks, comments and shared credentials.

It’s set up with `auth_type: additions` and the service’s URL as `base_url`. See [Setting Up Sveltia CMS Additions](https://sveltiacms.app/docs/additions/setup) for details.

#### Authorization Code Flow

The authorization code flow requires you to register a GitHub App or an OAuth app on GitHub and deploy an OAuth client server to handle the authentication process.

There are multiple options for the OAuth client, including our own Sveltia CMS Authenticator, third-party OAuth clients made for Netlify/Decap CMS or using Netlify as an OAuth provider.

##### Using Sveltia CMS Authenticator

We provide our own OAuth client called [Sveltia CMS Authenticator](https://github.com/sveltia/sveltia-cms-auth) that you can deploy on Cloudflare Workers. It works with a [GitHub App](https://docs.github.com/en/apps/creating-github-apps/about-creating-github-apps/about-creating-github-apps), which only gets access to the repositories it’s installed on, with the permissions it needs. Users therefore don’t have to grant access to all of their repositories, including private ones, as they do with an OAuth app. Expired access tokens are renewed automatically. Note that [Open Authoring](https://sveltiacms.app/docs/workflows/open) isn’t supported with a GitHub App.

Follow the instructions in the repository to register a GitHub App, deploy the authenticator and update your CMS configuration file to include the `base_url` option pointing to your authenticator URL:

```yaml YAML
backend:
  name: github
  repo: owner/repo
  base_url: YOUR_CLIENT_URL # URL of your OAuth client
```

```toml TOML
[backend]
name = "github"
repo = "owner/repo"
base_url = "YOUR_CLIENT_URL"
```

```json JSON
{
  "backend": {
    "name": "github",
    "repo": "owner/repo",
    "base_url": "YOUR_CLIENT_URL"
  }
}
```

```js JavaScript
{
  backend: {
    name: "github",
    repo: "owner/repo",
    base_url: "YOUR_CLIENT_URL",
  },
}
```

##### Using Third-Party OAuth Client

You can also use [third-party OAuth clients](https://decapcms.org/docs/external-oauth-clients/) made for Netlify/Decap CMS. These clients support various languages and hosting services, and they should work with Sveltia CMS as well without any modifications.

The setup process is similar to using Sveltia CMS Authenticator. You need to register a new OAuth app on GitHub and configure the third-party client with the app credentials. Then, update your CMS configuration to include the `base_url` option pointing to your OAuth client URL, like in the example above.

If the client serves the authorization page at a path other than `/auth`, also set the [`auth_endpoint`](https://sveltiacms.app/docs/backends#oauth-endpoint) option. If the client checks the site domain, you may need to set the [`site_domain`](https://sveltiacms.app/docs/backends#site-domain) option as well.

**Disclaimer**

Third-party clients are not reviewed or maintained by the Sveltia CMS team. Use them at your own risk. Some clients may not be compatible with Sveltia CMS.

##### Using Netlify

For backward compatibility with Netlify CMS, Sveltia CMS supports the authorization code flow using Netlify as an OAuth client. It’s the default authentication method if you don’t configure authentication explicitly, and you don’t need to set up a backend server yourself.

If your site is hosted on Netlify, you don’t need to install Sveltia CMS Authenticator or any other OAuth client. Instead, register a new OAuth app on GitHub and link it to your Netlify site. Here’s how:

1. Open the [Register a new OAuth app page](https://github.com/settings/applications/new) on GitHub. To create the app under an organization instead of your personal account, go to the organization’s **Settings** > **Developer settings** > **OAuth Apps**.
1. Fill in the **Application name** and **Homepage URL** with anything you like, such as your site name and URL.
1. Set the **Authorization callback URL** to `https://api.netlify.com/auth/done`.
1. Click **Register application**.
1. Copy the **Client ID**, then click **Generate a new client secret** and copy the **Client Secret**. The secret won’t be shown again.
1. Open the Netlify dashboard for your site and go to **Project configuration** > **Security** > **OAuth**. Note that this is not the **Identity** section, which is only used for Git Gateway and Netlify Identity.
1. Under **Authentication Providers**, click **Install Provider**, select **GitHub**, enter the Client ID and Client Secret, and save.

No configuration changes are needed in Sveltia CMS. Just make sure `base_url` is not set in your configuration file, so the CMS uses Netlify as the OAuth client. See Netlify’s [official guide](https://docs.netlify.com/manage/security/secure-access-to-sites/oauth-provider-tokens/) for more details.

Netlify identifies the site by its domain. If the CMS is served from a domain other than the one of your Netlify site, set the [`site_domain`](https://sveltiacms.app/docs/backends#site-domain) option.

**Disclaimer**

We are not affiliated with Netlify and do not endorse or maintain this authentication method. We only provide it to ensure backward compatibility with Netlify CMS.

### Features

#### Git LFS

Git Large File Storage (LFS) is not supported in the GitHub backend at this time due to the API limitations. We plan to explore possible solutions in the future.

#### GraphQL

GraphQL support is enabled for GitHub repositories. Sveltia CMS uses the GitHub GraphQL API to interact with the repository, which provides better performance and flexibility compared to the REST API. No additional configuration is needed to enable GraphQL support.

#### Commit Signing

When you commit changes to your GitHub repository through Sveltia CMS, the commits are automatically GPG-signed and [marked as verified](https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification). This ensures the authenticity and integrity of the commits, providing an additional layer of security for your content management workflow. No additional configuration is needed to enable commit signing.

#### Service Status Checking

Service status checking is available for GitHub repositories, unless you’re using a GitHub Enterprise instance. Sveltia CMS periodically checks the [status of the GitHub service](https://www.githubstatus.com/) to ensure that it is operational. If any incidents are detected, a notification banner will be displayed in the CMS UI to inform users of potential issues that may affect their workflow.

### Workflows

All [content management workflows](https://sveltiacms.app/docs/workflows) are supported with the GitHub backend:

- [Local Development Workflow](https://sveltiacms.app/docs/workflows/local)
- [Simple Workflow](https://sveltiacms.app/docs/workflows/simple)
- [Preview Workflow](https://sveltiacms.app/docs/workflows/preview)
- [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial)
- [Open Authoring](https://sveltiacms.app/docs/workflows/open)

### Deployment

[GitHub Actions](https://github.com/features/actions) is a great choice for deploying Sveltia CMS sites hosted on GitHub. [GitHub Pages](https://sveltiacms.app/docs/deployments/github-pages) is free for public repositories and easy to set up.

There are also other deployment options, including [Cloudflare](https://sveltiacms.app/docs/deployments/cloudflare), [Netlify](https://sveltiacms.app/docs/deployments/netlify) and [Vercel](https://sveltiacms.app/docs/deployments/vercel). They provide seamless integration with GitHub repositories and support automatic deployments on push, with additional benefits like serverless functions, storage and AI integrations.

See the [hosting guides](https://sveltiacms.app/docs/deployments#hosting-guides) for a comparison and step-by-step instructions.

Source: https://sveltiacms.app/docs/backends/github

---

## GitLab Backend

GitLab is a popular Git hosting service that offers a wide range of features for developers and teams. Sveltia CMS provides robust support for GitLab repositories, allowing editors to manage content seamlessly.

### Requirements

- GitLab 16.3 or later.
- A GitLab account.
- A GitLab repository to store the content.
- The Developer role or higher on the project, like Netlify/Decap CMS requires. The role can come from project membership, a parent group or a group invited to the project or to a parent group. Users with the Guest or Reporter role can’t sign in.
- Sveltia CMS installed in your project.

If the configured branch is [protected](https://docs.gitlab.com/user/project/repository/branches/protected/) and doesn’t allow a user to push, e.g. when only Maintainers can push to it:

- Collections using the [Simple Workflow](https://sveltiacms.app/docs/workflows/simple) and the [Asset Library](https://sveltiacms.app/docs/ui/asset-library) are read-only for that user, because they commit to the branch directly.
- Collections using the [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial) still work, because they commit to branches of their own. However, the Publish button is only shown to users who can merge the entry’s merge request.

#### CSP

If your site uses a Content Security Policy (CSP), you may need to update it to allow requests to GitLab. See the [CSP documentation](https://sveltiacms.app/docs/security/csp) for more details.

### Configuration

The base configuration for the GitLab backend is straightforward. You need to specify the `name` of the backend as `gitlab` and provide the `repo` option with the format `owner/repo`, where `owner` is your GitLab username or organization name, and `repo` is the repository name.

```yaml YAML
backend:
  name: gitlab
  repo: user/repo
```

```toml TOML
[backend]
name = "gitlab"
repo = "user/repo"
```

```json JSON
{
  "backend": {
    "name": "gitlab",
    "repo": "user/repo"
  }
}
```

```js JavaScript
{
  backend: {
    name: "gitlab",
    repo: "user/repo",
  },
}
```

If you use subgroups, include them in the `owner` part, e.g. `group/subgroup/repo`.

#### Self-Hosted GitLab Instances

By default, Sveltia CMS uses the public GitLab instance at `https://gitlab.com`. If you use a self-hosted GitLab instance, you need to set the `base_url` and `api_root` options in your backend configuration to point to your GitLab server URL.

```yaml YAML
backend:
  name: gitlab
  repo: owner/repo
  base_url: https://gitlab.example.com
  api_root: https://gitlab.example.com/api/v4
```

```toml TOML
[backend]
name = "gitlab"
repo = "owner/repo"
base_url = "https://gitlab.example.com"
api_root = "https://gitlab.example.com/api/v4"
```

```json JSON
{
  "backend": {
    "name": "gitlab",
    "repo": "owner/repo",
    "base_url": "https://gitlab.example.com",
    "api_root": "https://gitlab.example.com/api/v4"
  }
}
```

```js JavaScript
{
  backend: {
    name: "gitlab",
    repo: "owner/repo",
    base_url: "https://gitlab.example.com",
    api_root: "https://gitlab.example.com/api/v4",
  },
}
```

The API version for GitLab is `v4`, so make sure to include `/api/v4` in the `api_root` option.

Sveltia CMS uses the GitLab GraphQL API where possible. Its endpoint is inferred from the `api_root` option by replacing the `/api/v4` part with `/api/graphql`, e.g. `https://gitlab.example.com/api/graphql`. If your instance’s GraphQL endpoint is at a different URL, set it with the `graphql_api_root` option.

The `base_url` option points to your GitLab server only when you use [PKCE authorization](#pkce-authorization). In that case, the OAuth authorization URL is made of `base_url` and the `auth_endpoint` option, which defaults to `oauth/authorize`.

- The `base_url` is not inferred from `api_root`, so you must set it for a self-hosted instance. Otherwise, it defaults to `https://gitlab.com`.
- If your instance is served under a subpath, include the subpath in `base_url` rather than `auth_endpoint`.

With the [authorization code flow](#authorization-code-flow), `base_url` is the URL of your OAuth client instead. The client must be configured to use your GitLab server. See [OAuth Endpoint](https://sveltiacms.app/docs/backends#oauth-endpoint) for details.

### Authentication

There are multiple ways to authenticate with GitLab when using Sveltia CMS. You can choose the method that best fits your needs. Using an access token is the simplest way to get started. If your CMS instance is used by multiple users or non-technical users, PKCE authorization is recommended, because it’s more user-friendly and secure.

**Tip**

If you plan to only [work with your local repository](https://sveltiacms.app/docs/workflows/local), you don’t need to set up authentication.

**Breaking change from Netlify/Decap CMS**

The deprecated client-side implicit grant flow for the GitLab backend is not supported in Sveltia CMS. It was [removed from GitLab 15.0](https://gitlab.com/gitlab-org/gitlab/-/issues/344609) in May 2022. Use PKCE authorization instead.

#### Access Token (Quick Start)

If you or a small team of developers are the only users of your CMS instance, you can use a [personal access token](https://docs.gitlab.com/user/profile/personal_access_tokens/) (PAT) for authentication. This method is straightforward and doesn’t require setting up an OAuth app or updating the CMS configuration.

Click the “Sign In with Token” button on the login screen. The prompt dialog provides a link to the token generation page on GitLab with the required scopes pre-selected. Generate a new token, copy it to the clipboard and paste it into the prompt dialog to sign in. The token will be stored in the browser’s local storage and used for subsequent API requests.

**Fine-grained tokens not supported yet**

GitLab’s [fine-grained personal access tokens](https://docs.gitlab.com/auth/tokens/fine_grained_access_tokens/) don’t work with Sveltia CMS yet. They can’t read the project permissions the CMS checks when you sign in, because GitLab hasn’t finished adding fine-grained token support to its GraphQL API. Use a legacy token instead. See [this discussion](https://github.com/sveltia/sveltia-cms/discussions/1121) for details.

You can [disable token authentication](https://sveltiacms.app/docs/backends#authentication-methods) if needed.

#### PKCE Authorization

To use PKCE authorization with Sveltia CMS, you need to register a new OAuth app on GitLab and update your Sveltia CMS configuration file accordingly. Here’s how:

1. Follow the instructions in the [GitLab documentation](https://docs.gitlab.com/integration/oauth_provider/) to create a new OAuth application.
1. Set the **Redirect URI** to your CMS admin URL, e.g. `https://your-domain.com/admin/`.
1. Uncheck the **Confidential** option.
1. Select the `api` scope.
1. Copy the Client ID of your registered OAuth app.

Then, update your Sveltia CMS configuration file to include the `auth_type` and `app_id` options:

```yaml YAML
backend:
  name: gitlab
  repo: owner/repo
  auth_type: pkce
  app_id: YOUR_CLIENT_ID
```

```toml TOML
[backend]
name = "gitlab"
repo = "owner/repo"
auth_type = "pkce"
app_id = "YOUR_CLIENT_ID"
```

```json JSON
{
  "backend": {
    "name": "gitlab",
    "repo": "owner/repo",
    "auth_type": "pkce",
    "app_id": "YOUR_CLIENT_ID"
  }
}
```

```js JavaScript
{
  backend: {
    name: "gitlab",
    repo: "owner/repo",
    auth_type: "pkce",
    app_id: "YOUR_CLIENT_ID",
  },
}
```

Users’ OAuth tokens will be automatically renewed as needed, so there’s no need to worry about token expiration.

#### Sveltia CMS Additions

If your editors don’t have GitLab accounts, use [Sveltia CMS Additions](https://sveltiacms.app/docs/additions), a free service you deploy to Cloudflare Workers. People sign in with a username and password it manages, and get one of two access tokens you give the service, depending on their role. It also adds entry locks, comments and shared credentials.

It’s set up with `auth_type: additions` and the service’s URL as `base_url`, with `api_root` pointing at a self-managed instance. See [Setting Up Sveltia CMS Additions](https://sveltiacms.app/docs/additions/setup) and [Preparing GitLab](https://sveltiacms.app/docs/additions/setup/git-hosts#gitlab) for details.

#### Authorization Code Flow (Legacy)

PKCE authorization is the recommended way to authenticate with GitLab. However, if you need to use the authorization code flow for some reason, you can follow the instructions below. This method requires a backend server to keep the client secret safe.

You can use a third-party OAuth client made for Netlify/Decap CMS or use Netlify as an OAuth provider. [Sveltia CMS Authenticator](https://github.com/sveltia/sveltia-cms-auth) no longer supports GitLab, as PKCE authorization makes it unnecessary.

##### Using Third-Party OAuth Client

You can use [third-party OAuth clients](https://decapcms.org/docs/external-oauth-clients/) made for Netlify/Decap CMS. These clients support various languages and hosting services, and they should work with Sveltia CMS as well without any modifications.

Register a new OAuth app on GitLab and configure the client with the app credentials. Then, update your CMS configuration file to include the `base_url` option pointing to your OAuth client URL:

```yaml YAML
backend:
  name: gitlab
  repo: owner/repo
  base_url: YOUR_CLIENT_URL
```

```toml TOML
[backend]
name = "gitlab"
repo = "owner/repo"
base_url = "YOUR_CLIENT_URL"
```

```json JSON
{
  "backend": {
    "name": "gitlab",
    "repo": "owner/repo",
    "base_url": "YOUR_CLIENT_URL"
  }
}
```

```js JavaScript
{
  backend: {
    name: "gitlab",
    repo: "owner/repo",
    base_url: "YOUR_CLIENT_URL",
  },
}
```

The authorization URL is `base_url` followed by `/auth` by default, which is what clients made for Netlify/Decap CMS expect. If the client uses a different path, set the [`auth_endpoint`](https://sveltiacms.app/docs/backends#oauth-endpoint) option. If the client checks the site domain, you may need to set the [`site_domain`](https://sveltiacms.app/docs/backends#site-domain) option as well.

**Disclaimer**

Third-party clients are not reviewed or maintained by the Sveltia CMS team. Use them at your own risk. Some clients may not be compatible with Sveltia CMS.

##### Using Netlify

For backward compatibility with Netlify CMS, Sveltia CMS supports the authorization code flow using Netlify as an OAuth client. It’s the default authentication method if you don’t configure authentication explicitly, and you don’t need to set up a backend server yourself.

If your site is hosted on Netlify, you don’t need to install an OAuth client. Instead, register a new OAuth app on GitLab and link it to your Netlify site. Here’s how:

1. Follow the instructions in the [GitLab documentation](https://docs.gitlab.com/integration/oauth_provider/) to create a new OAuth application.
1. Set the **Redirect URI** to `https://api.netlify.com/auth/done`.
1. Select the `api` scope.
1. Open the Netlify dashboard for your site and go to **Project configuration** > **Security** > **OAuth**. Note that this is not the **Identity** section, which is only used for Git Gateway and Netlify Identity.
1. Under **Authentication Providers**, click **Install Provider**, select **GitLab** and [provide the Client ID and Client Secret](https://docs.netlify.com/manage/security/secure-access-to-sites/oauth-provider-tokens/#netlify-ui-settings) of your registered OAuth app.

No changes are needed in Sveltia CMS, as long as `auth_type` and `base_url` are not set in your configuration file.

Netlify identifies the site by its domain. If the CMS is served from a domain other than the one of your Netlify site, set the [`site_domain`](https://sveltiacms.app/docs/backends#site-domain) option.

**Disclaimer**

We are not affiliated with Netlify and do not endorse or maintain this authentication method. We only provide it to ensure backward compatibility with Netlify CMS.

### Features

#### Git LFS

Git Large File Storage (LFS) is supported out of the box in the GitLab backend. Just make sure to [enable LFS](https://docs.gitlab.com/topics/git/lfs/) in your GitLab repository settings.

#### GraphQL

GraphQL support is enabled for GitLab repositories. Sveltia CMS uses the GitLab GraphQL API to interact with the repository, which provides better performance and flexibility compared to the REST API. No additional configuration is needed to enable GraphQL support.

#### Commit Signing

Signed commits are supported in self-hosted GitLab instances but disabled by default. See the [GitLab documentation](https://docs.gitlab.com/user/project/repository/signed_commits/web_commits/) for more details on setting up commit signing.

Signed commits are not supported in the public GitLab instance at `gitlab.com` at this time.

#### Service Status Checking

Service status checking is available for GitLab repositories, unless you’re using a self-hosted GitLab instance. Sveltia CMS periodically checks the [status of the GitLab service](https://status.gitlab.com/) to ensure that it is operational. If any incidents are detected, a notification banner will be displayed in the CMS UI to inform users of potential issues that may affect their workflow.

### Workflows

All [content management workflows](https://sveltiacms.app/docs/workflows) are supported with the GitLab backend:

- [Local Development Workflow](https://sveltiacms.app/docs/workflows/local)
- [Simple Workflow](https://sveltiacms.app/docs/workflows/simple)
- [Preview Workflow](https://sveltiacms.app/docs/workflows/preview)
- [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial)
- [Open Authoring](https://sveltiacms.app/docs/workflows/open)

### Deployment

[GitLab CI/CD](https://docs.gitlab.com/ci/) is a great choice for deploying Sveltia CMS sites hosted on GitLab. [GitLab Pages](https://docs.gitlab.com/user/project/pages/) can be used to host static sites for free.

There are also other deployment options, including [Cloudflare](https://sveltiacms.app/docs/deployments/cloudflare), [Netlify](https://sveltiacms.app/docs/deployments/netlify) and [Vercel](https://sveltiacms.app/docs/deployments/vercel). They provide seamless integration with GitLab repositories and support automatic deployments on push, with additional benefits like serverless functions, storage and AI integrations.

See the [hosting guides](https://sveltiacms.app/docs/deployments#hosting-guides) for a comparison and step-by-step instructions.

Source: https://sveltiacms.app/docs/backends/gitlab

---

## Gitea/Forgejo Backend

Gitea and its fork Forgejo are lightweight, self-hosted Git services that are easy to set up and use. Sveltia CMS offers comprehensive support for Gitea/Forgejo repositories, enabling efficient content management.

### Requirements

- Gitea 1.24 or later, or Forgejo 12.0 or later.
- A Gitea or Forgejo account.
- A Gitea or Forgejo repository to store the content.
- Write access to the repository. Users with read-only access can’t sign in, unless [Open Authoring](https://sveltiacms.app/docs/workflows/open) is enabled, which lets them contribute from a fork.
- Sveltia CMS installed in your project.

If the configured branch is [protected](https://docs.gitea.com/usage/access-control/protected-branches) and doesn’t allow a user to push:

- Collections using the [Simple Workflow](https://sveltiacms.app/docs/workflows/simple) and the [Asset Library](https://sveltiacms.app/docs/ui/asset-library) are read-only for that user, because they commit to the branch directly.
- Collections using the [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial) still work, because they commit to branches of their own. However, the Publish button is only shown to users who are allowed to merge into the branch.

**Breaking change from Netlify/Decap CMS**

Sveltia CMS requires newer versions of Gitea/Forgejo than Netlify/Decap CMS did to leverage enhanced, high-performance API capabilities. For security reasons, it’s recommended to use the latest stable versions of Gitea/Forgejo.

#### CSP

If your site uses a Content Security Policy (CSP), you may need to update it to allow requests to Gitea or Forgejo. See the [CSP documentation](https://sveltiacms.app/docs/security/csp) for more details.

#### CORS

In your Gitea or Forgejo instance, you may need to enable Cross-Origin Resource Sharing (CORS) to allow the Sveltia CMS admin interface to communicate with the backend API. Refer to the [Gitea](https://docs.gitea.com/administration/config-cheat-sheet#cors-cors) or [Forgejo](https://forgejo.org/docs/latest/admin/config-cheat-sheet/#cors-cors) documentation for instructions on how to configure CORS.

### Configuration

The base configuration for the Gitea/Forgejo backend is straightforward. You need to specify the `name` of the backend as `gitea` (or [`forgejo`](#forgejo-backend-name)) and provide the `repo` option with the format `owner/repo`, where `owner` is your Gitea/Forgejo username or organization name, and `repo` is the repository name.

```yaml YAML
backend:
  name: gitea
  repo: user/repo
```

```toml TOML
[backend]
name = "gitea"
repo = "user/repo"
```

```json JSON
{
  "backend": {
    "name": "gitea",
    "repo": "user/repo"
  }
}
```

```js JavaScript
{
  backend: {
    name: "gitea",
    repo: "user/repo",
  },
}
```

#### Instance URL

By default, Sveltia CMS uses the public Gitea instance at `https://gitea.com`. If you use a self-hosted Gitea or Forgejo instance or a hosting service like [Codeberg](https://codeberg.org/), you need to set the `base_url` and `api_root` options in your backend configuration to point to your server URL.

```yaml YAML
backend:
  name: gitea
  repo: owner/repo
  base_url: https://gitea.example.com
  api_root: https://gitea.example.com/api/v1
```

```toml TOML
[backend]
name = "gitea"
repo = "owner/repo"
base_url = "https://gitea.example.com"
api_root = "https://gitea.example.com/api/v1"
```

```json JSON
{
  "backend": {
    "name": "gitea",
    "repo": "owner/repo",
    "base_url": "https://gitea.example.com",
    "api_root": "https://gitea.example.com/api/v1"
  }
}
```

```js JavaScript
{
  backend: {
    name: "gitea",
    repo: "owner/repo",
    base_url: "https://gitea.example.com",
    api_root: "https://gitea.example.com/api/v1",
  },
}
```

For Codeberg, use the following settings:

```yaml YAML
backend:
  name: gitea
  repo: owner/repo
  base_url: https://codeberg.org
  api_root: https://codeberg.org/api/v1
```

```toml TOML
[backend]
name = "gitea"
repo = "owner/repo"
base_url = "https://codeberg.org"
api_root = "https://codeberg.org/api/v1"
```

```json JSON
{
  "backend": {
    "name": "gitea",
    "repo": "owner/repo",
    "base_url": "https://codeberg.org",
    "api_root": "https://codeberg.org/api/v1"
  }
}
```

```js JavaScript
{
  backend: {
    name: "gitea",
    repo: "owner/repo",
    base_url: "https://codeberg.org",
    api_root: "https://codeberg.org/api/v1",
  },
}
```

The API version for Gitea/Forgejo is `v1`, so make sure to include `/api/v1` in the `api_root` option.

The `base_url` option is the URL of your Gitea/Forgejo instance, including the subpath if it’s served under one. This is because OAuth sign-in on the Gitea/Forgejo backend always uses [PKCE authorization](#pkce-authorization) without an OAuth client. With the `gitea` backend name, the `base_url` is not inferred from `api_root`, so you have to set both options. The [`forgejo` backend name](#forgejo-backend-name) infers it instead.

The OAuth authorization URL is made of `base_url` and the `auth_endpoint` option, which defaults to `login/oauth/authorize`. You don’t need to set `auth_endpoint` unless your instance uses a different path. Note that it must be a path, not a full URL like the one shown in the Decap CMS documentation. See [OAuth Endpoint](https://sveltiacms.app/docs/backends#oauth-endpoint) for details.

**Breaking change from Netlify/Decap CMS**

In Netlify/Decap CMS, the default origin of the `base_url` and `api_root` backend options is set to `https://try.gitea.io` (test instance). In Sveltia CMS, we changed it to `https://gitea.com` (public free service). In most cases, anyway, you need to set these options explicitly to point to your own Gitea/Forgejo instance.

#### Forgejo Backend Name

Decap CMS 3.15 added a separate `forgejo` backend. Sveltia CMS accepts that name too, so a Decap CMS configuration for Forgejo or Codeberg works unchanged. It uses the same Gitea/Forgejo backend, with every feature on this page, but the instance URL options work differently:

- `api_root` is required, because there’s no default instance.
- `base_url` is optional. It defaults to `api_root` without the `/api/v1` path, e.g. `https://codeberg.org`, so you only need one URL.

```yaml YAML
backend:
  name: forgejo
  repo: owner/repo
  api_root: https://codeberg.org/api/v1
```

```toml TOML
[backend]
name = "forgejo"
repo = "owner/repo"
api_root = "https://codeberg.org/api/v1"
```

```json JSON
{
  "backend": {
    "name": "forgejo",
    "repo": "owner/repo",
    "api_root": "https://codeberg.org/api/v1"
  }
}
```

```js JavaScript
{
  backend: {
    name: "forgejo",
    repo: "owner/repo",
    api_root: "https://codeberg.org/api/v1",
  },
}
```

Unlike Decap CMS, which defaults the `branch` option to `main` with this backend name, Sveltia CMS uses the repository’s default branch when `branch` is omitted, the same as with the `gitea` name.

### Authentication

**Tip**

If you plan to only [work with your local repository](https://sveltiacms.app/docs/workflows/local), you don’t need to set up authentication.

#### Access Token (Quick Start)

If you or a small team of developers are the only users of your CMS instance, you can use an access token for authentication. This method is straightforward and doesn’t require setting up an OAuth app or updating the CMS configuration.

Click the “Sign In with Token” button on the login screen. The prompt dialog provides a link to the token generation page on Gitea/Forgejo with the required scopes pre-selected. Generate a new token, copy it to the clipboard and paste it into the prompt dialog to sign in. The token will be stored in the browser’s local storage and used for subsequent API requests.

The scopes depend on your configuration:

- `read:repository`, `write:repository` and `read:user` are always requested.
- `read:issue` and `write:issue` are added when the [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial) is enabled. The workflow labels its pull requests, and labels live under the issue scope.

If you turn the workflow on after generating a token, generate a new one. Otherwise, saving an entry fails with a permission error.

You can [disable token authentication](https://sveltiacms.app/docs/backends#authentication-methods) if needed.

#### Sveltia CMS Additions

If your editors don’t have accounts on your instance, use [Sveltia CMS Additions](https://sveltiacms.app/docs/additions), a free service you deploy to Cloudflare Workers. People sign in with a username and password it manages, and get a token of one of two bot accounts you give the service, depending on their role. It also adds entry locks, comments and shared credentials.

It’s set up with `auth_type: additions`, the service’s URL as `base_url`, and `api_root` pointing at your instance. Use the `forgejo` backend name for Forgejo, including Codeberg, so the tokens are limited to the repository, which takes Forgejo 15 or later. See [Setting Up Sveltia CMS Additions](https://sveltiacms.app/docs/additions/setup) and [Preparing Gitea or Forgejo](https://sveltiacms.app/docs/additions/setup/git-hosts#gitea-or-forgejo) for details.

#### PKCE Authorization

To use PKCE authorization with Sveltia CMS, you need to register a new OAuth app on Gitea/Forgejo and update your Sveltia CMS configuration file accordingly. Here’s how:

1. Follow the instructions in the [Gitea](https://docs.gitea.com/development/oauth2-provider) or [Forgejo](https://forgejo.org/docs/latest/user/oauth2-provider/) documentation to create a new OAuth application.
1. Set the **Redirect URI** to your CMS admin URL, e.g. `https://your-domain.com/admin/`.
1. Uncheck the **Confidential** option.
1. Copy the Client ID of your registered OAuth app.

Then, update your Sveltia CMS configuration file to include the `app_id` option with your Client ID:

```yaml YAML
backend:
  name: gitea
  repo: owner/repo
  app_id: YOUR_CLIENT_ID
```

```toml TOML
[backend]
name = "gitea"
repo = "owner/repo"
app_id = "YOUR_CLIENT_ID"
```

```json JSON
{
  "backend": {
    "name": "gitea",
    "repo": "owner/repo",
    "app_id": "YOUR_CLIENT_ID"
  }
}
```

```js JavaScript
{
  backend: {
    name: "gitea",
    repo: "owner/repo",
    app_id: "YOUR_CLIENT_ID",
  },
}
```

Users’ OAuth tokens will be automatically renewed as needed, so there’s no need to worry about token expiration.

### Features

#### Git LFS

Git Large File Storage (LFS) is supported out of the box in the Gitea/Forgejo backend. Just make sure to enable LFS in your repository settings. For more information, refer to the official documentation for [Gitea](https://docs.gitea.com/administration/git-lfs-setup) or [Forgejo](https://forgejo.org/docs/latest/admin/setup/storage/).

#### GraphQL

GraphQL support is not available for Gitea/Forgejo repositories. Sveltia CMS uses the REST API to interact with Gitea/Forgejo.

#### Commit Signing

Commit signing is supported in Gitea/Forgejo repositories, but you may need to configure it on your server. Please refer to the [Gitea](https://docs.gitea.com/administration/signing) or [Forgejo](https://forgejo.org/docs/latest/admin/advanced/signing/) documentation for more details on setting up commit signing.

#### Service Status Checking

Service status checking is not available for Gitea/Forgejo repositories. If you are experiencing issues connecting to your Gitea/Forgejo instance, please verify the server status manually.

### Workflows

All [content management workflows](https://sveltiacms.app/docs/workflows) are supported with the Gitea/Forgejo backend:

- [Local Development Workflow](https://sveltiacms.app/docs/workflows/local)
- [Simple Workflow](https://sveltiacms.app/docs/workflows/simple)
- [Preview Workflow](https://sveltiacms.app/docs/workflows/preview)
- [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial)
- [Open Authoring](https://sveltiacms.app/docs/workflows/open)

### Deployment

Both Gitea and Forgejo support CI/CD pipelines that can be used to automate the deployment of your site whenever content is updated through Sveltia CMS. You can set up workflows to build and deploy your static site generator (SSG) whenever changes are pushed to the repository.

- [Gitea Actions](https://docs.gitea.com/usage/actions/overview)
- [Forgejo Actions](https://forgejo.org/docs/latest/user/actions/reference/)

Entries can link to the [deploy preview](https://sveltiacms.app/docs/deployments/previews) built for their pull request, and report whether the build has finished, when the workflow posts the preview address as a commit status. See [Reporting a Preview from Gitea/Forgejo Actions](https://sveltiacms.app/docs/deployments/previews#gitea-forgejo-actions).

Source: https://sveltiacms.app/docs/backends/gitea-forgejo
