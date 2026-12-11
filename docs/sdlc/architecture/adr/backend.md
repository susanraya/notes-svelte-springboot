<!-- sdlc:auto:start adr -->
# ADR-0002: Use Spring Boot 4.1 for Backend

Status: Accepted  
Date: 2026-12-11

## Context and Problem Statement

Which Backend technology does the project use? Decided in architecture v1.

## Considered Options

- Spring Boot 4.1
- Quarkus
- Micronaut

## Decision Outcome

Chosen option: Spring Boot 4.1, because Provisioned to expose a liveness endpoint and to stand as the clean seam for the out-of-scope backup/sync capability; it holds no note data because notes live client-side.

## Consequences

Heavier than needed for a single health endpoint today, but it is the approved backend and avoids rework if server-side sync is approved later.
<!-- sdlc:auto:end adr -->