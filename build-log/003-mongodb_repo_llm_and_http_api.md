# 003 — MongoDB Repository, Gemini LLM Client, HTTP Routes & Dockerfile

- **Date:** 2026-12-28
- **Phase:** Phase 2
- **Repo:** `cleanslate-api-rs`

## What Was Added
- `src/repo/mod.rs` & `src/repo/mongo.rs` — `TrackerRepository` trait and `MongoTrackerRepo` with 3-second ping timeout, idempotent `replace_one(...).upsert(true)` by `client_id` across `water_logs`, `sleep_sessions`, `quick_action_logs`, and `food_entries`, plus startup `ensure_indexes()`.
- `src/services/llm.rs` — `LlmClient` trait and `GeminiLlmClient` (`gemini-2.5-flash`, base64 `audio/mp4` inline upload, `application/json` structured output).
- `src/routes/health.rs` — `GET /health` (`200` / `503` with MongoDB ping) and `GET /health/live`.
- `src/routes/food.rs` — `POST /api/v1/food/parse` (multipart upload, `413` size guard, LLM parse → deterministic validation → upsert).
- `src/routes/sync.rs` — `POST /api/v1/sync/batch` (deterministic validation → idempotent upserts).
- `tests/api_tests.rs` — 5 integration tests with mocked repo and LLM (`401`, `413`, health degradation, out-of-bounds `eaten_at` fallback, idempotent batch sync).
- `Dockerfile` — Multi-stage Rust builder → `debian:bookworm-slim` non-root runtime on port `8080`.

## Verification
- `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test` (`14 passed; 0 failed`), `cargo build --release`.
