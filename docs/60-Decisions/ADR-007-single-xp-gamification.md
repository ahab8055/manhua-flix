---
type: decision
area: backend
status: accepted
created: 2026-11-26
updated: 2026-11-26
tags: [adr, gamification]
related: ["[[Gamification]]", "[[Points-Progression]]", "[[Decisions-MOC]]"]
---
# ADR-007 Single XP currency for gamification; RPG stats removed

## Context
Brief asked for daily login rewards, quests, XP bar, streaks (P0) and badges + weekly leaderboard (P1). App already had points → level → rank plus derived RPG stats (hp/mp/atk/def/luck).

## Decision
- User (2026-11-26): one XP currency; **remove RPG stats**. XP = existing `users.points`; level + rank (F…SSS) stay, derived from XP. UI says "XP".
- Daily quests/streaks reset at the **user's local midnight** (device IANA zone stored on check-in).
- Weekly leaderboard uses one global **UTC Monday** boundary.
- Quests + achievements are **admin-editable** tables (`/gamification` admin page); login XP in progression config.
- Scope: P0 + P1 only. P2 (seasonal events, user challenges) deferred.

## Consequences
- Migration 0049 drops `users.hp..luck` and `progression_config.rpg_*` (destructive; stats were derived from points, no unique data).
- Supersedes the redesign-era "keep RPG mechanics" note in [[Redesign-Product-Gaps]].
- Old app builds get `hp..luck = 0` until removed.

## Alternatives rejected
- Separate XP track beside points (two progress systems).
- UTC day reset (resets mid-day for most users).
- Hardcoded quests (needs deploy to tune).
