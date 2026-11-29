# Environment
- Everything runs in Docker Compose. Dev = `docker-compose.base.yml` +
  `docker-compose.dev.yml`; prod = `docker-compose.prod.yml` alone. There is no
  plain `docker-compose.yml`, so always pass `-f` (or use the scripts).
- Config comes from `.env` at the repo root (gitignored; templates:
  `env.dev.example`, `env.prod.example`). The run scripts exit without it.
- NEVER run `docker compose down -v` / `--volumes`: it permanently deletes the
  database. The scripts use plain `down`.
- Always deploy prod with `./run_prod.sh` (never by hand): it backs up the
  database before restarting.

## Containers and ports
| Service  | Dev container     | Prod container         | Port                      |
|----------|-------------------|------------------------|---------------------------|
| backend  | `sapi3d-backend`  | `sapi3d-backend-prod`  | 8000                      |
| frontend | `sapi3d-frontend` | `sapi3d-frontend-prod` | dev 3000 and 5173; prod 80 |
| db       | `sapi3d-db`       | `sapi3d-db-prod`       | dev 5432; not exposed in prod |

API docs: `/docs` (Swagger), `/redoc`, `/openapi.json`; health: `/health`.

## Scripts
- `./run_dev.sh [--mobile]`, `./stop_dev.sh`, `./logs_dev.sh [service]`,
  `./run_prod.sh`, `./stop_prod.sh`. `--mobile` blanks `VITE_API_URL` in `.env`.
- Every run/stop script first tries a backup into `backups/` (gitignored) as
  `dev_TIMESTAMP.sql` / `prod_TIMESTAMP.sql`. On demand: `./backup.sh dev|prod`.
- `./restore.sh dev|prod` lists backups; with a file argument it OVERWRITES the
  database, so stop the app containers first.

## When to rebuild
Dev mounts `backend/app`, `backend/static`, `frontend/src`, `frontend/public`,
`frontend/index.html` and `frontend/vite.config.js`: edits hot-reload. Rerun
`./run_dev.sh` after changing dependencies, a Dockerfile or `.env`. Prod has
no mounts, so every change needs `./run_prod.sh`.

## Backend tests
Use the command in `CLAUDE.md`. `docker exec sapi3d-backend pytest` does not
work in dev: the `backend/app` mount hides `/app/tests`. `backend/run_test.sh`
needs a root `docker-compose.yml`, which does not exist.

## Debugging
- `docker ps`; `docker logs sapi3d-backend --tail 100` (or `-frontend`, `-db`);
  `docker restart <container>`.
- Shell: `docker exec -it sapi3d-backend bash`,
  `docker exec -it sapi3d-frontend sh`.
- Port in use: `sudo lsof -i :8000` (or `:3000`), then stop that process.

More: `SCRIPTS_README.md`, `docs/development-guide.md`.
