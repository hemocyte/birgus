---
title: Versions
description: How Birgus gets the next version from the titles of the merged pull requests.
---

Birgus reads `main` from the last release of each package. Each commit is one pull request, because they're
squashed.

The last release is the highest version with a tag on `main`. Birgus stops when a changelog's top version has no
tag there, or when the tag for the next version exists somewhere else.

**The first version** is 0.1.0, or 0.1.0-beta.1 with a stage, unless `next` says otherwise. It needs a commit
that makes a release, or `next`. `next` alone is also enough for a release later on. Without a tag there's no
old version yet, so Birgus replaces whichever version is in the matching text.

**Which package.** The changed files decide, not the scope. A commit that touches two packages counts for both.
Adding a note to `.changes/cli/` counts as touching `cli`.

**Which version.** [`[types]`](types.md) can change these:

| Title | Below 1.0 | From 1.0 |
| --- | --- | --- |
| breaking (`!`) | minor | major |
| `feat`, or a type with `release = "minor"` | minor | minor |
| `fix`, `perf`, or a type with `release = "patch"` | patch | patch |
| anything else | no release on its own | no release on its own |

**Reverts.** The title has to be `revert: ` and the original title, such as `revert: feat: check folders`.
GitHub's own `Revert "..."` fails the [check](checks.md). If the original isn't released yet, neither is in the
changelog or counts for the version. If it is, the revert of a change that made a release counts as a patch and
is listed in the section of `fix`. If the change was only listed, such as `refactor` in
[this example](types.md#an-example), the revert is listed in the same section and makes no release. The line is
`revert "check folders"`.

The title in a revert may end with the number of the pull request, such as `revert: feat: check folders (#15)`.
Without a number, the last pull request with that title is the one. A revert of a revert brings the original
back.

**Dependencies.** A package also gets a new version when [one that it
contains](several-packages.md#packages-that-contain-each-other) does.
