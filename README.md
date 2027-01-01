<img src="docs/logo.svg" width="128" alt="The logo of Birgus, a coconut crab that lifts a release tag over its head">

# Birgus

Birgus turns the titles of pull requests into versions, changelogs and GitHub releases. It keeps a release pull
request open with the next version. When you merge that one, it makes the tag and the release. It's written in
[Blood](https://blood-lang.org).

Birgus is named after the coconut crab, a hermit crab that starts in a borrowed shell and later leaves it.

A `birgus.toml` says where the version is:

```toml
[[files]]
path = "package.json"
text = '"version": "{version}"'
```

`birgus preview` then shows the next release, and changes nothing:

```console
$ birgus preview
chore: release 0.2.0

The tag is v0.2.0. CHANGELOG.md gets this entry:

## [0.2.0](https://github.com/you/mytool/compare/v0.1.0...v0.2.0) (2027-01-04)
<!-- birgus: bef76fb524829525ae14150fa120e5f497639e3c -->

### Features

* choose a city ([#4](https://github.com/you/mytool/issues/4)) ([17060b5](https://github.com/you/mytool/commit/17060b5f192f6e62521eb617699ac0e3607d6398))

### Bug Fixes

* show temperatures below zero ([#5](https://github.com/you/mytool/issues/5)) ([bef76fb](https://github.com/you/mytool/commit/bef76fb524829525ae14150fa120e5f497639e3c))

CHANGELOG.md changes.

package.json:3
-   "version": "0.1.0"
+   "version": "0.2.0"
```

In a workflow, the action `hemocyte/birgus` checks pull requests and makes the releases.
**[The documentation](https://hemocyte.github.io/birgus/)** explains how to
[set it up](https://hemocyte.github.io/birgus/use/), and has every
[setting](https://hemocyte.github.io/birgus/settings/).

Birgus is new, and only works with GitHub. The projects of [Hemocyte](https://github.com/hemocyte) release with it.

## Install

[Each release](https://github.com/hemocyte/birgus/releases) has programs for Linux on x86-64 and arm64, and for Macs
with Apple silicon and macOS 15 or newer. Set `platform` to `linux-x64`, `linux-arm64` or `macos-arm64`:

```sh
version=0.3.0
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

## Contributing

[CONTRIBUTING.md](CONTRIBUTING.md) explains how to build and test Birgus.

## License

Birgus is under the [MIT license](LICENSE). The released programs contain parts of Blood, whose licenses are in the
folder `licenses` of each archive. Those for Linux also contain the
[GNU C library](https://www.gnu.org/software/libc/), under the LGPL, version 2.1 or newer.
