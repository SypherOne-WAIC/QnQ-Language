# QnQ — a minimalist programming language that compiles to C11

[Русский](README.md) · **English**

**QnQ** is a statically typed programming language with a concise, Python-inspired syntax. The compiler is written in Python, translates QnQ programs to C11, and builds them with GCC into native executables. There is no virtual machine or runtime interpreter.

The current version is **2.2**. It extends the language for self-hosting: short-circuit logical operators, `Break;`/`Continue;`, command-line arguments, `Exit`, and new string and file built-ins. The 2.0/2.1 syntax remains backward compatible.

## Features

- **Static typing:** `number`, `decimal`, `text`, `void`, and arrays; type and scope errors are caught before the program runs.
- **Clean syntax:** indentation-based blocks, `Set`/`SetTo;`, `Tell;`/`Ask;`, `If`/`OrIf`/`Or`, `Repeat`, `func`/`Return;`, and calls through `Run;`.
- **C11 output:** generated C compiles with `gcc -std=c11 -Wall -Wextra` without warnings.
- **Strings and files:** built-in functions for string processing, file I/O, and standard output.
- **Standard library:** `stdlib.qnq` with math helpers and utilities.
- **Self-hosting:** a compiler prototype in [`selfhost/qnqc.qnq`](selfhost/qnqc.qnq), written in QnQ itself.
- **VS Code:** a local syntax-highlighting extension, [`QnQ-Lang-Ext`](QnQ-Lang-Ext/readme.md) 2.2.0.

### What's new in 2.2

- Short-circuit logical operators `&&`, `||`, `!`.
- `Break;` and `Continue;` inside `Repeat`.
- Command-line arguments: `ArgCount[]` and `Arg[N]`.
- Program termination: `Exit[code]`.
- String functions: `Trim`, `Replace`, `StartsWith`, `EndsWith`, `ToLower`, `ToUpper`, `ParseDecimal`.
- File functions: `OpenAppend`, `Seek`, `FileSize`, `Exists`, `ReadAll`.

See [CHANGELOG.md](CHANGELOG.md) for the full history.

## Requirements

- **Python 3.9+** to run the compiler; there are no external Python dependencies.
- **GCC (C11)** to build executables. On Windows, MinGW-w64 is recommended; `gcc` must be on `PATH`.
- Optional: **VS Code** with the **Code Runner** extension for one-click runs.

## Quick start

```bash
git clone https://github.com/SypherOne-WAIC/QnQ-Language.git
cd QnQ-Language

python --version
gcc --version
python qnq_compiler.py --version    # QnQ 2.2
python qnq_compiler.py examples/hello.qnq --run
```

Your first program (`main.qnq`):

```qnq
Tell; "What is your name?"
Set ""; Name
Ask; Name

Set "Hello, " + Name + "!"; Greeting
Tell; Greeting

Set 0; Sum
Set 1; I
Repeat I <= 5; do
    SetTo; Sum = Sum + I
    SetTo; I = I + 1
Tell; "Sum of 1..5: " + Sum
```

```bash
python qnq_compiler.py main.qnq --run
```

The compiler creates `main.c` next to the source file and an executable named `main.exe` on Windows or `main` on Linux/macOS.

## Prebuilt packages

Latest release: [github.com/SypherOne-WAIC/QnQ-Language/releases](https://github.com/SypherOne-WAIC/QnQ-Language/releases/latest).

| Asset | Contents | Requirements |
|---|---|---|
| `qnq-compiler-2.2.0-win64.zip` | portable Windows x64 compiler: embedded Python, `qnq.exe`, `qnq/`, `stdlib.qnq`, `examples/` | only `gcc` on `PATH` |
| `qnq-compiler-2.2.0.zip` | source package: `qnq_compiler.py`, `qnq/`, `stdlib.qnq`, `examples/`, `tests/`, `docs/` | Python 3.9+ and `gcc` |
| `SHA256SUMS.txt` | archive checksums | — |

```bat
qnq.exe --version
qnq.exe examples\hello.qnq --run
```

Without `gcc`, QnQ can still emit C code (`qnq.exe main.qnq -q` → `main.c`).

## Command line

```text
python qnq_compiler.py <file.qnq> [-o OUT.c] [--compile] [--run] [-q] [--version]
```

| Argument | Purpose |
|---|---|
| `<file.qnq>` | QnQ source file |
| `-o OUT.c` | path to the generated C file |
| `--compile` | compile the C file to an executable with `gcc` |
| `--run` | compile and run immediately; implies `--compile` |
| `-q`, `--quiet` | do not print the generated C code |
| `--version` | print the compiler version |

The generated `.c` file is always kept. Errors and warnings go to stderr as `file:line: error: message` (Russian diagnostics).

## Examples

The [`examples/`](examples/) directory contains ready-to-run programs:

- [`hello.qnq`](examples/hello.qnq) — minimal program;
- [`calculator.qnq`](examples/calculator.qnq) — interactive calculator;
- [`stdlib_demo.qnq`](examples/stdlib_demo.qnq) — using `stdlib.qnq`;
- [`arrays.qnq`](examples/arrays.qnq) — arrays, indexing, and loops;
- [`strings.qnq`](examples/strings.qnq) and [`strings_ops.qnq`](examples/strings_ops.qnq) — strings and string built-ins;
- [`files.qnq`](examples/files.qnq) — writing and reading a file;
- [`logic.qnq`](examples/logic.qnq) — 2.2 logic and `Break;`/`Continue;`;
- [`args.qnq`](examples/args.qnq) — command-line arguments.

Run any example:

```bash
python qnq_compiler.py examples/logic.qnq --run
```

## Documentation

- [docs/v2.0-spec.md](docs/v2.0-spec.md) — language syntax and rules (2.0).
- [docs/v2.1-spec.md](docs/v2.1-spec.md) — built-ins, fixed-size arrays, and buffered `text` arrays.
- [docs/v2.2-spec.md](docs/v2.2-spec.md) — logic, loop control, arguments, and new built-ins.
- [CHANGELOG.md](CHANGELOG.md) — version history and compatibility notes.
- [selfhost/README.md](selfhost/README.md) — self-hosted compiler, supported subset, and bootstrap plan.
- [tests/README.md](tests/README.md) — regression test suite and how to run it.
- [QnQ-Lang-Ext/readme.md](QnQ-Lang-Ext/readme.md) — local VS Code highlighting extension.

The specifications and most developer documentation are currently in Russian.

## Repository layout

```text
QnQ-Language/
├── qnq_compiler.py        # CLI compiler
├── qnq/                   # lexer, parser, analyzer, C11 code generator
├── stdlib.qnq             # standard library
├── examples/              # example programs
├── docs/                  # version specifications
├── selfhost/              # self-hosted compiler prototype
├── tests/                 # regression tests
├── QnQ-Lang-Ext/          # VS Code highlighting extension
├── README.md              # Russian README
├── README.en.md           # this file
├── CHANGELOG.md
└── LICENSE
```

## Limitations

- **Strings use a fixed `char[256]` buffer:** longer values are truncated with a warning. `text` arrays are independent 256-byte buffers.
- **Static buffers:** string built-ins and string `Return;` return pointers to static buffers; only one such result can be live at a time.
- **No dynamic memory:** arrays have fixed sizes; there are no lists, dictionaries, structs, or pointers.
- **`as list` parameters are not bounds-checked:** the parameter's size is unknown, so index safety is the program's responsibility.
- **No C interop:** `Connect;` only includes `.qnq` files; arbitrary C functions are not accessible.
- **Files:** up to 16 files can be open at once; directory operations, deletion, and renaming are not available.
- **Command-line arguments are read-only:** `ArgCount[]`/`Arg[N]` work in the compiled program; `qnq_compiler.py --run` does not pass arguments to it.
- **Self-hosting is a prototype:** `qnqc.qnq` supports the subset described in [selfhost/README.md](selfhost/README.md).

## Migrating 1.x → 2.0

| Old (1.x) | New (2.0+) |
|---|---|
| `Local <expr> for Script; X` | `Set <expr>; X` |
| `Set; X = ...` | `SetTo; X = ...` |
| `Listen; X` | `Ask; X` |
| `Run: F[...]` | `Run; F[...]` |
| `Loop ...; do` | `Repeat ...; do` |
| `Len; X` | `Length; X` |
| `Include; "file.qnq"` | `Connect; "file.qnq"` |
| `as int/double/str/Array` | `as number/decimal/text/list` |

Programs written for 1.x must be migrated to the 2.0 syntax; the compiler reports the replacement for each outdated construct.

## License

QnQ is distributed under the **GNU GPL v3.0** — see [LICENSE](LICENSE).
