---
name: go-diagnostics
description: "Use when measuring or diagnosing Go runtime behavior with the standard tools - running and comparing benchmarks, capturing CPU/heap/block/mutex profiles, reading pprof flame graphs, execution tracing, race detection in tests or deployed binaries, or filing a Go bug. Triggers on - go test -bench, -benchmem, -benchtime, -cpu, benchstat, benchcmp, before/after comparison, -cpuprofile, -memprofile, -blockprofile, -mutexprofile, go tool pprof -http, flame graph, -nodefraction, net/http/pprof, /debug/pprof, runtime/pprof, go tool trace, -trace, runtime/trace, goroutine blocked, -race, GORACE, log_path, data race, Chronos, go bug."
---

# Go Diagnostics: benchmarks, profiles, traces, races

`go test` and `go build` run only through make targets: see `go-via-make` for `bench`, `profile`, `trace`, `test-race`, `build-race`. `go tool pprof` and `go tool trace` run directly but serve HTTP until interrupted, so give the user the command instead of running it.

## Benchmarks

| Goal | `go test` arguments |
|---|---|
| Benchmarks + tests | `-bench=. ./...` |
| Benchmarks only | `-run=^$ -bench=. ./...` |
| One benchmark | `-run=^$ -bench=^BenchmarkFoo$ ./...` |
| Allocation stats (almost always) | add `-benchmem` |
| Minimum duration / exact iterations | `-benchtime=5s` / `-benchtime=500x` (default: at least 1s, once) |
| Repeat | `-count=3` |
| Vary GOMAXPROCS | `-cpu=1,4,8` |

The `bench` target runs `-run=^$ -benchmem -count=$(BENCH_COUNT)` and takes an optional `BENCH_NAME`.

**Before/after comparison** (`benchstat` replaces the deprecated `benchcmp`):

```sh
make -s bench BENCH_NAME=BenchmarkFoo PACKAGES=./internal/x > before.txt
# change the code, then:
make -s bench BENCH_NAME=BenchmarkFoo PACKAGES=./internal/x > after.txt
benchstat before.txt after.txt
```

Install benchstat once with `make tools` (see `go-third-party-tools`), or pin it in `go.mod` and run `go tool benchstat`. Each row shows `value ± spread` per file and, for the second file, the change with its p-value; `~ (p=0.457 n=6)` means no statistically significant difference. Use `-count=10` or more.

## Profiles

Three capture routes:

1. **Web apps:** import `_ "net/http/pprof"`. It registers `/debug/pprof/*` on `http.DefaultServeMux` (with a custom mux, register the handlers yourself). Never expose it publicly.
2. **Other programs:** `runtime/pprof` - `pprof.StartCPUProfile()` and `pprof.WriteHeapProfile()`.
3. **Benchmarks and tests:** `make profile PROFILE_KIND=cpu BENCH_NAME=BenchmarkFoo PACKAGE=./internal/x`. `PROFILE_KIND` is `cpu`, `mem`, `block` or `mutex` and maps to `-cpuprofile`, `-memprofile`, `-blockprofile`, `-mutexprofile`. `BENCH_NAME` is an exact benchmark name, checked with `go test -list` before running. Profile flags leave a `<package>.test` binary in the current directory; the target passes `-o` so it lands in the scratch directory instead, and deletes the previous profile first so a failed run never leaves a stale one behind.

View (hand these to the user; `make profile` prints the exact path, `/tmp/go-tools/<project directory name>/<kind>.out`, shown below for a project directory named `web`):

| Goal | Command |
|---|---|
| Browser UI (graph, flame graph, top and source views under VIEW) | `go tool pprof -http=:5000 /tmp/go-tools/web/cpu.out` |
| Hide nodes under 10% of samples (CPU) | `go tool pprof --nodefraction=0.1 -http=:5000 /tmp/go-tools/web/cpu.out` |
| Fetch a 30s CPU profile from a running app and open it | `go tool pprof -http=:5000 'http://localhost:4000/debug/pprof/profile?seconds=30'` (quote it: `?` is a shell glob) |

Wide flame-graph boxes are the hot spots. A representative production CPU profile can feed PGO: see `go-build-binaries`.

## Execution tracing

Use when profiles cannot explain why: goroutines blocked, no progress, slow requests, scheduler, GC and syscall interplay.

- Capture: `make trace BENCH_NAME=BenchmarkFoo PACKAGE=./internal/x`, then give the user the `go tool trace /tmp/go-tools/<project directory name>/trace.out` command it prints.
- Other sources: `/debug/pprof/trace` via `net/http/pprof`, or `runtime/trace` in a running program. Keep captures short; traces grow fast.

## Race detection

- Tests: `make test-race`.
- Binaries: `make build-race PACKAGE=./cmd/web OUTPUT=/tmp/go-tools/web-race`. Much higher CPU and memory use; not for normal production. Uses: one canary server in a pool, or a local binary hammered by a load tool (`hey`, see `go-testing-tools`).
- Reports go to stderr; redirect with `GORACE="log_path=/tmp/race" /tmp/go-tools/web-race`, which writes `/tmp/race.<pid>`.
- A suspected race you cannot reproduce: try static analysis with `amit-davidson/Chronos`.

## Reporting a Go bug

`go bug` opens a pre-filled GitHub issue (system information and template) in the browser. Use it only for confirmed, unreported problems in the standard library, toolchain or docs.

## Related skills

- `go-via-make` - the make targets
- `go-testing-tools` - test running, load testing
- `go-build-binaries` - PGO builds
