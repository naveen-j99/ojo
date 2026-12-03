<!-- sdlc:auto:start adr -->
# ADR-0002: Use FastAPI 0.115 for Backend

Status: Accepted  
Date: 2026-12-03

## Context and Problem Statement

Which Backend technology does the project use? Decided in architecture v1.

## Considered Options

- FastAPI 0.115
- Django REST Framework
- Flask

## Decision Outcome

Chosen option: FastAPI 0.115, because Approved stack. Lean Python framework for the auth, task/list CRUD and filtering endpoints, and pairs with a Redis-backed worker for scheduled reminders.

## Consequences

Minimal batteries-included tooling vs Django, so auth/session logic is implemented explicitly, which suits the lightweight scope.
<!-- sdlc:auto:end adr -->