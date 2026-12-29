# Plan — 009: Text-Based Food Log Endpoint (`POST /api/v1/food/text`)

## Key Files
- `cleanslate-api-rs/src/services/llm.rs` — Add `parse_food_text` to `LlmClient` and `GeminiLlmClient`
- `cleanslate-api-rs/src/routes/food.rs` — Add `FoodTextRequest` and `parse_food_text` handler
- `cleanslate-api-rs/src/routes/mod.rs` — Mount `POST /api/v1/food/text` under Bearer auth middleware
- `cleanslate-api-rs/tests/api_tests.rs` — Implement `parse_food_text` on `MockLlm`
- `cleanslate-spec/SPEC.md` — Document `POST /api/v1/food/text`
