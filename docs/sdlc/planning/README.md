# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Core authoring experience: creating, viewing, and editing plain-text notes for a single user on a single device.

Scope: notes contain plain text only — no formatting, images, or attachments. Covers the full create/view/edit flow for a single note type.

**Related:** US-001, US-002, US-003

### EPIC-002 · approved · source: planning:EPIC-002

Presents notes as a single flat list ordered by most-recently-modified, with delete and simple keyword search; no folders, tags, or categories.

Scope: flat-list presentation and ordering, note deletion, and keyword search across note text. Explicitly excludes folders, tags, categories, and any advanced query features.

**Related:** US-004, US-005, US-006

### EPIC-003 · approved · source: planning:EPIC-003

Notes are stored locally in the browser on the user's device (e.g. IndexedDB/localStorage), with no server storage, accounts, sync, or backup.

Scope: local-only persistence between sessions on the same device/browser. If browser data is cleared, notes are lost — this trade-off is explicitly accepted by the user. Cloud backup and cross-device sync are out of scope.

**Related:** US-007, US-008

### EPIC-004 · approved · source: planning:EPIC-004

App opens with no login/account for a single user on a single device, delivered as a responsive web app for desktop and mobile browsers.

Scope: no sign-up/login/account step, no multi-user support, responsive layout for desktop and mobile. Explicitly excludes a native app and any payments or monetisation.

**Related:** US-009, US-010

### SPRINT-1 · approved · source: planning:Sprint 1

Sprint 1 (capacity 20) delivers the core end-to-end notes experience.

Goal (plan v1, approved): deliver local browser storage, create/view/edit/delete, the ordered flat list, no-login access, and the data-loss disclosure. Related_ids are inferred from this goal text matching story/epic titles (US-001–US-005, US-007–US-009 and their parent epics); the input's item list did not explicitly nest items under a sprint number, so this mapping should be confirmed against the actual sprint board. Keyword search (US-006) and responsive polish (US-010) are not covered in this sprint per the goal text.

**Related:** EPIC-001, US-001, US-002, US-003, EPIC-002, US-004, US-005, EPIC-003, US-007, US-008, EPIC-004, US-009

### SPRINT-2 · approved · source: planning:Sprint 2

Sprint 2 (capacity 20) adds keyword search and completes responsive layout polish.

Goal (plan v1, approved): add keyword search and finish responsive layout polish for desktop and mobile. Related_ids (US-006 search, US-010 responsive) are inferred from this goal text matching story titles, since the input's item list did not explicitly state which sprint each item belongs to; confirm against the actual sprint board.

**Related:** US-006, US-010
<!-- sdlc:auto:end narrative -->
