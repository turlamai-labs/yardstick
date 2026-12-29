# Yardstick

**English** · [简体中文](README.zh-CN.md)

The standards and templates every repository in the turlamai-labs family
is measured against: which documents a repository must carry and what each
one must answer, how Racket and C are written, and the CI, ADR and README
templates that make a new repository look like the rest.

**Status: usable.** The documentation and code standards and the templates
are in place. Anvil, Rosetta and Ledger follow them; older repositories are
aligned when they are next touched.

## What is here

```
docs/documentation.md   which files every repository has and what each answers
docs/code.md            how Racket and C are written in the family
templates/README.md     README shape: status line, evidence, scope table, direction
templates/AGENTS.md     the agent contract every repository carries
templates/CONTRIBUTING.md, SECURITY.md, CHANGELOG.md, HISTORY.md
templates/adr/          the ADR template
templates/ci/           CI for a Racket package and for a C project built by a Racket tool
```

## How to use it

Copy the templates into a new repository, replace `PACKAGE` with the
repository name, and delete the lines that do not apply. A repository is
aligned when every file in `docs/documentation.md` exists and answers its
question.

## Scope and limits

| Area | Current evidence | Boundary |
|---|---|---|
| Documentation standard | Applied by Anvil, Rosetta, Ledger | Older repositories are aligned on their next change |
| Code standard | The Racket rules match Lemma and Jose; the C rules match Anvil | No lint tool beyond `raco fmt` |
| CI templates | The Racket template is the Lemma workflow generalised | GitHub's hosted runners only; public repositories never use self-hosted ones |

## Direction

A standard is a yardstick only when a reader can check a repository against
it without asking the author. Each template therefore states the question
its section answers rather than prose to imitate.

[MIT](LICENSE).
