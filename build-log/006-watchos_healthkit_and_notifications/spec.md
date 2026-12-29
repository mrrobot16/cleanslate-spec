# Spec — 006: watchOS HealthKit & Local Notifications

## Technical Design & Acceptance Criteria
`HKQuantitySample` (`.dietaryWater`), `HKCategorySample` (`.sleepAnalysis`, `.inBed` >= 60s), graceful permission-denied handling, `UNUserNotificationCenter` reminders (`15m–240m`).
