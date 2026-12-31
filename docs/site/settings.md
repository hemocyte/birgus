---
title: Settings
description: Every key of birgus.toml with its default, and how Birgus finds the version in a file.
---

`birgus.toml` is at the top of the repository. This one is for a program that has its version in three places:

```toml title="birgus.toml"
draft = true

[[files]]
path = "packages/*/package.json"
text = '"version": "{version}"'

[[files]]
path = "README.md"
text = ["version={version}", 'tag: "v{version}"']
stable = true   # only stable releases change this file
```

A change counts from the pull request that has it. A misspelled key is an error, and [`birgus check`](checks.md)
finds it.

## For the repository

| Key | Meaning | Default |
| --- | --- | --- |
| `draft` | Leave the release as a draft, so that your jobs can add files before it's published | `false` |
| `pull_requests` | With several packages, `"single"` for one release pull request, or `"separate"` for one per package | `"single"` |
| `types` | [Types for titles](types.md) that the repository adds, changes or turns off | none |

## For a package

With one version, these are at the top of the file, before the first `[[files]]`. With [several
packages](several-packages.md), they're under `[packages.NAME]`.

| Key | Meaning | Default |
| --- | --- | --- |
| `paths` | Files that belong to the package. `!` in front excludes | everything, with one version |
| `files` | Where the version is written, or the one of a dependency with `version_of` | none |
| `changelog` | The changelog file | `CHANGELOG.md`, or one in the folder of the first path |
| `tag` | How the tag looks | `v{version}`, or `{name}-v{version}` with several |
| `depends` | Packages in the same repository that this one contains | none |
| `prerelease` | The stage, such as `"beta"` | none |
| `latest` | With several packages, the one that GitHub shows as "Latest" | none |
| `next` | Force the next version once, such as `"1.0.0"`. The release pull request removes the line | none |
| `since` | The commit to start from, for a repository without a tag | the first commit |

Two packages can't share a tag or a changelog.

## For files with the version

These go under `[[files]]`, or `[[packages.NAME.files]]`. Repeat it for each group of files.

| Key | Meaning | Default |
| --- | --- | --- |
| `path` | The files, such as `"README.md"` or `"packages/*/package.json"` | none, because it's required |
| `text` | The text around the version, or a list of them. Each has `{version}` in it once | none, because it's required |
| `stable` | Only stable releases change the file, and not prereleases | `false` |
| `version_of` | The package whose [version is in the text](several-packages.md#the-version-of-another-package), if it isn't the package's own | none |

`text` is plain text, not a regular expression. Birgus replaces only the exact old version inside a match, and
stops if a file has no match. The whole version has to match, so 0.1.3 isn't found in 0.1.30 or 0.1.3-beta.1.
For a file with `stable = true`, the old version is the last stable one. The text may span lines, which also
covers `Cargo.lock` and `uv.lock`. Every file that a `path` matches needs every `text` in the list. A `path`
that matches no file is an error too.

In `paths` and `path`, `*` and `?` stay inside one name, and `**` stands for any number of folders. So a folder
is `packages/cli/**`, not `packages/cli`. A pattern with `!` wins over the others, wherever it is in the list.

`next` has no stage, because that comes from `prerelease`. `since` includes the commit it names.
