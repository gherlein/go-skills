---
name: go-releases-howto
description: "Use when setting up, rehearsing or performing a release of a Go (or Rust) command-line tool: GitHub Releases tarballs, Debian .deb packages, and a Homebrew formula in gherlein/homebrew-tap, built by GoReleaser through make prereqs, make snapshot, make deb and make release. Triggers on - package a release, ship a .deb, apt install from GitHub releases, one-step install or upgrade, brew install from my tap, brew trust, add GoReleaser, nfpms, version file, --version shows the wrong version, tag and release, bump the version, make release should tag and push, tag already exists on another commit, 401 Bad credentials, GITHUB_TOKEN or HOMEBREW_TAP_TOKEN not set, formula not updated, release half failed, cargo-zigbuild musl release, do it the way sm or emx does."
---

# Packaging and Releasing a CLI (the sm / emx way)

**`make release` is the whole release.** After the version bump is committed on `main`, that one command does everything:

1. checks it is safe to release
2. tags HEAD `vX.Y.Z`
3. pushes `main` and the tag
4. publishes:
   - a GitHub release with one `.tar.gz` per platform
   - `.deb` packages for Linux amd64 and arm64
   - `checksums.txt`
   - a Homebrew formula pushed to `gherlein/homebrew-tap`

Nobody tags or pushes a release by hand. If a project's `make release` does less than this (for example an older one that only checks for a tag), replace its release target with `templates/release.mk` first. Don't work around it with manual `git tag` and `git push` steps.

GoReleaser does the work, and the Makefile wraps it (see the go-via-make skill: never run `go build` or `go install` in the shell).

The templates in `templates/` are complete on their own. The working references show the same setup in place:
- **Go:** `~/h/src/sm`, module `github.com/gherlein/sm`, two binaries in one package.
- **Rust:** `~/h/src/er/emx`, static musl binaries built with cargo-zigbuild.


## What a release must give the user

| Artifact | Name | Installed by |
|---|---|---|
| Tarball per OS/arch (README inside) | `<project>_<ver>_<os>_<arch>.tar.gz` | Manual download |
| Debian package, amd64 + arm64 | `<package>_<ver>_linux_<arch>.deb` | The README one-step `apt install` block |
| Homebrew formula | `Formula/<formula>.rb` in `gherlein/homebrew-tap` | `brew tap` + `brew trust` + `brew install` |
| `checksums.txt` | fixed | Verification |

Every binary must answer `--version` with exactly the released `X.Y.Z` (no `v`). The formula's `test` block and your verification both rely on it.

## The version: one file, embedded, checked against the tag

- **Go:** keep `version/VERSION` (just `X.Y.Z` and a newline) and embed it with `go:embed`. Copy `templates/version.go.tmpl` to `version/version.go`.
  - `make build`, `go install <module>/cmd/<tool>@vX.Y.Z` and GoReleaser all report the same version without ldflags.
  - With `-X main.version` ldflags, any build GoReleaser didn't make reports `dev`.
- **Rust:** `Cargo.toml` `version` is the source. The Makefile reads it with `cargo pkgid -p <crate> | sed 's/.*[#@]//'`.
- `make release` creates the tag `v$(VERSION)` from the file. It refuses when that tag already exists on a different commit, which means the version wasn't bumped.
- `make snapshot` passes the version in an environment variable, because a snapshot otherwise takes it from the nearest git tag. That tag may be a non-version tag, and a Debian version must start with a digit.
- **Picking the version:** minor (`0.3.0`) for new features or packaging changes, patch (`0.3.1`) for fixes only. Ask the user when it isn't clear.
- **Bump before releasing.** Check `git tag -l` and `git ls-remote --tags origin` first: if `vX.Y.Z` already exists, bump again. Never move or delete a published tag.
- **Older tags:** tags made before `version/VERSION` existed don't report a correct version via `go install`. Only releases from then on are reliable.

## Setting up a project

1. **Version:** `version/VERSION` plus `version/version.go` (Go).
   - Wire `--version` into every binary using the parser it already has:
     - with the `flag` package, a `-version` bool flag that prints `version.Version`
     - with cobra, `rootCmd.Version = version.Version`
     - any existing `-X main.version` ldflags must be removed
   - Add `version/version_test.go`, asserting `Version` matches `^\d+\.\d+\.\d+$`.
2. **`.goreleaser.yaml`:** copy `templates/goreleaser-go.yaml`. Fill in the project, binaries, package name, homepage and description. For Rust, apply the deltas in `templates/rust-deltas.md`.
3. **Makefile:** add the block from `templates/release.mk`. Define `GOCMD ?= go` if the Makefile has no go variable. You may rename `TOOL_VERSION` (keep it the same in the `snapshot` template of `.goreleaser.yaml`). add `dist` to `clean`, and list `prereqs snapshot deb release` in `.PHONY` and in the help output. Follow the Makefile conventions in CLAUDE.md when editing.
4. **`.gitignore`:** add `/dist/` and `*.deb`. Users download the `.deb` into the checkout, and a later `git add -A` commits it.
5. **README:** add the Install section and the Releasing section from `templates/readme-sections.md`.
   - Drop the "From a checkout" block if the Makefile has no `install` target.
   - Name only the platforms actually run. When darwin is built but untested, say "macOS binaries are built but untested", as sm does.
6. **Rehearse:** run `make snapshot`, then check:
   - `ls dist/*.deb dist/*.tar.gz dist/homebrew/Formula/<formula>.rb`
   - `dpkg-deb -c dist/<package>_*_linux_amd64.deb` shows `/usr/bin/<bin>` and `/usr/share/doc/<package>/README.md`.
   - Extract with `dpkg-deb -x` and run `<bin> --version`.

Decide these up front, asking only what the code can't answer:
- **Repo public?** A private repo returns 404 for release downloads, so neither apt nor brew can install.
- **Package and formula name:**
  - `brew search <name>` and `apt-cache policy <name>` must find nothing.
  - When the binary name is two or three letters or a common word, use a descriptive name for both; sm ships as `skills-mapper`.
  - Renaming later breaks existing installs, so settle it now.
- **License:** with no LICENSE file, leave `license` out of nfpms and set `license: ""` in brews. Say so in the report.
- **macOS:** Go builds darwin freely (CGO off). Rust cannot link darwin on Linux, so emx ships Linux only and points macOS users to `cargo install`.

## Doing a release

```sh
echo X.Y.Z > version/VERSION          # Rust: bump Cargo.toml
make run-tests && make snapshot       # rehearse on the bumped tree
git commit -am "release X.Y.Z"
make release                          # tags vX.Y.Z, pushes main + tag, publishes
```

`make release` refuses, changing nothing, when:
- the tree is not clean
- the branch is not `main`
- `main` is behind `origin/main`
- `vX.Y.Z` exists on another commit

A tag already at HEAD is reused, so it can be rerun after a failure that happened before publishing.

- **Clean tree required.** `make release` refuses a dirty tree. Commit doc and code fixes before running it. A fix needed after a release is published means a new version.
- **Agents can't push.** Pushes to `main` (and often any push) are blocked for agents by a hook. `make release` pushes, so an agent never runs it: prepare the version bump commit, then give the user the command, for example `! cd <repo> && make release`. Running it through make to slip past the hook is a bypass. Never do it.
- **Tokens:**
  - `make release` takes `GITHUB_TOKEN` if set, otherwise `gh auth token`. `HOMEBREW_TAP_TOKEN` defaults to the same token, so a logged-in `gh` with `repo` scope is all it needs.
  - Never tell the user to paste a token into the chat or into an `export` line. If one appears in the conversation, tell them at once to revoke it.

## Verifying a release

Run these after `make release`. Report a step as working only once you've seen it work.

```sh
gh release view vX.Y.Z --json assets -q '.assets[].name'   # tarballs, 2 .debs, checksums.txt
gh api repos/gherlein/homebrew-tap/contents/Formula/<formula>.rb -q .content | base64 -d | grep version
d=$(mktemp -d) && cd "$d" && <the README .deb download lines> && dpkg-deb -x *.deb x && x/usr/bin/<bin> --version
```

Give the user the `sudo apt install` and `brew install` steps to run themselves.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `401 Bad credentials` on `POST .../releases` | A stale `GITHUB_TOKEN` (or `GH_TOKEN`) is exported in that shell. `gh auth token` returns the env var before the keyring, so the fallback gets the dead token too. Check direnv `.envrc` files and the current session. Run `unset GITHUB_TOKEN GH_TOKEN`, then `gh auth status` should say `(keyring)`. |
| Release created, then tap push fails with `401` | `HOMEBREW_TAP_TOKEN` is set to a bad value (often in a project `.envrc`). Don't rerun the release. Check every sha256 in `dist/homebrew/Formula/<formula>.rb` against `checksums.txt`, then open a pull request to the tap with that file. |
| `tag vX.Y.Z already exists on another commit` | The version was not bumped since the last release. Bump `version/VERSION`, commit, rerun. |
| `HEAD is behind origin/main` / `releases are made from main` / `working tree is not clean` | Pull, switch to `main`, or commit or stash, then rerun. Nothing was tagged or pushed. |
| `git is in a dirty state` | Commit or stash first. `dist/` must be gitignored. |
| Release URL shows `untagged-...` mid-run | Normal. GoReleaser creates a draft, uploads, then publishes under the tag. |
| `brew install` loads an old formula | The formula must be written to `directory: Formula`. A root-level copy is shadowed by a stale `Formula/` copy. |
| `brew install` refuses the tap | `brew trust gherlein/tap` is required after `brew tap`. The README must include it. |
| `goreleaser check` fails on `brews` | Deprecated in favor of `homebrew_casks`, which are macOS-only. Keep `brews` and say so in a YAML comment. |
| lintian or packaged docs show mode 0664 | A group-writable umask. Set `file_info: {mode: 0644}` on every `contents` entry. |
| apt prints `Download is performed unsandboxed as root ... _apt` | Harmless: apt's `_apt` user can't read a file in your home directory. Download to `/tmp` to avoid it. |
| `apt install <file>.deb` says the package isn't found | Use `./<file>.deb` (a path), not a bare name. |
| README one-step install fetches an old version with no `.deb` | `releases/latest` still points at an older release made before packaging, or the new release is marked prerelease or draft. Publish it as a normal release; the link then follows it. |
| A user's binary reports an old version after installing | Several copies are on `PATH` (brew, `~/.local/bin`, `~/go/bin`, `/usr/bin`). `type -a <bin>`, remove the extras, `hash -r`. |

## Common mistakes

- **Tokens:**
  - Exporting tokens in docs or Makefiles. Take them from `gh`.
  - Making `HOMEBREW_TAP_TOKEN` mandatory.
- **Version and tags:**
  - Using ldflags for the version, or leaving the `make` version and the tag free to disagree.
  - Unpinned GoReleaser (`@latest`). Pin `GORELEASER_VERSION` in the Makefile.
  - Tagging or pushing by hand instead of letting `make release` do it.
  - Running `make release` before committing the version bump, so it refuses because the tag exists on the previous release.
- **README install steps:**
  - Leaving out `brew trust`.
  - Leaving out `./` in `apt install`.
  - Claiming platforms that were never tested.
- **Git hygiene:**
  - Forgetting `*.deb` in `.gitignore`.
  - Running `git add -A` without reading `git status` first.
