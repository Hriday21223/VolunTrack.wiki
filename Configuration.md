# Configuration

Backend variables live in `.env`; `VITE_`-prefixed ones ship in the client bundle. `.env.example` is the canonical annotated copy — this page summarizes what each does and what breaks without it.

Almost every optional feature follows the same rule: **unset means off, and nothing else breaks.** The endpoints return 503 or report "unconfigured", and the UI hides the option.

## Core

| Variable | Required | Effect if unset |
| --- | --- | --- |
| `DATABASE_URL` | for accounts | backend runs email-only; no accounts API |
| `JWT_SECRET` | in production | auth tokens can't be signed safely |
| `PGSSL` | no | TLS on. Set to `disable` for local Postgres only |
| `NODE_ENV` | production | — |

## Email

Used for password/PIN recovery and all transactional mail (`server/email.js`). Two providers, picked at send time by which variables are set:

| Variable | Purpose |
| --- | --- |
| `BREVO_API_KEY` | **production path** — sends over HTTPS. Takes precedence over SMTP. Needed on Render, whose free tier blocks outbound SMTP ports (connections hang silently) |
| `EMAIL_FROM` | sender address. With Brevo it must match a sender verified in the Brevo dashboard. Falls back to `EMAIL_USER` |
| `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_SECURE`, `EMAIL_USER`, `EMAIL_PASSWORD` | SMTP fallback for local development. Port 587 = STARTTLS, 465 = implicit TLS |

Leave all unset for "code on screen" mode — recovery codes display locally instead of being emailed.

## Frontend ↔ backend wiring

| Variable | Set on | Purpose |
| --- | --- | --- |
| `VITE_API_URL` | frontend | e.g. `https://your-backend.onrender.com/api` — **must** include `/api`. Unset locally to use the Vite proxy |
| `FRONTEND_URL` | backend | the deployed frontend origin, added to the CORS allowlist. Also the default passkey domain |
| `VITE_SITE_URL` | frontend | public origin, no trailing slash. Canonical/OG URLs, `robots.txt`, `sitemap.xml`, `llms.txt`. Falls back to `http://localhost:5173` |
| `PUBLIC_BACKEND_URL` | backend | this backend's own public origin; digest unsubscribe links and the keep-awake ping |

The native apps build with `.env.app` (committed — public values only): `VITE_API_URL`, `VITE_SITE_URL`, `VITE_TURNSTILE_SITE_KEY`. The app needs the backend's full address because its bundle is served from `localhost` on the phone.

## Secrets and bot protection

| Variable | Purpose |
| --- | --- |
| `APP_ENCRYPTION_KEY` | AES-256-GCM key for stored credentials — school SSO client secrets and school bucket keys (`server/secrets.js`). Without it those endpoints return 503. **Rotating it makes every stored secret unreadable** |
| `TURNSTILE_SECRET_KEY` | server-side Cloudflare siteverify (`server/turnstile.js`) |
| `VITE_TURNSTILE_SITE_KEY` | public site key rendered by `src/components/Turnstile.jsx` |
| `CRON_SECRET` | checked against the `x-cron-key` header on every `/internal/*` endpoint (digest, reminders, task reminders, audit prune). Unset = those return 503 |

**Turnstile is all-or-nothing:** both keys must be set for it to take effect. It guards registration (`/api/auth`, `/api/school`, `/api/organization`), `POST /api/contact`, `POST /api/auth/login`, and `POST /api/auth/sync-login`. If you add the check to a new endpoint, wire the widget into that form in the same change.

## Passkeys

| Variable | Set on | Purpose |
| --- | --- | --- |
| `WEBAUTHN_RP_ID` | backend | the domain passkeys belong to. Defaults to `FRONTEND_URL`'s host. **Changing it strands every registered passkey** |
| `ANDROID_CERT_SHA256` | backend **and** frontend build | SHA-256 fingerprints of every key the Android app is signed with (upload key, Play App Signing key, debug key), comma separated. Publishes `/.well-known/assetlinks.json`; the backend accepts the app's `android:apk-key-hash:` origin |
| `APPLE_TEAM_ID` | frontend build | publishes `/.well-known/apple-app-site-association` for iOS app passkeys |

## Status page and incidents

| Variable | Purpose |
| --- | --- |
| `GITHUB_WEBHOOK_SECRET` | secret on a repo webhook (Issues events) pointed at `POST /api/status/github-webhook`. Only issues labelled `outage` or `incident` become incidents, and issue bodies are never copied. Unset = ignored |
| `GITHUB_ISSUE_TOKEN`, `GITHUB_ISSUE_REPO` | lets an automatic Database/Email incident file a GitHub issue and close it on recovery. Fine-grained PAT with Issues read/write |
| `KEEP_AWAKE` | `1` makes the backend ping its own `/api/status/ping` every 5 minutes so Render's free tier doesn't sleep. Deployed service only |

## Schools and tenants

| Variable | Purpose |
| --- | --- |
| `CLOUDFLARE_API_TOKEN` | Zone → SSL and Certificates → Edit. Issues certificates for school custom domains |
| `CLOUDFLARE_ZONE_ID` | the zone that owns the custom hostnames |
| `TENANT_CNAME_TARGET` | hostname schools point their CNAME at, shown in the DNS instructions |
| `STORAGE_MAX_UPLOAD_BYTES` | largest file a student can upload to a school bucket. Default 10 MB |
| `TRANSCRIPT_SIGNING_KEY` | Ed25519 seed (`openssl rand -base64 32`) for signed transcripts. Unset = export/import return 503. Treat like `JWT_SECRET` |
| `TRANSCRIPT_RETIRED_PUBLIC_KEYS` | public keys of rotated-out signing keys, so old transcripts still verify |

Without the Cloudflare variables a school can still claim a domain and prove ownership, but no certificate is issued so the domain never goes live. See [Schools and Tenants](Schools-and-Tenants).

## Reminders and audit

| Variable | Purpose |
| --- | --- |
| `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_SUBJECT` | Web Push for reminders when every tab is closed. Generate with `npx web-push generate-vapid-keys`. Subject is a `mailto:` or `https:` URL |
| `AUDIT_RETENTION_DAYS` | how long audit events are kept. Minimum 30, default 400 |
| `AUDIT_HASH_KEY` | pepper for the hashed actor id on audit events. Falls back to `JWT_SECRET` |

## Integrations added since v0.14.0

Each is off until its keys are set; nothing else breaks without them.

| Variable | Purpose |
| --- | --- |
| `GOOGLE_STORAGE_CLIENT_ID`, `GOOGLE_STORAGE_CLIENT_SECRET`, `PUBLIC_API_URL` | Google Drive as a school's own storage (OAuth app, `drive.file` scope only). `PUBLIC_API_URL` is the backend's public `/api` address used for the OAuth callback |
| `MS_STORAGE_CLIENT_ID`, `MS_STORAGE_CLIENT_SECRET` | our multi-tenant Microsoft Entra app (Graph `Sites.Selected`) for one-click SharePoint storage. Without it a school can still use its own Entra app. The secret expires within 2 years |
| `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET` | card payments through Stripe Checkout; webhook → `POST /api/invoices/stripe-webhook`. **Not set yet** |
| `BREVO_WEBHOOK_SECRET` | bearer token on Brevo's transactional webhook (`POST /api/email-events/brevo`), so the admin sees delivered / bounced / spam per email |
| `PROXY_SECRET` | shared with the website's API forwarding, so the backend trusts the client country and IP it passes on and the backend's own address stays hidden |
| `MONITOR_EMAIL`, `MONITOR_PASSWORD`, `MONITOR_SECRET` | the live-check robot's empty `@test.com` student, for signed-in checks (same values on Render and as GitHub secrets) |
| `EMAIL_REPLY_TO` | reply-to address (defaults to the sender) |
| `GOOGLE_OAUTH_CLIENT_ID`/`_SECRET`, `APPLE_SERVICE_ID`, `APPLE_KEY_ID`, `APPLE_PRIVATE_KEY` | Sign in with Google / Apple |
| `GOOGLE_CLASSROOM_CLIENT_ID`/`_SECRET`, `CLEVER_CLIENT_ID`/`_SECRET` | class imports from Google Classroom and Clever |
| `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_FROM` or `TWILIO_MESSAGING_SERVICE_SID` | texting supervisors |
| `FIREBASE_SERVICE_ACCOUNT`, `APNS_KEY`, `APNS_KEY_ID`, `APNS_TOPIC`, `APNS_ENV` | push notifications to the Android and iOS apps |
| `APPLE_PASS_TYPE_ID`, `APPLE_PASS_CERT`, `APPLE_PASS_CERT_PASSWORD`, `APPLE_WWDR_CERT`, `GOOGLE_WALLET_ISSUER_ID`, `GOOGLE_WALLET_SERVICE_ACCOUNT` | Apple Wallet and Google Wallet cards |

## Optional

| Variable | Purpose |
| --- | --- |
| `ADMIN_EMAIL` / `ADMIN_PASSWORD` | seeds an admin account on boot, only if it doesn't already exist |
| `MFA_GRACE_DAYS` | days an existing admin/school/staff/org account gets to set up TOTP before sign-in requires it. Default 21 |
| `VITE_HERE_API_KEY` | HERE Technologies key for location search in Log Hours. Falls back to Nominatim/OSM. Ships in the bundle — restrict it by domain in the HERE console |
