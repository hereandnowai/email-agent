
# Implementation Plan: Intelligent Email Reader & Promotional Sender

**Branch**: `001-intelligent-email` | **Date**: 2025-12-01 | **Spec**: `spec.md`
**Input**: Feature specification from `/specs/001-intelligent-email/spec.md`

## Summary

Build a web application (Python backend + React frontend) that: (1) reads inbound emails, generates suggested replies or automatically sends templated responses according to user-defined rules, and (2) performs scheduled outbound promotional sends from CSV-imported contact lists with category-aware scheduling, deduplication, and delivery logs. The architecture uses connector abstractions (OAuth2 + IMAP fallback), a scheduler/worker for outbound sends, persistent send history for deduplication and auditing, and a simple admin UI for quotas and retention.

## Technical Context

**Language/Version**: Python backend (recommended: Python 3.11); Frontend: React (Node 18+ / Vite or CRA).  
**Primary Dependencies**: Recommendation: `FastAPI` (backend HTTP + async IMAP/SMTP clients), `SQLAlchemy` or `Tortoise ORM`; frontend: `React`, `Vite`, `React Query`. Choose provider SDKs for OAuth (google-auth, MSAL) and an ESP/SMTP client (aiosmtplib or provider HTTP APIs). **FR-C1 resolved: Hybrid auth (OAuth2 for major providers + IMAP/SMTP fallback)**.  
**Storage**: Recommendation: PostgreSQL for production; SQLite for local/dev. SendHistory and contact catalogs persisted in DB; attachments and large exports to object storage (S3) if needed.  
**Testing**: Backend: `pytest` + `pytest-asyncio` for async flows; Frontend: `jest` + `@testing-library/react`. Integration tests for connector flows should use mocks or test/sandbox accounts.  
**Target Platform**: Linux server (cloud-hosted), containerized (Docker) with orchestration optional (Kubernetes) for scale.  
**Project Type**: Web application (separate `backend/` and `frontend/` directories).  
**Performance Goals**: From the spec: suggested reply generation p95 <= 30s, CSV validation for 10k rows <= 2 minutes (validation only), delivery log queries for 30-day window <= 5s p95 (subject to deployment). Further SLOs TBD during implementation.  
**Constraints**: Per-account daily send limits and optional global caps; deduplication window default 90 days; tokens and credentials MUST be encrypted at rest; follow RBAC for admin actions.  
**Scale/Scope**: Initial target: single-tenant or small multi-tenant deployments (100s of accounts). Larger scale (10k+ accounts) requires horizontal scaling of scheduler and database partitioning — **NEEDS CLARIFICATION** if target scale is larger.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

Gates evaluated against `.specify/memory/constitution.md`:

- **Code Quality**: Spec requires linting and static analysis; plan recommends lint configs. CHECK: Implementation must add CI configs and lint rules before merges (ACTION).  
- **Testing Standards**: Spec requires unit/integration/contract tests; test strategy referenced in spec. CHECK: Add CI test workflows (ACTION).  
- **User Experience Consistency**: UX acceptance criteria and accessibility notes present in spec. CHECK: UI design system and accessibility checklist to be added during Phase 1.  
- **Performance & Observability**: Measurable goals are present (generation latency, CSV validation); observability requirements added (structured logs, metrics). CHECK: Add metrics instrumentation plan in Phase 1.

Result: The feature spec maps to constitution principles and passes the initial constitution check at a policy level. Implementation artifacts required before merge: CI workflows (lint/test), formal performance smoke-tests, and documented API contracts. Any violations discovered in Phase 1 must be justified in Complexity Tracking.

## Project Structure (selected)

```text
backend/                 # Python FastAPI app
  ├── app/
  │   ├── api/
  │   ├── services/      # connectors, scheduler, send pipeline
  │   ├── models/        # ORM models: Contact, Template, Rule, SendHistory, AccountSettings
  │   └── tests/
frontend/                # React app
  ├── src/
  │   ├── components/
  │   ├── pages/
  │   └── services/
specs/001-intelligent-email/
  ├── spec.md
  ├── plan.md
  ├── research.md
  ├── data-model.md
  ├── quickstart.md
  └── contracts/
tests/
  ├── integration/
  └── unit/
```

**Structure Decision**: Web app with separated backend (FastAPI) and frontend (React). Database: PostgreSQL recommended for production.

## Phase 0: Research (outputs)

- `research.md` (created) — captures decisions for hybrid auth, quotas, retention, mailbox provider details (Google Workspace + Zoho) and recommended connector approach.  
- Action items: confirm production scale targets (NEEDS CLARIFICATION if >1000 accounts), finalize provider SDK choices, and pick DB hosting (managed Postgres vs self-hosted).

## Phase 1: Design & Contracts (next)

1. Produce `data-model.md` describing schema for Contact, Template, Rule, Campaign, SendHistory, AccountSettings.  
2. Generate API contracts (OpenAPI) for mailbox connection endpoints, template management, CSV import, and delivery logs — place under `contracts/`.  
3. Create `quickstart.md` with dev setup, env var requirements, and test account setup for OAuth sandboxing.  
4. Update agent context by running `.specify/scripts/bash/update-agent-context.sh copilot` (done as part of Phase 1 workflow).  

## Complexity Tracking

No constitution violations requiring justification detected at this phase. If chosen scale increases beyond initial assumptions, complexity tracking will document partitioning, sharding, and cross-tenant concerns.

---

**Next steps**: Phase 0 complete. Created `research.md`. Proceed to Phase 1 to produce `data-model.md`, `contracts/`, and `quickstart.md`, and update the agent context.  
