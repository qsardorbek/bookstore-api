# Bookstore API

An async REST API for managing a bookstore's catalogue: books, authors and history. It also tracks anonymous visitors with cookies.

## Stack

Python 3.11 · FastAPI · SQLAlchemy (async) + asyncpg · Alembic · PostgreSQL · Hypercorn · Docker

## Endpoints (prefix `/api/v1`)

| Method | Path | Description |
|---|---|---|
| POST | `/book/add` | Add a book |
| GET | `/book/detail/{id}` | Book details |
| PATCH | `/book/update/{id}` | Update a book |
| DELETE | `/book/soft_delete/{id}` | Soft delete |
| DELETE | `/book/hard_delete/{id}` | Permanent delete |
| GET | `/book/rn_book` | Random book |
| POST | `/user/visit` | Register a visit (sets a cookie) |
| GET | `/user/me` | Current visitor |

## Run with Docker

```bash
docker compose up --build
alembic upgrade head   # inside the backend container
```

The API is on <http://localhost:8000> (docs at `/docs`). Configuration comes from environment variables with the `BK_` prefix (see `docker-compose.yaml`).
