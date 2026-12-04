# ticktessly's Termux Repository

Custom APT repository for Termux with packages not available in the official repos.

## Quick Install

```bash
curl -sL https://ticktessly.github.io/termux-repo/install.sh | bash
```

## Packages

| Package | Description | Arch |
|---------|-------------|------|
| `curl-cffi` | Browser TLS impersonation for Python (yt-dlp --impersonate) | all |
| `agentty` | Blazing-fast AI pair programmer, native Bionic build | aarch64 |
| `muse-code` | Meta's Muse Code AI agent with session/MCP tools | aarch64 |
| `opencode` | AI-powered coding assistant (v2, no proot) | aarch64 |
| `antigravity-cli` | Google Antigravity CLI | aarch64 |
| `oh-my-pi` | Oh-My-Pi plugin manager for Pi | aarch64 |
| `copilot-cli` | GitHub Copilot CLI (unofficial, glibc bridge, no proot) | aarch64 |
| `kilo-code` | Kilo Code CLI AI coding agent (glibc bridge, no proot) | aarch64 |

This repository builds **aarch64** packages only. x86_64 devices can use the
upstream builds of these tools directly, so no x86_64 debs are published here.

## Documentation & Guides

- [**DNS Forwarding & Caching Guide (DNS_FORWARDING.md)**](DNS_FORWARDING.md): Running AdGuard Home and dnsmasq on unrooted/rooted Android with client configuration for local and LAN devices.
- [**Package Research & Architecture (PACKAGE_RESEARCH.md)**](PACKAGE_RESEARCH.md): Technical teardown of VA39 patching, Bun seccomp SIGSYS workarounds, and evaluations for future packages.

## opencode v2 packaging notes

`opencode` ships as an upstream glibc Linux binary plus a small
preload shim.

Runtime dependencies (v2): `glibc-repo`, `glibc`, `ripgrep`, `jq`, `nodejs-lts`
(for local MCP servers). No `proot`. Build-time dependency: a glibc-targeting C
compiler for the shim (`gcc-glibc` on Termux, `gcc-aarch64-linux-gnu` on a build
host); `build.sh` refuses to compile it with Termux's bionic gcc (verified via a
`libc.so.6` linkage check).

Why a shim is needed: v2 runs a background service that the client starts by
re-executing `[process.execPath, "serve", ...]`. Under an explicit glibc-loader
invocation `execPath` is the *loader*, so the spawn degrades to
`ld-linux "serve" ...` and dies with exit 127 (`serve: error while loading shared
libraries`). `--standalone` fails the same way. Verified with `strace` on-device.

Why not `patchelf` the interpreter instead: Bun single-executable bundles locate
their embedded payload via internal offsets (same reason the binary must never be
stripped). Rewriting program headers with `patchelf --set-interpreter/--set-rpath`
corrupts that layout — the patched binary segfaults immediately, while the
untouched binary runs. Only byte-identical, in-place edits are safe, and no
writable short absolute path exists on Android for an INTERP symlink, so the
loader-invocation + shim route is used instead.

Shim design (`packages/opencode/helper/execshim.c`): intercepts `execve`,
`execvpe`, `posix_spawn`, `posix_spawnp`; rewrites only loader+`"serve"` spawns
to `[loader, $OPENCODE_BIN, serve, ...]`; everything else passes through. Child
hygiene matters because the preload is inherited: a constructor unsets
`LD_PRELOAD` before the runtime snapshots its environment, and rewritten spawns
get an `LD_PRELOAD`-free envp — verified via `/proc/<serve-pid>/environ`, so
bionic shell tools and MCP servers start cleanly. The wrapper (`helper/opencode.sh`)
also unsets Termux's `termux-exec` preload (incompatible with glibc processes),
sets `SSL_CERT_FILE`, and exports `OPENCODE_DISABLE_AUTOUPDATE=1` so upstream
self-update can never replace the packaged install.

v1 needed a `faccessat2`→`faccessat` opcode patch plus `proot` because its Bun
runtime hard-coded syscall 439 (SIGSYS on Android seccomp). The v2 binary contains
zero `faccessat2` references (opcode scan + dynamic symbols use
`faccessat@GLIBC_2.17`), so neither the patch nor `proot` is required. The managed
service shuts down with the TUI under normal quit; after a kill, stop leftovers
with `opencode service stop` (or `pkill -f 'opencode.*serve'`).

## kilo-code packaging notes

`kilo-code` ships the upstream [Kilo Code CLI](https://github.com/Kilo-Org/kilocode)
(opencode fork, Bun single-executable, MIT-licensed, redistributed) plus its
`console/`, `tree-sitter/`, `licenses/` assets and sandbox helpers in the deb,
installed under `$PREFIX/lib/kilo-code/`. like opencode v2, it runs through the
glibc loader with the same exec-spawn shim approach (`execshim.so` rewrites the
daemon's `[execPath, "serve", ...]` self-re-exec to `[loader, $KILO_BIN, serve, ...]`;
no proot). The `kilo`/`kilocode` wrapper unsets Termux's `LD_PRELOAD`/bionic
preload pointers, exports `KILO_DISABLE_AUTOUPDATE=1` (updates come from APT,
never `kilo upgrade`) and points `KILO_TREE_SITTER_WASM_DIR`/`KILO_CONSOLE_ASSET_DIR`
at the packaged assets (Bun can't locate them next to the loader's execPath).

Known caveats: `kilo daemon start` may exceed its internal 10 s startup timeout on
first run (retry, or set `KILO_NO_DAEMON=1` to use an embedded server); bundled
`bwrap` sandboxing is not validated on unrooted Android.

## Notes

- **opencode** (v2), **antigravity-cli**, **oh-my-pi**, and **kilo-code** require `glibc-repo` and `glibc`. Install with `pkg install glibc-repo`.
- **copilot-cli** also requires `glibc-repo`/`glibc`. It downloads the official ~180 MB glibc binary from GitHub releases and checksum-verifies it at install time (it is not redistributed). Self-update is disabled; authenticate with `COPILOT_GITHUB_TOKEN` or `copilot login --device-code`.
- **kilo-code** bundles the upstream MIT-licensed binary and assets; updates come from APT (`kilo upgrade` is disabled).
- **muse-code** requires `proot` for syscall emulation.

## Adding Packages

Each package lives in `packages/<name>/` with either:
- `DEBIAN/control` + `DEBIAN/postinst` (for simple npm/meta packages)
- `build.sh` (for packages that download prebuilt binaries)

## CI

GitHub Actions builds all packages weekly and deploys to GitHub Pages. Push to `main` to trigger a build.

Every weekly run resolves the **latest upstream version** for each package
before building (`scripts/resolve-versions.sh`): PyPI (curl-cffi), GitHub
releases (oh-my-pi, copilot-cli, curl-cffi wheels),
Meta's Muse channel manifest (version + sha256), and an upward probe
of the opencode.ai CDN (no version feed is published for opencode v2).
The resolved versions are compared with the published `gh-pages` package
index first; if none changed, the build and deployment are skipped. Otherwise,
the versions are stamped into each package so `apt upgrade` picks up the
newest release of every tool.

## Uninstall

```bash
curl -sL https://ticktessly.github.io/termux-repo/uninstall.sh | bash
```
