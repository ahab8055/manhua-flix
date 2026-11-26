---
type: decision
area: mobile
status: accepted
created: 2026-11-26
updated: 2026-11-26
tags: [adr, mobile, analytics, firebase]
related: ["[[Analytics-Crashlytics]]", "[[Decisions-MOC]]"]
---
# ADR-006 Firebase for analytics, crashes and install attribution

## Context
- User asked for analytics, events, crash monitoring and acquisition measurement in the mobile app.
- Firebase was already in the app for FCM (`@react-native-firebase/app`, google-services).

## Decision
- `@react-native-firebase/analytics` + `/crashlytics`, wrapped in `src/services/analytics.ts`.
- Use the install attribution the Analytics SDK does itself (Play Install Referrer). No separate referrer library.
- Collection is disabled in `__DEV__`.
- Keep the event set small, using GA4 recommended names where one exists. See [[Analytics-Crashlytics]].

## Consequences
- The privacy policy and Play Data Safety form must declare analytics and crash data.
- There is still no consent gate. If EU consent is required, wire in UMP and call `setAnalyticsCollectionEnabled` / `setCrashlyticsCollectionEnabled` after the user consents.

## Alternatives rejected
- Sentry: a second vendor, and Firebase is already integrated.
- `react-native-play-install-referrer`: duplicates what the Firebase SDK already does.
