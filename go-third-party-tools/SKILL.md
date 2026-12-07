---
name: go-third-party-tools
description: "Use when choosing how to install, pin, or invoke a Go-written tool (govulncheck, staticcheck, deadcode, air, benchstat, stress, gopls, dlv) in a Go project. Triggers on - go install vs go run vs go tool, go get -tool, tool directive in go.mod, pin a linter version for the team, run a tool at @latest, GOBIN, tool not found on PATH, wrong gopls version picked up, add a tool to the Makefile."
---

# Go Third-Party Tools: install, run, or tool

Go has three ways to run a Go-written tool. Pick by who needs the version to match.

| Mechanism | Command | Version lives in | Use for |
|---|---|---|---|
| `go install` | `go install golang.org/x/vuln/cmd/govulncheck@latest`, then `govulncheck ./...` | Nowhere (the binary in `GOBIN`) | General-purpose tools used across projects and editors: `gopls`, `dlv`, `hey`, `benchstat` |
| `go run pkg@version` | `go run golang.org/x/vuln/cmd/govulncheck@latest ./...` | The command line or Makefile | One-off runs, reviewing someone else's repo, solo projects where latest is fine. Never in a CI gate |
| `go tool` (Go 1.24+) | `go get -tool golang.org/x/vuln/cmd/govulncheck@latest`, then `go tool govulncheck ./...` | `go.mod` `tool` directive and `go.sum` | Every project tool that CI or a team runs. Pinned tools always live in `go.mod` |

```
Does the team or CI run it?                  -> go tool (go get -tool, pinned in go.mod)
One-off run, review, or solo throwaway?      -> go run pkg@latest, in a make target
Used across many projects, or by an editor? -> go install
```

## Details

- `go install` writes to `GOBIN`, or to `$(go env GOPATH)/bin` (default `~/go/bin`) when `GOBIN` is empty. That directory must be on `PATH` ahead of any distro-packaged copy of the same tool. If a hook refuses `go env`, ask the user to run `! go env GOBIN GOPATH` (see `go-via-make`).
- `go get -tool` adds a `tool <path>` line to `go.mod` and the tool's dependencies as `// indirect` requires. Pin an explicit `@vX.Y.Z`, or `@latest` to resolve and record today's version. Several paths can be given in one call. Then run `go mod tidy` (and `go mod vendor` in vendored repos) and commit. `go tool` with no arguments lists the built-in tools and then the pinned ones. Costs and the full audit setup: `go-code-quality`.
- gopls is a per-developer editor tool: editors launch `gopls` from `PATH`, which a `tool` directive does not provide. Install it with `go install`. A distro package (`/usr/bin/gopls`) earlier on `PATH` may be too old to have the `mcp` subcommand; `gopls version` can print `(unknown)` for it, so check with `gopls mcp -h` and register the `go install`ed binary by absolute path (see `go-dev-tooling`).
- `go run` and `go install` run only through make targets, see `go-via-make`; `go get -tool` and `go tool` do not.

```make
GO ?= go

## tools: install editor and debugging tools into GOBIN
.PHONY: tools
tools:
	$(GO) install golang.org/x/tools/gopls@latest
	$(GO) install github.com/go-delve/delve/cmd/dlv@latest
	$(GO) install github.com/rakyll/hey@latest
	$(GO) install golang.org/x/perf/cmd/benchstat@latest

## vuln: scan for known vulnerabilities your code calls (version pinned in go.mod)
.PHONY: vuln
vuln:
	$(GO) tool govulncheck ./...
```

## Related skills

- `go-via-make` - why install and run go through make
- `go-code-quality` - which analyzers to pin and run
- `go-dev-tooling` - gopls, dlv, air
