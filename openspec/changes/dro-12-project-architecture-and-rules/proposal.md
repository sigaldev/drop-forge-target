## Why

The Linear task DRO-12 defines the target stack, repository structure, development workflow, and local readiness criteria for the project, but those expectations are not yet captured as an OpenSpec change. This proposal establishes the baseline project foundation so future backend and frontend work can be implemented against a consistent architecture, contract-first API workflow, and local developer setup.

The only existing comment on the task asks whether comments are visible and does not add technical scope or acceptance criteria.

## What Changes

- Add a `project-foundation` capability that defines the required repository layout for `backend`, `frontend`, and `docs`.
- Require a contract-first workflow where every new API endpoint starts in `docs/openapi.yaml` and is exposed in Swagger UI at `http://localhost:3001/api/docs`.
- Define backend conventions for Next.js 14 API routes, route placement under `/backend/app/api/`, and the standard API response envelope `{ data, error, meta }`.
- Define frontend conventions for a React 18 + Vite + Tailwind CSS application that consumes the backend through `VITE_API_URL`.
- Define infrastructure expectations for PostgreSQL 15 in Docker, Prisma as the ORM, the initial domain schema, and seed data ranges.
- Define local development readiness criteria for Docker, backend, frontend, Swagger UI, and Prisma Studio.

## Capabilities

### New Capabilities

- `project-foundation`: Establish repository structure, stack choices, contract-first API workflow, runtime configuration rules, database baseline, and local bootstrap expectations.

### Modified Capabilities

- None.

## Impact

- Affects repository structure, development workflow, local runtime configuration, API documentation workflow, and database modeling.
- Establishes the baseline contract that later feature work must follow across backend and frontend.
- Does not yet implement product-specific business endpoints or UI features beyond the project foundation itself.
