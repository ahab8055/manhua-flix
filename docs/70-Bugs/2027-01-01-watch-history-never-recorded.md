---
type: bug
area: backend
status: fixed
created: 2027-01-01
updated: 2027-01-01
tags: [bug, watch-history]
related: ["[[My-List]]", "[[Backend-API]]"]
---
# Watch history never recorded

## Symptom
- `watch_history` had 0 rows and its id sequence was never used; History in My List empty for everyone; "Chapter views" on the dashboard 0. `watch_progress` had 27 rows.

## Root cause
- Mobile only calls `POST /watch-progress/...`. Nothing ever called `POST /watch-history`.

## Fix
- `WatchProgressService.update` also calls `WatchHistoryService.upsert` (backend only, works for installed app versions). Past viewing is not backfilled.

## How to avoid next time
- An empty table behind a live feature = check that a client writes to it.
