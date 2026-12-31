---
title: Checks
description: Everything that birgus check looks at in a pull request, and what makes it fail.
---

`birgus check` looks at a pull request as the one commit that it becomes: everything that's different since the
branches split. [Use](use.md#check-pull-requests) has the job for it.

## The title

A title starts with one of the [types](types.md), then has an optional scope in brackets, an optional `!` for a
breaking change, a colon, and one space:

```text
fix: accept long paths
feat(cli)!: drop the old format
```

With `[types]`, the types of the pull request count, so one pull request can add a type and use it. The message
for a wrong title lists the ones that are allowed. If `birgus.toml` has a mistake, Birgus only reports that and
not the title.

## The rest

It fails when:

- `birgus.toml` has a mistake, or a file no longer has its version text
- a text with `version_of` has no version that the dependency has released
- a pull request changes the top version in a changelog, unless it's the release pull request for that package
- a note names a package that doesn't exist, or two notes have a title for the same package
- a note has a title with a type that's turned off
- `paths` has a pattern that matches no file
- Birgus would refuse the next version, for example because `next` isn't higher than the last one
- it goes to a [release branch](release-branches.md), and it's more than a patch, or `main` can still release
  the same version
- it adds `birgus.toml` or a package while the changelog's top version has no tag, because Birgus would release
  that version. The same goes for a change of `tag` or `changelog`

Just after a release pull request is merged, its version has no tag yet. That's no reason to fail another pull
request.

It warns, without failing, when a change that belongs in a changelog touches no package, such as a `feat` or a
`fix`, because that change would never be released. It also warns when a note of the pull request won't be under
any entry. For a release branch, it warns when `main` has no commit with the same title, because the fix may be
missing there.

## Without a birgus.toml

Without the file, Birgus checks the title and nothing else, and says so. That's for a repository without
releases. The other commands still need the file.

Such a repository doesn't need `fetch-depth: 0`, because the title needs no history. It does need the checkout,
so that Birgus can see that there's no file. A repository with a `birgus.toml` always needs `fetch-depth: 0`,
and the check fails without it.

A pull request can also remove or rename the file. Birgus looks for it on the base branch, at the commit where
the branches split:

- If the repository has releases, the check fails. Otherwise nobody would notice that the versions aren't
  checked any more, until `birgus release` fails on `main`. A package has releases if there's a tag of it, or a
  version in its changelog. To stop using Birgus, take it out of the workflows in the same pull request.
- If it has none, or Birgus can't read the old file, the check passes with a warning. Such a repository may only
  have had the file for its titles.

## The release pull request

Birgus only counts a pull request as the release pull request if the branch is `birgus/release`,
`birgus/release-cli` for a separate one, or `birgus/release@1.2` for a release branch, in the same repository. A
fork can't pass by using that name.
