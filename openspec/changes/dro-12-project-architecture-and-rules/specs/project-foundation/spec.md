## ADDED Requirements

### Requirement: Repository Foundation Layout
The project SHALL define a repository root structure containing `/backend`, `/frontend`, `/docs`, `docker-compose.yml`, `.env.example`, and `README.md`.

#### Scenario: Repository layout is initialized
- **WHEN** an engineer inspects the repository root for the project foundation
- **THEN** the backend application, frontend application, API contract files, Docker Compose configuration, environment example file, and setup documentation are present in their prescribed locations

### Requirement: Contract-First API Workflow
The project SHALL treat `docs/openapi.yaml` as the source of truth for new API endpoints, and backend and frontend implementation SHALL follow the contract after it is defined.

#### Scenario: New endpoint is introduced
- **WHEN** a team member adds a new API endpoint
- **THEN** the endpoint is described in `docs/openapi.yaml` before backend implementation begins
- **AND** the backend implementation follows the published contract
- **AND** the frontend consumes the endpoint through the same published contract without depending on backend internals

#### Scenario: API documentation is reviewed locally
- **WHEN** the backend service is running in local development
- **THEN** Swagger UI is available at `http://localhost:3001/api/docs`
- **AND** it renders the API contract from `docs/openapi.yaml`

### Requirement: Backend API Conventions
The backend SHALL use Next.js 14 for API routes only, SHALL place all API routes under `/backend/app/api/`, and SHALL return responses in the envelope `{ data, error, meta }`.

#### Scenario: API route is implemented
- **WHEN** an engineer adds or updates a backend endpoint
- **THEN** the route handler lives under `/backend/app/api/`
- **AND** the route does not require page-rendering concerns to satisfy the project foundation
- **AND** success and failure responses use the standard envelope with `data`, `error`, and `meta` keys

### Requirement: Environment-Based Service Configuration
The project SHALL read environment-specific configuration from `.env` files only, and the frontend SHALL call the backend through `VITE_API_URL`.

#### Scenario: Frontend backend URL is configured
- **WHEN** the frontend needs to call the backend API
- **THEN** the base URL is read from `VITE_API_URL`
- **AND** the source code does not hardcode the backend origin

#### Scenario: Services run independently
- **WHEN** a developer starts local development
- **THEN** the backend can be started with `npm run dev` from `/backend`
- **AND** the frontend can be started with `npm run dev` from `/frontend`
- **AND** each service runs independently of the other process lifecycle

### Requirement: Database And ORM Baseline
The project SHALL use PostgreSQL 15 in Docker and Prisma as the ORM, and the Prisma schema SHALL define the initial entities `Country`, `City`, `FieldOfStudy`, `University`, `AdmissionRequirements`, `Program`, `User`, `Favorite`, and `Lead` with the fields declared in DRO-12.

#### Scenario: Local database foundation is provisioned
- **WHEN** a developer runs `docker-compose up`
- **THEN** a `postgres` service starts on port `5432`
- **AND** database data persists through a Docker volume

#### Scenario: Prisma schema is available
- **WHEN** an engineer inspects the backend data model
- **THEN** Prisma is configured for PostgreSQL
- **AND** the schema includes the required entities and their foreign-key relationships implied by the declared `*_id` fields
- **AND** `Lead.status` is constrained to `new` and `processed`

### Requirement: Seeded Local Readiness
The project SHALL provide seed data and SHALL satisfy the local readiness checks defined for Docker, backend, frontend, Swagger UI, and Prisma Studio.

#### Scenario: Seed data is generated
- **WHEN** the local database is initialized for development
- **THEN** the seed contains 5 to 10 countries, 10 to 20 cities, 6 to 8 fields of study, 20 to 30 universities, 50 to 100 programs, 1 test user, and 3 to 5 leads

#### Scenario: Local environment is ready
- **WHEN** a developer completes the documented bootstrap process
- **THEN** PostgreSQL is running through Docker Compose
- **AND** the backend serves on port `3001`
- **AND** the frontend serves on port `3000`
- **AND** Swagger UI opens at `http://localhost:3001/api/docs`
- **AND** Prisma Studio can inspect the seeded records
