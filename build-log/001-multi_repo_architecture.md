# 001 — Multi-Repo Architecture & Secret Hygiene

- **Date:** 2026-12-28
- **Repos:** `cleanslate-spec`, `cleanslate-api-rs`, `cleanslate-ios`

## Summary
Split the workspace into three independent repositories:
- `cleanslate-spec/` — `SPEC.md`, `ANTIGRAVITY_PROMPT.md`, `docker-compose.yml`, `build-log/`
- `cleanslate-api-rs/` — Rust API service (`Cargo.toml`, `Dockerfile`, `fly.toml`, `.env.example`, `src/`, `tests/`)
- `cleanslate-ios/` — Standalone watchOS app (`project.yml`, `Config/`, `Sources/`, `Resources/`, `Tests/`)

## Key Decisions
- Updated per-repo `.gitignore` files so secrets (`.env`, `Config/Secrets.xcconfig`) and XcodeGen-generated files (`*.xcodeproj/`, `Resources/Info.plist`, `Resources/*.entitlements`) are never committed.
- Updated `cleanslate-spec/SPEC.md` to reflect the multi-repo paths.
