# 2026 Fall Backend Study

**Layered FastAPI + Raw `psycopg` PostgreSQL Service with Strict Input Boundaries and Row-Level Security**

A progressive backend engineering repository demonstrating the refactoring of a monolithic Week 7 FastAPI CRUD app into a clean **3-layer architecture (`Router → Repository → PostgreSQL` + Pydantic `Model`)** backed by **Supabase PostgreSQL (Session Pooler)**, strict DB `CHECK` constraints, and zero-trust RLS isolation.

> **Engineering Profile:** **24/24** pytest tests passing (`test_health.py` + `test_users.py`) · **3-layer** separation (`Model / Router / Repository`) · **Raw `psycopg`** parameterized SQL (zero ORM overhead) · **Default-deny RLS** blocking public PostgREST access.

---

## System Architecture

```mermaid
flowchart LR
    Client["HTTP Client / Swagger UI"] -->|"JSON + Strict Schema (extra='forbid')"| Router["Router Layer (app/router/users.py)"]
    Router -->|"Validated Pydantic Models (app/model/users.py)"| Repo["Repository Layer (app/repository/users.py)"]
    Repo -->|"Parameterized %s SQL + dict_row"| DB["database.py (connect_timeout=5s, sslmode=require)"]
    DB -->|"IPv4 Port 5432"| Pooler["Supabase Session Pooler"]
    Pooler -->|"Privileged Server Role"| PG["PostgreSQL public.users (RLS Enabled, CHECK Constraints)"]
```

- **Model Layer (`app/model/users.py`)**: Enforces `ConfigDict(extra="forbid")`, trimmed `1..50`-char `UserName`, and lowercase-normalized `EmailStr` (`UserCreate`) matching PostgreSQL `CHECK` constraints at the API edge; `UserResponse` explicitly omits `password_hash`.
- **Router Layer (`app/router/users.py`)**: Maps domain/DB errors to clean HTTP semantics (`201`, `204`, `404`, `422`, and `409` specifically when `psycopg.errors.UniqueViolation.diag.constraint_name == "users_email_key"`).
- **Repository & DB (`app/repository/users.py`, `app/database.py`, `app/sqls/`)**: Executes explicit-column parameterized SQL (`%s`) inside `with get_connection() as conn:` transaction blocks against Supabase's IPv4 Session Pooler.

---

## Quantitative Engineering & Verification Profile

| Dimension | Specification / Verified Metric | Scope & Notes |
| :--- | :--- | :--- |
| **Test Suite** | **24 / 24 passed** (`tests/test_health.py`, `tests/test_users.py`) | Mocks `get_connection` & `psycopg.connect`; verifies CRUD, `SELECT *`/`password_hash` exclusion, `409` vs `500` error branching, `422` validation, and env guards. |
| **Validation & DB Bounds** | `name`: `1..50` trimmed · `limit`: `1..100` (default `20`) | Enforced identically in Pydantic (`StringConstraints`) and SQL `CHECK` constraints (`char_length(btrim(name)) BETWEEN 1 AND 50`, `email = lower(email)`). |
| **Connection Policy** | **5s** `connect_timeout` · `sslmode=require` · Port `5432` | Uses Supabase Session Pooler for IPv4 compatibility without client-side pooling state. |
| **API Surface** | **7 endpoints** (`/`, `/health`, `/users` CRUD) | Shallow `/health` liveness check; `/users` CRUD returns `{"items": [...]}` and `id, name, email` only. |

---

## Design Decisions & Trade-offs

| Decision / Structure | Why Chosen | What Was Sacrificed (Explicit Trade-off) | Evolution / Context |
| :--- | :--- | :--- | :--- |
| **Raw `psycopg` (`%s` + `dict_row`) vs. SQLAlchemy ORM** | Keeps SQL transparent for backend study: explicit column projections (`password_hash` never selected), direct `RETURNING`, and exact `UniqueViolation` constraint-name inspection (`users_email_key`). | Automated ORM migrations, dialect portability, and unit-of-work dirty tracking (`sqlalchemy` is installed in `pyproject.toml` for later study modules, unused here). | DDL (`app/sqls/schemas.sql`, `seed_users.sql`) is versioned explicitly as SQL scripts. |
| **3-Layer Split Without a `Service` Layer** | Separating `Model`, `Router`, and `Repository` isolates HTTP status mapping from SQL without adding pass-through boilerplate for single-table CRUD. | Cross-table orchestration and multi-step business transactions have no dedicated layer yet. | Service layer is intentionally deferred until auth/multi-entity workflows are added. |
| **Supabase Session Pooler (`:5432`) Without App-Side `psycopg_pool`** | Supports IPv4 networks and full PostgreSQL session features without Transaction Pooler prepared-statement workarounds or client pool lifecycle complexity. | Per-request TCP/TLS handshake latency under high concurrency, and `sslmode=require` encrypts transit without pinning server CA (`verify-full`). | Adding `psycopg_pool` + `verify-full` CA config is drop-in inside `app/database.py` for production load. |
| **Default-Deny RLS (`REVOKE ALL FROM PUBLIC, anon, authenticated`)** | Blocks all direct PostgREST/browser queries via Supabase publishable keys; only the backend's privileged DB role (`PGUSER`) accesses `public.users`. | Frontend clients cannot query `public.users` directly through Supabase client SDKs; `public.users` stays decoupled from `auth.users`. | Seeded dummy rows use `!dummy-no-login` placeholders so unmigrated accounts cannot authenticate. |
| **Strict `extra="forbid"` + Constraint-Checked `409` Mapping** | Rejects unknown JSON fields (`422`) and prevents hiding unexpected DB integrity failures behind generic `409` responses (only `users_email_key` maps to `409`; other DB errors surface `500`). | Slightly stricter client contract when extra payload properties are sent. | Verified via dedicated `UniqueViolation` branching tests in `tests/test_users.py`. |

---

## Endpoints

| Method & Path | Behavior | Status Codes |
| :--- | :--- | :--- |
| `GET /` | Service root greeting | `200` |
| `GET /health` | Shallow process liveness (does not probe DB) | `200` |
| `GET /users?limit=20` | Ordered by `id`, `limit` `1..100` (`{"items": [...]}`) | `200`, `422` |
| `GET /users/{user_id}` | Single user projection (`id, name, email`) | `200`, `404`, `422` |
| `POST /users` | Creates user with lowercase-normalized email | `201`, `409`, `422` |
| `PATCH /users/{user_id}` | Updates `name` only | `200`, `404`, `422` |
| `DELETE /users/{user_id}` | Deletes user | `204`, `404`, `422` |

---

## Quick Start & Verification

```bash
# 1) Configure Supabase Session Pooler credentials (PGHOST, PGUSER, PGDATABASE, PGPASSWORD)
cp .env.example .env.local
# Apply app/sqls/schemas.sql (and optional app/sqls/seed_users.sql) in Supabase SQL Editor

# 2) Install & run (Python 3.13 + uv)
uv sync
uv run fastapi dev app/main.py     # Swagger UI: http://127.0.0.1:8000/docs

# 3) Verify tests & lint
uv run pytest tests/test_health.py tests/test_users.py -q
uv run ruff check . && uv run ruff format --check .
```
