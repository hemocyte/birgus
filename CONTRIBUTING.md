# Contributing

These help most:

- a release that went wrong, or a changelog that's hard to read, in
  [an issue](https://github.com/hemocyte/birgus/issues) with your `birgus.toml` and what Birgus printed
- a fix with a test that fails without it

[docs/decisions.md](docs/decisions.md) has what was decided and why. Open an issue before you work on a feature, so
that nobody does work that doesn't fit.

## Set up

You need Linux on x86-64 or arm64, or a Mac with Apple silicon, and these:

- the version of Blood that [workspace.blood](workspace.blood) names, which its
  [install script](https://github.com/anomalyco/blood/tree/v0.0.28/tools/install) can get for you
- `clang`, Git and Python 3.11 or newer

| Command | What it does |
| --- | --- |
| `scripts/build` | Builds the program into `build/birgus` |
| `scripts/check` | Runs every check, as CI does |
| `scripts/replay` | Replays the old releases of Limulus and Pagurus, and compares them |
| `scripts/simulate` | Runs `birgus pr` and `birgus release` against a GitHub that the script plays itself, and tries what can go wrong |
| `scripts/test-docs` | Compares the documentation with the program, and runs its examples |
| `scripts/test-install` | Tries `docs/site/install.sh` and `birgus update` with a made-up release |
| `scripts/package` | Packs the program for a release, in `dist/` |

## Where things are

- [packages/release](packages/release) works out what a release contains, from plain data. It can't read files or
  run programs, so its tests need neither.
- [packages/birgus](packages/birgus) is the program. It reads the repository, and talks to GitHub through `gh`.
- [action.yml](action.yml) is the action.
- [docs/site](docs/site) has the pages of the documentation.

## Make a change

1. Write from scratch. Birgus has the MIT license, so don't copy code from release-please, Limulus or Pagurus.
2. Add a test beside the code.
3. If users notice the change, such as a new key or another message, change its page in [docs/site](docs/site) too.
4. Run `scripts/check`.
5. Open a pull request. Its title becomes the commit message, so it has to start with one of the
   [types](docs/site/types.md), such as `fix: ...`. A `!` before the colon marks a breaking change.

If you aren't a collaborator, CI waits for a maintainer to approve the run.

[AGENTS.md](AGENTS.md) and [.claude/skills](.claude/skills) have the rules for coding agents. All projects of
Hemocyte share most of them, and those come from [hemocyte/.github](https://github.com/hemocyte/.github). CI fails
if you change that part here.

## Documentation

[docs/site](docs/site) has the pages of the site. A change to them is on the site after the next release. To look
at it before, [run the site](https://github.com/hemocyte/hemocyte.github.io#look-at-it) with your copy.

The rest of [docs](docs) is for people who work on Birgus:

- [Decisions](docs/decisions.md): what Birgus does and why
- [Plan](docs/plan.md): what isn't built
- [Releases](docs/releasing.md): how a version comes out

## Conduct

The [code of conduct](https://github.com/hemocyte/.github/blob/main/CODE_OF_CONDUCT.md) counts here too.
