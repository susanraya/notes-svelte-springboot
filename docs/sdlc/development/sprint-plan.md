# Sprint Plan

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start sprints -->
## Sprint 1: Sprint 1

Deliver the core notes experience end to end: local browser storage, create/view/edit/delete, the ordered flat list, no-login access, and the data-loss disclosure.

Capacity: 20 points · Committed: 20

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-001 | Story | Create a plain-text note | 3 | frontend-agent | US-007 |
| US-002 | Story | View a note | 2 | frontend-agent | US-001 |
| US-003 | Story | Edit an existing note | 3 | frontend-agent | US-002, US-004 |
| US-004 | Story | See all notes in a flat list ordered by most recently modified | 3 | frontend-agent | US-001 |
| US-005 | Story | Delete a note | 2 | frontend-agent | US-004 |
| US-007 | Story | Notes persist in browser storage on the device | 5 | frontend-agent | — |
| US-008 | Story | Understand that clearing browser data loses notes | 1 | frontend-agent | — |
| US-009 | Story | Open the app with no login or account | 1 | frontend-agent | — |

## Sprint 2: Sprint 2

Add keyword search and finish responsive layout polish for desktop and mobile.

Capacity: 20 points · Committed: 6

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-006 | Story | Search notes by keyword | 3 | frontend-agent | US-004 |
| US-010 | Story | Use the app on desktop and mobile browsers | 3 | frontend-agent | US-004 |

## Unscheduled

_Nothing unscheduled._
<!-- sdlc:auto:end sprints -->
