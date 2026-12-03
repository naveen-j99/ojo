<!-- sdlc:auto:start adr -->
# ADR-0003: Use PostgreSQL 16 for Database

Status: Accepted  
Date: 2026-12-03

## Context and Problem Statement

Which Database technology does the project use? Decided in architecture v1.

## Considered Options

- PostgreSQL 16
- MySQL
- SQLite

## Decision Outcome

Chosen option: PostgreSQL 16, because Approved stack. Relational model (users own lists own tasks) with reliable filtering and sorting on due date, priority and status, and per-user isolation via user_id scoping.

## Consequences

Needs a managed instance (RDS) rather than an embedded file DB, but gives room to grow to full-text notes search without switching databases.
<!-- sdlc:auto:end adr -->