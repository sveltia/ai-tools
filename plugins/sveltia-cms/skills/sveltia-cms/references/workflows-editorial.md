# Publishing Workflows: Editorial Workflow and Preview Workflow

The editorial workflow that saves drafts as pull requests and moves them through review, and the preview workflow that does the same without review stages. Also covers the dashboard, statuses and required fields, reviews and comments, approvals, checks before publishing, direct publishing that skips the review, merging on the Git service, and deleting entries. For branches and pull requests, asset changes and change sets, see `workflows-editorial-changes.md`. For open authoring, which extends both workflows to contributors without write access, see `workflows-open.md`. For local development and the simple workflow, see `workflows.md`. For deploy previews, see `deployments.md`.

Generated from the Sveltia CMS documentation. Do not edit by hand.

## Editorial Workflow

This is an advanced remote workflow designed for teams that require a review process before changes are merged into the [configured branch](https://sveltiacms.app/docs/backends/branches#branch-selection). Editors can submit changes for review, and reviewers can [comment on them, request changes or approve them](https://sveltiacms.app/docs/workflows/editorial/reviews) without leaving the CMS.

### Use Cases

- Teams of content creators and editors working on collaborative projects.
- Projects that require a formal review and approval process for content changes.
- Situations where content quality and consistency are critical, necessitating oversight.
- Workflows that involve multiple stages of review, such as draft, review and publish.

### Requirements

The [GitHub](https://sveltiacms.app/docs/backends/github), [GitLab](https://sveltiacms.app/docs/backends/gitlab) or [Gitea/Forgejo](https://sveltiacms.app/docs/backends/gitea-forgejo) backend must be used.

The workflow opens, labels, merges and closes a pull request for each entry, so a sign-in has to cover more than the repository contents:

- Anyone signing in with a [GitHub fine-grained personal access token](https://sveltiacms.app/docs/backends/github#access-token) needs the Pull requests permission on it as well as Contents. OAuth sign-in with the default `repo` scope already covers this.
- On GitLab, a token with the `api` scope covers it.
- On [Gitea/Forgejo](https://sveltiacms.app/docs/backends/gitea-forgejo#access-token), the CMS asks for the `read:issue` and `write:issue` scopes on top of the repository ones, because labels live under the issue scope there. A token generated before the workflow was enabled doesn’t have them, so generate a new one.

### How It Works

Nothing an editor does in the CMS touches the configured branch until the change is published. Each entry with unsaved work lives on its own branch with an open pull request, so making a change and releasing it are two separate steps.

An entry stored in several files with [companion files](https://sveltiacms.app/docs/collections/entries/companion-files#editorial-workflow) still has a single branch and pull request.

| Editor action | What happens in Git |
| --- | --- |
| Save a new entry | A branch named `cms/[COLLECTION_NAME]/[SLUG]` is created off the configured branch, the entry files are committed to it and a pull request is opened |
| Save an existing draft | Another commit is added to the same branch. An upload the draft no longer uses, e.g. an image replaced with another one, is removed from the branch in the same commit. If it had overwritten a published file, that file is restored instead |
| Change the status | The pull request’s label is updated. Moving the entry to Ready also [approves](https://sveltiacms.app/docs/workflows/editorial/approvals) the pull request, and moving it back withdraws the approval |
| Delete a published entry | A pull request is opened that removes the entry files |
| Publish | The pull request is merged and its branch is deleted |
| Discard | The pull request is closed without merging and its branch is deleted |

On GitLab the same applies, with merge requests in place of pull requests. Gitea and Forgejo call them pull requests, like GitHub.

While an entry is a saved draft, the entry editor has a button that [moves it to the next stage](https://sveltiacms.app/docs/workflows/editorial/statuses#changing-the-status).

Once an entry can be published, the entry editor has a single button for saving and publishing. It reads **Save** (**Save Draft** with Preview Workflow) while there are unsaved changes, as only what’s saved is published, and **Publish** once they’re saved. The other action is listed in its dropdown menu. With [Preview Workflow](https://sveltiacms.app/docs/workflows/preview) and [direct publishing](https://sveltiacms.app/docs/workflows/editorial/direct-publishing), there are two separate buttons instead. A team that merges on the Git service can [replace publishing with a link to the pull request](https://sveltiacms.app/docs/workflows/editorial/external-review).

**Pull CMS Changes to Your Local Repository**

Sveltia CMS commits changes to the remote repository, not to the copy on your computer. To see content published in the CMS on your local development server, run `git pull` first. Pulling before you make your own changes also helps avoid merge conflicts when you push. This doesn’t apply to the [local development workflow](https://sveltiacms.app/docs/workflows/local), where the CMS writes to your local files instead.

### Configuration

Add the `publish_mode` option to the top level of the CMS configuration file:

```yaml YAML
publish_mode: editorial_workflow
```

```toml TOML
publish_mode = "editorial_workflow"
```

```json JSON
{
  "publish_mode": "editorial_workflow"
}
```

```js JavaScript
{
  publish_mode: 'editorial_workflow',
}
```

The option accepts `simple`, the default, [`preview`](https://sveltiacms.app/docs/workflows/preview) or `editorial_workflow`. An empty string is treated as `simple`. It also takes an object, with the publish mode as `type` along with the [options](#options) below.

#### Enabling the Workflow per Collection

The `publish_mode` option can also be set on a collection, where it overrides the top-level setting. That lets you enable Editorial Workflow for the collections that need a review process and leave the rest in the `simple` mode, where a save is committed straight to the configured branch. The [Editorial Workflow dashboard](https://sveltiacms.app/docs/workflows/editorial/ui#dashboard) is available as soon as one collection uses the workflow.

A typical case is a site whose blog posts are reviewed while the site settings are edited directly:

```yaml YAML
collections:
  - name: posts
    folder: content/posts
    publish_mode: editorial_workflow
  - name: settings
    folder: content/settings
    publish_mode: simple
```

```toml TOML
[[collections]]
name = "posts"
folder = "content/posts"
publish_mode = "editorial_workflow"

[[collections]]
name = "settings"
folder = "content/settings"
publish_mode = "simple"
```

```json JSON
{
  "collections": [
    {
      "name": "posts",
      "folder": "content/posts",
      "publish_mode": "editorial_workflow"
    },
    {
      "name": "settings",
      "folder": "content/settings",
      "publish_mode": "simple"
    }
  ]
}
```

```js JavaScript
{
  collections: [
    {
      name: 'posts',
      folder: 'content/posts',
      publish_mode: 'editorial_workflow',
    },
    {
      name: 'settings',
      folder: 'content/settings',
      publish_mode: 'simple',
    },
  ],
}
```

Either option can be omitted: a collection without its own `publish_mode` follows the top-level setting, which defaults to `simple`. So you can either enable the workflow site-wide and opt individual collections out, or leave the top level alone and opt individual collections in. [Singletons](https://sveltiacms.app/docs/collections/singletons) always follow the top-level setting.

**Notes**

- An entry that already has a pull request stays in the workflow until it’s published or discarded, even if its collection has since been switched to the `simple` mode. Saving it commits to the pull request rather than to the configured branch, so nothing that hasn’t been reviewed slips through.
- With [Open Authoring](https://sveltiacms.app/docs/workflows/open), the collection-level option only applies to maintainers who have write access to the repository. A contributor working on a fork always goes through a pull request, whatever the collection says.

### Options

The object form of the `publish_mode` option fine-tunes the workflow:

| Option | Default | Description |
| --- | --- | --- |
| `type` | `simple` | Publish mode: `simple`, `preview` or `editorial_workflow`. A collection without it inherits the top-level publish mode. |
| `stages` | `[draft, pending_review, pending_publish]` | [Review stages](#review-stages) an entry moves through. Editorial Workflow only. |
| `direct_publish` | `false` | Whether an entry can be [saved and published in one go](https://sveltiacms.app/docs/workflows/editorial/direct-publishing), bypassing the review. |
| `direct_asset_changes` | `false` | Whether the Asset Library commits its [changes to files](https://sveltiacms.app/docs/workflows/editorial/assets) straight to the configured branch, bypassing the review. |
| `external_review` | `false` | Whether publishing is replaced with a link to [review and merge on the Git service](https://sveltiacms.app/docs/workflows/editorial/external-review). Editorial Workflow only. |
| `change_sets` | `false` | Whether changes to several entries and files can be grouped in a [change set](https://sveltiacms.app/docs/workflows/editorial/change-sets), reviewed and published together. Top level only. |
| `allow_incomplete_drafts` | `true` | Whether a draft can be saved with its [required fields](https://sveltiacms.app/docs/workflows/editorial/statuses#required-fields) left empty. |

```yaml YAML
publish_mode:
  type: editorial_workflow
  stages: [draft, pending_publish]
  direct_publish: true
  direct_asset_changes: false
  allow_incomplete_drafts: false
```

```toml TOML
[publish_mode]
type = "editorial_workflow"
stages = ["draft", "pending_publish"]
direct_publish = true
direct_asset_changes = false
allow_incomplete_drafts = false
```

```json JSON
{
  "publish_mode": {
    "type": "editorial_workflow",
    "stages": ["draft", "pending_publish"],
    "direct_publish": true,
    "direct_asset_changes": false,
    "allow_incomplete_drafts": false
  }
}
```

```js JavaScript
{
  publish_mode: {
    type: 'editorial_workflow',
    stages: ['draft', 'pending_publish'],
    direct_publish: true,
    direct_asset_changes: false,
    allow_incomplete_drafts: false,
  },
}
```

A collection-level `publish_mode` overrides the top-level one option by option. Anything the collection doesn’t set is inherited, including `type` when the collection’s option is an object without it. For example, a collection with `publish_mode: { stages: [draft] }` keeps the top-level publish mode and its other options, but lets an entry be published right after it’s saved. A string, such as `publish_mode: preview`, only replaces the publish mode.

#### Review Stages

The `stages` option lists the [statuses](https://sveltiacms.app/docs/workflows/editorial/statuses) an entry moves through, in order. It must start with `draft`, and an entry can be published once it reaches the last stage. Use it to drop a step your team doesn’t need:

- `[draft, pending_publish]` leaves out In Review. A saved draft can be marked ready straight away, which is all it takes before publishing.
- `[draft, pending_review]` leaves out Ready, so an entry can be published as soon as it has been sent for review.
- `[draft]` lets an entry be published right after it’s saved, which is what [Preview Workflow](https://sveltiacms.app/docs/workflows/preview) does.

The Editorial Workflow page shows a column for each stage that any collection uses. An entry can’t be dragged to a column its collection doesn’t use.

A pull request may be labeled with a stage its collection doesn’t use, because the option was changed or the label was set by another CMS. It’s then shown in the nearest earlier stage, so it never skips a step. Its label is left alone until the entry is moved.

#### Scheduled Publishing

With [Sveltia CMS Additions](https://sveltiacms.app/docs/additions), an entry can also be [scheduled to be published](https://sveltiacms.app/docs/additions/scheduling) at a set time, rather than right away. So can a [pending deletion](https://sveltiacms.app/docs/workflows/editorial/deleting#deleting-a-published-entry).

### Event Hooks

Editorial Workflow adds four [event types](https://sveltiacms.app/docs/api/events) on top of `preSave` and `postSave`:

| Event           | When it fires                                                       |
| --------------- | ------------------------------------------------------------------- |
| `prePublish`    | Before an entry is published                                        |
| `postPublish`   | After an entry has been published                                   |
| `preUnpublish`  | Before a published entry is removed from the configured branch      |
| `postUnpublish` | After a published entry has been removed from the configured branch |

A `prePublish` handler can [change the entry](https://sveltiacms.app/docs/api/events#changing-an-entry-before-publishing) before it goes live, such as to set a publish date.

The `preUnpublish` and `postUnpublish` hooks fire when a deletion is **published**, not when it’s requested — that’s the point at which the entry actually leaves the configured branch. Publishing a deletion fires these instead of `prePublish` and `postPublish`, because nothing is being published.

None of these fire for an entry published or deleted [on schedule](https://sveltiacms.app/docs/additions/scheduling) by Sveltia CMS Additions, as no CMS is open at that time to run them. The same goes for a pull request [merged on the Git service](https://sveltiacms.app/docs/workflows/editorial/external-review).

### Learn More

- [Dashboard and Entry List](https://sveltiacms.app/docs/workflows/editorial/ui) covers where unpublished entries appear in the CMS, and how both views keep up with remote changes.
- [Branches and Pull Requests](https://sveltiacms.app/docs/workflows/editorial/branches) covers branch names, sharing a branch, entries added from a relation field and squash merges.
- [Statuses](https://sveltiacms.app/docs/workflows/editorial/statuses) covers the stages an entry moves through, how to change them, required fields and labels.
- [Reviews and Comments](https://sveltiacms.app/docs/workflows/editorial/reviews) covers commenting on fields, requesting changes, approving entries, asking for a review and notifications.
- [Approvals](https://sveltiacms.app/docs/workflows/editorial/approvals) covers how marking an entry as Ready approves its pull request, and what you’re asked to confirm first.
- [Publishing Entries](https://sveltiacms.app/docs/workflows/editorial/publishing) covers the checks that gate publishing, waiting for CI, and restricting publishing and deletion.
- [Direct Publishing](https://sveltiacms.app/docs/workflows/editorial/direct-publishing) covers saving and publishing an entry in one go, bypassing the review.
- [Reviewing on the Git Service](https://sveltiacms.app/docs/workflows/editorial/external-review) covers merging on GitHub, GitLab, Gitea or Forgejo instead of publishing from the CMS.
- [Deleting Entries](https://sveltiacms.app/docs/workflows/editorial/deleting) covers how published and unpublished entries are deleted.
- [Reviewing Asset Changes](https://sveltiacms.app/docs/workflows/editorial/assets) covers how changes made in the Asset Library are reviewed and published.
- [Change Sets](https://sveltiacms.app/docs/workflows/editorial/change-sets) covers reviewing and publishing changes to several entries and files together.

Source: https://sveltiacms.app/docs/workflows/editorial

---

## Dashboard and Entry List

With [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial), unpublished entries appear in two places: the dashboard, where you review and publish them, and the entry list of each collection.

### Dashboard

![The Editorial Workflow board with Drafts, In Review and Ready columns of entry cards](https://sveltiacms.app/images/landing/editorial-workflow-light.webp?20261229)

The dashboard is a board with a column for each status. Open it with **Editorial Workflow** in the top navigation. Drag a card from one column to another to change an entry’s status, or use the [status menu](https://sveltiacms.app/docs/workflows/editorial/statuses#changing-the-status) in the entry editor. Each card also offers the actions available at that stage, and clicking the card opens the entry in the editor.

With [Open Authoring](https://sveltiacms.app/docs/workflows/open), the board also lists the pull requests contributors have opened from their forks, marked **From a fork**. They’re reviewed and merged on GitHub, GitLab, Gitea or Forgejo rather than published from the CMS. See [Reviewing in Sveltia CMS](https://sveltiacms.app/docs/workflows/open/reviewing#reviewing-in-sveltia-cms).

A card also shows [who has approved the entry or requested changes](https://sveltiacms.app/docs/workflows/editorial/reviews#review-status), and whether your review is requested.

#### Review Counter

The **Editorial Workflow** button in the top navigation shows how many items are In Review, so you can tell whether anything is waiting without opening the board. The number covers entries, [Asset Library changes](https://sveltiacms.app/docs/workflows/editorial/assets) and [change sets](https://sveltiacms.app/docs/workflows/editorial/change-sets), but not drafts or pending deletions. If the [`stages` option](https://sveltiacms.app/docs/workflows/editorial#review-stages) leaves out In Review, the button shows the number of Ready items instead.

The counter is hidden when nothing is waiting and while you’re working on a change set. [Open Authoring](https://sveltiacms.app/docs/workflows/open) contributors and users with read-only access don’t see it, as they can’t review anything.

#### Keeping Up with Remote Changes

The board and the [entry list](#entry-list) keep up with pull requests changed outside the CMS, without a page reload. That includes pull requests opened by a colleague or a bot, and ones relabeled, pushed to, merged or closed on GitHub, GitLab, Gitea or Forgejo. The pull requests are read again:

- **When the configured branch moves**, which is what a merge does. This is picked up on the next check for remote changes, made every minute while the tab is shown. A merged entry then leaves the board and is listed as published, and a pull request closed without merging is dropped.
- **Every five minutes** otherwise, and whenever the user comes back to the tab after 30 seconds or more, so a pull request opened or relabeled elsewhere shows up too.
- **On request**, with the Refresh button in the board’s toolbar.

Listing the pull requests takes a couple of requests, rather than the single one the branch check takes. That’s why it’s done less often.

Changes made in the CMS in the meantime, such as a save or a status change still on its way, aren’t undone by a refresh. An entry open in the editor keeps the version it was opened with. See [Checks Before Publishing](https://sveltiacms.app/docs/workflows/editorial/publishing#checks-before-publishing) for what happens when it’s published after a newer commit has been picked up.

### Entry List

Unpublished entries appear in the entry list alongside published ones, each with a badge showing its status:

- An entry that updates a published one **replaces** it in the list, so the user sees the pending version rather than what’s currently live.
- An entry that has never been published is listed separately under an **Unpublished Entries** heading, above the published entries.

A contribution from an [Open Authoring](https://sveltiacms.app/docs/workflows/open/reviewing#reviewing-in-sveltia-cms) contributor’s fork isn’t listed here. It’s only shown on the Editorial Workflow board, so opening an entry from the list never takes you to someone else’s pull request.

Source: https://sveltiacms.app/docs/workflows/editorial/ui

---

## Statuses

In the editorial workflow, an unpublished entry moves through three stages, shown as columns on the Editorial Workflow page and on the status menu button in the entry editor:

| Status    | Label                         | Meaning                         |
| --------- | ----------------------------- | ------------------------------- |
| Draft     | `sveltia-cms/draft`           | Work in progress                |
| In Review | `sveltia-cms/pending_review`  | Ready for someone to look at    |
| Ready     | `sveltia-cms/pending_publish` | Approved and ready to be merged |

The [`stages`](https://sveltiacms.app/docs/workflows/editorial#review-stages) option can leave out In Review or Ready.

### Changing the Status

The status menu in the entry editor toolbar shows the current status. Open it to move the entry to another stage:

| Action | New status |
| --- | --- |
| **Send for Review** | In Review (from Draft) |
| **Mark as Ready** | Ready |
| **Return to Review** | In Review (from Ready) |
| **Return to Draft** | Draft |

While a draft has no unsaved changes, a button for the next step takes the place of the Save button: **Send for Review**, or **Mark as Ready** if In Review is left out. The Save button comes back as soon as the entry is edited. The next-step button isn’t shown in these cases:

- on a small screen, such as a phone, where the same action is in the status menu
- with [direct publishing](https://sveltiacms.app/docs/workflows/editorial/direct-publishing), if the draft can already be published, where the **Publish** button is shown instead

You can also change the status by dragging the entry’s card on the [dashboard](https://sveltiacms.app/docs/workflows/editorial/ui#dashboard).

### Saving and Sending for Review

Saving an entry doesn’t hand it to anyone — it stays a draft until someone moves it on. So when a user saves an entry that’s still in the Draft status, the CMS asks what to do next:

- **Send for Review** moves the entry to In Review straight away, ready for someone to look at.
- **Later** leaves it as a draft. It can be sent whenever the user likes, [from the entry editor](#changing-the-status) or by dragging its card between columns on the Editorial Workflow page.

When the In Review stage is left out with the [`stages`](https://sveltiacms.app/docs/workflows/editorial#review-stages) option, the prompt offers **Mark as Ready** instead, which moves the entry to Ready. With [direct publishing](https://sveltiacms.app/docs/workflows/editorial/direct-publishing), Save and Publish doesn’t ask anything, as there’s nothing left to do.

The prompt only appears while an entry is still a draft. Saving one that’s already In Review or Ready leaves its status alone. The prompt is also withheld while the entry still has required fields to fill in, because there’s nothing worth handing over yet.

### Required Fields

A draft is work in progress, so an entry in the Draft status can be saved with its [required fields](https://sveltiacms.app/docs/field-validation#required-fields) left empty. Nothing is marked as an error, and the entry keeps its pull request like any other draft.

Required fields are enforced as soon as the entry leaves the drafting stage. While a required field is empty, moving the entry to In Review or Ready and publishing it are all refused, in the entry editor and on the Editorial Workflow page alike. The fields that need attention are marked so that they are easy to find.

To require the fields in drafts as well, set the [`allow_incomplete_drafts`](https://sveltiacms.app/docs/workflows/editorial#options) option to `false`. A draft then can’t be saved until its required fields are filled in, like any other entry.

Every other validation rule applies to a draft save as it always has: a value that breaks a `pattern`, `minlength`, `min` or `max` option is still rejected. Only being empty is excused, and only while the entry is a draft.

**A draft can break your build**

Saving a draft commits it to the workflow branch, so whatever builds that branch has to cope with the missing values. A framework that validates content against a schema — [Astro content collections](https://docs.astro.build/en/guides/content-collections/) with Zod, for example — will fail on a field its schema requires. The deploy preview for the pull request then goes red until the entry is filled in. Nothing reaches the configured branch until the entry is published, so the production build is unaffected.

If that gets in the way, make the schema tolerant of drafts — `.optional()` or `.nullable()` on the fields in question — or keep those fields required in the CMS and fill them in before saving.

### How Statuses Are Stored

A pending deletion carries a fourth label, `sveltia-cms/pending_deletion`. It isn’t a stage — there’s no review to move it through, only the deletion itself to carry out or call off — so it doesn’t appear as a column. See [Deleting Entries](https://sveltiacms.app/docs/workflows/editorial/deleting).

GitHub and GitLab create a label the first time it’s used. Gitea and Forgejo don’t, so the CMS creates each status label on the repository the first time an entry needs it. A label of the same name defined by the organization that owns the repository doesn’t count, so the repository gets its own label as well. This is because the CMS can only find pull requests by the repository’s own labels.

An entry in the Draft status is kept as a [draft pull request](https://docs.github.com/en/pull-requests/how-tos/create-pull-requests/changing-the-stage-of-a-pull-request) or [draft merge request](https://docs.gitlab.com/user/project/merge_requests/drafts/), so it can’t be merged by accident. Moving the entry to In Review or Ready marks it ready for review.

The three backends record this differently:

| Backend | How a draft is marked |
| --- | --- |
| GitHub | A dedicated draft flag on the pull request |
| GitLab | A [`Draft:` prefix](https://docs.gitlab.com/user/project/merge_requests/drafts/) on the merge request title |
| Gitea/Forgejo | A [`WIP:` prefix](https://docs.gitea.com/usage/pull-request#work-in-progress-pull-requests) on the pull request title |

Sveltia CMS adds and removes the prefix automatically. If you edit such a title by hand, keep the prefix intact while the entry is in the Draft status. Gitea and Forgejo refuse to merge a pull request whose title still carries the prefix, and that’s what keeps a draft from being published by accident there.

### Custom Label Prefix

Labels are written with the `sveltia-cms/` prefix by default. You can change it with the `cms_label_prefix` option in the `backend` section:

```yaml YAML
backend:
  name: github
  repo: user/repo
  cms_label_prefix: my-cms/
```

```toml TOML
[backend]
name = "github"
repo = "user/repo"
cms_label_prefix = "my-cms/"
```

```json JSON
{
  "backend": {
    "name": "github",
    "repo": "user/repo",
    "cms_label_prefix": "my-cms/"
  }
}
```

```js JavaScript
{
  backend: {
    name: 'github',
    repo: 'user/repo',
    cms_label_prefix: 'my-cms/',
  },
}
```

**Migrating from Netlify/Decap CMS**

Sveltia CMS reads the `netlify-cms/` and `decap-cms/` prefixes as well as the configured one, so pull requests created by Netlify CMS or Decap CMS show up straight away. Labels are always written with the configured prefix, so an imported pull request is migrated the first time its status changes.

Source: https://sveltiacms.app/docs/workflows/editorial/statuses

---

## Reviews and Comments

With the [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial), reviewers can look at the changes in an entry, comment on individual fields, and approve the entry or request changes, all in the CMS. Reviews are kept on the pull request, so developers can follow and join the same conversation on GitHub, GitLab, Gitea or Forgejo.

There’s nothing to set up. Reviews are available wherever the workflow has [more than one stage](https://sveltiacms.app/docs/workflows/editorial#review-stages). They’re not part of [Preview Workflow](https://sveltiacms.app/docs/workflows/preview), which has no review.

### Reviewing an Entry

Open the entry and select **Review** in the toolbar or in the [Review panel](#review-panel). On a small screen, select **Review Changes** in the 3-dot menu instead of the toolbar button. If you have unsaved changes, save them first.

The Review dialog compares the entry with its published version, field by field and in every language. For an entry that hasn’t been published yet, it shows all the content.

The dialog also has a section for each of the following:

- the entry’s [companion files](https://sveltiacms.app/docs/collections/entries/companion-files)
- entries of other collections that are published along with the entry, such as those [added or edited from a Relation field](https://sveltiacms.app/docs/workflows/editorial/branches#entries-added-or-edited-from-a-relation-field)

The comparison also covers changes you can’t see in the editor:

- an empty value added for an optional field, shown as e.g. `""` or `null`
- a value whose type has changed, e.g. from `false` to `"false"`

To review the entry:

1. To comment on a changed field, select **Comment** next to it. For anything else, select **Comment on the Whole Entry**.
2. Add a summary if you like.
3. Finish the review with one of the buttons:

| Button | What happens |
| --- | --- |
| **Comment** | Your review is posted. The entry stays in its current stage. |
| **Request Changes** | Your review is posted, and the entry goes back to Draft. |
| **Approve** | The pull request is [approved](https://sveltiacms.app/docs/workflows/editorial/approvals), and the entry moves to Ready, if the workflow has that stage. |

Comments and change requests need a summary or at least one comment. An approval doesn’t need any text.

If someone saves the entry while you’re reviewing it, the dialog asks you to look at the latest changes before you submit.

You can comment on your own entry from the Review panel, but you can’t approve it or request changes. An approval only counts if you have write access to the repository.

### Review Panel

The **Review** panel in the [Content Editor sidebar](https://sveltiacms.app/docs/ui/content-editor/sidebar) shows the whole conversation: reviews, field comments, replies and any discussion started on the Git service. The panel’s tab shows how many comments are still to be resolved.

- **Jump to a field:** select the field name on a comment.
- **Reply and resolve:** answer a comment, resolve it once it’s dealt with, or reopen it.
- **Add a general comment** without giving a review.

A review made before the latest changes is marked **Outdated**.

Discussions started on a line of code can also be answered and resolved in the panel, with these exceptions:

- Replying takes Gitea 1.27 or Forgejo 18 or later, and resolving takes Gitea 1.26 or Forgejo 18 or later. Otherwise, a link opens the discussion on the Git service.
- The Git service decides who can resolve a discussion.

### Requesting a Review

The Review panel lists who has been asked for a review. Select **Request Review** to ask someone who has access to the repository. To withdraw a request, select the remove button next to the person’s name.

On GitLab plans that only allow one reviewer per merge request, remove the current reviewer before asking someone else.

### Notifications

The **Notifications** button in the top navigation lists:

- entries you’ve been asked to review
- your own entries that a reviewer has requested changes to

[Asset Library changes](https://sveltiacms.app/docs/workflows/editorial/assets) and [change sets](https://sveltiacms.app/docs/workflows/editorial/change-sets) are included as well. Selecting a notification opens the entry or change set, or the Editorial Workflow page for asset changes.

There’s nothing to mark as read. A notification goes away once you’ve given the review or saved a new version.

Notifications only appear in the CMS. Your Git service may also send its own emails, depending on each person’s settings.

### Review Status

Cards on the [Editorial Workflow dashboard](https://sveltiacms.app/docs/workflows/editorial/ui#dashboard) show who has approved the entry or requested changes, and whether your review is requested. **Updated since** means that the entry has been changed since that review.

A change request doesn’t block publishing, but the Publish dialog warns you if:

- a reviewer has requested changes
- the entry has been changed since every approval it has

**Save and Publish**, with [direct publishing](https://sveltiacms.app/docs/workflows/editorial/direct-publishing), doesn’t show these warnings. To enforce approvals, [require them](https://sveltiacms.app/docs/workflows/editorial/approvals) on the configured branch.

**Info**

GitLab doesn’t say which version an approval or change request made on GitLab itself was for, so the CMS never marks these as updated since.

### Asset Changes and Change Sets

Files changed in the Asset Library and change sets can be reviewed the same way. Comments are on a file or an entry rather than on a field.

- **Asset changes:** select **Review** on the card on the Editorial Workflow dashboard.
- **Change sets:** the review, the requested reviewers and the conversation are on the [review screen](https://sveltiacms.app/docs/workflows/editorial/change-sets#reviewing-a-change-set).

### Who Can See Comments

Comments and reviews are posted on your Git service. **If the repository is public, anyone can read them.** The Review panel tells you whether that’s the case.

For comments that stay in the CMS, use the [Conversation panel](https://sveltiacms.app/docs/additions/collaboration#conversation-panel) of Sveltia CMS Additions.

On a public repository, anyone with an account on the Git service can comment on or approve a pull request there. The CMS marks these comments **No write access** and doesn’t count them as approvals or change requests. The exception is Gitea and Forgejo, where a change request counts even if the person can only read the repository.

### With Sveltia CMS Additions

Editors and admins who [sign in without a Git account](https://sveltiacms.app/docs/additions/users) can review too. The service’s bot account posts their reviews, which are shown in the CMS with both names, e.g. “Jane via my-bot”. Viewers can read reviews but can’t take part.

- The review includes the person’s name and username, which are public if the repository is.
- The bot account also opens the pull requests, and a Git service may not let it approve its own. The approval then only shows up in the CMS, and doesn’t count toward a branch protection rule. It lapses when the entry is changed or leaves Ready.
- Review requests can’t be sent to these users, as they aren’t users of the Git service.

**Warning**

Everyone without a Git account shares the same bot account, so the name on such a review is only as trustworthy as the people you let sign in. Where approvals matter for security or compliance, have reviewers sign in with their own Git accounts.

### With Open Authoring

- **Contributors** can comment, reply and resolve on their own pull requests, but can’t approve them or request changes.
- **Maintainers** can comment on a contribution and request changes in the CMS. Contributions are [approved and merged on the Git service](https://sveltiacms.app/docs/workflows/open/reviewing#reviewing-in-sveltia-cms), because the CMS only shows the entry and not everything else on the contributor’s branch.

Source: https://sveltiacms.app/docs/workflows/editorial/reviews

---

## Approvals

The configured branch can require a pull request to be approved before it’s merged: a [required review](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches#require-pull-request-reviews-before-merging) on GitHub, an [approval rule](https://docs.gitlab.com/user/project/merge_requests/approvals/) on GitLab or a protected branch that requires approvals on Gitea and Forgejo.

### Approving an Entry

Marking an entry as Ready is how you approve it in the CMS. You can do it from the status menu, by dragging its card, or with **Approve** in the [Review dialog](https://sveltiacms.app/docs/workflows/editorial/reviews#reviewing-an-entry), which also lets you add comments. Moving an entry to Ready from Draft or In Review approves its pull request on your behalf, without a trip to the Git service. Publishing an entry straight from Draft, with [Preview Workflow](https://sveltiacms.app/docs/workflows/preview) or [direct publishing](https://sveltiacms.app/docs/workflows/editorial/direct-publishing), marks it as Ready first, so it’s approved as well.

You may be asked to [confirm the approval](#confirming-an-approval) first.

The approval is given for the commit the entry was reviewed at. GitLab refuses it if the branch has moved on since, while GitHub, Gitea and Forgejo record it against that commit. If a [`prePublish` hook](https://sveltiacms.app/docs/api/events#changing-an-entry-before-publishing) changes the entry, or [other entries have to be updated again](https://sveltiacms.app/docs/workflows/editorial/publishing#entries-changed-in-the-meantime), that adds a commit, which can dismiss earlier approvals. The CMS then approves the new commit on your behalf.

### Withdrawing an Approval

Moving an entry back to Draft or In Review withdraws your approval, so the pull request can’t be merged on the strength of it:

- GitHub doesn’t let a submitted review be deleted, so it’s dismissed instead. A protected branch may allow only some users to dismiss reviews.
- GitLab revokes the approval.
- Gitea and Forgejo delete the review.

### When Nothing Is Approved

Nothing is approved in these cases:

- The pull request is your own. GitHub, Gitea and Forgejo don’t let you approve your own pull request, and GitLab can be set up to forbid it too, so the CMS doesn’t try. Ask a colleague to mark the entry as Ready instead.
- You’re an [Open Authoring](https://sveltiacms.app/docs/workflows/open) contributor. Your approval wouldn’t count toward the branch’s requirement.
- The pull request is one an Open Authoring contributor opened from their fork. The CMS only shows you the entry, not everything else on their branch, so approve it on the Git service once you’ve reviewed the whole pull request. See [Reviewing in Sveltia CMS](https://sveltiacms.app/docs/workflows/open/reviewing#reviewing-in-sveltia-cms).
- The entry is published from In Review, which the [`stages`](https://sveltiacms.app/docs/workflows/editorial#review-stages) option allows when it leaves out Ready. The entry never passes through Ready, so nothing approves it.

### Missing Permissions

The CMS approves and withdraws with your own access. If the Git service doesn’t let you, for example because you aren’t an eligible approver on GitLab, the status still changes, a warning tells you that an approval couldn’t be recorded, and the review can be given or withdrawn on the Git service itself.

### Confirming an Approval

Before an entry is marked as Ready, a dialog lists anything you might not have noticed in the editor or on the board:

- **Files:** assets that are added or that replace a published one, and changes to the [details of an asset](https://sveltiacms.app/docs/media/internal/metadata)
- **Entries:** the entries of other collections [added or edited from a Relation field](https://sveltiacms.app/docs/workflows/editorial/branches#entries-added-or-edited-from-a-relation-field), or otherwise changed in the same pull request
- **Values the editor doesn’t show:** changes to properties that aren’t in the configuration, to [Hidden](https://sveltiacms.app/docs/fields/hidden) fields, to fields whose [condition](https://sveltiacms.app/docs/conditional-fields) isn’t met, and to values that don’t suit their field, such as text in a Number field
- **Values that may not be fully shown:** changes to [custom field types](https://sveltiacms.app/docs/api/field-types), as the CMS can’t tell what such a field displays

You’re not asked to confirm anything if there’s nothing to list.

The dialogs to publish and schedule an entry include the same lists. The [Review dialog](https://sveltiacms.app/docs/workflows/editorial/reviews#reviewing-an-entry) lists the files too, but only the values that its comparison doesn’t show.

If anything listed is unexpected, cancel and review the entry first. The lists don’t cover everything, such as an HTML comment in the body of an entry, so they don’t replace a review.

A listed value isn’t necessarily a problem:

- Every change to a custom field is listed, including your own edits.
- A new value in a Hidden field is listed unless it’s what the CMS itself writes. See [Editorial Workflow](https://sveltiacms.app/docs/fields/hidden#editorial-workflow) on the Hidden field page.

Source: https://sveltiacms.app/docs/workflows/editorial/approvals

---

## Publishing Entries

This page describes what has to be true before an entry can be published in the editorial workflow. See the [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial) page for how to set it up.

### Reviewing Before Publishing

The Publish dialog has a **Compare with Published** button for an entry that already has a published version. It opens the [Revisions dialog](https://sveltiacms.app/docs/ui/content-editor/drafts#comparing-revisions) on the entry’s unpublished changes, next to the latest published version. Each changed field is listed under its label from the editor, with a thumbnail for a changed image, rather than as a line diff of the file. Closing the Revisions dialog returns to the Publish dialog, and nothing is published until you confirm. If you restore a revision from there, close the Publish dialog and save the entry first. The **Publish** button is disabled while there are unsaved changes.

The button isn’t shown for an entry that hasn’t been published yet, as there’s nothing to compare it with, or when deleting an entry.

### Checks Before Publishing

The board and the editor show an entry, but publishing merges the whole pull request, with everything on its branch. So right before merging, the CMS reads the pull request again and publishes the entry only if:

- the pull request still goes from a branch of the repository to the configured branch;
- its branch still points at the commit the entry was loaded or saved at, so what is merged is what the user saw. That’s the commit of the version the editor shows, or of the card the publish was confirmed for. This holds even when the board has [picked up](https://sveltiacms.app/docs/workflows/editorial/ui#keeping-up-with-remote-changes) a newer commit since, so a commit pushed by someone else in the meantime isn’t published unseen;
- every file it changes is one the CMS accounts for:
  - the entry’s own files, and those of its published version that a rename removes
  - assets added or replaced along with it that the entry uses, which are only removed when the entry is moved or deleted. An upload the entry no longer uses is dropped from the pull request when the draft is saved, so it doesn’t block publishing
  - the entries whose [Relation](https://sveltiacms.app/docs/fields/relation) references a rename or deletion rewrites, including the references to the other entries [deleted along with it](https://sveltiacms.app/docs/workflows/editorial/deleting#deleting-several-entries-at-once)
  - the entries whose [links](https://sveltiacms.app/docs/fields/richtext#link-updates) are updated because the URL of a page changes
  - the new entries [added from a Relation field](https://sveltiacms.app/docs/workflows/editorial/branches#entries-added-or-edited-from-a-relation-field) of the entry, which its card lists, as long as their files are still new to the configured branch
  - the existing entries [edited from a Relation field](https://sveltiacms.app/docs/workflows/editorial/branches#entries-added-or-edited-from-a-relation-field) of the entry, which its card lists as well. That includes the entries whose references a rename rewrites
  - the entries below a [nested](https://sveltiacms.app/docs/collections/entries/nested) entry that move along with it

  A file the merge would leave exactly as the configured branch already has it passes as well;

- every entry file it adds or changes is one the CMS can [show in full](#entry-files-not-shown-in-full);
- every file it leaves behind is a regular file, rather than a symbolic link or a Git submodule;
- none of its assets is in a folder the CMS itself may be served from, or is an admin page or configuration file in a folder named like one; see [Read-Only Folders](https://sveltiacms.app/docs/ui/asset-library/folders#read-only-folders);
- the list of files it changes is complete, rather than cut short by the Git service on a very large pull request.

Otherwise the publish is refused, with a message saying why:

- If the branch has moved on, the message asks the user to reload the page and review the latest version.
- If the pull request holds anything else — a change to the site’s code, a CI workflow, configuration, another entry — the message says it comes with changes the CMS can’t show. It then has to be reviewed and merged on GitHub, GitLab, Gitea or Forgejo instead, where every change it holds is visible.
- If an entry file can’t be shown in full, the message is the same, but you may be able to [fix the file](#entry-files-not-shown-in-full) and publish the entry from the CMS.

Once the checks pass, the merge is pinned to the commit that was checked. A push made in the meantime makes the merge fail rather than go along with it.

#### Entry Files Not Shown in Full

You can only review what the CMS reads from an entry file, and your site generator may read more from it. So the publish is refused if an entry file the pull request adds or changes:

- can’t be read, e.g. because it has a syntax error or a duplicate key, or isn’t a text file
- holds content the CMS leaves out, as listed below
- may be read differently by other tools, e.g. if some of them end the front matter earlier, or take a special character in a YAML file as a line break
- is linked by its [`translationKey` property](https://sveltiacms.app/docs/i18n/slugs#localizing-entry-slugs) to a different entry than the one it’s shown with

The CMS leaves out the following content:

- text below front matter that has a `body` property of its own
- front matter that isn’t a set of properties, such as a list
- with the `single_file` [i18n structure](https://sveltiacms.app/docs/i18n/structures), anything outside the locales
- with either single-file structure, a locale that holds something other than fields, such as text
- in a [list stored as an object](https://sveltiacms.app/docs/fields/list#map-key-field), an item’s property with the same name as the key subfield
- all but the first image or video, if the field takes only one
- data written with certain YAML tags, such as `!!set` and `!!binary`
- properties with certain reserved names, such as `__proto__`
- in a file that stores all the entries of a collection, an item that can’t be read as an entry

The CMS doesn’t write such files, so the file has probably been edited by hand. There are two exceptions, which saving the entry again fixes:

- a YAML file saved before v5.29.0 with a [special line break](https://sveltiacms.app/docs/data-output/conventions#yaml) in a value
- a file saved before the configuration was changed, e.g. if a field that took several images now takes only one

To publish the entry, do one of the following:

- **Save it again:** if the CMS leaves something out of the file, edit the entry in the CMS and save it. This writes the file again without that content, so check first that you don’t need it.
- **Correct the file:** if the file can’t be read, is linked to a different entry, or stores all the entries of a collection, fix it on the Git service and reload the CMS.
- **Merge it elsewhere:** if the file is as it should be, review and merge the pull request on the Git service.

If you use a [custom file format](https://sveltiacms.app/docs/api/file-formats), the CMS can’t tell what your parser leaves out, and doesn’t refuse the file for it. Make sure the parser returns everything in the file.

The entry files in a [change set](https://sveltiacms.app/docs/workflows/editorial/change-sets#checks-before-publishing) are checked in the same way, except for the property linking translations.

#### Entries Changed in the Meantime

Renaming, moving or deleting an entry can update other entries in the same pull request, such as those linking to it. If one of them is published with another change before the pull request is, its file on the branch is out of date.

When you publish, the CMS makes the update again from the latest published version, commits it to the branch, runs the checks on the new commit and then merges it. If the other entry has been deleted since, it stays deleted.

The CMS only replaces a file that it wrote itself. The publish is refused, with nothing committed, if:

- someone has edited the file on the branch by hand
- the CMS hasn’t loaded the latest published version yet, in which case reload the page and try again
- a deletion would leave a [required Relation field](https://sveltiacms.app/docs/fields/relation#cascading-deletions) empty
- more than 50 entries are out of date

Two cases need your attention:

- If both changes are on the same line or on neighboring lines, the Git service reports a merge conflict, which has to be resolved there.
- An entry that only started linking or referring to the old page after the pull request was saved isn’t updated. A [redirect](https://sveltiacms.app/docs/collections/entries/permalinks#redirects) covers a link, but a Relation field has to be corrected by hand.

[Approving](https://sveltiacms.app/docs/workflows/editorial/approvals) or [scheduling](https://sveltiacms.app/docs/additions/scheduling) an entry doesn’t make the update again. An out-of-date file is accepted then only if merging it as it is wouldn’t undo a published change. A deletion with an out-of-date file can’t be scheduled at all, so delete the entry right away instead.

#### Changed Files on Gitea and Forgejo

Gitea and Forgejo work out the files a pull request changes in the background after each push. So publishing right after a save can take a few seconds, while the CMS waits for the list to catch up with the latest commit.

The list may still lag behind the branch when the board loads — on a busy instance with a backlog of work, say. The entry is then shown as of the commit the list describes, so the board never mixes the files of one commit with the content of another. Publishing or saving it is refused until the instance has caught up and the page is reloaded.

### Waiting for Required Checks

The configured branch can require CI to pass before anything is merged into it: [required status checks](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches#require-status-checks-before-merging) on GitHub, or a [successful pipeline](https://docs.gitlab.com/user/project/merge_requests/auto_merge/#require-a-successful-pipeline-for-merge) on GitLab.

If the checks are still running when an entry is published, which is likely right after it’s saved, the Git service can’t merge the pull request yet. The CMS then sets it to [auto-merge](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/automatically-merging-a-pull-request) instead, pinned to the same commit. The Git service merges it as soon as the checks pass.

The entry isn’t taken for published until the merge has actually happened. The CMS keeps checking every 10 seconds, for up to an hour. The publish fails if:

- a check fails
- the pull request is closed
- someone turns the auto-merge off
- the hour runs out

Any auto-merge still on is then canceled. The entry stays unpublished until it’s published again once the problem is fixed.

On GitHub, the repository has to [allow auto-merge](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-auto-merge-for-pull-requests-in-your-repository). The CMS also only waits when the checks are the sole thing blocking the merge, not a required review or a conflict. Otherwise, the publish fails while the checks run, and the entry has to be published again once they’ve passed. On GitLab, auto-merge is always available.

### Restricting Publishing and Deletion

Two collection options let you limit what editors can do. Both are set on the collection, not on the backend:

- `publish: false` hides the publishing controls, including Save and Publish with [direct publishing](https://sveltiacms.app/docs/workflows/editorial/direct-publishing), so editors can move an entry through the review stages but someone else has to publish it. With [`external_review`](https://sveltiacms.app/docs/workflows/editorial/external-review), the link to the pull request still shows, as it doesn’t publish anything.
- `delete: false` prevents entries from being deleted. Discarding unpublished changes is still allowed, because that leaves the published version untouched.

```yaml YAML
collections:
  - name: posts
    folder: content/posts
    publish: false
    delete: false
```

```toml TOML
[[collections]]
name = "posts"
folder = "content/posts"
publish = false
delete = false
```

```json JSON
{
  "collections": [
    {
      "name": "posts",
      "folder": "content/posts",
      "publish": false,
      "delete": false
    }
  ]
}
```

```js JavaScript
{
  collections: [
    {
      name: 'posts',
      folder: 'content/posts',
      publish: false,
      delete: false,
    },
  ],
}
```

Source: https://sveltiacms.app/docs/workflows/editorial/publishing

---

## Direct Publishing

Direct publishing lets editors put a change live right away, without moving the entry through the [review stages](https://sveltiacms.app/docs/workflows/editorial#review-stages). That’s handy for a quick fix, such as correcting a phone number, that doesn’t need a review or a deploy preview.

### Enabling Direct Publishing

Set the `direct_publish` option to `true` in the object form of the [`publish_mode`](https://sveltiacms.app/docs/workflows/editorial#options) option, at the top level or on a collection:

```yaml YAML
publish_mode:
  type: editorial_workflow
  direct_publish: true
```

```toml TOML
[publish_mode]
type = "editorial_workflow"
direct_publish = true
```

```json JSON
{
  "publish_mode": {
    "type": "editorial_workflow",
    "direct_publish": true
  }
}
```

```js JavaScript
{
  publish_mode: {
    type: 'editorial_workflow',
    direct_publish: true,
  },
}
```

The option works with both Editorial Workflow and [Preview Workflow](https://sveltiacms.app/docs/workflows/preview).

### Publishing from the Editor

With the option enabled, the Save button in the entry editor turns into a split button. Save keeps the entry as a draft for review, as usual, while **Save and Publish** in its menu puts the change live right away.

With [Preview Workflow](https://sveltiacms.app/docs/workflows/preview), the two actions have buttons of their own instead: **Save Draft** and **Publish**. Publish asks you to confirm, then saves any changes and puts them live. Save and Publish stays in the menu on a small screen, and while it’s disabled because [related entries need a review](https://sveltiacms.app/docs/workflows/editorial/branches#entries-added-or-edited-from-a-relation-field).

What happens in Git depends on whether the entry already has a pull request:

- If the entry has no pull request, the change is committed straight to the configured branch, as with the [Simple Workflow](https://sveltiacms.app/docs/workflows/simple). No branch or pull request is created. The commit triggers a deployment even when [automatic deployments are disabled](https://sveltiacms.app/docs/deployments/manual#skipping-automatic-deployments) with the `skip_ci` option, as the change is meant to go live.
- If the entry already has a pull request, the change is saved to it, and the pull request is then merged. A draft pull request is marked ready first, as the Git service won’t merge a draft. Anything saved to the pull request earlier is published along with it. If the merge fails, the change stays saved to the pull request and the error is shown.

The Publish Entry button is also available at every stage, in the entry editor and on the Editorial Workflow page, so a draft saved earlier can be published without changing anything or moving it through the stages first.

[Required fields](https://sveltiacms.app/docs/workflows/editorial/statuses#required-fields) have to be filled in either way, as the entry goes live.

The `prePublish` and `postPublish` [event hooks](https://sveltiacms.app/docs/api/events#changing-an-entry-before-publishing) run whether or not the entry has a pull request.

### Related Entries

Entries [added or edited from a Relation field](https://sveltiacms.app/docs/workflows/editorial/branches#entries-added-or-edited-from-a-relation-field) are published along with the entry, so they can only skip the review if their own collections allow it too. If one of them is in a collection under the Editorial Workflow without `direct_publish: true`:

- **Save and Publish** is disabled, and its label says the related entries need a review.
- The Publish Entry button is only available at the last stage.

### When It Isn’t Available

Direct publishing isn’t offered:

- for a collection with [`publish: false`](https://sveltiacms.app/docs/workflows/editorial/publishing#restricting-publishing-and-deletion)
- to an [Open Authoring](https://sveltiacms.app/docs/workflows/open) contributor
- to a user who can’t push to the configured branch or merge the pull request
- with [`external_review`](https://sveltiacms.app/docs/workflows/editorial/external-review), which makes the CMS ignore `direct_publish`

Source: https://sveltiacms.app/docs/workflows/editorial/direct-publishing

---

## Reviewing on the Git Service

If your team reviews and merges pull requests on GitHub, GitLab, Gitea or Forgejo, the CMS can link to the pull request instead of offering to publish. Set `external_review` to `true` in the object form of the [`publish_mode`](https://sveltiacms.app/docs/workflows/editorial#options) option, at the top level or on a collection. It only works with Editorial Workflow.

```yaml YAML
publish_mode:
  type: editorial_workflow
  external_review: true
```

```toml TOML
[publish_mode]
type = "editorial_workflow"
external_review = true
```

```json JSON
{
  "publish_mode": {
    "type": "editorial_workflow",
    "external_review": true
  }
}
```

```js JavaScript
{
  publish_mode: {
    type: 'editorial_workflow',
    external_review: true,
  },
}
```

### What Changes

From In Review onwards, the Publish control in the entry editor and on the board card is replaced with **Review on GitHub**, **Review on GitLab**, **Review on Gitea** or **Review on Forgejo**, which opens the pull request. The author of the pull request sees **View on GitHub** (or the equivalent) instead. While an entry is a draft, **View on GitHub** is only in the editor’s options menu. A pending deletion has the link in place of its Delete button.

None of the following can be merged from the CMS:

- entries
- pending deletions
- [asset changes](https://sveltiacms.app/docs/workflows/editorial/assets) made in the Asset Library
- [change sets](https://sveltiacms.app/docs/workflows/editorial/change-sets), if the site or any collection whose entries or assets they change has the option on
- entries whose pull request also carries a [related entry](https://sveltiacms.app/docs/workflows/editorial/branches#entries-added-or-edited-from-a-relation-field) from a collection with the option
- entries saved along with an asset in the [media folder](https://sveltiacms.app/docs/media/internal) of a collection with the option
- renames and deletions that update [references](https://sveltiacms.app/docs/fields/relation#cascading-updates) in a collection with the option

[Scheduled publishing](https://sveltiacms.app/docs/additions/scheduling) isn’t offered either, and [`direct_publish`](https://sveltiacms.app/docs/workflows/editorial/direct-publishing) is ignored.

### Ignored Combinations

The option is ignored, and the CMS shows a warning, if it’s combined with:

- the `simple` publish mode, which doesn’t use pull requests
- the `preview` publish mode or `stages: [draft]`, where the pull request stays a draft, which the Git service can’t merge

### Limitations

- The `prePublish`, `postPublish`, `preUnpublish` and `postUnpublish` [event hooks](https://sveltiacms.app/docs/api/events) don’t run in the CMS for a pull request merged on the Git service.
- The [`squash_merges`](https://sveltiacms.app/docs/workflows/editorial/branches#squash-merges) option doesn’t apply.
- The workflow branch is only deleted if the Git service is set up to do so.
- The board shows the merge on its next [check for remote changes](https://sveltiacms.app/docs/workflows/editorial/ui#keeping-up-with-remote-changes).
- An entry [scheduled](https://sveltiacms.app/docs/additions/scheduling) before the option was turned on is still published at its time. Moving it back to an earlier stage unschedules it.
- Opening the pull request requires an account on the Git service. A [Sveltia CMS Additions](https://sveltiacms.app/docs/additions) user without one can’t open it in a private repository.
- Moving an entry to Ready still [approves](https://sveltiacms.app/docs/workflows/editorial/approvals) the pull request on your behalf. If your team approves only on the Git service, leave out that stage with `stages: [draft, pending_review]`.

Source: https://sveltiacms.app/docs/workflows/editorial/external-review

---

## Deleting Entries

In the [editorial workflow](https://sveltiacms.app/docs/workflows/editorial), deletion goes through review like any other change, so removing an entry from the configured branch is a two-step process. What the Delete button does depends on whether the entry has ever been published.

### Deleting a Published Entry

Deleting a published entry opens a pull request that removes its files. **The entry stays in the configured branch until that pull request is published.** Until then it appears in the entry list and on the Editorial Workflow page with a **Pending Deletion** badge.

Because there’s nothing to review or edit, a pending deletion doesn’t move through the three stages. It carries the `sveltia-cms/pending_deletion` label rather than one of the stage labels. So it’s never mistaken for content waiting to go live, including by another CMS reading the same repository.

It’s listed in its own section below the board, and its card offers two actions:

- **Cancel** closes the pull request and leaves the entry in place.
- **Delete** merges the pull request, which removes the entry.

Opening a pending deletion in the entry editor shows its content for reference only. The fields are read-only and there’s no Save button, because the only things left to do are carrying the deletion out or calling it off.

**Different from Decap CMS**

Decap CMS has a separate Unpublish action, and its Delete button removes the entry from the configured branch immediately. Sveltia CMS has no Unpublish action: deleting a published entry _is_ the unpublish process, so making the change and releasing it stay separate, the same as with any edit. See [issue #770](https://github.com/sveltia/sveltia-cms/issues/770).

#### Deleting Several Entries at Once

[Selecting several entries](https://sveltiacms.app/docs/ui/content-library#bulk-actions) in the entry list and deleting them opens a pull request for each entry. Each one also removes the [Relation](https://sveltiacms.app/docs/fields/relation#cascading-deletions) references to every entry in the selection.

To tell which pull requests belong together, the CMS records the selection in each description as a hidden HTML comment:

```html
<!-- sveltia-cms:deletion-group=ID -->
```

Don’t remove or edit this comment. When one of the deletions is published, the [checks before publishing](https://sveltiacms.app/docs/workflows/editorial/publishing#checks-before-publishing) accept rewritten references to the entries recorded in the same selection, and to no others. Without the comment, the pull request may be refused for holding changes the CMS can’t account for.

An entry deleted on its own, from the Content Editor or as the only entry of its collection selected, gets no such comment. Its pull request removes only the references to that entry, and it’s published on its own.

### Deleting an Unpublished Entry

- If the entry has **never been published**, deleting it closes its pull request. Nothing is left behind, because nothing was ever merged into the configured branch.
- If the entry **updates a published one**, it can be discarded or deleted:
  - **Discard** closes the pull request and restores the published version, which stays in the configured branch. The entry itself isn’t deleted.
  - **Delete** takes the entry off the site. Its pull request is reused for the removal, which drops the pending changes, and then works like [deleting a published entry](#deleting-a-published-entry). Deleting the entry from the entry list does the same.

To keep editors from deleting entries, see [Restricting Publishing and Deletion](https://sveltiacms.app/docs/workflows/editorial/publishing#restricting-publishing-and-deletion).

Source: https://sveltiacms.app/docs/workflows/editorial/deleting

---

## Preview Workflow

This is a remote workflow for editors who want to see their changes on a deploy preview before they go live, without a formal review process. It sits between the [Simple Workflow](https://sveltiacms.app/docs/workflows/simple), where a save goes live right away, and the [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial), where a change moves through review stages before it can be published.

Saving an entry commits it to a branch of its own and opens a pull request, just like Editorial Workflow. Hosting services such as [Netlify](https://docs.netlify.com/deploy/deploy-types/deploy-previews/), [Vercel](https://vercel.com/docs/deployments/environments#preview-environment-pre-production) and [Cloudflare Pages](https://developers.cloudflare.com/pages/configuration/preview-deployments/) build each pull request into a deploy preview, which the CMS [links to](https://sveltiacms.app/docs/deployments/previews) from the entry. Once you’re happy with the result, publish the entry to merge its pull request. There are no statuses to move it through.

### Use Cases

- Individual bloggers or small teams who want to check a change on a real build before it goes live.
- Sites whose pages are hard to judge from the editor’s preview pane alone, such as ones with complex layouts or data pulled from elsewhere.
- Teams that want to save work in progress without publishing it, but have no one to review it.
- Sites that want to [schedule entries](#scheduled-publishing) without a review process.

### Requirements

The requirements are the same as for [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial#requirements): the [GitHub](https://sveltiacms.app/docs/backends/github), [GitLab](https://sveltiacms.app/docs/backends/gitlab) or [Gitea/Forgejo](https://sveltiacms.app/docs/backends/gitea-forgejo) backend, and a sign-in that covers pull requests. A hosting service that builds deploy previews from pull requests is what makes the workflow worthwhile, though the CMS doesn’t require one.

### Configuration

Set the top-level `publish_mode` option to `preview`:

```yaml YAML
publish_mode: preview
```

```toml TOML
publish_mode = "preview"
```

```json JSON
{
  "publish_mode": "preview"
}
```

```js JavaScript
{
  publish_mode: 'preview',
}
```

Like the other publish modes, `preview` can also be set on a collection, overriding the top-level setting. See [Enabling the Workflow per Collection](https://sveltiacms.app/docs/workflows/editorial#enabling-the-workflow-per-collection).

The object form of the option takes the [`direct_publish`](https://sveltiacms.app/docs/workflows/editorial/direct-publishing), [`direct_asset_changes`](https://sveltiacms.app/docs/workflows/editorial/assets#skipping-the-review), [`allow_incomplete_drafts`](https://sveltiacms.app/docs/workflows/editorial/statuses#required-fields) and [`change_sets`](https://sveltiacms.app/docs/workflows/editorial/change-sets) options too. For example, to let editors skip the preview for a quick fix:

```yaml YAML
publish_mode:
  type: preview
  direct_publish: true
```

```toml TOML
[publish_mode]
type = "preview"
direct_publish = true
```

```json JSON
{
  "publish_mode": {
    "type": "preview",
    "direct_publish": true
  }
}
```

```js JavaScript
{
  publish_mode: {
    type: 'preview',
    direct_publish: true,
  },
}
```

#### Scheduled Publishing

With [Sveltia CMS Additions](https://sveltiacms.app/docs/additions), an entry can also be [scheduled to be published](https://sveltiacms.app/docs/additions/scheduling) at a set time, even when no one has the CMS open. There are no review stages to go through first: save the entry, open the dropdown menu of the **Publish** button in the entry editor, and select **Schedule**. A [pending deletion](https://sveltiacms.app/docs/workflows/editorial/deleting#deleting-a-published-entry) can be scheduled the same way.

Scheduling needs a pull request, so this is the workflow to use for it if you have no one to review changes. It isn’t available with the [Simple Workflow](https://sveltiacms.app/docs/workflows/simple).

### How It Works

Preview Workflow is Editorial Workflow with a single stage, Draft, so everything described under [How It Works](https://sveltiacms.app/docs/workflows/editorial#how-it-works) for Editorial Workflow applies, including the checks made before publishing. The differences are:

- An entry can be published as soon as it’s saved, with the Publish button in the entry editor or on the Drafts page.
- The Save button in the entry editor reads **Save Draft**. With [`direct_publish`](https://sveltiacms.app/docs/workflows/editorial/direct-publishing), a **Publish** button sits next to it.
- [Unsaved drafts](https://sveltiacms.app/docs/ui/content-editor/drafts#unsaved-drafts-in-a-workflow), which are only stored in your browser, are listed at the top of the Drafts page.
- The entry editor shows a Draft badge rather than a status menu, and the CMS doesn’t ask to send a saved entry for review.
- The Editorial Workflow page is called **Drafts**, and lays the unpublished entries out in a single column. If another collection uses Editorial Workflow with more than one stage, the page is a board with a column for each stage again, and an Open Authoring contributor always gets the board.
- Every pull request counts as a draft, whatever its label says. One labeled In Review or Ready by Editorial Workflow, by [Decap CMS](https://sveltiacms.app/docs/migration/netlify-decap-cms) or by hand can be published straight away, and its label is left alone.

Pull requests are labeled `sveltia-cms/draft` and kept as [draft pull requests](https://sveltiacms.app/docs/workflows/editorial/statuses#how-statuses-are-stored), which the Git service won’t merge. So publishing an entry takes two steps:

1. The CMS marks its pull request ready, relabeling it `sveltia-cms/pending_publish`.
1. It merges the pull request, [waiting for any required checks](https://sveltiacms.app/docs/workflows/editorial/publishing#waiting-for-required-checks) to pass.

If the merge fails, the entry stays unpublished with the new label.

Switching between Preview Workflow and Editorial Workflow keeps every unpublished entry. Deleting a published entry opens a pull request that removes it, as with [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial/deleting).

#### Required Fields

A draft can be saved with its [required fields](https://sveltiacms.app/docs/field-validation#required-fields) left empty, but they have to be filled in before the entry is published. See [Required Fields](https://sveltiacms.app/docs/workflows/editorial/statuses#required-fields) for details, including how to turn this off.

### Open Authoring

[Open Authoring](https://sveltiacms.app/docs/workflows/open) works with Preview Workflow as well. A contributor working on a fork still sends their entry for review when it’s ready, as they can’t publish it themselves. A maintainer then sees it as a draft that can be published right away.

Source: https://sveltiacms.app/docs/workflows/preview
