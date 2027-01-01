---
title: Commands
description: The commands of the birgus program, its exit status and the variables that it reads.
---

On your own computer, use `preview` and `check`. The [action](action.md) runs the other two in a workflow.

| Command | What it does | Runs on |
| --- | --- | --- |
| `birgus check` | Checks the title, the configuration and the versions in the files. Without a `birgus.toml`, only the title | every pull request |
| `birgus preview` | Prints the next versions, the changelogs and every line that would change. It changes nothing | your computer |
| `birgus release` | Makes missing tags and releases | every push to `main` or a release branch |
| `birgus pr` | Opens, updates or closes the release pull requests | the same, after `release` |
| `birgus update` | Replaces the program with the [newest version](install.mdx#update-it). With `--check`, it only says whether there is one | your computer |
| `birgus --version` | Prints the version of Birgus | your computer |
| `birgus --help` | Prints the commands | your computer |

`birgus preview` reads the history of the commit that's checked out, and the files as they are in your folder.
It stops if the copy of the repository doesn't have the whole history.

`birgus pr` reads the files of the commit that's checked out, and does nothing if its branch has a newer one.
Otherwise an older run could bring back a release pull request that you merged a moment ago.

## Exit status

| Status | When |
| --- | --- |
| 0 | All is well. There can be warnings |
| 1 | Something is wrong in the repository, or GitHub refused something |
| 2 | A mistake in the command line |

`birgus update` ends with 0 if you have the newest version now, and with 2 if the update didn't work. `birgus
update --check` ends with 0 if you have the newest version, 1 if there's a newer one, and 2 if it couldn't find out.

## What it needs

All commands need Git, except for `update`, which needs `curl`. `release` and `pr` also need the [GitHub CLI](https://cli.github.com), and a token in
`GH_TOKEN`.

`birgus check` takes the title of the pull request from `BIRGUS_TITLE`. Without it, it checks everything else,
or fails if there's no `birgus.toml` either. This tries a title before you open the pull request:

```console
$ BIRGUS_TITLE="Add a city" birgus check
error: the title `Add a city` isn't a conventional commit. It has to start with one of these, then a colon and one space: feat, fix, perf, refactor, docs, test, build, ci, chore, revert, style. For example `fix: accept long paths`, or `feat(cli)!: drop the old format` for a breaking change
```

In a workflow, Birgus also reads the [variables that GitHub
sets](https://docs.github.com/en/actions/reference/workflows-and-actions/variables), and
`BIRGUS_HEAD_REPOSITORY` with the repository that the branch of the pull request is in. The action sets both
`BIRGUS_` variables.
