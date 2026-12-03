# Sprint Plan

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start sprints -->
## Sprint 1: Sprint 1

Stand up sign-up/sign-in/sign-out, enforce per-user data privacy, and let users create their first list.

Capacity: 20 points · Committed: 19

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-001 | Story | Sign up with email and password | 5 | backend-agent | — |
| US-002 | Story | Sign in to my account | 3 | backend-agent | US-001 |
| US-003 | Story | Sign out and session expiry | 3 | backend-agent | US-002 |
| US-004 | Story | Keep each user's tasks private | 5 | security-agent | US-001, US-002 |
| US-009 | Story | Create a list or category | 3 | backend-agent | US-002 |

## Sprint 2: Sprint 2

Deliver core task management: add, edit, complete, delete, assign to a list, set priority and due date.

Capacity: 20 points · Committed: 19

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-005 | Story | Add a task | 5 | backend-agent | US-009 |
| US-006 | Story | Edit a task | 3 | backend-agent | US-005 |
| US-007 | Story | Mark a task complete or not complete | 2 | frontend-agent | US-005 |
| US-008 | Story | Delete a task | 3 | frontend-agent | US-005 |
| US-010 | Story | Assign a task to a list | 2 | frontend-agent | US-005, US-009 |
| US-012 | Story | Set a task's priority level | 2 | frontend-agent | US-005 |
| US-015 | Story | Set a due date on a task | 2 | frontend-agent | US-005 |

## Sprint 3: Sprint 3

Finish list management (rename/delete), add sort/filter, and ship the personal dashboard.

Capacity: 20 points · Committed: 18

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-011 | Story | Rename and delete a list | 5 | backend-agent | US-009 |
| US-013 | Story | Sort tasks | 3 | frontend-agent | US-005 |
| US-014 | Story | Filter tasks | 5 | backend-agent | US-005 |
| US-018 | Story | View my personal task dashboard | 5 | frontend-agent | US-005, US-009 |

## Sprint 4: Sprint 4

Deliver in-app and email reminders for upcoming due dates.

Capacity: 20 points · Committed: 16

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-016 | Story | Receive an in-app reminder | 8 | integration-agent | US-015 |
| ↳ US-016-T1 | Task | Implement due-date scan job in the reminder worker | — | backend-agent | — |
| ↳ US-016-T2 | Task | Implement GET /reminders/active endpoint | — | backend-agent | — |
| ↳ US-016-T3 | Task | Build in-app reminder notification component | — | frontend-agent | — |
| US-017 | Story | Receive an email reminder | 8 | integration-agent | US-016 |
| ↳ US-017-T1 | Task | Integrate SendGrid email send in the reminder worker | — | integration-agent | — |
| ↳ US-017-T2 | Task | Add reminder send idempotency | — | backend-agent | — |
| ↳ US-017-T3 | Task | Add graceful failure handling and admin logging for email sends | — | backend-agent | — |
| ↳ US-017-T4 | Task | Configure SENDGRID_API_KEY and Redis queue for the worker environment | — | devops-agent | — |

## Sprint 5: Sprint 5

Polish the responsive layout for desktop and mobile browsers.

Capacity: 20 points · Committed: 5

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-019 | Story | Use the app on desktop and mobile browsers | 5 | frontend-agent | US-018 |

## Unscheduled

_Nothing unscheduled._
<!-- sdlc:auto:end sprints -->
