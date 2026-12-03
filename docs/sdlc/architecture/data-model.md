# Data Model

<!-- sdlc:auto:start entities -->
### users

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| email | varchar | False | — | False |
| password_hash | varchar | False | — | False |
| created_at | timestamptz | False | — | False |

### sessions

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| user_id | uuid | False | users.id | False |
| token | varchar | False | — | False |
| expires_at | timestamptz | False | — | False |
| revoked | boolean | False | — | False |
| last_active_at | timestamptz | False | — | False |

### lists

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| user_id | uuid | False | users.id | False |
| name | varchar | False | — | False |
| is_default | boolean | False | — | False |
| created_at | timestamptz | False | — | False |

### tasks

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| user_id | uuid | False | users.id | False |
| list_id | uuid | False | lists.id | False |
| title | varchar | False | — | False |
| notes | text | False | — | True |
| due_date | timestamptz | False | — | True |
| priority | varchar | False | — | False |
| is_complete | boolean | False | — | False |
| created_at | timestamptz | False | — | False |
| updated_at | timestamptz | False | — | False |

### reminders

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| task_id | uuid | False | tasks.id | False |
| user_id | uuid | False | users.id | False |
| remind_at | timestamptz | False | — | False |
| email_sent | boolean | False | — | False |
| in_app_seen | boolean | False | — | False |
| created_at | timestamptz | False | — | False |
<!-- sdlc:auto:end entities -->

<!-- sdlc:auto:start relationships -->
| Source | Target | Type |
|---|---|---|
| users | sessions | one-to-many |
| users | lists | one-to-many |
| users | tasks | one-to-many |
| lists | tasks | one-to-many |
| tasks | reminders | one-to-many |
<!-- sdlc:auto:end relationships -->

<!-- sdlc:auto:start er-diagram -->
```mermaid
erDiagram
  users {
    uuid id PK
    varchar email
    varchar password_hash
    timestamptz created_at
  }
  sessions {
    uuid id PK
    uuid user_id FK
    varchar token
    timestamptz expires_at
    boolean revoked
    timestamptz last_active_at
  }
  lists {
    uuid id PK
    uuid user_id FK
    varchar name
    boolean is_default
    timestamptz created_at
  }
  tasks {
    uuid id PK
    uuid user_id FK
    uuid list_id FK
    varchar title
    text notes
    timestamptz due_date
    varchar priority
    boolean is_complete
    timestamptz created_at
    timestamptz updated_at
  }
  reminders {
    uuid id PK
    uuid task_id FK
    uuid user_id FK
    timestamptz remind_at
    boolean email_sent
    boolean in_app_seen
    timestamptz created_at
  }
  users ||--o{ sessions : "one-to-many"
  users ||--o{ lists : "one-to-many"
  users ||--o{ tasks : "one-to-many"
  lists ||--o{ tasks : "one-to-many"
  tasks ||--o{ reminders : "one-to-many"
```
<!-- sdlc:auto:end er-diagram -->
