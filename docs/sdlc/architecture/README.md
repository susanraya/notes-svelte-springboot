# Architecture

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Overview

### ARCH-OVERVIEW · approved · source: architecture:summary

Approved architecture (v1) for a lightweight, single-user, client-side notes app: all CRUD, search, and ordering live entirely in browser IndexedDB on one device, with no login, server copy, backup, or sync.

A Svelte 5 responsive SPA delivers the entire experience (create/view/edit/delete, flat most-recently-modified ordering, search). A Spring Boot 4.1 backend is provisioned only for a liveness endpoint and as a seam for future (out-of-scope) sync, holding no note data. PostgreSQL 16 is provisioned but unused by the core app. Everything is hosted on AWS: the SPA is static files on one origin, the API runs on a separate origin. Privacy (NFR-001) is met by construction since notes never leave the device; the accepted no-backup risk (NFR-003) is surfaced in the UI.

**Related:** US-001, US-002, US-003, US-004, US-005, US-006, US-007, US-010

### ARCH-COMPONENT-SPA · approved · source: architecture:components:spa

Notes SPA (Svelte 5) delivers the full notes experience client-side: CRUD, flat most-recently-modified list, search, responsive layout, empty state, and an explicit no-backup disclosure.

Component: spa. Technology: Svelte 5. Responsibilities: create/view/edit/delete plain-text notes, flat list ordered by most-recently-modified, keyword search, responsive desktop/mobile layout, empty state, and a clear in-UI statement that notes live only in this browser with no backup. Reads and writes all note data directly in local browser storage; no backend calls for normal note operations.

**Related:** US-001, US-003, US-005, US-006, US-007, US-010

### ARCH-COMPONENT-BROWSER-STORE · approved · source: architecture:components:browser_store

Browser Local Storage (IndexedDB) persists all note records on-device so they survive closing/reopening the app in the same browser.

Component: browser_store. Technology: IndexedDB (browser-native). Persists note records on the device inside the browser's own storage. No server copy, no backup -- this is the mechanism by which NFR-001 (privacy by construction) and NFR-003 (accepted no-backup risk) are realized.

**Related:** US-001

### ARCH-COMPONENT-BACKEND · approved · source: architecture:components:backend

Spring Boot API is a minimal server exposing only a liveness endpoint; it holds no note data and is not called during normal note operations.

Component: backend. Technology: Spring Boot 4.1. Purpose: exposes a liveness/health endpoint and acts as the future seam for server-side backup/sync, which is explicitly out of scope for this release. Holds no note data.

### ARCH-COMPONENT-DB · approved · source: architecture:components:db

PostgreSQL is provisioned per the approved stack but stores no note data in this release; it exists only as a seam for future out-of-scope backup/sync.

Component: db. Technology: PostgreSQL 16. Provisioned by the approved stack but unused by the core app: notes are kept entirely client-side, so this database stores nothing today. Reserved for a future, explicitly out-of-scope, backup/sync feature.

### ARCH-PATH-CREATE · approved · source: architecture:critical_paths:create_and_persist

Critical path: user enters plain text, saves, note is written to IndexedDB with timestamps and appears at the top of the flat list.

User enters plain text, saves, the note is written to IndexedDB with created/modified timestamps and appears at the top of the flat list. Supports US-001 (create) and US-007 (most-recently-modified ordering).

**Related:** US-001, US-007

### ARCH-PATH-EDIT · approved · source: architecture:critical_paths:edit

Critical path: user opens a saved note, edits text, saves; record updates modified time and moves to the top of the list.

User opens a saved note, changes text, saves; the record is updated with a new modified time and moves to the top of the list. Supports US-003 (edit).

**Related:** US-003

### ARCH-PATH-SEARCH · approved · source: architecture:critical_paths:search

Critical path: keyword search filters the list to notes containing the keyword; clearing restores the full ordered list.

User types a keyword, the list filters to notes whose text contains the keyword; clearing restores the full ordered list. Supports US-006 (search).

**Related:** US-006

### ARCH-PATH-DELETE · approved · source: architecture:critical_paths:delete

Critical path: user confirms deletion, the record is removed from IndexedDB and disappears from the list.

User chooses delete, confirms, and the record is removed from IndexedDB and disappears from the list. Supports US-005 (delete with confirmation).

**Related:** US-005

### ARCH-ENTITY-NOTE · approved · source: architecture:entities:note

Single data entity: note, with id, text, created_at, and modified_at, stored entirely client-side.

Entity: note. Fields: id, text, created_at, modified_at. Underpins create (US-001), edit (US-003), delete (US-005), search (US-006), and most-recently-modified ordering (US-007). No other entities are defined; the data model holds no user/account data, consistent with the no-login requirement.

**Related:** US-001, US-003, US-005, US-006, US-007

### ARCH-ENDPOINT-HEALTH · approved · source: architecture:endpoints:health

GET /health is the only API endpoint: a liveness probe for the Spring Boot backend, carrying no note data.

Endpoint: GET /health. Purpose: liveness probe for the Spring Boot backend so AWS can monitor the provisioned service. Returns status only; carries no note data. No other endpoints are defined, since note data never reaches the backend in this release.

### ARCH-DEPLOYMENT-TOPOLOGY · approved · source: architecture:deployment_nodes

Three AWS deployment nodes: static SPA hosting, a Spring Boot API node, and a provisioned-but-unused PostgreSQL instance.

Nodes: (1) SPA Static Hosting -- AWS S3 + CloudFront, static site on one origin, serving the static build of the Svelte 5 SPA. (2) Spring Boot API -- AWS Elastic Beanstalk or ECS Fargate, on a separate origin, running Java 21 / Spring Boot 4.1. (3) PostgreSQL -- AWS RDS for PostgreSQL 16. The SPA and API are on separate origins; the API and database carry no note data in this release.

### ARCH-TECH-FRONTEND · approved · source: architecture:technology_decisions:frontend

Frontend technology decision: Svelte 5, chosen over React/Vue for small bundle size suited to a static, single-user, offline-capable app on a CDN.

Decision: Svelte 5 (alternatives considered: React, Vue). Rationale: built as a responsive SPA handling all note CRUD, flat most-recently-modified ordering, keyword search, and the empty state, reading/writing directly to the browser's IndexedDB; its small bundle suits a static, single-user, offline-capable app delivered from a CDN.

**Related:** US-001, US-003, US-005, US-006, US-007, US-010

### ARCH-TECH-BACKEND · approved · source: architecture:technology_decisions:backend

Backend technology decision: Spring Boot 4.1, chosen over Quarkus/Micronaut to expose a liveness endpoint and serve as the seam for future sync.

Decision: Spring Boot 4.1 (alternatives considered: Quarkus, Micronaut). Rationale: provisioned to expose a liveness endpoint and to stand as the clean seam for the out-of-scope backup/sync capability; it holds no note data because notes live client-side.

### ARCH-TECH-DATABASE · approved · source: architecture:technology_decisions:database

Database technology decision: PostgreSQL 16, provisioned per the approved stack with no alternatives needed for this release since it is unused.

Decision: PostgreSQL 16 (alternatives: none needed for this release). Rationale: provisioned by the approved stack and reserved for a future server-side backup/sync feature; in this release it stores no note data because all notes are kept in the browser (NFR-001).

### ARCH-TECH-CLOUD · approved · source: architecture:technology_decisions:cloud

Cloud technology decision: AWS, chosen over Azure/GCP to host the SPA as static files and the API on a separate origin cheaply for a single-user app.

Decision: AWS (alternatives considered: Azure, GCP). Rationale: hosts the SPA as static files via S3/CloudFront on one origin and the Spring Boot API on a separate origin, cheaply serving a single user's browser; everything meaningful runs client-side.
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start building-blocks -->
## Building Block View

| ID | Name | Technology | Responsibility | Depends on |
|---|---|---|---|---|
| spa | Notes SPA | Svelte 5 | Delivers the entire notes experience: create/view/edit/delete plain-text notes, flat list ordered by most-recently-modified, keyword search, responsive desktop/mobile layout, empty state, and a clear statement that notes live only in this browser with no backup. Reads and writes all note data in local browser storage. | — |
| browser_store | Browser Local Storage (IndexedDB) | IndexedDB (browser-native) | Persists note records on the device inside the browser's own storage so they survive closing and reopening the app on the same device and browser. No server copy, no backup (NFR-001, NFR-003). | — |
| backend | Spring Boot API | Spring Boot 4.1 | Minimal server that exposes a liveness/health endpoint and acts as the future seam for server-side backup/sync (explicitly out of scope today). Holds no note data and is not called during normal note operations. | db |
| db | PostgreSQL (provisioned, unused) | PostgreSQL 16 | Relational database provisioned by the approved stack but unused by the core app: it stores no note data because notes are kept client-side. Present only as the seam for future out-of-scope backup/sync. | — |

```mermaid
graph TD
  c_spa["Notes SPA"]
  c_browser_store["Browser Local Storage (IndexedDB)"]
  c_backend["Spring Boot API"]
  c_db["PostgreSQL (provisioned, unused)"]
  c_backend --> c_db
```
<!-- sdlc:auto:end building-blocks -->

<!-- sdlc:auto:start runtime -->
## Runtime View

### Create and persist a plain-text note

User enters plain text, saves, the note is written to IndexedDB with created/modified timestamps and appears at the top of the flat list (US-001, US-007).

- **Components:** spa, browser_store
- **Modules:** NoteEditor.svelte, noteStore.ts, indexedDbRepo.ts
- **Key functions:** createNote(text), putNote(record), refreshList()

```mermaid
sequenceDiagram
  participant U as User
  participant SPA as Notes SPA
  participant IDB as IndexedDB
  U->>SPA: Enter plain text and save
  SPA->>SPA: Build record with timestamps
  SPA->>IDB: putNote(record)
  IDB-->>SPA: ok
  SPA->>SPA: Re-sort list by modified desc
  SPA-->>U: Show note at top of list
```

### Edit an existing note

User opens a saved note, changes text, saves; the record is updated with a new modified time and moves to the top of the list (US-003).

- **Components:** spa, browser_store
- **Modules:** NoteEditor.svelte, noteStore.ts, indexedDbRepo.ts
- **Key functions:** loadNote(id), updateNote(id, text), putNote(record)

```mermaid
sequenceDiagram
  participant U as User
  participant SPA as Notes SPA
  participant IDB as IndexedDB
  U->>SPA: Open note and edit text
  SPA->>IDB: getNote(id)
  IDB-->>SPA: record
  U->>SPA: Save changes
  SPA->>SPA: Set modified time to now
  SPA->>IDB: putNote(record)
  IDB-->>SPA: ok
  SPA-->>U: Show updated note at top
```

### Keyword search across note text

User types a keyword, the list filters to notes whose text contains the keyword; clearing restores the full ordered list (US-006).

- **Components:** spa, browser_store
- **Modules:** SearchBar.svelte, noteStore.ts
- **Key functions:** getAllNotes(), filterByKeyword(notes, term), clearSearch()

```mermaid
sequenceDiagram
  participant U as User
  participant SPA as Notes SPA
  participant IDB as IndexedDB
  U->>SPA: Type keyword
  SPA->>IDB: getAllNotes()
  IDB-->>SPA: notes
  SPA->>SPA: Keep notes whose text contains term
  SPA-->>U: Show filtered list
  U->>SPA: Clear search
  SPA-->>U: Show full list ordered by modified desc
```

### Delete a note with confirmation

User chooses delete, confirms, and the record is removed from IndexedDB and disappears from the list (US-005).

- **Components:** spa, browser_store
- **Modules:** NoteList.svelte, ConfirmDialog.svelte, indexedDbRepo.ts
- **Key functions:** confirmDelete(id), deleteNote(id), refreshList()

```mermaid
sequenceDiagram
  participant U as User
  participant SPA as Notes SPA
  participant IDB as IndexedDB
  U->>SPA: Choose delete
  SPA-->>U: Ask to confirm
  U->>SPA: Confirm
  SPA->>IDB: deleteNote(id)
  IDB-->>SPA: ok
  SPA-->>U: Remove note from list
```
<!-- sdlc:auto:end runtime -->

<!-- sdlc:auto:start deployment-view -->
## Deployment View

| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| SPA Static Hosting | AWS S3 + CloudFront (static site, one origin) | Static build of Svelte 5 SPA | CDN edge delivery; serves one user cheaply | dev |
| Spring Boot API | AWS Elastic Beanstalk (or ECS Fargate), separate origin | Java 21 / Spring Boot 4.1 | Single small instance; health endpoint only | dev |
| PostgreSQL | AWS RDS for PostgreSQL 16 | PostgreSQL 16 | Single small instance; unused by core app | dev |

| Source | Target | Protocol |
|---|---|---|
| SPA Static Hosting | Spring Boot API | HTTPS |
| Spring Boot API | PostgreSQL | TCP/5432 (TLS) |

```mermaid
graph LR
  n_SPA_Static_Hosting["SPA Static Hosting<br/>AWS S3 + CloudFront (static site, one origin)"]
  n_Spring_Boot_API["Spring Boot API<br/>AWS Elastic Beanstalk (or ECS Fargate), separate origin"]
  n_PostgreSQL["PostgreSQL<br/>AWS RDS for PostgreSQL 16"]
  n_SPA_Static_Hosting -->|"HTTPS"| n_Spring_Boot_API
  n_Spring_Boot_API -->|"TCP/5432 (TLS)"| n_PostgreSQL
```
<!-- sdlc:auto:end deployment-view -->

<!-- sdlc:auto:start decisions -->
## Architecture Decisions

| Layer | Choice | ADR |
|---|---|---|
| Frontend | Svelte 5 | [ADR-0001](adr/frontend.md) |
| Backend | Spring Boot 4.1 | [ADR-0002](adr/backend.md) |
| Database | PostgreSQL 16 | [ADR-0003](adr/database.md) |
| Cloud | AWS | [ADR-0004](adr/cloud.md) |
<!-- sdlc:auto:end decisions -->

<!-- sdlc:auto:start links -->
## Related Documents

- [Data Model](data-model.md)
- [API Specification](api/openapi.yaml)
- [Architecture Decision Records](adr/README.md)
<!-- sdlc:auto:end links -->
