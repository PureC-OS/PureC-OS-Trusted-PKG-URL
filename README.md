# PureC OS package registry

The list of packages that `pkg`, the PureC OS package manager, trusts.

Installed systems point at this repository in `/etc/pkg/pkg.conf`:

    [options]
    Registry = https://github.com/PureC-OS/PureC-OS-Trusted-PKG-URL

`pkg -Sy` downloads `registry.conf` and `repository.conf` from here, checks
their signatures, and `pkg -S NAME` installs a package only if one of them
lists it.

## Files

| File | What it holds |
|---|---|
| `registry.conf` | Official repositories, one GitHub URL per line. Packages come from the assets of their releases. |
| `repository.conf` | Packages stored in this repository: `NAME PATH DESCRIPTION`, the path is relative to the file. A name listed here wins over a release. |
| `keyring.conf` | Keys that may sign: the official key, community keys bound to a repository and package names, revoked keys. Signed by the master keys. |
| `bin/NAME/` | The archive `NAME-VERSION-REL-x86_64.pkg.tar.gz` and its signature `.sig`. |

Both `.conf` files end with `#sig HEX`, the ECDSA signature of everything above
it. The file and its signature travel together, so the five-minute cache of
raw.githubusercontent.com never pairs a new file with an old signature. A file
that does not match its signature is refused.

## Community repositories

`registry.conf` may also list `community https://github.com/OWNER/REPO`. These
repositories are used only on systems with `AllowCommunity = yes`. A community
key in `keyring.conf` is bound to its repository and to the package names it
may sign, and official package names are reserved. To get a repository listed,
send a pull request with the `community` line and a `key` line signed in by the
maintainers; see [CONTRIBUTING.md](CONTRIBUTING.md#community-repositories).

## Packages

The full list with versions, sizes, dependencies and the installed paths of
every program and library is in [SOFTWARE.md](SOFTWARE.md).

| Package | Description |
|---|---|
| `kernel` | The PureC OS kernel and its modules (releases of PureC-OS/PureC-OS) |
| `pkg` | The package manager itself |
| `video-backend` | Display server `videod` and its client library |
| `libgui` | GUI toolkit on top of videod (static library and headers) |
| `userspace` | Desktop: panels, start menu, applications |
| `login` | Graphical login screen |
| `terminal` | Terminal emulator |
| `settings` | System settings |
| `vim` | Vi IMproved text editor |
| `curl` | Command line tool for transferring data with URLs, `pkg` downloads with it |
| `git` | Distributed version control (https through curl and OpenSSL) |
| `netsurf` | NetSurf web browser (https through curl and OpenSSL, JavaScript via Duktape) |
| `notepad` | Text and hex editor with a disassembler and pseudo-C (releases of PureC-OS/PureC-notepad-OS, signed with its own key) |
| `ladybird` | Ladybird web browser, preview: heavy pages may not draw, no sound |
| `qt6` | Qt 6: Core, Gui, Widgets and the PureC OS platform plugin |
| `rust-std` | Rust standard library for the `x86_64-unknown-purec` target |
| `libcxx` | Shared C++ library and unwinder (`libc++`, `libc++abi`, `libunwind`) |
| `icu`, `fontconfig`, `freetype`, `harfbuzz`, `libpng`, `libjpeg-turbo`, `expat`, `brotli`, `zlib` | Shared libraries used by Qt and Ladybird |
| `wolfssl` | wolfSSL TLS library (development files) |
| `tcc` | Tiny C compiler with its runtime and headers |
| `llvm` | LLVM 23: `clang`/`clang++` C and C++ compiler, `ld.lld` linker and `llvm-*` tools |
| `make` | GNU make |
| `lua` | Lua scripting language |
| `micropython` | Python for small systems |
| `python` | Python 3 (CPython, static, with the standard library and `sqlite3`) |
| `sqlite` | SQLite database engine: `sqlite3` shell, static library and headers |

## Testing a change locally

Serve this folder and point a test config at it:

    python3 -m http.server 8099 --bind HOST_IP        # on the build machine

    [options]                                         # /root/pkg.conf on PureC OS
    Architecture = x86_64
    SigLevel = Required
    Registry = http://HOST_IP:8099/registry.conf

    pkg --config /root/pkg.conf -Sy

## Contributing

Packages must be signed and built for PureC OS x86_64. See
[CONTRIBUTING.md](CONTRIBUTING.md) and the issue template. AI agents follow
[AGENTS.md](AGENTS.md) (Claude Code also reads [CLAUDE.md](CLAUDE.md)).

## License

See [LICENSE](LICENSE).
