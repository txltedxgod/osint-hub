# osint-hub

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/osint-hub/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/osint-hub/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

A web application for username search across public platforms using **Sherlock** and **Maigret**, with multi-user authentication, query history, SQLite storage, and PDF report export.

## Highlights

- **Focused Python codebase** — structured around `CONTRIBUTING.md`.
- **Automated verification** — includes local checks and GitHub Actions CI.
- **HTTP API** — exposes `8` documented route(s) including `GET /health`.

---

## Architecture

```mermaid
flowchart LR
    CLI[Client / HTTP] --> API[FastAPI / App Entrypoint]
    API --> SVC[Core Logic & Storage]
```

## Project layout

```text
CONTRIBUTING.md
Dockerfile
Makefile
SECURITY.md
app/ (__init__.py, config.py, database.py, dependencies.py...)
data/
docker-compose.yml
docs/
pyproject.toml
requirements-dev.txt
requirements.txt
tests/ (test_app_flows.py, test_security_and_search.py)
```

## Quick start

```bash
pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## API endpoints

- `GET /health`
- `GET /register`
- `POST /register`
- `GET /login`
- `POST /login`
- `GET /logout`
- `GET /{search_id}`
- `GET /{search_id}/pdf`

## Testing

```bash
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
