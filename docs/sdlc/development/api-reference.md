# API Reference

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start endpoints -->
| Method | Path | Handler | Source | Summary |
|---|---|---|---|---|
| POST | /auth/login | login | `backend/app/auth.py:130` | — |
| GET | /auth/me | me | `backend/app/auth.py:138` | — |
| GET | /health | health | `backend/app/main.py:88` | Liveness probe, and the only route here that is not a stub. |
<!-- sdlc:auto:end endpoints -->

<!-- sdlc:auto:start drift -->
**Designed but missing:**

- DELETE /lists/{id}
- DELETE /tasks/{id}
- GET /dashboard
- GET /lists
- GET /me
- GET /reminders/active
- GET /tasks
- PATCH /lists/{id}
- PATCH /tasks/{id}
- POST /auth/logout
- POST /auth/signup
- POST /lists
- POST /tasks

**Code only:**

- GET /auth/me
<!-- sdlc:auto:end drift -->

<!-- sdlc:auto:start source -->
Generated from commit `355c503`
<!-- sdlc:auto:end source -->
