---
title: When something goes wrong
description: What to do when a release stops halfway, and what Birgus does by itself.
---

Birgus keeps no state of its own. The tags and the changelog have everything, so running it again makes only
what's missing.

| What goes wrong | What happens |
| --- | --- |
| The job stops between two packages | Running it again makes only what's missing |
| There's a tag but no release | Running it again makes the release. A later push only warns, because you may have deleted the draft on purpose |
| Another commit lands before the tag is made | The tag still goes on the release commit |
| A commit lands just before you merge an outdated release pull request | The tag contains it, but the changelog doesn't. The run's summary says so, and the next release lists it and counts it |
| You close a release pull request | The next push to `main` opens a new one |
| Nothing is left to release, for example after a revert | Birgus closes the pull request |
| You merge two release pull requests right after each other | Each package gets its own tag, on its own release commit |
| Somebody edits the release branch | The next update overwrites it. Use a [note](notes.md) instead |
| Two pushes at the same time | The Birgus jobs wait for each other |

"Running it again" means that you start the failed run again, or start the workflow by hand. For a release
branch, only the first one makes a missing release, because another workflow starts that one "by hand" after
every push. The next push to `main` also makes missing tags, with their releases. After you delete a draft on
purpose, don't start any run again, because that also makes the draft again.

If GitHub refuses to make a tag, Birgus stops and says which tag to make on which commit. After you've made it,
running it again makes the release.

## An older release became "Latest"

If a higher version is published before the job that publishes this one runs, or before you start it again, the
older one still takes "Latest". Then give it back with `gh release edit v1.3.0 --latest`.

## Branches of Birgus

Branches whose name starts with `birgus/release` belong to Birgus. It only closes a pull request that comes from
such a branch, isn't from a fork, and has its hidden comment in the text. It deletes the branch too.
