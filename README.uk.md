# osint-hub

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/osint-hub/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/osint-hub/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Вебзастосунок для пошуку облікових записів за іменем користувача на публічних платформах за допомогою **Sherlock** і **Maigret**, із багатокористувацькою автентифікацією, історією запитів, базою SQLite та експортом звітів у PDF.

## Ключові особливості

- **Чітка структура на Python** — основні компоненти зосереджені в `CONTRIBUTING.md`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.
- **HTTP API** — надає `8` маршрутів, зокрема `GET /health`.

---

## Архітектура

```mermaid
flowchart LR
    CLI[Клієнт / HTTP] --> API[FastAPI / Точка входу]
    API --> SVC[Основна логіка та сховище]
```

## Структура проєкту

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

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Ендпоїнти API

- `GET /health`
- `GET /register`
- `POST /register`
- `GET /login`
- `POST /login`
- `GET /logout`
- `GET /{search_id}`
- `GET /{search_id}/pdf`

## Тестування

```bash
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
