# Decisions

What Birgus does and why. [The pages of the documentation](site) say how it works for the people who use it.
Ask the maintainer before you change what's under "What it is" or "Versions and changelogs". The other sections say
how it's built, and change together with the code.

## What it is

- **It's a Hemocyte product.** Anyone can use it, and it started with what our own repositories need. It
  replaced release-please and a few scripts in [hemocyte/.github](https://github.com/hemocyte/.github).
- **MIT license, written from scratch.** No code comes from release-please, or from Limulus and Pagurus, which
  are under the GPL.
- **One file configures it**, `birgus.toml`, and `pull_requests = "single"` is the default.
- **It doesn't build or publish your programs.** Your own jobs do that, so the job with the App's token never runs
  code from the repository.
- **No GitLab, npm or crates.io** in the first version. [The plan](plan.md) has what may come later.

## Versions and changelogs

- **The changelog comes from the titles of pull requests.** A pull request can add a short Markdown note. Notes
  are files because our squash commits leave out the description of the pull request.
- **A repository can have several packages**, each with its own version, tag and changelog. It chooses between one
  release pull request and a separate one for each package.
- **Prereleases are one key in `birgus.toml`.** There's no separate mode and no state file, which is what makes
  them hard in Changesets.
- **Types can be added, changed and turned off** in one `[types]` table for all packages. The order of the
  sections in the changelog is fixed.
- **Birgus releases from `main`, and patches of older versions from release branches.** Only the name of the branch
  says what it is. Its workflow always runs on `main`, so an old workflow never gets the App's token. A branch
  releases one package, and waits until `main` has a higher version, so that both never want the same one.

## State

- **There's no manifest and there are no labels.** The tags and the changelog are the whole state, so running
  Birgus again makes only what's missing.
- **Each entry has a hidden comment with the last commit it read**, `<!-- birgus: <commit> -->`. The next release
  starts there and not at the tag. Otherwise a commit that lands just before somebody merges an outdated release
  pull request would be in no changelog.
- **The date of an entry is the day of the last commit**, in UTC. So running it again gives the same entry.
- **Each release has the ID of its workflow run** in a hidden comment, `<!-- birgus-run: ID -->`. The ID stays the
  same when somebody runs all jobs again, so the outputs of the action still have the right releases. Comparing
  commits instead would miss a release that a later run had to make.

## On GitHub

- **Birgus uses `gh` and `git` for everything on the network.** Blood's own TLS isn't audited yet. Only `birgus update`
  uses `curl`, because people without `gh` also have to be able to update. It comes from the package `update` of
  [hemocyte/plasma](https://github.com/hemocyte/plasma), which the other programs share.
- **The release commit is made through GitHub's API, in one step.** GitHub signs it, and it starts CI.
- **The branch only changes if a file would be different**, not counting the date and the hidden comment. So a
  `docs` commit doesn't start the whole CI of the release pull request again. The same goes for its title and text.
- **Birgus only closes its own pull requests.** The text of each one ends with
  `<!-- birgus: release pull request -->`. It also has to come from a branch that starts with `birgus/release`, and
  not from a fork.
- **Only the job of Birgus waits for other runs.** If the whole workflow did, a release that's stuck on a Mac would
  stop the updates of the release pull request too.
- **The action downloads a finished program** and checks its attestation. It has to be from our release workflow on
  `main`, and the tag has to be on the commit that the workflow names.
- **`birgus check` passes the version of a release that's still on its way.** Just after a release pull request is
  merged, its version has no tag yet, and other pull requests shouldn't fail because of that.

We tried these in [birgus-test](https://github.com/hemocyte/birgus-test), because they can't be tested locally:

- The App can tag an older commit when a workflow file has changed since, without the right to write workflows. It
  can also make the release and move the release branch. GitHub's documentation says that making a release can need
  that right, so Birgus makes the tag first, and doesn't name a commit when it makes the release.
- GitHub signs the release commit, and CI starts on it.
- A job with only `contents: read` can download the program and check its attestation.
