# Data Model — Interview Insights Web App

## Entity: User
| Field | Type | Description | Validation / Notes |
|-------|------|-------------|--------------------|
| id | UUID | Primary key | Generated server-side |
| email | string | Login email (unique) | RFC5322 email validation, unique index |
| password_hash | string | Argon2id hash | Must meet password policy |
| display_name | string | User-facing name | 2-60 chars |
| default_language | enum(en, zh-CN) | Preferred UI + transcript locale | Defaults to `en` |
| retention_policy_days | int | Auto-delete retention window | 1-365, default 365 |
| created_at / updated_at | timestamptz | Audit fields | Immutable/auto-updated |

Relationships: User has many Interviews, Notes (through interviews), Auth sessions (not modeled here).

## Entity: Interview
| Field | Type | Description | Validation / Notes |
|-------|------|-------------|--------------------|
| id | UUID | Primary key |  |
| user_id | UUID (FK User) | Owner | Foreign key cascade delete |
| title | string | Interview title | 3-200 chars |
| role | string | Optional role/company label | Nullable |
| status | enum(pending, processing, ready, action_required, deleted) | Lifecycle state | Must align with worker events |
| uploaded_files | jsonb | Original file metadata array (name, size, checksum, order) | Enforces ≤3 items |
| duration_seconds | int | Total audio length | Derived post-processing |
| dominant_language | enum(en, zh-CN, mixed) | Detection result | Default `mixed` until set |
| metrics_snapshot_id | UUID (FK MetricSnapshot) | Latest analytics | Nullable until ready |
| created_at / updated_at | timestamptz | Audit fields |  |

Relationships: Interview has many AudioAssets, TranscriptSegments, QAPairs, Notes, MetricSnapshots (historical), deletion cascades to dependents.

## Entity: AudioAsset
| Field | Type | Description | Validation / Notes |
|-------|------|-------------|--------------------|
| id | UUID | Primary key |  |
| interview_id | UUID | FK to Interview | Cascade delete |
| storage_uri | string | S3 path | Must be encrypted at rest |
| format | enum(mp3, m4a, wav) | Original format | Derived from upload |
| length_seconds | int | Duration per file | 1-7200 |
| upload_order | int | Position for concatenation | >=0, unique per interview |
| status | enum(pending, uploaded, concatenated, deleted) | Asset state |  |
| checksum | string | SHA-256 for dedupe |  |
| created_at / updated_at | timestamptz | Audit fields |  |

## Entity: TranscriptSegment
| Field | Type | Description | Validation / Notes |
|-------|------|-------------|--------------------|
| id | UUID | Primary key |  |
| interview_id | UUID | FK Interview |  |
| speaker_label_id | UUID | FK SpeakerLabel |  |
| start_ms / end_ms | int | Millisecond offsets | Non-overlapping, start < end |
| text | text | Transcript content | Bilingual allowed, sanitized |
| detected_language | enum(en, zh-CN) | Language per segment | |
| is_question | bool | Derived classification | Mutually exclusive with `is_answer` |
| is_answer | bool |  |  |
| confidence | float | STT confidence 0-1 | |
| created_at | timestamptz |  |  |

## Entity: SpeakerLabel
| Field | Type | Description | Validation / Notes |
|-------|------|-------------|--------------------|
| id | UUID | Primary key |  |
| interview_id | UUID | FK Interview |  |
| system_label | string | Original label (Speaker A) | Immutable |
| user_label | string | Custom label (Interviewer 1) | Required once user edits |
| color | string | HEX for UI | Default palette |
| updated_at | timestamptz |  |  |

## Entity: QAPair
| Field | Type | Description | Validation / Notes |
|-------|------|-------------|--------------------|
| id | UUID | Primary key |  |
| interview_id | UUID | FK Interview |  |
| question_segment_ids | uuid[] | Ordered references | Must reference `is_question=true` segments |
| answer_segment_ids | uuid[] | Ordered refs | Must reference `is_answer=true` segments |
| tags | jsonb | {type: behavioral/technical,...} | Validated against enum |
| confidence | float | 0-1 |  |
| needs_review | bool | Flag for manual correction | Default false |
| created_at / updated_at | timestamptz |  |  |

## Entity: MetricSnapshot
| Field | Type | Description | Validation / Notes |
|-------|------|-------------|--------------------|
| id | UUID | Primary key |  |
| interview_id | UUID | FK Interview |  |
| total_questions | int | Derived count | >=0 |
| behavioral_questions | int | Derived count | >=0 |
| technical_questions | int | Derived count | >=0 |
| avg_answer_duration_seconds | float | Derived metric | |
| speaking_ratio_candidate | float | 0-1 ratio | Candidate share |
| speaking_ratio_interviewers | float | 0-1 ratio | Derive from candidate |
| processing_durations | jsonb | {upload_ms, transcribe_ms, qa_ms} | For perf dashboards |
| created_at | timestamptz |  |

## Entity: Note
| Field | Type | Description | Validation / Notes |
|-------|------|-------------|--------------------|
| id | UUID | Primary key |  |
| interview_id | UUID | FK Interview |  |
| author_id | UUID | FK User |  |
| target_type | enum(question, answer, time_range) | Where note attaches | |
| target_ref | UUID / jsonb | Reference ID(s) or {start_ms,end_ms} | Validated per target_type |
| body | text | Markdown/plain text | Limit 2k chars |
| tags | text[] | Optional | ≤5 tags |
| created_at / updated_at | timestamptz |  |

## Lifecycle / State Transitions
1. Interview status: `pending` (after metadata) → `processing` (upload complete, worker queued) → `ready` (transcription + analytics done) OR `action_required` (worker errors) → `deleted` (soft delete; background job purges data).
2. AudioAsset status follows upload (pending → uploaded) then concatenation job (concatenated) and deletion.
3. QAPair `needs_review` flips true when heuristics uncertain or user edits revert classification; analytics recompute after resolution.

## Identity & Uniqueness Rules
- User.email unique, case-insensitive.
- Interview titles scoped per user (duplicates allowed but not recommended).
- AudioAsset upload_order unique per interview.
- SpeakerLabel combination (interview_id + system_label) unique.
- Notes deduplicated by (interview_id, target_type, target_ref, created_at) only for auditing—no strict uniqueness enforced.

## Data Volume & Scale Considerations
- TranscriptSegment count up to ~20k per interview, ensure partitioning/indexing on (interview_id, start_ms).
- Notes expected ≤200 per interview; store in same Postgres table but index by interview_id for quick retrieval.
- MetricSnapshot keeps history for experiments; consider partition pruning by created_at if volume grows.
