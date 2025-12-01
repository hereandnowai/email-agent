# Phase 0 Research: Intelligent Email Reader & Promotional Sender

**Feature**: Intelligent Email Reader & Promotional Sender
**Branch**: 001-intelligent-email
**Date**: 2025-12-01

## Decisions (resolved NEEDS CLARIFICATION items)

### FR-C1 — Mailbox Authentication
- Decision: Hybrid authentication (OAuth2 for major providers + IMAP/SMTP fallback).
- Providers: `contact@hereandnow.co.in` (Google Workspace — OAuth2), `info@hereandnowai.com` (Zoho Mail — OAuth2 if available, otherwise IMAP/SMTP fallback).
- Rationale: OAuth2 is preferred for security and UX for major providers; IMAP fallback maximizes coverage for smaller or legacy providers.
- Implementation notes:
  - Implement connector abstraction with methods: `connect()`, `refresh_tokens()`, `read()`, `send()`, `revoke()`, and `meta()`.
  - OAuth2: use provider SDKs (google-auth, MSAL) and follow recommended scopes. Store refresh tokens encrypted (KMS).
  - IMAP/SMTP: support STARTTLS/TLS and app-password workflows; store credentials encrypted and show security warnings.
  - UI: provider buttons + "Other/IMAP" fallback form with helper text.

### FR-C2 — Sending Rate Limits
- Decision: Per-account.defaults with optional global caps configurable by admin.
- Rationale: Provides per-customer control plus a deployment safety net for hosted platforms.
- Implementation notes:
  - DB fields: `daily_send_limit`, `daily_send_count`, `last_reset_timestamp`, and `global_daily_cap` in admin settings.
  - Scheduler must account for per-account and global caps; surface queue/backoff reasons in logs/UI.
  - Provide admin override and alerts when caps are approached.

### FR-C3 — Data Retention
- Decision: Default retention 90 days for send history and delivery logs; support optional archival to cold storage.
- Rationale: Balance between auditability and storage/privacy costs.
- Implementation notes:
  - Soft-delete then optional move-to-archive workflow; provide UI for exporting logs before deletion.
  - Deduplication keys are maintained for the retention window (90 days) only.

## Alternatives Considered

- Auth alternatives:
  - IMAP-only: easier to implement but inferior UX and security for Google/Outlook.
  - OAuth-only: more secure but excludes mailboxes without OAuth support.

- Quota alternatives:
  - Global-only limits: simpler but inflexible and problematic for multi-tenant deployments.

- Retention alternatives:
  - 30 days: reduces storage cost but limits auditability.
  - 365 days: excellent auditability, higher storage cost and compliance risk.

## Actionable Research Tasks

- Confirm production scale targets (if >1000 accounts, detail scaling/partitioning plan).  
- Choose backend framework (FastAPI recommended) and confirm Node/React toolchain (Vite recommended) — finalize versions.  
- Select PostgreSQL hosting (managed vs self-hosted).  
- Decide on the outbound provider approach (SMTP vs ESP API integration) — research provider API options and quota costs.

## Outputs

- This document (research.md) records final decisions for FR-C1..FR-C3.
- Next: produce `data-model.md`, `contracts/` (OpenAPI contracts) and `quickstart.md` in Phase 1.
