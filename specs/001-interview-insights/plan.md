# Implementation Plan: Interview Insights Web App

**Branch**: `001-interview-insights` | **Date**: 2025-11-30 | **Spec**: `specs/001-interview-insights/spec.md`
**Input**: Feature specification from `/specs/001-interview-insights/spec.md`

## Summary

Deliver a responsive web application that lets candidates upload multi-file interview recordings, transcribe them (English + Chinese), run speaker diarization, extract Q&A pairs, surface analytics (timeline, speaking ratios, heuristics), annotate notes, and play back audio. Architecture spans:
- React/TypeScript SPA for UX (upload, review, analytics, notes, playback)
- Go 1.22 backend API built on Hertz for auth, interview orchestration, metadata, secure upload URLs, and serving analytics
- Go background workers handling audio concatenation, transcription/deep integrations, diarization, LLM Q&A extraction, and metric computation
- PostgreSQL for relational metadata + Redis for jobs/session cache + S3-compatible object storage for audio/transcripts
All flows meet constitutional expectations via strict linting, test-first requirements, UX validation packs, performance budgets, and zero-trust security controls.

## Technical Context

<!--
  ACTION REQUIRED: Replace the content in this section with the technical details
  for the project. The structure here is presented in advisory capacity to guide
  the iteration process.
-->

**Language/Version**: Go 1.22 (backend + workers), TypeScript 5.x (React SPA), SQL (PostgreSQL 15)  
**Primary Dependencies**: Hertz (cloudwego/hertz) for HTTP server, GORM for ORM, Asynq (Redis-based) for job queue, AWS SDK/S3-compatible storage client, ffmpeg bindings for audio concatenation, AuthN via JSON Web Tokens, React Query + Chart.js on frontend  
**Storage**: PostgreSQL for metadata (users/interviews/notes/etc.), Redis for session cache + job queue backend, S3-compatible object storage for audio + transcript exports, Log store (OpenTelemetry + Loki)  
**Testing**: Go test + Testify for unit/integration, httpexpect for API contracts, go-acc for coverage, Playwright for SPA e2e, k6 for performance smoke, mock S3/Redis for CI  
**Target Platform**: Responsive web SPA (desktop/mobile browsers) + containerized Go services running on Linux (Kubernetes/Docker)  
**Project Type**: Web application (frontend + backend API + background worker)  
**Performance Goals**: Upload API chunk-initiation <2s, transcription kickoff <2m after upload, transcript render <3s for 2h audio, nightly load handles 200 concurrent users each with 2 uploads, worker throughput ≥4 concurrent transcription pipelines, analytics recompute <30s  
**Constraints**: <500MB per interview upload, data retention defaults 365 days (configurable), >90% speaker label accuracy, ≤5% performance regression tolerance, AES-256 at rest, TLS 1.3 in transit, zero sharing of interviews  
**Scale/Scope**: Anticipated 5k monthly active users, up to 10k interviews/month, average 1.5 files/interview, ~15k transcript segments/interview, bilingual transcripts (English/Chinese) with manual overrides

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

- **Protocol-Safe Code & Maintainable Design**: Enforce gofmt/goimports, golangci-lint (vet, staticcheck, revive), TypeScript ESLint/Prettier, Swagger contract linting, ADRs for API/worker interactions, module owner reviews for API schemas + storage migrations.
- **Deterministic Test-First Reliability**: Require tests before feature code (Go subtests + Playwright specs), CI gates on go test ./... with ≥90% coverage for interview, upload, transcription pipelines; contract tests hitting Hertz handlers + mock transcription service; nightly regression run.
- **Consistent User & Operator Experience**: Maintain Figma UX pack (dashboard, transcript, analysis, notes, deletion), CLI/API transcript examples, localized copy deck (EN/zh-CN), acceptance walkthrough script recorded each release; spec references to ensure Q&A editing + playback parity across tabs.
- **Performance & Efficiency Guardrails**: Bench upload throughput via k6, measure worker queue latency metrics (Redis), instrument Hertz with OpenTelemetry tracing + Prometheus metrics (upload latency, transcription start lag, render durations), set alerts when >5% deviation.
- **Zero-Trust Security & Privacy**: Threat model covers upload endpoints, signed URL misuse, transcription service callbacks; secrets stored in Vault/KMS, short-lived pre-signed URLs, envelope encryption for S3, Redis AUTH/TLS; nightly dependency scanning (Trivy), audit logging for upload/delete/note events retained 180 days, manual security reviewer sign-off.

## Project Structure

### Documentation (this feature)

```text
specs/[###-feature]/
├── plan.md              # This file (/speckit.plan command output)
├── research.md          # Phase 0 output (/speckit.plan command)
├── data-model.md        # Phase 1 output (/speckit.plan command)
├── quickstart.md        # Phase 1 output (/speckit.plan command)
├── contracts/           # Phase 1 output (/speckit.plan command)
└── tasks.md             # Phase 2 output (/speckit.tasks command - NOT created by /speckit.plan)
```

### Source Code (repository root)
<!--
  ACTION REQUIRED: Replace the placeholder tree below with the concrete layout
  for this feature. Delete unused options and expand the chosen structure with
  real paths (e.g., apps/admin, packages/something). The delivered plan must
  not include Option labels.
-->

```text
frontend/
├── src/
│   ├── components/
│   ├── pages/
│   ├── hooks/
│   └── assets/
└── tests/ (Playwright + unit)

backend/
├── cmd/
│   └── api/            # Hertz HTTP server entrypoint
├── internal/
│   ├── auth/
│   ├── interviews/
│   ├── uploads/
│   ├── transcripts/
│   ├── analytics/
│   ├── notes/
│   └── platform/       # config, logging, instrumentation
└── pkg/
    └── clients/        # transcription + LLM adapters

workers/
├── cmd/worker/         # background job runner
└── internal/jobs/      # concatenation, transcription, diarization, QA extraction

contracts/
└── api.yaml            # OpenAPI source of truth

tests/
├── contract/           # httpexpect suites
├── integration/        # Go integration + dockerized dependencies
└── performance/        # k6 scenarios
```

**Structure Decision**: Split frontend (React SPA), backend (Hertz API), and workers (Asynq consumers) to isolate responsibilities, aligning with spec’s SPA + API + background pipeline requirements while keeping OpenAPI + tests centralized.

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| _None_ | — | — |

## Phase 0 – Research & Unknown Resolution
1. **Hertz + Asynq best practices**: Document middleware, context propagation, graceful shutdowns, retry policies.
2. **Transcription/diarization provider**: Validate AssemblyAI/Whisper API accuracy for EN/zh-CN, diarization confidence data models, cost envelopes.
3. **LLM Q&A prompt design**: Prototype deterministic prompt with bilingual guardrails, evaluate hallucination risk, log redaction strategy.
4. **Audio concatenation pipeline**: Spike ffmpeg invocation (memory use, streaming) to meet <2m job target, confirm timestamp continuity for playback.
5. **Security posture**: Threat model uploads + presigned URLs + webhook callbacks; define Vault/KMS usage and IAM scoping.

Deliverable: `research.md` capturing each decision, rationale, alternatives (complete — see linked doc). Gate → Constitution check satisfied post-research.

## Phase 1 – Design, Contracts, and Developer Experience
1. **Data modeling**: Translate entities (User, Interview, AudioAsset, TranscriptSegment, SpeakerLabel, QAPair, MetricSnapshot, Note) plus lifecycle rules into ERD + Postgres schema (complete in `data-model.md`).
2. **OpenAPI contracts**: Define CRUD endpoints for auth, interviews, uploads, transcript, Q&A, notes, metrics with security schemes + request validation (see `contracts/api.yaml`).
3. **Quickstart & Dev workflow**: Author runnable quickstart for Go + React + Docker stack, instrumentation hooks, lint/test commands (`quickstart.md`).
4. **Instrumentation plan**: Document OTEL spans (upload_init, worker_transcription, qa_extraction) and Prometheus metrics (upload_latency_ms, transcription_start_delay_ms, worker_queue_depth).
5. **Agent context update**: Run `.specify/scripts/bash/update-agent-context.sh codex` to reflect Go/Hertz stack (completed).

Re-run Constitution Check: Research + design outputs confirm all principles covered (lint/test plans, UX assets, perf metrics, security dossier) — ready to proceed to Phase 2 implementation planning/tasks.

## Phase 2 – Implementation Strategy (preview for `/speckit.tasks`)
1. **Backend API**
   - Hertz server modules (auth, interviews, uploads, transcripts, analytics, notes)
   - Presigned upload orchestration + concatenation job scheduling
   - REST endpoints wired to Postgres via GORM + caching via Redis
2. **Workers**
   - Asynq queues for `upload.concat`, `transcribe.start`, `transcribe.poll`, `qa.extract`, `analytics.compute`, `cleanup.delete`
   - Integrations with transcription + LLM services, error handling, retries
3. **Frontend SPA**
   - React pages for dashboard, transcript/Q&A, analysis, notes, settings
   - Upload wizard with chunked uploads + status updates (WebSocket/poll)
   - Audio playback hooking to concatenated asset with variable speeds
4. **Quality Gates**
   - Expand Go test coverage (mocks for external services)
   - Playwright flows covering upload → review → delete
   - k6 scripts for upload/perf budgets, instrumentation dashboards
5. **Operational readiness**
   - Terraform/K8s manifests for API + worker + cron cleanup
   - Alerts for queue depth, transcription delay, audit-log ingestion failures

Outputs from `/speckit.tasks` will decompose these strategies into executable tasks keyed to user stories/principles.
