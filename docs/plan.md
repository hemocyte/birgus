# Birgus: plan

Birgus is a release tool written in Blood, with an MIT license. It checks pull request titles, keeps a release pull request up to date, and makes the tags and GitHub releases when that pull request is merged. One file, `birgus.toml`, configures it per repository.

## Decided

- It's a Hemocyte product. Anyone can use it, and it starts with what our own repositories need.
- The changelog comes from pull request titles. A pull request can add a short Markdown note.
- A repository can have several packages, each with its own version, tag and changelog.
- Prereleases are in version 1.
- With several packages, a repository chooses between a single release pull request and a separate one for each package.
- It replaces `check-title`, `release-please` and `find-draft` in `hemocyte/.github`.
- The format of `birgus.toml` below, with `pull_requests = "single"` as the default.
- A repository can add types for titles, and change or turn off the built-in ones, in one `[types]` table for all its packages. The order of the sections in the changelog is fixed.
- Birgus releases from `main`, and patches of older versions from [release branches](#release-branches). Their workflow always runs on `main`, a branch releases one package, and it waits until `main` has a higher version.
- The first repository to use it is Birgus itself, after a replay of the eight old Limulus and Pagurus releases.

Not in version 1: GitLab, publishing to npm or crates.io, and building your programs. Your own jobs still build, attest and publish.

## Configuration

A repository with one version needs no package names. This would be the whole file for Limulus:

```toml
draft = true

[[files]]
path = "packages/*/package.blood"
text = 'version: "{version}"'

[[files]]
path = "packages/limulus_cli/main.blood"
text = 'VERSION: str = "{version}"'

[[files]]
path = "README.md"
text = ["version={version}", "--tag v{version}", 'tag: "v{version}"']
stable = true   # only stable releases change this file
```

With several packages, the same keys go under a name:

```toml
draft = true
pull_requests = "separate"   # or "single"

[packages.core]
paths = ["packages/core/**"]

[[packages.core.files]]
path = "packages/core/package.blood"
text = 'version: "{version}"'

[packages.cli]
paths = ["packages/cli/**", "scripts/install"]
depends = ["core"]
prerelease = "beta"
latest = true   # the one that GitHub shows as "Latest"

[[packages.cli.files]]
path = "packages/cli/package.blood"
text = 'version: "{version}"'

[[packages.cli.files]]
path = "packages/cli/package.blood"
text = 'core = "{version}"'
version_of = "core"   # the version of core that cli needs
```

| Key | Meaning | Default |
| --- | --- | --- |
| `draft` | Leave the release as a draft, so that your jobs can add files before it's published | `false` |
| `pull_requests` | With several packages, `"single"` for one release pull request, or `"separate"` for one per package | `"single"` |
| `paths` | Files that belong to the package. `!` in front excludes | everything, with one version |
| `files` | Where the version is written, or the one of a dependency with `version_of` | none |
| `changelog` | The changelog file | `CHANGELOG.md`, or one in the folder of the first path |
| `tag` | How the tag looks | `v{version}`, or `{name}-v{version}` with several |
| `depends` | Packages in the same repository that this one contains | none |
| `prerelease` | The stage, such as `"beta"` | none |
| `types` | [Types for titles](#types-for-titles) that the repository adds, changes or turns off | none |
| `latest` | With several packages, the one that GitHub shows as "Latest" | none |
| `next` | Force the next version once, such as `"1.0.0"`. The release pull request removes the line | none |
| `since` | The commit to start from, for a repository without a tag | the first commit |

`text` is plain text, not a regular expression. Birgus replaces only the exact old version inside a match, and stops if a file has no match. The whole version has to match, so 0.1.3 isn't found in 0.1.30 or 0.1.3-beta.1. For a file with `stable = true`, the old version is the last stable one. The sentence about "Limulus 0.1.0" in the Limulus README stays as it is. The text may span lines, which also covers `Cargo.lock` and `uv.lock`. Every file that a `path` matches needs every `text` in the list. A `path` that matches no file is an error too.

In `paths` and `path`, `*` and `?` stay inside one name, and `**` stands for any number of folders. So a folder is `packages/cli/**`, not `packages/cli`. A pattern with `!` wins over the others, wherever it is in the list.

`draft`, `pull_requests` and `types` are for the whole repository, so they never go into a package. Each `text` has `{version}` in it once. `next` has no stage, because that comes from `prerelease`. `since` includes the commit it names. Two packages can't share a tag or a changelog.

A misspelled key is an error.

### The version of another package

With `version_of`, a file has the version of a dependency instead of the package's own. It has to be one from the package's own `depends`, because only then does the package get a release when the dependency does. Several dependencies need one entry each. Without `version_of`, none of this applies.

When `cli` gets the line "Update core to 1.3.0", the same release commit changes `core = "1.2.0"` to `core = "1.3.0"`:

- **The new version** is the newest released one of `core`. With one release pull request, it's the version that `core` gets in the same commit. With `stable = true`, only the stable releases of `cli` change the file. At the first release of `cli`, and if the file was behind when you added `version_of`, the version changes without a line in the changelog.
- **The old version** is the newest one in the matching text that `core` has released. So it doesn't matter if `cli` skipped some releases of `core`, or if somebody already changed the line by hand. Older versions in the file stay as they are, and a file without a released version is an error. If the last release of `cli` came before the first one of `core`, or there's none, Birgus replaces whichever version is there.
- **The first release:** `cli` waits until `core` has a release, because it would otherwise name a version that doesn't exist. With one release pull request, both can have their first release in it. A prerelease of `cli` doesn't wait if only files with `stable = true` have the version of `core`, because it doesn't change those.
- **Two versions in one file:** the text for `cli`'s own version can't also match the line about `core`, such as `core = { path = "../core", version = "1.2.0" }`. So make it longer than `version = "{version}"`, for example with the line `name = "cli"` above it. Birgus stops when it would have to write two versions in the same place.

Birgus only replaces a whole version. The text around it can make it a range, but Birgus doesn't know what a range means:

| In the file | `text` | What happens |
| --- | --- | --- |
| `core = "^1.2.0"` | `core = "^{version}"` | Works, and becomes `^1.3.0` |
| `core = ">=1.2.0"` | `core = ">={version}"` | Works, and becomes `>=1.3.0` |
| `core = ">=1.2.0, <2"` | `core = ">={version}, <2"` | Only the first version changes. For `core` 2.0.0, change the `<2` by hand in the file and in `birgus.toml` |
| `core = ">=1.2, <2"` or `core = "1.2"` | | Doesn't work, because 1.2 isn't a whole version |

### Types for titles

A title starts with a type. There are eleven built-in ones: `feat`, `fix`, `perf`, `refactor`, `docs`, `test`, `build`, `ci`, `chore`, `revert` and `style`. `[types]` adds others, and changes these or turns them off:

```toml
[types]
security = { release = "patch", section = "Security" }   # a new type
docs = { release = "patch", section = "Documentation" }  # `docs` makes a release
refactor = { section = "Internal" }                      # listed, but no release on its own
feat = { section = "New" }                               # another title for its section
wip = {}                                                 # allowed in titles, and nothing else
style = false                                            # not allowed in new titles
```

| Key | Meaning | Default for a new type |
| --- | --- | --- |
| `release` | How far it moves the version: `"minor"`, `"patch"` or `"none"` | `"none"` |
| `section` | The title of its section in the changelog. A type that makes a release needs one | not listed |

A built-in type keeps what you leave out, and the types that aren't in the table stay as they are. There's no `"major"`, because a title with `!` is a breaking change with every type. The name of a new type has lowercase letters, digits and `-`, and starts with a letter.

A type with a section and without a release waits for the next release and is listed there.

`false` turns off a built-in type. `birgus check` then refuses it in the title of a pull request, and in a title in a note. Titles that are on `main` already still count with the built-in meaning, so no change disappears from the changelog. Such a change can still be reverted.

`chore` and `revert` can't be changed or turned off. Birgus calls its own pull requests `chore: release 0.2.0`, so if `chore` made a release, each release would cause another one. `revert` has [rules of its own](#from-commits-to-versions).

Birgus reads every title that isn't in a stable release yet with the types of the commit that it runs on. So two runs on the same commit give the same changelog. When you add a type, earlier titles with it count too. When you remove one, the release pull request lists its titles under "Titles that Birgus can't read". A note that starts with such a title has no title any more, so that line becomes a part of its text. Entries of earlier releases don't change.

Birgus 0.1.0 doesn't know `[types]`, so update Birgus in your workflows first.

## Commands

| Command | What it does | Runs on |
| --- | --- | --- |
| `birgus check` | Checks the title, the configuration and the versions in the files. Without a `birgus.toml`, only the title | every pull request |
| `birgus preview` | Prints the next versions and changelogs, and changes nothing | your computer |
| `birgus release` | Makes missing tags and releases | every push to `main` or a release branch |
| `birgus pr` | Opens, updates or closes the release pull requests | the same, after `release` |

`birgus preview` reads the history of the commit that's checked out, and the files as they are in your folder. It stops if the copy of the repository doesn't have the whole history. It ends with status 1 for a problem in the repository, and 2 for a mistake in the command line.

`birgus pr` reads the files of the commit that's checked out, and does nothing if its branch has a newer one. Otherwise an older run could bring back a release pull request that you merged a moment ago.

## Checking pull requests

`birgus check` replaces `check-title` with the same rules: one of the eleven types, an optional scope, `!` for a breaking change, and one space after the colon. All 15 titles in the current test must give the same answer. That includes what counts as a letter or a space in Python, which `check-title` is written in.

With `[types]`, the types of the pull request count, so one pull request can add a type and use it. The message for a wrong title lists the ones that are allowed. If `birgus.toml` has a mistake, Birgus only reports that and not the title.

It also fails when:

- `birgus.toml` has a mistake, or a file no longer has its version text
- a text with `version_of` has no version that the dependency has released
- a pull request changes the top version in a changelog, unless it's the release pull request for that package
- a note names a package that doesn't exist, or two notes have a title for the same package
- a note has a title with a type that's turned off
- `paths` has a pattern that matches no file
- Birgus would refuse the next version, for example because `next` isn't higher than the last one
- it goes to a [release branch](#release-branches), and it's more than a patch, or `main` can still release the same version
- it adds `birgus.toml` or a package while the changelog's top version has no tag, because Birgus would release that version. The same goes for a change of `tag` or `changelog`

Just after a release pull request is merged, its version has no tag yet. That's no reason to fail another pull request.

It warns, without failing, when a change that belongs in a changelog touches no package, such as a `feat` or a `fix`, because that change would never be released. It also warns when a note of the pull request won't be under any entry. For a release branch, it warns when `main` has no commit with the same title, because the fix may be missing there.

It looks at the pull request as the one commit that it becomes: everything that's different since the branches split. The action gives it the rest in environment variables: `BIRGUS_TITLE` has the title, and `BIRGUS_HEAD_REPOSITORY` the repository that the branch is in. GitHub sets the others itself. On your own computer there's no title, so it checks everything else.

**Without a `birgus.toml`**, it checks the title with the same rules and nothing else, and says so. That's for a repository without releases. The other commands still need the file. Without a title either, there's nothing to check, and it ends with status 1.

A pull request can also remove or rename the file. Birgus looks for it on the base branch, at the commit where the branches split:

- If the repository has releases, the check fails. Otherwise nobody would notice that the versions aren't checked any more, until `birgus release` fails on `main`. A package has releases if there's a tag of it, or a version in its changelog. To stop using Birgus, take it out of the workflows in the same pull request.
- If it has none, or Birgus can't read the old file, the check passes with a warning. Such a repository may only have had the file for its titles.

It only counts a pull request as the release pull request if the branch is `birgus/release`, `birgus/release-cli` for a separate one, or `birgus/release@1.2` for a release branch, in the same repository. A fork can't pass by using that name.

## From commits to versions

Birgus reads `main` from the last release of each package. We squash, so each commit is one pull request and its title.

Under each changelog heading, Birgus writes a hidden comment with the last commit it read. The next release starts there, not at the tag. Otherwise a commit that lands just before you merge an outdated release pull request would be missing from every changelog. Older entries have no comment, so there it starts at the tag. The comment is on the line right after the heading and looks like `<!-- birgus: <commit> -->`.

The last release is the highest version with a tag on `main`. Birgus stops when a changelog's top version has no tag there, or when the tag for the next version exists somewhere else.

**The first version** is 0.1.0, or 0.1.0-beta.1 with a stage, unless `next` says otherwise. It needs a commit that makes a release, or `next`. `next` alone is also enough for a release later on. Without a tag there's no old version yet, so Birgus replaces whichever version is in the matching text.

**Which package.** The changed files decide, not the scope. A commit that touches two packages counts for both. Adding a note to `.changes/cli/` counts as touching `cli`.

**Which version.** The same rules as today, unless [`[types]`](#types-for-titles) changes them:

| Title | Below 1.0 | From 1.0 |
| --- | --- | --- |
| breaking (`!`) | minor | major |
| `feat`, or a type with `release = "minor"` | minor | minor |
| `fix`, `perf`, or a type with `release = "patch"` | patch | patch |
| anything else | no release on its own | no release on its own |

**Dependencies.** When `core` gets a new version, `cli` gets at least a patch, with the line "Update core to 1.3.0". Birgus rejects circular dependencies. It also rejects a stable package that depends on one in prerelease. The first release of a package doesn't list its dependencies. The second one doesn't either, for versions from before the first, unless a file of the package has the version of that dependency.

**Reverts.** The title has to be `revert: ` and the original title, such as `revert: feat: check folders`. GitHub's own `Revert "..."` fails the title check, as it does today. If the original isn't released yet, neither is in the changelog or counts for the version. If it is, the revert of a change that made a release counts as a patch and is listed in the section of `fix`. If the change was only listed, such as `refactor` in the example above, the revert is listed in the same section and makes no release. The line is `revert "check folders"`. release-please is different here: it lists each revert under "Reverts", keeps the line of the original too, and counts both.

The title in a revert may end with the number of the pull request, such as `revert: feat: check folders (#15)`. Without a number, the last pull request with that title is the one. A revert of a revert brings the original back.

## Prereleases

`prerelease = "beta"` turns them on for a package. Removing the line turns them off. There's no separate mode or state file, which is what makes this hard in Changesets.

Starting from 1.2.3:

| What's merged | Next version |
| --- | --- |
| `prerelease = "beta"` and a `fix` | 1.2.4-beta.1 |
| a `feat` | 1.3.0-beta.1 |
| another `fix` | 1.3.0-beta.2 |
| `prerelease = "rc"` | 1.3.0-rc.1 |
| the line is removed | 1.3.0 |

- The number before the dash comes from everything since the last stable release. It never goes below the number of the last prerelease, also not for the stable release. So after `next = "1.0.0"` and a first 1.0.0-beta.1, the next ones stay at 1.0.0.
- A prerelease lists what's new since the previous one. The stable release lists everything since the last stable one.
- Changing the stage, or removing it after a prerelease, is enough for a release without new commits. Adding one right after a stable release isn't.
- Birgus refuses a version that isn't higher than the last one, such as going from `rc` back to `beta` for the same number.
- GitHub marks them as prereleases, and never as "Latest". A stable release is the latest only if no higher stable version has a release, also as a draft.

While a package is in beta, a stable fix for it comes from a release branch.

## Release branches

A release branch is for patches of an older version, such as 1.2.4 after 1.3.0, or while 1.3.0 is in beta. Only its name says what it is: `release/1.2`, or `release/cli-1.2` with several packages. So `birgus.toml` has no key for it. Birgus looks at the branch that's checked out, and refuses any other name that starts with `release/`.

Make the branch at the tag of the last stable release of that version:

```sh
git push origin 'v1.2.3^{commit}:refs/heads/release/1.2'
```

**Which versions.** `release/1.2` only gets patches, so 1.2.4, 1.2.5 and so on. A breaking change, a feature or another type with `release = "minor"` is an error there. So that both never want the same version, Birgus waits until a higher version than 1.2.x has a tag. If `main` is still at 1.2.3 or 1.2.4-beta.1, release 1.3.0 or 1.3.0-beta.1 there first. `next = "1.3.0"` does that without a feature.

**The last release** is the highest version with a tag in the history of the branch, the same as on `main`. If that isn't one of 1.2.x, the branch started at the wrong commit, and Birgus stops.

**A fix for both.** Merge it to `main` first. Then cherry-pick it in a pull request to the release branch, with the same title. We squash, so these are two commits, and each changelog lists its own.

**The changelog** of 1.2.4 is on the release branch and in the release on GitHub. `main` doesn't get it, because its own changelog has the same fix in its next version. Don't add the entry there by hand. Birgus would take 1.2.4 for the last stable version of `main`.

**The release pull request** comes from `birgus/release@1.2`, or `birgus/release@cli-1.2`. The name of a package can't have an `@`. Each release branch has one, also with `pull_requests = "separate"`.

**Several packages.** `release/cli-1.2` only releases `cli`. Changes and notes for the packages that `cli` depends on count for `cli` there, because nothing else releases them from that branch. A patch of `core` itself needs its own branch.

**Prereleases.** The branch has its own `birgus.toml`. With `prerelease = "beta"` in it, the next version is 1.2.4-beta.1.

## Changelog and notes

```markdown
## [0.2.0](https://github.com/hemocyte/limulus/compare/v0.1.3...v0.2.0) (2027-01-04)
<!-- birgus: 1a2b3c4d5e6f708192a3b4c5d6e7f8091a2b3c4d -->

### Features

* **cli:** check scripts in a folder ([#15](https://github.com/hemocyte/limulus/issues/15)) ([1a2b3c4](https://github.com/hemocyte/limulus/commit/1a2b3c4d5e6f708192a3b4c5d6e7f8091a2b3c4d))

  Give a folder instead of a file, and Limulus checks every script in it.
```

The date is the day of the last commit that Birgus read, in UTC. So running it again gives the same entry.

The order is breaking changes, features, fixes, performance, the other sections of `[types]` in the order of the file, and then the new versions of dependencies. Types with the same section share it. If a type has the section "Dependencies", its changes come above the new versions. Within a section, the oldest comes first. A breaking change is only listed under breaking changes. The first release has no link to compare with. A release without changes says so, such as "No changes since 1.3.0-beta.2."

Old release-please entries stay as they are, and Birgus can read their headings.

A note is a file such as `.changes/folders.md`. Its text goes under the entry of the pull request that added it. Notes are files because our squash commits leave out the pull request's description.

With several packages, `.changes/cli/folders.md` is only for `cli`. If the first line of a note is a title, such as `fix(cli): accept long paths`, it replaces the pull request's title for that package. A title in the package's own folder wins over one in `.changes`. That covers a pull request that's a feature for one package and a fix for another.

A note is deleted once every package it's for has had a stable release with it. Prereleases leave notes alone, because the stable release needs them again. If you merge two release pull requests so quickly that neither deletes a shared note, the next one does. The note isn't listed twice.

Titles that Birgus can't read are listed in the release pull request, so nothing disappears silently. So are notes that aren't under any entry, such as one that came with a `docs` change. A title in the note gives it an entry. Without one, the next stable release deletes the note, and its text is in no changelog.

## The release

1. You merge a normal pull request. Birgus updates the release pull request, called for example `chore: release 0.2.0`.
2. You merge the release pull request when you want to release.
3. Birgus makes the tag and the release for every package whose top changelog version has no tag yet.
4. Your jobs build from the tag, attest, upload and publish the draft.

### One release pull request or several

`pull_requests` decides this for a repository with several packages:

| | `"single"` | `"separate"` |
| --- | --- | --- |
| Pull requests | One for everything that's ready | One for each package that's ready |
| Title | `chore: release cli 1.2.0, core 0.4.1` | `chore: release cli 1.2.0` |
| Holding a package back | Not possible | Leave its pull request open |
| CI | Runs once per update | Runs for each pull request |
| Best for | Packages that belong together | Packages that go their own way |

Separate pull requests can conflict when they change the same file, such as a shared `Cargo.lock`. That's a known problem in release-please. After each merge, Birgus builds the remaining ones again from the new `main`, which removes the conflict.

Dependencies need two more rules with `"separate"`. Say that `cli` depends on `core`:

- `cli` gets the line "Update core to 1.3.0" only after `core` 1.3.0 is released. If `core` has unreleased changes, the pull request for `cli` says so and suggests releasing `core` first. You can still merge it. A file with `version_of` changes together with that line.
- When both leave a prerelease, Birgus opens the stable pull request for `cli` only after the stable `core` is released.

You can change the setting at any time. Birgus closes the pull requests of the old kind and opens the new ones. Versions, tags and changelogs work the same way in both.

### When something goes wrong

There's no manifest and there are no labels. The tags and the changelog, with its hidden comment, are the whole state:

| What goes wrong | What happens |
| --- | --- |
| The job stops between two packages | Running it again makes only what's missing |
| There's a tag but no release | Running it again makes the release. A later push only warns, because you may have deleted the draft on purpose |
| Another commit lands before the tag is made | The tag still goes on the release commit |
| A commit lands just before you merge an outdated release pull request | The tag contains it, but the changelog doesn't. The run's summary says so, and the next release lists it and counts it |
| You close a release pull request | The next push to `main` opens a new one |
| Nothing is left to release, for example after a revert | Birgus closes the pull request |
| You merge two release pull requests right after each other | Each package gets its own tag, on its own release commit |
| Somebody edits the release branch | The next update overwrites it. Use a note instead |
| Two pushes at the same time | The Birgus jobs wait for each other |

"Running it again" means that you start the failed run again, or start the workflow by hand. For a release branch, only the first one makes a missing release, because another workflow starts that one "by hand" after every push. The next push to `main` also makes missing tags, with their releases. After you delete a draft on purpose, don't start any run again, because that also makes the draft again.

If GitHub refuses to make a tag, Birgus stops and says which tag to make on which commit. After you've made it, running it again makes the release.

A release has the name `cli 1.2.0`, or `v1.2.0` in a repository with one version. Its text is the entry in the changelog.

Birgus makes the release commit through GitHub's API, in one step. It only updates the branch if a file would be different, not counting the date and the hidden comment. So a `docs` commit doesn't start another 15 minutes of Limulus CI, unless it changes a file that the release changes too. The same goes for the title and the text of the pull request.

Branches whose name starts with `birgus/release` belong to Birgus. The text of each release pull request ends with the hidden comment `<!-- birgus: release pull request -->`. Birgus only closes a pull request that has it, comes from such a branch, and isn't from a fork. It deletes the branch too.

## In a workflow

One action in `hemocyte/birgus` covers everything. For pull requests:

```yaml
- uses: actions/checkout@<commit>
  with: { fetch-depth: 0, persist-credentials: false }
- uses: hemocyte/birgus@<commit> # v0.1.0
  with: { command: check }
```

A repository without a `birgus.toml` doesn't need `fetch-depth: 0`, because the title needs no history. It does need the checkout, so that Birgus can see that there's no file. Without the history, Birgus can't see whether the pull request removed the file, and says that too. A repository with a `birgus.toml` always needs `fetch-depth: 0`, and the check fails without it. So a pull request only gets past the check for a removed file if it also changes the workflow.

And on `main`, with the App's token as today:

```yaml
release:
  concurrency: { group: birgus, queue: max }
  environment: release
  outputs:
    tag: ${{ steps.birgus.outputs.tag }}
  steps:
    # The App's token comes first.
    - uses: actions/checkout@<commit>
      with: { ref: main, fetch-depth: 0, persist-credentials: false }
    - uses: hemocyte/birgus@<commit> # v0.1.0
      id: birgus
      with: { command: release, token: "${{ steps.app.outputs.token }}" }
```

`ref: main` gets the newest `main`, also when the job had to wait for another one. Without `queue: max`, GitHub cancels a waiting job when another one arrives. Today the whole workflow waits, so a release that's stuck on a Mac also stops the updates of the release pull request. Here only the Birgus job waits.

The App needs to write contents and pull requests, and nothing else. It doesn't need issues or workflows. If you log in without a key, the job also needs `id-token: write`, and `contents: read` for the checkout.

When a release pull request gets a new title and new files, CI starts twice. With a `concurrency` group that cancels older runs, only the last one runs to the end. Until then, GitHub shows the pull request as failed.

For release branches, the workflow gets an input with the name of the branch, and checks that out instead of `main`. It still runs on `main`, so nothing changes for the App or the environment `release`, and an old workflow never gets the App's token. In return, the workflow of `main` has to be able to build the old code. A small workflow on the release branch starts it after each push:

```yaml
on:
  push:
    branches: ["release/*"]
jobs:
  start:
    permissions: { actions: write }
    steps:
      - env: { GH_TOKEN: "${{ github.token }}", GH_REPO: "${{ github.repository }}", BRANCH: "${{ github.ref_name }}" }
        run: gh workflow run release.yml --ref main --field branch="$BRANCH"
```

In the action, `release` also runs `pr` afterwards. With `program`, the action runs a Birgus that you built yourself, instead of a release. Build it in another job, without the App's token. The outputs are:

- `tag`, for a repository with one version. The build jobs can use it as they do now.
- `releases`, a JSON list with the package, version, tag, `prerelease` and `latest`, for a job matrix.

Birgus writes the ID of the workflow run at the end of each release, as a hidden comment such as `<!-- birgus-run: 123 -->`. The ID stays the same when somebody runs all jobs again, so the outputs still have the right releases. With `draft`, they leave out what's published already, because nobody can add files to that. Today `find-draft` compares commits instead, which misses a release that a later run had to make.

GitHub can't mark a draft as "Latest", so the publish job passes that on: `gh release edit "$TAG" --draft=false --latest="$LATEST"`. Birgus works out that value when it makes the draft. If a higher version is published before this job runs, or before you start it again, the older one still takes "Latest". Then give it back with `gh release edit v1.3.0 --latest`.

## Security

- The job with the App's token runs only Birgus, never code from the repository.
- Birgus uses `gh` and `git` for everything on the network. Blood's own TLS isn't audited yet.
- The action downloads a finished program. It checks that the tag of the release is on the commit you pinned, and that our release workflow built the program on `main`.
- Titles reach Birgus through environment variables, never as part of a shell command.
- In changelogs, Birgus escapes HTML and `@names`, so a title can't notify strangers. Code between backticks stays as it is. If it isn't clear what GitHub will see as code, Birgus escapes that too.
- Birgus doesn't follow symbolic links. On the computer it runs on, it only writes the summary and the outputs of the workflow run, and the tags that it made. It never writes a file of the repository.

## What changes in the other repositories

Limulus, Pagurus, Vein and the template all use `check-title` and `release-please` from `hemocyte/.github` 0.1.0, pinned to its commit. A pinned commit keeps working, but an update to a version of `.github` without them would break CI and releases. So `.github` removes them only after all four have switched. The documentation site, `hemocyte.github.io`, has no releases, but it uses `check-title` too.

**Limulus, Pagurus, Vein and the template**
- Replace `release-please-config.json` and `.release-please-manifest.json` with `birgus.toml`, and remove the `x-release-please` markers.
- Use Birgus in `release.yml` and in the `title` job of `ci.yml`. In Limulus and Pagurus, `ci.yml` also looks for the branch name `release-please--`.
- Shorten the scripts that check the version: `scripts/lib/versions.py` in Limulus and Pagurus, `scripts/check-version.py` in Vein and `scripts/check-version` in the template. They also have to accept versions such as `0.2.0-beta.1`.
- Update `docs/releasing.md` and the line about release-please in `AGENTS.md`.

No repository needs `since`, because all but the template have a release. A project made from the template starts with one commit.

**`hemocyte.github.io`**
- Use Birgus in the `title` job of `ci.yml`. It has a `birgus.toml` with only a comment, because Birgus 0.1.0 needs one. With a later version it can remove that file, and `fetch-depth: 0` after that. Nothing there runs `birgus release`.

**`hemocyte/.github`**
- Give it its own `birgus.toml`, and use Birgus in its `release.yml` and in the `title` job of `ci.yml`. The tests for titles move to Birgus.
- Last, when nothing uses them: remove `actions/check-title` and `actions/release-please`, with `find-draft`, and take release-please off the allowed actions in `scripts/settings`.
- Keep `setup-blood`, `check-docs`, `update-site`, `restart-run` and `scripts/settings`.
- Update `docs/releasing.md`. The App no longer needs write access to issues.

## Steps

1. **Everything without GitHub.** Configuration, versions, prereleases, changelogs, file edits, `preview` and `check`. Done when the replay of all eight old releases gives the same versions and version lines, and the same entries: section, text, pull request and commit. Links may differ, because the repositories have moved. The replay adds a `birgus.toml`, which the old commits don't have. The old releases have one package and no prereleases, so those get their own test repositories.
2. **GitHub, in a test repository.** It has to be public, because GitHub limits attestations and tag rules in private ones. This covers the release pull request, tags, drafts and reruns. Done when every row in the table of failures has been tried, with two packages and one prerelease, and with both values of `pull_requests`.
3. **Birgus releases itself.** The repository starts from the template, which releases with release-please. Its release workflow stays off until Birgus can do it. The first version is built from source. After that, each version is released by the one before it. This takes three pull requests: `ci.yml` checks with Birgus, `release.yml` releases with it, and after 0.1.0 both use the released action, without `program`. Done when a run on `main` has used the released action.
4. **The other repositories switch**, one pull request each: `.github` for its own releases, then Limulus, Pagurus, Vein, the template and `hemocyte.github.io`. At the end, one more pull request removes the old actions from `.github`.

Step 2 answered these in `hemocyte/birgus-test`, because they can't be tested locally:

- **Can the App tag an older commit if a workflow file has changed since?** Yes, without the "Workflows" right. The App can also make the release and move the release branch, and the workflow's own token can publish. GitHub's documentation says that making a release can need that right. Birgus makes the tag first, and doesn't name a commit when it makes the release.
- **Does GitHub sign the release commit, and does it start CI?** Yes, both.
- **Can the action verify its program with a read-only token?** Yes. A job with only `contents: read` downloaded Limulus 0.1.3 with the script of the action, and checked its attestation. The workflows of Birgus itself use the action without `program`, so they try this on every pull request.

## Size and time

| Part | Lines |
| --- | --- |
| Configuration and packages | 500 |
| Git history, titles and notes | 600 |
| Versions, prereleases and dependencies | 550 |
| Changelog and file edits | 650 |
| GitHub and release steps | 1,000 |
| Commands and messages | 400 |
| Tests | 3,350 |
| Action, workflows and documentation | 900 |
| **Total** | **about 7,950** |

For comparison, release-please has about 20,700 lines without tests.

## What the maintainer does

- **Before step 2:** make a release App for a public test repository. The repository can be deleted afterwards.
- **In step 3:** make the release App for `hemocyte/birgus`, with its policy. Set `RELEASE_APP_CLIENT_ID` only after `release.yml` uses Birgus, because that switches the workflow on. Then merge the release pull request.
- **In every step:** merge the pull requests, and approve new settings.
