---
feature: Submit and KYC status tracking
slug: kyc-status-tracking
page: Add a Driver (../add-a-driver.md, v1.5.0)
status: Specified
version: 1.0.0
created: 2026-12-08
updated: 2026-12-08
roles_source: docs/roles.md (v3.0.0)
---

# Submit and KYC status tracking

Part of [Add a Driver](../add-a-driver.md). The driver (or a Data Entry Operator for the driver) submits the application once all 3 tabs are complete. The application is then locked and tracked through the KYC lifecycle: `pending`, `under_review`, `changes_requested`, `approved` and `unapproved`. This feature covers submit, resubmit, status tracking, status history, validator assignment, notifications and the automatic status rules. The KYC review itself, and the approve, reject and request-changes actions, stay on the KYC Review page. Fee payment, credential creation and account activation are separate.

## 1. Overview

| Item | Value |
|---|---|
| Purpose | Submit the application for KYC, track its KYC status and history, and handle changes requested, rejection and resubmission |
| Users | Driver, Data Entry Operator, Admin, Super Admin (submit, resubmit). Admin, Super Admin (assign a validator). KYC Validator, Support, Sales & Marketing (view per page permissions) |
| Place on the page | Submit button on the Preferences tab (tab 3). Status views on the Driver dashboard and authorized staff pages (other pages) |
| First release | Yes, all steps |

## 2. Roles

Same as page unless listed here.

### 2.1 Role table

| Role | View | Create | Edit | Delete | Notes |
|---|---|---|---|---|---|
| Driver | Own | Own (submit, resubmit) | Own, only flagged sections when changes are requested | ❌ | Sees only the driver-visible reason and next steps |
| Data Entry Operator | Per page permissions | Submit, resubmit for the driver | Flagged sections when changes are requested | ❌ | |
| Sales & Marketing | Per page permissions | ❌ | ❌ | ❌ | Cannot submit, resubmit or request changes |
| KYC Validator | Assigned applications | ❌ | ❌ | ❌ | Review decisions are on the KYC Review page |
| Admin | ✅ statuses, history, assigned validator, review information | Submit, resubmit | ✅ | ❌ | Assigns a KYC Validator |
| Super Admin | ✅ statuses, history, assigned validator, review information | Submit, resubmit | ✅ | ❌ | Assigns a KYC Validator |
| Support | Per page permissions | ❌ | ❌ | ❌ | Contact details only, on the driver profile view |
| Customer, Contributor | ❌ | ❌ | ❌ | ❌ | |

New permission: assign a KYC Validator (Admin, Super Admin). If the existing RBAC has none, add one with the project's naming convention. Only KYC Validator, Admin and Super Admin can request changes, and that action lives on the KYC Review page.

### 2.2 Field visibility (extends page 2.2)

Proposed. To be reconciled with the page before building.

| Field or section | Driver | DEO | Sales & Mktg | KYC | Admin | Super Admin | Support |
|---|---|---|---|---|---|---|---|
| Current KYC status | ✅ own | Per page | Per page | Assigned | ✅ | ✅ | Per page |
| Driver-visible reason | ✅ own | Per page | Per page | ✅ | ✅ | ✅ | Per page |
| Internal review notes | ❌ | ❌ | ❌ | Assigned | ✅ | ✅ | ❌ |
| Assigned validator name | ❌ | ❌ | ❌ | Assigned | ✅ | ✅ | ❌ |
| Decision maker name | ❌ | ❌ | ❌ | As authorized | ✅ | ✅ | ❌ |
| Status history | ✅ own, filtered | Per page | Per page | Assigned | ✅ | ✅ | Per page |

Masking happens in the API, never in the browser. Full Aadhaar numbers never appear in history or notifications.

### 2.3 Roles affected without using the feature

| Event | Who | Channel |
|---|---|---|
| Initial submission | Driver, KYC Validator | Email + SMS |
| `changes_requested` | Admin, Super Admin, KYC Validator | Email + SMS |
| `unapproved` | Admin, Super Admin, KYC Validator | Email + SMS |
| Resubmission (`under_review`) | Admin, Super Admin, DEO, KYC Validator | Email + SMS |
| Automatic 30-day `unapproved` | Super Admin, Admin, KYC Validator | Email + SMS |
| New document uploaded | The assigned KYC Validator | Email + SMS |

No other roles are notified unless separately specified. A recipient who qualifies under more than one rule gets one notification. Whether the Driver is notified on `changes_requested`, `unapproved` and `approved` is open question 2.

## 3. Feature breakdown

| # | Step | Detail | Release |
|---|---|---|---|
| 1 | Submit | The Driver or DEO submits once all 3 tabs are complete. No fee needed | First |
| 2 | Validate and lock | The backend checks the required information, sets `under_review` and locks the application | First |
| 3 | Notify | Submission notice to the Driver and the KYC Validator role or queue | First |
| 4 | Support contact | Support contacts the driver outside this feature | First |
| 5 | Assign | Admin or Super Admin assigns a specific KYC Validator. The assigned validator then gets the application-specific notices | First |
| 6 | Review | The validator reviews on the KYC Review page (outside this feature) | First |
| 7 | Decision | `approved`, `changes_requested` or `unapproved`, with the history updated | First |
| 8 | Correct and resubmit | Only flagged sections are editable. Resubmitting sets `under_review`, keeps history and does not reset the 30-day timer | First |
| 9 | Track status | Driver dashboard and staff pages show the status, dates, timeline, reason and next steps | First |
| 10 | Automatic rules | 30 days after the initial submission without valid documents gives `unapproved`. A new document returns the application to `under_review` and notifies the validator. A document expiry returns KYC to `pending` | First |

Later: Support contact tracking (date, staff member, outcome, remarks), status analytics and reporting, advanced notification preferences.

Dependencies: Personal Details, Documents and Preferences (the submit check), the KYC Review page, `document-expiry`, `kyc-notifications`. Downstream: `consent-and-fee` (starts after approval), `driver-activation` (approved does not mean active). Related: `missing-document-reminders` (a reminder never changes KYC status). No direct link to `application-refund` (open question 8).

## 4. API and routing

### 4.1 Routing

| Item | Value |
|---|---|
| Route | Same as page. No separate status route |
| Added params, anchors or child routes | None. Submit is a button on the Preferences tab, enabled only when all 3 tabs are complete. The status is shown on the Driver dashboard and authorized staff pages |
| Back button / unsaved changes | Page rule for unsaved data. A submit in progress is protected separately by the submit handler |

### 4.2 API

| Purpose | Method | Path | In page contract | New / existing |
|---|---|---|---|---|
| Submit or resubmit for KYC | POST | `/drivers/:driverId/submit` | Yes | New. The backend tells first submit and resubmit apart from the application state |
| Load the application with its current KYC status | GET | `/drivers/:driverId` | Yes | New (reconcile) |
| Status history (role-filtered) | GET | `/drivers/:driverId/status-history` | Added by this feature | New, only if no existing API returns it (open question 10) |
| Assign a KYC Validator | POST | `/drivers/:driverId/kyc-assignment` | Added by this feature | New, after checking existing assignment APIs (open question 10) |

Request changes, approve and reject use the KYC Review page's APIs. The 30-day and expiry changes are scheduled jobs with no public endpoint.

### 4.3 API behaviour

| Concern | Handling |
|---|---|
| Duplicate submit | Submit disabled after the first click, plus an idempotency key. A repeat with the same key returns the original result and creates no extra history or notification |
| Conflicts | `updated_at` check for submit and status changes. A stale request gets 409 |
| Slow or lost response | A loading state. After a timeout the app calls `GET /drivers/:driverId` to see whether the submit worked before allowing another |
| Incomplete application | One `422` response listing every missing or invalid field with its tab and field. The status stays `pending` and no submission history is written |
| Notifications | Sent asynchronously with retry. A failure never changes or rolls back a status |
| Role filtering | The API filters status, history, reasons and notes by role. The Driver never gets internal review notes |

## 5. Data

### 5.1 Fields

| Section | Field | Mandatory | Type | Validation |
|---|---|---|---|---|
| Status | KYC status | Yes | Select | `pending`, `under_review`, `changes_requested`, `approved`, `unapproved`. Separate from the account status |
| Status | Submitted at (initial), resubmitted at | Yes | Date and time | The initial time is stored separately and starts the 30-day timer |
| Status | Last KYC status update | Yes | Date and time | |
| History | Kind (KYC or account), from, to, reason, changed by, role, source (user or system), time | Yes | Record | Append only. May link to a related document or decision |
| Reason | Driver-visible reason and next steps | For `changes_requested` and `unapproved` | Text | Stored apart from internal review notes. System-generated for the automatic rule |
| Assignment | KYC Validator, assigned by, assigned at | Yes | Record | Active user with the KYC Validator role |
| Changes requested | Flagged sections or documents, instructions, resolved or not | For `changes_requested` | Record | |

### 5.2 Tables and migrations

| Table | New / existing | Purpose |
|---|---|---|
| `Driver` | Existing: reconcile | Add `changes_requested` to the KYC status, plus `submitted_at` and `kyc_status_updated_at` |
| `driver_status_history` | New (proposed by the page) | Append-only record of every KYC and account status change |
| `DriverKycCheck`, `DriverKycDecision` | Existing: reuse | Document checks and review decisions |
| `driver_kyc_assignments` | New, only if the KYC Review schema has no assignment | Validator assignment |
| `driver_change_requests` | New, only if `DriverKycDecision` cannot hold flagged items | Flagged sections, instructions, resolution |
| `notifications` | Existing in the page's proposed tables | Outbox with retry, only if none exists |
| `AuditLog` | Existing | Ordinary edits, as today |

Check the existing KYC Review schema before adding any table, so assignments and decisions are not duplicated across two features (open question 9).

### 5.3 Validation

| Rule | Where (app / API / both) |
|---|---|
| All 3 tabs complete before submit, returning every error | Both (the app disables Submit, the API returns the full list) |
| Only Driver, DEO, Admin and Super Admin submit or resubmit | API |
| Only KYC Validator, Admin and Super Admin request changes | API |
| Only Admin and Super Admin assign a validator | API |
| Only valid status transitions | API |
| A reason is required for `changes_requested` and `unapproved` | Both |
| The assigned user is an active, eligible KYC Validator | API |
| Duplicate submit blocked by an idempotency key | API |
| `updated_at` conflicts return 409 | API |
| History is append only | API and database |

**Both** means the Angular app checks it first for an instant message, and the API checks again. **API** means only the server checks it.

### 5.4 Sensitive data

| Data | Handling |
|---|---|
| Internal review notes | Never returned to the Driver. Hidden from DEO, Support and Sales & Marketing by default |
| Assigned validator and decision maker names | Shown only to roles in 2.2. The audit record keeps the actor ID and role |
| Status history | Append only. Filtered by role in the API |
| Aadhaar | Never in history or notifications. Follows page 6.4 |

## 6. Error handling

Page errors apply. Feature-specific cases:

| Case | What the user sees | Source |
|---|---|---|
| Application incomplete (422) | "Complete the required information before submitting your application." plus the tabs and fields to fix | Developer |
| Conflict (409) | "This application was updated by someone else. Reload to see the latest information." | Developer |
| Already submitted | "Your application is already submitted." | Developer |
| Locked during review | "Your application is under review and can't be changed." | Developer |
| Changes not requested | "This application is not currently open for the requested changes." | Developer |
| Unauthorized action | "You do not have permission to perform this action." | Developer |
| Invalid validator (422) | "Select an active KYC Validator." | Developer |
| Missing reason (422) | "A reason is required for this decision." | Developer |
| Submit timed out | "We couldn't confirm your submission. Checking the latest status." | Developer |

Source is `Developer` or `*(derived)*`.

## 7. Must have / must not have

### 7.1 Must have

1. Submit and resubmit through `POST /drivers/:driverId/submit`, only when all 3 tabs are complete, with every missing or invalid field returned together.
2. Fee payment is not needed for the first submit or a resubmit.
3. Only the Driver, DEO, Admin and Super Admin submit or resubmit.
4. A successful submit sets `under_review` and locks the application against normal editing.
5. The five KYC statuses, kept separate from account statuses.
6. Admin and Super Admin assign a KYC Validator, under the existing RBAC.
7. `changes_requested` and `unapproved` need a reason. The Driver sees only the driver-visible reason and next steps.
8. When changes are requested, only the flagged sections are editable.
9. A resubmit sets `under_review` and keeps all earlier history.
10. Automatic rules: 30 days after the initial submission without valid documents gives `unapproved` with a system reason; a new document notifies the assigned validator and returns the application to `under_review`; a document expiry returns KYC to `pending`. A resubmit never resets the 30-day timer.
11. Every KYC and account status transition goes to `driver_status_history` (append only), including manual, resubmit and automatic ones. Ordinary edits keep using the existing audit.
12. Event-specific notifications with no duplicates. A failed notification never changes or rolls back a status.
13. Role-based filtering of status, history, reasons and sensitive data in the API.
14. Idempotent submit. Stale updates return 409.
15. The Driver dashboard and authorized staff pages show the status, dates, authorized history, driver-visible reason and next steps.
16. Submission never approves or rejects. Decisions follow the KYC Review workflow.

### 7.2 Must not have

1. KYC approval, rejection or request-changes actions. They stay on the KYC Review page.
2. Account activation or any account status change.
3. Fee payment, credential creation or credential sharing.
4. Submit or resubmit by Sales & Marketing, Support or any role other than Driver, DEO, Admin and Super Admin.
5. Internal review notes shown to the Driver.
6. Editing or deleting history entries.
7. A status change caused by notification delivery, or rolled back by a notification failure.
8. Support editing beyond contact details, and only on the driver profile view.
9. Full Aadhaar numbers in history, notifications or unauthorized responses.
10. Job access or driver portal access before the account is active.
11. Changes to the KYC review decisions or account-management workflows.

## 8. Reuse

| Item | Value |
|---|---|
| Reusable | No |
| Configurable parts | None. The 30-day period and the notification recipients are settings of this project only |

## 9. Page linking questions

| # | Page question | Answer for this feature |
|---|---|---|
| 1 | Roles and what each sees | 2.1 and 2.2 |
| 2 | Driver vs staff | Same behaviour. The DEO may submit for the driver |
| 3 | APIs | Reuses submit and `GET /drivers/:driverId`. New: status history, validator assignment |
| 4 | Status and notifications | Changes the KYC status. Event-specific notifications in 2.3 |
| 5 | Editing per stage | Draft: editable. Under review: locked. Changes requested: flagged sections only |
| 6 | Sensitive data and audit | Internal review notes hidden from the Driver. History append only. No Aadhaar in history or notifications |
| 7 | Browser storage | Nothing new |
| 8 | Errors | Page errors plus 9 in section 6 |
| 9 | Progress % | Submit is enabled at 100% of the 3 tabs. Status tracking is not counted |
| 10 | 360 px and keyboard | Yes |
| 11 | Tab gating | Submit sits on the Preferences tab and is enabled when all 3 tabs are complete |
| 12 | 409 conflicts | Yes. `updated_at` |
| 13 | Aadhaar masking | No Aadhaar shown |
| 14 | Login or token link | The driver signs in by OTP per the page. Not a token link (open question 6) |
| 15 | Confidential fields | Internal review notes, hidden by the API |

## 10. Conflicts with the page

| # | Conflict | Resolution |
|---|---|---|
| 1 | The page had 4 KYC statuses | Page spec updated: `changes_requested` added (2.1) |
| 2 | The page let Sales & Marketing submit ("same as create") | Page spec updated: Sales & Marketing and Support cannot submit |
| 3 | Page 2.3 notified 7 roles on any KYC change | Page spec updated: event-specific recipients for submit, `changes_requested`, `unapproved`, resubmit and new documents |
| 4 | New APIs outside the page, and a new assign permission | Page spec updated: section 5 |
| 5 | Page 6.7 said "30 days of application" | Page spec updated: from the initial submission, a resubmit does not reset it |
| 6 | Staff dashboards show the assigned validator, but the matrix hides it from DEO, Support and Sales & Marketing | Left as open question 5 |
| 7 | Credentials are created after KYC, but drivers already sign in by OTP | Left as open question 6 |
| 8 | "DEO notified on resubmission" vs the page's "enrolling" rule | Left as open question 7 |

## 11. Impact analysis

| Area | Impact |
|---|---|
| Frontend | Submit on the Preferences tab with the 422 error list and tab links, duplicate-submit protection, locked and flagged-section modes, status and timeline views for the dashboards |
| Backend | Submit and resubmit logic, status transitions, validator assignment, scheduled jobs for the 30-day and expiry rules, notification outbox, role-filtered responses |
| API | 2 existing endpoints reused, 2 new (check first) |
| Database | `Driver` columns, `driver_status_history`, plus assignment and change-request tables if the KYC Review schema lacks them |
| Error handling | 9 feature cases plus page cases |
| QA | Role permissions, one 422 with all errors, idempotent submit, 409, the timer not resetting on resubmit, automatic rules, notification recipients without duplicates, no internal notes for the Driver |

## 12. Acceptance criteria

| # | Given | When | Then | Source |
|---|---|---|---|---|
| 1 | The 3 tabs are not complete | The user submits | One 422 lists everything missing. The status stays `pending` and no submission history is written | *(derived)* |
| 2 | All 3 tabs are complete | The Driver or DEO submits | The status becomes `under_review`, the application is locked, and the Driver and KYC Validator are notified | *(derived)* |
| 3 | Sales & Marketing, Support or KYC Validator | They try to submit | Rejected with 403 | *(derived)* |
| 4 | The same submit is sent twice | | One history entry and one set of notifications | *(derived)* |
| 5 | Two users change the status at once | | The older request gets 409 | *(derived)* |
| 6 | The status is `changes_requested` | The Driver edits | Only the flagged sections are editable, and a resubmit sets `under_review` | *(derived)* |
| 7 | A resubmission | | The 30-day timer is not reset and the old history is kept | *(derived)* |
| 8 | 30 days after the initial submission without valid documents | The daily job runs | `unapproved` with a system reason, a history entry with source `SYSTEM`, and Super Admin, Admin and KYC Validator notified | *(derived)* |
| 9 | A document expires | The expiry date arrives | KYC returns to `pending`. The application is not rejected | *(derived)* |
| 10 | The Driver opens the status | The page loads | The driver-visible reason and next steps show. Internal notes never do | *(derived)* |
| 11 | A notification fails | | The status change stays and the notification is retried | *(derived)* |
| 12 | A history entry exists | Anyone tries to edit or delete it | Not possible | *(derived)* |

## 13. New linking questions for the page

1. Which status changes does it cause, who is notified for each, and is the change logged in `driver_status_history`?

## 14. Claude recommendations

Suggestions only. Not requirements until the developer accepts them.

| # | Recommendation | Status |
|---|---|---|
| 1 | Store the initial submission time separately from resubmission times | Proposed |
| 2 | Make the scheduled jobs idempotent, and apply a priority so an automatic change never overwrites a newer KYC decision | Proposed |
| 3 | Add a transition table to the spec: which status can change to which, and who or what can do it | Proposed |
| 4 | Keep the Driver timeline simple: status, date and the driver-visible reason only | Proposed |

## 15. Open questions

| # | Question | Owner | Raised |
|---|---|---|---|
| 1 | Priority between the 30-day rule and the document-expiry rule | Developer | 2026-12-08 |
| 2 | Is the Driver notified on `changes_requested`, `unapproved` and `approved`, and who is notified on `approved`? | Developer | 2026-12-08 |
| 3 | Does every new document upload return the application to `under_review`, or only an upload after `unapproved` or `pending`? | Developer | 2026-12-08 |
| 4 | What counts as a "valid" document for the 30-day rule, given that submit already requires the documents tab to be complete? | Developer | 2026-12-08 |
| 5 | Do staff dashboards show the assigned validator's name? | Developer | 2026-12-08 |
| 6 | How does the driver sign in to see the status before the credentials exist? | Developer | 2026-12-08 |
| 7 | Is "DEO" in the resubmission notice the enrolling DEO only? | Developer | 2026-12-08 |
| 8 | Page 6.7 ties the 30-day `unapproved` to refund eligibility, but there is no direct link to `application-refund` (page open question 13) | Developer | 2026-12-08 |
| 9 | Check the existing KYC Review schema before adding assignment, change-request or outbox tables | Developer | 2026-12-08 |
| 10 | Check whether existing APIs already cover status history and validator assignment | Developer | 2026-12-08 |

## 16. Changelog

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-12-08 | First spec from /feature guided questions. |

## Appendix: original description

Feature scope: This feature covers both application submission and KYC status tracking, not just the Submit button. The Driver can submit the application using POST /drivers/:driverId/submit once all required registration tabs are complete. Registration fee payment is not required before submission. The feature tracks the complete KYC status lifecycle: pending, under_review, changes_requested, approved, and unapproved. The Driver can view the KYC status of their own application through the Driver Dashboard. Admin and Super Admin can view relevant applications and their KYC statuses. Support can view relevant applications and update permitted application details. KYC Validator can view assigned applications and their KYC statuses. Data Entry Operator and Sales & Marketing access is controlled by the permissions defined on the parent Add a Driver page. Customer and Contributor have no access unless separately authorized.

Process after driver submission:
1. The Driver submits the application after completing all required tabs.
2. The backend validates the required information and changes the KYC status to under_review.
3. The application is locked for Driver editing while it is under review.
4. A submission notification is sent to the Driver and KYC Validator.
5. Support contacts the Driver, explains company policies and benefits, and clarifies any required information. Support can update permitted application details when necessary. All changes are audit logged.
6. Admin assigns a KYC Validator to the application.
7. The assigned KYC Validator reviews the submitted documents on the separate KYC Review page.
8. The KYC Validator can approve the application, reject it, or request changes.
9. The corresponding KYC status and status history are updated, and notifications are sent to the defined roles.
10. After KYC approval, Admin creates the Driver's login credentials. The Driver is then notified to pay the registration fee. Credentials are shared only after successful payment.

Status information visible to Driver and staff: the Driver Dashboard should display the current KYC status, application submission date, last status update date, status timeline/history, reason and instructions when changes are requested, rejection reason and next steps when the application is marked unapproved, and a resubmission option when permitted. Staff dashboards should display the current KYC status, application submission and last update dates, status history/timeline, assigned KYC Validator, changes requested and their resolution status, and the rejection reason and review information, according to role permissions. Internal review notes and confidential information should not automatically be exposed to the Driver. The Driver should see only the relevant reason and actionable instructions.

Changes requested: the KYC Validator identifies the sections or documents that need correction and records the reason/instructions. The KYC status changes to changes_requested. Only the flagged sections become editable for the Driver, subject to the existing role and stage permissions. The Driver updates the requested information or uploads corrected documents. After resubmission, the KYC status changes to under_review. The assigned KYC Validator is notified and reviews the updated information.

Unapproved / rejected: the KYC Validator records the rejection reason. The KYC status changes to unapproved. The Driver receives a notification with the permitted rejection reason and next steps. The Driver is allowed to correct the application and resubmit. After successful resubmission, the KYC status changes back to under_review, and the assigned KYC Validator is notified.

Additional automated rules: if no valid documents are received within 30 days, the system automatically changes the KYC status to unapproved, records a system-generated reason, and creates a status-history entry. When a new document is uploaded, the assigned KYC Validator is notified and the application returns to under_review. On the document expiry date, KYC status returns to pending, as defined in the parent Add a Driver page. All KYC and account status changes are recorded in driver_status_history.

Important scope boundary: KYC review, approval and rejection actions remain on the separate KYC Review page. This feature manages submission, status tracking, notifications, history and resubmission workflows. Registration fee payment, credential creation and account activation remain separate processes.

Submission and resubmission permissions: the submit endpoint is available to the Driver (submit and resubmit own application), the Data Entry Operator (on behalf of the Driver) and Admin / Super Admin (if permitted by the existing Create permissions). Sales & Marketing, Support and KYC Validator cannot submit or resubmit. Only KYC Validator, Admin and Super Admin can request changes. Support can edit contact details only, and only on the Driver Profile View page. Admin needs permission to assign a KYC Validator. Notifications: initial submission goes to the Driver and KYC Validator; changes_requested, unapproved and the automatic 30-day change go to Admin, Super Admin and KYC Validator; resubmission goes to Admin, Super Admin, DEO and KYC Validator; a new document upload goes to the assigned KYC Validator. 30-day rule: the period starts at the initial submission, and resubmissions do not reset the timer.
