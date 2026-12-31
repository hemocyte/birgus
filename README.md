<img src="docs/logo.svg" width="128" alt="The logo of Birgus, a coconut crab that lifts a release tag over its head">

# Birgus

Birgus is a release tool, written in [Blood](https://blood-lang.org). It checks the titles of pull requests, keeps a
release pull request up to date, and makes the tags and GitHub releases when that's merged.

It's new, and its first user is this repository. [docs/plan.md](docs/plan.md) explains how it works and what
comes next.

These are its commands, for a repository with a [`birgus.toml`](docs/plan.md#configuration):

- `birgus preview` prints the next versions, the entries for the changelogs and every line that would change. It changes nothing.
- `birgus check` checks `birgus.toml` and the versions in the files, and the title of a pull request if it's in
  `BIRGUS_TITLE`. It changes nothing either. Without a `birgus.toml`, it only checks the title.
- `birgus release` makes the missing tags and releases on GitHub, for a commit of `main`.
- `birgus pr` opens, updates and closes the release pull requests, for the newest commit of `main`.

The last two need the [GitHub CLI](https://cli.github.com). In a workflow, the [action](action.yml) runs these commands, and
the [plan](docs/plan.md#in-a-workflow) shows how.

Birgus is named after the coconut crab, a hermit crab that starts in a borrowed shell and later leaves it.

## Install

[Each release](https://github.com/hemocyte/birgus/releases) has programs for Linux on x86-64 and arm64, and for Macs
with Apple silicon and macOS 15 or newer. Set `platform` to `linux-x64`, `linux-arm64` or `macos-arm64`:

```sh
version=0.2.0
platform=linux-x64
curl -fLO "https://github.com/hemocyte/birgus/releases/download/v$version/birgus-$version-$platform.tar.gz"
curl -fLO "https://github.com/hemocyte/birgus/releases/download/v$version/SHA256SUMS"
```

Check the download, and then unpack it. The second command needs the [GitHub CLI](https://cli.github.com), and
checks that a workflow of this repository built it:

```sh
sha256sum --check --ignore-missing SHA256SUMS   # on a Mac: shasum -a 256 --check --ignore-missing SHA256SUMS
gh attestation verify "birgus-$version-$platform.tar.gz" --repo hemocyte/birgus
tar -xzf "birgus-$version-$platform.tar.gz"
mkdir -p ~/.local/bin
install -m 755 "birgus-$version-$platform/birgus" ~/.local/bin/
```

## Work on it

You need the version of Blood that [workspace.blood](workspace.blood) names, `clang` and Python 3.11 or newer.

| Command | What it does |
| --- | --- |
| `scripts/build` | Builds the program into `build/birgus` |
| `scripts/check` | Runs every check, as CI does |
| `scripts/replay` | Replays the old releases of Limulus and Pagurus, and compares them |
| `scripts/simulate` | Runs `birgus pr` and `birgus release` against a GitHub that the script plays itself, and tries what can go wrong |
| `scripts/package` | Packs the program for a release, in `dist/` |

[docs/releasing.md](docs/releasing.md) explains the releases.

## License

Birgus is under the [MIT license](LICENSE). The released programs contain parts of Blood, whose licenses are in the
folder `licenses` of each archive. Those for Linux also contain the
[GNU C library](https://www.gnu.org/software/libc/), under the LGPL, version 2.1 or newer.
