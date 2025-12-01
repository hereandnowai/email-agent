# email-agent Development Guidelines

Auto-generated from all feature plans. Last updated: 2025-12-01

## Active Technologies

- Python backend (recommended: Python 3.11); Frontend: React (Node 18+ / Vite or CRA). + Recommendation: `FastAPI` (backend HTTP + async IMAP/SMTP clients), `SQLAlchemy` or `Tortoise ORM`; frontend: `React`, `Vite`, `React Query`. Choose provider SDKs for OAuth (google-auth, MSAL) and an ESP/SMTP client (aiosmtplib or provider HTTP APIs). **FR-C1 resolved: Hybrid auth (OAuth2 for major providers + IMAP/SMTP fallback)**. (001-intelligent-email)

## Project Structure

```text
src/
tests/
```

## Commands

cd src [ONLY COMMANDS FOR ACTIVE TECHNOLOGIES][ONLY COMMANDS FOR ACTIVE TECHNOLOGIES] pytest [ONLY COMMANDS FOR ACTIVE TECHNOLOGIES][ONLY COMMANDS FOR ACTIVE TECHNOLOGIES] ruff check .

## Code Style

Python backend (recommended: Python 3.11); Frontend: React (Node 18+ / Vite or CRA).: Follow standard conventions

## Recent Changes

- 001-intelligent-email: Added Python backend (recommended: Python 3.11); Frontend: React (Node 18+ / Vite or CRA). + Recommendation: `FastAPI` (backend HTTP + async IMAP/SMTP clients), `SQLAlchemy` or `Tortoise ORM`; frontend: `React`, `Vite`, `React Query`. Choose provider SDKs for OAuth (google-auth, MSAL) and an ESP/SMTP client (aiosmtplib or provider HTTP APIs). **FR-C1 resolved: Hybrid auth (OAuth2 for major providers + IMAP/SMTP fallback)**.

<!-- MANUAL ADDITIONS START -->
<!-- MANUAL ADDITIONS END -->
