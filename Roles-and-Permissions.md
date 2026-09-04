# Roles and Permissions

Seven roles gate routes and dashboards. The authoritative list is the `users_role_check` constraint in `server/db.js`:

```sql
CHECK (role IN ('admin','school','school_staff','student','volunteer','parent','org'))
```

## The roles

| Role | Who it is | Can do |
| --- | --- | --- |
| `student` | a student tracking hours toward a school requirement | log hours, upload proof PDFs, sign up for public tasks, generate a child link code for a parent |
| `volunteer` | a community volunteer, not tied to a school | log hours, sign up for public tasks |
| `parent` | linked to one or more student accounts | view children's progress, receive the weekly digest, unlink a child |
| `school` | the school's owning account | manage students and staff, create staff accounts, review PDF uploads, verify hours, post public tasks, message students, submit payment confirmation |
| `school_staff` | a teacher or coordinator at that school | same as `school` minus staff management and payment |
| `org` | an organization owning multiple schools | invite schools, list its schools, view invoices |
| `admin` | cross-cutting operator | approve schools and orgs, set pricing/due dates/payment status, issue invoices, moderate reviews, reply to contact threads, manage status-page incidents and office hours |

## How entities relate

- `organizations` own many `schools` via `schools.organization_id`. An `org` account manages its schools' invites.
- `school` and `school_staff` accounts manage their own students and staff.
- `parent` accounts link to student accounts through `parent_child_links`. The flow is student-initiated: the student generates a code (`GET`/`POST /api/parent/child-link-code`) and the parent redeems it (`POST /api/parent/link`).
- `admin` cuts across everything.

## Where gating lives

Per route, via `requireAuth(...roles)` from `server/auth.js`. Some representative gates:

```js
requireAuth()                              // any authenticated user
requireAuth('admin')                       // admin-only
requireAuth('school', 'school_staff')      // school-side staff
requireAuth('school')                      // school owner only — e.g. staff creation, payment
requireAuth('org')                         // organization-only
requireAuth('parent')                      // parent-only
requireAuth('student')                     // student-only — e.g. child link codes
requireAuth('school', 'school_staff', 'org', 'admin')  // SSO connection management
```

A handful of routes are deliberately public and unauthenticated: registration, invite lookup by token, `GET /api/school/info`, `GET /api/reviews/public`, `GET /api/status/health`, incident listing, status subscription, and the two-step digest unsubscribe. Several of those public **write** endpoints are additionally guarded by `verifyTurnstile()`.

## Notes on hour verification

Hour verification (`supervisor_verifications`, `POST /api/school/students/:studentId/logs/:logId/verify`) has some hard-won rules baked in:

- A supervisor's **rejection is final** — an organizer cannot approve over it.
- A stale supervisor link cannot overwrite an organizer's decision.
- Organizer-logged task hours are marked approved on creation.
