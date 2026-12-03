# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Lets individual users sign up and sign in with email/password and keeps each account's data private, with verifiable session security outcomes (expiry, sign-out, hashed passwords).

Goal: Individual users sign up for and sign in to their own account using email and password; each account is private so a signed-in user only ever sees their own data. Sign-in and session security are expressed as user-verifiable outcomes: sessions expire, signing out ends the session, and passwords are stored hashed. Stated assumptions: authentication is email/password only (no social login or SSO in this version); the app is free, so no payment, billing, or subscription steps exist anywhere in sign-up or account management. Stories: US-001, US-002, US-003, US-004.

**Related:** US-001, US-002, US-003, US-004

### EPIC-002 · approved · source: planning:EPIC-002

Core task management: signed-in users can add, edit, complete/uncomplete, and delete tasks that each carry a title, optional notes, optional due date, priority, completion status, and a list/category.

Goal: the core of the app -- a signed-in user can add, edit, complete, and delete tasks. Stated assumption: a task has title, optional notes, due date, priority, completion status, and belongs to a list/category; the user can edit all of these fields. Stories: US-005, US-006, US-007, US-008.

**Related:** US-005, US-006, US-007, US-008

### EPIC-003 · approved · source: planning:EPIC-003

Users organize tasks into multiple lists/categories they create and manage, assigning each task to exactly one list and moving tasks between lists.

Goal: users organize tasks into multiple lists/categories that they create and manage; each task belongs to one list; users can create, rename, and delete lists, and assign or move tasks between them. Stories: US-009, US-010, US-011.

**Related:** US-009, US-010, US-011

### EPIC-004 · approved · source: planning:EPIC-004

Users set a priority level on each task and can sort and filter their task views to focus on what matters, with filtering by list, priority, completion status, and due date, and sorting by due date and priority.

Goal: users set a priority level on each task and can sort and filter their task views so they can focus on what matters. Filtering covers at least list/category, priority, completion status, and due date; sorting covers at least due date and priority. Stories: US-012, US-013, US-014.

**Related:** US-012, US-013, US-014

### EPIC-005 · approved · source: planning:EPIC-005

Tasks can carry a due date, and the app triggers reminders for upcoming due dates delivered both by email and in-app.

Goal: tasks can carry a due date; for tasks with a due date, the app triggers reminders delivered by email and shown in-app. Stated assumptions: email reminders are delivered through a transactional email service (e.g. SendGrid) requiring an API key configured as <sendgrid-api-key>, with no key value stored in requirements; a native mobile app with push notifications is out of scope -- email and in-app reminders are the only equivalents provided. Stories: US-015, US-016, US-017.

**Related:** US-015, US-016, US-017

### EPIC-006 · approved · source: planning:EPIC-006

A signed-in user lands on a personal dashboard giving an overview of tasks across lists, and the app works as a responsive web application on both desktop and mobile browsers.

Goal: a signed-in user lands on a personal dashboard that gives an overview of their tasks across lists, highlighting due and outstanding items; the app is a responsive web application usable on desktop and mobile browsers. Stated assumption: delivered as a responsive web app at standard small-to-medium web scale; no native mobile app and no external calendar or task-system integrations in this first version. Stories: US-018, US-019.

**Related:** US-018, US-019

### Sprint 1 · approved · source: planning:Sprint 1

First sprint of plan v1 (capacity 20): stand up sign-up/sign-in/sign-out, enforce per-user data privacy, and let users create their first list.

Goal as stated: 'Stand up sign-up/sign-in/sign-out, enforce per-user data privacy, and let users create their first list.' Capacity: 20 points. Related stories inferred from the goal text matching story titles: US-001 (sign up), US-002 (sign in), US-003 (sign out/session expiry), US-004 (per-user privacy), and US-009 (create a list, for 'first list'). The input does not provide an explicit item-to-sprint assignment list, so this mapping is drawn from the stated sprint goal wording rather than an explicit sprint backlog.

**Related:** EPIC-001, US-001, US-002, US-003, US-004, US-009

### Sprint 2 · approved · source: planning:Sprint 2

Second sprint of plan v1 (capacity 20): deliver core task management -- add, edit, complete, delete, assign to a list, set priority and due date.

Goal as stated: 'Deliver core task management: add, edit, complete, delete, assign to a list, set priority and due date.' Capacity: 20 points. Related stories inferred from the goal text: US-005 (add), US-006 (edit), US-007 (complete/not complete), US-008 (delete), US-010 (assign to a list), US-012 (set priority), US-015 (set due date). No explicit item-to-sprint list was given in the input; mapping is inferred from goal wording.

**Related:** EPIC-002, US-005, US-006, US-007, US-008, US-010, US-012, US-015

### Sprint 3 · approved · source: planning:Sprint 3

Third sprint of plan v1 (capacity 20): finish list management (rename/delete), add sort/filter, and ship the personal dashboard.

Goal as stated: 'Finish list management (rename/delete), add sort/filter, and ship the personal dashboard.' Capacity: 20 points. Related stories inferred from the goal text: US-011 (rename/delete a list), US-013 (sort), US-014 (filter), US-018 (personal dashboard). No explicit item-to-sprint list was given in the input; mapping is inferred from goal wording.

**Related:** EPIC-003, EPIC-004, EPIC-006, US-011, US-013, US-014, US-018

### Sprint 4 · approved · source: planning:Sprint 4

Fourth sprint of plan v1 (capacity 20): deliver in-app and email reminders for upcoming due dates.

Goal as stated: 'Deliver in-app and email reminders for upcoming due dates.' Capacity: 20 points. Related stories: US-016 (in-app reminder) with tasks US-016-T1 (due-date scan job), US-016-T2 (GET /reminders/active endpoint), US-016-T3 (in-app reminder notification component); US-017 (email reminder) with tasks US-017-T1 (SendGrid integration in reminder worker), US-017-T2 (reminder send idempotency), US-017-T3 (graceful failure handling and admin logging), US-017-T4 (configure SENDGRID_API_KEY and Redis queue, devops-agent). No explicit item-to-sprint list was given beyond this goal wording; mapping is inferred.

**Related:** EPIC-005, US-016, US-017, US-016-T1, US-016-T2, US-016-T3, US-017-T1, US-017-T2, US-017-T3, US-017-T4

### Sprint 5 · approved · source: planning:Sprint 5

Fifth sprint of plan v1 (capacity 20): polish the responsive layout for desktop and mobile browsers.

Goal as stated: 'Polish the responsive layout for desktop and mobile browsers.' Capacity: 20 points. Related story inferred from the goal text: US-019 (use the app on desktop and mobile browsers). No explicit item-to-sprint list was given in the input; mapping is inferred from goal wording.

**Related:** EPIC-006, US-019
<!-- sdlc:auto:end narrative -->
