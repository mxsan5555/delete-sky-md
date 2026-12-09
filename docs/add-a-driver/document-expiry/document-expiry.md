---
feature: Document Expiry
slug: document-expiry
page: Add a Driver (../add-a-driver.md, v1.7.0)
status: Draft
version: 1.1.0
created: 2026-12-09
updated: 2026-12-09
roles_source: docs/roles.md (v3.0.0)
---

# Document Expiry

Part of [Add a Driver](../add-a-driver.md). A shared daily background job that watches the expiry dates of approved driver documents, warns two calendar months ahead, returns KYC to `pending` on the expiry date when a mandatory requirement is no longer satisfied, runs an independent 15-day grace period for each affected mandatory requirement, and suspends the account automatically when a grace period ends without an approved replacement. It keeps three things apart: document validity, KYC status and account status. Approving a replacement never reactivates an account.

## 1. Overview

| Item | Value |
|---|---|
| Purpose | Monitor document expiry, notify, change KYC to `pending` on expiry, run per-requirement 15-day grace periods with pause and resume for replacements, and suspend automatically at the first breached deadline |
| Users | Driver (sees own expiry and countdowns, uploads replacements). KYC Validator (reviews replacements with expiry context). Admin, Super Admin (view, retry failed notifications). Support, associated Data Entry Operator (notified, view per permissions) |
| Place on the page | Shared background job. No page of its own. Shown on the Driver Dashboard, the Driver Profile View and the KYC Review page |
| First release | Yes |

## 2. Roles

Same as page unless listed here.

### 2.1 Role table

| Role | View | Create | Edit | Delete | Notes |
|---|---|---|---|---|---|
| Driver | Own expiry dates, countdowns, replacement state | Replacement upload through document-upload only | ❌ | ❌ | Cannot extend, reset or override a countdown |
| Customer | ❌ | ❌ | ❌ | ❌ | Never a recipient |
| Data Entry Operator | Associated DEO only, per Driver Profile View permissions | ❌ | ❌ | ❌ | Notified for drivers they enrolled |
| Sales & Marketing | ❌ | ❌ | ❌ | ❌ | Explicitly excluded from every document-expiry notification and view |
| KYC Validator | Expiry context in KYC Review | ❌ | ❌ | ❌ | Reviews replacements through the existing KYC Review actions. No account actions |
| Admin | ✅ | ❌ | ❌ | ❌ | Retries a failed notification channel (`driver.document_expiry.retry`, proposed) |
| Super Admin | ✅ | ❌ | ❌ | ❌ | Same as Admin |
| Support | Per Driver Profile View permissions | ❌ | ❌ | ❌ | Notified |
| Contributor | ❌ | ❌ | ❌ | ❌ | Never a recipient |
| Vendor, Company | ❌ | ❌ | ❌ | ❌ | Permissions TBD in roles.md |

No role gets activation or reactivation permission from this feature. No role can extend, reset or override a grace period in V1.

### 2.2 Field visibility (only what differs from or extends the page)

| Field or section | Driver | DEO (associated) | Sales & Mktg | KYC | Admin | Super Admin | Support |
|---|---|---|---|---|---|---|---|
| Monitored documents and authoritative expiry dates | ✅ own | Per profile permissions | ❌ | ✅ | ✅ | ✅ | Per profile permissions |
| Mandatory or optional label, expiry state | ✅ | Per profile permissions | ❌ | ✅ | ✅ | ✅ | Per profile permissions |
| Countdown (start, remaining time, deadline, active or paused and why) | ✅ own | Per profile permissions | ❌ | ✅ | ✅ | ✅ | Per profile permissions |
| Earliest suspension deadline | ✅ | Per profile permissions | ❌ | ✅ | ✅ | ✅ | Per profile permissions |
| Replacement upload and review history | ✅ own, outcome and next step | Per profile permissions | ❌ | ✅ | ✅ | ✅ | Per profile permissions |
| Expiry event and notification history, delivery per channel | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ |
| Internal notes, full Aadhaar number, staff-only audit details | ❌ | ❌ | ❌ | ✅ notes only | ✅ notes only | ✅ notes only | ❌ |

Masking happens in the API. Open question 8 asks for the exact view per role where it says "per profile permissions".

### 2.3 Roles affected without using the feature

| Event | Who | Channel |
|---|---|---|
| Advance notice, 2 calendar months before the authoritative expiry date | Driver, KYC Validator, associated DEO, Admin, Super Admin, Support | Email + SMS (in-app later) |
| Expiry date reached (and KYC set to `pending` when it applies) | Same six | Email + SMS (in-app later) |
| Grace reminders on day 7 and day 12 (mandatory requirements only) | Same six | Email + SMS (in-app later) |
| Automatic suspension at a breached deadline | Same six | Email + SMS (in-app later) |
| Replacement approved | Same six | Email + SMS (in-app later) |
| Replacement rejected or sent back | Existing KYC workflow notification. No duplicate | Per kyc-status-tracking |

Sales & Marketing receives none of these. Associated DEO means only the staff member who enrolled this driver. Each channel is tracked on its own.

## 3. Feature breakdown

| # | Step | Detail | Release |
|---|---|---|---|
| 1 | Capture | The expiry date entered at upload is stored as an unverified uploaded date | First |
| 2 | Start monitoring | When the KYC Validator approves the document, its date becomes authoritative and monitoring starts. Rejected or correction-requested documents never qualify | First |
| 3 | Advance notice | Two calendar months before the authoritative expiry date. A document already expired when it becomes authoritative goes straight to overdue handling | First |
| 4 | Expiry day | Record the event, notify, re-check the mandatory requirement. If still satisfied by another approved, valid document, or the document is optional, nothing else changes | First |
| 5 | KYC to pending | If the requirement is unsatisfied, KYC becomes `pending` on the expiry date (no duplicate if already pending), reason in `driver_status_history` | First |
| 6 | Grace period | An independent 15 calendar days for each affected mandatory requirement. Reminders on day 0, 7 and 12 | First |
| 7 | Pause and resume | A timely replacement pauses that requirement's countdown and keeps the exact remaining time. Rejection resumes it. Repeated replacements never reset it | First |
| 8 | Late replacement | The deadline is authoritative. A replacement after the deadline does not erase the breach | First |
| 9 | Automatic suspension | First breached deadline with no approved, valid replacement suspends the account (not for `deactivated`, not duplicated for `suspended`) | First |
| 10 | Replacement approved | Clears only that document or category restriction. Never reactivates the account | First |
| 11 | Monitoring continues | Also for `suspended` and `deactivated` accounts | First |
| 12 | Show | Driver Dashboard, Driver Profile View, KYC Review. No new page | First |
| 13 | Retry | Admin and Super Admin retry one failed channel at a time | First |

Dependencies: [document-upload](../document-upload/document-upload.md) (expiry capture, replacement upload), [kyc-status-tracking](../kyc-status-tracking/kyc-status-tracking.md) (`pending`, `under_review`, status history), [driver-activation](../driver-activation/driver-activation.md) (suspension, session revocation, reactivation), [missing-document-reminders](../missing-document-reminders/missing-document-reminders.md) (shared infrastructure only), `kyc-notifications` (not yet specified), Driver Dashboard, Driver Profile View and KYC Review pages (not yet specified).

## 4. API and routing

### 4.1 Routing

| Item | Value |
|---|---|
| Route | None. No separate Document Expiry page |
| Added params, anchors or child routes | None. The upload action opens `/application?tab=documents` (page route) |
| Back button / unsaved changes | Not applicable. Read only views |

### 4.2 API

| Purpose | Method | Path | In page contract | New / existing |
|---|---|---|---|---|
| Monitored documents, expiry state, countdowns, earliest deadline | GET | `/drivers/:driverId/document-expiry` | No | New, added to the page. Driver (own), staff per 2.2 |
| Expiry events and notification delivery history | GET | `/drivers/:driverId/document-expiry/events` | No | New, added to the page. Admin, Super Admin |
| Retry one failed channel | POST | `/drivers/:driverId/document-expiry/notifications/:notificationId/retry` | No | New, added to the page. Admin, Super Admin |
| Run the daily expiry job | POST | `/jobs/document-expiry` | No | New, added to the page. Path follows the existing job convention (check). `CRON_SECRET` only |
| Replacement upload, approval, rejection | Existing | Document and KYC review APIs | Partly | Hooks only: the upload, approve and reject handlers call the countdown service |

### 4.3 API behaviour

| Concern | Handling |
|---|---|
| Job authentication | `CRON_SECRET` on every call. Wrong or missing secret gets 401. No public trigger |
| Idempotency | Repeated runs create no duplicate event, status change or notification. Deduplication key: driver, document, event type, cycle, recipient, channel |
| Recheck | Document approval, expiry, replacement, KYC and account state are re-read immediately before each action |
| Deadlines use real times | Due times are stored. A delayed job processes everything overdue by its due time, not by the run time |
| Race: upload vs job | Compare the upload timestamp with the deadline stored in the database. A timely upload pauses the countdown even if the job runs later. A late upload does not undo a breach |
| Transactions | Status change, countdown update and history row in one transaction. Row locking or `updated_at` check, consistent with existing patterns |
| Persisted state | The paused remaining time is stored, so it survives a restart or a failed job |
| Notification failure | Never rolls back or blocks a status change. Each channel is tracked and retried on its own |
| Manual retry | Retries only the failed channel. A delivered channel returns 409 |
| Timezone | One configured timezone. Calendar-month and calendar-day maths, never a fixed number of days for two months |

## 5. Data

### 5.1 Fields

| Section | Field | Mandatory | Type | Validation |
|---|---|---|---|---|
| Document | Uploaded expiry date (unverified) | Where the type has one | Date | Stored at upload. Never used to start monitoring |
| Document | Authoritative expiry date | Set on approval | Date | Copied from the approved document. Preserve both values for audit |
| Document | Mandatory or optional | Yes | From lookup | Read from the document type configuration |
| Countdown | Driver, requirement or category, causing document | Yes | References | One per affected mandatory requirement |
| Countdown | State (`active`, `paused`, `cleared`, `breached`) | Yes | Enum | |
| Countdown | Expiry date, start time, deadline | Yes | Date, timestamps | Deadline is 15 calendar days after the expiry date |
| Countdown | Paused at, remaining time, resumed at | When paused | Timestamps, duration | Remaining time is exact. Never reset |
| Countdown | Replacement document reference | No | Reference | ID only |
| Event | Type, driver, document, timestamp, source or actor, outcome | Yes | Record | Append only. No full Aadhaar values |
| Notification | Recipient, channel (email, sms; in-app later), status, attempts, retry actor and time | Yes | Record | One row per recipient per channel |

### 5.2 Tables and migrations

| Table | New / existing | Purpose |
|---|---|---|
| `DriverDocument` | Existing: reconcile | Hold the uploaded and the authoritative expiry date, and the approval state. Reuse existing columns if they already separate the two (implementation check 1) |
| `document_expiry_countdowns` | New (proposed) | One row per affected mandatory requirement with state, deadline and preserved remaining time |
| `driver_status_history` | Existing (proposed by page) | KYC and account changes with source `SYSTEM` and reason |
| `AuditLog` | Existing | Expiry events, replacement, pause, resume, breach, retry |
| `notifications` | Existing (proposed by page) | Delivery per channel through the shared service ([kyc-notifications](../kyc-notifications/kyc-notifications.md)). In-app is deferred |
| `MasterListItem` | Existing: check | Whether a document type has an expiry date and is mandatory |

No second history or notification system.

### 5.3 Validation

| Rule | Where (app / API / both) |
|---|---|
| Monitoring starts only from an approved document's date | API |
| A document without an applicable expiry date is skipped | API |
| Optional-document expiry never changes KYC, account or starts a countdown | API |
| A category stays satisfied while one approved, valid document remains | API |
| Pause only when the replacement is uploaded before the deadline | API |
| Retry only a failed channel, only Admin or Super Admin | API |
| `CRON_SECRET` on the job | API |
| Role filtering and masking | API |

### 5.4 Sensitive data

| Data | Handling |
|---|---|
| Aadhaar number | Never in notifications, history or logs |
| Internal notes, restricted document values | Never to the Driver or to unauthorized roles |
| Document files and private URLs | Never in messages. IDs only |
| Contact details | Looked up at send time. Failure reasons are safe text |
| Staff retry | Audit logged with actor, channel, attempt and result |

## 6. Error handling

Page errors apply. Feature-specific cases:

| Case | What the user sees | Source |
|---|---|---|
| Missing or wrong job secret | 401, no detail | Developer |
| Retry on a delivered channel | 409 "This message was already delivered." | *(derived)* |
| Retry by an unauthorized role | 403 "You don't have access to this action." | Developer |
| Expiry panel fails to load | "Couldn't load your document expiry details. Try again." with Retry | *(derived)* |
| No monitored document | "None of your documents are close to expiry." | *(derived)* |
| Mandatory document expired | "<Document> expired on <date>. Upload a new one before <deadline> to keep your account active." | *(derived)* |
| Replacement under review | "Your new <document> is being reviewed. Your deadline is paused with <n> days left." | *(derived)* |
| Replacement rejected | "Your new <document> was not accepted. <reason>. Your deadline continues with <n> days left." | *(derived)* |
| Account suspended | Existing suspended-account message (driver-activation) | Developer |
| Notification channel failure | Recorded and retried. No effect on status | Developer |

Source is `Developer` or `*(derived)*`.

## 7. Must have / must not have

### 7.1 Must have

1. Monitor every supported document type that has an expiry date, mandatory and optional.
2. Uploaded and authoritative expiry stages kept apart. Monitoring starts after approval.
3. Advance notice two calendar months before expiry.
4. Mandatory or optional distinction. Category-level evaluation.
5. KYC `pending` on the expiry date when a mandatory requirement becomes unsatisfied.
6. An independent 15-day grace period for each affected mandatory requirement.
7. Pause for a timely replacement pending review. Exact remaining time kept. Resume on rejection. Never reset.
8. Deadlines judged by actual time, not the job's run time.
9. Day 0, 7 and 12 notifications while a countdown is active.
10. Automatic suspension at the first breached deadline.
11. No automatic reactivation. Monitoring continues for `suspended` and `deactivated`.
12. Six recipient roles, Sales & Marketing excluded. Email and SMS, tracked separately. In-app is deferred until kyc-notifications adds the channel.
13. Retry of a single failed channel by Admin and Super Admin.
14. Existing pages only: Driver Dashboard, Driver Profile View, KYC Review.
15. Append-only audit and history.
16. A daily idempotent job protected by `CRON_SECRET`, safe against missed runs.
17. Backend authorization and sensitive-data protection.

### 7.2 Must not have

1. Monitoring from an unapproved uploaded expiry date.
2. KYC or account change for an optional document expiry.
3. KYC or account change while another approved, valid document satisfies the same category.
4. A duplicate `pending` transition, or a duplicate suspension.
5. A shared countdown replacing the independent ones.
6. Any reset or extension of a grace period. No manual extension or override.
7. A pause for a replacement uploaded after the deadline.
8. Automatic reactivation after a replacement is approved.
9. A change from `deactivated` to `suspended` caused by expiry.
10. Notifications to Sales & Marketing.
11. Activation or reactivation actions on KYC Review or the Driver Dashboard.
12. A separate Document Expiry page.
13. Duplicate document, notification or status-history infrastructure.
14. Full Aadhaar or restricted values in notifications or audit records.
15. A notification failure blocking any status processing.
16. Frontend-only authorization.

## 8. Reuse

| Item | Value |
|---|---|
| Reusable | Partly. The countdown with pause and resume, the idempotent job and the per-channel retry suit any document or licence expiry rule. The document set, recipients and message text are Mera Driver specific |
| Configurable parts | Advance notice (2 months), grace period (15 days), reminder days (0, 7, 12), mandatory and optional flags, recipients, channels, timezone |

## 9. Page linking questions

| # | Page question | Answer for this feature |
|---|---|---|
| 1 | Roles and visibility | Section 2. Sales & Marketing excluded |
| 2 | Driver vs staff | Yes. Driver sees own countdowns and actions. Staff see operational detail by role |
| 3 | API endpoints | Four new (4.2). Existing upload and review handlers call the countdown service |
| 4 | Status changes and notifications | KYC to `pending` on expiry. Account to `suspended` at a breached deadline. Notifications per 2.3 |
| 5 | Editing by stage | Replacement upload per document-upload and 6.6. Drivers keep editing rights per stage. Nothing here edits documents |
| 6 | Sensitive data and audit | Document IDs, dates and states only. Every event and retry is logged |
| 7 | Browser storage | None |
| 8 | Error cases | Page cases plus section 6 |
| 9 | Progress % | No effect |
| 10 | 360 px and keyboard | Driver Dashboard panel must work at 360 px and by keyboard. Countdown state is text, not colour only |
| 11 | Tab gating | Not applicable |
| 12 | 409 conflicts | Retry returns 409 on a delivered channel. Job updates use row locking or `updated_at` |
| 13 | Aadhaar masking | Aadhaar never appears |
| 14 | Login or token link | Login. Notification links open the sign-in page. A suspended driver cannot sign in (open question 1) |
| 15 | Confidential fields | Expected Salary never appears. Internal notes hidden from the Driver |
| 16 | Status changes and history | KYC to `pending` and account to `suspended`, both with source `SYSTEM`, reason and document, in `driver_status_history`. Notified per 2.3 |
| 17 | Account status | Suspends automatically. Never reactivates or changes `deactivated`. Login blocked by driver-activation. Six roles notified |
| 18 | Notifications | Per 2.3. Dedupe key per driver, document, event, cycle, recipient and channel. A missing contact marks that channel failed and continues |
| 19 | Timers | Per-requirement countdown, deadline 15 days after the expiry date, paused with exact remaining time, never reset. No other timer is changed |

## 10. Conflicts with the page

| # | Conflict | Resolution |
|---|---|---|
| 1 | Page 6.7 and driver-activation say an uploaded replacement does not count until approved and does not stop suspension. This feature pauses the countdown for a timely replacement | Update the page: 6.7 reworded. driver-activation 6 and missing-document-reminders 5.3 must be aligned (open question 2) |
| 2 | Page 6.7 does not say when monitoring starts. This feature starts it after KYC approval | Update the page: 6.7 |
| 3 | Page 2.3 sends the expiry notice to seven groups including Sales & Marketing, by Email and SMS. This feature uses six roles without Sales & Marketing | Update the page: 2.3 rows rewritten |
| 4 | The page has no in-app notification channel | Resolved by kyc-notifications: Email and SMS only in V1, in-app deferred. Requirement 7.3 in the original description applies later |
| 5 | Page 2.3 has automatic suspension notifying seven groups by driver-activation open question 5. This feature notifies six without Sales & Marketing | Update the page for the document-expiry suspension only. Manual suspension is unchanged. Open question 3 |
| 6 | document-upload gives an expiry date only to the driving licence and police verification. This feature also lists health certificate, address proof and others | Monitor any type whose configuration has an expiry date. Today that is licence and police. Adding more is a document-upload change (open question 4) |
| 7 | Day 0, 7 and 12 reminders exist in missing-document-reminders 5.3 (seven groups, Email and SMS) and here (six roles, three channels). Both would send | Leave as open question 1 |
| 8 | `DriverDocument` has one `expiry_date`. Uploaded and authoritative values need separating | Update the page: 6.2 and implementation check 1 |
| 9 | Driver-activation blocks a `suspended` driver from signing in, but replacement and review must continue after suspension | Leave as open question 6 |
| 10 | The page has no table for countdowns and none of the four APIs | Update the page: sections 5 and 6.2 |
| 11 | kyc-status-tracking open question 1 asks which rule wins, 30 days or expiry | Resolved here: expiry monitoring starts only after KYC approval, the 30-day rule applies before. Update that open question later |

## 11. Impact analysis

| Area | Impact |
|---|---|
| Frontend | Driver Dashboard panel (documents, state, countdown, earliest deadline, upload action). Driver Profile View block with history and delivery state. KYC Review context (authoritative date, replacement history, paused countdown). Retry button for Admin and Super Admin. 360 px and keyboard |
| Backend | Daily job (advance notice, expiry, day 7 and 12, deadline breach, catch-up), countdown service with pause and resume, hooks on upload, approval and rejection, category re-evaluation, KYC and account transitions, notification fan-out with dedupe |
| API | Four new endpoints. Handler hooks on existing document and review APIs |
| Database | Countdown table. Separate uploaded and authoritative expiry date. In-app channel on `notifications`. Indexes on deadline and state |
| Error handling | Late job, race between upload and deadline, partial channel failure, retry conflicts, suspended access |
| QA | Every acceptance criterion. Two-calendar-month edge dates (end of month, leap year). Timezone boundaries. Multiple documents with different deadlines. Pause, resume and repeated replacements. Late replacement. Delayed job. Suspended and deactivated drivers. Category with two documents. Optional expiry. Notification failure. Idempotent reruns. Role filtering |

## 12. Acceptance criteria

| # | Given | When | Then | Source |
|---|---|---|---|---|
| 1 | Document types with an expiry date | The job runs | Every one is monitored | Developer |
| 2 | A document with no applicable expiry date | The job runs | It is excluded | Developer |
| 3 | A Driver uploads a document | The expiry date is saved | It is stored as unverified | Developer |
| 4 | An unapproved document | The job runs | Monitoring has not started | Developer |
| 5 | A rejected or correction-requested document | Requirements are evaluated | It does not count as approved and valid | Developer |
| 6 | An approved document | Two calendar months remain | An advance notice is scheduled and sent | Developer |
| 7 | A mandatory and an optional document | Their notices fall due | Both get the applicable notifications | Developer |
| 8 | An optional document expires | The expiry date arrives | KYC and account are unchanged, no countdown starts | Developer |
| 9 | Two approved Address Proofs, one expires | The expiry date arrives | The category stays satisfied | Developer |
| 10 | The last approved, valid document in a mandatory category expires | The expiry date arrives | The requirement becomes unsatisfied | Developer |
| 11 | A mandatory requirement becomes unsatisfied | The expiry date arrives | KYC becomes `pending` that day, not at the end of the grace period | Developer |
| 12 | KYC is already `pending` | A mandatory document expires | No duplicate transition is made | Developer |
| 13 | Several affected requirements | Countdowns start | Each has its own 15-calendar-day timeline | Developer |
| 14 | A timely replacement is uploaded | It is waiting for review | That countdown is paused | Developer |
| 15 | A timely replacement is uploaded | The countdown pauses | The exact remaining time is kept, never reset or extended | Developer |
| 16 | A replacement is approved | The restriction is cleared | Only that document or requirement is cleared | Developer |
| 17 | A replacement is rejected or returned | The decision is saved | The preserved remaining time resumes | Developer |
| 18 | Time remains and another replacement is uploaded | It is pending | The same remaining time is paused again | Developer |
| 19 | Repeated replacement attempts | They happen | The original grace period is never reset | Developer |
| 20 | The deadline has passed | A replacement is uploaded | The breach is not erased | Developer |
| 21 | The job runs late | Overdue deadlines exist | They are judged by actual due time | Developer |
| 22 | An active countdown | Day 0, 7 and 12 arrive | The reminders are sent | Developer |
| 23 | A paused countdown | Time passes | Its reminders pause and resume with the remaining time | Developer |
| 24 | A mandatory requirement reaches its deadline with no approved, valid replacement | The deadline passes | The account is set to `suspended` | Developer |
| 25 | Several deadlines | The first is breached | Suspension does not wait for the others | Developer |
| 26 | An automatic suspension | It happens | Data is kept and the change is in account-status history | Developer |
| 27 | A suspended driver | A replacement is approved | The account is not reactivated | Developer |
| 28 | A suspended account | Reactivation is attempted | Only Admin or Super Admin through driver-activation can do it | Developer |
| 29 | A suspended or deactivated account | The job runs | Monitoring continues with no duplicate status change | Developer |
| 30 | Any document-expiry event | Recipients are resolved | Sales & Marketing gets nothing | Developer |
| 31 | A document-expiry event | Recipients are resolved | Driver, KYC Validator, associated DEO, Admin, Super Admin and Support are notified | Developer |
| 32 | Email and SMS (in-app later) | A notification is sent | Each is tracked separately | Developer |
| 33 | One channel fails | The others run | They still run and status processing is not blocked | Developer |
| 34 | A failed channel | Admin or Super Admin retries | Only that channel is retried | Developer |
| 35 | The Driver opens the dashboard | Documents are monitored | Expiry, countdowns and the earliest deadline show | Developer |
| 36 | Authorized staff open the Driver Profile View | Expiry data exists | Authorized detail and notification history show | Developer |
| 37 | A Validator opens KYC Review | A replacement exists | Expiry and replacement context show, with no activation controls | Developer |
| 38 | Any expiry or status event | It happens | It is recorded with audit details | Developer |
| 39 | The job is rerun or was missed | It runs | It is idempotent and catches up | Developer |
| 40 | Any request | It is made | Authorization, privacy and masking are enforced in the backend | Developer |

## 13. New linking questions for the page

1. Does this feature start, pause, resume or stop any timer or countdown, how is the remaining time stored, and which rule wins when two timers could apply?

## 14. Claude recommendations

Suggestions only. Not requirements until the developer accepts them.

| # | Recommendation | Status |
|---|---|---|
| 1 | Let this feature own every expiry-related reminder (day 0, 7 and 12) and make missing-document-reminders skip expired-document requirements, so no one gets two messages | Proposed |
| 2 | Store the deadline as a timestamp and compute the pause as `remaining = deadline - pause time`. On resume set `deadline = now + remaining` | Proposed |
| 3 | Put the "is this requirement satisfied" check in one shared service used by this job, missing-document-reminders and the dashboards | Proposed |
| 4 | Use a send window for SMS and register DLT templates for these messages | Proposed |
| 5 | Add a short grace email to Admin before an automatic suspension if a driver has an open review, so staff can finish the review first | Proposed |

## 15. Open questions

| # | Question | Owner | Raised |
|---|---|---|---|
| 1 | Who sends the day 0, 7 and 12 expiry reminders: this feature (six roles, three channels) or missing-document-reminders 5.3 (seven groups, Email and SMS)? Today both would | Developer | 2026-12-09 |
| 2 | driver-activation 6 and missing-document-reminders 5.3 say an unapproved replacement does not stop suspension. Align them with the pause rule | Developer | 2026-12-09 |
| 3 | driver-activation sends its suspension notice to seven groups. Which notice wins for an automatic expiry suspension, and is it sent once? | Developer | 2026-12-09 |
| 4 | Do the health certificate and address proof types get an expiry date field in document-upload? Today only licence and police verification do | Developer | 2026-12-09 |
| 5 | ~~The page has no in-app notification channel or table.~~ Answered 2026-12-09: kyc-notifications ships Email and SMS only, in-app is later | Developer | 2026-12-09 |
| 6 | A suspended driver cannot sign in, yet replacement upload must continue after suspension. How does a suspended driver upload? | Developer | 2026-12-09 |
| 7 | How does a replacement link to the expired document or category? document-upload allows one active document per single-use type | Developer | 2026-12-09 |
| 8 | What exactly do the DEO and Support see where 2.2 says "per profile permissions"? | Developer | 2026-12-09 |
| 9 | After a countdown resumes with little time left, are missed day 7 or day 12 reminders sent, or only the next due one? | Developer | 2026-12-09 |
| 10 | When a replacement is approved and no other restriction remains, does the Validator's approval set KYC back to `approved`, or does a full re-KYC decision follow? | Developer | 2026-12-09 |
| 11 | Which timezone is configured, and what cut-off time counts as "the expiry date" (start or end of the day)? | Developer | 2026-12-09 |

## 16. Changelog

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-12-09 | First spec from the developer's written requirement. Developer's 40 acceptance criteria kept. |
| 1.1.0 | 2026-12-09 | In-app notifications deferred to match kyc-notifications (Email and SMS only in V1); delivery goes through the shared notification service; open question 5 closed. The appendix is unchanged. |

## Appendix: original description

Document Expiry --- Feature Specification

1. Feature Information
Feature name: Document Expiry
Feature slug: document-expiry
Parent feature: Add a Driver
Parent version context: v1.6.0
Feature number: #8
Status: Not Started
Specification type: New feature specification
Primary pages: Driver Dashboard, Driver Profile View, KYC Review
Background processing: Shared scheduled background job and existing notification infrastructure

2. Purpose
The Document Expiry feature monitors the expiry dates of Driver documents, notifies the relevant stakeholders before and after expiry, updates KYC status when a mandatory document requirement is no longer satisfied, and automatically suspends an account when the applicable post-expiry grace period has elapsed without an approved, valid replacement.

The feature must keep three concepts separate:
1. Document validity: whether a document is within its valid date range and has been approved.
2. KYC status: whether the Driver's submitted documentation satisfies the existing KYC workflow.
3. Account status: whether the Driver can access the Driver portal and services.
Document approval does not automatically reactivate an account. Account activation and reactivation remain owned by the existing Driver Activation feature.

3. Scope
3.1 In scope
- Monitor all document types that support an applicable expiry date, including mandatory and optional document types.
- Store and track the expiry date supplied at upload.
- Start authoritative expiry monitoring only after KYC approval.
- Send advance, expiry-day, grace-period, and suspension notifications.
- Change KYC to pending on the expiry date when a mandatory requirement is no longer satisfied.
- Track an independent 15-day grace period for each affected mandatory document requirement.
- Pause the remaining grace-period countdown when a replacement is uploaded before its deadline and is awaiting KYC review.
- Resume the preserved remaining countdown if that replacement is rejected or sent back for correction.
- Automatically suspend the Driver account when an applicable grace-period deadline is breached without an approved, valid replacement.
- Continue monitoring documents on suspended and deactivated accounts.
- Display expiry and replacement information on existing pages.
- Maintain audit history and notification delivery history.
- Allow Admin and Super Admin to retry failed notification channels individually.

3.2 Out of scope
- KYC approval, rejection, or correction decisions; these remain on the existing KYC Review workflow.
- Manual account activation or reactivation; these remain in Driver Activation and Driver Profile View.
- Automatic account reactivation after replacement approval.
- Manual extension, reset, or override of the 15-day grace period.
- A separate Document Expiry page.
- Changes to the existing document-upload workflow beyond the integration needed to record and evaluate replacement uploads.
- Changes to the Missing Document Reminders feature. Missing Document Reminders must not perform document-expiry KYC or account-status transitions.

4. Document Monitoring Rules
4.1 Which documents are monitored
Monitor every document type that supports an applicable expiry date, including:
- Driving Licence
- Police Verification
- Health Certificate
- Address Proof, where the selected document type has an expiry date
- Any other mandatory or optional document type that supports an expiry date
A document without an applicable expiry date is not included in expiry processing.

4.2 Uploaded expiry date and authoritative expiry date
Use the agreed Option C --- track both stages approach:
1. When a Driver uploads a document, store the expiry date entered by the Driver as an unverified uploaded expiry date.
2. Do not start authoritative expiry monitoring from that unverified date.
3. Once the KYC Validator approves the document, the approved document's expiry date becomes authoritative and expiry monitoring begins.
4. A rejected or correction-requested document does not qualify as an approved, valid document.
5. Preserve the uploaded value and approval-related record for audit purposes; do not silently treat an unapproved date as authoritative.
The implementation must follow the existing document model and approval workflow. Do not introduce duplicate fields if equivalent fields already exist.

4.3 Mandatory versus optional documents
All documents with expiry dates are monitored and can generate notifications.
However:
- An expired mandatory document can affect KYC and account status only when the corresponding mandatory requirement is no longer satisfied.
- An expired optional document is tracked and generates notifications, but does not change KYC status, start a suspension countdown, or cause account suspension.
- Optional document expiry must not invalidate an otherwise satisfied mandatory requirement.

4.4 Document-category satisfaction
Where a mandatory category can be satisfied by more than one document, the category remains satisfied while at least one document in that category is both approved and valid.
Example:
- Address Proof A expires.
- Address Proof B remains approved and valid.
- The Address Proof category remains satisfied.
- Expiry of Address Proof A alone must not change KYC to pending or start an account-suspension countdown for that category.
If the last approved, valid document satisfying a mandatory category expires or otherwise ceases to qualify, that category becomes unsatisfied and the expiry workflow applies.
When one replacement is approved, clear only the restriction for the corresponding document/category. Do not clear unrelated expiry restrictions.

5. Expiry Timeline and Business Rules
5.1 Advance notification
- Send an advance expiry notification two calendar months before the authoritative expiry date.
- The notification is generated only for an approved document with an authoritative expiry date.
- Apply the same monitoring and notification rule to mandatory and optional documents.
- If the document is already expired when it first becomes authoritative, process the overdue state rather than generating a misleading future advance reminder.
The implementation must use a consistent project timezone and calendar-date calculation. Do not approximate two calendar months as a fixed number of days.

5.2 On the expiry date
For an approved document reaching its authoritative expiry date:
1. Record the document-expiry event.
2. Send the expiry notification.
3. Re-evaluate whether the corresponding mandatory requirement is still satisfied by another approved, valid document.
4. If the mandatory requirement is no longer satisfied:
   - Change KYC status to pending on the expiry date, unless KYC is already pending.
   - Record the reason and status transition using the existing KYC status-history mechanism.
   - Start an independent 15-calendar-day grace period for that affected requirement.
5. If another approved, valid document still satisfies the category, do not change KYC or start a suspension countdown for that category.
6. If the document is optional, do not change KYC or account status and do not start a suspension countdown.
The 15-day period is a grace period before possible account suspension. It is not a delay before the KYC status change.

5.3 Independent document deadlines
Each affected mandatory document requirement has its own expiry date and 15-day grace-period timeline.
- Do not combine multiple document deadlines into one shared countdown.
- Do not reset one document's timeline when another document is replaced.
- If any applicable requirement reaches its deadline without an approved, valid replacement, the account becomes eligible for automatic suspension.
- The system must suspend at the first applicable breached deadline; it must not wait for all expired documents to reach their deadlines.
- Other document timelines continue to be tracked independently after an account is suspended.

5.4 Replacement upload before the deadline
If the Driver uploads a replacement for an affected mandatory document before the remaining grace-period countdown expires:
1. Pause that requirement's countdown while the replacement is awaiting KYC review.
2. Preserve the exact remaining countdown at the time of upload.
3. Do not reset the original 15-day grace period.
4. If the replacement is approved:
   - Clear the corresponding expiry restriction.
   - Stop that requirement's countdown.
   - Re-evaluate whether the mandatory category is satisfied.
   - Do not automatically reactivate an account that is already suspended.
5. If the replacement is rejected or sent back for correction:
   - Resume the previously preserved remaining countdown.
   - Do not restart a new 15-day period.
6. If the Driver uploads another replacement while time remains, pause the same remaining countdown while that new replacement is pending review.
7. Repeated replacement attempts must never reset or extend the original grace period.
A replacement upload alone does not count as approval and does not clear the document-expiry restriction.

5.5 Replacement upload after the deadline
The actual deadline is authoritative, not the time at which the scheduled background job happens to execute.
- If the 15-day deadline has already passed, a replacement uploaded afterward does not erase the breach.
- The system must process the overdue suspension even if the scheduled job runs later than expected.
- The late replacement may still be submitted to the existing KYC Review workflow.
- Approval of a late replacement clears the corresponding document restriction but does not automatically reactivate the account.
- Admin or Super Admin must reactivate the Driver through the existing Driver Activation workflow.
The implementation must compare authoritative upload timestamps and deadline state, rather than relying only on job execution time.

5.6 Automatic account suspension
If an applicable mandatory requirement reaches the end of its 15-day grace period and no approved, valid replacement exists:
- Automatically change account status to suspended.
- Record the automatic status change and system-generated reason in the existing account-status history.
- Identify the document or mandatory requirement that caused the suspension.
- Retain the Driver's data and document history.
- Enforce the existing suspended-account access restrictions: the Driver must not be able to log in or use protected Driver portal/job functionality.
- Do not automatically reactivate the account after a replacement is approved.
If the account is already suspended, do not create a duplicate suspension transition. Continue processing and recording other document-expiry events independently.
If the account is deactivated, do not change it to suspended merely because another document expires. Continue monitoring and notifying, but preserve the existing account status.

5.7 KYC already pending
If KYC is already pending for another reason when a mandatory document expires:
- Keep KYC as pending.
- Do not create a duplicate KYC status transition.
- Record the new document-expiry event separately.
- Start and track the new document's independent 15-day deadline if the mandatory requirement is no longer satisfied.
- The account suspension decision must consider every applicable outstanding deadline.

5.8 Suspended and deactivated accounts
Continue document-expiry monitoring for Drivers whose account status is suspended or deactivated.
- Continue tracking applicable expiry dates and replacement status.
- Continue sending applicable notifications.
- Do not create duplicate suspension events.
- Do not automatically reactivate the account.
- Preserve the existing account status.
- Allow document replacement and KYC review to continue through existing workflows, subject to existing access and authorization rules.

6. Grace-Period Reminder Schedule
For an affected mandatory requirement with an active, unpaused 15-day grace period, send:
- Day 0: Document expiry and, where applicable, KYC-pending notification
- Day 7: Follow-up reminder
- Day 12: Final reminder, three days before the 15-day deadline
Rules:
- The schedule is based on each document requirement's own expiry date and countdown.
- If a timely replacement is pending KYC review, pause reminders tied to that paused countdown.
- If the replacement is rejected or returned for correction, resume reminders according to the remaining countdown.
- Do not send duplicate reminders for the same event/cycle.
- Optional documents receive expiry notifications but do not receive mandatory-document suspension countdown reminders.

7. Notifications
7.1 Recipients
Send notifications to the following six roles:
1. Driver
2. KYC Validator
3. Associated Data Entry Operator
4. Admin
5. Super Admin
6. Support
Sales & Marketing users are explicitly excluded.
For the associated Data Entry Operator, notify only the relevant user(s) associated with the Driver/application. Avoid duplicate recipients when a person is associated through more than one relationship.
Apply role-based recipient filtering and existing notification permissions.

7.2 Events
The six-role recipient matrix applies to:
- Two-month advance expiry reminder.
- Document expiry date reached.
- Day 7 and day 12 grace-period reminders, where applicable.
- Automatic account suspension at the applicable deadline.
- Replacement document approval.
The system may also use existing workflow notifications for replacement rejection/correction outcomes, where supported by the current notification design. Do not create duplicate notifications if the existing KYC workflow already sends the same event.

7.3 Channels
Use all three channels:
- Email
- SMS
- In-app notification
Track delivery independently for each channel. Failure in one channel must not prevent attempts through the other channels.

7.4 Notification content
Driver-facing notifications should clearly state:
- Which document is expiring or expired.
- Its expiry date.
- Whether the document is mandatory or optional.
- The action required, where applicable.
- The remaining grace period and applicable deadline for mandatory requirements.
- How to upload or replace the document through the existing Driver Dashboard workflow.
- Whether a replacement is awaiting review, rejected, or approved.
Staff-facing notifications should include operational context permitted for the recipient's role:
- Driver/application reference.
- Document type and relevant expiry date.
- KYC status and account status, where relevant.
- Replacement review state.
- Remaining countdown or deadline.
- Required staff action, if any.
Do not include full Aadhaar numbers or other restricted sensitive document values in notification content.

7.5 Delivery, retries, and failures
- Reuse the existing notification infrastructure, outbox, retry, and delivery-status patterns.
- Track each channel independently.
- Admin and Super Admin can manually retry failed Email, SMS, or in-app notifications individually.
- Retrying one failed channel must not resend channels that succeeded.
- Record retry actor, timestamp, channel, attempt, and result.
- Automatic retry behaviour must remain supported by the existing infrastructure.
- Notification failure must never roll back or prevent a valid document, KYC, or account-status transition.
- Use idempotency/deduplication so repeated jobs or event processing do not create duplicate notifications.

8. UI and Page Responsibilities
Do not create a separate Document Expiry page. Integrate the feature into these existing pages.
8.1 Driver Dashboard
Show the Driver:
- Documents approaching expiry.
- Expired documents.
- Document expiry dates.
- Mandatory or optional classification, where useful.
- Individual grace-period countdowns and deadlines for affected mandatory requirements.
- Whether a replacement has been uploaded and is pending KYC review.
- Whether the countdown is active or paused.
- Rejection/correction outcome and the next required action.
- Upload/replace action using the existing document-upload workflow.
- Overall compliance indicator showing the earliest applicable suspension deadline.
Do not expose internal notes, restricted Aadhaar information, or staff-only notification/audit details.

8.2 Driver Profile View
Show authorized staff:
- All monitored documents and their authoritative expiry dates.
- Mandatory/optional classification.
- Document-level expiry state.
- Independent grace-period start, remaining time, and deadline.
- Whether a countdown is active or paused, and why.
- Replacement upload and KYC review history.
- Which requirement caused or may cause account suspension.
- Overall earliest applicable suspension deadline.
- Relevant expiry event and notification history.
- Delivery state for Email, SMS, and in-app channels.
Respect existing role-based visibility and data masking. Internal notes and restricted document values must not be exposed to unauthorized roles.

8.3 KYC Review
For KYC Validators, integrate expiry context into the existing review workflow:
- Show the approved document's authoritative expiry date.
- Clearly identify replacement documents.
- Show the original expired document and its related replacement history.
- Show whether the replacement is being reviewed during a paused grace-period countdown.
- Preserve existing KYC review actions and authorization.
- Do not add account activation/reactivation actions to KYC Review.

9. Audit and History
Reuse the existing append-only driver_status_history and document/audit history mechanisms. Do not create duplicate history systems if equivalent infrastructure exists.
Record at minimum:
- Document expiry detected.
- Advance expiry notification due/sent.
- Document expiry reached.
- Mandatory requirement became unsatisfied.
- KYC status changed to pending, including reason and source.
- KYC was already pending and no duplicate transition was created.
- Grace period started.
- Replacement uploaded.
- Grace-period countdown paused, including remaining time.
- Replacement approved and corresponding restriction cleared.
- Replacement rejected or returned for correction and countdown resumed.
- Grace-period deadline breached.
- Automatic account suspension, including system actor/source and reason.
- Notification delivery and retry events.
Each event should include relevant Driver/application/document references, event type, timestamp, source/actor, and outcome. Keep audit records append-only. Never include full Aadhaar values in history entries.

10. Background Processing and Reliability
10.1 Schedule
Use a daily scheduled background job for expiry processing.
The job must handle:
- Two-month advance notifications.
- Expiry-date processing.
- Day 7 and day 12 reminders.
- Grace-period deadline evaluation.
- Overdue automatic suspension.
- Recovery from missed or delayed job executions.
Use the existing scheduled-job conventions and protect the endpoint/job using the project's established CRON_SECRET or equivalent secret mechanism.

10.2 Idempotency and authoritative rechecks
- Job execution must be idempotent.
- Repeated execution must not duplicate status transitions, expiry events, or notifications.
- Recheck authoritative document approval, expiry, replacement, KYC, and account records immediately before processing each action.
- Use database-safe updates/transactions and concurrency protection consistent with existing project patterns.
- A delayed job must process all overdue events based on their actual due dates.
- A late replacement upload must not avoid a deadline breach that already occurred.
- A timely replacement upload must pause the countdown even if the scheduled job runs after the upload.
- Store enough persisted state to recover the correct remaining countdown after a process restart or job failure.
- Use a consistent timezone and explicit calendar-day calculations.

11. Permissions and Security
- Reuse existing authentication, authorization, and role-based access controls.
- Driver can view only their own expiry information and upload replacements through existing authorized workflows.
- KYC Validator can review replacement documents through KYC Review.
- Admin and Super Admin can view authorized operational details and manually retry failed notification channels.
- Data Entry Operator receives relevant notifications and sees only the information allowed by existing role permissions.
- Sales & Marketing receives no Document Expiry notifications and must not gain new feature access through this specification.
- Support visibility follows existing role permissions.
- No role receives new account activation/reactivation permission from this feature.
- No manual grace-period extension, reset, or override is permitted in V1.
- Preserve document privacy, Aadhaar masking, and existing API-level authorization.
- Never rely only on frontend hiding; enforce all permissions and status rules in backend APIs/jobs.

12. Dependencies and Reuse
Reuse and integrate with:
- Add a Driver document-upload workflow.
- Existing document types and mandatory/optional configuration.
- Existing KYC Validator review and approval workflow.
- Existing KYC status and account status models.
- Existing append-only driver_status_history.
- Driver Profile View.
- Driver Dashboard.
- Existing notification templates, outbox, Email, SMS, and in-app delivery.
- Existing retry and audit infrastructure.
- Existing scheduled-job/cron conventions and CRON_SECRET.
- Driver Activation for account suspension enforcement and manual reactivation rules.
- Missing Document Reminders only for shared infrastructure where appropriate; do not duplicate or merge its business rules.
Before implementation, inspect the current schema and services. Reuse existing fields, enums, event handlers, and job patterns where possible. Do not introduce duplicate fields or parallel status-history/notification systems without a demonstrated gap.

13. Acceptance Criteria
(40 criteria. Reproduced in section 12 above.)

14. Must Have
(23 items. Reproduced in section 7.1 above.)

15. Must Not Have
(18 items. Reproduced in section 7.2 above.)

16. Implementation Checks Before Development
The following are implementation checks, not additional business decisions:
1. Confirm the current document schema's expiry-date field and whether it distinguishes uploaded from approved values.
2. Confirm how document types identify mandatory versus optional requirements and how alternative documents satisfy a category.
3. Confirm the exact KYC status enum and existing KYC transition service.
4. Confirm the account status enum and the existing automatic suspension/session-revocation enforcement from Driver Activation.
5. Confirm the existing driver_status_history event/source conventions.
6. Confirm the existing notification outbox, templates, delivery tracking, retry, and in-app notification patterns.
7. Confirm the project's timezone and calendar-date utility conventions.
8. Confirm the existing cron/scheduler deployment pattern and secret protection.
9. Confirm how replacement documents are linked to the expired document or mandatory category.
10. Confirm that the job can persist and recover a paused countdown's remaining time without resetting the original deadline.
Do not assume a new database field, endpoint, enum, or scheduled-job architecture until the existing implementation has been inspected. Follow the repository's CLAUDE.md, optimize.md, and established project conventions before implementation.
