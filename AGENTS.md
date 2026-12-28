# Yardstick maintainer agent contract

## Positioning

Yardstick holds the standards and templates the turlamai-labs family is
measured against. It is documentation and templates only: no package, no
build. A change here is a change to every repository's definition of
done, so it needs an ADR.

## Source map

- `docs/documentation.md`, `docs.zh-CN/documentation.zh-CN.md`: required files and what each answers
- `docs/code.md`, `docs.zh-CN/code.zh-CN.md`: how Racket and C are written
- `templates/`: README, AGENTS, CONTRIBUTING, SECURITY, CHANGELOG, HISTORY, ADR and CI templates
- `docs/adr/`: decisions about the standards themselves

## Required validation

There is nothing to run. A change is checked by reading: every template
placeholder is still `PACKAGE`; both languages say the same thing; a rule
added here is already followed by the repository that motivated it.

## Rules

- A standard enters Yardstick only after one repository has applied it and
  CI has proved it works.
- A template states the question a section answers; it does not provide
  prose to imitate.
- The Chinese and English versions of a standard are updated together.
