---
type: bug
area: backend
status: fixed
created: 2026-11-26
updated: 2026-11-26
tags: [bug, drizzle, postgres-js]
related: ["[[Rewarded-Ads]]", "[[Gamification]]", "[[Backend-Gotchas]]"]
---
# Rewarded-ad claim 500: Date param inside raw sql``

## Symptom
`POST /ads/claim` → 500 `The "string" argument must be of type string ... Received an instance of Date`. Found while testing gamification on a throwaway DB. Points from the ad still got written in one path before the second query crashed the response.

## Root cause
Daily-limit count used ``sql`${adRewards.createdAt} >= ${todayStart}` `` with a JS `Date`. Raw `sql` params skip drizzle's column mapping, and postgres-js can't serialize a `Date` there. Two sites: `points.service.ts awardRewardedAd`, `rewarded-ads.service.ts getDailyContext`.

## Fix
Files: both sites → `gte(adRewards.createdAt, todayStart)` (typed column mapping). Leaderboard query passes `toISOString()`. Backend branch `feat/gamification` (uncommitted at time of writing).

## How to avoid next time
Inside raw ``sql`` `` pass strings/numbers only; for column comparisons use drizzle operators (`gte`, `lt`, …). Unverified whether prod has been failing — check Vercel logs for this message on `/ads/claim`.
