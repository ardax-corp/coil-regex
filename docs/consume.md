# Consuming coil-regex

Package name is `regex`. Put this package's `src/` on `--root` and `use regex::{…}` resolves here. `extern "libpcre2-8.so.0"` in `src/regex.coil` loads the system libpcre2-8 (dload stem `pcre2-8`; `libpcre2-8.dylib` on macOS). Application code does not call `dload`.

## Sibling checkout

Clone this repo next to your project. coil reads no `coil.toml` and no `coil.lock`: pass `--root ../coil-regex/src` so `use regex` loads `src/regex.coil`.

Install libpcre2-8 (`libpcre2-8-0` / `libpcre2-dev` on Debian/Ubuntu, `pcre2` on Homebrew). Nothing to build here. Grant and pin the library when you run:

```bash
lib=$(pkg-config --variable=libdir libpcre2-8)/libpcre2-8.so.0   # libpcre2-8.dylib on macOS
coil --root ../coil-regex/src \
     --allow-dload pcre2-8 --dload-pin pcre2-8=$(sha256sum "$lib" | cut -d' ' -f1) \
     --ffi-search-path "$(dirname "$lib")" main.coil
```

The pin is checked against the file found on `--ffi-search-path`. `--dload-trusted pcre2-8` instead of the pin lets dload use the system loader's own search, unhashed.

Then:

```coil
use regex::{compile, find_all, Regex};

let re = compile("(\\w+)=(\\d+)", "i")?;
```

Function list, flags, and errors are in [api.md](api.md).

## With spool

```bash
spool add regex --git https://github.com/ardax-corp/coil-regex.git --rev <commit SHA>
```

This repo has no tags, so pin a commit with `--rev`. spool records the dep, writes `coil.lock` (`rev` + `content_hash`), links `.spool/deps/regex`, and passes `--root` for it. Grant the system library in the consumer `coil.toml`:

```toml
[ffi]
search_paths = ["/usr/lib/x86_64-linux-gnu"]   # dirname of libpcre2-8.so.0
allow = ["pcre2-8"]
```

and pin it with a native row under the `regex` package in `coil.lock` (spool passes it as `--dload-pin pcre2-8=SHA256`):

```
[[package.native]]
stem = 'pcre2-8'
sha256 = '<sha256 of libpcre2-8.so.0>'
```

## Link PCRE2 into an executable

An AOT executable can carry PCRE2 itself instead of loading the system libpcre2-8 at run time. `make -C native` builds `native/libpcre2-8.a` from the pinned PCRE2 release tarball (curl, a C compiler and make; MSYS2 MINGW64 on Windows). The `--link-static` stem is the dload stem, `pcre2-8`:

```bash
make -C ../coil-regex/native
coil package --root ../coil-regex/src --allow-dload pcre2-8 --dload-trusted pcre2-8 \
  --link-static pcre2-8=../coil-regex/native/libpcre2-8.a -o app main.coil
```

The interpreter (`coil run`, `coil test`) and JIT builds still load the shared library as above. PCRE2 is BSD-licensed: ship `native/PCRE2-LICENCE.md` with an executable that links it.

## Prebuilt libraries

Every green build of `main` replaces the assets of the [`edge` release](https://github.com/ardax-corp/coil-regex/releases/tag/edge); a `v*` tag gets a release of its own with the same assets. Each covers six targets: `x86_64-unknown-linux-gnu`, `x86_64-unknown-linux-musl`, `aarch64-unknown-linux-gnu`, `aarch64-apple-darwin`, `x86_64-apple-darwin` and `x86_64-pc-windows-gnu`.

| Asset | Holds |
|-------|-------|
| `coil-regex-native-<triple>.tar.gz` | `native/libpcre2-8.a` and `native/PCRE2-LICENCE.md`. Unpack it in a checkout of this repo instead of running `make -C native`. |
| `libpcre2-8-<triple>.a` | The static library alone, for a spool `static_url`. |
| `SHA256SUMS` | The sha256 of every asset. |

With spool, a `[[ffi.native]]` row in the consumer `coil.toml` links the prebuilt archive into native builds. `{target}` is the triple spool builds for, and `static_sha256` pins each target's archive (take the hashes from `SHA256SUMS`):

```toml
[[ffi.native]]
name = "pcre2-8"
package = "regex"
version = "10.49"
static_url = "https://github.com/ardax-corp/coil-regex/releases/download/<tag>/libpcre2-8-{target}.a"
static_sha256 = { x86_64-unknown-linux-gnu = "<sha256>", aarch64-apple-darwin = "<sha256>" }
```

A row with no `path` builds natively only; add `path` (the directory of the system libpcre2-8) to keep `jit` builds and `spool test` working. A target missing from `static_sha256` fails the build and names the target. The `edge` assets are rebuilt on every push to `main`, so their hashes change with them: pin a tagged release, or expect to update the hashes when you move to a newer edge.

## Lifecycle

- Prefer `let re = compile(pat, flags)?;` so `Regex` is dropped when the binding goes out of scope.
- `fn drop()` on `Regex` frees the PCRE2 code and match data. After drop the regex must not be used.
- For long-lived regexes, pin with `gc::root` only if you understand GC ordering. A normal `let` is enough for most code.

## Migrating from virtual `regex`

| Before (coil-lang builtin) | After (coil-regex) |
|----------------------------|---------------------|
| `use regex::{compile, …}` | Same import after adding roots + FFI path |
| `Regex` host handle | `class Regex` with `drop` |
| `RegexError` builtin enum | Userland `enum RegexError` in this package |

No coil `ARCHIVE_VERSION` change is required on the consumer.
