# Spec — 007: watchOS Voice Food Recording & Rust/MongoDB Sync Pipeline

## Technical Design & Acceptance Criteria
AAC 16 kHz mono `.m4a` capture to `Documents/PendingAudio`, multipart upload, delete local audio once `.parsed`, `Sync Now` in History, `Check Backend` in Settings.
