---
description: "Task list for Intelligent Email Reader & Promotional Sender"
---

# Tasks: Intelligent Email Reader & Promotional Sender

**Input**: Design documents from `/specs/001-intelligent-email/`  
**Prerequisites**: `plan.md`, `spec.md`, `research.md`, `data-model.md`, `contracts/`  

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

- [ ] T001 Create repository skeleton and folders `backend/`, `frontend/`, `specs/001-intelligent-email/` (`/`)
- [ ] T002 Initialize Python backend project in `backend/` and add `requirements.txt` (`backend/requirements.txt`)
- [ ] T003 Initialize React frontend project in `frontend/` and add package manifest (`frontend/package.json`)
- [ ] T004 [P] Add linting and formatting configuration (`.github/workflows/lint.yml`, `backend/.flake8`, `frontend/.eslintrc`)
- [ ] T005 [P] Add CI templates for tests and linting (`.github/workflows/ci.yml`)
- [ ] T006 Create environment configuration templates and secret guidance (`backend/.env.example`, `frontend/.env.example`)
- [ ] T007 [P] Add infrastructure for secret management guidance (KMS) and doc `docs/secrets.md`

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infra and shared components that MUST be complete before user stories

- [ ] T008 Setup PostgreSQL schema and migrations framework using Alembic in `backend/` (`backend/alembic/`)
- [ ] T009 [P] Implement connector abstraction and interfaces in `backend/app/services/connectors.py` (Connector interface: `connect()`, `refresh_tokens()`, `read()`, `send()`, `revoke()`, `meta()`)
- [ ] T010 Implement secure token/credential storage and KMS integration (`backend/app/services/secrets.py`)
- [ ] T011 [P] Implement scheduler and worker skeleton for outbound sends (`backend/app/services/scheduler.py`, `backend/app/workers/`)
- [ ] T012 [P] Implement Send pipeline core (queue, sender interface) in `backend/app/services/sender.py`
- [ ] T013 [P] Add structured logging and metrics scaffolding (`backend/app/logging.py`, `backend/app/metrics.py`) and exporters
- [ ] T014 Create base ORM models and migrations for core entities in `backend/app/models/` (Contact, Template, Rule, SendHistory, AccountSettings)
- [ ] T015 [P] Add baseline tests and test fixtures (`backend/tests/conftest.py`, `backend/tests/unit/`) and CI integration
- [ ] T016 Implement a basic admin settings model to store per-account quotas and global caps (`backend/app/models/account_settings.py`)

**Checkpoint**: Foundational phase complete — user stories may be implemented independently after these tasks finish.

---

## Phase 3: User Story 1 - Intelligent Reader & Suggested Responder (Priority: P1) 🎯 MVP

**Goal**: Connect mailboxes, create rules, generate suggested replies and support optional auto-send.

**Independent Test**: Connect a sandbox mailbox, create a rule (subject contains "pricing" → Template A), send test email, verify suggested reply generated within 30s and auto-send occurs only when enabled.

### Implementation

- [ ] T017 [P] [US1] Implement mailbox connector for Google OAuth2 in `backend/app/services/connectors/google_connector.py`
- [ ] T018 [P] [US1] Implement generic IMAP fallback connector in `backend/app/services/connectors/imap_connector.py`
- [ ] T019 [US1] Implement rule parser and evaluator in `backend/app/services/rules.py`
- [ ] T020 [US1] Implement template renderer and variable binding in `backend/app/services/templates.py`
- [ ] T021 [US1] Implement suggested-reply generator using the rendering + lightweight NLU heuristics in `backend/app/services/suggested_reply.py`
- [ ] T022 [US1] Implement auto-send pipeline hook that enqueues sends from matched rules in `backend/app/services/auto_send.py`
- [ ] T023 [US1] Add unit tests for rule parsing, template rendering, and suggested reply generation (`backend/tests/unit/test_rules.py`, `backend/tests/unit/test_templates.py`)
- [ ] T024 [US1] Add integration tests for connector read/send flows (mock providers) in `backend/tests/integration/test_connectors.py`
- [ ] T025 [US1] Implement frontend UI for mailbox connect + rule creation in `frontend/src/pages/connectors/` and `frontend/src/pages/rules/`
- [ ] T026 [US1] Implement UX for suggested reply review & send in `frontend/src/components/SuggestedReply/`
- [ ] T027 [US1] Add logging and metrics for inbound processing and suggested reply latency (`backend/app/metrics.py` instrumenting `suggested_reply.py`)

**Checkpoint**: US1 can be demoed with a sandbox mailbox and rule-based suggested replies.

---

## Phase 4: User Story 2 - Bulk Promotional Sender with Category Controls (Priority: P1)

**Goal**: Import CSV contacts, categorize them, schedule outbound promotional emails with quotas and deduplication.

**Independent Test**: Import 100-row CSV, configure 2/day and categories, run scheduled send simulation and verify correct contacts chosen, no duplicates, logs recorded.

### Implementation

- [ ] T028 [P] [US2] Implement CSV import endpoint and parser in `backend/app/api/imports.py` and worker `backend/app/workers/import_worker.py`
- [ ] T029 [US2] Implement Contact model and CSV validation rules in `backend/app/models/contact.py`
- [ ] T030 [US2] Implement category assignment UI and import review UI in `frontend/src/pages/imports/`
- [ ] T031 [US2] Implement campaign/batch model and selection logic in `backend/app/services/campaign.py`
- [ ] T032 [US2] Implement scheduler logic to pick next contact per selected categories honoring `daily_send_limit` and `global_daily_cap` in `backend/app/services/scheduler.py`
- [ ] T033 [US2] Implement deduplication guard using SendHistory keys in `backend/app/services/dedupe.py`
- [ ] T034 [US2] Implement outbound sender adapters for SMTP and provider HTTP APIs in `backend/app/services/sender_adapters/`
- [ ] T035 [US2] Add delivery logging pipeline and persistence to `backend/app/services/logging.py` and `backend/app/models/send_history.py`
- [ ] T036 [US2] Add tests for CSV import, dedupe logic, and scheduler behavior (`backend/tests/integration/test_imports.py`, `backend/tests/unit/test_dedupe.py`)
- [ ] T037 [US2] Implement admin UI for quotas and global caps in `frontend/src/pages/admin/` and link to account settings

**Checkpoint**: US2 should be able to run scheduled sends with proper quotas and logs in a staging environment.

---

## Phase 5: User Story 3 - Admin Controls, Templates & Delivery Logs (Priority: P2)

**Goal**: Editing templates, viewing delivery logs, managing retention and exports.

**Independent Test**: Edit a template, trigger a send to test contact, verify updated template used and logs include full status with timestamps; run retention job to archive older logs.

### Implementation

- [ ] T038 [P] [US3] Implement Template Editor & Preview UI in `frontend/src/components/TemplateEditor/`
- [ ] T039 [US3] Implement Template versioning and preview API in `backend/app/api/templates.py`
- [ ] T040 [US3] Implement Delivery Logs UI with filters and export in `frontend/src/pages/logs/`
- [ ] T041 [US3] Implement retention/archival job and config (`backend/app/jobs/retention_job.py`) and admin controls (`backend/app/api/admin.py`)
- [ ] T042 [US3] Add tests for template rendering/versions and log export (`backend/tests/unit/test_templates.py`, `backend/tests/integration/test_logs.py`)

---

## Phase N: Polish & Cross-Cutting Concerns

**Purpose**: Security, performance, documentation, and release readiness

- [ ] T043 [P] Security review for token storage, connector flows, and secret handling (`docs/security_review.md`)
- [ ] T044 [P] Add end-to-end integration tests and flaky-test guard (`tests/integration/e2e/`)
- [ ] T045 Performance: Add lightweight performance smoke-tests and CI job (`.github/workflows/perf-smoke.yml`)
- [ ] T046 [P] Documentation updates: `specs/001-intelligent-email/quickstart.md`, API docs from `contracts/openapi.yaml`
- [ ] T047 [P] Update README and release notes; prepare migration notes for existing users

---

## Dependencies & Execution Order

- **Setup (Phase 1)**: No dependencies — run immediately.  
- **Foundational (Phase 2)**: Depends on Setup completion — BLOCKS all user stories.  
- **User Stories (Phase 3+)**: Depend on Foundational completion. After foundational tasks complete, user stories may proceed in parallel as staffing allows.  

### User Story Dependencies

- **US1 (P1)**: Depends on T009 (connector interfaces), T010 (token storage), T014 (models) and scheduler skeleton T011 for auto-send features.  
- **US2 (P1)**: Depends on T008 (DB/migrations), T014 (models), T011 (scheduler), T012 (send pipeline) and T016 (account settings).  
- **US3 (P2)**: Depends on models (T014), send history (T035), and retention job (T041).

## Parallel Opportunities

- Linting/CI tasks (T004, T005) can run in parallel with project init (T002/T003).  
- Connector implementations for Google and IMAP (T017, T018) are parallelizable.  
- Template UI (T038) can be developed in parallel with backend template APIs (T039) if contract is agreed.  
- CSV import processing (T028) and frontend import UI (T030) can be parallelized once API contract is defined.

## Parallel Example: User Story 2

```bash
# Launch import and dedupe work in parallel (developer A and B)
# Developer A: implement CSV import endpoint (T028)
# Developer B: implement dedupe logic and tests (T033, T036)
```

## Implementation Strategy

- MVP First: Implement Phase 1 & Phase 2, then deliver User Story 1 (Intelligent Reader & Suggested Responder) as the MVP. Validate suggested responses end-to-end before adding bulk promotional sender.  
- Incremental Delivery: After MVP, implement User Story 2, then User Story 3. Add polish and scale improvements last.  
- Testing: Write unit tests first for parsing/rendering/dedupe logic, then add integration tests with provider mocks, and finally E2E tests for critical flows.

---

## Task Summary & Counts

- Total tasks: 47  
- Tasks per story:  
  - Setup/Foundation: 16  
  - US1: 11  
  - US2: 10  
  - US3: 5  
  - Polish: 5

## File

Tasks file: `specs/001-intelligent-email/tasks.md`

## Implementation Notes

- Use the `checklists/implementation.md` to guide PR creation and tests.  
- Ensure CI enforces linting and runs unit/integration suites before merging feature branches.

---

**MVP suggestion**: Deliver User Story 1 first (suggested replies + safe auto-send toggle).  

*** End of tasks.md
