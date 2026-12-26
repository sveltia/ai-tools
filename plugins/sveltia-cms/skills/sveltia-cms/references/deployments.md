# Deployments

CI/CD integration, hosting guides for GitHub Pages, Cloudflare Pages and Workers, Netlify and Vercel with their build settings, sign-in options and pitfalls, plus deploy previews and manual deployments. For OAuth setup, see `backends-git-hosts.md`. For publishing workflows, see `workflows.md` and `workflows-editorial.md`.

Generated from the Sveltia CMS documentation. Do not edit by hand.

## Deployments

Sveltia CMS is a headless CMS, so it doesn’t involve any specific deployment process. The [two required CMS files](https://sveltiacms.app/docs/start#manual-installation), `index.html` and `config.yml`, can be hosted on any web server or static hosting service. This enables the project to be deployed like any other website using any preferred hosting service or platform.

### CI/CD Integration

In most cases, you may want to automatically deploy your website whenever content is saved in your Git repository via Sveltia CMS. This can be achieved by integrating with a [CI/CD](https://en.wikipedia.org/wiki/CI/CD) (Continuous Integration/Continuous Deployment) service that monitors your Git repository for changes and triggers a build and deployment process.

All the supported Git backends offer their own CI/CD solutions or can be easily integrated with popular third-party CI/CD services. Here are some examples:

- Building: [GitHub Actions](https://github.com/features/actions), [GitLab CI/CD](https://docs.gitlab.com/ci/), [Gitea Actions](https://docs.gitea.com/usage/actions/overview), [Forgejo Actions](https://forgejo.org/docs/latest/user/actions/reference/), [Cloudflare Pages](https://pages.cloudflare.com/), [Cloudflare Workers](https://workers.cloudflare.com/), [Netlify](https://www.netlify.com/), [Vercel](https://vercel.com/), [CircleCI](https://circleci.com/), [Travis CI](https://www.travis-ci.com/), [Jenkins](https://www.jenkins.io/), etc.
- Hosting: [GitHub Pages](https://docs.github.com/en/pages), [GitLab Pages](https://docs.gitlab.com/user/project/pages/), [Cloudflare Pages](https://pages.cloudflare.com/), [Cloudflare Workers](https://workers.cloudflare.com/), [Netlify](https://www.netlify.com/), [Vercel](https://vercel.com/), [Amazon EC2](https://aws.amazon.com/ec2/), [Firebase Hosting](https://firebase.google.com/products/hosting), [DigitalOcean Droplets](https://www.digitalocean.com/products/droplets), etc.

Your choice of CI/CD service may depend on factors such as ease of use, pricing, performance and integration with your existing workflow. Some services only host completely static sites, while others can handle dynamic applications as well. For a service not covered by our [hosting guides](#hosting-guides), refer to the provider’s documentation for how to set up the deployment process.

### Hosting Guides

We have step-by-step guides for the most popular hosting services. They cover the build settings, sign-in and deploy previews, along with the pitfalls of each service.

The table shows what works with a repository on GitHub:

| Service | Draft preview links in the CMS | OAuth sign-in with GitHub |
| --- | --- | --- |
| [GitHub Pages](https://sveltiacms.app/docs/deployments/github-pages) | No, live site only | With a separate OAuth client |
| [Cloudflare Pages](https://sveltiacms.app/docs/deployments/cloudflare) | Yes | With a separate OAuth client |
| [Cloudflare Workers](https://sveltiacms.app/docs/deployments/cloudflare) | No, build state only | With a separate OAuth client |
| [Netlify](https://sveltiacms.app/docs/deployments/netlify) | Yes | Built in |
| [Vercel](https://sveltiacms.app/docs/deployments/vercel) | Yes | With a separate OAuth client |

The OAuth client can be our own [Sveltia CMS Authenticator](https://sveltiacms.app/docs/backends/github#using-sveltia-cms-authenticator), which runs on Cloudflare Workers wherever your site is hosted. You don’t need one if you sign in with an [access token](https://sveltiacms.app/docs/backends/github#access-token) or use [Sveltia CMS Additions](https://sveltiacms.app/docs/additions).

### Deploy Previews

A connected CI/CD provider does more than publish your site: it reports each build back to your Git repository, and Sveltia CMS reads those reports. Editors get a link straight to the page they just worked on and can see whether the build carrying their change has finished.

This works in both production workflows. With [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial), an unpublished entry links to the preview built for its pull request, so a draft can be reviewed before it goes live. With [Simple Workflow](https://sveltiacms.app/docs/workflows/simple), the entry links to the live site and the CMS reports whether the latest build is done.

Nothing needs to be turned on. Set a [`preview_path`](https://sveltiacms.app/docs/collections/entries/previews#preview-paths) on the collections you want entry links for. Without it, only the root of a deploy preview is linked.

See [Deploy Previews](https://sveltiacms.app/docs/deployments/previews) for which providers are recognized and how the links behave while a build is running.

### Manual Deployments

With a CI/CD provider connected, each change saved in the CMS triggers a build by default. If you’d rather save several changes and deploy them together, or you’re reaching your provider’s build limits, set the `skip_ci` backend option to skip automatic deployments. You can then start one with the **Publish Changes** button when you’re ready. See [Manual Deployments](https://sveltiacms.app/docs/deployments/manual) for the setup.

### Rebuilding on Future Dates

If your site builder leaves out entries dated in the future, e.g. Hugo and Jekyll by default, the site has to be rebuilt when such an entry’s date comes for it to appear. With [Sveltia CMS Additions](https://sveltiacms.app/docs/additions), the `rebuild_on_future_dates` backend option does this for you with the shared deploy hook. See [Rebuilding on Future Dates](https://sveltiacms.app/docs/additions/scheduling#rebuilding-on-future-dates).

Source: https://sveltiacms.app/docs/deployments

---

## Deploying to GitHub Pages

[GitHub Pages](https://docs.github.com/en/pages) hosts a static site straight from its GitHub repository, so you don’t need an account with another service. This guide takes a site that already has the [CMS files](https://sveltiacms.app/docs/start#manual-installation) in place and puts it online.

### Requirements

- A GitHub repository with your site and the [GitHub backend](https://sveltiacms.app/docs/backends/github) configured.
- A public repository, or a paid GitHub plan that supports Pages for private ones. See [GitHub’s plans](https://docs.github.com/en/get-started/learning-about-github/githubs-plans).

**The site is public**

A site on GitHub Pages is publicly available even if its repository is private. That includes the CMS configuration file. Private sites need GitHub Enterprise Cloud.

### Deploying the Site

#### With a Build Step

Use GitHub Actions if a framework or static site generator builds your site.

1. In your repository on GitHub, open **Settings** > **Pages**.
1. Under **Build and deployment**, set **Source** to **GitHub Actions**.
1. Add a workflow file to the repository. The following example builds a Node.js project with npm. Change the build steps for your tool, and replace `dist` with your build output folder:

   ```yaml .github/workflows/deploy.yml
   name: Deploy to GitHub Pages

   on:
     push:
       branches: [main]
     # Run when Publish Changes is clicked in the CMS
     repository_dispatch:
       types: [sveltia-cms-publish]
     # Run manually from the Actions tab
     workflow_dispatch:

   permissions:
     contents: read
     pages: write
     id-token: write

   concurrency:
     group: pages
     cancel-in-progress: false

   jobs:
     build:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v7
         - uses: actions/setup-node@v7
           with:
             node-version: 24
             cache: npm
         - run: npm ci
         - run: npm run build
         - uses: actions/configure-pages@v6
         - uses: actions/upload-pages-artifact@v5
           with:
             path: dist

     deploy:
       needs: build
       runs-on: ubuntu-latest
       environment:
         name: github-pages
         url: ${{ steps.deployment.outputs.page_url }}
       steps:
         - id: deployment
           uses: actions/deploy-pages@v5
   ```

1. Push the file. The **Actions** tab shows the progress, and the site’s URL appears in **Settings** > **Pages** when it’s done.
1. Open `/admin/` on the deployed site. If you get a 404 error, check that the `admin` folder is in the build output.

Every change saved in the CMS is a commit to your repository, so it runs the same workflow.

#### Without a Build Step

A plain HTML site can be published directly from a branch.

1. Open **Settings** > **Pages** in your repository.
1. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
1. Select the branch and folder, then click **Save**.

GitHub runs [Jekyll](https://sveltiacms.app/docs/frameworks/jekyll) on the files by default. If your site doesn’t use Jekyll, add an empty file named `.nojekyll` to the root of the published folder to turn it off.

### Serving from a Subfolder

The URL of your site depends on the name of the repository:

| Repository | URL |
| --- | --- |
| `owner.github.io` | `https://owner.github.io/` |
| Any other name, e.g. `my-site` | `https://owner.github.io/my-site/` |
| Any name, with a [custom domain](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site) | `https://www.example.com/` |

In the second case, the site is in a subfolder and the CMS is at `https://owner.github.io/my-site/admin/`. Set the base path in your framework, and add the subfolder to these CMS options:

- `site_url`, which the link to the live site opens
- `public_folder`, so uploaded images have the right path in your content
- `preview_path`, so entries link to the right page

The last two need the subfolder because the CMS only takes the origin, e.g. `https://owner.github.io`, from `site_url` when it builds the URL of an image or entry.

```yaml YAML
site_url: https://owner.github.io/my-site/
media_folder: public/images
public_folder: /my-site/images
collections:
  - name: posts
    label: Posts
    folder: content/posts
    preview_path: my-site/posts/{{slug}}
    fields:
      - { name: title, label: Title }
      - { name: body, label: Body, widget: markdown }
```

```toml TOML
site_url = "https://owner.github.io/my-site/"
media_folder = "public/images"
public_folder = "/my-site/images"

[[collections]]
name = "posts"
label = "Posts"
folder = "content/posts"
preview_path = "my-site/posts/{{slug}}"

[[collections.fields]]
name = "title"
label = "Title"

[[collections.fields]]
name = "body"
label = "Body"
widget = "markdown"
```

```json JSON
{
  "site_url": "https://owner.github.io/my-site/",
  "media_folder": "public/images",
  "public_folder": "/my-site/images",
  "collections": [
    {
      "name": "posts",
      "label": "Posts",
      "folder": "content/posts",
      "preview_path": "my-site/posts/{{slug}}",
      "fields": [
        { "name": "title", "label": "Title" },
        { "name": "body", "label": "Body", "widget": "markdown" }
      ]
    }
  ]
}
```

```js JavaScript
{
  site_url: "https://owner.github.io/my-site/",
  media_folder: "public/images",
  public_folder: "/my-site/images",
  collections: [
    {
      name: "posts",
      label: "Posts",
      folder: "content/posts",
      preview_path: "my-site/posts/{{slug}}",
      fields: [
        { name: "title", label: "Title" },
        { name: "body", label: "Body", widget: "markdown" },
      ],
    },
  ],
}
```

If your framework adds the base path to image URLs when it renders a page, leave the subfolder out of `public_folder`, or it will be added twice.

With a custom domain, none of this is needed.

### Signing In

GitHub Pages only serves files, so it can’t handle sign-in for the CMS. Choose one of these:

- **Only you or a few developers:** Sign in with an [access token](https://sveltiacms.app/docs/backends/github#access-token). Nothing has to be set up.
- **Editors with GitHub accounts:** Deploy [Sveltia CMS Authenticator](https://sveltiacms.app/docs/backends/github#using-sveltia-cms-authenticator) and set its URL as `base_url`.
- **Editors without GitHub accounts:** Set up [Sveltia CMS Additions](https://sveltiacms.app/docs/additions/setup).

The last two run on Cloudflare Workers, which has a free plan. Your site can stay on GitHub Pages.

### Deploy Previews

GitHub Pages hosts one version of a site and has no public support for pull request previews. With [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial), an unpublished entry therefore has no preview to link to.

Published entries link to the live site, and the CMS shows [whether the latest build has finished](https://sveltiacms.app/docs/deployments/previews#live-site-status), because the workflow above reports a deployment to GitHub.

If your editors need to see drafts on the real site, choose [Cloudflare Pages](https://sveltiacms.app/docs/deployments/cloudflare), [Netlify](https://sveltiacms.app/docs/deployments/netlify) or [Vercel](https://sveltiacms.app/docs/deployments/vercel) instead.

### Manual Deployments

GitHub Actions supports the [`skip_ci`](https://sveltiacms.app/docs/deployments/manual) option. Once it’s set to either value, the **Publish Changes** button appears in the CMS. The example workflow already listens for the button’s `sveltia-cms-publish` event, so you don’t need a deploy hook.

Source: https://sveltiacms.app/docs/deployments/github-pages

---

## Deploying to Cloudflare

Cloudflare has two products that can host your site: [Pages](https://developers.cloudflare.com/pages/) and [Workers](https://developers.cloudflare.com/workers/static-assets/). Both build it from your GitHub or GitLab repository whenever a change is saved in the CMS. This guide takes a site that already has the [CMS files](https://sveltiacms.app/docs/start#manual-installation) in place and puts it online.

### Choosing Between Pages and Workers

Cloudflare recommends Workers for new projects, but Pages is still available. For a site with Sveltia CMS, the main difference is how previews are reported:

| | Pages | Workers |
| --- | --- | --- |
| Build state in the CMS | Yes | Yes |
| Link to the deploy preview in the CMS | Yes, with GitHub | No |
| `[skip ci]` in commit messages | Supported | Not documented |
| Setup | Dashboard only | Dashboard and a configuration file |

- Choose **Pages** if you use [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial) and want each draft to link to its preview.
- Choose **Workers** if you publish straight to the live site, or if you need Cloudflare features that Pages doesn’t have.

### Deploying with Pages

1. In the [Cloudflare dashboard](https://dash.cloudflare.com/), open **Workers & Pages** and click **Create application**.
1. Follow the link to Pages at the bottom of the screen, then select **Import an existing Git repository**.
1. Connect your GitHub or GitLab account, select the repository and click **Begin setup**.
1. Check the **Production branch**. It should be the [branch](https://sveltiacms.app/docs/backends/branches#branch-selection) the CMS saves to.
1. Select a **Framework preset**, or enter the **Build command** and **Build output directory** yourself, e.g. `npm run build` and `dist`. If your site has no build step, leave the command blank and enter the folder that contains your HTML files.
1. Click **Save and Deploy**.
1. Open `/admin/` on the deployed site. If the CMS doesn’t appear, check that the `admin` folder is in the build output.

### Deploying with Workers

1. Add a `wrangler.jsonc` file to the root of your repository. A static site needs no Worker script, only the build output folder:

   ```jsonc wrangler.jsonc
   {
     "name": "my-site",
     "compatibility_date": "2026-12-25",
     "assets": {
       "directory": "./dist",
       "not_found_handling": "404-page"
     }
   }
   ```

   If you use a framework adapter for Cloudflare, follow its documentation instead, as it may need a different configuration.

1. In the [Cloudflare dashboard](https://dash.cloudflare.com/), open **Workers & Pages** and click **Create application**.
1. Select **GitHub** or **GitLab**, then select the repository.
1. Use the same project name as `name` in `wrangler.jsonc`. The build fails if they’re different.
1. Enter the build command, e.g. `npm run build`. Leave the deploy command as `npx wrangler deploy`.
1. Click **Save and Deploy**.
1. Open `/admin/` on the deployed site. If the CMS doesn’t appear, check that the `admin` folder is in the build output.

### Signing In

Hosting your site on Cloudflare doesn’t set up sign-in for the CMS, and you don’t need Netlify for it either. With the GitHub backend, choose one of these:

- **Only you or a few developers:** Sign in with an [access token](https://sveltiacms.app/docs/backends/github#access-token). Nothing has to be set up, but see the [note on fine-grained tokens](#deploy-previews) below.
- **Editors with GitHub accounts:** Deploy [Sveltia CMS Authenticator](https://sveltiacms.app/docs/backends/github#using-sveltia-cms-authenticator) to your Cloudflare account and set its URL as `base_url`.
- **Editors without GitHub accounts:** Deploy [Sveltia CMS Additions](https://sveltiacms.app/docs/additions/setup) to your Cloudflare account.

The authenticator and Additions are separate Workers, so they don’t change how your site is deployed.

With the GitLab backend, [PKCE authorization](https://sveltiacms.app/docs/backends/gitlab#pkce-authorization) needs no extra service.

### Deploy Previews

#### With Pages

Pages builds every branch by default, including the ones Editorial Workflow creates. On GitHub, Sveltia CMS reads the preview address from the check that Cloudflare adds to the commit, so you don’t need a GitHub Actions workflow to turn the check into a commit status.

1. Set a [`preview_path`](https://sveltiacms.app/docs/collections/entries/previews#preview-paths) on each collection, so entries link to their own page rather than the home page.
1. If you’ve limited the preview branches, open your project’s **Settings** > **Build** > **Branch control** and include `cms/*`, which covers the [branches the CMS creates](https://sveltiacms.app/docs/workflows/editorial/branches).

Things to know:

- A GitHub [fine-grained token](https://sveltiacms.app/docs/backends/github#access-token) can’t read checks. Sign in with OAuth or a classic token to see preview links.
- Pages doesn’t build previews for pull requests from forks, so entries proposed through [Open Authoring](https://sveltiacms.app/docs/workflows/open) have no preview.
- Previews are public by default. You can restrict them with Cloudflare Access in the project’s settings.

#### With Workers

To build branches other than the production one, open your Worker’s **Settings** > **Build** > **Branch control** and turn on **Enable Preview Builds**.

Cloudflare posts the preview URL in a comment on the pull request, which the CMS doesn’t read. The CMS shows whether the build has finished, but editors have to open the pull request to find the link. See the [limitations](https://sveltiacms.app/docs/deployments/previews#limitations) for details.

### Manual Deployments

To let editors [deploy when they’re ready](https://sveltiacms.app/docs/deployments/manual), set the [`skip_ci`](https://sveltiacms.app/docs/deployments/manual#skipping-automatic-deployments) option to either value, which adds the **Publish Changes** button. Then create a deploy hook and [enter its URL in the CMS](https://sveltiacms.app/docs/deployments/manual#other-ci-cd-providers):

- **Pages:** **Settings** > **Build** > **Add deploy hook**
- **Workers:** **Settings** > **Builds** > **Deploy Hooks**

Pages skips the build for a commit with the `[skip ci]` prefix, which the option adds. Cloudflare doesn’t document this for Workers, so a change may still be deployed there.

### Troubleshooting

If the admin page stays blank on your own domain, [Rocket Loader](https://sveltiacms.app/docs/troubleshooting#fixing-a-blank-page-caused-by-rocket-loader) may be interfering with the CMS script.

Source: https://sveltiacms.app/docs/deployments/cloudflare

---

## Deploying to Netlify

[Netlify](https://www.netlify.com/) builds and hosts your site from a Git repository, and can also handle GitHub sign-in for the CMS. This guide takes a site that already has the [CMS files](https://sveltiacms.app/docs/start#manual-installation) in place and puts it online.

If you already have a site with Netlify CMS or Decap CMS on Netlify, see the [migration guide](https://sveltiacms.app/docs/migration/netlify-decap-cms) instead.

### Deploying the Site

1. In the [Netlify dashboard](https://app.netlify.com/), select **Add new project** > **Import a Git repository**.
1. Connect your Git provider and select the repository.
1. Check the build settings. Netlify detects many frameworks. Otherwise, enter the build command and publish directory yourself, e.g. `npm run build` and `dist`. If your site has no build step, leave the command blank and enter the folder that contains your HTML files.
1. Click **Publish**.
1. Open `/admin/` on the deployed site. If you get a 404 error, check that the `admin` folder is in the publish directory.

You can keep the build settings in your repository instead of the dashboard:

```toml netlify.toml
[build]
  command = "npm run build"
  publish = "dist"
```

### Signing In

With the GitHub backend, choose one of these:

- **Only you or a few developers:** Sign in with an [access token](https://sveltiacms.app/docs/backends/github#access-token). Nothing has to be set up.
- **Editors with GitHub accounts:** Register an OAuth app on GitHub and [link it to your Netlify site](https://sveltiacms.app/docs/backends/github#using-netlify). You don’t need to deploy anything or set `base_url`. [Sveltia CMS Authenticator](https://sveltiacms.app/docs/backends/github#using-sveltia-cms-authenticator) also works. It uses a GitHub App, which only gets access to the repositories you choose.
- **Editors without GitHub accounts:** Set up [Sveltia CMS Additions](https://sveltiacms.app/docs/additions/setup).

With the GitLab backend, [PKCE authorization](https://sveltiacms.app/docs/backends/gitlab#pkce-authorization) needs no extra service.

**Git Gateway and Netlify Identity**

Sveltia CMS doesn’t support Git Gateway, which Netlify has deprecated, or Netlify Identity. Older tutorials for Netlify CMS often start with them, so skip those steps. If your site uses them already, see [how to migrate](https://sveltiacms.app/docs/migration/netlify-decap-cms).

### Deploy Previews

Netlify builds a [Deploy Preview](https://docs.netlify.com/deploy/deploy-types/deploy-previews/) for every pull request by default, and Sveltia CMS reads its address from the commit status. With [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial), each draft links to its preview.

Set a [`preview_path`](https://sveltiacms.app/docs/collections/entries/previews#preview-paths) on each collection, so entries link to their own page rather than the home page.

If no previews appear, open **Project configuration** > **Developer settings** > **Continuous deployment** and check **Branches and deploy contexts**.

#### Deploys Waiting for Approval

Netlify may hold a build until a team member approves it, depending on who made the commit:

- **Private repositories:** A change saved in the CMS is a commit by the user who saved it. If Netlify doesn’t recognize the author, the deploy stays pending until a Team Owner approves it. The owner can also add the author as a Git Contributor.
- **Public repositories:** A pull request from someone outside your Netlify team needs approval by default. This affects [Open Authoring](https://sveltiacms.app/docs/workflows/open). You can change the **Untrusted deploys policy** in the project’s continuous deployment settings.

See Netlify’s [deploy overview](https://docs.netlify.com/deploy/deploy-overview/) for details.

### Manual Deployments

Netlify supports the [`skip_ci`](https://sveltiacms.app/docs/deployments/manual) option. Once it’s set to either value, the **Publish Changes** button appears in the CMS. To make it work:

1. Open **Project configuration** > **Developer settings** > **Continuous deployment** > **Build hooks**.
1. Click **Add build hook**, then copy the URL.
1. [Enter the URL in the CMS](https://sveltiacms.app/docs/deployments/manual#other-ci-cd-providers).

Source: https://sveltiacms.app/docs/deployments/netlify

---

## Deploying to Vercel

[Vercel](https://vercel.com/) builds and hosts your site from a Git repository, and creates a preview for every branch. This guide takes a site that already has the [CMS files](https://sveltiacms.app/docs/start#manual-installation) in place and puts it online.

### Deploying the Site

1. In the [Vercel dashboard](https://vercel.com/dashboard), click **New Project** and select your repository.
1. Check the **Framework Preset**. Vercel detects many frameworks and fills in the build settings. Otherwise, select **Other** and enter the build command and output directory yourself, e.g. `npm run build` and `dist`.
1. Click **Deploy**.
1. Open `/admin/` on the deployed site. If you get a 404 error, check that the `admin` folder is in the output directory.

If your site has no build step, select **Other**, turn on **Override** for the build command and leave it empty. Vercel then serves the `public` folder if there is one, or the root of the repository.

You can change these settings later in **Settings** > **Build and Deployment**.

### Commit Authors

**Private repositories**

If your repository is private, Vercel only deploys commits whose author can deploy to the project. A change saved in the CMS is a commit by the user who saved it, so an editor’s change can reach the repository without going live.

What you need depends on your Vercel plan:

- **Pro or Enterprise:** Each editor has to be a member of the Vercel team that owns the project.
- **Hobby:** Only the owner’s own commits are deployed, and the repository can’t belong to a GitHub organization or GitLab group.

With [Sveltia CMS Additions](https://sveltiacms.app/docs/additions), the author is the person or your GitHub App, depending on the [Commit Author](https://sveltiacms.app/docs/additions/administration#commit-author) setting. Vercel may recognize neither, so test it before you invite your editors.

Public repositories don’t have this restriction. See Vercel’s [Git documentation](https://vercel.com/docs/git) and [collaboration troubleshooting guide](https://vercel.com/docs/deployments/troubleshoot-project-collaboration) for details.

### Signing In

Hosting your site on Vercel doesn’t set up sign-in for the CMS. With the GitHub backend, choose one of these:

- **Only you or a few developers:** Sign in with an [access token](https://sveltiacms.app/docs/backends/github#access-token). Nothing has to be set up.
- **Editors with GitHub accounts:** Deploy [Sveltia CMS Authenticator](https://sveltiacms.app/docs/backends/github#using-sveltia-cms-authenticator) and set its URL as `base_url`.
- **Editors without GitHub accounts:** Set up [Sveltia CMS Additions](https://sveltiacms.app/docs/additions/setup). If your repository is private, see [Commit Authors](#commit-authors) first.

The last two run on Cloudflare Workers, which has a free plan. Your site can stay on Vercel.

With the GitLab backend, [PKCE authorization](https://sveltiacms.app/docs/backends/gitlab#pkce-authorization) needs no extra service.

### Deploy Previews

Vercel deploys every push to every branch by default, and reports the preview to GitHub as a deployment. Sveltia CMS reads the address from there. With [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial), each draft links to its preview.

Set a [`preview_path`](https://sveltiacms.app/docs/collections/entries/previews#preview-paths) on each collection, so entries link to their own page rather than the home page.

#### Letting Editors Open Previews

New projects have Vercel Authentication turned on for previews. An editor who follows a preview link is asked to sign in to Vercel, and needs access to the project to see the page.

If your drafts aren’t confidential, you can make the previews public:

1. Open **Settings** > **Deployment Protection** in your project.
1. Turn off **Vercel Authentication**, then click **Save**.

Anyone with the URL can then open a preview. To keep previews protected, [give each editor access](https://vercel.com/docs/deployment-protection/methods-to-protect-deployments/vercel-authentication) instead.

#### Pull Requests from Forks

A team member has to authorize a deployment for a pull request from a fork. This affects entries proposed through [Open Authoring](https://sveltiacms.app/docs/workflows/open), which have no preview until then.

### Manual Deployments

Vercel doesn’t document support for `[skip ci]` in commit messages, so don’t rely on the [`skip_ci`](https://sveltiacms.app/docs/deployments/manual) option to hold back a deployment.

You can still start one from the CMS with the **Publish Changes** button, which appears when `skip_ci` is set to either value:

1. Open **Settings** > **Git** in your project and find **Deploy Hooks**.
1. Enter a name and your production branch, create the hook and copy its URL.
1. [Enter the URL in the CMS](https://sveltiacms.app/docs/deployments/manual#other-ci-cd-providers).

Source: https://sveltiacms.app/docs/deployments/vercel

---

## Deploy Previews

Most hosting services build the site again whenever a commit lands, and many build a separate copy for each pull request. Sveltia CMS asks the Git backend where those builds ended up, so an editor can open the page they just worked on without hunting for the URL — and can tell whether the build has finished yet.

This works in both production workflows, with a different meaning in each:

- In [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial), an unpublished entry links to the **deploy preview** built for its pull request, so editors can see a draft before it goes live.
- In [Simple Workflow](https://sveltiacms.app/docs/workflows/simple), where changes are committed straight to the [configured branch](https://sveltiacms.app/docs/backends/branches#branch-selection), an entry links to the **live site**, and the CMS reports whether the build for the latest change has finished.

### Requirements

- A [GitHub](https://sveltiacms.app/docs/backends/github), [GitLab](https://sveltiacms.app/docs/backends/gitlab) or [Gitea/Forgejo](https://sveltiacms.app/docs/backends/gitea-forgejo) backend.
- A CI/CD provider connected to the repository. See [CI/CD Integration](https://sveltiacms.app/docs/deployments#ci-cd-integration).
- A [`preview_path`](https://sveltiacms.app/docs/collections/entries/previews#preview-paths) on each collection you want entry links for. Without it, an unpublished entry links to the root of its deploy preview, where you can find the page manually. A published entry has no link.

**Date tags need a date field**

When `preview_path` uses `{{year}}`, `{{month}}` or another date tag, the CMS reads the date from one of these:

- the top-level DateTime field named by `preview_path_date_field`
- otherwise, the first DateTime field of the collection, or of the file in a file collection

If no such field exists, a configuration warning says so. Otherwise the preview link would go missing with no explanation.

A field that exists but is left empty on an entry has the same effect. That can only be spotted on the entry itself.

### Configuration

There’s nothing to turn on. As long as the requirements above are met, deploy preview links appear on their own.

The options below shape what the links do:

| Option | Where | What it does |
| --- | --- | --- |
| [`preview_path`](https://sveltiacms.app/docs/collections/entries/previews#preview-paths) | Entry collection, or each file of a file collection | Path template appended to the site or preview URL. Without it, only the root of a deploy preview is linked |
| [`preview_path_date_field`](https://sveltiacms.app/docs/collections/entries/previews#date-and-time-tags) | Entry collection, or each file of a file collection | Which top-level DateTime field the `{{year}}`, `{{month}}` and similar tags read. Default: the first DateTime field |
| [`site_url`](https://sveltiacms.app/docs/customization#site-url) | Top level | Base URL of the live site |
| [`show_preview_links`](https://sveltiacms.app/docs/collections/entries/previews#hiding-preview-links) | Top level, collection, singleton, or each file of a file collection | Set to `false` to hide preview links. The most specific value wins. Default: `true` |
| [`preview_context`](#specifying-a-status-context) | `backend` | Names the exact commit status or environment that carries the preview URL |
| [`preview_url_formatter`](#rewriting-a-reported-url) | `backend` | Turns the URL of a provider’s build page into the URL of the deployed site |

If `site_url` isn’t set, the CMS falls back to the URL reported by the production deployment, so links can still work without it. When `site_url` _is_ set, it always wins.

### How It Works

Every entry belongs to a commit: the head of its pull request in Editorial Workflow, or the head of the configured branch otherwise. The CMS asks the backend what the CI/CD provider reported for that commit, takes the URL from the answer, and appends the collection’s `preview_path`.

So an entry whose `preview_path` is `/blog/{{slug}}` links to `https://example.com/blog/my-post` on the live site, and to `https://cms-posts-hello.example.pages.dev/blog/my-post` on a deploy preview built by Cloudflare Pages.

#### Where the URL Comes From

Providers report a deployment in one of three ways, and Sveltia CMS reads all of them:

| Source | Known to use it |
| --- | --- |
| **Deployments** (GitHub) and **environments** (GitLab) | Vercel, GitHub Pages, GitLab Review Apps |
| **Commit statuses** | Netlify, Vercel, Gitea/Forgejo Actions and CI services that post a build status |
| **Check runs** (GitHub only) | Cloudflare Pages, AWS Amplify |

Gitea and Forgejo have commit statuses alone, so on that backend a provider has to post one to be seen. See [Reporting a Preview from Gitea/Forgejo Actions](#gitea-forgejo-actions).

All three are read whichever provider is used. So a provider that isn’t listed still works, as long as it reports through any of them.

Equally, a provider that reports nowhere the Git host can see can’t be detected at all. Several publish only to their own dashboard, or to a pull request comment. If you’re unsure which applies, open a recent commit on your Git host and see whether anything is attached to it.

##### Choosing Among Several Reports

When more than one provider reports on the same commit, the CMS first sets aside the ones that don’t look like a deployment. A commit status or check run whose name doesn’t mention a known provider, or a word like “deploy”, “preview” or “pages”, is most likely a test suite or a linter. GitLab posts a commit status for every CI job, as do Gitea and Forgejo for every Actions job, and CI services like CircleCI do the same on GitHub.

Such a candidate is still reported if nothing else is there, so a provider these rules have never heard of still works. But a finished test suite can’t stand in for a deploy preview that’s still building.

Among the remaining candidates, the CMS prefers, in order:

1. a finished build with a page to open
1. the source whose URL is most reliable — a deployment’s environment URL is always the site, while a commit status URL is sometimes a build log
1. an environment whose name matches what it’s looking for, so a `production` environment isn’t passed over for a `preview` one on the live branch

Ties go to the newest.

##### Ignored Addresses and Builds

An address is only taken from a finished build, because several providers hand out a placeholder while they work. For example, Cloudflare Pages reports its own dashboard until the build succeeds, then replaces it with the preview address. So nothing is offered until there’s a page behind it.

A URL leading back to the Git host is ignored for the same reason: it’s a job log, which every GitLab CI job and every Gitea/Forgejo Actions job reports.

If your provider reports a build page even for a finished build, you can [turn its URL into the site’s](#rewriting-a-reported-url).

A build that was canceled or skipped is ignored, even when the provider reports it as successful. This happens in a monorepo, where a site that the commit didn’t touch still reports a result, and its URL leads to the build log rather than a page.

**How check runs are read**

A check run’s own link usually leads to a build log rather than a site, so it takes more care than the other two sources.

Every run reports its build state. So even a provider these rules have never heard of still reports that a build on the commit is running or has failed.

Offering an address is another matter. Only a run whose name suggests a deployment offers one. A run that doesn’t is ranked below every one that does, so a green test suite can’t stand in for a build that hasn’t finished.

For a run that does look like a deployment, the address is taken in this order:

1. **A URL published in the run’s output.** Cloudflare Pages links the check itself to the Cloudflare dashboard, but writes a table of preview URLs into its check summary. So that table is read, and any dashboard links in it are passed over.
2. **The run’s own link, but only if the name says “preview”.** AWS Amplify reports “AWS Amplify Console Web Preview” and links straight to the site.
3. **Neither.** The build state is still reported — so the editor sees that a build is running or has failed — but no address is offered.

If your provider’s naming defeats this, name the check explicitly with [`preview_context`](#specifying-a-status-context).

#### Build States

What the control does depends on whether a preview is still on its way.

**While a preview is being built for an unpublished entry**, the button reads **Checking for Preview**, is disabled and shows a turning icon. The live-site link isn’t offered, because the live site doesn’t show that entry. It holds the published version, or nothing at all when the entry is new.

**Otherwise the button is a link.** It reads **View Preview** when it points at a deploy preview, and **View on Live Site** when it points at the live site.

A build that’s still running or has failed is described on the control for screen readers. It’s also shown as a badge on the [Editorial Workflow page](https://sveltiacms.app/docs/workflows/editorial/ui#dashboard):

| Build state                                 | Badge on the workflow card |
| ------------------------------------------- | -------------------------- |
| Building                                    | **Building…**              |
| Failed                                      | **Build Failed**           |
| Being queried, finished or nothing reported | none                       |

A published entry is never made to wait, whatever its build is doing: the live site genuinely holds that page, so the link stays available.

When no CI/CD provider reports anything, nothing is lost: the same live-site link as before is shown. This happens when no provider is connected, or when it reports in a way the backend doesn’t expose.

##### Checking Again While Building

While a build is running, the CMS checks again every 5 seconds, so a preview is offered as soon as it exists. Each check costs:

- on GitHub, a single request
- on GitLab, one shared call plus one per commit being watched
- on Gitea/Forgejo, one request per commit being watched

The CMS gives up after 10 minutes. The icon stops turning, the link comes back, and a **Check for Preview** action appears in the entry editor’s options menu. Reopening the entry starts a fresh round of checks, so a build that takes longer isn’t lost.

##### Change Set Review Screen

The review screen of a [change set](https://sveltiacms.app/docs/workflows/editorial/change-sets) has one button for the deploy preview of the whole set. It changes with the state of the build:

| Button | When it’s shown |
| --- | --- |
| **Checking for Preview** (disabled) | The CMS is looking for a build |
| **Building Preview…** (disabled) | The preview is being built |
| **Open Preview** | The preview is ready. The button opens the root of the deploy preview |
| **Check for Preview** | The build failed, no preview was found within about a minute, or the build is still running after 10 minutes. A message below the button says which. Click the button to look again |

The button is hidden when the set has no changes, or when the top-level `show_preview_links` option is `false`.

#### Live Site Status

After you change the live site from the CMS, the global toolbar shows how the build is going. This covers saving or deleting an entry or asset in Simple Workflow, and publishing in Editorial Workflow, as well as deploying with [**Publish Changes**](https://sveltiacms.app/docs/deployments/manual#triggering-a-deployment). A deployment triggered through a [deploy hook](https://sveltiacms.app/docs/deployments/manual#other-ci-cd-providers) is only followed if the provider reports the new build on the commit. The status also appears if a build of the latest commit is already running when you sign in or reload the CMS.

| Status | When it’s shown |
| --- | --- |
| **Building…** | The site is being built |
| **Site Updated** | The build has finished. The status disappears 10 seconds after you see it |
| **Build Failed** | The build failed. The status stays until a newer build starts, or until you dismiss it |

Click the status to see a short explanation and a **View on Live Site** button. After a failure, there are also **Check Again** and **Dismiss** buttons. On small screens, it’s an icon at the top of the Contents page.

A colleague’s commit doesn’t bring up the status while you’re working. But if someone commits after you, the status follows the newer build, which includes your change.

Nothing is shown when:

- no CI/CD provider reports anything
- the change was saved without a deployment, using the [`skip_ci`](https://sveltiacms.app/docs/deployments/manual#skipping-automatic-deployments) option or **Save without Publishing**, and hasn’t been deployed with **Publish Changes** since
- another branch or a change set is open
- preview links are turned off everywhere with `show_preview_links: false`
- the build is still running after 10 minutes
- the production deployment is waiting for someone to start or approve it

Unlike preview links, the status only uses reports that [look like a deployment](#choosing-among-several-reports). Otherwise, a finished linter or test suite could make it seem that the site has been updated. If your site is built by a CI job with a generic name such as `build`, specify that name with the [`preview_context`](#specifying-a-status-context) backend option.

The status goes by the build alone, so a CDN may take a moment longer to serve the new version.

#### Checking Whether the Page Is Live

A finished build isn’t quite the same as a page that can be opened. A CDN may not have caught up, and a brand-new entry can 404 for a moment after publishing. Where it can, the CMS requests the page itself, and keeps treating the build as unfinished until the page answers.

This check only runs when the page is on the same origin as the CMS. That’s the usual case when the CMS is served from `/admin` on the site it edits.

A browser can’t read a cross-origin response without permission from that server, and no major static host grants it. So for other origins, the request is skipped rather than sent to learn nothing. Deploy previews are almost always on another origin, so their state comes from the provider alone.

The entry list leaves the check out for published entries, so opening a collection doesn’t send a request for every entry in it. The live site holds those pages, so their links are offered either way.

#### Where Links Appear

- In the entry editor toolbar, for the default locale.
- In each locale pane’s options menu, so a multilingual entry links to the right translation. See [Managing Preview Paths with I18n](https://sveltiacms.app/docs/i18n/slugs#preview-paths).
- On the cards of the [Editorial Workflow page](https://sveltiacms.app/docs/workflows/editorial/ui#dashboard), as an icon button, with a badge when a build is running or has failed.
- In the global toolbar, as a **View on Live Site** button in the [live site status](#live-site-status).
- On the review screen of a [change set](#change-set-review-screen), as one button for the whole set.
- In the entry list, as an icon button at the end of each row, for the default locale. As in the entry editor, it opens an unpublished entry on its deploy preview, and a published entry or file on the live site. A published one is only linked when its collection or file has the [`preview_path`](https://sveltiacms.app/docs/collections/entries/previews#preview-paths) option.

### Reporting a Preview from Gitea/Forgejo Actions

Gitea and Forgejo Actions post a commit status for each job, but it links to the job log, not to anything the job deployed. A workflow that publishes a deploy preview has to report the address itself. Once the preview is up, post a commit status of your own on the head of the pull request:

```yaml
- name: Report the deploy preview
  env:
    TOKEN: ${{ github.token }}
    PREVIEW_URL: https://preview.example.com/pr-${{ github.event.pull_request.number }}/
    STATUS_URL: ${{ github.server_url }}/api/v1/repos/${{ github.repository }}/statuses/${{ github.event.pull_request.head.sha }}
  run: |
    curl --fail -X POST "$STATUS_URL" \
      -H "Authorization: token $TOKEN" \
      -H "Content-Type: application/json" \
      -d "{\"context\": \"pages/preview\", \"state\": \"success\", \"target_url\": \"$PREVIEW_URL\"}"
```

Posting a status takes write access to the repository. Whether the automatic token has it depends on where the pull request comes from:

- **A branch of the same repository**, which is where Editorial Workflow saves entries: the token has write access by default, unless Gitea’s Actions settings restrict it to read access for the repository or its organization.
- **A fork**, as in [Open Authoring](https://sveltiacms.app/docs/workflows/open): the token is read-only by default.

When the automatic token is read-only, the preview needs an access token with write access, stored as a secret. Otherwise it goes unreported.

The context, `pages/preview` here, can be anything. A name with “preview”, “deploy” or “pages” in it is recognized as a deployment without configuration, and the CMS then prefers it to the Actions job’s own status, whose link is a log.

The job that posts the status may itself be named like a deployment — `Preview / preview (pull_request)`, say. Its own status then still reports the build as running until the address arrives, which is what you want. If you’d rather the job were left out entirely, set [`preview_context`](#specifying-a-status-context) to the context you post.

### Specifying a Status Context

If several providers report on the same commit, or the CMS picks the wrong one, name the one you want with `preview_context` in the `backend` section. Only that commit status, check run or environment is then considered.

```yaml YAML
backend:
  name: github
  repo: user/repo
  preview_context: Cloudflare Pages
```

```toml TOML
[backend]
name = "github"
repo = "user/repo"
preview_context = "Cloudflare Pages"
```

```json JSON
{
  "backend": {
    "name": "github",
    "repo": "user/repo",
    "preview_context": "Cloudflare Pages"
  }
}
```

```js JavaScript
{
  backend: {
    name: 'github',
    repo: 'user/repo',
    preview_context: 'Cloudflare Pages',
  },
}
```

The name is matched exactly first, and as a partial match if nothing matches exactly — so `cloudflare` finds `Cloudflare Pages` too. Matching is case-insensitive.

Setting this option narrows the search deliberately. If nothing matches, the CMS reports no preview rather than falling back to a provider that wasn’t requested. If a link stops showing up, check the name against the status or environment as it appears on your repository.

### Rewriting a Reported URL

Some providers report the URL of their build page rather than of the deployed site, so the preview link opens the wrong page. If the site’s address can be worked out from that URL, use the `preview_url_formatter` option in the `backend` section to rewrite it.

For example, this turns `https://build.example.com/my-team/my-site/3f2a9c1b` into `https://my-site-3f2a9c1b.example.app`:

```yaml YAML
backend:
  name: github
  repo: user/repo
  preview_url_formatter:
    pattern: '^https://build\.example\.com/[^/]+/([^/]+)/(\w+)$'
    replacement: 'https://$1-$2.example.app'
```

```toml TOML
[backend]
name = "github"
repo = "user/repo"

[backend.preview_url_formatter]
pattern = '^https://build\.example\.com/[^/]+/([^/]+)/(\w+)$'
replacement = 'https://$1-$2.example.app'
```

```json JSON
{
  "backend": {
    "name": "github",
    "repo": "user/repo",
    "preview_url_formatter": {
      "pattern": "^https://build\\.example\\.com/[^/]+/([^/]+)/(\\w+)$",
      "replacement": "https://$1-$2.example.app"
    }
  }
}
```

```js JavaScript
{
  backend: {
    name: 'github',
    repo: 'user/repo',
    preview_url_formatter: {
      pattern: /^https:\/\/build\.example\.com\/[^/]+\/([^/]+)\/(\w+)$/,
      replacement: 'https://$1-$2.example.app',
    },
  },
}
```

Both properties are required:

| Property | Description |
| --- | --- |
| `pattern` | Regular expression matching the reported URL. Only the matched part is replaced, so start it with `^` and end it with `$` to cover the whole URL. The CMS doesn’t load if the expression is invalid |
| `replacement` | New URL. Use `$1`, `$2` and so on for the capturing groups in the pattern, or `$<name>` for a named group |

The [`preview_path`](https://sveltiacms.app/docs/collections/entries/previews#preview-paths) is then appended to the new URL as usual.

A URL that matches the pattern is handled differently from others:

- The build counts as a deployment, whatever its name.
- The new URL is used even if the original one would be [ignored](#ignored-addresses-and-builds), such as a job log on the Git host or the build page a check run links to.
- No link to the build is offered if the new URL doesn’t start with `https://` or still leads to the Git host.

A URL that doesn’t match is left as it is. The option applies to the production deployment as well as deploy previews, but [`site_url`](https://sveltiacms.app/docs/customization#site-url) still wins for links to the live site.

To find the URL your provider reports, open a recent commit on your Git host and copy the link attached to its status. If a check on GitHub opens a page on GitHub itself, copy the link to the provider from there.

### Limitations

- On GitHub, a workflow that deploys the site but reports no deployment, no commit status and no check run can’t be detected. Publishing to GitHub Pages with the official actions creates a deployment, so it works; a hand-rolled workflow that only uploads files may not.
- A GitHub [fine-grained personal access token](https://sveltiacms.app/docs/backends/github#access-token) can’t read check runs. If you sign in with one, the CMS finds neither the preview nor the build state from a host that reports only through check runs, such as Cloudflare Pages. Sign in with OAuth or a classic token instead.
- [Cloudflare Workers](https://developers.cloudflare.com/workers/ci-cd/builds/git-integration/github-integration/) publishes its preview URL in a pull request comment, which no API surfaces alongside the commit. Its check run still reports whether the build succeeded, so the build state is available without a preview link. On the review screen of a change set, a finished build is therefore reported as no preview found. Cloudflare Pages, which writes the address into its check output, works fully. See [Choosing Between Pages and Workers](https://sveltiacms.app/docs/deployments/cloudflare#choosing-between-pages-and-workers).
- Reading a preview URL out of a check run’s output means reading what that provider chose to write. If the format changes, the address is no longer found and the entry falls back to its live-site link — degraded rather than broken.
- On Gitea/Forgejo, nothing reports a deploy preview unless a workflow or an external service posts it as a commit status. The statuses Actions posts for its jobs give the build state without an address.
- On GitLab, deployments can’t be filtered by commit through the API, so the CMS scans the most recent 100 from the past week and matches them to the branch. A project that deploys more often than that may push a Review App out of range. Its commit status still covers it then.
- A preview behind access control, such as Vercel’s Deployment Protection, answers the liveness check with an authentication error rather than a page. The CMS treats that as “can’t tell” and leaves the link alone, since it works for anyone signed in. See [Letting Editors Open Previews](https://sveltiacms.app/docs/deployments/vercel#letting-editors-open-previews).

Source: https://sveltiacms.app/docs/deployments/previews

---

## Manual Deployments

You may already have a CI/CD tool set up on your Git repository to automatically deploy changes to production. Sometimes you make so many content changes that you quickly reach your CI/CD provider’s (free) build limits. Or you may just not want a build triggered for every small change.

You can skip automatic deployments and trigger them yourself when you’re ready. Sveltia CMS does this by adding the `[skip ci]` prefix to commit messages. This convention is supported by [GitHub Actions](https://docs.github.com/en/actions/managing-workflow-runs/skipping-workflow-runs), [GitLab CI/CD](https://docs.gitlab.com/ee/ci/pipelines/#skip-a-pipeline), [CircleCI](https://circleci.com/docs/skip-build/#skip-jobs), [Travis CI](https://docs.travis-ci.com/user/customizing-the-build/#skipping-a-build), [Netlify](https://docs.netlify.com/site-deploys/manage-deploys/#skip-a-deploy), [Cloudflare Pages](https://developers.cloudflare.com/pages/platform/branch-build-controls/#skip-builds) and others.

**No build, no preview**

A skipped commit produces no build, so there’s nothing for [Deploy Previews](https://sveltiacms.app/docs/deployments/previews) to report and the entry keeps its plain live-site link. This applies to Editorial Workflow saves too, where the prefix is added to the pull request’s commits. Deletion commits are never skipped.

### Skipping Automatic Deployments

The `skip_ci` backend option decides whether a save triggers a deployment:

| Value | Default | Option in the Save menu |
| --- | --- | --- |
| `true` | Changes are saved without a deployment | **Save and Publish** |
| `false` | Changes are deployed when saved | **Save without Publishing** |
| Not set | Changes are deployed when saved | None |

#### Skipping by Default

To skip deployments unless a user asks for one:

1. Add the `skip_ci` property to your `backend` configuration with a value of `true`:

   ```yaml YAML
   backend:
     name: github
     repo: owner/repo
     branch: main
     skip_ci: true
   ```

   ```toml TOML
   [backend]
   name = "github"
   repo = "owner/repo"
   branch = "main"
   skip_ci = true
   ```

   ```json JSON
   {
     "backend": {
       "name": "github",
       "repo": "owner/repo",
       "branch": "main",
       "skip_ci": true
     }
   }
   ```

   ```js JavaScript
   {
     backend: {
       name: "github",
       repo: "owner/repo",
       branch: "main",
       skip_ci: true,
     },
   }
   ```

1. Commit and deploy the change to the config file and reload the CMS.
1. From then on, whenever an entry or asset is saved, `[skip ci]` is automatically added to each commit message. However, deletions are always committed without the prefix, so that deleted data doesn’t unexpectedly stay on the site.
1. To deploy a new or updated entry, along with any other unpublished entries and assets, click the arrow next to the Save button in the Content Editor, then select **Save and Publish**. This omits `[skip ci]` and so triggers CI/CD.

**Unpublished vs. Drafts**

Unpublished entries and assets are not drafts. Once committed to your repository, those changes can be deployed any time another commit is pushed without `[skip ci]`, or when a manual deployment is triggered.

#### Skipping Single Saves

If you set `skip_ci` to `false`, the behavior is reversed: CI/CD is triggered by default, and a **Save without Publishing** option in the same menu adds `[skip ci]` to that one commit only. This suits a site where most changes should go live right away.

### Triggering a Deployment

If the `skip_ci` option is set to either value, you can trigger a deployment by clicking the **Publish Changes** button in the application header. The setup depends on your CI/CD provider.

The [live site status](https://sveltiacms.app/docs/deployments/previews#live-site-status) in the global toolbar follows deployments triggered this way, too.

#### GitHub Actions

Without any configuration, Publish Changes will [trigger a `repository_dispatch` event](https://docs.github.com/en/rest/repos/repos#create-a-repository-dispatch-event) with the `sveltia-cms-publish` event type. Update your build workflow to receive this event:

```yaml
on:
  push:
    branches: [$default-branch]
  repository_dispatch:
    types: [sveltia-cms-publish]
```

#### GitLab CI/CD

Without any configuration, Publish Changes will [create a new pipeline](https://docs.gitlab.com/api/pipelines/#create-a-new-pipeline) on the configured branch with the signed-in user’s access token. A pipeline created this way runs even when the latest commit has the `[skip ci]` prefix, so there’s no deploy hook URL to set up.

The user needs the Developer role or higher on the project, and if the branch is [protected](https://docs.gitlab.com/user/project/repository/branches/protected/), permission to push or merge to it.

The pipeline has `api` as its [`CI_PIPELINE_SOURCE`](https://docs.gitlab.com/ci/jobs/job_rules/#ci_pipeline_source-predefined-variable). If your `.gitlab-ci.yml` only runs on push, GitLab refuses to create the pipeline and the CMS shows an error. Allow the `api` source as well:

```yaml
workflow:
  rules:
    - if: $CI_PIPELINE_SOURCE == "push" || $CI_PIPELINE_SOURCE == "api"
```

#### Other CI/CD Providers

To use Publish Changes with a CI/CD provider other than GitHub Actions or GitLab CI/CD, you need to set up a [webhook](https://en.wikipedia.org/wiki/Webhook) in your CI/CD provider that triggers a build when called. Check your provider’s documentation for instructions on how to create a deploy hook URL. Here are some examples:

- [Cloudflare Pages](https://developers.cloudflare.com/pages/configuration/deploy-hooks/)
- [Netlify](https://docs.netlify.com/build/configure-builds/build-hooks/)
- [Vercel](https://vercel.com/docs/deploy-hooks)

Then, configure Sveltia CMS to use this URL:

1. Select Settings under the Account button in the top right corner of the CMS.
1. Select the Developer tab.
1. Enter the deploy hook URL for your provider.
1. [Configure the CSP](https://sveltiacms.app/docs/security/csp) if necessary.

**Why Deploy Hook URL Is Stored in User Settings**

Deploy hook URLs are confidential, so they can’t be stored in the CMS configuration file, which is usually readable on a public website. Sveltia CMS works entirely in the frontend, so it has no other secure place to store such credentials. That’s why they are managed in the user settings, which are stored securely in the browser’s local storage.

When the user signs out, the deploy hook URL and its authorization header are removed from the browser, along with the API keys for other integrations. They need to be entered again after signing back in.

With [Sveltia CMS Additions](https://sveltiacms.app/docs/additions), an admin can instead [share the deploy hook](https://sveltiacms.app/docs/additions/administration#credentials) with everyone who signs in, so nobody has to enter it.

### Deploying Other Branches

With the [`other_branches`](https://sveltiacms.app/docs/backends/branches#multiple-branches) option, users can open a branch other than the configured one. Publish Changes is then only available with GitHub Actions and GitLab CI/CD:

- **GitHub Actions:** The open branch is sent with the event, but your workflow has to check it out, as described below.
- **GitLab CI/CD:** The pipeline is created on the open branch.
- **Other providers:** A [deploy hook](#other-ci-cd-providers) always builds the branch its provider is set up for, so the CMS doesn’t call it while another branch is open.

A `repository_dispatch` event always runs the workflow on the default branch. The branch open in the CMS is also sent as `github.event.client_payload.branch`, so the workflow can check it out:

```yaml
steps:
  - uses: actions/checkout@v4
    with:
      ref: ${{ github.event.client_payload.branch || github.ref }}
```

A branch name can contain characters that a shell treats specially, such as `$(…)` or `;`. Don’t put `github.event.client_payload.branch` straight into a `run` script. Pass it through an environment variable and quote it:

```yaml
steps:
  - run: echo "Building $BRANCH"
    env:
      BRANCH: ${{ github.event.client_payload.branch }}
```

Source: https://sveltiacms.app/docs/deployments/manual
