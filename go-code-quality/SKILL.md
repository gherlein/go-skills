---
name: go-code-quality
description: "Use when auditing Go code quality, security, or correctness, choosing which Go linters/analyzers to run, pinning linter versions, or building a Makefile audit target or CI lint step. Triggers on - govulncheck, gosec, #nosec, go vet, staticcheck, -checks=all, nilaway, nil pointer panic detection, errcheck, -blank, unchecked errors, shadow, variable shadowing, revive, golint replacement, deadcode, unused functions, -whylive, wrapcheck, unwrapped errors, golangci-lint, make audit, gofmt check skipping vendor, vendored repo, go.work workspace audit, pre-deploy checks, code review of a Go repo."
---

# Go Code Quality: which tool finds what

`go vet` and `go run` run only through make targets (see `go-via-make`). The linters below run as `go tool <name>` once pinned, which is not blocked.

## Tool map

Exit codes are for runs that report findings. A CI gate needs a non-zero exit.

| Concern | Tool and import path | Run | Exit with findings | Gotchas |
|---|---|---|---|---|
| Known CVEs your code calls | govulncheck `golang.org/x/vuln/cmd/govulncheck` | `go tool govulncheck ./...` | non-zero (documented); **0 with `-json`, `-format sarif`, `-format openvex`** | Only reports vulnerabilities in code paths you call; fetches the vulnerability database. Run before every production deploy |
| Security smells | gosec `github.com/securego/gosec/v2/cmd/gosec` | `go tool gosec ./...` | 1 | Rule IDs such as G404, G104. False positives happen: `// #nosec G404 -- deliberate deterministic RNG` |
| High-signal correctness | go vet (built in) | `go vet ./...` via make | non-zero | Run with defaults; treat reports as real. `go tool vet help` lists the analyzers, but run vet itself with `go vet` (`go tool vet` refuses). Disable one: `-composites=false` |
| Bugs and performance, ~160 checks | staticcheck `honnef.co/go/tools/cmd/staticcheck` | `go tool staticcheck ./...` | 1 | **Not all checks run by default**: checks marked non-default are skipped, which in v0.8.2 are SA9003, ST1000, ST1003, ST1016, ST1020, ST1021, ST1022, ST1023. First pass: `-checks=all`. Exclude: `-checks=all,-ST1000,-ST1020`. Or a `staticcheck.conf` |
| Nil-pointer panics | nilaway `go.uber.org/nilaway/cmd/nilaway` | `go tool nilaway -include-pkgs=<module path> -exclude-test-files ./...` | 3 | More thorough than `nilness`. Upstream recommends `-include-pkgs` to skip dependencies. `-exclude-test-files` drops diagnostics involving tests |
| Unhandled errors | errcheck `github.com/kisielk/errcheck` | `go tool errcheck -blank ./...` | 1 | Default ignores `_ = f()`; `-blank` reports it. Allow-list with `-exclude=errcheck.exclude.txt` |
| Variable shadowing | shadow `golang.org/x/tools/go/analysis/passes/shadow/cmd/shadow` | `go tool shadow ./...` | 3 | Very noisy: skim during reviews, never gate on it |
| Style and conventions | revive `github.com/mgechev/revive` | `go tool revive -formatter=stylish -set_exit_status ./...` | **0 by default even when it prints warnings**; 1 with `-set_exit_status` | Successor to the deprecated `golang/lint`. Configure with `-config=revive.toml`. Best for multi-contributor repos |
| Unused functions | deadcode `golang.org/x/tools/cmd/deadcode` | `go tool deadcode -test ./...` | **0 even when it reports** | Always pass `-test`, or test-only helpers are reported dead. Never gate on it. More thorough than staticcheck's unused checks |
| Why is X still reachable? | deadcode | `go tool deadcode -test -whylive=example.com/internal/response.HTMLRenderer.Render ./...` | 0 if found, 1 if not found | Prints the shortest call path from `main`. Spell the function exactly as deadcode prints it, `pkg.Type.Method`, **without `(*T)` even for pointer receivers**: `(*pkg.T).Method` fails with "not found in program" |
| Returned errors not wrapped | wrapcheck `github.com/tomarrell/wrapcheck/v2/cmd/wrapcheck` | `go tool wrapcheck ./...` | 3 | Only where wrapping errors is the codebase's policy |
| Formatting | gofmt | see the gofmt gate below | non-zero | `gofmt -l` prints names and exits 0, so its output is tested |
| go.mod drift | go mod | `go mod tidy -diff` | 1 | Prints the needed changes and modifies nothing |

Not every error must be handled: `http.ResponseWriter.Write()` and `fmt.Fprint*` to stdout or stderr are conventionally ignored. Put them in the errcheck exclude file instead of adding `_ =` noise.

## The gofmt gate

```sh
unformatted=$(find . -name '*.go' -not -path './vendor/*' -not -path '*/testdata/*' -exec gofmt -l {} +) && test -z "$unformatted"
```

- `gofmt -l .` walks every directory, so it fails on unmodified vendored code and on deliberately broken `testdata/*.go`; this form skips both.
- `find -exec ... {} +` exits non-zero when gofmt does, so a file that does not parse also fails the gate. `test -z "$(gofmt -l .)"` passes silently on a syntax error.
- Inside a Makefile recipe double every `$` (see the audit target).

## Pinning the tools

Pin every linter in `go.mod` with `tool` directives; CI and teams never use `@latest`. A new linter release must not turn the build red without a code change, and `@latest` runs unpinned third-party code in CI. Several paths per call work:

```sh
go get -tool honnef.co/go/tools/cmd/staticcheck go.uber.org/nilaway/cmd/nilaway github.com/kisielk/errcheck github.com/securego/gosec/v2/cmd/gosec golang.org/x/vuln/cmd/govulncheck
go mod tidy
go tool
```

- Run `go mod tidy` afterwards and commit `go.mod` and `go.sum`: straight after `go get -tool` the sums are incomplete, and `go mod tidy -diff` (the first line of the audit target) exits 1.
- `go tool` with no arguments lists the built-in tools, then the pinned ones.
- Accept the cost knowingly: every tool's dependency graph becomes indirect requires in `go.mod`. Pinning seven tools added about 60, including LLM-provider SDKs pulled in by gosec. Review them in the diff like any other dependency.
- Vendored repos: run `go mod vendor` after pinning. The tool packages are vendored too, and `go tool staticcheck ./...` then works offline from `vendor/`.
- Upgrade deliberately: `go get -tool <path>@latest`, `go mod tidy`, review the diff.
- `go run <path>@latest` is only for a one-off look at someone else's repo, from a make target, never in a gate.

## Audit target

```make
GO ?= go
# Lazy (=) so it only runs when audit needs it; GOWORK=off so a go.work cannot yield several modules
MODULE_PATH = $(shell GOWORK=off $(GO) list -m)

## audit: run the quality gate; modifies no files
.PHONY: audit
audit:
	$(GO) mod tidy -diff
	$(GO) mod verify
	unformatted=$$(find . -name '*.go' -not -path './vendor/*' -not -path '*/testdata/*' -exec gofmt -l {} +) && test -z "$$unformatted"
	$(GO) vet ./...
	$(GO) tool staticcheck -checks=all,-ST1000 ./...
	$(GO) tool nilaway -include-pkgs=$(MODULE_PATH) -exclude-test-files ./...
	$(GO) tool errcheck -blank ./...
	$(GO) tool gosec ./...
	$(GO) tool govulncheck ./...

## vendor-check: fail when the committed vendor/ differs from what go.mod and go.sum produce (rewrites vendor/)
.PHONY: vendor-check
vendor-check:
	$(GO) mod vendor
	git diff --exit-code vendor/

## review: advisory checks for humans; never fails the build
.PHONY: review
review:
	-$(GO) tool deadcode -test ./...
	-$(GO) tool shadow ./...
```

- Each gate line exits non-zero on findings (see the table), so `make audit` fails CI. Deliberate gosec findings get a `#nosec <rule> -- reason` annotation instead of dropping gosec.
- `go mod verify` checks only the module cache, never `vendor/`: a tampered vendored file still prints `all modules verified`. Vendored repos run `make audit vendor-check` in CI. `go mod verify` also needs the modules in the cache or the network, so it fails offline with an empty cache.
- In a `go.work` workspace, `./...` and `go list -m` cover only the module of the current directory, and the audit still exits 0 while sibling modules go unchecked. Run the audit in each module directory (`go list -m -f '{{.Dir}}'` from the workspace root lists them).
- `golangci-lint` (golangci-lint.run) is the alternative when the tool set is large: it wraps most of these, runs them in parallel and prints one format.

## Picking a set

- Every project: `go vet`, `staticcheck`, `govulncheck`, the gofmt gate, `go mod tidy -diff`.
- Services and production code: add `nilaway`, `errcheck -blank`, `gosec`.
- Multi-contributor repos: add `revive -set_exit_status`, and `wrapcheck` if wrapping is policy.
- Periodic cleanup and reviews only: `deadcode -test`, `shadow`.

## Related skills

- `go-via-make` - why `go vet` goes through make, `$$` escaping
- `go-third-party-tools` - install vs run vs tool
