---
type: decision
area: backend
status: accepted
created: 2027-01-01
updated: 2027-01-01
tags: [adr]
related: ["[[Upload-Recommendations]]"]
---
# ADR-012 Recommendation sources

## Context
Admin wants a list of trending titles to upload. Own data is thin (38 users, 11 searches on 2027-01-01).

## Decision
- User: several platforms, not just AniList; Korean and Chinese titles; English only.
- v1: AniList, MangaUpdates, Kitsu, plus YouTube and MyAnimeList once keys exist. Official APIs only.
- Outside trend leads (60%) until the app has more users.

## Consequences
- App earns nothing yet (user, 2027-01-01). AniList is free under about $150/month revenue: **email them before passing that**. No bulk storage, so only the latest short list is kept.
- Commercial-use rules for MangaUpdates, Kitsu and MyAnimeList not confirmed. Each source can be switched off by env.
- A trending title is not permission to publish it; the page says so.

## Alternatives rejected
- MangaDex (reportedly bars apps with ads), scraping Webtoon / Google Trends (fragile). Reddit → v2 (needs an approved app).
