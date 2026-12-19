# Farm app registry (LTurkeyFarmer)

One entry per app the farm runs. Update the entry whenever any detail changes.
**Never write email addresses or secrets** (passwords, client secrets, keys, certificates, recovery codes) here.

Fields: repo · live address(es) · hosting · sign-in provider & account · where the sign-in client ID is stored ·
scopes/permissions · things that expire (with date) · where data lives · status.

---

## Farm Jobs (repo: `LTurkeyFarmer/todolist`)

Idiot-proof job list for farm staff. The owner keeps a private backlog of jobs, swipes chosen jobs onto a
worker's "today" list; the worker sees only today's jobs (with optional voice notes) and swipes them done.

| Field | Value |
|---|---|
| Repo | https://github.com/LTurkeyFarmer/todolist |
| Status | Live in **test mode** (Dec 2026) — owner trialling; real use starts after "Finish testing" |
| Live address | https://lturkeyfarmer.github.io/todolist/ (once GitHub Pages is enabled) |
| Hosting | Site: GitHub Pages from `LTurkeyFarmer/todolist`. Backend: Firebase project name `farm-jobs`, ID `farm-jobs-5e468`, number `109183196037` — free Spark plan, no billing |
| Sign-in | Google (Firebase Authentication) for owner and workers; project owned by the farm's Google account |
| Sign-in client ID stored in | `src/config.js` in the app repo (Firebase web config + `GOOGLE_CLIENT_ID`); OAuth client "Web client (auto created by Google Service)" in Google Cloud project `farm-jobs-5e468`, authorised origin https://lturkeyfarmer.github.io |
| Scopes / permissions | openid, email, profile only |
| Expires | Nothing known |
| Data lives in | Firestore, project `farm-jobs-5e468` (intended location europe-west2, London) — jobs and voice notes |
| Handover | `docs/HANDOVER.md` and `CLAUDE.md` in the app repo |

---

## Turkey Collection (repo: `LTurkeyFarmer/turkey-collection`)

Collection-day app for the Christmas turkey pickup: check-in at the gate sends each car (vehicle marker + boxes)
to a pickup queue on an iPad; admin dashboard shows boxes collected/remaining, spares, extras and pickup timings.
Replaces the WhatsApp group; can also import a WhatsApp chat export as a fallback.

| Field | Value |
|---|---|
| Repo | https://github.com/LTurkeyFarmer/turkey-collection |
| Status | Built, setting up (19 Dec 2026) — Firebase project, web config and Google client ID added; GitHub Pages and real-device test still to do; demo at the live address + `?demo` |
| Live address | https://lturkeyfarmer.github.io/turkey-collection/ (once GitHub Pages is enabled) |
| Hosting | Site: GitHub Pages from `LTurkeyFarmer/turkey-collection`. Backend: its **own** Firebase project (separate from Farm Jobs), ID `turkey-collection-5f783`, number `481172829238` — free Spark plan, no billing |
| Sign-in | Google (Firebase Authentication) for owner and staff (roles: admin / check-in / pickup); project to be owned by the farm's Google account |
| Sign-in client ID stored in | `src/config.js` in the app repo (Firebase web config + `GOOGLE_CLIENT_ID`); OAuth client "Web client (auto created by Google Service)" in Google Cloud project `turkey-collection-5f783`, authorised origin https://lturkeyfarmer.github.io |
| Scopes / permissions | openid, email, profile only |
| Expires | Nothing known |
| Data lives in | Firestore in the app's Firebase project (europe-west2, London) — customer list (names, addresses, box numbers) and check-in log |
| Handover | `CLAUDE.md`, `docs/HANDOVER.md`, `docs/SETUP.md` in the app repo |
