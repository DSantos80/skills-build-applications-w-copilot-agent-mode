# OctoFit Tracker architecture

OctoFit Tracker is a three-tier application for a school fitness program. The starter code includes API contracts and intentionally incomplete implementation points so you can use GitHub Copilot agent mode in a test-driven loop.

![Three-tier OctoFit architecture](../.github/images/octofit-architecture.svg)

## Tier boundaries

- **Presentation tier**: React 19, Vite, React Router, Bootstrap, and a shared API client in `octofit-tracker/frontend/src`.
- **Logic tier**: Express and TypeScript routes/services in `octofit-tracker/backend/src` expose `/api/*` behavior on port `8000`.
- **Data tier**: Mongoose models and seed data in `octofit-tracker/backend/src/models` and `src/scripts/seed.ts` persist to MongoDB on port `27017`.

## Ports and environment rules

- MongoDB: `27017`
- Express API: `8000`
- Vite frontend: `5173`
- The browser calls relative `/api` paths. Vite proxies them to `http://localhost:8000`, so the unauthenticated API port stays private in Codespaces. `VITE_API_BASE_URL` can override the base URL.

## API contract

| Capability | Method and path | Expected behavior |
| --- | --- | --- |
| Activity tracking | `GET /api/activities`, `POST /api/activities` | List and create valid activity records. POST accepts `userId`, `teamId`, `type`, and `minutes`; `userId` and `teamId` must be well-formed IDs for an existing user and team; otherwise respond with a deliberate 4xx (never a 500 from a cast error). A created activity stores the submitted `user`, `team`, `type`, and `minutes` plus computed `points` and `occurredAt`. |
| Teams | `GET /api/teams`, `POST /api/teams` | List and create teams with members. Created and listed teams keep the submitted `name` and `mascot`. Reject a team without a name with `400`. |
| Leaderboard | `GET /api/leaderboard` | Return teams ordered by the sum of their activity points, highest first. Each entry has `teamName`, `totalPoints`, and a 1-based `rank`. |
| Workout suggestions | `GET /api/workouts/suggestions/:userEmail` | Recommend workouts from recent activity patterns for the matching seeded user's email address. The first suggestion's `focus` matches that user's goal or recent activity, with a `reason` explaining why. An email with no matching user returns a deliberate 4xx (for example, `404`). |


## Implementation decisions

Record your plan here before editing code.

- Presentation tier decision: Keep the React 19/Vite frontend responsible for rendering UI and handling user interactions. Use a shared API client to communicate with the backend through relative `/api` paths. Implement loading, empty, and accessible error states for all views.

- Logic tier decision: Keep business logic in the Express/TypeScript backend. Separate API routes, services, and validation responsibilities. Return appropriate HTTP status codes and deliberate 4xx responses for invalid requests instead of exposing internal errors.

- Data tier decision: Use Mongoose schemas to define required fields, validation rules, and default values for User, Team, Activity, and Workout models. Preserve existing seed data and idempotent seeding behavior.

- Activity tracking approach: Validate userId and teamId formats and verify that both references exist. Validate activity type and minutes. Store the user, team, type, minutes, computed points, and occurredAt timestamp. Return a deliberate 4xx response for invalid references or values.

- Team management approach: Validate that every team has a non-empty name. Preserve the submitted name and mascot, validate member IDs, and maintain valid member references when creating and listing teams.

- Leaderboard approach: Calculate the total activity points for each team, sort teams by total points in descending order, and assign a 1-based rank. Return teamName, totalPoints, and rank for each entry.

- Workout suggestions approach: Find the seeded user by email and generate recommendations based on their goal and recent activity patterns. Include a relevant focus and an explanatory reason. Return a deliberate 4xx response when no matching user exists.

## Test plan

Record the commands you run and what each failure means.

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend`
  - Baseline: 4 of 5 tests failed. User, Team, Activity, and Workout schema validation is incomplete. Idempotent seeding passes.
  - Expected after implementation: All data validation tests pass without breaking seed idempotency.

- API command: `npm run test:api --prefix octofit-tracker/backend`
  - Baseline: 4 of 4 tests failed. Activity and team endpoints return 501, leaderboard returns an empty list, and workout suggestions return an incorrect recommendation.
  - Expected after implementation: All API contracts pass, including input validation and deliberate 4xx responses.

- Frontend command: `npm test --prefix octofit-tracker/frontend`
  - Baseline: 15 of 15 tests failed. Missing data rendering, loading states, empty states, API alerts, and workout email requests.
  - Expected after implementation: All frontend contract tests pass.

- Backend build command: `npm run build --prefix octofit-tracker/backend`
  - Baseline: Passes.
  - Expected after implementation: Build continues to pass without TypeScript errors.

- Frontend build command: `npm run build --prefix octofit-tracker/frontend`
  - Baseline: Passes.
  - Expected after implementation: Build continues to pass without compilation errors.

- Implementation order:
  1. Complete and validate Mongoose schemas.
  2. Verify seed data and idempotency.
  3. Implement and test API endpoints individually.
  4. Implement frontend views and shared API behavior.
  5. Run all tests and both production builds again.