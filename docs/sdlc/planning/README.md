# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Individual users sign up for and sign in to their own account using email and password, with each account kept private so a signed-in user only ever sees their own data.

Sign-in and session security are expressed as user-verifiable outcomes: sessions expire, signing out ends the session, passwords are stored hashed. Assumption: email/password auth only, no social login or SSO in this version. Assumption: the app is free, so no payment/billing/subscription steps exist anywhere in sign-up or account management.

**Related:** US-001, US-002, US-003, US-004

### EPIC-002 · approved · source: planning:EPIC-002

Core task management: a signed-in user can add, edit, complete, and delete tasks, each with title, optional notes, optional due date, priority, completion status, and a list it belongs to.

Assumption: a task has title, optional notes, due date, priority, completion status, and belongs to a list/category; the user can edit all of these fields.

**Related:** US-005, US-006, US-007, US-008

### EPIC-003 · approved · source: planning:EPIC-003

Users organize tasks into multiple lists/categories that they create and manage, with each task belonging to one list and movable between lists.

Covers creating, renaming, and deleting lists, and assigning or moving tasks between them.

**Related:** US-009, US-010, US-011

### EPIC-004 · approved · source: planning:EPIC-004

Users set a priority level on each task and can sort and filter their task views to focus on what matters.

Filtering covers at least list/category, priority, completion status, and due date; sorting covers at least due date and priority.

**Related:** US-012, US-013, US-014

### EPIC-005 · approved · source: planning:EPIC-005

Tasks can carry a due date, and for tasks with a due date the app triggers reminders delivered by email and shown in-app.

Assumption: email reminders are delivered through a transactional email service (e.g. SendGrid) requiring an API key configured as <sendgrid-api-key>; no key value is stored in requirements. Assumption: native mobile app with push notifications is out of scope -- the equivalents provided are email and in-app reminders only.

**Related:** US-015, US-016, US-017

### EPIC-006 · approved · source: planning:EPIC-006

A signed-in user lands on a personal dashboard giving an overview of their tasks across lists, highlighting due and outstanding items; the app is a responsive web app usable on desktop and mobile browsers.

Assumption: delivered as a responsive web app at standard small-to-medium web scale; no native mobile app and no external calendar or task-system integrations in this first version.

**Related:** US-018, US-019
<!-- sdlc:auto:end narrative -->
