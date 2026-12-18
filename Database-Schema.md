# Database Schema

`server/db.js` owns both the schema and the connection pool. There is **no migration tool** — the schema is created and evolved on boot.

## The migration convention

Tables are created with `CREATE TABLE IF NOT EXISTS`, and changes are additive `ALTER TABLE ... ADD COLUMN IF NOT EXISTS` statements run at startup. A few constraints are reconciled explicitly — the `users_role_check` role constraint is dropped and recreated on boot so the allowed role set stays in sync with the code. Generated codes such as `account_code` and `referral_code` are backfilled on boot for older rows.

Practical consequences:

- **Additive only.** Don't rename or drop a column in place; add the new one and backfill.
- Every migration runs on every boot, so each must be idempotent.
- The deployed database may be ahead of a branch you're on. Boot order is the only ordering guarantee.

## Tables

**Accounts and orgs**

| Table | Holds |
| --- | --- |
| `users` | all accounts; `role` constrained to the seven roles. `password_hash` is nullable because SSO users have none; `mfa_required_at` is the TOTP enrolment deadline; `signup_platform` (`web`/`android`/`ios`) is where the account was self-registered, derived from the request `Origin` by `server/platform.js` and `NULL` for accounts nobody self-registered (school-added students, SSO accounts, anything older than v0.5.0) |
| `schools` | schools; `organization_id` links to an owning org. Also `requirements` (JSONB policy), `referral_code`, `brand_logo_url`, `brand_color`, `payment_status` |
| `organizations` | multi-school organizations, with the same `requirements`, referral and branding columns |
| `school_invites`, `organization_invites` | pending invitations, redeemed by token |
| `school_transfers` | a student's request to move schools, decided by the receiving school |
| `parent_child_links` | parent ↔ student relationships |
| `log_cheers` | a parent's "Proud of you" on one entry (v0.8.0): `(log_id, parent_id)` primary key, so it can't be sent twice |
| `school_grade_rollovers` | each "new school year" run (v0.7.0): `changes` JSONB of `{ userId, from, to }` so it can be undone within 14 days, `undone_at` |

**Hours and tasks**

| Table | Holds |
| --- | --- |
| `logs` | volunteer hour entries. `custom_fields` holds answers to school-defined fields; `proof_storage_id` + `proof_key` point at a file in the school's bucket; `import_source_id` + `import_attestation` track hours brought in from a signed transcript. Signature *flags* (`student_signed`, `supervisor_signed_in_person`, `form_submitted`) and the task organizer's `organizer_signature` — a student's or in-person supervisor's drawing never reaches the server |
| `goals` | goal definitions |
| `supervisor_verifications` | emailed-link verification: status, the supervisor's drawn signature, and `delivery` (`voluntrack` mailed it, or `student` sent it themselves) |
| `public_tasks`, `public_task_signups` | published volunteer opportunities, with attendance tracking |
| `public_task_reminder_sends` | idempotency for the daily task reminder email |
| `pdf_uploads` | student documents and their review state. New uploads hold a pointer (`storage_id`, `object_key`); `file_data` (base64) remains only for schools without a bucket |

**Reminders**

| Table | Holds |
| --- | --- |
| `reminders` | server copy of a user's reminders, synced from the client |
| `push_subscriptions` | Web Push endpoints per browser |
| `reminder_sends` | idempotency so one occurrence is pushed once |

**Security**

| Table | Holds |
| --- | --- |
| `passkeys` | WebAuthn credentials — public keys only |
| `email_otp_codes` | the live emailed sign-in code per account (`purpose` `login`/`enable`), bcrypt-hashed; `users.email_otp_enabled` turns the method on (v0.6.0) |
| `email_change_codes` | a pending email change per account: `new_email` plus a bcrypt-hashed code (v0.6.0) |
| `webauthn_challenges` | single-use challenges, deleted when checked, pass or fail |
| `audit_events` | append-only record of reads of student data. Only the retention prune may delete rows. Actor FKs are `ON DELETE SET NULL`, so `actor_role` and `actor_hash` survive account deletion |
| `sso_connections` | per-school OIDC connections; client secrets encrypted via `server/secrets.js` |
| `sso_email_domains` | verified email domains routed to a connection |
| `sso_auth_states`, `sso_login_codes` | short-lived handshake state |

**Tenants**

| Table | Holds |
| --- | --- |
| `tenant_domains` | custom domains claimed by a school or org, with verification and certificate status |
| `tenant_storage` | a school's or org's S3-compatible bucket config; credentials encrypted. Only `active` after a passing test round trip |

**Communication**

| Table | Holds |
| --- | --- |
| `school_messages` | school → student messaging |
| `admin_notifications` | admin-originated notices |
| `contact_messages` | contact-form threads, including inbound webhook replies and an optional `coupon_code` hint |
| `reviews` | moderation queue behind the public testimonials |
| `parent_digest_sends` | idempotency for the weekly digest, keyed `(parent_id, week_start)` |
| `monthly_progress_sends` | idempotency for the monthly progress email, keyed `(user_id, month)` (v0.7.0) |
| `status_subscribers`, `incidents` | the public status page |

**Billing and config**

| Table | Holds |
| --- | --- |
| `invoices` | billing records. `amount` is what is owed; `subtotal`, `discount_percent`, `discount_label` and `discount_code` are frozen on the row. `discount_code` is also the join offer's redemption ledger |
| `payment_events` | invoice and payment history |
| `referrals` | one row per referred customer: `pending` → `earned` → `redeemed`, with `percent_off` frozen |
| `referral_invite_sends` | who has been mailed the referral offer, so a second send skips them |
| `site_settings` | global settings: office hours, payment instructions, the `promo_offer`, Blueprint links |

## Tables added in v0.15.0 and v0.16.0

All made on boot with `CREATE TABLE IF NOT EXISTS`, like the rest.

### Accounts and security

| Table | Holds |
| --- | --- |
| `known_devices` | a hash of each device an account signed in from, its label, first/last seen and `signed_out_at` (*Where you're signed in*) |
| `signout_links` | one-time, hashed 7-day links in new-sign-in emails that sign out everywhere |
| `signup_codes` | the 6-digit sign-up email code (bcrypt), tries, and the lifecycle-email fields (`kind`, `language`, `nudge_ok`, `nudged_at`) |
| `registration_codes` | one-time codes a paid school or organization needs to register (SHA-256 hash + last four), with optional `trial_days` |
| `upgrade_codes` | one-time club upgrade codes (hashed), with optional `trial_days` |
| `event_codes` / `event_code_uses` | shared event codes (trial, discount, club upgrade) and who used them |
| `rate_limit_hits` | the small anti-guessing rate-limit counts that must survive a restart (hashed keys) |
| `user_blocks` | who blocked which organizer |
| `content_reports` | reports of volunteer tasks, for Admin → Reports |
| `family_leave_pins` | one-time codes a parent gives a child to leave the family link |
| `email_log` | every email sent: address, scrubbed subject, status, provider id; 30 days, never the body |

### Students, families and portfolios

| Table | Holds |
| --- | --- |
| `notifications` | bell notices for every account |
| `portfolios` | a student's public portfolio settings and slug |
| `kind_words_shown` | thank-you notes a student chose to show on their portfolio |
| `challenge_badges` | each finished personal challenge's badge, so it follows the student and shows on the portfolio |
| `school_badges` | badges a student earned from their school's challenges |
| `school_challenge_members` | who joined a school challenge (kept after it ends) |
| `school_spotlights` | volunteer of the month, one student per school per month |
| `school_student_invites` | a school's invite to a student added by email, accepted in Settings before the school sees anything |
| `family_weekly_goals` | a parent's weekly hours target for a child |
| `year_shares` | 30-day year-in-review share links (`/y/<slug>`) |
| `saved_tasks` | opportunities a student saved, and the one reminder they got |
| `paper_scan_daily` | paper-log photo scans per UTC day, for the site-wide cap |

### Volunteer tasks (event hosts)

| Table | Holds |
| --- | --- |
| `task_cohosts` | co-hosts of a task |
| `task_invites` | friends a student invited to a task (caps invites, checks `invitedBy`) |
| `task_questions` | public Q&A on a task (*Ask the organizer*) |
| `task_ratings` | volunteers' ratings of a task; the comment is shown only to its organizer, never with a name |
| `task_thanks` | the one thank-you message an organizer sent after a task |
| `organizer_follows` | who follows an organizer, throttled to one email per hour |
| `public_task_photos` | a task's photo (its random id is the cache key) |
| `public_task_email_signups` | sign-ups with only an email: hashed link, badge code; deleted 30 days after the event |
| `public_task_quick_codes` | walk-in quick check-in codes (hashed, 10 minutes, 5 tries) |
| `public_task_attendance_nudges` | which tasks were asked to mark attendance, so a cron run mails nobody twice |

### Schools, organizations and billing

| Table | Holds |
| --- | --- |
| `announcements` | admin and organization announcements: audiences, `send_at`, `show_until`, email counts |
| `school_chats` / `school_chat_messages` | messages between a student and their school (365 days) |
| `customer_coupons` | coupons for one named school or organization (hashed code, kind, used on which invoice) |
| `invoice_reminders` | each invoice reminder sent (invoice, stage, address, status) |
| `refund_requests` | refunds on cancellation; `lines` freezes how it was worked out |
| `api_progress_state` | each student's progress at the last daily check, so progress webhooks fire on a change |
| `api_removals` | records removed since a time, for changes-only API sync |

### VolunTrack's own events

| Table | Holds |
| --- | --- |
| `school_events` | our sessions for schools (`audience` schools or orgs): time, place, agenda, capacity, private join link and event code |
| `school_event_registrations` | sign-ups: hashed ticket and PIN, `confirmed` / `waitlisted`, check-in; deleted 90 days after the event |

### Help and feedback

| Table | Holds |
| --- | --- |
| `help_chats` / `help_chat_messages` | live help chats (visitor token hash, helper, rating) and their messages, pictures and team notes; 90 days |
| `help_answers` | help answers the team (or a school, `school_id`) taught the assistant |
| `help_feedback` | daily *Was this helpful?* counts per FAQ answer (365 days) |
| `feedback_items` | bugs and requests from Contact; public only after an admin approves their own wording |
| `contact_thread_state` | Inbox assignment and status (open / waiting / done) |
| `client_errors` | grouped app error reports (newest 300, no user id or IP) |
| `site_insights` | daily site-insight counts (clicks, scroll, AI visits) by page, country and browser; 90 days |
| `live_check_runs` | the last 200 live-site robot runs and their AI summary |

### Admin panel

| Table | Holds |
| --- | --- |
| `admin_invites` | one-time hashed links inviting a new admin |
| `admin_activity` | every non-GET request by an admin (method, path, status, never a body); 365 days |
| `admin_temp_access` | an area lent to a co-admin until a date |
| `admin_approvals` | co-admin requests waiting for the owner's OK (saved request + body hash) |
| `admin_return_tickets` | one-time tickets back to admin from a test account (sha256) |
| `admin_user_notes` | private admin notes about an account |
| `account_merges` | merged accounts and every row moved, so a merge can be undone |
| `admin_recent_views` | each admin's last 10 *Recently viewed* items |
| `admin_saved_replies` | shared Inbox replies |
| `admin_saved_filters` | named Schools / Organizations filters |
| `admin_customer_info` / `admin_customer_notes` | each customer's stage, last contact and private notes |
| `admin_bulk_emails` | bulk emails to customers and their sent/failed counts |
| `admin_tasks` | the team to-do list |
| `admin_chat_messages`, `admin_chat_reads`, `admin_chat_reactions`, `admin_chat_mentions`, `admin_chat_groups`, `admin_chat_group_members` | team chat: messages (replies, pins, pictures, soft deletes), last read per room, reactions, @mentions and groups |
| `admin_meetings` / `admin_meeting_attendees` | the admin calendar and who is in each meeting |
| `admin_roster_shifts` / `admin_roster_reminders` | help desk shifts and the reminders sent for them |
| `admin_leave_requests` | co-admin time off (half days allowed) |
| `admin_pay_rates`, `admin_shifts`, `admin_pay_payments`, `admin_checkin_codes` | co-admin pay: rates, checked-in shifts, payments recorded and emailed check-in codes |

## Columns added in v0.15.0 and v0.16.0 (main ones)

- `users`: `account_code` (`VT-USR-…`, from a trigger), `language`, `legal_version` / `legal_accepted_at`, `unlock_pin_hash`, `paused_at` / `paused_reason` / `paused_by`, `last_active_at` and the inactive-account fields (`inactive_warning_stage`, `inactive_deadline`, `inactive_at`, `reactivate_code_hash`), `parental_consent_status` and `parent_consent_reminders`, `setup_token_hash`, `test_login_pin_hash`, `admin_permissions`, `admin_away_at`, `help_desk_on`, `attention_email_opt_out`, `meeting_email_opt_out`, `posting_suspended_at`, `signup_platform`
- `schools` / `organizations`: `plan` (`club` | `school`), `requirements` (JSONB policy), `referral_code`, `trial_ends_at` / `had_trial_at`, `lock_reason`, `pay_together`, `invoice_reminders_off`, `price_per_school` (organizations), `event_code_id`
- `invoices`: `charges` (fees and tax), `period_start` / `period_end`, `pay_ahead` / `pay_ahead_batch`, claim fields (`claim_ref`, `claimed_at`, `claim_batch`, `claim_paid_on`, `claim_rejected_at`), `payment_pending_at`, `paid_via`, `card_session_id`, `discount_code`
- `logs`: `custom_fields`, `proof_storage_id` / `proof_key`, `import_source_id` / `import_attestation`
- `incidents.published` (automatic incidents start private)

## Tables added in v0.14.0

| Table | Holds |
| --- | --- |
| `public_task_jobs` | an event's jobs: name, spots, note |
| `wallet_cards` | Wallet cards people added (serial, which wallets, a fingerprint of what they show) so they update themselves |
| `wallet_apple_devices` | phones registered for Apple pass updates |
| `email_daily` | emails sent per UTC day, for the daily email budget |

## Columns added in v0.14.0

- `public_task_signups`: `job_id`, `walk_in`
- `public_tasks`: `everyone_job` (the note for everyone), `allow_walkins`
- `users.tours_seen`
- `contact_messages.language`

## Tables added in v0.13.0

| Table | Holds |
| --- | --- |
| `school_clubs`, `club_members`, `club_advisers` | clubs inside a school, their members and advisers |
| `club_assignments`, `club_assignment_entries` | a club's hour assignments and the entries students attached |
| `partner_signoff_links` | hashed one-per-partner links for partner sign-off (30 days) |
| `supervisor_inbox_links` | hashed links listing one supervisor email's waiting requests (30 days) |
| `user_social_logins`, `social_login_states`, `social_signup_tickets` | Google / Apple sign-in |

## Columns added in v0.13.0

- `public_task_signups`: `kiosk_pin_hash`, `kiosk_pin_fails`, `checkin_method` (`kiosk`, `paper`, …), `screen_code`, `screen_code_expires_at`
- `public_tasks`: `min_stay_minutes`, `checkout_pin_hash`, `checkout_pin_expires_at`, `series_id` (weekly series), `past_invited_at`
- `public_task_attendance_nudges.sign_reminder_sent_at`
- `users`: `free_times` (JSONB), `club_scoped`, `attendance_alerts_opt_out`, `legal_version`, `legal_accepted_at`
- `logs`: `parent_confirmed_name`, `parent_confirmed_at`, `parent_confirmed_by`
- `log_events.by_kind` also allows `partner`
- Requirements policy `logRules`: `autoApproveSignedInPerson`, `autoApproveMaxHours`; `goals.terms`

## Tables added in v0.12.0

| Table | Holds |
| --- | --- |
| `log_events` | approval history: one row each time an entry is approved, sent back, reset by an edit, added by the school or deleted, with who (`by_kind`, `by_user_id`/`by_name`) and the entry's activity, hours and date at that moment. Kept after the entry is deleted; deleted with the student |
| `emergency_contacts` | one per student: a name and phone a linked parent set (phone encrypted with `APP_ENCRYPTION_KEY` when set). Shown only on an event's check-in list from the day before to the day after |

## Columns added in v0.12.0

- `public_tasks.young_need_parent` (a parent must come with K–5 volunteers), `public_task_signups.parent_coming_name`
- `users.language` now also allows `vi` and `zh`

## Tables added in v0.11.0

| Table | Holds |
| --- | --- |
| `requirement_completions` | the first time a student met their school's requirement (one row per student per school) |
| `org_partners` | an organization's partner nonprofits |
| `push_devices` | app installs that turned on push (FCM or APNs token) |
| `roster_oauth_states`, `roster_connections`, `roster_sync_sections`, `roster_sync_members` | Google Classroom / Clever imports: consent state, encrypted refresh token, imported classes and their emails |
| `api_keys` | public API keys (prefix + hash only) |
| `webhook_endpoints`, `webhook_deliveries` | webhook addresses (encrypted secret) and each delivery attempt |

## Columns added in v0.11.0

- `logs.skills` (text array, private to the student)
- `users.push_prefs` (JSONB), `organizations.partners_as_places`
- `supervisor_verifications.supervisor_phone`, `texts_sent`
- `public_task_attendance_nudges.rating_prompt_sent_at`

## Tables added in v0.10.0

| Table | Holds |
| --- | --- |
| `public_task_shifts` | an event's shifts: label, `HH:MM` start and end, spots, order. `public_tasks.slots_total` is kept equal to their sum |
| `reference_requests` | a reference a student asked for: the writer's name and email, place, note, hashed one-time token (30 days), then `pending` → `written` \| `declined`, the text, title, relationship, `public_ok` and `on_portfolio` |

## Columns added in v0.10.0

- `public_task_signups.shift_id` (FK, `ON DELETE SET NULL`)
- `public_task_signups.badge_code` — the volunteer badge's random code (unique when set)
- `public_tasks.waiver_text`; `public_task_signups.waiver_name`, `waiver_at`, `waiver_version` (first 16 hex of the text's sha256), `waiver_minor`, `waiver_parent_name`, `waiver_parent_email`, `waiver_parent_token` (hashed, cleared on use), `waiver_parent_at`
- `logs.review_note` — an adviser's reason when the school sends hours back

## Tables added in v0.9.0

| Table | Holds |
| --- | --- |
| `school_email_invites` | each address a school emailed a class invite to, `(school_id, email)`, so it isn't emailed again within 7 days |
| `school_roster_entries` | a roster's name and grade per `(school_id, email)` until that student joins; expires after 180 days |
| `adviser_digest_sends`, `deadline_reminder_sends`, `task_alert_sends`, `impact_report_sends` | one row per email already sent, claimed before sending so a re-run mails nobody twice |
| `school_challenges` | a school's group challenge (one running, by a partial unique index) |
| `org_challenges` | an organization's school vs school challenge (one at a time) |
| `certificate_sign_requests` | one-time phone-signing links for a certificate signature (hashed token, 15 minutes) |
| `account_handover_invites` | a pending handover of a school's or org's main account (hashed token, 7 days) |
| `student_notes` | advisers' private notes on a student, per school |
| `regular_shifts` | a student's or volunteer's weekly shifts (up to 10) and the dates they skipped |
| `impact_report_recipients` | up to 5 addresses per school/org for the monthly impact email, each with its own unsubscribe token |
| `requirement_templates` | an organization's named rule sets |

## Columns added in v0.9.0

- `users.adviser_digest_opt_out`, `users.task_alerts_opt_in` (default off)
- `supervisor_verifications.reminders_sent`, `last_reminded_at`
- `announcements.organization_id`, `public_tasks.organization_id` — posted by an organization to its schools
- `schools.requirement_template_id` (FK, `ON DELETE SET NULL`)

## Columns added in v0.8.0

- `schools.plan` — `club` (free, up to 50 students, never payment-locked) or `school` (paid; the default for existing schools)
- `logs.reflection` — the student's private "What did you learn?"

## Columns added in v0.7.0

- `users.monthly_progress_opt_out` — the student's switch for the monthly progress email
- `users.leaderboard_opt_in` (default off) and `schools.leaderboard_enabled` (default on) — the school leaderboard
- `users.invite_code` (unique, made on first use) and `users.invited_by` (FK to `users`, `ON DELETE SET NULL`, indexed) — invite a friend

## Digest opt-out

Lives on `users`: `weekly_digest_opt_out` and `digest_unsub_token`.

## Query rules

**Parameterized queries only.** No string-concatenated SQL in `server/db.js` or any route handler — this is a standing rule from `SECURITY.md`, not a preference.

## Keeping the two layers compatible

The localStorage shape in `src/lib/storage.js` and the Postgres schema here must stay compatible for `src/lib/logSync.js` to work. Nothing enforces this — the project has no types and no tests. Check both sides whenever you touch sync.
