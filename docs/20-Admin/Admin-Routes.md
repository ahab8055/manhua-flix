---
type: note
area: admin
status: active
created: 2026-11-08
updated: 2027-01-01
tags: [admin, routes]
related: ["[[Admin-MOC]]"]
---
# Admin Routes

Protected pages wrap in `<AdminShell>` (`src/components/admin-shell.tsx`). List pages wrap in `<Suspense>` (needed by `useSearchParams`).

| Route | Roles | Purpose |
|---|---|---|
| `/login` | public | email/password → `POST /auth/login`; rejects non-admin |
| `/delete-account` | public | server component; deletion policy + request form (Play Store data-deletion URL) |
| `/` | admin | dashboard: stats + analytics (top chapters, favorites, search keywords, trending, progression, notif delivery, failed, activity); 15s refetch |
| `/users` | admin | paginated users; role/moderation filters; activate/restrict/suspend (optimistic), delete |
| `/delete-account-requests` | admin | approve (hard-delete user) / reject with note (reactivates in-app requests); pending badge; Due column (7 days, red when overdue); matched user links to `/users?q=email` ([[Account-Deletion]]) |
| `/recommendations` | admin | what to upload next: score, reasons, platform badges, shortlist/dismiss, "searched, not found" ([[Upload-Recommendations]]); top 5 on `/` |
| `/feedback` | admin | user feedback; filters status (default open)/type, search; resolve/reopen ([[Feedback]]) |
| `/manhuas` | admin | list; filters status/published/featured/channel/genre |
| `/manhuas/new` | admin | create; cover + title image via Cloudinary; → edit page |
| `/manhuas/import` | admin | 4-step CSV import wizard; sequential `createManhua` per row; one channel for all rows |
| `/manhuas/[id]/edit` | admin | full edit incl. featured order, counts; delete (cascades chapters); resend notification |
| `/manhuas/[id]/chapters` | admin | chapter form (number, title, Dailymotion URL + preview, one image = `pageUrls[0]`); table |
| `/upload-jobs` | admin | video pipeline UI → [[Upload-Jobs]]; Drive + Dailymotion jobs merged into one row; multi-link queue form; one phase label (`jobPhase`), stuck → Open on Kaggle/GitHub + Restart, Worker host card (Kaggle ↔ GitHub), toasts, poll 5s/30s |
| `/channels` | admin | list; sort `subscriberCount desc` |
| `/channels/new`, `/channels/[id]/edit` | admin | `ChannelForm` + owner assignment |
| `/comments` | admin | moderation feed; optimistic delete |
| `/notifications` | admin | delivery overview, content notification (new_manhua/new_chapter), broadcast composer (allUsers / userIds / channelSubscribers), process pending, failed/activity logs; URL prefixes `b_`,`f_`,`a_` |
| `/ad-analytics` | admin | banner impressions, rewarded completions, points; top placements; daily (7/14/30d) |
| `/progression` | admin | singleton progression config (XP rewards, levels, ranks, daily login XP, `requireAdSsv`); PUT |
| `/gamification` | admin | inline-editable tables for daily quests + achievements ([[Gamification]]) |
| `/settings/genres` | admin | genre CRUD inline |
