# Deployment

The frontend and backend deploy separately. `DEPLOYMENT.md` in the repo has the click-by-click walkthrough; this page is the shape of it. For the Android and iOS apps, see [Mobile Apps](Mobile-Apps).

| Piece | Where | URL |
| --- | --- | --- |
| Backend | Render (free tier) | `https://voluntrack-backend-frrh.onrender.com` |
| Frontend | Vercel | `https://volunteer-track-two.vercel.app` |
| Database | managed Postgres (Neon) | — |

## Backend — Render

`render.yaml` is a blueprint, so **New + → Blueprint → pick the repo → Apply** is the fast path. Manual setup works too:

- Runtime: Node
- Build: `npm install && npm run build`
- Start: `node server.js`

Required env: `DATABASE_URL`, `JWT_SECRET`, `NODE_ENV=production`, and `FRONTEND_URL` so CORS accepts the deployed frontend. Then whatever from [Configuration](Configuration) you actually need.

Render specifics that matter:

- **Email must use Brevo** (`BREVO_API_KEY`). The free tier blocks outbound SMTP ports — connections hang with no error.
- **Set `KEEP_AWAKE=1`** and `PUBLIC_BACKEND_URL`. The free tier sleeps after ~15 minutes idle, and a cold boot makes `/status` show the API as unreachable. The backend pings its own `/api/status/ping` every 5 minutes (~730 of the 750 free hours a month). It pings `/ping`, not `/health`, because `/health` can open an incident that emails every subscriber.
- Managed Postgres requires TLS, so leave `PGSSL` unset.

## Frontend — Vercel (live) or Cloudflare

Config for both is checked in: `vercel.json` and `wrangler.jsonc` (Cloudflare Workers Static Assets). **Netlify was dropped**; `public/_redirects` stays because Cloudflare reads it too.

**Vercel is deployed by GitHub Actions, not a Git integration.** `.github/workflows/deploy-vercel.yml` deploys production on every push to `main`, a preview for each PR, and either by hand via `workflow_dispatch`. Deploys upload the build as one archive (`--archive=tgz`): uploading files one by one let a busy day of previews pass Vercel's free limit of 5,000 uploads a day, which then blocked production deploys too. It builds on the GitHub runner because prerendering needs Chrome, which Vercel's build image can't run — a "Verify" step fails the deploy if the prerendered pages are missing.

One-time setup: repo secrets `VERCEL_TOKEN`, `VERCEL_ORG_ID`, `VERCEL_PROJECT_ID`, and in the Vercel dashboard (Production):

- `VITE_API_URL` — the backend origin **including** `/api`
- `VITE_SITE_URL` — the public origin, no trailing slash
- `ANDROID_CERT_SHA256`, `APPLE_TEAM_ID` — for app passkeys (`/.well-known/` files)

Avoid `npx vercel --prod` from a laptop: a local Vercel build skips prerendering and ships a plain SPA shell for the SEO pages.

Build is `npm run build`: `prebuild` runs `scripts/generate-seo-files.mjs` and `scripts/generate-well-known.mjs`, then `vite build` to `/dist`, then `postbuild` prerenders via `scripts/prerender.mjs`.

## Scheduled work runs on GitHub Actions

**Not on Render** — its free tier has no cron. Each workflow either runs a `scripts/*.mjs` or `curl`s a backend `/internal/` endpoint with the `x-cron-key` header. GitHub throttles scheduled workflows heavily, so frequent schedules fire far less often than written.

| Workflow | Schedule | Does |
| --- | --- | --- |
| `ci.yml` | push / PR | lint + build |
| `deploy-vercel.yml` | push to `main` / PR | deploy frontend |
| `codeql.yml` | Mondays + push to `main` | code scanning |
| `keep-warm.yml` | every 10 min (really every few hours) | outside-in monitor: opens an `outage` issue when the backend is unreachable, closes it on recovery |
| `reminder-push.yml` | every 15 min | `POST /api/reminders/internal/run-due` — Web Push reminders |
| `task-reminders.yml` | daily 17:00 UTC | `POST /api/school/public-tasks/internal/run-reminders` |
| `attendance-nudges.yml` | daily 15:00 UTC | `POST /api/school/public-tasks/internal/run-attendance-nudges` — after-event reminders (v0.6.1): the organizer 1–3 days after an event to mark who came, then volunteers 3–7 days after to log missing hours; once per event (`public_task_attendance_nudges`) |
| `monthly-progress.yml` | 1st of the month 15:30 UTC | `POST /api/progress/internal/run` — monthly progress email to students who logged hours last month (v0.7.0); once per student per month (`monthly_progress_sends`) |
| `parent-weekly-digest.yml` | Mondays 13:00 UTC | `POST /api/parent/internal/run-weekly-digest` |
| `adviser-digest.yml` | Mondays 13:00 UTC | `POST /api/adviser-digest/internal/run` — weekly adviser email (v0.9.0); once per adviser per week (`adviser_digest_sends`) |
| `deadline-reminders.yml` | daily 16:00 UTC | `POST /api/progress/internal/run-deadline` — 30/14/3 days before a school's deadline (v0.9.0); once per stage per student (`deadline_reminder_sends`) |
| `task-alerts.yml` | Thursdays 22:00 UTC | `POST /api/interests/internal/run-alerts` — new opportunities in a student's causes (v0.9.0); once a week (`task_alert_sends`) |
| `supervisor-reminders.yml` | daily 15:30 UTC | `POST /api/progress/internal/run-supervisor-reminders` — reminders to supervisors who haven't answered (v0.9.0) |
| `impact-emails.yml` | 1st of the month 14:00 UTC | `POST /api/progress/internal/run-impact-emails` — monthly impact email (v0.9.0); once per school/org per month (`impact_report_sends`) |
| `audit-prune.yml` | Sundays 04:00 UTC | `POST /api/audit/internal/prune` |
| `notify-daily-scan.yml`, `notify-ci-watch-checkin.yml` | `repository_dispatch` / by hand | email a summary via `scripts/notify-daily-scan.mjs` |
| `notify-ci-failure.yml` | issue events | emails when a `ci-failure-auto` issue is opened |

Every `/internal/` call needs the same `CRON_SECRET` on Render and as a repo **secret**, plus a repo **variable** `PUBLIC_BACKEND_URL`.

### Wiring the weekly digest

1. On Render: `CRON_SECRET` and `PUBLIC_BACKEND_URL`.
2. In the repo, Settings → Secrets and variables → Actions: secret `CRON_SECRET` (same value) and variable `PUBLIC_BACKEND_URL`.
3. Email must be configured on the backend.

Trigger it by hand from the Actions tab with `dry_run: true` to preview without sending. `POST /api/parent/admin/send-weekly-digest` is the admin-side trigger, taking `{ weekStart?, parentId?, force?, dryRun? }`. Sends are idempotent on `parent_digest_sends (parent_id, week_start)`.

## Status page and incidents

Incidents on the public `/status` page come from four places:

1. **`GET /api/status/health`** opens and resolves `Database` and `Email` incidents automatically. Email is probed at most every 5 minutes and opened only after 2 failures in a row. Detection only happens when something calls `/health`.
2. **`keep-warm.yml`** opens an `outage` GitHub issue when the backend is unreachable.
3. **GitHub issues** labelled `outage` or `incident`, via the webhook. Set `GITHUB_WEBHOOK_SECRET` and add a repo webhook (`application/json`, **Issues** events) to `POST <backend-url>/api/status/github-webhook`. Issue bodies are never copied, since `/status` is public.
4. **Admins**, by hand in the Admin → Incidents tab.

An automatic incident also files an `incident`-labelled GitHub issue when `GITHUB_ISSUE_TOKEN` and `GITHUB_ISSUE_REPO` are set — useful because an Email incident's notification email can't arrive. Every new incident emails the admin and confirmed subscribers, so never add an automatic check without a failure threshold.

Admins can delete a single incident, or all resolved ones with "Delete all".

## School custom domains

Needs a domain on Cloudflare and three variables on Render — see [Schools and Tenants](Schools-and-Tenants#custom-domains). Not live yet (issue #227).

## Post-deploy checks

- `GET /api/status/ping` and `GET /api/status/health` respond
- The frontend can reach the API — a wrong or `/api`-less `VITE_API_URL`, or a missing `FRONTEND_URL` on the backend, both show up as CORS failures
- Registration and sign-in work end-to-end, which exercises Turnstile and the second step
- `/status` shows email as healthy
