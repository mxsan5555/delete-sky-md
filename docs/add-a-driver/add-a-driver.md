---
page: Add a Driver
slug: add-a-driver
app: mera-driver (Angular 21) + mera-driver-api (Express, Prisma, PostgreSQL)
status: Draft
version: 1.10.0
created: 2026-12-03
updated: 2026-12-08
roles_source: docs/roles.md (v2.1.0)
---

# Add a Driver

One shared form that enrols a driver into Mera Driver, whether the driver signs up online or staff fill it in at the centre or in the field. The form collects personal details, documents and job preferences, takes consent and the ₹500 application fee, and submits the driver for KYC. The driver cannot take jobs until KYC is approved and Admin or Super Admin activates the account.

## 1. Overview

| Item | Value |
|---|---|
| Purpose | Create a driver record, collect everything needed for KYC and submit for KYC review. After KYC and credential creation, a separate step takes consent and the registration fee (see [consent-and-fee](./consent-and-fee/consent-and-fee.md)) |
| Primary users | Driver (self sign-up), Data Entry Operator (centre or phone), Sales & Marketing (field), Admin, Super Admin |
| Labels per role | Driver sees **"Application"**. Data Entry Operator, Sales & Marketing, Admin and Super Admin see **"Add Driver"**. Same form for all. |
| Stack | `mera-driver` Angular 21 standalone, server-rendered, responsive, mobile first. `mera-driver-api` Express + TypeScript + Prisma + Zod + PostgreSQL (`mera_driver`) on Railway. Files on Cloudflare R2. Payments via Razorpay. Separate Flutter app uses the same API. |
| First release | All features in section 3 |

## 2. Roles

Role definitions and role-to-role CRUD live in `docs/roles.md`. This section covers only what is specific to this page.

### 2.1 Role matrix on this page

| Role | View | Create | Edit | Delete | Export | Change status |
|---|---|---|---|---|---|---|
| Driver | Own | Own | Own (see editing rules, 6.6) | ❌ | Own | ❌ |
| Customer | Partial (no access to this page) | ❌ | ❌ | ❌ | ❌ | ❌ |
| Data Entry Operator | Partial (see 2.2) | ✅ | Partial | ❌ | ❌ | ❌ |
| Sales & Marketing | Partial (see 2.2) | ✅ | Partial | ❌ | Mine | ❌ |
| KYC Validator | ✅ | ❌ | ❌ | ❌ | ❌ | KYC status only (not on this page) |
| Admin | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (not on this page) |
| Super Admin | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (not on this page) |
| Support | Partial (see 2.2) | ❌ | ❌ on this page (edits contact details on the driver profile view page) | ❌ | ❌ | ❌ |
| Contributor | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

Two separate statuses:

- **KYC status** (KYC Validator): `pending`, `under_review`, `changes_requested`, `approved`, `unapproved`
- **Account status** (Admin, Super Admin only): `pending_activation`, `active`, `deactivated`, `suspended`. `pending_activation` means onboarding is done and the account waits for activation. Login is allowed only when the status is `active`. See [driver-activation](./driver-activation/driver-activation.md)

Submit and resubmit for KYC: Driver, Data Entry Operator, Admin and Super Admin. Sales & Marketing and Support cannot. See [kyc-status-tracking 2](./kyc-status-tracking/kyc-status-tracking.md).

### 2.2 Field and section visibility

| Section | Driver | Customer | DEO | Sales & Mktg | KYC | Admin | Super Admin | Support |
|---|---|---|---|---|---|---|---|---|
| Name, photo, rating, experience, languages | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Phone, email | ✅ | ❌ | ✅ | ✅ | Masked | ✅ | ✅ | ✅ |
| Full address | ✅ | ❌ | City only | ✅ | ✅ | ✅ | ✅ | City only |
| Date of birth, ID numbers | ✅ | ❌ | Masked | Masked | ✅ | Masked | ✅ | ❌ |
| ₹500 fee payment status | ✅ | ❌ | ✅ | ✅ | ❌ | ✅ | ✅ | Status only |
| Documents (education, health, police, employment) | ✅ | ❌ | ✅ (not the Aadhaar image) | ✅ (not the Aadhaar image) | ✅ | ✅ | ✅ | ❌ |
| Aadhaar number and image | By stage, see [document-upload 2.2](./document-upload/document-upload.md) | ❌ | Last 4, no image | Last 4, no image | By stage | By stage | By stage | ❌ |
| Expected Salary (Preferences tab) | ✅ | ❌ | ✅ | ✅ | ❌ | ✅ | ✅ | ❌ |
| KYC reviewer notes | Rejection reason | ❌ | Rejection reason | Rejection reason | ✅ | ✅ | ✅ | Rejection reason |
| Notification delivery log and templates | ❌ | ❌ | ❌ | ❌ | ❌ | Log, retry, templates | Log, retry, templates | Log read only |
| Refund request (amount, reason, status, decision, Razorpay reference) | Own | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | Status only, no Razorpay reference |
| Document expiry and grace countdowns | Own | ❌ | Associated DEO, per profile permissions | ❌ | ✅ | ✅ | ✅ | Per profile permissions |
| Missing document reminders (outstanding list, deadlines, delivery status, history) | Own list, driver-appropriate reasons | ❌ | Enrolling only, per profile permissions | Enrolling only, names only | Per profile permissions | Full history | Full history | Names and deadlines only |

Contributor: no access. Masking happens in the API, never in the browser.

The registration fee step (consent and payment, after KYC) is the driver's only; Admin and Super Admin confirm payments and resend links, Support views status and resends links. DEO and Sales & Marketing have no role in it. See [consent-and-fee 2](./consent-and-fee/consent-and-fee.md).

Personal Details fields (height, weight, blood group, medical conditions, languages, education, employment): see [personal-details 2.2](./personal-details/personal-details.md).

Preferences tab: Sales & Marketing is view only, and Expected Salary is hidden from KYC Validator and Support. See [job-preferences 2](./job-preferences/job-preferences.md).

Locked for Data Entry Operator and Sales & Marketing: OTP-verified phone, email, driving licence expiry date, police verification expiry date, any uploaded document.

### 2.3 Roles affected without opening the page

| Event | Who is notified | Channel |
|---|---|---|
| KYC status change not listed below (pending, approved) with reason | KYC Validator, Driver, enrolling Data Entry Operator, enrolling Sales & Marketing, Admin, Super Admin, Support | Email + SMS |
| Initial submission for KYC | Driver, KYC Validator | Email + SMS |
| KYC `changes_requested` or `unapproved` (including the automatic 30-day change) | Admin, Super Admin, KYC Validator | Email + SMS |
| Resubmission for KYC | Admin, Super Admin, enrolling DEO, KYC Validator | Email + SMS |
| New document uploaded | The assigned KYC Validator | Email + SMS |
| KYC approved, driver ready to activate | KYC Validator, Driver, enrolling Data Entry Operator, enrolling Sales & Marketing, Admin, Super Admin, Support | Email + SMS |
| Account activated, deactivated or reactivated | Driver, Admin, Super Admin | Channel: driver-activation open question 5 |
| Account suspended (manual or automatic) | Driver, Admin, Super Admin, KYC Validator, enrolling Data Entry Operator, enrolling Sales & Marketing, Support | Channel: driver-activation open question 5 |
| Preferences changed | Admin, Super Admin, Support | Trigger and channel: job-preferences open question 1 |
| Registration fee link issued or resent | Driver | Notification (channel: consent-and-fee open question 3) |
| Registration fee payment succeeded or failed | Driver, Admin, Super Admin | Channel: consent-and-fee open question 3 |
| Credentials released after a confirmed payment | Driver | Email + SMS |
| Missing document reminder (initial, every 7 days, final 3 days before a deadline; lists each outstanding mandatory document with its own deadline, drafts included with no deadline) | KYC Validator, Driver, enrolling Data Entry Operator, enrolling Sales & Marketing, Admin, Super Admin, Support | Email + SMS, tracked separately. See [missing-document-reminders](./missing-document-reminders/missing-document-reminders.md) |
| Refund requested, approved, rejected, initiated, processed or failed | Driver, Admin, Super Admin, Support (read only) | Channel: application-refund open question 4. See [application-refund](./application-refund/application-refund.md) |
| Document expires in 2 calendar months (notice only, counted from the approved expiry date) | Driver, KYC Validator, enrolling Data Entry Operator, Admin, Super Admin, Support (not Sales & Marketing) | Email + SMS. See [document-expiry](./document-expiry/document-expiry.md) |
| Document expiry date reached, grace reminders on day 7 and 12 (mandatory only), automatic suspension for an expired document, replacement approved | Same six roles, not Sales & Marketing | Email + SMS, each tracked separately (in-app deferred, see kyc-notifications) |

"Enrolling" means only the staff member who created this driver, not every user with that role.

Every notification above is sent through the shared service in [kyc-notifications](./kyc-notifications/kyc-notifications.md): Email and SMS in the first release, English and Hindi templates, DLT-approved SMS, retries and a delivery log. Each feature keeps ownership of its own events and recipients. A delivery that fails after its retries is visible to Admin and Super Admin in the Delivery Log.

## 3. Features

### 3.1 Feature index

| # | Feature | Slug | Release | Shared with | Status | Spec |
|---|---|---|---|---|---|---|
| 1 | Personal Details tab (personal info, addresses, health, languages, education, employment; save per section) | `personal-details` | First | Driver dashboard (progress %) | Specified | [personal-details](./personal-details/personal-details.md) |
| 2 | Documents tab (category → type → file, expiry capture, expired rejected) | `document-upload` | First | KYC review page | Specified | [document-upload](./document-upload/document-upload.md) |
| 3 | Preferences tab (8 groups: driver type, job type, shift, job choice, work location, vehicle, experience, expected salary) | `job-preferences` | First | Driver portal | Specified | [job-preferences](./job-preferences/job-preferences.md) |
| 4 | Consent and registration fee (separate step after KYC and credentials, payment link, ₹500 for now) | `consent-and-fee` | First | None | Specified | [consent-and-fee](./consent-and-fee/consent-and-fee.md) |
| 5 | Submit and KYC status tracking | `kyc-status-tracking` | First | Driver dashboard, KYC review page | Specified | [kyc-status-tracking](./kyc-status-tracking/kyc-status-tracking.md) |
| 6 | Driver activation (shared account management: activate, deactivate, suspend, reactivate by Admin and Super Admin, done on the driver profile view, not on this form) | `driver-activation` | First | Shared: admin driver pages | Specified | [driver-activation](./driver-activation/driver-activation.md) |
| 7 | Missing document reminders | `missing-document-reminders` | First | Shared: background job | Specified | [missing-document-reminders](./missing-document-reminders/missing-document-reminders.md) |
| 8 | Document expiry and re-KYC | `document-expiry` | First | Shared: background job, KYC review page | Specified | [document-expiry](./document-expiry/document-expiry.md) |
| 9 | Application refund (duplicate or failed payments, authorized cancellation; the 30-day timeout belongs to `kyc-status-tracking`) | `application-refund` | First | Shared: background job, payments | Specified | [application-refund](./application-refund/application-refund.md) |
| 10 | KYC notifications (shared Email and SMS service, delivery log, English and Hindi templates, DLT) | `kyc-notifications` | First | Shared: all features, 2 admin screens | Specified | [kyc-notifications](./kyc-notifications/kyc-notifications.md) |

### 3.2 Related pages (out of this page)

| Page | Slug | Why separate |
|---|---|---|
| Driver sign-in (email OTP or phone OTP) | `driver-sign-in` | Entry point for all driver pages |
| Driver dashboard (create or view application, progress %) | `driver-dashboard` | Landing page after sign-in |
| KYC review | `kyc-review` | KYC Validator's work queue |
| Driver profile view (role-based) | `driver-profile-view` | Read view used by 8 roles |
| Notification Delivery Log | `notification-log` | Admin, Super Admin, Support (read only). Route `/notifications/log`. See [kyc-notifications](./kyc-notifications/kyc-notifications.md) |
| Notification Template Manager | `notification-templates` | Admin, Super Admin. Route `/notifications/templates` |
| Driver portal | `driver-portal` | Only available after activation |

## 4. Routing

| Item | Value |
|---|---|
| Routes | Driver: `/application?tab=`. Staff, new: `/drivers/new?tab=`. Staff, existing draft: `/drivers/:driverId/edit?tab=` |
| Path params | `driverId` |
| Query params | `tab` = `personal` \| `documents` \| `preferences` |
| Who can open | Logged-in Driver (own application only), Data Entry Operator, Sales & Marketing, Admin, Super Admin |
| Not logged in | Redirect to `/sign-in?redirect=<original url>` |
| Wrong role | 403 page: "You don't have access to this page." |
| Not found | 404 page: "Driver not found." |
| Registration fee step | Separate route `/registration-fee/:token`, opened from a link, no login. See [consent-and-fee 4.1](./consent-and-fee/consent-and-fee.md) |
| Back button / unsaved changes | Angular route guard plus browser `beforeunload` warning: "You have unsaved changes in <section>. Leave anyway?" |
| Deep links (mobile) | Separate Flutter app on the same API. App Links / Universal Links: open question 1 |
| SEO | `noindex`. Page sits behind login |

## 5. API

Follows the existing `mera-driver-api` convention: routes at root, no `/api/v1` prefix.

| Purpose | Method | Path | New / existing | Roles |
|---|---|---|---|---|
| Create draft application (runs duplicate check) | POST | `/drivers` | New (reconcile with existing Drivers module) | Driver, DEO, Sales & Mktg, Admin, Super Admin |
| Load application and progress % | GET | `/drivers/:driverId` | New (reconcile) | Same as above + field masking per 2.2 |
| Save one section | PATCH | `/drivers/:driverId/sections/:section` | New | Same as create |
| Upload document | POST | `/drivers/:driverId/documents` | New | Same as create |
| List documents | GET | `/drivers/:driverId/documents` | New | Same as create |
| Remove document (soft delete) | DELETE | `/drivers/:driverId/documents/:documentId` | New | Draft: Driver, DEO, Sales & Mktg, Admin, Super Admin. Changes requested or active: Driver only |
| Open a document file (5-minute signed URL, audit logged) | GET | `/drivers/:driverId/documents/:documentId/file` | New (added by document-upload) | Per 2.2 |
| Save preferences | PUT | `/drivers/:driverId/preferences` | New | Same as create |
| Record consent | POST | `/drivers/:driverId/consent` | New | Driver through the fee link (token) |
| Start the registration fee payment (purpose `DRIVER_REGISTRATION_FEE`) | POST | `/drivers/:driverId/payments` | New (reconcile with `PaymentIntent`) | Driver through the fee link (token) |
| Razorpay webhook | POST | `/payments/webhook` | New | Razorpay (signature verified) |
| Submit or resubmit for KYC | POST | `/drivers/:driverId/submit` | New | Driver, DEO, Admin, Super Admin (not Sales & Mktg or Support) |
| Status history (role-filtered) | GET | `/drivers/:driverId/status-history` | New (added by kyc-status-tracking, check existing APIs first) | Per 2.2, internal review notes hidden from the Driver |
| Assign a KYC Validator | POST | `/drivers/:driverId/kyc-assignment` | New (added by kyc-status-tracking, check existing APIs first) | Admin, Super Admin |
| Change the account status (activate, deactivate, suspend, reactivate) | PATCH | `/drivers/:driverId/account-status` | New (added by driver-activation, check existing APIs first) | Admin, Super Admin (`driver.account_status.manage`). Used from the driver profile view |
| Dropdown lists (document types, languages, locations, job durations) | GET | `/lookups/:type` | New (check `MasterListItem`) | Logged in |
| Send phone OTP | POST | `/drivers/:driverId/phone/otp` | New (added by personal-details) | Same as create |
| Verify phone OTP | POST | `/drivers/:driverId/phone/verify` | New (added by personal-details) | Same as create |
| Upload driver photo | POST | `/drivers/:driverId/photo` | New (added by personal-details) | Same as create |
| Open the registration fee page | GET | `/registration-fee/:token` | New (added by consent-and-fee) | Driver through the link, no login |
| Admin confirms a payment (reason required) | POST | `/drivers/:driverId/payments/:paymentId/confirm` | New (added by consent-and-fee) | Admin, Super Admin |
| Resend or regenerate a payment link | POST | `/drivers/:driverId/payment-links` | New (added by consent-and-fee) | Admin, Super Admin, Support |
| List outstanding mandatory document requirements | GET | `/drivers/:driverId/document-requirements` | New (added by missing-document-reminders) | Driver (own), staff per 2.2 |
| Reminder history and delivery status | GET | `/drivers/:driverId/document-reminders` | New (added by missing-document-reminders) | Per 2.2 |
| Retry a failed reminder delivery | POST | `/drivers/:driverId/document-reminders/:reminderId/deliveries/:deliveryId/retry` | New (added by missing-document-reminders) | Admin, Super Admin |
| Daily reminder job | POST | `/jobs/missing-document-reminders` | New (added by missing-document-reminders, check existing job convention) | `CRON_SECRET` only |
| Monitored documents, expiry state, grace countdowns | GET | `/drivers/:driverId/document-expiry` | New (added by document-expiry) | Driver (own), staff per 2.2 |
| Expiry events and notification delivery history | GET | `/drivers/:driverId/document-expiry/events` | New (added by document-expiry) | Admin, Super Admin |
| Retry one failed expiry notification channel | POST | `/drivers/:driverId/document-expiry/notifications/:notificationId/retry` | New (added by document-expiry) | Admin, Super Admin |
| Daily document expiry job | POST | `/jobs/document-expiry` | New (added by document-expiry, check existing job convention) | `CRON_SECRET` only |
| Raise a refund request | POST | `/drivers/:driverId/refund-requests` | New (added by application-refund) | Driver (own), Admin, Super Admin |
| List refund requests (role filtered) | GET | `/drivers/:driverId/refund-requests` | New (added by application-refund) | Per 2.2 |
| Approve or reject a refund (reason required) | POST | `/drivers/:driverId/refund-requests/:refundId/decision` | New (added by application-refund) | Admin, Super Admin |
| Daily refund job (initiate approved refunds, flag late, reconcile) | POST | `/jobs/application-refund` | New (added by application-refund, check existing job convention) | `CRON_SECRET` only |
| Notification delivery log and detail | GET | `/notifications`, `/notifications/:notificationId` | New (added by kyc-notifications) | Admin, Super Admin, Support |
| Retry a failed notification | POST | `/notifications/:notificationId/retry` | New (added by kyc-notifications) | Admin, Super Admin |
| Notification templates: list, create, update, preview | GET, POST, PUT, POST | `/notification-templates`, `/notification-templates/:templateId`, `.../preview` | New (added by kyc-notifications) | Admin, Super Admin |
| Outbox and retry job | POST | `/jobs/notifications` | New (added by kyc-notifications, check existing job convention) | `CRON_SECRET` only |
| Provider delivery receipts | POST | `/notifications/provider-webhook/:provider` | New, proposed (kyc-notifications open question 3) | Provider (signature verified) |

API notes: uploads max 5 MB, types GIF, PNG, PDF, JPG, stored in a private R2 bucket and opened only through short-lived signed URLs. All input validated with Zod in the API. Payment status changes only on a verified webhook or a recorded centre payment, never on a client callback.

## 6. Data

### 6.1 Fields

| Section | Field | Mandatory | Type | Validation |
|---|---|---|---|---|
| Personal info | Full name | Yes | Text | Required |
| Personal info | Father's name | No | Text | |
| Personal info | Date of birth | Yes | Date | Age 18 or over |
| Personal info | Gender | Yes | Select | From lookup |
| Personal info | Phone | Yes | Phone | 10-digit Indian mobile, OTP verified, unique |
| Personal info | Email | No | Email | Valid format, unique if given |
| Personal info | Photo | Yes | Image | GIF, PNG, JPG, max 5 MB |
| Address | Current address: line 1, city, state, PIN | Yes | Text | PIN 6 digits |
| Address | Current address: line 2 | No | Text | |
| Address | Permanent address (or "same as current") | No | Text | PIN 6 digits if given |
| Health | Height (cm) | Yes | Number | 120 to 220 |
| Health | Weight (kg) | Yes | Number | 35 to 200 |
| Health | Blood group | No | Select | From lookup |
| Health | Known medical conditions | No | Text | |
| Languages (1 or more rows) | Language | Yes | Select | From lookup |
| Languages | Speak / read / write | No | Checkboxes | |
| Education (1 or more rows) | Highest qualification | Yes | Select | From lookup |
| Education | Board or university, year passed | No | Text, year | Year not in the future |
| Employment (0 or more rows) | Employer, role, from date, to date, current job, reason for leaving | No | Mixed | To date after from date |
| Documents | Category | Yes | Select | Personal, Education, Health, Police verification, Employment history |
| Documents | Type | Yes | Select | Personal ID: driving licence, PAN. Personal address proof: Aadhaar, electricity bill, ration card, water bill. Education: 10th, 12th, others. Health: health certificate, others. Police verification. Employment |
| Documents | File | Yes | File | GIF, PNG, PDF, JPG, 1 or 2 files, max 5 MB each |
| Documents | Document number | Driving licence, PAN, Aadhaar (full 12 digits), police verification | Text | Driving licence unique, Indian format. PAN `ABCDE1234F` |
| Documents | Issue date | Driving licence, police verification, health certificate | Date | Not in the future |
| Documents | Expiry date | Driving licence, police verification | Date | Must be in the future |
| Documents | Mandatory set | Driving licence, 1 address proof, police verification, 1 education document, health certificate | | Full per-type table in [document-upload 5.1](./document-upload/document-upload.md) |
| Preferences | Driver Type | Yes, at least 1 | Multi-select | Bike Rider, Car Driver, Construction Vehicle Driver, Ambulance Driver. From lookup |
| Preferences | Job Type | No | Multi-select | Full Time, Contract Basis, Part Time |
| Preferences | Preferred Shift | No | Multi-select | Day, Night, Hourly, Rotational/Any |
| Preferences | Job Choice | No | Multi-select | Local Trips, Outstation Trips, Personal Driver, Corporate Duty |
| Preferences | Work Location | No | Multi-select | Same State, Other States |
| Preferences | Destination states | When Other States is chosen | Multi-select | From the state lookup, not the current address state |
| Preferences | Vehicle Choice | No | Multi-select | Two Wheeler, Hatchback, Sedan, SUV/MUV, Commercial/Heavy Vehicle, Auto Rickshaw |
| Preferences | Driving Experience | No | Single select | 1, 2, 3, 4, 5+ Years |
| Preferences | Expected Salary | No | Single select | ₹10,000–15,000, ₹15,000–20,000, ₹20,000–25,000, ₹25,000+. Confidential |
| Consent | Consent given, consent text version, date and time | Yes | Record | Accepted by the driver on the fee page before payment |
| Payment | Amount (₹500 now, from config), purpose, status, method, reference, date and time | Yes | Record | Paid by the driver through the fee link. Admin or Super Admin can confirm manually with a reason |

### 6.2 Tables and migrations

| Table | New / existing | Purpose |
|---|---|---|
| `Driver` | Existing: reconcile | Core driver record, KYC status, account status, enrolled by |
| `DriverDocument` | Existing: reconcile | Uploaded documents, category, type, uploaded and authoritative expiry date (document-expiry), R2 key |
| `DriverKycCheck`, `DriverKycDecision` | Existing: reconcile | KYC review results (used by the KYC review page) |
| `PaymentIntent` | Existing: reconcile | Registration fee payments (add `purpose` and manual confirmation columns) |
| `payment_links` | New (proposed, by consent-and-fee) | Payment link token hash, expiry, resend count |
| `AuditLog` | Existing | Every edit, view of documents, payment and consent |
| `MasterListItem` | Existing: check | Lookups (document types, languages, locations, durations) |
| `driver_addresses`, `driver_health`, `driver_languages`, `driver_education`, `driver_employment` | New (proposed) | Personal Details sections |
| `driver_preferences`, `driver_preference_values` | New (proposed) | Preferences tab: one row per driver, one row per selected option (lookup key) |
| `driver_consents` | New (proposed) | Consent with text version and who captured it |
| `driver_status_history` | New (proposed) | Every KYC and account status change |
| `notifications` | New (proposed, defined by kyc-notifications) | Outbox and delivery log: one row per recipient per channel, status, attempts, provider response |
| `notification_templates` | New (proposed, by kyc-notifications) | English and Hindi templates with variables and DLT details |
| `payment_refunds` | New (proposed, by application-refund) | One row per refund request: payment, reason, status, decision, Razorpay refund ID, dates |
| `document_expiry_countdowns` | New (proposed, by document-expiry) | One row per affected mandatory requirement: state, deadline, preserved remaining time on pause |
| `document_reminders` | New (proposed, by missing-document-reminders) | One row per driver per reminder cycle: requirements, deadlines, state, stop reason. Delivery rows reuse `notifications` if it fits |

### 6.3 Validation

| Rule | Where |
|---|---|
| Every field rule in 6.1 | Both (Angular reactive forms + Zod in API) |
| File size (5 MB) and type (GIF, PNG, PDF, JPG) | Both |
| Document not expired | Both |
| Duplicate block on phone, email, driving licence number | API |
| Duplicate warning (not block) on Aadhaar last 4 + name + date of birth | API |
| Consent recorded before payment | API |
| Payment taken after KYC and credential creation, not before submit | API |
| Role and field access per 2.1 and 2.2 | API |

### 6.4 Sensitive data

| Data | Handling |
|---|---|
| Aadhaar number | Full 12 digits stored encrypted in a separate, access-controlled store. Masked by role and stage (document-upload 2.2). Real full card image in private R2 bucket |
| PAN, driving licence numbers | Masked per 2.2. Driving licence number unique |
| Health details and documents | Per 2.2 (Admin sees health documents; Support does not). Private R2 bucket. Every view audit logged |
| Address, date of birth | Masked per 2.2 |
| Expected Salary | Confidential. Hidden from KYC Validator and Support by the API (job-preferences 5.4) |
| All documents | Private R2 bucket, short-lived signed URLs, every view audit logged |
| Payments | Who recorded, date and time, method, reference, consent details |

### 6.5 Client-side storage

| Data | Where | Why |
|---|---|---|
| Sign-in session | Secure httpOnly cookie | Not readable by JavaScript |
| Saved sections | Server | Source of truth, resumes on any device |
| Unsaved typing in the current section (non-sensitive fields only) | Session storage | Survives refresh, cleared when the tab closes |
| Sensitive fields (ID numbers, date of birth, health, addresses) | Memory only, never browser storage | Privacy, shared devices at the centre |
| Last open tab | Session storage | Return to the same tab |
| Staff device at the centre | Session storage cleared on logout and when switching driver | Stops one driver's data showing for the next |

### 6.6 Editing after submission

| Stage | Driver | DEO / Sales & Mktg | Admin / Super Admin |
|---|---|---|---|
| Draft | Edit everything | Edit everything allowed to them | Edit everything |
| Submitted / under review | Locked | Locked | Locked (read only) |
| Changes requested by the validator | Only flagged sections or documents | Same (documents: ❌, driver only) | Same (documents: ❌, driver only) |
| Approved: preferences, languages, job locations | Edit directly | Edit directly (Sales & Marketing: Preferences tab view only) | Edit directly |
| Any stage: OTP-verified phone, email, driving licence and police verification expiry dates, uploaded documents | Per rows above | ❌ locked | Per rows above |
| Approved: phone, email | Edit, then OTP re-verify | ❌ | Edit, then OTP re-verify |
| Approved: name, date of birth, address, ID numbers, documents | Change request, goes back to KYC Validator | Same | Same, no bypass |

Every edit is logged (who, when, old value, new value). A KYC change request does not suspend an active driver; the old approved data stays in use until the new data is approved.

### 6.7 Status rules

- New application: KYC `pending` until submitted, then `under_review`.
- No valid documents within **30 days** of the initial submission (a resubmission does not reset it): KYC `unapproved`. This never triggers a refund: the fee is paid only after KYC approval, and refunds follow [application-refund](./application-refund/application-refund.md).
- **2 calendar months before** an approved document's expiry date: notification only (see 2.3). Expiry monitoring starts only after KYC approves the document; the date entered at upload stays unverified until then.
- **On the expiry date**: if no other approved, valid document satisfies the mandatory requirement, KYC goes back to `pending` that day. An optional document expiring changes nothing.
- **15 days after expiry** without an approved replacement: account `suspended` automatically, at the first breached deadline. Each affected requirement has its own 15-day countdown. A replacement uploaded before the deadline pauses that countdown (exact remaining time kept) until it is approved or rejected; rejection resumes it. A replacement uploaded after the deadline does not undo the breach. Never reset or extended. After approval KYC must be `approved` again and Admin or Super Admin must reactivate; approval alone never restores access (see driver-activation).
- New document uploaded at any point: goes to the KYC Validator before the driver is active again.

## 7. Error handling

| Case | What the user sees | Source |
|---|---|---|
| No internet | "You're offline. Your unsaved changes are kept on this tab." Save disabled | Developer |
| Invalid input | Red message under the field (for example "Enter a 10-digit mobile number.") plus summary at the top of the section | Developer |
| Not allowed (403) | "You don't have access to this page." | Developer |
| Not found (404) | "Driver not found." | Developer |
| Server error (5xx) | "Couldn't save. Try again." with Retry. Nothing typed is lost | Developer |
| Timeout | "Couldn't save. Try again." with Retry | Developer |
| File too large or wrong type | "File must be PDF, JPG, PNG or GIF and under 5 MB." | Developer |
| Expired document | "This document expired on <date>. Please upload a valid one." | Developer |
| Payment failed | "Payment didn't go through. No money was taken." with Retry | Developer |
| Duplicate driver | "A driver with this phone number is already registered." | Developer |
| Possible duplicate (Aadhaar last 4 + name + DOB) | "Possible duplicate. Check before continuing." (warning, not a block) | *(derived)* |

## 8. Must have / must not have

### 8.1 Must have

1. Same form for every creator. Driver sees "Application", staff see "Add Driver".
2. Three tabs: Personal Details, Documents, Preferences. Each section has its own Save.
3. Progress % showing how complete the application is.
4. Documents: category → type → details → 1 or 2 files. Number, issue date and expiry date for driving licence and police verification. Expired documents rejected.
5. Consent before the registration fee. Both are done by the driver on a separate fee page after KYC and credential creation (consent-and-fee).
6. Every edit, payment and consent recorded with who and when.
7. Role visibility follows 2.2.
8. Mobile first, responsive, WCAG 2.2 AA.
9. Duplicate check before the application is created.
10. Sensitive data never in browser storage.
11. `noindex`.
12. Editing after submission follows 6.6.
13. Tab gating: the next tab and Next button stay disabled until every mandatory field on the current tab is saved (Personal Details also needs the phone OTP verified). Personal Details, then Documents, then Preferences.
14. Progress % shown once at page level as overall completion, not per tab.

### 8.2 Must not have

1. KYC approval or rejection (lives on the KYC review page).
2. Account status changes (Admin or Super Admin, on another page).
3. Delete for Data Entry Operator or Sales & Marketing.
4. Full Aadhaar number shown to roles or stages not allowed by document-upload 2.2.
5. Job access or driver portal access before the account is active.

## 9. Reuse

| Item | Value |
|---|---|
| Generic template | No. Built for Mera Driver only |
| Configurable parts | Not applicable |

## 10. Impact analysis

| Area | Impact |
|---|---|
| Frontend | New Angular standalone page with 3 tabs, section forms using `shared-ui` `md-*` components (`CUSTOM_ELEMENTS_SCHEMA`), role-based labels, progress %, unsaved-changes guard, session storage rules, uploader with type, size and expiry checks, Razorpay checkout, server-rendered with `noindex`. |
| Backend | New Drivers application endpoints, Zod validation, field masking per role, duplicate check, R2 private uploads with signed URLs, Razorpay order + webhook, centre payment recording, daily scheduled job (30-day timeout, 2-month expiry notice, expiry → pending, 15-day auto-suspend), email + SMS sending. |
| API | 12 endpoints (section 5), root mounted, no version prefix. Must match the Flutter app's needs too. |
| Database | Reconcile with existing `Driver`, `DriverDocument`, `DriverKycCheck`, `DriverKycDecision`, `PaymentIntent`, `MasterListItem`. Up to 9 new tables. Migration needed. |
| Error handling | 11 cases in section 7, offline handling, retry without data loss, webhook-only payment confirmation. |
| QA | E2E for all 5 creation roles, permission tests per role and field (2.1, 2.2), file upload limits, expiry rejection, duplicate block and warning, payment success, failure and webhook, editing locks (6.6), scheduled job timing (6.7), keyboard and screen reader checks. |

## 11. Linking questions (every feature spec must answer these)

1. Which roles from 2.1 can use this feature, and what does each one see per 2.2?
2. Does this feature behave differently for the Driver ("Application") and staff ("Add Driver")?
3. Which API endpoints from section 5 does it call, and does it need a new one?
4. Which KYC status or account status can it change, and who is notified per 2.3?
5. What can be edited at each stage in 6.6 (draft, under review, changes requested, approved)?
6. Does it touch sensitive data from 6.4, and is every view or change audit logged?
7. What is kept in browser storage per 6.5, and what is cleared on logout or driver switch?
8. Which error cases from section 7 apply, and are there new ones?
9. How does it affect the progress %?
10. Does it work on a 360 px phone screen and with keyboard only?
11. Does it follow the tab gating rule (next tab disabled until every mandatory field is saved)?
12. Does it handle 409 conflicts using `updated_at`?
13. Does it respect Aadhaar masking by role and stage, for both the number and the image?
14. Does it open by a login or by a token link, and who can resend it?
15. Which fields are confidential from some roles (like Expected Salary), and does the API hide them?
16. Which status changes does it cause, who is notified for each, and is the change logged in `driver_status_history`?
17. Does it change the account status, what blocks a non-active account from logging in or using the portal, and who is notified?
18. Does it send or schedule notifications, and for each: who receives it, which channel, what stops it, how are duplicates prevented, and what happens when a contact detail is missing?
19. Does it start, pause, resume or stop any timer or countdown, how is the remaining time stored, and which rule wins when two timers could apply?
20. Does it move money or reverse a payment, and for each case: who can ask for it, who approves, how is it confirmed, and how is a duplicate prevented?
21. Does it add or change a notification template, in which languages, and does an SMS need a new DLT-approved template?

## 12. Risks and gaps

| # | Risk or gap | Impact | Suggested mitigation |
|---|---|---|---|
| 1 | Existing `Driver`, `DriverDocument`, `DriverKycCheck`, `DriverKycDecision`, `PaymentIntent` models may not match this spec | Rework, broken existing screens | Reconciliation pass with a gap list before any migration |
| 2 | Health records and ID documents fall under India's DPDP Act 2023 | Legal exposure | Consent records with versioned text, retention limits, audit log of every document view |
| 3 | Cash recorded in the field by Sales & Marketing has no verification step | Fraud, payment mismatch | Open question 6 |
| 4 | ~~Mandatory documents per category not defined~~ Resolved in document-upload | | |
| 9 | Full Aadhaar numbers and card images stored | UIDAI compliance exposure | Encrypted separate store, strict masking, legal review (open question 12) |
| 5 | ~~Refund flow not defined~~ Resolved in application-refund | | |
| 6 | SMS in India needs DLT template registration | Notifications blocked at launch | Start DLT registration early. A deployment requirement (kyc-notifications) |
| 7 | Scheduled jobs (30 days, 2 months, expiry, 15 days) not yet in place | Status rules never fire | Daily job protected by `CRON_SECRET` |
| 8 | Duplicate check on Aadhaar last 4 digits is weak | Same driver enrolled twice | Warning only, plus hard block on phone, email, driving licence |

## 13. Claude recommendations

Suggestions only. Not requirements until the developer accepts them.

| # | Recommendation | Status |
|---|---|---|
| 1 | Client storage plan (6.5) | Accepted |
| 2 | Editing after submission rules (6.6) | Accepted |
| 3 | Store Aadhaar last 4 digits only, images in a private bucket with signed URLs | Accepted |
| 4 | `noindex` on this page | Accepted |
| 5 | Duplicate warning (not block) on Aadhaar last 4 + name + date of birth | Proposed |
| 6 | Create a `mera-driver-private` R2 bucket, following the existing `msd-private` pattern | Proposed |
| 7 | Run a reconciliation pass against `mera-driver-api` before building | Proposed |
| 8 | Start SMS DLT registration now | Proposed |
| 9 | Railway: region closest to India and database backups on | Proposed |
| 10 | Admin verifies cash payments recorded in the field | Proposed |
| 11 | Drop GIF for documents (rarely used for scans, no benefit over PNG) | Proposed |

## 14. Open questions

| # | Question | Owner | Raised |
|---|---|---|---|
| 1 | Should `/application` links open the Flutter app when installed (App Links / Universal Links)? | Developer | 2026-12-03 |
| 2 | ~~Which documents are mandatory in each category?~~ Answered 2026-12-04: see document-upload 5.1 | Developer | 2026-12-03 |
| 3 | How is progress % calculated (sections saved, mandatory fields or documents)? | Developer | 2026-12-03 |
| 4 | ~~Refund flow: who approves, and how is a cash payment refunded?~~ Answered 2026-12-09: Admin or Super Admin approve, Razorpay refunds to the original method, cash is not refunded (application-refund) | Developer | 2026-12-03 |
| 5 | Consent text: who writes it, and is it versioned? | Developer | 2026-12-03 |
| 6 | Who verifies a cash payment recorded by Sales & Marketing in the field? | Developer | 2026-12-03 |
| 7 | Customers see the driver photo, but it is stored in a private bucket. How is the customer-facing photo served? | Developer | 2026-12-04 |
| 8 | Roles v3.0.0 adds Vendor (bulk drivers) and Company. Can a Vendor create drivers on this page? Update `roles_source` once decided | Developer | 2026-12-04 |
| 9 | Admin now sees health documents (2.2), but personal-details hides known medical conditions from Admin. Align? | Developer | 2026-12-04 |
| 10 | ~~KYC Validator not notified on submission~~ Answered 2026-12-04: KYC Validator is notified (2.3) | Developer | 2026-12-04 |
| 11 | If an active driver removes a mandatory document, does KYC go back to `pending`? | Developer | 2026-12-04 |
| 12 | Legal review of storing full Aadhaar numbers and full card images (UIDAI compliance) | Developer | 2026-12-04 |
| 13 | ~~The fee is now paid after KYC. What happens to the 30-day refund rule in 6.7 and to `application-refund`?~~ Answered 2026-12-09: the 30-day rule never triggers a refund; refunds cover payment problems and authorized cancellation (application-refund) | Developer | 2026-12-08 |
| 14 | Question 6 (who verifies cash recorded by Sales & Marketing) may no longer apply, since staff cash recording is out of consent-and-fee. Close it? | Developer | 2026-12-08 |
| 15 | Customer language and specific job locations were dropped from Preferences. Intended, or is customer language covered by the Personal Details languages? | Developer | 2026-12-08 |
| 16 | Does Driving Experience on Preferences duplicate the experience in Personal Details? | Developer | 2026-12-08 |
| 17 | Do staff dashboards show the assigned KYC Validator's name? (kyc-status-tracking matrix hides it from DEO, Support and Sales & Marketing) | Developer | 2026-12-08 |
| 18 | Credentials are created after KYC, but drivers already sign in by OTP. How does a driver sign in to see the status before the credentials exist? | Developer | 2026-12-08 |
| 19 | Is "DEO" in the resubmission notice the enrolling DEO only? | Developer | 2026-12-08 |
| 20 | Credentials are shared at payment, but the driver can't log in until activation. What does the driver see in the meantime? | Developer | 2026-12-08 |
| 21 | How is a compliance or policy hold stored so it can block activation? No data model exists yet | Developer | 2026-12-08 |
| 22 | Where is "approved and valid" stored per document, and which states count as an application "formally closed or abandoned"? Reminders depend on both | Developer | 2026-12-08 |
| 23 | Should a draft application with no assigned KYC Validator send the validator reminder to every validator, or to none? | Developer | 2026-12-08 |
| 24 | A suspended driver cannot sign in, but document-expiry needs replacement uploads to continue after suspension. How does a suspended driver upload a replacement? | Developer | 2026-12-09 |
| 25 | Who sends the day 0, 7 and 12 expiry reminders: document-expiry (six roles, three channels) or missing-document-reminders (seven groups, Email and SMS)? | Developer | 2026-12-09 |
| 26 | The Driver cannot sign in until activation, so where does the Driver raise and watch a refund (application-refund open question 1)? | Developer | 2026-12-09 |
| 27 | What is an "authorized cancellation", and is there a cancel-application action on this page (application-refund open question 6)? | Developer | 2026-12-09 |
| 28 | Where is a recipient's preferred notification language kept (English or Hindi)? The page has spoken languages only (kyc-notifications open question 2) | Developer | 2026-12-09 |
| 29 | Do OTP messages (phone verification, sign-in) go through the shared notification service (kyc-notifications open question 4)? | Developer | 2026-12-09 |

## 15. Changelog

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-12-03 | First spec from /page guided questions. |
| 1.1.0 | 2026-12-04 | Feature personal-details specified. Added 3 APIs, tab gating, locked fields, Support edit moved to profile view, 2 linking questions, 4 open questions. Developer edits to 2.2 and 2.3 kept. |
| 1.2.0 | 2026-12-04 | Feature document-upload specified. Staff view files, full Aadhaar stored encrypted with stage masking, review-time notifications to Driver and KYC Validator only, staff document actions in draft only, file view API, per-type document details, open question 2 and 10 closed, 2 new open questions. |
| 1.3.0 | 2026-12-08 | Feature consent-and-fee specified. Fee moved after KYC and credential creation, paid by the driver through a token link; staff cash and UPI recording removed; Admin and Super Admin confirm payments, Support resends links; 3 new APIs, new route, payment events notify Driver, Admin and Super Admin; linking question 14; open questions 13 and 14. |
| 1.4.0 | 2026-12-08 | Feature job-preferences specified. 5 preference rows replaced by 8 groups with a state list; Sales & Marketing view only on the tab; Expected Salary hidden from KYC Validator and Support; preference change notification to Admin, Super Admin and Support; linking question 15; open questions 15 and 16. |
| 1.5.0 | 2026-12-08 | Feature kyc-status-tracking specified. Added `changes_requested` KYC status; Sales & Marketing and Support cannot submit; event-specific notifications replace the 7-role rule for submit, changes requested, unapproved, resubmit and new documents; 2 new APIs; 30-day timer starts at the initial submission; linking question 16; open questions 17 to 19. |
| 1.6.0 | 2026-12-08 | Feature driver-activation specified. Added `pending_activation` as a fourth account status; account status notifications; new `PATCH .../account-status` API and `driver.account_status.manage` permission; replacement-document rule in 6.7; feature index reworded as shared account management; linking question 17; open questions 20 and 21. |
| 1.7.0 | 2026-12-08 | Feature missing-document-reminders specified. Reminder row in 2.3 reworded (drafts, final reminder, per-document deadlines); reminder row in 2.2; 4 new APIs; `document_reminders` table; linking question 18; open questions 22 and 23. |
| 1.8.0 | 2026-12-09 | Feature document-expiry specified. Monitoring starts after KYC approval; 15-day countdown per requirement with pause and resume for a timely replacement (6.7); expiry notifications to six roles without Sales & Marketing, adding in-app; 4 new APIs; `document_expiry_countdowns` table; linking question 19; open questions 24 and 25. |
| 1.9.0 | 2026-12-09 | Feature application-refund specified. Feature renamed (the 30-day timeout stays with kyc-status-tracking); 6.7 no longer promises a refund after timeout; refunds for duplicate or failed payments and authorized cancellation, Razorpay to the original method, Admin or Super Admin approve; 4 new APIs, `payment_refunds` table; open questions 4 and 13 and risk 5 closed; linking question 20; open questions 26 and 27. |
| 1.10.0 | 2026-12-09 | Feature kyc-notifications specified. Shared Email and SMS service for all features; Notification Delivery Log and Template Manager added as related pages; in-app channel deferred (2.3 updated); `notifications` defined and `notification_templates` added; 5 new API rows; DLT a deployment requirement; linking question 21; open questions 28 and 29. All 10 features now specified. |

## Appendix: original description

Add a driver Let me share the description this add a driver feature will be controlled by data operator what that's mean basically any driver can get enrolled with our mirror driver application with three way 1 is data entry operator by on over call he can capture the data of the driver and then add it into the system second marketing people visit different location for adding drivers into this 3rd is driver can itself log in and fill the application and finish his job In all case say yes Sir the driver will be get created and but the case will be pen pending because first after application he have to repay initial amount could be ₹500 and then he have to be go through with the documentation before completing documentation he cannot do anything documentation comes in a different segment one is education document 2nd is health document 3rd is about driver police verification what is about any employer or employment related document as a past history perspective and from our side from backhand side we have a role called as KYC validator He will review his old document if documents are good enough then it will be turned status as a KYC completed and then admin will activate or deactivate if KYC is not cleared or not completed then he will get remindation reminder about for So what documents are missing and how soon he can finish it Once it's all done driver will be become active and that activation will help him to get login and see his portal or you can say landing page Now that landing page can be visible by many other roles like a customer can see the driver with very specific information then driver itself can see his profile then admin super admin data entry operator KYC validator sales and marketing and Support all roles can see his profile But the biggest problem or the catch is especially when mirror driver stops seeing his profile so we need to make sure who can see what it's not main data entry operator can see everything about that driver OK .
