# Implementation & PR Checklist: Intelligent Email Reader & Promotional Sender

**Created**: 2025-12-01
**Spec**: ../spec.md

## High-level PRs / Branches

- feat/auth/connectors — add connector interface & OAuth + IMAP implementations
- feat/scheduler/quotas — implement per-account & global cap logic and scheduler changes
- feat/retention — add retention config + deletion/archival jobs
- feat/templates-ui — template editor & preview, variable binding
- feat/imports/csv — CSV import, validation, category assignment
- feat/logs — delivery logs, search, export
- tests/integration — add integration test suites for connectors, quota enforcement, dedup window
- chore/spec — update spec.md and add migration notes

## PR Checklist (must satisfy before merge)

- [ ] Code follows project linting and static analysis rules
- [ ] Unit tests added for core logic (parsing, dedupe, template rendering)
- [ ] Integration tests for connectors and scheduler (mocks allowed for provider APIs)
- [ ] Credentials/tokens persisted encrypted; KMS or equivalent in place for secrets
- [ ] Scheduler respects per-account daily limits and admin global cap
- [ ] Delivery logs recorded with structured logs and metrics emitted
- [ ] Retention job implemented and configurable via admin UI
- [ ] UX: mailbox connect flows include provider buttons and an "Other/IMAP" fallback form
- [ ] Security review done for token storage and send-rate logic

## Quick QA steps

1. Connect Gmail account via OAuth and verify token refresh and revoke flows.
2. Connect Zoho account via OAuth or IMAP fallback and verify read/send operations.
3. Import a 100-row CSV and validate the import report for errors/warnings.
4. Configure daily sends (e.g., 2/day) and run a scheduled send simulation; verify quotas respected and logs recorded.
5. Simulate repeated bounce to confirm flagging and exclusion logic.
6. Run retention job on test data and confirm archival/deletion behavior as configured.

## Security & Compliance (pre-merge)

- Ensure secrets are not checked into source control.
- Document required environment variables and secret scopes for KMS.
- Add data retention policy to admin UI and docs.

***

If you want, I can open a branch/PR that contains only:
- `specs/001-intelligent-email/spec.md` (updated)
- `specs/001-intelligent-email/checklists/requirements.md` (updated)
- `specs/001-intelligent-email/checklists/implementation.md` (this file)

and a short PR description summarizing the decisions and next steps.
