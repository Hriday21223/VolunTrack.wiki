# API Reference

All routes are mounted under `/api`. Auth is per-route via `requireAuth(...)` — see [Roles and Permissions](Roles-and-Permissions). Routes marked **public** have no `requireAuth`; ones marked 🛡️ additionally run `verifyTurnstile()`.

Nearly every route also carries `requireDb`, so it returns 503 when `DATABASE_URL` is unset.

Mount points, from `server.js`:

```
/api/auth/sso   /api/auth       /api/school     /api/organization
/api/logs       /api/parent     /api/contact    /api/reviews
/api/invoices   /api/settings   /api/status     /api/tenant
```

Source of truth is `server/routes/*.js`. This page is an inventory, not a schema reference.

## `/api/auth` — `server/routes/auth.js`

| Method + path | Auth |
| --- | --- |
| `POST /register` | public 🛡️ |
| `POST /login` | public |
| `POST /sync-pin-auth`, `POST /sync-login` | public |
| `GET /me` | any user |
| `PATCH /profile`, `PUT /password`, `PUT /sync-pin` | any user |
| `POST /grant-admin` | any user |
| `POST /totp/setup`, `POST /totp/verify-setup`, `POST /totp/disable` | any user |
| `POST /totp/challenge`, `POST /totp/backup-recovery` | public |

Auth routes use a stricter `authLimiter`.

## `/api/auth/sso` — `server/routes/authSso.js`

OIDC school SSO. Requires `APP_ENCRYPTION_KEY`, else 503.

| Method + path | Auth |
| --- | --- |
| `GET /discover`, `GET /:connectionId/start`, `GET /callback`, `POST /exchange` | public |
| `GET`/`POST /connections`, `PATCH`/`DELETE /connections/:id` | school, school_staff, org, admin |
| `POST /connections/:id/test-start` | school, school_staff, org, admin |
| `POST /connections/:id/domains`, `POST /connections/:id/domains/verify` | school, school_staff, org, admin |

## `/api/school` — `server/routes/school.js`

The largest router. Grouped by concern:

**Registration and joining** — `POST /register` (public 🛡️), `GET /invite/:token` (public), `POST /join` (any user), `GET /info` (public).

**Roster** — `GET /students`, `POST /add-student`, `GET /staff` (school + school_staff); `POST /staff`, `DELETE /staff/:id` (school only).

**PDF uploads** — `POST /upload` (student, admin), `GET /pdfs`, `GET /pdf/:id` (any user), `PATCH /pdf/:id/review` (school, school_staff).

**Public tasks** — `POST`/`GET /public-tasks`, `POST /public-tasks/:id/signup`, `POST /public-tasks/:id/approve/:userId`, `POST /public-tasks/:id/reject/:userId`, `GET /public-tasks/mine`, `GET /public-tasks/signups/mine`, `POST /public-tasks/:id/log-hours`, `POST /public-tasks/:id/log-hours-batch`, `GET /public-tasks/:id/logs`, `POST /public-tasks/:id/attendance/:userId`.

**Verification** — `GET /my-students`, `POST /students/:studentId/logs/:logId/verify`.

**Messaging** — `POST /messages` (school, school_staff), `GET /messages` (any user).

**Payment** — `POST /submit-payment-confirmation` (school).

**Admin** — `GET /admin/list`, `GET /admin/organizations`, `GET /admin/submissions`, `PATCH /admin/:id/{notes,price,payment,due-date}`, `POST /admin/invite`, `GET /admin/invites`, `POST /admin/invite/:id/resend`, `DELETE /admin/invite/:id`, `DELETE /admin/:id`, `POST /admin/notify-payment`, `POST /admin/notify-school/:schoolId`. `GET /admin/notifications` is open to any authenticated user.

## `/api/organization` — `server/routes/organization.js`

| Method + path | Auth |
| --- | --- |
| `POST /register` | public 🛡️ |
| `GET /invite/:token` | public |
| `POST /invite-school`, `GET /invites`, `GET /schools` | org |
| `POST /admin/invite`, `GET /admin/invites`, `POST /admin/invite/:id/resend`, `DELETE /admin/invite/:id` | admin |
| `PATCH /admin/:id/{price,due-date,notes,payment}`, `DELETE /admin/:id` | admin |
| `POST /admin/notify-org/:organizationId` | admin |

## `/api/logs` — `server/routes/logs.js`

`POST /`, `PATCH /:id`, `DELETE /:id`, `GET /:userId` — all `requireAuth()`, with ownership checked inside the handler.

## `/api/parent` — `server/routes/parent.js`

| Method + path | Auth |
| --- | --- |
| `GET`/`POST /child-link-code` | student |
| `POST /link`, `GET /children`, `DELETE /children/:childId` | parent |
| `POST /internal/run-weekly-digest` | `x-cron-key` header vs `CRON_SECRET` |
| `POST /admin/send-weekly-digest` | admin — `{ weekStart?, parentId?, force?, dryRun? }` |
| `GET`/`POST /digest/unsubscribe/:token` | public, two-step |

The unsubscribe is deliberately split: `GET` renders a confirm page, the state change happens on `POST`, so mail scanners can't opt a parent out by prefetching.

## `/api/contact` — `server/routes/contact.js`

`POST /` (public 🛡️). Admin thread management: `GET /admin/threads`, `GET /admin/threads/:id/messages`, `POST /admin/threads/:id/reply`, `DELETE /admin/threads/:id`.

`POST /api/contact/inbound` is mounted **before** `express.json` in `server.js`, using `express.raw()`, because it verifies a Resend/svix webhook signature over the raw body.

## `/api/reviews` — `server/routes/reviews.js`

`POST /` (public), `GET /public` (public). `GET /mine`, `POST /mine/:id/consent`, `POST /mine/:id/confirm` for any user. Admin moderation: `GET /admin/list`, `PATCH /admin/:id/approve`, `DELETE /admin/:id`.

## `/api/invoices` — `server/routes/invoices.js`

`POST /admin`, `GET /admin/:entityType/:entityId/history`, `PATCH /admin/:id` (admin). `GET /mine` (school, school_staff, org).

## `/api/settings` — `server/routes/settings.js`

`GET /office-hours` (public), `PATCH /office-hours` (admin).

## `/api/status` — `server/routes/status.js`

`GET /health` (public, no DB required), `GET /incidents` (public), `POST /subscribe` and the `GET /subscribe/confirm/:token` · `GET /subscribe/unsubscribe/:token` pair (public). `GET /routes`, `POST /incidents`, `PATCH /incidents/:id` are admin. `POST /github-webhook` is verified against `GITHUB_WEBHOOK_SECRET`.

## `/api/tenant` — `server/routes/tenant.js`

`GET /by-host` (public) — resolves a custom domain to its tenant.

## Outside the routers

`POST /api/send-reset-email` is defined inline in `server.js` with its own `emailLimiter` (20/hour).
