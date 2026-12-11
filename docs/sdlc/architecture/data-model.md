# Data Model

<!-- sdlc:auto:start entities -->
### note

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid (string) | True | — | False |
| text | text (plain text only) | False | — | False |
| created_at | timestamp (ISO string) | False | — | False |
| modified_at | timestamp (ISO string) | False | — | False |
<!-- sdlc:auto:end entities -->

<!-- sdlc:auto:start relationships -->
_No relationships recorded._
<!-- sdlc:auto:end relationships -->

<!-- sdlc:auto:start er-diagram -->
```mermaid
erDiagram
  note {
    uuid__string_ id PK
    text__plain_text_only_ text
    timestamp__ISO_string_ created_at
    timestamp__ISO_string_ modified_at
  }
```
<!-- sdlc:auto:end er-diagram -->
