---
title: Release branches
description: How to release a patch of an older version, such as 1.2.4 after 1.3.0.
---

A release branch is for patches of an older version, such as 1.2.4 after 1.3.0, or while 1.3.0 is in beta. Only
its name says what it is: `release/1.2`, or `release/cli-1.2` with several packages. `birgus.toml` has no key
for it. Birgus looks at the branch that's checked out, and refuses any other name that starts with `release/`.

Make the branch at the tag of the last stable release of that version:

```sh
git push origin 'v1.2.3^{commit}:refs/heads/release/1.2'
```

**Which versions.** `release/1.2` only gets patches, so 1.2.4, 1.2.5 and so on. A breaking change, a feature or
another type with `release = "minor"` is an error there. So that both never want the same version, Birgus waits
until a higher version than 1.2.x has a tag. If `main` is still at 1.2.3 or 1.2.4-beta.1, release 1.3.0 or
1.3.0-beta.1 there first. `next = "1.3.0"` does that without a feature.

**The last release** is the highest version with a tag in the history of the branch, the same as on `main`. If
that isn't one of 1.2.x, the branch started at the wrong commit, and Birgus stops.

**A fix for both.** Merge it to `main` first. Then cherry-pick it in a pull request to the release branch, with
the same title. We squash, so these are two commits, and each changelog lists its own.

**The changelog** of 1.2.4 is on the release branch and in the release on GitHub. `main` doesn't get it, because
its own changelog has the same fix in its next version. Don't add the entry there by hand. Birgus would take
1.2.4 for the last stable version of `main`.

**The release pull request** comes from `birgus/release@1.2`, or `birgus/release@cli-1.2`. The name of a package
can't have an `@`. Each release branch has one, also with `pull_requests = "separate"`.

**Several packages.** `release/cli-1.2` only releases `cli`. Changes and notes for the packages that `cli`
depends on count for `cli` there, because nothing else releases them from that branch. A patch of `core` itself
needs its own branch.

**Prereleases.** The branch has its own `birgus.toml`. With `prerelease = "beta"` in it, the next version is
1.2.4-beta.1.

## The workflows

Add an input with the name of the branch to `release.yml`, and check out that branch instead of `main`:

```yaml title=".github/workflows/release.yml"
on:
  push:
    branches: [main]
  workflow_dispatch:
    inputs:
      branch:
        description: The branch to release from, such as release/1.2
        default: main
```

```yaml
      - uses: actions/checkout@<commit>
        with:
          ref: ${{ inputs.branch || 'main' }}
          fetch-depth: 0
          persist-credentials: false
```

The workflow still runs on `main`, so an old workflow never gets the App's token. In return, the workflow of
`main` has to be able to build the old code. A small workflow on the release branch starts it after each push:

```yaml title=".github/workflows/release-branch.yml"
name: Release branch
on:
  push:
    branches: ["release/*"]
jobs:
  start:
    permissions: { actions: write }
    runs-on: ubuntu-latest
    steps:
      - env: { GH_TOKEN: "${{ github.token }}", GH_REPO: "${{ github.repository }}", BRANCH: "${{ github.ref_name }}" }
        run: gh workflow run release.yml --ref main --field branch="$BRANCH"
```

Have it on `main` before you need it, because the branch starts with the files of the old tag. If the tag is
from before that, first bring this workflow to the branch in a pull request.
