# coil-regex

PCRE2-backed regular expressions for coil. `src/regex.coil` binds libpcre2-8 directly with `extern`; there is no C shim.

## Package layout

| Path | Role |
|------|------|
| `src/regex.coil` | `Regex` class, `RegexError`, free functions |
| `tests/regex.coil` | `coil test` suite |
| `examples/regex_demo.coil` | End-to-end demo |
| `native/Makefile` | Builds `native/libpcre2-8.a` (pinned PCRE2 release) for `coil package --link-static` |

## Test

From this directory (with `coil` on `PATH` or via `cargo run --bin coil` from coil-lang):

```bash
make test
```

`make test` finds libpcre2-8 with `pkg-config` (override with `PCRE2_LIBDIR=…`) and passes its SHA-256 to `--dload-pin pcre2-8=…`.

## See also

- [api.md](api.md) — function reference
- [consume.md](consume.md). Sibling checkout, `spool add`, dload flags
