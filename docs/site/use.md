---
title: Use
description: How to set up Birgus in a repository, from the first birgus.toml to the first release.
---

Birgus reads the titles of pull requests, so it needs two things from your repository:

- Pull requests are squashed, with the title of the pull request as the commit message. In the settings of the
  repository, allow only squash merging, and choose "Pull request title" as its default message.
- The titles are [conventional commits](https://www.conventionalcommits.org), such as `fix: accept long paths`.
  Older commits don't have to be.

The branch that you release from has to be called `main`.

## Say where the version is

Make a `birgus.toml` at the top of the repository, with each file that has the version in it and the text around
it:

```toml title="birgus.toml"
[[files]]
path = "package.json"
text = '"version": "{version}"'
```

`birgus preview` then shows the next release, and changes nothing:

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

A `feat` raises the middle number of the version, and a `fix` the last one. [Versions](versions.md) has all the
rules, and [Settings](settings.md) everything that the file can have.

If your repository has releases but no `CHANGELOG.md`, the tag of the last one is enough. It has to look like
`v1.2.3`, or as [`tag`](settings.md) says. Without any tag, Birgus reads all commits since the first one. If
that's too much, `since` names the commit to start from.

## Check pull requests

This job checks the title and the versions:

```yaml title=".github/workflows/ci.yml"
name: CI
on:
  pull_request:
    types: [opened, synchronize, reopened, edited] # `edited` is for the title
permissions: {}
jobs:
  birgus:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@<commit>
        with:
          fetch-depth: 0
          persist-credentials: false
      - uses: hemocyte/birgus@<commit> # v0.2.0
        with:
          command: check
```

Replace each `<commit>` with the full commit of a release. This prints the one of Birgus:

```sh
gh api repos/hemocyte/birgus/commits/v0.2.0 --jq .sha
```

[Checks](checks.md) has everything that can make it fail. If you only want to check titles, leave out
`birgus.toml`.

## Make releases

GitHub doesn't start CI on a pull request that a workflow made with its own token. So Birgus needs the token of
a [GitHub
App](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/registering-a-github-app):

1. Make a GitHub App that can read and write "Contents" and "Pull requests". It needs no webhook and nothing
   else.
2. Install it on your repository.
3. Make a private key for it. Save that as the secret `RELEASE_APP_PRIVATE_KEY`, and the App's Client ID as the
   variable `RELEASE_APP_CLIENT_ID`.
4. If a rule protects your tags, let the App pass it.

Then add this workflow:

```yaml title=".github/workflows/release.yml"
name: Release
on:
  push:
    branches: [main]
  workflow_dispatch:
permissions: {}
jobs:
  birgus:
    runs-on: ubuntu-latest
    concurrency:
      group: birgus
      queue: max
    permissions:
      contents: read
    outputs:
      tag: ${{ steps.birgus.outputs.tag }}
      releases: ${{ steps.birgus.outputs.releases }}
    steps:
      - uses: actions/create-github-app-token@<commit>
        id: app
        with:
          client-id: ${{ vars.RELEASE_APP_CLIENT_ID }}
          private-key: ${{ secrets.RELEASE_APP_PRIVATE_KEY }}
          permission-contents: write
          permission-pull-requests: write
      - uses: actions/checkout@<commit>
        with:
          ref: main
          fetch-depth: 0
          persist-credentials: false
      - uses: hemocyte/birgus@<commit> # v0.2.0
        id: birgus
        with:
          command: release
          token: ${{ steps.app.outputs.token }}
```

- `ref: main` gets the newest `main`, also when the job had to wait for another one.
- Without `queue: max`, GitHub cancels a waiting job when another one arrives.

Our own projects log in without a private key. We haven't tried this workflow with one.

## What happens then

1. You merge a normal pull request. Birgus opens the release pull request or updates it, called for example
   `chore: release 0.2.0`.
2. You merge the release pull request when you want to release.
3. Birgus makes the tag and the release for every package whose top changelog version has no tag yet.

A change such as `docs: ...` makes no release on its own. It doesn't change the release pull request either,
unless both change the same file.

## Add files to a release

With `draft = true` in `birgus.toml`, the release stays a draft. Your own jobs can then build from the tag,
upload the files and publish it:

```yaml title=".github/workflows/release.yml"
  publish:
    needs: birgus
    if: needs.birgus.outputs.tag != ''
    runs-on: ubuntu-latest
    permissions:
      contents: write
    env:
      TAG: ${{ needs.birgus.outputs.tag }}
      LATEST: ${{ fromJSON(needs.birgus.outputs.releases)[0].latest }}
      GH_TOKEN: ${{ github.token }}
      GH_REPO: ${{ github.repository }}
    steps:
      - uses: actions/checkout@<commit>
        with:
          ref: refs/tags/${{ needs.birgus.outputs.tag }}
          persist-credentials: false
      - run: ./build
      - run: gh release upload "$TAG" --clobber dist/*
      - run: gh release edit "$TAG" --draft=false --latest="$LATEST"
```

GitHub can't mark a draft as "Latest", so Birgus works out whether it should be, and the last line passes that
on. [release.yml](https://github.com/hemocyte/birgus/blob/main/.github/workflows/release.yml) of Birgus itself
is a complete example, with programs for three platforms and attestations.
