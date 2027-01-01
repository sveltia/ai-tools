# Publishing Workflows: Branches, Asset Changes and Change Sets

How the editorial and preview workflows store unpublished changes: branches and pull requests, asset changes, and change sets that group changes to several entries and files. For the workflows themselves, reviews and publishing, see `workflows-editorial.md`.

Generated from the Sveltia CMS documentation. Do not edit by hand.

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
- The [Review dialog](https://sveltiacms.app/docs/workflows/editorial/reviews#reviewing-an-entry) shows the changes in each of these entries. The entries are also listed when the pull request’s entry is [marked as Ready](https://sveltiacms.app/docs/workflows/editorial/publishing#confirming-an-approval), published or scheduled.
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
- **Later** leaves it as a draft. It can be sent whenever the user likes, [from the entry editor](#changing-the-status) or by dragging its card between columns on the Editorial Workflow page.

When the In Review stage is left out with the [`stages`](https://sveltiacms.app/docs/workflows/editorial#review-stages) option, the prompt offers **Mark as Ready** instead, which moves the entry to Ready. With [direct publishing](https://sveltiacms.app/docs/workflows/editorial/direct-publishing), Save and Publish doesn’t ask anything, as there’s nothing left to do.

The prompt only appears while an entry is still a draft. Saving one that’s already In Review or Ready leaves its status alone. The prompt is also withheld while the entry still has required fields to fill in, because there’s nothing worth handing over yet.

### Statuses

An unpublished entry moves through three stages, shown as columns on the Editorial Workflow page and on the status menu button in the entry editor:

| Status    | Label                         | Meaning                         |
| --------- | ----------------------------- | ------------------------------- |
| Draft     | `sveltia-cms/draft`           | Work in progress                |
| In Review | `sveltia-cms/pending_review`  | Ready for someone to look at    |
| Ready     | `sveltia-cms/pending_publish` | Approved and ready to be merged |

The [`stages`](https://sveltiacms.app/docs/workflows/editorial#review-stages) option can leave out In Review or Ready.

#### Changing the Status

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

#### How Statuses Are Stored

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

To comment on a file, request changes or approve the files, select **Review** on the card. See [Reviews and Comments](https://sveltiacms.app/docs/workflows/editorial/reviews).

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
- with Editorial Workflow, move the set to another [review stage](https://sveltiacms.app/docs/workflows/editorial#review-stages) using the status menu, which covers the stages of the site and of every collection the set changes
- with Editorial Workflow, [comment on an entry or file](https://sveltiacms.app/docs/workflows/editorial/reviews#asset-changes-and-change-sets), ask for a review, request changes or approve the set
- **Publish** the set, which merges the pull request
- **Discard** the set, which closes the pull request and deletes the branch

A set can be published once it reaches the last stage, or at any stage with [direct publishing](https://sveltiacms.app/docs/workflows/editorial/direct-publishing), which the site and every reviewed collection in the set have to allow. You need permission to merge the pull request, and no collection in the set can have [`publish: false`](https://sveltiacms.app/docs/workflows/editorial/publishing#restricting-publishing-and-deletion). Once the set is published or discarded, the CMS goes back to your usual branch.

If the site or any collection the set changes has [`external_review`](https://sveltiacms.app/docs/workflows/editorial/publishing#reviewing-on-the-git-service) on, the set has to be merged on the Git service.

The [`prePublish` and `postPublish`](https://sveltiacms.app/docs/api/events) hooks run for each entry the set adds or changes. A `prePublish` handler can [change those entries](https://sveltiacms.app/docs/api/events#changing-an-entry-before-publishing). Deleting entries through a set doesn’t run the `preUnpublish` and `postUnpublish` hooks.

### Change Sets from Contributors

With [Open Authoring](https://sveltiacms.app/docs/workflows/open), a contributor’s change set works like their entries do:

- The set’s branch is in their fork, so only they can open the set in the CMS.
- Saving doesn’t open a pull request. The contributor opens one with **Send for Review** in the status menu on the review screen. **Return to Draft** marks the pull request as a draft.
- There’s no **Publish** button. A maintainer reviews and merges the pull request on the Git service, as contributors’ sets [aren’t listed](https://sveltiacms.app/docs/workflows/open/reviewing#reviewing-in-sveltia-cms) on the maintainers’ Editorial Workflow page.
- **Discard** closes the pull request, if there is one, and deletes the branch from their fork.

While a set is open, contributors can also do what they otherwise can’t: change files in the Asset Library, delete published entries and reorder entries. These changes go to the set’s branch and are reviewed with the rest of it.

The review screen may not offer a deploy preview for a contributor’s set.

### Checks Before Publishing

The CMS only publishes what it has shown you:

- If someone else has added to the set since you opened it, you’re asked to reload and review the latest version first.
- A set is refused if it changes anything besides entries and asset files, e.g. your site’s code or the CMS configuration. So is a set with too many files for the Git service to list in full, such as 300 or more on GitHub. Review and merge these on the Git service instead.
- A set is also refused if it adds or changes an entry file the CMS [can’t show in full](https://sveltiacms.app/docs/workflows/editorial/publishing#entry-files-not-shown-in-full), such as one with a syntax error. You may be able to fix the file and publish the set from the CMS.
- The review screen lists changed values that the editor doesn’t show or may not fully show, such as a property that isn’t in your configuration. They’re the same [kinds of values](https://sveltiacms.app/docs/workflows/editorial/publishing#confirming-an-approval) as for a single entry, along with all the changed values of an entry that its collection’s [filter](https://sveltiacms.app/docs/collections/entries/listings#filtering-entries) leaves out. The values of an entry removed from a [file that holds a whole collection](https://sveltiacms.app/docs/collections/entries/single-file) are listed as well. The list is shown again before you mark the set as Ready or publish it. If the values can’t be checked, you’re told so.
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
