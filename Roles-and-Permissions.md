# Roles and Permissions

Seven roles gate routes and dashboards. The authoritative list is the `users_role_check` constraint in `server/db.js`:

```sql
CHECK (role IN ('admin','school','school_staff','student','volunteer','parent','org'))
```

## The roles

| Role | Who it is | Can do |
| --- | --- | --- |
| `student` | a student tracking hours toward a school requirement | log hours under the school's rules, upload proof, sign up for public tasks, join a school by code or request a transfer, export and import a signed transcript, generate a link code for a parent |
| `volunteer` | a community volunteer, not tied to a school | log hours, sign up for public tasks, export and import a signed transcript |
| `parent` | linked to one or more student accounts | view children's progress, receive or opt out of the weekly digest, unlink a child |
| `school` | the school's owning account | everything `school_staff` can do, plus: create and remove staff, set requirements, change the school code, set branding, attach a storage bucket, submit payment |
| `school_staff` | a teacher or coordinator at that school | manage students, accept or decline transfers, review uploads, verify hours, post public tasks, message students, run hour reports, manage SSO and custom domains |
| `org` | an organization owning multiple schools | invite schools, list its schools, set org-wide requirements, branding, SSO, domains and storage, view invoices and referrals |
| `admin` | cross-cutting operator | approve schools and orgs; set pricing, due dates and payment status; issue invoices; manage the join offer and referrals; moderate reviews; reply to contact threads; manage status-page incidents, office hours, payment instructions and Blueprint links; see sign-up counts on the Users tab; read the audit trail |

**Two-factor is required** for `admin`, `school`, `school_staff` and `org` (`MFA_REQUIRED_ROLES` in `server/auth.js`). SSO accounts are exempt, since their school's identity provider owns MFA. See [Sign-in and Security](Sign-in-and-Security).

## How entities relate

- `organizations` own many `schools` via `schools.organization_id`. An `org` account manages its schools' invites, and its requirements are inherited by schools that don't override them.
- `school` and `school_staff` accounts manage their own students and staff.
- Only `student` accounts join a school by code (`POST /api/school/join`). A student already at a school can request a transfer; only the **receiving** school accepting it moves `school_id`, and the student's logs travel with the account.
- `parent` accounts link to students through `parent_child_links`. The flow is student-initiated: the student generates a code (`GET`/`POST /api/parent/child-link-code`) and the parent redeems it (`POST /api/parent/link`).
- `admin` cuts across everything.

## Where gating lives

Per route, via `requireAuth(...roles)` from `server/auth.js`. Some representative gates:

```js
requireAuth()                              // any authenticated user
requireAuth('admin')                       // admin-only
requireAuth('school', 'school_staff')      // school-side staff
requireAuth('school')                      // school owner only — staff, requirements, payment
requireAuth('school', 'org')               // branding writes, storage bucket config
requireAuth('student', 'volunteer')        // transcript export and import
requireAuth('school', 'school_staff', 'org', 'admin')  // SSO connections, custom domains, audit trail, hour reports
```

School-side management routes add **`requirePaidSchool`**, which returns 403 until the school's `payment_status` is `paid`. It reads the status fresh from the database, so a payment change takes effect immediately.

Public, unauthenticated routes include: registration, sign-in and second-step challenges, invite lookup by token, `GET /api/school/info`, `GET /api/reviews/public`, `GET /api/settings/office-hours` and `/promo`, `GET /api/status/ping`, `/health` and `/incidents`, status subscription, `GET /api/tenant/by-host`, `GET /api/transcript/keys` and `POST /verify`, the supervisor verification link, and the two-step digest unsubscribe. Several public **write** endpoints also run `verifyTurnstile()`.

Scheduled endpoints under `/internal/` are gated by an `x-cron-key` header matched against `CRON_SECRET`, not by a role.

## Hour verification

See [Hours and Signatures](Hours-and-Signatures) for the full flow. The rules that matter for permissions:

- A supervisor's **rejection is final** — an organizer cannot approve over it.
- A stale supervisor link cannot overwrite an organizer's decision.
- A student signed in as themselves cannot approve their own hours, even holding the link.
- Organizer-logged task hours are marked approved on creation.

## Added in v0.10.0

- **Hours to check**: `school` and `school_staff` can approve or send back unconfirmed hours of students at their own school only.
- **References**: only the student who asked reads what was written, and only they see the writer's email. A reference reaches the public portfolio only if the writer allowed it *and* the student chose to show it.
- **Waivers**: a parent agrees through a one-time emailed link, with no account. For an under-13, the waiver rides the existing parent OK on the Family dashboard.
- **Volunteer badge**: anyone who scans it sees only the volunteer's first name and last initial, the event and whether they've checked in.

## Added in v0.9.0

- **Organizations** can post events from My Tasks (`/my-tasks`, `/attendance`) like any organizer.
- **Main account handover**: a school's main admin (or its org) can hand the `school` role to a new person, who may already be a co-admin; the old admin becomes `school_staff`. An org's role passes to a new login the same way, and the old login loses its `organization_id`. See [Schools and Tenants](Schools-and-Tenants#handing-over-an-account-v090).
- **Adviser notes** are readable only by `school` and `school_staff` at the student's own school.
- Dashboard tabs have their own addresses: `/school/dashboard/:tab?/:sub?` and `/organization/dashboard/:tab?`, so emails link straight to a tab.
