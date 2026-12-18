# Sign-in and Security

## Ways to sign in

| Method | Who | Where |
| --- | --- | --- |
| Email + password | everyone | `POST /api/auth/login` 🛡️ |
| Sync PIN | a user moving to another device | `POST /api/auth/sync-login` 🛡️ — a 5-digit PIN with no email, so it is guarded by Turnstile too, including its QR-scan paths on `SyncLogin.jsx` |
| School SSO (OIDC) | students at a school that set it up | `/api/auth/sso/*` |

After a correct password, the login may ask for a **second step** instead of returning a token:

- `requiresTotp: true`, a `tempToken`, and `methods` (`totp`, `passkey`, `email`). `requiresTotp` stays true for any second factor so older clients still stop at a 2FA step.
- `requiresMfaEnrollment: true` and an `enrollmentToken` — the account must set up TOTP before it gets a session (see below).

## Required two-factor (TOTP)

`admin`, `school`, `school_staff` and `org` accounts must use TOTP (`MFA_REQUIRED_ROLES` in `server/auth.js`).

- `users.mfa_required_at` is a **deadline**, not a flag. Existing accounts got a grace window (`MFA_GRACE_DAYS`, default 21) so nobody was locked out on deploy.
- During the window, login succeeds and returns `mfaEnrollmentDue`, so the client can remind them.
- After it, login returns only an enrolment token that opens the two enrolment routes (`/totp/setup`, `/totp/verify-setup`) and nothing else.
- **SSO accounts are exempt** — they have no VolunTrack password, and MFA belongs to their school's identity provider.
- Backup codes recover a lost authenticator via `POST /api/auth/totp/backup-recovery`.

## Two-step sign-in by email (v0.6.0)

An easier second step for **students, volunteers and parents**: a 6-digit code emailed after the password. Turned on in Settings (a code to the account's address proves the inbox first); turning it off needs the password.

- Login lists `email` in `methods` when `users.email_otp_enabled` is set. `POST /api/auth/email-otp/send` and `/email-otp/challenge` take the `tempToken`. The sign-in screen sends a code on its own when email is the only method, and offers **Email me a code instead** next to TOTP/passkey.
- Codes are bcrypt-hashed in `email_otp_codes` (one per account, `purpose` `login`|`enable`): 10 minutes, 5 tries, one send a minute, single use.
- **Never for `MFA_REQUIRED_ROLES` or SSO.** `emailOtpAllowed()` in `server/routes/auth.js` keeps `email` out of their methods and refuses every email-otp route, so it can't stand in for the TOTP/passkey those roles need. Password reset already goes through email, so for those accounts it would add little.

## Changing the email address (v0.6.0)

Settings → **Email address**: new address + password → a 6-digit code to the **new** address (`POST /api/auth/email-change/start`, `/confirm`; codes in `email_change_codes`, same limits as sign-up codes). Confirming updates `users.email`, records `account.email_changed` in the audit log, ends other sessions (like a password change) and emails the **old** address a heads-up. SSO accounts get their address from their school, so they can't change it here.

## Passkeys

A passkey is a **second factor**, not passwordless sign-in. It stands where a TOTP code does.

- Register, list and remove at `/api/auth/passkey` (removing needs the password, like turning TOTP off). UI: `src/components/PasskeySettings.jsx`.
- Only public keys are stored (`passkeys`). Challenges live in `webauthn_challenges` and are **deleted when checked, pass or fail** — passkeys often report a signature counter of 0, so the counter can't catch a replay.
- Passkeys are bound to `WEBAUTHN_RP_ID` (default: `FRONTEND_URL`'s host, currently the vercel.app domain) **for life**. Moving the site to a new domain strands every passkey; users fall back to password + TOTP and add a new one.
- The apps can't own passkeys from `https://localhost` / `capacitor://localhost`, so they use `@capgo/capacitor-passkey` with the site's origin. That needs `/.well-known/apple-app-site-association` (`APPLE_TEAM_ID`) and `/.well-known/assetlinks.json` (`ANDROID_CERT_SHA256`), generated at `prebuild` by `scripts/generate-well-known.mjs`. Android reports the app's signing key as the origin, so the backend needs `ANDROID_CERT_SHA256` too.

## Away lock and unlock PIN (v0.15.0+)

When every VolunTrack tab has been hidden for 3 minutes, `src/components/AwayLock.jsx` covers the app until the person signs in again: password, then their second step (`POST /api/auth/reauth`). The lock is shared across tabs through localStorage (`voluntrack:last-active`, `voluntrack:away-locked`) and the page underneath keeps its state. Five wrong tries sign the account out. It is a screen lock; the session token stays valid underneath.

- **Unlock PIN** (Settings): a 4–8 digit PIN (`users.unlock_pin_hash`, bcrypt) opens the lock on its own through `POST /api/auth/reauth/pin`, sharing the same five-try limit. The main admin can remove a forgotten PIN (Admin → Admin team).
- **Authenticator or passkey alone**: accounts that have one can unlock with just that (`/api/auth/reauth/second-step`). Never an emailed code, since whoever is at the computer may have the inbox open.
- Accounts with no password (Google, Apple, school SSO) sign in again instead.
- In the phone apps, a *Keep me signed in* session is already relocked by the app lock, so the away lock steps aside there.

## Devices and security emails (v0.15.0+)

- Sign-in and sign-up requests send `X-Device-Id` (a random id kept on the device). `noteSignIn()` stores a hash of it in `known_devices`. The first sign-in from a new device emails the account, with a one-time link to sign out everywhere.
- **Where you're signed in** (Settings): devices from the last 60 days, each of which can be signed out (`POST /api/auth/me/devices/:id/sign-out`). Session tokens carry the device key as `dk`; every route that issues a session uses `signToken(user, { extra: sessionClaims(req, user.id) })`.
- Changing or resetting the password, turning off two-step sign-in, or adding a passkey emails the account (`noteSecurityChange()`).
- *Sign out of all other devices* and *Download my data* (`GET /api/auth/me/export`) are in Settings.
- Accounts unused for 18 months become inactive after two warning emails; only our team or the student's school makes one active again, with a PIN the person reads out from their email.

## App lock (apps only)

*Keep me signed in* stores the session in the iOS Keychain / Android Keystore via `@capgo/capacitor-native-biometric`. `src/components/AppLock.jsx` restores it only after Face ID, fingerprint or the device passcode — before `AuthProvider` mounts — and re-locks after **one minute** in the background. If the box was not ticked, the session is dropped at next launch.

## School SSO

A school configures an OIDC connection to its own identity provider (Google Workspace, Microsoft Entra, or generic OIDC) from the Sign-in tab of the School dashboard.

- The login page routes by email domain (`GET /api/auth/sso/discover`).
- The callback hands the browser a single-use, 60-second code; `POST /api/auth/sso/exchange` trades it for the normal app JWT. Nothing after login is SSO-aware.
- Client secrets are encrypted with `APP_ENCRYPTION_KEY`.
- A connection may only create accounts for a domain it has proven it controls (Google's `hd` or Entra's `tid` claim, or a DNS TXT record for generic OIDC). Enabling requires a passing test round trip plus a verified domain.
- A school can require SSO for its students (`signIn.ssoOnly`). It is checked **after** the password, so it can't reveal which addresses belong to a school, and **only for students**, so school admins can't lock themselves out.

## Bot protection — Turnstile

`verifyTurnstile()` guards registration, the contact form, password login, and sync-PIN login. It is a no-op unless both `TURNSTILE_SECRET_KEY` and `VITE_TURNSTILE_SITE_KEY` are set. The app origins are allowed as Turnstile widget hostnames, so the CAPTCHA works inside the apps. When you add the check to an endpoint, add the widget to its form in the same change.

The widget (`src/components/Turnstile.jsx`) renders with `size: 'flexible'`, so it fills the width of whatever form it sits in rather than Cloudflare's fixed 300px (since v0.4.1).

## Audit trail

`audit_events` is an append-only record of **access** to student data, not just changes (`server/audit.js`).

- Call `recordAudit(req, {...})` and **do not await it** — a failed audit insert logs loudly but never turns a legitimate read into a 500.
- Actions come from the closed `AUDIT` set, so a typo can't invent a category nobody queries.
- Never put a credential in `meta` — including a presigned URL, which is itself a live grant.
- Only the retention prune deletes rows, by age alone (`AUDIT_RETENTION_DAYS`, default 400), weekly via `audit-prune.yml`.
- Deleting an account keeps its events attributable by role and a hashed id, without keeping the identity.
- **Any new route that reads a student's documents or roster must record an event.**

Schools, orgs and admins read their trail at `GET /api/audit`.

## Account deletion

`DELETE /api/auth/account` deletes the account on the server, not just the browser copy.

Since v0.6.0, before the row goes:
- The account's **upcoming events** (tasks it posted, not cancelled, dated today or later) and their sign-ups are gathered; afterwards everyone signed up gets the normal cancellation email saying the organizer closed their account. Settings shows the count first (`GET /api/auth/account/deletion-impact`).
- A student's or volunteer's **logs** are copied out, and a goodbye email in their language carries them as `voluntrack-hours.csv` (cells escaped like the app's own CSV export). Parents get the goodbye without hours.

## Other protections

- `helmet`, a global rate limit (100 requests / 15 min) plus stricter per-route limiters.
- CORS never reflects an arbitrary origin — see [Architecture](Architecture).
- Stored third-party credentials (SSO secrets, bucket keys) are AES-256-GCM encrypted.
- Parameterized SQL only.
- Since #186, a student's full record is no longer copied to the server just because they made an account — local-only fields such as organization address and phone and drawn signatures stay on the device.
