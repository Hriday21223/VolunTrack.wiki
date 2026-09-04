# Deployment

The frontend and backend deploy separately. `DEPLOYMENT.md` in the repo has the click-by-click walkthrough; this page is the shape of it.

## Backend — Render

`render.yaml` is a blueprint, so **New + → Blueprint → pick the repo → Apply** is the fast path. Manual setup works too:

- Runtime: Node
- Build: `npm install && npm run build`
- Start: `node server.js`

Required env: `DATABASE_URL`, `JWT_SECRET`, `NODE_ENV=production`. Then `FRONTEND_URL` so CORS accepts the deployed frontend, plus whatever from [Configuration](Configuration) you actually need — `EMAIL_*`, `APP_ENCRYPTION_KEY`, `TURNSTILE_SECRET_KEY`, `CRON_SECRET`, `PUBLIC_BACKEND_URL`, `GITHUB_WEBHOOK_SECRET`.

Managed Postgres requires TLS, so leave `PGSSL` unset in production.

## Frontend — Netlify, Vercel, or Cloudflare

Config files for all three are checked in: `netlify.toml`, `vercel.json`, `wrangler.jsonc` (Cloudflare Workers Static Assets).

Two env vars matter at build time:

- `VITE_API_URL` — the backend origin **including** `/api`
- `VITE_SITE_URL` — the public origin, no trailing slash; feeds canonical/OG URLs and the generated `robots.txt` + `sitemap.xml`

Build is `npm run build`: `prebuild` runs `scripts/generate-seo-files.mjs`, then `vite build` to `/dist`, then `postbuild` installs Chrome and prerenders via `scripts/prerender.mjs`.

## Scheduled work runs on GitHub Actions

**Not on Render** — its free tier has no cron and sleeps when idle. Each workflow either runs a `scripts/*.mjs` or `curl`s a backend endpoint.

| Workflow | Does |
| --- | --- |
| `ci.yml` | lint + build on push/PR to `main` |
| `codeql.yml` | code scanning |
| `keep-warm.yml` | pings the backend so Render doesn't sleep |
| `parent-weekly-digest.yml` | Mondays ~13:00 UTC, `curl`s `POST /api/parent/internal/run-weekly-digest` |
| `notify-daily-scan.yml` | runs `scripts/notify-daily-scan.mjs` |
| `notify-ci-failure.yml`, `notify-ci-watch-checkin.yml` | CI failure notifications |

### Wiring the weekly digest

1. On Render: `CRON_SECRET` (long random) and `PUBLIC_BACKEND_URL` (this backend's origin).
2. In the repo, Settings → Secrets and variables → Actions: a **secret** `CRON_SECRET` with the same value, and a **variable** `PUBLIC_BACKEND_URL` with the same origin.
3. `EMAIL_*` must be set on the backend for mail to actually send.

Trigger it by hand from the Actions tab with `dry_run: true` to preview without sending. `POST /api/parent/admin/send-weekly-digest` is the admin-side trigger, taking `{ weekStart?, parentId?, force?, dryRun? }`.

Sends are idempotent on `parent_digest_sends (parent_id, week_start)`.

### Status page from GitHub issues

Set `GITHUB_WEBHOOK_SECRET` on the backend and add a repo webhook (content type `application/json`, **Issues** events) pointed at `POST <backend-url>/api/status/github-webhook`. Opening, closing, or reopening an issue then creates, resolves, or reopens the matching incident on the public status page. Unset the secret and the requests are simply ignored.

## Post-deploy checks

- `GET /api/status/health` responds (it needs no database)
- The frontend can reach the API — a wrong or `/api`-less `VITE_API_URL`, or a missing `FRONTEND_URL` on the backend, both surface as CORS failures
- Registration works end-to-end, which exercises Turnstile if it's configured
