---
name: go-testing-tools
description: "Use when running Go tests beyond the project's plain test target - selecting one test or subtest, bypassing the cache, race detection, coverage reports, fuzzing, repeating flaky tests, or load testing an HTTP endpoint. Triggers on - go test -run regex, subtest, (cached), -count=1, go clean -testcache, -race, -failfast, -buildvcs, gotestsum, -cover, -coverprofile, go tool cover -html, -covermode=atomic, fuzz test, -fuzz, -fuzztime, testdata/fuzz, flaky test, intermittent failure, stress, go test -c, hey, load test, vegeta, k6."
---

# Go Testing Tools

`go test` runs only through make targets: see `go-via-make` for the targets used below and for the `$` escaping rule. The `go test` arguments in the tables are what those targets (or a project-specific target) pass.

## Running and selecting

| Goal | Make target | `go test` arguments |
|---|---|---|
| Everything | `make run-tests` (the project's own) | `./...` |
| One test | `make test-one TEST_NAME=TestFooBar PACKAGES=.` | `-v -run=^TestFooBar$ .` |
| One subtest | `make test-one TEST_NAME=TestFooBar SUBTEST_NAME=Baz PACKAGES=.` | `-v -run=^TestFooBar$/^Baz$ .` |
| Tests by prefix | project-specific target | `-v -run=^TestFoo .` |
| Race detector (concurrent or `t.Parallel` tests) | `make test-race` | `-race ./...` |
| Tests reading VCS info from `debug.BuildInfo` | project-specific target | `-buildvcs ./...` |
| Stop a package after its first failure | project-specific target | `-failfast ./...` (other packages still run) |
| Bypass the result cache | `test-one` and `test-race` already pass `-count=1` | `-count=1 ./...` |

- `TEST_NAME` is an exact top-level test name: the target checks it with `go test -list` and fails on a typo, because `go test -run` exits 0 when nothing matches. `SUBTEST_NAME` is a regular expression (spaces become underscores, escape metacharacters); confirm in the `-v` output that it ran.
- Results are cached per package and shown as `(cached)`. Expire all: `go clean -testcache` (runs directly). The cache lives in `GOCACHE`.
- Nicer output: `gotestsum` (`github.com/gotestyourself/gotestsum`) wraps `go test`.

## Coverage

| Goal | Command |
|---|---|
| Percent per package | `make cover-percent` |
| Per-function table | `make cover` (writes the profile to `/tmp/go-tools/<project directory name>/cover.out`) |
| Browser view (green covered, red not) | after `make cover`, hand the user `go tool cover -html=/tmp/go-tools/<project directory name>/cover.out` |
| Hit counts (shade = frequency) | `make cover` uses `-covermode=atomic` (concurrency-safe counts, the default when `-race` is set); `-covermode=count` is cheaper in a project-specific target |

## Repeating tests (flaky or intermittent)

- Serial: `make test-one TEST_NAME=TestFooBar TEST_COUNT=500 PACKAGES=.` - repetitions never overlap, even with `t.Parallel()`.
- Parallel processes: `make stress TEST_NAME=TestFooBar PACKAGE=./internal/x` builds the test binary (`go test -c`) and runs `golang.org/x/tools/cmd/stress` on it from the package directory, so `testdata/` resolves as under `go test`. `STRESS_PROCESSES` (default 4) caps parallel processes and `STRESS_COUNT` (default 200) stops it after that many runs; flags for the test binary take the `-test.` prefix.

## Fuzzing (Go 1.18+)

```go
func FuzzSlugify(f *testing.F) {
    f.Add("Hello World")
    f.Add(" Hello World ")
    f.Fuzz(func(t *testing.T, input string) {
        slug := Slugify(input)
        if strings.ContainsAny(slug, " \t\n\r") {
            t.Errorf("slug contains whitespace: %q", slug)
        }
    })
}
```

- `f.Add` seeds the corpus. A plain test run executes only the seeds - no fuzzing.
- Fuzz: `make fuzz FUZZ_NAME=FuzzSlugify PACKAGE=./cmd/web FUZZ_TIME=30s`. Without a time limit (`-fuzztime`) it runs until failure or Ctrl+C; stop when "new interesting" plateaus.
- `-fuzz` must match exactly one fuzz test (else `-fuzz matches more than one fuzz test`) and the package argument must be a single package. `./...` fails with `cannot use -fuzz flag with multiple packages` even when only one package contains a fuzz test.
- A failing input is written to `testdata/fuzz/FuzzSlugify/<hash>` in the package and replayed by every later test run as a regression seed - commit it.

## Load testing HTTP

- Install once (`go install github.com/rakyll/hey@latest`, see `go-third-party-tools`), then run it directly: `hey -n 10000 -c 100 http://localhost:5051`. `-n` is total requests, `-c` concurrency; it reports requests per second, latency distribution and status-code counts; `hey -help` lists the rest.
- Richer: `tsenart/vegeta`, `grafana/k6` (scenarios in JavaScript).
- To hunt races under load, aim the load tool at a race-detector binary (`make build-race`, see `go-diagnostics`).

## Related skills

- `go-via-make` - the make targets and escaping rules
- `test-as-guardrails` - what to test
- `go-diagnostics` - benchmarks, profiles, traces
