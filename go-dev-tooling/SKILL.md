---
name: go-dev-tooling
description: "Use when doing day-to-day Go development tasks - reading docs, formatting, tidying go.mod, debugging, modernizing, refactoring, live reloading, or wiring gopls into an editor or AI assistant. Triggers on - go doc, go doc -http, go env, gofmt, goimports, go fmt, check formatting in CI, go mod tidy -diff, delve, dlv debug, go fix, modernize code, interface{} to any, rename across package, air live reload, gopls, gopls mcp, LSP setup, godoc-mcp."
---

# Go Development Tooling

`go build|test|vet|run|install` run only through make targets (see `go-via-make`). Everything else below (`go doc`, `go mod`, `go fix`, `go tool`, `gofmt`, `dlv`) runs directly. `go env` is read-only too, but some environments install a hook that refuses commands mentioning `env`: if it is refused, ask the user to run `! go env NAME` (see `go-via-make`).

## Documentation and environment

| Goal | Command |
|---|---|
| Package summary | `go doc bytes` |
| Full package docs | `go doc -all bytes` |
| Type / function | `go doc bytes.Buffer`, `go doc bytes.Replace` |
| Source of a symbol | `go doc -src bytes.Replace` |
| Browse docs locally in a browser (Go 1.25+) | `go doc -http bytes`: downloads and runs pkgsite, serves until interrupted and opens a browser, so hand it to the user |
| All env settings | `go env` |
| Specific values | `go env GOPATH GOOS GOARCH GOBIN GOCACHE GOMODCACHE` |
| Meaning of every env var | `go help environment` |

## Formatting

| Goal | Command |
|---|---|
| Format + simplify in place, show diff | `gofmt -w -s -d .` (recurses into dirs) |
| Same, list file names instead of diffs | `gofmt -w -s -l .` |
| Wrapper (`gofmt -l -w`) | `go fmt ./...` |
| **CI check, no changes** | `unformatted=$(find . -name '*.go' -not -path './vendor/*' -not -path '*/testdata/*' -exec gofmt -l {} +) && test -z "$unformatted"` (double every `$` in a Makefile). Skips vendored code and `testdata/`, and fails on files that do not parse; details in `go-code-quality` |
| Format + add/remove/sort imports | `go run golang.org/x/tools/cmd/goimports@latest -w .` (make target) |

gopls normally formats and fixes imports on save; the CLI forms are for hooks and CI.

## go.mod / go.sum

| Goal | Command |
|---|---|
| Add missing / prune unused requirements | `go mod tidy` |
| **CI check, no changes** | `go mod tidy -diff` - prints diff, exits non-zero if untidy |

- Run `go mod tidy` before each commit so dependency changes land in the commit that caused them.
- `tidy` considers **all** build tags, OSes and architectures; `build`/`test`/`run` only the current one. That is why tidy sometimes adds lines you did not expect. It is correct.

## Debugging (Delve)

- Install: `go install github.com/go-delve/delve/cmd/dlv@latest` (via `make tools`).
- Preferred: editor integration (VS Code: gutter breakpoints, Run and Debug panel).
- Terminal: `dlv debug ./cmd/web` then `break`, `continue`, `next`, `step`, `print`, `stack`.

## Modernizing (`go fix`, Go 1.26+)

Since Go 1.26 `go fix` applies the `modernize` analyzers (e.g. `interface{}` -> `any`, loops -> `slices.Contains`, `wg.Add/Done` -> `wg.Go`). It **silently rewrites files in place**.

1. Start from a clean git tree.
2. Preview: `go fix -diff ./...`
3. Disable rewrites you dislike: `go fix -diff -mapsloop=false -minmax=false ./...` (`-NAME=false` disables one; `-NAME` alone runs only the named ones). An unknown analyzer name fails with "flag provided but not defined".
4. Apply without `-diff`, then `make test`.

The analyzer list depends on the Go version - check it with `go tool fix help` before naming one (e.g. `embedlit`, `errorsastype`, `atomictypes` are newer than 1.26). `go fix` supersedes running `golang.org/x/tools/.../modernize` directly.

## Refactoring

- Prefer gopls code actions in the editor: rename, extract function, inline call, move/remove parameter. These are type-aware across the module.
- Rename from the shell, type-aware: preview with `gopls rename -d file.go:LINE:COL NewName`, apply with `-w`.
- `gofmt -r 'pattern -> replacement' -w .` rewrites expressions syntactically, without types. Every single lowercase letter in the pattern is a wildcard that matches any expression (`a.Close() -> a.Shutdown()` hits every `.Close()` call), and `-w .` also rewrites `vendor/` and `testdata/`. Preview with `-d` first, and name files or directories instead of `.`.

## Live reload (air)

Long-running watcher: give the user the command to run; do not start it yourself.

```sh
go run github.com/air-verse/air@latest -c .air.toml
```

or flags only (watch all dirs, rebuild `./cmd/web` on `.go/.tmpl/.css/.js/.sql` changes):

```sh
go run github.com/air-verse/air@latest \
    --build.cmd "make build" \
    --build.entrypoint "./bin/web" \
    --build.delay "100" \
    --build.exclude_dir "" \
    --build.include_ext "go, tmpl, css, js, sql" \
    --misc.clean_on_exit "true" \
    --misc.startup_banner ""
```

Wrap it in a `make dev` target. `--build.cmd` should call the project's `make build` so air honors the Makefile; `--build.entrypoint` must be the binary path that target produces. Older air releases call that flag `--build.bin`.

## gopls: editors and AI assistants

- Install: `go install golang.org/x/tools/gopls@latest` (via `make tools`). Distro packages (`/usr/bin/gopls`) are often too old to have the `mcp` subcommand, and `gopls version` can print `(unknown)` for them: check with `~/go/bin/gopls mcp -h`.
- Editors: Zed/Helix auto-detect; VS Code needs the `golang.go` extension (lightning bolt next to Go version in status bar = running); Vim/Neovim/Emacs/Sublime follow go.dev/gopls/editor/*.
- AI assistants: gopls has an experimental MCP server (`gopls mcp`, stdio). Register it with the assistant per go.dev/gopls/features/mcp, by absolute path so an older distro `/usr/bin/gopls` earlier on `PATH` is not picked up. Claude Code with the default install location: `claude mcp add gopls -- ~/go/bin/gopls mcp`. If `GOBIN` or `GOPATH` is set, ask the user for `! go env GOBIN GOPATH` and use that directory. Generate usage instructions for the assistant with the same binary: `mkdir -p agents/instructions && ~/go/bin/gopls mcp -instructions > agents/instructions/gopls.md`.
- `github.com/mrjoshuak/godoc-mcp` - MCP server for package docs; cheaper in tokens than reading source.

## Related skills

- `go-third-party-tools` - install vs run vs tool
- `go-code-quality` - CI audit target that uses the checks above
- `refactoring` - process for safe refactors
