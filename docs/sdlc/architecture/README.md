# Architecture

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Overview

### ARCH-SUMMARY · approved · source: architecture:summary

Ojo is a lightweight, responsive to-do web app: users sign up with email/password, manage private tasks in lists with priority/due-date/completion, and get in-app and email due-date reminders.

Approved architecture, version 1. Stack: React 19 SPA frontend, FastAPI 0.115 backend, Redis-backed background reminder worker, PostgreSQL 16 for relational data, SendGrid for transactional email, all deployed on AWS. Sign-in uses server-side opaque-token sessions sent as Authorization: Bearer because the SPA and API are served from separate origins.

### ARCH-COMP-FRONTEND · approved · source: architecture:components:frontend

React SPA is the responsive web UI for sign-in, task/list CRUD, sort/filter, dashboard and in-app reminders.

Component: frontend (React 19). Responsibilities: sign-in UI, task/list CRUD, sort/filter, dashboard, in-app reminders. Stores the session token client-side and sends it as Authorization: Bearer on every API call.

**Related:** ARCH-TECH-FRONTEND, ARCH-DEPLOY-SPA

### ARCH-COMP-API · approved · source: architecture:components:api

FastAPI backend is the REST API for authentication, sessions, tasks, lists, filtering/sorting and reminder data.

Component: api (FastAPI 0.115). Enforces per-user data isolation and password hashing; enqueues reminder jobs for the worker to process.

**Related:** ARCH-TECH-BACKEND, ARCH-DEPLOY-API

### ARCH-COMP-WORKER · approved · source: architecture:components:worker

Reminder Worker is a background process that sends due-date reminder emails.

Component: worker (FastAPI 0.115, Python worker process). Scans tasks for reached reminder times, marks reminders sent, and sends email via SendGrid with graceful failure handling and logging.

**Related:** ARCH-TECH-BACKEND, ARCH-DEPLOY-WORKER, ARCH-PATH-REMINDER

### ARCH-COMP-DB · approved · source: architecture:components:db

PostgreSQL stores users, sessions, lists, tasks and reminder state.

Component: db (PostgreSQL 16). Provides reliable filtering and sorting and strict per-user ownership of all relational data.

**Related:** ARCH-TECH-DB, ARCH-DEPLOY-DB, ARCH-DATA-MODEL

### ARCH-COMP-QUEUE · approved · source: architecture:components:queue

Redis Queue holds scheduled/queued reminder jobs.

Component: queue (Redis, redis:7-alpine). Ensures reminders fire at the right time without a user waiting on screen.

**Related:** ARCH-DEPLOY-QUEUE, ARCH-PATH-REMINDER

### ARCH-COMP-EMAIL · approved · source: architecture:components:email

SendGrid delivers transactional email for due-date reminders.

Component: email (SendGrid). Handles outbound reminder email delivery for the worker.

**Related:** ARCH-DEPLOY-EMAIL, ARCH-PATH-REMINDER

### ARCH-PATH-SIGNUP · approved · source: architecture:critical_paths:Sign up and sign in

Visitor creates an account or signs in; credentials are validated and a session token is issued.

A visitor creates an account with a validated email and password; the password is hashed, a session is created, and an opaque token is returned in the response body. Sign-in verifies credentials and returns a generic error on failure (no detail on which field was wrong).

**Related:** ARCH-COMP-API, ARCH-COMP-DB, ARCH-API-AUTH

### ARCH-PATH-TASKS · approved · source: architecture:critical_paths:Create and list tasks with filtering

A signed-in user creates tasks scoped to their account/list, then views them filtered and sorted.

A signed-in user creates a task scoped to their account and a chosen or default list, then views tasks filtered and sorted by the API. The API always constrains queries to the authenticated user, enforcing per-user data isolation.

**Related:** ARCH-COMP-API, ARCH-COMP-DB, ARCH-API-TASKS, ARCH-API-LISTS

### ARCH-PATH-REMINDER · approved · source: architecture:critical_paths:Due-date reminder delivery

Due-date reminders are scheduled on Redis, processed by the worker, and delivered by email without blocking in-app reminders.

When a task has a due date its reminder is scheduled on Redis. The worker picks up due reminders, sends email via SendGrid, and marks the reminder sent. Email failure is logged and does not block the in-app reminder from showing.

**Related:** ARCH-COMP-QUEUE, ARCH-COMP-WORKER, ARCH-COMP-EMAIL, ARCH-COMP-DB

### ARCH-DATA-MODEL · approved · source: architecture:entities

Relational data model: users own sessions, lists and tasks; tasks own reminders.

Entities and fields: users(id, email, password_hash, created_at); sessions(id, user_id, token, expires_at, revoked, last_active_at); lists(id, user_id, name, is_default, created_at); tasks(id, user_id, list_id, title, notes, due_date, priority, is_complete, created_at, updated_at); reminders(id, task_id, user_id, remind_at, email_sent, in_app_seen, created_at).

**Related:** ARCH-COMP-DB

### ARCH-API-AUTH · approved · source: architecture:endpoints:auth

Authentication and session endpoints: signup, login, logout, and current-user lookup.

POST /auth/signup - create an account with email and password; validates email and password rules, hashes password, returns a session token. POST /auth/login - sign in with email and password; returns an opaque session token in the body. POST /auth/logout - revoke the current session token on the server. GET /me - return the signed-in user; rejects expired or revoked tokens.

**Related:** ARCH-PATH-SIGNUP, ARCH-COMP-API

### ARCH-API-LISTS · approved · source: architecture:endpoints:lists

List management endpoints: get, create, rename, delete.

GET /lists - list the user's own lists. POST /lists - create a named list; rejects empty name. PATCH /lists/{id} - rename a list the user owns. DELETE /lists/{id} - delete a list; caller chooses whether its tasks move to the default list or are deleted.

**Related:** ARCH-PATH-TASKS, ARCH-COMP-API

### ARCH-API-TASKS · approved · source: architecture:endpoints:tasks

Task CRUD endpoints with filtering and sorting.

GET /tasks - list the user's tasks with optional filters (list, priority, completion, due-date range) and sort (due_date, priority). POST /tasks - create a task; defaults list and priority when omitted; saved as not complete. PATCH /tasks/{id} - edit a task's fields or move it between lists; rejects cleared title. DELETE /tasks/{id} - delete a task the user owns.

**Related:** ARCH-PATH-TASKS, ARCH-COMP-API

### ARCH-API-DASHBOARD · approved · source: architecture:endpoints:dashboard_reminders

Dashboard overview and active in-app reminders endpoints.

GET /dashboard - return overview of outstanding and upcoming-due tasks across lists for the signed-in user. GET /reminders/active - return in-app reminders whose reminder time has been reached and not yet dismissed.

**Related:** ARCH-PATH-REMINDER, ARCH-COMP-API

### ARCH-DEPLOY-SPA · approved · source: architecture:deployment_nodes:SPA Host

SPA is hosted as a static site on S3 behind CloudFront.

Deployment node: SPA Host - React static site (S3 + CloudFront), static files.

**Related:** ARCH-COMP-FRONTEND

### ARCH-DEPLOY-API · approved · source: architecture:deployment_nodes:API Service

API runs as a containerized FastAPI service on ECS/Fargate.

Deployment node: API Service - FastAPI on ECS/Fargate, Python 3.12.

**Related:** ARCH-COMP-API

### ARCH-DEPLOY-WORKER · approved · source: architecture:deployment_nodes:Reminder Worker

Reminder worker runs as a separate containerized process on ECS/Fargate.

Deployment node: Reminder Worker - FastAPI worker on ECS/Fargate, Python 3.12.

**Related:** ARCH-COMP-WORKER

### ARCH-DEPLOY-DB · approved · source: architecture:deployment_nodes:Database

Database runs on managed Amazon RDS for PostgreSQL.

Deployment node: Database - Amazon RDS for PostgreSQL 16, PostgreSQL 16.

**Related:** ARCH-COMP-DB

### ARCH-DEPLOY-QUEUE · approved · source: architecture:deployment_nodes:Queue

Redis queue runs containerized on ECS/Fargate.

Deployment node: Queue - Redis (redis:7-alpine) on ECS/Fargate, Redis 7.

**Related:** ARCH-COMP-QUEUE

### ARCH-DEPLOY-EMAIL · approved · source: architecture:deployment_nodes:Email

Email delivery is an external SaaS dependency.

Deployment node: Email - SendGrid, SaaS.

**Related:** ARCH-COMP-EMAIL

### ARCH-TECH-FRONTEND · approved · source: architecture:technology_decisions:Frontend

Approved frontend stack is React 19, chosen over Vue and Svelte.

Frontend: React 19 (alternatives considered: Vue, Svelte). Approved stack. Builds a responsive SPA with rich date-picker, calendar and drag-to-reorder libraries for tasks and due dates; stores the opaque session token and sends it as Authorization: Bearer.

**Related:** ARCH-COMP-FRONTEND

### ARCH-TECH-BACKEND · approved · source: architecture:technology_decisions:Backend

Approved backend stack is FastAPI 0.115, chosen over Django REST Framework and Flask.

Backend: FastAPI 0.115 (alternatives considered: Django REST Framework, Flask). Approved stack. Lean Python framework for auth, task/list CRUD and filtering endpoints, pairs with a Redis-backed worker for scheduled reminders.

**Related:** ARCH-COMP-API, ARCH-COMP-WORKER

### ARCH-TECH-DB · approved · source: architecture:technology_decisions:Database

Approved database is PostgreSQL 16, chosen over MySQL and SQLite.

Database: PostgreSQL 16 (alternatives considered: MySQL, SQLite). Approved stack. Relational model (users own lists own tasks) with reliable filtering and sorting on due date, priority and status, and per-user isolation via user_id scoping.

**Related:** ARCH-COMP-DB, ARCH-DATA-MODEL

### ARCH-TECH-CLOUD · approved · source: architecture:technology_decisions:Cloud

Approved cloud provider is AWS, chosen over GCP and Azure.

Cloud: AWS (alternatives considered: GCP, Azure). Approved stack. Runs the SPA (S3/CloudFront), API and reminder worker (ECS/Fargate), Redis and RDS PostgreSQL, keeping modest-scale cost low.

**Related:** ARCH-DEPLOY-SPA, ARCH-DEPLOY-API, ARCH-DEPLOY-WORKER, ARCH-DEPLOY-DB, ARCH-DEPLOY-QUEUE
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start building-blocks -->
## Building Block View

| ID | Name | Technology | Responsibility | Depends on |
|---|---|---|---|---|
| frontend | React SPA | React 19 | Responsive web UI for sign-in, task/list CRUD, sort/filter, dashboard and in-app reminders. Stores the session token and sends it as Authorization: Bearer on every API call. | api |
| api | FastAPI Backend | FastAPI 0.115 | REST API for authentication, sessions, tasks, lists, filtering/sorting and reminder data. Enforces per-user data isolation and password hashing, enqueues reminder jobs. | db, queue |
| worker | Reminder Worker | FastAPI 0.115 (Python worker process) | Background process that scans tasks for reached reminder times, marks reminders sent, and sends email via SendGrid with graceful failure handling and logging. | db, queue, email |
| db | PostgreSQL Database | PostgreSQL 16 | Stores users, sessions, lists, tasks and reminder state with reliable filtering and sorting and strict per-user ownership. | — |
| queue | Redis Queue | Redis (redis:7-alpine) | Holds scheduled/queued reminder jobs so reminders fire at the right time without a user waiting on screen. | — |
| email | SendGrid Email Service | SendGrid | Transactional email delivery for due-date reminders. | — |

```mermaid
graph TD
  c_frontend["React SPA"]
  c_api["FastAPI Backend"]
  c_worker["Reminder Worker"]
  c_db["PostgreSQL Database"]
  c_queue["Redis Queue"]
  c_email["SendGrid Email Service"]
  c_frontend --> c_api
  c_api --> c_db
  c_api --> c_queue
  c_worker --> c_db
  c_worker --> c_queue
  c_worker --> c_email
```
<!-- sdlc:auto:end building-blocks -->

<!-- sdlc:auto:start runtime -->
## Runtime View

### Sign up and sign in

A visitor creates an account with a validated email and password; the password is hashed, a session is created, and an opaque token is returned in the body. Sign-in verifies credentials with a generic error on failure.

- **Components:** frontend, api, db
- **Modules:** auth_router, auth_service, password_hasher, session_store, user_repository
- **Key functions:** sign_up(email, password), sign_in(email, password), hash_password(password), verify_password(password, hash), create_session(user_id), get_user_from_token(token)

```mermaid
sequenceDiagram
  participant U as Browser (React)
  participant A as FastAPI
  participant D as PostgreSQL
  U->>A: POST /auth/signup email, password
  A->>D: find user by email
  D-->>A: none
  A->>A: hash password
  A->>D: insert user
  A->>D: insert session, opaque token
  A-->>U: 201 token in body
  U->>U: store token, send Bearer on calls
```

### Create and list tasks with filtering

A signed-in user creates a task scoped to their account and a chosen or default list, then views tasks filtered and sorted by the API, which always constrains queries to the authenticated user.

- **Components:** frontend, api, db
- **Modules:** task_router, task_service, task_repository, auth_dependency
- **Key functions:** create_task(user_id, payload), list_tasks(user_id, filters, sort), update_task(user_id, task_id, payload), require_user(token)

```mermaid
sequenceDiagram
  participant U as Browser (React)
  participant A as FastAPI
  participant D as PostgreSQL
  U->>A: POST /tasks Bearer token
  A->>A: resolve user from token
  A->>D: insert task for user_id, default list if none
  D-->>A: task row
  A-->>U: 201 task
  U->>A: GET /tasks filter, sort Bearer token
  A->>D: select tasks where user_id and filters
  D-->>A: rows ordered
  A-->>U: 200 tasks
```

### Due-date reminder delivery

When a task has a due date its reminder is scheduled on Redis; the worker picks up due reminders, sends email via SendGrid, and marks the reminder sent. Email failure is logged and does not block the in-app reminder.

- **Components:** api, queue, worker, db, email
- **Modules:** reminder_scheduler, reminder_worker, email_client, reminder_repository
- **Key functions:** schedule_reminder(task_id, remind_at), process_due_reminders(), send_email_reminder(user_email, task), mark_reminder_sent(task_id)

```mermaid
sequenceDiagram
  participant A as FastAPI
  participant Q as Redis
  participant W as Reminder Worker
  participant S as SendGrid
  participant D as PostgreSQL
  A->>Q: enqueue reminder on due date set
  W->>Q: poll due reminders
  Q-->>W: reminder job
  W->>D: check not already sent
  W->>S: send email reminder
  alt send fails
    W->>W: log error, keep in-app reminder
  else sent
    W->>D: mark reminder sent
  end
```
<!-- sdlc:auto:end runtime -->

<!-- sdlc:auto:start deployment-view -->
## Deployment View

| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| SPA Host | React static site (S3 + CloudFront) | Static files | CDN edge | dev |
| API Service | FastAPI on ECS/Fargate | Python 3.12 | 1-2 tasks | dev |
| Reminder Worker | FastAPI worker on ECS/Fargate | Python 3.12 | 1 task | dev |
| Database | Amazon RDS for PostgreSQL 16 | PostgreSQL 16 | single instance | dev |
| Queue | Redis (redis:7-alpine) on ECS/Fargate | Redis 7 | single instance | dev |
| Email | SendGrid | SaaS | managed | dev |

| Source | Target | Protocol |
|---|---|---|
| SPA Host | API Service | HTTPS |
| API Service | Database | TCP/TLS |
| API Service | Queue | TCP |
| Reminder Worker | Queue | TCP |
| Reminder Worker | Database | TCP/TLS |
| Reminder Worker | Email | HTTPS |

```mermaid
graph LR
  n_SPA_Host["SPA Host<br/>React static site (S3 + CloudFront)"]
  n_API_Service["API Service<br/>FastAPI on ECS/Fargate"]
  n_Reminder_Worker["Reminder Worker<br/>FastAPI worker on ECS/Fargate"]
  n_Database["Database<br/>Amazon RDS for PostgreSQL 16"]
  n_Queue["Queue<br/>Redis (redis:7-alpine) on ECS/Fargate"]
  n_Email["Email<br/>SendGrid"]
  n_SPA_Host -->|"HTTPS"| n_API_Service
  n_API_Service -->|"TCP/TLS"| n_Database
  n_API_Service -->|"TCP"| n_Queue
  n_Reminder_Worker -->|"TCP"| n_Queue
  n_Reminder_Worker -->|"TCP/TLS"| n_Database
  n_Reminder_Worker -->|"HTTPS"| n_Email
```
<!-- sdlc:auto:end deployment-view -->

<!-- sdlc:auto:start decisions -->
## Architecture Decisions

| Layer | Choice | ADR |
|---|---|---|
| Frontend | React 19 | [ADR-0001](adr/frontend.md) |
| Backend | FastAPI 0.115 | [ADR-0002](adr/backend.md) |
| Database | PostgreSQL 16 | [ADR-0003](adr/database.md) |
| Cloud | AWS | [ADR-0004](adr/cloud.md) |
<!-- sdlc:auto:end decisions -->

<!-- sdlc:auto:start links -->
## Related Documents

- [Data Model](data-model.md)
- [API Specification](api/openapi.yaml)
- [Architecture Decision Records](adr/README.md)
<!-- sdlc:auto:end links -->
