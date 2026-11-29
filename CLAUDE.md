# CLAUDE.md

Sapi3D: 3D building visualization with first-person exploration, multiplayer,
user accounts and achievements. FastAPI + SQLAlchemy 2.0 (async) + PostgreSQL
16 in `backend/`, React 19 + Three.js + Vite in `frontend/`, all run through
Docker Compose.

## Where the rules are
`.claude/rules/` loads automatically: `environment.md` always; `backend.md`,
`database.md` and `frontend.md` when you touch the files they cover.

## Run
Needs a `.env` at the repo root (copy `env.dev.example` and fill it in).

    ./run_dev.sh      # start (hot reload); frontend :3000, API :8000/docs
    ./logs_dev.sh     # logs, optionally: backend | frontend | db
    ./stop_dev.sh     # stop

Never run `docker compose down -v`: it deletes the database.

## Test
    # backend tests (fresh image, no database started)
    docker compose -f docker-compose.base.yml run --rm --no-deps --build backend pytest

    # frontend lint (dev stack running)
    docker exec sapi3d-frontend npm run lint

`backend/tests/` holds only an example test and there are no frontend tests,
so also check changes in the running app.

## Docs
`docs/index.md` is the index. Open only the doc the current step needs.
