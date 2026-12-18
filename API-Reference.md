# API Reference

All routes are mounted under `/api`. Auth is per-route via `requireAuth(...)` — see [Roles and Permissions](Roles-and-Permissions). Routes marked **public** have no `requireAuth`; ones marked 🛡️ also run `verifyTurnstile()`; 💳 means `requirePaidSchool` too; ⏱ means a scheduled endpoint gated by `x-cron-key` vs `CRON_SECRET`.

Nearly every route also carries `requireDb`, so it returns 503 when `DATABASE_URL` is unset.

Mount points, in order, from `server.js`:

```
/api/auth/sso      /api/auth/passkey  /api/auth          /api/school
/api/organization  /api/logs          /api/parent        /api/contact
/api/reviews       /api/invoices      /api/settings      /api/status
/api/tenant        /api/reminders     /api/audit         /api/storage
/api/transcript    /api/requirements  /api/referral      /api/stats
```

`/api/auth/sso` and `/api/auth/passkey` must stay ahead of `/api/auth`. Source of truth is `server/routes/*.js` — this page is an inventory, not a schema reference.

## `/api/auth` — `server/routes/auth.js`

| Method + path | Auth |
| --- | --- |
| `POST /register` | public 🛡️ |
| `POST /login` | public 🛡️ — may answer with a second-factor step or a TOTP enrolment requirement instead of a token |
| `POST /sync-pin-auth` | public |
| `POST /sync-login` | public 🛡️ |
| `GET /me`, `PATCH /profile`, `PUT /password`, `PUT /sync-pin` | any user |
| `DELETE /account` | any user — deletes the account server-side, cancels its upcoming events and emails a copy of its hours |
| `GET /account/deletion-impact` | any user — upcoming events and people signed up that deleting would cancel |
| `POST /email-change/start`, `POST /email-change/confirm` | any user with a password — change the sign-in email via a code to the new address |
| `POST /email-otp/enable/start`, `POST /email-otp/enable/confirm`, `POST /email-otp/disable` | students, volunteers, parents (not SSO) — two-step sign-in by email |
| `POST /email-otp/send`, `POST /email-otp/challenge` | public, with the login `tempToken` |
| `POST /grant-admin` | any user |
| `POST /totp/setup`, `POST /totp/verify-setup` | any user, or an enrolment token |
| `POST /totp/disable` | any user |
| `POST /totp/challenge`, `POST /totp/backup-recovery` | public |

Auth routes use a stricter `authLimiter`.

## `/api/auth/passkey` — `server/routes/passkeys.js`

| Method + path | Auth |
| --- | --- |
| `GET /`, `POST /register/options`, `POST /register/verify`, `DELETE /:id` | any user (removing needs the password) |
| `POST /challenge/options`, `POST /challenge/verify` | public — second step after a password |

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

**Registration and joining** — `POST /register` (public 🛡️), `GET /invite/:token` (public), `GET /info` (public; `?pin=` returns just `id` and `name`, which the `/join/<code>` page uses), `POST /join` (student), `PATCH /code` (school).

**Transfers** — `GET`/`DELETE /transfer/mine` (student); `GET /transfers`, `POST /transfers/:id/decide` (school, school_staff 💳).

**Roster** — `GET /students`, `POST /add-student`, `GET /staff` (school, school_staff 💳); `POST /staff`, `DELETE /staff/:id` (school 💳).

**Documents** — `POST /upload` (student, admin), `GET /pdfs`, `GET /pdf/:id` (any user), `PATCH /pdf/:id/review` (school, school_staff 💳).

**Public tasks** — `POST`/`GET /public-tasks`, `PATCH /public-tasks/:id`, `POST /public-tasks/:id/{signup,status,cancel,message}`, `POST /public-tasks/:id/approve/:userId`, `POST /public-tasks/:id/reject/:userId`, `GET /public-tasks/mine`, `GET /public-tasks/mine/report`, `GET /public-tasks/signups/mine`, `POST /public-tasks/:id/log-hours`, `POST /public-tasks/:id/log-hours-batch`, `GET /public-tasks/:id/logs`, `POST /public-tasks/:id/attendance/:userId` — all signed-in, ownership checked in the handler. `POST /public-tasks/internal/run-reminders` ⏱.

**Leaderboard** (v0.7.0) — `GET /leaderboard?period=month|year`, `PUT /leaderboard/opt-in` (student); `GET /leaderboard/settings` (school, school_staff); `PATCH /leaderboard/settings` (school). Only first name + last initial, rank and hours leave the server; under-13 and pending-consent accounts never appear.

**New school year** (v0.7.0) — `GET /grade-rollover` (preview), `POST /grade-rollover` (`{ force? }`; 409 with `lastRunAt` if already run this school year), `POST /grade-rollover/:id/undo` (within 14 days) — school 💳.

**Verification** — `GET /my-students`, `POST /students/:studentId/logs/:logId/verify`.

**Messaging and reports** — `POST /messages` (school, school_staff 💳), `GET /messages` (any user), `GET /reports/hours?from=&to=&approvedOnly=` (school, school_staff, org, admin).

**Payment** — `POST /submit-payment-confirmation` (school).

**Admin** — `GET /admin/list`, `GET /admin/organizations`, `GET /admin/submissions`, `PATCH /admin/:id/{notes,price,payment,due-date}`, `POST /admin/invite`, `GET /admin/invites`, `POST /admin/invite/:id/resend`, `DELETE /admin/invite/:id`, `DELETE /admin/:id`, `POST /admin/notify-payment`, `POST /admin/notify-school/:schoolId`, `GET /admin/pdf-drain-status`, `POST /admin/drain-pdf-uploads`. `GET /admin/notifications` is open to any signed-in user.

## `/api/organization` — `server/routes/organization.js`

| Method + path | Auth |
| --- | --- |
| `POST /register` | public 🛡️ |
| `GET /invite/:token` | public |
| `POST /invite-school`, `GET /invites`, `GET /schools` | org |
| `POST /admin/invite`, `GET /admin/invites`, `POST /admin/invite/:id/resend`, `DELETE /admin/invite/:id` | admin |
| `PATCH /admin/:id/{price,due-date,notes,payment}`, `DELETE /admin/:id` | admin |
| `POST /admin/notify-org/:organizationId` | admin |

**Plans** (v0.8.0) — `PATCH /admin/:id/plan` (admin, `{ plan: 'club' | 'school' }`; refuses `club` for a school with more than 50 students). `POST /register` takes `plan: 'club'` with no registration code.

## `/api/logs` — `server/routes/logs.js`

`POST /`, `PATCH /:id`, `DELETE /:id`, `GET /:userId`, `GET /:userId/organizer-signatures` — all `requireAuth()`, with ownership checked inside the handler. `POST` and `PATCH` apply the school's requirements through the shared validator. `reflection` (v0.8.0) is accepted on both, returned by `GET /:userId` only to the student themself, and never resets verification. For a linked parent, `GET /:userId` adds `cheeredByMe`.

**Scan a paper log** (v0.8.0) — `GET /scan/available` (public: whether the server's AI reader is on) and `POST /scan` (student, volunteer; 10 an hour per account; `{ image }` data URL → `{ entries, note }`). Only used when `ANTHROPIC_API_KEY` is set; otherwise the photo is read on the device and never sent.

## `/api/requirements` — `server/routes/requirements.js`

`GET /mine` (any user — the resolved policy for the caller). `GET /school` (school, school_staff), `PUT /school` (school). `GET`/`PUT /organization` (org).

## `/api/parent` — `server/routes/parent.js`

| Method + path | Auth |
| --- | --- |
| `GET`/`POST /child-link-code` | student |
| `POST /link`, `GET /children`, `DELETE /children/:childId` | parent |
| `GET`/`PATCH /digest-preference` | parent |
| `POST /cheer/:logId` (v0.8.0) — "Proud of you" on an entry the parent may read; once per entry, notifies the student | parent |
| `POST /internal/run-weekly-digest` | ⏱ |
| `POST /admin/send-weekly-digest` | admin — `{ weekStart?, parentId?, force?, dryRun? }` |
| `GET`/`POST /digest/unsubscribe/:token` | public, two-step |

The unsubscribe is deliberately split: `GET` renders a confirm page, the state change happens on `POST`, so mail scanners can't opt a parent out by prefetching.

## `/api/reminders` — `server/routes/reminders.js`

`GET /config` (public — whether Web Push is configured). `POST /subscribe`, `POST /unsubscribe`, `PUT /sync` (any user). `POST /internal/run-due` ⏱, called every 15 minutes by `reminder-push.yml`.

## `/api/storage` — `server/routes/storage.js`

A school's own S3-compatible bucket. Requires `APP_ENCRYPTION_KEY`.

| Method + path | Auth |
| --- | --- |
| `GET /config` | school, school_staff, org |
| `PUT /config`, `POST /test`, `DELETE /config` | school, org |
| `POST /upload-url` | any user — the server picks the key under `students/<userId>/` |
| `GET /download-url/:logId` | any user, access checked — audited |

## `/api/tenant` — `server/routes/tenant.js`

`GET /by-host` (public) — resolves a custom domain to its school and branding. `GET`/`POST /domains`, `POST /domains/:id/verify`, `POST /domains/:id/refresh`, `DELETE /domains/:id` (school, school_staff, org, admin). `GET /branding` (school, school_staff, org), `PUT /branding` (school, org).

## `/api/transcript` — `server/routes/transcript.js`

`POST /` (student, volunteer — export). `POST /import` (student, volunteer). `GET /keys`, `POST /verify` (public). Export and import return 503 without `TRANSCRIPT_SIGNING_KEY`.

## `/api/audit` — `server/routes/audit.js`

`GET /` (school, school_staff, org, admin — scoped to the caller's tenant). `POST /internal/prune` ⏱, weekly via `audit-prune.yml`.

## `/api/contact` — `server/routes/contact.js`

`POST /` (public 🛡️). `GET /verify-account/:code` (public — checks an account ID typed into the form). Admin thread management: `GET /admin/threads`, `GET /admin/threads/:id/messages`, `POST /admin/threads/:id/reply`, `DELETE /admin/threads/:id`.

`POST /api/contact/inbound` is mounted **before** `express.json`, using `express.raw()`, because it verifies a Resend/svix webhook signature over the raw body.

## `/api/reviews` — `server/routes/reviews.js`

`POST /` (public), `GET /public` (public). `GET /mine`, `POST /mine/:id/consent`, `POST /mine/:id/confirm` for any user. Admin moderation: `GET /admin/list`, `PATCH /admin/:id/approve`, `DELETE /admin/:id`.

## `/api/invoices` — `server/routes/invoices.js`

`POST /admin`, `GET /admin/:entityType/:entityId/promo`, `GET /admin/:entityType/:entityId/history`, `PATCH /admin/:id` (admin). `GET /mine` (school, school_staff, org).

## `/api/referral` — `server/routes/referral.js`

`GET /mine` (school, school_staff, org). Admin: `GET /admin/list`, `POST /admin/link`, `DELETE /admin/:id` (void, only while pending or earned), `POST /admin/send-invites` (two-step with `dryRun`, one email per recipient).

## `/api/stats` — `server/routes/stats.js`

`GET /admin/signups` (admin) — how many people have registered: `total`, `last7Days`, `last30Days`, `byRole`, `byPlatform` (`web`/`android`/`ios`/`unknown`), `weekly` (last 12 weeks), `activeLast30Days` (accounts that logged hours), `schools`, `organizations`. **Counts only**, never a name or an email, so it records no audit event. Admin accounts and `@test.com` fixtures are left out of every number and reported as `excluded`.

## `/api/settings` — `server/routes/settings.js`

| Method + path | Auth |
| --- | --- |
| `GET /office-hours` | public |
| `GET /promo` | public — the current join offer, or `null`; never shows usage |
| `GET /payment-instructions` | school, school_staff, org, admin |
| `PATCH /office-hours`, `PATCH /payment-instructions`, `GET /promo/admin`, `PATCH /promo`, `GET`/`PUT /blueprint-docs` | admin |

## `/api/progress` — `server/routes/progress.js` (v0.7.0)

Monthly progress email.

| Method + path | Auth |
| --- | --- |
| `POST /internal/run` | ⏱ — `{ dryRun?, only?, month? }` |
| `GET`/`PATCH /preference` | student — the Settings switch (`users.monthly_progress_opt_out`) |
| `GET`/`POST /unsubscribe/:token` | public, two-step |

## `/api/invites` — `server/routes/invites.js` (v0.7.0)

Invite a friend. A count of friends who joined, never who.

| Method + path | Auth |
| --- | --- |
| `GET /mine` | student, volunteer — `{ code, joined }`; makes the code the first time; 403 for under-13 |
| `GET /:code` | public — `{ firstName }` of the inviter, or 404 |

`POST /api/auth/register` takes an optional `inviteCode` and records `users.invited_by`; a bad code never blocks sign-up.

## `/api/status` — `server/routes/status.js`

`GET /ping` (public, no DB — the keep-awake target), `GET /health` (public — also opens and resolves Database/Email incidents), `GET /incidents` (public). `POST /subscribe`, `POST /subscribe/confirm/:token`, `POST /subscribe/unsubscribe/:token` (public). Admin: `GET /routes`, `POST /incidents`, `PATCH /incidents/:id`, `DELETE /incidents/:id`, `DELETE /incidents?status=resolved` (the "Delete all" button — resolved only).

`POST /api/status/github-webhook` is mounted before `express.json` and verified against `GITHUB_WEBHOOK_SECRET`.

## Added in v0.15.0 and v0.16.0

Each router below is mounted in `server.js`. Paths are relative to the mount. Admin routers need `requireAuth('admin')`; which admin areas they need is in `server/adminPermissions.js` (`RULES`). For `/api/v1`, see [API](API).

### `/api/admin/approvals` — `server/routes/adminApprovals.js`
The owner's OK for risky admin actions: list, approve (re-runs the saved request with `x-approval-id`), decline, cancel, and which actions need it (`/settings`, main admin only).

`GET /`, `GET /settings`, `PUT /settings`, `POST /:id/decline`, `POST /:id/cancel`

### `/api/admin/chat` — `server/routes/adminChat.js`
Admin team chat: All admins, private chats, groups and notes to self; messages with replies, reactions, pins, pictures, edit/undo-delete, read receipts, typing and search. Every admin.

`GET /rooms`, `GET /unread`, `GET /messages`, `GET /search`, `POST /messages`, `GET /messages/:id/image`, `POST /messages/:id/pin`, `PATCH /messages/:id`, `POST /messages/:id/reactions`, `DELETE /messages/:id`, `POST /messages/:id/restore`, `POST /typing`, `POST /read`, `DELETE /rooms/:room`, `POST /groups`, `POST /groups/:id/leave`

### `/api/admin/customers` — `server/routes/adminCustomers.js`
Customer notes and stages (CRM) for schools and organizations, saved filters and bulk email (preview with `dryRun`). Schools area.

`POST /bulk-email`, `GET /bulk-emails`, `GET /summary`, `GET /filters`, `POST /filters`, `DELETE /filters/:filterId`, `GET /:kind/:id`, `GET /:kind/:id/timeline`, `PUT /:kind/:id`, `POST /:kind/:id/notes`, `DELETE /notes/:noteId`

### `/api/admin/desk` — `server/routes/adminDesk.js`
Co-admin desk: *My work*, away mode, the team handover note, recently viewed, and time off (ask, approve, decline, cancel). Every admin.

`GET /mine`, `PUT /away`, `GET /note`, `PUT /note`, `GET /recent`, `POST /recent`, `DELETE /recent`, `GET /leave`, `POST /leave`, `POST /leave/:id/approve`, `POST /leave/:id/decline`, `POST /leave/:id/cancel`

### `/api/admin/launch` — `server/routes/adminLaunch.js`
Launch checklist (main admin only); reads facts, never key values.

`GET /`

### `/api/admin/meetings` — `server/routes/adminMeetings.js`
Admin calendar: meetings with clash checks (409 with `clashes`), *Find the best time* (`/free`) and the invite-email opt-out (`/emails`).

`GET /`, `PUT /emails`, `GET /free`, `POST /`, `PUT /:id`, `DELETE /:id`

### `/api/admin/pay` — `server/routes/adminPay.js`
Pay for co-admins: emailed check-in code, check in/out, rates and saved rates, team totals, payments outside the app (main admin), each co-admin's own pay.

`GET /me`, `POST /checkin/send`, `POST /checkin`, `POST /checkout`, `GET /team`, `GET /team/:id`, `GET /saved-rates`, `POST /saved-rates`, `DELETE /saved-rates/:id`, `PUT /rates/:id`, `POST /team/:id/shifts`, `PUT /shifts/:shiftId`, `DELETE /shifts/:shiftId`, `POST /team/:id/pay`, `DELETE /payments/:id`

### `/api/admin/roster` — `server/routes/adminRoster.js`
Help desk roster: weekly shifts and the gaps nobody covers.

`GET /`, `POST /`, `DELETE /:id`

### `/api/admin/search` — `server/routes/adminSearch.js`
Search people, schools, organizations and events at once, limited to the admin's areas.

`GET /`

### `/api/admin/summary` — `server/routes/adminSummary.js`
Cron-only jobs (`x-cron-key`, `{ dryRun }`, counts only): the Monday summary email, lifecycle emails and inactive accounts.

`POST /internal/weekly`, `POST /internal/inactive-accounts`, `POST /internal/lifecycle-emails`

### `/api/admin/tasks` — `server/routes/adminTasks.js`
Team to-do list: tasks with an owner, due date and optional link to a customer, person or Inbox thread.

`GET /`, `POST /`, `PUT /:id`, `POST /:id/:action(done|reopen)`, `DELETE /:id`

### `/api/admin/team` — `server/routes/adminTeam.js`
Admin team (main admin): invite and remove admins, permissions and presets, lent access, activity log, unlock-PIN removal; `/me` gives every admin their tabs.

`GET /`, `POST /invite`, `DELETE /invite/:id`, `GET /unlock-pin`, `DELETE /unlock-pin/:userId`, `DELETE /:userId`, `GET /me`, `PUT /:userId/permissions`, `POST /:userId/temp-access`, `DELETE /:userId/temp-access/:area`, `GET /activity`, `POST /seen/:tab`, `GET /invite/:token`, `POST /invite/:token`

### `/api/admin/test-accounts` — `server/routes/testAccounts.js`
Sign in as one of the five live test accounts for 2 hours (two-step sign-in and a 6-digit PIN needed); returns a one-time return ticket.

`GET /`, `PUT /pin`, `POST /sign-in`

### `/api/test-return` — `server/routes/testAccounts.js` (`returnRouter`)
*Back to admin* from a test session (ticket + PIN, same lock) and the away-lock unlock with that PIN.

`POST /`, `POST /unlock`

### `/api/admin/today` — `server/routes/adminToday.js`
The Today page counts and the monthly goals (`PUT /goals`, main admin).

`GET /`, `PUT /goals`

### `/api/admin/users` — `server/routes/adminUsers.js`
Find a user: search, reset code, turn off two-step, change email, pause, notes, history, email log, lists and CSVs, reactivate with a PIN, merge accounts and undo.

`GET /`, `GET /export`, `GET /lists`, `GET /lists/:list`, `GET /:id/history`, `GET /:id`, `POST /:id/notes`, `DELETE /:id/notes/:noteId`, `POST /:id/reset-password`, `POST /:id/two-step-off`, `PUT /:id/email`, `POST /:id/merge/preview`, `POST /:id/merge`, `GET /:id/merges`, `POST /merges/:mergeId/undo`, `POST /:id/pause`, `POST /:id/unpause`, `POST /:id/reactivate/send-pin`, `POST /:id/reactivate`

### `/api/admin/walk-ins` — `server/routes/adminWalkIns.js`
Walk-in check-in counts and codes stuck on a limit. Events area.

`GET /`

### `/api/api-keys` — `server/routes/apiKeys.js`
Make, list and revoke public API keys (see [API](API)).

`GET /`, `POST /`, `DELETE /:id`

### `/api/auth/parent-consent` — `server/routes/parentConsent.js`
Under-13 parent approval: the approval page's info, approve and decline, the parent account set-up link, and the cron reminder job.

`POST /internal/reminders`, `GET /info/:token`, `GET /:token`, `GET /setup/:token`, `POST /setup/:token`, `POST /:token/approve`, `POST /:token/decline`

### `/api/client-errors` — `server/routes/clientErrors.js`
App error reports from browsers (no user id or IP), the admin list, and the daily error email (cron).

`POST /`, `POST /internal/daily-email`, `GET /admin`, `DELETE /admin/:fingerprint?`

### `/api/comeback` — `server/routes/comeback.js`
The weekly come-back nudge: the cron trigger, the student's on/off switch in Settings, and the public unsubscribe link.

`POST /internal/run`, `GET /preference`, `PATCH /preference`, `GET /unsubscribe/:token`, `POST /unsubscribe/:token`

### `/api/coupons` — `server/routes/coupons.js`
Coupons for one named school or organization: make, list, cancel (admin) and redeem (that account only).

`POST /admin`, `GET /admin/:entityType/:entityId`, `POST /admin/:id/void`, `GET /mine`, `POST /redeem`

### `/api/email-events` — `server/routes/emailEvents.js`
Brevo delivery webhook (`Authorization: Bearer BREVO_WEBHOOK_SECRET`): marks `email_log` rows delivered, bounced, blocked or spam.

`POST /brevo`

### `/api/email-signups` — `server/routes/emailSignups.js`
Sign up for an opportunity with only an email (no account): the emailed link to confirm or cancel.

`POST /:taskId`, `GET /t/:token`, `POST /t/:token/confirm`, `POST /t/:token/cancel`

### `/api/events` — `server/routes/schoolEvents.js`
VolunTrack's own events for schools and organizations: the public next event, sign-up, tickets, join page, cancel, and the admin side (events, check-in by scan or PIN, kiosk, waitlist, resend).

`GET /upcoming`, `GET /one/:id`, `GET /admin`, `GET /admin/:id`, `POST /admin`, `PATCH /admin/:id`, `DELETE /admin/:id`, `POST /one/:id/register`, `GET /ticket/:ticket`, `GET /ticket/:ticket/qr.png`, `POST /ticket/:ticket/join`, `POST /ticket/:ticket/cancel`, `GET /admin/:id/registrations`, `POST /admin/:id/checkin/scan`, `POST /admin/:id/checkin/pin`, `POST /admin/:id/registrations/:rid/resend`, `POST /admin/:id/checkin/undo`

### `/api/geo` — `server/routes/geo.js`
Place search fallback: asks Photon from the server when the browser can't.

`GET /search`

### `/api/goals` — `server/routes/goals.js`
A student's personal goals, synced whole across devices (GET returns them, PUT replaces them).

`GET /`, `PUT /`

### `/api/help-desk` — `server/routes/helpDesk.js`
Live help chat (visitor token in `X-Help-Token`), pictures, ratings, help answers (team and per school), and the admin side: take, transfer, notes, live drafts, settings, stats and the attention email (cron).

`GET /status`, `GET /answers`, `POST /chats`, `GET /chats/:id`, `POST /chats/:id/messages`, `GET /chats/:id/images/:messageId`, `POST /chats/:id/rating`, `POST /chats/:id/end`, `PUT /admin/me/on`, `GET /admin/count`, `GET /admin/chats`, `PUT /admin/chats/:id/draft`, `GET /admin/chats/:id/messages`, `POST /admin/chats/:id/take`, `POST /admin/chats/:id/messages`, `POST /admin/chats/:id/transfer`, `GET /admin/agents`, `GET /admin/chats/:id/images/:messageId`, `POST /admin/chats/:id/end`, `GET /admin/settings`, `PUT /admin/settings`, `POST /admin/chats/:id/notes`, `GET /admin/stats`, `GET /admin/attention`, `PUT /admin/attention/email`, `POST /internal/attention-email`, `GET /admin/chats/:id/person`, `POST /admin/chats/:id/person/notes`, `DELETE /admin/chats/:id/person/notes/:noteId`, `GET /admin/answers`, `POST /admin/answers`, `PUT /admin/answers/:id`, `DELETE /admin/answers/:id`, `GET /school/answers`, `POST /school/answers`, `PUT /school/answers/:id`, `DELETE /school/answers/:id`

### `/api/help-feedback` — `server/routes/helpFeedback.js`
*Was this helpful?* votes on FAQ answers and the admin counts.

`POST /`, `GET /admin`

### `/api/insights` — `server/routes/siteInsights.js`
Our own site insights (rage and dead clicks, scroll depth, click grid, AI-assistant visits) and the admin report.

`POST /`, `GET /admin`, `GET /admin/heatmap`

### `/api/notifications` — `server/routes/notifications.js`
The bell: list, mark read, clear one or all.

`GET /`, `POST /read`, `DELETE /:id`, `DELETE /`

### `/api/og` — `server/routes/og.js`
Share-preview pages and pictures (Open Graph) for join, invite, *volunteer with me*, portfolio, year-in-review and event links.

`GET /join/:code`, `GET /invite/:code`, `GET /with/:code/:taskId`, `GET /p/:slug`, `GET /y/:slug`, `GET /event/:id`

### `/api/portfolio` — `server/routes/portfolio.js`
Student portfolio: their settings, challenge badges and state, kind words (thank-you notes), and the public portfolio page by slug.

`GET /mine`, `PUT /mine`, `POST /mine/reset`, `GET /challenge-badges`, `POST /challenge-badges`, `GET /kind-words`, `PUT /kind-words`, `GET /challenge-state`, `PUT /challenge-state`, `GET /:slug`

### `/api/push` — `server/routes/push.js`
Push notifications: register or remove a device, and per-group settings.

`GET /prefs`, `PATCH /prefs`, `POST /devices`, `DELETE /devices`

### `/api/registration-codes` — `server/routes/registrationCodes.js`
One-time registration codes and club upgrade codes (admin), and event codes (`/admin/event`).

`POST /admin`, `GET /admin`, `POST /admin/:id/revoke`, `POST /admin/upgrade`, `GET /admin/upgrade`, `POST /admin/upgrade/:id/revoke`, `POST /admin/event`, `GET /admin/event`, `POST /admin/event/:id/active`

### `/api/reports` — `server/routes/reports.js`
Report a task, block an organizer, and the admin's decisions (dismiss, remove, suspend).

`POST /`, `GET /blocks`, `POST /blocks`, `DELETE /blocks/:userId`, `GET /admin`, `POST /admin/:id/resolve`, `POST /admin/users/:id/unsuspend`

### `/api/roster-sync` — `server/routes/rosterSync.js`
Roster sync: connect Google Classroom, pick courses or Clever sections, sync now, and the cron run.

`GET /status`, `POST /google/start`, `GET /google/callback`, `DELETE /google`, `GET /google/courses`, `GET /clever/sections`, `POST /sync`, `POST /internal/run`

### `/api/school-chat` — `server/routes/schoolChat.js`
Messages between a student and their school (`/mine…` for students, `/school…` for staff); inactive students use a `x-school-chat-token`.

`GET /mine`, `GET /mine/unread`, `POST /mine/messages`, `GET /school`, `GET /school/unread`, `GET /school/:id`, `POST /school/:id/messages`, `POST /school/:id/close`

### `/api/school/organizers` — `server/routes/organizerProfile.js`
Organizer profiles: edit your own, read anyone's by id.

`GET /me`, `PUT /me`, `GET /:id`

### `/api/task-photos` — `server/routes/taskPhotos.js`
A volunteer task's photo: set, remove, and read the file.

`PUT /:taskId`, `DELETE /:taskId`, `GET /file/:photoId`

### `/api/weather` — `server/routes/weather.js`
Weather for an event's place and day.

`GET /`

### `/api/webhooks` — `server/routes/webhooks.js`
Webhook endpoints for API customers: add, test, list deliveries, remove.

`GET /`, `POST /`, `PATCH /:id`, `DELETE /:id`, `GET /:id/deliveries`, `POST /:id/test`, `POST /deliveries/:id/resend`

### `/api/year-share` — `server/routes/yearShare.js`
Year in review: 30-day share links with a preview.

`GET /mine`, `PUT /mine/:year`, `DELETE /mine/:year`, `GET /public/:slug`

## Added in v0.14.0

| Method + path | Auth |
| --- | --- |
| `GET|PUT /api/school/public-tasks/:id/jobs` — an event's jobs (name, spots, note), and the "note for everyone" | signed in / organizer or co-host |
| `PUT /api/school/public-tasks/:id/jobs/assign` — `{ signupId, jobId }` | organizer or co-host |
| `PUT /api/school/public-tasks/:id/jobs/mine` — `{ jobId }` (from the volunteer badge) | the approved volunteer |
| `PUT /api/school/public-tasks/:id/walkins` — `{ allow }` | organizer or co-host |
| `POST /api/school/public-tasks/:id/kiosk-walkin` — `{ email }`; answers a 6-digit kiosk PIN shown once | organizer or co-host |
| `POST /api/school/public-tasks/:id/checkin` — now may answer `walkInOffer`; send `{ walkIn: true }` to join at the door | signed in |
| `GET /api/wallet/badge/:taskId/google`, `GET /api/wallet/badge/:taskId/apple-link` → `/badge-apple/:token.pkpass` | the approved volunteer |
| `/api/wallet/apple-ws/v1/...` — Apple's pass web service (register, changed serials, get pass, unregister, log) | `ApplePass` token |
| `PUT /api/auth/me/tour` — marks a welcome tour as seen | signed in |

## Added in v0.13.0

| Method + path | Auth |
| --- | --- |
| `GET|POST /api/school/public-tasks/:id/kiosk[/:signupId]` — kiosk list; check in/out with the volunteer's PIN, `{ unlock: true }` to unlock | organizer or co-host |
| `POST|DELETE /api/school/public-tasks/:id/checkout-pin`; `POST /checkout-pin/use` `{ pin }` | organizer / the checked-in volunteer |
| `POST /api/school/public-tasks/:id/paper-attendance` — `{ entries: [{ userId, inAt, outAt }] }` | organizer or co-host |
| `GET|POST /api/school/public-tasks/:id/invite-past` | the event's creator |
| `GET|PUT /api/interests/free-times` | student, volunteer |
| `POST /api/parent/confirm/:logId` — `{ name }` (K–5) | linked parent |
| `GET /api/school/calendar/feed` (now also for parents) | student, volunteer, parent |
| `/api/clubs` — clubs, members, progress, `/:id/assignments`, `/mine/assignments`, `/assignments/:aid/entries/:logId` | school staff / students |
| `PUT /api/school/staff/:id/club-scope` — `{ clubScoped }` | school (main admin) |
| `POST /api/organization/partners/:id/signoff-link`; public `GET|POST /api/organization/partner-signoff/:token` | org / the link |
| `GET /api/organization/partners/report?from=&to=` | org |
| public `GET|POST /api/supervisor-inbox/:token` | the link |
| public `GET /api/embed/opportunities?school=|org=` (frameable); `GET /api/embed/code` | anyone / school, school_staff, org |
| `PUT /api/auth/me/legal` — `{ version }` | any signed-in account |
| `/api/auth/social/*` — Google / Apple sign-in | public |

## Added in v0.10.0

| Method + path | Auth |
| --- | --- |
| `PATCH /api/school/public-tasks/:id/signup/shift` — `{ shiftId, waitlist? }` | the signed-up volunteer |
| `GET /api/school/hours-review?show=all\|offlist` | school, school_staff (audited) |
| `POST /api/school/hours-review/:logId` — `approve` \| `reject` + `note` (required to reject, ≤500); `POST /api/school/hours-review-approve` — `{ ids }` (≤100) | school, school_staff |
| `GET /api/school/approval-history?studentId=&from=&to=&before=&limit=` — newest first, `next` cursor (v0.12.0) | school, school_staff (audited) |
| `PUT` / `DELETE /api/parent/children/:childId/emergency-contact` — `{ name?, phone }` (v0.12.0) | parent linked to that child |
| `GET /api/school/public-tasks/:id/badge` | the approved volunteer, before the event is over |
| `GET /api/school/badge/:code` | public, rate-limited — `{ valid, reason, name, event, checkedIn }` only |
| `GET`/`POST /api/school/waiver/:token` | public (the parent's one-time link) |
| `GET /api/references/mine`, `POST /api/references`, `PATCH`/`DELETE /api/references/:id` | student, volunteer |
| `GET`/`POST /api/references/write/:token` | public (the writer's one-time link, 30 days), rate-limited |

Task create/edit takes `shifts` (2–8) and `waiverText` (≤5000). Sign-up needs `shiftId` on a task with shifts (`400 { needsShift }`) and `waiver: { name, minor, parentName, parentEmail }` on a task with a waiver (`400 { needsWaiver }`).

## Added in v0.9.0

| Method + path | Auth |
| --- | --- |
| `POST /api/school/invite-class` — `{ emails, students?: [{ email, name, grade }] }` | school, school_staff |
| `POST /api/school/group-hours` | school, school_staff |
| `GET`/`POST /api/school/challenge`, `DELETE /challenge/:id` | school, school_staff (students `GET`) |
| `GET /api/school/student-notes/counts`, `GET`/`POST /api/school/students/:id/notes`, `DELETE /api/school/student-notes/:noteId` | school, school_staff |
| `PATCH /api/school/students/:id/grade` | school, school_staff |
| `PATCH /api/school/pdf/:id/review` — `notes` required when rejecting (≤500) | school, school_staff |
| `GET /api/school/impact`, `GET`/`POST`/`DELETE /api/school/impact-recipients` | school, school_staff (recipients: main admin) |
| `GET /api/school/org-challenge` | the org's schools' students and advisers |
| `POST /api/school/handover` | school (password confirmed) |
| `GET /api/organization/schools/compare`, `GET /api/organization/impact`, `/api/organization/impact-recipients` | org |
| `GET`/`POST /api/organization/challenge`, `POST /challenge/:id/end` | org |
| `POST /api/organization/schools/:id/handover`, `POST /api/organization/handover` | org |
| `POST /api/organization/admin/:id/handover` | admin |
| `GET`/`POST /api/handover/:token` | public, rate-limited |
| `POST`/`GET /api/announcements/org`, `POST /org/:id/end` | org |
| `GET`/`POST /api/requirements/organization/templates`, `GET`/`PUT`/`DELETE .../templates/:id`, `PUT .../organization/schools/:schoolId/template` | org |
| `POST /api/requirements/certificate-sign` (start), `GET .../certificate-sign/:token/status` | school, org |
| `GET`/`POST /api/requirements/certificate-sign/:token` | public (one-time link, 15 minutes) |
| `GET`/`POST /api/shifts`, `DELETE /:id`, `POST /:id/skip` | student, volunteer |
| `GET`/`PATCH /api/interests/alerts`, `GET`/`POST /api/interests/alerts/unsubscribe/:token` | student / public two-step |
| `GET`/`PATCH /api/adviser-digest/preference`, `GET`/`POST /unsubscribe/:token` | school, school_staff / public two-step |
| `GET`/`POST /api/progress/impact-unsubscribe/:token` | public two-step |
| `POST /api/progress/internal/run-deadline`, `run-supervisor-reminders`, `run-impact-emails`; `POST /api/adviser-digest/internal/run`; `POST /api/interests/internal/run-alerts` | ⏱ |

## Outside the routers (inline in `server.js`)

| Method + path | Auth |
| --- | --- |
| `POST /api/send-reset-email`, `POST /api/auth/reset-password` | public, `emailLimiter` (20/hour) |
| `GET /api/recovery-status` | public — whether email is configured |
| `GET /api/dev-recovery-code` | public, **404 in production** |
| `POST /api/send-report` | public, `emailLimiter` |
| `POST /api/notify-supervisor`, `POST /api/verify-hours/link` | any user |
| `GET /api/verify-hours/:token`, `POST /api/verify-hours/:token/:action` | public — the token is the credential; approving requires a drawn signature |
