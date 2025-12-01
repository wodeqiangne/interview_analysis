# Tasks: Interview Insights Web App

**Input**: Design documents from `/specs/001-interview-insights/`
**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/

**Tests**: Explicit test tasks are included where the specification calls for independent validation per story.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

**Constitution Alignment**: Every phase surfaces tasks proving Principle I (Protocol-Safe Code), Principle II (Deterministic Test-First Reliability),
Principle III (Consistent User & Operator Experience), Principle IV (Performance & Efficiency Guardrails), and Principle V (Zero-Trust Security & Privacy).

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and baseline tooling

- [ ] T001 Scaffold repo structure (`frontend/`, `backend/`, `workers/`, `contracts/`, `tests/`) per plan in repo root.
- [ ] T002 Initialize Go modules for backend (`backend/go.mod`) and workers (`workers/go.mod`) pinned to Go 1.22 with Hertz + common replace directives.
- [ ] T003 Initialize React/TypeScript SPA via Vite in `frontend/` with ESLint + Prettier configs checked in.
- [ ] T004 Configure formatting/lint tooling: gofmt/goimports + golangci-lint config in `backend/.golangci.yml`, ESLint/Prettier scripts in `frontend/package.json`, shared pre-commit hooks.
- [ ] T005 Define baseline CI workflow in `.github/workflows/ci.yaml` running lint, go test, frontend tests, and coverage enforcement for Principles I & II.
- [ ] T006 Author `Makefile` (or `justfile`) at repo root orchestrating build, test, docker-compose, and k6 perf smoke commands.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure required before implementing user stories

- [ ] T007 Provision local dev stack configs: `docker-compose.dev.yml` for Postgres, Redis, MinIO, transcription mock, and update `.env.example`.
- [ ] T008 Implement database migrations in `backend/migrations/` for User, Interview, AudioAsset, TranscriptSegment, SpeakerLabel, QAPair, MetricSnapshot, Note tables with indexes described in data-model.md.
- [ ] T009 [P] Build Hertz HTTP server entrypoint in `backend/cmd/api/main.go` with middleware (logging, request ID, panic recovery, CORS) and OpenAPI validation wiring.
- [ ] T010 Implement authentication module in `backend/internal/auth/` (password hashing via Argon2id, JWT issuance/refresh, middleware) plus compliance logging hooks.
- [ ] T011 Wire S3-compatible client + presigned URL helper in `backend/pkg/clients/storage/` honoring encryption + expiry constraints.
- [ ] T012 Configure Asynq + Redis connection management in `backend/internal/platform/queue/` and `workers/cmd/worker/main.go` with retry strategies + dead-letter handling.
- [ ] T013 Document UX reference pack (mockups, copy deck) under `design/interview-insights/` and link from plan/spec for Principle III evidence.
- [ ] T014 Establish observability scaffolding: OpenTelemetry exporter config, Prometheus metrics endpoints, and Loki logging in `backend/internal/platform/observability/`.
- [ ] T015 Seed `contracts/api.yaml` into backend code generation (oapi-codegen) with build script `backend/Makefile` target to prevent drift.

**Checkpoint**: Foundation ready; user story work can proceed in parallel.

---

## Phase 3: User Story 1 – Upload & Manage Interview (Priority: P1) 🎯 MVP

**Goal**: Allow a candidate to upload multi-file interviews, track processing status, and view interview list metadata.

**Independent Test**: Integration test uploads fixtures through API, polls status, and validates dashboard list shows correct metadata + status transitions.

### Tests (write first)
- [ ] T016 [P] [US1] Add contract tests for `POST /interviews` and `GET /interviews` in `tests/contract/interviews_upload_test.go` covering validation + status codes.
- [ ] T017 [P] [US1] Add Playwright flow in `frontend/tests/upload.spec.ts` verifying multi-file upload progress + dashboard visibility.

### Implementation
- [ ] T018 [P] [US1] Implement upload orchestration service in `backend/internal/uploads/service.go` handling interview creation, file metadata persistence, and concatenation job enqueue.
- [ ] T019 [US1] Build secure upload endpoints in `backend/internal/uploads/handlers.go` for init + completion callbacks using Hertz routing.
- [ ] T020 [US1] Implement interview list endpoint + repository in `backend/internal/interviews/` returning summaries with pagination/filtering per spec.
- [ ] T021 [US1] Build concatenation job in `workers/internal/jobs/upload_concat.go` invoking ffmpeg, writing merged asset, and updating status/timestamps.
- [ ] T022 [US1] Create upload wizard UI (`frontend/src/pages/UploadInterviewPage.tsx`) with drag/drop, file ordering, progress bars, and error handling.
- [ ] T023 [US1] Implement dashboard list + status chips in `frontend/src/pages/DashboardPage.tsx` pulling `/interviews` API and surfacing metadata.
- [ ] T024 [US1] Add state management (React Query) + WebSocket/polling client in `frontend/src/hooks/useInterviewStatus.ts` to surface processing updates.
- [ ] T025 [US1] Record audit logs for upload + status transitions in `backend/internal/auditing/upload_events.go` (Principle V evidence).

**Checkpoint**: Upload + dashboard flows fully functional and testable.

---

## Phase 4: User Story 2 – Transcript, Speaker Labeling & Q&A Extraction (Priority: P1)

**Goal**: Provide transcript view with diarized speakers, allow relabeling, and ensure Q&A detection/editing works.

**Independent Test**: Contract tests validate transcript retrieval + speaker patch endpoints; UI test confirms relabel persists and Q&A edits refresh analytics.

### Tests (write first)
- [ ] T026 [P] [US2] Add contract tests for `GET /interviews/{id}/transcript` and `PATCH /interviews/{id}/speaker-labels` in `tests/contract/transcript_test.go`.
- [ ] T027 [P] [US2] Add backend integration test in `backend/internal/qa/service_test.go` covering Q&A detection + relabel propagation.
- [ ] T028 [P] [US2] Extend Playwright test `frontend/tests/transcript.spec.ts` validating speaker relabel + Q&A edit flows.

### Implementation
- [ ] T029 [US2] Implement transcription webhook handler + diarization ingestion in `backend/internal/transcripts/webhook_handler.go` persisting segments per data model.
- [ ] T030 [US2] Build LLM Q&A extraction job in `workers/internal/jobs/qa_extract.go` calling analysis service, storing QAPairs, flagging low-confidence entries.
- [ ] T031 [P] [US2] Implement transcript query + pagination service in `backend/internal/transcripts/service.go` returning segments + speaker labels.
- [ ] T032 [US2] Implement speaker label update handler + repository updates in `backend/internal/transcripts/labels.go` ensuring analytics refresh on change.
- [ ] T033 [US2] Create transcript + speaker management UI (`frontend/src/pages/TranscriptTab.tsx`) with bilingual display, label editing, Q&A link editing UI.
- [ ] T034 [US2] Add Q&A editing state + autosave logic in `frontend/src/hooks/useQAPairs.ts`.
- [ ] T035 [US2] Update analytics recompute trigger in `backend/internal/analytics/recompute.go` when Q&A adjustments occur.
- [ ] T036 [US2] Enhance audit + monitoring to capture transcription failures and diarization confidence metrics in `backend/internal/auditing/transcription_events.go`.

**Checkpoint**: Transcript review, relabeling, and Q&A editing work end-to-end.

---

## Phase 5: User Story 3 – Analysis, Notes & Playback (Priority: P2)

**Goal**: Deliver analysis dashboards (metrics, timeline, speaking ratios), audio playback jumps, and note-taking per question/answer/time segment.

**Independent Test**: UI automation opens analysis tab, verifies metrics values, adds notes, and plays audio from timestamps at varied speeds.

### Tests (write first)
- [ ] T037 [P] [US3] Add k6 scenario `tests/performance/analysis_load.js` to verify metrics endpoint latency under load (Principle IV).
- [ ] T038 [US3] Extend Playwright test `frontend/tests/analysis.spec.ts` covering timeline render, note creation, and playback controls.

### Implementation
- [ ] T039 [US3] Implement analytics aggregation job in `workers/internal/jobs/analytics_compute.go` computing question counts, ratios, and durations.
- [ ] T040 [US3] Expose `GET /interviews/{id}/metrics` handler in `backend/internal/analytics/handlers.go` returning MetricSnapshot.
- [ ] T041 [US3] Implement notes CRUD service + endpoints in `backend/internal/notes/` (list/create/update/delete) tied to interview ownership.
- [ ] T042 [US3] Build timeline + metrics UI (`frontend/src/pages/AnalysisTab.tsx`) using Chart.js to show speaking ratios and heuristics.
- [ ] T043 [US3] Implement audio playback controller component in `frontend/src/components/AudioPlaybackControls.tsx` supporting 1x/1.5x/2x speeds and timestamp jumps.
- [ ] T044 [US3] Create notes drawer UI in `frontend/src/components/NotesDrawer.tsx` linking notes to questions/answers/timestamps, with filtering + tags.
- [ ] T045 [US3] Ensure backend streaming endpoint `GET /audio/{interviewId}` in `backend/internal/uploads/audio_stream.go` serves concatenated audio with range requests.
- [ ] T046 [US3] Add monitoring alerts for analytics job latency + playback errors via Prometheus rules (`infra/monitoring/alerts.yaml`).

**Checkpoint**: Analysis dashboards, notes, and playback experiences validated.

---

## Phase 6: User Story 4 – Privacy & Data Control (Priority: P3)

**Goal**: Guarantee interviews remain private, allow data deletion, and expose retention controls.

**Independent Test**: Backend test deletes interview and asserts cascading removal; UI test confirms deletion confirmation + status update.

### Tests (write first)
- [ ] T047 [P] [US4] Add integration test `backend/internal/interviews/delete_flow_test.go` verifying cascade delete + MinIO purge.
- [ ] T048 [US4] Add Playwright test `frontend/tests/privacy.spec.ts` covering retention setting update and delete confirmation flow.

### Implementation
- [ ] T049 [US4] Implement interview delete handler + background cleanup job `workers/internal/jobs/delete_interview.go` removing audio, transcripts, notes, analytics, and audit logging completion.
- [ ] T050 [US4] Add retention settings endpoints in `backend/internal/users/settings.go` to store retention_policy_days and schedule auto-delete cron.
- [ ] T051 [US4] Build settings UI (`frontend/src/pages/SettingsPage.tsx`) exposing retention toggle, default language, and delete action with warnings.
- [ ] T052 [US4] Implement privacy notice + download link generator in `frontend/src/components/PrivacyPanel.tsx` tied to backend export endpoint (if needed).
- [ ] T053 [US4] Configure compliance logs + alerts for delete/export events in `backend/internal/auditing/privacy_events.go`.

**Checkpoint**: Privacy + data control commitments satisfied.

---

## Phase N: Polish & Cross-Cutting Concerns

- [ ] T054 [P] Harden security: run full Trivy/CVE scans and patch findings documented in `SECURITY.md`.
- [ ] T055 Refine accessibility (ARIA labels, keyboard shortcuts) across `frontend/src/pages/TranscriptTab.tsx` and `frontend/src/pages/AnalysisTab.tsx` per Principle III.
- [ ] T056 Optimize performance hotspots by profiling worker jobs with pprof and updating docs in `docs/performance.md`.
- [ ] T057 [P] Update documentation (`docs/architecture.md`, `quickstart.md`) with new endpoints, diagrams, and operational runbooks.
- [ ] T058 Run `quickstart.md` validation to ensure onboarding steps succeed end-to-end with fresh environment.
- [ ] T059 Finalize release checklist in `docs/release-checklist.md`: collect lint/type-check/test/perf evidence, UX walkthrough recording, and audit-log excerpts.

---

## Dependencies & Execution Order

### Phase Dependencies
- Setup (Phase 1) → Foundational (Phase 2) → User Stories (Phases 3-6) → Polish (Phase N)

### User Story Order
1. **US1 (P1)** unlocks uploads + interview listing and is the MVP slice.
2. **US2 (P1)** depends on uploaded interviews existing but can develop parallel once storage + queue foundation ready.
3. **US3 (P2)** depends on transcript/Q&A data for analytics but can start UI scaffolding in parallel after US2 services stubbed.
4. **US4 (P3)** depends on interview lifecycle being wired; mostly independent once delete/export APIs available.

### Parallel Opportunities
- After foundational work, US1 backend and frontend pieces (T018–T024) can proceed in parallel with coordination on contracts.
- Q&A extraction job (T030) and transcript UI (T033) can run concurrently with clear API mocks.
- Analytics job (T039) and notes CRUD (T041) can be built in parallel; UI tasks T042–T044 can run once APIs stubbed.
- Privacy worker (T049) and settings UI (T051) can progress concurrently with shared contract alignment.

### Implementation Strategy
1. Deliver MVP with US1 (upload + dashboard) as soon as foundational tasks finish.
2. Layer in US2 to unlock transcript review/editing, enabling richer value.
3. Ship US3 analytics + notes as the next increment.
4. Finish with US4 privacy controls plus polish/QA phase before release.
