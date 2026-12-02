# Versioning

HexGym is a fork of openGym. That gives it two version numbers: its own, and the number of the
openGym release it is built on. This page says which is which, where each one is written, and how
to tell which openGym release a HexGym version is based on.

The decision behind it is ADR 0004,
[`docs/decisions/adr/0004-esquema-de-versoes-hexgym.md`](decisions/adr/0004-esquema-de-versoes-hexgym.md)
(issue #55, option 1).

## The two numbers

| Number | What it means | Example |
|---|---|---|
| HexGym version | A HexGym release. Its own SemVer, independent of openGym | `0.1.0` |
| openGym base | The upstream openGym release the code was last synced from | `1.4.3` |

### HexGym version

- Format: `MAJOR.MINOR.PATCH`, three non-negative integers ([SemVer](https://semver.org/)), with no
  suffix. The App Store accepts at most three integers and every upload must be higher than the
  last, so a suffix such as `-hexgym.1` is never used.
- The first release is `0.1.0`, at the end of phase 0. `1.0.0` is the public launch. Until then
  the major number stays at 0.
- Numbers only go up. A version that reached TestFlight or the App Store is never reused or
  lowered.
- The number is not tied to openGym's: a sync with upstream does not change it, and a HexGym
  release does not have to follow an openGym release.

### Git tag

A HexGym release is tagged `hexgym-vX.Y.Z`, for example `hexgym-v0.1.0`.

The `hexgym-` prefix keeps HexGym tags apart from openGym's own `vX.Y.Z` tags, which arrive in any
clone that fetches upstream for a sync. A plain `v0.1.0` or `v1.4.3` tag is never created in this
repository. (The phase design and the Git Flow note still say `v<version>`; ADR 0004 replaces that
with `hexgym-v<version>`.)

### Release notes

Each HexGym release on GitHub has its own release note, and that note says which openGym release
it is built on, in one line:

> Based on openGym v1.4.3

## Which field carries which number

| Where | Number | Notes |
|---|---|---|
| The HexGym native iPhone app (`apple/`, not in the repository yet): `MARKETING_VERSION`, shown to the App Store as `CFBundleShortVersionString` | HexGym version | The only version field that carries the HexGym number |
| The GitHub release and its notes, and the `hexgym-vX.Y.Z` tag | HexGym version | The notes also state the openGym base |
| `frontend/package.json` `version` | openGym base | Inherited, left as upstream sets it |
| `api/package.json` `version` | openGym base | Inherited, left as upstream sets it |
| `frontend/android/app/build.gradle` `versionName` and `versionCode` | openGym base | Inherited, left as upstream sets it |
| `MARKETING_VERSION` in `frontend/ios/App/App.xcodeproj/project.pbxproj` | openGym base | The openGym Capacitor iPhone app, not the HexGym native app |
| `CHANGELOG.md` `## vX.Y.Z` sections | openGym base | Inherited from upstream and synced with it |

Inherited fields keep openGym's number and mean "the openGym base". HexGym never writes its own
number into them, so a sync with upstream does not conflict over version lines.

`mcp/package.json` (0.1.0 today) is the MCP server's own package version from upstream. It is not
part of either number above.

## Mapping a HexGym version to openGym

The table below is the record. Each HexGym release adds a row with the openGym release it is based
on, plus the date and commit of the last sync with upstream before the release. The commit matters
because a sync brings in upstream `main`, which can be ahead of the last openGym tag.

| HexGym version | Tag | Based on openGym | Last sync date | Last upstream commit |
|---|---|---|---|---|
| none yet | none | v1.4.3 | 2026-10-28 | `b6cfe2bbd` |

Current state: there is no HexGym release and no tag yet. The fork was started from upstream
openGym `main` at `b6cfe2bbd` (2026-10-28). That commit is the v1.4.3 release (tag `v1.4.3` at
`7c8290ca2`) plus seven upstream commits to the README, the roadmap, the website and the
screenshots, none of which change the app. No `sync/opengym-<date>` PR has been merged since, so
the base is still v1.4.3, two releases behind upstream's v1.4.5.

To find the base yourself, read the version in `frontend/package.json` or the newest `## vX.Y.Z`
section of `CHANGELOG.md`, then check this table for the exact upstream commit.

## What happens to the numbers

### On a `sync/opengym-<date>` PR

Upstream changes arrive through a `sync/opengym-<date>` PR into `develop`, merged normally.

- The inherited fields and `CHANGELOG.md` take whatever upstream has. If upstream released v1.4.5,
  they now say 1.4.5. Resolve any version conflict in upstream's favour.
- The HexGym version does not change. No tag is created.
- The table does not get a new row, since rows are per HexGym release. Note the new base, the sync
  date and the upstream commit in the PR description so the next release row can use them.

### At a `release/<version>` merge into `main`

Each phase ends with a `release/<version>` PR from `develop` into `main`, where `<version>` is the
HexGym version (for example `release/0.1.0`).

- The PR sets `MARKETING_VERSION` in the native app (`apple/`) to the new HexGym version, higher than
  any version already sent to TestFlight or the App Store.
- The PR adds a row to the table above: the HexGym version, its tag, the openGym base and the date
  and commit of the last sync.
- The inherited fields and `CHANGELOG.md` are not touched. They keep the openGym base.
- After the merge, `main` is tagged `hexgym-vX.Y.Z`, the GitHub release is published with
  "Based on openGym vX.Y.Z" in its notes, and the internal TestFlight build goes out.

## Worked example

Say phase 0 ends while the fork is still on openGym v1.4.3, then a later sync brings in v1.4.5.

1. `release/0.1.0` merges into `main`. The native app says 0.1.0. The tag is `hexgym-v0.1.0`. The
   release note says "Based on openGym v1.4.3". `frontend/package.json` still says 1.4.3. The table
   gets the row `0.1.0 | hexgym-v0.1.0 | v1.4.3 | 2026-10-28 | b6cfe2bbd`.
2. A `sync/opengym-2027-01-10` PR merges into `develop`. `frontend/package.json`, `api/package.json`,
   `build.gradle`, the Capacitor `MARKETING_VERSION` and `CHANGELOG.md` now say 1.4.5. The HexGym
   version is still 0.1.0, and no tag is made.
3. `release/0.2.0` merges into `main`. The native app says 0.2.0, the tag is `hexgym-v0.2.0`, the
   note says "Based on openGym v1.4.5", and the table gets a row with v1.4.5 and the sync's date
   and upstream commit.

Someone running a HexGym 0.2.0 build reads the release note or this table and knows it carries
everything up to openGym v1.4.5, at that exact upstream commit.
