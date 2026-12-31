# Releases

1. Merge pull requests. Each becomes one commit on `main`, with the title of the pull request as its message.
2. Birgus keeps a pull request open with the next version, the changelog, and the version in every file that has
   one. `feat`, `fix` and `perf` commits and breaking changes lead to a release, and others wait for the next one.
3. Merge that pull request when you want to release.
4. The workflow [release.yml](../.github/workflows/release.yml) makes the tag and a draft release. It builds and
   tests the program on each platform, adds the archives, `SHA256SUMS` and attestations, and publishes. Then it
   updates [the documentation](https://hemocyte.github.io/birgus/). If only that job fails, the release is fine.

Nothing can change in a release after it's published, and nobody can move or delete its tag.

The workflow needs a GitHub App, which [hemocyte/.github](https://github.com/hemocyte/.github/blob/main/docs/releasing.md)
explains. Without one it does nothing. The App for Birgus can write contents and pull requests, and
doesn't need issues.

`build/birgus preview` shows the next release on your own computer, after `scripts/build`.

## A patch of an older version

This makes 0.1.1 while `main` is at 0.2.0 or a prerelease of it. [Release branches](site/release-branches.md) has the
rules.

1. Make the branch at the tag of the last stable release of 0.1.x, if it isn't there yet. Only the maintainer can:
   `git push origin 'v0.1.0^{commit}:refs/heads/release/0.1'`
2. Merge the fix to `main`. Then cherry-pick it in a pull request to `release/0.1`, with the same title.
3. Birgus opens a release pull request to `release/0.1`. Merge it when you want to release.

[release-branch.yml](../.github/workflows/release-branch.yml) on the branch starts [release.yml](../.github/workflows/release.yml)
on `main` after each push. An older tag doesn't have that workflow, and its CI has a Birgus that doesn't know release
branches. So a branch from such a tag first needs a pull request that brings `release-branch.yml` and the
commit of Birgus in `ci.yml` from `main`.

You can also start it yourself: `gh workflow run release.yml --field branch=release/0.1`

## Which Birgus makes the release

Each version is released by the one before it, which [release.yml](../.github/workflows/release.yml) names by its
commit. Dependabot updates that commit after a release. 0.1.0 had none before it, so the workflow built Birgus from
`main` for that one.

## When a job fails

- **Before the tag exists**, fix the cause in a pull request. The next push to `main` tries again.
- **When GitHub had no machine free**, wait. [restart.yml](../.github/workflows/restart.yml) starts the job again,
  up to five times.
- **After the tag exists, and the code is fine**, open the run and choose "Re-run failed jobs".
- **After the tag exists, and the code is wrong**, delete the draft release and fix it in a pull request. The
  fix gets the next patch version, because the tag has to stay. Don't start the old run again after you deleted
  the draft, and don't start the workflow by hand either. Both make the draft again.
- **For a release branch**, starting the workflow by hand only makes a missing draft if nothing was merged after the
  release pull request. Otherwise, start the old run again.

## Where the version is

[birgus.toml](../birgus.toml) names every place. `birgus check` looks at them in each pull request, and
`scripts/check-version` before each build. The README and the pages in
[docs/site](site) keep the last stable version during a prerelease.
