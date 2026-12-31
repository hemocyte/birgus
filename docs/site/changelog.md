---
title: Changelog
description: What Birgus writes in the changelog and in the text of a release.
---

Each release gets an entry at the top of `CHANGELOG.md`, which is also the text of the release on GitHub:

```markdown
## [0.2.0](https://github.com/hemocyte/limulus/compare/v0.1.3...v0.2.0) (2027-01-04)
<!-- birgus: 1a2b3c4d5e6f708192a3b4c5d6e7f8091a2b3c4d -->

### Features

* **cli:** check scripts in a folder ([#15](https://github.com/hemocyte/limulus/issues/15)) ([1a2b3c4](https://github.com/hemocyte/limulus/commit/1a2b3c4d5e6f708192a3b4c5d6e7f8091a2b3c4d))

  Give a folder instead of a file, and Limulus checks every script in it.
```

The date is the day of the last commit that Birgus read, in UTC. So running it again gives the same entry.

The order is breaking changes, features, fixes, performance, the other sections of `[types]` in the order of the
file, and then the new versions of dependencies. Types with the same section share it. If a type has the section
"Dependencies", its changes come above the new versions. Within a section, the oldest comes first. A breaking
change is only listed under breaking changes. The first release has no link to compare with. A release without
changes says so, such as "No changes since 1.3.0-beta.2."

Old release-please entries stay as they are, and Birgus can read their headings.

Titles that Birgus can't read are listed in the release pull request, so that nothing disappears silently.

## The comment under the heading

Under each changelog heading, there's a hidden comment with the last commit it read. The next release starts
there, not at the tag. Otherwise a commit that lands just before you merge an outdated release pull request
would be missing from every changelog. Older entries have no comment, so there it starts at the tag. The comment
is on the line right after the heading and looks like `<!-- birgus: <commit> -->`.

Don't edit the entry in the release pull request, because the next update overwrites it. Use a [note](notes.md)
instead, or change the title of a pull request before you merge it.
