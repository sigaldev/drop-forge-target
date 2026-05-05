## Context

DRO-12 is the project bootstrap task. It defines a split architecture with a backend service and a frontend service, a contract-first API workflow, PostgreSQL in Docker, Prisma as the ORM, and a concrete set of initial entities plus seed expectations. Because this is a foundation task, the main design requirement is consistency: future work must be able to add endpoints, frontend pages, and database changes without redefining the stack or local developer flow each time.

The task also fixes local ports and operating conventions. Backend and frontend must run independently, Swagger UI must be available from the backend service, and environment configuration must stay externalized in `.env` files rather than leaking into source code.

## Goals / Non-Goals

**Goals:**

- Define the repository layout and ownership boundaries between backend, frontend, and API contract files.
- Make `docs/openapi.yaml` the source of truth for all new API endpoints.
- Standardize backend API route placement and response shape.
- Standardize local configuration via `.env` and `VITE_API_URL`.
- Define the initial Prisma schema, including the required entities and relationships.
- Define the seed dataset size and local readiness checks for developers.

**Non-Goals:**

- Specify detailed business behavior for every future API endpoint.
- Define production infrastructure, CI/CD, cloud hosting, or deployment topology.
- Add frontend routing, design system, or page-level UX requirements beyond the runtime stack.
- Introduce coupling between frontend and backend outside the published API contract.

## Decisions

- Use a monorepo-style root structure with `/backend`, `/frontend`, `/docs`, `docker-compose.yml`, `.env.example`, and `README.md` at the repository root.
- Use Next.js 14 in the backend only for API routes. No page-rendering responsibilities belong in `/backend`.
- Use React 18 + Vite + Tailwind CSS in `/frontend` and keep it independently runnable from the backend.
- Keep the API contract in `docs/openapi.yaml` and publish it through Swagger UI at `http://localhost:3001/api/docs` so contract review can happen before implementation review.
- Require all backend routes to live under `/backend/app/api/` and to return the common envelope `{ data, error, meta }`. This keeps frontend integration and error handling predictable.
- Use PostgreSQL 15 in Docker as the local database and Prisma as the ORM and schema source inside the backend service.
- Model the initial domain around countries, cities, fields of study, universities, programs, admission requirements, users, favorites, and leads. Relations should be explicit through Prisma foreign keys so seed data and Prisma Studio are reliable.
- Keep environment-specific values in `.env` files only. Frontend-to-backend communication must use `VITE_API_URL`, and backend database connectivity must be driven by environment variables as well.
- Define readiness in terms of observable local outcomes: Dockerized Postgres starts, backend responds on port 3001, frontend responds on port 3000, Swagger UI loads, and Prisma Studio can inspect seeded data.

## Data Model Notes

- `Country` owns many `City` and `University` records.
- `City` belongs to one `Country` and can be referenced by many `University` records.
- `FieldOfStudy` owns many `Program` records.
- `University` belongs to one `Country` and one `City`, and owns many `Program`, `Favorite`, and `Lead` references.
- `AdmissionRequirements` can be referenced by one or more `Program` records, depending on how requirements are shared in implementation.
- `Program` belongs to one `University`, one `FieldOfStudy`, and one `AdmissionRequirements` record.
- `Favorite` belongs to one `User` and may reference either a `University`, a `Program`, or both nullable relations as required by the task model.
- `Lead` stores contact intent with optional `University` and `Program` references, a `source_page`, and a status constrained to `new` or `processed`.

## Risks / Trade-offs

- Combining Next.js for API-only backend behavior with Vite for frontend behavior adds two toolchains, but it keeps runtime responsibilities clear and matches the task requirements.
- A single API envelope improves consistency but requires discipline so success and failure cases do not drift across endpoints.
- Seeding 20 to 30 universities and 50 to 100 programs is enough for realistic local testing, but the seed should stay deterministic so developers can reason about sample data.
- The task leaves some relational details open, especially around how admission requirements are shared and how nullable favorite/lead references are validated. The implementation should preserve the declared fields without inventing stricter product rules unless a follow-up task approves them.
