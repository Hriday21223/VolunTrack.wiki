# VolunTrack

A volunteer hour tracker for students, schools, and community organizations. Log hours, set goals, earn achievements, get hours signed off by a supervisor, and export reports. Runs on the web and as Android and iOS apps.

The app is usable with **no backend at all** — everything persists to `localStorage`. Running the Express + Postgres backend adds accounts, school/organization dashboards, public volunteer tasks, hour verification, and everything school-specific.

Current version: **v0.16.0** ([release notes](https://github.com/Hriday21223/VolunTrack/releases/tag/v0.16.0)).

New in v0.16.0 (Dec 16, 2026, about 390 changes): the phone apps feel like apps (a shrinking large title, back arrow and edge swipe, pull to refresh, bottom sheets, haptics, Settings as rows, a Home with a goal ring and shortcuts, Achievements as badge tiles); personal and school challenges with badges that never run out; logging hours from one sentence; scanning or printing a paper log; *what your hours did*, supervisors vouching for skills, kind words and a letter to future you; opportunities anyone can sign up for without an account; walk-ins without an account; messages with your school and a live help chat; an away lock with PIN, authenticator or passkey, and a list of signed-in devices; parent accounts made at under-13 approval; Google Drive and SharePoint storage and each school's own page; card payments (off until Stripe keys are set), pay ahead and *I've paid*; a bigger public API; free tools, a demo at `/demo`, more guides, and short answers for AI search; and a grouped admin panel for the team.

New in v0.15.0 (Nov 11, 2026): seven more languages (Hindi, Arabic, Portuguese, French, Bengali, Russian, Japanese) on every screen and in emails, a language choice at sign-up, sign-up per account type, Show/Hide and type-twice passwords, Settings per account type, a short version of the Terms for each account type, a parent's code to leave a family link, volunteer of the month and school service days.

In v0.14.0: jobs inside an event (volunteers pick one on their badge and see it when they check in); walk-ins at the door, on their phone or the kiosk with a one-time PIN; the signed hours record emailed to the volunteer; link previews when sharing events and invites; Wallet cards that update themselves (once the Wallet keys are set); a daily email budget; daily database snapshots; and more Spanish, Vietnamese and Chinese.

New in v0.13.0: event check-in and check-out by kiosk PIN, QR code or a check-out PIN, with hours worked out and signed later by the organizer; *When I'm free* and a goal plan for students; sign-up for every date of a weekly event; parents get check-in notices, a family calendar link and can confirm K–5 hours; schools get clubs, club assignments, club-only co-admins and auto-approve rules; organizations get partner sign-off, an hours-by-partner report, a website widget and a weekly district email; supervisors get one inbox link; a *What's new* page; and updated Terms/Privacy that everyone accepts.

**Languages.** The app is in **11 languages**: English, Spanish, Vietnamese, Simplified Chinese, Hindi, Arabic (right to left), Portuguese, French, Bengali, Russian and Japanese. Every screen is translated except the admin dashboard (English on purpose), and so are emails to students and parents and the most common error messages. Text people typed (names, activities) is never translated. Adding a language means a new `src/locales/<code>.js`, its email and error strings on the server, and an entry in `LANGUAGES` (`src/lib/i18n.js`) and the server's email languages. The translations are machine-written; a native speaker should review them.

New in v0.12.0: hours logged with no signal wait on the device and send themselves later (shown as *Waiting to send*); a check before saving hours that look already logged; a star *Helper Card* for students in Kindergarten to 5th grade (K–4 added to the grade picker); parents can add an emergency phone that an event's organizer sees on the check-in list on the day; organizers can require a parent to come with K–5 volunteers; and the main screens in Vietnamese and Simplified Chinese (emails stay English for those languages for now). For schools: an approval history of who approved, sent back or changed each entry, and an end-of-year packet (one ZIP of reports, certificates and every student's hours report).

In v0.11.0: a goal-reached celebration, skills on entries, event rating reminders, phone and browser push notifications, and Spanish across the whole app except the admin dashboard. For schools and organizations: impact reports for any dates and by grade, partner lists, class imports from Google Classroom and Clever, texting supervisors, and a public read-only API with signed webhooks ([API](API)).

In v0.10.0: shifts within an event, event waivers (with a parent's agreement by email for minors), a volunteer badge to show staff on the day, written references a student can ask for and put on their portfolio, and an *Hours to check* list where advisers approve or send back hours, with a list of approved places. The website now switches to a new version without every tab being closed.

In v0.9.0: deadline reminders, opportunity alerts, regular shifts, impact reports, award levels, and an easy-read font for students. For schools: class invites with roster grades, group hours, group challenges, adviser notes, a lock date, minimum hours by type, chosen certificate signers, and feedback on the reports students send. For organizations: compare schools, announcements and events for all their schools, school vs school challenges, rule-set templates, and handing an account to a new principal or director.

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
- Dashboard with total/monthly hours, weekly chart, a 🔥 weekly streak, progress ring, recent activity
- Hour logging with proof upload, custom fields set by the school, and supervisor sign-off (in person, by email link, or on a phone via QR)
- Calendar view, reminders (in-tab, Web Push, and native notifications in the apps), goals, and 14 achievement badges (two of them for inviting friends)
- PDF volunteer log, CSV export, printable certificate, and an Ed25519-signed portable transcript
- Browse and sign up for public volunteer tasks as a list or on a map; request a transfer to another school
- Invite friends with a personal link; share a picture of your hours; a monthly progress email; an opt-in school leaderboard
- Reminders before the school's deadline, weekly alerts for new opportunities in chosen causes, regular weekly shifts logged in one tap, award levels, an impact report, and hearing back on reports sent to the school
- Display options: text size, high contrast, and an easy-read font (Atkinson Hyperlegible)

**Schools and organizations**
- Dashboards for students, staff, invites, public tasks, attendance, messaging, and hour reports
- Requirements editor: log rules, custom fields, goals, sign-in rules, and required signatures
- Optional school SSO (OIDC), own domain with branding, and own S3-compatible bucket for student documents
- A starter kit to bring students in: join link and QR code, a printable flyer in English or Spanish, and ready-to-send messages
- Move every student up a grade at the start of the school year, with an undo
- Referral codes and a join offer on first invoices
- Invite a whole class from a roster (names and grades), log hours for a group, group challenges, private adviser notes, a weekly adviser email, and certificates for everyone who finished, with a chosen signer
- Organizations: compare schools, announcements and events for all their schools, school vs school challenges, rule-set templates, and an impact report with a monthly email
- Hand a school's or organization's main account to a new principal or director

**Parents** — linked to students, with an opt-out weekly email digest.

**Admin** — school/org approval, pricing, invoices and the join offer, referrals, review moderation, contact replies, status-page incidents, a Users tab counting sign-ups (by website, Android or iPhone, by role and by week), and a Blueprint tab linking reference pages.

**Help** — a free Help assistant that answers from the FAQ (no AI service), a live help chat with the team, and quick search for pages and settings (Ctrl/⌘ K).

**Security** — an away lock after 3 minutes (password, PIN, authenticator or passkey), a list of signed-in devices, new sign-in and security-change emails, required TOTP for admin, school, staff and org accounts; passkeys as a second step; Cloudflare Turnstile on sign-up and sign-in; an append-only audit trail of reads of student data.

## Repository

Source: [Hriday21223/VolunTrack](https://github.com/Hriday21223/VolunTrack). The code is **All Rights Reserved** — public to read, not open source.
