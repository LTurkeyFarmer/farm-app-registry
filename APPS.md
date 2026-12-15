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
| Status | **Planning** — spec agreed, hosting not yet chosen, nothing deployed |
| Live address | None yet |
| Hosting | Proposed: Firebase (Google Cloud) — project not yet created |
| Sign-in | Proposed: Google sign-in for owner; worker uses personal link + 4-digit PIN. Not yet confirmed |
| Sign-in client ID stored in | N/A until hosting is set up |
| Scopes / permissions | N/A yet (Google sign-in would need basic profile only) |
| Expires | Nothing yet |
| Data lives in | Nothing stored yet. Proposed: Firestore (jobs) + Cloud Storage for Firebase (voice notes) |
| Handover | `docs/HANDOVER.md` and `CLAUDE.md` in the app repo |
