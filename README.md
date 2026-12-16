# OSINT Hub

[English](README.md) · [Українська](README.uk.md)

A web application for username search across public platforms using **Sherlock** and **Maigret**, with multi-user authentication, query history, SQLite storage, and PDF report export.

## Features

- **Authentication**: User registration and login with signed session cookies and PBKDF2-HMAC-SHA256 password hashing.
- **Parallel engines**: Runs Sherlock and Maigret as separate processes; marks unavailable engines as offline without crashing.
- **Query history & PDF export**: Stores search results in SQLite via async SQLAlchemy 2.0 (`aiosqlite`) and exports reports using `reportlab`.

## Quick start

```bash
cp .env.example .env
# set a strong SECRET_KEY
docker compose up -d --build
```

## License

[MIT](LICENSE)
