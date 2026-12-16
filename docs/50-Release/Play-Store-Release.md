---
type: note
area: release
status: active
created: 2026-11-08
updated: 2026-11-26
tags: [release, play-store]
related: ["[[Release-MOC]]", "[[Android-Build]]", "[[In-App-Update]]"]
---
# Play Store Release

Current: **1.1.1 (versionCode 7)** prepared 2026-11-26 (gamification, branch `release/1.1.1`, notes `release-notes/1.1.1.md`; backend migration 0049 must run first). Previous: 1.1.0 (vc 6, redesign). Package `com.manhuamobile`.

## Release notes `apps/mobile/release-notes/<version>.md`
Existing: `1.0.4.md`, `1.1.0.md`, `1.1.1.md`. Format:
- `# ManhuaFlix <version> (versionCode N) — Android` + date + previous version
- `## Play Store "What's new" (en-US)` fenced block to paste
- `## What changed` → `### Mobile app`, `### Backend (must ship before the app rollout)` (list migrations), `### Admin`
- `## Release checklist`, `## Known issues`

## Order / checklist
1. Backend `pnpm db:migrate` → deploy.
2. Deploy admin.
3. Keep "Require AdMob SSV" off until SSV callback URL set in AdMob ([[Rewarded-Ads]]).
4. Bump versionCode/Name, build with `yarn release:android` in `apps/mobile` (prod env + fresh Metro cache, no `clean`) (react-native-dotenv values are cached by Metro — a stale cache can ship `.env` values). Upload AAB, staged rollout 20% → 100%.
4b. In-app update priority (since 1.1.0, D-15): 0–3 background download, 4–5 forced; set via Play Developer API / fastlane (not Console UI). Users on ≤1.0.4 are forced regardless.
5. Smoke test. Force update triggers automatically via [[In-App-Update]].

Public data-deletion URL: admin `/delete-account` ([[Admin-Routes]]).
