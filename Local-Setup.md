# Local Setup

## Requirements

- Node **24.x** (see `engines` in `package.json`)
- PostgreSQL — only if you want the accounts/dashboard features
- For the native apps: Android Studio with JDK 21, or Xcode — see [Mobile Apps](Mobile-Apps)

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

Without `DATABASE_URL` the backend still boots, but in **email-only mode** — the accounts API is unavailable and `requireDb` routes return 503.

Without an email provider, recovery codes are shown in the UI rather than emailed. That's the intended local default. Locally, use the SMTP variables — Brevo is for production.

**Admin, school, staff and org accounts must set up TOTP** before or soon after first sign-in. Have an authenticator app handy, or create test accounts with the `student`, `volunteer` or `parent` roles.

## Scripts

| Command | Does |
| --- | --- |
| `npm run dev` | Vite dev server, port 5173 |
| `npm run backend` | Express API, port 10000 (`server.js`) |
| `npm run build` | `prebuild` generates SEO and `.well-known` files → `vite build` to `/dist` → `postbuild` prerenders with Puppeteer |
| `npm run preview` | serve the production build |
| `npm run lint` | `eslint .` |
| `npm run build:app` | build the bundle for the native apps and `cap sync` |
| `npm run bundle:android` | signed Android release bundle |

> **After a plain local `npm run build`**, `public/robots.txt`, `public/sitemap.xml` and `public/llms.txt` are rewritten with localhost URLs. Don't commit them — run `git checkout -- public/robots.txt public/sitemap.xml public/llms.txt`, or build with `VITE_SITE_URL` set.

## Optional local extras

Each is off when unset, and nothing else is affected.

- **Turnstile** — set `TURNSTILE_SECRET_KEY` *and* `VITE_TURNSTILE_SITE_KEY` together.
- **Location search** — `VITE_HERE_API_KEY` improves the "Where" field in Log Hours; otherwise Nominatim/OpenStreetMap.
- **Seeded admin** — `ADMIN_EMAIL` and `ADMIN_PASSWORD` create an admin on boot if one doesn't exist.
- **School SSO and storage buckets** — need `APP_ENCRYPTION_KEY` (`openssl rand -base64 32`). Rotating it makes every stored secret unreadable, so treat it like `JWT_SECRET`.
- **Signed transcripts** — `TRANSCRIPT_SIGNING_KEY` (`openssl rand -base64 32`).
- **Web Push reminders** — `VAPID_*` keys from `npx web-push generate-vapid-keys`.
- **Custom domains** — tenant hostnames can be tried on `*.localhost` without Cloudflare; certificates need the Cloudflare variables.
- **Passkeys** — work on `localhost` in the browser. In the apps they need the real site domain.

## Gotchas

- In client-only mode, proof uploads are base64 in localStorage. Files over ~1 MB will blow the quota.
- There is no test suite — verify by running the app. CI only lints and builds.
