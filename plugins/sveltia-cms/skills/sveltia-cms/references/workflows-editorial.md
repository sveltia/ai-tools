# Publishing Workflows: Editorial Workflow and Preview Workflow

The editorial workflow that saves drafts as pull requests and moves them through review, and the preview workflow that does the same without review stages. Also covers the dashboard, branches and pull requests, checks and approvals before publishing, direct publishing that skips the review, asset changes, and change sets that group changes to several entries and files. For open authoring, which extends both workflows to contributors without write access, see `workflows-open.md`. For local development and the simple workflow, see `workflows.md`. For deploy previews, see `deployments.md`.

Generated from the Sveltia CMS documentation. Do not edit by hand.

## Editorial Workflow

This is an advanced remote workflow designed for teams that require a review process before changes are merged into the [configured branch](https://sveltiacms.app/docs/backends/branches#branch-selection). Editors can submit changes for review, and designated reviewers can approve or request modifications.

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

| Editor action | What happens in Git |
| --- | --- |
| Save a new entry | A branch named `cms/[COLLECTION_NAME]/[SLUG]` is created off the configured branch, the entry files are committed to it and a pull request is opened |
| Save an existing draft | Another commit is added to the same branch. An upload the draft no longer uses, e.g. an image replaced with another one, is removed from the branch in the same commit. If it had overwritten a published file, that file is restored instead |
| Change the status | The pull request’s label is updated. Moving the entry to Ready also [approves](https://sveltiacms.app/docs/workflows/editorial/publishing#approvals) the pull request, and moving it back withdraws the approval |
| Delete a published entry | A pull request is opened that removes the entry files |
| Publish | The pull request is merged and its branch is deleted |
| Discard | The pull request is closed without merging and its branch is deleted |

On GitLab the same applies, with merge requests in place of pull requests. Gitea and Forgejo call them pull requests, like GitHub.

Once an entry can be published, the entry editor has a single button for saving and publishing. It reads **Save** (**Save Draft** with Preview Workflow) while there are unsaved changes, as only what’s saved is published, and **Publish** once they’re saved. The other action is listed in its dropdown menu. With [Preview Workflow](https://sveltiacms.app/docs/workflows/preview) and [direct publishing](https://sveltiacms.app/docs/workflows/editorial/direct-publishing), there are two separate buttons instead. A team that merges on the Git service can [replace publishing with a link to the pull request](https://sveltiacms.app/docs/workflows/editorial/publishing#reviewing-on-the-git-service).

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
| `external_review` | `false` | Whether publishing is replaced with a link to [review and merge on the Git service](https://sveltiacms.app/docs/workflows/editorial/publishing#reviewing-on-the-git-service). Editorial Workflow only. |
| `change_sets` | `false` | Whether changes to several entries and files can be grouped in a [change set](https://sveltiacms.app/docs/workflows/editorial/change-sets), reviewed and published together. Top level only. |
| `allow_incomplete_drafts` | `true` | Whether a draft can be saved with its [required fields](https://sveltiacms.app/docs/workflows/editorial/publishing#required-fields) left empty. |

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

The `stages` option lists the [statuses](https://sveltiacms.app/docs/workflows/editorial/branches#statuses) an entry moves through, in order. It must start with `draft`, and an entry can be published once it reaches the last stage. Use it to drop a step your team doesn’t need:

- `[draft, pending_publish]` leaves out In Review. A saved draft can be marked ready straight away, which is all it takes before publishing.
- `[draft, pending_review]` leaves out Ready, so an entry can be published as soon as it has been sent for review.
- `[draft]` lets an entry be published right after it’s saved, which is what [Preview Workflow](https://sveltiacms.app/docs/workflows/preview) does.

The Editorial Workflow page shows a column for each stage that any collection uses. An entry can’t be dragged to a column its collection doesn’t use.

A pull request may be labeled with a stage its collection doesn’t use, because the option was changed or the label was set by another CMS. It’s then shown in the nearest earlier stage, so it never skips a step. Its label is left alone until the entry is moved.

#### Scheduled Publishing

With [Sveltia CMS Additions](https://sveltiacms.app/docs/additions), an entry can also be [scheduled to be published](https://sveltiacms.app/docs/additions/scheduling) at a set time, rather than right away. So can a [pending deletion](https://sveltiacms.app/docs/workflows/editorial/publishing#deleting-a-published-entry).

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

None of these fire for an entry published or deleted [on schedule](https://sveltiacms.app/docs/additions/scheduling) by Sveltia CMS Additions, as no CMS is open at that time to run them. The same goes for a pull request [merged on the Git service](https://sveltiacms.app/docs/workflows/editorial/publishing#reviewing-on-the-git-service).

### Learn More

- [Dashboard and Entry List](https://sveltiacms.app/docs/workflows/editorial/ui) covers where unpublished entries appear in the CMS, and how both views keep up with remote changes.
- [Branches and Pull Requests](https://sveltiacms.app/docs/workflows/editorial/branches) covers branch names, sharing a branch, entries added from a relation field, statuses, labels and squash merges.
- [Publishing and Deleting](https://sveltiacms.app/docs/workflows/editorial/publishing) covers the checks, approvals and required fields that gate publishing, how to merge on the Git service instead, and how entries are deleted.
- [Direct Publishing](https://sveltiacms.app/docs/workflows/editorial/direct-publishing) covers saving and publishing an entry in one go, bypassing the review.
- [Reviewing Asset Changes](https://sveltiacms.app/docs/workflows/editorial/assets) covers how changes made in the Asset Library are reviewed and published.
- [Change Sets](https://sveltiacms.app/docs/workflows/editorial/change-sets) covers reviewing and publishing changes to several entries and files together.

Source: https://sveltiacms.app/docs/workflows/editorial

---

## Reviewing Asset Changes

With Editorial Workflow, changes made in the [Asset Library](https://sveltiacms.app/docs/ui/asset-library#asset-upload) are reviewed too, so a file can’t be added to or removed from your site, triggering a build, by accident. The same goes for [Preview Workflow](https://sveltiacms.app/docs/workflows/preview).

### Which Changes Are Reviewed

The review covers:

- uploading and replacing files
- deleting files
- editing the [metadata](https://sveltiacms.app/docs/media/internal#asset-metadata) of files

The media folder of a collection follows the publish mode of the collection, and the global media folder follows the top-level one. Some other changes are still committed directly. See [Limitations](#limitations).

### How Changes Are Saved

Each change is saved to a pull request of its own, on a branch named `cms/=assets/` followed by a short ID, instead of being committed to the configured branch. A further change to a file that already has a pull request is added to that pull request.

Until the pull request is published or discarded, the file can’t be renamed, moved, edited or deleted, and an uploaded file isn’t on your site. A deleted file stays in the Asset Library, and on your site, until the deletion is published.

### Reviewing Changes

Each pull request has a card on the [Editorial Workflow dashboard](https://sveltiacms.app/docs/workflows/editorial/ui#dashboard), in the column of its status. Drag the card to another column, or use its button to move it to the next [stage](https://sveltiacms.app/docs/workflows/editorial#review-stages), the way you do an entry. The stages are those of the collection whose media folder the files are in, or of the site for the global media folder.

A file waiting for review is also listed in the Asset Library with an **Awaiting Review** section in its details, which says what the pull request does and lists the files it uploads, deletes and edits the metadata of.

### Publishing or Discarding Changes

Once the files are in the last stage, or [direct publishing](https://sveltiacms.app/docs/workflows/editorial/direct-publishing) is enabled, a user who can merge pull requests can **Publish** them from the dashboard or the Asset Library, which merges the pull request, or **Discard** them, which closes the pull request and deletes the branch. Both ask you to confirm first, and the dialog says what is about to happen.

Publishing merges the whole pull request, so the other changes in it, such as the other files of the same batch, are published with it.

With [`external_review`](https://sveltiacms.app/docs/workflows/editorial/publishing#reviewing-on-the-git-service), the pull request is merged on the Git service instead.

#### Safety Checks

Before publishing, the confirmation dialog lists any files that aren’t ordinary media or documents, such as SVG images and HTML pages, as they may run scripts on your site or change how it’s built. Publish them only if you trust them.

The CMS only merges the pull request if it still holds the files you were shown, so a commit someone pushed to the branch in the meantime has to be reviewed first. A pull request that deletes or changes anything but the files and metadata it shows, such as another file in the repository, is refused and has to be merged on the Git service.

### Skipping the Review

Set the `direct_asset_changes` option to `true` in the object form of the [`publish_mode`](https://sveltiacms.app/docs/workflows/editorial#options) option to let the Asset Library commit its changes straight to the configured branch instead, as it does with the [Simple Workflow](https://sveltiacms.app/docs/workflows/simple):

```yaml YAML
publish_mode:
  type: editorial_workflow
  direct_asset_changes: true
```

```toml TOML
[publish_mode]
type = "editorial_workflow"
direct_asset_changes = true
```

```json JSON
{
  "publish_mode": {
    "type": "editorial_workflow",
    "direct_asset_changes": true
  }
}
```

```js JavaScript
{
  publish_mode: {
    type: 'editorial_workflow',
    direct_asset_changes: true,
  },
}
```

### Limitations

- Moving and renaming files, and creating, renaming and deleting folders, are still committed straight to the configured branch.
- Replacing or deleting a file that entries use also rewrites those entries, which can’t be reviewed from the Asset Library yet. The CMS refuses the change rather than commit the entries without review, unless `direct_asset_changes` is `true`.
- A file waiting for review can’t be picked in an entry until it’s published, and neither can a file whose deletion is waiting. A deletion is refused when it’s published if an entry has come to use the file by then.
- A file whose deletion or metadata edit is waiting for review can’t be replaced until it’s published or discarded.
- Files that are waiting for review in different pull requests can’t be replaced in one go. Publish or discard them first.

Source: https://sveltiacms.app/docs/workflows/editorial/assets

---

## Branches and Pull Requests

The editorial workflow keeps each entry’s unpublished work on its own branch with a pull request. This page describes how those branches and pull requests are named, shared, labeled and merged. See the [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial) page for how to set it up.

### Branch Names

An entry’s branch is named `cms/[COLLECTION_NAME]/[SLUG]`, e.g. `cms/posts/hello-world`. Two options add to the name:

- With the [`root_dir`](https://sveltiacms.app/docs/backends/repository-structure#monorepos) option, the directory comes after `cms/` in the branch name, e.g. `cms/apps/blog/posts/hello-world`, so the sites of a monorepo keep their branches apart.
- While a branch other than the configured one is open with the [`other_branches`](https://sveltiacms.app/docs/backends/branches#multiple-branches) option, the base branch is added before the collection name, e.g. `cms/=staging/posts/hello-world` or `cms/apps/blog/=staging/posts/hello-world`.

Branches for [asset changes](https://sveltiacms.app/docs/workflows/editorial/assets) and [change sets](https://sveltiacms.app/docs/workflows/editorial/change-sets#branch-names) have names of their own.

**Branches from Earlier Versions**

Sveltia CMS 5.17.0 and earlier used `@` instead of `=` in branch names. Existing branches keep their names and still work, but update any branch filters in your CI/CD configuration.

### Sharing a Branch

A workflow branch is named after the entry, not after the editor. So two people working on the same entry work on the same branch, and anyone with push access can commit to it.

Because of this, the CMS checks the branch before saving, as described below. Publishing checks the pull request first too; see [Checks Before Publishing](https://sveltiacms.app/docs/workflows/editorial/publishing#checks-before-publishing).

#### Someone Else’s Draft

Opening a published entry loads its draft, if it has one, instead of the published version. So anything you save is added to that draft, and publishing the entry publishes all of it. To keep this from being a surprise, a notice at the top of the editor says who has unpublished changes to the entry and when they were last saved. It isn’t shown to the person who started the draft, or for a new entry or a pending deletion.

Click **Compare with Published** in the notice to open the [Revisions dialog](https://sveltiacms.app/docs/ui/content-editor/drafts#comparing-revisions) on the draft, next to the latest published version. The Publish dialog repeats the warning, naming the person whose changes will go live with yours.

The CMS goes by the author of the pull request. It says nothing when the Git host doesn’t tell who that is, or when Sveltia CMS Additions makes its own app the author of the commits.

#### Saving over Other Changes

Saving compares the branch with the draft first. If the entry has been changed on the branch since it was opened, a dialog says who changed it and when. Nothing is written until the user chooses Save Anyway. See [Conflict Resolution](https://sveltiacms.app/docs/ui/content-editor/saving#conflict-resolution).

A push may also land at the last moment. The CMS makes sure a save is never built on top of something the user hasn’t seen:

- On GitHub, the commit names the commit the entry was loaded or saved at, so GitHub refuses the save if the branch has moved on.
- GitLab, Gitea and Forgejo can’t be told which commit to build on. Instead, the CMS checks that the branch still points at that commit right before saving, and refuses the save otherwise. Trying again reads the entry back first.

  Each file the save changes is also checked against its version as of that commit. So if a push lands between that check and the save and touches the same files, GitLab, Gitea or Forgejo refuses the save.

#### Saving onto an Existing Branch

An entry that has no pull request yet may be saved onto a branch that already exists. The save then starts the branch over from the configured branch, so nothing an earlier pull request left on it is carried into the new one. That earlier pull request may have been merged without deleting the branch, or closed on GitHub, GitLab, Gitea or Forgejo rather than discarded in the CMS.

If a pull request is still open from that branch, though, the save is refused, with a message giving the pull request’s number. That’s a pull request the board doesn’t show:

- one that has lost its status label
- one that goes to another branch
- one the CMS didn’t open

The CMS won’t commit onto it, because whatever else it holds would then be published along with the entry. Close it on the Git service, or, if it’s one the CMS opened, add its status label back to put it on the board again.

#### Matching a Pull Request to an Entry

A pull request is taken for an entry’s own only if it:

- goes from a branch of the repository to the configured branch
- holds one of the entry’s files, or a file the entry had before it was renamed

If its base branch is changed to something else, the CMS stops treating it as the entry’s and leaves it alone, rather than relabeling or merging it in the entry’s name. The entry is then listed as it was before the pull request existed.

Likewise, a pull request from the entry’s branch that holds a different entry isn’t offered in the entry’s editor.

### Entries Added or Edited from a Relation Field

A [Relation](https://sveltiacms.app/docs/fields/relation) field can [create a related entry](https://sveltiacms.app/docs/fields/relation#creating-related-entries) on the fly with its **Add** button, e.g. a new section for a help center article, and [edit a selected one](https://sveltiacms.app/docs/fields/relation#editing-related-entries) with its **Edit** button, e.g. to fix a typo in an author’s bio. With the Editorial Workflow, the new entry or the changes are committed to the **pull request of the entry being edited** rather than getting a branch of their own. They’re then reviewed together and published in the same merge.

The dialog can be nested, e.g. adding a section from an article and then a tile from the section, and every entry created or edited that way goes into the same pull request.

- The [Editorial Workflow page](https://sveltiacms.app/docs/workflows/editorial/ui#dashboard) shows a single card for the pull request: the card of the entry being edited, which lists the new entries, e.g. “Also adds Section: Guides”, and the edited ones, e.g. “Also changes Author: Ada Lovelace”.
- Until the pull request is published, the new entries aren’t listed in their own collections, but the Relation field shows them by their labels whenever the entry is opened. They count toward their collections’ [`limit`](https://sveltiacms.app/docs/collections/entries/operations#limiting-entry-count), and another entry added with the same title gets a distinct slug.
- An edited entry stays listed in its own collection as published. The Relation field shows it, and edits it again, as the pull request has it. Opening the entry on its own shows a notice that its changes are waiting in the other entry’s pull request. It can still be saved, but the two sets of changes then have to be combined when the pull request is published, which fails if they overlap.
- Publishing the pull request publishes the new and edited entries too, firing the `prePublish` and `postPublish` [event hooks](https://sveltiacms.app/docs/workflows/editorial#event-hooks) for each of them.
- The new entries can’t be edited or removed on their own before then, only edited again from the Relation field. Discarding the pull request discards them, and the changes to the edited entries, along with the entry. [Deleting a published entry](https://sveltiacms.app/docs/workflows/editorial/publishing#deleting-a-published-entry) whose pull request is still open takes the new entries off the branch and puts the edited ones back as they are published, so the removal doesn’t publish them.

The Add and Edit buttons aren’t offered in these cases:

- **For the entry’s own collection.** A pull request stands for a single entry, so a second entry of the same collection in it couldn’t be told apart from the first.
- **For a collection under the workflow on its own, while the entry being edited is saved directly.** The new entry or the changes would skip the review.

The Edit button isn’t offered either for an entry that has a pull request of its own, or whose changes are already waiting in the pull request of another entry.

### Saving and Sending for Review

Saving an entry doesn’t hand it to anyone — it stays a draft until someone moves it on. So when a user saves an entry that’s still in the Draft status, the CMS asks what to do next:

- **Send for Review** moves the entry to In Review straight away, ready for someone to look at.
- **Later** leaves it as a draft. It can be sent whenever the user likes, using the status button in the entry editor or by dragging its card between columns on the Editorial Workflow page.

When the In Review stage is left out with the [`stages`](https://sveltiacms.app/docs/workflows/editorial#review-stages) option, the prompt offers **Mark as Ready** instead, which moves the entry to Ready. With [direct publishing](https://sveltiacms.app/docs/workflows/editorial/direct-publishing), Save and Publish doesn’t ask anything, as there’s nothing left to do.

The prompt only appears while an entry is still a draft. Saving one that’s already In Review or Ready leaves its status alone. The prompt is also withheld while the entry still has required fields to fill in, because there’s nothing worth handing over yet.

### Statuses

An unpublished entry moves through three stages, shown as columns on the Editorial Workflow page and as a status button in the entry editor:

| Status    | Label                         | Meaning                         |
| --------- | ----------------------------- | ------------------------------- |
| Draft     | `sveltia-cms/draft`           | Work in progress                |
| In Review | `sveltia-cms/pending_review`  | Ready for someone to look at    |
| Ready     | `sveltia-cms/pending_publish` | Approved and ready to be merged |

The [`stages`](https://sveltiacms.app/docs/workflows/editorial#review-stages) option can leave out In Review or Ready.

A pending deletion carries a fourth label, `sveltia-cms/pending_deletion`. It isn’t a stage — there’s no review to move it through, only the deletion itself to carry out or call off — so it doesn’t appear as a column. See [Deleting Entries](https://sveltiacms.app/docs/workflows/editorial/publishing#deleting-entries).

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

### Squash Merges

To squash all the commits in a pull/merge request into a single commit when it’s merged, add the `squash_merges` option to the `backend` section. Otherwise, a merge commit is created. This is supported with all three backends.

```yaml YAML
backend:
  name: github
  repo: user/repo
  squash_merges: true
```

```toml TOML
[backend]
name = "github"
repo = "user/repo"
squash_merges = true
```

```json JSON
{
  "backend": {
    "name": "github",
    "repo": "user/repo",
    "squash_merges": true
  }
}
```

```js JavaScript
{
  backend: {
    name: 'github',
    repo: 'user/repo',
    squash_merges: true,
  },
}
```

See the [GitHub](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/about-pull-request-merges#squash-and-merge-your-commits) or [GitLab](https://docs.gitlab.com/user/project/merge_requests/squash_and_merge/) documentation for more information about squash merging. On Gitea and Forgejo, the repository has to allow the Squash merge style, which is one of the merge styles in its pull request settings.

Source: https://sveltiacms.app/docs/workflows/editorial/branches

---

## Change Sets

A change set is a group of changes that are reviewed and published as one. It has a branch of its own and a single pull request, so a new campaign page, the blog post announcing it and the images they use get one deploy preview and go live at the same moment.

Without change sets, each entry has [its own pull request](https://sveltiacms.app/docs/workflows/editorial#how-it-works) and is published on its own.

### Enabling Change Sets

Add the `change_sets` option to the object form of the top-level `publish_mode` option:

```yaml YAML
publish_mode:
  type: editorial_workflow
  change_sets: true
```

```toml TOML
[publish_mode]
type = "editorial_workflow"
change_sets = true
```

```json JSON
{
  "publish_mode": {
    "type": "editorial_workflow",
    "change_sets": true
  }
}
```

```js JavaScript
{
  publish_mode: {
    type: 'editorial_workflow',
    change_sets: true,
  },
}
```

Change sets work with both [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial) and [Preview Workflow](https://sveltiacms.app/docs/workflows/preview), and have the same [requirements](https://sveltiacms.app/docs/workflows/editorial#requirements). With [Open Authoring](https://sveltiacms.app/docs/workflows/open), both maintainers and contributors can use them. See [Change Sets from Contributors](#change-sets-from-contributors) for what’s different for contributors.

### Working on a Change Set

1. On the Editorial Workflow page, choose **New Change Set** and give it a name, which becomes the title of the pull request.
2. The CMS reloads with the change set open. A notice with its name is shown on every page other than the set’s review screen.
3. Edit entries and files as usual. You don’t send them for review one at a time, because each save is committed straight to the set’s branch.
4. Choose **Review** in the notice to see what the set contains, or **Leave** to go back to your usual branch.

While you’re in a set:

- You see the site as it will be once the set is published. A new entry can be selected in a Relation field right away, and published with the entry that refers to it.
- Every change goes to the set, including changes to Asset Library files and to collections using the [Simple Workflow](https://sveltiacms.app/docs/workflows/simple).
- Entries waiting for review in other pull requests aren’t listed.
- Commits aren’t marked to skip your site’s build, even with [automatic deployments disabled](https://sveltiacms.app/docs/deployments/manual#skipping-automatic-deployments), so the deploy preview stays up to date.

The set’s pull request is opened after the first save. Anyone with write access to the repository can then open the set from the Editorial Workflow page and add to it, so a team can work on it together.

**Warning**

A change set is listed only once something has been saved to it. If you leave a new set before your first save, you can’t open it again from the CMS.

### Starting a Change Set from Git

A developer can also start a change set outside the CMS, e.g. so that editors can write the content for a redesign on the same branch as the code:

1. In the site’s repository, create a branch named `cms/=changes/` followed by an ID, e.g. `cms/=changes/redesign`. The name [has more parts](#branch-names) if you use `root_dir`, or if the set is for a branch opened with `other_branches`.
2. Push your changes and open a pull request from it to the configured branch, or to the branch opened with `other_branches`.
3. Add the `sveltia-cms/draft` label to the pull request, creating the label first if the repository doesn’t have it yet. If you’ve set a [custom label prefix](https://sveltiacms.app/docs/workflows/editorial/branches#custom-label-prefix), use that instead of `sveltia-cms/`.

The Editorial Workflow page then lists the set under the title of the pull request, and editors can open it and work on it like any other. A pull request isn’t listed if it lacks the label, comes from a fork or targets a different branch.

The ID can contain letters, digits and hyphens, up to 80 characters. It can’t end with a hyphen and exactly four hexadecimal digits (`0`–`9` and `a`–`f`), so `redesign-2026` doesn’t work. The CMS mistakes such an ID for one from an earlier version and doesn’t recognize the branch.

If the branch changes anything besides entries and asset files, such as the site’s code, editors can still edit its content, but the CMS [refuses to publish the set](#checks-before-publishing). Merge the pull request on the Git service instead.

**Warning**

**Discard** closes the pull request and deletes the whole branch, including any code on it. Warn your editors about this, and keep a copy of the branch.

### Reviewing a Change Set

The review screen takes the place of the Editorial Workflow page while a set is open. It lists the entries and other files the set adds, changes or deletes. From there, you can:

- check the [deploy preview](https://sveltiacms.app/docs/deployments/previews) of the whole set with **Open Preview**. Until the preview is ready, the button shows [the state of the build](https://sveltiacms.app/docs/deployments/previews#change-set-review-screen). If the build fails or no preview is found, you can check again
- with Editorial Workflow, move the set to another [review stage](https://sveltiacms.app/docs/workflows/editorial#review-stages) using the status menu, which offers the stages of the site and of every collection the set changes
- **Publish** the set, which merges the pull request
- **Discard** the set, which closes the pull request and deletes the branch

A set can be published once it reaches the last stage, or at any stage with [direct publishing](https://sveltiacms.app/docs/workflows/editorial/direct-publishing), which the site and every reviewed collection in the set have to allow. You need permission to merge the pull request, and no collection in the set can have [`publish: false`](https://sveltiacms.app/docs/workflows/editorial/publishing#restricting-publishing-and-deletion). Once the set is published or discarded, the CMS goes back to your usual branch.

If the site or any collection the set changes has [`external_review`](https://sveltiacms.app/docs/workflows/editorial/publishing#reviewing-on-the-git-service) on, the set has to be merged on the Git service.

The [`prePublish` and `postPublish`](https://sveltiacms.app/docs/api/events) hooks run for each entry the set adds or changes. A `prePublish` handler can [change those entries](https://sveltiacms.app/docs/api/events#changing-an-entry-before-publishing). Deleting entries through a set doesn’t run the `preUnpublish` and `postUnpublish` hooks.

### Change Sets from Contributors

With [Open Authoring](https://sveltiacms.app/docs/workflows/open), a contributor’s change set works like their entries do:

- The set’s branch is in their fork, so only they can open the set in the CMS.
- Saving doesn’t open a pull request. The contributor opens one by moving the set to In Review with the status menu on the review screen. Moving the set back to Draft marks the pull request as a draft.
- There’s no **Publish** button. A maintainer reviews and merges the pull request on the Git service, as contributors’ sets [aren’t listed](https://sveltiacms.app/docs/workflows/open/reviewing#reviewing-in-sveltia-cms) on the maintainers’ Editorial Workflow page.
- **Discard** closes the pull request, if there is one, and deletes the branch from their fork.

While a set is open, contributors can also do what they otherwise can’t: change files in the Asset Library, delete published entries and reorder entries. These changes go to the set’s branch and are reviewed with the rest of it.

The review screen may not offer a deploy preview for a contributor’s set.

### Checks Before Publishing

The CMS only publishes what it has shown you:

- If someone else has added to the set since you opened it, you’re asked to reload and review the latest version first.
- A set is refused if it changes anything besides entries and asset files, e.g. your site’s code or the CMS configuration. So is a set with too many files for the Git service to list in full, such as 300 or more on GitHub. Review and merge these on the Git service instead.
- Edits you haven’t saved are left out, and the confirmation dialog warns you about them.
- The confirmation dialog also lists files that aren’t ordinary media or documents, such as SVG images and HTML pages, as they may run scripts on your site or change how it’s built. Publish them only if you trust them.

### Branch Names

The branch is named `cms/=changes/` followed by an ID made from the set’s name, e.g. `cms/=changes/spring-launch-3f2a9c`. In a contributor’s fork, the fork’s path comes after `cms/`, e.g. `cms/[FORK_OWNER]/[FORK_NAME]/=changes/spring-launch-3f2a9c`.

The [`root_dir`](https://sveltiacms.app/docs/backends/repository-structure#monorepos) and [`other_branches`](https://sveltiacms.app/docs/backends/branches#multiple-branches) options add to it the same way as to [other workflow branches](https://sveltiacms.app/docs/workflows/editorial/branches#branch-names).

### Limitations

- Entries that already have a pull request of their own can’t be moved into a set. Changing the same entry in both places can cause a merge conflict.
- A set can’t be updated with newer changes from the configured branch. Resolve a conflict on the Git service.
- A single entry can’t be removed from a set. You can undo its changes by hand, or discard the whole set.
- A set can’t be [scheduled](https://sveltiacms.app/docs/additions/scheduling) for publishing.

Source: https://sveltiacms.app/docs/workflows/editorial/change-sets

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

[Required fields](https://sveltiacms.app/docs/workflows/editorial/publishing#required-fields) have to be filled in either way, as the entry goes live.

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
- with [`external_review`](https://sveltiacms.app/docs/workflows/editorial/publishing#reviewing-on-the-git-service), which makes the CMS ignore `direct_publish`

Source: https://sveltiacms.app/docs/workflows/editorial/direct-publishing

---

## Publishing and Deleting Entries

This page describes what has to be true before an entry can be published in the editorial workflow, and how entries are deleted. See the [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial) page for how to set it up.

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
  - the entries whose [Relation](https://sveltiacms.app/docs/fields/relation) references a rename or deletion rewrites, including the references to the other entries [deleted along with it](#deleting-several-entries-at-once)
  - the new entries [added from a Relation field](https://sveltiacms.app/docs/workflows/editorial/branches#entries-added-or-edited-from-a-relation-field) of the entry, which its card lists, as long as their files are still new to the configured branch
  - the existing entries [edited from a Relation field](https://sveltiacms.app/docs/workflows/editorial/branches#entries-added-or-edited-from-a-relation-field) of the entry, which its card lists as well. That includes the entries whose references a rename rewrites
  - the entries below a [nested](https://sveltiacms.app/docs/collections/entries/nested) entry that move along with it

  A file the merge would leave exactly as the configured branch already has it passes as well;

- every file it leaves behind is a regular file, rather than a symbolic link or a Git submodule;
- none of its assets is in a folder the CMS itself may be served from, or is an admin page or configuration file in a folder named like one; see [Read-Only Folders](https://sveltiacms.app/docs/ui/asset-library/folders#read-only-folders);
- the list of files it changes is complete, rather than cut short by the Git service on a very large pull request.

Otherwise the publish is refused, with a message saying why:

- If the branch has moved on, the message asks the user to reload the page and review the latest version.
- If the pull request holds anything else — a change to the site’s code, a CI workflow, configuration, another entry — the message says it comes with changes the CMS can’t show. It then has to be reviewed and merged on GitHub, GitLab, Gitea or Forgejo instead, where every change it holds is visible.

Once the checks pass, the merge is pinned to the commit that was checked. A push made in the meantime makes the merge fail rather than go along with it.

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

### Approvals

The configured branch can require a pull request to be approved before it’s merged: a [required review](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches#require-pull-request-reviews-before-merging) on GitHub, an [approval rule](https://docs.gitlab.com/user/project/merge_requests/approvals/) on GitLab or a protected branch that requires approvals on Gitea and Forgejo.

Marking an entry as Ready is how you approve it in the CMS. Moving it there from Draft or In Review also approves its pull request on your behalf, without a trip to the Git service. Publishing an entry straight from Draft, with [Preview Workflow](https://sveltiacms.app/docs/workflows/preview) or [direct publishing](https://sveltiacms.app/docs/workflows/editorial/direct-publishing), marks it as Ready first, so it’s approved as well.

The approval is given for the commit the entry was reviewed at. GitLab refuses it if the branch has moved on since, while GitHub, Gitea and Forgejo record it against that commit. If a [`prePublish` hook](https://sveltiacms.app/docs/api/events#changing-an-entry-before-publishing) changes the entry, that adds a commit, which can dismiss earlier approvals. The CMS then approves the new commit on your behalf.

Moving the entry back to Draft or In Review withdraws your approval, so the pull request can’t be merged on the strength of it:

- GitHub doesn’t let a submitted review be deleted, so it’s dismissed instead. A protected branch may allow only some users to dismiss reviews.
- GitLab revokes the approval.
- Gitea and Forgejo delete the review.

Nothing is approved in these cases:

- The pull request is your own. GitHub, Gitea and Forgejo don’t let you approve your own pull request, and GitLab can be set up to forbid it too, so the CMS doesn’t try. Ask a colleague to mark the entry as Ready instead.
- You’re an [Open Authoring](https://sveltiacms.app/docs/workflows/open) contributor. Your approval wouldn’t count toward the branch’s requirement.
- The pull request is one an Open Authoring contributor opened from their fork. The CMS only shows you the entry, not everything else on their branch, so approve it on the Git service once you’ve reviewed the whole pull request. See [Reviewing in Sveltia CMS](https://sveltiacms.app/docs/workflows/open/reviewing#reviewing-in-sveltia-cms).
- The entry is published from In Review, which the [`stages`](https://sveltiacms.app/docs/workflows/editorial#review-stages) option allows when it leaves out Ready. The entry never passes through Ready, so nothing approves it.

The CMS approves and withdraws with your own access. If the Git service doesn’t let you, for example because you aren’t an eligible approver on GitLab, the status still changes, and the review can be given or withdrawn on the Git service itself.

### Reviewing on the Git Service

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

#### What Changes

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

#### Ignored Combinations

The option is ignored, and the CMS shows a warning, if it’s combined with:

- the `simple` publish mode, which doesn’t use pull requests
- the `preview` publish mode or `stages: [draft]`, where the pull request stays a draft, which the Git service can’t merge

#### Limitations

- The `prePublish`, `postPublish`, `preUnpublish` and `postUnpublish` [event hooks](https://sveltiacms.app/docs/api/events) don’t run in the CMS for a pull request merged on the Git service.
- The [`squash_merges`](https://sveltiacms.app/docs/workflows/editorial/branches#squash-merges) option doesn’t apply.
- The workflow branch is only deleted if the Git service is set up to do so.
- The board shows the merge on its next [check for remote changes](https://sveltiacms.app/docs/workflows/editorial/ui#keeping-up-with-remote-changes).
- An entry [scheduled](https://sveltiacms.app/docs/additions/scheduling) before the option was turned on is still published at its time. Moving it back to an earlier stage unschedules it.
- Opening the pull request requires an account on the Git service. A [Sveltia CMS Additions](https://sveltiacms.app/docs/additions) user without one can’t open it in a private repository.
- Moving an entry to Ready still [approves](#approvals) the pull request on your behalf. If your team approves only on the Git service, leave out that stage with `stages: [draft, pending_review]`.

### Required Fields

A draft is work in progress, so an entry in the Draft status can be saved with its [required fields](https://sveltiacms.app/docs/field-validation#required-fields) left empty. Nothing is marked as an error, and the entry keeps its pull request like any other draft.

Required fields are enforced as soon as the entry leaves the drafting stage. While a required field is empty, moving the entry to In Review or Ready and publishing it are all refused, in the entry editor and on the Editorial Workflow page alike. The fields that need attention are marked so that they are easy to find.

To require the fields in drafts as well, set the [`allow_incomplete_drafts`](https://sveltiacms.app/docs/workflows/editorial#options) option to `false`. A draft then can’t be saved until its required fields are filled in, like any other entry.

Every other validation rule applies to a draft save as it always has: a value that breaks a `pattern`, `minlength`, `min` or `max` option is still rejected. Only being empty is excused, and only while the entry is a draft.

**A draft can break your build**

Saving a draft commits it to the workflow branch, so whatever builds that branch has to cope with the missing values. A framework that validates content against a schema — [Astro content collections](https://docs.astro.build/en/guides/content-collections/) with Zod, for example — will fail on a field its schema requires. The deploy preview for the pull request then goes red until the entry is filled in. Nothing reaches the configured branch until the entry is published, so the production build is unaffected.

If that gets in the way, make the schema tolerant of drafts — `.optional()` or `.nullable()` on the fields in question — or keep those fields required in the CMS and fill them in before saving.

### Deleting Entries

Deletion goes through review like any other change, so removing an entry from the configured branch is a two-step process. What the Delete button does depends on whether the entry has ever been published.

#### Deleting a Published Entry

Deleting a published entry opens a pull request that removes its files. **The entry stays in the configured branch until that pull request is published.** Until then it appears in the entry list and on the Editorial Workflow page with a **Pending Deletion** badge.

Because there’s nothing to review or edit, a pending deletion doesn’t move through the three stages. It carries the `sveltia-cms/pending_deletion` label rather than one of the stage labels. So it’s never mistaken for content waiting to go live, including by another CMS reading the same repository.

It’s listed in its own section below the board, and its card offers two actions:

- **Cancel** closes the pull request and leaves the entry in place.
- **Delete** merges the pull request, which removes the entry.

Opening a pending deletion in the entry editor shows its content for reference only. The fields are read-only and there’s no Save button, because the only things left to do are carrying the deletion out or calling it off.

**Different from Decap CMS**

Decap CMS has a separate Unpublish action, and its Delete button removes the entry from the configured branch immediately. Sveltia CMS has no Unpublish action: deleting a published entry _is_ the unpublish process, so making the change and releasing it stay separate, the same as with any edit. See [issue #770](https://github.com/sveltia/sveltia-cms/issues/770).

##### Deleting Several Entries at Once

[Selecting several entries](https://sveltiacms.app/docs/ui/content-library#bulk-actions) in the entry list and deleting them opens a pull request for each entry. Each one also removes the [Relation](https://sveltiacms.app/docs/fields/relation#cascading-deletions) references to every entry in the selection.

To tell which pull requests belong together, the CMS records the selection in each description as a hidden HTML comment:

```html
<!-- sveltia-cms:deletion-group=ID -->
```

Don’t remove or edit this comment. When one of the deletions is published, the [checks before publishing](#checks-before-publishing) accept rewritten references to the entries recorded in the same selection, and to no others. Without the comment, the pull request may be refused for holding changes the CMS can’t account for.

An entry deleted on its own, from the Content Editor or as the only entry of its collection selected, gets no such comment. Its pull request removes only the references to that entry, and it’s published on its own.

#### Deleting an Unpublished Entry

- If the entry has **never been published**, deleting it closes its pull request. Nothing is left behind, because nothing was ever merged into the configured branch.
- If the entry **updates a published one**, it can be discarded or deleted:
  - **Discard** closes the pull request and restores the published version, which stays in the configured branch. The entry itself isn’t deleted.
  - **Delete** takes the entry off the site. Its pull request is reused for the removal, which drops the pending changes, and then works like [deleting a published entry](#deleting-a-published-entry). Deleting the entry from the entry list does the same.

### Restricting Publishing and Deletion

Two collection options let you limit what editors can do. Both are set on the collection, not on the backend:

- `publish: false` hides the publishing controls, including Save and Publish with [direct publishing](https://sveltiacms.app/docs/workflows/editorial/direct-publishing), so editors can move an entry through the review stages but someone else has to publish it. With [`external_review`](#reviewing-on-the-git-service), the link to the pull request still shows, as it doesn’t publish anything.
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

## Dashboard and Entry List

With [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial), unpublished entries appear in two places: the dashboard, where you review and publish them, and the entry list of each collection.

### Dashboard

![The Editorial Workflow board with Drafts, In Review and Ready columns of entry cards](https://sveltiacms.app/images/landing/editorial-workflow-light.webp?20261205)

The dashboard is a board with a column for each status. Open it with **Editorial Workflow** in the top navigation. Drag a card from one column to another to change an entry’s status, or use the status button in the entry editor. Each card also offers the actions available at that stage, and clicking the card opens the entry in the editor.

With [Open Authoring](https://sveltiacms.app/docs/workflows/open), the board also lists the pull requests contributors have opened from their forks, marked **From a fork**. They’re reviewed and merged on GitHub, GitLab, Gitea or Forgejo rather than published from the CMS. See [Reviewing in Sveltia CMS](https://sveltiacms.app/docs/workflows/open/reviewing#reviewing-in-sveltia-cms).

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

The object form of the option takes the [`direct_publish`](https://sveltiacms.app/docs/workflows/editorial/direct-publishing), [`direct_asset_changes`](https://sveltiacms.app/docs/workflows/editorial/assets#skipping-the-review), [`allow_incomplete_drafts`](https://sveltiacms.app/docs/workflows/editorial/publishing#required-fields) and [`change_sets`](https://sveltiacms.app/docs/workflows/editorial/change-sets) options too. For example, to let editors skip the preview for a quick fix:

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

With [Sveltia CMS Additions](https://sveltiacms.app/docs/additions), an entry can also be [scheduled to be published](https://sveltiacms.app/docs/additions/scheduling) at a set time, even when no one has the CMS open. There are no review stages to go through first: save the entry, open the dropdown menu of the **Publish** button in the entry editor, and select **Schedule**. A [pending deletion](https://sveltiacms.app/docs/workflows/editorial/publishing#deleting-a-published-entry) can be scheduled the same way.

Scheduling needs a pull request, so this is the workflow to use for it if you have no one to review changes. It isn’t available with the [Simple Workflow](https://sveltiacms.app/docs/workflows/simple).

### How It Works

Preview Workflow is Editorial Workflow with a single stage, Draft, so everything described under [How It Works](https://sveltiacms.app/docs/workflows/editorial#how-it-works) for Editorial Workflow applies, including the checks made before publishing. The differences are:

- An entry can be published as soon as it’s saved, with the Publish button in the entry editor or on the Drafts page.
- The Save button in the entry editor reads **Save Draft**. With [`direct_publish`](https://sveltiacms.app/docs/workflows/editorial/direct-publishing), a **Publish** button sits next to it.
- [Unsaved drafts](https://sveltiacms.app/docs/ui/content-editor/drafts#unsaved-drafts-in-a-workflow), which are only stored in your browser, are listed at the top of the Drafts page.
- The entry editor shows a Draft badge rather than a status menu, and the CMS doesn’t ask to send a saved entry for review.
- The Editorial Workflow page is called **Drafts**, and lays the unpublished entries out in a single column. If another collection uses Editorial Workflow with more than one stage, the page is a board with a column for each stage again, and an Open Authoring contributor always gets the board.
- Every pull request counts as a draft, whatever its label says. One labeled In Review or Ready by Editorial Workflow, by [Decap CMS](https://sveltiacms.app/docs/migration/netlify-decap-cms) or by hand can be published straight away, and its label is left alone.

Pull requests are labeled `sveltia-cms/draft` and kept as [draft pull requests](https://sveltiacms.app/docs/workflows/editorial/branches#statuses), which the Git service won’t merge. So publishing an entry takes two steps:

1. The CMS marks its pull request ready, relabeling it `sveltia-cms/pending_publish`.
1. It merges the pull request, [waiting for any required checks](https://sveltiacms.app/docs/workflows/editorial/publishing#waiting-for-required-checks) to pass.

If the merge fails, the entry stays unpublished with the new label.

Switching between Preview Workflow and Editorial Workflow keeps every unpublished entry. Deleting a published entry opens a pull request that removes it, as with [Editorial Workflow](https://sveltiacms.app/docs/workflows/editorial/publishing#deleting-entries).

#### Required Fields

A draft can be saved with its [required fields](https://sveltiacms.app/docs/field-validation#required-fields) left empty, but they have to be filled in before the entry is published. See [Required Fields](https://sveltiacms.app/docs/workflows/editorial/publishing#required-fields) for details, including how to turn this off.

### Open Authoring

[Open Authoring](https://sveltiacms.app/docs/workflows/open) works with Preview Workflow as well. A contributor working on a fork still sends their entry for review when it’s ready, as they can’t publish it themselves. A maintainer then sees it as a draft that can be published right away.

Source: https://sveltiacms.app/docs/workflows/preview
