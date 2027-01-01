---
title: Security
description: What Birgus can do with your repository, and how it protects the App's token.
---

- The job with the App's token should run only Birgus, as in [these examples](use.md#make-releases), and never
  code from the repository. Your own jobs build and publish.
- Birgus uses `gh` and `git` for everything on the network. Blood's own TLS isn't audited yet.
- The action downloads a finished program. It checks that the tag of the release is on the commit you named, and
  that our release workflow built the program on `main`.
- Titles reach Birgus through environment variables, never as part of a shell command.
- In changelogs, Birgus escapes HTML and `@names`, so a title can't notify strangers. Code between backticks
  stays as it is. If it isn't clear what GitHub will see as code, Birgus escapes that too.
- Birgus doesn't follow symbolic links. On the computer it runs on, it only writes the summary and the outputs
  of the workflow run, and the tags that it made. It never writes a file of the repository.
- `birgus update` replaces the program itself. It uses `curl`, and checks the SHA-256 of the download. Only you start
  it, because nothing in the action or in the other commands looks for an update.
