---
type: decision
area: backend+admin+pipelines
status: accepted
created: 2026-12-17
updated: 2026-12-24
tags: [adr, pipeline, github-actions, kaggle]
related: ["[[Upload-Jobs]]", "[[ADR-010-kaggle-job-state-and-auto-handoff]]", "[[Backend-Bootstrap]]"]
---
# ADR-011 GitHub Actions as upload worker host

## Context
- 2026-12-14 → 12-17: every Kaggle batch run (Save & Run All, incl. API pushes) stayed `queued`; account verified, no other active events. Kaggle-side queue problem, no ETA.
- User's own Mac rejected: home network too slow for 20 GB videos.

## Decision (user)
- Run the **same worker notebooks** on GitHub Actions in the **backend repo** (`.github/workflows/upload-worker.yml`). No forked worker code: the workflow extracts the notebook's code cell and runs it.
- Switch in admin (Upload Jobs → Worker host, stored in `worker_settings`), 2026-12-24 user ask after Kaggle recovered: Kaggle default, GitHub as fallback. `WORKER_HOST` env only used when no row exists.
- Backend dispatches via `POST /repos/{repo}/actions/workflows/upload-worker.yml/dispatches` with `return_run_details: true` → run id/URL stored in `kaggle_url` (columns kept, not renamed).
- Status refresh reads `GET /actions/runs/{id}`; mapped to Kaggle vocabulary (queued/running/complete/error/cancelled) so ADR-010 logic + admin phases are reused.
- Disk: cleanup step frees preinstalled SDKs, worker uses larger of `/` and `/mnt` (`WORKER_DIR`). Covers 20 GB source (~40 GB peak while cutting).

## Consequences
- Private repo: 2,000 free min/month; job capped at 350 min (`timeout-minutes`), admin Restart resumes from checkpoint.
- Secrets live in GitHub repo Actions secrets (names in [[Upload-Jobs]]), not injected. Cookies still from DB via `/colab-jobs/cookies`.
- Risk: YouTube may bot-flag GitHub runner IPs; DB cookies usually pass. Unverified until first run.
- Full run log is a zip on GitHub; admin "run log" tab links to the run, Live tab has worker log.
