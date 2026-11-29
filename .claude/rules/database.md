---
paths:
  - "backend/app/models/**"
  - "backend/app/repositories/**"
  - "backend/app/core/database.py"
  - "backup.sh"
  - "restore.sh"
---

# Database
- Credentials and `DATABASE_URL` come from `.env`.
- Dev shell: `docker exec -it sapi3d-db psql -U sapi3d -d sapi3d`
  (`\dt` lists tables, `\d users` shows one; add `-c "<sql>"` for one-offs).

## Tables by model file (`backend/app/models/`)
- `user.py`: `users`, `roles` (user = 1, admin = 2, seeded at startup; guests
  are `role_id` 0 and have no row)
- `session.py`: `sessions`, `devices`, `guest_logins`
- `location.py`: `locations`, `events`, `info_panels`
- `achievement.py`: `achievements`, `user_achievements`, `achv_progress`,
  `achv_progress_panels`, `achv_progress_locations`, `achievement_requirements`
- `metrics.py`: `perf_metrics`
- `chat.py`: `chat_messages`

## Adding or changing a table
1. Model in `models/`, schemas in `schemas/`, repository in `repositories/`.
2. Import a new model in `init_db()` (`core/database.py`): startup runs
   `create_all`, which only sees imported models and never alters existing
   tables. There are no Alembic migrations; column changes are idempotent
   `ALTER TABLE` blocks in `init_db()`.
3. Restart (`./run_dev.sh`) and check with `\dt`.

More: `DATABASE_IMPLEMENTATION.md`, `docs/architecture.md#database-schema`.
