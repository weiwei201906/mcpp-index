# weiwei201906.lume 0.1.8 and 0.1.9

Lume is a library-only C++23 widget/layout/render framework. The release
archives contain the native `mcpp.toml`, Taitank sources under `taitank-src`,
and two native install trees: Linux OpenGL in `thirdparty/_install` and Windows
MinGW OpenGL in `thirdparty/_install-windows`. The modules-first `build.mcpp`
selects the matching tree with `mcpp::target_os()`.

v0.1.8 fixed callback lifetimes, engine shutdown, macOS surface threading, and
added the mcpp sandbox gate, incremental cache eviction, a reusable CI build
matrix, `mcpplibs.cmdline` runtime flags, and modules-first build.mcpp.

v0.1.9 fixes the L-01..L-13 review items that fit a patch release: disabled
Button hit testing, clip-to-bounds painting, a grow-on-demand text arena with
bounded drop warnings, configurable presentation timeout, Tgfx-parity text
metrics, deterministic coroutine/ring-queue contract violations, and rolling
native payload assets (`native-rolling`).

The descriptor is Form A and names the archive, its SHA-256, the
`weiwei201906` namespace, and the `v<version>` autoupdate pattern. Existing
published versions 0.1.5 and 0.1.7 are preserved alongside 0.1.8 and 0.1.9;
the scan gate rejects any update that removes an existing version.

The index consumer test imports Lume and runs on Linux and Windows (with the
mcpp MinGW GCC toolchain); macOS compiles a no-op. Validation: `mcpp xpkg parse
--all-os` reports Form A and parses OK; each descriptor SHA-256 matches the
release asset. Lume CD runs preflight, a Linux+Windows build/test matrix, and
packs both payloads into the release archive. macOS remains experimental and
needs its own native tree.
