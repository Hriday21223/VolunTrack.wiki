# Local Setup

## Requirements

- Node **24.x** (see `engines` in `package.json`)
- PostgreSQL — only if you want the accounts/dashboard features

## Client-only (no backend)

```bash
npm install
npm run dev
```

Vite serves at http://localhost:5173. Everything persists to `localStorage`; you can register, log hours, earn badges, and export reports without any server. This is the fastest way to work on UI.

## Full backend

```bash
cp .env.example .env
# set at minimum:
#   DATABASE_URL=postgres://user:password@host:5432/dbname
#   JWT_SECRET=<long random value>
npm run backend
```

Express listens on http://localhost:10000, and the Vite dev server proxies `/api` to it, so run both in separate terminals.

Generate a JWT secret with:

```bash
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

Set `PGSSL=disable` for a local Postgres without TLS. Leave it unset against managed Postgres, which requires TLS.

Without `DATABASE_URL` the backend still boots, but in **email-only mode** — the accounts API is unavailable and `requireDb` routes short-circuit.

Without SMTP config, recovery codes are shown in the UI rather than emailed. That's the intended local default.

## Scripts

| Command | Does |
| --- | --- |
| `npm run dev` | Vite dev server, port 5173 |
| `npm run backend` | Express API, port 10000 (`server.js`) |
| `npm run build` | `prebuild` generates SEO files → `vite build` to `/dist` → `postbuild` prerenders with Puppeteer |
| `npm run preview` | serve the production build |
| `npm run lint` | `eslint .` |

## Optional local extras

- **Turnstile** — set `TURNSTILE_SECRET_KEY` *and* `VITE_TURNSTILE_SITE_KEY` together. With either unset both the widget and the server middleware are no-ops, so local dev is unaffected.
- **Location search** — `VITE_HERE_API_KEY` improves the "Where" field in Log Hours. Without it, search falls back to Nominatim/OpenStreetMap, which is free but weaker on business names.
- **Seeded admin** — set `ADMIN_EMAIL` and `ADMIN_PASSWORD` to create an admin on boot if one doesn't exist.
- **School SSO** — needs `APP_ENCRYPTION_KEY` (`openssl rand -base64 32`). Without it, the SSO endpoints return 503 and nothing else is affected. Rotating this key makes every stored SSO client secret unreadable, so treat it like `JWT_SECRET`.

## Gotchas

- Proof uploads are base64 in localStorage. Files over ~1 MB will blow the quota.
- There is no test suite — verify by running the app. CI only lints and builds.
