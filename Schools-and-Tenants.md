# Schools and Tenants

A **tenant** is a school or the organization that owns it. These features let a tenant set its own rules, look like its own product, keep its own files, and move students between schools.

## Requirements

`server/requirements.js`, `server/policy.js`, `server/routes/requirements.js`; editor `src/components/RequirementsSettings.jsx`.

A school — or its org — defines how its students must log hours. The sections below are stored as one JSONB `requirements` column on `schools` / `organizations` (and on `requirement_templates`, see below):

| Section | Controls |
| --- | --- |
| `logRules` | required fields (proof, supervisor, location, organization), minimum notes length, min/max hours per entry and per day, how far back an entry may be dated, whether future dates are allowed, `lockedBefore` (v0.9.0), and `approvedPlaces` (v0.10.0) |
| `customFields` | extra questions the school adds to the form; answers land in `logs.custom_fields` |
| `goals` | total hours, hours by grade, deadline, note; `byCategory` and `grades` (v0.9.0) |
| `awards` | award levels (v0.9.0) |
| `certificates` | who signs the certificates (v0.9.0) |
| `signIn` | `ssoOnly` and `allowedEmailDomains` |
| `signatures` | see [Hours and Signatures](Hours-and-Signatures) |

- **Inheritance is per section, not per field.** A section missing from a school's JSON means "inherit": school → org → defaults, resolved by `resolvePolicy()`, which also reports where each section came from so the UI can say so.
- **Every default is fully permissive** — adding a rule changes nothing for a tenant that set nothing.
- `server/requirements.js` is pure and imported by the browser through the `@policy` alias, so the form and `POST`/`PATCH /api/logs` run **one** validator. Never fork it.
- `sanitizeCustomFieldValues()` stores only declared custom-field keys.
- `signIn.ssoOnly` is checked at login, after the password and only for students. `signIn.allowedEmailDomains` is checked when a student **joins** a school, never at login, so adding it later can't lock out the existing roster.
- Changes are audited as `requirements.changed`.

### Added in v0.9.0

- **Lock date** — `logRules.lockedBefore` (YYYY-MM-DD). `isLockedDate()` / `lockedMessage()`: a new or moved entry can't be dated before it, and `PATCH`/`DELETE /api/logs/:id` refuse a locked entry (`403`, `locked: true`). The app checks first too, since edits happen on the device before syncing. Advisers can still add hours.
- **Minimum hours by type** — `goals.byCategory` (`{ "Education & Tutoring": 10 }`, matched to a log's category case-insensitively). `requirementShortfall()` returns `{ target, remaining, categories }`; `remaining` is the larger of the total shortfall and the types' shortfalls added up, so everything built on `schoolProgress()` (behind, certificates, reminders, the adviser email, compare schools) treats a student short on a type as not done.
- **Grades at your school** — `goals.grades` (e.g. `['10','11','12']`; empty means any). `POST /api/school/join` answers `400 { needsGrade, grades, schoolName }` when the student's grade isn't one of them and takes `grade` on the retry; advisers can set a grade from the Student list (`PATCH /api/school/students/:id/grade`, audited). *New school year* moves the top grade to *Moved on*, or *Graduated* for 12th.
- **Award levels** — `awards.levels` (`[{ name, hours }]`, up to 6). `awardFor(policy, hours)` gives the level reached and the next one. Shown on the student Dashboard, in the progress list, and printed on certificates.
- **Certificate signer** — `certificates`: `signStyle` (`typed` | `drawn` with a PNG | `blank`), `signerName`, `signerTitle`, `title`, `note`. A drawing can be made on a phone: a QR code opens `/sign-certificate/:token` (one-time, 15 minutes, hashed in `certificate_sign_requests`), and nothing is saved until the admin presses Save.
- **Templates** — an organization keeps up to 10 named rule sets (`requirement_templates`) and assigns each school at most one (`schools.requirement_template_id`). `resolvePolicy()` reads school → template → org defaults → built-in defaults, with source `'template'`. Deleting a template returns its schools to the org defaults.

## Custom domains

A school can serve VolunTrack on its own hostname, e.g. `volunteer.school.edu`, using Cloudflare for SaaS (`server/cloudflare.js`, `server/routes/tenant.js`, School dashboard → **Domain** tab).

1. The school claims a hostname and gets DNS instructions: a **TXT** record proving ownership and a **CNAME** to `TENANT_CNAME_TARGET`.
2. **Verify DNS** checks the TXT record, then asks Cloudflare for a certificate. Status goes `verifying` → `active`.
3. Once active, `GET /api/tenant/by-host` resolves the hostname to its tenant and branding, and CORS admits it.

Only a **verified** claim is exclusive — an unverified claim can't lock the real owner out of their own domain (#226).

> **Not live yet.** Issuing certificates needs `getvoluntrack.com` (or another owned domain) on Cloudflare plus `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ZONE_ID` and `TENANT_CNAME_TARGET` on Render. Tracked in issue #227. Without them a school can claim and verify a domain, but it never goes live, and the dashboard says so.

## Branding

Each school or org can set a logo (`brand_logo_url`, must be https) and an accent colour (`brand_color`, hex) via `GET`/`PUT /api/tenant/branding`. Only `school` and `org` can write them. On a tenant's domain, the login page shows the logo and name and uses the accent colour for decoration only — never a button or body text, so contrast stays safe.

## Storage buckets

`server/routes/storage.js`, `server/storage/s3.js`.

A school or org can attach its own S3-compatible bucket (`tenant_storage`). Proof files and documents then upload **straight from the student's browser to the school's bucket** — VolunTrack stores a pointer, never the file, so it doesn't hold minors' documents.

- Credentials are encrypted with `APP_ENCRYPTION_KEY`; without it these endpoints return 503.
- A config only becomes `active` after `POST /api/storage/test` does a real put/get/delete round trip.
- `server/storage/s3.js` is a hand-rolled SigV4 presigner (no AWS SDK), checked against AWS's published test vector. Re-check it against that vector if you touch the signing math.
- `assertSafeEndpoint()` guards against SSRF on the tenant-supplied endpoint: https only, no IP literals, no internal names.
- The server picks the object key under `students/<userId>/` and signs the declared size. `keyBelongsTo()` re-checks any key a log claims — never trust a caller-supplied key.
- `logs.proof_storage_id` is recorded per file, so a transfer or bucket change can't orphan old proof.
- `GET /api/storage/download-url/:logId` is audited, because the URL works for whoever holds it.
- Older base64 documents in `pdf_uploads.file_data` can be moved into the bucket by the admin drain (`/api/school/admin/drain-pdf-uploads`). Once a school has a bucket, new base64 uploads are refused.

## Starter kit and join links

The Students tab's **Starter kit** (`SchoolStarterKit`, v0.7.0) gives an adviser:
- the school's join link, `/join/<school code>`, and its QR code (copy / download)
- a printable one-page flyer at `/school/flyer?lang=en|es`
- an email / Google Classroom announcement and a short message, in English or Spanish
- a setup checklist

`/join/<code>` (public) looks the code up with `GET /api/school/info?pin=`:
- **signed out:** create an account with the code filled in (`/register?school=<code>`; Welcome links it), or sign in and return
- **signed-in student:** joins in one tap (a transfer if already at a school)

School codes are lowercase letters then 3–5 digits. The public adviser page is `/for-schools`; its buttons open the Contact form on the partnership topic (`/contact?topic=school`).

## New school year

`GET`/`POST /api/school/grade-rollover` (school admin, v0.7.0) moves every student from Kindergarten–12th up one grade; 12th becomes Graduated. It leaves Year/Yr labels, College, Graduated and blank grades alone. The preview shows each move and its count. A second run in the same school year needs `force`. `POST /grade-rollover/:id/undo` puts the grades back within 14 days, except for students whose grade changed since. Audit events: `roster.grades_advanced`, `roster.grades_advance_undone`.

## Leaderboard

An opt-in top 10 of one school by **approved** hours, this month or this school year (from Aug 1), on the student dashboard (v0.7.0). Only students at the same school see it, and a student appears only after opting in. It shows first name and last initial; under-13 and pending-consent accounts never appear. A school admin can turn it off (`schools.leaderboard_enabled`).

## Transfers between schools

A student already at a school can request a move to another by entering its code. The **receiving** school accepts or declines (`GET /api/school/transfers`, `POST /api/school/transfers/:id/decide`). Accepting is the only thing that changes the student's `school_id`; logs, verifications and proof pointers stay with the account. The student can see or cancel a pending request at `/api/school/transfer/mine`.

## Signed transcripts

`server/transcript.js`, `server/routes/transcript.js`, public page `/verify-transcript`.

A student or volunteer exports their server-side hours as a JSON document **signed with Ed25519** (`TRANSCRIPT_SIGNING_KEY`).

- The signature covers the RFC 8785 canonical form of the whole document minus `signature`. New fields are signed automatically, but a value that isn't JSON-canonicalizable (a `Date`, `undefined` in an array, a non-finite number) throws — convert first.
- `key_id` is derived from the public key. Rotated keys go in `TRANSCRIPT_RETIRED_PUBLIC_KEYS` so old transcripts keep verifying.
- Anyone can verify a transcript at `/verify-transcript` (`POST /api/transcript/verify`).
- **Import** requires the transcript's email hash to match the caller, carries over only final decisions (pending becomes none), and dedupes on `logs.import_source_id` so overlapping transcripts can't double-count hours.
- Proof files are never in a transcript — only whether one exists and who keeps it.

## Class invites and rosters (v0.9.0)

**Invite a whole class** (Students → Add, `POST /api/school/invite-class`): paste emails or pick a roster CSV. A student account without a school gets an in-app invite to accept; an address with no account is emailed the `/join/<code>` link; nobody is linked without accepting. 200 per request, 500 emails per school per day, and the same address is emailed again only after 7 days (`school_email_invites`).

A CSV with a header row also gives **names and grades** (`src/lib/rosterCsv.js` reads Email, Name or First/Last name, and Grade columns, and previews them). The invite greets the student by first name. `server/roster.js` keeps the name and the grade (normalized, and only if the school offers it) in `school_roster_entries` until the student joins by code, accepts the invite, or is accepted as a transfer; then `applyRosterGrade()` sets their grade, skipping the grade picker, and deletes the row. Rows nobody used expire after 180 days.

## Advisers' tools (v0.9.0)

- **Log hours for a group** (`POST /api/school/group-hours`): the same approved hours for every ticked student, skipping anyone who already has that date and activity.
- **Group challenge** (`/api/school/challenge`): one shared hour goal at a time, shown to students as a single progress bar. Only counts leave the server.
- **Adviser notes** (`/api/school/students/:id/notes`): private notes on a student, per school, never shown to the student, a parent, an org or another school. Reads, adds and deletes are audited.
- **Weekly adviser email** (Mondays): documents waiting, transfer requests, students behind, and hours logged this week. Counts only. Opt out in Settings.
- **Deadline reminders**: 30, 14 and 3 days before the requirement deadline, each student still short gets a bell and an email.
- **Print certificates for everyone who finished**, from the progress list.
- **Report feedback**: rejecting a report a student sent needs a reason. The student gets a bell and an email, and sees each report's status and the school's note on Reports → *Sent to your school*.

## Organizations (v0.9.0)

- **Compare schools** (`GET /api/organization/schools/compare`): students, active students, hours this school year, and how many met their requirement. Counts only.
- **Announcements** to its schools' admins and/or students (`/api/announcements/org`), five a day.
- **Events** for all its schools: an org can post tasks from My Tasks; its schools' students get a bell and see *For your school*.
- **School vs school challenge** (`/api/organization/challenge`): ranks its schools by total hours or hours per student.
- **Impact report** (`server/impact.js`): hours, their value ($36.14 an hour, Independent Sector's 2026 figure), causes, months and places, for the school year or all time. Schools and orgs get counts only, and a place is listed only once two or more students served there. A school or org can email it monthly to up to 5 addresses.

## Handing over an account (v0.9.0)

A new principal or director takes over a school's or organization's main account with an invite (`server/handover.js`, page `/handover?token=`). It can be started by the school's main admin, by the org that owns the school, by the org itself, or by a VolunTrack admin for an org. The link works once and lasts 7 days. Accepting makes the new person the main account, keeps the old school admin as a co-admin (an old org login is detached), moves the certificate signer if it was the old admin, and signs the old account out everywhere.

## Free club plan (v0.8.0)

`schools.plan` is `club` or `school`. A **club** is free for one adviser (plus one co-adviser) and up to 50 students, with every school feature. Anyone can register one at `/school/register` with no code, and it is never payment-locked. Every join path (code, transfer, invite, SSO) goes through `joinWithSeat()` in `server/plans.js`, which locks the school row so simultaneous joins can't pass 50. The admin moves a club to the paid `school` plan in Admin → Schools; the payment lock then applies, so invoice it first.

## Billing: join offer and referrals

- **Join offer** (`server/promo.js`, admin Settings tab): one discount at a time, e.g. "10% off your first month", shown only in the landing-page hero. The client sends `applyPromo: true`, never an amount; the server re-checks the current offer before billing. The discount is frozen onto the invoice. An offer can carry a `code` and a `maxRedemptions` cap, counted from non-void invoices carrying that code. The public endpoint never shows how many uses are left.
- **Referrals** (`server/routes/referral.js`, `src/components/ReferralCard.jsx`): every school and org gets a permanent `referral_code`. A new school that quotes one at registration creates a referral that goes `pending` → `earned` (the new school is invoiced) → `redeemed` (spent on the referrer's invoice). An invoice uses the join offer **or** one referral credit, never both. A bad code never blocks registration.

## Hour reports

`GET /api/school/reports/hours?from=&to=&approvedOnly=` returns every student in scope with their logs in the range, including students with no hours, for school, staff, org and admin.
