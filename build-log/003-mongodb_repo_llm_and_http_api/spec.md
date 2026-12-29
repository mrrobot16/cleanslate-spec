# Spec — 003: MongoDB Repository, Gemini LLM Client, HTTP Routes & Dockerfile

## Technical Design & Acceptance Criteria
Idempotent `replace_one(...).upsert(true)`, startup `ensure_indexes()`, `GET /health` (3s ping timeout), `POST /api/v1/food/parse` (413 guard), `POST /api/v1/sync/batch`, multi-stage `Dockerfile`.
