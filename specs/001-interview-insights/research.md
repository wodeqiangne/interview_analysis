# Research Log — Interview Insights Web App

## Decision: Backend stack = Go 1.22 + Hertz
- **Rationale**: Meets new requirement for Golang backend, Hertz provides high-performance HTTP server, middleware, and routing with good async support, integrates nicely with OpenTelemetry and provides easy TLS handling.
- **Alternatives considered**: net/http (lacks batteries for large project), Gin (popular but Hertz offers better perf and native HTTP/2), gRPC-only API (would complicate browser integration).

## Decision: Job orchestration via Asynq (Redis-backed)
- **Rationale**: Provides reliable delayed/retryable jobs in Go, simple concurrency controls, integrates with Redis already required for caching, supports typed payloads for concatenation, transcription, diarization, and analytics jobs.
- **Alternatives considered**: Kafka/NSQ (overkill + more ops), Cloud-native queues (ties to specific vendor), Cron-only (insufficient for retries/ordering).

## Decision: Speech-to-text & diarization via managed service (e.g., AssemblyAI/Whisper API)
- **Rationale**: Need bilingual (English/Chinese), timestamps, and diarization; managed APIs provide high accuracy + streaming callbacks; using hosted API avoids building ML infra while aligning with zero-trust by isolating credentials per tenant.
- **Alternatives considered**: Self-hosted Whisper (GPU cost, ops), AWS Transcribe (less accurate on Mandarin tonal features), Google Speech (higher latency + cost at our projected scale).

## Decision: Q&A extraction + heuristics via LLM service (GPT-4o mini) with deterministic prompt scaffolding
- **Rationale**: Need to map transcript segments into question/answer pairs + behavioral vs technical heuristic quickly; GPT-4o mini (or similar) handles bilingual context, can be run asynchronously, and we can log prompt/test data for audits.
- **Alternatives considered**: Rule-based NLP (high maintenance, less accurate), local LLM (complex infra), manual tagging (no automation).

## Decision: Storage topology = PostgreSQL + S3-compatible object store + Redis
- **Rationale**: PostgreSQL handles relational data (users/interviews/notes/segments), S3 stores audio/transcript exports cost-effectively with lifecycle policies, Redis already in use for Asynq and caching; meets retention + encryption requirements.
- **Alternatives considered**: MongoDB (less relational integrity), filesystem storage (hard to scale/replicate), DynamoDB (less flexible for relational queries).

## Decision: Observability stack = OpenTelemetry + Prometheus/Grafana + Loki
- **Rationale**: Need upload latency, worker queue metrics, timeline render durations, plus audit logs; OTEL instrumentation in Go + React easy, Prometheus + Grafana standard, Loki centralizes structured logs and supports retention policy.
- **Alternatives considered**: Cloudwatch (vendor lock-in), Jaeger-only (tracing but no metrics), custom logging (not compliant with Principle IV/V evidence).
