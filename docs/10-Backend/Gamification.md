---
type: module
area: backend
status: active
created: 2026-11-26
updated: 2026-12-30
tags: [backend, gamification, xp]
related: ["[[Backend-MOC]]", "[[Points-Progression]]", "[[Mobile-Rewards]]", "[[ADR-007-single-xp-gamification]]"]
---
# Gamification (daily login, quests, streaks, badges, leaderboard)

v1 = P0 + P1 of the brief (2026-11-26). P2 (seasonal events, user challenges) not built. Decision: [[ADR-007-single-xp-gamification]].

## Key files
- `src/gamification/gamification.service.ts` — check-in, quests, achievements, leaderboard, activity hooks
- `src/gamification/gamification.util.ts` — pure date/streak/XP helpers; self-check `node --experimental-strip-types scripts/gamification.util.check.ts`
- `src/gamification/gamification.controller.ts`, `gamification.admin.controller.ts`, `dto/gamification.dto.ts`
- `src/db/models/gamification.ts`; migration `drizzle/0049_gamification.sql` (hand-written, journal idx 49; meta snapshots still stop at 0045)

## API
| Route | Guard |
|---|---|
| `POST /gamification/check-in {timezone?}` | R(user,admin) |
| `GET /gamification/summary` (xp, level, rank, levelProgress, streak, today's quests, achievements) | R(user,admin) |
| `POST /gamification/quests/:id/claim` | R(user,admin) |
| `GET /gamification/leaderboard/weekly` (top 50 + `me`) | R(user,admin) |
| `GET/POST/PATCH/DELETE /admin/gamification/quests[/:id]`, `/admin/gamification/achievements[/:id]` | R(admin) |

## How it works
- **XP = `users.points`** (column not renamed). All XP sources are ledgers summed by `PointsService.syncUserProgress`: `chapter_completions` + `ad_rewards` + **`xp_awards`**. Any new XP source must write a ledger row, else the next sync wipes it.
- `PointsService.awardXp(userId, type, sourceKey, xp)` — idempotent on unique `(user_id, source_key)`. Keys: `login:<date>`, `quest:<id>:<date>`, `ach:<id>`.
- **Day = user's local date** from `users.timezone` (IANA, sent by app on check-in; invalid → kept/UTC). `checkIn` refuses when `today <= last_check_in_date` (blocks tz-hop re-claims westward; eastward hop can gain a few hours — accepted).
- Login XP = `login_xp_base + (min(streak, cap) - 1) * login_xp_streak_step` (defaults 10/5/7 in `progression_config`). Streak breaks after a missed day; summary shows 0 when last check-in older than yesterday.
- Quest progress: `user_daily_stats` per (user, local_date): videos_completed, stories_completed, watch_seconds, comments_posted. Hooks:
  - `watch-progress.service.ts update` → watch seconds delta, clamped to wall-clock since previous sync + 5s (`clampWatchDelta`); chapter switch counts from 0.
  - completion award → `recordChapterCompleted`: +1 video; +1 story when completed count == published chapters of that manhua (counts once).
  - `comments.service.ts create` → `recordCommentPosted` (+`users.total_comments_posted`, backfilled in 0049).
  - Hooks catch + log; never fail the main request.
- Achievements: metrics `streak_days` (max current/longest), `chapters_total`, `stories_total` (sum daily stats), `comments_total`, `level`. Evaluated after activity/check-in/claim, up to 3 passes (badge XP can unlock level badges). Each pass inserts all due badges in one query, XP via `awardXpBatch` ([[Points-Progression]]). Seeded 8 (streak 7 = "On Fire" special badge).
- Leaderboard: XP earned since Monday 00:00 **UTC** across the 3 ledgers, active users only, `row_number` order (xp desc, user_id). Computed per request — `shortcut:` comment in service.

## Gotchas
- postgres-js rejects `Date` params inside raw ``sql`...` `` → pass ISO strings or use typed helpers (`gte(col, date)`). See [[2026-11-26-date-param-in-raw-sql]].
- Achievement `icon` = mobile app icon name (`apps/mobile/src/components/icons/paths.ts`); unknown → trophy.
- Deleting an achievement cascades `user_achievements`; XP stays in `xp_awards`. Prefer `isActive=false`.
- Profile responses still return `hp/mp/atk/def/luck = 0` (deprecated) for app ≤1.1.0; remove after users update.
- Watch time + completion % remain client-trusted (clamped, not verified).
