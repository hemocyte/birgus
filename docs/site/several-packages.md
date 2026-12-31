---
title: Several packages
description: How to release several packages from one repository, each with its own version, tag and changelog.
---

A repository can have several packages. Each gets its own version, tag, changelog and release. Give each one a
name in `birgus.toml`, and the files that belong to it:

```toml title="birgus.toml"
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

The changed files decide which package a commit counts for, not the scope in its title. A commit that touches
two packages counts for both.

`preview`, the tags and the releases have the name of the package in them, such as `cli-v1.2.0`. The release on
GitHub is called `cli 1.2.0`.

## Packages that contain each other

`depends` says that a package contains another one of the repository. When `core` gets a new version, `cli` gets
at least a patch, with the line "Update core to 1.3.0". Birgus rejects circular dependencies. It also rejects a
stable package that depends on one in prerelease. The first release of a package doesn't list its dependencies.
The second one doesn't either, for versions from before the first, unless a file of the package has the version
of that dependency.

A [note](notes.md) can say something else in each changelog about the same pull request.

## One release pull request or several

`pull_requests` decides this for a repository with several packages:

| | `"single"` | `"separate"` |
| --- | --- | --- |
| Pull requests | One for everything that's ready | One for each package that's ready |
| Title | `chore: release cli 1.2.0, core 0.4.1` | `chore: release cli 1.2.0` |
| Holding a package back | Not possible | Leave its pull request open |
| CI | Runs once per update | Runs for each pull request |
| Best for | Packages that belong together | Packages that go their own way |

Separate pull requests can conflict when they change the same file, such as a shared `Cargo.lock`. After each
merge, Birgus builds the remaining ones again from the new `main`, which removes the conflict.

Dependencies need two more rules with `"separate"`. Say that `cli` depends on `core`:

- `cli` gets the line "Update core to 1.3.0" only after `core` 1.3.0 is released. If `core` has unreleased
  changes, the pull request for `cli` says so and suggests releasing `core` first. You can still merge it. A
  file with `version_of` changes together with that line.
- When both leave a prerelease, Birgus opens the stable pull request for `cli` only after the stable `core` is
  released.

You can change the setting at any time. Birgus closes the pull requests of the old kind and opens the new ones.
Versions, tags and changelogs work the same way in both.

## The version of another package

With `version_of`, a file has the version of a dependency instead of the package's own. It has to be one from
the package's own `depends`, because only then does the package get a release when the dependency does. Several
dependencies need one entry each. Without `version_of`, none of this applies.

When `cli` gets the line "Update core to 1.3.0", the same release commit changes `core = "1.2.0"` to
`core = "1.3.0"`:

- **The new version** is the newest released one of `core`. With one release pull request, it's the version that
  `core` gets in the same commit. With `stable = true`, only the stable releases of `cli` change the file. At
  the first release of `cli`, and if the file was behind when you added `version_of`, the version changes
  without a line in the changelog.
- **The old version** is the newest one in the matching text that `core` has released. So it doesn't matter if
  `cli` skipped some releases of `core`, or if somebody already changed the line by hand. Older versions in the
  file stay as they are, and a file without a released version is an error. If the last release of `cli` came
  before the first one of `core`, or there's none, Birgus replaces whichever version is there.
- **The first release:** `cli` waits until `core` has a release, because it would otherwise name a version that
  doesn't exist. With one release pull request, both can have their first release in it. A prerelease of `cli`
  doesn't wait if only files with `stable = true` have the version of `core`, because it doesn't change those.
- **Two versions in one file:** the text for `cli`'s own version can't also match the line about `core`, such as
  `core = { path = "../core", version = "1.2.0" }`. So make it longer than `version = "{version}"`, for example
  with the line `name = "cli"` above it. Birgus stops when it would have to write two versions in the same
  place.

Birgus only replaces a whole version. The text around it can make it a range, but Birgus doesn't know what a
range means:

| In the file | `text` | What happens |
| --- | --- | --- |
| `core = "^1.2.0"` | `core = "^{version}"` | Works, and becomes `^1.3.0` |
| `core = ">=1.2.0"` | `core = ">={version}"` | Works, and becomes `>=1.3.0` |
| `core = ">=1.2.0, <2"` | `core = ">={version}, <2"` | Only the first version changes. For `core` 2.0.0, change the `<2` by hand in the file and in `birgus.toml` |
| `core = ">=1.2, <2"` or `core = "1.2"` | | Doesn't work, because 1.2 isn't a whole version |
