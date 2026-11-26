---
type: feature
area: mobile
status: active
created: 2026-11-26
updated: 2026-11-26
tags: [mobile, gamification]
related: ["[[Mobile-MOC]]", "[[Gamification]]", "[[Mobile-Profile]]", "[[ADR-007-single-xp-gamification]]"]
---
# Rewards (XP, streak, quests, badges, leaderboard)

- Screen `src/screens/app/rewards/RewardsScreen.tsx` (stack route `Rewards`). XP bar card → streak card (flame + 7-day dots) → SegmentedControl Quests | Badges | Leaderboard. Guest: sign-in EmptyState.
- Pure helpers `rewards/model.ts` (`levelBar`, `questProgressLabel`, `questState`, `achievementIcon`), test `rewards/__tests__/model.test.ts`. `IdentityCard` reuses `levelBar`.
- Entry points: Home header flame button (`home-rewards`), Profile "Rewards" row with streak value (`profile-rewards`).
- Daily login: `components/progression/DailyCheckInHost.tsx` (mounted in `App.tsx`) calls `POST /gamification/check-in` with device zone on sign-in + each foreground on a new local day; shows `RewardPointsOverlay` (+XP), streak toast, badge toasts; invalidates `gamification` + `my-profile` (level-up overlay via existing host).
- API `src/api/gamification.ts`; keys `queryKeys.gamification.*`; `['gamification']` added to `PERSISTED_PREFIXES` (offline-first).
- Analytics: `daily_check_in`, `quest_claim`, `achievement_unlock`, `leaderboard_view` ([[Analytics-Crashlytics]]).
- Icons added: `flame`, `trophy` (`components/icons/paths.ts`).
- RPG stats removed: `StatsCard.tsx` deleted, AuthorCardSheet shows XP instead of HP/MP/ATK/DEF/LUCK; "points" copy → "XP" (overlay, rewarded bonus, About, Delete account, Privacy text now mentions streaks/badges + time zone).
- Not device-tested yet.
