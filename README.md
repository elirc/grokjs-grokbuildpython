# grokbuildpython - Fullstack Task CRUD App (Educational)

**Goal:** Learn modern Python backend (FastAPI) + React frontend.

## Stack
- Backend: FastAPI + SQLAlchemy + Pydantic + PostgreSQL
- Frontend: Vite + React + TypeScript + Tailwind + TanStack Query

FastAPI is extremely popular in startups right now because of its speed, automatic docs, and great Pydantic integration.

## What is actually in this repo (checked 2026-10-06)

| Path | What it is |
|------|------------|
| `backend/main.py` | FastAPI app: CORS, `/health`, mounts the tasks router at `/api/tasks` |
| `backend/app/database.py` | Engine, `SessionLocal`, `get_db()` dependency. The URL is hard-coded to **SQLite** (`sqlite:///./test.db`), not PostgreSQL |
| `backend/app/models/task.py`, `schemas/task.py` | SQLAlchemy `Task` model; Pydantic `TaskCreate` / `TaskUpdate` / `Task` |
| `backend/app/routers/tasks.py`, `services/task_service.py` | List, create, update (partial, via `exclude_unset=True`), delete. There's no get-by-id route |
| `frontend/src/api/tasks.ts`, `pages/TasksPage.tsx` | Fetch client (API on port 8000) and a TanStack Query page. No `package.json` or Vite setup |
| `docker-compose.yml` | Postgres 16 on 5432, db `grokbuildpython`. Nothing uses it yet |
| `coding-problems/problem-01-api.py` | Five problem statements, no starter code |
| `examples/` | 107 files. Three have real content: `example-fastapi-pydantic-models.py`, `example-sqlalchemy-relationships.py`, and `advanced-fastapi.ts` (Python in a `.ts` file). The other 104 (`example-fastapi-<topic>-01..08.py`) share one template whose code doesn't match the topic in the file name. Skip them |

Verified gaps (each one is an exercise in PHASE2.md section 0):

- `backend/main.py` does `from .routers import tasks`, but the routers live in `backend/app/routers/`. Running it fails with `ImportError: attempted relative import with no known parent package`.
- Nothing creates the `tasks` table (no `Base.metadata.create_all`, no Alembic), so the first request fails with `no such table: tasks`.
- There's no `requirements.txt` or `pyproject.toml`.
- The API returns snake_case (`due_date`, `created_at`), but `frontend/src/api/tasks.ts` declares `dueDate` and `createdAt`, so any frontend code that reads `task.dueDate` gets `undefined`. The page doesn't display them yet, which is why nobody has noticed.

See JOURNAL.md for detailed thought process.
