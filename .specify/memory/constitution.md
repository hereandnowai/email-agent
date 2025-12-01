<!--
Sync Impact Report

- Version change: template -> 1.0.0
- Modified principles:
	- (new) I. Code Quality (NON-NEGOTIABLE)
	- (new) II. Testing Standards (NON-NEGOTIABLE)
	- (new) III. User Experience Consistency (SHOULD)
	- (new) IV. Performance & Resource Requirements (NON-NEGOTIABLE)
	- (new) V. Observability & Reliability (SUPPORTING)
- Added sections: Constraints & Standards, Development Workflow & Quality Gates
- Removed sections: none (template fully replaced)
- Templates updated: ✅ `.specify/templates/plan-template.md`
										✅ `.specify/templates/spec-template.md`
										✅ `.specify/templates/tasks-template.md`
- Templates pending review: ⚠ `.specify/templates/commands/*` (directory missing)
- Follow-up TODOs: RATIFICATION_DATE is unknown and marked TODO
-->

# Email Agent Constitution

## Core Principles

### I. Code Quality (NON-NEGOTIABLE)
All code MUST follow the project's coding standards and pass automated linting and static analysis before merge. Code MUST be modular, documented at the public API level, and include clear contracts (types/interfaces). Pull requests MUST include a short rationale for architecture choices when they increase complexity. Code reviews MUST verify readability, maintainability, and that public APIs are stable.

Rationale: Consistent, high-quality code reduces bugs, simplifies reviews, and lowers maintenance costs.

### II. Testing Standards (NON-NEGOTIABLE)
Tests are required before or alongside feature implementation (Test-First preferred). Every change MUST include unit tests covering positive and negative paths; features integrating multiple components MUST include contract and integration tests. CI MUST enforce a minimum coverage baseline for new code (project baseline to be defined in `README` or test policy). Flaky tests MUST be fixed or quarantined; no merge with >2% flaky test rate.

Rationale: Reliable automated tests ensure regressions are caught early and support safe refactoring.

### III. User Experience Consistency (SHOULD)
User-facing behavior MUST follow the established design system, language, and interaction patterns. Error messages MUST be actionable and consistent. Accessibility (WCAG AA where applicable) and localization expectations MUST be considered for user-facing components. UX decisions SHOULD be documented in the feature spec and validated by an acceptance test or checklist.

Rationale: Consistent UX improves user trust and reduces support overhead.

### IV. Performance & Resource Requirements (NON-NEGOTIABLE)
Performance goals MUST be defined as measurable targets (e.g., p95 latency, throughput, memory budgets) in the plan or spec. New features MUST include a basic performance assessment and, where applicable, benchmarks or profiling evidence. Changes that increase resource usage MUST include justification and a mitigation plan. CI or pre-merge checks SHOULD run lightweight performance smoke-tests for high-risk changes.

Rationale: Defining measurable performance targets prevents regressions and keeps the product usable at scale.

### V. Observability & Reliability (SUPPORTING)
All services and important libraries MUST emit structured logs, expose metrics for key business and technical signals, and include error handling that surfaces actionable context. Deployments MUST define SLOs and alerting thresholds for services in scope. Post-incident reviews MUST capture root causes and corrective actions.

Rationale: Observability enables fast diagnosis, reliable operation, and informed prioritization of fixes.

## Constraints & Standards

- **Technology & Stack**: Use the languages and runtime versions documented in each feature plan. Any deviation MUST be explicitly approved in the plan.
- **Security & Compliance**: Sensitive data handling and storage MUST follow applicable legal and regulatory controls; security reviews are required for changes touching auth/data storage.
- **Licensing**: Third-party dependencies MUST be compatible with project licensing; legal review for unclear licenses.
- **Accessibility & Localization**: User-facing features MUST document accessibility considerations and supported locales.
- **Performance Budgets**: Each major feature MUST include performance budgets (latency, memory, CPU) and testing plans.

## Development Workflow & Quality Gates

- **Branching & PRs**: Use feature branches; PRs MUST reference a plan/spec and include tests. PR titles and descriptions MUST follow the repository template.
- **Code Review**: All PRs require at least one approving review from a peer and one from a component owner for cross-cutting changes. Reviews MUST verify automated checks and the inclusion of tests.
- **CI Gates**: CI MUST run linting, unit tests, integration/contract tests (where applicable), and basic security scans. PRs failing gates MUST NOT be merged.
- **Release & Versioning**: Releases follow semantic versioning; changelogs MUST summarize breaking changes and migration steps.

## Governance

Amendments to this Constitution are governed as follows:

- Proposals: Any contributor may propose an amendment via a pull request that updates this file and includes a migration or compliance plan for impacted artifacts.
- Approval: Amendments MUST be approved by at least two maintainers, one of which MUST be a component owner or project lead.
- Versioning: The constitution follows semantic versioning. MAJOR bumps indicate incompatible principle redefinitions or removals; MINOR bumps indicate added principles or materially expanded guidance; PATCH for clarifications, typos, or non-semantic refinements.
- Review Cadence: The project SHOULD conduct a constitution compliance review at least annually and after any major release.

**Version**: 1.0.0 | **Ratified**: TODO(RATIFICATION_DATE): provide original adoption date | **Last Amended**: 2025-12-01
