<!--
Sync Impact Report
- Version change: (unversioned template) → 1.0.0
- Modified principles:
  - Template principle 1 (name slot) → I. Code Quality
  - Template principle 2 (name slot) → II. Testing Standards (NON-NEGOTIABLE)
  - Template principle 3 (name slot) → III. User Experience Consistency
  - Template principle 4 (name slot) → IV. Performance Requirements
  - Template principle 5 (name slot) → removed (four principles requested; slot not used)
- Added sections:
  - Quality Gates (replaces template section 2 slot)
  - Development Workflow (replaces template section 3 slot)
- Removed sections: none
- Follow-up TODOs: none
- Ratification: initial adoption recorded on 2026-12-03
-->

# Job Hunt Constitution

## Core Principles

### I. Code Quality

Code MUST be readable, intentional, and maintainable by any contributor without private context.
Every change MUST pass automated formatting, linting, and static analysis with zero errors and no new
warnings. Modules MUST have a single, stated responsibility and expose narrow, documented interfaces;
duplicated logic MUST be extracted or explicitly justified. Dead code, commented-out code, and
unused dependencies MUST NOT be merged. Complexity MUST be justified in review: any function that
exceeds the project's configured complexity limit MUST be refactored or annotated with a rationale.
Code review MUST verify correctness, naming, error handling, and adherence to this constitution
before approval.

**Rationale**: A job-hunt product evolves quickly and is maintained by a small team. Unchecked
complexity compounds into defects and slows every future change; enforcing clarity at merge time is
cheaper than remediation later.

### II. Testing Standards (NON-NEGOTIABLE)

Every behavior change MUST ship with automated tests that fail without the change and pass with it.
Unit tests MUST cover business logic and edge cases; integration tests MUST cover seams between
modules, persistence, and external services. Tests MUST be deterministic, isolated, and runnable
locally with a single documented command. Flaky tests MUST be fixed or quarantined within one
business day and MUST NOT be ignored. Critical user flows (authentication, job search, application
submission, and data mutation) MUST have end-to-end coverage. Changed code MUST maintain at least
80% line coverage, and coverage MUST NOT decrease. Tests MUST be written or updated before a change
is considered complete; merging untested behavior is prohibited.

**Rationale**: Tests are the executable specification of acceptable behavior. Making them mandatory
and deterministic keeps refactoring safe and prevents regressions from reaching users.

### III. User Experience Consistency

All user-facing surfaces MUST use the project's shared design tokens and reusable components for
color, typography, spacing, and interaction states. Terminology, navigation patterns, and feedback
messages MUST be consistent across screens and features. Every interactive element MUST define
loading, empty, error, and success states; silent failures are prohibited. Interfaces MUST meet
WCAG 2.1 AA accessibility requirements, including keyboard operability, visible focus, semantic
markup, and sufficient contrast. Layouts MUST remain usable on supported viewport sizes, and any
new visual pattern MUST be reviewed and adopted into the shared system rather than implemented as a
one-off. User-facing copy MUST be clear, actionable, and free of internal jargon.

**Rationale**: Inconsistent or inaccessible interfaces erode trust and increase support burden.
A shared, accessible design system keeps the experience predictable and reduces per-feature effort.

### IV. Performance Requirements

User-facing pages MUST meet these targets at the 75th percentile on a representative mid-tier
device and network: Largest Contentful Paint ≤ 2.5s, Interaction to Next Paint ≤ 200ms, and
Cumulative Layout Shift ≤ 0.1. Server APIs MUST respond within 300ms at p95 under expected load.
Initial client JavaScript for any route MUST stay within the agreed bundle budget, and new
dependencies MUST be justified by measured benefit. Performance MUST be measured with automated
tooling in CI, and regressions beyond budget MUST block merge. Optimizations MUST be driven by
profiling data, not speculation, and queries MUST avoid unbounded scans or N+1 access patterns.

**Rationale**: Job seekers abandon slow experiences, and performance degrades silently without
enforced budgets. Measurable thresholds turn performance from an aspiration into a merge gate.

## Quality Gates

Every pull request MUST pass CI (format, lint, static analysis, unit and integration tests, and
performance checks) before review. Reviewers MUST verify compliance with all four core principles
and MUST block changes that violate them. The definition of done includes tests, documentation for
new public behavior, accessibility review for user-facing changes, and no unresolved critical or
high-severity findings. New dependencies MUST be reviewed for license, maintenance status, and
security posture, and MUST be pinned. Security and privacy MUST be considered for every change that
handles personal or application data; secrets MUST NEVER be committed.

## Development Workflow

Work MUST begin from a written specification or issue that states the problem, acceptance criteria,
and performance implications. Branches MUST be short-lived and merged through reviewed pull
requests; direct commits to the main branch are prohibited. Changes MUST be small enough to review
coherently and MUST NOT mix unrelated refactors with behavior changes. Public interfaces and
operational runbooks MUST be documented alongside the code. Releases MUST follow semantic
versioning, and breaking changes MUST include a migration path. Observability MUST be preserved:
new critical paths MUST emit structured logs and meaningful error signals.

## Governance

This constitution supersedes all other development practices and conventions. Amendments MUST be
proposed in writing, describe the motivation and impact, and be reviewed by at least one maintainer
before adoption. Approved amendments MUST update this document and its version. Versioning follows
semantic versioning: MAJOR for backward-incompatible removals or redefinitions of principles, MINOR
for new principles or materially expanded guidance, and PATCH for clarifications and
non-semantic refinements. Every pull request review MUST verify compliance; exceptions MUST be
documented in the review with a rationale and a removal date, and MUST NOT become permanent
practice. Compliance MUST be reviewed at least quarterly, and this constitution MUST be revisited
whenever the team, architecture, or product scope changes materially.

**Version**: 1.0.0 | **Ratified**: 2026-12-03 | **Last Amended**: 2026-12-03
