# Quickstart — Interview Insights Web App

## Prerequisites
- Go 1.22+
- Node.js 20 + pnpm
- Docker (for Postgres, Redis, MinIO, transcription mock)
- ffmpeg installed locally (audio concatenation)
- Makefile or task runner installed (`just` optional)

## 1. Bootstrap infrastructure
```bash
cp .env.example .env
make dev-up   # spins up postgres, redis, minio, mailhog
```

Services exposed:
- Postgres: `localhost:5432` (user/pass from `.env`)
- Redis: `localhost:6379`
- MinIO: `localhost:9000` (S3-compatible for audio)
- Transcription mock service: `localhost:7070`

## 2. Backend API (Hertz)
```bash
cd backend
go mod tidy
go run ./cmd/api \
  --config ../configs/dev.yaml
```
Features:
- Serves REST API on `http://localhost:8080`
- Generates OpenAPI from `contracts/api.yaml` via `oapi-codegen`
- Provides presigned URLs for uploads backed by MinIO

## 3. Workers (Asynq)
```bash
cd workers
go run ./cmd/worker \
  --config ../configs/dev.yaml
```
Responsibilities:
- Concatenate uploaded files (ffmpeg)
- Call transcription + diarization APIs
- Run Q&A extraction via LLM client
- Recompute analytics + speaking ratios

## 4. Frontend SPA
```bash
cd frontend
pnpm install
pnpm dev    # http://localhost:5173
```
The SPA:
- Uses React + Vite + Tailwind
- Talks to backend through `/v1` proxy (configure in `vite.config.ts`)
- Provides upload wizard, transcript editor, analytics dashboards, notes panel

## 5. Testing & quality gates
```bash
make lint           # gofmt + golangci-lint + eslint/prettier
make test-backend   # go test ./...
make test-frontend  # pnpm test
make test-contract  # httpexpect hitting running API
make test-e2e       # pnpm playwright test
make test-perf      # k6 run perf/upload.js
```

CI enforces:
- ≥90% coverage on Go critical packages (upload, interviews, analytics)
- Playwright smoke per PR
- OpenAPI drift check vs `contracts/api.yaml`

## 6. Observability
- OTLP traces export to `localhost:4317`
- Prometheus scrapable metrics on `:8080/metrics`
- k6/perf results stored in `perf-results/`
- Log tail via `docker logs otel-collector`

## 7. Data hygiene
- Delete sample interviews via API `/interviews/{id}` to ensure MinIO + DB cleanup job works
- Reset local stack: `make dev-reset` (drops DB + objects)
