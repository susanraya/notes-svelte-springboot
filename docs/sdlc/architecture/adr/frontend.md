<!-- sdlc:auto:start adr -->
# ADR-0001: Use Svelte 5 for Frontend

Status: Accepted  
Date: 2026-12-11

## Context and Problem Statement

Which Frontend technology does the project use? Decided in architecture v1.

## Considered Options

- Svelte 5
- React
- Vue

## Decision Outcome

Chosen option: Svelte 5, because Built as a responsive SPA that handles all note CRUD, flat most-recently-modified ordering, keyword search, and the empty state, reading and writing directly to the browser's IndexedDB. Its small bundle suits a static, single-user, offline-capable app delivered from a CDN.

## Consequences

Smaller ecosystem than React, but ample for a plain-text notes app with no server state; keeps the download light for mobile browsers (NFR-002).
<!-- sdlc:auto:end adr -->