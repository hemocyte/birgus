---
title: Types for titles
description: How to add types for pull request titles, and change or turn off the built-in ones.
---

A title starts with a type. There are eleven built-in ones:

| Type | Release | Section in the changelog |
| --- | --- | --- |
| `feat` | minor | Features |
| `fix` | patch | Bug Fixes |
| `perf` | patch | Performance Improvements |
| `refactor`, `docs`, `test`, `build`, `ci`, `chore`, `style` | none | not listed |
| `revert` | [depends on what it reverts](versions.md) | the one of what it reverts |

`[types]` in `birgus.toml` adds others, and changes these or turns them off. With several packages, the table
counts for all of them.

## An example

```toml title="birgus.toml"
[types]
security = { release = "patch", section = "Security" }   # a new type
docs = { release = "patch", section = "Documentation" }  # `docs` makes a release
refactor = { section = "Internal" }                      # listed, but no release on its own
feat = { section = "New" }                               # another title for its section
wip = {}                                                 # allowed in titles, and nothing else
style = false                                            # not allowed in new titles
```

| Key | Meaning | Default for a new type |
| --- | --- | --- |
| `release` | How far it moves the version: `"minor"`, `"patch"` or `"none"` | `"none"` |
| `section` | The title of its section in the changelog. A type that makes a release needs one | not listed |

A built-in type keeps what you leave out, and the types that aren't in the table stay as they are. There's no
`"major"`, because a title with `!` is a breaking change with every type. The name of a new type has lowercase
letters, digits and `-`, and starts with a letter.

A type with a section and without a release waits for the next release and is listed there.

`false` turns off a built-in type. `birgus check` then refuses it in the title of a pull request, and in a title
in a note. Titles that are on `main` already still count with the built-in meaning, so no change disappears from
the changelog. Such a change can still be reverted.

`chore` and `revert` can't be changed or turned off. Birgus calls its own pull requests `chore: release 0.2.0`,
so if `chore` made a release, each release would cause another one. `revert` has [rules of its
own](versions.md).

## When you change the types

Birgus reads every title that isn't in a stable release yet with the types of the commit that it runs on. So two
runs on the same commit give the same changelog. When you add a type, earlier titles with it count too. When you
remove one, the release pull request lists its titles under "Titles that Birgus can't read". A note that starts
with such a title has no title any more, so that line becomes a part of its text. Entries of earlier releases
don't change.

Birgus 0.1.0 doesn't know `[types]`, so update Birgus in your workflows first.
