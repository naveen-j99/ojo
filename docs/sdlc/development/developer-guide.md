# Developer Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start status -->
_Up to date._
<!-- sdlc:auto:end status -->

<!-- sdlc:auto:start source -->
Generated from commit `355c503` · model `claude-sonnet-5`
<!-- sdlc:auto:end source -->

<!-- sdlc:auto:start overview -->
ojo is a generated to-do app consisting of two independently runnable applications in one repository. The frontend (frontend/) is a Vite + React 19 single-page app containing every approved screen, currently wired to seeded sample data rather than live endpoints. The backend (backend/) is a FastAPI 0.115 service with SQLAlchemy models, Alembic migrations, and Pydantic (camelCase) schemas; since no architecture was approved when it was generated, it currently exposes only a health check and a seeded auth flow (login/me), with every other route scaffolded as a typed 'not implemented' stub. The backend defaults to a local SQLite file for zero-setup development, but is designed to run against PostgreSQL 16 (and a Redis service) as provided by docker-compose.yml, matching the approved AWS/Postgres/FastAPI/React stack.
<!-- sdlc:auto:end overview -->

<!-- sdlc:auto:start prerequisites -->
- Node.js (for npm/Vite 6, React 19, Playwright)
- Python 3.12
- pip
- Docker and Docker Compose (for the bundled PostgreSQL 16 and Redis services)
- PostgreSQL (required for running backend's pytest suite, per TESTING.md)
<!-- sdlc:auto:end prerequisites -->

<!-- sdlc:auto:start setup -->
1. git clone the repository and cd into it
2. Copy .env.example to .env and fill in any values it defines
3. cd backend && python -m venv .venv && source .venv/bin/activate
4. pip install -r requirements.txt
5. (optional) docker compose up -d from the repo root to start the PostgreSQL and Redis services declared in docker-compose.yml
6. cd ../frontend && npm install
<!-- sdlc:auto:end setup -->

<!-- sdlc:auto:start run -->
| Name | Command | Description |
|---|---|---|
| backend dev server | `cd backend && uvicorn app.main:app --reload` | Runs the FastAPI app; on startup it applies Alembic migrations and seeds initial users, defaulting to a local SQLite database unless DATABASE_URL is set |
| frontend dev server | `cd frontend && npm run dev` | Starts the Vite dev server for the React SPA against seeded sample data |
| frontend build | `cd frontend && npm run build` | Bundles the app with Vite; does not run a typecheck |
| frontend preview | `cd frontend && npm run preview` | Serves the production build locally |
| docker services | `docker compose up -d` | Starts the PostgreSQL 16 (db) and Redis (redis-queue) containers defined in docker-compose.yml |
| generate API client | `npm run gen:api` | Exports the backend's OpenAPI document and regenerates frontend/src/api/schema.ts via openapi-typescript |
<!-- sdlc:auto:end run -->

<!-- sdlc:auto:start structure -->
| Path | Purpose |
|---|---|
| `backend` | FastAPI service: entrypoint, models, schemas, auth, routers, Alembic migrations, scripts and tests |
| `backend/app` | Application code: main.py (entrypoint/lifespan), database.py (engine/session), models.py, schemas.py, auth.py, services.py, routers/ |
| `backend/alembic` | Alembic migration environment and versioned migration scripts that define the database schema |
| `backend/tests` | Unit and integration pytest suites (tests/unit, tests/integration) |
| `backend/scripts` | Utility scripts: exporting the OpenAPI spec and a smoke test |
| `frontend` | Vite + React SPA: approved screens, API client, shared UI/icon library |
| `frontend/src` | Application source: screens, App.tsx route table, lib/ (api, ui, icons, navigate), api/ (generated client and schema) |
| `frontend/e2e` | Playwright end-to-end specs and support fixtures |
| `.devcontainer` | Dev container configuration |
| `.quorq` | Quorq platform metadata (handoff.json) |
<!-- sdlc:auto:end structure -->

<!-- sdlc:auto:start conventions -->
- Backend schemas (schemas.py) all extend ApiModel (api_model.py) so JSON fields are camelCase on the wire while Python stays snake_case
- One router per architecture component (backend/app/routers/), one route per endpoint from the approved API spec
- Unimplemented routes return a typed StubResponse rather than raising, keeping the service and its OpenAPI document functional
- Database schema comes only from Alembic migrations (backend/alembic/versions/), never from SQLAlchemy create_all
- Backend session handling is request-scoped via the get_db dependency in database.py
- Frontend screens live one-per-module under src/screens and are wired only through the generated client in src/api/client.ts, never raw fetch
- Frontend session token is stored in localStorage and sent as a bearer on API calls (src/lib/api.ts)
- Test files reference test-case IDs in their names (e.g. tc102) so JUnit reports map back to the test case sheet (TESTING.md)
- All test runners (Vitest, Playwright, pytest) are configured to emit JUnit XML into a fixed reports/junit/ folder
<!-- sdlc:auto:end conventions -->

<!-- sdlc:auto:start testing -->
| Name | Command | Description |
|---|---|---|
| backend unit/integration tests | `cd backend && pytest` | Runs pytest suites in backend/tests; requires a PostgreSQL database per TESTING.md |
| backend lint | `cd backend && ruff check .` | Lints the backend Python code with Ruff |
| backend format check | `cd backend && ruff format .` | Formats backend Python code with Ruff |
| frontend unit tests | `cd frontend && npm test` | Runs Vitest component tests located beside the components they cover |
| frontend lint | `cd frontend && npm run lint` | Runs ESLint over the frontend app; this is the gate the platform enforces during development |
| frontend e2e tests | `cd frontend && npm run test:e2e` | Runs Playwright acceptance tests; builds/serves the app locally (or targets E2E_BASE_URL) and expects the backend on port 8000 |
| frontend typecheck | `cd frontend && npm run typecheck` | Runs tsc --noEmit; not enforced by npm run build but recommended before relying on the codebase |
<!-- sdlc:auto:end testing -->

<!-- sdlc:auto:start troubleshooting -->
| Problem | Solution |
|---|---|
| Backend fails to start with 'alembic.ini is missing' error | Ensure alembic.ini and the alembic/ directory sit beside backend/app/ (the Dockerfile copies both); don't remove them when restructuring the backend |
| pytest fails against SQLite or an unreachable database | Point DATABASE_URL at a running PostgreSQL instance (e.g. via docker compose up -d) as described in TESTING.md before running pytest |
| Frontend calls to the backend are blocked by CORS in the browser | Set the ALLOWED_ORIGINS environment variable (comma-separated) on the backend to include the frontend's origin; the default only allows http://localhost:5173 and http://127.0.0.1:5173 |
| npm run test:e2e fails because no browser is installed | Run npm run test:e2e:install once to fetch the Chromium browser Playwright needs |
| npm run build succeeds but the app is actually broken (type errors) | npm run build does not typecheck; run npm run typecheck (tsc --noEmit) to catch issues before shipping |
<!-- sdlc:auto:end troubleshooting -->
