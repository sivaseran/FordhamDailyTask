# Fordham Daily Task — V1.0.5

Live operations and daily-task app for Fordham Service Station. Go-live: 7 November 2026.

## Apps

| App | URL | Installed name |
|---|---|---|
| General View (shared tablet) | https://sivaseran.github.io/FordhamDailyTask/ | Fordham General View (FD General) |
| Staff Tasks (staff phones) | https://sivaseran.github.io/FordhamDailyTask/staff-app/ | Fordham Staff Tasks (FD Staff) |

Manager login is available through the General View login page. Staff authenticate using their individual PINs. Do not store PIN values in repository documentation.

## Backend

Firebase project `fordham-daily-task`, Firestore only (no Authentication, no Storage, no Analytics).
Security rules are in `firestore.rules`: paste them into Firebase console → Firestore Database → Rules → Publish.

## First run

The first login on the empty database creates, once:
- Staff identities and individual PINs are initialised from the existing secure provisioning process; do not publish credentials in source documentation.
- Weekly shift pattern (Manager → Staff Availability)
- Hot Food initial cooking prompt defaults to 06:00 and automatically assigns the first morning starter from Staff Availability; weekends remain manual-start days.
- 29 weekly tasks, cleaning rotation, compliance checks (Manager → Schedule Editor / Cleaning Rotation / Compliance Checks)

Later Manager edits are never overwritten by this setup. Nothing is generated before 7 November 2026.

## Station rules

- Open 05:30–22:00 every day. No Sunday evening rotation.
- Deliveries: Seran Monday, Jude Thursday, 4 hours, time varies with the delivery (notes only, not scheduled).
- Cleaning: one weekly slot per person, next zone in their list each time, wrapping round. Seran: rotation Tuesday, Milk Shelf every Thursday 09:00.
- Weekly Safety Check: Sunday 12:01, Alex. Temperature equipment can be added, renamed or removed in Manager → Compliance Checks.
- Photo tasks show a "Send photo to WhatsApp group" reminder; the app does not upload photos.


## Fordham V1.0.4 — Manager Food Safety Reports
- Adds a separate manager-only Food Safety Reports tab with four printable reports and record search, based on the North Terrace reporting workflow but branded and backed by Fordham's own Firebase project.
- Preserves the existing Fordham Operations Reports including its staff/task/slot views and CSV export.
- Adds simple corrective action + management informed confirmation when a temperature recheck remains above its configured maximum; earlier dates and submissions are not rewritten.
- Does NOT change the Fordham Rota repository, existing weekday staff assignment rules, Sunday setup, staff app, or Hot Food task generation.
- Pre-release source/syntax and simulated report-data checks completed. Live authenticated browser/Firestore/PDF validation remains necessary after deployment.
- Hot Food exception entries are grouped per session/hour with product details; checks not yet due do not generate missing-reading exceptions. Weekend manual-start days without cooking are not automatically missing-cooking incidents.
- Existing Firestore rules contain unauthenticated database access; the original rules are unchanged and need a separate authenticated-access migration.


## Fordham V1.0.5 — Weekly Editor, Cleaning, Assignment Reliability
- Stage multiple Weekly Editor changes, review manager Date Only exceptions, then save in a transaction. Includes staged changes list, discard, search, and exception review; historical/completed tasks protected.
- Cleaning Rotation now refreshes the active staff list, warns of unsaved edits, verifies saved settings from the Firestore server and reconciles unfinished future cleaning tasks. Existing Fordham cleaning rules and efforts are preserved.
- Daily Safety uses the second distinct morning starter (first if only one). Initial Cooking uses the first morning starter, retaining its configured prompt time. Future eligible pending tasks can be reconciled after saving Staff Availability, preserving manager overrides, shifts covered and completed/cancelled history.
- Fordham go-live date, Fordham's disabled Sunday evening rotation, existing Operations Reports, Food Safety Reports and Fordham Rota are unchanged.
- Repository Firestore rules remain unchanged. Authentication/security migration requires a separate rollout to avoid breaking existing PIN-based clients.
