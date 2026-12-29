# Spec — 009: Text-Based Food Log Endpoint (`POST /api/v1/food/text`)

## Technical Design & Acceptance Criteria
- Protected by `Authorization: Bearer <WATCH_API_TOKEN>`.
- Accepts JSON `{ client_id?: Uuid, text: String, recorded_at?: DateTime<Utc>, timezone?: String }`.
- Rejects empty/whitespace `text` with `400 Bad Request`.
- Calls `LlmClient::parse_food_text`, runs deterministic `validate_food_proposal`, upserts to MongoDB `food_entries` by `client_id`, and returns `200 OK` `FoodParseResponse`.
