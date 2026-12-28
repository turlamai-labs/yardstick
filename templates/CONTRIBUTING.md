# Contributing

**English** · [简体中文](CONTRIBUTING.zh-CN.md)

## Ground rules

- Read `docs/adr/` and `docs/HISTORY.md` before adding anything. If a
  decision changes, write a new ADR; do not edit history.
- Code comments are in English. A comment restates the invariant next to
  the code that maintains it.
- A change to a public function updates its contract, manual section and
  tests in the same change.
- Build and checks are Racket. Do not add make, cmake, Python or shell
  scripts.

## Workflow

1. Open an issue naming the milestone in `docs/ROADMAP.md`.
2. Branch from `main`. Make the change with a test.
3. Run `raco test -p PACKAGE` and `racket scripts/fmt-check.rkt`.
4. Open a pull request. CI must pass before merge.

## Reports

Include the version, the input that failed and the full error message.
