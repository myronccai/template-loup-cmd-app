# Errors and diagnostics (toolchain 1.36.0)

Contents: [Exceptions](#exceptions) · [Option and Result](#option-and-result) ·
[attempt](#attempt) · [Panics and unreachable](#panics-and-unreachable) ·
[Integer overflow](#integer-overflow) ·
[Choosing a strategy](#choosing-a-strategy) ·
[Diagnostic formats](#diagnostic-formats) ·
[Ownership errors from native builds](#ownership-errors-from-native-builds) ·
[Table of diagnostics](#table-of-diagnostics)

## Exceptions

```loup
@mode(host.scripted)

class ConfigError : Exception {}

func load(path: string): string {
    if (!exists(path)) {
        throw ConfigError(i"missing config: {$ path $}");
    }
    return readText(path);
}

try {
    load("/no/such/app.toml");
} catch (ConfigError as e) {
    println(i"config error: {$ e.message $}");
} finally {
    println("cleanup runs");
}

try {
    let xs = [1, 2];
    println(xs[5]);
} catch (IndexError | KeyError as e) {
    println(i"lookup failed: {$ e.message $}");
}

try {
    readText("/no/such/file");
} catch (IoError as e) {
    println(i"io error {$ e.code $}");
}

func wrap(): void {
    try {
        throw ValueError("inner");
    } catch (ValueError as e) {
        throw RuntimeError("outer") from e;
    }
}

try {
    wrap();
} catch (Exception as e) {
    println(i"{$ e.message $} (has cause: {$ e.cause.is_some() $})");
}

let zero = 0;
try {
    println(10 // zero);
} catch {
    println("caught anything");
}
```

```text
config error: missing config: /no/such/app.toml
cleanup runs
lookup failed: list index 5 out of range (len 2)
io error 2
outer (has cause: true)
caught anything
```

- Syntax: `catch (Type as name)`, `catch (A | B as name)`, `catch (Exception as e)`
  for everything catchable, or a bare `catch { }`. Never `catch (e: Type)`,
  `catch (e)` or `except`.
- Every exception has `message: string`, `cause: Option[Any]` and
  `stackTrace` (a list of `StackFrame(file, line, column, function)`).
  `IoError` adds `code` (the OS error number).
- An exception prints like any class: `str(e)` / `println(e)` give
  `ParseError(message: "bad token", cause: none, line: 3)` (message, cause,
  then the class's own fields; never the stack trace). Use `e.message` for the
  text alone.
- Built-in classes you can throw: `Exception`, `ValueError`, `TypeError`,
  `KeyError`, `IndexError`, `RuntimeError`, `TimeoutError`, `IoError`,
  `IntegerDivisionError`, `NumericOverflowError`, `UnwrapError`,
  `AssertionError`. There is no `IOError`, `FileNotFoundError`,
  `PermissionError`, `ParseError`, `NotImplementedError` or `Error`: declare
  your own (`class ParseError : Exception {}`).
- `Exception` is not the root: `BaseException` is, and `SystemExit` /
  `KeyboardInterrupt` extend it directly, so `catch (Exception as e)` does not
  stop an `exit(n)`.
- Only classes extending `Exception` can be thrown (`throw "text"` is
  `error[E_THROW]: cannot throw value of type 'string'`).
- `throw New("...") from e;` chains a cause; an uncaught chain prints
  `Caused by:`.
- `finally` always runs; so does `defer` (at the end of its block).
- Freestanding code has no exceptions at all (see [freestanding.md](freestanding.md)).

An uncaught exception prints to stderr and exits 1:

```loup,throws
@mode(host.scripted)

func parse_age(text: string): int {
    let n = text.toInt();
    if (n <= 0) {
        throw ValueError(i"not an age: '{$ text $}'");
    }
    return n;
}

println(parse_age("42"));
println(parse_age("abc"));
```

```text
42
Uncaught ValueError: not an age: 'abc'
  at parse_age (main.lpscr:6:15)
  at <main> (main.lpscr:12:9)
```

A native binary prints only the first line (`ValueError: not an age: 'abc'`)
and exits 1. A Wasm module run by `loup-launcher` prints `Uncaught T: msg`
with `at fn (<wasm>:index)` frames.

## Option and Result

```loup
@mode(host.scripted)

from system.text import (parseInt);

func port_of(s: string): Result[int, string] {
    let n = parseInt(s)?;
    if (n < 1 or n > 65535) {
        return Err(i"port out of range: {$ n $}");
    }
    return Ok(n);
}

match port_of("99999") {
    Ok(p) => println(i"port {$ p $}"),
    Err(msg) => println(i"error: {$ msg $}"),
}
println(port_of("22").is_ok());
println(port_of("22").map(func(p: int): int { return p + 1; }).unwrap_or(0));
println(port_of("x").map_err(func(e: string): string { return "E: " + e; }).unwrap_err());

let maybe: Option[int] = Some(5);
let none: Option[int] = None;
println(maybe.is_some());
println(none ?? -1);
println(maybe.map(func(v: int): int { return v * 2; }).unwrap_or(0));
println(maybe.and_then(func(v: int): Option[int] { return if (v > 3) { Some(v) } else { None }; }).unwrap_or(0));
println(maybe.filter(func(v: int): bool { return v > 10; }).is_none());
println(maybe.expect("must be set"));
```

```text
error: port out of range: 99999
true
23
E: invalid integer: x
true
-1
10
5
true
5
```

| Type | Methods that work in 1.36.0 |
|---|---|
| `Option[T]` (`T?`) | `is_some()`, `is_none()`, `unwrap()`, `expect(msg)`, `unwrap_or(d)`, `map(f)`, `and_then(f)`, `filter(f)`, plus `opt ?? d` and `opt?.member` |
| `Result[T, E]` | `is_ok()`, `is_err()`, `unwrap()`, `expect(msg)`, `unwrap_or(d)`, `unwrap_err()`, `map(f)`, `map_err(f)`, plus postfix `?` |

- **snake_case only.** `isSome()`, `isOk()`, `unwrapOr(...)` and `ok()` are
  compile errors (`type 'Option[int]' has no method 'isSome'`).
- `unwrap()` on `None` or `Err` throws `UnwrapError`
  (``called `unwrap()` on a None value``,
  ``called `unwrap()` on an Err value: <error>``).
- Postfix `?` belongs on a `Result`, inside a function that returns a
  `Result`; elsewhere it is `E_PROPAGATE_WRONG_RETURN` (also in a function
  returning `Option`). On an `Option` it is `E_PROPAGATE_NOT_RESULT`: use
  `??`, `?.` or `match`.
- Postfix `x!` unwraps an `Option` or a `Result` and panics on `None` / `Err`
  (`panic: reached an `unreachable` expression`, exit 1; not catchable).
- `println(opt)` prints the value for `Some(v)` and an empty line for `None`;
  printing an `Err` throws `RenderError` (``rendered an `Err` value: Err("no")``).
- There is no `if let`; use `match` or `??`.

## attempt

`attempt expr` evaluates a `Result`: an `Ok(v)` gives `v`, an `Err(e)` jumps
to the enclosing `try`'s `catch Err(e)` arm. It works in every mode and is the
only `try` form allowed in freestanding code.

```loup
@mode(host.scripted)

from system.text import (parseInt);

func describe(s: string): string {
    try {
        let n = attempt parseInt(s);
        return i"number {$ n $}";
    } catch Err(msg) {
        return i"not a number: {$ msg $}";
    }
}

println(describe("17"));
println(describe("seventeen"));
```

```text
number 17
not a number: invalid integer: seventeen
```

## Panics and unreachable

- `panic("message")` stops the program: it prints `panic: message` to
  stderr and exits 1, in every hosted mode. No `catch` intercepts it. Use it
  for broken invariants, never for errors a caller should handle.
- `unreachable` is an expression of type `noreturn`; reaching it is a panic:

```loup,panics
@mode(host.scripted)

func grade(n: int): string {
    if (n >= 0) {
        return "ok";
    }
    unreachable
}

println(grade(1));
println(grade(-1));
```

```text
ok
panic: reached an `unreachable` expression
```

- Freestanding panics go to a `@panic_handler` chosen by the manifest's
  `[build] panic` policy; see [freestanding.md](freestanding.md).

## Integer overflow

Integer arithmetic is checked in every mode (`int` included): `+ - * / % //
**`, unary `-`, shifts and `as` conversions throw `NumericOverflowError` when
the exact result does not fit, and a zero divisor throws
`IntegerDivisionError`. Ask for wrapping explicitly:

```loup
@mode(host.scripted)

let a: uint8 = 200;
let b: uint8 = 100;
try {
    println(a + b);
} catch (NumericOverflowError as e) {
    println(e.message);
}
let w: wrapping uint8 = 200;
println(w + 100);
println(uint8.wrappingAdd(a, b));
println(uint8.checkedAdd(a, b).is_none());
```

```text
arithmetic overflow: result does not fit uint8
44
44
true
```

- `wrapping T` has the same representation as `T` but does not mix with it
  without `as`. `@overflowWrapping` on a function makes its plain integers
  wrap. `T.checkedAdd/Sub/Mul/Div` return an `Option`, `T.saturating*` clamp.
- A literal that does not fit its type is a compile error
  (`E_LITERAL_OVERFLOW`); a constant zero divisor is `E_CONST_OVERFLOW`.

## Choosing a strategy

- Expected failures a caller should handle (parsing, validation, lookups):
  return `Result[T, string]` or `Result[T, MyError]` and propagate with `?`.
- Missing values: `Option[T]` with `??` / `match`.
- Environmental failures (files, processes, network): the runtime throws
  `IoError`; catch it where you can recover.
- Programming errors and impossible states: throw `RuntimeError`, or
  `panic(...)` / `unreachable` when the program must stop.
- Validate untrusted numbers with `system.text.parseInt` / `parseFloat`
  (Result) or `int.parse(s)` / `float.parse(s)` (throw `ValueError`);
  `"x".toInt()` silently returns `0`.

## Diagnostic formats

**`loup run`** (compile errors; exit 2), one line per error, no snippet:

```text
main.lpscr:3:4: error[E0001]: E_CONDITION_PARENS: the condition of `if` must be in parentheses; add them: `if (...) {`
main.lpscr:2:11: error[E0001]: `this` is a reserved word (§1-3.4) and cannot name a parameter
  note: rename the parameter — e.g. `this_value`
```

- The bracket holds the code. `E0001` is shared by many rules; a specific rule
  name then starts the message. `E0002` is a missing delimiter, `E0003` a
  missing `;`.
- Parse errors are reported before type errors; after fixing them, run again.
- Warnings print after the program's output:
  `main.lphc:3:14: warning: W_ANY_IN_AOT_MODE: ...`.
- Diagnostics go to stderr. Many rules now carry their own code in the
  bracket (`error[E_NUMERIC_TYPE_MISMATCH]`, `error[E0100]` for an undefined
  identifier); match on the rule name in the message, not only the bracket.

**`loup check`** (project), rustc-style; add `--no-color`:

```text
error[E0001]: E_BARE_FIELD: class field `x` must be declared `let` or `var`; write `var x: ...` (mutable) or `let x: ...` (immutable)
 --> src/main.loup:4:5
  |
4 |     x: int;
  |     ^
  |
```

`--format short` gives `src/main.loup:4:5: error: E_BARE_FIELD: ...` (no
code); `--format json` gives one object per line with `code`, `file`,
`line`, `column`, `message`, `severity`, `notes`. A diagnostic without a file
(manifest and build errors such as `E-CHECK-MANIFEST`, `E-BUILD-NATIVE`) is
rendered with an empty ` --> :1:1` snippet; read the message line.

**Run-time errors** print `Uncaught <Class>: <message>` plus `at` frames
(see [Exceptions](#exceptions)) and exit 1. `Uncaught TypeError: unsupported
instruction ...` or `unsupported constant ...` means the program used
something the interpreter does not implement (for example `shared C(...)`,
a `bigint` literal): rewrite the code, do not retry.

**Silent failures** (no diagnostic at all): a plain `"...{x}..."` string
(printed literally), `"abc".toInt()` (returns `0`), an `html` fence value
(not escaped).

## Ownership errors from native builds

Native builds count references for you; batch 41 (1.36.0) made the native
compilers refuse to guess. Two kinds of `E_OWN_*` message exist:

- `internal compiler error [E_OWN_UNKNOWN_TYPE]: ownership decision `release`
  on register r12 of unknown type in `main`, block 3 (r12 is defined by ...)`
  comes from `loup build` (and `loup-bootstrap build --target native`) when
  the compiler cannot name the type of a value it must retain or release. It
  reports a gap in the compiler, not a mistake in your code: before 1.36.0
  such a value could leak or be freed too early. `loup run` still runs the
  program. Report the full message; as a workaround, try giving the value it
  names (the `let` that binds that call's result) an explicit type.
- `E_OWN_LEAK`, `E_OWN_UAF`, `E_OWN_OVERRELEASE`, `E_OWN_ESCAPE`,
  `E_OWN_MERGE` and `E_OWN_TABLE_GAP` are findings of the ownership verifier,
  a check the toolchain runs on its own generated code in its test gates
  (`LOUP_OWN_VERIFY` in the compiler's environment). You do not normally run
  it; if one of these reaches you, it is a compiler bug to report.

Neither is fixed by changing ownership verbs in your program.

## Table of diagnostics

All messages below were produced by the toolchain (`loup run` 1.35.0, the
release 1.36.0 builds on; file names shortened to `main.<ext>`). Many are shown
in full, with the wrong and fixed code, in [common-mistakes.md](common-mistakes.md).

| Message (start) | Cause | Fix |
|---|---|---|
| ``error[E0001]: expected expression`` + ``error[E0003]: expected `;` `` | `//` comment, `? :`, `fn`/`def`/`function`, `->`, `elif`, `i++` | `#`, `if` expression, `func f(): T`, `else if`, `i += 1` |
| ``E_CONDITION_PARENS: the condition of `if` must be in parentheses`` | `if x > 0 {` | `if (x > 0) {` |
| `expected ')', found ':'` | `catch (e: IoError)` | `catch (IoError as e)` |
| `undefined type 'e'` | `catch (e)` | `catch (Exception as e)` or `catch { }` |
| `undefined type 'IOError'` | wrong class name | `IoError` |
| `expected ')', found 'in'` | `x in xs` (self-hosted `loup run`) | `xs.contains(x)` / `d.containsKey(k)` |
| `expected '(', found identifier` | `from m import a, b` | `from m import (a, b);` |
| `E_MODE_UNKNOWN` | retired or misspelled `@mode(...)` | `host.scripted`, `host.dual`, `host.native`, ... |
| `E_NUMERIC_TYPE_MISMATCH: mixed 'float' and 'int' operands` | `1.5 + 2` | `1.5 + (2 as float)` |
| ``E_NUMERIC_TYPE_MISMATCH: an `int` value does not convert implicitly to `uint8` `` | `let u: uint8 = n;` | `n as uint8` |
| ``E_LITERAL_OVERFLOW: integer literal `300` does not fit in `uint8` `` | literal too big for its type | a wider type |
| `Uncaught NumericOverflowError: arithmetic overflow: result does not fit int64` | overflow at run time | a wider type, or `wrapping T` |
| ``E_CONST_OVERFLOW: the divisor of `//` is the constant zero`` | `x // 0` | divide by a value that can be non-zero |
| `cannot assign 'int' to binding 'x' of type 'float'` | `let x: float = 3` | `3.0` or `3 as float` |
| ``binary `+` on a string requires a string operand, found `int` `` | `"n=" + 5` | `i"n={$ n $}"` or `str(n)` |
| `cannot assign to immutable binding 'x'` | assigning a `let` or a `for` variable | `var x`, `for (var x in xs)` |
| `E_IF_EXPR_NO_ELSE` / `E_BRANCH_NO_VALUE` | `if` expression without `else`, or a branch ending in an assignment | add `else`; end each branch in a value |
| `E_CONST_NOT_EVALUABLE` | `const` with a run-time value | `let` |
| `E_GLOBAL_MISSING` | closure assigns an outer variable | `nonlocal x;` / `global x;` first in the closure |
| `E_BARE_FIELD` | class field without `let`/`var` | `pub var x: int = 0;` |
| `E_FIELD_PRIVATE: member 'x' of class 'P' is private` | field without `pub` | add `pub` |
| `E_MODIFIER_REQUIRED` | method assigns `this.field` | `pub modifier func` |
| `E_SAFE_CONTEXT_REQUIRED` | `modifier` call or field assignment on an object | `safe { ... }` or `safe func` |
| `E_READS_MUTATION` | mutating a parameter without a verb | `edits p: T` and `f(edits: x)` |
| `E_VERB_REQUIRED` | call omits `edits:` / `takes:` / `shares:` | write the verb at the call |
| `E_VERB_MISMATCH` | wrong verb at the call | use the parameter's verb |
| `E_EDITS_ALIAS` | one value passed as `edits` twice in a call | pass two different values |
| `E_USE_AFTER_TAKE` | value used after `takes:` | use it before, or pass a copy |
| `E_USE_AFTER_MOVE` | `unique` value used after a move | use the new binding |
| `E_MOVE_OUT_OF_BORROW` | moving a borrowed parameter | declare it `takes` |
| `E_UNIQUE_CLASS_ARC_BINDING` | `unique class` outside host.native/freestanding | move it to a `.lphc` file or drop `unique` |
| `E_OVERRIDE_REQUIRED` | redefining an inherited method | add `override` |
| `E_ABSTRACT_INSTANTIATION` | constructing an `abstract class` | construct a concrete subclass |
| `class 'A' does not implement all methods of interface 'I'` | missing interface method | implement it |
| `method 'f' may not return a value on all code paths` | missing `return` | add the `return` |
| `Non-exhaustive match: missing variants X` | `match` without every case | add arms or `_ =>` |
| `E_MATCH_ARITY` | `R(a)` for a two-field variant | `R(a, _)` |
| `expected '=>', found '\|'` | or-pattern `"a" \| "b" =>` | separate arms |
| `type 'Option[int]' has no method 'isSome'` | camelCase Option/Result method | `is_some()` |
| `E_PROPAGATE_NOT_RESULT` | `?` on an `Option` | `??` or `match` |
| `E_PROPAGATE_WRONG_RETURN` | `?` in a function that does not return `Result` | return `Result` |
| `E_FORCE_UNWRAP_NOT_OPTION_OR_RESULT` | `x!` on a plain value | drop the `!` |
| `error[E_THROW]: cannot throw value of type 'string'` | `throw "text"` | `throw ValueError("text")` |
| `E_MAIN_SIGNATURE` | `func main(args: ...)` | `func main(): int` + `runtime.args()` |
| `E_TOPLEVEL_CONTROL_AOT` | statements at module scope in an AOT mode | move them into `main()` |
| `E_MODE_POSITION` / `E_MODE_DUPLICATE` | `@mode` not first / twice | one directive, first line |
| `` `type` is a reserved word (§1-3.4) and cannot name a binding `` | reserved word as a name | rename |
| `function 'println' expects 1 argument(s), but 2 provided` | `println(a, b)` | `println(i"{$ a $} {$ b $}")` |
| ``error[E0100]: undefined identifier `len` `` | Python built-ins | `xs.len()`, `int.parse(s)`, `x as float` |
| `function 'sort' expects 1 argument(s), but 0 provided` | `xs.sort()` | `xs.sort(func(a: int, b: int): int { return a - b; })` |
| ``cannot import private symbol `f` from module`` | importing a non-`pub` name | add `pub` |
| `E_IMPORT_UNKNOWN_STDLIB: 'data.json' is not a standard-library module` | absent or misnamed module (`sync.thread`, `core.reflect`, ...) | see [stdlib.md](stdlib.md) (`system.json`) |
| `E0102: unresolved package import 'x/y'` | file or package not found from the package roots | check the path; in `tests/` use `from src.x import (...)` |
| `E_FREESTANDING_EXCEPTIONS` | `throw`/`catch (T as e)` in freestanding | `Result` + `attempt` |
| `E_PANIC_HANDLER_SIG` | handler returns `void` | `: noreturn` |
| `error[E-CHECK-MANIFEST]: manifest not found` | `loup check` outside a project | run in the project, or use `loup run` |
| `capability 'net' is not available: not in permission set` (run time) | network without permission | `--allow-net` |
| ``capability 'net' is not available on this target: `loup run` has no network host`` | network code under the self-hosted `loup run` | `loup-bootstrap run --allow-net`, or build it |
| `Uncaught TypeError: unsupported instruction ...` / `unsupported constant ...` (run time) | feature the interpreter lacks | rewrite without it |
| `E-BUILD-NATIVE: ... native builds have no task scheduler` | `async` in a native build | `loup build --runtime libos`, or no `async` |
| `E-CODEGEN-UNHANDLED-METHOD` | a method the native back end cannot lower (e.g. enum `kind()`) | rewrite it (a `match`), or run it with `loup run` |
| `internal compiler error [E_OWN_UNKNOWN_TYPE]` | compiler gap in a native build | see [Ownership errors](#ownership-errors-from-native-builds) |
| `E_COMPILED_IMPORT_SCRIPTED` | a `web.compiled` file imports a stdlib (or scripted) module | no stdlib in `web.compiled` in 1.36.0 |
| ``call_dynamic: no exported function `RenderContext` `` (Wasm run) | `i"..."` in a Wasm build | avoid it in code you ship as Wasm, or run it with `loup run` |
