# VolunTrack

A volunteer hour tracker for students, schools, and community organizations. Log hours, set goals, earn achievements, get hours signed off by a supervisor, and export reports. Runs on the web and as Android and iOS apps.

The app is usable with **no backend at all** — everything persists to `localStorage`. Running the Express + Postgres backend adds accounts, school/organization dashboards, public volunteer tasks, hour verification, and everything school-specific.

Current version: **v0.6.0** ([release notes](https://github.com/Hriday21223/VolunTrack/releases/tag/v0.6.0)).

## Pages

| Page | What's in it |
| --- | --- |
| [Architecture](Architecture) | The two data layers, request flow, and how they bridge |
| [Roles and Permissions](Roles-and-Permissions) | The seven roles and what each can do |
| [Sign-in and Security](Sign-in-and-Security) | Passwords, TOTP, passkeys, SSO, Turnstile, app lock, audit trail |
| [Hours and Signatures](Hours-and-Signatures) | Supervisor verification, drawn signatures, phone signing by QR |
| [Schools and Tenants](Schools-and-Tenants) | Requirements, custom domains, branding, storage buckets, transfers, transcripts |
| [Mobile Apps](Mobile-Apps) | The Capacitor Android and iOS apps and store release |
| [Local Setup](Local-Setup) | Getting both servers running |
| [Configuration](Configuration) | Every environment variable, and what breaks without it |
| [API Reference](API-Reference) | Route inventory by mount point |
| [Database Schema](Database-Schema) | Tables and the additive-migration convention |
| [Deployment](Deployment) | Render, Vercel, Cloudflare, and the scheduled jobs |

## Stack

React 18 · Vite · React Router 6 · Tailwind 3 · Capacitor 8 · Express 4 · PostgreSQL (`pg`) · JWT + bcrypt · SimpleWebAuthn · jsPDF · Leaflet · Node 24.

## Quick start

```bash
npm install
npm run dev       # http://localhost:5173 — client-only, no backend needed
npm run backend   # http://localhost:10000 — optional API; Vite proxies /api to it
```

## Feature summary

**Students and volunteers**
- Dashboard with total/monthly hours, weekly chart, progress ring, recent activity
- Hour logging with proof upload, custom fields set by the school, and supervisor sign-off (in person, by email link, or on a phone via QR)
- Calendar view, reminders (in-tab, Web Push, and native notifications in the apps), goals, and 12 achievement badges
- PDF volunteer log, CSV export, printable certificate, and an Ed25519-signed portable transcript
- Browse and sign up for public volunteer tasks; request a transfer to another school

**Schools and organizations**
- Dashboards for students, staff, invites, public tasks, attendance, messaging, and hour reports
- Requirements editor: log rules, custom fields, goals, sign-in rules, and required signatures
- Optional school SSO (OIDC), own domain with branding, and own S3-compatible bucket for student documents
- Referral codes and a join offer on first invoices

**Parents** — linked to students, with an opt-out weekly email digest.

**Admin** — school/org approval, pricing, invoices and the join offer, referrals, review moderation, contact replies, status-page incidents, a Users tab counting sign-ups (by website, Android or iPhone, by role and by week), and a Blueprint tab linking reference pages.

**Security** — required TOTP for admin, school, staff and org accounts; passkeys as a second step; Cloudflare Turnstile on sign-up and sign-in; an append-only audit trail of reads of student data.

## Repository

Source: [Hriday21223/VolunTrack](https://github.com/Hriday21223/VolunTrack). The code is **All Rights Reserved** — public to read, not open source.
