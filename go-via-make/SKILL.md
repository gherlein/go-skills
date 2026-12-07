---
name: go-via-make
description: "Use when a Go task needs go build, go test, go vet, go run or go install and the shell refuses them, or when adding Makefile targets that run one test, benchmarks, profiles, traces, fuzzing, race detection, coverage or stress runs. Triggers on - Build and test via the Makefile, hook blocks go test, hook blocks go env, make test-one, make bench, make profile, make fuzz, make test-race, make stress, GO ?= go, required variable in a Makefile, overriding recipe for target, dollar sign escaping in make, go-tools.mk."
---

# Running Go Commands Through Make

The user's rule (CLAUDE.md, enforced by a hook): every project has a Makefile and `go build`, `go test`, `go vet`, `go run`, `go install` are never run directly in the shell. They run inside Makefile targets. Every other Go skill in this set refers here instead of repeating the rule.

| Run directly in the shell | Run only through a make target |
|---|---|
| `go mod`, `go work`, `go get`, `go list`, `go clean`, `go doc`, `go fix`, `go tool`, `go version`, `go bug`, `gofmt`, installed binaries (`dlv`, `hey`, `benchstat`, `gopls`) | `go build`, `go test`, `go vet`, `go run`, `go install` |

- Versioned toolchains (`go1.26.0 ...`) follow the same split: pass `GO=go1.26.0` to make instead of calling `go1.26.0 test`.
- `go env NAME` is a read-only query, but some environments install a hook that refuses shell commands mentioning `env`, including `go env GOPATH`. If `go env` is refused, ask the user to run it as `! go env GOPATH` and read the output.

## The fragment

Save as `go-tools.mk` in the project root. Put `GO ?= go` at the top of the project Makefile and `include go-tools.mk` at its END, so the first target (the default goal) stays the project's own. Always run these targets from the project root or with `make -C <project root>`: the include path and every `./...` are relative to it.

**Check for name clashes before including it.** The fragment uses plain target and variable names, so a project that already defines one of them is silently changed: make keeps the fragment's recipe for a duplicate target (printing only `warning: overriding recipe for target`), and a project variable such as `PACKAGES := ./sub` narrows every fragment target. Run this in the project root:

```sh
grep -n -E '^[[:space:]]*(test-one|test-race|cover-percent|cover|bench|profile|trace|fuzz|stress|build-race|require|require_listed)[[:space:]]*:|^[[:space:]]*(PACKAGES|PACKAGE|TEST_NAME|SUBTEST_NAME|TEST_COUNT|BENCH_NAME|BENCH_COUNT|FUZZ_NAME|FUZZ_TIME|STRESS_PROCESSES|STRESS_COUNT|SCRATCH_DIR|PROFILE_KIND|PROFILE_KINDS|OUTPUT|require|require_listed)[[:space:]]*[:?+!]?=' Makefile *.mk
```

No output means no clash. Any output: stop and ask the user which side to rename; do not include the fragment until they decide.

```make
# Go commands run through make because running go build/test/vet/run/install
# directly in the shell is blocked in this environment.
# Include this file at the END of the project Makefile so that it does not
# become the default goal:   include go-tools.mk
# Always invoke from the project root or with make -C <project root>.
GO ?= go

# Stop before running anything when a required variable is unset, instead of
# silently running a different command
require = $(if $($(1)),,$(error $(1) is required, for example: make $@ $(1)=...))

# go test exits 0 when a pattern matches nothing, so confirm the top-level
# test, benchmark or fuzz target exists before running it
require_listed = $(GO) test -list='^$(1)$$' $(2) | grep -qxF '$(1)' || { echo "$(1) not found in $(2)" >&2; exit 1; }

PACKAGES         ?= ./...
TEST_COUNT       ?= 1
BENCH_COUNT      ?= 10
FUZZ_TIME        ?= 30s
STRESS_PROCESSES ?= 4
STRESS_COUNT     ?= 200
SCRATCH_DIR      ?= /tmp/go-tools/$(notdir $(CURDIR))
PROFILE_KINDS    := cpu mem block mutex

.PHONY: test-one test-race cover-percent cover bench profile trace fuzz stress build-race

## test-one: run one test, and optionally one subtest (TEST_COUNT repeats it serially)
test-one:
	$(call require,TEST_NAME)
	$(call require_listed,$(TEST_NAME),$(PACKAGES))
	$(GO) test -v -count=$(TEST_COUNT) -run='^$(TEST_NAME)$$$(if $(SUBTEST_NAME),/^$(SUBTEST_NAME)$$)' $(PACKAGES)

## test-race: run all tests with the race detector, bypassing the result cache
test-race:
	$(GO) test -race -count=1 $(PACKAGES)

## cover-percent: print the coverage percentage of each package
cover-percent:
	$(GO) test -cover $(PACKAGES)

## cover: print per-function coverage (profile is written to SCRATCH_DIR/cover.out)
cover:
	mkdir -p $(SCRATCH_DIR)
	$(GO) test -covermode=atomic -coverprofile=$(SCRATCH_DIR)/cover.out $(PACKAGES)
	$(GO) tool cover -func=$(SCRATCH_DIR)/cover.out

## bench: run benchmarks (BENCH_NAME optional, default all); use make -s and redirect stdout to compare runs
bench:
	$(if $(BENCH_NAME),$(call require_listed,$(BENCH_NAME),$(PACKAGES)))
	$(GO) test -run='^$$' -bench='$(if $(BENCH_NAME),^$(BENCH_NAME)$$,.)' -benchmem -count=$(BENCH_COUNT) $(PACKAGES)

## profile: profile one benchmark in one package (PROFILE_KIND is cpu, mem, block or mutex)
profile:
	$(call require,PROFILE_KIND)
	$(call require,BENCH_NAME)
	$(call require,PACKAGE)
	$(if $(filter $(PROFILE_KIND),$(PROFILE_KINDS)),,$(error PROFILE_KIND must be one of: $(PROFILE_KINDS)))
	$(call require_listed,$(BENCH_NAME),$(PACKAGE))
	mkdir -p $(SCRATCH_DIR)
	rm -f $(SCRATCH_DIR)/$(PROFILE_KIND).out
	$(GO) test -run='^$$' -bench='^$(BENCH_NAME)$$' -o=$(SCRATCH_DIR)/bench.test -$(PROFILE_KIND)profile=$(SCRATCH_DIR)/$(PROFILE_KIND).out $(PACKAGE)
	@echo "view with: $(GO) tool pprof -http=:5000 $(SCRATCH_DIR)/$(PROFILE_KIND).out"

## trace: record an execution trace of one benchmark in one package
trace:
	$(call require,BENCH_NAME)
	$(call require,PACKAGE)
	$(call require_listed,$(BENCH_NAME),$(PACKAGE))
	mkdir -p $(SCRATCH_DIR)
	rm -f $(SCRATCH_DIR)/trace.out
	$(GO) test -run='^$$' -bench='^$(BENCH_NAME)$$' -o=$(SCRATCH_DIR)/bench.test -trace=$(SCRATCH_DIR)/trace.out $(PACKAGE)
	@echo "view with: $(GO) tool trace $(SCRATCH_DIR)/trace.out"

## fuzz: fuzz one target in one package for FUZZ_TIME
fuzz:
	$(call require,FUZZ_NAME)
	$(call require,PACKAGE)
	$(call require_listed,$(FUZZ_NAME),$(PACKAGE))
	$(GO) test -run='^$$' -fuzz='^$(FUZZ_NAME)$$' -fuzztime=$(FUZZ_TIME) $(PACKAGE)

## stress: rerun one test STRESS_COUNT times in parallel processes, from the package directory
stress:
	$(call require,TEST_NAME)
	$(call require,PACKAGE)
	$(if $(filter /%,$(SCRATCH_DIR)),,$(error SCRATCH_DIR must be an absolute path))
	$(call require_listed,$(TEST_NAME),$(PACKAGE))
	mkdir -p $(SCRATCH_DIR)
	$(GO) test -c -o=$(SCRATCH_DIR)/stress.test $(PACKAGE)
	cd $(PACKAGE) && $(GO) run golang.org/x/tools/cmd/stress@latest -p=$(STRESS_PROCESSES) -count=$(STRESS_COUNT) $(SCRATCH_DIR)/stress.test -test.run='^$(TEST_NAME)$$'

## build-race: build a race-detector binary; never use it as the default build
build-race:
	$(call require,PACKAGE)
	$(call require,OUTPUT)
	$(GO) build -race -o=$(OUTPUT) $(PACKAGE)
```

## Invocations

| Goal | Command |
|---|---|
| One test | `make test-one TEST_NAME=TestFooBar PACKAGES=./internal/db` |
| One subtest | `make test-one TEST_NAME=TestFooBar SUBTEST_NAME=Baz PACKAGES=.` |
| Repeat serially (flaky hunt) | `make test-one TEST_NAME=TestFooBar TEST_COUNT=500 PACKAGES=.` |
| Race detector | `make test-race` |
| Coverage percent per package | `make cover-percent` |
| Coverage by function | `make cover` |
| Benchmarks, saved for comparison | `make -s bench BENCH_COUNT=10 > before.txt` |
| One benchmark's CPU profile | `make profile PROFILE_KIND=cpu BENCH_NAME=BenchmarkFoo PACKAGE=./internal/x` |
| Execution trace | `make trace BENCH_NAME=BenchmarkFoo PACKAGE=./internal/x` |
| Fuzz 30 seconds | `make fuzz FUZZ_NAME=FuzzSlugify PACKAGE=./cmd/web FUZZ_TIME=30s` |
| Parallel stress, 200 runs | `make stress TEST_NAME=TestFooBar PACKAGE=./internal/x` |
| Race-detector binary | `make build-race PACKAGE=./cmd/web OUTPUT=/tmp/go-tools/web-race` |
| Another Go version | `GOTOOLCHAIN=local make run-tests GO=go1.26.0` |

Behavior that is easy to get wrong:

- `TEST_NAME`, `BENCH_NAME` and `FUZZ_NAME` are top-level Go identifiers matched exactly. The target first checks the name with `go test -list` and fails with `<name> not found in <packages>`, because `go test` itself exits 0 when nothing matches.
- `SUBTEST_NAME` is a regular expression and cannot be pre-checked. Go turns spaces in subtest names into underscores; escape `.`, `+`, `(`, `)`, `[`, `]`, `*`, `?` with a backslash; quotes are not allowed. Confirm in the `-v` output that the subtest actually ran.
- `PACKAGE` (single) is required by `profile`, `trace`, `fuzz`, `stress`: Go refuses profile flags and `-fuzz` across several packages (`cannot use -fuzz flag with multiple packages`). `PACKAGES` (list, default `./...`) is for the others.
- A missing required variable stops make with a message instead of running something else.
- `SCRATCH_DIR` defaults to `/tmp/go-tools/<project directory name>`, and `profile`/`trace` delete their output file first, so a printed viewer command never opens a stale file from another run.
- `stress` runs the test binary from the package directory, so tests that read `testdata/` behave as under `go test`; it stops after `STRESS_COUNT` runs.
- `fuzz` is bounded by `FUZZ_TIME`. The `go tool pprof`, `go tool trace` and `go tool cover -html` viewers serve HTTP or open a browser: print the command for the user instead of running it.

## Escaping `$` in make

- Make consumes a `$` that is followed by any character: `^A$/^B$` reaches the shell as `^A^B$`, and `-fuzz=^F$ -fuzztime=30s` as `-fuzz=^F-fuzztime=30s`. Only a `$` at the very end of the value survives.
- So in recipes and in any command-line value, write every literal `$` as `$$`, and single-quote command-line values (inside double quotes the shell turns `$$` into its process ID).
- A shell `$(...)` in a recipe is a make variable reference unless doubled. `test -z "$(gofmt -l .)"` in a Makefile always passes; see `go-code-quality` for the working gofmt gate.

## Related skills

- CLAUDE.md - every project Makefile has `build`, `test`, `clean`, `run-tests`, and running `make` with no target prints the target list
- `go-testing-tools`, `go-diagnostics`, `go-build-binaries` - what to run with these targets
