# 002 — Rust Backend Scaffold, Auth & Deterministic Domain Logic

- **Date:** 2026-12-28
- **Phase:** Phase 1
- **Repo:** `cleanslate-api-rs`

## What Was Added
- `Cargo.toml` (`axum` with `multipart`, `tokio`, `mongodb`, `bson` with `chrono-0_4`, `reqwest` with `rustls-tls`, `serde`, `chrono`, `uuid`, `dotenvy`, `tower-http`, `tracing`, `thiserror`).
- `src/config.rs` — `dotenvy::dotenv()` loading, required env validation, `0.0.0.0:${PORT}` bind address.
- `src/error.rs` — Typed `AppError` mapping to structured JSON HTTP error responses.
- `src/auth.rs` — Constant-time `Authorization: Bearer <WATCH_API_TOKEN>` middleware.
- `src/domain/food.rs` — `LlmFoodProposal`, `FoodEntryDoc`, `FoodParseResponse`, and deterministic validator (whitespace trimming, non-empty checks, calorie clamping `0..=5000` / `0..=3000`, `eaten_at` ±48h fallback to `recorded_at`, 25-item cap).
- `src/domain/events.rs` — `WaterLogDoc`, `SleepSessionDoc`, `QuickActionLogDoc`, `BatchSyncRequest`, and deterministic validator (`volume_ml` in `1.0..=2000.0`, `end_time >= start_time`, non-empty `action_name`).
- `src/main.rs` — Axum bootstrap with `SIGTERM` / `Ctrl+C` graceful shutdown.

## Verification
- `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test` (`9 passed; 0 failed`).
