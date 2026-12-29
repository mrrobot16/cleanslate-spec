# CleanSlate Build Log (AI-Native SDLC Playbook)

Structured after Anthropic's [AI-Native SDLC Playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook).

Each feature, bug, or fix lives in `NNN-description_of_feature/` with four version-controlled stage artifacts:
1. `intent.md` — **Stage 1 (Plan):** Raw goal, user problem, boundaries
2. `spec.md` — **Stage 2 (Design):** Technical design, constraints, acceptance criteria
3. `plan.md` — **Stage 3 (Build):** File-by-file implementation roadmap
4. `verification.md` — **Stages 4–6 (Test / Deploy / Maintain):** Test results, deployment status, metrics/follow-ups

Start a new entry by copying [`_template/`](_template/).

## Entries
- `001-multi_repo_architecture/` — Multi-repo split & secret hygiene
- `002-rust_backend_domain_and_auth/` — Phase 1: Rust backend scaffold, Bearer auth & deterministic domain validators
- `003-mongodb_repo_llm_and_http_api/` — Phase 2: MongoDB repo, Gemini LLM client, HTTP routes, tests & Dockerfile
- `004-watchos_xcodegen_scaffold/` — Phase 3: Standalone watchOS app scaffold via XcodeGen
- `005-watchos_swiftdata_and_core_ui/` — Phase 4: SwiftData models, core tracking UI & unit tests
- `006-watchos_healthkit_and_notifications/` — Phase 5: HealthKit writes & local hydration notifications
- `007-watchos_voice_food_and_sync_pipeline/` — Phase 6: Voice food recording, BackendClient & offline sync queue
- `008-branding_icon_and_flyio_deployment/` — Phase 7: CleanSlate renames, AppIcon from `logo.svg`, and Fly.io + Atlas deployment
- `009-text_food_log_endpoint/` — Add `POST /api/v1/food/text` for text-based HTTPS meal logging
