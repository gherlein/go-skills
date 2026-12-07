# Rust deltas (the emx setup)

Reference: `~/h/src/er/emx` (`.goreleaser.yaml`, `Makefile`). Everything else
(nfpms, brews, snapshot, release recipe, README) is the same as the Go
templates.

## Version

`Cargo.toml` `version` is the source of truth; the binary reports it through
`env!("CARGO_PKG_VERSION")`. In the Makefile:

```make
EMX_VERSION = $(shell cargo pkgid -p emx | sed 's/.*[#@]//')
```

## Builds: static musl via cargo-zigbuild, Linux only

```yaml
# Linux only: linking for darwin needs a macOS SDK, which the release host
# does not have. macOS users install with `cargo install --locked <crate>`.
builds:
  - id: emx
    builder: rust
    binary: emx
    command: zigbuild
    flags:
      - --release
      - --package=emx
    targets:
      - x86_64-unknown-linux-musl
      - aarch64-unknown-linux-musl
```

musl's default allocator is slow; emx sets mimalloc as the global allocator for
the static builds.

Archives list `ids: [emx]` and also ship the license files. With a license,
add `license: "MIT OR Apache-2.0"` to nfpms and brews, and package the license
files under `/usr/share/doc/<package>/` with `mode: 0644`.

## prereqs installs the whole toolchain

```make
MUSL_TARGETS := x86_64-unknown-linux-musl aarch64-unknown-linux-musl

prereqs:
	@for tool in rustup cargo python3 go; do \
		command -v $$tool >/dev/null || { echo "$$tool is required and not installed"; exit 1; }; \
	done
	rustup target add $(MUSL_TARGETS)
	@command -v cargo-zigbuild >/dev/null || { \
		echo cargo install --locked cargo-zigbuild; \
		cargo install --locked cargo-zigbuild; \
	}
	@python3 -c 'import ziglang' 2>/dev/null || { \
		echo python3 -m pip install --user --break-system-packages ziglang; \
		python3 -m pip install --user --break-system-packages ziglang; \
	}
	# then the same goreleaser install as release.mk (go is used only for that)
```

`make static` builds the two musl binaries without GoReleaser, for copying to
a host by hand.

## README

The Rust README adds a "Cargo, if you already work in Rust" section
(`cargo install --locked <crate>`, and `--git <repo-url> <crate>` for main;
needs a rustup toolchain recent enough for the edition) in place of the Go
`go install` section, and states that there are no macOS binaries.
