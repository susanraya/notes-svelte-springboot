<!-- sdlc:auto:start adr -->
# ADR-0003: Use PostgreSQL 16 for Database

Status: Accepted  
Date: 2026-12-11

## Context and Problem Statement

Which Database technology does the project use? Decided in architecture v1.

## Considered Options

- PostgreSQL 16
- None needed for this release

## Decision Outcome

Chosen option: PostgreSQL 16, because Provisioned by the approved stack and reserved for a future server-side backup/sync feature; in this release it stores no note data because all notes are kept in the browser (NFR-001).

## Consequences

An idle managed database carries cost with no current function, accepted because the stack is fixed and it de-risks the out-of-scope sync path.
<!-- sdlc:auto:end adr -->