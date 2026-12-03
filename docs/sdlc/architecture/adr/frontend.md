<!-- sdlc:auto:start adr -->
# ADR-0001: Use React 19 for Frontend

Status: Accepted  
Date: 2026-12-03

## Context and Problem Statement

Which Frontend technology does the project use? Decided in architecture v1.

## Considered Options

- React 19
- Vue
- Svelte

## Decision Outcome

Chosen option: React 19, because Approved stack. Builds a responsive SPA with rich date-picker, calendar and drag-to-reorder libraries for tasks and due dates; stores the opaque session token and sends it as Authorization: Bearer.

## Consequences

A SPA requires client-side routing and auth-token handling, but gives the fast, no-reload interactions the task views need.
<!-- sdlc:auto:end adr -->