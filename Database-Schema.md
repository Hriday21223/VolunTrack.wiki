# Database Schema

`server/db.js` owns both the schema and the connection pool. There is **no migration tool** — the schema is created and evolved on boot.

## The migration convention

Tables are created with `CREATE TABLE IF NOT EXISTS`, and changes are additive `ALTER TABLE ... ADD COLUMN IF NOT EXISTS` statements run at startup. A few constraints are reconciled explicitly — the `users_role_check` role constraint is dropped and recreated on boot so the allowed role set stays in sync with the code.

Practical consequences:

- **Additive only.** Don't rename or drop a column in place; add the new one and backfill.
- Every migration runs on every boot, so each must be idempotent.
- The deployed database may be ahead of a branch you're on. Boot order is the only ordering guarantee.

## Tables

**Accounts and orgs**

| Table | Holds |
| --- | --- |
| `users` | all accounts; `role` constrained to the seven roles |
| `schools` | schools; `organization_id` links to an owning org |
| `organizations` | multi-school organizations |
| `school_invites`, `organization_invites` | pending invitations, redeemed by token |
| `parent_child_links` | parent ↔ student relationships |
| `tenant_domains` | custom domains mapped to a tenant |

**Hours and tasks**

| Table | Holds |
| --- | --- |
| `logs` | volunteer hour entries |
| `goals` | goal definitions |
| `supervisor_verifications` | the hour-verification workflow |
| `public_tasks`, `public_task_signups` | published volunteer opportunities, with attendance tracking |
| `pdf_uploads` | student-submitted PDFs and their review state |

**Communication**

| Table | Holds |
| --- | --- |
| `school_messages` | school → student messaging |
| `admin_notifications` | admin-originated notices |
| `contact_messages` | contact-form threads, including inbound webhook replies |
| `reviews` | moderation queue behind the public testimonials on `About.jsx` |
| `parent_digest_sends` | idempotency for the weekly digest, keyed `(parent_id, week_start)` |
| `status_subscribers`, `incidents` | the public status page |

**Billing and config**

| Table | Holds |
| --- | --- |
| `invoices`, `payment_events` | billing records and their history |
| `site_settings` | global settings, e.g. office hours |

**SSO**

| Table | Holds |
| --- | --- |
| `sso_connections` | per-school OIDC connections; client secrets encrypted via `server/secrets.js` |
| `sso_email_domains` | verified email domains routed to a connection |
| `sso_auth_states`, `sso_login_codes` | short-lived handshake state |

## Digest opt-out

Lives on `users`: `weekly_digest_opt_out` and `digest_unsub_token`.

## Query rules

**Parameterized queries only.** No string-concatenated SQL in `server/db.js` or any route handler — this is a standing rule from `SECURITY.md`, not a preference.

## Keeping the two layers compatible

The localStorage shape in `src/lib/storage.js` and the Postgres schema here must stay compatible for `src/lib/logSync.js` to work. Nothing enforces this — the project has no types and no tests. Check both sides whenever you touch sync.
