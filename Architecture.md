# Architecture

VolunTrack has **two parallel, loosely-coupled data layers**. Most nontrivial changes touch the boundary between them.

## 1. Client-only mode (the default)

All state lives in `localStorage` under the `voluntrack:` namespace. The app is fully usable with no backend running — `npm run dev` alone is a working product.

| Key | Holds |
| --- | --- |
| `voluntrack:user` | the signed-in local account |
| `voluntrack:users` | list of registered local accounts |
| `voluntrack:logs` | volunteer hour entries |
| `voluntrack:goals` | goal definitions and progress |
| `voluntrack:achievements` | earned badge ids |
| `voluntrack:theme` | dark-mode preference (per device) |
| `voluntrack:reminders` | scheduled reminders |
| `voluntrack:fired-reminders` | dedupe list, so a page reload can't re-fire a reminder |
| `voluntrack:reviews` | review submissions |
| `voluntrack:review-dismissed` | set when the review prompt is closed without submitting |

Key files:

- `src/lib/storage.js` — the namespaced read/write/remove wrapper and the `keys` map above. Writes throw on `QuotaExceededError`, most often from an oversized proof image.
- `src/api/index.js` — the data-access layer over localStorage.
- `src/lib/achievements.js` — badge-earning logic. Twelve badges: `first-hour`, `streak-3`, `streak-7`, `ten-hours`, `fifty-hours`, `hundred-hours`, `community-hero`, `category-explorer`, `category-master`, `monthly-five`, `weekend-warrior`, `consistent`.
- `src/lib/scheduler.js` — reminder firing.

## 2. Server-backed mode (optional)

When `DATABASE_URL` is set, `server.js` boots a Postgres-backed Express API covering accounts, school and organization dashboards, public volunteer tasks, and review moderation. Without `DATABASE_URL` the backend still starts, but in **email-only mode** — no accounts API; the `requireDb` guard short-circuits those routes.

| File | Responsibility |
| --- | --- |
| `server.js` | middleware wiring and route mounting |
| `server/db.js` | schema, boot migrations, and the `pg` pool |
| `server/auth.js` | JWT signing/verification, bcrypt hashing, `authenticate` and `requireAuth` |
| `server/routes/*.js` | route handlers (see [API Reference](API-Reference)) |
| `server/ids.js` | ID and token generation |
| `server/email.js`, `server/digest.js`, `server/html.js` | mail delivery, the parent weekly digest, HTML rendering/escaping |
| `server/turnstile.js` | `verifyTurnstile()` bot-check middleware |
| `server/secrets.js` | encrypts third-party credentials (school SSO client secrets) at rest |
| `server/cloudflare.js` | Cloudflare helpers for custom tenant domains |

## Request flow

`server.js` wires middleware in this order — the order matters:

1. `helmet`
2. `cors` — allowlist is `FRONTEND_URL` plus localhost
3. **One route mounted before body parsing:** `POST /api/contact/inbound`, using `express.raw()` because it verifies a Resend/svix webhook signature over the raw body
4. `express.json` (1 MB limit)
5. `apiLimiter` — global rate limit, 100 requests / 15 min
6. `authenticate` — applied globally
7. Route mounts under `/api/auth`, `/api/school`, `/api/organization`, `/api/logs`, `/api/parent`, `/api/contact`, `/api/reviews`, and others, each with an additional `apiLimiter`

`POST /api/send-reset-email` is defined inline in `server.js` with a stricter `emailLimiter` (20/hour); with no SMTP env set it falls back to an in-memory `devCodeLog` instead of sending.

## Auth gating — the one thing to get right

**The global `authenticate` middleware is soft.** It decodes a bearer token if present and sets `req.auth = { sub, role, email }`, but it never rejects anything. An unauthenticated request simply gets `req.auth = null` and continues.

Real gating happens **per route** via `requireAuth(...roles)`:

```js
router.get('/students', limiter, requireDb, requireAuth('school', 'school_staff'), handler)
router.post('/admin/invite', limiter, requireDb, requireAuth('admin'), handler)
router.get('/me', requireDb, requireAuth(), handler)   // any valid user
```

> **When you add a route you must add `requireAuth(...)` explicitly.** Forgetting it leaves the route open to any caller, because the global middleware won't have blocked it.

## The bridge between the layers

`src/lib/logSync.js` and `src/lib/agent.js` sync locally-authored logs up to the server. When editing sync logic, check that **both** the localStorage shape (`src/lib/storage.js`) and the Postgres schema (`server/db.js`) stay compatible — nothing enforces this, there are no types.

## Conventions

- Path alias `@` → `src/`, configured in both `vite.config.js` and `jsconfig.json`.
- Dark mode is opt-in per device, persisted at `voluntrack:theme`.
- Proof uploads are read with `FileReader` and stored as base64 in localStorage. Keep proof files under ~1 MB — this inflates storage fast.
- **Parameterized queries only.** No string-concatenated SQL anywhere in `server/db.js` or the route handlers.
- `scripts/generate-seo-files.mjs` runs as `prebuild` and generates static SEO files consumed by `index.html` via `%VITE_SITE_URL%` placeholders; `scripts/site-url.mjs` resolves the site URL for both that script and `vite.config.js`. `scripts/prerender.mjs` runs as `postbuild` (Puppeteer).

## Testing

There is no test suite. CI (`.github/workflows/ci.yml`) runs `npm run lint` and `npm run build` on push and PR to `main`.
