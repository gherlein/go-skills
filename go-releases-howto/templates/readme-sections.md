# README sections

Replace `<repo>`, `<package>`, `<tool>`, `<module>`. Place `## Install` near
the top (before the quick start) and `### Releasing` under `## Development`.
State only the platforms actually tested.

````markdown
## Install

`<tool>` is a static binary for Linux (x86_64 and aarch64). Every method below
installs the same thing; `<tool> --version` shows which version you have.

### Debian and Ubuntu: install or upgrade in one step

```sh
arch=$(dpkg --print-architecture)   # amd64 or arm64
ver=$(curl -fsSLI -o /dev/null -w '%{url_effective}' https://github.com/gherlein/<repo>/releases/latest | sed 's|.*/v||')
curl -fLO https://github.com/gherlein/<repo>/releases/download/v${ver}/<package>_${ver}_linux_${arch}.deb
sudo apt install ./<package>_${ver}_linux_${arch}.deb
```

This installs the newest release's `<package>` package: `<tool>` into
`/usr/bin`, and this README into `/usr/share/doc/<package>/`. There is no apt
repository yet, so run the same lines again to upgrade. `sudo apt remove
<package>` removes it. `make deb` builds the same packages from a checkout into
`dist/`.

### Homebrew

```sh
brew tap gherlein/tap
brew trust gherlein/tap
brew install <package>
```

Homebrew refuses to load formulae from a tap it does not trust, so the `brew
trust` step is required. `brew upgrade <package>` picks up new releases. The
formula installs a prebuilt static binary that needs nothing else.

Prebuilt `.tar.gz` archives are also on the
[Releases](https://github.com/gherlein/<repo>/releases) page.

### Go, if you already work in Go

```sh
go install <module>/cmd/<tool>@latest
```

It lands in `$GOBIN` (`~/go/bin` by default; put it on your `PATH`). Running it
again upgrades. If you also have a packaged copy, check which one runs with
`type -a <tool>`.

### From a checkout

```sh
git clone https://github.com/gherlein/<repo>.git
cd <repo>
make build
make install
```
````

````markdown
### Releasing

Releases are built by [GoReleaser](https://goreleaser.com) from
`.goreleaser.yaml`: static binaries, one `.tar.gz` per platform, `.deb`
packages for Linux amd64 and arm64, checksums, and the Homebrew formula pushed
to [gherlein/homebrew-tap](https://github.com/gherlein/homebrew-tap).
`version/VERSION` is the single source of truth for the version: it is embedded
in the binary (`<tool> --version`).

```sh
make prereqs      # installs goreleaser if missing
make snapshot     # builds everything into dist/ and publishes nothing
```

To release, set `version/VERSION` to the new `X.Y.Z`, commit it on `main`, and
run the release:

```sh
echo X.Y.Z > version/VERSION
git commit -am "release X.Y.Z"
make release
```

`make release` does the rest: it tags HEAD `vX.Y.Z`, pushes `main` and the
tag, and publishes. It first refuses, changing nothing, if the tree is not
clean, the branch is not `main`, `main` is behind `origin/main`, or `vX.Y.Z`
already exists on another commit (bump the version). A tag that already points
at HEAD is reused, so a release can be run again after a failure before
publishing. It uses `GITHUB_TOKEN` if set, otherwise `gh auth token`, so
a logged-in `gh` is enough (`HOMEBREW_TAP_TOKEN`, if set, is used for the tap
push only). `gh auth token` itself returns `GH_TOKEN` or `GITHUB_TOKEN` when
either is set in the shell, so a stale one there gives `401 Bad credentials`:
unset it and run again. If the GitHub release is created but the formula push
fails, do not run the release again; open a pull request to the tap with
`dist/homebrew/Formula/<package>.rb` instead.
````
