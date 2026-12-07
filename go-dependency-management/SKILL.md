---
name: go-dependency-management
description: "Use when managing Go versions or module dependencies - installing a second Go version, toolchain auto-download surprises, upgrading deps, using a local fork, developing two modules together, explaining why a module is required, or clearing/verifying the module cache. Triggers on - golang.org/dl, go1.26.0 download, GOTOOLCHAIN, toolchain directive, go-mod-upgrade, outdated dependencies, go work, go.work, workspace, replace directive, local fork, go mod why, go mod graph, why is this in go.mod, go clean -modcache, GOMODCACHE, go mod verify, corrupted module cache."
---

# Go Dependency and Version Management

`go install`, `go run`, `go build`, `go test` run only through make targets (see `go-via-make`); `go mod`, `go work`, `go list`, `go clean` and versioned `go1.X.Y` wrappers for non-build commands run directly. `go env` is read-only, but some environments install a hook that refuses commands mentioning `env`: if it is refused, ask the user to run `! go env NAME`.

## Multiple Go versions

Install the wrapper from a make target (`$(GO) install golang.org/dl/go1.26.0@latest`), then:

```sh
go1.26.0 download

# Run outside any module: inside one that requires a newer Go, auto-switching
# downloads and reports that newer version instead.
go1.26.0 version
```

**Toolchain switching (Go 1.21+).** With the default `GOTOOLCHAIN=auto`, every `go` command (including `go version` and `go mod edit`) run inside a module whose `go` or `toolchain` line is newer first downloads and re-executes that newer toolchain. Testing "on the old version" then silently tests on the new one.

`GOTOOLCHAIN=local` forbids switching, but only commands that load the module fail. Use one of those as the check:

```sh
GOTOOLCHAIN=local go1.26.0 list -m
```

It fails with `go.mod requires go >= X (running go 1.26.0; GOTOOLCHAIN=local)` when the module needs a newer Go. `GOTOOLCHAIN=local go1.26.0 version` always succeeds and proves nothing.

To really test an older Go, on a scratch branch:

1. `GOTOOLCHAIN=local go1.26.0 mod edit -go=1.26.0 -toolchain=none` lowers the `go` line and drops any `toolchain` line (run it with `local` too, or the edit itself triggers a download).
2. If a `go.work` exists, its own `go` line also blocks the run: lower it, or set `GOWORK=off`.
3. If a dependency itself requires the newer Go, the lowered module still fails; that version cannot be tested without downgrading the dependency.
4. `GOTOOLCHAIN=local make run-tests GO=go1.26.0`. The Makefile must declare `GO ?= go` and use `$(GO)` in every recipe, or the override is silently ignored.

`go fix` follows the same rule: its analyzer set is that of whichever toolchain actually runs.

## Upgrading dependencies

- Interactive picker: `github.com/oligot/go-mod-upgrade`, run in the module root. It takes no package arguments (`./...` is ignored) and needs a terminal, so the user runs it in their own shell: `make upgrade` with the target below. `--list` prints available upgrades without prompting, `--no-major` skips major versions.
- Pin its version. `@latest` (v0.13.0) requires Go 1.26.6, so an older local Go silently downloads that toolchain to run it; v0.12.0 needs Go 1.25.1. Pinning it with `go get -tool` would raise the module's own `go` line to the tool's, so keep it out of `go.mod`.

```make
GO ?= go
GO_MOD_UPGRADE_VERSION ?= v0.12.0

## upgrade: pick dependency upgrades interactively (needs a terminal)
.PHONY: upgrade
upgrade:
	$(GO) run github.com/oligot/go-mod-upgrade@$(GO_MOD_UPGRADE_VERSION)
	$(GO) mod tidy
```

- Non-interactive: `go list -m -u all` shows available versions as `[vX.Y.Z]`; `go get example.com/mod@latest`; then `go mod tidy`.

## Local fork or co-developing modules: workspaces

Prefer a workspace to a `replace` directive: `go.mod` stays untouched.

```sh
go work init .
go work use /local/code/mydep
```

```
go 1.27.3

use (
    .
    /local/code/mydep
)
```

Two interdependent modules in `/local/code/a` and `/local/code/b` get one `go.work` in the parent directory. Pass the directory with `-C` instead of changing into it:

```sh
go work -C /local/code init ./a ./b
```

- The fork needs its own `go.mod`, and its `module` path must equal the import path your code uses.
- Do not commit `go.work` or `go.work.sum` for a temporary fork (add them to `.gitignore`).
- A leftover `go.work` changes which dependencies every build resolves, so release and CI builds should run with `GOWORK=off`.
- The older way still works: `go mod edit -replace=example.com/dep=/local/code/mydep`; remove it afterwards.

## Why is this dependency here?

- `go mod why -m golang.org/x/sys` prints the shortest import path from your module. It does not answer for every module (golang/go#27900); "main module does not need" means the entry exists only in the requirement graph.
- `go mod graph` prints the plain-text requirement graph; `go mod graph | grep <module>` finds who requires a module.
- Visual graphs: `samber/go-mod-graph`, `bayraktugrul/modview`.

## Module cache

| Goal | Command |
|---|---|
| Where it is | `GOMODCACHE`; ask the user for `! go env GOMODCACHE` (default `~/go/pkg/mod`) |
| Verify cached modules are unmodified since download | `go mod verify`, run right before the build in CI or the Makefile. It never checks `vendor/`, and fails offline when modules are missing from the cache |
| Wipe it | `go clean -modcache` |

`go clean -modcache` is a blunt instrument: it removes downloads for every project on the machine, all of which must download again (offline work breaks). Use it only when the cache is suspected corrupt or to rule it out. It does not touch the build cache (`go clean -cache`).

## Related skills

- `go-via-make` - `GO ?= go` and the `GO=` override
- `go-third-party-tools` - `tool` directives in go.mod
- `go-build-binaries` - `go mod verify` in the build pipeline
