# Modes, files, projects and the CLI (toolchain 1.36.0)

Contents: [The seven modes](#the-seven-modes) · [The @mode directive](#the-mode-directive) ·
[Entry points and exit status](#entry-points-and-exit-status) ·
[Scripts and modules without a project](#scripts-and-modules-without-a-project) ·
[Projects and the manifest](#projects-and-the-manifest) · [Checking](#checking) ·
[Testing](#testing) · [Building](#building) · [Capabilities](#capabilities) ·
[Which binary on which platform](#which-binary-on-which-platform) ·
[Other commands](#other-commands)

## The seven modes

| Mode | Ext. | Runs as | Entry | Module scope | Notes |
|---|---|---|---|---|---|
| `host.scripted` | `.lpscr` | OS process, interpreted | top-level statements, in order | any statement | default for a file with no directive; `await` allowed at top level |
| `host.dual` | `.loup` | interpreted by `loup run`, or AOT to native/Wasm | `func main()` | declarations and `const`/`let` initializers only | the project scaffold's mode |
| `host.native` | `.lphc` | AOT native (ARC); `loup run` interprets it | `func main()` | as `host.dual` | `unique class` and `asm` allowed; `Any` gives `W_ANY_IN_AOT_MODE` |
| `web.scripted` | `.lpweb` | interpreted in the page by `loup-rt.wasm`; `loup run` on the host | top-level statements | any statement | browser runtime in the Loup source tree (`source/testsites/`), not in a release archive; one entry script per page |
| `web.compiled` | `.lpweb` | AOT Wasm | `func main()` under `loup run` | as `host.dual` | cannot import any stdlib module (`E_COMPILED_IMPORT_SCRIPTED`); `loup build --target browser` writes a bare `.wasm` only |
| `freestanding` | `.lpfree` | bare metal, no runtime | an `@entry` function | declarations | no exceptions, no growable collections; see [freestanding.md](freestanding.md) |
| `portable` | `.loup` | compiled in each importer's mode | none (a library) | declarations, `let` constants | only the portable subset (no heap state, imports only portable modules: `E_PORTABLE_IMPORT`); the stdlib's `core.sensitivity` is one |

Every mode has ARC semantics: classes are reference-counted references;
structs, enums, tuples and collections are values. There is no garbage
collector and no Wasm GC.

How to choose:

- A single-file tool, a quick script, glue code: `host.scripted` (`.lpscr`).
- A multi-file program or library: a project in `host.dual` (`.loup`).
- You need `unique class`, `asm`, `Volatile[T]` or the best native code:
  `host.native` (`.lphc`). `loup build` makes a native binary of a `host.dual`
  project too (see [Building](#building) for the platforms).
- Browser code: `web.scripted` in a `<script type="text/loup">`, run by the
  browser runtime (`loup-rt.wasm` + `loup-web.js` from the Loup source tree),
  with `web.dom`, `web.storage`, `web.js`, `web.components` and `ui.web`. It
  does not report type errors, so check the file with `loup run` first. A
  `web.compiled` module can only be built to a bare `.wasm` file.
- Kernels and firmware: `freestanding` (`.lpfree`).

A script can import `.loup` modules and the other way round; each file is
checked under its own mode.

## The @mode directive

- `@mode(...)` is the first token of the file; only comments (including a
  `#!` shebang) may precede it. A later directive is `E_MODE_POSITION`, a
  second one `E_MODE_DUPLICATE`.
- Always write it (ruling MODE-2), even though a missing directive falls back
  to the project default (`[build] mode` / `[modes]` in the manifest) or to
  the extension's mode.
- The directive decides; the extension is a convention: `.lpscr` scripted,
  `.loup` `host.dual` (or `portable`), `.lphc` native, `.lpweb` web, `.lpfree`
  freestanding. The one hard rule is that a `.loup` file is never a
  freestanding module (ruling EXT-1). The only source extensions are these
  five.
- **Retired and misspelled names are errors.** `@mode(scripted)`,
  `@mode(compiled)`, `@mode(native)` (v1.16 names) and misspellings such as
  `@mode(host_native)` give `E_MODE_UNKNOWN`, which lists the seven names.
  Map `native` → `host.native`, `compiled` → `host.dual` (host) or
  `web.compiled` (browser), `scripted` → `host.scripted`.
- `namespace a.b;` (optional) comes right after the directive.

## Entry points and exit status

```loup
@mode(host.native)

func usage(): int {
    printErr("usage: count WORD...");
    return 2;
}

func main(): int {
    let argv = runtime.args();
    if (argv.len() == 0) {
        println("no words given; counting the demo words");
        println(["alpha", "beta"].len());
        return 0;
    }
    println(argv.len());
    return 0;
}
```

```text
no words given; counting the demo words
2
```

- `main` takes **no parameters** and returns `void` or `int`
  (`E_MAIN_SIGNATURE` otherwise). The `int` is the exit status (low byte).
- Arguments: `runtime.args()` in every hosted mode; `args()` too in scripts.
  `loup run app.loup a b` and `loup run app.loup -- --flag` both pass
  arguments.
- Exit status: `return n` from `main`, or `exit(n)` anywhere. An uncaught
  exception exits 1; a compile error exits 2.
- In a script, the top-level code is the program. `__name__` is `"__main__"`
  in the file that was run, so `if (__name__ == "__main__") { ... }` keeps a
  module's self-test from running when it is imported.
- `async func main(): Task[int]` is accepted by `loup run`, but async runs
  eagerly there, and a native build refuses `async` unless it is built with
  `loup build --runtime libos` (Linux x86-64); prefer a plain `main`.

## Scripts and modules without a project

`loup run` needs no manifest. A script imports files next to it by path:

```text
tools/
├── report.lpscr        # from helpers import (fmt_row);  from lib.stats import (mean);
├── helpers.lpscr       # pub func fmt_row(...)
└── lib/stats.loup      # @mode(host.dual)  pub func mean(...)
```

```sh
loup run tools/report.lpscr data.csv
```

Only `pub` declarations can be imported. Imports resolve from the entry
file's directory; relative forms (`from .sibling import (x);`) also work.

## Projects and the manifest

```sh
loup-bootstrap init demo   # the self-hosted `loup` has no `init`
cd demo
loup run src/main.loup
loup check
loup build                 # native ./demo
```

`loup-bootstrap init demo` creates `demo/demo.lppkg` (the manifest, TOML) and
`demo/src/main.loup` (`@mode(host.dual)`, `func main(): void`). The generated
manifest, shortened (the scaffold also writes empty tables such as
`[dependencies]`, `[modes]`, `[linker]`, `[freestanding]`, `[permissions]`):

```toml
name = "demo"
version = "0.1.0"
loup = "1.20.0"
authors = []

[build]
entry = "src/main.loup"
delivery = "native"
profile = "release"

[test]
pattern = "**/*_test.loup"
parallel = true
timeout = 30
```

- The file is `<name>.lppkg` or `package.lppkg`. Tools search the current
  directory and its parents. `name` and `version` are required, and the
  manifest is checked strictly: an unknown key in `[build]` or
  `[freestanding]`, or a value of the wrong TOML type, is a manifest error.
- `[build]` keys: `entry`, `delivery` (alias `target`: `native` default,
  `cli`, `service`, `browser`, `desktop`, `freestanding`), `profile`
  (`release`/`debug`), `mode` (project default), `arch`, `panic`
  (freestanding: `"halt"` default, `"abort"`, `"custom"`).
- Other tables: `[modes]` (per-file modes), `[dependencies]` /
  `[dev_dependencies]`, `[delivery.X]` (formerly `[target.X]`), `[linker]`
  (`script`, `entry` for freestanding), `[freestanding]`, `[options]`
  (a package's own build options; set them with `--option name=value`),
  `[const_eval]`, `[exports]`, `[permissions]`, `[test]`.
- Dependencies: there is no registry. Path dependencies (`[dependencies]`
  then `libb = { path = "../libb" }`, imported as
  `from libb.greet import (hello);`) resolve in `loup build` and `loup check`,
  but **not** in `loup run src/main.loup` in 1.36.0 (`unresolved package
  import`). `LOUPPATH` (`:`-separated package roots) is the development search
  path.
- The toolchain's own packages (`loup.crypto` in Lite and Full, the Full-only
  packages) live in `<install>/share/loup/packages/`, searched after
  `LOUPPATH` with no configuration.
- Inside `src/`, modules import each other by path from `src/`:
  `from util.text import (shout);` loads `src/util/text.loup`.
- Reserved import roots (`core io data net sync concurrent web ui native lang
  debug structures`, and `loup.`) belong to the standard library; do not name
  your packages after them.

## Checking

```sh
loup check                    # in the project directory (or `loup check <dir>`)
loup check --no-color --format short
loup check --format json      # one JSON object per diagnostic
```

- Project-only: outside a project it fails with
  `error[E-CHECK-MANIFEST]: manifest not found: no .lppkg manifest found in . or any parent directory`.
- It checks `[build] entry` and every module reachable through its imports.
  A file nothing imports is **not** checked: run it with `loup run`, or import
  it.
- Exit status 0 means no errors; warnings do not fail it.
- For freestanding code `check` is the only verification available off
  Linux, and it does not enforce every freestanding rule (see
  [freestanding.md](freestanding.md)).
- The self-hosted `loup check` and `loup-bootstrap check` print the same
  format; the self-hosted one names specific codes where Stage0 says
  `E0001`.

## Testing

A test file is named `*_test.lpscr` (`@mode(host.scripted)`) and contains
argument-less `func test_*(): void` functions that assert with `debug.assert`.
Put it next to the code it tests in `src/` and import that code directly:

```loup,ignore
@mode(host.scripted)

from debug.assert import (expect, expectEq, expectThrows);
from words import (count_words, parse_count);

func test_counts_words(): void {
    expectEq(count_words("a  b c"), 3, "three words");
}

func test_empty_text(): void {
    expect(count_words("") == 0, "no words in empty text");
}

func test_rejects_empty_count(): void {
    expectThrows(func(): void { parse_count(""); }, "empty count throws");
}
```

with `src/words.loup` declaring `pub func count_words(text: string): int` and
`pub func parse_count(text: string): int` (it throws `ValueError` on `""`).
That layout works with both runners. A test under `tests/` must import
`from src.words import (...)` for the self-hosted `loup test` and
`from ..src.words import (...)` for `loup-bootstrap test`. A `host.dual`
`*_test.loup` file does not run under the self-hosted `loup test`
(`E_TOPLEVEL_CONTROL_AOT` from its generated driver).

```sh
loup test                           # every *_test file under the project
loup test --filter words            # only files whose PATH contains "words"
loup test --file add_test.lpscr     # one file, no manifest needed
loup test --strict                  # also fail stale files and an empty run
```

Output of the self-hosted runner, one line per file (exit status 1 when one
fails):

```text
FAIL  ./src/words_test.lpscr  (3 ok, 1 failed, exit 0)
        x test_deliberately_wrong: two words: expected 3, got 2

test: 0 passed, 1 failed, 0 timeout, 0 stale across 1 file(s)
```

and when all pass:

```text
PASS  ./src/words_test.lpscr  (3 ok, 0 failed, exit 0)

test: 1 passed, 0 failed, 0 timeout, 0 stale across 1 file(s)
```

`loup-bootstrap test` (the `loup test` of macOS, Windows and Linux arm64)
prints one line per test (`✓ .../words_test.lpscr::test_counts_words (95ms)`)
and a `Tests: 3 total, 3 passed, 0 failed, 0 skipped` summary; it has no
`--strict`.

Assertions in `debug.assert`: `expect(cond, msg)`, `expectEq(actual,
expected, context)`, `expectNeq(actual, forbidden, context)`,
`expectSome(opt, context)` (returns the value), `expectContains(items, item,
context)`, `expectThrows(fn, context)` (returns the exception),
`expectNear(actual, expected, tolerance, context)`. A failed assertion throws
`AssertionError`. `testing.skipTest(reason)` skips.

## Building

```sh
loup build                              # native binary ./<name> (the default delivery)
loup build --target native -o app       # the same, named
loup build --backend llbe               # or llvm (default), cranelift, c
loup build --runtime libos              # Linux x86-64: no clang, no libc; runs async
loup-bootstrap build --target cli       # Wasm module: build/<name>.wasm
loup-launcher --run-bare build/demo.wasm   # run it with the toolchain's Wasm runtime
loup-bootstrap build --target desktop -o pkg   # packaged app: pkg/bin/main + pkg/lib/main.wasm
loup-bootstrap build --target browser   # web.compiled: bare build/<name>.wasm, no HTML or JS
loup build --target freestanding --arch aarch64  # bare metal (Linux; needs ld.lld and [linker] script)
```

- `loup build` is project-based: run it in the project directory (or pass
  the directory). It needs clang (14+ on Linux x86-64).
- Native platforms: Linux x86-64 (the self-hosted chain); Linux arm64, macOS
  and Windows x86-64 through Stage0's LLVM route, which is what `loup build`
  is there (clang 17+; on macOS Apple clang; on Windows LLVM 17+ and Visual
  Studio Build Tools, a preview).
- A native build stops by name on what it cannot compile correctly instead of
  emitting wrong code: `async` (`E-BUILD-NATIVE`; use `--runtime libos`),
  template fences, methods it has no lowering for (`E-CODEGEN-UNHANDLED-METHOD`)
  and values whose ownership it cannot type
  (`internal compiler error [E_OWN_UNKNOWN_TYPE]`, see
  [errors-and-diagnostics.md](errors-and-diagnostics.md#ownership-errors-from-native-builds)).
  `loup run` runs such programs meanwhile.
- Wasm builds come only from Stage0: the self-hosted `loup build --target cli`
  answers `E-BUILD-TARGET-UNSUPPORTED`. Compiled Wasm is "experimental, not
  audited": a module that uses `i"..."` interpolation builds but traps when
  run (``call_dynamic: no exported function `RenderContext` ``). Always run
  the built module. `--run-bare` does not pass program arguments; a desktop
  package does.
- `--delivery` is the new name of `--target`; both work.
- Freestanding builds: see [freestanding.md](freestanding.md).

## Capabilities

`loup run` grants file-system, process and entropy access by default, but
**not network**. A missing capability is a run-time `CapabilityError` (its
`capability` names it):

```text
CapabilityError(message: "capability 'net' is not available: not in permission set", cause: none, capability: "net")
```

```sh
loup run --allow-net server.lpscr        # add one: --allow-fs --allow-net --allow-proc --allow-entropy --allow-debug
loup run --allow-all tool.lpscr          # everything
loup run --deny-all --allow-fs tool.lpscr
```

The self-hosted `loup run` (Linux x86-64) honours these flags but has no
network host: with `--allow-net` a socket call fails with
``capability 'net' is not available on this target: `loup run` has no network host``.
Run network code with `loup-bootstrap run --allow-net`, or build it.

## Which binary on which platform

| Platform | `loup` is | Use `loup-bootstrap` for |
|---|---|---|
| Linux x86-64 | the self-hosted toolchain: `run`, `check`, `test`, `build` (native, freestanding), `fmt`, `doc`, `export-headers`, `import-headers`, `debug`, `trace`, `mcp` | `init`, `repl`, `bench`, Wasm builds, network code under `run` |
| Linux arm64, macOS, Windows | Stage0 (`loup-bootstrap`) | nothing extra; both names work |

The two front ends agree on almost everything; where they differ, the
self-hosted one is the shipped toolchain on Linux x86-64. Known differences:
the self-hosted parser does not take `x in xs` or `r"..."` raw strings, and
the test runners resolve a `tests/` file's imports differently (see
[Testing](#testing)).

| Capability | Linux x86-64 | macOS | Windows | Linux arm64 |
|---|---|---|---|---|
| `loup run`, `check`, `test`, Wasm build | yes | yes | yes | yes |
| native build | yes (clang 14+) | yes (Apple clang) | preview (LLVM 17+, VS Build Tools) | yes (clang 17+) |
| freestanding build | yes (ld.lld; QEMU to boot-test) | no (check only) | no (check only) | no |
| `loup doc`, header tools, `loup debug`, `loup mcp` | yes | no | no | no |

## Other commands

- `loup fmt FILE...` rewrites files in place (2-space indentation, blank
  lines removed, comments kept); `--check` reports. Do not run it on a user's
  files unless asked.
- `loup run --record=run.ltrace app.lpscr` records a run (time-travel
  debugging); `loup trace info run.ltrace` summarizes it,
  `loup debug replay run.ltrace app.lpscr` replays it, `loup debug --dap`
  serves an editor, and `loup mcp` serves the trace tools to an MCP client.
- `loup-bootstrap repl` and `loup-bootstrap bench` exist (Stage0).
- There is no `loup pkg`, `add`, `publish`, `cache`, `serve` or `lsp`.
