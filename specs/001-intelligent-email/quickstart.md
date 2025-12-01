# Quickstart: Intelligent Email Reader & Promotional Sender (dev)

## Prerequisites

- Python 3.11
- Node 18+
- PostgreSQL (or SQLite for local dev)
- Docker (optional)

## Setup (dev)

1. Backend

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements.txt
cp backend/.env.example backend/.env
# set OAuth client IDs/secrets and DB URL
```

2. Frontend

```bash
cd frontend
npm install
npm run dev
```

3. Tests

```bash
# backend
pytest -q
# frontend
npm test
```

## OAuth sandbox notes

- Create test Google Workspace and Outlook sandbox projects and set redirect URIs to `http://localhost:8000/auth/callback`.
- For Zoho, test if OAuth is available; otherwise configure IMAP test account.

## Running CSV import locally

- Use `scripts/import_csv.py --file contacts.csv --account test` (example script to be implemented)

## Notes

This quickstart is a minimal developer guide and will be expanded in Phase 1 when code skeletons are created.
