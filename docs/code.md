# Code standard

**English** · [简体中文](docs.zh-CN/code.zh-CN.md)

## Racket

- `#lang racket/base` unless a module needs `racket`.
- Immutable data in, immutable data out. Mutation is commented where it
  happens and justified in one sentence.
- Contracts on every public function. A struct's fields are typed through
  its contract or the functions that build it.
- Errors raise a project exception type that carries the position or the
  offending input; a host exception never escapes a public entry point.
- Comments are English and restate the invariant next to the loop or
  branch that maintains it.
- The build is Racket. No make, cmake, Python, shell or npm.
- Tests live in `PACKAGE-test/` and run with `raco test -p PACKAGE`. Every
  documented example is mirrored by a test.
- Formatting is gated by `scripts/fmt-check.rkt`; CI runs it.

## C

- `-std=c2x -Wall -Wextra -Werror`. A warning is a failed build.
- `<stdint.h>` types; `<inttypes.h>` format macros; no `int` widths assumed.
- Static allocation in kernels. No `malloc` outside a layer that owns
  the allocator and documents it.
- CPU-specific code only in `hal/` and `boards/`: no inline assembly, no
  register addresses and no board `#ifdef` elsewhere.
- One Racket tool builds, runs and tests; it finds the toolchain itself.

## Repository

- `main` is always releasable. Work lands through a pull request after
  CI passes.
- Every change ships code, tests, manual text and a CHANGELOG entry.
- `docs/HISTORY.md` is the list of things not done; adding one needs an
  ADR that supersedes the entry.
