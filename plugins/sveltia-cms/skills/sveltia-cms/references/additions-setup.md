# Sveltia CMS Additions: Setup and Administration

Deploying Sveltia CMS Additions and connecting it to GitHub, GitLab, Gitea or Forgejo, sending email, serving several sites, the Administration page with shared credentials and the audit log, updating, moving the repository, recovering access and rotating the data key. For what it does, users and roles, collaboration and scheduled publishing, see `additions.md`.

Generated from the Sveltia CMS documentation. Do not edit by hand.

## Setting Up Sveltia CMS Additions

Setting up [Sveltia CMS Additions](https://sveltiacms.app/docs/additions) takes four steps, and one more on GitLab, Gitea or Forgejo:

1. [Deploy the Worker](#deploying-the-worker) to Cloudflare and [turn on its URL](#turning-on-the-worker-s-url).
1. [Point the CMS at it](#configuring-the-cms) in your CMS configuration.
1. On GitLab, Gitea or Forgejo, [prepare the tokens or bot accounts](https://sveltiacms.app/docs/additions/setup/git-hosts) the service uses. On GitHub, the wizard does it for you.
1. [Run the setup wizard](#running-the-setup-wizard) to create the first admin and connect the Git host.
1. [Go through the security checklist](#security-checklist).

With the Deploy button, you won’t need the command line.

Later, you can also set up [email](https://sveltiacms.app/docs/additions/setup/email) or serve [several sites](https://sveltiacms.app/docs/additions/setup/multiple-sites) from the same Worker.

### Deploying the Worker

Click the button below:

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/sveltia/sveltia-cms-additions/tree/main/templates/cloudflare)

It copies a small repository into your GitHub account, creates the Durable Object that stores the data, and deploys the Worker with [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/). The repository only holds configuration: the code comes from the `@sveltia/cms-additions` npm package.

The button asks for one value, `ADMIN_SECRET`. Generate a random one with the terminal:

```sh
openssl rand -base64 32
```

If you don’t have a terminal, generate one here instead. It’s created in your browser and isn’t sent or saved anywhere:

<SecretGenerator />

Keep the admin secret in a password manager. It unlocks the setup wizard, and the data the service stores is encrypted with a key that it protects.

The secret must be at least 32 characters long and look random. A new site refuses a passphrase, a repeated pattern or the like. A site already set up with such a secret keeps working, but the setup wizard warns you to replace it.

**Deploying from your computer**

Copy the [`templates/cloudflare`](https://github.com/sveltia/sveltia-cms-additions/tree/main/templates/cloudflare) folder of the Sveltia CMS Additions repository, then run:

```sh
pnpm install
pnpm exec wrangler secret put ADMIN_SECRET
pnpm run deploy
```

#### Turning On the Worker’s URL

The Deploy button deploys the Worker, but Cloudflare may leave its `workers.dev` URL turned off, so nothing can reach it yet. In the [Cloudflare dashboard](https://dash.cloudflare.com/), open **Workers & Pages**, select the Worker, go to **Domains**, and turn on the **Production** URL. The **Preview** URL isn’t needed and can stay off.

Note the Worker’s URL, e.g. `https://sveltia-cms-additions.example.workers.dev`. You can also add a [custom domain](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/) on the same page and use that instead.

### Configuring the CMS

In your CMS configuration, use the backend for your Git host with these options:

- `auth_type`: Set it to `additions`.
- `base_url`: Set it to the Worker’s URL. It’s required.

For example, on GitHub:

```yaml YAML
backend:
  name: github
  repo: owner/repo
  branch: main
  auth_type: additions
  base_url: https://sveltia-cms-additions.example.workers.dev
```

```toml TOML
[backend]
name = "github"
repo = "owner/repo"
branch = "main"
auth_type = "additions"
base_url = "https://sveltia-cms-additions.example.workers.dev"
```

```json JSON
{
  "backend": {
    "name": "github",
    "repo": "owner/repo",
    "branch": "main",
    "auth_type": "additions",
    "base_url": "https://sveltia-cms-additions.example.workers.dev"
  }
}
```

```js JavaScript
{
  backend: {
    name: "github",
    repo: "owner/repo",
    branch: "main",
    auth_type: "additions",
    base_url: "https://sveltia-cms-additions.example.workers.dev",
  },
}
```

On GitLab, Gitea or Forgejo, a few more things are different. See [Preparing GitLab, Gitea or Forgejo](https://sveltiacms.app/docs/additions/setup/git-hosts) before you go on.

The CMS loads the code for Sveltia CMS Additions only when `auth_type` is `additions`, so sites that don’t use it don’t download it.

**Content Security Policy**

If the CMS page has a [Content Security Policy](https://sveltiacms.app/docs/security/csp), allow the Worker’s origin in `connect-src` with both `https:` and `wss:`. Otherwise, the browser blocks the CMS from reaching the service, and signing in fails. For example:

```http
Content-Security-Policy: connect-src 'self' https://sveltia-cms-additions.example.workers.dev wss://sveltia-cms-additions.example.workers.dev …
```

Keep the other origins the policy already allows. The [CSP builder](https://sveltiacms.app/docs/security/csp#building-your-policy) can generate the policy for you.

### Running the Setup Wizard

Open the CMS and select **Use Admin Secret** on the sign-in page, then enter the admin secret. The wizard has two steps:

1. It creates the first admin account, and adds the site’s domain to the [allowed domains](https://sveltiacms.app/docs/additions/administration#domains).
1. It connects the Git host:
   - **GitHub:** it creates a GitHub App for the site, and asks you to install it. Install it on **Only select repositories**, with just the site’s repository. GitHub then sends you back to the CMS.
   - **GitLab:** enter the [editor and viewer tokens](https://sveltiacms.app/docs/additions/setup/git-hosts#access-tokens), and optionally the [OAuth application](https://sveltiacms.app/docs/additions/setup/git-hosts#gitlab-oauth-application). The instance URL and the project are filled in from the CMS configuration.
   - **Gitea and Forgejo:** enter the usernames and passwords of the [bot accounts](https://sveltiacms.app/docs/additions/setup/git-hosts#bot-accounts), and optionally the [OAuth application](https://sveltiacms.app/docs/additions/setup/git-hosts#gitea-or-forgejo-oauth-application). The instance URL and the repository are filled in from the CMS configuration.

It shows one step at a time, and checks the tokens or bot accounts with the Git host before connecting. Once both steps are done, opening it again shows a summary instead.

Keep the admin secret, because the same wizard [gets you back in](https://sveltiacms.app/docs/additions/maintenance#getting-back-in) when no admin can sign in.

Sign in with the admin account you’ve just created, and open **Administration** in the toolbar to [add people](https://sveltiacms.app/docs/additions/users#adding-users).

**Tip**

To try the CMS on your computer as well, add `localhost` to the [allowed domains](https://sveltiacms.app/docs/additions/administration#domains). Without it, the service refuses requests from a local development server.

### Security Checklist

Sveltia CMS Additions hands out tokens that can write to your repository, so take a few minutes to secure the accounts and the repository around it:

1. Turn on two-factor authentication for your Cloudflare account and your own account on the Git host. Give Cloudflare members the smallest role that works, and scope API tokens.
1. Keep `ADMIN_SECRET` in a password manager, and nowhere else.
1. Keep the service apart from projects other people can deploy to. By default, Cloudflare Pages builds and deploys every branch pushed to a connected repository, so anyone who can push a branch, including every editor, may be able to run code in your Cloudflare account. Since v1.5.1, the service refuses calls from other projects, but it can’t protect itself from someone who can deploy Workers to the account. Do one of these:
   - **Use a separate account:** deploy the service to a Cloudflare account of its own, with no other project in it. This is the safest choice.
   - **Turn off branch previews:** do this for every project in the account, not just the site’s. In the settings of a Pages project, go to **Build** > **Branch control** and set the preview branches to **None**. For a Worker deployed with Workers Builds, clear **Enable Preview Builds** in the same place. The CMS then can’t show [deploy preview links](https://sveltiacms.app/docs/deployments/previews) for unpublished entries.
1. Limit the service to the site’s repository: install the GitHub App on it only, use GitLab tokens with access to the project only, or give the Gitea or Forgejo bot accounts access to the repository only.
1. Protect the default branch and tags from force pushes and deletion:
   - **GitHub:** add a [ruleset](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets) that blocks force pushes and restricts deletions, without the app on its bypass list. The [GitHub section](https://sveltiacms.app/docs/additions/administration#branch-protection) of the Administration page warns you until there is one. Rulesets for a private repository require a [paid plan](https://docs.github.com/en/get-started/learning-about-github/githubs-plans). If you’re on the Free plan, give the editor role only to people you trust.
   - **GitLab:** keep the default branch protected, with force pushes off, and protect tags as well.
   - **Gitea and Forgejo:** add a branch protection rule for the default branch. As the bots aren’t admins of the repository, they can’t change it.
1. Move deployment secrets to environment secrets or protected variables limited to protected branches, so a change pushed through the CMS can’t reach them. On GitHub, environment secrets for a private repository also require a paid plan.
1. Check the [allowed domains](https://sveltiacms.app/docs/additions/administration#domains). List only sites you control where every port is yours, prefer exact host names to wildcards, and never use a wildcard on a domain where anyone can get a subdomain.
1. Add a [Content Security Policy](https://sveltiacms.app/docs/security/csp) to the CMS page.
1. Watch the [Sveltia CMS Additions releases](https://github.com/sveltia/sveltia-cms-additions/releases), and [update](https://sveltiacms.app/docs/additions/maintenance#updating) when the Administration page says a new version is out.

Source: https://sveltiacms.app/docs/additions/setup

---

## Sending Email

[Sveltia CMS Additions](https://sveltiacms.app/docs/additions) can send email to your users. This is optional. It’s used for:

- [links to sign in with](https://sveltiacms.app/docs/additions/users#signing-in-with-a-link-sent-by-email) instead of a password
- [notices about scheduled entries](https://sveltiacms.app/docs/additions/scheduling#how-its-published) that fail or are put on hold

You can use [Cloudflare Email Service](#cloudflare-email-service), which is the default, or [Resend or Postmark](#resend-or-postmark).

### Cloudflare Email Service

[Cloudflare Email Service](https://developers.cloudflare.com/email-service/get-started/send-emails/) needs a domain on Cloudflare DNS to send from.

To send email to anyone, it also needs the Workers Paid plan. On the Workers Free plan, it only sends to the [destination addresses](https://developers.cloudflare.com/email-service/configuration/destination-addresses/) verified in your account, up to 200, which may be enough for a small team.

1. In the Cloudflare dashboard, onboard your domain under **Compute** → **Email Service** → **Email Sending**. This adds the DNS records it needs.
1. Add a `send_email` binding named `EMAIL` to the `wrangler.jsonc` file of the repository the Deploy button created, as shown below, and push the change to deploy it.
1. In the [**Sign-In**](https://sveltiacms.app/docs/additions/administration#sign-in) section of the Administration page, enter a sender address on the domain and save.
1. Select **Send Test Email** to make sure it works.

```jsonc wrangler.jsonc
{
  // …
  "send_email": [{ "name": "EMAIL" }]
}
```

To offer sign-in links, turn on signing in with a link sent by email in the same section.

### Resend or Postmark

Instead of Cloudflare Email Service, Sveltia CMS Additions can send email through [Resend](https://resend.com/) or [Postmark](https://postmarkapp.com/), which work on any Workers plan and need no binding:

1. Verify the domain you send from with the provider: add it as a domain on Resend, or as a sender signature or domain on Postmark.
1. Create a Resend API key with sending access, or copy the server token of your Postmark server.
1. In the [**Sign-In**](https://sveltiacms.app/docs/additions/administration#sign-in) section of the Administration page, choose the provider under **Send email through**, enter the key under **API key** and a sender address on the verified domain, and save. Then select **Send Test Email**.

The key is encrypted with the rest of the service’s secrets and never shown again. Switching to the other provider needs its own key, and switching back to Cloudflare Email Service removes the saved one.

Source: https://sveltiacms.app/docs/additions/setup/email

---

## Preparing GitLab, Gitea or Forgejo

On GitLab, Gitea or Forgejo, [Sveltia CMS Additions](https://sveltiacms.app/docs/additions) needs a few things from you before you [run the setup wizard](https://sveltiacms.app/docs/additions/setup#running-the-setup-wizard). On GitHub, you can skip this page, because the wizard prepares everything.

### Configuring the CMS

[Configure the CMS](https://sveltiacms.app/docs/additions/setup#configuring-the-cms) as on GitHub, with these differences:

- **`base_url`:** This is still the Worker’s URL, not the URL of your instance.
- **`api_root`:** Point it at your instance if you use a self-managed one or Codeberg. The setup wizard takes the instance URL from it.
- **`name`:** For Forgejo, including Codeberg, use the [`forgejo` backend name](https://sveltiacms.app/docs/backends/gitea-forgejo#forgejo-backend-name). On Forgejo 15 or later, the service then limits the tokens it hands out to the site’s repository, which Gitea can’t do.

The instance needs a public host name. The service refuses IP addresses and local network names, such as ones ending in `.local` or `.internal`.

For example, on Codeberg:

```yaml YAML
backend:
  name: forgejo
  repo: owner/repo
  branch: main
  auth_type: additions
  base_url: https://sveltia-cms-additions.example.workers.dev
  api_root: https://codeberg.org/api/v1
```

```toml TOML
[backend]
name = "forgejo"
repo = "owner/repo"
branch = "main"
auth_type = "additions"
base_url = "https://sveltia-cms-additions.example.workers.dev"
api_root = "https://codeberg.org/api/v1"
```

```json JSON
{
  "backend": {
    "name": "forgejo",
    "repo": "owner/repo",
    "branch": "main",
    "auth_type": "additions",
    "base_url": "https://sveltia-cms-additions.example.workers.dev",
    "api_root": "https://codeberg.org/api/v1"
  }
}
```

```js JavaScript
{
  backend: {
    name: "forgejo",
    repo: "owner/repo",
    branch: "main",
    auth_type: "additions",
    base_url: "https://sveltia-cms-additions.example.workers.dev",
    api_root: "https://codeberg.org/api/v1",
  },
}
```

### GitLab

#### Access Tokens

The service needs two tokens with access to the site’s project. It hands them out to the people who sign in, depending on their [role](https://sveltiacms.app/docs/additions/users#roles):

| Token | Given to | GitLab role | Scopes |
| --- | --- | --- | --- |
| Editor token | Editors and admins | Developer | `api` |
| Viewer token | Viewers | Reporter | `read_api`, `self_rotate` |

The setup wizard refuses a token with the Maintainer or Owner role, which could change the project’s settings.

Use one of these kinds of token:

- **[Project access token](https://docs.gitlab.com/user/project/settings/project_access_tokens/)** (recommended): It’s available on the Premium and Ultimate tiers of GitLab.com, and on every tier of self-managed GitLab.
- **Personal access token of a [service account](https://docs.gitlab.com/user/profile/service_accounts/)**: Service accounts are available on the Premium and Ultimate tiers. Add the account to the project with the role above.
- **Personal access token of a user you create for the purpose**: Add the user to the project with the role above.

A project access token is the safer choice because everyone with a role holds its token. A personal access token with the `api` scope can also change the account it belongs to.

#### Token Rotation

As people with the same role share a token, it can’t be revoked for one person. Instead, the service rotates both tokens:

- when someone loses access, e.g. because they’re disabled or their role changes
- every week

Each token rotates itself, so the service needs no other access. A rotated token lasts 30 days, so the tokens keep working for a while should the rotations stop.

Anyone who holds a token could also rotate or revoke it on GitLab. If GitLab rejects a token, the service stops handing it out until an admin [enters new tokens](https://sveltiacms.app/docs/additions/administration#rejected-gitlab-tokens).

#### Protected Branches

By default, GitLab only lets Maintainers push to the default branch, which leaves out the editor token. Do one of the following:

- Allow Developers to push to the branch under **Settings** → **Repository** → **Protected branches** in the project.
- Use the [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial).

The [Git Host section](https://sveltiacms.app/docs/additions/administration#git-host) of the Administration page warns you until the editor token can push.

#### Sign-Ups by GitLab Group

To let people [sign up as members of a GitLab group](https://sveltiacms.app/docs/additions/users#sign-up-rules), the editor token must be able to see the group’s members.

A project access token belongs to the project only, so it can’t see the members of a private group. Use the token of a service account or a user instead, and add that account to the group as well, e.g. with the Guest role.

#### GitLab OAuth Application

This is optional. Without an OAuth application, people sign in with a username and password only. To let them [sign in with their GitLab account](https://sveltiacms.app/docs/additions/users#signing-in-with-github) as well:

1. Create an OAuth application on GitLab, e.g. under **Edit profile** → **Applications**.
1. Give it the `api` and `read_user` scopes, and keep **Confidential** checked.
1. Enter the redirect URI the setup wizard shows, which is your Worker URL followed by `/v1/auth/callback/gitlab`.
1. Enter the application ID and secret in the wizard.

### Gitea or Forgejo

#### Bot Accounts

The service needs two bot accounts, which are ordinary accounts you create for the purpose. Add both to the site’s repository as collaborators:

| Account | Used for | Repository access |
| --- | --- | --- |
| Editor bot | Editors and admins | Write |
| Viewer bot | Viewers | Read |

Set them up as follows:

- Don’t make them admins of the repository. The setup wizard refuses such accounts.
- Give them access to the site’s repository only. Gitea, and Forgejo before version 15, can’t limit a token to one repository, so a bot’s token reaches every repository the bot can.
- Don’t turn on two-factor authentication, because the service signs in as the bots with their passwords. It stores the passwords encrypted.

For each session, the service creates a token with the bot account of the person’s role, hands it out for an hour, then deletes it. It also deletes any tokens named after the site that it no longer knows of.

On Forgejo 15 or later, with the `forgejo` backend, the service limits each token to the site’s repository. It checks that this works when the connection is saved.

#### CORS

Turn on CORS for the instance, as for any use of the [Gitea/Forgejo backend](https://sveltiacms.app/docs/backends/gitea-forgejo#cors), and allow the `Authorization` header.

#### Sign-Ups by Organization

To let people [sign up as members of an organization](https://sveltiacms.app/docs/additions/users#sign-up-rules), add the editor bot to the organization. Otherwise, it only sees the members whose membership is public.

#### Gitea or Forgejo OAuth Application

This is optional. Without an OAuth application, people sign in with a username and password only. To let them [sign in with their account on the instance](https://sveltiacms.app/docs/additions/users#signing-in-with-github) as well:

1. Create an OAuth2 application on the instance, under **Settings** → **Applications**, as a confidential client.
1. Enter the redirect URI the setup wizard shows. It’s your Worker URL followed by `/v1/auth/callback/gitea`, or `/v1/auth/callback/forgejo` with the `forgejo` backend.
1. Enter the client ID and secret in the wizard.

Source: https://sveltiacms.app/docs/additions/setup/git-hosts

---

## Managing Several Sites

A single [Sveltia CMS Additions](https://sveltiacms.app/docs/additions) Worker can serve several sites, e.g. an agency’s clients. Each site is a _tenant_ with its own users, sessions, settings, connection to the Git host and data, kept in storage no other tenant can reach.

The site you [set up first](https://sveltiacms.app/docs/additions/setup) is the _default_ tenant, served at the root of the Worker. Other tenants are served under `/t/<ID>`.

### Adding a Site

You manage the tenants in the setup wizard of the default tenant’s CMS:

1. Select **Use Admin Secret** on the sign-in page, and enter the admin secret.
1. Select **Manage Other Sites**.
1. Add a site with an ID and an optional name. The ID can have 1 to 32 lowercase letters, digits and hyphens. It’s part of the tenant’s URL, so it can’t be changed later.
1. Copy the tenant’s URL, and use it as the `base_url` in that site’s CMS configuration, as shown below.
1. Run the [setup wizard](https://sveltiacms.app/docs/additions/setup#running-the-setup-wizard) in that site’s CMS. It creates the site’s first admin and connects its repository, with a GitHub App of its own on GitHub.

For example, for a tenant with the ID `acme`:

```yaml YAML
backend:
  name: github
  repo: acme/website
  auth_type: additions
  base_url: https://sveltia-cms-additions.example.workers.dev/t/acme
```

```toml TOML
[backend]
name = "github"
repo = "acme/website"
auth_type = "additions"
base_url = "https://sveltia-cms-additions.example.workers.dev/t/acme"
```

```json JSON
{
  "backend": {
    "name": "github",
    "repo": "acme/website",
    "auth_type": "additions",
    "base_url": "https://sveltia-cms-additions.example.workers.dev/t/acme"
  }
}
```

```js JavaScript
{
  backend: {
    name: "github",
    repo: "acme/website",
    auth_type: "additions",
    base_url: "https://sveltia-cms-additions.example.workers.dev/t/acme",
  },
}
```

### Managing Users of Each Site

Each tenant’s admins manage its users on the [Administration page](https://sveltiacms.app/docs/additions/administration) of that site’s CMS, as on a single site. An admin of one tenant can’t see or manage the others, so to manage several sites yourself, add yourself as an admin to each.

If nobody can sign in to a tenant any more, its setup wizard gets you back in with the admin secret, as described in [Getting Back In](https://sveltiacms.app/docs/additions/maintenance#getting-back-in).

### Deleting a Site

To delete a tenant, select the delete button next to it under **Manage Other Sites**, and type its ID to confirm. Its users, settings and comments are deleted, which can’t be undone.

Its GitHub App stays on GitHub, where you can delete it in the app’s settings. Likewise, its GitLab tokens and Gitea or Forgejo bot accounts stay on the Git host, where you can revoke or delete them.

### Limits and Alternatives

The tenants share the admin secret and the Free plan’s allowances:

- If you change `ADMIN_SECRET`, open the setup wizard of every tenant with the new secret, so each one keeps its data.
- Each tenant has its own data key, so [rotate it](https://sveltiacms.app/docs/additions/maintenance#rotating-the-data-key) for each one after a leak.

To keep clients apart at the Cloudflare account level as well, deploy a separate Worker for each instead, giving each its own Worker name. The Deploy button asks for it; from your computer, change `name` in `wrangler.jsonc` before the first deploy.

Source: https://sveltiacms.app/docs/additions/setup/multiple-sites

---

## Administration Page

Admins manage [Sveltia CMS Additions](https://sveltiacms.app/docs/additions) from the CMS itself. Select **Administration** in the toolbar, after the other pages, or on the Menu page on a small screen. The page has a section for each topic, listed in its sidebar.

![The User Management page showing a list of users](https://sveltiacms.app/images/landing/administration-light.webp?20261229)

Every setting of Sveltia CMS Additions lives in the service’s database, not in the CMS configuration or in Cloudflare. Secret values, such as the GitHub App’s private key, the GitLab tokens or the bot accounts’ passwords, are write-only: the CMS can replace them, but never reads them back.

When a new version of Sveltia CMS Additions is out, the page shows a notice with a link to the release notes. See [Updating](https://sveltiacms.app/docs/additions/maintenance#updating).

**CMS Configuration**

With [developer mode](https://sveltiacms.app/docs/ui#developer-mode) turned on, or when working with a local repository, the Administration page also has a **CMS Configuration** section, where you can edit the configuration file with the [Configuration Editor](https://sveltiacms.app/docs/ui/config-editor). It’s there with or without Sveltia CMS Additions.

### Site Settings

Lists the [admin-only files](https://sveltiacms.app/docs/collections/singletons#admin-only-files), i.e. the singletons with the `admin: true` option, with their status and any unsaved drafts. Select a file to edit it. Unlike the settings in the other sections, these files are part of your site’s repository.

The section comes first in the sidebar, and only appears if there’s at least one such file. It doesn’t need Sveltia CMS Additions: without it, everyone who signs in can open the section.

### Users

Lists the people who can sign in, and lets you add them, change their roles, reset their passwords, sign them out, and disable or delete their accounts. See [Users and Roles](https://sveltiacms.app/docs/additions/users) for details.

### Sign-In

- **Allow signing in with …**, e.g. **Allow signing in with GitHub**: shows a button to sign in with the Git host on the sign-in page. On GitLab, Gitea and Forgejo, it works once the connection has an OAuth application. See [Signing In with the Git Host](https://sveltiacms.app/docs/additions/users#signing-in-with-github).
- **Allow signing in with a link sent by email:** shows an **Email Me a Sign-In Link** button on the sign-in page. It needs the service to [send email](https://sveltiacms.app/docs/additions/setup/email), and a **Sender address** on a domain set up to send from. The **Sender name** is optional. **Send Test Email** sends an email to your own address, so you find out right away if the sender doesn’t work. See [Signing In with a Link Sent by Email](https://sveltiacms.app/docs/additions/users#signing-in-with-a-link-sent-by-email).
- **Show only the email link on the sign-in page:** the sign-in page only asks for an email address, for a site where everyone signs in by email. It can only be changed while signing in with a link is on. See [Email-Only Sign-In Page](https://sveltiacms.app/docs/additions/users#email-only-sign-in-page).
- **Send email through:** Cloudflare Email Service, or [Resend or Postmark](https://sveltiacms.app/docs/additions/setup/email#resend-or-postmark) with its **API key**. The key is encrypted and never shown again; enter a new one only to replace it.
- **Sign-Up Rules:** lets the members of a GitHub organization, a GitLab group, or a Gitea or Forgejo organization sign in without being added first. A rule that lets in only the group’s public members, or nobody, shows a warning saying why. See [Sign-Up Rules](https://sveltiacms.app/docs/additions/users#sign-up-rules).
- **Allow people to sign up with these rules:** turn it off to pause sign-ups through the rules. [**Start Over**](https://sveltiacms.app/docs/additions/maintenance#lost-admin-secret) in the setup wizard turns it off too, as it unlinks everyone’s account on the Git host. Link your existing users again first, then select **Turn Sign-Ups Back On**. Otherwise, signing in with the Git host would give them new accounts, even if their old ones were disabled.

Signing in with a username and password is always available.

A link sent by email only leads to the CMS page these settings were last saved from on that domain, so its sign-in code can’t end up on another page of the site. If people use the CMS on more than one domain, e.g. your production site and `localhost`, save the settings once from each. Until then, the sign-in page on that domain doesn’t offer the link, and the Sign-In section there reminds you to save.

### Domains

Lists the sites that can use the service, one host name per line. The service refuses requests from any other site, and after someone signs in with the Git host, it only sends them back to one of these sites.

- A wildcard (`*`) matches any subdomain: `*.example.com` matches `www.example.com`, but not `example.com`. It’s only accepted at the start of a host name, followed by at least two parts, so `example.*` and `*.com` are refused.
- A host name matches any port on that host, so only list hosts where every port is yours.
- Sites must use HTTPS, except `localhost` and `127.0.0.1`, which work over HTTP when you list them.
- The site you’re using can’t be removed, so you can’t lock yourself out.

The setup wizard adds your site for you. Prefer exact host names to wildcards: a wildcard trusts every subdomain, including one someone else might take over, such as a forgotten preview deployment. Never use one for a domain where anyone can get a subdomain, as in `*.pages.dev` or `*.netlify.app`: the list also decides where sign-ins are sent back to, so a site someone else controls could receive a sign-in meant for yours.

Changes take effect within a minute.

### GitHub

This section is shown for a site on GitHub. Other Git hosts have the [Git Host](#git-host) section instead.

It shows the GitHub App, the repository it’s installed on and whether it works. If something is wrong, e.g. the app has been uninstalled or suspended, it says what to do. Select **Check Again** after fixing it.

#### Branch Protection

The section warns you until a [ruleset](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets) protects the default branch from force pushes and deletion, without the app on its bypass list. Otherwise, anyone with the editor role could rewrite the branch’s history or delete it, since the app’s tokens can write to it. **Open Repository Rules** takes you to the settings on GitHub.

On GitHub’s Free plan, rulesets aren’t available for private repositories, so the branch isn’t protected even if you don’t see the warning. To protect it, upgrade to a [paid plan](https://docs.github.com/en/get-started/learning-about-github/githubs-plans) or make the repository public.

#### Deploy Preview Permissions

To link entries to their [deploy previews](https://sveltiacms.app/docs/deployments/previews), the app reads the check runs and deployments that hosting services report them in: Cloudflare Pages uses check runs, and Vercel and GitHub Pages use deployments. An app created before Sveltia CMS Additions asked for these permissions doesn’t have them, so the section warns you, and preview links don’t appear for anyone who signs in through the service. Everything else keeps working. To add them:

1. Select **Open App Permissions**. Under **Repository permissions**, set **Checks** and **Deployments** to **Read-only**, then save the changes.
1. Select **Open Installation Settings**, and accept the new permissions GitHub asks you to review.
1. Select **Check Again**.

Once **Check Again** finds them accepted, new tokens include them. People already signed in get them with their next token, within an hour.

#### Private Key

The service signs its requests to GitHub with the app’s private key. When the key has been lost, e.g. because the admin secret was replaced, or GitHub no longer accepts it, the page says so and shows the steps below. To replace a key that still works, e.g. because it may have been exposed, select **Replace Private Key** first.

1. Select **Open App Settings** and generate a new private key on GitHub.
1. Select **Upload Private Key**, and choose the `.pem` file GitHub downloaded.
1. Delete the old key on GitHub.

#### Commit Author

Chooses who appears as the author of changes saved by people who don’t [sign in with GitHub](https://sveltiacms.app/docs/additions/users#signing-in-with-github):

- **The person who made the change** (default): commits carry the person’s name and email. GitHub links them to the person’s profile when the email belongs to a GitHub account. Without an email, the address is made from the username, such as `jane@users.noreply.example.com`, so it can’t match anyone’s GitHub account.
- **The GitHub App, with the person as co-author**: commits are made by the app, with a `Co-authored-by` trailer naming the person.

GitHub only signs commits that the app authors. If a ruleset requires [signed commits](https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification), choose the app; otherwise GitHub refuses the commits.

Either way, pushes, pull requests and merges made through the [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial) show the app on GitHub, because GitHub records who made the request.

People who sign in with GitHub always commit as themselves, with their own account.

There’s no such setting on GitLab, Gitea or Forgejo, where commits always carry the person’s name. See [Commits](https://sveltiacms.app/docs/additions/users#commits).

### Git Host

This section is shown for a site on GitLab, Gitea or Forgejo. It shows the connection the [setup wizard](https://sveltiacms.app/docs/additions/setup#running-the-setup-wizard) made, and whether it works:

- the instance and the project or repository
- on GitLab, the user each token belongs to and when it expires, which changes as the service rotates the tokens
- on Gitea and Forgejo, the bot accounts, and whether the tokens the service hands out are limited to the repository, which takes Forgejo 15 or later
- whether the connection has an OAuth application, for [signing in with the Git host](https://sveltiacms.app/docs/additions/users#signing-in-with-github)

If something is wrong, e.g. a token has been revoked, or a bot’s password has changed or it has turned on two-factor authentication, it says so. Select **Check Again** after fixing it. On GitLab, it also warns while the editor token can’t push to the default branch, which [GitLab protects](https://sveltiacms.app/docs/additions/setup/git-hosts#protected-branches) by default.

On Forgejo, the service checks that tokens can be limited to the repository when the connection is saved. If it couldn’t confirm that, the section warns you. A connection saved before the service made this check shows the warning too. [Replace the connection](#replacing-the-connection) to check again. If the warning stays, upgrade to Forgejo 15 or later, and until then give the bot accounts access to the site’s repository only.

#### Rejected GitLab Tokens

If a token is rotated or revoked on GitLab outside the service, the service stops handing it out, and the section says GitLab doesn’t accept it. Enter new tokens with [**Replace Connection**](#replacing-the-connection). If someone rotated the old token, they hold its replacement, so revoke that one on GitLab.

People who need the rejected token can’t sign in until then, and are told to ask an admin. Admins use the editor token, so if that’s the rejected one, an admin who signs in sees **New GitLab Tokens Needed** on the sign-in page instead. Enter the new tokens there and select **Replace Connection** to continue.

#### Replacing the Connection

**Replace Connection** connects the service again, with new tokens or bot accounts, e.g. after revoking a token, changing a bot’s password or renaming the repository. Enter them all again, as the service never shows the stored ones. Leave the OAuth fields empty to keep the current application, or check **Remove the OAuth application**.

On GitLab, revoke the old tokens afterwards: the service no longer knows them. When the admin secret has been replaced without the old one, the stored tokens or passwords can’t be read anymore, and the section asks you to enter them again.

Changing the instance URL, e.g. to move from a self-managed GitLab to GitLab.com, leaves the OAuth application behind, so its secret never reaches the new instance: enter one from the new instance. The tokens of people who signed in with their own account are revoked, and their accounts are unlinked, as user IDs on the new instance belong to other people. Enter each person’s username on the new instance again in the [Users](https://sveltiacms.app/docs/additions/users#managing-users) section, or give them a password with **Reset Password**. Admins who can only sign in with the old instance lose access once their session ends, so have another admin give them a password first, or use **Reset Admin Password** in the [setup wizard](https://sveltiacms.app/docs/additions/setup#running-the-setup-wizard) afterwards.

### Credentials

Holds API keys and the deploy hook for everyone who signs in, so nobody has to enter them separately. Keys can be shared for every service that takes one:

- [AI services](https://sveltiacms.app/docs/integrations/ai)
- the [web search](https://sveltiacms.app/docs/integrations/ai/assistant#searching-the-web) service of the AI Assistant
- [cloud storage](https://sveltiacms.app/docs/media/cloud) providers
- [stock photo and video](https://sveltiacms.app/docs/integrations/stock-photos) providers
- [YouTube search](https://sveltiacms.app/docs/fields/video#searching-youtube)

The groups appear when the CMS configuration turns the services on. The deploy hook works like one entered in the [settings](https://sveltiacms.app/docs/deployments/manual#other-ci-cd-providers).

A key someone enters in their own settings takes precedence over the shared one. Their settings show a shared key as “Provided by your administrator”, without revealing it, and the shared keys are forgotten when they sign out.

**Shared keys aren’t secret from your team**

The CMS calls these services from the browser, so anyone who can sign in can read the shared keys, viewers included. Only share keys you’re happy for the whole team to have, and prefer keys limited to the services and quotas the CMS needs.

Anyone who signs in can also use a shared AI key to [describe images](https://sveltiacms.app/docs/integrations/ai/images#image-description), e.g. to write alternative text. The provider charges you for each request.

A shared Google Gemini or OpenAI key can be used to [generate images](https://sveltiacms.app/docs/integrations/ai/images#image-generation) as well. You can [turn that off](https://sveltiacms.app/docs/ui/image-creation#choosing-the-methods) in the CMS configuration.

### Audit Log

A read-only list of what has happened in the service, newest first. Each row shows when it happened, who did it, the action, what it happened to, and any extra details as JSON. It covers events such as sign-ins, changes to users and settings, deleted comments, and emails that couldn’t be sent. A row with no user was done with the admin secret or by the service itself. Older events load as you scroll to the end of the list.

This section requires Sveltia CMS v5.12.0 or later and Sveltia CMS Additions v1.4.0 or later. With an older version of the service, the section isn’t listed until you [update](https://sveltiacms.app/docs/additions/maintenance#updating) it.

Source: https://sveltiacms.app/docs/additions/administration

---

## Maintaining Sveltia CMS Additions

Once [Sveltia CMS Additions](https://sveltiacms.app/docs/additions) is set up, it needs little attention apart from updates. This page also covers what to do if you move your repository, lose access or suspect a leak.

### Updating

When a new version is out, admins see a notice with a link to the release notes on the [Administration page](https://sveltiacms.app/docs/additions/administration).

Dependabot also opens a pull request in your copy of the repository. Merge it, and Workers Builds deploys the update. The service applies its own database changes, so there’s nothing else to run.

To update without Dependabot, change the version of `@sveltia/cms-additions` in `package.json`, run `pnpm install`, and commit both `package.json` and `pnpm-lock.yaml`. The build can fail if the two files don’t match.

Don’t change `wrangler.jsonc` unless the release notes ask you to, apart from adding the [email binding](https://sveltiacms.app/docs/additions/setup/email#cloudflare-email-service).

#### Going Back to an Older Release

Within a major version, you can go back to the previous release if an update causes a problem.

There’s one exception: an older release may not be able to unlock a data key that a newer one created or replaced, e.g. on a new site or after **Start Over** or **Rotate Data Key**. It then reports the key as locked. Update again in that case.

**Warning**

Don’t select **Start Over** on the older release, which would discard the stored secrets.

### Renaming or Moving the Repository

#### On GitHub

**Renaming** the repository doesn’t break anything. The service knows it by its ID and picks up the new name, which the [GitHub section](https://sveltiacms.app/docs/additions/administration#github) of the Administration page then shows. Change `repo` in the CMS configuration to the new name as well, because GitHub redirects the old name only until another repository takes it.

**Moving** the repository to another owner takes it out of the GitHub App’s installation. Install the app for the new owner, with the repository selected, then run the [setup wizard](https://sveltiacms.app/docs/additions/setup#running-the-setup-wizard) again to record the installation.

#### On GitLab, Gitea or Forgejo

1. If you use [bot accounts](https://sveltiacms.app/docs/additions/setup/git-hosts#bot-accounts), give them access to the repository under its new owner if they need it.
1. Change `repo` in the CMS configuration.
1. Replace the connection in the [Git Host section](https://sveltiacms.app/docs/additions/administration#git-host) of the Administration page with the new path, entering the tokens or the bot accounts again.

### Getting Back In

If no admin can sign in, use the [setup wizard](https://sveltiacms.app/docs/additions/setup#running-the-setup-wizard) again. Select **Use Admin Secret** on the sign-in page to open it.

Wrong admin secrets are rate limited. After 10 wrong attempts, the wizard refuses you for up to 10 minutes, even with the right secret. Other people’s wrong attempts can’t lock you out.

#### Forgotten Admin Password

Open the wizard with the admin secret, and select **Reset Admin Password**. You can reset the password of an admin or create a new admin.

#### Changed Admin Secret

If you replace the admin secret but still know the old one, the wizard asks for the old one and keeps everything as it is. Nobody is signed out.

If you’ve replaced it because it may have leaked, [rotate the data key](#rotating-the-data-key) as well.

#### Lost Admin Secret

Set a new admin secret in the Cloudflare dashboard, open the wizard with it, and select **Start Over**. The stored secrets can’t be read without the old admin secret, so they’re deleted. Passwords are kept, but everyone is signed out.

Then set these up again:

1. If no admin can sign in with a password, reset one in the wizard.
1. Restore the connection to the Git host: [upload the GitHub App’s private key](https://sveltiacms.app/docs/additions/administration#github), or [enter the GitLab tokens or the bot accounts](https://sveltiacms.app/docs/additions/administration#git-host).
1. Enter the other secrets again, such as shared [credentials](https://sveltiacms.app/docs/additions/administration#credentials).
1. Link people’s accounts on the Git host again by entering each username in the [Users](https://sveltiacms.app/docs/additions/users#managing-users) section.
1. Turn [sign-ups by rule](https://sveltiacms.app/docs/additions/users#sign-up-rules) back on if you use them. They’re paused until you do.

### Rotating the Data Key

The service encrypts its stored secrets with a data key, which the admin secret protects. Changing the admin secret keeps the same data key, so someone who had the old secret and a copy of the database still has that key.

After a suspected leak:

1. Set a new admin secret in the Cloudflare dashboard. The wizard can generate one: select **Generate a Secret**.
1. Open the wizard with it, enter the old one under **Previous admin secret**, and select **Unlock**.
1. Under **Data Key**, select **Rotate Data Key** and confirm. The button is disabled while the admin secret doesn’t look random.
1. Create new keys, tokens and passwords at your Git host and the other services to replace the ones stored in the service, then enter them again. Rotating can’t take back what may have been read from the database already.

Rotating the data key has these effects:

- Everything stored is encrypted with a new key.
- Everyone is signed out, including you.
- The Git tokens the service handed out are revoked. On GitLab, the shared tokens are rotated instead.
- Connections, accounts on the Git host and passwords are kept.

Source: https://sveltiacms.app/docs/additions/maintenance
