---
type: decision
area: backend+admin+pipelines
status: accepted
created: 2026-12-16
updated: 2026-12-16
tags: [adr, pipeline, kaggle, admin]
related: ["[[Upload-Jobs]]", "[[Drive-to-Dailymotion]]", "[[Admin-Routes]]"]
---
# ADR-010 Kaggle job state, auto hand-off, stuck detection

## Context
- 2026-12-16: Dailymotion job #72 sat `pending` for 4 days with no log. The Kaggle notebook was stuck `queued` since 12-13, Start clicks did nothing, and nothing showed the Kaggle state.
- The Drive → Dailymotion step needed a manual Start. The backend runs on Vercel with no cron.

## Decision (user, via grilling session)
- **Admin only**: the mobile app shows nothing about the pipeline ([[hide-video-host]]).
- **Auto hand-off**: when the Drive job completes, the backend starts the Dailymotion notebook (`ColabJobsService.complete` → `startWorker(child)`).
- **Kaggle state on the job**: new columns `kaggle_status | kaggle_version | kaggle_error | kaggle_url | kaggle_triggered_at | kaggle_checked_at` (migration `0050`). `push_failed` is our own value for a failed push.
- **Refresh on list load**: `GET /colab-jobs` re-reads Kaggle state for each kind with jobs in flight, at most every 30s (`refreshKaggleState`). There is no cron.
- **Check before pushing**: `triggerWorker` skips the push when the notebook is `queued` or `running` (`attached: true`). The running notebook claims the job in its loop.
- **Stuck**: shown in the admin (`src/lib/colab-job-phase.ts`) when a job is pending or silent for over 15 min, Kaggle ended, or the push failed. The row offers "Open on Kaggle" plus Restart. Restart is enabled once no Kaggle run is active. **No auto-retry.**
- **Restart a dead running job**: `prepareRerun` allows `running` when `kaggle_status` has ended.
- **Daily-cap auto-resume**: a `drive_to_dailymotion` job `paused` for more than 24h (by `completed_at`) is restarted on list load. The row shows "Paused until …".
- **One phase label** per row, with polling at 5s when jobs are in flight and 30s otherwise. Toasts on Done, Failed or Stuck. No email or push.
- **Worker**: the DM notebook logs in to Dailymotion and Drive *after* claiming. A missing-credentials error raises `RuntimeError` (not `SystemExit`) so the job gets marked failed.

## Consequences
- Status and auto-resume only advance while the admin `/upload-jobs` page is open, or on any `GET /colab-jobs`.
- Kaggle exposes no session id, so `cancel-session/{id}` can't be used. Cancelling is manual on Kaggle.
- Race: a notebook seen as `running` may exit just before it claims a new job. That job then shows as stuck after 15 min, and Restart fixes it.
- The migration must run before the new backend is deployed, because the code selects the new columns.

## Alternatives rejected
- SSE/websockets: not reliable on Vercel serverless.
- Vercel cron: the Hobby plan only allows daily runs.
- Auto-retry of stuck jobs: it would hide causes like the Kaggle queue jam.
- Fixing the double-encoded `result_urls`/`drive_files` jsonb now: out of scope.
