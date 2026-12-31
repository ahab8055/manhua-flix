---
type: module
area: backend
status: active
created: 2026-11-08
updated: 2026-12-30
tags: [backend, points]
related: ["[[Backend-MOC]]", "[[Rewarded-Ads]]", "[[Gamification]]"]
---
# Points & Progression

- Services only: `src/points/points.service.ts`, `progression-events.service.ts`. Config row `progression_config` edited in admin `/progression` (`GET/PUT /admin/progression-config`); env vars are fallbacks ([[Backend-Bootstrap]]).
- **Chapter completion**: `POST /watch-progress/:manhuaId/chapters/:chapterId` with client `progressPercentage ≥ completion_threshold_percent` (90) → `awardChapterCompletion` (unique per user+chapter in `chapter_completions`).
- **Rewarded ad**: → [[Rewarded-Ads]].
- **Points = XP** (UI label). Third ledger `xp_awards` (login/quests/badges) via `awardXp` → [[Gamification]].
- Level: base threshold 100 + growth 25/level. Rank thresholds string `F…SSS`.
- RPG stats (hp/mp/atk/def/luck) **removed 2026-11-26** ([[ADR-007-single-xp-gamification]]); profile still returns them as 0 for old apps.
- Ad daily limit uses server-local midnight (`gte`, see [[2026-11-26-date-param-in-raw-sql]]).
- `awardXpBatch(userId, type, [{sourceKey, xp}])` = many awards, one transaction; still one `points_gain` event per award with running totals. Never loop `awardXp`.
- Audit: `progression_events`, `rank_progression_history`. `onLevelUp` emitted, no subscribers.
- Client-trusted: completion % comes from client.
