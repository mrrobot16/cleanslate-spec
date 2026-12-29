# SPEC.md — Standalone watchOS Daily Tracker + Rust (`axum`) & MongoDB Backend

## 1. Project Overview
A multi-repo workspace containing three sibling repositories:
1. **`cleanslate-spec/` — Specification & Local Dev Infra:** `SPEC.md`, `ANTIGRAVITY_PROMPT.md`, and `docker-compose.yml` (local MongoDB 8).
2. **`cleanslate-ios/` — Standalone watchOS App (SwiftUI + SwiftData + HealthKit + XcodeGen):** Zero-friction wrist logger for hydration sips (Small/Medium/Large), sleep/time-in-bed timer, one-tap quick actions, and voice food logging.
3. **`cleanslate-api-rs/` — Rust API Service (`axum` + `tokio` + `mongodb`):** Receives `.m4a` voice recordings and batched tracker events from the Apple Watch, holds LLM and database credentials securely on the server, calls the LLM multimodal API, deterministically validates parsed meal JSON, and persists all logs idempotently to MongoDB. Hosted on **Fly.io**.

### Architectural Principles
* **No Secrets on the Watch:** The watchOS binary only stores `BACKEND_BASE_URL` and a revocable `WATCH_API_TOKEN`. All LLM keys and `MONGODB_URI` stay strictly on the Rust server.
* **Single Source of Truth (`cleanslate-ios/project.yml`):** Never hand-edit `.xcodeproj` or `.entitlements` files. Regenerate via `xcodegen generate`.
* **Offline-First & Idempotent Sync:** Every log (water, sleep, quick action, or voice food recording) is saved to SwiftData on the Watch first with a client-generated `UUID` (`client_id`). The Rust backend upserts by `client_id` so network retries never create duplicates in MongoDB.
* **Deterministic State Commits:** The LLM only proposes structured JSON (`LlmFoodProposal`). Rust deterministically validates types, bounds, and timestamps before persisting to MongoDB and responding to the Watch.

---

## 2. Tech Stack & Requirements

### Backend (`cleanslate-api-rs/`)
* **Language:** Rust (Edition 2021 or 2024, MSRV 1.82+)
* **Web Framework:** `axum` (with `multipart` feature) + `tokio`
* **Database:** `mongodb = "3.11"` (async driver) + `bson` (with `chrono-0_4` feature)
* **HTTP Client:** `reqwest` (`rustls-tls`, `json`, `multipart`)
* **Serialization, Config & Time:** `serde`, `serde_json`, `chrono`, `uuid`, `dotenvy = "0.15"`
* **Middleware & Observability:** `tower-http` (`trace`, `limit`), `tracing`, `tracing-subscriber`
* **Local Dev & Deployment:** `cleanslate-spec/docker-compose.yml` (local MongoDB 8), multi-stage `cleanslate-api-rs/Dockerfile`, and `cleanslate-api-rs/fly.toml` (Fly.io)

### Apple Watch App (`cleanslate-ios/`)
* **Platform:** Standalone `watchOS` (Deployment Target: `watchOS 10.0+`, built with `Xcode 26` / `watchOS 26 SDK`)
* **Language:** Swift 6
* **Project Generator:** XcodeGen (`cleanslate-ios/project.yml`)
* **Frameworks:** `SwiftUI`, `SwiftData`, `HealthKit`, `AVFoundation`, `UserNotifications`, `WatchKit`

---

## 3. Repository Structure
```text
.
├── cleanslate-spec/                 # Spec & local MongoDB docker-compose
│   ├── SPEC.md
│   ├── ANTIGRAVITY_PROMPT.md
│   ├── .gitignore
│   └── docker-compose.yml           # Local MongoDB for dev/testing
├── cleanslate-api-rs/               # Rust backend repo
│   ├── .gitignore
│   ├── Cargo.toml
│   ├── Dockerfile
│   ├── fly.toml                     # Fly.io deployment config
│   ├── .env.example                 # Committed env template
│   ├── src/
│   │   ├── main.rs                  # Axum bootstrap (0.0.0.0:PORT + SIGTERM), MongoDB init, index creation
│   │   ├── lib.rs                   # Library root for integration tests
│   │   ├── config.rs                # dotenvy + env var loading & validation
│   │   ├── auth.rs                  # Bearer token middleware
│   │   ├── error.rs                 # Typed AppError -> JSON HTTP responses
│   │   ├── domain/
│   │   │   ├── mod.rs
│   │   │   ├── food.rs              # LlmFoodProposal, FoodEntryDoc, deterministic validator
│   │   │   └── events.rs            # WaterLogDoc, SleepSessionDoc, QuickActionLogDoc, BatchSyncRequest
│   │   ├── repo/
│   │   │   ├── mod.rs               # TrackerRepository trait
│   │   │   └── mongo.rs             # MongoTrackerRepo + ensure_indexes()
│   │   ├── services/
│   │   │   └── llm.rs               # LlmClient trait + concrete HTTP implementation
│   │   └── routes/
│   │       ├── mod.rs
│   │       ├── health.rs            # GET /health (MongoDB ping) + GET /health/live
│   │       ├── food.rs              # POST /api/v1/food/parse
│   │       └── sync.rs              # POST /api/v1/sync/batch
│   └── tests/
│       └── api_tests.rs             # Unit & integration tests (mocked LLM + mocked Repo)
└── cleanslate-ios/                  # watchOS / iOS app repo
    ├── .gitignore
    ├── project.yml                  # XcodeGen configuration (source of truth)
    ├── Config/
    │   ├── Secrets.xcconfig.example # Committed template (uses https:/$()/ escape)
    │   └── Secrets.xcconfig         # Gitignored: BACKEND_BASE_URL, WATCH_API_TOKEN
    ├── Sources/
    │   ├── App/
    │   │   └── WatchTrackerApp.swift
    │   ├── Models/
    │   │   ├── WaterLog.swift
    │   │   ├── SleepSession.swift
    │   │   ├── QuickAction.swift
    │   │   ├── QuickActionLog.swift
    │   │   └── FoodEntry.swift
    │   ├── Services/
    │   │   ├── HealthKitService.swift
    │   │   ├── AudioRecorderService.swift
    │   │   ├── BackendClient.swift
    │   │   ├── SyncQueueService.swift
    │   │   ├── HapticService.swift
    │   │   └── NotificationService.swift
    │   └── Views/
    │       ├── RootTabView.swift
    │       ├── WaterView.swift
    │       ├── SleepTimerView.swift
    │       ├── QuickActionsView.swift
    │       ├── FoodVoiceView.swift
    │       ├── HistoryView.swift
    │       └── SettingsView.swift
    ├── Resources/
    │   └── Assets.xcassets/
    └── Tests/
        └── TrackerCoreTests.swift
```

---

## 4. Rust Backend & MongoDB Specification (`cleanslate-api-rs/`)

### Environment Configuration (`cleanslate-api-rs/.env.example`)
* `cleanslate-api-rs/.env.example` is committed to git; `cleanslate-api-rs/.env` is gitignored.
* In `src/config.rs`, call `let _ = dotenvy::dotenv();` on startup so local development automatically loads `cleanslate-api-rs/.env`, while Fly.io injects secrets directly from the environment.

### MongoDB Collections & Indexes (`src/repo/mongo.rs`)
On startup, `MongoTrackerRepo::ensure_indexes()` idempotently creates:
1. **`water_logs`**
   * Fields: `client_id` (String, UUID), `timestamp` (BSON DateTime), `sip_size` (`"small" | "medium" | "large"`), `volume_ml` (f64), `created_at` (BSON DateTime)
   * Indexes: `{ client_id: 1 }` (**unique**), `{ timestamp: -1 }`
2. **`sleep_sessions`**
   * Fields: `client_id` (String, UUID), `start_time` (BSON DateTime), `end_time` (Option<BSON DateTime>), `duration_seconds` (Option<i64>), `updated_at` (BSON DateTime)
   * Indexes: `{ client_id: 1 }` (**unique**), `{ start_time: -1 }`
3. **`quick_action_logs`**
   * Fields: `client_id` (String, UUID), `action_id` (String, UUID), `action_name` (String), `timestamp` (BSON DateTime), `created_at` (BSON DateTime)
   * Indexes: `{ client_id: 1 }` (**unique**), `{ timestamp: -1 }`
4. **`food_entries`**
   * Fields: `client_id` (String, UUID), `recorded_at` (BSON DateTime), `eaten_at` (BSON DateTime), `raw_transcript` (String), `summary` (String), `estimated_calories` (f64), `items` (Array of `{ name, quantity, calories }`), `created_at` (BSON DateTime)
   * Indexes: `{ client_id: 1 }` (**unique**), `{ eaten_at: -1 }`

### HTTP API Contract

#### Health & Readiness (`src/routes/health.rs`)
1. **`GET /health`** (No auth — used by Fly.io `[[http_service.checks]]` and Watch Settings check)
   * Verifies the Axum HTTP server is responsive AND runs a MongoDB `{ ping: 1 }` command with a 3-second timeout.
   * **`200 OK`** when both API and MongoDB are healthy:
     ```json
     {
       "status": "ok",
       "service": "watch-tracker-api",
       "version": "0.1.0",
       "uptime_seconds": 142,
       "db": "connected"
     }
     ```
   * **`503 Service Unavailable`** when the API is running but MongoDB is unreachable:
     ```json
     {
       "status": "degraded",
       "service": "watch-tracker-api",
       "version": "0.1.0",
       "uptime_seconds": 142,
       "db": "unreachable"
     }
     ```
2. **`GET /health/live`** (No auth — lightweight liveness probe)
   * Does not touch MongoDB. Immediately returns `200 OK` (`{ "status": "ok" }`).

#### Core Endpoints (Require `Authorization: Bearer <WATCH_API_TOKEN>`)
3. **`POST /api/v1/food/parse`**
   * **Request (`multipart/form-data`):**
     * `client_id`: UUID string generated by the Watch
     * `audio`: `.m4a` binary file (enforced <= `MAX_AUDIO_BYTES`, non-empty)
     * `recorded_at`: RFC 3339 / ISO-8601 UTC timestamp
     * `timezone` (optional): IANA timezone string (e.g., `America/New_York`)
   * **Flow:** Calls `LlmClient` -> runs deterministic validator -> upserts into `food_entries` by `client_id` -> returns `200 OK` JSON:
     ```json
     {
       "client_id": "550e8400-e29b-41d4-a716-446655440000",
       "raw_transcript": "I had two scrambled eggs and sourdough toast about twenty minutes ago",
       "summary": "2 scrambled eggs, 1 slice sourdough toast",
       "eaten_at": "2026-12-28T19:55:00Z",
       "estimated_calories": 340.0,
       "items": [
         { "name": "Scrambled eggs", "quantity": "2 large", "calories": 180.0 },
         { "name": "Sourdough toast", "quantity": "1 slice", "calories": 160.0 }
       ]
     }
     ```
4. **`POST /api/v1/food/text`**
   * **Request (`application/json`):**
     ```json
     {
       "client_id": "optional-uuid",
       "text": "Bone broth, Apple, Oatmeal, Caf pill, Bread loaf + pesto, kiwi",
       "recorded_at": "optional-RFC3339-UTC",
       "timezone": "America/New_York"
     }
     ```
   * **Flow:** Calls `LlmClient::parse_food_text` -> runs deterministic validator -> upserts into `food_entries` by `client_id` -> returns `200 OK` JSON (`FoodParseResponse`).
5. **`POST /api/v1/sync/batch`**
   * **Request (`application/json`):**
     ```json
     {
       "water_logs": [
         { "client_id": "uuid", "timestamp": "2026-12-28T20:00:00Z", "sip_size": "medium", "volume_ml": 60.0 }
       ],
       "sleep_sessions": [
         { "client_id": "uuid", "start_time": "2026-12-28T04:00:00Z", "end_time": "2026-12-28T11:30:00Z" }
       ],
       "quick_action_logs": [
         { "client_id": "uuid", "action_id": "uuid", "action_name": "Coffee", "timestamp": "2026-12-28T13:00:00Z" }
       ]
     }
     ```
   * **Flow:** Deterministically validates bounds (`volume_ml` in `1.0..=2000.0`, `end_time >= start_time` if present, non-empty `action_name`), upserts each item by `client_id`, and returns `200 OK`:
     ```json
     { "synced_water_ids": ["..."], "synced_sleep_ids": ["..."], "synced_action_ids": ["..."] }
     ```

### Deterministic Validation Rules (`src/domain/food.rs`)
* Trim whitespace; reject empty `summary` and empty `raw_transcript`.
* Clamp `estimated_calories` to `0.0..=5000.0` (individual item calories to `0.0..=3000.0`).
* Parse `eaten_at`: if missing or outside `recorded_at ± 48 hours`, deterministically fall back to `recorded_at`.
* Cap `items` array to at most 25 entries.

### Fly.io Deployment Requirements (`cleanslate-api-rs/fly.toml`)
* **Bind Address:** `src/main.rs` MUST bind to `0.0.0.0:${PORT}` (default `0.0.0.0:8080`), never `127.0.0.1`.
* **Graceful Shutdown:** Handle `SIGTERM` via `axum::serve(...).with_graceful_shutdown(...)` so Fly Machine stops/redeploys don't drop in-flight audio uploads.
* **Database:** Use MongoDB Atlas SRV URI in Fly secrets (`fly secrets set MONGODB_URI=...`).

---

## 5. watchOS Specification (`cleanslate-ios/`)

### XcodeGen (`cleanslate-ios/project.yml`)
* Modern single-target standalone watchOS app: `type: application`, `platform: watchOS`.
* `GENERATE_INFOPLIST_FILE: true`, `DEVELOPMENT_TEAM` at the **target level** (placeholder `YOUR_TEAM_ID`).
* `CURRENT_PROJECT_VERSION: 1`, `MARKETING_VERSION: 1.0.0`.
* **Info.plist Properties (`info.properties`):**
  * `WKApplication: true`, `WKRunsIndependentlyOfCompanionApp: true`
  * `BACKEND_BASE_URL: $(BACKEND_BASE_URL)`, `WATCH_API_TOKEN: $(WATCH_API_TOKEN)`
  * `NSMicrophoneUsageDescription`: `"Record voice notes describing your meals for automatic food logging."`
  * `NSHealthShareUsageDescription`: `"Read hydration and sleep data to keep your daily totals in sync."`
  * `NSHealthUpdateUsageDescription`: `"Save water intake, time in bed, and meal logs to Apple Health."`
* **Entitlements (`entitlements.properties`):**
  * `com.apple.developer.healthkit: true`, `com.apple.developer.healthkit.access: []`

### Data Models (SwiftData)
Every syncable model tracks `syncedToBackend: Bool` (default `false`) in addition to `syncedToHealthKit: Bool`:
* **`WaterLog`**: `id: UUID`, `timestamp: Date`, `sipSize: SipSize` (`.small` 30 mL / `.medium` 60 mL / `.large` 120 mL, configurable in Settings), `volumeML: Double`, `syncedToHealthKit: Bool`, `syncedToBackend: Bool`.
* **`SleepSession`**: `id: UUID`, `startTime: Date`, `endTime: Date?`, `syncedToHealthKit: Bool`, `syncedToBackend: Bool` (reset `syncedToBackend = false` when `endTime` is set).
* **`QuickAction`**: `id: UUID`, `name: String`, `sfSymbol: String`, `isActive: Bool`, `sortOrder: Int` (seeded defaults: `"Coffee"`, `"Supplements"`, `"Stretch"`, `"Sunlight"`).
* **`QuickActionLog`**: `id: UUID`, `actionId: UUID`, `actionName: String`, `timestamp: Date`, `syncedToBackend: Bool`.
* **`FoodEntry`**: `id: UUID`, `recordedAt: Date`, `eatenAt: Date`, `audioFileName: String?`, `status: FoodSyncStatus` (`.pendingUpload`, `.processing`, `.parsed`, `.failed`), `rawTranscript: String?`, `summary: String?`, `itemsJSON: Data?`, `estimatedCalories: Double?`, `errorMessage: String?`.

### Core Features & Sync
* **Water (`WaterView`):** Daily total + 3 thumb-friendly sip buttons, `.click` haptic, 5-second undo, async HealthKit `dietaryWater` write, background batch sync trigger.
* **Sleep (`SleepTimerView`):** Single Start/Stop toggle using `Text(session.startTime, style: .timer)`. Persisted in SwiftData. On stop (if >= 60s), writes `HKCategorySample` (`.sleepAnalysis`, `.inBed`) to HealthKit and triggers batch sync.
* **Quick Actions (`QuickActionsView`):** One-tap buttons logging `QuickActionLog` with `.directionUp` haptic and daily count badge.
* **Voice Food Logger (`FoodVoiceView`):** Records `.m4a` (`kAudioFormatMPEG4AAC`, 16 kHz, mono, medium quality) to Documents/PendingAudio, uploads via `multipart/form-data` to `POST /api/v1/food/parse` with `client_id`, updates `FoodEntry` to `.parsed`, and deletes the local `.m4a` file.
* **`SyncQueueService`:** On app launch, foreground, and manual "Sync Now" tap in `HistoryView`, batches unsynced logs to `POST /api/v1/sync/batch` and retries pending/failed `FoodEntry` uploads.
* **Settings (`SettingsView`):** Configurable sip volumes, optional recurring hydration reminder toggle (`NotificationService`), and a **"Check Backend"** button calling `GET /health` with a green/red status indicator.

---

## 6. Sequential Build Phases (Execution Plan for Antigravity)

Execute one phase at a time. Do not advance until the current phase compiles and passes tests cleanly.

### Phase 1: Rust Backend Scaffolding & Deterministic Domain Logic
1. Initialize `cleanslate-api-rs/` (`Cargo.toml` with `dotenvy`, `axum`, `tokio`, `mongodb`, `reqwest`, `serde`, `chrono`, `uuid`, `tower-http`, `tracing`; `src/config.rs`, `src/error.rs`, `src/auth.rs`, `src/domain/food.rs`, `src/domain/events.rs`, `src/main.rs`).
2. Implement deterministic validation rules for food proposals and batch sync events, with unit tests.
3. Verify `cargo test` and `cargo clippy --all-targets -- -D warnings`.

### Phase 2: MongoDB Repository, LLM Client, HTTP Routes & Fly.io Dockerfile
1. Implement `TrackerRepository` trait (`src/repo/mod.rs`) and `MongoTrackerRepo` (`src/repo/mongo.rs`) with idempotent `upsert` by `client_id` and startup `ensure_indexes()`.
2. Implement `LlmClient` trait + live HTTP client (`src/services/llm.rs`).
3. Implement `GET /health`, `GET /health/live`, `POST /api/v1/food/parse`, and `POST /api/v1/sync/batch`.
4. Add integration tests (`tests/api_tests.rs`) using a mocked `LlmClient` and mocked `TrackerRepository` covering auth (`401`), oversized audio (`413`), health checks, idempotent batch sync, and out-of-bounds LLM timestamps.
5. Create multi-stage `cleanslate-api-rs/Dockerfile` and verify `cleanslate-api-rs/fly.toml` and `cleanslate-api-rs/.env.example`.
6. Verify `cargo test` and `cargo build --release`.

### Phase 3: watchOS Project Scaffolding & XcodeGen
1. Create `cleanslate-ios/project.yml` and placeholder `Assets.xcassets`.
2. Create minimal `WatchTrackerApp.swift` and `RootTabView.swift`.
3. Run `xcodegen generate` in `cleanslate-ios/` and verify compilation for watchOS Simulator.

### Phase 4: watchOS SwiftData Models & Core Tracking UI
1. Implement all 5 SwiftData models (including `syncedToBackend`) and `HapticService.swift`.
2. Build `RootTabView`, `WaterView`, `SleepTimerView`, `QuickActionsView`, `HistoryView`, and `SettingsView`.
3. Add Swift unit tests (`TrackerCoreTests.swift`) for sip volume math and JSON payload encoding/decoding.
4. Verify build and tests.

### Phase 5: watchOS HealthKit & Local Notifications
1. Implement `HealthKitService` (`dietaryWater`, `sleepAnalysis` `.inBed`) with graceful permission-denied handling.
2. Implement `NotificationService` and wire hydration reminders in `SettingsView`.
3. Verify build.

### Phase 6: watchOS Voice Recording & Rust/MongoDB Sync Pipeline
1. Implement `AudioRecorderService` (`.m4a` capture, microphone permissions).
2. Implement `BackendClient` (`GET /health`, `POST /api/v1/food/parse` multipart, `POST /api/v1/sync/batch` JSON) and `SyncQueueService`.
3. Build `FoodVoiceView` (record/stop, pending count badge, recent parsed meals), add "Sync Now" in `HistoryView`, and add "Check Backend" in `SettingsView`.
4. Verify build.

### Phase 7: End-to-End & TestFlight Readiness Audit
1. Audit `cleanslate-ios/project.yml`: verify `GENERATE_INFOPLIST_FILE: true`, all 3 privacy usage descriptions, HealthKit entitlements, and `WKRunsIndependentlyOfCompanionApp: true`.
2. Confirm no secrets are committed in `cleanslate-api-rs/` or `cleanslate-ios/`.
3. Run final verification commands for both Rust and watchOS and report any warnings.

---

## 7. Verification Commands
```bash
# 1. Verify Rust backend
cd cleanslate-api-rs
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test

# 2. Verify watchOS app
cd ../cleanslate-ios
xcodegen generate
xcodebuild -project WatchTracker.xcodeproj \
  -scheme WatchTracker \
  -destination 'platform=watchOS Simulator,name=Apple Watch Series 10 (46mm)' \
  build
```
