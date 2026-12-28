# Maintainer agent contract for PACKAGE

## Positioning

One paragraph: what PACKAGE is, who reads it, what it deliberately is not.
Link the portfolio decision if one exists.

## Source map

- `PACKAGE/`: the library, one module per concern
- `PACKAGE/scribblings/PACKAGE.scrbl`: the manual; every public function has rationale, invariant and an executed example
- `PACKAGE-test/`: rackunit tests; one file per module
- `scripts/fmt-check.rkt`: formatting gate used by CI
- `docs/`: roadmap, ADRs, HISTORY (what was left out and why)

## Required validation

```
raco test -p PACKAGE
raco setup --doc-index --check-pkg-deps --pkgs PACKAGE
racket scripts/fmt-check.rkt
```

CI runs these on Linux and Windows with Racket 9.0 and 9.3 and renders the
manual to a real HTML file.

## Rules every module follows

- Immutable data in, immutable data out; mutation is commented where it
  happens and justified.
- Every error carries the source position or the offending input.
- A change to a public function updates its contract, manual section and
  tests in the same change.
- Code comments are in English and restate the invariant next to the loop
  or branch that maintains it.

## Handoff standard

Leave the repository understandable without chat history: a completed
change ships code, tests, manual text and a CHANGELOG entry under
`Unreleased`. Record the Racket versions and platforms actually exercised.

## Documentation languages

Public entry points are English by default. Maintain a complete Chinese
README with reciprocal links; preserve commands, API names and semantics.
The manual is the single normative reference.
