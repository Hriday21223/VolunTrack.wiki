# Architecture

VolunTrack has **two parallel, loosely-coupled data layers**. Most nontrivial changes touch the boundary between them. The same React bundle also ships inside the Android and iOS apps — see [Mobile Apps](Mobile-Apps).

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
- `src/lib/scheduler.js` — in-tab reminder firing. Closed-tab reminders use Web Push on the web and local notifications in the apps.

## 2. Server-backed mode (optional)

When `DATABASE_URL` is set, `server.js` boots a Postgres-backed Express API. Without `DATABASE_URL` the backend still starts, but in **email-only mode** — no accounts API; the `requireDb` guard short-circuits those routes with 503.

| File | Responsibility |
| --- | --- |
| `server.js` | middleware wiring, route mounting, and a few inline routes (password reset, report email, supervisor verification links) |
| `server/db.js` | schema, boot migrations, and the `pg` pool |
| `server/auth.js` | JWT signing/verification, bcrypt, `authenticate`, `requireAuth`, the roles that must have TOTP |
| `server/routes/*.js` | route handlers (see [API Reference](API-Reference)) |
| `server/passkeys.js` | WebAuthn registration and second-step challenges |
| `server/requirements.js`, `server/policy.js` | per-school rules for logging hours — shared with the client |
| `server/signature.js` | the one validation rule for drawn signature images |
| `server/promo.js` | the join offer — shared with the client |
| `server/transcript.js` | Ed25519 signing and verification of portable transcripts |
| `server/storage/s3.js` | hand-rolled SigV4 presigner for school buckets (no AWS SDK) |
| `server/audit.js` | append-only audit trail of reads of student data |
| `server/push.js`, `server/reminderSchedule.js` | Web Push reminders |
| `server/email.js`, `server/digest.js`, `server/html.js` | mail delivery (Brevo or SMTP), the parent weekly digest, HTML escaping |
| `server/turnstile.js` | `verifyTurnstile()` bot-check middleware |
| `server/secrets.js` | AES-256-GCM encryption of stored credentials (SSO client secrets, bucket keys) |
| `server/cloudflare.js`, `server/tenantOrigins.js` | custom tenant domains and their CORS allowlist |
| `server/github.js` | files GitHub issues for automatic incidents |
| `server/keepAwake.js` | the backend's self-ping so Render's free tier doesn't sleep |
| `server/cronAuth.js` | the `x-cron-key` check for scheduled endpoints |
| `server/ids.js` | ID and token generation |

## Request flow

`server.js` wires middleware in this order — the order matters:

1. `helmet`
2. `cors` — allowlist is `FRONTEND_URL`, `localhost:5173`/`10000`, the app origins `https://localhost` (Android) and `capacitor://localhost` (iOS), plus any **active** tenant hostname. It never reflects an arbitrary `Origin`.
3. **Two webhooks mounted before body parsing**, using `express.raw()` because they verify a signature over the raw body: `POST /api/contact/inbound` (Resend/svix) and `POST /api/status/github-webhook`.
4. `express.json` (1 MB limit)
5. `apiLimiter` — global rate limit, 100 requests / 15 min
6. `authenticate` — applied globally
7. Route mounts. **`/api/auth/sso` and `/api/auth/passkey` must stay ahead of `/api/auth`.**

Inline routes in `server.js`: `POST /api/send-reset-email` and `POST /api/auth/reset-password` (stricter `emailLimiter`, 20/hour), `GET /api/recovery-status`, `POST /api/send-report`, and the supervisor verification routes under `/api/verify-hours` and `/api/notify-supervisor` — see [Hours and Signatures](Hours-and-Signatures). With no email provider configured, recovery codes go to an in-memory `devCodeLog` instead of being sent.

## Auth gating — the one thing to get right

**The global `authenticate` middleware is soft.** It decodes a bearer token if present and sets `req.auth = { sub, role, email }`, but it never rejects anything. An unauthenticated request simply gets `req.auth = null` and continues.

Real gating happens **per route** via `requireAuth(...roles)`:

```js
router.get('/students', limiter, requireDb, requireAuth('school', 'school_staff'), requirePaidSchool, handler)
router.post('/admin/invite', limiter, requireDb, requireAuth('admin'), handler)
router.get('/me', requireDb, requireAuth(), handler)   // any valid user
```

> **When you add a route you must add `requireAuth(...)` explicitly.** Forgetting it leaves the route open to any caller, because the global middleware won't have blocked it.

School-side management routes also carry `requirePaidSchool`, which reads the school's `payment_status` fresh from the database and returns 403 until it is `paid`.

## The bridge between the layers

`src/lib/logSync.js` and `src/lib/agent.js` sync locally-authored logs up to the server. When editing sync logic, check that **both** the localStorage shape (`src/lib/storage.js`) and the Postgres schema (`server/db.js`) stay compatible — nothing enforces this, there are no types.

## Code shared between client and server

Two pure server modules are imported by the browser through narrow Vite aliases, so the form and the API run **one** copy of the logic:

| Alias | Module | Why |
| --- | --- | --- |
| `@policy` | `server/requirements.js` | the Log Hours form and `POST`/`PATCH /api/logs` apply the same rules |
| `@promo` | `server/promo.js` | the banner, the admin's invoice preview and the invoice route compute the same discount |

Never fork either. There is deliberately no alias to `server/` as a whole — that would put `db.js` and signing keys one import away from client code.

## Conventions

- Path alias `@` → `src/`, configured in both `vite.config.js` and `jsconfig.json`.
- Dark mode is opt-in per device, persisted at `voluntrack:theme`.
- Proof files in client-only mode are stored as base64 in localStorage — keep them under ~1 MB. Schools with a bucket send files straight there instead (see [Schools and Tenants](Schools-and-Tenants)).
- **Parameterized queries only.** No string-concatenated SQL anywhere in `server/db.js` or the route handlers.
- `prebuild` runs `scripts/generate-seo-files.mjs` and `scripts/generate-well-known.mjs`. The first **rewrites tracked files** (`public/robots.txt`, `public/sitemap.xml`, `public/llms.txt`) and falls back to localhost when `VITE_SITE_URL` is unset — never commit those after a plain local build. `postbuild` prerenders with Puppeteer (`scripts/prerender.mjs`).

## Website updates (v0.10.0)

The site's service worker is registered by `src/main.jsx` itself (`injectRegister: false`), so it also sends `SKIP_WAITING` to a newly installed worker when an older one controls the page. Before v0.10.0 an update waited until every VolunTrack tab was closed. Updates are checked when the app returns to the foreground and hourly; nothing reloads mid-task. If a page opened before a deploy asks for a lazily loaded screen that no longer exists (`vite:preloadError`), it reloads once (at most once a minute). The native apps don't use the service worker.

## Testing

There is no test suite. CI (`.github/workflows/ci.yml`) runs `npm run lint` and `npm run build` on push and PR to `main`. Verify changes by running the app.
