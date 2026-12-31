---
type: module
area: pipelines
status: active
created: 2026-11-08
updated: 2026-12-30
tags: [pipeline, backend]
related: ["[[Pipelines-MOC]]", "[[Backend-MOC]]", "[[Admin-Routes]]"]
---
# Upload Jobs (colab-jobs)

Backend `apps/backend/src/colab-jobs/`: `colab-jobs.controller.ts`, `colab-jobs.service.ts`, `kaggle-kernels.service.ts`, `youtube-cookies.service.ts`, `cookie-merge.ts`, `colab-job-secret.guard.ts`, notebooks (copied to `dist` via `nest-cli.json` assets). Admin UI `/upload-jobs` ([[Admin-Routes]]).

## Routes
R(admin): `POST /colab-jobs` (queue `youtube_to_drive` + trigger Kaggle), `GET /colab-jobs` (+`related`, `inFlightCount`), `GET /colab-jobs/:id`, `GET /:id/logs?kaggle=`, `POST /:id/drive-folder` (trash Drive folder), `DELETE /:id`, `POST /:id/run` (`prepareRerun(startPartNumber?)`), `GET /cookies/status`, `POST /cookies` (merge into `youtube_cookies` id=1, ≤2MB).
Secret (`x-colab-secret`): `GET /pending?kind=` (claim, optimistic retry ×5), `GET /cookies`, `POST /:id/progress|status|log|complete|fail` (log tail cap 200k chars).

## Lifecycle
- Kinds `legacy | youtube_to_drive | drive_to_dailymotion`; statuses `pending | running | done | failed | paused`.
- Split ≤ 2h (Dailymotion standard limit); default 1h55m; quality forced 720p.
- Drive job complete needs folder + ≥1 part → auto child `drive_to_dailymotion` (`parentJobId`). Dailymotion complete needs `resultUrls`.
- Pause/fail carries checkpoint → resumable, skips done parts.
- Dailymotion caps: 15 videos / 10h per 24h (admin batch preview).
- Drive complete → backend auto-starts DM notebook (`startWorker(child)`); DM `paused` > 24h → auto-restart on list load ([[ADR-010-kaggle-job-state-and-auto-handoff]]); all resumable jobs reset in one update and share one worker trigger (2026-12-30).
- Kaggle state cols `kaggle_status|version|error|url|triggered_at|checked_at` (mig `0050`); refreshed on `GET /colab-jobs` ≤ every 30s (`refreshKaggleState`). `push_failed` = ours.
- `prepareRerun` allows `running` when Kaggle run ended (dead worker).
- **Queue**: admin form takes many links (one per line) → one `POST /colab-jobs` each, in order. Worker loop claims oldest `pending` per kind (`claimNextPending`); new jobs attach to the active run. Pending job while run `running` → "In queue", never stuck (`colab-job-phase.ts`).
- Worker stops claiming after `WORKER_CLAIM_BUDGET_MINUTES` (default 540 Kaggle; workflow sets 240 vs 350-min timeout). Run ended `complete|error` with pending left → `doRefreshKaggleState` starts a new run, ≤ once / 15 min (`QUEUE_RESTART_MS`), not on `cancelled`. Runs only on admin list loads (no cron), so the queue moves on while Upload Jobs is open.
- Admin shows a Drive job and its DM child as **one row** (`#73 → #74`, "Step 1/2 · Drive" → "Step 2/2 · Dailymotion"); badge, progress, errors, Restart follow the active stage. Frontend only — backend still two jobs (`apps/admin/src/app/upload-jobs/page.tsx` `rows`, `JobRow` `stage`). Child page rows are swapped for their parent (from `related`), so a page can show fewer rows than `limit`.

## Kaggle trigger `KaggleKernelsService.triggerWorker`
1. Replace `__INJECTED_SECRETS_B64__` in notebook with base64 JSON (COLAB_JOB_SECRET, GDRIVE_*, DAILYMOTION_*, API_BASE).
2. `POST https://www.kaggle.com/api/v1/kernels/push` (private, internet, no GPU), Basic or Bearer (`KGAT_` tokens).
3. Find kernel by title; 409 → update. Drive worker attaches `KAGGLE_COOKIE_DATASET`.
4. Before push: notebook `queued`/`running` → no push, `attached: true` (running loop claims the job).
- Slugs: `KAGGLE_KERNEL_SLUG_DRIVE` (default `youtube-to-google-drive`), `KAGGLE_KERNEL_SLUG_DAILYMOTION` (default `google-drive-to-dailymotion`).
- Worker secret lookup: env → Kaggle `UserSecretsClient` → injected payload.
- Backend copies add log shipping (redacted, 15s flush), live status, 720p preference, 20GB source cap, disk check, batching.

## GitHub Actions host (`WORKER_HOST=github`) — [[ADR-011-github-actions-worker-host]]
- `src/colab-jobs/github-worker.service.ts`: dispatch `upload-worker.yml` (inputs `kind`, `api_base`, `return_run_details`), attach if a run of that kind is queued/in_progress (matched by `run-name: worker <kind>`), status via `GET /actions/runs/{id}` from `kaggle_url`.
- Host = admin setting: **Upload Jobs → Worker host** card (`WorkerHostCard`) → `GET/PUT /colab-jobs/worker-host` → `worker_settings` row id 1 (migration `0051`). No row / table missing → `WORKER_HOST` env → Kaggle. `PUT github` refused unless `GITHUB_WORKER_TOKEN` + `GITHUB_WORKER_REPO` set.
- `ColabJobsService.getWorkerHost()` picks host for new runs (`startWorker`) and refresh; run log goes by the job's own run URL. Switching does not move a run already queued/running: Restart the stuck job after switching.
- Workflow `.github/workflows/upload-worker.yml`: free disk, `WORKER_DIR` = larger of `/` and `/mnt`, Python 3.12 + ffmpeg, extracts notebook code cell, runs it. `concurrency` = one run per kind. 350 min timeout.
- Notebooks: `WORK_DIR` honours `WORKER_DIR` env, else `/kaggle/working/...`.
- Measured 2026-12-24 (smoke runs, no jobs pending): `/` and `/mnt` are the **same** disk on `ubuntu-latest`; 43 GB free with first cleanup, **52 GB** after also removing `/opt/hostedtoolcache` etc. Run ~2 min end to end.
- Gotcha: `Path.is_file()` raises `PermissionError` on `/root/.deno` on the runner (Py 3.12) → drive notebook `deno_path` uses `os.path.isfile`.
- Backend env: `WORKER_HOST`, `GITHUB_WORKER_TOKEN` (fine-grained, Actions read/write on the repo only), `GITHUB_WORKER_REPO`, `GITHUB_WORKER_REF`.
- Repo Actions secrets: `COLAB_JOB_SECRET`, `GDRIVE_CLIENT_ID`, `GDRIVE_CLIENT_SECRET`, `GDRIVE_REFRESH_TOKEN`, `GDRIVE_PARENT_FOLDER` (optional), `DAILYMOTION_CLIENT_ID`, `DAILYMOTION_CLIENT_SECRET`, `DAILYMOTION_PROFILE_ID`.
- Admin labels say GitHub/Kaggle from the run URL (`workerHost` in `apps/admin/src/lib/colab-job-phase.ts`).

## Gotcha: job stuck `pending`, empty log
- Was: DM worker logged in before `claim_job()` → silent pending. Fixed 2026-12-16: logs in after claim; trigger errors stored in `kaggle_error`; admin flags stuck (`src/lib/colab-job-phase.ts`).
- Debug: admin logs `?kaggle=1` (latest Kaggle run log) or Kaggle UI for `google-drive-to-dailymotion`; check concurrent Kaggle sessions.
- 2026-12-16: job #72 (child of #71) hit this. Root cause: Kaggle `google-drive-to-dailymotion` v36 stuck `queued` since 2026-12-13 09:17Z (`GET /api/v1/kernels/status`); later Start pushes made no new version. Fix: cancel queued run in Kaggle UI, press Start again. Drive token + part files OK.
- Kaggle `lastRunTime` (list/GetKernel) = last run that actually *started*; don't use it as queue time. 2026-12-17: both notebooks queued, no start since 12-14 → Kaggle-side.
- 2026-12-17 Kaggle UI check: recreated notebook v1 "Queued…", only 1 active event, phone verified, quotas free → Kaggle-side batch queue. "Your Work" hides notebooks with no finished run. Workaround: open notebook in editor, run cells interactively (claims pending job).
- Delete notebook: `POST https://api.kaggle.com/v1/kernels.KernelsApiService/DeleteKernel {userName,kernelSlug}`. Secrets injected at push + cookies from DB → nothing lost; backend recreates by title on next Start.
- Check: `GET https://www.kaggle.com/api/v1/kernels/status?userName=<u>&kernelSlug=<slug>` (Bearer `KAGGLE_KEY`).
