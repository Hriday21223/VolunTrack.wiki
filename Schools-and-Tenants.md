# Schools and Tenants

A **tenant** is a school or the organization that owns it. These features let a tenant set its own rules, look like its own product, keep its own files, and move students between schools.

## Requirements

`server/requirements.js`, `server/policy.js`, `server/routes/requirements.js`; editor `src/components/RequirementsSettings.jsx`.

A school — or its org — defines how its students must log hours. Five sections, stored as one JSONB `requirements` column on `schools` / `organizations`:

| Section | Controls |
| --- | --- |
| `logRules` | required fields (proof, supervisor, location, organization), minimum notes length, min/max hours per entry and per day, how far back an entry may be dated, and whether future dates are allowed |
| `customFields` | extra questions the school adds to the form; answers land in `logs.custom_fields` |
| `goals` | total hours, hours by grade, deadline, note |
| `signIn` | `ssoOnly` and `allowedEmailDomains` |
| `signatures` | see [Hours and Signatures](Hours-and-Signatures) |

- **Inheritance is per section, not per field.** A section missing from a school's JSON means "inherit": school → org → defaults, resolved by `resolvePolicy()`, which also reports where each section came from so the UI can say so.
- **Every default is fully permissive** — adding a rule changes nothing for a tenant that set nothing.
- `server/requirements.js` is pure and imported by the browser through the `@policy` alias, so the form and `POST`/`PATCH /api/logs` run **one** validator. Never fork it.
- `sanitizeCustomFieldValues()` stores only declared custom-field keys.
- `signIn.ssoOnly` is checked at login, after the password and only for students. `signIn.allowedEmailDomains` is checked when a student **joins** a school, never at login, so adding it later can't lock out the existing roster.
- Changes are audited as `requirements.changed`.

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

## Free club plan (v0.8.0)

`schools.plan` is `club` or `school`. A **club** is free for one adviser (plus one co-adviser) and up to 50 students, with every school feature. Anyone can register one at `/school/register` with no code, and it is never payment-locked. Every join path (code, transfer, invite, SSO) goes through `joinWithSeat()` in `server/plans.js`, which locks the school row so simultaneous joins can't pass 50. The admin moves a club to the paid `school` plan in Admin → Schools; the payment lock then applies, so invoice it first.

## Billing: join offer and referrals

- **Join offer** (`server/promo.js`, admin Settings tab): one discount at a time, e.g. "10% off your first month", shown only in the landing-page hero. The client sends `applyPromo: true`, never an amount; the server re-checks the current offer before billing. The discount is frozen onto the invoice. An offer can carry a `code` and a `maxRedemptions` cap, counted from non-void invoices carrying that code. The public endpoint never shows how many uses are left.
- **Referrals** (`server/routes/referral.js`, `src/components/ReferralCard.jsx`): every school and org gets a permanent `referral_code`. A new school that quotes one at registration creates a referral that goes `pending` → `earned` (the new school is invoiced) → `redeemed` (spent on the referrer's invoice). An invoice uses the join offer **or** one referral credit, never both. A bad code never blocks registration.

## Hour reports

`GET /api/school/reports/hours?from=&to=&approvedOnly=` returns every student in scope with their logs in the range, including students with no hours, for school, staff, org and admin.
