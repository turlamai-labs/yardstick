# ADR 0001: Standards live in their own repository and are proven before they enter

- Status: accepted
- Date: 2026-12-28

## Context

Each repository in the family was re-deriving the same documents, the same
README shape and the same CI workflow. Copying from a sibling repository
copied its history as well as its conventions. A standard kept in a chat
log or in one repository's head is not a standard.

## Decision

Yardstick holds the documentation standard, the code standard and the
templates. A rule enters Yardstick only after one repository has applied
it and its CI has proved it works. Yardstick has no build and no runtime.

## Consequences

- A new repository starts from templates that are known to pass CI.
- Changing a standard is a deliberate act with an ADR, not a drift.
- Older repositories are aligned when next touched, never in a sweep that
  touches every repository at once.
- Yardstick can lag behind the repositories it measures; that is the
  intended direction of proof.
