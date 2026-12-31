---
title: Prereleases
description: How to release versions such as 1.3.0-beta.1, and how to go from beta to stable.
---

`prerelease = "beta"` in [`birgus.toml`](settings.md) turns on prereleases for a package. Removing the line
turns them off.

Starting from 1.2.3:

| What's merged | Next version |
| --- | --- |
| `prerelease = "beta"` and a `fix` | 1.2.4-beta.1 |
| a `feat` | 1.3.0-beta.1 |
| another `fix` | 1.3.0-beta.2 |
| `prerelease = "rc"` | 1.3.0-rc.1 |
| the line is removed | 1.3.0 |

- The number before the dash comes from everything since the last stable release. It never goes below the number
  of the last prerelease, also not for the stable release. So after `next = "1.0.0"` and a first 1.0.0-beta.1,
  the next ones stay at 1.0.0.
- A prerelease lists what's new since the previous one. The stable release lists everything since the last
  stable one.
- Changing the stage, or removing it after a prerelease, is enough for a release without new commits. Adding one
  right after a stable release isn't.
- Birgus refuses a version that isn't higher than the last one, such as going from `rc` back to `beta` for the
  same number.
- GitHub marks them as prereleases, and never as "Latest". A stable release is the latest only if no higher
  stable version has a release, also as a draft.

While a package is in beta, a stable fix for it comes from a [release branch](release-branches.md).
