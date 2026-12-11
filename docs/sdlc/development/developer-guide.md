# Developer Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start status -->
_Up to date._
<!-- sdlc:auto:end status -->

<!-- sdlc:auto:start source -->
Generated from commit `91d3ce6` · model `claude-sonnet-5`
<!-- sdlc:auto:end source -->

<!-- sdlc:auto:start overview -->
This repository holds two separate generated applications for a minimal, local-only notes app: a Svelte 5 + Vite frontend (`frontend/`) containing the full set of approved, designed screens running against seeded sample data, and a Spring Boot 4.1 (Java 21, Maven) backend (`backend/`) that currently exposes only a health check — no notes API has been approved or generated yet. The frontend's typed API client (`src/api/client.ts` and `src/api/schema.ts`) is generated from the backend's OpenAPI document via an `OpenApiExport` test and `openapi-typescript`. The backend defaults to an in-memory H2 database when no `DATABASE_URL` is set, and a `docker-compose.yml` provides a local PostgreSQL 16 instance for the approved stack.
<!-- sdlc:auto:end overview -->

<!-- sdlc:auto:start prerequisites -->
- Node.js (compatible with Vite 6 / Svelte 5, e.g. Node 20+)
- Java 21 JDK (backend uses the bundled Maven wrapper, `mvnw`/`mvnw.cmd`)
- Docker and Docker Compose (to run the PostgreSQL service in docker-compose.yml)
<!-- sdlc:auto:end prerequisites -->

<!-- sdlc:auto:start setup -->
1. Clone the repository.
2. cd frontend && npm install
3. (Optional, to use PostgreSQL instead of the in-memory H2 fallback) from the repo root run: docker compose up -d
4. cd backend; no install step is needed, the Maven wrapper resolves dependencies on first run
5. Start the backend: sh mvnw spring-boot:run
6. In another terminal, start the frontend: cd frontend && npm run dev
<!-- sdlc:auto:end setup -->

<!-- sdlc:auto:start run -->
| Name | Command | Description |
|---|---|---|
| frontend dev | `npm run dev` | Starts the Vite dev server for the Svelte frontend. |
| frontend build | `npm run build` | Bundles the frontend for production (does not typecheck). |
| frontend preview | `npm run preview` | Serves the production build locally. |
| frontend typecheck | `npm run typecheck` | Runs svelte-check over the TypeScript around the generated Svelte components. |
| generate API client | `npm run gen:api` | Builds the backend's OpenAPI document via the OpenApiExport test and regenerates frontend/src/api/schema.ts with openapi-typescript. |
| backend run | `sh mvnw spring-boot:run` | Starts the Spring Boot backend (defaults to port 8000, falling back to an in-memory H2 database if DATABASE_URL is unset). |
| db up | `docker compose up -d` | Starts a local PostgreSQL 16 container defined in docker-compose.yml. |
<!-- sdlc:auto:end run -->

<!-- sdlc:auto:start structure -->
| Path | Purpose |
|---|---|
| `frontend/` | Svelte 5 + Vite app with the approved, generated screens, currently running on seeded sample data. |
| `frontend/src` | App source: entry point (main.ts), API client/schema, shared lib (router, UI components), and styles. |
| `frontend/src/api` | Generated typed API client (client.ts) and OpenAPI-derived types (schema.ts). |
| `frontend/src/lib` | Shared utilities: router, navigation helpers, api.ts (base URL/session token handling), and the ui/ component vocabulary. |
| `frontend/e2e` | Playwright end-to-end specs and support helpers (e.g. admin.ts). |
| `backend/` | Spring Boot 4.1 (Java 21) service, built with Maven; currently exposes only a health endpoint. |
| `backend/src` | Java sources under src/main/java/app (Application, HealthController, config, stubs) and tests under src/test/java/app. |
| `backend/docker` | Standalone HealthCheck.java compiled into the Docker image for the container healthcheck. |
| `backend/.mvn` | Maven wrapper configuration. |
| `.devcontainer/` | VS Code devcontainer configuration for a consistent dev environment. |
| `.quorq/` | Quorq AI SDLC platform metadata (handoff.json) for this generated project. |
<!-- sdlc:auto:end structure -->

<!-- sdlc:auto:start conventions -->
- Backend Java code lives under a single `app` package; the only real endpoint (HealthController) returns JSON via Map.of, with other routes left as stubs (Stubs.java).
- Backend code style and quality are enforced via Checkstyle (checkstyle.xml) and Spotless (Google Java Format); both gates are run alongside tests.
- Frontend never calls fetch directly from screens; all API access goes through the generated client in src/api/client.ts, kept in sync with the backend via `npm run gen:api`.
- Frontend UI primitives (Button, Card, Input, etc.) live as individual PascalCase Svelte components under src/lib/ui, re-exported from index.ts.
- Frontend component/unit tests are colocated with the code they test and run under Vitest with jsdom; Playwright e2e specs live separately in e2e/.
- Backend falls back to an in-memory H2 database when no DATABASE_URL is configured, so it runs end-to-end without a database server for local/dev/test purposes.
<!-- sdlc:auto:end conventions -->

<!-- sdlc:auto:start testing -->
| Name | Command | Description |
|---|---|---|
| frontend unit tests | `npm run test` | Runs Vitest component tests (Testing Library for Svelte) found under src/. |
| frontend lint | `npm run lint` | Runs ESLint over the whole frontend app (a required gate during development). |
| frontend format check | `npm run format:check` | Checks formatting with Prettier. |
| frontend e2e tests | `npm run test:e2e` | Runs Playwright acceptance tests from e2e/; builds/serves the app and backend locally unless E2E_BASE_URL is set. |
| install e2e browsers | `npm run test:e2e:install` | Installs the Chromium browser Playwright needs before running e2e tests. |
| backend tests | `sh mvnw test` | Runs the backend's JUnit tests (including the OpenApiExport and HealthController tests) with JaCoCo coverage. |
| backend style checks | `sh mvnw checkstyle:check spotless:check` | Verifies the backend code against Checkstyle rules and Spotless formatting. |
| backend format fix | `sh mvnw spotless:apply` | Auto-formats backend Java code to satisfy Spotless. |
<!-- sdlc:auto:end testing -->

<!-- sdlc:auto:start troubleshooting -->
| Problem | Solution |
|---|---|
| Frontend screens show seeded sample data instead of real backend data. | Expected: no notes API exists yet in backend/ (only /health). Wiring screens to real endpoints is a follow-up task, not something already done. |
| `npm run build` succeeds but hides type errors. | Run `npm run typecheck` separately, since build does not typecheck. |
| Backend fails to start or create tables. | Check that DATABASE_URL (if set) points to a reachable Postgres instance started via `docker compose up -d`; otherwise the app falls back to in-memory H2 automatically. |
| Playwright e2e tests fail to launch a browser. | Run `npm run test:e2e:install` first to fetch the Chromium browser. |
| e2e tests appear to hang on startup. | Without E2E_BASE_URL set, Playwright builds and boots both the backend (Maven/Java) and the frontend production preview itself, which can take minutes on a cold run (timeout is set to 300s for the frontend build). |
<!-- sdlc:auto:end troubleshooting -->
