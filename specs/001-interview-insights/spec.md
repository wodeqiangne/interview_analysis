# Feature Specification: Interview Insights Web App

**Feature Branch**: `feature/interview-review-app`  
**Created**: 2025-11-30  
**Status**: Draft  
**Input**: User description: "Web app for uploading interview recordings, transcribing them, extracting Q&A, and reviewing insights."

## 1. Overview

Interview Insights is a responsive web application that helps job candidates upload audio recordings of interviews (.mp3, .m4a, .wav), receive high-quality bilingual (English and Chinese) transcripts with speaker attribution, and review the conversation as structured Q&A plus analytics. The system combines a frontend SPA, backend API, and asynchronous worker pipeline to orchestrate uploads, transcription, diarization, LLM-based Q&A extraction, note-taking, and playback controls while enforcing Protocol-Safe Code (Principle I) and deterministic, secure processing across all stages.

## Clarifications

### Session 2025-11-30
- Q: How should multiple audio files for a single interview be processed—concatenate into one stream or keep separate? → A: Concatenate files by upload order into a single stream.

## 2. Goals and Non-goals

### Goals
- Provide a frictionless way to upload, process, and manage multiple interview recordings per user.
- Deliver accurate transcripts with speaker separation, editable Q&A pairings, and bilingual handling (English + Chinese) out of the box.
- Offer analysis dashboards (timeline, speaking ratios, behavioral vs technical tag heuristics, answer length) plus linked audio playback.
- Allow users to annotate questions, answers, or arbitrary time ranges with personal notes and recall them later.
- Ensure privacy by scoping all interviews to the owning user, offering deletion/retention controls, and encrypting assets in storage.

### Non-goals (v1)
- Real-time or live transcription/recording.
- Multi-user collaboration, sharing, or interviewer-side accounts.
- ATS integrations, calendar syncing, or recruiter portals.
- Custom ML model training or user-facing tuning controls (use managed transcription/LLM services).
- Native mobile apps; responsive web only.

## 3. Primary Users and Key Use Cases

- **Interview Candidates (primary)**: upload recordings post-interview, check how they responded, tag improvement areas, and monitor progress.
- **Career Coaches (secondary, acting via candidate accounts)**: optionally guide candidates by reviewing transcripts on shared screens; no multi-user login.

Key use cases:
1. Upload a recent interview, verify processing status, and review structured Q&A.
2. Relabel speakers (Interviewer 1/2, Candidate) for clarity before analysis.
3. Inspect analytics (speaking time split, question types, answer length) to gauge performance.
4. Add notes on specific questions or time ranges for future rehearsal.
5. Delete an interview including audio/transcripts when no longer needed.

## Technical & Design Constraints
- Backend API and background workers MUST be implemented in Go 1.22 using the open-source Hertz framework, satisfying the new architectural directive.
- Frontend remains a responsive web SPA (React/TypeScript) consuming the Hertz REST API; no native mobile clients in v1.
- Background processing relies on asynchronous job queues (Redis-backed) rather than long-lived HTTP requests to meet large-audio SLAs.

## 4. User Stories & Testing *(Principle II & III compliant)*

### User Story 1 - Upload & Manage Interview (Priority: P1)

**Narrative**: As a candidate, I upload one or more audio files for an interview, track processing status, and see the interview listed with metadata.

**Why this priority**: Without successful uploads and lifecycle management, downstream transcription and analysis cannot occur.

**Independent Test**: Automated integration test creates a mock interview via API, uploads multi-part audio, verifies storage references, and asserts UI shows status transitions (pending → processing → complete).

**Acceptance Scenarios**:
1. **Given** I am logged in, **When** I drop a valid .mp3 and provide a title, **Then** the file uploads with progress feedback and the interview status becomes "Processing".
2. **Given** processing finished, **When** I open the dashboard, **Then** the interview card lists title, date, duration, language, and completion badge.

### User Story 2 - Transcript, Speaker Labeling & Q&A Extraction (Priority: P1)

**Narrative**: As a candidate, I review the auto-generated transcript with speaker separation, relabel speakers, and ensure Q&A detection is accurate.

**Why this priority**: Proper transcripts and diarization power all downstream experiences and must support bilingual content.

**Independent Test**: Contract test feeds bilingual audio snippets through the transcription pipeline, validates diarization segments include timestamps, and ensures editing speaker labels persists.

**Acceptance Scenarios**:
1. **Given** my interview completed, **When** I open it, **Then** I see transcript segments grouped by Speaker A/B with timestamps and language tags.
2. **Given** I relabel Speaker A to "Interviewer 1", **When** I refresh, **Then** the new label persists and is used in Q&A view.
3. **Given** a mis-detected question, **When** I edit the Q&A pair, **Then** the link updates and analytics refresh accordingly.

### User Story 3 - Analysis, Notes & Playback (Priority: P2)

**Narrative**: As a candidate, I inspect Q&A list, timeline, speaking ratios, basic metrics, add notes per question/answer, and playback audio segments at variable speeds.

**Why this priority**: Insights and annotations provide the core value beyond transcription, enabling self-review and improvement.

**Independent Test**: UI automation verifies metrics panel calculates totals from stored event data, notes persist per entity, and clicking a question plays audio from its timestamp with 1x/1.5x/2x controls.

**Acceptance Scenarios**:
1. **Given** transcript segments exist, **When** I open the Analysis tab, **Then** I see question count, behavioral vs technical heuristics, and average answer length.
2. **Given** I click a Q&A row, **When** I press play, **Then** audio starts at the linked timestamp and respects the selected playback speed.
3. **Given** I add a note on an answer, **When** I revisit later, **Then** the note appears with author/time metadata.

### User Story 4 - Privacy & Data Control (Priority: P3)

**Narrative**: As a candidate, I ensure my interviews remain private, can download my data, or delete an interview and its derived assets.

**Why this priority**: Aligns with Principle V and user trust; deletion must cascade to storage, transcripts, QA links, and notes.

**Independent Test**: Backend test issues delete request and asserts audio blobs, transcripts, QA pairs, notes, and analytics entries are purged; UI test confirms deletion warning banner.

**Acceptance Scenarios**:
1. **Given** I am viewing interview settings, **When** I choose "Delete interview", **Then** I must confirm and receive notice that all associated data will be removed.
2. **Given** I deleted an interview, **When** I refresh the dashboard, **Then** it no longer appears and storage usage updates.

### Edge Cases
- Upload aborted mid-transfer resumes without duplicating records.
- Audio longer than 2 hours surfaces a warning and queues extended-processing SLA.
- Mixed-language interviews default to detected dominant language but allow manual override.
- Diarization fails to separate speakers → system tags as "Speaker X" and prompts user to split segments manually.
- Noisy audio with low confidence triggers a banner encouraging re-upload or manual editing.
- Background worker timeout retries once; on repeated failure, user receives actionable error state.

## 5. Experience Consistency Standards *(Principle III)*
- Provide localized UI copy (English default, Chinese alternative) for onboarding, statuses, controls, and errors.
- Transcript view uses consistent typography (monospaced timestamps, readable body text) with light/dark theme parity.
- Audio playback controls share identical iconography and keyboard shortcuts across transcript, Q&A, and analysis tabs.
- Validation evidence: usability test script covering upload, relabel, playback, annotation, and deletion flows recorded per release.

## 6. Main Flows

### 6.1 Upload and Process an Interview
1. User logs in → Dashboard “Upload interview” CTA.  
2. User provides title, optional role/company, default language preference.  
3. Browser uploads audio via chunked API → backend persists metadata, orders files as selected, concatenates them into one stream → worker enqueues transcription job.  
4. User sees progress bar + status events; upon completion, toast notifies and deep-link to detail page.

### 6.2 Review Q&A and Analysis
1. User opens processed interview detail.  
2. Transcript tab shows diarization segments with inline editing for speaker labels.  
3. Q&A tab lists detected questions + answers with timestamps, heuristics tags, edit controls, and jump-to-audio buttons.  
4. Analysis tab summarizes metrics, timeline graph (speaking ratio), and highlights key insights.

### 6.3 Add Notes and Revisit
1. User clicks “Add note” on a question, answer, or custom time span in waveform/timeline.  
2. Note modal collects text (rich text optional) and optional tags (“Follow-up”, “Improve”).  
3. Notes surface inline plus aggregated list with filters.  
4. Returning later, user filters notes, replays associated audio, and updates statuses (e.g., “resolved”).

## 7. Screens / Pages

- **Dashboard / Interview List**: Cards showing title, role/company, upload date, duration, processing status, default language, delete action. Includes global upload CTA and filters (status, date range).
- **Interview Detail Shell**: Tabs for “Transcript”, “Q&A”, “Analysis”, “Notes”, “Settings”. Header shows summary metadata and quick actions (download transcript, relabel speakers, delete).
- **Transcript & Q&A View**: Scrollable list of segments with speaker chips, timestamps, editing controls, inline audio waveform, linking UI for Q→A segments.
- **Analysis View**: Timeline visualization, speaking ratio donut, key metrics panel, heuristics for behavioral vs technical questions, note highlights.
- **Settings / Profile**: Manage display name, default language, email/password reset, data retention preference (e.g., auto-delete after N days), and privacy statement.

## 8. Requirements

### Functional Requirements
- **FR-001**: System MUST authenticate users with email/password, enforce password policy, and maintain sessions with refresh tokens.
- **FR-002**: UI MUST support uploading at least 3 audio files per interview up to 500 MB total with resumable uploads and progress indicators, automatically ordering files based on user selection.
- **FR-011**: Backend MUST concatenate uploaded files in the order supplied into one continuous audio stream before handing it to transcription and diarization services, preserving timestamp offsets for playback and analytics.
- **FR-003**: Backend MUST initiate transcription + diarization jobs within 2 minutes of upload completion and store per-utterance timestamps and speaker IDs.
- **FR-004**: Service MUST detect interviewer questions vs candidate answers using NLP heuristics/LLM prompts, allowing manual overrides.
- **FR-005**: Interface MUST link audio playback controls to transcript/Q&A entries, supporting 1x/1.5x/2x speeds and jump-to-timestamp actions.
- **FR-006**: Users MUST be able to relabel speakers (e.g., “Interviewer 1”) with persistence affecting transcripts, Q&A view, analytics, and exports.
- **FR-007**: System MUST compute and display metrics (total questions, behavioral vs technical counts, average answer length, speaking ratio) and refresh after edits.
- **FR-008**: Users MUST add, edit, and delete notes tied to questions, answers, or explicit time ranges; notes store timestamps and tags.
- **FR-009**: Users MUST delete an interview, triggering cascade deletion of audio, transcripts, Q&A, notes, and analytics data within 15 minutes.
- **FR-010**: System MUST support bilingual transcription (English + Chinese) with detection for each segment and allow manual corrections.

### Key Entities
- **User**: id, email, password hash, display name, default language, retention preference.  
- **Interview**: id, user_id, title, role/company, created_at, duration, status, dominant_language, metrics snapshot references.  
- **AudioAsset**: id, interview_id, storage_uri, format, length, upload_progress, checksum.  
- **TranscriptSegment**: id, interview_id, speaker_id, start/end timestamp, text, detected language, confidence, question/answer tags.  
- **SpeakerLabel**: id, interview_id, system_label, user_label, color.  
- **QAPair**: id, interview_id, question_segment_ids[], answer_segment_ids[], tags (behavioral/technical), confidence.  
- **MetricSnapshot**: id, interview_id, total_questions, avg_answer_duration, speaking_ratio, processing_times.  
- **Note**: id, interview_id, author_id, target_type (question/answer/time), target_ref, text, tags, created_at, updated_at.

## 9. Performance Requirements *(Principle IV)*
- **Budget P1**: Upload API responds within 2 seconds for chunk initiation; S3-equivalent throughput handles ≥20 MB/min per user.  
- **Budget P2**: Interview detail page renders transcript summary within 3 seconds for 2-hour audio (~15k words).  
- **Load Target**: Support 200 concurrent users, each with two in-flight uploads or analysis sessions, without degraded timelines.  
- **Measurement Plan**: Collect server metrics for upload latency, transcribe queue wait, worker runtime; run nightly load tests with synthetic audio.  
- **Regression Policy**: Roll back deployments causing >5% increase in median transcription start time or >10% slowdown in transcript rendering; flagged via CI performance suite.

## 10. Security & Privacy Requirements *(Principle V)*
- **Threat Model Updates**: Document attack surfaces (file upload, transcription callbacks, notes API), validate authentication, rate-limit uploads, and ensure signed URLs expire quickly.
- **Secrets & Encryption**: Store credentials and service tokens in secrets manager; encrypt audio + transcripts at rest (AES-256) and enforce TLS 1.3 in transit; rotate API keys quarterly.
- **Audit & Compliance Evidence**: Log upload, download, processing, deletion, and note events with user/time; retain logs 180 days; provide export for user data requests.
- **Hardening Tasks**: Run dependency/CVE scans weekly, virus-scan audio on upload, restrict background workers to VPC subnets without public ingress.

## 11. Integrations / External Services
- **Transcription Service**: Managed speech-to-text API supporting English/Chinese, diarization, timestamps, async callbacks.
- **LLM-based Analysis Service**: Generates Q&A detection, question classification (behavioral/technical), summarizations; invoked via background worker with retry/backoff.
- **Storage Service**: Object storage (e.g., S3-compatible) for audio + transcript exports with lifecycle policies aligned to retention settings.
- **Notification Service**: Email or in-app notifications for processing completion/failures; optional WebSocket for real-time status updates.

## 12. Main Error States & Edge Cases
- Upload fails due to format/size → show actionable error and allow retry.  
- Transcription API error → mark interview as “Action Required”, surface error log, allow re-submit.  
- Speaker diarization low confidence → highlight affected segments, prompt manual label splits.  
- Q&A extraction ambiguous → display “Needs review” badge and filter to unresolved entries.  
- Playback unavailable (asset missing) → degrade gracefully with transcript-only warning.  
- Background worker timeout → auto-retry once, escalate to support if repeated.  
- Localization mismatch → fallback to English copy while flagging analytics event.

## 13. Analytics / Telemetry
- Track upload start/completion events (`upload_started`, `upload_completed`) with duration and file size metadata.
- Instrument transcription lifecycle (`transcription_started`, `transcription_completed`, `transcription_failed`) capturing queue wait + runtime.
- Capture Q&A corrections (`qa_reviewed`, `qa_corrected`), note lifecycle events, playback interactions (speed changes, jumps), and time spent per tab.
- Log deletion, retention changes, and privacy actions for compliance reporting without storing transcript text inside analytics streams.
- Aggregate anonymized metrics (e.g., average speaking ratio distributions) to guide product improvements while staying tenant-isolated.
- Dashboards surface adherence to Principles II–V by correlating coverage evidence, UX validation logs, performance metrics, and security log completeness.

## 14. Screens / UX Validation Assets
- **Dashboard** wireframes showing cards, filters, and progress bars.
- **Interview Detail** mockups illustrating tabbed layout and bilingual transcript display.
- **Timeline Visualization** referencing stacked bars per speaker and color-coded notes.
- **Notes Drawer** design for inline annotations plus list view with filters (tag, question type).
- Validation artifacts stored in `/design/interview-insights/` and referenced in review checklist.

## 15. Success Criteria *(Measurable Outcomes)*
- **SC-001**: 95% of uploads under 500 MB complete (upload + transcription) in <45 minutes end-to-end.  
- **SC-002**: ≥90% of transcript segments correctly labeled by speaker before manual edits (verified via QA sampling).  
- **SC-003**: ≥80% of active users add at least one note per interview within a week of processing.  
- **SC-004**: User satisfaction rating ≥4/5 in post-review survey; support tickets for transcription errors <5% of processed interviews.

## 16. Security & Privacy Considerations
- Interviews are private per user; no cross-account sharing, no internal staff access without break-glass procedures.
- Provide user-facing privacy policy describing storage duration, encryption, and rights to delete/download.
- Data retention defaults to 365 days, configurable down to immediate deletion post-processing.
- Deletion operations propagate to storage, database rows, cache, and analytics artifacts; background job confirms completion and notifies user.

## 17. Open Questions & Future Extensions
- Should we support multi-channel audio to improve diarization accuracy in later versions?
- Will future releases introduce sharing/collaboration or coach accounts with controlled access?
- Do we need export formats beyond PDF/JSON (e.g., ATS-specific templates)?
- When should we add native mobile wrappers or offline note-taking?
- Explore auto-recommendations (LLM suggestions for improving answers) post-MVP.
