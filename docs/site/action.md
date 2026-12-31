---
title: The action
description: The inputs and outputs of the GitHub action, the permissions it needs, and how to update it.
---

The action `hemocyte/birgus` runs Birgus in a workflow. [Use](use.md) has complete examples.

## Inputs

| Input | What it is |
| --- | --- |
| `command` | `check` for a pull request, or `release` for a push to `main` or a release branch. `release` also updates the release pull requests |
| `token` | The token of a GitHub App that can write contents and pull requests. Only `release` needs it |
| `program` | The path of a Birgus that you built yourself. Without it, the action downloads the release that it belongs to |

If you give it a `program`, build that in another job, without the App's token.

## Outputs

Only `release` has them:

| Output | What it is |
| --- | --- |
| `tag` | The tag of the release that this run made, for a repository with one version. Empty if there's none |
| `releases` | The releases that this run made, as a JSON list with `package`, `version`, `tag`, `prerelease` and `latest`, for a job matrix |

When somebody runs all jobs again, the outputs still have the releases of that run. With `draft = true`, they
leave out what's published already, because nobody can add files to that.

## What it needs

- The checkout comes before it, with `fetch-depth: 0`.
- The job needs `contents: read`. The App's token needs to write contents and pull requests, and nothing else.
- It runs on Linux, on x86-64 and arm64, and on Macs with Apple silicon.

When a release pull request gets a new title and new files, CI starts twice. With a `concurrency` group that
cancels older runs, only the last one runs to the end. Until then, GitHub shows the pull request as failed.

## Update it

Name the action by the full commit of a release, with the version in a comment.
[Dependabot](https://docs.github.com/en/code-security/dependabot/working-with-dependabot/keeping-your-actions-up-to-date-with-dependabot)
then opens a pull request for each new version:

```yaml title=".github/dependabot.yml"
version: 2
updates:
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
```
