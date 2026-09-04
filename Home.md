# VolunTrack

A volunteer hour tracker for students, schools, and community organizations. Log hours, set goals, earn achievements, get hours verified by a supervisor, and export reports.

The app is usable with **no backend at all** — everything persists to `localStorage`. Running the Express + Postgres backend adds accounts, school/organization dashboards, public volunteer tasks, and hour verification.

## Pages

| Page | What's in it |
| --- | --- |
| [Architecture](Architecture) | The two data layers and how they bridge |
| [Roles and Permissions](Roles-and-Permissions) | The seven roles and what each can do |
| [Local Setup](Local-Setup) | Getting both servers running |
| [Configuration](Configuration) | Every environment variable, and what breaks without it |
| [API Reference](API-Reference) | Route inventory by mount point |
| [Database Schema](Database-Schema) | Tables and the additive-migration convention |
| [Deployment](Deployment) | Render, Netlify, Vercel, Cloudflare, and the scheduled jobs |

## Stack

React 18 · Vite · React Router 6 · Tailwind 3 · Express 4 · PostgreSQL (`pg`) · JWT + bcrypt · jsPDF · Leaflet · Node 24.

## Quick start

```bash
npm install
npm run dev       # http://localhost:5173 — client-only, no backend needed
npm run backend   # http://localhost:10000 — optional API; Vite proxies /api to it
```

## Feature summary

- Dashboard with total/monthly hours, weekly chart, progress ring, recent activity
- Hour logging with drag-and-drop proof upload and supervisor verification fields
- Calendar view, reminders, goal tracking, and 12 auto-earning achievement badges
- PDF volunteer log, CSV export, printable certificate
- School and organization dashboards: students, staff, invites, public tasks, attendance, messaging
- Parent accounts linked to students, with an opt-out weekly email digest
- Admin: school/org approval, payment and invoice status, review moderation, contact replies, status-page incidents
- Optional school SSO (OIDC), Cloudflare Turnstile on public forms, TOTP two-factor

## Repository

Source: [Hriday21223/VolunTrack](https://github.com/Hriday21223/VolunTrack). The code is **All Rights Reserved** — public to read, not open source.
