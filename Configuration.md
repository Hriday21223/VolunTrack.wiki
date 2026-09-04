# Configuration

Every variable lives in `.env` on the backend; `VITE_`-prefixed ones ship in the client bundle. `.env.example` is the canonical annotated copy — this page summarizes what each does and what breaks without it.

## Core

| Variable | Required | Effect if unset |
| --- | --- | --- |
| `DATABASE_URL` | for accounts | backend runs email-only; no accounts API |
| `JWT_SECRET` | in production | auth tokens can't be signed safely |
| `PGSSL` | no | TLS on. Set to `disable` for local Postgres only |
| `NODE_ENV` | production | — |

## Email

Used by `POST /api/send-reset-email` and all transactional mail.

`EMAIL_HOST`, `EMAIL_PORT` (587 STARTTLS / 465 implicit TLS), `EMAIL_SECURE`, `EMAIL_USER`, `EMAIL_PASSWORD`, `EMAIL_FROM` (falls back to `EMAIL_USER`).

Leave unset for "code on screen" mode — recovery codes display locally instead of being emailed.

## Frontend ↔ backend wiring

| Variable | Set on | Purpose |
| --- | --- | --- |
| `VITE_API_URL` | frontend | e.g. `https://your-backend.onrender.com/api` — **must** include the `/api` suffix. Unset locally to use the Vite proxy |
| `FRONTEND_URL` | backend | the deployed frontend origin, added to the CORS allowlist |
| `VITE_SITE_URL` | frontend | public origin, no trailing slash. Used for canonical/OG/Twitter URLs and to generate `robots.txt` + `sitemap.xml` at build time. Falls back to `http://localhost:5173` |
| `PUBLIC_BACKEND_URL` | backend | this backend's own public origin; builds unsubscribe links in digest emails |

## Secrets and bot protection

| Variable | Purpose |
| --- | --- |
| `APP_ENCRYPTION_KEY` | encrypts school SSO client secrets (`server/secrets.js`). Without it those endpoints return 503. **Rotating it makes every stored SSO secret unreadable** — every school would have to re-enter theirs |
| `TURNSTILE_SECRET_KEY` | server-side Cloudflare siteverify (`server/turnstile.js`) |
| `VITE_TURNSTILE_SITE_KEY` | public site key rendered by `src/components/Turnstile.jsx` |
| `GITHUB_WEBHOOK_SECRET` | secret on a GitHub repo webhook (Issues events) pointed at `POST /api/status/github-webhook`. Opening/closing/reopening an issue creates/resolves/reopens a matching public status-page incident. Unset = requests ignored |
| `CRON_SECRET` | checked against the `x-cron-key` header on `POST /api/parent/internal/run-weekly-digest`. Unset = that endpoint returns 503 |

**Turnstile is all-or-nothing:** both keys must be set for it to take effect. It guards `POST /api/contact`, `POST /api/auth/register`, `POST /api/school/register`, and `POST /api/organization/register`. If you add the check to a new endpoint, wire the client widget into that form in the same change so the two stay in sync.

## Optional

| Variable | Purpose |
| --- | --- |
| `ADMIN_EMAIL` / `ADMIN_PASSWORD` | seeds an admin account on boot, only if it doesn't already exist |
| `VITE_HERE_API_KEY` | HERE Technologies key for location search in Log Hours (`src/lib/geocode.js`). Falls back to Nominatim/OSM. Ships in the client bundle — restrict it by domain in the HERE console rather than treating it as a secret |
