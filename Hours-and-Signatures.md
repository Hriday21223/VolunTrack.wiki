# Hours and Signatures

How a logged entry gets verified, and how drawn signatures work.

## What the school can require

A school (or its org) sets a **Signatures** section in its requirements (see [Schools and Tenants](Schools-and-Tenants)):

| Mode | What the student must do |
| --- | --- |
| `none` | nothing — the default |
| `signature` | the entry is signed on screen by the `supervisor`, the `student`, or `both` |
| `paperForm` | use the school's own form. A Google Form is filled in right on the Log Hours page; any other link is a file to print, sign and upload |

The rule is enforced by the shared validator (`server/requirements.js`, imported by the client as `@policy`), so the Log Hours form and `POST`/`PATCH /api/logs` agree.

## Ways a supervisor signs off

When a supervisor must sign, Log Hours asks whether they are **next to the student**:

1. **In person** — the supervisor signs on the student's device. Recorded as `logs.supervisor_signed_in_person`. This is a weaker claim than a link (the student held the device), so it never sets `verification_status`.
2. **Emailed link** — either VolunTrack emails the supervisor (`POST /api/notify-supervisor`), or the student gets a ready-made email with the link to send themselves (`POST /api/verify-hours/link`, recorded as `delivery = 'student'`). The supervisor opens `/verify-hours`, reviews the entry, and approves with a drawn signature or rejects.
3. **Task organizer** — entries linked to a VolunTrack public task are signed by the task's organizer on **My Tasks**, where approving requires a signature (`logs.organizer_signature`).

A new signing link for an entry replaces any link still pending, so only the latest one works.

### Signing on a phone by QR

A signature drawn with a mouse or trackpad comes out scrawled. On a **non-touch** device, the signing step offers a QR code that opens the same review link on a phone, straight to the signature pad (`sign=1`). The laptop polls the status endpoint and follows the phone's decision.

- Detection uses the `any-pointer` media query, so an iPad with a keyboard still counts as touch.
- The QR grants nothing beyond what the link already grants, and the page the QR opens never offers another QR.
- No backend change was needed — it reuses `GET`/`POST /api/verify-hours/:token`.

### Reminders to supervisors (v0.9.0)

A supervisor VolunTrack emailed (`delivery = 'voluntrack'`, never one the student sent the link to themselves) who hasn't answered gets a reminder 3 days after the request and a last one 4 days later. Requests over 30 days old are left alone. Tracked in `supervisor_verifications.reminders_sent` / `last_reminded_at` (`server/supervisorReminders.js`, daily).

## Hours to check (v0.10.0)

Students → *Hours to check* lists the school's students' entries that are still unconfirmed. An adviser approves them one at a time or in bulk, or sends one back with a reason (required). Only while the entry is still unconfirmed, and only for students at the adviser's own school. The adviser becomes the verifier, any open supervisor link is closed, and the student is told in the bell (and by email when hours are sent back). The student sees *by your school* and the reason; editing an entry the school sent back reopens it.

The school can list **approved places** (`logRules.approvedPlaces`, up to 200; case, punctuation and a leading "The" ignored). Entries from other places are still accepted and counted, but are flagged first in the list, on Log Hours, and in the weekly adviser email.

## Regular shifts (v0.9.0)

A student or volunteer saves up to 10 weekly shifts (`regular_shifts`, `/api/shifts`). For each of the last two occurrences with no entry, the Dashboard asks *Did you go?*: *Yes, log it* opens Log Hours filled from the shift (`/log?shift=<id>&date=`), so the school's rules still apply; *I didn't go* skips that date.

## Rules baked into verification

- A supervisor's **rejection is final** — an organizer cannot approve over it.
- A stale supervisor link cannot overwrite an organizer's decision.
- A student signed in as themselves cannot approve their own entry, even holding the link.
- Organizer-logged task hours are marked approved on creation.
- Editing an entry in a way that resets verification also clears any `import_attestation` it carried.

## What the server keeps

Signatures are personal data about minors, so the server keeps as little as it can:

| Signature | Stored where |
| --- | --- |
| Student's drawing | **on the device only** — the server keeps `student_signed = true` |
| Supervisor signing in person | **on the device only** — the server keeps `supervisor_signed_in_person = true` |
| Supervisor via emailed link | `supervisor_verifications.supervisor_signature` |
| Task organizer on My Tasks | `logs.organizer_signature` — the logs list returns only `organizerSigned`, and sync fetches the image only for entries it is adding |
| School's Google Form | answers go to the school; the server keeps `form_submitted = true` |

Every drawn signature is a PNG data URL checked by one rule, `isSignatureImage()` in `server/signature.js` (PNG only, at most 200,000 characters).

School exports and the PDF volunteer log record **how** each entry was signed.

## Key files

`src/pages/LogHours.jsx`, `src/pages/VerifyHours.jsx`, `src/pages/MyTasks.jsx`, `src/components/SignaturePad.jsx`, `server/signature.js`, `server/requirements.js`, and the inline verification routes in `server.js`.
