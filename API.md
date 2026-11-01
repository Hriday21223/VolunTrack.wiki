# API and webhooks (v0.11.0)

Public docs: `/developers` on the site, and the OpenAPI 3.1 file at `/api/v1/openapi.json` (no key needed).

## Keys
- Made in **Settings → API keys** by a school's main admin (`school`, not `school_staff`), an `org`, or an organizer (`volunteer`). Up to 10 active.
- Format `vt_live_<prefix>_<secret>`; `vt_test_…` keys return sample data only. Only the prefix and a SHA-256 hash are stored; the key is shown once.
- Permissions: `students:read`, `hours:read`, `progress:read`, `reports:read` (schools, organizations), `events:read` (organizers).
- Audited: `api_key.created`, `api_key.revoked`; reads of students' records as `api.students_read` / `api.hours_read`, attributed to the key's creator.

## How `/api/v1` is wired
- Mounted right after `helmet()` in `server.js`, ahead of CORS, the session `authenticate` and the global limiter: server-to-server only.
- Per-IP limiter before the key check, then 600 requests / 15 min per key.
- `authenticateApiKey()` (`server/apiKeys.js`) reads the database on every request, so revoking is instant; a live key of an inactive school gets 402.
- Errors: `{ "error": { "code", "message" } }`.

## Endpoints
| Endpoint | Permission |
| --- | --- |
| `GET /v1/me`, `GET /v1/schools` | — |
| `GET /v1/students`, `/v1/students/:id` | `students:read` |
| `GET /v1/hours`, `/v1/students/:id/hours` (`from`, `to`, `status`, `studentId`, `createdSince`) | `hours:read` |
| `GET /v1/progress`, `/v1/progress/summary` | `progress:read` |
| `GET /v1/reports/impact` (`period` or `from`/`to`) | `reports:read` |
| `GET /v1/events`, `/v1/events/:id/signups`, `/v1/events/:id/attendance` | `events:read` |

Lists return `{ data, nextCursor }` (`limit` ≤ 500). Never returned: reflections, skills, notes, proof, pending-consent under-13s, `@test.com` accounts. Readers live in `server/apiV1Data.js`.

## Webhooks
- **Settings → Webhooks**, up to 5 https addresses per owner; tables `webhook_endpoints`, `webhook_deliveries`.
- Events: `hours.created|approved|rejected`, `student.joined|left`, `requirement.met` (schools and their organization), `event.signup|attendance` (organizers).
- Signed: `VolunTrack-Signature: t=<unix>,v1=<HMAC-SHA256(secret, "t.body")>`; the `whsec_` secret is AES-encrypted (needs `APP_ENCRYPTION_KEY`).
- SSRF: address checked on save (`cleanWebhookUrl`) and every connection refuses private addresses (`safeLookup`); no redirects; 10 s timeout.
- Retries after 1 min, 10 min, 1 h, 6 h, 24 h by an in-process worker; an address failing 72 h is turned off and its creator emailed.
