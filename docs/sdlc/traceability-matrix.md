# Traceability Matrix

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start legend -->
Built from recorded links, not written by a model: requirement key → plan item (`source_stable_key`) → development ticket (`stable_key`) → the ticket's test steps → the last live deployment that started after the work finished. **AC tests** counts the story's acceptance criteria that have a test case, and those whose test cases all passed in the latest finished E2E run. **Tests** counts the tests written for the story, and **Result** how many last passed, how many failed and when, as of this page's generation; the Documentation tab shows them live.
<!-- sdlc:auto:end legend -->

<!-- sdlc:auto:start matrix -->
| Requirement | Epic | Title | Plan items | Sprint | Design | Code | Commits | Ticket | Test step | Tests | Result | AC tests | Deployed |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| US-001 | EPIC-001 | Sign up with email and password | US-001 | 1 | POST /auth/signup, api, db, frontend, sessions, users | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-002 | EPIC-001 | Sign in to my account | US-002 | 1 | POST /auth/login, api, db, frontend, sessions, users | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-003 | EPIC-001 | Sign out and session expiry | US-003 | 1 | POST /auth/logout, api, frontend, sessions | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-004 | EPIC-001 | Keep each user's tasks private | US-004 | 1 | api, db, lists, reminders, tasks, users | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-005 | EPIC-002 | Add a task | US-005 | 2 | GET /tasks, POST /tasks, api, db, frontend, lists, tasks | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-006 | EPIC-002 | Edit a task | US-006 | 2 | PATCH /tasks/{id}, api, db, frontend, tasks | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-007 | EPIC-002 | Mark a task complete or not complete | US-007 | 2 | PATCH /tasks/{id}, api, frontend, tasks | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-008 | EPIC-002 | Delete a task | US-008 | 2 | DELETE /tasks/{id}, api, frontend, tasks | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-009 | EPIC-003 | Create a list or category | US-009 | 1 | GET /lists, POST /lists, api, db, frontend, lists | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-010 | EPIC-003 | Assign a task to a list | US-010 | 2 | PATCH /tasks/{id}, api, frontend, lists, tasks | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-011 | EPIC-003 | Rename and delete a list | US-011 | 3 | DELETE /lists/{id}, PATCH /lists/{id}, api, db, frontend, lists, tasks | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-012 | EPIC-004 | Set a task's priority level | US-012 | 2 | PATCH /tasks/{id}, POST /tasks, api, frontend, tasks | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-013 | EPIC-004 | Sort tasks | US-013 | 3 | GET /tasks, api, frontend, tasks | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-014 | EPIC-004 | Filter tasks | US-014 | 3 | GET /tasks, api, frontend, tasks | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-015 | EPIC-005 | Set a due date on a task | US-015 | 2 | PATCH /tasks/{id}, POST /tasks, api, frontend, tasks | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-016 | EPIC-005 | Receive an in-app reminder | US-016, US-016-T1, US-016-T2, US-016-T3 | 4 | GET /reminders/active, api, frontend, queue, reminders, tasks, worker | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-017 | EPIC-005 | Receive an email reminder | US-017, US-017-T1, US-017-T2, US-017-T3, US-017-T4 | 4 | db, email, queue, reminders, tasks, users, worker | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-018 | EPIC-006 | View my personal task dashboard | US-018 | 3 | GET /dashboard, api, frontend, lists, tasks | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-019 | EPIC-006 | Use the app on desktop and mobile browsers | US-019 | 5 | frontend | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
<!-- sdlc:auto:end matrix -->
