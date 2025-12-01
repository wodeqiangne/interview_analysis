<!--
Sync Impact Report
Version change: 1.0.0 → 1.1.0
Modified principles:
- I. Code Quality & Maintainable Design → I. Protocol-Safe Code & Maintainable Design
- II. Test-First Reliability → II. Deterministic Test-First Reliability
- III. User Experience Consistency → III. Consistent User & Operator Experience
- IV. Performance & Efficiency Commitments → IV. Performance & Efficiency Guardrails
Added sections:
- V. Zero-Trust Security & Privacy
- Security & Privacy Dossier (Delivery Standards)
- Security Review Cadence (Workflow & Quality Review)
Removed sections:
- None
Templates requiring updates:
- ✅ .specify/templates/plan-template.md
- ✅ .specify/templates/spec-template.md
- ✅ .specify/templates/tasks-template.md
Follow-up TODOs:
- None
-->
# sock5 Constitution

## Core Principles

### I. Protocol-Safe Code & Maintainable Design
**Mandates**
- Every contribution passes shared linting, formatting, type-checking, and static-analysis gates with zero warnings or TODO/FIXME comments.
- Architecture notes and ADRs capture SOCKS5 protocol invariants (handshake order, address encoding, ACL enforcement) before implementation begins.
- Public interfaces are versioned contracts; dependency graph changes document the blast radius and obtain module-owner approval before merge.
**Rationale**: Sock5 sits on the network boundary—disciplined, protocol-aware design prevents undefined behavior and keeps refactors safe.

### II. Deterministic Test-First Reliability
**Mandates**
- Tests describing new flows or fixes land before functional code (red→green→refactor) and block merges until they pass.
- Critical-path modules maintain ≥90% statement coverage plus contract tests for negotiation, tunneling, and auth handshake flows on every PR and nightly run.
- Flaky suites are quarantined within 24 hours and tracked with remediation tasks before release sign-off.
**Rationale**: Deterministic test-first habits surface regressions in the many connection states long before users experience dropped tunnels.

### III. Consistent User & Operator Experience
**Mandates**
- Specs and plans publish canonical CLI/API samples, error catalogs, and operator runbooks; deviations require explicit UX review notes.
- CLI, API, and observability surfaces enforce identical validation, error copy, localization, and accessibility guarantees.
- Releases include UX acceptance scripts or recordings proving both customer and operator workflows behave as promised.
**Rationale**: Predictable experiences cut support load, accelerate automation, and keep high-sensitivity networking operations intuitive.

### IV. Performance & Efficiency Guardrails
**Mandates**
- Every feature defines latency, throughput, and resource ceilings by deployment tier; CI and nightly jobs run benchmarks or load tests to prove budgets.
- Instrumentation (metrics/logging/tracing) ships with the code, exposing counters for connection attempts, failures, buffering, and resource use.
- Performance regressions >5% on agreed budgets trigger rollback or mitigation plans before broader rollout.
**Rationale**: Guarding performance budgets keeps the proxy responsive, cost-efficient, and aligned to customer SLAs.

### V. Zero-Trust Security & Privacy
**Mandates**
- Connections enforce encryption, credential isolation, and secret rotation policies; plans specify how keys/configuration are stored, rotated, and audited.
- Each feature delivers a threat model plus hardening tasks covering authentication paths, ACLs, dependency CVE monitoring, and supply-chain controls.
- Audit logging across connect/disconnect events, failure codes, and config changes is implemented and retained per compliance requirements.
**Rationale**: Sock5 brokers sensitive traffic, so hardened, traceable controls prevent data leakage and lateral movement.

## Delivery Standards
1. **Traceable Requirements**: User stories, specs, and tasks reference the principle(s) they prove, including security/privacy implications.
2. **Evidence of Quality**: Each PR links to lint/type-check/test reports plus checklists confirming code review, documentation, and dependency updates.
3. **UX Consistency Pack**: Provide mockups, CLI transcripts, or UX specs showing how flows evolved and how they were validated.
4. **Performance Artifacts**: Attach baseline metrics, benchmark scripts, and dashboards tied to the budgets declared for Principle IV.
5. **Operational Readiness**: Ship rollback steps, monitoring alerts, and runbooks tied to the instrumentation referenced in Principle IV.
6. **Security & Privacy Dossier**: Include threat-model deltas, encryption/secret-management evidence, and audit-log coverage proving Principle V.

## Workflow & Quality Review
- **Spec → Plan → Tasks**: Specs capture UX/performance budgets, plans convert them into architecture decisions, and tasks enumerate implementation plus validation work.
- **Review Cadence**: At least two maintainers review each plan and implementation, explicitly signing off on Principles I–V compliance.
- **Security Review**: A dedicated security reviewer validates Principle V artifacts (threat model, hardening tasks, CVE scans) prior to release.
- **Change Management**: Breaking changes require an RFC/ADR, updated spec references, and backfill tasks for dependent teams.
- **Release Gating**: A release cannot ship until Constitution Checklists prove Principles I–V plus Delivery Standards evidence are attached to the release ticket.

## Governance
- **Authority**: This constitution supersedes informal practices; conflicts resolve in favor of the stricter rule.
- **Amendments**: Updates require consensus from two maintainers plus the product owner, documented via PR referencing this file and linked evidence.
- **Versioning Policy**: MAJOR updates redefine or remove principles/governance, MINOR updates add principles/sections, PATCH updates clarify language without changing obligations.
- **Compliance Review**: Quarterly audits and every release retro confirm adherence; findings must be logged with remediation tasks before the next cycle.

**Version**: 1.1.0 | **Ratified**: 2025-11-29 | **Last Amended**: 2025-11-30
