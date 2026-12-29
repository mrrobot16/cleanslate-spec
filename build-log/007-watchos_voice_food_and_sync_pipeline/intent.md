# Intent — 007: watchOS Voice Food Recording & Rust/MongoDB Sync Pipeline

- **Date:** 2026-12-28
- **Type:** feature
- **Repos:** `cleanslate-ios`

## Problem / Goal
Record `.m4a` meal voice notes on the Watch, upload to `/api/v1/food/parse`, batch-sync events to `/api/v1/sync/batch`, and retry offline items automatically.
