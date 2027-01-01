# Sveltia CMS Additions

Sveltia CMS Additions, the free, self-hosted Cloudflare Worker that adds team features: how it works, users and roles with sign-in without a Git host account, entry locks, comments, and scheduled publishing and deletion. For deploying, administering and maintaining it, see `additions-setup.md`. For regular Git backend authentication, see `backends-git-hosts.md`.

Generated from the Sveltia CMS documentation. Do not edit by hand.

## Sveltia CMS Additions

Sveltia CMS Additions is a free, open-source service that adds the features a team needs to Sveltia CMS. You deploy it to your own Cloudflare account, on the Workers Free plan, and connect it to your site’s repository on GitHub, GitLab, Gitea or Forgejo.

It provides:

- [user management](https://sveltiacms.app/docs/additions/users) with admin, editor and viewer roles, and sign-in with a username and password, so people don’t need an account on the Git host
- [entry locks](https://sveltiacms.app/docs/additions/collaboration#entry-locks), so two people don’t edit the same entry at once by accident, and a list of [who else has an entry open](https://sveltiacms.app/docs/additions/collaboration#who-else-has-an-entry-open), both updated in real time
- a [Conversation panel](https://sveltiacms.app/docs/additions/collaboration#conversation-panel) for comments on each entry, which appear in everyone’s open tabs as they’re posted
- [scheduled publishing](https://sveltiacms.app/docs/additions/scheduling), which publishes an unpublished entry, or deletes a published one, at a set time, even when no one has the CMS open, and [rebuilds the site](https://sveltiacms.app/docs/additions/scheduling#rebuilding-on-future-dates) when a future-dated entry’s date comes
- [shared credentials](https://sveltiacms.app/docs/additions/administration#credentials): API keys and a deploy hook that an admin enters once for everyone
- an [Administration page](https://sveltiacms.app/docs/additions/administration) in the CMS to manage all of it. It also has a read-only [audit log](https://sveltiacms.app/docs/additions/administration#audit-log) of who did what
- [multi-tenancy](https://sveltiacms.app/docs/additions/setup/multiple-sites): several sites on one deployment, each with its own users and data — useful for agencies

To get started, follow the [setup guide](https://sveltiacms.app/docs/additions/setup).

### How It Works

Sveltia CMS Additions runs as a [Cloudflare Worker](https://www.cloudflare.com/products/workers/), with a [Durable Object](https://developers.cloudflare.com/durable-objects/) that stores its data. It connects to your repository in the way each Git host allows:

- **GitHub:** through a GitHub App of its own, which the setup wizard creates for you.
- **GitLab:** with two access tokens you create, one for editors and admins and one for viewers. The service rotates them itself.
- **Gitea and Forgejo:** with two bot accounts you create, one for editors and admins and one for viewers. The service creates a token for each session with them.

From then on, it works the same way on every Git host:

- **Signing in:** people sign in to the service rather than to the Git host. It checks their account and role, then gives the browser a token for your site’s repository, limited to what their role allows.
- **Editing:** the CMS uses that token to talk to the Git host directly. Content never passes through the service, so loading, editing and saving are just as fast as with any other sign-in.
- **Staying signed in:** the CMS gets a new token from the service about once an hour.
- **Collaborating:** each CMS tab keeps a WebSocket connection to the service, which pushes entry locks, comments, schedules and who has an entry open to every tab in real time, without a reload. Idle connections hibernate, so they cost nothing.
- **Publishing on schedule:** the service merges the pull request of a [scheduled entry](https://sveltiacms.app/docs/additions/scheduling) at its time, with the connection to the Git host. It’s the only time the service changes the repository itself.

If the service goes down, people who are already signed in keep working until the CMS needs a new token, within an hour. Entry locks show a notice that they’re unavailable, and saving still works.

#### Cost

Sveltia CMS Additions is designed to run on the [Workers Free plan](https://developers.cloudflare.com/workers/platform/pricing/). It only handles sign-in, the hourly token refresh, user management, comments and small WebSocket messages, so a typical team stays well within the free allowances. The service is MIT-licensed, with no subscription and no usage fees of its own.

#### Security

- **Passwords:** they never leave the browser. The CMS derives a hash from the password with PBKDF2 (600,000 iterations) before sending it, and the service hashes that again before storing it.
- **Secrets:** sensitive data, such as the GitHub App’s private key, the GitLab tokens or the bot accounts’ passwords, is stored encrypted, under a key protected by the admin secret you choose when deploying. If the secret may have leaked, you can [rotate that key](https://sveltiacms.app/docs/additions/maintenance#rotating-the-data-key).
- **Revocation:** demoting, disabling or signing out a user revokes their tokens on the Git host right away, rather than waiting for them to expire. On GitLab, where everyone with a role shares a token, demoting, disabling or deleting someone rotates the tokens instead, so the ones they had stop working.
- **Allowed domains:** only the sites you list can use the service. An empty list allows none.

The [setup guide](https://sveltiacms.app/docs/additions/setup#security-checklist) ends with a checklist for securing your accounts and repository.

### Requirements

- Sveltia CMS v0.271.0 or later, or v5.2.0 or later on GitLab, Gitea and Forgejo.
- One of these backends:
  - the [GitHub backend](https://sveltiacms.app/docs/backends/github), on GitHub.com, as GitHub Enterprise isn’t supported yet
  - the [GitLab backend](https://sveltiacms.app/docs/backends/gitlab), on GitLab.com or a self-managed instance
  - the [Gitea/Forgejo backend](https://sveltiacms.app/docs/backends/gitea-forgejo), on a Gitea or Forgejo instance, including Codeberg
- A Cloudflare account. The Free plan is enough.
- For a self-managed GitLab, Gitea or Forgejo instance, a public host name. IP addresses and local network names, such as ones ending in `.local` or `.internal`, are refused.
- On the Git host:
  - **GitHub:** an account that can create a GitHub App and install it on the site’s repository.
  - **GitLab:** two [access tokens](https://sveltiacms.app/docs/additions/setup/git-hosts#access-tokens), e.g. project access tokens, which the project’s Maintainers can create.
  - **Gitea and Forgejo:** two [bot accounts](https://sveltiacms.app/docs/additions/setup/git-hosts#bot-accounts) added to the repository as collaborators, and CORS turned on for the instance.

### Limitations

- Tokens can’t be limited to certain files or branches on any Git host, so roles apply to the whole repository.
- Gitea and Forgejo before version 15 can’t limit a token to one repository, so give their bot accounts access to the site’s repository only. Forgejo 15 and later can, and the service does on the `forgejo` backend.
- Someone with their own access to the repository on the Git host, who also has a CMS account, keeps that access. Giving them the viewer role only makes the CMS read-only for them.
- For now, people can only sign in with a username and password, or with their account on the Git host. Other identity providers are planned.

### Planned Features

- Support for other serverless platforms, such as Vercel and Netlify
- More sign-in methods, including Google, OpenID Connect providers and Cloudflare Access
- Passkeys and two-factor authentication
- Granular access control for users and roles, including the ability to restrict access to specific collections and locales[^4]
- Proxy for services that don’t support [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS), such as [Cloudflare Images](https://github.com/sveltia/sveltia-cms/discussions/1055), [DeepL Translate](https://github.com/sveltia/sveltia-cms/issues/437) and [Git LFS support for GitHub](https://github.com/sveltia/sveltia-cms/discussions/353)[^3]

### Showcase

You can find real-world examples of sites using Sveltia CMS Additions in our [showcase](https://sveltiacms.app/showcase?feature=additions).

<!-- prettier-ignore-start -->

[^3]: Netlify/Decap CMS [#1206](https://github.com/decaporg/decap-cms/issues/1206)

[^4]: Netlify/Decap CMS [#7303](https://github.com/decaporg/decap-cms/issues/7303)

Source: https://sveltiacms.app/docs/additions

---

## Users and Roles

With [Sveltia CMS Additions](https://sveltiacms.app/docs/additions), people sign in to the CMS with an account the service manages, rather than with their own account on the Git host. Admins add people in the **Users** section of the [Administration page](https://sveltiacms.app/docs/additions/administration) and give each a role.

### Roles

Each user has one of three roles:

| Role   | What they can do                                                                    |
| ------ | ----------------------------------------------------------------------------------- |
| Admin  | Everything an editor can, plus manage users and settings on the Administration page |
| Editor | Create, edit, delete and publish content and assets, and trigger deployments        |
| Viewer | Browse content and assets, and comment on entries, without changing anything        |

For a viewer, the whole CMS is read-only, as if the global [`readonly` option](https://sveltiacms.app/docs/collections/entries/operations#making-content-read-only) were set, with a message saying they have view-only access. They can’t trigger deployments, and they never take [entry locks](https://sveltiacms.app/docs/additions/collaboration#entry-locks), but they can still use the [Conversation panel](https://sveltiacms.app/docs/additions/collaboration#conversation-panel).

The role is enforced by the Git host as well as by the CMS: the token a viewer gets can only read the repository, while an editor’s or an admin’s can write to it. On GitHub and Forgejo 15 or later, and with GitLab project access tokens, the token is limited to the site’s repository. On Gitea and older Forgejo, it reaches every repository its bot account can, so give the bots [access to the site’s repository only](https://sveltiacms.app/docs/additions/setup/git-hosts#bot-accounts).

There must always be at least one admin, and admins can’t disable or delete their own account.

#### Changing a Role

Select **Edit User** in the options menu of the user’s row, and choose a new role. Demoting someone takes effect at once: their tokens are revoked on the Git host, or rotated on GitLab, where everyone with a role shares them, and their open CMS tabs switch to the new role the next time the CMS calls the Git host. Unsaved changes stay in the local draft backup.

A promotion takes effect when the CMS next renews its token, which happens within an hour, or straight away if the user signs in again.

### Adding Users

In the **Users** section, select **Add User** and enter:

- **Username:** 3 to 30 lowercase letters, digits, dots, hyphens or underscores, used to sign in. It can’t be changed later.
- **Name:** shown in the CMS, e.g. on [entry locks](https://sveltiacms.app/docs/additions/collaboration#entry-locks) and comments, and used as the [commit author](https://sveltiacms.app/docs/additions/administration#commit-author).
- **Email:** optional. It’s used as the commit author’s email, so the Git host can link commits to the person’s account there.
- **Role:** admin, editor or viewer.
- **GitHub username**, or GitLab, Gitea or Forgejo username: optional. With one, the person [signs in with that account](#signing-in-with-github) instead of a password. The field appears once signing in with the Git host is turned on.
- **Sign in with a link sent by email:** the person [signs in with a link](#signing-in-with-a-link-sent-by-email) sent to their email address instead of a password, so they need an email address. The option appears once signing in with a link sent by email is turned on, and it’s selected by default when the sign-in page [only asks for an email address](#email-only-sign-in-page). You can still give them a password later with **Reset Password**.

Without a username on the Git host or a link sent by email, the CMS shows the username and a temporary password once, each with a button to copy it. Give them to the person, who chooses their own password the first time they sign in. Passwords must have at least 12 characters.

If the person has an email address, **Email to** opens your email app with a message ready to send: their username, the temporary password and a link that opens the CMS with both filled in on the sign-in form. The details are taken out of the address as soon as the CMS reads them, and the person still signs in and chooses their own password. **Reset Password** offers the same button, with a message saying the password has been reset.

Sveltia CMS Additions only sends email for sign-in links, so there are no automatic invitations or password reset emails: admins hand out temporary passwords, from their own email app or otherwise.

#### Managing Users

The users list shows each person’s role, how they sign in, when they last signed in and their status:

- **Active:** can sign in.
- **Temporary password:** hasn’t chosen their own password yet.
- **Waiting for first sign-in:** was added with a username on the Git host, and hasn’t signed in yet.
- **Disabled:** can’t sign in.

The options menu in each row lets you:

- **Edit User:** changes the user’s name, email, role and, when signing in with the Git host is on, their username on the Git host. The username can’t be changed. The Git host username of someone who can only sign in with the Git host can’t be removed until they have a password, which **Reset Password** gives them.
- **Reset Password:** gives the user a new temporary password and signs them out everywhere.
- **Sign Out Everywhere:** ends all their sessions.
- **Disable User** and **Enable User:** turns sign-in off or on for the account. Disabling signs them out and revokes their tokens.
- **Delete User:** removes the account. This can’t be undone. Their comments stay, attributed to a deleted user.

To remove someone who could sign up again through a [sign-up rule](#sign-up-rules), disable their account rather than delete it: a deleted account would be created again the next time they sign in.

### Signing In

The sign-in page shows a username and password form. When they’re turned on, it also shows a button to sign in with the Git host, e.g. **Sign In with GitHub**, and an **Email Me a Sign-In Link** button. A site where everyone signs in by email can show [only an email address field](#email-only-sign-in-page) instead.

Sessions end after a day without use, and after 7 days in any case. The CMS renews the token in the background while the session lasts, so nobody has to sign in again in the middle of their work. Repeated failed sign-ins are rate limited.

#### Your Account

Open **Settings** from the account menu, at the top right, or from the **Menu** page on a small screen, and select the **Account** tab. There you can change your name, which is also used as the author of your commits. Your username can’t be changed, and only an admin can change your email address, so nobody can make their commits look like someone else’s.

To change your password, enter your current password and a new one in the **Password** section. You stay signed in on that device, and are signed out everywhere else.

Passwords never leave the browser: the CMS derives a hash from the password before sending it, so the service never sees it.

#### Signing In with the Git Host

An admin can turn on signing in with the Git host in the [**Sign-In**](https://sveltiacms.app/docs/additions/administration#sign-in) section of the Administration page. People who sign in this way get a token for their own account on the Git host, so their changes are committed as them, and their access to the repository is what the Git host allows them. On GitLab, Gitea and Forgejo, it takes an OAuth application, which you enter when [connecting the Git host](https://sveltiacms.app/docs/additions/setup#running-the-setup-wizard).

Signing in with the Git host never creates an account by itself. Someone can only sign in this way if an admin has added them with their username on the Git host, or if a [sign-up rule](#sign-up-rules) covers them. The account is tied to their user ID there, so it keeps working if the person renames their account.

People with a password account can also select **Link … Account** in the account menu, e.g. **Link GitHub Account**, to sign in with the Git host from then on.

Signing in this way happens in a popup window, which relies on a cookie on the service’s domain, so the browser has to allow cookies there.

#### Signing In with a Link Sent by Email

An admin can turn on signing in with a link sent by email in the [**Sign-In**](https://sveltiacms.app/docs/additions/administration#sign-in) section of the Administration page, once the service [can send email](https://sveltiacms.app/docs/additions/setup/email). On the sign-in page, select **Email Me a Sign-In Link** and enter your username or email address. The service emails you a link, and opening it signs you in.

The email also has an 8-digit code. If you read your email on another device, such as your phone, enter the code on the sign-in page you asked from, under **Code from the email**, instead of opening the link.

How it works:

- The link and the code work once, within 15 minutes. Using one uses up the other.
- They only work in the browser you asked from. Opening the link signs you in, both in the new tab and in the tab you asked from. Someone the email is forwarded to can’t use either.
- After three wrong codes, the link and the code stop working, and you need to ask for a new one.
- After five wrong codes in 24 hours, across all the links sent to one person, codes are refused until the 24 hours are up. Links still work.
- Links are only sent to people with an email address on their account. Only admins set email addresses.
- They aren’t sent to disabled accounts, or to people with a temporary password, who have to sign in with it and choose their own password first.
- The sign-in page says the same whether or not there is such an account, so nobody can find out who has one this way.
- Asking for links is rate limited, for each username or email address and for each visitor, and a user gets at most 10 links a day.

Anyone who can read your email can sign in as you this way, so protect your email account as you would a password. Never give the code to anyone: nobody, not even an admin, needs it.

##### Email-Only Sign-In Page

If everyone on your site signs in by email, an admin can turn on **Show only the email link on the sign-in page** in the [**Sign-In**](https://sveltiacms.app/docs/additions/administration#sign-in) section of the Administration page. The sign-in page then only asks for an email address, with a **Sign In with a Link** button, and the button to sign in with the Git host if that’s turned on. **Sign In with a Password** below them opens the usual form, for admins and anyone else with a password, in case email stops working.

Admins can add people who [only sign in with a link](#adding-users), so they never have a password to forget. If signing in with a link is turned off later, the sign-in page goes back to the usual form, and the Administration page warns you about the people who could then no longer sign in.

#### Sign-Up Rules

By default, only admins add people. A sign-up rule lets the members of a GitHub organization, a GitLab group, or a Gitea or Forgejo organization sign in with the Git host without being added first. Add rules in the [**Sign-In**](https://sveltiacms.app/docs/additions/administration#sign-in) section of the Administration page. How they work:

- The service must be able to see who belongs to the group:
  - **GitHub:** the GitHub App must be installed on the organization.
  - **GitLab:** the group must contain the project, at any level, and the editor token must be able to see its members. A project access token can’t see those of a private group, so [use another kind of token](https://sveltiacms.app/docs/additions/setup/git-hosts#sign-ups-by-gitlab-group) for such rules.
  - **Gitea and Forgejo:** the organization must own the repository. The editor bot sees all its members only if it belongs to the organization; otherwise, only those whose membership is public can sign up.
- A rule for a group whose members the service can’t see at all is refused when you add it. The Sign-In section warns under a rule that lets in only the public members, or nobody, e.g. after the tokens have been replaced.
- A rule gives new accounts the editor or viewer role, never admin. Promote people by hand when needed.
- Admins can pause sign-ups through the rules, and [**Start Over**](https://sveltiacms.app/docs/additions/maintenance#lost-admin-secret) in the setup wizard does too. See [Sign-In](https://sveltiacms.app/docs/additions/administration#sign-in).
- The person is checked against the rule every time they sign in with the Git host, and at least once an hour while they keep using the CMS. Someone who has left the group is turned away or signed out, and their account is disabled.
- If the Git host can’t tell, e.g. while it’s down or after the group has been renamed, the sign-in fails, but the account stays as it is.

An account created by a rule shows an **Adopt Account** option. Adopting it turns it into an ordinary account, which no longer depends on the rule. Promoting someone to admin adopts their account too.

### Commits

People who sign in with the Git host, or have linked their account there, commit as themselves.

Everyone else saves with the token the service hands out:

- **GitHub:** the site’s GitHub App can either commit in the person’s name, or as the app with the person as co-author. Admins choose in the [Commit Author](https://sveltiacms.app/docs/additions/administration#commit-author) setting.
- **GitLab, Gitea and Forgejo:** commits carry the person’s name and email as the author, while the token’s account pushes them.

Source: https://sveltiacms.app/docs/additions/users

---

## Collaboration

[Sveltia CMS Additions](https://sveltiacms.app/docs/additions) helps a team work on the same site without getting in each other’s way.

Everything on this page happens in real time. Each CMS tab keeps a connection to the service, which pushes every change to all the open tabs as it happens, whether a lock is taken or released, someone opens or closes an entry, or a comment is posted, edited or deleted. Nobody needs to reload the page.

### Entry Locks

When an editor or an admin opens an entry, the CMS takes a lock on it. Anyone else who opens the entry meanwhile can only view it, with a notice at the top of the editor saying who has been editing it and since when.

- **Taking over:** the notice has a **Take Over** button, e.g. for when someone has left an entry open and gone home. The previous holder is told, and their editor becomes read-only. Their unsaved changes stay in their local draft backup.
- **Your other tabs:** if you open an entry you’re already editing in another tab, it’s read-only in the new tab, so the two don’t overwrite each other.
- **Releasing:** the lock is released when the editor is closed. If the tab is closed or loses its connection, the lock is kept for 30 seconds, so reloading the page doesn’t lose it.
- **Entry list:** an editing icon marks entries someone else is editing, with their name on hover.

A lock covers one entry on one branch. All the files of an [i18n entry](https://sveltiacms.app/docs/i18n) share one lock. Under the [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial), the same entry can be edited on its workflow branch and on the configured branch at the same time.

Viewers never take locks, because they can’t edit. Each user can hold up to 50 locks at a time.

If the CMS can’t reach the service, the editor shows a notice that locks are unavailable, and someone else may be editing the entry at the same time. Saving still works.

**Locks don’t replace conflict detection**

Locks keep people from editing the same entry by accident, but they’re handled by the CMS, not by the Git host. Sveltia CMS still checks the repository before saving, so a change made outside the CMS, or by someone who took over a lock, is never overwritten without asking. See [Conflict Resolution](https://sveltiacms.app/docs/ui/content-editor/saving#conflict-resolution) for details.

### Who Else Has an Entry Open

Everyone sees who else has an entry open, viewers included:

- **In the Content Editor:** the initials of the other people appear next to the entry title, up to three, then a count of the rest. Hover over them to see their names.
- **In the entry list:** an eye icon shows how many other people have the entry open, besides whoever holds its lock. Hover over it to see their names.

You never see yourself. Closing the editor or the tab takes you off the list at once, unlike a lock, which is kept for 30 seconds.

### Conversation Panel

The Conversation panel in the [Content Editor sidebar](https://sveltiacms.app/docs/ui/content-editor/sidebar#conversation-panel) holds comments about the entry, e.g. a note for the next person or feedback before publishing. Its tab shows how many comments the entry has.

- **Who can comment:** everyone who can sign in, viewers included.
- **Formatting:** comments are written in Markdown, up to 10,000 characters each. Links open in a new tab. Images from other sites are shown as links instead, so they don’t load for everyone who reads the comment.
- **Editing and deleting:** you can edit and delete your own comments. Admins can delete anyone’s.
- **Privacy:** comments are stored by the service, not in the repository, so they never appear on your site. Only people who can sign in to the CMS see them. [Reviews](https://sveltiacms.app/docs/workflows/editorial/reviews#who-can-see-comments), on the other hand, are posted on the Git service.

Comments belong to the entry, whichever branch it’s edited on. They follow the entry when its slug or path changes in the CMS, and are deleted along with it. A new entry can have comments once it has been saved for the first time.

An entry renamed outside the CMS, e.g. with `git mv` or on GitHub, leaves its comments under its earlier path. The Conversation panel still shows them if the entry redirects from its earlier URL with a [redirect property](https://sveltiacms.app/docs/collections/entries/permalinks#redirects), e.g. `aliases`, which the CMS fills in when it renames an entry. This works when the collection has the `preview_path` option with `{{slug}}` in it, and the comments are shown along with the entry’s own until an entry is created at the earlier path again. The History panel follows the redirects the same way.

New comments appear in every open tab, and the panel has a refresh button too. An entry can have up to 1,000 comments, and a site up to 50,000. Each user can add up to 500 comments a day. The panel shows the latest 500, with a button to show older ones.

Source: https://sveltiacms.app/docs/additions/collaboration

---

## Scheduled Publishing

With [Sveltia CMS Additions](https://sveltiacms.app/docs/additions), an unpublished entry can be published at a time you choose rather than right away, and a published one can be deleted at a set time too. The service does it at that time, even if no one has the CMS open.

Scheduled publishing is a long-standing request from Netlify/Decap CMS users.[^1] The CMS alone can’t do it, as it only runs while someone has it open in a browser.

### Requirements

- Sveltia CMS v5.12.0 or later, and Sveltia CMS Additions v1.4.0 or later.
- The [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial) or the [Preview Workflow](https://sveltiacms.app/docs/workflows/preview), for the collections whose entries you want to schedule. An entry is scheduled by its pull request, so the [Simple Workflow](https://sveltiacms.app/docs/workflows/simple), which commits straight to the configured branch, can’t schedule entries. Switch to the Preview Workflow if you have no one to review changes.
- On Gitea, version 1.16 or later. Every Forgejo release works.

### Scheduling an Entry

The **Schedule** option is in the dropdown menu of the **Publish** button in the [Content Editor](https://sveltiacms.app/docs/ui/content-editor) toolbar, for an editor or an admin, once the entry can be published. Under the Editorial Workflow, that’s when its status is **Ready**, unless you’ve changed the [review stages](https://sveltiacms.app/docs/workflows/editorial#review-stages) or enabled [direct publishing](https://sveltiacms.app/docs/workflows/editorial/direct-publishing). Viewers can see schedules but not change them. Someone who signed in with their account on the Git host also needs write access to the repository there.

1. Save your changes. An entry with unsaved changes can’t be scheduled, as only what’s saved is published. The button reads **Save** until then.
1. Open the dropdown menu of the **Publish** button, and select **Schedule**.
1. Pick the date and time to publish the entry, in your own timezone.
1. Select **Schedule** in the dialog.

The CMS then checks the entry just as it would before publishing it — see [Checks Before Publishing](https://sveltiacms.app/docs/workflows/editorial/publishing#checks-before-publishing) — and hands it to the service. An entry in the drafting stage is marked Ready first, as it would be for publishing.

An entry can be scheduled up to a year ahead. Each site can have up to 500 entries scheduled at once.

#### Setting the Entry’s Date

If the entry has a date field, the dialog offers to set it to the publish time, and does so by default. That’s handy when your site sorts or labels posts by that date.

The date field is the first [DateTime](https://sveltiacms.app/docs/fields/datetime) field at the top level named `date`, `publishDate` or `publish_date`. The option isn’t offered if that field only holds a date or a time, is read-only, or is set automatically on every save with the `auto_now` option.

The entry is saved with the new date right after it’s scheduled, and the schedule follows it to the new version. If the save fails, e.g. because a required field is empty, the dialog says so. The entry stays scheduled without the new date until you fix the problem and save it again.

#### Scheduling a Deletion

Deleting a published entry under the Editorial Workflow or the Preview Workflow opens a [pending deletion](https://sveltiacms.app/docs/workflows/editorial/publishing#deleting-a-published-entry), which can be scheduled the same way. Open the pending deletion in the Content Editor, select **Schedule** in the dropdown menu of the **Delete** button, and pick when to delete the entry. Use it to take down a limited-time offer or an event page when it’s over.

The entry stays on your site until then, marked **Deletion Scheduled**. Selecting **Cancel** on the pending deletion calls the deletion off, along with its schedule.

#### Rescheduling and Unscheduling

Once an entry is scheduled, the menu option reads **Reschedule**. The dialog shows the time and who scheduled it, and lets you pick another time or select **Unschedule**.

Nothing can be changed while the service is publishing the entry.

### Badges

A badge shows an entry’s schedule in the Content Editor, the entry list and on the [Editorial Workflow page](https://sveltiacms.app/docs/workflows/editorial/ui#dashboard):

| Badge | Meaning |
| --- | --- |
| Scheduled | The entry will be published at the time shown when you hover over the badge. |
| Deletion Scheduled | The entry will be deleted at the time shown when you hover over the badge. |
| Schedule Out of Date | The entry has changed since it was scheduled, e.g. on the Git host, and won’t be published. Schedule it again to publish this version. |
| Schedule Failed | The service couldn’t publish the entry, or delete it. Schedule it again, or do it now. |
| Schedule on Hold | The person who scheduled the entry can no longer publish or delete entries, so nothing was done. Schedule it again, or do it now. |

The badges update in every open tab as soon as a schedule changes.

### Changing a Scheduled Entry

A schedule is tied to the version of the entry that was checked when it was scheduled, so a change that hasn’t been checked is never published.

- **Saving again:** saving the entry in the CMS checks it again and moves the schedule to the new version, at the same time. That only happens if nobody else has changed the entry since it was scheduled.
- **Changing it elsewhere:** a change made by someone else, or pushed to the entry’s branch outside the CMS, e.g. on the Git host, isn’t published, and neither is anything you save on top of it. The entry shows **Schedule Out of Date** until someone schedules it again. The dialog then [lists what to check first](https://sveltiacms.app/docs/workflows/editorial/publishing#confirming-an-approval).
- **Moving it back:** moving a scheduled entry back to Draft or In Review, in the Content Editor or on the Editorial Workflow page, unschedules it. You’re asked first.
- **Discarding or deleting it:** discarding the entry, or deleting it, unschedules it as well.

### How It’s Published

At the time you chose, the service merges the entry’s pull request, as **Publish Entry** or **Delete** would, and deletes its branch. The merge is pinned to the version that was checked, so the Git host refuses it if anything has been pushed to the branch since.

- **Merge method:** the pull request is squash-merged if the [`squash_merges`](https://sveltiacms.app/docs/workflows/editorial/branches#squash-merges) option is enabled, and merged with a merge commit otherwise.
- **Required checks:** if the Git host doesn’t allow the merge yet, e.g. while [required checks](https://sveltiacms.app/docs/workflows/editorial/publishing#waiting-for-required-checks) are running, or if the Git host is unavailable, the service tries again for up to an hour, then gives up.
- **Permissions:** the service checks that the person who scheduled the entry can still publish entries. If they have been disabled, deleted or made a viewer, or have left the organization or group whose sign-up rule let them in, the entry is put on hold rather than published. So is the entry of someone who signed in with the Git host and no longer has write access to the repository there. On an organization’s repository on Gitea or Forgejo, the service checks that with the person’s own sign-in. If it can’t at the scheduled time, e.g. because the instance is down, the check made when the entry was scheduled stands. If the instance has refused that sign-in, though, their scheduled entries are put on hold, and they can’t schedule any more, until they sign in with the instance again.
- **Missed times:** an entry the service couldn’t get to within an hour of its time, e.g. during an outage, isn’t published that late. It’s marked as failed instead.
- **Email:** if an entry fails or is put on hold, the person who scheduled it gets an email saying why, if [email](https://sveltiacms.app/docs/additions/setup/email) is set up for the site and they have an address.

The merge goes to the configured branch like any other, so your site is built and deployed as usual. The service keeps a completed schedule for a week, and one that failed or is on hold for 30 days, unless the entry is scheduled again.

### Rebuilding on Future Dates

Some site builders leave out entries dated in the future until their date comes, e.g. [Hugo](https://gohugo.io/configuration/all/#buildfuture) and [Jekyll](https://jekyllrb.com/docs/configuration/options/#build-command-options) by default. On such a site, a post can be published ahead of time with a future date, and it appears on its own once that date comes — as long as the site is rebuilt then.

With the `rebuild_on_future_dates` backend option, Sveltia CMS Additions rebuilds the site at each future date for you:

```yaml YAML
backend:
  name: github
  repo: owner/repo
  auth_type: additions
  base_url: https://sveltia-cms-additions.example.workers.dev
  rebuild_on_future_dates: true
```

```toml TOML
[backend]
name = "github"
repo = "owner/repo"
auth_type = "additions"
base_url = "https://sveltia-cms-additions.example.workers.dev"
rebuild_on_future_dates = true
```

```json JSON
{
  "backend": {
    "name": "github",
    "repo": "owner/repo",
    "auth_type": "additions",
    "base_url": "https://sveltia-cms-additions.example.workers.dev",
    "rebuild_on_future_dates": true
  }
}
```

```js JavaScript
{
  backend: {
    name: "github",
    repo: "owner/repo",
    auth_type: "additions",
    base_url: "https://sveltia-cms-additions.example.workers.dev",
    rebuild_on_future_dates: true,
  },
}
```

The service calls the deploy hook set under [Credentials](https://sveltiacms.app/docs/additions/administration#credentials) on the Administration page, so one is required. Without it, nothing is rebuilt, and the browser console says so.

- **Which entries:** every entry dated in the future, in every entry collection. The date is read from the [DateTime](https://sveltiacms.app/docs/fields/datetime) field at the top level named `publishDate` or `publish_date`, or `date` if the entry has no value there, in the default locale. Hugo goes by the same order.
- **Timezones:** a date without a time, or a date and time without a UTC offset, is read in UTC, as Hugo and Jekyll do by default, unless the field sets a timezone with the [`input_timezone`](https://sveltiacms.app/docs/fields/datetime#custom-timezone-with-input-timezone) option.
- **Keeping up:** the CMS tells the service whenever an entry’s date changes, including changes made outside the CMS, which it picks up as usual. Moving the date moves the rebuild, and a date that’s no longer in the future cancels it.
- **Workflows:** only entries on the configured branch count. Under the Editorial Workflow or the Preview Workflow, an entry counts once it’s published.
- **Several entries:** entries dated at the same time share one rebuild. If the deploy hook fails, it’s tried again for up to an hour.

The rebuilds are kept in step by the CMS tabs of editors and admins, so they only change while someone has the CMS open. Dates more than two years ahead are picked up once they come within reach. An entry deleted with a future date may still cause one extra rebuild at that date, which does no harm.

### Limitations

- The `prePublish` and `postPublish` [event hooks](https://sveltiacms.app/docs/api/events) don’t run for an entry published on schedule, nor do `preUnpublish` and `postUnpublish` for a deletion carried out on schedule, as no CMS is open at that time to run them.
- Times are to the minute.

[^1]: Netlify/Decap CMS [#263](https://github.com/decaporg/decap-cms/issues/263), [#2034](https://github.com/decaporg/decap-cms/issues/2034)

Source: https://sveltiacms.app/docs/additions/scheduling
