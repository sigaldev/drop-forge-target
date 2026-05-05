## 1. Repository Foundation

- [ ] 1.1 Create the root structure with `/backend`, `/frontend`, `/docs`, `docker-compose.yml`, `.env.example`, and `README.md`.
- [ ] 1.2 Document the selected stack, local startup commands, required environment variables, and developer workflow in `README.md`.
- [ ] 1.3 Configure the backend and frontend to run independently on ports `3001` and `3000`.

## 2. Contract-First API Setup

- [ ] 2.1 Create `docs/openapi.yaml` as the source of truth for backend endpoints.
- [ ] 2.2 Expose Swagger UI from the backend at `/api/docs`.
- [ ] 2.3 Document and enforce the workflow: contract first, backend second, frontend third.

## 3. Backend Foundation

- [ ] 3.1 Initialize `/backend` with Next.js 14 configured for API routes only.
- [ ] 3.2 Place API handlers under `/backend/app/api/`.
- [ ] 3.3 Implement shared response helpers or conventions so API responses follow `{ data, error, meta }`.
- [ ] 3.4 Configure backend environment loading from `.env` with no hardcoded service URLs or credentials.

## 4. Frontend Foundation

- [ ] 4.1 Initialize `/frontend` with React 18, Vite, and Tailwind CSS.
- [ ] 4.2 Configure frontend API access through `VITE_API_URL` only.
- [ ] 4.3 Verify the frontend can run independently of the backend process lifecycle.

## 5. Database And Prisma Baseline

- [ ] 5.1 Add `postgres` to `docker-compose.yml` on port `5432` with a persistent data volume.
- [ ] 5.2 Configure Prisma in the backend and define the schema for `Country`, `City`, `FieldOfStudy`, `University`, `AdmissionRequirements`, `Program`, `User`, `Favorite`, and `Lead`.
- [ ] 5.3 Add seed data for 5 to 10 countries, 10 to 20 cities, 6 to 8 fields of study, 20 to 30 universities, 50 to 100 programs, 1 test user, and 3 to 5 leads.

## 6. Validation

- [ ] 6.1 Verify `docker-compose up` starts PostgreSQL successfully.
- [ ] 6.2 Verify `cd backend && npm run dev` serves the API on port `3001`.
- [ ] 6.3 Verify `cd frontend && npm run dev` serves the frontend on port `3000`.
- [ ] 6.4 Verify `http://localhost:3001/api/docs` loads Swagger UI successfully.
- [ ] 6.5 Verify `npx prisma studio` displays the seeded data.
