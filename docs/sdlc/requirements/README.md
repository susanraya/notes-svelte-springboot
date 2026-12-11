# Product Requirements

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Summary

### REQ-TECH-STACK · approved · source: requirements:technology-stack

Technology stack approved by the product owner; must be designed against exactly these choices with no substitutions.

- Backend: Spring Boot 4.1
- Cloud: AWS
- Database: PostgreSQL 16
- Frontend: Svelte 5
Requirements version 1, delivery scope marked 'lightweight'.

### REQ-SERVICES · approved · source: requirements:technology-stack

Explains how the two infrastructure services (AWS, PostgreSQL) are actually used given the app runs entirely client-side.

AWS is the only hosting option offered; since the app runs client-side, hosting is just delivering static files to one user's browser, which AWS does cheaply and reliably. PostgreSQL 16 is the only database option available but sits unused by the core app -- notes live in the browser, not in a database -- unless server-side backup or cross-device sync is added later, which is explicitly out of scope today.

**Related:** REQ-TECH-STACK

### REQ-SCOPE · approved · source: requirements:scope

Defines the capabilities in scope for this lightweight delivery and the items explicitly excluded.

In scope: create a plain-text note, view a note, edit an existing note, delete a note, keyword search across note text, flat list of notes ordered by most-recently-modified, responsive layout for desktop and mobile browsers, open the app with no login or account, notes kept in the browser's own storage with no server copy or backup.
Out of scope -- not to be designed or built: cloud backup / sync across devices, user accounts/login, rich-text or attachments.

### REQ-FEAT-OPENING · approved · source: requirements:functional:opening-the-app

Covers how the app is opened and how it adapts to different screen sizes.

- Open without login or account: app opens directly to the user's notes with no sign-up, login, or account step; single user, no multi-user features.
- Responsive desktop and mobile layout: layout adapts to screen size, staying usable and readable on both desktop and mobile browsers.

### REQ-FEAT-WRITING · approved · source: requirements:functional:writing-notes

Covers creating, viewing, and editing plain-text notes.

- Create a plain-text note: only plain text accepted, no formatting/images/attachments; saved note's most-recently-modified time is set so it appears at the top of the list.
- View a note: select a note from the list to open and read its full plain-text content.
- Edit an existing note: change and save text; updated text is stored and shown next time opened; most-recently-modified time updates, moving the note to the top of the list.

### REQ-FEAT-LIST-SEARCH · approved · source: requirements:functional:notes-list-and-search

Covers the flat notes list, deleting notes, and keyword search.

- Flat list of notes: all saved notes shown in a single flat list ordered most-recently-modified to least, no folders/tags/categories; empty state shown when there are no notes.
- Delete a note: user chooses to delete and confirms; note is removed from storage and no longer appears in the list.
- Search notes by keyword: enter a keyword to filter the list via simple keyword match across note text, no advanced query features; clearing the search restores the full flat list ordered by most-recently-modified.

### REQ-FEAT-SAVING · approved · source: requirements:functional:saving-on-device

Covers local persistence of notes and the absence of any backup guarantee.

- Notes persist on the device: saved in the browser's own storage so they remain available after the browser is closed and the app reopened on the same device and browser.
- No backup promised: app does not promise any server backup or cross-device sync; makes clear notes live only in this browser, so clearing the browser's data for the app removes all notes.

### REQ-NFR-001 · approved · source: requirements:nfr:NFR-001

Privacy requirement: notes must never leave the device.

[privacy] Notes stay only on the device: stored only in the browser's own storage on the user's device, with no server copy, no backup, and no transmission to any server, so a single user's private notes never leave the device.

**Related:** REQ-FEAT-SAVING

### REQ-NFR-002 · approved · source: requirements:nfr:NFR-002

Compatibility requirement: app must work on both desktop and mobile browsers.

[compatibility] Works on desktop and mobile browsers: runs as a responsive web application and remains usable and readable on both desktop and mobile browser screen sizes.

**Related:** REQ-FEAT-OPENING

### REQ-NFR-003 · approved · source: requirements:nfr:NFR-003

Accepted-risk requirement: no backup or cross-device sync; data loss on clearing browser storage is explicitly accepted.

[availability] (accepted risk) No backup or cross-device sync: the user has explicitly accepted that there is no server backup and no cross-device sync, so clearing the browser's data for the app removes all notes permanently; notes are available only in the one browser on the one device where they were created.

**Related:** REQ-FEAT-SAVING, REQ-SCOPE
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start summary -->
**Requirements version:** v1  
**Delivery scope:** lightweight  
**Approved:** 2026-12-11

**Capabilities in scope:** Create a plain-text note, View a note, Edit an existing note, Delete a note, Keyword search across note text, Flat list of notes ordered by most recently modified, Responsive layout for desktop and mobile browsers, Open the app with no login or account, Notes kept in the browser's own storage, with no server copy or backup

**Approved technology stack:**

| Layer | Choice | Rationale |
|---|---|---|
| backend | Spring Boot | — |
| cloud | AWS | AWS is the only hosting option offered, and it is more than enough to serve this small responsive web app to your browser. Because everything runs client-side, hosting is just delivering static files to one user, which AWS does cheaply and reliably. |
| database | PostgreSQL | Your notes are stored in the browser on the device, exactly as you accepted — so no database holds note data at all. PostgreSQL is the only database option available, and it simply sits unused by the core app unless you later decide to add server-side backup or cross-device sync, which today are explicitly out of scope. |
| frontend | Svelte | — |
<!-- sdlc:auto:end summary -->

<!-- sdlc:auto:start epics -->
## EPIC-001: Note Creation and Editing

Creating, viewing, and editing plain-text notes. Notes contain plain text only — no formatting, images, or attachments. This epic covers the core authoring experience for a single user on a single device.

### US-001: Create a plain-text note

**Priority:** critical

> As a notes user, I want to create a new plain-text note, so that I can capture something I want to remember.

| ID | Given | When | Then |
|---|---|---|---|
| AC-001 | I am on the notes app | I choose to create a new note and enter plain text | the note is saved and appears in my list of notes |
| AC-002 | I am creating a note | I type content into the note | only plain text is accepted — no formatting, images, or attachments are available |
| AC-003 | I create a note and save it | the note is saved | its most-recently-modified time is set so it appears at the top of the flat list |

### US-002: View a note

**Priority:** critical

> As a notes user, I want to open and read a note, so that I can see its full content.

| ID | Given | When | Then |
|---|---|---|---|
| AC-004 | I have at least one saved note | I select a note from the list | the full plain-text content of that note is displayed |

### US-003: Edit an existing note

**Priority:** high

> As a notes user, I want to edit the text of an existing note, so that I can keep it up to date.

| ID | Given | When | Then |
|---|---|---|---|
| AC-005 | I am viewing a saved note | I change its text and save | the updated text is stored and shown when I next open the note |
| AC-006 | I edit and save a note | the change is saved | the note's most-recently-modified time updates and it moves to the top of the flat list |
| AC-007 | This capability was surfaced as an assumption that users can edit as well as create and view notes | the edit feature is delivered | editing an existing note is supported as agreed in the confirmed understanding |

## EPIC-002: Note List, Ordering and Search

Presenting notes as a flat list ordered by most-recently-modified, deleting notes, and finding notes through simple keyword search across note text. There are no folders, tags, or categories.

### US-004: See all notes in a flat list ordered by most recently modified

**Priority:** critical

> As a notes user, I want to see my notes as a single flat list with the most recently modified first, so that I can quickly find what I was last working on.

| ID | Given | When | Then |
|---|---|---|---|
| AC-008 | I have several saved notes | I open the app or return to the list | all notes are shown in one flat list ordered from most-recently-modified to least |
| AC-009 | The confirmed understanding surfaced an assumption that the list is flat with no folders, tags, or categories | I view the list | no folders, tags, or categories are offered — only the single flat list |
| AC-010 | I have no saved notes | I open the app | an empty state is shown indicating there are no notes yet |

### US-005: Delete a note

**Priority:** high

> As a notes user, I want to delete a note I no longer need, so that my list stays relevant.

| ID | Given | When | Then |
|---|---|---|---|
| AC-011 | I am viewing or selecting a note | I choose to delete it and confirm | the note is removed from storage and no longer appears in the list |
| AC-012 | This capability was surfaced as an assumption that users can delete notes | the delete feature is delivered | deleting an existing note is supported as agreed in the confirmed understanding |

### US-006: Search notes by keyword

**Priority:** high

> As a notes user, I want to search across my notes by keyword, so that I can find a note without scrolling the whole list.

| ID | Given | When | Then |
|---|---|---|---|
| AC-013 | I have notes containing various text | I enter a keyword into the search | the list shows only notes whose text matches the keyword |
| AC-014 | The confirmed understanding surfaced an assumption that search is a simple keyword match across note text | I search | matching is a simple keyword match against the note text, with no advanced query features |
| AC-015 | I have an active search | I clear the search | the full flat list ordered by most-recently-modified is shown again |

## EPIC-003: Local Browser Storage

Notes are stored locally in the browser on the user's device (for example IndexedDB or localStorage). There is no server-side storage, no account, no cross-device sync, and no backup. If browser data is cleared the notes are lost, which the user has explicitly accepted. Cloud backup and sync across devices are out of scope.

### US-007: Notes persist in browser storage on the device

**Priority:** critical

> As a notes user, I want my notes to remain available after I close and reopen the browser on this device, so that I don't lose them between sessions.

| ID | Given | When | Then |
|---|---|---|---|
| AC-016 | I have created notes | I close the browser and reopen the app on the same device and browser | my notes are still present |
| AC-017 | The confirmed understanding assumes storage is browser-local (IndexedDB/localStorage) | notes are saved | they are stored only in the browser's own storage on the device, with no server copy and no backup |

### US-008: Understand that clearing browser data loses notes

**Priority:** medium

> As a notes user, I want to understand that my notes live only in this browser and are lost if browser data is cleared, so that I am not surprised by data loss, having accepted this trade-off.

| ID | Given | When | Then |
|---|---|---|---|
| AC-018 | The user has explicitly accepted that clearing browser data loses notes and that there is no backup or sync | the app is used | the app does not promise any server backup or cross-device sync, and clearing the browser's data for this app removes all notes |

## EPIC-004: App Access and Responsive Platform

The app opens with no login or account, for a single user on a single device, and is delivered as a responsive web application usable on desktop and mobile browsers. No native app. No payments or monetisation of any kind.

### US-009: Open the app with no login or account

**Priority:** critical

> As a single user, I want to open the app and start using it immediately without any login or account, so that there is no friction and the app stays simple.

| ID | Given | When | Then |
|---|---|---|---|
| AC-019 | I open the app on my device | the app loads | I reach my notes directly with no sign-up, login, or account step |
| AC-020 | The confirmed understanding assumes a single user on a single device with no multi-user support | I use the app | there is no concept of multiple user accounts and no multi-user features |

### US-010: Use the app on desktop and mobile browsers

**Priority:** high

> As a notes user, I want the app to work well on both desktop and mobile browser screen sizes, so that I can use it on whatever device I have.

| ID | Given | When | Then |
|---|---|---|---|
| AC-021 | I open the app on a desktop browser | the app loads | the layout is usable and readable at desktop screen sizes |
| AC-022 | I open the app on a mobile browser | the app loads | the layout adapts responsively and remains usable at mobile screen sizes |
| AC-023 | The confirmed understanding assumes a responsive web app with no native app and no payments | the app is delivered | it is a responsive web application only, with no native mobile/desktop app and no payments or monetisation |
<!-- sdlc:auto:end epics -->
