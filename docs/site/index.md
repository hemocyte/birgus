---
title: Birgus
description: Birgus turns the titles of pull requests into versions, changelogs and GitHub releases.
---

Birgus is a release tool for repositories on GitHub. It reads the titles of the pull requests that you merged,
and keeps a release pull request open with the next version and the changelog. When you merge that one, it makes
the tag and the release.

`birgus preview` shows on your own computer what the next release would be:

```console
$ birgus preview
chore: release 0.2.0

The tag is v0.2.0. CHANGELOG.md gets this entry:

## [0.2.0](https://github.com/you/mytool/compare/v0.1.0...v0.2.0) (2027-01-04)
<!-- birgus: bef76fb524829525ae14150fa120e5f497639e3c -->

### Features

* choose a city ([#4](https://github.com/you/mytool/issues/4)) ([17060b5](https://github.com/you/mytool/commit/17060b5f192f6e62521eb617699ac0e3607d6398))

### Bug Fixes

* show temperatures below zero ([#5](https://github.com/you/mytool/issues/5)) ([bef76fb](https://github.com/you/mytool/commit/bef76fb524829525ae14150fa120e5f497639e3c))

CHANGELOG.md changes.

package.json:3
-   "version": "0.1.0"
+   "version": "0.2.0"
```

[Install it](install.mdx) to try this in your repository, and then [set up the workflows](use.md).

> [!NOTE]
> Birgus is new. The projects of [Hemocyte](https://github.com/hemocyte) release with it, and as far as we know,
> nobody else does yet. It only works with GitHub, and with repositories that squash each pull request into one
> commit. It doesn't publish to npm, crates.io or other registries.

## What it does

- It [checks the title](checks.md) of each pull request, and that the version is right in every file that has
  it.
- It handles [several packages](several-packages.md) in one repository, each with its own version and changelog,
  and knows which one contains which.
- It makes [prereleases](prereleases.md) such as 1.3.0-beta.1, and [patches of older
  versions](release-branches.md).
- It keeps no state of its own. The tags and the changelog are all it needs, so you can [run it
  again](problems.md) after something went wrong.
- One file, [`birgus.toml`](settings.md), configures it.

## About the project

Please [report problems](https://github.com/hemocyte/birgus/issues). The
[changelog](https://github.com/hemocyte/birgus/blob/main/CHANGELOG.md) has what's new in each version, and
[decisions.md](https://github.com/hemocyte/birgus/blob/main/docs/decisions.md) the reasons behind how it works.

Birgus is under the [MIT license](https://github.com/hemocyte/birgus/blob/main/LICENSE). It's written in
[Blood](https://blood-lang.org), and named after the coconut crab, a hermit crab that starts in a borrowed shell
and later leaves it.
