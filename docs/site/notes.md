---
title: Notes
description: How to add text to the changelog that doesn't fit in the title of a pull request.
---

A title is one line. When a change needs more, add a note in the same pull request:

```md title=".changes/folders.md"
Give a folder instead of a file, and Limulus checks every script in it.
```

The text goes under the entry of the pull request that added it. The name of the file doesn't matter.

## With several packages

With several packages, `.changes/cli/folders.md` is only for `cli`. If the first line of a note is a title, such
as `fix(cli): accept long paths`, it replaces the pull request's title for that package. A title in the
package's own folder wins over one in `.changes`. That covers a pull request that's a feature for one package
and a fix for another.

## When a note goes away

A note is deleted once every package it's for has had a stable release with it. Prereleases leave notes alone,
because the stable release needs them again. If you merge two release pull requests so quickly that neither
deletes a shared note, the next one does. The note isn't listed twice.

[Changelog](changelog.md) shows what such an entry looks like. Notes that aren't under any entry, such as one
that came with a `docs` change, are listed in the release pull request. A title in the note gives it an entry.
Without one, the next stable release deletes the note, and its text is in no changelog.
