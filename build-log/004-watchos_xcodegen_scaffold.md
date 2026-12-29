# 004 — Standalone watchOS Scaffold with XcodeGen

- **Date:** 2026-12-28
- **Phase:** Phase 3
- **Repo:** `cleanslate-ios`

## What Was Added
- Installed `xcodegen` (`2.49.1`) via Homebrew.
- Created `project.yml` (single source of truth): standalone `watchOS 10.0+`, Swift 6, `GENERATE_INFOPLIST_FILE: true`, `WKApplication: true`, `WKWatchOnly: true`, HealthKit entitlements, all 3 privacy usage descriptions, and `Config/Secrets.xcconfig` bindings.
- Created `Resources/Assets.xcassets/` placeholders, app entry point, and `Sources/Views/RootTabView.swift`.

## Verification
- `xcodegen generate` + `xcodebuild` watchOS Simulator build (`** BUILD SUCCEEDED **`).
