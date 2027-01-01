---
type: feature
area: backend
status: active
created: 2027-01-01
updated: 2027-01-01
tags: [feature, feedback, mobile, admin]
related: ["[[Mobile-Navigation]]", "[[Mobile-Settings]]", "[[Admin-Routes]]", "[[Data-Model]]"]
---
# Feedback

## What it does
- Users send an issue, suggestion, improvement or general feedback from the app; admins read and resolve it.

## Touches
- Mobile: banner docked above the tab bar on all tabs; same form at Settings → About & legal → Send feedback.
- Backend: `POST /feedback` R(user,admin); `GET /admin/feedback`, `PATCH /admin/feedback/:id {status}` R(admin).
- Admin: `/feedback` page (default filter: open).

## Key files
- `apps/mobile/src/components/FeedbackBanner.tsx`, `FeedbackSheet.tsx`, `src/api/feedback.ts`, `src/utils/feedback-banner.ts`; mounted in `src/navigation/AppTabs.tsx`.
- `apps/backend/src/feedback/`, `src/db/models/feedback.ts`, `drizzle/0053_feedback.sql`.
- `apps/admin/src/app/feedback/page.tsx`, `src/lib/feedback-api.ts`.

## Flow
1. Tap banner → `useRequireAuth` (guest gets the sign-in sheet, form opens after sign-in) → pick type, write message (≤2000) → Send.
2. App version is attached. ✕ or a sent message hides the banner for 7 days (MMKV `feedback_banner_snoozed_until`).

## Gotchas
- Banner is in layout flow (not floating), so it never covers list content. Dismissible because a permanent bar above the tabs was dropped before (D-11, [[Redesign-Decision-Log]]).
- Hidden while the keyboard is open and while the "Update ready" bar shows (same spot, [[In-App-Update]]).
- Send mutation uses `networkMode: 'always'`: the default pauses offline and would lock the non-dismissible sheet.
- Deleting a user cascades their feedback ([[Account-Deletion]]).
- No rate limit, no push/email to admins on new feedback.
- Backend and admin merged and deployed 2027-01-01 (`0053` applied). Mobile merged, **not released**; banner not yet checked on a device.
