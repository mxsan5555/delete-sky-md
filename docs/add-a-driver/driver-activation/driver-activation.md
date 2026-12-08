---
feature: Driver activation (shared account management)
slug: driver-activation
page: Add a Driver (../add-a-driver.md, v1.6.0)
status: Specified
version: 1.0.0
created: 2026-12-08
updated: 2026-12-08
roles_source: docs/roles.md (v3.0.0)
---

# Driver activation (shared account management)

Part of [Add a Driver](../add-a-driver.md). This feature owns the driver's account lifecycle: `pending_activation`, `active`, `deactivated` and `suspended`. Admin and Super Admin activate, deactivate, suspend and reactivate accounts from the driver profile view page. The system also suspends an account automatically when a required document is 15 days past its expiry with no approved replacement. It is listed under Add a Driver for lifecycle documentation and dependency tracking only. The actions are not part of the Add a Driver form or its routes. KYC decisions, fee payment and credential creation are separate features.

## 1. Overview

| Item | Value |
|---|---|
| Purpose | Control who can use the Driver Portal and take jobs, by managing the account status |
| Users | Admin, Super Admin (all actions). The system (automatic suspension). Driver (views own status). Other staff view the current status only through their existing profile view access |
| Place on the page | Not on the form. Actions live on the driver profile view page (`driver-profile-view`) |
| First release | Yes, all steps |

## 2. Roles

Same as page unless listed here.

### 2.1 Role table

| Role | View | Activate | Deactivate | Suspend | Reactivate | Notes |
|---|---|---|---|---|---|---|
| Driver | Own status, driver-visible reason, next steps | ❌ | ❌ | ❌ | ❌ | |
| Admin | ✅ status, history, internal notes | ✅ | ✅ | ✅ | ✅ | |
| Super Admin | ✅ status, history, internal notes | ✅ | ✅ | ✅ | ✅ | |
| KYC Validator, DEO, Sales & Marketing, Support | Current status only, if their existing profile view allows | ❌ | ❌ | ❌ | ❌ | No internal notes, no full history |
| System | n/a | ❌ | ❌ | Automatic rule only | ❌ | A trusted backend process, not a user permission |
| Customer, Contributor | ❌ | ❌ | ❌ | ❌ | ❌ | |

New permission: `driver.account_status.manage` (Admin, Super Admin), covering all four manual actions. Reuse an equivalent permission if one exists. The API still validates each transition separately.

### 2.2 Field visibility (extends page 2.2)

| Field or section | Driver | Admin | Super Admin | Other staff |
|---|---|---|---|---|
| Current account status | ✅ own | ✅ | ✅ | Per profile view permission |
| Driver-visible reason, next steps | ✅ own | ✅ | ✅ | ❌ |
| Internal administrative note | ❌ | ✅ | ✅ | ❌ |
| Full account status history | ❌ | ✅ | ✅ | ❌ |

Masking happens in the API, never in the browser. The Driver sees a filtered view of their own status only.

### 2.3 Roles affected without using the feature

| Event | Who | Channel |
|---|---|---|
| KYC approved, ready to activate (page rule, unchanged) | Driver, Admin, Super Admin, KYC Validator, enrolling DEO, enrolling Sales & Marketing, Support | Email + SMS |
| Account activated | Driver, Admin, Super Admin | Channel: open question 5 |
| Account deactivated | Driver, Admin, Super Admin | Channel: open question 5 |
| Account reactivated | Driver, Admin, Super Admin | Channel: open question 5 |
| Manual suspension | Driver, Admin, Super Admin, KYC Validator, enrolling DEO, enrolling Sales & Marketing, Support | Channel: open question 5 |
| Automatic suspension | The same 7 roles | Channel: open question 5 |

"Enrolling" means only the staff member who created this driver. Nobody is notified twice. Messages include the new status, effective date and the driver-visible reason, and never internal notes.

## 3. Feature breakdown

| # | Step | Detail | Release |
|---|---|---|---|
| 1 | Account panel | Admin or Super Admin opens the driver profile and sees the status, authorized history and available actions | First |
| 2 | Activate | Only after all eligibility checks pass | First |
| 3 | Deactivate | Required reason, confirmation, access blocked, data retained | First |
| 4 | Manual suspend | Required reason, confirmation, access blocked, data retained | First |
| 5 | Reactivate | Eligibility and the previous status are checked before access is restored | First |
| 6 | Automatic suspension | A scheduled job suspends the account 15 days after a required document expires with no approved replacement | First |
| 7 | Block access | Login, existing sessions, protected driver APIs, the Driver Portal and job operations are blocked | First |
| 8 | History and notifications | Append-only history and event-specific notifications | First |
| 9 | Driver view | The Driver sees the account status, driver-visible reason, effective date and next steps | First |

The steps are not sequential. The actions available depend on the current status. Later: analytics, bulk account actions, suspension dashboards and reporting.

Document-expiry sequence: two months before expiry, a notice (`document-expiry`). On the expiry date KYC returns to `pending` (`kyc-status-tracking`). A replacement goes to the KYC Validator. 15 days after expiry with no approved replacement, the account is suspended (this feature). After the replacement is approved, KYC must be `approved` again, and Admin or Super Admin must reactivate explicitly.

Dependencies: `kyc-status-tracking`, `consent-and-fee`, `document-expiry`, `kyc-notifications`, the driver profile view, driver sign-in, the Driver portal and job management. `application-refund` is conditional: a deactivation or suspension never starts a refund by itself.

## 4. API and routing

### 4.1 Routing

| Item | Value |
|---|---|
| Route | No new Add a Driver route. Actions sit on the driver profile view page |
| Added params, anchors or child routes | None |
| Back button / unsaved changes | Existing profile page navigation. A confirmation dialog runs before every action |

The application routes (`/application`, `/drivers/new`, `/drivers/:driverId/edit`) must not carry any account status action.

### 4.2 API

| Purpose | Method | Path | In page contract | New / existing |
|---|---|---|---|---|
| Read the driver and account status | GET | `/drivers/:driverId` | Yes | New (reconcile). Returns the KYC status, account status, timestamps and driver-visible reason |
| Change the account status (`activate`, `deactivate`, `suspend`, `reactivate`) | PATCH | `/drivers/:driverId/account-status` | Added by this feature | New. If the backend uses separate action endpoints consistently, follow that convention |
| Account and KYC status history | GET | `/drivers/:driverId/status-history` | Added by kyc-status-tracking | Reused |
| Login enforcement | POST | The existing login endpoint | n/a | Existing: add the account status check |

The automatic suspension is a scheduled job with no public endpoint. Before adding the PATCH endpoint, inspect the existing driver routes, services and the kyc-status-tracking changes.

### 4.3 API behaviour

| Concern | Handling |
|---|---|
| Duplicate clicks | The action button is disabled while pending. A repeated identical request returns the existing result and creates no extra history or notification |
| Two admins at once | `updatedAt` check in the request. A stale request gets 409 |
| Slow request | "Updating account status. Please wait..." No second action while pending |
| Timeout | "We couldn't confirm the update. Checking the latest account status." The app calls `GET /drivers/:driverId` before any retry |
| Sessions | Revoked in the same operation. The next protected request is rejected |
| Status and history | Committed together, never one without the other |
| Notifications | Committed independently, retried on their own, never roll back the status |
| Scheduled job | Idempotent. Repeated runs create no duplicate history or notifications |

## 5. Data

### 5.1 Fields

| Section | Field | Mandatory | Type | Validation |
|---|---|---|---|---|
| Account | Account status | Yes | Select | `pending_activation`, `active`, `deactivated`, `suspended`. Separate from the KYC status |
| Account | Last account status update | Yes | Date and time | |
| Action | Reason (driver-visible) | Every manual action | Text | 10 to 500 characters after trimming |
| Action | Internal administrative note | No | Text | Own length limit. Admin and Super Admin only |
| History | Status type `ACCOUNT`, from, to, reason, changed by, role, source (user or system), related document (nullable), time | Yes | Record | Append only |

### 5.2 Tables and migrations

| Table | New / existing | Purpose |
|---|---|---|
| `Driver` | Existing: reconcile | `account_status` (add `pending_activation`), `account_status_updated_at`. `activated_at` and `activated_by` only if the history can't supply them |
| `driver_status_history` | New (proposed by the page), shared with kyc-status-tracking | Every account status change |
| Session or token store | Existing | Revocation on a status change |
| `notifications` | Existing in the page's proposed tables | Notification log with retry |
| `AuditLog` | Existing | Every successful manual and automatic change |

Do not add duplicate status tables, routes, permissions or services before inspecting the existing schema.

Allowed transitions:

| From | To | Action |
|---|---|---|
| `pending_activation` | `active` | Activate |
| `active` | `deactivated` | Deactivate |
| `active` | `suspended` | Suspend, or automatic |
| `deactivated` | `active` | Reactivate |
| `suspended` | `active` | Reactivate |

`deactivated` to `suspended` and `suspended` to `deactivated` are not allowed directly. Reactivate first, then act separately. This is a proposed workflow rule, not yet in the page.

### 5.3 Validation

| Rule | Where (app / API / both) |
|---|---|
| Only Admin and Super Admin with `driver.account_status.manage` | API |
| Valid transition for the current status | API |
| First activation: KYC `approved`, fee paid, credentials created and shared, consent done, no unresolved restriction | API (422 if not met) |
| Reactivation: deactivated needs Admin review. Manually suspended needs the issue resolved and verified. Automatically suspended needs an approved replacement and KYC `approved` | API (422 if not met) |
| A reason of 10 to 500 characters for every manual action | Both |
| `updatedAt` matches the current record | API |
| Status and history committed together | API and database |
| Only valid actions: `activate`, `deactivate`, `suspend`, `reactivate` | API |

An "unresolved restriction" is a current condition the API checks from existing records: KYC not `approved`, an expired document or a replacement still awaiting approval, an active compliance or policy hold, or an incomplete onboarding requirement. No new `has_unresolved_restriction` column. A compliance hold needs its own data model first (open question 3). An uploaded document is not an approved document.

**Both** means the Angular app checks it first for an instant message, and the API checks again. **API** means only the server checks it.

### 5.4 Sensitive data

| Data | Handling |
|---|---|
| Internal administrative note | Admin and Super Admin only. Never in a Driver response, notification or login message |
| Driver-visible reason | The Driver sees their own current reason and next steps |
| Complaint or investigation details | Kept in restricted internal records, never in a driver-visible reason |
| Aadhaar, identity documents, payment data, tokens, passwords, OTPs | Never copied into history, notifications or responses. History holds only a document reference |
| Phone and email | Masked in views and logs where the full value isn't needed |
| History | Append only. No edit or delete through application APIs. Retention follows the organization's audit policy |
| Browser | Nothing stored |

## 6. Error handling

Page errors apply. Feature-specific cases:

| Case | What the user sees | Source |
|---|---|---|
| Not allowed (403) | "You don't have access to this page." | Developer |
| Driver not found (404) | "Driver not found." | Developer |
| Missing or invalid reason (400) | "A valid reason is required for this action." | Developer |
| Conflict (409) | "This driver record was updated by someone else. Reload to see the latest information." | Developer |
| Activation not allowed (422) | "The driver does not meet the activation requirements." | Developer |
| Reactivation not allowed (422) | "The driver does not meet the reactivation requirements." (code `REPLACEMENT_DOCUMENT_NOT_APPROVED` when that is the cause, so the screen can say "The replacement document must be approved before reactivation.") | Developer |
| Login: awaiting activation | "Your account is awaiting activation. Please contact the support team for assistance." (`ACCOUNT_PENDING_ACTIVATION`) | Developer |
| Login: suspended | "Your account is temporarily suspended. Please contact the support team for further information." (`ACCOUNT_SUSPENDED`) | Developer |
| Login: deactivated | "Your account has been deactivated. Please contact the support team for assistance." (`ACCOUNT_DEACTIVATED`) | Developer |
| Action in progress | "Updating account status. Please wait..." | Developer |
| Timeout | "We couldn't confirm the update. Checking the latest account status." | Developer |

Source is `Developer` or `*(derived)*`.

## 7. Must have / must not have

### 7.1 Must have

1. Activate, deactivate, suspend and reactivate, by Admin and Super Admin only, with `driver.account_status.manage`.
2. The actions live on the driver profile view page behind a confirmation dialog, not on the Add a Driver form.
3. First activation only after KYC `approved`, successful fee payment, credentials created and shared, consent completed and no unresolved restriction.
4. `deactivated` means an administrative or business closure. `suspended` means a temporary compliance, document-expiry, policy or complaint restriction. Both block access and keep all driver data.
5. Every manual action needs a driver-visible reason of at least 10 trimmed characters, plus an optional separate internal note. Automatic suspension gets a system-generated reason.
6. Automatic suspension 15 days after a required document expires with no approved replacement. An uploaded but unapproved replacement does not count.
7. Reactivation after an explicit eligibility check by Admin or Super Admin. Uploading or approving a replacement alone never restores access.
8. No direct move between `deactivated` and `suspended`. Reactivate first, each change audited separately.
9. A non-`active` account is blocked at once from login, existing sessions, protected driver APIs, the Driver Portal and job operations.
10. Status-specific login messages with no internal notes or complaint details.
11. Every account status change goes to the shared `driver_status_history`, append only, committed together with the status.
12. Event-specific notifications without duplicates. A failed notification never changes the status.
13. Role-filtered API responses. The Driver sees only their own status, reason and next steps.
14. Use the existing routing and API conventions. If approved, `PATCH /drivers/:driverId/account-status`, with `updatedAt` and a 409 for stale updates.
15. Duplicate requests create no duplicate history or notifications.
16. An idempotent scheduled job that uses the existing job architecture and records the system as the actor and source.

### 7.2 Must not have

1. KYC approval, rejection or request-changes actions.
2. Fee collection, refund processing, credential creation or credential sharing.
3. Account status changes on the Add a Driver form or its application routes.
4. Activation or reactivation by DEO, Sales & Marketing, Support, KYC Validator or the Driver.
5. Automatic activation after KYC approval, payment, credential creation or credential sharing.
6. Automatic reactivation after a replacement is uploaded or approved.
7. Direct transitions between `deactivated` and `suspended`.
8. Editing or deleting history entries through application APIs.
9. Deleting the driver or their data because of a deactivation or suspension.
10. Job access, job acceptance or Driver Portal access while the account is not `active`.
11. A status change triggered by notification delivery, or a rollback caused by a notification failure.
12. Internal notes, complaint details, full Aadhaar, credentials, tokens or other restricted data in Driver responses, notifications or history.
13. A refund started automatically by a deactivation or suspension.

## 8. Reuse

| Item | Value |
|---|---|
| Reusable | No |
| Configurable parts | None. The 15-day period and the notification recipients are settings of this project only |

## 9. Page linking questions

| # | Page question | Answer for this feature |
|---|---|---|
| 1 | Roles and what each sees | 2.1 and 2.2 |
| 2 | Driver vs staff | Not on the form, so the "Application" and "Add Driver" labels don't apply |
| 3 | APIs | Reuses `GET /drivers/:driverId` and `GET .../status-history`. New: `PATCH .../account-status` |
| 4 | Status and notifications | Changes the account status only, never the KYC status. Notifications per 2.3 |
| 5 | Editing per stage | Does not apply. Only Admin and Super Admin change the account status |
| 6 | Sensitive data and audit | Internal note hidden from the Driver. No Aadhaar, document contents or secrets in history. Every change audit logged |
| 7 | Browser storage | Nothing |
| 8 | Errors | Page errors plus 11 in section 6 |
| 9 | Progress % | Not affected |
| 10 | 360 px and keyboard | Yes |
| 11 | Tab gating | Not applicable. Not a tab |
| 12 | 409 conflicts | Yes. `updatedAt` |
| 13 | Aadhaar masking | No Aadhaar shown |
| 14 | Login or token link | Login. The driver profile view needs a signed-in staff user |
| 15 | Confidential fields | The internal administrative note, hidden by the API |
| 16 | Status changes and notifications | Account status changes, notified per 2.3, logged in `driver_status_history` |

## 10. Conflicts with the page

| # | Conflict | Resolution |
|---|---|---|
| 1 | The page had 3 account statuses | Page spec updated: `pending_activation` added as a fourth status (2.1) |
| 2 | Page 2.3 listed "suspended" under KYC status changes and had no account status rows | Page spec updated: account status rows added |
| 3 | The feature index listed this feature as part of Add a Driver, while the page says account status changes live on another page | Page spec updated: index wording changed to shared account management on the driver profile view |
| 4 | New `PATCH .../account-status` and a new permission outside the page | Page spec updated: section 5 |
| 5 | Page 6.7 did not say a replacement never restores access on its own | Page spec updated: 6.7 |
| 6 | The status history endpoint was added by kyc-status-tracking | No change. Reused |

## 11. Impact analysis

| Area | Impact |
|---|---|
| Frontend | Account panel on the driver profile view: status, history, action buttons, reason and note fields, confirmation dialog, loading and timeout states, the Driver's own status view |
| Backend | Transition rules, activation and reactivation eligibility, session revocation, login enforcement, the scheduled suspension job, notifications, audit, role filtering |
| API | 1 new endpoint (check first), 2 reused, the login endpoint changed |
| Database | `Driver` account status columns, the shared `driver_status_history`, session revocation, the `pending_activation` value |
| Error handling | 11 feature cases plus page cases |
| QA | Every transition, eligibility checks, session invalidation, the job being idempotent, role filtering, notification failure, no automatic reactivation, history append only |

## 12. Acceptance criteria

| # | Given | When | Then | Source |
|---|---|---|---|---|
| 1 | KYC is `approved` but the account is not yet activated | The driver tries to use the portal | Blocked. The account is not `active` | *(derived)* |
| 2 | The fee is paid and credentials are shared | Nothing else happens | The account is still not active | *(derived)* |
| 3 | An eligible driver | Admin or Super Admin activates with a reason | The account becomes `active` and the Driver, Admin and Super Admin are notified | *(derived)* |
| 4 | DEO, Sales & Marketing, Support, KYC Validator or the Driver | They try any action | 403 | *(derived)* |
| 5 | A reason under 10 characters | Admin deactivates or suspends | 400 | *(derived)* |
| 6 | An account is deactivated or suspended | The driver logs in, or uses an existing session, or the API, or a job | Rejected, with the status message at login. Sessions are revoked | *(derived)* |
| 7 | A document expired more than 15 days ago with no approved replacement | The daily job runs | The account is suspended with source `SYSTEM`, the document is linked, and the 7 roles are notified | *(derived)* |
| 8 | A replacement is uploaded or approved | | The account stays suspended until Admin or Super Admin reactivates | *(derived)* |
| 9 | An automatic suspension and no approved replacement, or KYC not `approved` | Admin reactivates | 422 | *(derived)* |
| 10 | A suspended account | Admin deactivates it directly (or the reverse) | Rejected. Reactivate first | *(derived)* |
| 11 | Two admins act at once | | The stale one gets 409 | *(derived)* |
| 12 | The same action is repeated | | One history entry and one set of notifications | *(derived)* |
| 13 | A notification fails | | The status stays and the notification is retried | *(derived)* |
| 14 | The Driver opens their status | The page loads | Sees the driver-visible reason and next steps, never the internal note | *(derived)* |

## 13. New linking questions for the page

1. Does it change the account status, what blocks a non-active account from logging in or using the portal, and who is notified?

## 14. Claude recommendations

Suggestions only. Not requirements until the developer accepts them.

| # | Recommendation | Status |
|---|---|---|
| 1 | Show the status-specific login messages only after the credentials are verified, so they don't reveal which accounts exist | Proposed |
| 2 | Add a transition table to the spec: which status can change to which, and who or what does it | Proposed |
| 3 | Test session revocation end to end, including old access tokens | Proposed |
| 4 | Run the automatic suspension job daily and make it safe to run twice | Proposed |

## 15. Open questions

| # | Question | Owner | Raised |
|---|---|---|---|
| 1 | Credentials are shared at payment, but the driver can't log in until activation. What does the driver see in the meantime? | Developer | 2026-12-08 |
| 2 | Is the proposed rule "no direct move between `deactivated` and `suspended`" accepted as a workflow rule? | Developer | 2026-12-08 |
| 3 | How is a compliance or policy hold stored so it can block activation? No data model exists | Developer | 2026-12-08 |
| 4 | How is "the manual suspension issue resolved and verified" checked at reactivation? | Developer | 2026-12-08 |
| 5 | Channels (email, SMS or both) for the account status notifications | Developer | 2026-12-08 |
| 6 | The job management feature is not on this page. Which feature blocks jobs for a non-active account? | Developer | 2026-12-08 |

## 16. Changelog

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-12-08 | First spec from /feature guided questions. |

## Appendix: original description

Feature #6: Driver Activation (driver-activation). Parent feature: Add a Driver v1.5.0. Feature name: Activate, Deactivate & Suspend. Shared with: Admin Driver Management pages.

Feature objective: The Driver Activation feature manages the account lifecycle of a registered driver. It allows Admin and Super Admin to activate, deactivate, suspend and reactivate driver accounts. It also handles automatic account suspension when required documents expire without an approved replacement. This feature connects with KYC Status Tracking, Consent & Fee Payment, and Credential Management. KYC approval does not automatically activate an account. Successful fee payment does not automatically activate an account. Account activation is a separate action performed only by Admin or Super Admin.

Account status definitions: three account statuses, separate from the five KYC statuses. active: driver is authorized to use the Driver Portal and access eligible jobs (login allowed). deactivated: account is disabled due to an administrative or business decision (login blocked). suspended: account is temporarily restricted due to compliance, document expiry, policy violation or complaint (login blocked). Deactivated examples: driver voluntarily discontinues services, company decides to discontinue the association, account obsolete or no longer required, administrative or business-related closure. Suspended examples: required document has expired, policy violation or complaint, compliance issue or investigation, automatic suspension after the document-expiry grace period. Both statuses retain the driver's account, documents, payment records and history. Neither action deletes the driver.

Where this feature lives: account status management must live on the Admin Driver Management pages, preferably on the Driver Profile/View page. It must not be part of the Add a Driver form. The page should provide the current account status, account status history, activate, deactivate, suspend and reactivate actions, a reason and confirmation before a status change, and relevant status-change dates and actor information. All actions must follow existing RBAC permissions.

Activation eligibility: KYC status is approved; registration fee payment is successfully completed; driver credentials have been created; credentials have been shared according to the existing payment workflow; mandatory consent and onboarding requirements are completed; no unresolved restriction prevents activation. Only Admin and Super Admin can activate or reactivate a driver. Activation workflow: driver completes the Add a Driver application; KYC Validator completes verification and approves KYC; Admin creates driver credentials; driver completes consent and registration fee payment; credentials are shared after successful payment; Admin or Super Admin verifies activation eligibility; Admin or Super Admin activates the account; account status becomes active, and Driver Portal and eligible job access are enabled. Credential creation and payment completion must never trigger automatic account activation.

Deactivation workflow: only Admin and Super Admin can deactivate an active driver. Admin or Super Admin selects Deactivate; the system asks for a mandatory reason; Admin confirms; the backend validates permissions and current account status; the status changes to deactivated; driver login and existing authenticated access are blocked; job access and Driver Portal access are blocked; driver data and records remain retained; the change is recorded in driver_status_history; Driver, Admin and Super Admin are notified. Reactivation requires an explicit action by Admin or Super Admin.

Suspension workflow: manual suspension by Admin or Super Admin (for policy violations, complaints, compliance issues, document-related issues, other legitimate operational or administrative reasons, with a mandatory reason), or automatic suspension by the system under the document-expiry rule. The parent Add a Driver page specifies: if a required document expires and no approved replacement is available within 15 days after its expiry date, the system automatically suspends the driver's account. Implementation: calculate the grace period from the document's actual expiry date; check whether an approved replacement document exists; an uploaded but unapproved replacement does not count; if no approved replacement exists after 15 days, change account status to suspended; record the change with source = SYSTEM; generate a system reason identifying the expired document; notify Driver, Admin and Super Admin; notification failure must not roll back the suspension. Suspension behavior: driver cannot log in; existing authenticated sessions must be invalidated; driver cannot access the Driver Portal or accept or perform jobs; account, documents and history remain retained; the account can be reactivated later by Admin or Super Admin.

Reactivation: only Admin and Super Admin can reactivate deactivated or suspended accounts. Deactivated: Admin/Super Admin reviews the reason and confirms eligibility. Manually suspended: the relevant suspension issue must be resolved and verified. Automatically suspended: the expired document must have an approved replacement. Workflow: open the driver profile; select Reactivate; the system checks eligibility and unresolved restrictions; confirm; status changes to active; history records the previous and new status; login and eligible portal/job access are restored; Driver, Admin and Super Admin are notified. Uploading a replacement document alone must not reactivate an account. The replacement must be approved, and an authorized Admin or Super Admin must explicitly reactivate the account.

Role and permission matrix: Super Admin and Admin: activate, deactivate, manual suspend and reactivate. KYC Validator, DEO, Sales & Marketing, Support and Driver: none. System: automatic rules only (activation: automatic rules only as stated; suspend: automatic rules only). System-generated suspension is not a manual role permission. All permissions must be validated on the backend.

Notifications: notify the Driver, Admin and Super Admin for every account-status change (activated, deactivated, manual suspension, automatic suspension, reactivated). Use the existing notification infrastructure, avoid duplicates, include the new status, effective date and appropriate reason, use clear driver-facing language, never expose internal administrative notes, never let a notification failure change or roll back the status, and retry failed notifications independently.

Reason and visibility: a reason is mandatory for manual deactivation, manual suspension, and reactivation (with an explanation if required by existing audit rules). Automatic suspension has a system-generated reason. The Driver sees the current account status, driver-visible reason, status effective date, relevant next steps and relevant status timeline. Admin and Super Admin see the full account status history, reason and internal administrative notes, who initiated the change, whether it was manual or automatic, and relevant document and compliance references.

Database and audit: reuse the existing Driver account-status field and driver_status_history table. Do not introduce duplicate status-management tables without inspecting the existing schema. Every account status transition is recorded in driver_status_history (driver_id, status_type ACCOUNT, from_status, to_status, reason, changed_by, changed_by_role, source USER or SYSTEM, related_document_id, created_at). The history is append-only, preserved across deactivation, suspension and reactivation, and records manual and automatic transitions.

API and backend: reuse existing services, routes and authorization middleware. Potential operations if equivalent functionality does not already exist: GET /drivers/:driverId/account-status, POST /drivers/:driverId/activate, deactivate, suspend, reactivate, and GET /drivers/:driverId/status-history. These are proposed contracts, not instructions to create duplicate endpoints. Backend validation covers authentication and RBAC, valid transitions, activation eligibility, mandatory reasons, approved replacement document checks, duplicate and concurrent changes, session invalidation, job and portal access restrictions, sensitive information filtering and audit history. Error cases: 400 missing or invalid reason; 401 unauthenticated; 403 no permission; 404 driver not found; 409 invalid transition or conflicting update; 422 activation conditions not satisfied.

Access control: blocking only the frontend login screen is insufficient. When an account becomes deactivated or suspended: reject new logins; invalidate or revoke existing sessions or tokens; reject authenticated API requests from the driver; block Driver Portal access; block job acceptance and other driver operations; ensure cached authorization or session data cannot bypass the new status. After authorized reactivation, the driver can authenticate again using the existing credential system.

Scope boundaries: the feature owns the driver's account lifecycle (active, deactivated, suspended). KYC decisions, payment processing and credential management remain separate features. Feature relationship: Add a Driver (application and submission), KYC Status Tracking (verification and KYC approval), Consent, Fee & Credentials, Driver Activation (Admin or Super Admin activates the eligible account), Driver Dashboard (the driver accesses the portal and eligible jobs when active). Implementation: inspect CLAUDE.md, optimize.md, the existing Add a Driver documentation and the relevant KYC, payment, authentication, RBAC and notification implementations before coding; reuse the existing status-history mechanism and notification infrastructure; do not introduce duplicate tables, routes, permissions or services; add tests for all status transitions, automatic suspension, session invalidation, RBAC and notification failures; do not commit, push or deploy without explicit approval.
