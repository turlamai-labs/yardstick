# Documentation standard

**English** · [简体中文](docs.zh-CN/documentation.zh-CN.md)

Every repository in the family carries the same documents, with the same
meaning, so a reader who has seen one can navigate any other.

## Required files

| File | Must answer | Length |
|---|---|---|
| `README.md` | What is this, how do I run it, what is proven, what is not | under 100 lines |
| `README.zh-CN.md` | The same, in Chinese, with reciprocal links at the top | same structure |
| `AGENTS.md` | What an agent must know to make a change without chat history | under 80 lines |
| `CONTRIBUTING.md` (+ zh-CN) | The rules a change must follow and the workflow | under 60 lines |
| `SECURITY.md` (+ zh-CN) | What is in and out of scope, where to report | under 40 lines |
| `CHANGELOG.md` | What changed, under `Unreleased` until a release | Keep a Changelog |
| `LICENSE` | The licence, with the copyright line | unchanged |
| `docs/ROADMAP.md` | Milestones in order, each with its content | table |
| `docs/HISTORY.md` | What was left out on purpose and why | list |
| `docs/adr/NNNN-*.md` | Decisions that shape the code | one per decision |

## README shape

1. Name, language links, two sentences of what and for whom.
2. **Status** line: the milestone, the evidence, the honest gap.
3. Install and run: commands a reader copies, then a REPL or shell session
   with real output.
4. Layout: a table or tree that maps paths to responsibilities.
5. Scope and limits: a table with one row per area, each row naming the
   evidence and the boundary.
6. Direction: principles in one paragraph, then links to the roadmap,
   the first ADR and HISTORY.
7. Contribute and licence.

## Rules

- Every claim of done has a command a reader can run to see it.
- Every boundary is stated in the README, not only in the roadmap.
- Public entry points are English; Chinese is complete, not a summary.
- Commands, API names and file names are never translated.
- Code comments are English; prose is the reader's language.
- Status lines are updated in the same change that changes the status.

## Scribble manual

Every public function has, in this order: what it does, why it is shaped
that way, the invariant it maintains, and an executed example. A manual
that only restates the contract is not a manual.

## Commit messages

Subject in the imperative, 72 characters or fewer, with the area or
milestone as a prefix when useful. The body explains why.
