---
paths:
  - "backend/**"
---

# Backend

## Layers (`backend/app/`)
Router → service → repository → model.

- `api/routers/`: HTTP request/response, Pydantic validation, dependency
  injection. NO business logic.
- `services/`: business logic, authentication/authorization, achievements,
  business rules. NO direct database queries (use repositories).
- `repositories/`: CRUD and custom queries only, extending `BaseRepository`
  (`base.py`). NO business logic.
- `models/`: SQLAlchemy tables and relationships. NO business logic.
- `schemas/`: Pydantic. `core/`: config, database session, logging, security.

## Hard rules
- Imports are relative to `backend/app/`, never prefixed with `app.` or
  `backend.`: `from core.database import get_db`,
  `from services.user_service import UserService`.
- ALWAYS hash passwords before storing: `hash_password` / `verify_password`
  from `core.security`.
- ALWAYS use async/await for database work (`AsyncSession`).
- ALWAYS `await db.commit()` after writes, then `await db.refresh(obj)` if you
  return the object. Repositories only `flush()`.
- Inject the session: `db: AsyncSession = Depends(get_db)`.
- SQLAlchemy 2.0 typed style: `user_id: Mapped[int] = mapped_column(primary_key=True)`.
- Schemas: separate `XCreate` / `XUpdate` / `XResponse`; response schemas set
  `model_config = ConfigDict(from_attributes=True)`.

## Adding an endpoint
1. Router in `api/routers/`, service in `services/`, repository in
   `repositories/`, schemas in `schemas/`.
2. Register the router in the `ROUTERS` tuple in `main.py`.
3. Try it in Swagger: http://localhost:8000/docs.

## Where things are
- Endpoints: Swagger is authoritative. `docs/api-reference.md` and
  `backend-curls.md` have examples.
- Settings, including CORS and the default GLB (`default_model_filename`):
  `core/config.py`. GLB files: `backend/static/models/`.
- Dependencies: `backend/pyproject.toml` (installed with uv in the Dockerfile).

More: `docs/architecture.md`, `docs/development-guide.md#adding-a-new-feature`,
`docs/development-guide.md#common-patterns`.
