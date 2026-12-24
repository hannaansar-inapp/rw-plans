# Deployment Plan — Author Article Count

## Deployment Mode

**Mode:** manual — the team deploys this change using existing procedures documented in `devops/README.md` and `devops/release/reading-list.md`. IRIS does not deploy or health-check this build.

## Environment Ladder

| Environment | Priority | Target | Production? |
| --- | --- | --- | --- |
| local | 1 (lowest and only) | Manual (operator workstation) | No |

This run targets a single local environment, consistent with the existing reading-list deployment (see `docs/deploy/reading-list-20261203-local.md`). No staging or production environment is in scope.

## Approval Policy

**Policy:** final-only

With a single environment, there is no ladder to climb. The human deploying confirms success after the single deployment to the local environment. No intermediate gates are required.

## Rollout Strategy

**Strategy:** recreate (standard manual build-and-restart)

This feature introduces no database migration — the count uses `_count` on the existing `User.articles` Prisma relation. The rollout follows the standard manual deployment order documented in `devops/release/reading-list.md`, adapted for no migration:

1. **Pre-release gate** — run `cd devops && ./scripts/pre-release.ps1` (ADR-004). This executes backend unit tests, backend e2e, and frontend tests + build.
2. **Deploy backend** — `cd backend && npx nx build api`, restart the backend service.
3. **Deploy frontend** — `cd frontend && npm run build`, serve the new static assets.

Because the backend change is purely additive (new `articleCount` field only, existing fields unchanged), deploying backend before frontend is safe. A frontend that does not know about `articleCount` simply ignores the field in the response. However, the deployment order still follows the standard convention: backend before frontend (devops AGENTS.md rule 2).

## Per-Environment Configuration

### local

- **Entry point:** operator-determined — same URL as existing local deployment (e.g., `http://localhost:5173` for frontend, `http://localhost:3100` for backend as documented in `docs/deploy/reading-list-20261203-local.md`)
- **Scale:** single instance (developer workstation)
- **Configuration:** no new environment variables or secrets required. The count is computed from existing data in the existing database.
- **Prerequisites:** `DATABASE_URL` and `JWT_SECRET` (existing, operator-supplied — same values used for the reading-list deployment)

## Access Handoff

The human deployer communicates the following after deployment:

- **Entry point:** the frontend URL (e.g., `http://localhost:5173`), same as existing local deployments
- **Health:** verify by navigating to a profile page (e.g., `http://localhost:5173/profile/:username`) and confirming the article count appears below the bio text
- **Backend health:** verify by `GET http://localhost:3100/api/profiles/:username` and confirming `profile.articleCount` is present in the response
- **Demo accounts:** use the same demo reader accounts as the existing application (e.g., `demo` / `demo@example.com` with `demo=true` flag in the database)
- **Sign in:** use the existing application authentication (JWT via `JWT_SECRET`)
- **No new admin surfaces:** this feature adds no administration or dashboard

## Preconditions

- Operator has database access to the existing PostgreSQL instance (via `DATABASE_URL`, operator-supplied)
- Member repositories (`backend`, `frontend`, `devops`) are checked out with this feature's changes
- `JWT_SECRET` is available (operator-supplied, same value used for existing deployments)
- `npm install` has been run in both `backend/` and `frontend/` if dependencies changed
- Frontend `API_ROOT` points to the correct backend URL (existing value; do not change unless the backend host has moved)
- This pipeline does not handle credentials or cloud provisioning — all are operator-supplied

## Rollback

Deploy the previous backend and frontend versions:

```bash
cd backend && git checkout <previous-commit> && npx nx build api
cd frontend && git checkout <previous-commit> && npm run build
```

Restart the backend service and serve the new frontend assets. The `articleCount` field is additive — removing it from the response is a simple code revert. No database rollback is needed because no schema migration was introduced by this feature.
