# Product Requirements

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Summary

### REQ-STACK · approved · source: requirements:technology-stack

Product owner approved a fixed technology stack: FastAPI backend, AWS cloud, PostgreSQL database, React frontend. Design and build must use exactly these, no substitutions.

- Backend: FastAPI 0.115 -- lean Python framework for auth, per-user task storage, and a scheduled reminder job; platform default.
- Cloud: AWS -- hosts web app, database, and reminder worker; platform default; AWS email/storage services map to reminder needs; low cost at modest scale.
- Database: PostgreSQL 16 -- relational fit for users/lists/tasks with due date, priority, status fields; enforces per-user data separation; platform default; room to grow (e.g. full-text search).
- Frontend: React 19 -- supports fast, interactive UI for add/check-off/reorder/filter without full reloads; rich ecosystem for calendar/date-picker/drag-reorder components; platform default.

### REQ-SERVICES · approved · source: requirements:services

Two runtime services are approved: a transactional email provider for reminders and Redis used as a queue for scheduling. Required API keys/env vars are named explicitly.

- Email: SendGrid (SaaS), env var SENDGRID_API_KEY -- delivers due-date reminder emails reliably.
- Queue: Redis as a queue (container redis:7-alpine) -- runs the background reminder-scheduling worker inside the platform without an external service.
- Required API keys/env vars for the app: REDIS_URL, SENDGRID_API_KEY.

### REQ-SCOPE · approved · source: requirements:scope

Delivery scope is lightweight. In-scope capabilities cover account sign-up/login, private per-user tasks, lists, priorities, sorting/filtering, and a dashboard. Native mobile app with push notifications is explicitly out of scope.

In scope: email/password sign-up and login; private per-user task space; add/edit/complete/delete tasks; task details (title, notes, due date, priority, completion status); create/manage multiple lists/categories; assign tasks to a list; set task priority; sort and filter tasks; personal task dashboard.
Out of scope: native mobile app with push notifications (equivalents are email and in-app reminders only, per planning assumption).

### REQ-FEAT-AUTH · approved · source: requirements:Sign-in & accounts

Covers account creation, sign-in, and session/sign-out behavior, including validation and error handling.

- Sign up with email and password: creates account and signs user into their private task space if email/password are valid and email is unused; refused with field-level correction prompt if email already registered or email/password invalid.
- Sign in: registered user signs in with email/password and reaches personal task dashboard; non-matching details are refused.
- Sign out and session handling: user can sign out ending the session immediately; session also ends after a period of inactivity; in both cases user must sign in again to reach any task data.

### REQ-FEAT-TASKS · approved · source: requirements:Tasks

Covers full task lifecycle: creation, editing, completion toggling, deletion, and priority assignment.

- Add a task: title plus optional notes, due date, priority, and list; saved as not complete and appears in chosen list; no title is rejected; missing list/priority defaults to a default list and default priority.
- Edit a task: owner can change title, notes, due date, priority, or list; updated values persist; clearing the title is rejected with a prompt to provide one.
- Complete or reopen a task: toggle between complete and not complete; completed tasks are visually distinguished and can be reverted.
- Delete a task: owner deletes after confirmation; task is removed from all lists/views; cancelling leaves it unchanged.
- Set a task priority: priority chosen when adding/editing from available options; saved and shown wherever the task appears.

### REQ-FEAT-LISTS · approved · source: requirements:Lists & categories

Covers creating, renaming, deleting lists/categories, and assigning or moving tasks between them.

- Create a list or category: named list becomes available to assign tasks to; submitting without a name is rejected with a prompt.
- Assign a task to a list: task can be placed in or moved between lists; appears under the new list and no longer under the previous one.
- Rename or delete a list: rename shown everywhere the list appears; deleting a list with tasks tells the user how tasks are handled and lets them choose to move tasks to a default list or delete them.

### REQ-FEAT-SORTFILTER · approved · source: requirements:Sorting & filtering

Covers sorting task views by due date or priority and filtering by list, priority, completion status, or due-date range.

- Sort tasks: sort by due date or by priority level so most pressing items appear first.
- Filter tasks: filter by list, priority, completion status, or a due-date range so only matching tasks show; filter can be cleared to show all tasks again.

### REQ-FEAT-REMINDERS · approved · source: requirements:Due dates & reminders

Covers setting due dates and the two reminder channels (in-app and email) triggered at the reminder time.

- Set a due date: optional; when set, saved and displayed with the task; left empty, task saves with no due date and no reminder is scheduled.
- In-app reminders: when a task's reminder time is reached, an in-app reminder is shown while the user is using the app.
- Email reminders: when the reminder time is reached, an email is sent to the account's email address through the configured transactional email service; an already-sent reminder is not re-sent unless the task changes.

### REQ-FEAT-DASHBOARD · approved · source: requirements:Dashboard

Covers the personal task dashboard shown on opening the app, including the empty-state experience for new users.

- Personal task dashboard: signed-in user sees own tasks including outstanding and upcoming due items, with access to their lists.
- A user with no tasks sees an empty state guiding them to create their first list or task.

### NFR-001 · approved · source: requirements:NFR-001

[security] Passwords must never be stored in readable form.

Account passwords are kept only in hashed form so they cannot be recovered even by someone with access to the stored data.

### NFR-002 · approved · source: requirements:NFR-002

[security] Sessions must end on sign-out and expire after inactivity.

Signing out ends the session immediately; a session also expires after a period of inactivity. In both cases the user must sign in again before reaching any task data.

### NFR-003 · approved · source: requirements:NFR-003

[security] Sign-in failure messaging must not reveal which field was wrong.

When sign-in details do not match an account, the user is shown a single generic incorrect-credentials message without indicating whether the email or password was the problem.

### NFR-004 · approved · source: requirements:NFR-004

[privacy] Per-user data isolation is required across tasks, lists, and reminders.

A signed-in user can see and change only the tasks, lists and reminders belonging to their own account; no other user can see, retrieve, or modify another person's data.

### NFR-005 · approved · source: requirements:NFR-005

[availability] Email reminder failures must not disrupt the app.

If the email service is unavailable or not configured with a valid key when a reminder triggers, the failure is handled gracefully, the in-app reminder is still shown, and the problem is logged for an administrator.

### NFR-006 · approved · source: requirements:NFR-006

[compatibility] App must work responsively on desktop and mobile browsers.

The app is a responsive web application whose layout adapts to desktop and smaller mobile browser screens, keeping all task, list, sort and filter actions usable on each.

### NFR-007 · approved · source: requirements:NFR-007

[scalability] Built for standard small-to-medium web scale, no larger target specified.

The app serves many separate individual users each managing their own private tasks, at standard small-to-medium web scale, with no larger scale target specified.
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start summary -->
**Requirements version:** v1  
**Delivery scope:** lightweight  
**Approved:** 2026-12-03

**Capabilities in scope:** Email and password sign-up and login, Private, per-user task space, Add, edit, complete, and delete tasks, Task details: title, notes, due date, priority, completion status, Create and manage multiple lists/categories, Assign tasks to a list/category, Set task priority levels, Sort and filter tasks, Personal task dashboard

**Approved technology stack:**

| Layer | Choice | Rationale |
|---|---|---|
| backend | FastAPI | The server mostly needs to do straightforward work: sign users in, store and return each person's private tasks, and run a scheduled job that checks due dates and sends reminders. FastAPI is a lean, well-documented Python framework that covers exactly this, pairs naturally with a background worker for the reminder scheduling, and is the platform default so it builds without custom setup. |
| cloud | AWS | You need somewhere reliable to run the web app, the database and the reminder worker, with room to grow and no vendor surprises. AWS covers all of it, is the platform default, and its email and storage services are the ones your reminder and future needs map onto cleanly. For a free app at modest scale it keeps monthly cost low while leaving headroom. |
| database | PostgreSQL | Your data is naturally tabular and relational — users own lists, lists own tasks, each task has a due date, priority and status — and you need reliable filtering and sorting on those fields. PostgreSQL does exactly this dependably, enforces that one user's tasks stay separate, and is the platform default. It also leaves room to grow (full-text notes search, later features) without switching databases. |
| frontend | React | Your product is a responsive web app that has to feel quick on both desktop and phone browsers as people add, check off, re-order, and filter tasks without full page reloads. React handles that kind of interactive, constantly-changing screen well and is the richest ecosystem for ready-made calendar, date-picker and drag-to-reorder pieces you'll want for due dates and lists. It is also the platform default here, so nothing custom is needed to build it. |
<!-- sdlc:auto:end summary -->

<!-- sdlc:auto:start epics -->
## EPIC-001: Account Access and Authentication

Individual users sign up for and sign in to their own account using email and password. Each account is private: a signed-in user only ever sees their own data. Sign-in and session security are expressed as outcomes the user can verify — sessions expire, signing out ends the session, passwords are stored hashed.

Assumption: Authentication is by email and password only; there is no social login or single sign-on in this first version. Assumption: the app is free, so there are no payment, billing, or subscription steps anywhere in sign-up or account management.

### US-001: Sign up with email and password

**Priority:** critical

> As a new visitor, I want to create an account using my email address and a password, so that I can start managing my own private tasks.

| ID | Given | When | Then |
|---|---|---|---|
| AC-001 | I am on the sign-up page and no account exists for my email | I enter a valid email and a password that meets the stated requirements and submit | my account is created, my password is stored only in hashed form, and I am signed in to my private task space |
| AC-002 | I am on the sign-up page | I enter an email that already has an account | the account is not created and I am told the email is already registered |
| AC-003 | I am on the sign-up page | I enter an invalid email or a password that does not meet the stated requirements | the account is not created and I am shown which field needs to be corrected |

### US-002: Sign in to my account

**Priority:** critical

> As a registered user, I want to sign in with my email and password, so that I can access my private tasks.

| ID | Given | When | Then |
|---|---|---|---|
| AC-004 | I have an account | I enter my correct email and password on the sign-in page | I am signed in and taken to my personal task dashboard |
| AC-005 | I am on the sign-in page | I enter an email or password that does not match an account | I am not signed in and I am shown a generic message that the credentials are incorrect without revealing which field was wrong |

### US-003: Sign out and session expiry

**Priority:** high

> As a signed-in user, I want my session to end when I sign out and to expire after inactivity, so that my tasks stay protected on shared or unattended devices.

| ID | Given | When | Then |
|---|---|---|---|
| AC-006 | I am signed in | I choose to sign out | my session ends and I must sign in again to reach any of my task data |
| AC-007 | I am signed in and my session has reached its expiry period of inactivity | I next try to use the app | my expired session is rejected and I am prompted to sign in again |

### US-004: Keep each user's tasks private

**Priority:** critical

> As a user, I want my tasks, lists, and reminders to be visible only to me, so that no other user of the app can see or change my data.

| ID | Given | When | Then |
|---|---|---|---|
| AC-008 | I am signed in | I view my tasks and lists | I see only the tasks and lists that belong to my own account |
| AC-009 | another user is signed in to their own account | they use the app | they cannot see, retrieve, or modify any of my tasks or lists |

## EPIC-002: Task Management

The core of the app: a signed-in user can add, edit, complete, and delete tasks. Each task has a title, optional notes, an optional due date, a priority level, a completion status, and belongs to a list/category the user owns.

Assumption: a task has title, optional notes, due date, priority, completion status, and belongs to a list/category; the user can edit all of these fields.

### US-005: Add a task

**Priority:** critical

> As a signed-in user, I want to create a new task with its details, so that I can track something I need to do.

| ID | Given | When | Then |
|---|---|---|---|
| AC-010 | I am signed in and have at least one list | I create a task with a title and optionally add notes, a due date, a priority, and a list | the task is saved to my account with a completion status of not complete and appears in the chosen list |
| AC-011 | I am adding a task | I submit without a title | the task is not saved and I am prompted to provide a title |
| AC-012 | I am adding a task and do not choose a list or priority | I save the task | the task is created in a default list and with a default priority |

### US-006: Edit a task

**Priority:** high

> As a signed-in user, I want to change the details of an existing task, so that I can keep it accurate as things change.

| ID | Given | When | Then |
|---|---|---|---|
| AC-013 | I own a task | I edit its title, notes, due date, priority, or list and save | the updated values are stored and shown the next time I view the task |
| AC-014 | I am editing a task | I clear the title and try to save | the change is rejected and I am prompted to provide a title |

### US-007: Mark a task complete or not complete

**Priority:** high

> As a signed-in user, I want to toggle a task's completion status, so that I can see what I have finished and what remains.

| ID | Given | When | Then |
|---|---|---|---|
| AC-015 | I own a task that is not complete | I mark it complete | its status changes to complete and it is visually distinguished from outstanding tasks |
| AC-016 | I own a task that is complete | I mark it not complete | its status returns to not complete |

### US-008: Delete a task

**Priority:** medium

> As a signed-in user, I want to delete a task I no longer need, so that my list stays relevant.

| ID | Given | When | Then |
|---|---|---|---|
| AC-017 | I own a task | I delete it and confirm | the task is removed from my account and no longer appears in any list or view |
| AC-018 | I choose to delete a task | I am asked to confirm and I cancel | the task is not deleted and remains unchanged |

## EPIC-003: Lists and Categories

Users organize tasks into multiple lists/categories that they create and manage. Each task belongs to one list. Users can create, rename, and delete lists, and assign or move tasks between them.

### US-009: Create a list or category

**Priority:** high

> As a signed-in user, I want to create multiple lists or categories, so that I can group related tasks.

| ID | Given | When | Then |
|---|---|---|---|
| AC-019 | I am signed in | I create a list with a name | the list is saved to my account and becomes available to assign tasks to |
| AC-020 | I am creating a list | I submit without a name | the list is not created and I am prompted to provide a name |

### US-010: Assign a task to a list

**Priority:** high

> As a signed-in user, I want to put a task in a specific list and move it between lists, so that my tasks stay organized the way I want.

| ID | Given | When | Then |
|---|---|---|---|
| AC-021 | I own a task and more than one list | I assign the task to a different list | the task appears under the new list and no longer under the previous one |

### US-011: Rename and delete a list

**Priority:** medium

> As a signed-in user, I want to rename or delete a list I created, so that I can keep my organization up to date.

| ID | Given | When | Then |
|---|---|---|---|
| AC-022 | I own a list | I rename it | the new name is shown wherever the list appears |
| AC-023 | I own a list that contains tasks | I delete the list and confirm | I am told how its tasks are handled and, on confirming, the list is removed and its tasks are either moved to a default list or deleted according to my choice |

## EPIC-004: Prioritize, Sort and Filter Tasks

Users set a priority level on each task and can sort and filter their task views so they can focus on what matters. Filtering covers at least list/category, priority, completion status, and due date; sorting covers at least due date and priority.

### US-012: Set a task's priority level

**Priority:** high

> As a signed-in user, I want to assign a priority level to a task, so that I can distinguish urgent work from less important work.

| ID | Given | When | Then |
|---|---|---|---|
| AC-024 | I am adding or editing a task | I choose a priority level from the available options | the task is saved with that priority and the priority is shown wherever the task is displayed |

### US-013: Sort tasks

**Priority:** medium

> As a signed-in user, I want to sort my tasks by due date or priority, so that I can see the most pressing items first.

| ID | Given | When | Then |
|---|---|---|---|
| AC-025 | I am viewing a list of tasks | I choose to sort by due date | the tasks are reordered by their due date |
| AC-026 | I am viewing a list of tasks | I choose to sort by priority | the tasks are reordered by their priority level |

### US-014: Filter tasks

**Priority:** medium

> As a signed-in user, I want to filter my tasks by list, priority, completion status, or due date, so that I can focus on a relevant subset.

| ID | Given | When | Then |
|---|---|---|---|
| AC-027 | I am viewing my tasks | I apply a filter such as a specific list, priority, completion status, or due date range | only the tasks matching the filter are shown |
| AC-028 | I have a filter applied | I clear the filter | all of my tasks are shown again |

## EPIC-005: Due Dates and Reminders

Tasks can carry a due date. For tasks with a due date, the app triggers reminders delivered by email and shown in-app.

Assumption: email reminders are delivered through a transactional email service (for example SendGrid) that requires an API key configured as <sendgrid-api-key>; no key value is stored in the requirements. Assumption: a native mobile app with push notifications is out of scope — the equivalents provided are email and in-app reminders only.

### US-015: Set a due date on a task

**Priority:** high

> As a signed-in user, I want to give a task a due date, so that I know when it needs to be done and can be reminded.

| ID | Given | When | Then |
|---|---|---|---|
| AC-029 | I am adding or editing a task | I set a due date | the due date is saved and displayed with the task |
| AC-030 | I am adding or editing a task | I leave the due date empty | the task is saved without a due date and no reminder is scheduled for it |

### US-016: Receive an in-app reminder

**Priority:** medium

> As a signed-in user, I want to see an in-app reminder for a task as its due date approaches, so that I do not miss it while using the app.

| ID | Given | When | Then |
|---|---|---|---|
| AC-031 | I own a task with a due date and the reminder time has been reached | I am using the app | an in-app reminder for that task is shown to me |

### US-017: Receive an email reminder

**Priority:** medium

> As a signed-in user, I want to get an email reminder for a task with a due date, so that I am reminded even when I am not in the app.

| ID | Given | When | Then |
|---|---|---|---|
| AC-032 | a task I own has a due date and the reminder time has been reached | the reminder is triggered | an email reminder is sent to the email address on my account via the configured transactional email service |
| AC-033 | the transactional email service is not configured with a valid API key (<sendgrid-api-key>) | an email reminder is triggered | the failure is handled gracefully, the in-app reminder is still shown, and the problem is logged for an administrator |
| AC-034 | a task's reminder has already been sent | nothing about the task changes | the same reminder is not sent again |

## EPIC-006: Personal Task Dashboard and Responsive Access

A signed-in user lands on a personal dashboard that gives an overview of their tasks across lists, highlighting due and outstanding items. The app is a responsive web application usable on desktop and mobile browsers.

Assumption: delivered as a responsive web app at standard small-to-medium web scale; no native mobile app and no external calendar or task-system integrations in this first version.

### US-018: View my personal task dashboard

**Priority:** high

> As a signed-in user, I want a dashboard overview of my tasks, so that I can see at a glance what needs attention.

| ID | Given | When | Then |
|---|---|---|---|
| AC-035 | I am signed in | I open the app | I see a dashboard showing my own tasks, including outstanding and upcoming due tasks, with access to my lists |
| AC-036 | I have no tasks yet | I view the dashboard | I see an empty state that guides me to create my first list or task |

### US-019: Use the app on desktop and mobile browsers

**Priority:** medium

> As a user, I want the app to work well on both desktop and mobile browser screens, so that I can manage tasks from any device I have.

| ID | Given | When | Then |
|---|---|---|---|
| AC-037 | I open the app in a desktop browser | I use its features | the layout is usable and all task, list, sort, and filter actions are accessible |
| AC-038 | I open the app in a mobile browser | I use its features | the layout adapts to the smaller screen and all task, list, sort, and filter actions remain accessible |
<!-- sdlc:auto:end epics -->
