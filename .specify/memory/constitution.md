<!--
Sync Impact Report
Version change: N/A → 1.0.0
Modified principles:
- Principle 1 placeholder → I. Code Quality & Maintainable Design
- Principle 2 placeholder → II. Test-First Reliability
- Principle 3 placeholder → III. User Experience Consistency
- Principle 4 placeholder → IV. Performance & Efficiency Commitments
Added sections:
- Delivery Standards
- Workflow & Quality Review
Removed sections:
- Placeholder principle 5 block
Templates requiring updates:
- ✅ .specify/templates/plan-template.md
- ✅ .specify/templates/spec-template.md
- ✅ .specify/templates/tasks-template.md
Follow-up TODOs:
- None
-->
# sock5 Constitution

## Core Principles

### I. Code Quality & Maintainable Design
**Mandates**
- Every contribution must pass shared linting, formatting, and static-analysis profiles; CI fails on warnings or todo comments.
- Architectural intent for new modules is documented (docstring or ADR excerpt) and reviewed before merge.
- Interfaces expose stable contracts with dependency boundaries owned by module maintainers; breaking changes require plan-level approval.
**Rationale**: Enforcing consistent engineering discipline keeps the small codebase predictable, lowers MTTR, and avoids accidental drift.

### II. Test-First Reliability
**Mandates**
- Tests precede implementation (red-green-refactor) and block merges until failing tests validate coverage.
- Each feature delivers unit, integration, and contract tests mapped to user stories with ≥90% critical-path statement coverage.
- Regression suites run in CI on every PR and nightly; flaky tests are quarantined within 24 hours with a remediation task.
**Rationale**: Test-first delivery ensures defects surface before users experience them and that future refactors remain safe.

### III. User Experience Consistency
**Mandates**
- Plans and specs define canonical flows, style tokens, and error-message language; deviations require UX review notes.
- All touchpoints (CLI, API, UI) provide consistent input validation, human-readable errors, and accessibility expectations.
- UX acceptance tests or scripted walkthrough videos accompany each release to prove adherence to the baseline experience.
**Rationale**: Consistent experiences sustain user trust and enable support, documentation, and automation to scale.

### IV. Performance & Efficiency Commitments
**Mandates**
- Every feature declares measurable latency, throughput, and resource ceilings; CI enforces automated micro/benchmark tests when feasible.
- Release candidates include instrumentation hooks (metrics/logging/tracing) that surface real-time performance data.
- Performance regressions >5% on agreed budgets trigger a rollback or hotfix plan before wider rollout.
**Rationale**: Guarding explicit performance budgets keeps the product responsive and cost-effective as usage grows.

## Delivery Standards
1. **Traceable Requirements**: User stories, specs, and tasks must reference the governing principle(s) they satisfy.
2. **Evidence of Quality**: Each PR links to lint/test reports plus a checklist confirming code review, documentation, and dependency updates.
3. **UX Consistency Pack**: Deliver artifacts (mockups, CLI transcripts, or UX spec) that document differences from prior releases.
4. **Performance Artifacts**: Provide baseline metrics, test scripts, and dashboards showing the latest measurement results.
5. **Operational Readiness**: Provide rollback steps and monitoring alerts tied to the instrumentation referenced in Principle IV.

## Workflow & Quality Review
- **Spec → Plan → Tasks**: Specs capture UX/performance budgets, plans convert them into architecture decisions, and tasks enumerate implementation plus validation work.
- **Review Cadence**: At least two maintainers review each plan and implementation, explicitly signing off on Principles I–IV compliance.
- **Change Management**: Breaking changes require an RFC/ADR, updated spec references, and backfill tasks for dependent teams.
- **Release Gating**: A release cannot ship until Constitution Checklists pass and evidence for Delivery Standards is attached to the release ticket.

## Governance
- **Authority**: This constitution supersedes informal practices; conflicts resolve in favor of the stricter rule.
- **Amendments**: Updates require consensus from two maintainers plus the product owner, documented via PR referencing this file and linked evidence.
- **Versioning Policy**: MAJOR updates redefine or remove principles/governance, MINOR updates add principles/sections, PATCH updates clarify language without changing obligations.
- **Compliance Review**: Quarterly audits and every release retro confirm adherence; findings must be logged with remediation tasks before the next cycle.

**Version**: 1.0.0 | **Ratified**: 2025-11-29 | **Last Amended**: 2025-11-29
