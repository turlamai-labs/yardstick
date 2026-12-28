# PACKAGE

**English** · [简体中文](README.zh-CN.md)

One sentence that says what the package is and the one idea a reader takes
away. A second sentence that says who it is for.

**Status: skeleton | milestone MN | stable.** One sentence of evidence: what
runs today, under what flags, on what platforms. Then one sentence of
honesty about what is not done.

## Install and run

```
raco pkg install --auto --link
racket -e '(require PACKAGE/main)'
```

A REPL session of three to six lines that shows the main entry point doing
something a reader can verify.

## Layout

| Path | Responsibility |
|---|---|
| `PACKAGE/` | one module per concern |
| `PACKAGE-test/` | rackunit tests, one file per module |
| `PACKAGE/scribblings/` | the Scribble manual |
| `docs/` | roadmap, ADRs, HISTORY |
| `scripts/` | formatting gate |

## Scope and limits

| Area | Current evidence | Boundary |
|---|---|---|
| Feature | the test or run that proves it | what it does not cover |
| Build | the command CI runs | platforms not exercised |

## Direction

One paragraph on the principles the code follows and a link to the
[roadmap](docs/ROADMAP.md) and [what was left out](docs/HISTORY.md).

## Contribute

See [CONTRIBUTING](CONTRIBUTING.md) and [SECURITY](SECURITY.md).

[MIT](LICENSE).
