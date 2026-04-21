# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Ada-Lisp (also called "Tiny-Lisp") is a small, embeddable Lisp interpreter written in Ada, targeting embedded systems (e.g., Arduino Due/ARM). The `bbs_lisp` library is an Alire crate; `cli/` contains a standalone REPL (`lispcli`).

## Build Commands

**With Alire:**
```bash
alr build                         # Build library
cd cli && alr build               # Build CLI REPL
```

**Without Alire (requires BBS-Ada cloned as a sibling directory, i.e. `../BBS-Ada`):**
```bash
git clone https://github.com/BrentSeidel/BBS-Ada.git ../BBS-Ada
mkdir -p obj lib cli/obj
gprbuild -P bbs_lisp_noalr.gpr           # Build library
gprbuild -P cli/lispcli_noalr.gpr        # Build CLI
```

**Run the REPL:**
```bash
./cli/lispcli
```

## Running Tests

There is no automated test runner — the test suite is a Lisp file evaluated by the interpreter:

```bash
./cli/lispcli < test/test.lisp
```

To run code coverage analysis:
```bash
scripts/coverage test
```

The pre-commit hook at `scripts/pre-commit` auto-generates `src/bbs-lisp-info.ads` (version/build metadata). Run it manually before committing if the file is stale.

## Architecture

The interpreter follows a classic read-eval-print structure split across three layers:

### 1. Parser (`src/bbs-lisp-parser.*`)

Converts text → `element_type` S-expressions. Three concrete input backends share a common abstract `parser_buffer` base: `parser-stdio.adb` (console), `parser-file.adb` (file), `parser-string.adb` (in-memory string). The active backend is swapped at runtime for embedded portability.

### 2. Evaluator (`src/bbs-lisp-evaluate.*` + 13 sub-packages)

`eval()` in `bbs-lisp-evaluate.adb` is the recursive entry point. It dispatches to builtin operations via two Ada access types:
- `execute_function` — regular builtins (most operations)
- `special_function` — special forms (IF, COND, DEFUN, LAMBDA, QUOTE…)

Special forms receive a `phase` parameter (`PH_QUERY`, `PH_PARSE_BEGIN`, `PH_PARSE_END`, `PH_EXECUTE`) allowing them to build stack frames before execution. The 13 sub-packages are split by category: `evaluate-bool`, `evaluate-char`, `evaluate-cond`, `evaluate-func`, `evaluate-io`, `evaluate-list`, `evaluate-loops`, `evaluate-math`, `evaluate-mem`, `evaluate-misc`, `evaluate-pred`, `evaluate-str`, `evaluate-symb`, `evaluate-vars`.

### 3. Memory Model (`src/bbs-lisp-conses.*`, `bbs-lisp-symbols.*`, `bbs-lisp-strings.*`, `bbs-lisp-stack.*`)

**No heap allocation.** Three pre-allocated static pools with configurable sizes (in `bbs-lisp.ads`):
- `max_cons = 500` — cons cells (the `(car . cdr)` pairs that form all lists)
- `max_symb = 250` — symbol table entries
- `max_string = 450` — string nodes (strings are linked-list chains of fixed-size nodes)
- `max_stack = 100` — local variable frame depth

Memory is reclaimed via manual reference counting — every `element_type` has a ref count; reaching zero triggers recursive deref/free. New code must carefully call `ref()` on values being retained and `deref()` on values being released.

### 4. Core Data Types

`element_type` is a discriminated union keyed on `value_type`:
```ada
V_INTEGER, V_STRING, V_CHARACTER, V_BOOLEAN, V_LIST,
V_LAMBDA, V_TEMPSYM, V_SYMBOL, V_QSYMBOL, V_STACK, V_ERROR, V_NONE
```

`symbol_ptr` is similarly discriminated between fixed builtins and dynamic user-defined symbols/variables.

### 5. I/O Abstraction (`src/bbs-lisp.adb`)

The interpreter never calls `Ada.Text_IO` directly. Instead, `init()` accepts four function pointer callbacks (`t_put_line`, `t_put`, `t_newline`, `t_get_line`) to decouple I/O from the host system. This is critical for embedded targets.

### 6. Call Stack (`src/bbs-lisp-stack.adb`)

Local variables in function calls use stack frames. The protocol is: `start_frame()` → `push()` each binding → evaluate body → `exit_frame()`. Lookup walks backward through the stack to find the nearest binding.

## Key Design Constraints

- **No macros, closures, or OOP** — intentionally omitted to keep the interpreter "tiny"
- **All pool sizes are compile-time constants** — increase them in `bbs-lisp.ads` if you hit allocation failures
- **Discriminated unions everywhere** — Ada discriminants are used as tagged unions; always handle all variants in case statements
- **Reference counting is manual** — forgetting a `deref()` leaks; double-deref corrupts the pool
