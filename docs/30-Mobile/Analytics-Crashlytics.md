---
type: feature
area: mobile
status: active
created: 2026-11-26
updated: 2026-11-26
tags: [feature, mobile, analytics, firebase]
related: ["[[Mobile-MOC]]", "[[ADR-006-firebase-analytics-crashlytics]]", "[[Push-Notifications]]", "[[Android-Build]]", "[[Mobile-Settings]]"]
---
# Analytics + Crashlytics

## What it does
- Firebase Analytics: screen views, core events, user id, install attribution.
- Crashlytics: native crashes, unhandled JS fatals (RNFB default handler), ErrorBoundary render errors (non-fatal).
- Acquisition: Analytics SDK reads Play Install Referrer itself → `first_open` source/campaign. No extra lib. Link Google Play (+ Google Ads if campaigns) in Firebase console.

## Key files
- `apps/mobile/src/services/analytics.ts` — `initTelemetry`, `track`, `trackScreen`, `recordError`; user id synced from `useAuthStore.subscribe` (internal id only, never email).
- `App.tsx` — `initTelemetry()` on mount.
- `src/navigation/index.tsx` — `onReady`/`onStateChange` → `screen_view` (route name). `firebase.json` turns off automatic (Activity) screen reporting, since app is single-Activity.
- `src/components/ErrorBoundary.tsx` — `recordError`.
- Gradle: `com.google.firebase:firebase-crashlytics-gradle` classpath + plugin next to google-services.
- Packages: `@react-native-firebase/analytics`, `/crashlytics` 22.4.0.

## Events
| P | Event | Params | Where |
|---|---|---|---|
| P0 | `first_open` | (auto, + install referrer source) | Firebase SDK, no code |
| P0 | `sign_up` | method email | SignupScreen |
| P0 | `video_start` | manhua_id, chapter_id | `use-episode-progress` `trackVideo`, first playing tick per chapter |
| P0 | `video_progress` | manhua_id, chapter_id, percent 25/50/75 | same; each milestone once, resume doesn't re-log earlier depth |
| P0 | `video_complete` | manhua_id, chapter_id | same; at `COMPLETION_THRESHOLD_PERCENT` (90) or `onEnded` |
| P0 | `favorite_add` | manhua_id | `use-manhua-engagement` |
| P1 | `search` | search_term | SearchScreen `runSearch` |
| P1 | `creator_follow` | channel_id | `use-channel-subscription` (subscribe) |
| P1 | `share_content` | content_type series/episode, item_id | DetailScreen / EpisodeScreen `share` (only on `Share.sharedAction`) |
| P1 | `notification_open` | notification_type | `trackNotificationOpen`: FCM `onNotificationOpenedApp`, `getInitialNotification`, notifee `handleNotificationPress` |
| — | `login` | method email/google | LoginScreen, `useGoogleAuth` (Google always `login`; backend doesn't flag new accounts) |
| — | `rewarded_ad_complete` | points | `use-rewarded-bonus` |
| — | `screen_view` | screen_name | navigation container |
| P1 | `quest_claim` (+`daily_check_in`, `achievement_unlock`, `leaderboard_view`) | `RewardsScreen`, `DailyCheckInHost` | built 2026-11-26 ([[Mobile-Rewards]]); named `quest_claim` not `quest_complete` |

- Shared Play Store links carry `referrer=utm_source=app_share&utm_medium=share` → share-driven installs attribute in `first_open`.

## Verification
- 2026-11-26 physical device (debug build): `App measurement collection enabled`, debug mode on, `screen_view` Home logged. Watch with `adb logcat -s FA FA-SVC` (after `setprop log.tag.FA VERBOSE`). Other events: pending manual pass.

## Gotchas
- Collection **off in `__DEV__`**: debug builds share prod applicationId + signing + `google-services.json`. To test, temporarily enable, then `adb shell setprop debug.firebase.analytics.app com.manhuamobile` → DebugView.
- Never put the video host's name in event names/params ([[Video-Playback]]).
- No consent/UMP flow (AdMob has none either), which is an open EU compliance gap.
- Privacy: in-app fallback `PrivacyPolicyScreen` SECTIONS updated; the **hosted** policy (`PRIVACY_POLICY_URL`) and the Play Data Safety form (R-11) still need updating by hand.
- Minify off, so there's no mapping upload. If R8 gets enabled, the Crashlytics plugin uploads mappings on release builds.
