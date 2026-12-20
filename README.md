> **Archived.** These skills now live in [`go/`](https://github.com/gherlein/skills/tree/main/go) in [gherlein/skills](https://github.com/gherlein/skills).

# go-skills

Go toolchain skills: building, testing, diagnostics, linting, dependencies, releases and USB.

Part of a set split out of [gherlein-bare-skills](https://github.com/gherlein/gherlein-bare-skills). Sibling repos: go-skills, rust-skills, quality-skills, workflow-skills, repo-skills, design-skills, automation-skills.

Disclaimer: This works for me -- that's the entire guarantee. Built with AI in the loop. Use at your own risk, fork freely.

## Skills

| Skill | Description |
|---|---|
| `go-dev-tooling` | Use when doing day-to-day Go development tasks - reading docs, formatting, tidying go.mod, debugging, modernizing, refactoring, live reloading, or wiring gopls into an editor or AI assistant. |
| `go-build-binaries` | Use when building, cross-compiling, stamping, shrinking, or inspecting Go binaries, or checking build reproducibility. |
| `go-testing-tools` | Use when running Go tests beyond the project's plain test target - selecting one test or subtest, bypassing the cache, race detection, coverage reports, fuzzing, repeating flaky tests, or load testing an HTTP endpoint. |
| `go-diagnostics` | Use when measuring or diagnosing Go runtime behavior with the standard tools - running and comparing benchmarks, capturing CPU/heap/block/mutex profiles, reading pprof flame graphs, execution tracing, race detection in tests or deployed binaries, or filing a Go bug. |
| `go-code-quality` | Use when auditing Go code quality, security, or correctness, choosing which Go linters/analyzers to run, pinning linter versions, or building a Makefile audit target or CI lint step. |
| `go-dependency-management` | Use when managing Go versions or module dependencies - installing a second Go version, toolchain auto-download surprises, upgrading deps, using a local fork, developing two modules together, explaining why a module is required, or clearing/verifying the module cache. |
| `go-third-party-tools` | Use when choosing how to install, pin, or invoke a Go-written tool (govulncheck, staticcheck, deadcode, air, benchstat, stress, gopls, dlv) in a Go project. |
| `go-via-make` | Use when a Go task needs go build, go test, go vet, go run or go install and the shell refuses them, or when adding Makefile targets that run one test, benchmarks, profiles, traces, fuzzing, race detection, coverage or stress runs. |
| `go-releases-howto` | Use when setting up, rehearsing or performing a release of a Go (or Rust) command-line tool: GitHub Releases tarballs, Debian .deb packages, and a Homebrew formula in gherlein/homebrew-tap, built by GoReleaser through make prereqs, make snapshot, make deb and make release. |
| `go-usb` | Go USB device development with gousb, karalabe/usb, serial ports, HID, udev rules, and troubleshooting. |

## Install

Each skill is a folder with a `SKILL.md`. Copy a folder into your agent's skills directory (e.g. `~/.claude/skills`), or add this repo as a store for [sm](https://github.com/gherlein/sm) and run `sm sync`.

Some skills refer to skills in the sibling repos by name; they work best installed together. Read a skill before installing it -- several assume a Makefile in every project and Debian/Ubuntu.

## Credits

Most of these skills are adapted from Alex Edwards' [An Overview of Go's Tooling: Version 2](https://www.alexedwards.net/blog/an-overview-of-go-tooling-v2). Its code samples are MIT licensed. See [NOTICE.md](NOTICE.md) for which skills come from which section, and for the upstream license.

## License

MIT unless a skill's folder states otherwise. See [LICENSE](LICENSE). Third-party portions keep their original licenses; see [NOTICE.md](NOTICE.md).
