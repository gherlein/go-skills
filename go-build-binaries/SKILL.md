---
name: go-build-binaries
description: "Use when building, cross-compiling, stamping, shrinking, or inspecting Go binaries, or checking build reproducibility. Triggers on - go build -o, build cache, stale cgo build, C library change not picked up, go build -a, go clean -cache, -v, -x, GOOS, GOARCH, GOARM, cross-compile for arm64, armv7, Raspberry Pi, linux, windows, go tool dist list, -ldflags -X version stamping, -ldflags -s, strip binary, smaller binary, upx, go tool buildid, go version -m, which deps/commit is this binary built from, reproducible builds, -trimpath, go mod verify, -pgo, default.pgo."
---

# Building and Inspecting Go Binaries

`go build` runs only through make targets (see `go-via-make`); `go tool ...`, `go version -m`, `go clean`, `go mod verify` run directly.

## Build pipeline

```make
GO      ?= go
VERSION ?= $(shell git describe --tags --always --dirty)

## build: verify dependencies, then build ./cmd/web
.PHONY: build
build:
	$(GO) mod verify
	$(GO) build -trimpath -ldflags='-s -X main.version=$(VERSION)' -o=./bin/web ./cmd/web
```

- `go mod verify` first: confirms the module cache is unmodified since download, so the build uses the dependencies you think it does. It never checks `vendor/` (vendored repos need the `vendor-check` target in `go-code-quality`), and it needs the modules in the cache or the network, so it fails offline with an empty cache.
- Add `bin/` to `.gitignore`: an untracked binary in the tree makes every later build record `vcs.modified=true`.
- `-o=<path>` sets the output directory and name. Building a non-`main` package produces no binary; the result only lands in the build cache.
- `-X main.version=...` stamps a package-level `string` variable at link time (non-main packages need the full import path).

## Build cache

- Location: `go env GOCACHE`. Reused automatically.
- cgo gotcha: the cache does not detect changes to external C libraries. After changing one, build with `-a` (rebuild everything) or purge with `go clean -cache`.
- To see what the build does: `-v` prints package names, `-x` prints every command. Combine with `-a`, otherwise cached packages print nothing.

## Cross-compilation

Check the target first: `uname -m` on the device prints `aarch64` (use arm64), `armv7l` (arm, GOARM=7) or `armv6l` (arm, GOARM=6). The pairs Go supports are listed by `go tool dist list`.

```make
.PHONY: build-linux-amd64 build-linux-arm64 build-linux-armv7 build-linux-armv6 build-windows-amd64

build-linux-amd64:
	GOOS=linux GOARCH=amd64 $(GO) build -trimpath -ldflags='-s -X main.version=$(VERSION)' -o=./bin/linux_amd64/web ./cmd/web

# 64-bit Raspberry Pi OS and other aarch64 boards
build-linux-arm64:
	GOOS=linux GOARCH=arm64 $(GO) build -trimpath -ldflags='-s -X main.version=$(VERSION)' -o=./bin/linux_arm64/web ./cmd/web

# 32-bit Raspberry Pi OS and other armv7l boards
build-linux-armv7:
	GOOS=linux GOARCH=arm GOARM=7 $(GO) build -trimpath -ldflags='-s -X main.version=$(VERSION)' -o=./bin/linux_armv7/web ./cmd/web

# Raspberry Pi Zero and Pi 1 (ARMv6)
build-linux-armv6:
	GOOS=linux GOARCH=arm GOARM=6 $(GO) build -trimpath -ldflags='-s -X main.version=$(VERSION)' -o=./bin/linux_armv6/web ./cmd/web

build-windows-amd64:
	GOOS=windows GOARCH=amd64 $(GO) build -trimpath -ldflags='-s -X main.version=$(VERSION)' -o=./bin/windows_amd64/web.exe ./cmd/web
```

- Confirm the result: `file ./bin/linux_arm64/web` reports `ARM aarch64`; `file` on the armv7 build reports `ARM, EABI5`; `go version -m` on either shows `GOARCH` and `GOARM` (and `GOARM64=v8.0` for arm64).
- Pure-Go cross builds need nothing else. Code that uses cgo needs a C cross-compiler chosen with `CC`, for example `CGO_ENABLED=1 CC=aarch64-linux-gnu-gcc` (Debian and Ubuntu package `gcc-aarch64-linux-gnu`) or `CC=arm-linux-gnueabihf-gcc` (package `gcc-arm-linux-gnueabihf`). Otherwise build with `CGO_ENABLED=0`.

## Compiler and linker flags

- Full lists: `go tool compile -help` (`-gcflags`) and `go tool link -help` (`-ldflags`).
- Shrink by about 25%: `-ldflags="-s"` strips the symbol table and DWARF debug information, so debuggers lose symbols. Further compression: `upx` (not Go specific).

## Profile-guided optimization

- Pass a profile: `$(GO) build -pgo=/tmp/cpuprofile.out ./cmd/web` in a make target, or
- save the profile as `default.pgo` in the `main` package directory (for example `cmd/web/default.pgo`) and commit it: the default `-pgo=auto` uses it with no flag.
- Workflow: collect a representative production CPU profile, build the next release with it, refresh it periodically. How to capture one: `go-diagnostics`.

## Inspecting a binary

| Question | Command |
|---|---|
| Go version, main module, every dependency and hash, build flags, `vcs.revision`, `vcs.time`, `vcs.modified` (dirty tree) | `go version -m /tmp/foo` |
| Build fingerprint (inputs and output) | `go tool buildid /tmp/foo` |
| Are two builds identical? | Byte for byte: `sha256sum a b`. Go's view: compare `go tool buildid` of both; identical builds give identical IDs, and differing IDs mean an input (code, toolchain, flags, paths) changed |

Reproducible builds need the same toolchain, the same flags, `-trimpath` (removes local filesystem paths), and a version stamp that does not vary: a `git describe --dirty` stamp differs between clean and dirty trees by design.

With `-trimpath`, `go version -m` shows `-trimpath=true` but omits the `-ldflags` line, so the stamped version is not visible there; print it from the binary itself (a `-version` flag).

## Race-enabled builds

`make build-race` (see `go-via-make`) builds with `-race`: much more CPU and memory, never the default production build. Canary use and `GORACE`: `go-diagnostics`.

## Related skills

- `go-via-make` - the make rules
- `go-dependency-management` - module cache, toolchain versions
- `release-go-homebrew` - releases with GoReleaser
