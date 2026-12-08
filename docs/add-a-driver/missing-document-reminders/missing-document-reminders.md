---
feature: Missing Document Reminders
slug: missing-document-reminders
page: Add a Driver (../add-a-driver.md, v1.6.0)
status: Draft
version: 1.0.0
created: 2026-12-08
updated: 2026-12-08
roles_source: docs/roles.md (v3.0.0)
---

# Missing Document Reminders

Part of [Add a Driver](../add-a-driver.md). A shared background job that tells the Driver and seven groups of staff when a mandatory document is missing, invalid, rejected, expired or needs correction. It sends Email and SMS reminders, gives the Driver an in-app list of what is outstanding, and gives authorized staff reminder and delivery tracking. It only reminds. It never approves, rejects, changes KYC status, changes account status or submits an application.

## 1. Overview

| Item | Value |
|---|---|
| Purpose | Detect outstanding mandatory documents, send an initial reminder, 7-day follow-ups and a final reminder 3 days before a deadline, show the Driver what is outstanding, and let staff track delivery |
| Users | Driver (receives and sees the in-app list). KYC Validator, enrolling Data Entry Operator, enrolling Sales & Marketing, Admin, Super Admin, Support (receive). Admin and Super Admin also retry failed delivery |
| Place on the page | Shared background job (daily). The Driver view sits on the Driver Dashboard. The staff view sits on the Driver Profile View. Neither is on the Add a Driver form |
| First release | Yes |

## 2. Roles

Same as page unless listed here.

### 2.1 Role table

| Role | View | Create | Edit | Delete | Notes |
|---|---|---|---|---|---|
| Driver | Own outstanding requirements (Driver Dashboard) | ❌ | ❌ | ❌ | Uploads and replacements use the existing document-upload flow, not this feature |
| Customer | ❌ | ❌ | ❌ | ❌ | Never a recipient |
| Data Entry Operator | Enrolling DEO only, per Driver Profile View permissions | ❌ | ❌ | ❌ | Receives reminders for drivers they enrolled |
| Sales & Marketing | Enrolling user only, per Driver Profile View permissions | ❌ | ❌ | ❌ | Receives reminders for drivers they enrolled. No access to the Documents tab (document-upload), so the message names the requirement only |
| KYC Validator | ✅ per Driver Profile View permissions | ❌ | ❌ | ❌ | Receives reminders |
| Admin | ✅ full reminder and delivery history | ❌ | ❌ | ❌ | Manual retry of failed Email or SMS (`driver.document_reminder.retry`, proposed) |
| Super Admin | ✅ full reminder and delivery history | ❌ | ❌ | ❌ | Same as Admin |
| Support | ✅ per Driver Profile View permissions | ❌ | ❌ | ❌ | Receives reminders. Sees requirement names and deadlines only |
| Contributor | ❌ | ❌ | ❌ | ❌ | Never a recipient |
| Vendor, Company | ❌ | ❌ | ❌ | ❌ | Permissions TBD in roles.md. Not recipients |

No role can pause, stop, edit or delete a reminder in this release.

### 2.2 Field visibility (only what differs from or extends the page)

| Field or section | Driver | DEO (enrolling) | Sales & Mktg (enrolling) | KYC Validator | Admin | Super Admin | Support |
|---|---|---|---|---|---|---|---|
| Outstanding requirement names and reasons | Driver-appropriate reason | ✅ | Name only | ✅ | ✅ | ✅ | Name only |
| Per-document deadline and days left | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Reminder state and last sent date | ✅ last sent | Per profile permissions | Per profile permissions | Per profile permissions | ✅ | ✅ | Per profile permissions |
| Email and SMS delivery status per recipient | ❌ | Per profile permissions | ❌ | Per profile permissions | ✅ | ✅ | Per profile permissions |
| Full reminder history and stop reason | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ |
| Internal notes, complaint or investigation details | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Aadhaar number, document contents, private file URLs | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

Masking happens in the API. Open question 4 asks for the exact staff view per role.

### 2.3 Roles affected without using the feature

| Event | Who | Channel |
|---|---|---|
| Initial reminder, 7-day follow-up or final reminder for outstanding mandatory documents | Driver, KYC Validator, enrolling Data Entry Operator, enrolling Sales & Marketing, Admin, Super Admin, Support | Email + SMS, each tracked separately |
| New missing requirement found between cycles | Same seven groups | Immediate Email + SMS |
| Both Email and SMS impossible (no valid contact) | Authorized staff see the reminder as undelivered | Driver Profile View |

Enrolling DEO and enrolling Sales & Marketing means only the staff member who created the driver. A person who qualifies through more than one route gets one message per channel.

## 3. Feature breakdown

| # | Step | Detail | Release |
|---|---|---|---|
| 1 | Detect outstanding requirements | Daily job plus events (upload, review decision, expiry, submit) read the authoritative document and KYC records. Only the five mandatory requirements count. Address Proof and Education need at least one approved, valid document | First |
| 2 | Work out deadlines | Draft: none. Submitted: 30 days from the initial submission, never reset. Expired document: 15 days from the expiry date | First |
| 3 | Schedule | Initial reminder when found, follow-up every 7 calendar days, final reminder 3 calendar days before a deadline (not for drafts) | First |
| 4 | Consolidate | One reminder per Driver per cycle listing every outstanding requirement with its own deadline | First |
| 5 | Resolve recipients | Driver, validator, enrolling DEO, enrolling Sales & Marketing, Admin, Super Admin, Support. Deduplicate | First |
| 6 | Send and track | Email and SMS independently, per recipient. Retry through existing notification infrastructure | First |
| 7 | Driver in-app view | Driver Dashboard list: name, reason, deadline, days left, existing upload or replace action, last reminder date | First |
| 8 | Staff tracking view | Driver Profile View: outstanding items, deadlines, history, delivery status, state, stop reason | First |
| 9 | Manual retry | Admin and Super Admin retry a failed channel on the existing record | First |
| 10 | Stop | Requirement satisfied, application formally closed or abandoned, or terminal state. Cancel pending work, keep history | First |

Dependencies: [document-upload](../document-upload/document-upload.md) (requirements, document state), [kyc-status-tracking](../kyc-status-tracking/kyc-status-tracking.md) (30-day rule, initial submission date), `document-expiry` (expiry and 15-day rule, not yet specified), [driver-activation](../driver-activation/driver-activation.md) (suspension), `kyc-notifications` (not yet specified), Driver Dashboard and Driver Profile View pages (not yet specified), the existing notification, outbox and job infrastructure.

## 4. API and routing

### 4.1 Routing

| Item | Value |
|---|---|
| Route | None on the Add a Driver page. The Driver view is a block on the Driver Dashboard. The staff view is a block on the Driver Profile View |
| Added params, anchors or child routes | None. The upload action opens `/application?tab=documents` for the Driver (page route) |
| Back button / unsaved changes | Not applicable. Read only views |

### 4.2 API

| Purpose | Method | Path | In page contract | New / existing |
|---|---|---|---|---|
| List outstanding mandatory requirements (Driver own, staff role filtered) | GET | `/drivers/:driverId/document-requirements` | No | New, added to the page |
| Reminder history and delivery status | GET | `/drivers/:driverId/document-reminders` | No | New, added to the page |
| Retry one failed channel delivery | POST | `/drivers/:driverId/document-reminders/:reminderId/deliveries/:deliveryId/retry` | No | New, added to the page. Admin, Super Admin |
| Run the daily reminder job | POST | `/jobs/missing-document-reminders` | No | New. Path follows the existing job convention (check). Protected by `CRON_SECRET` |

### 4.3 API behaviour

| Concern | Handling |
|---|---|
| Job authentication | `CRON_SECRET` checked on every call. Missing or wrong secret gets 401. No public trigger |
| Job idempotency | Re-running for the same period creates no new cycle and no duplicate delivery. State is persisted (last sent, next due), never in memory |
| Delivery idempotency key | Driver or application, reminder cycle, requirement and deadline set, recipient, channel. Unique in the database |
| Recheck before send | The job reads document, application and KYC state again just before sending. A document approved a moment earlier is dropped from the message. If nothing is outstanding, the send is cancelled |
| Retry of a failed channel | Same reminder and delivery record. A delivered channel gets 409 "Already delivered". Actor and time recorded |
| Concurrent retry | Second request gets 409 using the delivery record's `updated_at` |
| Channel independence | Email failure never blocks SMS, and the reverse |
| Notification failure | Never changes application, document, KYC or account status |
| Role filtering | Fields returned per 2.2. Frontend visibility is not authorization |
| Timezone | One configured timezone for all date maths and send times (open question 6) |

## 5. Data

### 5.1 Fields

| Section | Field | Mandatory | Type | Validation |
|---|---|---|---|---|
| Reminder | Driver and application reference | Yes | Reference | Must exist |
| Reminder | Requirement (licence, address proof, police verification, education, health) | Yes | Enum | Mandatory set only. PAN and employment never |
| Reminder | Document reference (if one exists) | No | Reference | ID only, never contents or file URLs |
| Reminder | Reason (missing, invalid, rejected, expired, changes requested) | Yes | Enum | From the authoritative record, never from free text notes |
| Reminder | Driver-visible correction reason | No | Text | From the validator's driver-appropriate reason. Internal notes excluded |
| Reminder | Deadline | No | Date | None for a draft |
| Reminder | Sequence (initial, follow-up, final) and cycle number | Yes | Enum, number | |
| Reminder | State (active, stopped), stop reason | Yes | Enum, text | `paused` is not used in V1 |
| Delivery | Recipient, channel (email, sms) | Yes | Reference, enum | One row per recipient per channel |
| Delivery | Status (pending, sent, failed, skipped), safe reason, attempt count, timestamps | Yes | Mixed | Safe reason never holds the phone or email |
| Delivery | Retry actor and time | No | Reference, timestamp | Admin or Super Admin only |

### 5.2 Tables and migrations

| Table | New / existing | Purpose |
|---|---|---|
| `document_reminders` | New (proposed) | One row per Driver per reminder cycle: requirements snapshot (ids, reasons, deadlines), sequence, state, stop reason, next due |
| `document_reminder_deliveries` | New (proposed): or reuse `notifications` | One row per recipient per channel: status, attempts, idempotency key, retry actor. Reuse `notifications` if it holds these columns |
| `DriverDocument`, `Driver`, `DriverKycCheck`, `DriverKycDecision` | Existing | Read only. Source of truth for what is outstanding |
| `driver_status_history` | Existing (proposed by page) | Read only. Initial submission date |
| `AuditLog` | Existing | Manual retries and staff views of reminder history |
| `MasterListItem` | Existing: check | Document requirement names |

Reminder and delivery rows are never edited or deleted through the app.

### 5.3 Validation

| Rule | Where (app / API / both) |
|---|---|
| Only mandatory requirements create reminders | API |
| Approved and valid document required to satisfy a requirement. Pending does not count | API |
| One reminder per Driver per cycle, per recipient, per channel | API |
| Retry only on a failed delivery, only by Admin or Super Admin | API |
| `CRON_SECRET` on the job | API |
| Role-based field filtering | API |

### 5.4 Sensitive data

| Data | Handling |
|---|---|
| Aadhaar number | Never in messages, in-app view, logs or history |
| Internal notes, complaint or investigation details | Never in any Driver message or response |
| Phone and email of recipients | Not stored in reminder rows. Looked up at send time. Failure reasons are safe text |
| Document contents and private URLs | Never. Document IDs only |
| Tokens, OTPs, passwords, credentials, payment details | Never |
| Staff retry | Audit logged with actor and time |

## 6. Error handling

Page errors apply. Feature-specific cases:

| Case | What the user sees | Source |
|---|---|---|
| Missing or wrong job secret | 401, no detail | Developer |
| Retry on an already delivered channel | 409 "This message was already delivered." | *(derived)* |
| Retry by a role other than Admin or Super Admin | 403 "You don't have access to this action." | Developer |
| Driver has no valid phone | SMS marked failed or skipped, Email continues. Staff see "No valid phone number" | Developer |
| Driver has no valid email | Email marked failed or skipped, SMS continues. Staff see "No valid email address" | Developer |
| No valid contact for any channel | Reminder kept as undelivered, flagged to authorized staff | Developer |
| Driver Dashboard list fails to load | "Couldn't load your document list. Try again." with Retry | *(derived)* |
| Nothing outstanding | "All your required documents are in order." | *(derived)* |

Source is `Developer` or `*(derived)*`.

## 7. Must have / must not have

### 7.1 Must have

1. Detect missing, invalid, rejected, expired and correction-required mandatory documents, drafts included.
2. Initial reminder when found, follow-up every 7 calendar days, final reminder 3 calendar days before a deadline.
3. 30-day deadline from the initial submission, never reset by resubmission or upload. 15-day deadline from the document expiry date. No deadline for a draft.
4. Notify the seven recipient groups by Email and SMS, with enrolling DEO and Sales & Marketing limited to the associated user.
5. Driver and staff messages written for their audience.
6. Driver Dashboard in-app list with reason, deadline, days left and the existing upload action.
7. Staff tracking in the Driver Profile View by role.
8. One consolidated reminder per Driver per cycle with per-document deadlines.
9. Automatic stop when satisfied or the application is formally closed or abandoned. Pending work cancelled, history kept.
10. Email and SMS tracked independently, retried without duplicates.
11. Manual retry by Admin and Super Admin only.
12. Daily idempotent job protected by `CRON_SECRET`, with persisted schedule state and a recheck before each send.
13. Reminder and delivery history kept for audit.
14. Role filtering and no sensitive data in messages.
15. Reuse existing document, KYC, application, notification and audit workflows.
16. Never change application, document, KYC or account status as a side effect.

### 7.2 Must not have

1. KYC approval, rejection or request changes.
2. Any KYC or account status change from sending or failing to send a reminder.
3. Account activation, deactivation, suspension or reactivation.
4. Fee collection, refunds, credential creation or sharing.
5. Automatic submission of a draft, or automatic abandonment from inactivity.
6. Reminders for PAN or Employment Documents.
7. Treating an uploaded but unapproved document as satisfying a requirement.
8. Resetting the 30-day timer, or applying it to a draft.
9. Manual pause or stop controls.
10. Duplicate reminders from job reruns, retries or multiple recipient paths.
11. Sending to every DEO or Sales & Marketing user instead of the enrolling one.
12. Exposing internal notes, Aadhaar numbers, tokens, private document URLs or document contents.
13. Deleting or editing reminder history when reminders stop.
14. An unprotected job trigger, or retry by an unauthorized role.
15. A second document upload workflow.

## 8. Reuse

| Item | Value |
|---|---|
| Reusable | Partly. The schedule, consolidation, delivery tracking and retry logic can serve any reminder. The mandatory set, recipients and message text are Mera Driver specific |
| Configurable parts | Follow-up interval (7 days), final reminder lead (3 days), deadlines (30 and 15 days), timezone, recipient groups, message templates |

## 9. Page linking questions

| # | Page question | Answer for this feature |
|---|---|---|
| 1 | Roles and visibility | Section 2. Driver sees own list. Seven groups receive. Admin and Super Admin retry |
| 2 | Driver vs staff | Yes. Driver message and view are action-oriented and driver-friendly. Staff messages are operational. Both are filtered |
| 3 | API endpoints | Four new endpoints (4.2). No existing endpoint changes |
| 4 | Status changes and notifications | Changes none. Notifies per 2.3 |
| 5 | Editing by stage | Not edited here. Reminders apply in draft, `changes_requested` and expiry. After a stop, history is read only |
| 6 | Sensitive data and audit | Document IDs and reasons only. Retry and staff views of history are audit logged |
| 7 | Browser storage | None |
| 8 | Error cases | Page cases plus section 6 |
| 9 | Progress % | No effect. Not counted |
| 10 | 360 px and keyboard | Driver Dashboard list must work at 360 px and by keyboard. The upload action is a real link or button |
| 11 | Tab gating | Not applicable. No form |
| 12 | 409 conflicts | Retry uses the delivery record's `updated_at`. A delivered channel returns 409 |
| 13 | Aadhaar masking | Aadhaar never appears in any reminder, view or log |
| 14 | Login or token link | Login. The Driver Dashboard needs a signed-in Driver. Messages link to sign-in, not a token link (open question 8) |
| 15 | Confidential fields | Expected Salary never appears. Internal notes hidden from the Driver |
| 16 | Status changes and history | None. Nothing written to `driver_status_history` |
| 17 | Account status | Does not change it. The 15-day suspension belongs to the expiry and activation workflow |

## 10. Conflicts with the page

| # | Conflict | Resolution |
|---|---|---|
| 1 | Page 2.2 gives Support no access to Documents, but the Support message carries "document details" | Change the feature: Support gets requirement names and deadlines only, no numbers, files or reasons |
| 2 | Page 2.3 has one reminder row with no draft, final reminder or per-role content | Update the page: row reworded in 2.3 |
| 3 | Page 2.2 has no row for reminder information in the Driver Profile View | Update the page: new row in 2.2 |
| 4 | The four endpoints in 4.2 are not in the page API table | Update the page: added to section 5 |
| 5 | Page 6.2 lists `notifications` only. Reminder cycles need their own table | Update the page: `document_reminders` added, delivery table reconcile with `notifications` |
| 6 | The page has no per-document verification state or a "closed or abandoned" state. Reminders depend on both | Leave as open questions 1 and 2 |
| 7 | Page 2.3 names "KYC Validator" for reminders. Validators are assigned only after submission, so a draft has none | Leave as open question 3 |
| 8 | Reminders stop when a terminal state blocks uploads. The page does not say which KYC or account states block uploads (`unapproved`, `suspended`, `deactivated`) | Leave as open question 2 |
| 9 | Page 6.7 says expiry sets KYC to `pending` and starts the 15-day clock. `document-expiry` (#8) is not specified yet | This feature only reads those dates. Dependency on `document-expiry`. Open question 9 |

## 11. Impact analysis

| Area | Impact |
|---|---|
| Frontend | Driver Dashboard block listing outstanding requirements, reason, deadline, days left, upload action, last reminder date. Driver Profile View block with role-filtered reminder history and delivery status. Retry button for Admin and Super Admin. 360 px layout, keyboard and screen reader support |
| Backend | Daily job, requirement detection, deadline rules, consolidation, recipient resolution with dedupe, delivery per channel with retry, recheck before send, event hooks on upload, review, submit and expiry, stop and cancel logic |
| API | Four new endpoints. `CRON_SECRET` on the job |
| Database | `document_reminders`, a delivery table or reuse of `notifications`, indexes on next due and the idempotency key. No change to documents, KYC or account tables |
| Error handling | Missing contacts, partial channel failure, retry conflicts, job reruns, race with approval |
| QA | Draft, submitted, `changes_requested` and expired scenarios. Day 0, 7, 12 and 27 timing. Category rules. Consolidation. Dedupe. Channel independence. Retry and 409. Role filtering. Job secret and idempotency. Timezone boundaries. No status change on any send or failure |

## 12. Acceptance criteria

| # | Given | When | Then | Source |
|---|---|---|---|---|
| 1 | A draft is missing a mandatory document | The condition is found | An initial reminder is sent | Developer |
| 2 | A draft with an outstanding requirement | 7 calendar days pass | A follow-up is sent, repeating until satisfied | Developer |
| 3 | A draft | Reminders are sent or shown | No 30-day deadline or auto-unapproval timer is shown or invented | Developer |
| 4 | A submitted application | The 30-day deadline is worked out | It uses the original initial submission date | Developer |
| 5 | A resubmission | It happens | The 30-day timer is not reset | Developer |
| 6 | A submitted application with outstanding requirements | It is 3 days before the 30-day deadline | A final reminder is sent | Developer |
| 7 | The 30-day mark passes | The job runs | Only kyc-status-tracking changes KYC status. This feature changes nothing | Developer |
| 8 | A required document expires with no approved replacement | The expiry date arrives | Reminders start and use the 15-day deadline | Developer |
| 9 | An expired document with no approved replacement | It is day 12 after expiry | A final reminder is sent | Developer |
| 10 | Day 15 after expiry | The existing process runs | The expiry or account workflow suspends. This feature does not | Developer |
| 11 | PAN or Employment Document is missing | The job runs | No reminder is created | Developer |
| 12 | One approved, valid Address Proof exists beside a rejected one | The job runs | The Address Proof requirement counts as satisfied. Same for Education | Developer |
| 13 | A document is uploaded and pending review | The job runs | The requirement is still outstanding and reminders continue | Developer |
| 14 | The status is `changes_requested` and a mandatory document is marked for correction | The reminder is built | It lists the document with the driver-appropriate reason | Developer |
| 15 | Several requirements are outstanding | A cycle runs | One consolidated reminder is sent per Driver, with each deadline | Developer |
| 16 | A reminder is due | Recipients are resolved | The seven groups get Email and SMS, and DEO and Sales & Marketing only the enrolling user | Developer |
| 17 | A Driver message is built | It is sent | It is action-oriented and has no internal notes or restricted details | Developer |
| 18 | The Driver opens the dashboard | Requirements are outstanding | Names, reasons, deadlines and the existing upload action are shown | Developer |
| 19 | Authorized staff open the Driver Profile View | Reminders exist | Tracking shows according to role | Developer |
| 20 | Email fails | SMS is sent | SMS is delivered and each channel is tracked on its own | Developer |
| 21 | A delivery failed | It is retried | It goes through existing infrastructure with no duplicate reminder | Developer |
| 22 | A phone or email is missing or invalid | The reminder is sent | The failure is recorded and visible to authorized staff | Developer |
| 23 | A channel failed and another succeeded | Admin or Super Admin retries | Only the failed channel is retried. Other roles cannot | Developer |
| 24 | Any role | They look for pause or stop | No such control exists | Developer |
| 25 | An application is formally closed or abandoned | The job runs | Future reminders stop and pending work is cancelled. History stays | Developer |
| 26 | A Driver is inactive | Time passes | The application is not marked abandoned | Developer |
| 27 | The job trigger is called | The secret is wrong, or the job is rerun | Wrong secret gets 401. A rerun creates no duplicates | Developer |
| 28 | Any send, failure or retry | It completes | No application, document, KYC or account status changes | Developer |
| 29 | Any message, view or history | It is read by any role | No Aadhaar number, internal notes, tokens, private URLs or document contents appear | Developer |
| 30 | Dates are calculated | Weekends, holidays or midnight apply | Calendar days count and one timezone is used | Developer |
| 31 | A document is approved just before send | The job rechecks | It is removed from the message, and the send is cancelled if nothing remains | *(derived)* |

## 13. New linking questions for the page

1. Does this feature send or schedule notifications, and for each one: who receives it, which channel, what stops it, how are duplicates prevented, and what happens when a contact detail is missing?

## 14. Claude recommendations

Suggestions only. Not requirements until the developer accepts them.

| # | Recommendation | Status |
|---|---|---|
| 1 | Keep one reminder row per cycle holding a snapshot of requirement IDs and deadlines, so a message can always be reproduced for audit | Proposed |
| 2 | Add a send window (for example 8am to 8pm in the configured timezone) so SMS does not arrive at night | Proposed |
| 3 | Limit the staff copy to one daily digest per recipient when they have many drivers, to avoid flooding validators and Admin | Proposed |
| 4 | Register DLT SMS templates for the Driver and staff messages early, with a short consolidated format | Proposed |
| 5 | Put the requirement logic in one shared service used by the job, the Driver Dashboard list and the staff view, so all three agree | Proposed |
| 6 | Set a retention period for reminder history in line with the DPDP review (page risk 2) | Proposed |

## 15. Open questions

| # | Question | Owner | Raised |
|---|---|---|---|
| 1 | Where is "approved and valid" stored per document? The page has KYC checks and decisions but no per-document verification state or per-document correction flag | Developer | 2026-12-08 |
| 2 | Which states count as "formally closed or abandoned" or "document submission no longer allowed"? Do `unapproved`, `deactivated` and `suspended` stop reminders, given an unapproved driver may resubmit? | Developer | 2026-12-08 |
| 3 | Who is the "KYC Validator" recipient: only the assigned validator, or every validator? A draft has no assigned validator | Developer | 2026-12-08 |
| 4 | Exactly what do KYC Validator, DEO, Sales & Marketing and Support see in the Driver Profile View (history, delivery status, state)? | Developer | 2026-12-08 |
| 5 | When a new requirement triggers an immediate reminder, do the other requirements' 7-day cycles stay on their own dates, or restart together? | Developer | 2026-12-08 |
| 6 | Which timezone is the configured one (Asia/Kolkata?) and where is it configured? | Developer | 2026-12-08 |
| 7 | How many automatic retries, at what intervals, before a delivery is final failed? The existing outbox is not described on the page | Developer | 2026-12-08 |
| 8 | Do messages carry a sign-in link to the dashboard? Which login does a Driver use before credentials exist (page open question 18)? | Developer | 2026-12-08 |
| 9 | After expiry, document-expiry will own the dates. Confirm the final reminder at day 12 uses its stored expiry date and that an active driver with an approved KYC is also reminded | Developer | 2026-12-08 |
| 10 | How long is reminder and delivery history retained? | Developer | 2026-12-08 |
| 11 | Staff recipients (validator, Admin, Super Admin, Support) get weekly messages for every driver with a gap. Is that volume intended, or should they get a digest? | Developer | 2026-12-08 |

## 16. Changelog

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-12-08 | First spec from the developer's written requirement. Developer's 30 acceptance criteria kept, 1 derived added. |

## Appendix: original description

Missing Document Reminders
Feature: missing-document-reminders
Parent feature: Add a Driver v1.6.0
Feature index: #7
Status: Not Started
Type: Shared background job
Specification status: New specification

1. Purpose
Missing Document Reminders informs the Driver and authorized staff when mandatory driver documents are missing, invalid, rejected, expired, or require correction.

The feature sends reminders through Email and SMS, provides the Driver with an in-app view of outstanding document requirements, and provides authorized staff with reminder and delivery tracking.

This feature is a reminder and notification capability only. It does not approve or reject KYC, change KYC status, activate or suspend an account, or submit an application.

2. Scope and boundaries
2.1 In scope
- Detect missing or invalid mandatory documents in applicable application states.
- Send an initial reminder when a missing-document condition is identified.
- Send follow-up reminders every 7 calendar days.
- Send a final reminder 3 calendar days before an applicable deadline.
- Use the existing 30-day initial-submission deadline for submitted applications.
- Use the existing 15-day post-expiry deadline for expired required documents.
- Send consolidated reminders when multiple documents are outstanding.
- Notify the seven specified recipient groups through Email and SMS.
- Show missing-document information to the Driver in the Driver Dashboard.
- Show operational reminder information in the authorized Driver Profile View.
- Track Email and SMS delivery independently.
- Retry failed delivery through existing notification infrastructure.
- Allow Admin and Super Admin to manually retry failed channels.
- Retain reminder and delivery history for audit.

2.2 Out of scope
- KYC approval, rejection, or request-changes decisions. These remain on the KYC Review page.
- Changing KYC status. Reminder delivery must never change KYC status.
- Account activation, deactivation, or suspension. These remain in the Driver Activation/account-management feature.
- Collecting fees, processing refunds, creating credentials, or sharing credentials.
- Automatically submitting a draft application.
- Automatically closing or abandoning an application because of inactivity.
- Manually pausing or stopping reminders.
- Sending reminders for optional PAN or Employment Documents.
- Replacing or bypassing the existing document-upload, KYC status tracking, or document-expiry workflows.

3. Mandatory and optional documents
Only mandatory document requirements trigger reminders.
- Driving Licence: Required; remind when missing, invalid, rejected, expired, or requiring correction
- Address Proof: At least one approved and valid document must exist
- Police Verification: Required; remind when missing, invalid, rejected, expired, or requiring correction
- Education Document: At least one approved and valid document must exist
- Health Certificate: Required; remind when missing, invalid, rejected, expired, or requiring correction
- PAN: Optional; never trigger a missing-document reminder
- Employment Documents: Optional; never trigger a missing-document reminder

3.1 Category-level requirements
Address Proof and Education Document are satisfied when at least one document in the relevant category is approved and valid.
- If one Address Proof is approved and another is pending or rejected, the Address Proof requirement remains satisfied.
- The same rule applies to Education Documents.
- Other pending or rejected documents in a category that already has an approved, valid qualifying document do not trigger reminders.
- If the qualifying approved document expires or becomes invalid, the category becomes incomplete and reminders resume.

4. When a document is considered missing
A mandatory document requirement is considered outstanding when no qualifying approved and valid document satisfies that requirement, or when the KYC Validator has requested correction or replacement.

Reminder conditions include:
1. A submitted application is identified as having a missing or invalid mandatory document.
2. KYC Validator sets the application/document workflow to changes_requested and identifies a mandatory document for correction or replacement.
3. A required document expires and there is no approved, valid replacement.
4. A draft application has a missing mandatory document, even though it has not yet been submitted.
The feature must use authoritative document and KYC records. It must not infer missing-document status from free-text notes.

4.1 Draft applications
- Draft applications that have never been submitted are eligible for reminders when a mandatory document is missing.
- The first reminder is sent when the missing-document condition is identified.
- Follow-up reminders are sent every 7 calendar days while the requirement remains outstanding.
- Draft applications do not have the 30-day KYC auto-unapproval timer because that timer starts only at initial submission.
- Do not invent or display a 30-day deadline for a draft.
- When all mandatory document requirements are satisfied, reminders stop, but the application remains in draft.
- The system must not submit the application automatically. The Driver must explicitly submit it.
- If the Driver later submits the application, the existing submission workflow starts the 30-day KYC timer from the initial submission date.

5. Reminder schedule and deadlines
All intervals use calendar days, including weekends and public holidays. The system must use one configured timezone consistently for date calculations and scheduled delivery.

5.1 General schedule
- Initial reminder: As soon as the missing/invalid mandatory document condition is identified.
- Follow-up reminders: Every 7 calendar days while the relevant requirement remains outstanding.
- Final reminder: 3 calendar days before the applicable deadline, where a deadline exists.
- Stop: When the relevant document requirement is satisfied, the application is formally closed/abandoned, or the existing workflow reaches a terminal state where document submission is no longer allowed.
For a newly identified missing document between scheduled cycles, send an immediate reminder. Include it in subsequent consolidated reminders as appropriate. Do not wait for the next 7-day cycle to inform the Driver about a newly identified missing requirement.

5.2 Submitted application: 30-day rule
- The existing 30-day period starts from the Driver's initial application submission.
- Resubmission does not reset or extend the original deadline.
- A final reminder is sent 3 calendar days before the original 30-day deadline if mandatory document requirements remain outstanding.
- At the 30-day mark, the existing KYC Status Tracking process owns the automatic KYC status change.
- Missing Document Reminders must not independently change KYC status.
- Stop reminders when the application reaches a terminal state where document submission is no longer allowed. If the existing workflow permits further document submission, follow that workflow rather than stopping prematurely.

5.3 Expired required document: 15-day rule
The existing document-expiry workflow owns the KYC and account-status consequences.
- Document expiry date (Day 0): KYC returns to pending under the existing expiry rule. Send the first missing-document reminder if no approved, valid replacement exists.
- Day 7 after expiry: Send follow-up reminder if no approved, valid replacement exists.
- Day 12 after expiry: Send final reminder, 3 days before the 15-day suspension deadline.
- Day 15 after expiry: Existing document-expiry/account lifecycle process handles automatic suspension if no approved replacement exists.
- The 15-day period is measured from the document expiry date.
- An uploaded but unapproved replacement does not prevent the existing automatic-suspension rule.
- Stop reminders for the document once its replacement is approved and valid.
- Missing Document Reminders must not change KYC status or suspend the account.

5.4 Draft deadline
Draft applications have no 30-day KYC deadline. Continue reminders every 7 calendar days until the mandatory document requirements are satisfied or the application is formally closed/abandoned. Do not send a final reminder tied to a deadline that does not exist.

6. Upload, review, and correction behaviour
- Uploading a document places it into the existing verification workflow; upload alone does not make it approved or valid.
- A document pending verification does not satisfy its mandatory requirement.
- Reminders for a document stop only after KYC Validator approval makes it valid, subject to category-level rules for Address Proof and Education Documents.
- If the document is rejected or changes are requested, reminders continue or resume for that requirement.
- If one document is corrected and approved, exclude it from subsequent reminders while continuing reminders for other outstanding mandatory requirements.
- Uploading or approving a document does not reset the original 30-day submission timer.
- Uploading or approving a replacement does not itself change KYC status or account status. Existing KYC and account lifecycle workflows remain authoritative.
- For changes_requested, include each mandatory document that is missing, rejected, expired, or explicitly marked for correction.
- Include the Validator's driver-appropriate correction reason where available. Never expose internal administrative notes.
- Do not include optional PAN or Employment Documents.

7. Multiple missing documents and consolidation
Send one consolidated reminder per Driver per reminder cycle rather than a separate message for every document.
Each reminder should:
- List all currently outstanding mandatory document requirements.
- Show a separate deadline for each document where deadlines differ.
- Exclude requirements already satisfied by an approved, valid document.
- Exclude optional documents.
- Avoid duplicate messages to the same recipient through the same channel for the same reminder cycle.
- Include a newly identified missing requirement in an immediate reminder rather than waiting for the next scheduled cycle.
The consolidation logic must preserve separate deadlines and reminder schedules for individual document requirements.

8. Recipients and channels
The parent page specifies seven recipient groups. Each receives reminders through both Email and SMS.
- Driver: Driver-friendly list of missing documents, deadlines, and upload/replace instructions
- KYC Validator: Operational document details and follow-up context
- Enrolling Data Entry Operator: Operational document details for the associated application
- Enrolling Sales & Marketing: Operational document details for the associated application
- Admin: Operational document details and deadline
- Super Admin: Operational document details and deadline
- Support: Operational document details needed to assist the Driver

8.1 Recipient resolution
- Enrolling Data Entry Operator and enrolling Sales & Marketing notifications go only to the user(s) associated with that Driver/application, not every user in the role.
- Resolve other recipients through the existing role/notification recipient infrastructure.
- Deduplicate recipients when one person qualifies through more than one route or role.
- Do not send to Customer or Contributor roles unless a separate approved requirement is added.

8.2 Audience-specific message content
Driver message: Missing/invalid mandatory document names. Deadline for each relevant requirement. Clear instructions to upload or replace documents through the existing application/Driver Dashboard. Driver-appropriate correction reason where available. No internal notes, complaint/investigation details, or sensitive administrative context.

Staff message: Driver/application reference. Outstanding mandatory document details. Per-document deadlines. Relevant operational context and correction reason, subject to role permissions. No full Aadhaar number, credentials, tokens, or document contents.

9. Driver in-app experience
The Driver Dashboard must provide an in-app view of outstanding mandatory document requirements in addition to Email and SMS reminders.
Show:
- Missing, invalid, rejected, expired, or correction-required mandatory document names.
- Driver-appropriate reason for each outstanding requirement, where available.
- Deadline and remaining calendar days when a deadline applies.
- Upload/replace document action using the existing document-upload workflow.
- Last reminder date/status where useful and permitted.
The in-app view must not expose internal administrative notes, complaint/investigation details, full Aadhaar numbers, or restricted staff-only information.
The reminder feature must not create a second document-upload workflow. Reuse the existing upload experience.

10. Staff-side reminder view
Show reminder information in the existing authorized Driver Profile View, subject to existing role permissions.
Staff-facing information may include:
- Currently missing/invalid mandatory documents.
- Document-specific deadlines.
- Reminder history and last sent date.
- Email and SMS delivery status separately.
- Reminder state: active, paused, or stopped.
- Reason a reminder stopped, where applicable.
Admin and Super Admin may view the full operational reminder history. Other staff see only the information permitted by their existing permissions. Do not create broader access merely because a user can receive a notification.
There are no manual pause/stop controls in V1.

11. Reminder lifecycle and stop conditions
The system automatically stops reminders for a requirement when:
- The relevant document is approved and valid.
- An Address Proof or Education Document category is satisfied by at least one approved, valid document.
- The application is formally closed or explicitly marked abandoned.
- The existing workflow reaches a terminal state where document submission is no longer allowed.
Additional rules:
- Pending verification is not approval; reminders continue for that outstanding requirement.
- A draft is not considered abandoned merely because the Driver has been inactive.
- Do not introduce an automatic inactivity-based abandonment rule.
- If no abandonment status/workflow exists, keep the application in its existing state and continue reminders while the requirement remains outstanding.
- A new application has its own independent reminder schedule.
- When an application is formally closed/abandoned, stop future reminders and cancel pending reminder work for that application.
- Retain reminder history and delivery records after reminders stop.
- No manual pause/stop action is available in V1.
- Admin and Super Admin can manually retry failed delivery, but cannot arbitrarily suppress reminders.

12. Notification delivery reliability
Email and SMS are independent channels.
- Failure in Email must not prevent SMS delivery, and failure in SMS must not prevent Email delivery.
- Track delivery status independently for each channel and recipient.
- Retry failed notifications using existing notification retry/outbox infrastructure.
- A failed notification must not change application, document, KYC, or account status.
- A successful channel must not be resent unnecessarily when retrying a failed channel.
- Retries must not create duplicate reminders.
- Use an idempotency key based on the application/Driver, reminder cycle, relevant document/deadline set, recipient, and channel, following existing infrastructure conventions.
- Preserve delivery attempts and final delivery status for audit.

12.1 Missing or invalid contact details
- Attempt delivery through every available valid channel.
- Invalid/missing phone number: record SMS as failed or skipped with a safe reason, and continue Email if valid.
- Invalid/missing email address: record Email as failed or skipped with a safe reason, and continue SMS if valid.
- If both are unavailable, retain the reminder as undelivered and make the issue visible to authorized staff.
- Do not silently discard the reminder.
- Contact-detail delivery failure must not change application or KYC status.

12.2 Manual retry
- Only Admin and Super Admin may manually retry failed Email/SMS delivery.
- Retry the existing reminder/channel record; do not create a new reminder cycle.
- Do not resend a channel that was successfully delivered.
- Record the Admin/Super Admin actor and retry timestamp.
- Other roles may view delivery status only according to their existing permissions.
- Manual retry must not alter document, application, KYC, or account status.

13. Background job and scheduling
This feature is shared as a background job.
- Reuse the project's existing scheduled-job architecture.
- The planned reminder processing job runs daily.
- Protect the scheduled endpoint/job trigger with CRON_SECRET, following existing project conventions.
- Do not expose an unprotected public trigger.
- The job identifies due initial reminders, 7-day follow-ups, and 3-day final reminders.
- Event-driven document/application changes should make newly identified missing requirements eligible for an immediate reminder; the background processor can deliver queued work using existing infrastructure.
- The job must be idempotent. Re-running it for the same period must not create duplicate reminder cycles or duplicate recipient/channel deliveries.
- Use persisted last-sent/next-due state or the existing notification scheduling mechanism; do not rely only on in-memory state.
- Handle timezone and calendar-day boundaries consistently.
- Cancel or skip pending work when the application is closed or the requirement is satisfied.
- Avoid race conditions between document approval, deadline processing, and reminder delivery by rechecking authoritative document/application state before sending.

14. Data and audit recommendations
Reuse existing document, application, KYC, notification, and audit models wherever possible. Do not create duplicate sources of truth.
The implementation should be able to determine and audit: Driver/application reference; document requirement/category and relevant document reference; why the requirement is outstanding (missing, invalid, rejected, expired, or changes requested); applicable deadline and reminder schedule; reminder cycle/sequence (initial, 7-day follow-up, final); recipient and channel; delivery status and attempt information; created/sent timestamps; stop/pause state and reason, where applicable; manual retry actor and timestamp.
Use document IDs/references, not document contents or private storage URLs, in reminder/audit records.
Reminder and delivery history must be retained according to existing audit/data-retention policies. Do not expose edit/delete functionality for reminder history through the application.

15. Security and privacy
- Apply existing role-based access controls to Driver Dashboard and Driver Profile View data.
- Driver sees only their own outstanding requirements and driver-visible reasons.
- Internal notes and complaint/investigation details must not appear in Driver responses or messages.
- Never include full Aadhaar numbers in reminder messages, in-app reminder views, logs, or reminder history.
- Do not include passwords, OTPs, access/refresh tokens, session secrets, payment credentials, or full document contents.
- Avoid exposing private document storage URLs in Email, SMS, or logs.
- Return only the fields each recipient role is authorized to see.
- Protect scheduled job execution using CRON_SECRET.
- Validate all reminder retry actions on the backend; frontend visibility alone is not authorization.

16. Dependencies and ownership boundaries
- document-upload: Mandatory document definitions, upload, document references, and verification state
- KYC Review: KYC Validator approval, rejection, and changes-requested decisions
- kyc-status-tracking: KYC status history and existing 30-day automatic KYC rule
- Document expiry workflow: Expiry-day KYC pending behaviour and 15-day post-expiry suspension rule
- Driver Activation: Account activation/deactivation/suspension/reactivation
- Driver Dashboard: Driver-facing in-app reminder view
- Driver Profile View: Authorized staff-side reminder tracking
- Existing notification infrastructure: Email/SMS delivery, retry/outbox, and recipient resolution
- Application lifecycle: Draft, submission, resubmission, closure, and abandonment states
The reminder feature consumes these workflows and records. It must not duplicate or override their decisions.

17. Acceptance criteria (30 criteria, reproduced in section 12 above)

18. Must have (20 items, reproduced in section 7.1 above)

19. Must not have (18 items, reproduced in section 7.2 above)

20. Open implementation checks
Before implementation, inspect the existing codebase and specifications to confirm: exact application status values and how an application is formally closed/abandoned; how mandatory document requirements and document verification states are represented; how changes_requested identifies the specific documents requiring correction; how document expiry and replacement approval are represented; existing KYC 30-day job ownership and exact terminal-state behaviour; existing 15-day expiry/suspension job ownership; existing notification templates, recipient resolution, outbox/retry, and delivery-status models; existing scheduled-job/CRON_SECRET pattern; existing Driver Dashboard and Driver Profile View permission rules; existing timezone and calendar-day date utilities.
Reuse existing models, services, jobs, permissions, and notification infrastructure wherever possible. Do not introduce duplicate status fields or competing deadline logic.
