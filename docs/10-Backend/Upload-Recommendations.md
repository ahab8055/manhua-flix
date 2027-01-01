---
type: feature
area: backend
status: active
created: 2027-01-01
updated: 2027-01-01
tags: [feature, recommendations, admin]
related: ["[[ADR-012-recommendation-sources]]", "[[Admin-Routes]]", "[[Data-Model]]", "[[Upload-Jobs]]"]
---
# Upload Recommendations

## What it does
- Tells admins which Korean manhwa / Chinese manhua to upload next, with a 0–100 score and plain reasons. Admin decides; nothing uploads by itself.

## Touches
- Backend: R(admin) `GET /admin/recommendations`, `POST …/refresh {force?}`, `PATCH …/decision {key, status: new|shortlisted|dismissed}`.
- Admin: `/recommendations` ("Upload Next") + top-5 dashboard card. Mobile: none.

## Key files
- `apps/backend/src/recommendations/`: `ranking.ts` (pure: matching, filtering, scoring), `sources.ts` (platform clients), `recommendations.service.ts`; test `ranking.test.ts` (`pnpm build && node --test dist/recommendations/ranking.test.js`).
- `apps/backend/src/db/models/recommendations.ts`, `drizzle/0054_upload_recommendations.sql`.
- `apps/admin/src/app/recommendations/page.tsx`, `src/components/upload-next-card.tsx`, `src/hooks/use-recommendations.ts`, `src/lib/recommendations-api.ts`.

## Flow
1. `recommendation_sources` keeps the latest short list per platform (overwritten). The ranked list is computed on each GET, so an uploaded title disappears at once.
2. Hook sees `stale` (any enabled source >24h old) → one background refresh. No scheduler. Each source is claimed atomically, so two admins do not fetch twice. Refresh button: 1 min cooldown; YouTube stays once a day unless it failed.
3. Failed or empty fetch → old list kept, error + age shown in the UI.
4. `recommendation_decisions` holds shortlisted/dismissed with a copy of the title, so they outlive the trend. Matched by any platform id.

## Ranking
- Trend 60 (weights AniList 35, MangaUpdates 25, YouTube 25, Kitsu 7.5, MyAnimeList 7.5, over sources that have data) + genre fit 25 (views + 3×favorites per genre) + app searches 15 (full at 3 users).
- Left out: owned titles (any alternate name, drafts too), adult, no English name on any platform. Top 50 per country.

## Config
- `YOUTUBE_API_KEY`, `MAL_CLIENT_ID` (source off while missing), `RECOMMENDATIONS_DISABLED_SOURCES` (comma list).

## Gotchas
- MyAnimeList client has **never been run against the live API** (no key yet). YouTube checked live 2027-01-01.
- YouTube views count only English videos whose title names the series (punctuation ignored, hashtags work) **and** that mention comics (`COMIC_WORDS`); without that, "Pick Me Up" took 940K views from an unrelated drama.
- `YOUTUBE_API_KEY` is set in Vercel production only, and in local `.env`.
- AniList popular titles are fetched with `rank: null` only to supply English names for MangaUpdates titles, whose own titles may be romanized.
- YouTube: 20 searches per refresh of a 100/day limit.
- AniList CDN covers are hotlinked in the admin.
