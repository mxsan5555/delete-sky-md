# Add a Driver — Centralized API Reference & Implementation Status Report

> **Project:** Mera Driver · **Module:** Add a Driver · **Analysis date:** 2026-12-14 · **Type:** documentation / analysis only (no application code, schema, migration, spec or env file was changed)

## Table of Contents

1. [Document Overview](#section-1-document-overview)
2. [Feature Index](#section-2-feature-index)
3. [API Inventory](#section-3-api-inventory)
4. [Detailed API Documentation](#section-4-detailed-api-documentation)
5. [Implementation Status Analysis](#section-5-implementation-status-analysis)
6. [Feature-wise Implementation Analysis](#section-6-feature-wise-implementation-analysis)
7. [Cross-Feature Dependencies](#section-7-cross-feature-dependencies)
8. [Background Jobs, Webhooks and External Integrations](#section-8-background-jobs-webhooks-and-external-integrations)
9. [Database Mapping](#section-9-database-mapping)
10. [Testing and Verification Status](#section-10-testing-and-verification-status)
11. [Consolidated Implementation Gap Report](#section-11-consolidated-implementation-gap-report)
12. [API Contract Accuracy Notes, Spec Conflicts and Open Decisions](#section-12-api-contract-accuracy-notes-spec-conflicts-and-open-decisions)
- [Appendix — Method and Evidence](#appendix-method-and-evidence)

---

<a id="section-1-document-overview"></a>
## 1. Document Overview

| Item | Detail |
|---|---|
| Document title | Add a Driver — Centralized API Reference & Implementation Status Report |
| Project | Mera Driver (separate application from MSD) |
| Module | Add a Driver (application → KYC → documents → payment → activation → account lifecycle → notifications) |
| Purpose | One reference for the TL and backend/frontend developers: every Add a Driver API contract (from the specs and from the code), what is implemented, what differs, and what remains. |
| Scope | All 11 Add a Driver features in the spec index (`add-a-driver.md` §2) plus the existing Driver-onboarding/KYC/fee code that overlaps with them. Peripheral driver exports (`/drivers/:id/resume*`, `profile.pdf`, `profile-report`), live location, trips/dispatch and customer APIs are **out of scope**. |
| Frontend repository path | `C:\Users\DELL\Desktop\skylabs-monorepo\apps\mera-driver` (Angular 21, standalone) |
| Backend repository path | `C:\Users\DELL\Desktop\skylabs-monorepo\apps\mera-driver-api` (Express + Prisma + PostgreSQL, routes mounted at root) |
| Specification repository | `C:\Users\DELL\Desktop\delete-sky-md\docs\add-a-driver\` (branch `raj`, base commit `6dd775f`). The monorepo `docs/mera-driver/*` contains **no** Add a Driver feature specs — this document therefore lives next to the specs. |
| Role source of truth | `docs/roles.md` (v3.2.0 in the spec repo; the feature specs still cite v3.1.0) |
| Analysis date | 2026-12-14 |
| Monorepo state analysed | branch `feature/msd-vendor-update-raj-9dec26` (working tree contains unrelated uncommitted MSD changes; no Mera Driver files were modified by this task) |

### 1.1 Source specification files

| # | File | Version |
|---|---|---|
| 0 | `docs/add-a-driver/add-a-driver.md` (page/index) — original: `add-a-driver-source.md` | 2.1.0 (Draft) |
| 1 | `docs/add-a-driver/personal-details/personal-details.md` | 2.1.0 |
| 2 | `docs/add-a-driver/document-upload/document-upload.md` | 2.1.0 |
| 3 | `docs/add-a-driver/job-preferences/job-preferences.md` | 2.1.0 |
| 4 | `docs/add-a-driver/consent-and-fee/consent-and-fee.md` | 2.1.0 |
| 5 | `docs/add-a-driver/kyc-status-tracking/kyc-status-tracking.md` | 2.1.0 |
| 6 | `docs/add-a-driver/driver-activation/driver-activation.md` | 1.2.0 |
| 7 | `docs/add-a-driver/missing-document-reminders/missing-document-reminders.md` | 1.2.0 |
| 8 | `docs/add-a-driver/document-expiry/document-expiry.md` | 1.3.0 |
| 9 | `docs/add-a-driver/application-refund/application-refund.md` | 1.2.0 |
| 10 | `docs/add-a-driver/kyc-notifications/kyc-notifications.md` | 1.2.0 |
| 11 | `docs/add-a-driver/profile-change-requests/profile-change-requests.md` | 1.1.0 |
| — | Supporting: `*-source.md` originals, `document-upload/document-upload-changes.md`, `docs/roles.md`, `docs/TEAM-GUIDE.md` | — |
| — | Monorepo supporting docs read: `CLAUDE.md`, `docs/OPTIMIZE.md` (the file requested as `optimize.md` — present, capitalised), `docs/mera-driver/{API,ARCHITECTURE,DATABASE,PLANNING,TASKS,TESTING,API-ARCHITECTURE-AUDIT,README,DEPLOYMENT}.md` (skimmed for Add a Driver relevance) | — |

### 1.2 Implementation status legend

| Status | Meaning (task definition) |
|---|---|
| **Implemented** | Frontend integration (where applicable), route + middleware, validation, business logic, DB/provider operation all exist and the behaviour matches the spec; no critical requirement missing. |
| **Partially Implemented** | Some parts exist but one or more required behaviours are incomplete. |
| **Not Implemented** | Required functionality or API is absent from the codebase. |
| **Spec-Code Mismatch** | An implementation exists but differs from the spec in endpoint, payload, response, validation, permissions or business rules. Used for every spec API that is served at a different path/contract or with different rules; the Gap line states exactly what differs. |
| **Needs Verification** | Code does not give enough evidence (provider configuration, runtime behaviour). |
| **Additional Implementation** | Implemented in code, absent from the specs. Documented with its actual contract (rule 14). |

**Classification rule used here:** a spec API with no route at the specified path *and* no functional equivalent is **Not Implemented**; with a functional equivalent at another path/contract it is **Spec-Code Mismatch**. No route was counted as Implemented merely because a route or a frontend call exists — and because the codebase pre-dates the 2026-12-11 (v2.x) spec rework, **no spec API is fully Implemented**.

### 1.3 Executive summary

| Metric | Count |
|---|---|
| Feature specifications analysed (feature specs + 1 page/index spec) | 11 + 1 |
| APIs documented (spec-defined `AD-*`) | 49 |
| Additional implemented APIs not in the specs (`AX-*`) | 25 |
| Total REST APIs documented | 74 |
| Spec APIs — Implemented | 0 |
| Spec APIs — Partially Implemented | 0 |
| Spec APIs — Not Implemented | 31 |
| Spec APIs — Spec-Code Mismatch | 18 |
| Spec APIs — Needs Verification | 0 |
| Background jobs / internal operations documented separately (not REST) | 7 jobs (`JOB-01…07`) + 1 internal service (`INT-01`) |

**Headline findings**

1. The code implements an **earlier Add a Driver design**: a flat `Driver` row, a 4-tab "pill" onboarding wizard, KYC checklist/pill review by an assigned verifier, a per-driver registration fee, Razorpay order + webhook, and manual ledger payments. The spec v2.x design (section-based save, consent, submit/intake lifecycle, status history, change requests, reminders, expiry, refunds, notification service) is mostly **not built**.
2. Of the 11 features: **0 fully implemented**, 2 partially implemented (F04 fee, F05 KYC), 5 Spec-Code Mismatch (F00, F01, F02, F03, F06 — see §2), 5 not implemented (F07–F11).
3. Cross-cutting gaps: **no role-based masking** of sensitive data; documents stored on **local disk** (no R2, no signed URLs, 10 MB, no content sniffing); **no notification service**; **no scheduled jobs** for Add a Driver (only a 30-second trip-offer sweep exists); **no status history**; role keys differ from `docs/roles.md`.
4. Tests: backend `vitest` run — **48 files passed, 1 skipped; 702 tests passed, 1 skipped**; frontend `nx test` — **34 files, 277 tests passed** (both executed during this analysis; see §10). Existing tests cover the *existing* design, not the spec requirements.

### 1.4 Conventions used in this document

- **Base path:** root-mounted, no `/api/v1` (matches spec). The Angular `ApiClient` base is `/api` (dev proxy) while most API services use `environment.apiUrl`.
- **Implemented envelope:** success `{ "data": <payload>, "error": null }` (lists may add `"meta"`); error `{ "data": null, "error": { "code": "<CODE>", "message": "<text>", "details"?: … } }` (`errorHandler.ts`, `validate.ts`). Zod failures return **422** `VALIDATION_ERROR` with `details = error.flatten()`. The `{success, message, data}` example in the task brief is **not** the repository convention. The specs define no envelope.
- **Authentication:** `Authorization: Bearer <JWT access token>` (`middleware/authenticate.ts`). The page spec §5.3 says "httpOnly cookie" — **mismatch** (see §12).
- **Authorization:** permission keys `<menuKey>:<action>` resolved from DB roles by `requirePermission`; ownership checks (`requireDriverOwnership`, `resolveOwnDriver`) for creator/own-record scope. The specs use roles; the table below maps the role keys.
- **Role keys:** spec (`docs/roles.md`) → seeded role (`prisma/seed.ts`):

| Spec role key | Seeded role key | Note |
|---|---|---|
| `driver` | `driver` | No admin-console grants (self-service by ownership) |
| `data_entry_operator` (DEO) | `data_operator` | Key differs |
| `sales_marketing` | `sales` (+ separate `marketing`) | Spec has one combined role; seed has two |
| `kyc_validator` | `kyc_verification` | Key differs |
| `admin`, `super_admin`, `support`, `customer` | same | — |
| `contributor` | not seeded | — |
| `vendor`, `company` | `vendor`, `company` | Seeded; spec permissions TBD |

- **Spec vs implemented path columns:** each API shows *Endpoint (specification)* and *Endpoint (implemented)*. "**None at this path**" means the spec route does not exist.
- **Spec wire schemas:** the specs list endpoints and data tables but rarely define JSON field names. Where a payload is shown for a *Not Implemented* API it is derived from the spec data tables and labelled as such — nothing is invented as a contract.

---

<a id="section-2-feature-index"></a>
## 2. Feature Index

| Feature No. | Feature Name | Specification File | Spec Version | Spec Status | Related APIs | Implementation Status |
|---|---|---|---|---|---|---|
| F00 | Add a Driver — page / index spec (routing, roles, journeys, API overview) | `docs/add-a-driver/add-a-driver.md` | 2.1.0 | Draft | All (index) | **Spec-Code Mismatch** |
| F01 | Personal Details tab (6 sections) | `docs/add-a-driver/personal-details/personal-details.md` | 2.1.0 | Specified | AD-001…AD-008 | **Spec-Code Mismatch** |
| F02 | Documents tab | `docs/add-a-driver/document-upload/document-upload.md` | 2.1.0 | Specified | AD-009…AD-013 | **Spec-Code Mismatch** |
| F03 | Preferences tab | `docs/add-a-driver/job-preferences/job-preferences.md` | 2.1.0 | Specified | AD-014 (+AD-008 lookups) | **Spec-Code Mismatch** |
| F04 | Consent and application fee | `docs/add-a-driver/consent-and-fee/consent-and-fee.md` | 2.1.0 | Specified | AD-015…AD-019 | **Partially Implemented** |
| F05 | Submit, intake and KYC status tracking | `docs/add-a-driver/kyc-status-tracking/kyc-status-tracking.md` | 2.1.0 | Specified | AD-020…AD-026 | **Partially Implemented** |
| F06 | Driver activation (shared account management) | `docs/add-a-driver/driver-activation/driver-activation.md` | 1.2.0 | Specified | AD-027, AD-028, AD-026 | **Spec-Code Mismatch** |
| F07 | Missing document reminders (shared job) | `docs/add-a-driver/missing-document-reminders/missing-document-reminders.md` | 1.2.0 | Specified | AD-029…AD-031, JOB-01 | **Not Implemented** |
| F08 | Document expiry and re-KYC (shared job) | `docs/add-a-driver/document-expiry/document-expiry.md` | 1.3.0 | Specified | AD-032…AD-034, JOB-02, JOB-06 | **Not Implemented** |
| F09 | Application refund (shared) | `docs/add-a-driver/application-refund/application-refund.md` | 1.2.0 | Specified | AD-035…AD-037, AD-018 (events), JOB-03 | **Not Implemented** |
| F10 | KYC notifications (shared service) | `docs/add-a-driver/kyc-notifications/kyc-notifications.md` | 1.2.0 | Specified | AD-038…AD-045, JOB-04, INT-01 | **Not Implemented** |
| F11 | Profile change requests | `docs/add-a-driver/profile-change-requests/profile-change-requests.md` | 1.1.0 | Specified | AD-046…AD-049 | **Not Implemented** |

Feature status roll-up: Implemented 0 · Partially Implemented 2 (F04, F05) · Spec-Code Mismatch 5 (F00, F01, F02, F03, F06) · Not Implemented 5 (F07–F11) · Needs Verification 0. The page spec (F00) is classed Spec-Code Mismatch because its routing (`/application`, `/drivers/new`, `/drivers/:id/edit`), 3-tabs + submit structure, status vocabulary and root API table differ from the code.

---

<a id="section-3-api-inventory"></a>
## 3. API Inventory

Status values: see §1.2. `AD-*` = defined by the specification; `AX-*` = additional implementation not in the specification. Audience classes: **Public**, **Authenticated driver**, **Admin/Super Admin**, **Support**, **KYC Validator**, **Data Entry Operator (DEO)**, **Sales & Marketing**, **Provider callback**, and (separately, §3.3) **Internal operations / background jobs**.

### 3.1 Specification-defined APIs (AD-*)

| API ID | Feature | HTTP Method | Endpoint (spec → impl if different) | Purpose | Auth Required | Allowed Roles (spec) | Implementation Status |
|---|---|---|---|---|---|---|---|
| [AD-001](#ad-001) | F01 | POST | `/drivers` | Spec: first save of the Personal section creates the draft driver (`kycStatus=draft`) and runs the duplicate check. | Yes | Creators: Driver (own), DEO, Sales & Marketing, Admin, Super Admin | Spec-Code Mismatch |
| [AD-002](#ad-002) | F01 | GET | `/drivers/:driverId` → impl `GET /drivers/:id/details · GET /drivers/me` | Spec: load all sections, completion state and role-masked fields of one application. | Yes | Creators, KYC Validator, Support (masked) | Spec-Code Mismatch |
| [AD-003](#ad-003) | F01 | PATCH | `/drivers/:driverId/sections/:section` → impl `PATCH /drivers/:id · /drivers/me · /drivers/me/pill` | Spec: save one of `personal\|address\|health\|bank\|education\|employment` with an `updated_at` conflict check; active driver → 202 change request. | Yes | Creators: Driver (own), DEO, Sales & Marketing, Admin, Super Admin | Spec-Code Mismatch |
| [AD-004](#ad-004) | F01 | POST | `/drivers/:driverId/phone/otp` (no route) | Send a 6-digit OTP to the driver's phone so the phone can be verified (driver enters it, or staff type what the driver reads out). | Yes | Creators: Driver (own), DEO, Sales & Marketing, Admin, Super Admin | Not Implemented |
| [AD-005](#ad-005) | F01 | POST | `/drivers/:driverId/phone/verify` (no route) | Verify the OTP and mark the driver's phone as verified (unlocks the Documents tab). | Yes | Creators: Driver (own), DEO, Sales & Marketing, Admin, Super Admin | Not Implemented |
| [AD-006](#ad-006) | F01 | POST | `/drivers/:driverId/photo` → impl `POST /drivers/:id/documents (Profile Photo)` | Spec: dedicated photo upload (GIF/PNG/JPG ≤ 5 MB, camera or file) to the private R2 bucket. | Yes | Creators: Driver (own), DEO, Sales & Marketing, Admin, Super Admin | Spec-Code Mismatch |
| [AD-007](#ad-007) | F01 | GET | `/lookups/ifsc/:ifsc` (no route) | Resolve bank name and branch from an IFSC (Razorpay IFSC API, cached); the bank fields are read-only after lookup. | Yes | Logged in (any role) | Not Implemented |
| [AD-008](#ad-008) | F01 | GET | `/lookups/:type` → impl `GET /masters/* (+ /masters/onboarding-options)` | Spec: one lookup endpoint for gender, marital-status, relationship, language, blood-group, eye-vision, qualification, state, account-type, shift, dura | Yes | logged in | Spec-Code Mismatch |
| [AD-009](#ad-009) | F02 | POST | `/drivers/:driverId/documents` | Upload one document (1–2 files: front/back) with the details its type needs. | Yes | Creators: Driver (own), DEO, Sales & Marketing, Admin, Super Admin; locked in `submitted`/`under_review`; KYC Validator  | Spec-Code Mismatch |
| [AD-010](#ad-010) | F02 | GET | `/drivers/:driverId/documents` | List every document record of a driver (newest first), including removed ones. | Yes | per-role view (Aadhaar number/image masked by role) | Spec-Code Mismatch |
| [AD-011](#ad-011) | F02 | DELETE | `/drivers/:driverId/documents/:documentId` | Soft-delete (archive) a document; the file is kept for audit. | Yes | Creators; locked in review; active driver → change request | Spec-Code Mismatch |
| [AD-012](#ad-012) | F02 | GET | `/drivers/:driverId/documents/:documentId/file` → impl `GET /uploads/drivers/:id/:file` | Spec: return a 5-minute signed URL to the private R2 object and write an audit row. | Yes | per-role (Aadhaar image restricted) | Spec-Code Mismatch |
| [AD-013](#ad-013) | F02 | GET | `/lookups/document-type` → impl `GET /masters/personal-docs\|health-docs\|police-docs` | Spec: document types with their required details (number/issue/expiry flags, required group). | Yes | Code: master permission `masters.personal-docs\|health-docs\|police-docs:view`, or onboarding-options rule (AD-008). | Spec-Code Mismatch |
| [AD-014](#ad-014) | F03 | PUT | `/drivers/:driverId/preferences` → impl `PATCH (flat Driver columns)` | Spec: replace the whole preferences tab in one Save (area, PIN codes, shift, duration, vehicle ≥ 1, states); active driver saves immediately. | Yes | Creators: Driver (own), DEO, Sales & Marketing, Admin, Super Admin; S&M draft + flagged only; KYC/Support view | Spec-Code Mismatch |
| [AD-015](#ad-015) | F04 | POST | `/drivers/:driverId/consent` (no route) | Record that the driver accepted the versioned terms (which state the fee and the no-refund rule). | Yes | Creators: Driver (own), DEO, Sales & Marketing, Admin, Super Admin | Not Implemented |
| [AD-016](#ad-016) | F04 | POST | `/drivers/:driverId/payments` → impl `POST /workflow/driver/payment-order` | Spec: create a `DRIVER_APPLICATION_FEE` Razorpay order for the driver (online journey, or staff taking Razorpay on behalf). | Yes | Driver (own), DEO, S&M, Admin, Super Admin | Spec-Code Mismatch |
| [AD-017](#ad-017) | F04 | POST | `/drivers/:driverId/payments/manual` → impl `POST /workflow/accounts/movements` | Spec: DEO / S&M / Admin / Super Admin record cash or UPI with a reference (UPI txn id 12 digits, or cash receipt number). | Yes | permission `driver.payment.record_manual` → DEO, S&M, Admin, Super Admin | Spec-Code Mismatch |
| [AD-018](#ad-018) | F04 (also F09 refund events) | POST | `/payments/webhook` → impl `POST /payments/provider/webhook` | Receive Razorpay events and settle payments exactly once. | No | Razorpay (signed) | Spec-Code Mismatch |
| [AD-019](#ad-019) | F04 | POST | `/drivers/:driverId/payments/:paymentId/confirm` (no route) | Admin confirms a payment manually (reason required) when the webhook never arrived (deducted-not-confirmed case). | Yes | Permission `driver.payment.confirm`: Admin, Super Admin | Not Implemented |
| [AD-020](#ad-020) | F05 | POST | `/drivers/:driverId/submit` (no route) | Driver submit → `submitted` (DEO intake queue). | Yes | Permission `driver.kyc.forward` (DEO, S&M, Admin, Super Admin) for forward; Driver for own submit. Creators: Driver (own | Not Implemented |
| [AD-021](#ad-021) | F05 | GET | `/kyc-validators` → impl `GET /drivers/eligible-verifiers` | Dropdown of active KYC validators for forwarding/assignment. | Yes | DEO, S&M, Admin, Super Admin | Spec-Code Mismatch |
| [AD-022](#ad-022) | F05 | GET | `/intake-queue` (no route) | List unclaimed `submitted` online applications, oldest first; opening one claims it. | Yes | Permission `driver.intake.work`: DEO, Admin, Super Admin (S&M excluded) | Not Implemented |
| [AD-023](#ad-023) | F05 | POST | `/drivers/:driverId/intake/claim` (no route) | Atomically claim an unclaimed application; the loser gets 409. | Yes | `driver.intake.work` | Not Implemented |
| [AD-024](#ad-024) | F05 | POST | `/drivers/:driverId/intake/return` (no route) | Return a `submitted` application to the driver as `changes_requested` with ≥ 1 per-item comment. | Yes | Claiming DEO, Admin, Super Admin | Not Implemented |
| [AD-025](#ad-025) | F05 | POST | `/drivers/:driverId/kyc-assignment` → impl `PATCH /drivers/:id/assign-verifier` | Assign (or change) the named validator on a driver. | Yes | claiming DEO, Admin, Super Admin (`driver.kyc.reassign`: Admin, Super Admin) | Spec-Code Mismatch |
| [AD-026](#ad-026) | F05 / F06 | GET | `/drivers/:driverId/status-history` (no route) | Append-only history of KYC and account status changes (`type KYC\|ACCOUNT`, from, to, reason, by, role, source, document, time). | Yes | Per page §1.1 (Driver own, staff roles, Support status only) | Not Implemented |
| [AD-027](#ad-027) | F06 | PATCH | `/drivers/:driverId/account-status` → impl `PATCH /drivers/:id/status` | Spec: four actions with transition rules, eligibility checks, reason (10–500 chars), `updatedAt` 409 and history row. | Yes | Admin, Super Admin (`driver.account_status.manage`) | Spec-Code Mismatch |
| [AD-028](#ad-028) | F06 | POST | `Existing login endpoint` → impl `POST /auth/otp/verify · /auth/password/login` | Spec: block `deactivated`; give other non-active statuses a dashboard-only session. | No | Public | Spec-Code Mismatch |
| [AD-029](#ad-029) | F07 | GET | `/drivers/:driverId/document-requirements` (no route) | List the driver's outstanding required items (driving licence, identity, police): name, reason, deadline, days left, last reminder date. | Yes | Driver own; Enrolling DEO / KYC per profile view (Q4); Enrolling S&M requirement names and deadlines; Admin, Super Admin | Not Implemented |
| [AD-030](#ad-030) | F07 | GET | `/drivers/:driverId/document-reminders` (no route) | Reminder cycles with per-recipient, per-channel delivery status, safe failure reason, attempts and stop reason. | Yes | Admin, Super Admin full history; other staff per profile view (Q4) | Not Implemented |
| [AD-031](#ad-031) | F07 | POST | `/drivers/:driverId/document-reminders/:reminderId/deliveries/:deliveryId/retry` (no route) | Retry one failed channel only. | Yes | Permission `driver.document_reminder.retry`: Admin, Super Admin | Not Implemented |
| [AD-032](#ad-032) | F08 | GET | `/drivers/:driverId/document-expiry` (no route) | Monitored documents, countdown state (`active\|paused\|cleared\|breached`), remaining time and earliest deadline. | Yes | Driver own; Admin/Super Admin all; S&M excluded from every view | Not Implemented |
| [AD-033](#ad-033) | F08 | GET | `/drivers/:driverId/document-expiry/events` (no route) | Append-only events (type, document, time, source, outcome) and delivery status. | Yes | Admin, Super Admin everything; others per profile view (Q8) | Not Implemented |
| [AD-034](#ad-034) | F08 | POST | `/drivers/:driverId/document-expiry/notifications/:notificationId/retry` (no route) | Retry one failed channel. | Yes | Permission `driver.document_expiry.retry`: Admin, Super Admin | Not Implemented |
| [AD-035](#ad-035) | F09 | POST | `/drivers/:driverId/refund-requests` (no route) | Raise a refund request for a captured `DRIVER_APPLICATION_FEE` payment for one of 4 reasons. | Yes | Permission `driver.refund.request` (proposed): Driver own, Admin, Super Admin | Not Implemented |
| [AD-036](#ad-036) | F09 | GET | `/drivers/:driverId/refund-requests` (no route) | Role-filtered refund list. | Yes | Driver own; Admin/SA full; Support status & amounts only (no Razorpay reference — Q3) | Not Implemented |
| [AD-037](#ad-037) | F09 | POST | `/drivers/:driverId/refund-requests/:refundId/decision` (no route) | Approve or reject with a reason; approval triggers a Razorpay refund to the original method. | Yes | Permission `driver.refund.decide` (proposed): Admin, Super Admin | Not Implemented |
| [AD-038](#ad-038) | F10 | GET | `/notifications` (no route) | Paged delivery log: event, channel, status, times, attempts, masked recipient, safe failure reason, redacted content. | Yes | Permission `notification.log.view` (proposed): Admin, Super Admin, Support | Not Implemented |
| [AD-039](#ad-039) | F10 | GET | `/notifications/:notificationId` (no route) | One log row with cleaned provider response. | Yes | `notification.log.view` | Not Implemented |
| [AD-040](#ad-040) | F10 | POST | `/notifications/:notificationId/retry` (no route) | Retry a `failed` row; a sent row gets 409. | Yes | `notification.log.retry`: Admin, Super Admin (Support: no) | Not Implemented |
| [AD-041](#ad-041) | F10 | GET | `/notification-templates` (no route) | Templates by event, channel, language (`en`, `hi`), audience, status (`draft\|active\|inactive`), version. | Yes | `notification.template.manage`: Admin, Super Admin | Not Implemented |
| [AD-042](#ad-042) | F10 | POST | `/notification-templates` (no route) | Create an English or Hindi template. | Yes | `notification.template.manage` | Not Implemented |
| [AD-043](#ad-043) | F10 | PUT | `/notification-templates/:templateId` (no route) | Edit a template. | Yes | `notification.template.manage` | Not Implemented |
| [AD-044](#ad-044) | F10 | POST | `/notification-templates/:templateId/preview` (no route) | Render a template with sample variables. | Yes | `notification.template.manage` | Not Implemented |
| [AD-045](#ad-045) | F10 | POST | `/notifications/provider-webhook/:provider` (no route) | Receive SMS/email delivery receipts (spec marks this as *proposed*; open Q3 asks whether `delivered` is needed). | No | Provider (signed) | Not Implemented |
| [AD-046](#ad-046) | F11 | GET | `/drivers/:driverId/change-requests` (no route) | Requests with items (section/document, field, old value, new value — masked), status `pending\|accepted\|rejected\|withdrawn`. | Yes | Per page §1.1 | Not Implemented |
| [AD-047](#ad-047) | F11 | GET | `/change-requests?queue=minor\|kyc` (no route) | Reviewer queues. | Yes | `driver.change_request.decide_minor` (DEO, Admin, SA) / `decide_kyc` (KYC, Admin, SA) | Not Implemented |
| [AD-048](#ad-048) | F11 | POST | `/change-requests/:changeRequestId/decision` (no route) | Decide; accept applies the change in one transaction with audit and history. | Yes | Per type; never the requester | Not Implemented |
| [AD-049](#ad-049) | F11 | POST | `/change-requests/:changeRequestId/withdraw` (no route) | Withdraw a pending request. | Yes | Whoever raised it | Not Implemented |

### 3.2 Additional implemented APIs (AX-*)

| API ID | Feature | HTTP Method | Endpoint (implemented) | Purpose | Auth Required | Allowed Roles (code) | Implementation Status |
|---|---|---|---|---|---|---|---|
| [AX-01](#ax-01) | AX | GET | `/drivers/application-options` | Active Driver Types for the public "Become a Driver" form. | No | Public | Additional Implementation |
| [AX-02](#ax-02) | AX | POST | `/drivers/applications` | Creates an incomplete `Driver` stub (source "website") from name + phone + driver type; no login, payment or approval is created. | No | Public | Additional Implementation |
| [AX-03](#ax-03) | AX | GET | `/drivers/search` | Paged, filtered driver registry (KYC state, fee, licence, login-link filters). | Yes | `drivers:view`; vendor/sales/data_operator limited to drivers they created (`driverOwnerScope`) | Additional Implementation |
| [AX-04](#ax-04) | AX | DELETE | `/drivers/:id` | Hard-delete a driver record. | Yes | `drivers:delete` — not in any seeded baseline, so effectively `super_admin` only. Spec: Admin ✅ delete; DEO/S&M ❌. | Additional Implementation |
| [AX-05](#ax-05) | AX | PATCH | `/drivers/:id/link-user` | Grants portal login by linking an existing `User` (auto-assigns role `driver`). | Yes | `drivers:assign` + ownership | Additional Implementation |
| [AX-06](#ax-06) | AX | PATCH | `/drivers/:id/unlink-user` | Removes portal access link (role not removed). | Yes | `drivers:assign` + ownership | Additional Implementation |
| [AX-07](#ax-07) | AX | POST | `/drivers/:id/create-user` | Creates a `User` from the driver's phone/email, assigns role `driver`, links it. | Yes | `drivers:assign` + ownership | Additional Implementation |
| [AX-08](#ax-08) | AX | GET | `/drivers/:id/assignment` | Small projection for the assign dialog. | Yes | `drivers:assign` + ownership | Additional Implementation |
| [AX-09](#ax-09) | AX | GET | `/drivers/assigned-to-me` | The caller's assigned drivers (admins with `drivers:assign` see the full queue). | Yes | `kyc-assignments:view` | Additional Implementation |
| [AX-10](#ax-10) | AX | GET | `/drivers/assigned-to-me/:id` | Driver record for review; non-assigned callers get 404 (no existence leak). | Yes | `kyc-assignments:view` + assignment (admins: any) | Additional Implementation |
| [AX-11](#ax-11) | AX | GET | `/drivers/:id/pill-review` | Checklist (items, hashes, Pass/Issue state, approval readiness) for a driver. | Yes | `drivers:view` + ownership | Additional Implementation |
| [AX-12](#ax-12) | AX | GET | `/drivers/assigned-to-me/:id/pill-review` | Same as AX-11, ownership-scoped to the assignee (admins unscoped). | Yes | `kyc-assignments:view` | Additional Implementation |
| [AX-13](#ax-13) | AX | PATCH | `/drivers/:id/pill-review` | Saves Pass or Issue for one checklist item; on Issue a "KYC changes requested" portal message is created for the driver. | Yes | `kyc-assignments:edit` + assigned verifier | Additional Implementation |
| [AX-14](#ax-14) | AX | PATCH | `/drivers/:id/kyc-checklist` | Sets personal/health/education/police category status + notes. | Yes | `kyc-assignments:edit` + assigned verifier | Additional Implementation |
| [AX-15](#ax-15) | AX | POST | `/drivers/:id/kyc-approval` | Sets `Driver.status = "Verified"` only when every checkable item currently Passes and the licence is current. | Yes | `drivers:edit` and `drivers:assign` + ownership (admin, super_admin). Spec: KYC Validator decides `approved`. | Additional Implementation |
| [AX-16](#ax-16) | AX | GET | `/drivers/:id/dl-verification` | DL review/consent state used by inline DL check. | Yes | `drivers:view` + ownership | Additional Implementation |
| [AX-17](#ax-17) | AX | POST | `/drivers/:id/dl-verification/preflight` | Runs the external DL check for the assigned reviewer, then returns the pill review state. | Yes | `kyc-assignments:edit` | Additional Implementation |
| [AX-18](#ax-18) | AX | GET | `/drivers/me/pill-review` | Driver sees which items passed or need correction ("Fix this"). | Yes | Own driver, Active account only | Additional Implementation |
| [AX-19](#ax-19) | AX | GET | `/drivers/me/dl-verification` | DL consent/review state for the driver. | Yes | Own driver | Additional Implementation |
| [AX-20](#ax-20) | AX | POST | `/workflow/payment-confirm` | After Razorpay checkout, verifies the signature and fetches the payment from Razorpay, then settles it idempotently. | Yes | Authenticated; intent must belong to the caller (`userId`) | Additional Implementation |
| [AX-21](#ax-21) | AX | GET | `/workflow/driver/overview` | Eligibility/fee state, own ledger movements, trips, offers and pending payout (the fee page reads `fee`, `driver.registrationFeeRequired`, `movements` | Yes | Own driver | Additional Implementation |
| [AX-22](#ax-22) | AX | GET | `/workflow/accounts/drivers/:id/fee` | Fee policy, totals (received, refunded, waived, remaining) and the latest 20 receipts for a driver. | Yes | `payments.overview:view` + creator scope | Additional Implementation |
| [AX-23](#ax-23) | AX | PATCH | `/workflow/accounts/drivers/:id/fee-policy` | Sets whether a registration fee is required and how much (paise) per driver. | Yes | `payments.overview:edit` + creator scope | Additional Implementation |
| [AX-24](#ax-24) | AX | GET | `/workflow/messages` | Lists `PortalMessage` rows (e.g. | Yes | Any signed-in user, own rows only | Additional Implementation |
| [AX-25](#ax-25) | AX | POST | `/auth/otp/request` | Sends a 6-digit OTP by SMS (phone) or SMTP email for driver sign-in/sign-up. | No | Public | Additional Implementation |

### 3.3 Background jobs, webhooks and internal operations (not public REST user APIs)

Documented in §8. The specs name job endpoints protected by `CRON_SECRET`; they are listed here only so IDs are consistent.

| ID | Name | Spec trigger / endpoint | Owner feature | Status |
|---|---|---|---|---|
| JOB-01 | Missing-document reminder run | `POST /jobs/missing-document-reminders` (`CRON_SECRET`), daily + events | F07 | Not Implemented |
| JOB-02 | Document-expiry run | `POST /jobs/document-expiry` (`CRON_SECRET`), daily | F08 | Not Implemented |
| JOB-03 | Application-refund run | `POST /jobs/application-refund` (`CRON_SECRET`), daily | F09 | Not Implemented |
| JOB-04 | Notification outbox worker | `POST /jobs/notifications` (`CRON_SECRET`); continuous vs daily open (Q10) | F10 | Not Implemented |
| JOB-05 | 30-day application timeout (`unapproved`) | System rule; no endpoint named in spec ("existing job setup") | F05 | Not Implemented |
| JOB-06 | Auto-suspension 15 days after expiry | System rule (driver-activation daily suspension job); countdown owned by F08 | F06 / F08 | Not Implemented |
| JOB-07 | Stuck-payment settlement (recommended) | Recommendation in consent-and-fee §8 | F04 | Not Implemented (optional) |
| INT-01 | `NotificationService.send()` (internal) | In-process call, not REST | F10 | Not Implemented |
| WH-01 | Razorpay webhook | `POST /payments/webhook` (spec) / `/payments/provider/webhook` (code) — see [AD-018](#ad-018) | F04 / F09 | Spec-Code Mismatch |
| WH-02 | Provider delivery receipts (proposed) | [AD-045](#ad-045) | F10 | Not Implemented |

### 3.4 Counts by status

| Status | Spec APIs (AD-*) |
|---|---|
| Implemented | 0 |
| Partially Implemented | 0 |
| Not Implemented | 31 |
| Spec-Code Mismatch | 18 |
| Needs Verification | 0 |
| **Total** | 49 |

Additional Implementation (AX-*): **25**.

### 3.5 Audience classification of the spec APIs

| Audience | APIs |
|---|---|
| Public | [AX-01](#ax-01), [AX-02](#ax-02), [AX-25](#ax-25), [AD-028](#ad-028) |
| Authenticated driver (own record) | [AD-002](#ad-002), [AD-003](#ad-003), [AD-006](#ad-006), [AD-009](#ad-009), [AD-010](#ad-010), [AD-011](#ad-011), [AD-012](#ad-012), [AD-014](#ad-014), [AD-016](#ad-016), [AD-035](#ad-035), [AD-036](#ad-036), [AD-046](#ad-046), [AD-049](#ad-049), [AX-18](#ax-18), [AX-19](#ax-19), [AX-21](#ax-21), [AX-24](#ax-24) |
| Admin / Super Admin | [AD-019](#ad-019), [AD-025](#ad-025), [AD-027](#ad-027), [AD-031](#ad-031), [AD-034](#ad-034), [AD-037](#ad-037), [AD-038](#ad-038), [AD-039](#ad-039), [AD-040](#ad-040), [AD-041](#ad-041), [AD-042](#ad-042), [AD-043](#ad-043), [AD-044](#ad-044), [AX-04](#ax-04), [AX-05](#ax-05), [AX-06](#ax-06), [AX-07](#ax-07), [AX-15](#ax-15), [AX-22](#ax-22), [AX-23](#ax-23) |
| Support | [AD-029](#ad-029), [AD-036](#ad-036), [AD-038](#ad-038), [AD-039](#ad-039), [AD-046](#ad-046) |
| KYC Validator | [AD-047](#ad-047), [AD-048](#ad-048), [AX-09](#ax-09), [AX-10](#ax-10), [AX-12](#ax-12), [AX-13](#ax-13), [AX-14](#ax-14), [AX-17](#ax-17) |
| Data Entry Operator (DEO) | [AD-001](#ad-001), [AD-017](#ad-017), [AD-020](#ad-020), [AD-021](#ad-021), [AD-022](#ad-022), [AD-023](#ad-023), [AD-024](#ad-024), [AD-047](#ad-047), [AD-048](#ad-048) |
| Sales & Marketing | [AD-001](#ad-001), [AD-017](#ad-017), [AD-020](#ad-020), [AD-021](#ad-021) |
| Staff lookups (any logged-in user) | [AD-007](#ad-007), [AD-008](#ad-008), [AD-013](#ad-013) |
| Provider callback (signed) | [AD-018](#ad-018), [AD-045](#ad-045) |

---

<a id="section-4-detailed-api-documentation"></a>
## 4. Detailed API Documentation

Each entry carries its own contract. "Implemented" payloads were read from the Zod schemas / handlers; "specification" payloads from the feature spec tables. Where the two differ both are shown.

### 4.1 F01 — Personal Details

<a id="ad-001"></a>
#### AD-001 — Create draft driver (first Personal save)

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-001 |
| Feature | F01 Personal Details |
| HTTP Method | POST |
| Endpoint (specification) | `/drivers` |
| Endpoint (implemented) | `/drivers` |
| Purpose | Spec: first save of the Personal section creates the draft driver (`kycStatus=draft`) and runs the duplicate check. Code: creates a flat `Driver` row from the onboarding form payload. |
| Authentication | Required (Bearer JWT) |
| Authorization | Spec: Creators: Driver (own), DEO, Sales & Marketing, Admin, Super Admin. Code: permission `drivers:create` (seeded: admin, vendor, sales, data_operator; super_admin all). The `driver` role has no `drivers:create`, so a Driver cannot create their own application through this route. |
| Content-Type | application/json |
| Implementation Status | **Spec-Code Mismatch** |
| Audience class | Authenticated staff API (admin console). Not callable by a Driver user. |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| Idempotency-Key (header) | UUID string | Spec: yes. Code: optional | Replays the first result | Code: must be a UUID else 422 `IDEMPOTENCY_KEY_INVALID`; a replay by the same owner returns 200 with the existing driver |

**Request Payload**

Specification defines **no wire schema**; the Personal-section fields below come from personal-details §4. Implemented contract: `CreateDriverSchema` (flat, no sections, not `.strict()` — unknown keys are stripped, not rejected).

```json
// Implemented (CreateDriverSchema) — minimum valid body
{
  "firstName": "Ravi",
  "gender": "Male",
  "lastName": "Kumar",
  "phone": "9876543210",
  "email": "ravi@example.com",
  "dob": "1990-05-12",
  "emergencyNumber": "9123456780",
  "fatherName": "…", "motherName": "…", "maritalStatus": "…",
  "stepCompleted": 1, "subStepCompleted": 0
}
```

| Field | Data Type | Required | Validation | Description |
|---|---|---|---|---|
| firstName | string | Yes (spec & code) | Code: min 1. Spec: letters, space, `.`, `'`, max 50 | Given name |
| middleName | string | Spec: no. Code: **field does not exist** | Spec: same rule as firstName | Spec-only field |
| lastName | string | No | Code: free string | Surname |
| dob | string (date) | Spec: yes. Code: no | Code: not in the future. Spec: age ≥ 18 (**not enforced in code**) | Date of birth; server derives `age` |
| phone | string | Spec: yes (OTP-verified, unique). Code: no | Code: none on this route (free string); spec: 10 digits, unique | Driver phone |
| email | string | No | Code: valid email, `""` coerced to undefined. Spec: unique if given (**not enforced**) | Email |
| gender | string | Yes (spec & code) | Code: min 1. Spec: Male/Female/Other | Gender |
| emergencyNumber | string | Spec: yes (name, relationship, phone). Code: no | Code: free string; no name/relationship fields exist | Emergency contact (spec requires 3 sub-fields) |
| fatherName / motherName | string | No | — | Spec: first+last name pairs; code: one string each |
| maritalStatus, languages | string / string[] | languages: spec ≥1 | Code: `language` (legacy string); `languages` accepted only on `/drivers/me` | Lookup values |
| stepCompleted, subStepCompleted, completeStep | int / int / bool | No | 1–4 / 0–3 | Code-only onboarding-wizard progress, not in spec |

**Success Response**

Implemented (201 Created; **200** with the existing record on an `Idempotency-Key` replay):

```json
{ "data": {
    "id": "uuid", "firstName": "Ravi", "lastName": "Kumar", "phone": "9876543210",
    "status": "Non-Verified", "accountStatus": "Active", "onboardingStatus": "in_progress",
    "completedSubSteps": [10], "completionPercentage": 9,
    "createdByUserId": "<caller>", "documents": [], "driverStatusName": null,
    "user": null, "assignedVerifier": null
  }, "error": null }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 201 | Created | Draft created (Impl: `res.status(201)`) | Both |
| 200 | OK | Same `Idempotency-Key` replayed (Impl). Spec leaves the replay status undefined | Impl |
| 409 | Conflict | Spec: phone/email/DL duplicate → "A driver with this phone number is already registered." **Not implemented** — only Prisma P2002 on `creationRequestId`/user conflicts maps to `CONFLICT` | Spec |
| 422 | Validation Error | `VALIDATION_ERROR` (Zod) / `IDEMPOTENCY_KEY_INVALID` / `DL_FORMAT_INVALID` / `KYC_REVIEW_REQUIRED` | Impl |
| 401 | Unauthorized | Missing/invalid bearer token (`authenticate`; `requirePermission` also returns 401 `UNAUTHORIZED`) | Impl |
| 403 | Forbidden | Caller lacks the permission key (`FORBIDDEN`, "Missing permission <menu>:<action>") | Impl |
| 500 | Internal Server Error | Unhandled error → `SERVER_ERROR` | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "VALIDATION_ERROR", "message": "Invalid request body", "details": { "formErrors": [], "fieldErrors": { "firstName": ["String must contain at least 1 character(s)"] } } } }
```

**Business Rules**

- First save creates the draft; repeated quick saves must create one draft (idempotency key) — spec personal-details AC#2.
- Phone and email duplicates are **blocked**; Aadhaar last-4 + name + DOB is a **warning only** (page §5.3).
- Locked fields for DEO / S&M: OTP-verified phone & email, DL & police expiry dates (page §1).
- Every save is audit logged with old and new values (personal-details §4). Code: `driver.create` audit row is written with the created driver as `after`.
- Creating a Driver as `Verified` directly is refused (code: `KYC_REVIEW_REQUIRED`).

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | apps/mera-driver/src/app/core/drivers/drivers-api.service.ts | `DriversApiService.create()` (line ~417, sends `Idempotency-Key`) | Implemented (admin console only) |
| Frontend page | apps/mera-driver/src/app/pages/account/drivers/drivers.ts | `addDriver()` / `openAddDriverForm()` — 4-tab "pill" wizard | Partial (different UX from spec 3 tabs + submit) |
| Route | apps/mera-driver-api/src/routes/drivers.routes.ts | `router.post('/')` line 116 | Implemented |
| Controller | apps/mera-driver-api/src/routes/drivers.routes.ts | inline handler (idempotency replay, audit) | Implemented |
| Validation | apps/mera-driver-api/src/schemas/business.schema.ts | `CreateDriverSchema` (line 62) | Partial (no duplicates, age, OTP, middle name) |
| Service | apps/mera-driver-api/src/services/driver.service.ts | `createDriver()` line 157 | Partial |
| Database | apps/mera-driver-api/prisma/schema.prisma | `Driver` (flat; `creationRequestId @unique`; no unique on phone/email/dlNo) | Partial |

**Implementation Gap**

- No duplicate check: `Driver.phone`, `email`, `dlNo` have **no unique constraint** and `createDriver` does no lookup (the only duplicate guard is the public `POST /drivers/applications`, phone only).
- No age ≥ 18 rule, no `middleName`, no structured emergency contact (name + relationship + phone), no parents first/last split, no `phone_verified` flag, no `driver_addresses/health/languages/bank/education/employment` section tables (everything is columns on `Driver`).
- Route is staff-only; the online Driver journey (own application) has no `POST /drivers` equivalent — a Driver row is created by staff or by the public stub application (AX-02).
- Response does not return per-section `is_complete`/`updated_at` (needed for the 409 `updated_at` check).

---

<a id="ad-002"></a>
#### AD-002 — Load application

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-002 |
| Feature | F01 Personal Details |
| HTTP Method | GET |
| Endpoint (specification) | `/drivers/:driverId` |
| Endpoint (implemented) | `No `GET /drivers/:id`. Closest: `GET /drivers/:id/details` (staff), `GET /drivers/me` (own driver)` |
| Purpose | Spec: load all sections, completion state and role-masked fields of one application. Code: `/drivers/:id/details` returns a read-only details view; `/drivers/me` returns the raw `Driver` row. |
| Authentication | Required (Bearer JWT) |
| Authorization | Spec: Creators, KYC Validator, Support (masked). Code: `drivers:view` + `requireDriverOwnership` (creator-scope for vendor/sales/data_operator); own driver via `resolveOwnDriver`; KYC verifier via `assigned-to-me/:id`. |
| Content-Type | application/json |
| Implementation Status | **Spec-Code Mismatch** |
| Audience class | Authenticated driver / staff |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| driverId (path) | UUID | Yes | Driver id | Code: `/:id/details` and `/:id/documents` take `:id`; unknown id → 404 `NOT_FOUND` "Driver not found" |

**Request Payload**

No request body.

**Success Response**

Implemented `GET /drivers/:id/details` returns the shape built by `driverDetails()` (header, sections, documents, fee, KYC state); `GET /drivers/me` returns the `getDriverById` object (all columns + `documents`, `driverStatusMaster`, `user`, `assignedVerifier`). Both set `Cache-Control: private, no-store`.

```json
{ "data": { "id": "uuid", "firstName": "…", "status": "Non-Verified", "accountStatus": "Active", "documents": [ { "id": "uuid", "category": "police", "type": "…", "regNo": null, "expiresAt": null, "archivedAt": null } ] }, "error": null }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Record returned | Both |
| 404 | Not Found | Driver absent or outside the caller's ownership scope (`NOT_FOUND`) | Both |
| 401 | Unauthorized | Missing/invalid bearer token (`authenticate`; `requirePermission` also returns 401 `UNAUTHORIZED`) | Impl |
| 403 | Forbidden | Caller lacks the permission key (`FORBIDDEN`, "Missing permission <menu>:<action>") | Impl |
| 500 | Internal Server Error | Unhandled error → `SERVER_ERROR` | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "FORBIDDEN", "message": "Missing permission drivers:edit" } }
```

**Business Rules**

- Masking happens in the API per page §1.1 (DOB/ID numbers masked for DEO/S&M/Admin; bank last 4 for DEO/S&M/Support; Aadhaar by role; Support cannot see health/parents).
- Customer/Contributor have no access; Support sees Partial.
- Unknown driver → 404 "Driver not found."

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | apps/mera-driver/src/app/core/drivers/drivers-api.service.ts | `DriversApiService.get/list` (list + `assignment`); details page uses `/details` | Partial |
| Route | apps/mera-driver-api/src/routes/drivers.routes.ts | `router.get('/:id/details')` line 70; no `/:id` route | Missing at spec path |
| Route (own) | apps/mera-driver-api/src/routes/driverSelf.routes.ts | `router.get('/')` line 71 | Implemented (different path) |
| Service | apps/mera-driver-api/src/services/driver-details.service.ts | `driverDetails()` | Partial |
| Service | apps/mera-driver-api/src/services/driver.service.ts | `getDriverById()` line 116 | Implemented (unmasked) |
| Database | apps/mera-driver-api/prisma/schema.prisma | `Driver`, `DriverDocument` | Partial |

**Implementation Gap**

- No `GET /drivers/:driverId` route exists.
- No role-based masking found in `src/services`/`src/routes` (grep for mask/last4/encrypt returned nothing): full phone, DOB, bank account number (`Driver.bankAccountNo` plain string) are returned to every role that can read the driver.
- No section completion / `updated_at` per section; no KYC status values from the spec (`draft`, `submitted`, `under_review`…); returns `status` ∈ {Verified, Partially Verified (P/K), Non-Verified, Blacklisted, Closed, Not Useful}.

---

<a id="ad-003"></a>
#### AD-003 — Save a section

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-003 |
| Feature | F01 Personal Details |
| HTTP Method | PATCH |
| Endpoint (specification) | `/drivers/:driverId/sections/:section` |
| Endpoint (implemented) | ``PATCH /drivers/:id` (staff), `PATCH /drivers/me` and `PATCH /drivers/me/pill` (own driver)` |
| Purpose | Spec: save one of `personal\|address\|health\|bank\|education\|employment` with an `updated_at` conflict check; active driver → 202 change request. Code: partial update of the flat `Driver` row. |
| Authentication | Required (Bearer JWT) |
| Authorization | Spec: Creators: Driver (own), DEO, Sales & Marketing, Admin, Super Admin. Code: `drivers:edit` + ownership (staff); driver ownership only (`/drivers/me*`). |
| Content-Type | application/json |
| Implementation Status | **Spec-Code Mismatch** |
| Audience class | Authenticated driver / staff |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| driverId / :id (path) | UUID | Yes | Target driver | 404 if absent/out of scope |
| section (path) | enum | Spec: yes. Code: **does not exist** | personal, address, health, bank, education, employment | — |

**Request Payload**

Spec payload: the section's fields (personal-details §4) plus the section `updated_at`. Code payload: `UpdateDriverSchema` = `CreateDriverSchema.partial()`; driver self-service: `UpdateOwnDriverSchema` (omits `status`, police fields, `sourceType`, `driverType`, `jobType`, `experience`, salaries, `amount`, `paymentReceiptDate`, step counters) and adds `languages: string[]`; pill save: `{ tab:1-4, pill:0-3, complete:boolean, fields:{…} }` (`.strict()`).

```json
// PATCH /drivers/me/pill (implemented, driver)
{ "tab": 1, "pill": 0, "complete": true,
  "fields": { "firstName": "Ravi", "gender": "Male", "dob": "1990-05-12" } }
```

**Success Response**

Implemented: 200 with the whole updated `Driver` object. Spec: 200, or **202 with change-request id** for an active/suspended driver (not implemented).

```json
{ "data": { "id": "uuid", "firstName": "Ravi", "completedSubSteps": [10], "completionPercentage": 9, "…": "…" }, "error": null }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Saved | Both |
| 202 | Accepted | Spec: active driver → change request ID | Spec |
| 404 | Not Found | Driver missing / not owned | Both |
| 409 | Conflict | Spec: stale section `updated_at`. **Not implemented** (no `updated_at` check on `PATCH /drivers/:id`) | Spec |
| 422 | Validation Error | `VALIDATION_ERROR`, `PILL_FIELDS_INVALID`, `PILL_INCOMPLETE`, `PHONE_INVALID`, `PILL_READ_ONLY`, `DL_FORMAT_INVALID` | Impl |
| 403 | Forbidden | Missing permission; `KYC_APPROVAL_FORBIDDEN` when `status:"Verified"` set without admin queue authority | Impl |
| 401 | Unauthorized | Missing/invalid bearer token (`authenticate`; `requirePermission` also returns 401 `UNAUTHORIZED`) | Impl |
| 500 | Internal Server Error | Unhandled | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "FORBIDDEN", "message": "Missing permission drivers:edit" } }
```

**Business Rules**

- Partial saves are allowed; each section shows ✓ or "Incomplete" (spec).
- Changing any reviewed KYC value on an approved driver revokes approval (code: `updateDriver` resets `status` to `Non-Verified` when a checkable item hash changes). Spec instead requires a KYC change request and keeps old data live.
- Bank number must be typed twice, encrypted at rest, masked after saving (spec). Code stores `bankAccountNo` as plain text.
- Stage locks (draft/changes_requested only) are API-enforced in spec; code has **no stage lock** — staff with `drivers:edit` can edit at any status.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | apps/mera-driver/src/app/core/drivers/drivers-api.service.ts | `DriversApiService.update()` → `PATCH /drivers/:id` (line ~427) | Implemented (different contract) |
| Frontend (driver) | apps/mera-driver/src/app/core/drivers/driver-self-api.service.ts | `savePill()` → `PATCH /drivers/me/pill`; `update()` → `PATCH /drivers/me` | Implemented |
| Frontend page | apps/mera-driver/src/app/pages/driver/profile/profile.ts | driver profile "pill" form | Partial |
| Route | apps/mera-driver-api/src/routes/drivers.routes.ts | `router.patch('/:id')` line 140 | Implemented |
| Route | apps/mera-driver-api/src/routes/driverSelf.routes.ts | `router.patch('/pill')` line 54, `router.patch('/')` line 82 | Implemented |
| Validation | apps/mera-driver-api/src/schemas/business.schema.ts | `UpdateDriverSchema`; `apps/mera-driver-api/src/schemas/driverSelf.schema.ts` `UpdateOwnDriverSchema` | Partial |
| Service | apps/mera-driver-api/src/services/driver.service.ts | `updateDriver()` line 184 (row lock `FOR UPDATE`) | Partial |
| Service | apps/mera-driver-api/src/services/driver-onboarding.service.ts | `saveOwnPill()` | Implemented |
| Database | apps/mera-driver-api/prisma/schema.prisma | `Driver`; no per-section tables | Partial |

**Implementation Gap**

- Endpoint `/drivers/:driverId/sections/:section` does not exist; sections are not modelled (4-tab/pill wizard: Personal, Education & Health, Documents, Payment).
- No `updated_at` optimistic-concurrency check (409), no 202 change-request flow for active drivers (AD-046…049 missing).
- No unique/duplicate enforcement, no age check, no bank-number double entry or encryption, no IFSC auto-fill (AD-007), no per-section `is_complete`.

---

<a id="ad-004"></a>
#### AD-004 — Send phone OTP for a draft driver

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-004 |
| Feature | F01 Personal Details |
| HTTP Method | POST |
| Endpoint (specification) | `/drivers/:driverId/phone/otp` |
| Endpoint (implemented) | **None at this path** |
| Purpose | Send a 6-digit OTP to the driver's phone so the phone can be verified (driver enters it, or staff type what the driver reads out). |
| Authentication | Required |
| Authorization | Creators: Driver (own), DEO, Sales & Marketing, Admin, Super Admin |
| Content-Type | application/json |
| Implementation Status | **Not Implemented** |
| Audience class | Authenticated driver / staff |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| driverId (path) | UUID | Yes | Draft driver | — |

**Request Payload**

Spec does not define a body (the phone saved on the draft is used).

**Success Response**

Spec does not define the response shape.

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | OTP sent | Spec |
| 429 | Too Many Requests | "Too many attempts. Try again in 30 minutes." (max 5 sends/hour; 30 s resend wait) | Spec |
| 403 | Forbidden | Role not a creator | Spec |
| 404 | Not Found | Driver not found | Spec |

**Error Response Examples**

No implemented error structure exists for this route (it returns the generic 404 `NOT_FOUND` from `notFoundHandler`). The specification fixes only the messages quoted in Business Rules.

```json
{ "data": null, "error": { "code": "NOT_FOUND", "message": "No route for <METHOD> <path>" } }
```

**Business Rules**

- OTP: 6 digits, valid 5 minutes, 3 wrong tries allowed, 30 s before resend, max 5 sends per hour per phone (API-enforced).
- Staff may save before the phone is verified, but the Documents tab stays locked until verified.
- OTP SMS is the only notification of this feature; whether it goes through the shared notification service is open (page Q29).

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | — | No driver-phone OTP UI | Missing |
| Route | — | No route | Missing |
| Service | — | No driver-phone OTP service | Missing |
| Related (not equivalent) | apps/mera-driver-api/src/routes/auth.routes.ts | `POST /auth/otp/request` — login OTP keyed by identifier, not by `driverId`; env `OTP_EXPIRY_MINUTES` default 10, `OTP_MAX_ATTEMPTS` default 5 | Different feature |
| Database | apps/mera-driver-api/prisma/schema.prisma | `OtpChallenge` exists (identifier, purpose, hashedOtp, attempts, expiresAt); no `phone_verified` on `Driver` | Partial |

**Implementation Gap**

- Build per-driver phone OTP endpoints and a `phoneVerified` flag; enforce spec limits (5 min, 3 tries, 30 s, 5/hour) — current login OTP uses 10 min / 5 tries and no per-hour cap.

---

<a id="ad-005"></a>
#### AD-005 — Verify phone OTP

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-005 |
| Feature | F01 Personal Details |
| HTTP Method | POST |
| Endpoint (specification) | `/drivers/:driverId/phone/verify` |
| Endpoint (implemented) | **None at this path** |
| Purpose | Verify the OTP and mark the driver's phone as verified (unlocks the Documents tab). |
| Authentication | Required |
| Authorization | Creators: Driver (own), DEO, Sales & Marketing, Admin, Super Admin |
| Content-Type | application/json |
| Implementation Status | **Not Implemented** |
| Audience class | Authenticated driver / staff |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| driverId (path) | UUID | Yes | Draft driver | — |

**Request Payload**

Wire schema not defined by the spec.

| Field | Data Type | Required | Validation | Description |
|---|---|---|---|---|
| otp | string | Yes | 6 digits | Field name inferred from spec ("6 digits"); wire name not defined by the spec |

**Success Response**

Response not defined by the spec (must set `phone_verified`).

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Verified | Spec |
| 422 | Validation Error | "Wrong code. 2 tries left." / "Code expired. Send a new one."; after 3 wrong tries the code is invalid and "Send a new one" appears | Spec |
| 403 | Forbidden | Not a creator | Spec |
| 404 | Not Found | Driver not found | Spec |

**Error Response Examples**

No implemented error structure exists for this route (it returns the generic 404 `NOT_FOUND` from `notFoundHandler`). The specification fixes only the messages quoted in Business Rules.

```json
{ "data": null, "error": { "code": "NOT_FOUND", "message": "No route for <METHOD> <path>" } }
```

**Business Rules**

- 3 wrong tries invalidates the code (AC#5).
- DEO / S&M cannot edit a verified phone or email afterwards (AC#6).

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | — | None | Missing |
| Route | — | None | Missing |
| Related (not equivalent) | apps/mera-driver-api/src/services/otp.service.ts | `verifyOtp()` — hashed (bcrypt) challenge, login purposes only | Different feature |
| Database | apps/mera-driver-api/prisma/schema.prisma | `OtpChallenge`; no verified flag on `Driver` | Partial |

**Implementation Gap**

- Same as AD-004.

---

<a id="ad-006"></a>
#### AD-006 — Upload driver photo

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-006 |
| Feature | F01 Personal Details |
| HTTP Method | POST |
| Endpoint (specification) | `/drivers/:driverId/photo` |
| Endpoint (implemented) | ``POST /drivers/:id/documents` (type `Profile Photo`, category `personal`) and `POST /drivers/me/documents`` |
| Purpose | Spec: dedicated photo upload (GIF/PNG/JPG ≤ 5 MB, camera or file) to the private R2 bucket. Code: photo is a normal document row of type "Profile Photo"; the file path is copied into `Driver.avatar`. |
| Authentication | Required |
| Authorization | Spec: Creators: Driver (own), DEO, Sales & Marketing, Admin, Super Admin. Code: `drivers:edit` + ownership, or driver ownership. |
| Content-Type | multipart/form-data |
| Implementation Status | **Spec-Code Mismatch** |
| Audience class | Authenticated driver / staff |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| driverId (path) | UUID | Yes | Driver | — |

**Request Payload**

Implemented multipart fields: `category`=`personal`, `type`=`Profile Photo`, optional `typeKey`, `replaceDocumentId`, `file`.

| Field | Data Type | Required | Validation | Description |
|---|---|---|---|---|
| file | binary | Yes | Code: PNG/JPEG/WebP only for Profile Photo (`PROFILE_PHOTO_INVALID`), multer limit 10 MB. Spec: GIF/PNG/JPG ≤ 5 MB | Photo |
| category | string | Yes | enum personal\|health\|education\|police | `personal` |
| type | string | Yes | min 1, ≠ "Select Document Type" | `Profile Photo` |

**Success Response**

Implemented: 201 with the `DriverDocument` row (see AD-009).

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 201 | Created | Photo stored | Impl |
| 422 | Validation Error | `PROFILE_PHOTO_INVALID`, `VALIDATION_ERROR` | Impl |
| 409 | Conflict | `DOCUMENT_REPLACEMENT_STALE` | Impl |
| 401 | Unauthorized | Missing/invalid bearer token (`authenticate`; `requirePermission` also returns 401 `UNAUTHORIZED`) | Impl |
| 403 | Forbidden | Caller lacks the permission key (`FORBIDDEN`, "Missing permission <menu>:<action>") | Impl |
| 500 | Internal Server Error | Unhandled error → `SERVER_ERROR` | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "FORBIDDEN", "message": "Missing permission drivers:edit" } }
```

**Business Rules**

- Photo is required in the Personal section (spec). Code only requires `avatar` when completing tab 1 pill 3 (`PILL_INCOMPLETE`).
- File goes to the private R2 bucket (spec). Code writes to local disk `apps/mera-driver-api/uploads/drivers/<driverId>/`.
- Photo change on an active driver is a KYC change request (spec).

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | apps/mera-driver/src/app/core/drivers/driver-self-api.service.ts | `uploadDocument()` (`Profile Photo`) | Implemented |
| Route | apps/mera-driver-api/src/routes/drivers.routes.ts | `router.post('/:id/documents')` line 216 | Implemented |
| Service | apps/mera-driver-api/src/services/driver.service.ts | `addDriverDocument()` line 254 (profilePhoto branch) | Implemented |
| Storage | apps/mera-driver-api/src/lib/upload.ts | `diskStorageFor()` local disk | Mismatch (no R2) |
| Database | apps/mera-driver-api/prisma/schema.prisma | `DriverDocument`, `Driver.avatar` | Partial |

**Implementation Gap**

- No dedicated `/photo` route; storage is local disk, not Cloudflare R2; no GIF; limit 10 MB not 5 MB; no EXIF stripping/compression (accepted recommendations); camera-capture UX not verified.

---

<a id="ad-007"></a>
#### AD-007 — IFSC lookup

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-007 |
| Feature | F01 Personal Details |
| HTTP Method | GET |
| Endpoint (specification) | `/lookups/ifsc/:ifsc` |
| Endpoint (implemented) | **None at this path** |
| Purpose | Resolve bank name and branch from an IFSC (Razorpay IFSC API, cached); the bank fields are read-only after lookup. |
| Authentication | Required |
| Authorization | Logged in (any role) |
| Content-Type | application/json |
| Implementation Status | **Not Implemented** |
| Audience class | Authenticated (any logged-in user) |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| ifsc (path) | string | Yes | IFSC code | `^[A-Z]{4}0[A-Z0-9]{6}$` |

**Request Payload**

No request body.

**Success Response**

Response not defined by the spec; must return bank name and branch.

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | IFSC found | Spec |
| 404 | Not Found | "We couldn't find this IFSC. Check it, or type the bank name and branch." | Spec |
| 422 | Validation Error | Pattern mismatch | Spec |

**Error Response Examples**

No implemented error structure exists for this route (it returns the generic 404 `NOT_FOUND` from `notFoundHandler`). The specification fixes only the messages quoted in Business Rules.

```json
{ "data": null, "error": { "code": "NOT_FOUND", "message": "No route for <METHOD> <path>" } }
```

**Business Rules**

- If the lookup fails the user types bank name and branch (open fallback).
- Cache lookups.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | — | No IFSC lookup call | Missing |
| Route | — | None | Missing |
| Related | apps/mera-driver-api/src/schemas/business.schema.ts | `Driver.ifscCode`, `bankName`, `branchName` are free-text fields | Partial |

**Implementation Gap**

- Build the lookup endpoint (server-side call to the Razorpay IFSC API with cache); add IFSC regex validation (none exists for `ifscCode`).

---

<a id="ad-008"></a>
#### AD-008 — Dropdown lookups (generic `/lookups/:type`)

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-008 |
| Feature | F01 Personal Details |
| HTTP Method | GET |
| Endpoint (specification) | `/lookups/:type` |
| Endpoint (implemented) | ``GET /masters/<category>` (master lists) and `GET /masters/onboarding-options`` |
| Purpose | Spec: one lookup endpoint for gender, marital-status, relationship, language, blood-group, eye-vision, qualification, state, account-type, shift, duration, vehicle, document-type. Code: master-data routers per category + one bundle for onboarding. |
| Authentication | Required |
| Authorization | Spec: logged in. Code: `/masters/onboarding-options` requires an Active own Driver **or** one of `drivers:view\|create\|edit` / `payments.overview:edit`; `/masters/<category>` requires the matching master permission (`masters.*:view`). |
| Content-Type | application/json |
| Implementation Status | **Spec-Code Mismatch** |
| Audience class | Authenticated (any logged-in user) |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| type (path) | enum | Yes (spec) | Spec list above | Code: no `/lookups` route; category names differ (`education`, `eye-visions`, `states`, `languages`, `job-types`, `job-choices`, `driver-types`, `personal-docs`, `health-docs`, `police-docs`, `vehicle-types`…) |

**Request Payload**

No request body.

**Success Response**

Implemented `GET /masters/onboarding-options` returns an object keyed by category: `{ "<category>": [ { "id", "name", "status" } ], "vehicle-types": [ { "id", "name", "code", "status" } ] }`.

```json
{ "data": { "states": [ { "id": "uuid", "name": "Uttar Pradesh", "status": "Active" } ], "languages": [ … ], "vehicle-types": [ { "id": "uuid", "name": "Car", "code": "CAR", "status": "Active" } ] }, "error": null }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Options returned | Impl |
| 403 | Forbidden | `FORBIDDEN` "Driver onboarding permission required" | Impl |
| 401 | Unauthorized | No/invalid token | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "FORBIDDEN", "message": "Missing permission drivers:edit" } }
```

**Business Rules**

- Options come only from lookups; the API stores lookup keys, not labels (job-preferences §3). Code stores **names**, resolved from id-or-name in `validateDriverPreferences`.
- A new document type is a data change, not code (document-upload §4). Code: `education` document types are a constant in code (`educationDocumentTypes`).

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | apps/mera-driver/src/app/core/drivers/drivers-api.service.ts | `DriversApiService.formOptions()` → `GET /masters/onboarding-options` | Implemented |
| Route | apps/mera-driver-api/src/app.ts | `app.get('/masters/onboarding-options')` + `makeMasterListRouter()` mounts | Implemented |
| Service | apps/mera-driver-api/src/services/driver-preferences.service.ts | `onboardingOptions()` | Implemented |
| Database | apps/mera-driver-api/prisma/schema.prisma | `MasterListItem(category,name,status)`, `VehicleType` | Partial |

**Implementation Gap**

- No `/lookups/:type` route. No master categories for `relationship`, `blood-group`, `account-type`, `shift`, `duration`, `marital-status`, `gender` (these are hard-coded or free text in the form); document-type master lacks "required details per type" columns (number/issue/expiry flags).

---

### 4.2 F02 — Documents tab

<a id="ad-009"></a>
#### AD-009 — Upload a document

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-009 |
| Feature | F02 Documents tab (document-upload) |
| HTTP Method | POST |
| Endpoint (specification) | `/drivers/:driverId/documents` |
| Endpoint (implemented) | `/drivers/:id/documents (staff) and /drivers/me/documents (own driver)` |
| Purpose | Upload one document (1–2 files: front/back) with the details its type needs. |
| Authentication | Required |
| Authorization | Spec: Creators: Driver (own), DEO, Sales & Marketing, Admin, Super Admin; locked in `submitted`/`under_review`; KYC Validator view only. Code: `drivers:edit` + `requireDriverOwnership` or own driver; **no stage lock**. |
| Content-Type | multipart/form-data |
| Implementation Status | **Spec-Code Mismatch** |
| Audience class | Authenticated driver / staff |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| driverId / :id (path) | UUID | Yes | Driver | 404 when absent/out of scope |
| Idempotency key | header | Spec: yes. Code: **not supported** | Prevent duplicate upload | — |

**Request Payload**

Spec multipart fields (document-upload §3–4): document group/type, name, number, issue date, expiry date, 1–2 files. Implemented multipart fields (`CreateDriverDocumentSchema` + multer `file`):

| Field | Data Type | Required | Validation | Description |
|---|---|---|---|---|
| category | string | Yes | enum `personal\|health\|education\|police` | Code group (spec groups: Driving licence, Identity and address, Police, Health, Education, Employment, Bank) |
| type | string | Yes | trimmed, min 1, ≠ "Select Document Type"; must match an active master of `<category>-docs` (education: constant list) unless replacing | Document type name |
| typeKey | string | No | master item id | Disambiguates type |
| replaceDocumentId | uuid | No | must be the active row of the same type else 409 `DOCUMENT_REPLACEMENT_STALE` | Replace flow (archives the old row, version+1) |
| regNo | string | No | free string; **no per-type format** (PAN/Aadhaar/Voter/Passport/DL regex absent here) | Document number |
| expiresAt | string `YYYY-MM-DD` | No | valid calendar date; **no future-date rule** | Expiry date |
| file | binary | Spec: yes. Code: optional (metadata-only row allowed) | multer limit 10 MB; **no MIME / magic-byte check** (only the Profile Photo branch checks `mimeType`) | Single file (spec: 1 or 2 files, ≤ 5 MB each, PDF/JPG/PNG/GIF, real type checked) |
| issueDate, name, side(s), second file | — | Spec fields | **Not in code** | Spec-only |

**Success Response**

Implemented 201:

```json
{ "data": { "id": "uuid", "driverId": "uuid", "category": "police", "type": "Police Verification Certificate", "regNo": "PV-123", "expiresAt": "2027-06-30T00:00:00.000Z", "fileName": "pv.pdf", "filePath": "drivers/<driverId>/<ts>-<rand>-pv.pdf", "mimeType": "application/pdf", "sizeBytes": 120044, "version": 1, "archivedAt": null, "createdAt": "…" }, "error": null }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 201 | Created | Document stored | Both |
| 409 | Conflict | `DOCUMENT_REPLACEMENT_STALE` | Impl |
| 422 | Validation Error | `VALIDATION_ERROR` (invalid metadata), `DOCUMENT_TYPE_DUPLICATE` (spec: "A driving licence is already uploaded. Remove it to add a new one."), `PROFILE_PHOTO_INVALID` | Both |
| 400/413 | Bad file / too large | Spec: "File must be PDF, JPG, PNG or GIF and under 5 MB." Code: multer error → unhandled `SERVER_ERROR` 500 for > 10 MB | Spec |
| 403 | Forbidden | Missing `drivers:edit` or stage lock | Both |
| 404 | Not Found | Driver not found | Impl |
| 500 | Internal Server Error | Unhandled | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "FORBIDDEN", "message": "Missing permission drivers:edit" } }
```

**Business Rules**

- One active document per type for DL, Aadhaar, Voter ID, Passport, PAN, police; several allowed for other types (code: **one active per type for every type**).
- Required set for Preferences to unlock: DL + police + 1 of Aadhaar/Voter/Passport (spec). Code has no such gate on upload.
- Expired documents rejected; PAN `ABCDE1234F`, DL Indian format + unique, Aadhaar 12 digits (Verhoeff), Voter `ABC1234567`, Passport `A1234567` (spec). Code validates **only** DL format on `Driver.dlNo` (`^[A-Z]{2}\d{13}$`), not on document rows.
- Active driver → KYC change request; old document stays in use until accepted (spec). Code: every upload sets `Driver.status = "Non-Verified"` immediately (except Registration Fee Receipt).
- Every upload is audit logged (code: `driver.document.upload` / `driver.self.document.upload`).

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | apps/mera-driver/src/app/core/drivers/driver-self-api.service.ts | `uploadDocument()` (`FormData`) | Implemented (own driver) |
| Frontend | apps/mera-driver/src/app/core/drivers/drivers-api.service.ts | `uploadDocument()` (line ~509, staff) | Implemented |
| Frontend page | apps/mera-driver/src/app/pages/driver/documents/documents.ts | driver Documents page | Partial |
| Route | apps/mera-driver-api/src/routes/drivers.routes.ts | `router.post('/:id/documents', upload.single('file'))` line 216 | Implemented |
| Route | apps/mera-driver-api/src/routes/driverSelf.routes.ts | `router.post('/documents')` line 108 | Implemented |
| Validation | apps/mera-driver-api/src/schemas/business.schema.ts | `CreateDriverDocumentSchema` line 156 | Partial |
| Service | apps/mera-driver-api/src/services/driver.service.ts | `addDriverDocument()` line 254 | Partial |
| Storage | apps/mera-driver-api/src/lib/upload.ts | `diskStorageFor` → `apps/mera-driver-api/uploads/` | Mismatch (no R2/S3) |
| Database | apps/mera-driver-api/prisma/schema.prisma | `DriverDocument` (category,type,regNo,expiresAt,fileName,filePath,mimeType,sizeBytes,version,archivedAt) | Partial |

**Implementation Gap**

- Storage: local disk, not private Cloudflare R2; no signed URLs; no `driver_document_files` (front/back, sha256), no Aadhaar encrypted store.
- Missing: issue date, document name, status (`uploaded/under_review/approved/unapproved/removed`), second file, magic-byte check, 5 MB limit (code 10 MB), GIF/PDF/JPG/PNG whitelist, per-type number regexes, issue-in-future / expiry-in-past rules, idempotency key, stage locks, change-request routing, `updated_at` check.
- Document `type` is not driven by spec groups; required-set rule absent.

---

<a id="ad-010"></a>
#### AD-010 — List documents

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-010 |
| Feature | F02 Documents tab (document-upload) |
| HTTP Method | GET |
| Endpoint (specification) | `/drivers/:driverId/documents` |
| Endpoint (implemented) | `/drivers/:id/documents (staff) and /drivers/me/documents (own driver)` |
| Purpose | List every document record of a driver (newest first), including removed ones. |
| Authentication | Required |
| Authorization | Spec: per-role view (Aadhaar number/image masked by role). Code: `drivers:view` + ownership, or own driver. |
| Content-Type | application/json |
| Implementation Status | **Spec-Code Mismatch** |
| Audience class | Authenticated driver / staff |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| driverId / :id (path) | UUID | Yes | Driver | 404 when not found |

**Request Payload**

No request body.

**Success Response**

Implemented: array of raw `DriverDocument` rows ordered `createdAt desc` (archived rows included, `archivedAt` set).

```json
{ "data": [ { "id": "uuid", "category": "personal", "type": "Aadhaar / National ID", "regNo": "123412341234", "filePath": "drivers/…", "version": 2, "archivedAt": null, "expiresAt": null } ], "error": null }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Rows returned | Both |
| 404 | Not Found | Driver not found | Both |
| 401 | Unauthorized | Missing/invalid bearer token (`authenticate`; `requirePermission` also returns 401 `UNAUTHORIZED`) | Impl |
| 403 | Forbidden | Caller lacks the permission key (`FORBIDDEN`, "Missing permission <menu>:<action>") | Impl |
| 500 | Internal Server Error | Unhandled error → `SERVER_ERROR` | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "FORBIDDEN", "message": "Missing permission drivers:edit" } }
```

**Business Rules**

- Aadhaar: Full number + image for Driver (own), DEO, KYC, Admin, Super Admin; others last 4, no image (document-upload §1). **Code returns `regNo` unmasked to every role** that can list documents.
- Removed records show as "Removed" (code: `archivedAt` not null).
- Driver never sees view history.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | apps/mera-driver/src/app/core/drivers/drivers-api.service.ts | `listDocuments()` line 506 | Implemented |
| Frontend | apps/mera-driver/src/app/core/drivers/driver-self-api.service.ts | `listDocuments()` line 94 | Implemented |
| Route | apps/mera-driver-api/src/routes/drivers.routes.ts | `router.get('/:id/documents')` line 207 | Implemented |
| Route | apps/mera-driver-api/src/routes/driverSelf.routes.ts | `router.get('/documents')` line 99 | Implemented |
| Service | apps/mera-driver-api/src/services/driver.service.ts | `listDriverDocuments()` line 285 | Implemented (no masking) |
| Database | apps/mera-driver-api/prisma/schema.prisma | `DriverDocument` | Partial |

**Implementation Gap**

- No role masking of `regNo` / Aadhaar; no `status`, `name`, issue date, file sides in the response; no group filter parameter; no pagination (list not paged).

---

<a id="ad-011"></a>
#### AD-011 — Remove a document (soft delete)

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-011 |
| Feature | F02 Documents tab (document-upload) |
| HTTP Method | DELETE |
| Endpoint (specification) | `/drivers/:driverId/documents/:documentId` |
| Endpoint (implemented) | `/drivers/:id/documents/:docId (staff) and /drivers/me/documents/:docId (own driver)` |
| Purpose | Soft-delete (archive) a document; the file is kept for audit. |
| Authentication | Required |
| Authorization | Spec: Creators; locked in review; active driver → change request. Code: `drivers:edit` + ownership, or own driver. |
| Content-Type | application/json |
| Implementation Status | **Spec-Code Mismatch** |
| Audience class | Authenticated driver / staff |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| driverId / :id (path) | UUID | Yes | Driver | — |
| documentId / :docId (path) | UUID | Yes | Document row | 404 if not owned by the driver |

**Request Payload**

No request body.

**Success Response**

Implemented: 200 `{ "id": "<docId>" }`.

```json
{ "data": { "id": "uuid" }, "error": null }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Archived | Both |
| 404 | Not Found | Document not found for this driver | Both |
| 409 | Conflict | `DOCUMENT_ALREADY_ARCHIVED` (spec: stale `updated_at`) | Both |
| 403 | Forbidden | Missing permission / stage lock | Both |
| 401 | Unauthorized | Missing/invalid bearer token (`authenticate`; `requirePermission` also returns 401 `UNAUTHORIZED`) | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "FORBIDDEN", "message": "Missing permission drivers:edit" } }
```

**Business Rules**

- Remove is a soft delete; file kept (code: sets `archivedAt`; file untouched).
- Remove checks `updated_at` (spec) — code uses archived-state check only.
- If an accepted removal leaves a required document with no valid alternative, KYC becomes `pending` (spec). Code: sets `Driver.status = "Non-Verified"` on any removal.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | apps/mera-driver/src/app/core/drivers/drivers-api.service.ts | `deleteDocument()` line 505 | Implemented |
| Frontend | apps/mera-driver/src/app/core/drivers/driver-self-api.service.ts | `deleteDocument()` | Implemented |
| Route | apps/mera-driver-api/src/routes/drivers.routes.ts | `router.delete('/:id/documents/:docId')` line 249 | Implemented |
| Route | apps/mera-driver-api/src/routes/driverSelf.routes.ts | `router.delete('/documents/:docId')` line 137 | Implemented |
| Service | apps/mera-driver-api/src/services/driver.service.ts | `deleteDriverDocument()` line 290 | Implemented |
| Database | apps/mera-driver-api/prisma/schema.prisma | `DriverDocument.archivedAt` | Implemented |

**Implementation Gap**

- No stage lock, no change-request path for active drivers, no `pending` KYC status, no `updated_at` token; audit row stores `before` but spec also wants the actor role/stage.

---

<a id="ad-012"></a>
#### AD-012 — Open a document file (signed URL)

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-012 |
| Feature | F02 Documents tab (document-upload) |
| HTTP Method | GET |
| Endpoint (specification) | `/drivers/:driverId/documents/:documentId/file` |
| Endpoint (implemented) | ``GET /uploads/drivers/:driverId/:filename` (authenticated static files)` |
| Purpose | Spec: return a 5-minute signed URL to the private R2 object and write an audit row. Code: streams the file from local disk after an ownership check. |
| Authentication | Required (Bearer — browser must fetch as a blob; `<img src>` cannot send the header) |
| Authorization | Spec: per-role (Aadhaar image restricted). Code: own active driver, assigned KYC verifier (`kyc-assignments:view`), or `drivers:view` within creator scope — **no Aadhaar-image distinction**. |
| Content-Type | application/json |
| Implementation Status | **Spec-Code Mismatch** |
| Audience class | Authenticated driver / staff |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| filePath (path) | string | Yes | `drivers/<driverId>/<file>` only | Must match `^drivers/[^/]+/[^/]+$`, no `..`/`\` else 404 |

**Request Payload**

No request body.

**Success Response**

Implemented: raw file bytes with `Cache-Control: private, no-store`, `X-Content-Type-Options: nosniff`, CSP `sandbox; default-src 'none'`, `Content-Disposition: inline` for jpeg/png/webp/pdf else attachment. No JSON body.

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | File streamed | Impl |
| 404 | Not Found | No DB row for the path, unauthorised caller (existence is not leaked), bad path | Impl |
| 401 | Unauthorized | No token | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "FORBIDDEN", "message": "Missing permission drivers:edit" } }
```

**Business Rules**

- Signed URL valid 5 minutes (spec) — **not implemented**.
- Every view is audit logged (spec; page §5.3) — **no audit row is written for file views** in `authorizeDriverUpload`.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | apps/mera-driver/src/app/core/drivers/pill-review-api.service.ts | `preview()` → `GET /uploads/<path>` as blob | Implemented |
| Route | apps/mera-driver-api/src/app.ts | `app.use('/uploads', authenticate, authorizeDriverUpload, express.static(UPLOAD_ROOT))` | Implemented |
| Middleware | apps/mera-driver-api/src/middleware/authorizeDriverUpload.ts | `authorizeDriverUpload()` | Implemented |
| Database | apps/mera-driver-api/prisma/schema.prisma | `DriverDocument.filePath` | Partial |

**Implementation Gap**

- No `/drivers/:id/documents/:documentId/file` route, no R2 signed URL, no audit of views, no Aadhaar-image role rule.

---

<a id="ad-013"></a>
#### AD-013 — Document types and required details

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-013 |
| Feature | F02 Documents tab (document-upload) |
| HTTP Method | GET |
| Endpoint (specification) | `/lookups/document-type` |
| Endpoint (implemented) | ``GET /masters/personal-docs`, `/masters/health-docs`, `/masters/police-docs` (+ education constant, via `/masters/onboarding-options`)` |
| Purpose | Spec: document types with their required details (number/issue/expiry flags, required group). Code: plain name lists per category. |
| Authentication | Required |
| Authorization | Code: master permission `masters.personal-docs\|health-docs\|police-docs:view`, or onboarding-options rule (AD-008). |
| Content-Type | application/json |
| Implementation Status | **Spec-Code Mismatch** |
| Audience class | Authenticated |

**Request Parameters**

None (no path, query or custom header parameters beyond the bearer token).

**Request Payload**

No request body.

**Success Response**

Implemented rows: `{ id, name, status }` — no `requiresNumber`, `requiresIssueDate`, `requiresExpiry`, `required` flags.

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Rows | Impl |
| 401 | Unauthorized | Missing/invalid bearer token (`authenticate`; `requirePermission` also returns 401 `UNAUTHORIZED`) | Impl |
| 403 | Forbidden | Caller lacks the permission key (`FORBIDDEN`, "Missing permission <menu>:<action>") | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "FORBIDDEN", "message": "Missing permission drivers:edit" } }
```

**Business Rules**

- A new type is a data change, not code; add columns if missing (document-upload §4).

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Route | apps/mera-driver-api/src/app.ts | `makeMasterListRouter('personal-docs'…)` etc. | Implemented |
| Database | apps/mera-driver-api/prisma/schema.prisma | `MasterListItem` (no flag columns) | Partial |

**Implementation Gap**

- Add the per-type detail flags and the required-set marker to the master or a new config; move the education list out of code.

---

### 4.3 F03 — Preferences tab

<a id="ad-014"></a>
#### AD-014 — Save preferences tab

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-014 |
| Feature | F03 Preferences tab (job-preferences) |
| HTTP Method | PUT |
| Endpoint (specification) | `/drivers/:driverId/preferences` |
| Endpoint (implemented) | `No route. Preferences are columns saved through `PATCH /drivers/:id`, `PATCH /drivers/me` or `PATCH /drivers/me/pill` (tab 1, pill 3)` |
| Purpose | Spec: replace the whole preferences tab in one Save (area, PIN codes, shift, duration, vehicle ≥ 1, states); active driver saves immediately. Code: separate fields on `Driver`. |
| Authentication | Required |
| Authorization | Spec: Creators: Driver (own), DEO, Sales & Marketing, Admin, Super Admin; S&M draft + flagged only; KYC/Support view. Code: as AD-003. |
| Content-Type | application/json |
| Implementation Status | **Spec-Code Mismatch** |
| Audience class | Authenticated driver / staff |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| driverId (path) | UUID | Yes | Driver | — |
| updated_at | timestamp | Spec: yes | 409 when stale | Not in code |

**Request Payload**

Spec fields (job-preferences §4); wire names not defined by the spec. Code columns on `Driver`: `jobType` (string), `jobChoices` (string[] ≤ 20), `workLocation` (`Same State`|`Other States`), `workStates` (string[] ≤ 50), `vehicleType` (comma-joined string), plus `experience`, `currentSalary`, `expectedSalary`.

| Field | Data Type | Required | Validation | Description |
|---|---|---|---|---|
| preferredArea.cityOrLocality | string | No | max 80 | Spec only |
| preferredArea.pinCodes | string[] | No | up to 5, 6 digits, no duplicates | Spec only |
| shift | lookup key | No | Hourly/Day/Night/Full day | Spec only (code has no `shift`) |
| duration | lookup key | No | 1 day / 2–5 / 6–30 / >30 | Spec only |
| vehicle | lookup key[] | Yes ≥ 1 | "Other" needs text ≤ 50 | Code: `vehicleType` string, no ≥ 1 rule |
| states | lookup key[] | No | state lookup | Code: `workStates` (+ `workLocation`) |

**Success Response**

Spec: 200 with saved preferences (not defined). Code: 200 with the whole `Driver`.

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Saved | Both |
| 409 | Conflict | "Someone else updated this section. Reload to see the latest." | Spec |
| 422 | Validation Error | "Select at least one vehicle." / "Enter a 6-digit PIN code." / "Add up to 5 PIN codes." / "Tell us which other vehicle." / "Choose a valid option." Code: `MASTER_OPTION_INVALID`, `WORK_STATES_REQUIRED`, `ADDRESS_STATE_REQUIRED` | Both |
| 403 | Forbidden | "Preferences are locked while your application is being reviewed." | Spec |
| 401 | Unauthorized | Missing/invalid bearer token (`authenticate`; `requirePermission` also returns 401 `UNAUTHORIZED`) | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "FORBIDDEN", "message": "Missing permission drivers:edit" } }
```

**Business Rules**

- At least 1 vehicle; options from lookups only; stage locks (submitted/under_review) API-enforced.
- Active driver: saved at once, logged, Admin/Super Admin/Support notified (channel open, Q1).
- Not on this tab: languages, experience, salary (code still stores `currentSalary`/`expectedSalary` in tab 3).

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | apps/mera-driver/src/app/core/drivers/driver-self-api.service.ts | `savePill()` (tab 1 pill 3 fields: sourceType, jobType, jobChoices, workLocation, workStates, experience, driverType, avatar) | Partial |
| Route | apps/mera-driver-api/src/routes/driverSelf.routes.ts | `PATCH /drivers/me/pill` | Partial |
| Service | apps/mera-driver-api/src/services/driver-preferences.service.ts | `validateDriverPreferences()` | Partial |
| Database | apps/mera-driver-api/prisma/schema.prisma | `Driver.jobType/jobChoices/workLocation/workStates/vehicleType` | Partial |

**Implementation Gap**

- No `PUT /preferences`, no `driver_preferences`/`driver_preference_values` tables, no PIN-code area, shift, duration or "Other vehicle" text; preferences validation only checks master options and Other-States rule; no change notification to Admin/Super Admin/Support.

---

### 4.4 F04 — Consent and application fee

<a id="ad-015"></a>
#### AD-015 — Record consent

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-015 |
| Feature | F04 Consent and application fee |
| HTTP Method | POST |
| Endpoint (specification) | `/drivers/:driverId/consent` |
| Endpoint (implemented) | **None at this path** |
| Purpose | Record that the driver accepted the versioned terms (which state the fee and the no-refund rule). Must precede payment. Online: the driver ticks; offline: staff record it on the driver's behalf. |
| Authentication | Required |
| Authorization | Creators: Driver (own), DEO, Sales & Marketing, Admin, Super Admin |
| Content-Type | application/json |
| Implementation Status | **Not Implemented** |
| Audience class | Authenticated driver / staff |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| driverId (path) | UUID | Yes | Driver | — |

**Request Payload**

Wire schema not defined by the spec. Data to store (consent-and-fee §4): accepted, text version, accepted by, captured by, channel, time.

| Field | Data Type | Required | Validation | Description |
|---|---|---|---|---|
| accepted | boolean | Yes | must be true | Inferred from "Consent: accepted" |
| textVersion | string | Yes | current consent version | Versioned text (who writes it: open Q5) |
| channel | enum | Yes | online \| offline (staff capture) | Inferred from "channel" |

**Success Response**

Response not defined by the spec.

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 201 | Created | Consent stored | Spec |
| 403 | Forbidden | Support/KYC/Customer | Spec |
| 404 | Not Found | Driver not found | Spec |
| 422 | Validation Error | "Accept the terms to continue." | Spec |

**Error Response Examples**

No implemented error structure exists for this route (it returns the generic 404 `NOT_FOUND` from `notFoundHandler`). The specification fixes only the messages quoted in Business Rules.

```json
{ "data": null, "error": { "code": "NOT_FOUND", "message": "No route for <METHOD> <path>" } }
```

**Business Rules**

- Consent before payment; payment controls stay disabled until consent exists.
- Driver shown as accepting, staff as capturing (AC#9).
- Consent text states the ₹500 fee and the no-refund-on-`unapproved` rule.
- Consent is audit logged.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | — | No consent step/checkbox | Missing |
| Route | — | None | Missing |
| Service | — | None | Missing |
| Database | apps/mera-driver-api/prisma/schema.prisma | `driver_consents` does not exist. (A different "DL consent" workflow exists — `dl-consent:` OtpChallenge identifiers in `driver-dl.service.ts`; it is NOT the application consent.) | Missing |

**Implementation Gap**

- Whole feature missing: table, endpoint, UI step, consent-text versioning, "payment requires consent" gate in `createPayment`.

---

<a id="ad-016"></a>
#### AD-016 — Create online fee payment (Razorpay order)

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-016 |
| Feature | F04 Consent and application fee |
| HTTP Method | POST |
| Endpoint (specification) | `/drivers/:driverId/payments` |
| Endpoint (implemented) | `/workflow/driver/payment-order` |
| Purpose | Spec: create a `DRIVER_APPLICATION_FEE` Razorpay order for the driver (online journey, or staff taking Razorpay on behalf). Code: the signed-in Driver creates an order for their own outstanding registration fee. |
| Authentication | Required (Bearer JWT + `resolveOwnDriver`) |
| Authorization | Spec: Driver (own), DEO, S&M, Admin, Super Admin. Code: **driver-owner only** (no `:driverId`, no staff variant). |
| Content-Type | application/json |
| Implementation Status | **Spec-Code Mismatch** |
| Audience class | Authenticated driver (own record only) |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| Idempotency-Key (header) | string | Spec: yes. Code: **not read** | Prevent a second order | Code dedupes by reusing the open `PaymentIntent` (status `pending`/`processing`) for that driver |

**Request Payload**

Implemented: empty body `{}` (route has no `validateBody`; amount is server-side).

**Success Response**

Implemented 200:

```json
{ "data": { "intentId": "uuid", "orderId": "order_Abc123", "amountPaise": 50000, "keyId": "rzp_test_xxx" }, "error": null }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Order created or existing open order returned | Impl |
| 403 | Forbidden | `OWNERSHIP_REQUIRED`, `PORTAL_ACCESS_DENIED`, `DRIVER_DEACTIVATED` | Impl |
| 409 | Conflict | `PAYMENT_RECONCILIATION_REQUIRED` (open intent without order or with a different amount) | Impl |
| 422 | Validation Error | `FEE_WAIVED`, `ALREADY_SETTLED` ("No outstanding payment is due") | Impl |
| 502 | Bad Gateway | `PAYMENT_PROVIDER_UNAVAILABLE` / `_REJECTED` / `_INVALID` / `PAYMENT_AMOUNT_MISMATCH` | Impl |
| 503 | Service Unavailable | `PAYMENT_UNCONFIGURED` (no `RAZORPAY_KEY_ID`/`RAZORPAY_KEY_SECRET`) | Impl |
| 401 | Unauthorized | No token | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "ALREADY_SETTLED", "message": "No outstanding payment is due" } }
```

**Business Rules**

- Amount is set on the server (spec: ₹500 from config; **code: per-driver `Driver.registrationFeePaise`, default 0, set by Admin via fee-policy**). Browser never sets the amount.
- Consent before payment (spec) — **not checked**.
- Only one open online order; second payment after a confirmed one blocked (code: `ALREADY_SETTLED`).
- Manual payment blocked while an online order is pending (spec) — **not checked** in `recordMovement`.
- Status changes only on a verified webhook / recorded manual payment. Code also accepts the checkout callback via `POST /workflow/payment-confirm` (AX-20) after a signature check + provider fetch.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | apps/mera-driver/src/app/core/drivers/driver-workflow-api.service.ts | `paymentOrder()` (line ~105) | Implemented |
| Frontend page | apps/mera-driver/src/app/pages/driver/fee/fee.ts | `/driver/fee` — loads Razorpay checkout.js, `pay()` | Implemented |
| Route | apps/mera-driver-api/src/routes/workflow.routes.ts | `router.post('/driver/payment-order')` line 49 | Implemented |
| Service | apps/mera-driver-api/src/services/payment-provider.service.ts | `createPayment()` (row lock, intent reuse, `provider('orders')`) | Implemented |
| Database | apps/mera-driver-api/prisma/schema.prisma | `PaymentIntent` (providerOrderId unique, amountPaise, kind, status) | Partial |

**Implementation Gap**

- No `purpose`/`method`/`reference`/`recorded_by` columns on `PaymentIntent` (kind = `registration_payment`, no method); fee amount is per-driver not global config; no consent gate; no idempotency header; no staff-initiated Razorpay payment; `cancelled` status unused; no stuck-order reconciliation job (recommended).

---

<a id="ad-017"></a>
#### AD-017 — Record manual (cash/UPI) fee payment

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-017 |
| Feature | F04 Consent and application fee |
| HTTP Method | POST |
| Endpoint (specification) | `/drivers/:driverId/payments/manual` |
| Endpoint (implemented) | `/workflow/accounts/movements (generic ledger entry, `kind: "registration_payment"`)` |
| Purpose | Spec: DEO / S&M / Admin / Super Admin record cash or UPI with a reference (UPI txn id 12 digits, or cash receipt number). Code: accounts users append a confirmed ledger movement. |
| Authentication | Required |
| Authorization | Spec: permission `driver.payment.record_manual` → DEO, S&M, Admin, Super Admin. Code: **both** `payments.overview:edit` **and** `payments.overview:create` — in `seed.ts` only `admin` (and super_admin) hold them; `data_operator` and `sales` hold no `payments.overview` grant, so DEO/S&M **cannot** record cash/UPI. |
| Content-Type | application/json |
| Implementation Status | **Spec-Code Mismatch** |
| Audience class | Admin / accounts staff API |

**Request Parameters**

None (no path, query or custom header parameters beyond the bearer token).

**Request Payload**

Implemented body (`.strict()`):

```json
{
  "reference": "UPI-123456789012",
  "driverId": "uuid",
  "kind": "registration_payment",
  "amountPaise": 50000,
  "method": "upi",
  "reason": "Collected at centre",
  "confirmed": true
}
```

| Field | Data Type | Required | Validation | Description |
|---|---|---|---|---|
| reference | string | Yes | trim, 1–200; **globally unique** (idempotency key of the ledger) | UPI txn id / receipt number (spec: UPI 12 digits — no format check) |
| driverId | uuid | Yes for fee | creator-scope enforced for non-admin | Driver |
| bookingId | uuid | No | — | Not used for fee |
| kind | enum | Yes | 11 values; fee uses `registration_payment`, `registration_refund`, `registration_waiver` | Movement kind |
| amountPaise | int | Yes | 0–1,000,000,000; 0 only for waiver | Amount (spec: server config; **client supplies it here**) |
| method | enum | Yes | `cash`, `bank_transfer`, `upi`, `waiver` | Spec method set: razorpay, cash, upi |
| reason | string | Yes | trim 1–2000 | Free text |
| confirmed | literal true | Yes | must be `true` | Safety flag |

**Success Response**

Implemented 200 with the `MoneyMovement` row (a repeat with the same `reference` returns the existing row; conflicting details → 409 `REFERENCE_CONFLICT`).

```json
{ "data": { "id": "uuid", "reference": "UPI-123456789012", "kind": "registration_payment", "amountPaise": 50000, "method": "upi", "driverId": "uuid", "createdAt": "…" }, "error": null }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Recorded (or idempotent replay) | Impl |
| 409 | Conflict | `REFERENCE_CONFLICT` | Impl |
| 422 | Validation Error | `METHOD_INVALID`, `AMOUNT_INVALID`, `VALIDATION_ERROR` | Impl |
| 404 | Not Found | Driver outside creator scope | Impl |
| 403 | Forbidden | Missing permission | Impl |
| 401 | Unauthorized | No token | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "FORBIDDEN", "message": "Missing permission drivers:edit" } }
```

**Business Rules**

- A second payment after one is confirmed is blocked (spec) — code: **not blocked** here; `recordMovement` has no "already paid" check for `registration_payment` (overpayment checks exist for bookings only).
- Cash/UPI needs a reference; receipt SMS to driver (spec) — not sent.
- Field cash by S&M is unverified (open Q6).
- Audit logged (spec). Ledger row itself is the record; actor stored by `recordMovement(actorId, …)`.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | apps/mera-driver/src/app/core/drivers/drivers-api.service.ts | `recordRegistrationPayment()` / `confirmRegistrationCash()` lines 469–470 | Implemented |
| Frontend page | apps/mera-driver/src/app/pages/account/drivers/drivers.ts | Registration Fees pill (finance-only) | Partial |
| Route | apps/mera-driver-api/src/routes/workflow.routes.ts | `router.post('/accounts/movements')` line 107 | Implemented |
| Service | apps/mera-driver-api/src/services/accounts.service.ts | `recordMovement()` line 75 (advisory lock, unique `reference`) | Implemented |
| Database | apps/mera-driver-api/prisma/schema.prisma | `MoneyMovement` (reference unique, kind, amountPaise, method, driverId, bookingId) | Partial |

**Implementation Gap**

- Wrong role grants (DEO/S&M cannot use it); no `driver.payment.record_manual` permission; no `payments/manual` driver-scoped route; no UPI-id/receipt validation; no "paid already" and "online order pending" guards; amount not server-fixed; consent not required.

---

<a id="ad-018"></a>
#### AD-018 — Razorpay webhook

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-018 |
| Feature | F04 Consent and application fee |
| HTTP Method | POST |
| Endpoint (specification) | `/payments/webhook` |
| Endpoint (implemented) | `/payments/provider/webhook` |
| Purpose | Receive Razorpay events and settle payments exactly once. Spec also requires `refund.processed` and `refund.failed` (application-refund). |
| Authentication | Not Required (no bearer). Authenticity = HMAC-SHA256 `X-Razorpay-Signature` over the raw body with `RAZORPAY_WEBHOOK_SECRET` |
| Authorization | Razorpay (signed) |
| Content-Type | application/json (raw body, ≤ 256 kb) |
| Implementation Status | **Spec-Code Mismatch** |
| Audience class | Provider callback (public, signed) — not a user API |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| X-Razorpay-Signature (header) | hex string | Yes | HMAC-SHA256 of raw body | Must match `^[a-f0-9]{64}$` and `timingSafeEqual` else 401 `WEBHOOK_SIGNATURE_INVALID` |

**Request Payload**

Payload structure read by the code (Razorpay event envelope — nothing invented): `{ "event": "payment.captured" | "payment.failed", "payload": { "payment": { "entity": { … } } } }`. For `payment.captured` the entity must satisfy `{ id: "pay_…", order_id: string, amount: int>0, currency: "INR", status: "captured", captured: true, method: string }`; for `payment.failed`: `{ order_id: string, status: "failed" }`. Other events are accepted and ignored.

**Success Response**

```json
{ "data": { "received": true }, "error": null }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Event accepted (also for unrelated signed events) | Impl |
| 401 | Unauthorized | `WEBHOOK_SIGNATURE_INVALID` (bad/missing signature) | Impl |
| 422 | Validation Error | `WEBHOOK_INVALID` (unreadable JSON), `PAYMENT_UNCONFIRMED` (not captured INR payment), `PAYMENT_ORDER_MISMATCH` (no saved order / amount differs) | Impl |
| 503 | Service Unavailable | `PAYMENT_WEBHOOK_UNCONFIGURED` (no secret) | Impl |
| — | `refund.processed` / `refund.failed` | Spec event types **not handled** (silently ignored with 200) | Spec |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "WEBHOOK_SIGNATURE_INVALID", "message": "Invalid webhook signature" } }
```

**Business Rules**

- **Event types implemented:** `payment.captured` → `settleCapturedPayment()` (matches `PaymentIntent` by `providerOrderId` and amount, writes ledger movement `razorpay:<paymentId>`, sets intent `paid`); `payment.failed` → sets intent `failed` **only if currently `pending`** (a failed event cannot downgrade `paid`).
- **Idempotency:** the ledger `reference` is `razorpay:<payment id>` and unique — a duplicate captured webhook returns the earlier movement and is recorded once (covered by `payment-provider.service.test.ts`).
- **Retry / failure handling:** the endpoint answers non-2xx on any verification or settlement failure, leaving the retry policy to Razorpay; no internal retry queue or dead-letter exists. Razorpay-side retry cadence is not verifiable from the repo (**Needs Verification** against the Razorpay dashboard).
- Raw-body route is registered **before** `express.json()` in `app.ts`.
- Payment status is never set from the browser (spec) — but `POST /workflow/payment-confirm` also lets the signed-in payer settle after server-side verification (AX-20).

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Route | apps/mera-driver-api/src/app.ts | `app.post('/payments/provider/webhook', express.raw(...))` | Implemented (different path) |
| Service | apps/mera-driver-api/src/services/payment-provider.service.ts | `receiveWebhook()`, `verifyWebhook()`, `settleCapturedPayment()` | Partial (no refund events) |
| Service | apps/mera-driver-api/src/services/accounts.service.ts | `recordMovement()` (idempotent ledger) | Implemented |
| Database | apps/mera-driver-api/prisma/schema.prisma | `PaymentIntent`, `MoneyMovement` | Partial |
| Config | apps/mera-driver-api/.env.example | `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `RAZORPAY_WEBHOOK_SECRET` | Needs Verification (deployed values) |

**Implementation Gap**

- Path differs from the spec (`/payments/webhook` vs `/payments/provider/webhook`) — Razorpay dashboard must point to the implemented path or the path must be aligned; no `refund.processed`/`refund.failed` handling; no webhook event log table / duplicate-event id store (idempotency relies on the ledger reference only); `payment.authorized` unhandled.

---

<a id="ad-019"></a>
#### AD-019 — Admin confirm a payment

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-019 |
| Feature | F04 Consent and application fee |
| HTTP Method | POST |
| Endpoint (specification) | `/drivers/:driverId/payments/:paymentId/confirm` |
| Endpoint (implemented) | **None at this path** |
| Purpose | Admin confirms a payment manually (reason required) when the webhook never arrived (deducted-not-confirmed case). |
| Authentication | Required |
| Authorization | Permission `driver.payment.confirm`: Admin, Super Admin |
| Content-Type | application/json |
| Implementation Status | **Not Implemented** |
| Audience class | Admin / Super Admin |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| driverId, paymentId (path) | UUID | Yes | Driver and payment intent | — |
| updated_at | timestamp | Yes | Later of webhook/confirm gets 409 | Spec: optimistic check |

**Request Payload**

Wire schema not defined by spec; fields from §4 "Manual confirmation: by, time, reason".

| Field | Data Type | Required | Validation | Description |
|---|---|---|---|---|
| reason | string | Yes | required; blank → blocked | Manual confirmation reason (consent-and-fee AC#7) |

**Success Response**

Response not defined.

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Payment marked `paid` | Spec |
| 409 | Conflict | "This payment changed while you were confirming. Review the latest status." | Spec |
| 422 | Validation Error | Missing reason | Spec |
| 403 | Forbidden | Not Admin/Super Admin | Spec |

**Error Response Examples**

No implemented error structure exists for this route (it returns the generic 404 `NOT_FOUND` from `notFoundHandler`). The specification fixes only the messages quoted in Business Rules.

```json
{ "data": null, "error": { "code": "NOT_FOUND", "message": "No route for <METHOD> <path>" } }
```

**Business Rules**

- Manual confirmation details visible to Admin and Super Admin only.
- Audit logged.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | — | No confirm UI | Missing |
| Route | — | None | Missing |
| Closest | apps/mera-driver-api/src/routes/workflow.routes.ts | `POST /accounts/movements` records money but cannot flip a specific `PaymentIntent` to `paid` | Different |
| Database | apps/mera-driver-api/prisma/schema.prisma | `PaymentIntent` has no `confirmedBy/At/reason` | Missing |

**Implementation Gap**

- Endpoint, permission, confirmation columns and the `updated_at` race handling are all absent.

---

### 4.5 F05 — Submit, intake and KYC status tracking

<a id="ad-020"></a>
#### AD-020 — Submit / forward / resubmit application

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-020 |
| Feature | F05 Submit, intake and KYC status tracking |
| HTTP Method | POST |
| Endpoint (specification) | `/drivers/:driverId/submit` |
| Endpoint (implemented) | **None at this path** |
| Purpose | Driver submit → `submitted` (DEO intake queue). Staff forward with `kycValidatorId` → `under_review`. Resubmit after `changes_requested` (back to the same reviewer). |
| Authentication | Required |
| Authorization | Permission `driver.kyc.forward` (DEO, S&M, Admin, Super Admin) for forward; Driver for own submit. Creators: Driver (own), DEO, Sales & Marketing, Admin, Super Admin |
| Content-Type | application/json |
| Implementation Status | **Not Implemented** |
| Audience class | Authenticated driver / staff |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| driverId (path) | UUID | Yes | Driver | — |
| Idempotency-Key (header) | string | Yes | Repeat returns first result, no extra history or notices | — |

**Request Payload**

Only `kycValidatorId` is named by the spec; no other wire fields are defined.

| Field | Data Type | Required | Validation | Description |
|---|---|---|---|---|
| kycValidatorId | uuid | Forward only | active `kyc_validator` | Named validator chosen by staff (spec §3) |

**Success Response**

Response not defined. Status after call: `submitted` (driver) or `under_review` (staff).

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Submitted / forwarded / resubmitted | Spec |
| 409 | Conflict | "This application was updated by someone else…" / "Your application is already submitted." | Spec |
| 422 | Validation Error | One 422 listing every missing field, consent or payment: "Complete the required information before submitting your application." / "Accept the terms and pay the application fee to submit." / "Choose a KYC Validator before forwarding." / "Select an active KYC Validator." / "Fix every flagged item before resubmitting." / "Only the items the reviewer flagged can be changed." | Spec |
| 403 | Forbidden | Support/KYC attempting submit; "Your application is under review and can't be changed." | Spec |

**Error Response Examples**

No implemented error structure exists for this route (it returns the generic 404 `NOT_FOUND` from `notFoundHandler`). The specification fixes only the messages quoted in Business Rules.

```json
{ "data": null, "error": { "code": "NOT_FOUND", "message": "No route for <METHOD> <path>" } }
```

**Business Rules**

- Enabled only when tabs complete, consent recorded, fee `paid`.
- Allowed transitions per kyc-status-tracking §2.1 (`unapproved` → anything not allowed).
- First submit/forward starts the 30-day timer; never reset on resubmit.
- Notifications per page §1.2, one per recipient per event; failures never change status.
- Every status change is written to `driver_status_history` (append-only).

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | — | No submit tab | Missing |
| Route | — | None | Missing |
| Service | — | None | Missing |
| Closest | apps/mera-driver-api/src/routes/drivers.routes.ts | Assignment (`assign-verifier`) + final approval (`kyc-approval`) exist, but no submit/forward lifecycle or `submitted`/`under_review` status | Different |
| Database | apps/mera-driver-api/prisma/schema.prisma | `Driver.status` has no draft/submitted/under_review values; no first-submitted date | Missing |

**Implementation Gap**

- Entire submit/forward/resubmit lifecycle, KYC status vocabulary, 30-day timer start, readiness gate (tabs + consent + paid) and notifications are missing. Today a driver is simply "Non-Verified" until the assigned verifier passes every checklist item and staff call `POST /drivers/:id/kyc-approval`.

---

<a id="ad-021"></a>
#### AD-021 — List KYC validators

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-021 |
| Feature | F05 Submit, intake and KYC status tracking |
| HTTP Method | GET |
| Endpoint (specification) | `/kyc-validators` |
| Endpoint (implemented) | `/drivers/eligible-verifiers` |
| Purpose | Dropdown of active KYC validators for forwarding/assignment. |
| Authentication | Required |
| Authorization | Spec: DEO, S&M, Admin, Super Admin. Code: `drivers:assign` (seeded: admin; super_admin all) — **DEO and S&M do not have it**. |
| Content-Type | application/json |
| Implementation Status | **Spec-Code Mismatch** |
| Audience class | Admin / staff API |

**Request Parameters**

None (no path, query or custom header parameters beyond the bearer token).

**Request Payload**

No request body.

**Success Response**

Implemented: active, non-deleted users that are super-admin or hold `kyc-assignments:view` (and no revoke override):

```json
{ "data": [ { "id": "uuid", "name": "Asha Verma", "email": "asha@example.com", "phone": "98…" } ], "error": null }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Rows | Impl |
| 401 | Unauthorized | Missing/invalid bearer token (`authenticate`; `requirePermission` also returns 401 `UNAUTHORIZED`) | Impl |
| 403 | Forbidden | Caller lacks the permission key (`FORBIDDEN`, "Missing permission <menu>:<action>") | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "FORBIDDEN", "message": "Missing permission drivers:edit" } }
```

**Business Rules**

- Only active named validators selectable (spec). Role key in spec is `kyc_validator`; seeded role key is `kyc_verification`.
- Validator name visible to DEO, S&M (own enrolments), KYC, Admin, Super Admin.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | apps/mera-driver/src/app/core/drivers/drivers-api.service.ts | `eligibleVerifiers()` line 399 | Implemented |
| Route | apps/mera-driver-api/src/routes/drivers.routes.ts | `router.get('/eligible-verifiers')` line 56 | Implemented |
| Service | apps/mera-driver-api/src/services/driver.service.ts | `eligibleVerifiers()` line 403 | Implemented |
| Database | apps/mera-driver-api/prisma/schema.prisma | `User`, `UserRole`, `RolePermission` | Implemented |

**Implementation Gap**

- Path and permission differ (`/kyc-validators` for DEO/S&M/Admin/SA); response is not role-filtered to `kyc_validator` role key; includes super admins.

---

<a id="ad-022"></a>
#### AD-022 — Intake queue (online applications)

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-022 |
| Feature | F05 Submit, intake and KYC status tracking |
| HTTP Method | GET |
| Endpoint (specification) | `/intake-queue` |
| Endpoint (implemented) | **None at this path** |
| Purpose | List unclaimed `submitted` online applications, oldest first; opening one claims it. |
| Authentication | Required |
| Authorization | Permission `driver.intake.work`: DEO, Admin, Super Admin (S&M excluded) |
| Content-Type | application/json |
| Implementation Status | **Not Implemented** |
| Audience class | DEO / Admin / Super Admin |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| paging/filter | — | No | Not defined by spec | — |

**Request Payload**

No request body.

**Success Response**

Response not defined.

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Queue returned | Spec |
| 403 | Forbidden | S&M/others | Spec |

**Error Response Examples**

No implemented error structure exists for this route (it returns the generic 404 `NOT_FOUND` from `notFoundHandler`). The specification fixes only the messages quoted in Business Rules.

```json
{ "data": null, "error": { "code": "NOT_FOUND", "message": "No route for <METHOD> <path>" } }
```

**Business Rules**

- Every DEO sees unclaimed applications, oldest first.
- Admin can reassign a claim.
- Unclaimed >24 h → Admin alert (recommendation; Q31 open).

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | — | No `application-intake` page | Missing |
| Route | — | None | Missing |
| Database | apps/mera-driver-api/prisma/schema.prisma | No claim columns on `Driver` | Missing |

**Implementation Gap**

- Whole intake queue (page, route, claim columns, role permission `driver.intake.work`) missing.

---

<a id="ad-023"></a>
#### AD-023 — Claim an online application

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-023 |
| Feature | F05 Submit, intake and KYC status tracking |
| HTTP Method | POST |
| Endpoint (specification) | `/drivers/:driverId/intake/claim` |
| Endpoint (implemented) | **None at this path** |
| Purpose | Atomically claim an unclaimed application; the loser gets 409. |
| Authentication | Required |
| Authorization | `driver.intake.work` |
| Content-Type | application/json |
| Implementation Status | **Not Implemented** |
| Audience class | DEO / Admin / Super Admin |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| driverId (path) | UUID | Yes | Application | — |

**Request Payload**

No request body.

**Success Response**

Response not defined.

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Claimed | Spec |
| 409 | Conflict | "Another operator has already picked this application." | Spec |
| 403 | Forbidden | Not DEO/Admin | Spec |

**Error Response Examples**

No implemented error structure exists for this route (it returns the generic 404 `NOT_FOUND` from `notFoundHandler`). The specification fixes only the messages quoted in Business Rules.

```json
{ "data": null, "error": { "code": "NOT_FOUND", "message": "No route for <METHOD> <path>" } }
```

**Business Rules**

- Atomic (only if unclaimed). Only the claiming DEO works the claim.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | — | None | Missing |
| Route | — | None | Missing |
| Database | apps/mera-driver-api/prisma/schema.prisma | No `intakeClaimedBy/At` | Missing |

**Implementation Gap**

- Missing.

---

<a id="ad-024"></a>
#### AD-024 — Return application with comments

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-024 |
| Feature | F05 Submit, intake and KYC status tracking |
| HTTP Method | POST |
| Endpoint (specification) | `/drivers/:driverId/intake/return` |
| Endpoint (implemented) | **None at this path** |
| Purpose | Return a `submitted` application to the driver as `changes_requested` with ≥ 1 per-item comment. |
| Authentication | Required |
| Authorization | Claiming DEO, Admin, Super Admin |
| Content-Type | application/json |
| Implementation Status | **Not Implemented** |
| Audience class | Claiming DEO / Admin / Super Admin |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| driverId (path) | UUID | Yes | Application | — |

**Request Payload**

Comment fields (kyc-status-tracking §4): target (field or document), driver text, internal note, resolved flag; ≥ 1 comment, max 500 characters each. Wire names not defined.

| Field | Data Type | Required | Validation | Description |
|---|---|---|---|---|
| comments[].target | string | Yes | field or document id | Inferred |
| comments[].driverText | string | Yes | ≤ 500 chars | Shown to driver |
| comments[].internalNote | string | No | Admin/validator only | Never shown to driver |

**Success Response**

Response not defined.

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Returned | Spec |
| 422 | Validation Error | No comment | Spec |
| 409 | Conflict | Claim lost / stale | Spec |
| 403 | Forbidden | Not the claiming DEO | Spec |

**Error Response Examples**

No implemented error structure exists for this route (it returns the generic 404 `NOT_FOUND` from `notFoundHandler`). The specification fixes only the messages quoted in Business Rules.

```json
{ "data": null, "error": { "code": "NOT_FOUND", "message": "No route for <METHOD> <path>" } }
```

**Business Rules**

- Only flagged items become editable; driver is notified.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | — | None | Missing |
| Route | — | None | Missing |
| Closest | apps/mera-driver-api/src/routes/drivers.routes.ts | `PATCH /:id/pill-review` / `PATCH /:id/kyc-checklist` store per-item Pass/Issue by the **assigned verifier**, not an intake DEO | Different |
| Database | apps/mera-driver-api/prisma/schema.prisma | `DriverKycCheck`, `DriverKycDecision` store item checks; no `driver_review_comments` | Partial |

**Implementation Gap**

- Intake return action and comment table missing (open Q9: reuse `DriverKycDecision` for comments).

---

<a id="ad-025"></a>
#### AD-025 — Assign or reassign a KYC validator

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-025 |
| Feature | F05 Submit, intake and KYC status tracking |
| HTTP Method | POST |
| Endpoint (specification) | `/drivers/:driverId/kyc-assignment` |
| Endpoint (implemented) | `PATCH /drivers/:id/assign-verifier` |
| Purpose | Assign (or change) the named validator on a driver. |
| Authentication | Required |
| Authorization | Spec: claiming DEO, Admin, Super Admin (`driver.kyc.reassign`: Admin, Super Admin). Code: `drivers:assign` + ownership (admin, super_admin). |
| Content-Type | application/json |
| Implementation Status | **Spec-Code Mismatch** |
| Audience class | Admin API |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| :id (path) | UUID | Yes | Driver | 404 if absent |

**Request Payload**

```json
{
  "verifierId": "uuid | null",
  "expectedVerifierId": "uuid | null (optional)",
  "reason": "string ≤ 1000 (optional; required when replacing an existing verifier)"
}
```

| Field | Data Type | Required | Validation | Description |
|---|---|---|---|---|
| verifierId | uuid \| null | Yes | active staff user holding `kyc-assignments:view`, else 422 `VERIFIER_PERMISSION_REQUIRED` | null clears the assignment |
| expectedVerifierId | uuid \| null | No | must equal current verifier else 409 `ASSIGNMENT_CHANGED` | Optimistic concurrency |
| reason | string | On reassignment | trim ≤ 1000; 422 `REASON_REQUIRED` when replacing | Audit reason |

**Success Response**

Implemented 200 with the `Driver` (incl. `assignedVerifier`). A no-op (same verifier) returns the current driver without an audit row.

```json
{ "data": { "id": "uuid", "assignedVerifierId": "uuid", "assignedVerifier": { "id": "uuid", "name": "…" } }, "error": null }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Assigned | Impl |
| 404 | Not Found | Driver / verifier user | Impl |
| 409 | Conflict | `ASSIGNMENT_CHANGED` | Impl |
| 422 | Validation Error | `REASON_REQUIRED`, `VERIFIER_PERMISSION_REQUIRED`, `VALIDATION_ERROR` | Impl |
| 401 | Unauthorized | Missing/invalid bearer token (`authenticate`; `requirePermission` also returns 401 `UNAUTHORIZED`) | Impl |
| 403 | Forbidden | Caller lacks the permission key (`FORBIDDEN`, "Missing permission <menu>:<action>") | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "FORBIDDEN", "message": "Missing permission drivers:edit" } }
```

**Business Rules**

- Assignment sets status `under_review` and notifies driver + validator (spec) — **code changes neither status nor sends notices**.
- Reassign notifies old and new validator (page §1.2) — not implemented.
- Audit `driver.kyc.assign` is written (code).

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | apps/mera-driver/src/app/core/drivers/drivers-api.service.ts | `assignVerifier()` line 461 | Implemented |
| Frontend page | apps/mera-driver/src/app/pages/account/drivers/drivers.ts | driver registry assign dialog | Implemented |
| Route | apps/mera-driver-api/src/routes/drivers.routes.ts | `router.patch('/:id/assign-verifier')` line 328 | Implemented |
| Validation | apps/mera-driver-api/src/schemas/business.schema.ts | `AssignVerifierSchema` line 248 | Implemented |
| Service | apps/mera-driver-api/src/services/driver.service.ts | `assignVerifier()` line 411 | Implemented |
| Database | apps/mera-driver-api/prisma/schema.prisma | `Driver.assignedVerifierId`; no `driver_kyc_assignments` history | Partial |

**Implementation Gap**

- Method/path differ (PATCH vs POST `/kyc-assignment`); assignment is a single column — no assignment history table, no status transition, no notifications, S&M/DEO cannot assign (only admin).

---

<a id="ad-026"></a>
#### AD-026 — Status history

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-026 |
| Feature | F05 Submit, intake and KYC status tracking |
| HTTP Method | GET |
| Endpoint (specification) | `/drivers/:driverId/status-history` |
| Endpoint (implemented) | **None at this path** |
| Purpose | Append-only history of KYC and account status changes (`type KYC\|ACCOUNT`, from, to, reason, by, role, source, document, time). |
| Authentication | Required |
| Authorization | Per page §1.1 (Driver own, staff roles, Support status only) |
| Content-Type | application/json |
| Implementation Status | **Not Implemented** |
| Audience class | Per page §1.1 visibility |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| driverId (path) | UUID | Yes | Driver | — |

**Request Payload**

No request body.

**Success Response**

Response not defined.

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | History rows | Spec |
| 403 | Forbidden | Role without access | Spec |
| 404 | Not Found | Driver not found | Spec |

**Error Response Examples**

No implemented error structure exists for this route (it returns the generic 404 `NOT_FOUND` from `notFoundHandler`). The specification fixes only the messages quoted in Business Rules.

```json
{ "data": null, "error": { "code": "NOT_FOUND", "message": "No route for <METHOD> <path>" } }
```

**Business Rules**

- Append only (API and DB). Internal notes never shown to the driver. No Aadhaar, payment data, tokens, OTPs in history.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | — | None | Missing |
| Route | — | None | Missing |
| Closest | apps/mera-driver-api/prisma/schema.prisma | `AuditLog` (generic before/after) and `DriverKycDecision` (item decisions) — no status-change history table | Different |
| Database | apps/mera-driver-api/prisma/schema.prisma | `driver_status_history` does not exist | Missing |

**Implementation Gap**

- Table, writes on every status change (KYC and account), and the read endpoint are all missing; page Q10 asks whether existing APIs already cover it — **they do not**.

---

### 4.6 F06 — Driver activation

<a id="ad-027"></a>
#### AD-027 — Change account status (activate / deactivate / suspend / reactivate)

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-027 |
| Feature | F06 Driver activation |
| HTTP Method | PATCH |
| Endpoint (specification) | `/drivers/:driverId/account-status` |
| Endpoint (implemented) | `/drivers/:id/status` |
| Purpose | Spec: four actions with transition rules, eligibility checks, reason (10–500 chars), `updatedAt` 409 and history row. Code: sets `Driver.accountStatus` to Active / Inactive / Suspended. |
| Authentication | Required |
| Authorization | Spec: Admin, Super Admin (`driver.account_status.manage`). Code: `drivers:status_change` + ownership — seeded for `admin`; `super_admin` all. |
| Content-Type | application/json |
| Implementation Status | **Spec-Code Mismatch** |
| Audience class | Admin / Super Admin API |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| :id (path) | UUID | Yes | Driver | 404 if absent |

**Request Payload**

```json
// Implemented (SetDriverStatusSchema)
{ "accountStatus": "Inactive", "reason": "Business closure" }
// Specified (driver-activation §3): action = activate | deactivate | suspend | reactivate + reason + updatedAt
```

| Field | Data Type | Required | Validation | Description |
|---|---|---|---|---|
| accountStatus | enum | Yes | `Active` \| `Inactive` \| `Suspended` (spec vocabulary: `pending_activation`, `active`, `deactivated`, `suspended`) | Target status |
| reason | string | Code: optional (trim 1–2000). Spec: required, 10–500 chars | — | Driver-visible reason |
| updatedAt | timestamp | Spec: yes. Code: absent | 409 on stale | Optimistic check |

**Success Response**

Implemented 200 with the updated `Driver`; audit `driver.status_change` (`after: { accountStatus, reason }`).

```json
{ "data": { "id": "uuid", "accountStatus": "Inactive" }, "error": null }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Status set | Both |
| 400 | Bad Request | Spec: "A valid reason is required for this action." | Spec |
| 409 | Conflict | Spec: stale `updatedAt` | Spec |
| 422 | Validation Error | Code: invalid enum (`VALIDATION_ERROR`). Spec: eligibility ("The driver does not meet the activation requirements." / reactivation / `REPLACEMENT_DOCUMENT_NOT_APPROVED`) | Both |
| 404 | Not Found | Driver not found | Impl |
| 403 | Forbidden | Missing permission | Both |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "FORBIDDEN", "message": "Missing permission drivers:edit" } }
```

**Business Rules**

- Activation only when KYC `approved`, fee paid, consent recorded and no unresolved restriction; **never automatic** (spec). Code: any `drivers:status_change` holder can set any status with **no eligibility check**; new drivers default to `accountStatus = "Active"`.
- No direct `deactivated` ↔ `suspended` move (spec) — code allows any transition.
- Deactivated: sessions revoked in the same operation (spec). Code: blocks at login (`assertDriverAccountActive`) and on every `/drivers/me*` call (`resolveOwnDriver`), but does **not** revoke refresh sessions in this handler (needs verification in `token.service`).
- Status + history row commit together; notifications async (spec) — neither exists.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | apps/mera-driver/src/app/core/drivers/drivers-api.service.ts | `setAccountStatus()` line 452 | Implemented |
| Frontend page | apps/mera-driver/src/app/pages/account/drivers/drivers.ts | registry status toggle | Implemented |
| Route | apps/mera-driver-api/src/routes/drivers.routes.ts | `router.patch('/:id/status')` line 164 | Implemented |
| Validation | apps/mera-driver-api/src/schemas/business.schema.ts | `SetDriverStatusSchema` line 236 | Partial |
| Service | apps/mera-driver-api/src/services/driver.service.ts | `setDriverAccountStatus()` line 336 | Partial |
| Database | apps/mera-driver-api/prisma/schema.prisma | `Driver.accountStatus` (string, default "Active") | Partial |

**Implementation Gap**

- Vocabulary (`pending_activation`, `deactivated`), action names, transition table, eligibility rules, 10–500 char reason, `updatedAt` 409, history row and 7-role notifications are not implemented; endpoint/method differ (`/status` vs `/account-status`).

---

<a id="ad-028"></a>
#### AD-028 — Sign-in status check (login endpoints)

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-028 |
| Feature | F06 Driver activation |
| HTTP Method | POST |
| Endpoint (specification) | `Existing login endpoint` |
| Endpoint (implemented) | `/auth/otp/verify, /auth/password/login, /auth/google (callback)` |
| Purpose | Spec: block `deactivated`; give other non-active statuses a dashboard-only session. Code: blocks both `Inactive` **and** `Suspended`. |
| Authentication | Not Required |
| Authorization | Public |
| Content-Type | application/json |
| Implementation Status | **Spec-Code Mismatch** |
| Audience class | Public (credentials/OTP in body) |

**Request Parameters**

None (no path, query or custom header parameters beyond the bearer token).

**Request Payload**

`POST /auth/otp/verify` body (`OtpVerifySchema`): `{ identifier (min 3), otp (6 chars), portalContext?: customer|driver|staff, purpose: login|signup|change_phone|change_email (default login) }`.

```json
{ "identifier": "+919876543210", "otp": "123456", "portalContext": "driver", "purpose": "login" }
```

**Success Response**

Implemented 200: `{ data: { accessToken, refreshToken, …, user: { id, name, email, phone, roles } }, error: null }` (bearer JWT, not an httpOnly cookie as the page spec requires).

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Signed in | Impl |
| 403 | Forbidden | `DRIVER_DEACTIVATED` for `Inactive` **or** `Suspended` ("Your driver account has been deactivated. Please contact your administrator."), `PORTAL_NOT_ACTIVATED`, `ACCOUNT_INACTIVE` | Impl |
| 422 | Validation Error | Wrong/expired OTP (`VALIDATION_ERROR`) | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "DRIVER_DEACTIVATED", "message": "Your driver account has been deactivated. Please contact your administrator." } }
```

**Business Rules**

- A driver can sign in at any status except `deactivated`; jobs/portal open only when `active` (page §1).
- Spec banners for `pending_activation` and `suspended`.
- Generic sign-in errors recommended (no account enumeration).

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Route | apps/mera-driver-api/src/routes/auth.routes.ts | `/otp/verify` line 59, `/password/login` line 175 | Implemented |
| Service | apps/mera-driver-api/src/services/driver.service.ts | `assertDriverAccountActive()` line 347 | Mismatch (blocks Suspended) |
| Frontend | apps/mera-driver/src/app/pages/sign-in/sign-in.ts | sign-in page | Implemented (not analysed in depth) |
| Database | apps/mera-driver-api/prisma/schema.prisma | `Driver.accountStatus`, `RefreshSession` | Partial |

**Implementation Gap**

- Suspended drivers are fully blocked from signing in — spec wants a dashboard-only session with a banner; no banner copy ("Your account is temporarily suspended…") found; `pending_activation` not representable.

---

### 4.7 F07 — Missing document reminders

<a id="ad-029"></a>
#### AD-029 — Outstanding document requirements

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-029 |
| Feature | F07 Missing document reminders |
| HTTP Method | GET |
| Endpoint (specification) | `/drivers/:driverId/document-requirements` |
| Endpoint (implemented) | **None at this path** |
| Purpose | List the driver's outstanding required items (driving licence, identity, police): name, reason, deadline, days left, last reminder date. |
| Authentication | Required |
| Authorization | Driver own; Enrolling DEO / KYC per profile view (Q4); Enrolling S&M requirement names and deadlines; Admin, Super Admin full; Support names and deadlines only |
| Content-Type | application/json |
| Implementation Status | **Not Implemented** |
| Audience class | Driver (own) and staff, role filtered |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| driverId (path) | UUID | Yes | Driver | — |

**Request Payload**

No request body.

**Success Response**

Wire schema not defined by the spec; the response must follow the data table of the feature spec §4.

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | List (empty → "All your required documents are in order.") | Spec |
| 403 | Forbidden | "You don't have access to this action." | Spec |
| 500 | Error | "Couldn't load your document list. Try again." | Spec |

**Error Response Examples**

No implemented error structure exists for this route (it returns the generic 404 `NOT_FOUND` from `notFoundHandler`). The specification fixes only the messages quoted in Business Rules.

```json
{ "data": null, "error": { "code": "NOT_FOUND", "message": "No route for <METHOD> <path>" } }
```

**Business Rules**

- Required = DL, identity (1 approved valid Aadhaar/Voter/Passport), police. Optional types never listed.
- Only an approved, valid document counts; a pending upload stays outstanding.
- Reasons: missing, invalid, rejected, expired, changes requested — from records, not notes.
- Deadline: none for draft; 30 days from first submit/forward (never reset); 15 days from expiry.
- No Aadhaar, notes, tokens or file URLs in any view.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | — | No driver outstanding-documents list | Missing |
| Route | — | None | Missing |
| Service | — | No requirement service | Missing |
| Closest | apps/mera-driver-api/src/services/driver-details.service.ts | `driverDetails()` / `pillItems()` compute per-item KYC status but no deadlines or "approved & valid" document state | Different |
| Database | apps/mera-driver-api/prisma/schema.prisma | `DriverDocument` has no approval state / status column | Missing |

**Implementation Gap**

- Requirement service, "approved and valid" storage (open Q22), deadline calculation and the endpoint are missing.

---

<a id="ad-030"></a>
#### AD-030 — Reminder history and delivery

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-030 |
| Feature | F07 Missing document reminders |
| HTTP Method | GET |
| Endpoint (specification) | `/drivers/:driverId/document-reminders` |
| Endpoint (implemented) | **None at this path** |
| Purpose | Reminder cycles with per-recipient, per-channel delivery status, safe failure reason, attempts and stop reason. |
| Authentication | Required |
| Authorization | Admin, Super Admin full history; other staff per profile view (Q4) |
| Content-Type | application/json |
| Implementation Status | **Not Implemented** |
| Audience class | Staff (role filtered) |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| driverId (path) | UUID | Yes | Driver | — |

**Request Payload**

No request body.

**Success Response**

Wire schema not defined by the spec; the response must follow the data table of the feature spec §4.

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | History | Spec |
| 403 | Forbidden | Role without access | Spec |

**Error Response Examples**

No implemented error structure exists for this route (it returns the generic 404 `NOT_FOUND` from `notFoundHandler`). The specification fixes only the messages quoted in Business Rules.

```json
{ "data": null, "error": { "code": "NOT_FOUND", "message": "No route for <METHOD> <path>" } }
```

**Business Rules**

- Rows are never edited or deleted. Safe reason never holds a phone number or email. Contacts are looked up at send time, not stored.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | — | None | Missing |
| Route | — | None | Missing |
| Database | apps/mera-driver-api/prisma/schema.prisma | `document_reminders` and `notifications` do not exist | Missing |

**Implementation Gap**

- Reminder cycle table, delivery rows and read API missing.

---

<a id="ad-031"></a>
#### AD-031 — Retry a failed reminder delivery

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-031 |
| Feature | F07 Missing document reminders |
| HTTP Method | POST |
| Endpoint (specification) | `/drivers/:driverId/document-reminders/:reminderId/deliveries/:deliveryId/retry` |
| Endpoint (implemented) | **None at this path** |
| Purpose | Retry one failed channel only. |
| Authentication | Required |
| Authorization | Permission `driver.document_reminder.retry`: Admin, Super Admin |
| Content-Type | application/json |
| Implementation Status | **Not Implemented** |
| Audience class | Admin / Super Admin |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| driverId, reminderId, deliveryId (path) | UUID | Yes | Targets | — |

**Request Payload**

No request body.

**Success Response**

Wire schema not defined by the spec; the response must follow the data table of the feature spec §4.

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Retried | Spec |
| 409 | Conflict | "This message was already delivered." / concurrent retry (`updated_at`) | Spec |
| 403 | Forbidden | "You don't have access to this action." | Spec |

**Error Response Examples**

No implemented error structure exists for this route (it returns the generic 404 `NOT_FOUND` from `notFoundHandler`). The specification fixes only the messages quoted in Business Rules.

```json
{ "data": null, "error": { "code": "NOT_FOUND", "message": "No route for <METHOD> <path>" } }
```

**Business Rules**

- Only a failed channel can be retried; delivered → 409; retries are audit logged; retry never changes any status.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | — | None | Missing |
| Route | — | None | Missing |
| Database | apps/mera-driver-api/prisma/schema.prisma | No delivery table | Missing |

**Implementation Gap**

- Open Q1 of kyc-notifications: whether this and the expiry retry endpoint are replaced by `POST /notifications/:id/retry` (AD-040) — spec conflict to clarify.

---

### 4.8 F08 — Document expiry and re-KYC

<a id="ad-032"></a>
#### AD-032 — Monitored documents and countdowns

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-032 |
| Feature | F08 Document expiry and re-KYC |
| HTTP Method | GET |
| Endpoint (specification) | `/drivers/:driverId/document-expiry` |
| Endpoint (implemented) | **None at this path** |
| Purpose | Monitored documents, countdown state (`active\|paused\|cleared\|breached`), remaining time and earliest deadline. |
| Authentication | Required |
| Authorization | Driver own; Admin/Super Admin all; S&M excluded from every view |
| Content-Type | application/json |
| Implementation Status | **Not Implemented** |
| Audience class | Driver (own), Admin, Super Admin, KYC (context), DEO/Support per profile view |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| driverId (path) | UUID | Yes | Driver | — |

**Request Payload**

No request body.

**Success Response**

Wire schema not defined by the spec; the response must follow the data table of the feature spec §4.

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Panel data ("None of your documents are close to expiry." when empty) | Spec |
| 403 | Forbidden | Role not allowed | Spec |
| 500 | Error | "Couldn't load your document expiry details. Try again." | Spec |

**Error Response Examples**

No implemented error structure exists for this route (it returns the generic 404 `NOT_FOUND` from `notFoundHandler`). The specification fixes only the messages quoted in Business Rules.

```json
{ "data": null, "error": { "code": "NOT_FOUND", "message": "No route for <METHOD> <path>" } }
```

**Business Rules**

- Monitors DL, Passport, police verification, insurance only. Monitoring starts at validator approval (uploaded date is unverified until then).
- Passport matters only if it is the only valid identity document; insurance is optional (notices only).
- No Aadhaar, file URLs or internal notes.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | — | None | Missing |
| Route | — | None | Missing |
| Closest | apps/mera-driver-api/prisma/schema.prisma | `DriverDocument.expiresAt` (typed at upload), `Driver.dlExpiryDate` (string) — only used to refuse approval of an expired licence (`kycApprovalReadiness`) and trip eligibility | Different |
| Database | apps/mera-driver-api/prisma/schema.prisma | `document_expiry_countdowns` missing; no authoritative-vs-uploaded date split | Missing |

**Implementation Gap**

- Countdown table/service, authoritative expiry date on approval, endpoint and driver-dashboard panel are missing.

---

<a id="ad-033"></a>
#### AD-033 — Expiry events and delivery history

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-033 |
| Feature | F08 Document expiry and re-KYC |
| HTTP Method | GET |
| Endpoint (specification) | `/drivers/:driverId/document-expiry/events` |
| Endpoint (implemented) | **None at this path** |
| Purpose | Append-only events (type, document, time, source, outcome) and delivery status. |
| Authentication | Required |
| Authorization | Admin, Super Admin everything; others per profile view (Q8) |
| Content-Type | application/json |
| Implementation Status | **Not Implemented** |
| Audience class | Admin / Super Admin (and per profile view) |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| driverId (path) | UUID | Yes | Driver | — |

**Request Payload**

No request body.

**Success Response**

Wire schema not defined by the spec; the response must follow the data table of the feature spec §4.

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Events | Spec |
| 403 | Forbidden | Role not allowed | Spec |

**Error Response Examples**

No implemented error structure exists for this route (it returns the generic 404 `NOT_FOUND` from `notFoundHandler`). The specification fixes only the messages quoted in Business Rules.

```json
{ "data": null, "error": { "code": "NOT_FOUND", "message": "No route for <METHOD> <path>" } }
```

**Business Rules**

- Events: 2-month notice, expiry day, grace reminders day 0/7/12, auto-suspension, replacement approved.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | — | None | Missing |
| Route | — | None | Missing |
| Database | apps/mera-driver-api/prisma/schema.prisma | No event table | Missing |

**Implementation Gap**

- Missing.

---

<a id="ad-034"></a>
#### AD-034 — Retry a failed expiry notification

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-034 |
| Feature | F08 Document expiry and re-KYC |
| HTTP Method | POST |
| Endpoint (specification) | `/drivers/:driverId/document-expiry/notifications/:notificationId/retry` |
| Endpoint (implemented) | **None at this path** |
| Purpose | Retry one failed channel. |
| Authentication | Required |
| Authorization | Permission `driver.document_expiry.retry`: Admin, Super Admin |
| Content-Type | application/json |
| Implementation Status | **Not Implemented** |
| Audience class | Admin / Super Admin |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| driverId, notificationId (path) | UUID | Yes | Targets | — |

**Request Payload**

No request body.

**Success Response**

Wire schema not defined by the spec; the response must follow the data table of the feature spec §4.

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Retried | Spec |
| 409 | Conflict | "This message was already delivered." | Spec |
| 403 | Forbidden | "You don't have access to this action." | Spec |

**Error Response Examples**

No implemented error structure exists for this route (it returns the generic 404 `NOT_FOUND` from `notFoundHandler`). The specification fixes only the messages quoted in Business Rules.

```json
{ "data": null, "error": { "code": "NOT_FOUND", "message": "No route for <METHOD> <path>" } }
```

**Business Rules**

- Only failed channel; audit logged.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | — | None | Missing |
| Route | — | None | Missing |
| Database | apps/mera-driver-api/prisma/schema.prisma | `notifications` missing | Missing |

**Implementation Gap**

- Missing; same overlap question as AD-031 / AD-040.

---

### 4.9 F09 — Application refund

<a id="ad-035"></a>
#### AD-035 — Request an application-fee refund

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-035 |
| Feature | F09 Application refund |
| HTTP Method | POST |
| Endpoint (specification) | `/drivers/:driverId/refund-requests` |
| Endpoint (implemented) | **None at this path** |
| Purpose | Raise a refund request for a captured `DRIVER_APPLICATION_FEE` payment for one of 4 reasons. |
| Authentication | Required |
| Authorization | Permission `driver.refund.request` (proposed): Driver own, Admin, Super Admin |
| Content-Type | application/json |
| Implementation Status | **Not Implemented** |
| Audience class | Driver (own), Admin, Super Admin (on behalf) |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| driverId (path) | UUID | Yes | Driver | — |
| Idempotency key | header | Yes | Only one open request per payment | — |

**Request Payload**

Field names inferred from refund §4 (Driver and payment, Reason, Note); wire names not defined.

| Field | Data Type | Required | Validation | Description |
|---|---|---|---|---|
| paymentId | uuid | Yes | this driver's captured fee payment (checked at Razorpay too) | Payment to refund |
| reason | enum | Yes | `duplicate_payment`, `double_deduction`, `technical_failure_deducted`, `authorized_cancellation` | Reason |
| note | string | No | no card/personal details | Free text |

**Success Response**

Response not defined; status starts `requested`.

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 201 | Created | Request created | Spec |
| 404 | Not Found | "We couldn't find this payment." | Spec |
| 409 | Conflict | "A refund for this payment is already in progress." | Spec |
| 422 | Validation Error | "This request isn't eligible for a refund." (`unapproved`, suspension/deactivation, non-Razorpay origin) | Spec |
| 403 | Forbidden | "You don't have access to this action." | Spec |

**Error Response Examples**

No implemented error structure exists for this route (it returns the generic 404 `NOT_FOUND` from `notFoundHandler`). The specification fixes only the messages quoted in Business Rules.

```json
{ "data": null, "error": { "code": "NOT_FOUND", "message": "No route for <METHOD> <path>" } }
```

**Business Rules**

- Never for `unapproved` (rejection or 30-day timeout), nor for suspension/deactivation alone, nor cash/UPI destinations.
- Amount from the payment, never above the unrefunded amount; never from the browser.
- Does not change KYC or account status.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | — | No refund block on dashboard/profile view | Missing |
| Route | — | None | Missing |
| Closest | apps/mera-driver-api/src/services/accounts.service.ts | `recordMovement(kind:'registration_refund')` — admin ledger entry, check `REFUND_INVALID` "Refund exceeds settled registration fees"; **no Razorpay refund call, no request/approval workflow** | Different |
| Database | apps/mera-driver-api/prisma/schema.prisma | `payment_refunds` missing; `PaymentIntent` has no refunded amount | Missing |

**Implementation Gap**

- Whole refund workflow (request → decision → Razorpay refund → webhook confirm → 5-business-day job) missing; only a manual ledger refund exists.

---

<a id="ad-036"></a>
#### AD-036 — List refund requests

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-036 |
| Feature | F09 Application refund |
| HTTP Method | GET |
| Endpoint (specification) | `/drivers/:driverId/refund-requests` |
| Endpoint (implemented) | **None at this path** |
| Purpose | Role-filtered refund list. |
| Authentication | Required |
| Authorization | Driver own; Admin/SA full; Support status & amounts only (no Razorpay reference — Q3) |
| Content-Type | application/json |
| Implementation Status | **Not Implemented** |
| Audience class | Driver (own), Admin, Super Admin, Support (read only) |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| driverId (path) | UUID | Yes | Driver | — |

**Request Payload**

No request body.

**Success Response**

Wire schema not defined by the spec; the response must follow the data table of the feature spec §4.

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | List | Spec |
| 403 | Forbidden | DEO/S&M/KYC/others | Spec |

**Error Response Examples**

No implemented error structure exists for this route (it returns the generic 404 `NOT_FOUND` from `notFoundHandler`). The specification fixes only the messages quoted in Business Rules.

```json
{ "data": null, "error": { "code": "NOT_FOUND", "message": "No route for <METHOD> <path>" } }
```

**Business Rules**

- Requester, approver, internal notes and audit visible to Admin/Super Admin only.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | — | None | Missing |
| Route | — | None | Missing |
| Database | apps/mera-driver-api/prisma/schema.prisma | Missing | Missing |

**Implementation Gap**

- Missing.

---

<a id="ad-037"></a>
#### AD-037 — Decide a refund request

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-037 |
| Feature | F09 Application refund |
| HTTP Method | POST |
| Endpoint (specification) | `/drivers/:driverId/refund-requests/:refundId/decision` |
| Endpoint (implemented) | **None at this path** |
| Purpose | Approve or reject with a reason; approval triggers a Razorpay refund to the original method. |
| Authentication | Required |
| Authorization | Permission `driver.refund.decide` (proposed): Admin, Super Admin |
| Content-Type | application/json |
| Implementation Status | **Not Implemented** |
| Audience class | Admin / Super Admin |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| driverId, refundId (path) | UUID | Yes | Targets | — |
| updated_at | timestamp | Yes | A second decision gets 409 | — |

**Request Payload**

Field names inferred from refund §4 "Decision: by, at, reason, driver-visible reason".

| Field | Data Type | Required | Validation | Description |
|---|---|---|---|---|
| decision | enum | Yes | approve \| reject | Inferred |
| reason | string | Yes | required | Internal reason |
| driverVisibleReason | string | On decision | — | Shown to driver ("Your refund request was not approved. <reason>") |

**Success Response**

Response not defined; statuses `approved|rejected` then `initiated|processed|failed`.

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Decided | Spec |
| 409 | Conflict | "This request changed while you were reviewing it. Review the latest status." | Spec |
| 403 | Forbidden | Other roles | Spec |

**Error Response Examples**

No implemented error structure exists for this route (it returns the generic 404 `NOT_FOUND` from `notFoundHandler`). The specification fixes only the messages quoted in Business Rules.

```json
{ "data": null, "error": { "code": "NOT_FOUND", "message": "No route for <METHOD> <path>" } }
```

**Business Rules**

- May an Admin approve a request they raised? (Q2 open; recommendation: approver ≠ requester).
- Razorpay refund call uses an idempotency key; if Razorpay is down the refund stays `approved` and the job retries.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | — | None | Missing |
| Route | — | None | Missing |
| Service | — | No Razorpay refund call exists in `payment-provider.service.ts` | Missing |
| Database | apps/mera-driver-api/prisma/schema.prisma | Missing | Missing |

**Implementation Gap**

- Missing, including the Razorpay `refunds` API integration.

---

### 4.10 F10 — KYC notifications

<a id="ad-038"></a>
#### AD-038 — Notification delivery log

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-038 |
| Feature | F10 KYC notifications (shared service) |
| HTTP Method | GET |
| Endpoint (specification) | `/notifications` |
| Endpoint (implemented) | **None at this path** |
| Purpose | Paged delivery log: event, channel, status, times, attempts, masked recipient, safe failure reason, redacted content. |
| Authentication | Required |
| Authorization | Permission `notification.log.view` (proposed): Admin, Super Admin, Support |
| Content-Type | application/json |
| Implementation Status | **Not Implemented** |
| Audience class | Admin / Super Admin / Support (read only) |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| status | query | No | `queued\|sending\|sent\|delivered\|failed\|skipped\|cancelled` | Filter (kept in URL) |
| channel | query | No | `email\|sms` | Filter |
| event | query | No | event key | Filter |
| driverId | query | No | UUID | Filter |
| from, to | query | No | dates | Date range |
| page | query | No | int | Server paging, newest first |

**Request Payload**

No request body.

**Success Response**

Wire schema not defined by the spec; the response must follow the data table of the feature spec §4.

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Page of rows ("No notifications match these filters." when empty) | Spec |
| 403 | Forbidden | Others | Spec |
| 500 | Error | "Couldn't load the delivery log. Try again." | Spec |

**Error Response Examples**

No implemented error structure exists for this route (it returns the generic 404 `NOT_FOUND` from `notFoundHandler`). The specification fixes only the messages quoted in Business Rules.

```json
{ "data": null, "error": { "code": "NOT_FOUND", "message": "No route for <METHOD> <path>" } }
```

**Business Rules**

- Phone/email masked; OTPs, passwords, tokens, Aadhaar, full bank numbers, payment references never in content or log. Nobody deletes a log row.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | — | No `/notifications/log` page | Missing |
| Route | — | None | Missing |
| Closest | apps/mera-driver-api/prisma/schema.prisma | `PortalMessage(userId, kind, subject, body, readAt)` — in-app messages only, no channel/status/attempts | Different |

**Implementation Gap**

- Shared notification outbox/log (`notifications` table), service and admin screen missing.

---

<a id="ad-039"></a>
#### AD-039 — Notification log detail

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-039 |
| Feature | F10 KYC notifications (shared service) |
| HTTP Method | GET |
| Endpoint (specification) | `/notifications/:notificationId` |
| Endpoint (implemented) | **None at this path** |
| Purpose | One log row with cleaned provider response. |
| Authentication | Required |
| Authorization | `notification.log.view` |
| Content-Type | application/json |
| Implementation Status | **Not Implemented** |
| Audience class | Admin / Super Admin / Support |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| notificationId (path) | UUID | Yes | Row | — |

**Request Payload**

No request body.

**Success Response**

Wire schema not defined by the spec; the response must follow the data table of the feature spec §4.

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Row | Spec |
| 404 | Not Found | Unknown id | Spec |
| 403 | Forbidden | Others | Spec |

**Error Response Examples**

No implemented error structure exists for this route (it returns the generic 404 `NOT_FOUND` from `notFoundHandler`). The specification fixes only the messages quoted in Business Rules.

```json
{ "data": null, "error": { "code": "NOT_FOUND", "message": "No route for <METHOD> <path>" } }
```

**Business Rules**

- Provider response stored cleaned.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | — | None | Missing |
| Route | — | None | Missing |
| Database | apps/mera-driver-api/prisma/schema.prisma | Missing | Missing |

**Implementation Gap**

- Missing.

---

<a id="ad-040"></a>
#### AD-040 — Retry a failed notification

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-040 |
| Feature | F10 KYC notifications (shared service) |
| HTTP Method | POST |
| Endpoint (specification) | `/notifications/:notificationId/retry` |
| Endpoint (implemented) | **None at this path** |
| Purpose | Retry a `failed` row; a sent row gets 409. |
| Authentication | Required |
| Authorization | `notification.log.retry`: Admin, Super Admin (Support: no) |
| Content-Type | application/json |
| Implementation Status | **Not Implemented** |
| Audience class | Admin / Super Admin |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| notificationId (path) | UUID | Yes | Row | — |

**Request Payload**

No request body.

**Success Response**

Wire schema not defined by the spec; the response must follow the data table of the feature spec §4.

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Retried; actor and time recorded | Spec |
| 409 | Conflict | "This message was already delivered." | Spec |
| 403 | Forbidden | "You don't have access to this action." | Spec |

**Error Response Examples**

No implemented error structure exists for this route (it returns the generic 404 `NOT_FOUND` from `notFoundHandler`). The specification fixes only the messages quoted in Business Rules.

```json
{ "data": null, "error": { "code": "NOT_FOUND", "message": "No route for <METHOD> <path>" } }
```

**Business Rules**

- Retries check `updated_at` (409).

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | — | None | Missing |
| Route | — | None | Missing |

**Implementation Gap**

- Missing.

---

<a id="ad-041"></a>
#### AD-041 — List notification templates

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-041 |
| Feature | F10 KYC notifications (shared service) |
| HTTP Method | GET |
| Endpoint (specification) | `/notification-templates` |
| Endpoint (implemented) | **None at this path** |
| Purpose | Templates by event, channel, language (`en`, `hi`), audience, status (`draft\|active\|inactive`), version. |
| Authentication | Required |
| Authorization | `notification.template.manage`: Admin, Super Admin |
| Content-Type | application/json |
| Implementation Status | **Not Implemented** |
| Audience class | Admin / Super Admin (Support: open Q6) |

**Request Parameters**

None (no path, query or custom header parameters beyond the bearer token).

**Request Payload**

No request body.

**Success Response**

Wire schema not defined by the spec; the response must follow the data table of the feature spec §4.

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | List | Spec |
| 403 | Forbidden | Others | Spec |

**Error Response Examples**

No implemented error structure exists for this route (it returns the generic 404 `NOT_FOUND` from `notFoundHandler`). The specification fixes only the messages quoted in Business Rules.

```json
{ "data": null, "error": { "code": "NOT_FOUND", "message": "No route for <METHOD> <path>" } }
```

**Business Rules**

- One active template per event + channel + language + audience.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | — | No `/notifications/templates` page | Missing |
| Route | — | None | Missing |
| Database | apps/mera-driver-api/prisma/schema.prisma | `notification_templates` missing | Missing |

**Implementation Gap**

- Missing.

---

<a id="ad-042"></a>
#### AD-042 — Create notification template

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-042 |
| Feature | F10 KYC notifications (shared service) |
| HTTP Method | POST |
| Endpoint (specification) | `/notification-templates` |
| Endpoint (implemented) | **None at this path** |
| Purpose | Create an English or Hindi template. |
| Authentication | Required |
| Authorization | `notification.template.manage` |
| Content-Type | application/json |
| Implementation Status | **Not Implemented** |
| Audience class | Admin / Super Admin |

**Request Parameters**

None (no path, query or custom header parameters beyond the bearer token).

**Request Payload**

Field list taken from kyc-notifications §4; wire names not defined.

| Field | Data Type | Required | Validation | Description |
|---|---|---|---|---|
| event | string | Yes | event key must exist | Event |
| channel | enum | Yes | email \| sms | Channel |
| language | enum | Yes | en \| hi (English required first) | Language |
| audience | string | Yes | — | Audience |
| subject | string | Email | — | Subject |
| body | string | Yes | only declared variables; SMS text must match DLT format | Body |
| dltTemplateId, senderId | string | SMS | required before activation | DLT details |

**Success Response**

Wire schema not defined by the spec; the response must follow the data table of the feature spec §4.

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 201 | Created | Template saved | Spec |
| 422 | Validation Error | "An English template is required." / "Variable {{name}} is not allowed for this event." / "Add the DLT template ID before activating this SMS template." | Spec |
| 403 | Forbidden | Others | Spec |

**Error Response Examples**

No implemented error structure exists for this route (it returns the generic 404 `NOT_FOUND` from `notFoundHandler`). The specification fixes only the messages quoted in Business Rules.

```json
{ "data": null, "error": { "code": "NOT_FOUND", "message": "No route for <METHOD> <path>" } }
```

**Business Rules**

- Nobody deletes a template; template edits are audit logged; Hindi falls back to English.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | — | None | Missing |
| Route | — | None | Missing |

**Implementation Gap**

- Missing.

---

<a id="ad-043"></a>
#### AD-043 — Update notification template

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-043 |
| Feature | F10 KYC notifications (shared service) |
| HTTP Method | PUT |
| Endpoint (specification) | `/notification-templates/:templateId` |
| Endpoint (implemented) | **None at this path** |
| Purpose | Edit a template. |
| Authentication | Required |
| Authorization | `notification.template.manage` |
| Content-Type | application/json |
| Implementation Status | **Not Implemented** |
| Audience class | Admin / Super Admin |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| templateId (path) | UUID | Yes | Template | — |
| updated_at | timestamp | Yes | 409 if changed | — |

**Request Payload**

Same fields as AD-042.

**Success Response**

Wire schema not defined by the spec; the response must follow the data table of the feature spec §4.

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Updated | Spec |
| 409 | Conflict | "This template changed while you were editing it. Review the latest version." | Spec |
| 422 | Validation Error | As AD-042 | Spec |

**Error Response Examples**

No implemented error structure exists for this route (it returns the generic 404 `NOT_FOUND` from `notFoundHandler`). The specification fixes only the messages quoted in Business Rules.

```json
{ "data": null, "error": { "code": "NOT_FOUND", "message": "No route for <METHOD> <path>" } }
```

**Business Rules**

- Editor warns about unsaved changes (UI).

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | — | None | Missing |
| Route | — | None | Missing |

**Implementation Gap**

- Missing.

---

<a id="ad-044"></a>
#### AD-044 — Preview a template

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-044 |
| Feature | F10 KYC notifications (shared service) |
| HTTP Method | POST |
| Endpoint (specification) | `/notification-templates/:templateId/preview` |
| Endpoint (implemented) | **None at this path** |
| Purpose | Render a template with sample variables. |
| Authentication | Required |
| Authorization | `notification.template.manage` |
| Content-Type | application/json |
| Implementation Status | **Not Implemented** |
| Audience class | Admin / Super Admin |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| templateId (path) | UUID | Yes | Template | — |

**Request Payload**

Wire schema not defined.

| Field | Data Type | Required | Validation | Description |
|---|---|---|---|---|
| variables | object | No | declared variables only | Sample values (inferred) |

**Success Response**

Wire schema not defined by the spec; the response must follow the data table of the feature spec §4.

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Rendered text | Spec |
| 403 | Forbidden | Others | Spec |

**Error Response Examples**

No implemented error structure exists for this route (it returns the generic 404 `NOT_FOUND` from `notFoundHandler`). The specification fixes only the messages quoted in Business Rules.

```json
{ "data": null, "error": { "code": "NOT_FOUND", "message": "No route for <METHOD> <path>" } }
```

**Business Rules**

- Send-test in preview is a recommendation only.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | — | None | Missing |
| Route | — | None | Missing |

**Implementation Gap**

- Missing.

---

<a id="ad-045"></a>
#### AD-045 — Provider delivery-receipt webhook (proposed)

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-045 |
| Feature | F10 KYC notifications (shared service) |
| HTTP Method | POST |
| Endpoint (specification) | `/notifications/provider-webhook/:provider` |
| Endpoint (implemented) | **None at this path** |
| Purpose | Receive SMS/email delivery receipts (spec marks this as *proposed*; open Q3 asks whether `delivered` is needed). |
| Authentication | Not Required (provider signature) |
| Authorization | Provider (signed) |
| Content-Type | application/json |
| Implementation Status | **Not Implemented** |
| Audience class | Provider callback (signed) — public, not a user API |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| provider (path) | string | Yes | Provider key | — |

**Request Payload**

Provider-specific; the spec defines no event types or payload — **not invented here**.

**Success Response**

Wire schema not defined by the spec; the response must follow the data table of the feature spec §4.

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Receipt processed | Spec |
| 401 | Unauthorized | Bad signature | Spec |

**Error Response Examples**

No implemented error structure exists for this route (it returns the generic 404 `NOT_FOUND` from `notFoundHandler`). The specification fixes only the messages quoted in Business Rules.

```json
{ "data": null, "error": { "code": "NOT_FOUND", "message": "No route for <METHOD> <path>" } }
```

**Business Rules**

- Status moves `sent` → `delivered`; duplicate receipts processed once.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Route | — | None | Missing |
| Provider code | apps/mera-driver-api/src/providers/sms/connectExpress.provider.ts | SMS provider client (`sendOtp`) exists; no receipt handler | Partial |

**Implementation Gap**

- Missing; provider choice open (Q5).

---

### 4.11 F11 — Profile change requests

<a id="ad-046"></a>
#### AD-046 — List a driver's change requests

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-046 |
| Feature | F11 Profile change requests |
| HTTP Method | GET |
| Endpoint (specification) | `/drivers/:driverId/change-requests` |
| Endpoint (implemented) | **None at this path** |
| Purpose | Requests with items (section/document, field, old value, new value — masked), status `pending\|accepted\|rejected\|withdrawn`. |
| Authentication | Required |
| Authorization | Per page §1.1 |
| Content-Type | application/json |
| Implementation Status | **Not Implemented** |
| Audience class | Driver (own), DEO (all), S&M (mine), KYC (KYC ones), Admin, Support (status) |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| driverId (path) | UUID | Yes | Driver | — |

**Request Payload**

No request body.

**Success Response**

Wire schema not defined by the spec; the response must follow the data table of the feature spec §4.

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | List | Spec |
| 403 | Forbidden | Others | Spec |

**Error Response Examples**

No implemented error structure exists for this route (it returns the generic 404 `NOT_FOUND` from `notFoundHandler`). The specification fixes only the messages quoted in Business Rules.

```json
{ "data": null, "error": { "code": "NOT_FOUND", "message": "No route for <METHOD> <path>" } }
```

**Business Rules**

- Encrypted fields hold only a reference and last 4. Only one open request per section/document.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | — | None | Missing |
| Route | — | None | Missing |
| Database | apps/mera-driver-api/prisma/schema.prisma | `driver_change_requests`, `driver_change_request_items` missing | Missing |

**Implementation Gap**

- Missing.

---

<a id="ad-047"></a>
#### AD-047 — Change-request queues

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-047 |
| Feature | F11 Profile change requests |
| HTTP Method | GET |
| Endpoint (specification) | `/change-requests?queue=minor\|kyc` |
| Endpoint (implemented) | **None at this path** |
| Purpose | Reviewer queues. |
| Authentication | Required |
| Authorization | `driver.change_request.decide_minor` (DEO, Admin, SA) / `decide_kyc` (KYC, Admin, SA) |
| Content-Type | application/json |
| Implementation Status | **Not Implemented** |
| Audience class | DEO (minor), KYC Validator (kyc), Admin, Super Admin |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| queue (query) | enum | Yes | `minor` \| `kyc` | Queue selector |

**Request Payload**

No request body.

**Success Response**

Wire schema not defined by the spec; the response must follow the data table of the feature spec §4.

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Queue | Spec |
| 403 | Forbidden | Wrong queue for role | Spec |

**Error Response Examples**

No implemented error structure exists for this route (it returns the generic 404 `NOT_FOUND` from `notFoundHandler`). The specification fixes only the messages quoted in Business Rules.

```json
{ "data": null, "error": { "code": "NOT_FOUND", "message": "No route for <METHOD> <path>" } }
```

**Business Rules**

- KYC request goes to the driver's last validator (or KYC queue if inactive).

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | — | No `change-request-queue` page; KYC page lacks change-request tab | Missing |
| Route | — | None | Missing |

**Implementation Gap**

- Missing.

---

<a id="ad-048"></a>
#### AD-048 — Accept or reject a change request

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-048 |
| Feature | F11 Profile change requests |
| HTTP Method | POST |
| Endpoint (specification) | `/change-requests/:changeRequestId/decision` |
| Endpoint (implemented) | **None at this path** |
| Purpose | Decide; accept applies the change in one transaction with audit and history. |
| Authentication | Required |
| Authorization | Per type; never the requester |
| Content-Type | application/json |
| Implementation Status | **Not Implemented** |
| Audience class | DEO / KYC Validator / Admin / Super Admin |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| changeRequestId (path) | UUID | Yes | Request | — |

**Request Payload**

Wire schema not defined.

| Field | Data Type | Required | Validation | Description |
|---|---|---|---|---|
| decision | enum | Yes | accept \| reject | Inferred |
| reason | string | On reject | required | "Add a reason for rejecting this change." |

**Success Response**

Wire schema not defined by the spec; the response must follow the data table of the feature spec §4.

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Decided | Spec |
| 403 | Forbidden | "You can't review a change you made." | Spec |
| 409 | Conflict | "The driver's details changed after this request. Reload to review again." / "This change was already reviewed." | Spec |
| 422 | Validation Error | Reject without reason | Spec |

**Error Response Examples**

No implemented error structure exists for this route (it returns the generic 404 `NOT_FOUND` from `notFoundHandler`). The specification fixes only the messages quoted in Business Rules.

```json
{ "data": null, "error": { "code": "NOT_FOUND", "message": "No route for <METHOD> <path>" } }
```

**Business Rules**

- Maker-checker; approved data stays live until accepted; driver and requester notified.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | — | None | Missing |
| Route | — | None | Missing |

**Implementation Gap**

- Missing.

---

<a id="ad-049"></a>
#### AD-049 — Withdraw a change request

**Basic Information**

| Property | Details |
|---|---|
| API ID | AD-049 |
| Feature | F11 Profile change requests |
| HTTP Method | POST |
| Endpoint (specification) | `/change-requests/:changeRequestId/withdraw` |
| Endpoint (implemented) | **None at this path** |
| Purpose | Withdraw a pending request. |
| Authentication | Required |
| Authorization | Whoever raised it |
| Content-Type | application/json |
| Implementation Status | **Not Implemented** |
| Audience class | Requester (Driver own) |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| changeRequestId (path) | UUID | Yes | Request | — |

**Request Payload**

No request body.

**Success Response**

Wire schema not defined by the spec; the response must follow the data table of the feature spec §4.

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Withdrawn | Spec |
| 409 | Conflict | Already decided | Spec |
| 403 | Forbidden | Not the requester | Spec |

**Error Response Examples**

No implemented error structure exists for this route (it returns the generic 404 `NOT_FOUND` from `notFoundHandler`). The specification fixes only the messages quoted in Business Rules.

```json
{ "data": null, "error": { "code": "NOT_FOUND", "message": "No route for <METHOD> <path>" } }
```

**Business Rules**

- Only while `pending`.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | — | None | Missing |
| Route | — | None | Missing |

**Implementation Gap**

- Missing.

---

### 4.12 Additional implemented APIs (not in the specs)

<a id="ax-01"></a>
#### AX-01 — Public driver-type options

**Basic Information**

| Property | Details |
|---|---|
| API ID | AX-01 |
| Feature | Additional (not in Add a Driver specs) |
| HTTP Method | GET |
| Endpoint (specification) | — (not in the specification: additional implementation) |
| Endpoint (implemented) | `/drivers/application-options` |
| Purpose | Active Driver Types for the public "Become a Driver" form. |
| Authentication | Not Required |
| Authorization | Public |
| Content-Type | application/json |
| Implementation Status | **Additional Implementation** |
| Audience class | Public API (rate limited 30/min per IP) |

**Request Parameters**

None (no path, query or custom header parameters beyond the bearer token).

**Request Payload**

No request body.

**Success Response**

```json
{ "data": [ { "id": "uuid", "label": "Car Driver" } ], "error": null }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Active `driver-types` master items | Impl |
| 429 | Too Many Requests | `RATE_LIMITED` + `Retry-After` | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "RATE_LIMITED", "message": "Too many requests. Please wait a minute." } }
```

**Business Rules**

- Only `MasterListItem(category=driver-types, status=Active)` with a non-empty label.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | apps/mera-driver/src/app/shared/driver-application/driver-application.ts | `ngOnInit()` GET `application-options` | Implemented |
| Route | apps/mera-driver-api/src/routes/drivers.routes.ts | line 40 | Implemented |
| Service | apps/mera-driver-api/src/services/driver-application.service.ts | `driverApplicationOptions()` | Implemented |

**Implementation Gap**

- Outside the specs: spec journey is OTP sign-up → "Create application" (driver-sign-in/driver-dashboard pages, not yet specified). Clarify whether this public lead form stays as the online entry point.

---

<a id="ax-02"></a>
#### AX-02 — Public driver application (lead form)

**Basic Information**

| Property | Details |
|---|---|
| API ID | AX-02 |
| Feature | Additional (not in Add a Driver specs) |
| HTTP Method | POST |
| Endpoint (specification) | — (not in the specification: additional implementation) |
| Endpoint (implemented) | `/drivers/applications` |
| Purpose | Creates an incomplete `Driver` stub (source "website") from name + phone + driver type; no login, payment or approval is created. |
| Authentication | Not Required |
| Authorization | Public |
| Content-Type | application/json |
| Implementation Status | **Additional Implementation** |
| Audience class | Public API (rate limited 10/min per IP) |

**Request Parameters**

None (no path, query or custom header parameters beyond the bearer token).

**Request Payload**

`DriverApplicationSchema` is `.strict()` (unknown keys → 422).

```json
{ "fullName": "Ravi Kumar", "phone": "9876543210", "driverTypeId": "uuid" }
```

| Field | Data Type | Required | Validation | Description |
|---|---|---|---|---|
| fullName | string | Yes | trim 2–150, must contain a letter | Split into first/last name |
| phone | string | Yes | normalised to `+91[6-9]\d{9}` | Indian mobile |
| driverTypeId | uuid | Yes | active `driver-types` master | Driver type |

**Success Response**

```json
{ "data": { "message": "Aapki driver application submit ho gayi hai. Hamari team review karke aapka login activate karegi." }, "error": null }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 201 | Created | Stub driver created | Impl |
| 409 | Conflict | `APPLICATION_ALREADY_EXISTS` (phone already on a Driver or User) | Impl |
| 422 | Validation Error | `VALIDATION_ERROR`, `DRIVER_TYPE_INVALID` | Impl |
| 429 | Too Many Requests | `RATE_LIMITED` | Impl |
| 503 | Service Unavailable | `APPLICATION_CONFIG_MISSING` (no active "website" source type) | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "APPLICATION_ALREADY_EXISTS", "message": "Is phone number par application ya account pehle se maujood hai. Hamari team se sampark karein." } }
```

**Business Rules**

- Phone uniqueness enforced here with a transactional advisory lock (the only duplicate guard in the codebase).
- Message copy is Hinglish, hard-coded.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | apps/mera-driver/src/app/shared/driver-application/driver-application.ts | `submit()` → POST `applications` (route `/become-driver`, header modal) | Implemented |
| Route | apps/mera-driver-api/src/routes/drivers.routes.ts | line 41 | Implemented |
| Service | apps/mera-driver-api/src/services/driver-application.service.ts | `submitDriverApplication()` | Implemented |
| Database | apps/mera-driver-api/prisma/schema.prisma | `Driver` (createdByUserId null) | Implemented |

**Implementation Gap**

- Not in specs; does not match the spec online journey (OTP sign-up, 3 tabs, consent, fee, submit). No DEO intake queue exists, so these stubs are worked from the admin Drivers registry.

---

<a id="ax-03"></a>
#### AX-03 — Driver registry search / list

**Basic Information**

| Property | Details |
|---|---|
| API ID | AX-03 |
| Feature | Additional (not in Add a Driver specs) |
| HTTP Method | GET |
| Endpoint (specification) | — (not in the specification: additional implementation) |
| Endpoint (implemented) | `/drivers/search (and legacy `GET /drivers`, same handler)` |
| Purpose | Paged, filtered driver registry (KYC state, fee, licence, login-link filters). |
| Authentication | Required |
| Authorization | `drivers:view`; vendor/sales/data_operator limited to drivers they created (`driverOwnerScope`) |
| Content-Type | application/json |
| Implementation Status | **Additional Implementation** |
| Audience class | Admin / staff API |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| view | enum | No | `all\|users\|review\|ready` (default all) | Registry tab |
| page / pageSize | int | No | page ≥ 1; pageSize 1–100 (default 25) | Paging |
| search | string | No | ≤ 200 | Free text |
| city, state, sourceType, driverType, status | string | No | — | Filters |
| accountStatus | enum | No | Active\|Inactive\|Suspended | Filter |
| login | enum | No | linked\|unlinked | Filter |
| fee | enum | No | Unpaid\|Partial\|No fee required\|Pending\|Paid\|Failed\|Waived\|Refunded | Fee filter |
| eligibility / profile / documents / licence | enum | No | ready\|blocked / incomplete / missing / Manual approved\|Expired / invalid\|Not checked | Filters |

**Request Payload**

No request body.

**Success Response**

Rows plus `meta` (total, page, pageSize, summary counts). Sort/direction handled in `driver-list.service`.

```json
{ "data": [ { "id": "uuid", "firstName": "…", "status": "Non-Verified", "accountStatus": "Active", "feeStatus": "Unpaid" } ], "error": null, "meta": { "total": 120, "page": 1, "pageSize": 25 } }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Page | Impl |
| 422 | Validation Error | Query rejected by `DriverListQuery` | Impl |
| 401 | Unauthorized | Missing/invalid bearer token (`authenticate`; `requirePermission` also returns 401 `UNAUTHORIZED`) | Impl |
| 403 | Forbidden | Caller lacks the permission key (`FORBIDDEN`, "Missing permission <menu>:<action>") | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "FORBIDDEN", "message": "Missing permission drivers:edit" } }
```

**Business Rules**

- Driver Details view hides rows outside the creator scope.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | apps/mera-driver/src/app/core/drivers/drivers-api.service.ts | `listPage()` / `list()` | Implemented |
| Frontend page | apps/mera-driver/src/app/pages/account/drivers/drivers.ts | Drivers registry | Implemented |
| Route | apps/mera-driver-api/src/routes/drivers.routes.ts | lines 63 and 103 | Implemented |
| Service | apps/mera-driver-api/src/services/driver-list.service.ts | `searchDrivers()` / `DriverListQuery` | Implemented |

**Implementation Gap**

- Not specified (spec says "intake queue"/dashboards but no registry API). No `pending/submitted/under_review` filters.

---

<a id="ax-04"></a>
#### AX-04 — Delete a driver

**Basic Information**

| Property | Details |
|---|---|
| API ID | AX-04 |
| Feature | Additional (not in Add a Driver specs) |
| HTTP Method | DELETE |
| Endpoint (specification) | — (not in the specification: additional implementation) |
| Endpoint (implemented) | `/drivers/:id` |
| Purpose | Hard-delete a driver record. |
| Authentication | Required |
| Authorization | `drivers:delete` — not in any seeded baseline, so effectively `super_admin` only. Spec: Admin ✅ delete; DEO/S&M ❌. |
| Content-Type | application/json |
| Implementation Status | **Additional Implementation** |
| Audience class | Super Admin API |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| :id (path) | UUID | Yes | Driver | — |

**Request Payload**

No request body.

**Success Response**

```json
{ "data": { "id": "uuid" }, "error": null }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Deleted + audit `driver.delete` | Impl |
| 404 | Not Found | `NOT_FOUND` | Impl |
| 401 | Unauthorized | Missing/invalid bearer token (`authenticate`; `requirePermission` also returns 401 `UNAUTHORIZED`) | Impl |
| 403 | Forbidden | Caller lacks the permission key (`FORBIDDEN`, "Missing permission <menu>:<action>") | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "FORBIDDEN", "message": "Missing permission drivers:edit" } }
```

**Business Rules**

- Spec: deactivation/suspension keeps data; "Delete" for Admin only. Admin currently lacks the grant.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | apps/mera-driver/src/app/core/drivers/drivers-api.service.ts | `delete()` line 431 | Implemented |
| Route | apps/mera-driver-api/src/routes/drivers.routes.ts | line 187 (no `requireDriverOwnership`) | Implemented |
| Service | apps/mera-driver-api/src/services/driver.service.ts | `deleteDriver()` line 235 | Implemented |

**Implementation Gap**

- Permission mismatch with spec (Admin should delete); `requireDriverOwnership` not applied.

---

<a id="ax-05"></a>
#### AX-05 — Link a driver to a login user

**Basic Information**

| Property | Details |
|---|---|
| API ID | AX-05 |
| Feature | Additional (not in Add a Driver specs) |
| HTTP Method | PATCH |
| Endpoint (specification) | — (not in the specification: additional implementation) |
| Endpoint (implemented) | `/drivers/:id/link-user` |
| Purpose | Grants portal login by linking an existing `User` (auto-assigns role `driver`). |
| Authentication | Required |
| Authorization | `drivers:assign` + ownership |
| Content-Type | application/json |
| Implementation Status | **Additional Implementation** |
| Audience class | Admin API |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| :id (path) | UUID | Yes | Driver | — |

**Request Payload**

```json
{ "userId": "uuid" }
```

| Field | Data Type | Required | Validation | Description |
|---|---|---|---|---|
| userId | uuid | Yes | must exist | User to link |

**Success Response**

```json
{ "data": { "id": "uuid", "userId": "uuid" }, "error": null }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Linked + audit `driver.link` | Impl |
| 404 | Not Found | User/driver | Impl |
| 409 | Conflict | User already linked (`CONFLICT`) | Impl |
| 422 | Validation Error | Body | Impl |
| 401 | Unauthorized | Missing/invalid bearer token (`authenticate`; `requirePermission` also returns 401 `UNAUTHORIZED`) | Impl |
| 403 | Forbidden | Caller lacks the permission key (`FORBIDDEN`, "Missing permission <menu>:<action>") | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "FORBIDDEN", "message": "Missing permission drivers:edit" } }
```

**Business Rules**

- driver-activation v1.1.0: "No credential step. Pending and suspended drivers keep dashboard sign-in" — this manual link/credential step is a legacy workflow.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Route | apps/mera-driver-api/src/routes/drivers.routes.ts | line 262 | Implemented |
| Service | apps/mera-driver-api/src/services/driver.service.ts | `linkDriverToUser()` line 311 | Implemented |
| Validation | apps/mera-driver-api/src/schemas/business.schema.ts | `LinkDriverToUserSchema` | Implemented |

**Implementation Gap**

- Conflicts with the spec decision to remove the credential/login-activation step; decide to keep, gate behind approval, or retire.

---

<a id="ax-06"></a>
#### AX-06 — Unlink a driver from its login user

**Basic Information**

| Property | Details |
|---|---|
| API ID | AX-06 |
| Feature | Additional (not in Add a Driver specs) |
| HTTP Method | PATCH |
| Endpoint (specification) | — (not in the specification: additional implementation) |
| Endpoint (implemented) | `/drivers/:id/unlink-user` |
| Purpose | Removes portal access link (role not removed). |
| Authentication | Required |
| Authorization | `drivers:assign` + ownership |
| Content-Type | application/json |
| Implementation Status | **Additional Implementation** |
| Audience class | Admin API |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| :id (path) | UUID | Yes | Driver | — |

**Request Payload**

No request body.

**Success Response**

```json
{ "data": { "id": "uuid", "userId": null }, "error": null }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Unlinked + audit `driver.unlink` | Impl |
| 404 | Not Found | — | Impl |
| 401 | Unauthorized | Missing/invalid bearer token (`authenticate`; `requirePermission` also returns 401 `UNAUTHORIZED`) | Impl |
| 403 | Forbidden | Caller lacks the permission key (`FORBIDDEN`, "Missing permission <menu>:<action>") | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "FORBIDDEN", "message": "Missing permission drivers:edit" } }
```

**Business Rules**

- Same legacy-credential-step caveat as AX-05.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Route | apps/mera-driver-api/src/routes/drivers.routes.ts | line 285 | Implemented |
| Service | apps/mera-driver-api/src/services/driver.service.ts | `unlinkDriverFromUser()` line 356 | Implemented |

**Implementation Gap**

- As AX-05.

---

<a id="ax-07"></a>
#### AX-07 — Create & link a driver login (one click)

**Basic Information**

| Property | Details |
|---|---|
| API ID | AX-07 |
| Feature | Additional (not in Add a Driver specs) |
| HTTP Method | POST |
| Endpoint (specification) | — (not in the specification: additional implementation) |
| Endpoint (implemented) | `/drivers/:id/create-user` |
| Purpose | Creates a `User` from the driver's phone/email, assigns role `driver`, links it. |
| Authentication | Required |
| Authorization | `drivers:assign` + ownership |
| Content-Type | application/json |
| Implementation Status | **Additional Implementation** |
| Audience class | Admin API |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| :id (path) | UUID | Yes | Driver | — |

**Request Payload**

No request body.

**Success Response**

```json
{ "data": { "id": "uuid", "userId": "uuid" }, "error": null }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 201 | Created | User created + audit `driver.user.create` | Impl |
| 409 | Conflict | `ALREADY_LINKED`, `CONTACT_CONFLICT` | Impl |
| 422 | Validation Error | Neither phone nor email on the driver | Impl |
| 401 | Unauthorized | Missing/invalid bearer token (`authenticate`; `requirePermission` also returns 401 `UNAUTHORIZED`) | Impl |
| 403 | Forbidden | Caller lacks the permission key (`FORBIDDEN`, "Missing permission <menu>:<action>") | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "FORBIDDEN", "message": "Missing permission drivers:edit" } }
```

**Business Rules**

- No eligibility gate (KYC approved/fee paid) — any `drivers:assign` holder can activate a login at any stage; spec requires activation only when eligible, by explicit Admin action (driver-activation §2).

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Route | apps/mera-driver-api/src/routes/drivers.routes.ts | line 304 | Implemented |
| Service | apps/mera-driver-api/src/services/driver.service.ts | `createAndLinkDriverUser()` line 370 | Implemented |
| Frontend | apps/mera-driver/src/app/pages/account/drivers/drivers.ts | "Create login" action | Implemented |

**Implementation Gap**

- Conflicts with spec activation rules; not covered by the spec.

---

<a id="ax-08"></a>
#### AX-08 — Read current KYC assignment

**Basic Information**

| Property | Details |
|---|---|
| API ID | AX-08 |
| Feature | Additional (not in Add a Driver specs) |
| HTTP Method | GET |
| Endpoint (specification) | — (not in the specification: additional implementation) |
| Endpoint (implemented) | `/drivers/:id/assignment` |
| Purpose | Small projection for the assign dialog. |
| Authentication | Required |
| Authorization | `drivers:assign` + ownership |
| Content-Type | application/json |
| Implementation Status | **Additional Implementation** |
| Audience class | Admin API |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| :id (path) | UUID | Yes | Driver | — |

**Request Payload**

No request body.

**Success Response**

```json
{ "data": { "id": "uuid", "firstName": "…", "lastName": "…", "phone": "…", "assignedVerifierId": null, "assignedVerifier": null, "documents": [] }, "error": null }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Projection (no-store) | Impl |
| 404 | Not Found | — | Impl |
| 401 | Unauthorized | Missing/invalid bearer token (`authenticate`; `requirePermission` also returns 401 `UNAUTHORIZED`) | Impl |
| 403 | Forbidden | Caller lacks the permission key (`FORBIDDEN`, "Missing permission <menu>:<action>") | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "FORBIDDEN", "message": "Missing permission drivers:edit" } }
```

**Business Rules**

- Returns full phone to the caller.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Route | apps/mera-driver-api/src/routes/drivers.routes.ts | line 59 | Implemented |
| Frontend | apps/mera-driver/src/app/core/drivers/drivers-api.service.ts | `get(id)` (assignment) line 396 | Implemented |

**Implementation Gap**

- Spec has no equivalent; part of AD-025 flow.

---

<a id="ax-09"></a>
#### AX-09 — KYC verifier queue

**Basic Information**

| Property | Details |
|---|---|
| API ID | AX-09 |
| Feature | Additional (not in Add a Driver specs) |
| HTTP Method | GET |
| Endpoint (specification) | — (not in the specification: additional implementation) |
| Endpoint (implemented) | `/drivers/assigned-to-me` |
| Purpose | The caller's assigned drivers (admins with `drivers:assign` see the full queue). |
| Authentication | Required |
| Authorization | `kyc-assignments:view` |
| Content-Type | application/json |
| Implementation Status | **Additional Implementation** |
| Audience class | KYC verifier / Admin API (page `kyc-assignments`) |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| page, pageSize | int | No | page ≥ 1, pageSize 1–100 (25) | Paging |
| search | string | No | ≤ 150 | Text |
| sort, direction | string, asc\|desc | No | sort ≤ 50 | Sort |
| state | enum | No | `Unassigned\|Assigned\|Issues Raised\|Completed` | Queue state |

**Request Payload**

No request body.

**Success Response**

```json
{ "data": [ { "id": "uuid", "firstName": "…" } ], "error": null, "meta": { "total": 3, "page": 1, "pageSize": 25, "counts": {} } }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Queue | Impl |
| 422 | Validation Error | Query (`ZodError` surfaced by the handler) | Impl |
| 401 | Unauthorized | Missing/invalid bearer token (`authenticate`; `requirePermission` also returns 401 `UNAUTHORIZED`) | Impl |
| 403 | Forbidden | Caller lacks the permission key (`FORBIDDEN`, "Missing permission <menu>:<action>") | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "FORBIDDEN", "message": "Missing permission drivers:edit" } }
```

**Business Rules**

- Row scope = ownership (assigned verifier), not permission.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | apps/mera-driver/src/app/core/drivers/drivers-api.service.ts | `assignmentQueue()` line 473 | Implemented |
| Frontend page | apps/mera-driver/src/app/pages/account/kyc-assignments/kyc-assignments.ts | KYC Assignments | Implemented |
| Route | apps/mera-driver-api/src/routes/drivers.routes.ts | line 349 | Implemented |
| Service | apps/mera-driver-api/src/services/driver.service.ts | `listDriversAssignedTo()` line 429 | Implemented |

**Implementation Gap**

- Spec "kyc-review" page (not yet specified) will need submitted/under_review/changes_requested semantics.

---

<a id="ax-10"></a>
#### AX-10 — Assigned driver detail (KYC)

**Basic Information**

| Property | Details |
|---|---|
| API ID | AX-10 |
| Feature | Additional (not in Add a Driver specs) |
| HTTP Method | GET |
| Endpoint (specification) | — (not in the specification: additional implementation) |
| Endpoint (implemented) | `/drivers/assigned-to-me/:id` |
| Purpose | Driver record for review; non-assigned callers get 404 (no existence leak). |
| Authentication | Required |
| Authorization | `kyc-assignments:view` + assignment (admins: any) |
| Content-Type | application/json |
| Implementation Status | **Additional Implementation** |
| Audience class | KYC verifier / Admin API |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| :id (path) | UUID | Yes | Driver | — |

**Request Payload**

No request body.

**Success Response**

```json
{ "data": { "id": "uuid", "…": "full Driver incl. documents" }, "error": null }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Driver | Impl |
| 404 | Not Found | Not assigned/absent | Impl |
| 401 | Unauthorized | Missing/invalid bearer token (`authenticate`; `requirePermission` also returns 401 `UNAUTHORIZED`) | Impl |
| 403 | Forbidden | Caller lacks the permission key (`FORBIDDEN`, "Missing permission <menu>:<action>") | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "FORBIDDEN", "message": "Missing permission drivers:edit" } }
```

**Business Rules**

- Spec: KYC Validator sees phone/email masked, DOB/ID unmasked. Code returns the full unmasked row.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Route | apps/mera-driver-api/src/routes/drivers.routes.ts | line 362 | Implemented |
| Service | apps/mera-driver-api/src/services/driver.service.ts | `getAssignedDriverById()` line 445 | Implemented |

**Implementation Gap**

- No masking per page §1.1.

---

<a id="ax-11"></a>
#### AX-11 — KYC pill review — staff read

**Basic Information**

| Property | Details |
|---|---|
| API ID | AX-11 |
| Feature | Additional (not in Add a Driver specs) |
| HTTP Method | GET |
| Endpoint (specification) | — (not in the specification: additional implementation) |
| Endpoint (implemented) | `/drivers/:id/pill-review` |
| Purpose | Checklist (items, hashes, Pass/Issue state, approval readiness) for a driver. |
| Authentication | Required |
| Authorization | `drivers:view` + ownership |
| Content-Type | application/json |
| Implementation Status | **Additional Implementation** |
| Audience class | Staff API |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| :id (path) | UUID | Yes | Driver | — |

**Request Payload**

No request body.

**Success Response**

```json
{ "data": { "approval": { "ready": false, "reasons": ["…"] }, "driverId": "uuid", "pills": [ ], "checked": 3, "total": 12, "issues": 1, "history": [ ] }, "error": null }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Review state | Impl |
| 404 | Not Found | — | Impl |
| 401 | Unauthorized | Missing/invalid bearer token (`authenticate`; `requirePermission` also returns 401 `UNAUTHORIZED`) | Impl |
| 403 | Forbidden | Caller lacks the permission key (`FORBIDDEN`, "Missing permission <menu>:<action>") | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "FORBIDDEN", "message": "Missing permission drivers:edit" } }
```

**Business Rules**

- Item hash binds a Pass/Issue to the exact submitted value; a changed value re-opens review.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Route | apps/mera-driver-api/src/routes/drivers.routes.ts | line 98 | Implemented |
| Service | apps/mera-driver-api/src/services/driver-pill.service.ts | `getPillReview()` | Implemented |
| Frontend | apps/mera-driver/src/app/core/drivers/pill-review-api.service.ts | `getStaff()` | Implemented |

**Implementation Gap**

- Spec describes per-item comments (driver text + internal note, ≤ 500 chars, resolved flag); code stores one `reason` per item without internal-note/resolved split.

---

<a id="ax-12"></a>
#### AX-12 — KYC pill review — assigned verifier read

**Basic Information**

| Property | Details |
|---|---|
| API ID | AX-12 |
| Feature | Additional (not in Add a Driver specs) |
| HTTP Method | GET |
| Endpoint (specification) | — (not in the specification: additional implementation) |
| Endpoint (implemented) | `/drivers/assigned-to-me/:id/pill-review` |
| Purpose | Same as AX-11, ownership-scoped to the assignee (admins unscoped). |
| Authentication | Required |
| Authorization | `kyc-assignments:view` |
| Content-Type | application/json |
| Implementation Status | **Additional Implementation** |
| Audience class | KYC verifier / Admin API |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| :id (path) | UUID | Yes | Driver | — |

**Request Payload**

No request body.

**Success Response**

```json
{ "data": { "approval": { }, "pills": [ ] }, "error": null }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | State | Impl |
| 404 | Not Found | Not assigned | Impl |
| 401 | Unauthorized | Missing/invalid bearer token (`authenticate`; `requirePermission` also returns 401 `UNAUTHORIZED`) | Impl |
| 403 | Forbidden | Caller lacks the permission key (`FORBIDDEN`, "Missing permission <menu>:<action>") | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "FORBIDDEN", "message": "Missing permission drivers:edit" } }
```

**Business Rules**

- Same hash rules.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Route | apps/mera-driver-api/src/routes/drivers.routes.ts | line 47 | Implemented |
| Frontend | apps/mera-driver/src/app/core/drivers/pill-review-api.service.ts | `getAssigned()` | Implemented |
| Frontend page | apps/mera-driver/src/app/pages/account/kyc-assignments/pill-review.ts | pill-review page | Implemented |

**Implementation Gap**

- As AX-11.

---

<a id="ax-13"></a>
#### AX-13 — Record a KYC item decision (Pass / Issue)

**Basic Information**

| Property | Details |
|---|---|
| API ID | AX-13 |
| Feature | Additional (not in Add a Driver specs) |
| HTTP Method | PATCH |
| Endpoint (specification) | — (not in the specification: additional implementation) |
| Endpoint (implemented) | `/drivers/:id/pill-review` |
| Purpose | Saves Pass or Issue for one checklist item; on Issue a "KYC changes requested" portal message is created for the driver. |
| Authentication | Required |
| Authorization | `kyc-assignments:edit` + assigned verifier |
| Content-Type | application/json |
| Implementation Status | **Additional Implementation** |
| Audience class | KYC verifier / Admin API |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| :id (path) | UUID | Yes | Driver | — |

**Request Payload**

```json
{ "key": "dlNo", "status": "Issue", "reason": "Number unreadable", "hash": "<64-char sha256 of submitted value>" }
```

| Field | Data Type | Required | Validation | Description |
|---|---|---|---|---|
| key | string | Yes | min 1; must be a checkable item | Item key |
| status | enum | Yes | `Pass` \| `Issue` | Decision |
| reason | string | On Issue | ≤ 2000; blank Issue → 422 `KYC_REASON_REQUIRED` | Exactly what to fix |
| hash | string | Yes | length 64 | Value hash; mismatch → 409 |

**Success Response**

```json
{ "data": { "approval": { }, "pills": [ ], "history": [ ] }, "error": null }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Saved | Impl |
| 409 | Conflict | `KYC_SUBMISSION_CHANGED` | Impl |
| 422 | Validation Error | `KYC_ITEM_INVALID`, `KYC_REASON_REQUIRED`, `VALIDATION_ERROR` | Impl |
| 404 | Not Found | Not the assigned verifier | Impl |
| 401 | Unauthorized | Missing/invalid bearer token (`authenticate`; `requirePermission` also returns 401 `UNAUTHORIZED`) | Impl |
| 403 | Forbidden | Caller lacks the permission key (`FORBIDDEN`, "Missing permission <menu>:<action>") | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "FORBIDDEN", "message": "Missing permission drivers:edit" } }
```

**Business Rules**

- Writes `DriverKycCheck` (current) + `DriverKycDecision` (append-only history).
- This is the nearest equivalent of the spec's `changes_requested` comments, but it does not change a KYC status or notify enrolling staff/Admin.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Route | apps/mera-driver-api/src/routes/drivers.routes.ts | line 50 | Implemented |
| Service | apps/mera-driver-api/src/services/driver-pill.service.ts | `savePillCheck()` line 82 | Implemented |
| Frontend | apps/mera-driver/src/app/core/drivers/pill-review-api.service.ts | `save(id, item, status, reason)` | Implemented |
| Database | apps/mera-driver-api/prisma/schema.prisma | `DriverKycCheck`, `DriverKycDecision` | Implemented |

**Implementation Gap**

- No `changes_requested` status, no resubmission loop, no driver-visible vs internal comment split, no notifications beyond one in-app `PortalMessage`.

---

<a id="ax-14"></a>
#### AX-14 — KYC category checklist update

**Basic Information**

| Property | Details |
|---|---|
| API ID | AX-14 |
| Feature | Additional (not in Add a Driver specs) |
| HTTP Method | PATCH |
| Endpoint (specification) | — (not in the specification: additional implementation) |
| Endpoint (implemented) | `/drivers/:id/kyc-checklist` |
| Purpose | Sets personal/health/education/police category status + notes. |
| Authentication | Required |
| Authorization | `kyc-assignments:edit` + assigned verifier |
| Content-Type | application/json |
| Implementation Status | **Additional Implementation** |
| Audience class | KYC verifier API |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| :id (path) | UUID | Yes | Driver | — |

**Request Payload**

```json
{ "category": "police", "status": "Correction Requested", "notes": "Certificate expired" }
```

| Field | Data Type | Required | Validation | Description |
|---|---|---|---|---|
| category | enum | Yes | `personal\|health\|education\|police` | Category |
| status | enum | Yes | `Verified\|Rejected\|Correction Requested` | Status |
| notes | string | No | — | Notes |

**Success Response**

```json
{ "data": { "id": "uuid", "policeDocsStatus": "Correction Requested", "policeDocsNotes": "…" }, "error": null }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Saved + audit `driver.kyc.checklist_update` | Impl |
| 404 | Not Found | Not assigned | Impl |
| 422 | Validation Error | — | Impl |
| 401 | Unauthorized | Missing/invalid bearer token (`authenticate`; `requirePermission` also returns 401 `UNAUTHORIZED`) | Impl |
| 403 | Forbidden | Caller lacks the permission key (`FORBIDDEN`, "Missing permission <menu>:<action>") | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "FORBIDDEN", "message": "Missing permission drivers:edit" } }
```

**Business Rules**

- Older checklist model kept next to the hash-based pill review.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Route | apps/mera-driver-api/src/routes/drivers.routes.ts | line 371 | Implemented |
| Service | apps/mera-driver-api/src/services/driver.service.ts | `setKycChecklistItem()` line 468 | Implemented |
| Frontend | apps/mera-driver/src/app/core/drivers/drivers-api.service.ts | `setKycChecklistItem()` line ~486 | Implemented |

**Implementation Gap**

- Two parallel review mechanisms (checklist vs pill-review); spec expects one.

---

<a id="ax-15"></a>
#### AX-15 — Final KYC approval

**Basic Information**

| Property | Details |
|---|---|
| API ID | AX-15 |
| Feature | Additional (not in Add a Driver specs) |
| HTTP Method | POST |
| Endpoint (specification) | — (not in the specification: additional implementation) |
| Endpoint (implemented) | `/drivers/:id/kyc-approval` |
| Purpose | Sets `Driver.status = "Verified"` only when every checkable item currently Passes and the licence is current. |
| Authentication | Required |
| Authorization | `drivers:edit` **and** `drivers:assign` + ownership (admin, super_admin). Spec: KYC Validator decides `approved`. |
| Content-Type | application/json |
| Implementation Status | **Additional Implementation** |
| Audience class | Admin API |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| :id (path) | UUID | Yes | Driver | — |

**Request Payload**

Body must be an empty strict object.

```json
{}
```

**Success Response**

```json
{ "data": { "id": "uuid", "status": "Verified" }, "error": null }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Approved + audit `driver.kyc.final_approval` | Impl |
| 422 | Validation Error | `KYC_REVIEW_REQUIRED` with readiness reasons (incomplete onboarding, DL missing/expired, items not Passed) | Impl |
| 401 | Unauthorized | Missing/invalid bearer token (`authenticate`; `requirePermission` also returns 401 `UNAUTHORIZED`) | Impl |
| 403 | Forbidden | Caller lacks the permission key (`FORBIDDEN`, "Missing permission <menu>:<action>") | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "KYC_REVIEW_REQUIRED", "message": "Driving licence expiry is missing, malformed or expired; …", "details": { "ready": false, "reasons": ["…"] } } }
```

**Business Rules**

- Spec: KYC Validator moves `under_review → approved`, then **Admin separately activates** the account. Code: approval is by admin permission holders, and `accountStatus` is already `Active` by default.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Route | apps/mera-driver-api/src/routes/drivers.routes.ts | line 71 | Implemented |
| Service | apps/mera-driver-api/src/services/driver.service.ts | `updateDriver(...,{explicitApproval:true})` / `kycApprovalReadiness()` | Implemented |

**Implementation Gap**

- Approver role differs from spec (validator vs admin); no `approved`/`pending_activation` separation; no notifications; does not require paid fee.

---

<a id="ax-16"></a>
#### AX-16 — Driving-licence verification state (staff)

**Basic Information**

| Property | Details |
|---|---|
| API ID | AX-16 |
| Feature | Additional (not in Add a Driver specs) |
| HTTP Method | GET |
| Endpoint (specification) | — (not in the specification: additional implementation) |
| Endpoint (implemented) | `/drivers/:id/dl-verification` |
| Purpose | DL review/consent state used by inline DL check. |
| Authentication | Required |
| Authorization | `drivers:view` + ownership |
| Content-Type | application/json |
| Implementation Status | **Additional Implementation** |
| Audience class | Staff API |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| :id (path) | UUID | Yes | Driver | — |

**Request Payload**

No request body.

**Success Response**

Shape owned by `dlReviewState()`; not enumerated here.

```json
{ "data": { "…": "DlState (see driver-dl.service dlReviewState)" }, "error": null }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | State (no-store) | Impl |
| 404 | Not Found | — | Impl |
| 401 | Unauthorized | Missing/invalid bearer token (`authenticate`; `requirePermission` also returns 401 `UNAUTHORIZED`) | Impl |
| 403 | Forbidden | Caller lacks the permission key (`FORBIDDEN`, "Missing permission <menu>:<action>") | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "FORBIDDEN", "message": "Missing permission drivers:edit" } }
```

**Business Rules**

- `POST /drivers/:id/dl-verification` and `POST /drivers/me/dl-verification` always return 403 `DL_REVIEW_REQUIRED` (verification only via preflight by the assigned reviewer).

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Route | apps/mera-driver-api/src/routes/drivers.routes.ts | line 43 | Implemented |
| Service | apps/mera-driver-api/src/services/driver-dl.service.ts | `dlReviewState()` | Implemented |
| Frontend | apps/mera-driver/src/app/core/drivers/dl-verification-api.service.ts | `state()` | Implemented |

**Implementation Gap**

- Not in the specs (IDSPay DL verification); spec Aadhaar/DL "Verhoeff/format" checks are separate.

---

<a id="ax-17"></a>
#### AX-17 — Driving-licence verification preflight (IDSPay)

**Basic Information**

| Property | Details |
|---|---|
| API ID | AX-17 |
| Feature | Additional (not in Add a Driver specs) |
| HTTP Method | POST |
| Endpoint (specification) | — (not in the specification: additional implementation) |
| Endpoint (implemented) | `/drivers/:id/dl-verification/preflight` |
| Purpose | Runs the external DL check for the assigned reviewer, then returns the pill review state. |
| Authentication | Required |
| Authorization | `kyc-assignments:edit` |
| Content-Type | application/json |
| Implementation Status | **Additional Implementation** |
| Audience class | KYC verifier / Admin API (rate limited 10/min) |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| :id (path) | UUID | Yes | Driver | — |

**Request Payload**

```json
{ "retry": false }
```

| Field | Data Type | Required | Validation | Description |
|---|---|---|---|---|
| retry | boolean | No (default false) | `.strict()` | Force a retry |

**Success Response**

```json
{ "data": { "approval": { }, "pills": [ ] }, "error": null }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Preflight done | Impl |
| 429 | Too Many Requests | `RATE_LIMITED` | Impl |
| 422 | Validation Error | — | Impl |
| 401 | Unauthorized | Missing/invalid bearer token (`authenticate`; `requirePermission` also returns 401 `UNAUTHORIZED`) | Impl |
| 403 | Forbidden | Caller lacks the permission key (`FORBIDDEN`, "Missing permission <menu>:<action>") | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "FORBIDDEN", "message": "Missing permission drivers:edit" } }
```

**Business Rules**

- External provider: `src/providers/idspay/dl.provider.ts` (runtime credentials **Needs Verification**).

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Route | apps/mera-driver-api/src/routes/drivers.routes.ts | line 45 | Implemented |
| Service | apps/mera-driver-api/src/services/driver-dl.service.ts | `dlVerificationPreflight()` | Implemented |
| Provider | apps/mera-driver-api/src/providers/idspay/dl.provider.ts | IDSPay client + tests | Implemented |

**Implementation Gap**

- Outside the specs.

---

<a id="ax-18"></a>
#### AX-18 — Own KYC pill review

**Basic Information**

| Property | Details |
|---|---|
| API ID | AX-18 |
| Feature | Additional (not in Add a Driver specs) |
| HTTP Method | GET |
| Endpoint (specification) | — (not in the specification: additional implementation) |
| Endpoint (implemented) | `/drivers/me/pill-review` |
| Purpose | Driver sees which items passed or need correction ("Fix this"). |
| Authentication | Required (+ `resolveOwnDriver`) |
| Authorization | Own driver, Active account only |
| Content-Type | application/json |
| Implementation Status | **Additional Implementation** |
| Audience class | Authenticated driver (own record) |

**Request Parameters**

None (no path, query or custom header parameters beyond the bearer token).

**Request Payload**

No request body.

**Success Response**

```json
{ "data": { "approval": { }, "pills": [ ], "history": [ ] }, "error": null }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | State | Impl |
| 403 | Forbidden | `DRIVER_DEACTIVATED`, `PORTAL_ACCESS_DENIED` | Impl |
| 401 | Unauthorized | — | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "FORBIDDEN", "message": "Missing permission drivers:edit" } }
```

**Business Rules**

- Spec: driver sees only driver-visible comments, never internal notes. Code returns the checkable items with `reason` (single field).

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Route | apps/mera-driver-api/src/routes/driverSelf.routes.ts | line 67 | Implemented |
| Frontend | apps/mera-driver/src/app/core/drivers/pill-review-api.service.ts | `getOwn()` | Implemented |
| Frontend page | apps/mera-driver/src/app/pages/driver/kyc/kyc.ts | `/driver/kyc` | Implemented |

**Implementation Gap**

- No internal-note separation to verify (single `reason`).

---

<a id="ax-19"></a>
#### AX-19 — Own DL verification state

**Basic Information**

| Property | Details |
|---|---|
| API ID | AX-19 |
| Feature | Additional (not in Add a Driver specs) |
| HTTP Method | GET |
| Endpoint (specification) | — (not in the specification: additional implementation) |
| Endpoint (implemented) | `/drivers/me/dl-verification` |
| Purpose | DL consent/review state for the driver. |
| Authentication | Required |
| Authorization | Own driver |
| Content-Type | application/json |
| Implementation Status | **Additional Implementation** |
| Audience class | Authenticated driver (own record) |

**Request Parameters**

None (no path, query or custom header parameters beyond the bearer token).

**Request Payload**

No request body.

**Success Response**

```json
{ "data": { "…": "DlState" }, "error": null }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | State | Impl |
| 403 | Forbidden | Inactive/suspended driver, wrong portal | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "FORBIDDEN", "message": "Missing permission drivers:edit" } }
```

**Business Rules**

- As AX-16.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Route | apps/mera-driver-api/src/routes/driverSelf.routes.ts | line 38 | Implemented |

**Implementation Gap**

- Outside the specs.

---

<a id="ax-20"></a>
#### AX-20 — Confirm checkout callback (client-side)

**Basic Information**

| Property | Details |
|---|---|
| API ID | AX-20 |
| Feature | Additional (not in Add a Driver specs) |
| HTTP Method | POST |
| Endpoint (specification) | — (not in the specification: additional implementation) |
| Endpoint (implemented) | `/workflow/payment-confirm` |
| Purpose | After Razorpay checkout, verifies the signature and fetches the payment from Razorpay, then settles it idempotently. |
| Authentication | Required |
| Authorization | Authenticated; intent must belong to the caller (`userId`) |
| Content-Type | application/json |
| Implementation Status | **Additional Implementation** |
| Audience class | Authenticated payer (driver or customer) |

**Request Parameters**

None (no path, query or custom header parameters beyond the bearer token).

**Request Payload**

`.strict()`.

```json
{ "paymentId": "pay_XXXX", "orderId": "order_XXXX", "signature": "<64 hex chars>" }
```

| Field | Data Type | Required | Validation | Description |
|---|---|---|---|---|
| paymentId | string | Yes | `^pay_[A-Za-z0-9]+$` | Razorpay payment id |
| orderId | string | Yes | `^order_[A-Za-z0-9]+$` | Order id |
| signature | string | Yes | `^[a-f0-9]{64}$` | HMAC from checkout |

**Success Response**

```json
{ "data": { "id": "uuid", "reference": "razorpay:pay_XXXX", "kind": "registration_payment", "amountPaise": 50000 }, "error": null }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Settled (or idempotent replay) | Impl |
| 401 | Unauthorized | `PAYMENT_SIGNATURE_INVALID` | Impl |
| 404 | Not Found | No intent for this user/order | Impl |
| 422 | Validation Error | `PAYMENT_UNCONFIRMED`, `PAYMENT_ORDER_MISMATCH` | Impl |
| 502 | Bad Gateway | Provider failures | Impl |
| 503 | Service Unavailable | `PAYMENT_UNCONFIGURED` | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "FORBIDDEN", "message": "Missing permission drivers:edit" } }
```

**Business Rules**

- Spec: "Payment status set by the browser" is forbidden. This route does not trust the browser — it re-verifies the signature and re-reads the payment from Razorpay — but it is a second settlement path next to the webhook (idempotent via the same ledger reference).

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Frontend | apps/mera-driver/src/app/core/drivers/driver-workflow-api.service.ts | `paymentConfirm()` | Implemented |
| Frontend page | apps/mera-driver/src/app/pages/driver/fee/fee.ts | `pay()` handler | Implemented |
| Route | apps/mera-driver-api/src/routes/workflow.routes.ts | line 50 | Implemented |
| Service | apps/mera-driver-api/src/services/payment-provider.service.ts | `confirmPayment()` | Implemented |

**Implementation Gap**

- Not in spec; decide whether the spec-forbidden browser callback is acceptable.

---

<a id="ax-21"></a>
#### AX-21 — Driver overview (fee status, ledger, trips)

**Basic Information**

| Property | Details |
|---|---|
| API ID | AX-21 |
| Feature | Additional (not in Add a Driver specs) |
| HTTP Method | GET |
| Endpoint (specification) | — (not in the specification: additional implementation) |
| Endpoint (implemented) | `/workflow/driver/overview` |
| Purpose | Eligibility/fee state, own ledger movements, trips, offers and pending payout (the fee page reads `fee`, `driver.registrationFeeRequired`, `movements`). |
| Authentication | Required (+ `resolveOwnDriver`) |
| Authorization | Own driver |
| Content-Type | application/json |
| Implementation Status | **Additional Implementation** |
| Audience class | Authenticated driver (own record) |

**Request Parameters**

None (no path, query or custom header parameters beyond the bearer token).

**Request Payload**

No request body.

**Success Response**

```json
{ "data": { "driver": { }, "fee": "Unpaid", "reasons": [ ], "trips": [ ], "offers": [ ], "movements": [ ], "pendingPayoutPaise": 0 }, "error": null }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Overview | Impl |
| 403 | Forbidden | Inactive/wrong portal | Impl |
| 401 | Unauthorized | — | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "FORBIDDEN", "message": "Missing permission drivers:edit" } }
```

**Business Rules**

- Fee status values: Paid, Waived, Refunded, Unpaid, Pending, Failed (+ Partial / No fee required in registration-fee service).

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Route | apps/mera-driver-api/src/routes/workflow.routes.ts | line 61 | Implemented |
| Service | apps/mera-driver-api/src/services/registration-fee.service.ts | `registrationFeeBalance()` | Implemented |
| Frontend | apps/mera-driver/src/app/core/drivers/driver-workflow-api.service.ts | `overview()` | Implemented |

**Implementation Gap**

- Mixes trips/earnings with fee; spec expects a payment status per application with consent and receipt data.

---

<a id="ax-22"></a>
#### AX-22 — Accounts: driver registration-fee record

**Basic Information**

| Property | Details |
|---|---|
| API ID | AX-22 |
| Feature | Additional (not in Add a Driver specs) |
| HTTP Method | GET |
| Endpoint (specification) | — (not in the specification: additional implementation) |
| Endpoint (implemented) | `/workflow/accounts/drivers/:id/fee` |
| Purpose | Fee policy, totals (received, refunded, waived, remaining) and the latest 20 receipts for a driver. |
| Authentication | Required |
| Authorization | `payments.overview:view` + creator scope |
| Content-Type | application/json |
| Implementation Status | **Additional Implementation** |
| Audience class | Accounts / admin API |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| :id (path) | UUID | Yes | Driver | — |

**Request Payload**

No request body.

**Success Response**

```json
{ "data": { "id": "uuid", "registrationFeeRequired": true, "registrationFeePaise": 50000, "fee": "Partial", "receivedPaise": 20000, "refundedPaise": 0, "waivedPaise": 0, "netReceivedPaise": 20000, "remainingPaise": 30000, "receipts": [ ] }, "error": null }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Record (no-store) | Impl |
| 404 | Not Found | `NOT_FOUND` | Impl |
| 401 | Unauthorized | Missing/invalid bearer token (`authenticate`; `requirePermission` also returns 401 `UNAUTHORIZED`) | Impl |
| 403 | Forbidden | Caller lacks the permission key (`FORBIDDEN`, "Missing permission <menu>:<action>") | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "FORBIDDEN", "message": "Missing permission drivers:edit" } }
```

**Business Rules**

- Spec: Support/KYC see payment **status only**, no reference. Code gives `payments.overview:view` holders receipts with references (vendor, company, admin).

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Route | apps/mera-driver-api/src/routes/workflow.routes.ts | line 90 | Implemented |
| Service | apps/mera-driver-api/src/services/registration-fee.service.ts | `registrationFeeRecord()` | Implemented |
| Frontend | apps/mera-driver/src/app/core/drivers/drivers-api.service.ts | `registrationState()` line 468 | Implemented |

**Implementation Gap**

- Supports partial payments (spec forbids partial payments).

---

<a id="ax-23"></a>
#### AX-23 — Accounts: set driver fee policy

**Basic Information**

| Property | Details |
|---|---|
| API ID | AX-23 |
| Feature | Additional (not in Add a Driver specs) |
| HTTP Method | PATCH |
| Endpoint (specification) | — (not in the specification: additional implementation) |
| Endpoint (implemented) | `/workflow/accounts/drivers/:id/fee-policy` |
| Purpose | Sets whether a registration fee is required and how much (paise) per driver. |
| Authentication | Required |
| Authorization | `payments.overview:edit` + creator scope |
| Content-Type | application/json |
| Implementation Status | **Additional Implementation** |
| Audience class | Accounts / admin API |

**Request Parameters**

| Parameter | Type | Required | Description | Validation |
|---|---|---|---|---|
| :id (path) | UUID | Yes | Driver | — |

**Request Payload**

```json
{ "registrationFeeRequired": true, "registrationFeePaise": 50000, "reason": "Standard fee" }
```

| Field | Data Type | Required | Validation | Description |
|---|---|---|---|---|
| registrationFeeRequired | boolean | Yes | — | Fee needed |
| registrationFeePaise | int | Yes | 0–100,000,000; > 0 when required (`FEE_POLICY_INVALID`) | Amount |
| reason | string | Yes | trim 1–2000 | Audit reason |

**Success Response**

```json
{ "data": { "…": "updated fee record" }, "error": null }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Saved | Impl |
| 422 | Validation Error | `FEE_POLICY_INVALID` | Impl |
| 404 | Not Found | — | Impl |
| 401 | Unauthorized | Missing/invalid bearer token (`authenticate`; `requirePermission` also returns 401 `UNAUTHORIZED`) | Impl |
| 403 | Forbidden | Caller lacks the permission key (`FORBIDDEN`, "Missing permission <menu>:<action>") | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "FORBIDDEN", "message": "Missing permission drivers:edit" } }
```

**Business Rules**

- Spec: amount is a single ₹500 server config, never per driver, never edited.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Route | apps/mera-driver-api/src/routes/workflow.routes.ts | line 91 | Implemented |

**Implementation Gap**

- Contradicts spec fee model (global config); this is how the "₹500" must currently be seeded per driver.

---

<a id="ax-24"></a>
#### AX-24 — Driver portal messages (in-app notifications)

**Basic Information**

| Property | Details |
|---|---|
| API ID | AX-24 |
| Feature | Additional (not in Add a Driver specs) |
| HTTP Method | GET |
| Endpoint (specification) | — (not in the specification: additional implementation) |
| Endpoint (implemented) | `/workflow/messages` |
| Purpose | Lists `PortalMessage` rows (e.g. "KYC changes requested", trip notices). |
| Authentication | Required |
| Authorization | Any signed-in user, own rows only |
| Content-Type | application/json |
| Implementation Status | **Additional Implementation** |
| Audience class | Authenticated user (own messages) |

**Request Parameters**

None (no path, query or custom header parameters beyond the bearer token).

**Request Payload**

No request body.

**Success Response**

```json
{ "data": [ { "id": "uuid", "kind": "notification", "subject": "KYC changes requested", "body": "…", "readAt": null, "createdAt": "…" } ], "error": null }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Messages (newest first, unpaged) | Impl |
| 401 | Unauthorized | — | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "FORBIDDEN", "message": "Missing permission drivers:edit" } }
```

**Business Rules**

- This is the **only** notification channel that exists for Add a Driver events; no Email/SMS delivery, DLT, templates, retry or log.

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Route | apps/mera-driver-api/src/routes/workflow.routes.ts | line 66 | Implemented |
| Service | apps/mera-driver-api/src/services/driver-pill.service.ts | `savePillCheck()` creates the message (line ~100) | Implemented |
| Frontend | apps/mera-driver/src/app/pages/driver/notifications/notifications.ts | `DriverNotifications` | Implemented |
| Database | apps/mera-driver-api/prisma/schema.prisma | `PortalMessage` | Implemented |

**Implementation Gap**

- Not the spec's shared notification service (F10); in-app is explicitly "later" in the spec.

---

<a id="ax-25"></a>
#### AX-25 — Request sign-in / sign-up OTP

**Basic Information**

| Property | Details |
|---|---|
| API ID | AX-25 |
| Feature | Additional (not in Add a Driver specs) |
| HTTP Method | POST |
| Endpoint (specification) | — (not in the specification: additional implementation) |
| Endpoint (implemented) | `/auth/otp/request` |
| Purpose | Sends a 6-digit OTP by SMS (phone) or SMTP email for driver sign-in/sign-up. |
| Authentication | Not Required |
| Authorization | Public |
| Content-Type | application/json |
| Implementation Status | **Additional Implementation** |
| Audience class | Public |

**Request Parameters**

None (no path, query or custom header parameters beyond the bearer token).

**Request Payload**

```json
{ "identifier": "+919876543210", "purpose": "login" }
```

| Field | Data Type | Required | Validation | Description |
|---|---|---|---|---|
| identifier | string | Yes | min 3; normalised | Phone or email |
| purpose | enum | No (login) | `login\|signup\|change_phone\|change_email` | Purpose |

**Success Response**

```json
{ "data": { "message": "If the identifier is valid, an OTP has been sent." }, "error": null }
```

**Response Codes**

Basis column: **Spec** = defined by the specification and not implemented; **Impl** = returned by the current code; **Both** = defined and implemented.

| HTTP Status | Meaning | Scenario | Basis |
|---|---|---|---|
| 200 | OK | Always the same message (no enumeration) | Impl |
| 422 | Validation Error | `VALIDATION_ERROR`, `OTP_PURPOSE_RESTRICTED` (identifier starts with `dl-consent:`), delivery failures (`otpDeliveryError`) | Impl |

**Error Response Examples**

Implemented error envelope (`errorHandler.ts`, `validate.ts`); spec-defined messages are quoted where the specification fixes them.

```json
{ "data": null, "error": { "code": "FORBIDDEN", "message": "Missing permission drivers:edit" } }
```

**Business Rules**

- OTP expiry `OTP_EXPIRY_MINUTES` (default 10), attempts `OTP_MAX_ATTEMPTS` (default 5) — spec phone OTP is 5 min / 3 tries / 30 s resend / 5 per hour. `OTP_DEV_LOG=true` logs the code instead of sending (never in production).
- Provider: Connect Express SMS, SMTP email (`src/providers/*`).

**Implementation References**

| Layer | File Path | Function/Method | Status |
|---|---|---|---|
| Route | apps/mera-driver-api/src/routes/auth.routes.ts | line 47 | Implemented |
| Service | apps/mera-driver-api/src/services/otp.service.ts | `requestOtp()` | Implemented |
| Frontend | apps/mera-driver/src/app/pages/sign-in/sign-in.ts | sign-in page | Implemented |
| Database | apps/mera-driver-api/prisma/schema.prisma | `OtpChallenge` | Implemented |

**Implementation Gap**

- No per-phone hourly cap or 30 s resend wait in the service (only generic public rate-limit on some routes — **verify**: `/auth/otp/request` has no `publicRateLimit` in the route).

---

---

<a id="section-5-implementation-status-analysis"></a>
## 5. Implementation Status Analysis

Evidence for each row is in the API's **Implementation References** (§4) and the feature evidence lists (§6.x.G). Test Status refers to tests that **exist and were executed in this analysis** (all passing) — a passing test of the *existing* behaviour does not prove a *spec* requirement.

| Feature | API | Spec Requirement | Frontend Status | Backend Status | Database Status | Test Status | Final Status | Gap |
|---|---|---|---|---|---|---|---|---|
| F01 | [AD-001](#ad-001) | Create draft + duplicate check + idempotency | Partial (admin wizard only) | Partial | Partial (flat `Driver`) | Unit: `driver.service.test.ts`, `registration-form.service.test.ts`; route test partly | **Spec-Code Mismatch** | No duplicate check, no age≥18, no OTP flag, staff only |
| F01 | [AD-002](#ad-002) | Load sections + completion, role masked | Partial | Mismatch (`/:id/details`, `/me`) | Partial | `driver-details.service.test.ts` (6) | **Spec-Code Mismatch** | No `GET /drivers/:id`; no masking |
| F01 | [AD-003](#ad-003) | Section PATCH + `updated_at` 409 + 202 CR | Partial | Mismatch (flat PATCH) | Partial | `driver-onboarding.service.test.ts` (20), `driver.service.test.ts` | **Spec-Code Mismatch** | No sections, 409, 202 |
| F01 | [AD-004](#ad-004) | Driver phone OTP send (5 min/3 tries/30 s/5 per h) | Missing | Missing | Missing (`phone_verified`) | None | **Not Implemented** | Absent |
| F01 | [AD-005](#ad-005) | Verify phone OTP | Missing | Missing | Missing | None | **Not Implemented** | Absent |
| F01 | [AD-006](#ad-006) | Photo upload to R2 | Partial | Mismatch (as document) | Partial | `driver-photo.service.test.ts` (4) | **Spec-Code Mismatch** | No `/photo`, no R2, 10 MB |
| F01 | [AD-007](#ad-007) | IFSC lookup (Razorpay IFSC, cached) | Missing | Missing | n/a | None | **Not Implemented** | Absent |
| F01 | [AD-008](#ad-008) | `GET /lookups/:type` | Partial (`formOptions`) | Mismatch (`/masters/*`) | Partial | `driver-preferences.service.test.ts` (7) | **Spec-Code Mismatch** | Different route, missing categories |
| F02 | [AD-009](#ad-009) | Upload 1–2 files, per-type details, magic-byte check, R2 | Partial | Mismatch | Partial (`DriverDocument`) | `document-type-selection.spec.ts`, `driver.service.test.ts`, `document-history.service.test.ts` | **Spec-Code Mismatch** | Local disk, 10 MB, no MIME check, no issue date/number rules/idempotency |
| F02 | [AD-010](#ad-010) | List with role masking | Implemented | Mismatch | Partial | Route tests (aggregate) | **Spec-Code Mismatch** | No masking/status |
| F02 | [AD-011](#ad-011) | Soft delete + `updated_at` + CR + KYC `pending` | Implemented | Mismatch | Implemented (`archivedAt`) | `document-history.service.test.ts` (17) | **Spec-Code Mismatch** | No stage lock/CR/pending |
| F02 | [AD-012](#ad-012) | 5-minute signed URL + audit | Partial (blob preview) | Mismatch (`/uploads/*`) | Partial | `authorizeDriverUpload.test.ts` (13) | **Spec-Code Mismatch** | No signed URL / audit / Aadhaar image rule |
| F02 | [AD-013](#ad-013) | Document types with required details | Partial | Mismatch | Partial (`MasterListItem`) | None | **Spec-Code Mismatch** | No per-type flags |
| F03 | [AD-014](#ad-014) | `PUT /preferences` (area, PIN, shift, duration, vehicle ≥1, states) | Partial | Mismatch | Partial | `driver-preferences.service.test.ts` (7) | **Spec-Code Mismatch** | No shift/duration/PIN; no endpoint |
| F04 | [AD-015](#ad-015) | Consent before payment (versioned) | Missing | Missing | Missing (`driver_consents`) | None | **Not Implemented** | Absent |
| F04 | [AD-016](#ad-016) | Online order for DRIVER_APPLICATION_FEE (idempotent) | Implemented (driver only) | Mismatch (`/workflow/driver/payment-order`) | Partial (`PaymentIntent`) | `payment-provider.service.test.ts` (16) | **Spec-Code Mismatch** | Driver-only, per-driver amount, no consent gate/idempotency header |
| F04 | [AD-017](#ad-017) | Cash/UPI manual payment by DEO/S&M/Admin | Partial (admin wizard) | Mismatch (`/workflow/accounts/movements`) | Partial (`MoneyMovement`) | `registration-fee.service.test.ts` (2), `registration-form.service.test.ts` (8), `accounts-*.test.ts` | **Spec-Code Mismatch** | DEO/S&M lack grant; no paid/pending guards |
| F04 (also F09 refund events) | [AD-018](#ad-018) | Signed webhook; payment + refund events; idempotent | n/a | Mismatch (path, no refund events) | Partial | `payment-provider.service.test.ts` (signature, idempotent duplicate, failed≠downgrade) | **Spec-Code Mismatch** | Path + refund events |
| F04 | [AD-019](#ad-019) | Admin confirm with reason | Missing | Missing | Missing | None | **Not Implemented** | Absent |
| F05 | [AD-020](#ad-020) | Submit / forward / resubmit + readiness 422 | Missing | Missing | Missing | None | **Not Implemented** | Absent |
| F05 | [AD-021](#ad-021) | Validators dropdown (DEO/S&M/Admin) | Implemented (admin) | Mismatch (`/drivers/eligible-verifiers`) | Implemented | Route tests (aggregate) | **Spec-Code Mismatch** | Path + permission |
| F05 | [AD-022](#ad-022) | Intake queue | Missing | Missing | Missing | None | **Not Implemented** | Absent |
| F05 | [AD-023](#ad-023) | Atomic claim | Missing | Missing | Missing | None | **Not Implemented** | Absent |
| F05 | [AD-024](#ad-024) | Return with comments | Missing | Missing | Partial (KYC check tables) | None | **Not Implemented** | Absent |
| F05 | [AD-025](#ad-025) | Assign/reassign validator | Implemented | Mismatch (`PATCH /assign-verifier`) | Partial (column only) | `drivers.routes.test.ts` (assign-verifier x3), `driver.service.test.ts` | **Spec-Code Mismatch** | Method/path, history, status, notices |
| F05 / F06 | [AD-026](#ad-026) | Append-only status history | Missing | Missing | Missing | None | **Not Implemented** | Absent |
| F06 | [AD-027](#ad-027) | Four account actions + eligibility + 409 + history | Implemented (toggle) | Mismatch (`PATCH /:id/status`) | Partial (`accountStatus`) | `drivers.routes.test.ts` (4 status tests) | **Spec-Code Mismatch** | Vocabulary, eligibility, history, notices |
| F06 | [AD-028](#ad-028) | Sign-in: block deactivated only | Implemented | Mismatch (also blocks Suspended) | Partial | `auth.routes.test.ts` (35) | **Spec-Code Mismatch** | Suspended should get dashboard session |
| F07 | [AD-029](#ad-029) | Outstanding requirements | Missing | Missing | Missing | None | **Not Implemented** | Absent |
| F07 | [AD-030](#ad-030) | Reminder history | Missing | Missing | Missing | None | **Not Implemented** | Absent |
| F07 | [AD-031](#ad-031) | Retry delivery | Missing | Missing | Missing | None | **Not Implemented** | Absent |
| F08 | [AD-032](#ad-032) | Expiry countdown panel | Missing | Missing | Missing | None | **Not Implemented** | Absent |
| F08 | [AD-033](#ad-033) | Expiry events | Missing | Missing | Missing | None | **Not Implemented** | Absent |
| F08 | [AD-034](#ad-034) | Retry expiry notification | Missing | Missing | Missing | None | **Not Implemented** | Absent |
| F09 | [AD-035](#ad-035) | Refund request | Missing | Missing | Missing | None | **Not Implemented** | Absent |
| F09 | [AD-036](#ad-036) | Refund list | Missing | Missing | Missing | None | **Not Implemented** | Absent |
| F09 | [AD-037](#ad-037) | Refund decision | Missing | Missing | Missing | None | **Not Implemented** | Absent |
| F10 | [AD-038](#ad-038) | Notification log | Missing | Missing | Missing | None | **Not Implemented** | Absent |
| F10 | [AD-039](#ad-039) | Notification detail | Missing | Missing | Missing | None | **Not Implemented** | Absent |
| F10 | [AD-040](#ad-040) | Retry notification | Missing | Missing | Missing | None | **Not Implemented** | Absent |
| F10 | [AD-041](#ad-041) | Template list | Missing | Missing | Missing | None | **Not Implemented** | Absent |
| F10 | [AD-042](#ad-042) | Template create | Missing | Missing | Missing | None | **Not Implemented** | Absent |
| F10 | [AD-043](#ad-043) | Template update | Missing | Missing | Missing | None | **Not Implemented** | Absent |
| F10 | [AD-044](#ad-044) | Template preview | Missing | Missing | Missing | None | **Not Implemented** | Absent |
| F10 | [AD-045](#ad-045) | Provider receipt webhook (proposed) | n/a | Missing | Missing | None | **Not Implemented** | Absent |
| F11 | [AD-046](#ad-046) | Driver CR list | Missing | Missing | Missing | None | **Not Implemented** | Absent |
| F11 | [AD-047](#ad-047) | CR queues | Missing | Missing | Missing | None | **Not Implemented** | Absent |
| F11 | [AD-048](#ad-048) | CR decision | Missing | Missing | Missing | None | **Not Implemented** | Absent |
| F11 | [AD-049](#ad-049) | CR withdraw | Missing | Missing | Missing | None | **Not Implemented** | Absent |

**Additional implementations (AX-*)**

| Feature | API | Spec Requirement | Frontend Status | Backend Status | Database Status | Test Status | Final Status | Gap |
|---|---|---|---|---|---|---|---|---|
| AX | [AX-01](#ax-01) | None (not specified) | Implemented | Implemented | n/a | `driver-application.service.test.ts`; FE `driver-application.spec.ts` | **Additional Implementation** | Outside the specs: spec journey is OTP sign-up → "Create application" (driver-sign-in/driver-dashboard pages, not yet specified). Clarify whether this public lead form stays as the online entry point. |
| AX | [AX-02](#ax-02) | None (not specified) | Implemented | Implemented | Implemented | `driver-application.service.test.ts` (14); FE `driver-application.spec.ts` | **Additional Implementation** | Not in specs; does not match the spec online journey (OTP sign-up, 3 tabs, consent, fee, submit). No DEO intake queue exists, so these stubs are worked from the admin Drivers registry. |
| AX | [AX-03](#ax-03) | None (not specified) | Implemented | Implemented | n/a | `driver-list.service.test.ts` (15); FE `drivers.spec.ts` | **Additional Implementation** | Not specified (spec says "intake queue"/dashboards but no registry API). No `pending/submitted/under_review` filters. |
| AX | [AX-04](#ax-04) | None (not specified) | Implemented | Implemented | n/a | None found | **Additional Implementation** | Permission mismatch with spec (Admin should delete); `requireDriverOwnership` not applied. |
| AX | [AX-05](#ax-05) | None (not specified) | n/a | Implemented | n/a | `drivers.routes.test.ts` (4) | **Additional Implementation** | Conflicts with the spec decision to remove the credential/login-activation step; decide to keep, gate behind approval, or retire. |
| AX | [AX-06](#ax-06) | None (not specified) | n/a | Implemented | n/a | `drivers.routes.test.ts` (1) | **Additional Implementation** | As AX-05. |
| AX | [AX-07](#ax-07) | None (not specified) | Implemented | Implemented | n/a | `drivers.routes.test.ts` (4) | **Additional Implementation** | Conflicts with spec activation rules; not covered by the spec. |
| AX | [AX-08](#ax-08) | None (not specified) | Implemented | Implemented | n/a | None found | **Additional Implementation** | Spec has no equivalent; part of AD-025 flow. |
| AX | [AX-09](#ax-09) | None (not specified) | Implemented | Implemented | n/a | `drivers.routes.test.ts` (2) | **Additional Implementation** | Spec "kyc-review" page (not yet specified) will need submitted/under_review/changes_requested semantics. |
| AX | [AX-10](#ax-10) | None (not specified) | n/a | Implemented | n/a | `drivers.routes.test.ts` (2) | **Additional Implementation** | No masking per page §1.1. |
| AX | [AX-11](#ax-11) | None (not specified) | Implemented | Implemented | n/a | `driver-pill.service.test.ts` (8) | **Additional Implementation** | Spec describes per-item comments (driver text + internal note, ≤ 500 chars, resolved flag); code stores one `reason` per item without internal-note/resolved split. |
| AX | [AX-12](#ax-12) | None (not specified) | Implemented | Implemented | n/a | `driver-pill.service.test.ts`; FE `pill-review.spec.ts` | **Additional Implementation** | As AX-11. |
| AX | [AX-13](#ax-13) | None (not specified) | Implemented | Implemented | Implemented | `driver-pill.service.test.ts`, `driver-approval.service.test.ts` (15) | **Additional Implementation** | No `changes_requested` status, no resubmission loop, no driver-visible vs internal comment split, no notifications beyond one in-app `PortalMessage`. |
| AX | [AX-14](#ax-14) | None (not specified) | Implemented | Implemented | n/a | `drivers.routes.test.ts` (2) | **Additional Implementation** | Two parallel review mechanisms (checklist vs pill-review); spec expects one. |
| AX | [AX-15](#ax-15) | None (not specified) | n/a | Implemented | n/a | `drivers.routes.test.ts` (explicit final KYC approval, 3), `driver-approval.service.test.ts` | **Additional Implementation** | Approver role differs from spec (validator vs admin); no `approved`/`pending_activation` separation; no notifications; does not require paid fee. |
| AX | [AX-16](#ax-16) | None (not specified) | Implemented | Implemented | n/a | `driver-dl.service.test.ts`; FE `inline-dl.spec.ts` | **Additional Implementation** | Not in the specs (IDSPay DL verification); spec Aadhaar/DL "Verhoeff/format" checks are separate. |
| AX | [AX-17](#ax-17) | None (not specified) | n/a | Implemented | n/a | `driver-dl.service.test.ts`, `providers/idspay/*.test.ts` (64) | **Additional Implementation** | Outside the specs. |
| AX | [AX-18](#ax-18) | None (not specified) | Implemented | Implemented | n/a | None found | **Additional Implementation** | No internal-note separation to verify (single `reason`). |
| AX | [AX-19](#ax-19) | None (not specified) | n/a | Implemented | n/a | None found | **Additional Implementation** | Outside the specs. |
| AX | [AX-20](#ax-20) | None (not specified) | Implemented | Implemented | n/a | `payment-provider.service.test.ts` (callback signature cases) | **Additional Implementation** | Not in spec; decide whether the spec-forbidden browser callback is acceptable. |
| AX | [AX-21](#ax-21) | None (not specified) | Implemented | Implemented | n/a | `workflow.routes.test.ts` / `workflow.service.test.ts` (aggregate) | **Additional Implementation** | Mixes trips/earnings with fee; spec expects a payment status per application with consent and receipt data. |
| AX | [AX-22](#ax-22) | None (not specified) | Implemented | Implemented | n/a | `registration-fee.service.test.ts` (2) | **Additional Implementation** | Supports partial payments (spec forbids partial payments). |
| AX | [AX-23](#ax-23) | None (not specified) | n/a | Implemented | n/a | None found | **Additional Implementation** | Contradicts spec fee model (global config); this is how the "₹500" must currently be seeded per driver. |
| AX | [AX-24](#ax-24) | None (not specified) | Implemented | Implemented | Implemented | None found | **Additional Implementation** | Not the spec's shared notification service (F10); in-app is explicitly "later" in the spec. |
| AX | [AX-25](#ax-25) | None (not specified) | Implemented | Implemented | Implemented | `auth.routes.test.ts`, `connectExpress.provider.test.ts` (17), `smtp.provider.test.ts` | **Additional Implementation** | No per-phone hourly cap or 30 s resend wait in the service (only generic public rate-limit on some routes — **verify**: `/auth/otp/request` has no `publicRateLimit` in the route). |

---

<a id="section-6-feature-wise-implementation-analysis"></a>
## 6. Feature-wise Implementation Analysis

### 6.1 F01 — Personal Details tab (6 sections)

**A. Specification summary**

- Tab 1 of the form; six sections each with its own Save (Personal, Address, Health, Bank, Education, Employment). First save creates the draft and runs duplicate checks; phone is OTP-verified; photo, languages, emergency contact required.
- Actors: Driver (own), DEO, Sales & Marketing, Admin, Super Admin edit; KYC Validator read only; Support/Customer/Contributor none.
- Rules: partial saves; Documents tab unlocks only when required fields are saved and phone verified; locked fields for DEO/S&M; bank number typed twice, encrypted, masked; every save audit logged; `updated_at` 409; active driver → change request (202).
- Depends on: F11 (change requests), F10 (OTP SMS, open Q29), F02 (tab gating).

**B. Required APIs**

AD-001, AD-002, AD-003, AD-004, AD-005, AD-006, AD-007, AD-008

**C. Frontend implementation**

- Pages: admin `/account/drivers` "Add Driver / Edit Driver" wizard (`apps/mera-driver/src/app/pages/account/drivers/drivers.ts`, 4 tabs: Personal Details [4 pills], Education & Health [2], Documents Details [3], Payment Details [2]); driver portal `/driver/profile` (`apps/mera-driver/src/app/pages/driver/profile/profile.ts`); public `/become-driver` lead form (`apps/mera-driver/src/app/shared/driver-application/driver-application.ts`).
- API integration: `DriversApiService.create/update`, `DriverSelfApiService.savePill/update`, `formOptions()`.
- Validation: pill-level required fields mirror the backend (`PILL_INCOMPLETE`); DL format; no OTP, IFSC, age, duplicate, 409 UI found.
- Missing: routes `/application`, `/drivers/new`, `/drivers/:driverId/edit?tab=` (none exist in `app.routes.ts`); six-section layout; phone OTP step; IFSC auto-fill; unsaved-changes guard messages; Session-storage rules (not verified).

**D. Backend implementation**

- Routes: `POST /drivers`, `PATCH /drivers/:id`, `PATCH /drivers/me`, `PATCH /drivers/me/pill`, `GET /drivers/:id/details`, `GET /drivers/me` (`apps/mera-driver-api/src/routes/drivers.routes.ts`, `apps/mera-driver-api/src/routes/driverSelf.routes.ts`).
- Services: `driver.service.ts` (`createDriver`, `updateDriver` with `FOR UPDATE` row lock, `deriveOnboardingFields`), `driver-onboarding.service.ts` (`saveOwnPill`).
- Validation: `CreateDriverSchema`/`UpdateDriverSchema`/`UpdateOwnDriverSchema` (flat).
- DB: one wide `Driver` model; no section tables; bank account number stored as plain `String`.
- Background jobs/external: none for this feature.

**E. Implementation status**

**Spec-Code Mismatch (a working Personal-Details capture exists, but with a different structure and contract)**

**F. Remaining work**

1. Decide: adopt the 6-section/`:section` contract or amend the spec to the existing 4-tab pill model (needs TL decision).
2. Add duplicate checks (phone, email, DL) — API (`createDriver`/`updateDriver`) and DB unique indexes (migration needed; blocked by "stop and ask" rule in `docs/OPTIMIZE.md` §4.5).
3. Add phone OTP (AD-004/005) with spec limits; `phoneVerified` flag; lock verified phone/email for DEO/S&M.
4. Implement IFSC lookup (AD-007), bank number double-entry + encryption + last-4 masking.
5. Add `updated_at` optimistic concurrency; role masking of DOB/ID/bank (page §1.1).
6. Frontend routes `/application`, `/drivers/new`, `/drivers/:driverId/edit` with tab gating.

**G. Evidence**

Backend: `apps/mera-driver-api/src/routes/drivers.routes.ts` L116 `router.post('/')`, L140 `router.patch('/:id')`; `apps/mera-driver-api/src/services/driver.service.ts` `createDriver` L157, `updateDriver` L184; `apps/mera-driver-api/src/schemas/business.schema.ts` `CreateDriverSchema` L62; `apps/mera-driver-api/prisma/schema.prisma` `model Driver`. Frontend: `apps/mera-driver/src/app/core/drivers/drivers-api.service.ts` `create` (L417), `update` (L427); `apps/mera-driver/src/app/pages/account/drivers/drivers.ts`.

### 6.2 F02 — Documents tab

**A. Specification summary**

- Tab 2: pick a grouped document type, enter number/issue/expiry per type, add 1–2 files; checklist of required items; table of all records; Preferences unlocks when DL + police + 1 of Aadhaar/Voter/Passport exist.
- Actors: Driver, DEO, S&M, Admin, Super Admin upload; KYC Validator view; Aadhaar visibility by role.
- Rules: real file-type check, ≤ 5 MB, PDF/JPG/PNG/GIF; private R2 + 5-minute signed URLs; soft delete; locked in `submitted`/`under_review`; one active doc per single-use type; active driver → KYC change request.
- Depends on: F01 (completion), F05 (locks), F08 (expiry dates), F07 (required set), F11.

**B. Required APIs**

AD-009, AD-010, AD-011, AD-012, AD-013

**C. Frontend implementation**

- Pages: driver `/driver/documents` (`apps/mera-driver/src/app/pages/driver/documents/documents.ts`), admin driver edit wizard "Documents Details" pills, KYC `pill-review` viewer.
- API integration: `uploadDocument`, `listDocuments`, `deleteDocument` (both services); blob preview via `PillReviewApi.preview`.
- Spec: `document-type-selection.ts` helper + spec exists (grouped selection).
- Missing: required-set checklist and Preferences gate, 1–2 file (front/back) upload, camera capture (not verified), per-type detail inputs (number/issue/expiry), progress bar/Retry/60 s timeout (not verified), "Removed" filter table.

**D. Backend implementation**

- Routes: `POST/GET/DELETE /drivers/:id/documents[/:docId]`, same under `/drivers/me/documents`, `GET /uploads/*`.
- Services: `driver.service.ts` `addDriverDocument` (replacement/versioning), `listDriverDocuments`, `deleteDriverDocument`; storage `lib/upload.ts` (multer disk).
- Validation: `CreateDriverDocumentSchema` (category/type/typeKey/replaceDocumentId/regNo/expiresAt).
- DB: `DriverDocument` (version, archivedAt). No `driver_document_files`, no Aadhaar store, no document status.

**E. Implementation status**

**Spec-Code Mismatch**

**F. Remaining work**

1. Move storage to private Cloudflare R2 with signed URLs (needs R2 config and env — not present in `.env.example`).
2. Add file-type sniffing (magic bytes), 5 MB limit, allowed types; 2 files per document; per-type number/date validators; Aadhaar encrypted store (legal review Q12).
3. Add document status (`uploaded/under_review/approved/unapproved/removed`), issue date, name; one-active rule for single-use types only.
4. Stage locks and change-request routing; idempotency key; audit on file view.
5. Frontend: required-set checklist, per-type fields, Preferences gate, camera.

**G. Evidence**

`apps/mera-driver-api/src/routes/drivers.routes.ts` L207–L256; `apps/mera-driver-api/src/routes/driverSelf.routes.ts` L99–L146; `apps/mera-driver-api/src/services/driver.service.ts` L254–L309; `apps/mera-driver-api/src/middleware/authorizeDriverUpload.ts`; `apps/mera-driver-api/src/lib/upload.ts`; `apps/mera-driver-api/prisma/schema.prisma` `model DriverDocument`; `apps/mera-driver/src/app/core/drivers/driver-self-api.service.ts` `uploadDocument`.

### 6.3 F03 — Preferences tab

**A. Specification summary**

- Tab 3: preferred area (city/locality, ≤5 PIN codes), shift, duration, vehicle (≥1, "Other" text), preferred states. One Save for the tab; saved immediately for active drivers (no review).
- Actors: Driver, DEO, Admin, Super Admin edit; S&M draft + flagged only; KYC/Support view.
- Depends on: F01 (Languages/experience come from Personal), F10 (notice to Admin/SA/Support, channel open Q1), F05 (stage locks).

**B. Required APIs**

AD-014 (+ AD-008 lookups)

**C. Frontend implementation**

- Existing: job preference fields live in the Personal tab pill "Account & Lead Info" (`jobType`, `jobChoices`, `workLocation`, `workStates`, `experience`, `driverType`, `avatar`) and "Documents Details" (`vehicleType`, `licenseDetails`).
- Missing: a separate Preferences tab, PIN-code area, shift, duration, "Other vehicle" text, vehicle ≥ 1 validation in UI, read-only mode for S&M after approval.

**D. Backend implementation**

- No `/preferences` route. Saved via pill/PATCH endpoints. `validateDriverPreferences()` resolves master option ids/names and enforces "Other States needs states" and "Same State needs saved state".
- DB columns on `Driver` (`jobType`, `jobChoices[]`, `workLocation`, `workStates[]`, `vehicleType`); no `driver_preferences` tables.

**E. Implementation status**

**Spec-Code Mismatch**

**F. Remaining work**

1. Add `PUT /drivers/:driverId/preferences` and persistence for area/PIN/shift/duration (new tables or columns — schema change needs approval).
2. Seed `shift` and `duration` lookups; enforce ≥ 1 vehicle; "Other" text ≤ 50.
3. Immediate save for active drivers + notification to Admin/SA/Support (depends on F10).
4. Frontend: dedicated Preferences tab + gating from F02.

**G. Evidence**

`apps/mera-driver-api/src/services/driver-preferences.service.ts` `validateDriverPreferences`, `onboardingOptions`; `apps/mera-driver-api/src/services/driver-pill.service.ts` `DRIVER_PILLS` L12; `apps/mera-driver-api/src/schemas/business.schema.ts` `CreateDriverSchema` (jobType…workStates).

### 6.4 F04 — Consent and application fee

**A. Specification summary**

- Submit step: versioned consent (states ₹500 fee, no refund if KYC fails) → fee payment (Razorpay, or staff cash/UPI with reference) → submit/forward unlocked. One confirmed fee per application; payment status only via verified webhook or recorded manual payment.
- Actors: Driver (online), DEO/S&M (offline), Admin/SA (confirm); Support/KYC status only.
- Depends on: F05 (submit gate), F09 (refund), F10 (payment notices), F06 (activation needs fee paid + consent).

**B. Required APIs**

AD-015, AD-016, AD-017, AD-018, AD-019 (+ AX-20 … AX-23 existing helpers)

**C. Frontend implementation**

- Existing pages: driver `/driver/fee` (`apps/mera-driver/src/app/pages/driver/fee/fee.ts`; loads `checkout.razorpay.com`, `paymentOrder()`, `paymentConfirm()`); admin Registration Fees pill and Accounts → Registration Fees (`pages/workflow/accounts`).
- Missing: consent checkbox/step, `tab=submit` summary, staff Razorpay, Admin confirm dialog, "Processing" / "deducted, not confirmed" messages (partial copy on fee page only), pay-button idempotency.

**D. Backend implementation**

- Routes: `POST /workflow/driver/payment-order`, `POST /workflow/payment-confirm`, `POST /payments/provider/webhook`, `POST /workflow/accounts/movements`, `GET /workflow/accounts/drivers/:id/fee`, `PATCH …/fee-policy`.
- Services: `payment-provider.service.ts` (order, confirm, webhook), `accounts.service.ts#recordMovement` (advisory-locked, unique `reference`), `registration-fee.service.ts`.
- DB: `PaymentIntent`, `MoneyMovement`, `Driver.registrationFeeRequired/registrationFeePaise`; no consent table; `PaymentIntent` lacks purpose/method/reference/recorded_by/confirmation columns.
- External: Razorpay Orders API (`https://api.razorpay.com/v1/`), webhook.

**E. Implementation status**

**Partially Implemented (online order + signed webhook + ledger exist; consent, staff payments, admin confirm and several guards missing)**

**F. Remaining work**

1. Implement consent (AD-015) and require it in `createPayment` and `recordMovement`.
2. Align webhook path (or reconfigure Razorpay) and add idempotent event store; handle `refund.*` (F09).
3. Add driver-scoped manual payment route and the `driver.payment.record_manual` / `driver.payment.confirm` permissions; grant DEO/S&M.
4. Server config fee (₹500) instead of per-driver policy, or record the decision to keep per-driver fees.
5. Guards: one confirmed fee, one open online order, manual blocked while online pending; stuck-order reconciliation job.
6. Frontend: submit tab, consent, staff payment dialog, Admin confirm.

**G. Evidence**

`apps/mera-driver-api/src/services/payment-provider.service.ts` `createPayment`, `settleCapturedPayment`, `confirmPayment`, `receiveWebhook`; `apps/mera-driver-api/src/app.ts` webhook mount; `apps/mera-driver-api/src/routes/workflow.routes.ts` L49, L50, L90, L91, L107; `apps/mera-driver-api/src/services/accounts.service.ts` `recordMovement` L75; `apps/mera-driver/src/app/pages/driver/fee/fee.ts`.

### 6.5 F05 — Submit, intake and KYC status tracking

**A. Specification summary**

- Moves an application draft → submitted/under_review via submit (driver) or forward with a chosen validator (staff); online applications go through a DEO intake queue (claim/forward/return); resubmission goes back to the same reviewer; status history; 30-day timeout.
- Actors: Driver, DEO, S&M, Admin, SA; KYC Validator, Support view. New permissions `driver.kyc.forward`, `driver.intake.work`, `driver.kyc.reassign`.
- Depends on: F04 (consent + paid), F01/F02/F03 (completion), F10 (notices), F07/F08 (timers).

**B. Required APIs**

AD-020 … AD-026 (+ AX-08 … AX-19 existing KYC review APIs)

**C. Frontend implementation**

- Existing: admin KYC Assignments queue (`apps/mera-driver/src/app/pages/account/kyc-assignments/kyc-assignments.ts`) and Pill Review (`apps/mera-driver/src/app/pages/account/kyc-assignments/pill-review.ts`), Driver Details (`apps/mera-driver/src/app/pages/account/drivers/driver-details.ts`), driver `/driver/kyc` status page (`apps/mera-driver/src/app/pages/driver/kyc/kyc.ts`).
- Missing: submit tab, forward-with-validator dialog, `application-intake` page, return-with-comments, status timeline, resubmit flow.

**D. Backend implementation**

- Existing: `assign-verifier`, `assigned-to-me`, `pill-review` (hash-bound Pass/Issue), `kyc-checklist`, `kyc-approval`, DL verification (IDSPay).
- DB: `Driver.assignedVerifierId`, `DriverKycCheck`, `DriverKycDecision`; KYC verdict in `Driver.status` strings (Verified/Partially Verified…/Non-Verified…).
- Missing: statuses `draft/submitted/under_review/changes_requested/approved/unapproved/pending`, intake claim columns, `driver_status_history`, assignment history, comments table, 30-day job.

**E. Implementation status**

**Partially Implemented (review/assignment tooling exists under a different model; the submit–intake–status lifecycle does not)**

**F. Remaining work**

1. Define KYC status vocabulary mapping (existing `Driver.status` → spec statuses) — TL decision.
2. Build submit/forward/resubmit endpoint with readiness 422 list; intake queue/claim/return; history table + writes; comments model (reuse `DriverKycDecision`? Q9).
3. Move approval decision to KYC Validator role; separate Admin activation (F06).
4. Notifications per page §1.2 (F10); 30-day timer job.

**G. Evidence**

`apps/mera-driver-api/src/routes/drivers.routes.ts` L56–L61, L328–L392, L71; `apps/mera-driver-api/src/services/driver-pill.service.ts`; `apps/mera-driver-api/src/services/driver.service.ts` `assignVerifier` L411, `listDriversAssignedTo` L429; `apps/mera-driver-api/prisma/schema.prisma` `Driver.assignedVerifierId`, `DriverKycCheck`, `DriverKycDecision`.

### 6.6 F06 — Driver activation (shared account management)

**A. Specification summary**

- Owns account status `pending_activation|active|deactivated|suspended`. Admin/SA act from the profile view with a reason (10–500) and confirmation; system auto-suspends 15 days after a required document expires with no approved replacement. Reactivation always manual.
- Depends on: F05 (KYC approved), F04 (fee paid + consent), F08 (auto-suspend), F10 (notices), F09 (status change never starts a refund).

**B. Required APIs**

AD-027, AD-028, AD-026

**C. Frontend implementation**

- Existing: Drivers registry account-status toggle (`DriversApiService.setAccountStatus`); driver portal blocks login.
- Missing: reason dialog (10–500 chars), four-action UI, status banners for pending/suspended, history timeline.

**D. Backend implementation**

- `PATCH /drivers/:id/status` → `setDriverAccountStatus`; `assertDriverAccountActive` at every sign-in route; `resolveOwnDriver` on every `/drivers/me*` call.
- DB `Driver.accountStatus` (default "Active"); no `account_status_updated_at`.

**E. Implementation status**

**Spec-Code Mismatch**

**F. Remaining work**

1. Rename/extend statuses; default new drivers to `pending_activation`; eligibility check; transition table; reason length; `updatedAt` 409; history row; notifications; session revocation verification; dashboard-only session for suspended.
2. Daily auto-suspension job (JOB-06).

**G. Evidence**

`apps/mera-driver-api/src/routes/drivers.routes.ts` L164; `apps/mera-driver-api/src/services/driver.service.ts` L336, L347; `apps/mera-driver-api/src/schemas/business.schema.ts` `SetDriverStatusSchema` L236; `apps/mera-driver-api/src/lib/resolveOwnDriver.ts`.

### 6.7 F07 — Missing document reminders (shared job)

**A. Specification summary**

- Daily job reminds driver + staff when DL / identity / police is missing, invalid, rejected, expired or needs correction (Email + SMS, first, every 7 days, final 3 days before a deadline). Deadlines: none (draft), 30 days from first submit/forward, 15 days from expiry. Never changes status.
- Depends on: F05 (30-day clock), F08 (expiry), F10 (delivery), F02 (document state).

**B. Required APIs**

AD-029, AD-030, AD-031, JOB-01

**C. Frontend implementation**

- Missing entirely: driver outstanding-documents list, staff tracking panel, retry action.

**D. Backend implementation**

- Missing entirely: job endpoint, requirement service, `document_reminders`, delivery rows. Only analogue: one-shot in-app `PortalMessage` "KYC changes requested" in `savePillCheck`.

**E. Implementation status**

**Not Implemented**

**F. Remaining work**

1. Define "approved and valid" document storage (Q22) first; build requirement service; `document_reminders`; job with `CRON_SECRET`; consolidated messages; endpoints; dashboard list; depends on F10.

**G. Evidence**

Grep for `reminder`, `CRON_SECRET`, `/jobs` across `apps/mera-driver-api/src` returns nothing. `apps/mera-driver-api/src/services/driver-pill.service.ts` L100 (`portalMessage.create`) is the only related code.

### 6.8 F08 — Document expiry and re-KYC (shared job)

**A. Specification summary**

- Daily job watches expiry of approved DL, Passport, police, insurance: 2-month notice; KYC `pending` on the expiry day when a required requirement is uncovered; independent 15-day countdowns with pause/resume; suspend at the first breach; approval never reactivates.
- Depends on: F02 (dates, replacement), F11 (replacement = KYC change request), F06 (suspend/reactivate), F10 (notices), F07 (reminder ownership conflict Q1).

**B. Required APIs**

AD-032, AD-033, AD-034, JOB-02, JOB-06

**C. Frontend implementation**

- Missing: driver dashboard countdown panel; KYC-review expiry context.

**D. Backend implementation**

- Not implemented. Existing: `DriverDocument.expiresAt`, `Driver.dlExpiryDate`/`dlIssueDate` strings; `licence-policy.service.ts#currentLicence` and `driver-readiness-sql.ts` treat an expired DL as "Expired / invalid" for approval and trip eligibility — a read-time check, not monitoring.

**E. Implementation status**

**Not Implemented**

**F. Remaining work**

1. `document_expiry_countdowns`; authoritative date on approval; daily job; pause/resume maths; KYC `pending`; auto-suspension (F06); endpoints; notices; timezone decision (Q11).

**G. Evidence**

`apps/mera-driver-api/src/services/licence-policy.service.ts` `currentLicence`; `apps/mera-driver-api/src/services/driver-readiness-sql.ts` L26–L35; `apps/mera-driver-api/prisma/schema.prisma` `DriverDocument.expiresAt`.

### 6.9 F09 — Application refund (shared)

**A. Specification summary**

- Refund of the ₹500 fee only after a payment problem (duplicate, double deduction, technical failure with deduction) or an authorized cancellation; Admin/SA approve; refund goes through Razorpay to the original method; success only when Razorpay confirms (webhook); never for `unapproved`.
- Depends on: F04 (captured payment), F10 (notices), F06 (status changes never refund), F05 (`unapproved` exclusion).

**B. Required APIs**

AD-035, AD-036, AD-037, AD-018 (refund events), JOB-03

**C. Frontend implementation**

- Missing: refund block on dashboard and profile view.
- Related only: Accounts → Refunds & Adjustments screen (`accounts/refunds-adjustments`) for ledger entries.

**D. Backend implementation**

- Not implemented. Only a manual ledger entry `registration_refund` via `POST /workflow/accounts/movements` with a `REFUND_INVALID` cap ("Refund exceeds settled registration fees"); no Razorpay refund call exists in `payment-provider.service.ts`.

**E. Implementation status**

**Not Implemented**

**F. Remaining work**

1. `payment_refunds`; Razorpay refund API call (idempotency key); webhook events `refund.processed/failed`; request/decision endpoints; daily job (initiate, 5-business-day flag, reconcile); permissions `driver.refund.request/decide`; notices.

**G. Evidence**

`apps/mera-driver-api/src/services/accounts.service.ts` L110–L112; `apps/mera-driver-api/src/services/payment-provider.service.ts` (no refund API).

### 6.10 F10 — KYC notifications (shared service)

**A. Specification summary**

- One shared service queues, sends, retries and logs Email + SMS (English/Hindi, DLT) for all features; Admin screens: Delivery Log and Template Manager; outbox job; optional provider receipts.
- Depends on: every feature that notifies.

**B. Required APIs**

AD-038 … AD-045, JOB-04, INT-01

**C. Frontend implementation**

- Missing: `/notifications/log`, `/notifications/templates`. Existing: driver `/driver/notifications` lists `PortalMessage` rows only.

**D. Backend implementation**

- Not implemented. Provider building blocks exist for OTP: `providers/sms/connectExpress.provider.ts`, `providers/email/smtp.provider.ts` (both tested). No outbox, templates, DLT fields, retries or log.

**E. Implementation status**

**Not Implemented**

**F. Remaining work**

1. `notifications` + `notification_templates` tables; `NotificationService.send()` with idempotency key; templates admin API; outbox worker/job; Hindi fallback; DLT metadata; provider config; decide receipts (Q3), retries (Q7), retention (Q8).

**G. Evidence**

`apps/mera-driver-api/src/providers/sms/connectExpress.provider.ts`; `apps/mera-driver-api/src/providers/email/smtp.provider.ts`; `apps/mera-driver-api/prisma/schema.prisma` `PortalMessage`; `apps/mera-driver/src/app/pages/driver/notifications/notifications.ts`.

### 6.11 F11 — Profile change requests

**A. Specification summary**

- Edits to active/suspended drivers become change requests classified server-side (none / contact / minor / KYC; highest wins); maker-checker; accept applies in one transaction; old data stays live.
- Depends on: F01/F02/F03 (they must return 202), F05 (validator queue), F10 (notices), F08 (replacement of expired documents).

**B. Required APIs**

AD-046 … AD-049

**C. Frontend implementation**

- Missing: change-request mode banner, "Change pending review" badges, `change-request-queue` page, KYC review change-request tab.

**D. Backend implementation**

- Not implemented. Today an edit to an approved driver either overwrites live data or flips `Driver.status` to `Non-Verified` (document add/remove always does; checkable value change does).

**E. Implementation status**

**Not Implemented**

**F. Remaining work**

1. `driver_change_requests`/`_items`; field→type map in config; interception of all save endpoints (202); decision/withdraw endpoints; contact OTP flow; queues; notices; permissions `driver.change_request.*`.

**G. Evidence**

`apps/mera-driver-api/src/services/driver.service.ts` `updateDriver` (L184, status reset on reviewed-value change), `addDriverDocument`/`deleteDriverDocument` (L254, L290 reset status).

---

<a id="section-7-cross-feature-dependencies"></a>
## 7. Cross-Feature Dependencies

| Feature A | Depends On Feature B | Dependency Description | Implementation Status | Gap |
|---|---|---|---|---|
| F05 Submit & KYC status | F04 Consent & fee | Submit/forward enabled only with consent recorded and fee `paid`. | Not Implemented | No consent; no submit endpoint; fee state exists in ledger only. |
| F05 Submit & KYC status | F01/F02/F03 tabs | Tabs complete (required fields, phone verified, required documents, ≥1 vehicle) before submit. | Partially Implemented | Completion exists as `completedSubSteps` pill model; no spec completion rules. |
| F05 KYC approval | F06 Activation | Approval makes the driver eligible; Admin activates separately (`approved` ≠ `active`). | Spec-Code Mismatch | `kyc-approval` sets `status=Verified`; `accountStatus` is already `Active` by default — no `pending_activation` gate. |
| F06 Credential/login creation | F05 KYC approval | Spec v1.1.0 removed the credential step. | Spec-Code Mismatch | `POST /drivers/:id/create-user` and `link-user` remain with no eligibility check. |
| F07 Missing-doc reminders | F02 Documents | Reads approved/valid document state to decide what is outstanding. | Not Implemented | `DriverDocument` has no approval state (Q22). |
| F07 Missing-doc reminders | F05 30-day clock | Deadline = 30 days from first submit/forward, never reset. | Not Implemented | No first-submitted timestamp stored. |
| F08 Document expiry | F02 Documents | Monitoring starts from the validator-approved expiry date. | Not Implemented | Only uploaded `expiresAt`; no authoritative date. |
| F08 Document expiry | F11 Change requests | A replacement for an active/suspended driver is a KYC change request that pauses the countdown. | Not Implemented | Neither feature exists. |
| F08 Document expiry | F06 Activation | First breached deadline suspends the account; approval never reactivates. | Not Implemented | No auto-suspend job; manual `PATCH /:id/status` only. |
| F05 30-day timeout | F09 Refund | `unapproved` incl. 30-day timeout never gives a refund. | Not Implemented | Timeout and refund workflow both missing (ledger refund is a manual admin action). |
| F09 Refund | F04 Payment | Refund only for a captured `DRIVER_APPLICATION_FEE`; uses Razorpay refunds + webhook `refund.*`. | Not Implemented | No Razorpay refund call, no event handling, no `PaymentIntent` refunded amount. |
| F04 Payment | F10 Notifications | Payment success/failure → Driver, Admin, Super Admin (Email + SMS). | Not Implemented | No notification on payment events. |
| F05 KYC decisions | F10 Notifications | Per page §1.2 event-recipient table, one per recipient per event. | Partially Implemented | Only a driver `PortalMessage` on an "Issue" decision. |
| F06 Account status | F10 Notifications | Status change notices to Driver, Admin, SA, KYC, enrolling staff, Support. | Not Implemented | None. |
| F03 Preferences | F01 Driver profile | Languages and experience come from Personal Details, not duplicated in Preferences. | Spec-Code Mismatch | All stored on the one `Driver` row; `experience` edited in the lead pill, salaries still in Documents tab. |
| F03 Preferences | F10 Notifications | Preference change on an active driver notifies Admin/SA/Support. | Not Implemented | None. |
| F10 Notifications | Shared providers | Email/SMS providers via config; DLT. | Partially Implemented | OTP-only SMS/SMTP clients exist; no DLT template/sender handling. |
| F01 Phone OTP | F10 Notifications | Does OTP SMS go through the shared service? (page Q29 open). | Needs decision | Currently direct provider call in `otp.service.ts`. |
| F07 vs F08 | (each other) | Both specs claim the day 0/7/12 expiry reminders (page Q25). | Spec conflict | Resolve ownership before building either job. |

**Ownership clarifications (so the central document does not assign a rule to the wrong feature):**

- The **30-day application timeout** and `unapproved` status belong to **F05** (kyc-status-tracking). F07 only *shows* the 30-day deadline and never changes status.
- The **15-day grace countdown, KYC `pending` on expiry day and the suspension trigger** belong to **F08** (document-expiry); **F06** owns the account-status change itself (and reactivation). Which feature sends the *auto-suspension notice* (F06 vs F08) and the day 0/7/12 reminders (F07 vs F08) is an **open spec conflict** (page Q25, document-expiry Q1/Q3).
- **F10** owns delivery only; each feature owns its events and recipients.
- **Account activation** (F06) is never automatic and is never started by F08 approval of a replacement.
- **Refund** (F09) is never triggered by F05 `unapproved` or F06 suspension/deactivation.

---

<a id="section-8-background-jobs-webhooks-and-external-integrations"></a>
## 8. Background Jobs, Webhooks and External Integrations

### 8.1 Scheduled / background operations

| Operation | Trigger | Related Feature | Implementation File | Current Status | Missing Work |
|---|---|---|---|---|---|
| JOB-01 Missing-document reminders | Daily (`POST /jobs/missing-document-reminders`, `CRON_SECRET`) + events (upload, review, expiry, submit, forward) | F07 | none | Not Implemented | Whole job: requirement detection, cycles (initial, every 7 days, final −3 days), consolidation, idempotency key driver+cycle+requirements+recipient+channel, recheck before send, `CRON_SECRET` 401, timezone (Q6) |
| JOB-02 Document-expiry | Daily (`POST /jobs/document-expiry`) | F08 | none | Not Implemented | 2-month notice, expiry-day KYC `pending`, per-requirement 15-day countdowns with pause/resume, breach → suspend, catch-up-safe, late-run judged by due time |
| JOB-03 Application-refund | Daily (`POST /jobs/application-refund`) | F09 | none | Not Implemented | Initiate approved refunds, flag > 5 business days, reconcile `initiated` against Razorpay |
| JOB-04 Notification outbox | `POST /jobs/notifications` (continuous vs daily: Q10) | F10 | none | Not Implemented | Queue → provider send → retry policy (Q7) → status |
| JOB-05 30-day timeout | Daily system rule | F05 | none | Not Implemented | Needs `firstSubmittedAt`; set `unapproved`, reason "system"; no refund; history row |
| JOB-06 Auto-suspension | Daily system rule | F06 / F08 | none | Not Implemented | Suspend at first breached countdown; skip `deactivated`; no duplicates; history + notices |
| JOB-07 Stuck-payment settle | Recommended | F04 | none | Not Implemented (optional) | Settle `pending` Razorpay orders; define "stuck" (Q5) |
| (existing, unrelated) trip-offer sweep | `setInterval` every 30 s in `main.ts` | Trips | apps/mera-driver-api/src/main.ts | Implemented (not Add a Driver) | Shows the only in-process scheduler; Railway cron / `CRON_SECRET` route pattern does not exist |

There is **no** `CRON_SECRET` environment variable, no `/jobs/*` route and no scheduler library in `apps/mera-driver-api` (grep for `CRON_SECRET`, `/jobs`, `node-cron`, `agenda`, `bull` found none). `.env.example` has no R2, SMS or SMTP keys listed.

### 8.2 Razorpay webhook (WH-01) — actual behaviour

| Aspect | Specification | Implementation (`payment-provider.service.ts`, `app.ts`) |
|---|---|---|
| Endpoint & method | `POST /payments/webhook` | `POST /payments/provider/webhook` (raw body ≤ 256 kb, registered before `express.json()`) |
| Provider authentication | Signed webhook | HMAC-SHA256 of the raw body with `RAZORPAY_WEBHOOK_SECRET`, header `X-Razorpay-Signature`, `timingSafeEqual`; missing secret → 503 |
| Event types | Payment events + `refund.processed`, `refund.failed` | `payment.captured` (settle), `payment.failed` (mark `failed` if `pending`); every other event → 200, ignored |
| Payload structure | Not defined in spec | Razorpay envelope `{ event, payload.payment.entity }`; captured entity validated: `id=pay_*`, `order_id`, `amount` int > 0, `currency=INR`, `status=captured`, `captured=true`, `method` |
| Idempotency | "A duplicate or late webhook is processed once" | Ledger `MoneyMovement.reference = razorpay:<paymentId>` is unique; duplicate returns the existing row (tested). `failed` cannot downgrade `paid`. No stored webhook-event id table. |
| Response codes | Not defined | 200 `{received:true}`; 401 bad signature; 422 invalid/unmatched payment; 503 unconfigured |
| Failure / retry | "Admin confirm for deducted-not-confirmed" | Non-2xx on failure; retry cadence is Razorpay's (**Needs Verification** in the Razorpay dashboard); no internal retry/dead-letter; no Admin-confirm route (AD-019) |

### 8.3 External integrations

| Integration | Spec | Code | Status |
|---|---|---|---|
| Razorpay Orders / checkout | Order per fee, checkout | `createPayment` → `POST https://api.razorpay.com/v1/orders`; FE loads `https://checkout.razorpay.com/v1/checkout.js`; env `RAZORPAY_KEY_ID/SECRET/WEBHOOK_SECRET` (values not inspected) | Implemented; live config **Needs Verification** |
| Razorpay Refunds | Refund to original method + webhooks | none | Not Implemented |
| Razorpay IFSC API | Cached lookup | none | Not Implemented |
| Cloudflare R2 (private bucket, signed URLs) | All files | Local disk `apps/mera-driver-api/uploads/` served by `authorizeDriverUpload` | Not Implemented (Spec-Code Mismatch) |
| SMS provider (DLT) | Email + SMS, DLT templates | `providers/sms/connectExpress.provider.ts` (OTP only; tested) | Partially Implemented |
| Email provider | Email | `providers/email/smtp.provider.ts` (OTP only; tested) | Partially Implemented |
| IDSPay DL verification | Not in specs | `providers/idspay/dl.provider.ts` (+ tests); env `IDSPAY_DL_*` | Additional; live config Needs Verification |
| Malware scan / EXIF strip / Verhoeff (accepted recommendations) | document-upload §8 | none found | Not Implemented |

---

<a id="section-9-database-mapping"></a>
## 9. Database Mapping

Source: `apps/mera-driver-api/prisma/schema.prisma`. The Prisma schema was **not** modified. Migration folder `apps/mera-driver-api/prisma/migrations` has 37 migrations; the latest relevant ones are `20261008100000_driver_create_idempotency`, `20261003100000_driver_work_preferences`, `20260930130000_payment_intents`.

| Feature | Prisma Model | Relevant Fields | Relationships | Implemented | Gap |
|---|---|---|---|---|---|
| F01, F03, F05, F06 | `Driver` | `id`, `creationRequestId @unique`, `userId @unique`, name/contact/address/health/bank columns (all flat strings), `status` (KYC verdict string, default "Non-Verified"), `accountStatus` (default "Active"), `assignedVerifierId`, `createdByUserId`, 4× `*DocsStatus/Notes`, `jobType/jobChoices[]/workLocation/workStates[]/vehicleType`, `registrationFeeRequired/Paise`, `onboardingStatus/currentStep/completedSteps[]/completedSubSteps[]/completionPercentage` | `user`, `assignedVerifier`, `createdByUser`, `documents`, `kycChecks`, `kycDecisions`, `paymentIntents`, `financialMovements`, `driverStatusMaster` | Partial | No `phone_verified`, section tables (`driver_addresses/health/languages/bank_accounts/education/employment`), no unique on phone/email/dlNo, `bankAccountNo` plain text, no `first_submitted_at`, intake claim, `account_status_updated_at`, spec KYC/account vocabularies |
| F02, F08 | `DriverDocument` | `id`, `driverId`, `category`, `type`, `regNo`, `fileName`, `filePath`, `mimeType`, `sizeBytes`, `expiresAt`, `version`, `archivedAt` | `driver` (cascade) | Partial | No issue date, name, status, sides, sha256 (`driver_document_files`), Aadhaar store, authoritative vs uploaded expiry |
| F05 | `DriverKycCheck` | `driverId`, `itemKey` (unique pair), `status`, `reason`, `valueHash`, `reviewerId`, `reviewedAt` | `driver` | Implemented (existing model) | Spec comments model (`driver_review_comments`) not present — Q9 asks to reuse |
| F05 | `DriverKycDecision` | `driverId`, `itemKey`, `status`, `reason`, `valueHash`, `submittedValue Json`, `reviewerId`, `createdAt` | `driver` | Implemented (append-only history of item decisions) | No status-change history (`driver_status_history`) |
| F05 | `driver_kyc_assignments` | — | — | Missing | Assignment is the single column `Driver.assignedVerifierId` (history only via `AuditLog` `driver.kyc.assign`) |
| F04 | `PaymentIntent` | `providerOrderId @unique`, `userId`, `driverId`, `bookingId`, `amountPaise`, `kind`, `status` (pending/processing/paid/failed), `failureReason` | `user`, `driver`, `booking` | Partial | No `purpose`, `method`, `reference`, `recorded_by`, confirmation (by/at/reason), refunded amount; `cancelled` unused |
| F04, F09 | `MoneyMovement` | `reference @unique`, `driverId`, `kind` (`registration_payment/refund/waiver`…), `amountPaise`, `method`, `actorId`, `reason` | `driver`, `booking`, `actor` | Implemented (ledger) | Spec has no ledger; refunds should live in `payment_refunds` |
| F04 | `driver_consents` | — | — | Missing | Whole table |
| F09 | `payment_refunds` | — | — | Missing | Whole table |
| F01 | `OtpChallenge` | `identifier`, `purpose` (login/signup/change_phone/change_email), `hashedOtp`, `attempts`, `expiresAt`, `verifiedAt` | — | Partial | Not linked to a driver draft; limits differ (10 min / 5 tries) |
| F10 | `PortalMessage` | `userId`, `kind`, `subject`, `body`, `readAt` | — | Partial (in-app only) | `notifications`, `notification_templates` missing |
| F05, F06, all | `AuditLog` | `actorUserId`, `action`, `targetType`, `targetId`, `before/after Json`, `ip`, `userAgent` | `actor` | Implemented | Not written for file views, OTP sends, or status history; `actorUserId` required (no SYSTEM actor for jobs) |
| F01–F03 | `MasterListItem` | `category`, `name`, `status`; `@@unique([category,name])` | `Driver.driverStatusMaster` | Implemented | No flag columns for document types; no categories for shift/duration/relationship/blood-group/account-type |
| F03 | `VehicleType` | `name`, `code`, `status` | — | Implemented | — |
| F06 | `RefreshSession`, `User`, `UserRole`, `Role`, `Permission`, `RolePermission` | session revoke (`revokedAt`), role keys, permissions | — | Implemented | Role keys differ from `docs/roles.md`; new permissions (`driver.*`, `notification.*`) not seeded |
| F07 | `document_reminders` | — | — | Missing | Whole table |
| F08 | `document_expiry_countdowns` | — | — | Missing | Whole table |
| F11 | `driver_change_requests`, `driver_change_request_items` | — | — | Missing | Whole tables |
| F05, F06 | `driver_status_history` | — | — | Missing | Append-only, `type KYC\|ACCOUNT` |

**Spec ↔ schema mismatches:** (1) spec says `Driver` is "Existing, reconcile" but also lists 10+ new tables — none exist; (2) KYC status and account status vocabularies differ; (3) phone/email/DL uniqueness is only a spec rule; (4) spec `PaymentIntent` additions (purpose, method, recorded by) absent; (5) sensitive fields (Aadhaar, bank number) must be encrypted — the schema has no encrypted columns; (6) the spec's page-level risk "Existing Prisma models may not match → reconciliation pass before any migration" has **not** been performed.

---

<a id="section-10-testing-and-verification-status"></a>
## 10. Testing and Verification Status

**Executed in this analysis (read-only runs, no test or source file modified):**

- Backend: `cd apps/mera-driver-api && npx vitest run` → **Test Files 48 passed, 1 skipped (49); Tests 702 passed, 1 skipped (703)**; duration 32.6 s. Skipped: `src/routes/document-browser.test.ts`. The run printed a logged `err` stack trace from a deliberate error-path test (`/protected`), not a failure.
- Frontend: `npx nx run mera-driver:test --skip-nx-cache` → **Test Files 34 passed (34); Tests 277 passed (277)**; duration 10.9 s (a non-failing Angular warning: `packages/shared-ui/src/testing/index.ts` not in the TypeScript program).
- No test touches a real database, Razorpay, SMS, SMTP or R2 (Prisma is mocked via `src/test-utils/prisma-mock.ts`); no live payment/webhook/job run was possible. **Provider/runtime behaviour is therefore Not Run / Needs Verification.**

| Feature/API | Test File | Test Coverage | Executed? | Result | Missing Tests |
|---|---|---|---|---|---|
| F01 AD-001/003 create/save | `apps/mera-driver-api/src/services/driver.service.test.ts` (29), `driver-onboarding.service.test.ts` (20), `registration-form.service.test.ts` (8), `routes/drivers.routes.test.ts` (48 incl. other routes) | Onboarding progress, pill completion, partial saves, status guards, licence format, fee/choice rules, idempotent create | Yes | Passed | Duplicate phone/email/DL, OTP, 409 `updated_at`, role masking, section contract (none exist) |
| F01 AD-006 | `apps/mera-driver-api/src/services/driver-photo.service.test.ts` (4) | Protected photo resolution | Yes | Passed | Upload type/size limits |
| F02 AD-009–AD-012 | `apps/mera-driver-api/src/services/document-history.service.test.ts` (17), `middleware/authorizeDriverUpload.test.ts` (13), `routes/document-browser.test.ts` (1, skipped); FE `core/drivers/document-type-selection.spec.ts`, `pages/driver/documents/documents.spec.ts` | Versioned replace, duplicate-type rule, upload authorization by owner/verifier/staff scope | Yes (browser test skipped) | Passed / 1 skipped | Magic-byte check, 5 MB limit, signed URL, audit on view, Aadhaar masking, stage locks |
| F03 AD-014 | `apps/mera-driver-api/src/services/driver-preferences.service.test.ts` (7) | Master option resolution, Other-States rules | Yes | Passed | PIN codes, shift, duration, ≥1 vehicle, immediate-save notification |
| F04 AD-016/AD-018/AX-20 | `apps/mera-driver-api/src/services/payment-provider.service.test.ts` (16) | Config failure, signature over raw bytes, amount match, captured-only settlement, duplicate webhook idempotency, failed ≠ downgrade, callback signature, uncertain order timeout | Yes | Passed | Route-level webhook test (HTTP), refund events, consent gate, concurrent confirm |
| F04 AD-017/AX-22 | `apps/mera-driver-api/src/services/registration-fee.service.test.ts` (2), `registration-form.service.test.ts`, `accounts-overview.service.test.ts` (1), `accounts-pagination.service.test.ts` (7); FE `pages/workflow/accounts/accounts.spec.ts` | Fee balance maths; unpaid→paid guards | Yes | Passed | Cash/UPI reference format, DEO/S&M permission, already-paid guard |
| F05 AD-021/AD-025/AX-09…AX-15 | `apps/mera-driver-api/src/routes/drivers.routes.test.ts`, `services/driver-approval.service.test.ts` (15), `driver-pill.service.test.ts` (8), `driver-dl.service.test.ts`, `driver-details.service.test.ts` (6); FE `kyc-assignments.spec.ts`, `pill-review.spec.ts`, `driver-details.spec.ts`, `inline-dl.spec.ts` | Assignment, ownership scoping, final approval gates, hash-bound checks | Yes | Passed | Submit/forward/intake/history (not built), role-specific masking |
| F06 AD-027/AD-028 | `apps/mera-driver-api/src/routes/drivers.routes.test.ts` (`PATCH /drivers/:id/status`, 4 tests), `routes/auth.routes.test.ts` (35), `routes/driverSelf.routes.test.ts` (18) | Status permission, enum, 404, audit; login blocked for deactivated | Yes | Passed | Transition table, eligibility, reason length, 409, session revocation, suspended dashboard session |
| AX-01/02 public application | `apps/mera-driver-api/src/services/driver-application.service.test.ts` (14); FE `shared/driver-application/driver-application.spec.ts` | Phone normalisation, duplicates, driver-type master, rate bound | Yes | Passed | — |
| AX-25 OTP/provider | `apps/mera-driver-api/src/providers/sms/connectExpress.provider.test.ts` (17), `providers/email/smtp.provider.test.ts`, `routes/auth.routes.test.ts` | OTP request/verify + provider clients (mocked) | Yes | Passed | Per-driver phone OTP, 5/hour cap, 30 s resend |
| F07, F08, F09, F10, F11 | — no test files — | Nothing to test (features absent) | n/a | n/a | All |
| Background jobs / notification delivery | — none — | — | n/a | n/a | Job idempotency, `CRON_SECRET` 401, catch-up, pause/resume maths, provider failure isolation |
| Frontend components for the new flow | — none — | No tests for submit tab, consent, change-request mode, reminders panel | n/a | n/a | All (components do not exist) |

Other backend test files executed (RBAC, customers, dispatch, bookings, dashboard, permissions, IDSPay) are outside the Add a Driver scope and are included in the aggregate counts only.

---

<a id="section-11-consolidated-implementation-gap-report"></a>
## 11. Consolidated Implementation Gap Report

Priority: **P0** = security/privacy/money or a blocker for everything downstream; **P1** = required for the spec lifecycle; **P2** = completeness. Schema/API changes need TL approval first (`docs/OPTIMIZE.md` §4.5: "Stop and ask before any schema change or public API change").

### 11.1 Backend Pending Work

| Priority | Feature | Pending Task | Affected Files | Dependency | Reason |
|---|---|---|---|---|---|
| P0 | F00/F05/F06 | Decide and implement the KYC-status and account-status model (draft…unapproved/pending; pending_activation/active/deactivated/suspended) + `driver_status_history` | `prisma/schema.prisma`, `driver.service.ts`, `drivers.routes.ts` | TL decision on mapping existing `Driver.status` values | Every lifecycle feature (F05–F09) reads/writes these statuses |
| P0 | F01/F02 | Role-based masking in API responses (page §1.1) for phone/email/DOB/ID/bank/Aadhaar | `driver-details.service.ts`, `driver.service.ts#getDriverById`, routes returning `Driver` | — | DPDP risk; currently every authorised reader gets raw values |
| P0 | F01/F02 | Encrypt Aadhaar and bank account numbers (separate key); store last 4; audit every view | `schema.prisma` (`bankAccountNo`), `driver.service.ts`, `authorizeDriverUpload.ts` | Legal review (Q12) | Spec §5.3 sensitive data |
| P0 | F02 | Private object storage (R2) + signed 5-minute URLs; magic-byte check; 5 MB limit; allowed types; EXIF strip; malware scan | `lib/upload.ts`, `drivers.routes.ts`, `driverSelf.routes.ts`, `authorizeDriverUpload.ts`, env | R2 credentials | Local-disk uploads, 10 MB, no content check |
| P0 | F01 | Duplicate checks on phone/email/DL (+ Aadhaar warning) with DB unique indexes | `driver.service.ts#createDriver/updateDriver`, `schema.prisma` | Migration approval; clean existing duplicates | Spec: duplicates blocked; today only the public form checks phone |
| P0 | F04 | Consent endpoint + `driver_consents`; require consent before payment and submit | `payment-provider.service.ts`, new route/service/table | Consent text owner (Q5) | Spec: consent before payment (money + legal) |
| P0 | F04/F09 | Webhook: align path or reconfigure Razorpay; add event-id idempotency store; handle `refund.processed/failed` | `app.ts`, `payment-provider.service.ts` | F09 tables | Spec path `/payments/webhook`; refund confirmation requires webhook |
| P1 | F04 | Driver-scoped manual payment route; permissions `driver.payment.record_manual` (DEO, S&M, Admin, SA) and `driver.payment.confirm` (Admin, SA); Admin confirm endpoint (AD-019); guards (one paid, no manual while online pending); 12-digit UPI/receipt validation | `workflow.routes.ts`, `accounts.service.ts`, `prisma/seed.ts` | Role-key alignment | DEO/S&M cannot record payments today |
| P1 | F04 | Single ₹500 server config (or record the decision to keep per-driver fee policy) | `payment-provider.service.ts`, `workflow.routes.ts#fee-policy` | TL decision | Spec: amount from server config |
| P1 | F05 | Submit / forward / resubmit endpoint with one 422 listing missing items; idempotency key; history; notifications | new `driver-submission.service.ts`, `drivers.routes.ts` | F04, status model | Core lifecycle |
| P1 | F05 | Intake queue, atomic claim, return with per-item comments (+ comments model) | new routes, `driver_review_comments` or `DriverKycDecision` reuse (Q9) | Status model | Online journey |
| P1 | F05 | Assignment as history table; `POST /drivers/:id/kyc-assignment` (or accept PATCH) ; `GET /kyc-validators` for DEO/S&M; permissions `driver.kyc.forward/reassign`, `driver.intake.work` | `drivers.routes.ts`, `seed.ts` | Role-key alignment | DEO/S&M cannot list validators |
| P1 | F06 | Account-status API: 4 actions, transition table, eligibility 422, reason 10–500, `updatedAt` 409, history, session revocation proof; dashboard-only session for suspended | `drivers.routes.ts#status`, `driver.service.ts`, `auth.routes.ts`, `resolveOwnDriver.ts` | Status model, F10 | Spec driver-activation |
| P1 | F11 | Change-request tables, classification map, 202 interception on every save/document endpoint, decision/withdraw, contact OTP | new module + all save routes | Status model | Active-driver edits must not overwrite live data |
| P1 | F10 | `notifications` + `notification_templates`, `NotificationService.send()`, outbox worker, DLT fields, Hindi fallback, admin APIs (AD-038…AD-045) | new `services/notification*.ts`, providers, routes | Provider decisions (Q5, Q7, Q8, Q10) | All features depend on delivery |
| P1 | F07/F08/F05/F06 | Jobs JOB-01…JOB-06 with `CRON_SECRET`, idempotency and catch-up | new `/jobs/*` routes, scheduler config (Railway) | F10, status model, "approved & valid" storage (Q22) | Timers drive `unapproved`, `pending`, `suspended` |
| P1 | F09 | Refund workflow: `payment_refunds`, request/list/decision, Razorpay refund call, job | new module, `payment-provider.service.ts` | F04 webhook | Money movement |
| P1 | F01 | Per-driver phone OTP (AD-004/005) with spec limits; `phoneVerified`; IFSC lookup (AD-007) | new routes, `otp.service.ts`, `schema.prisma` | F10 decision (Q29) | Tab gating |
| P1 | F02 | Document model: issue date, name, status, 2 files, per-type validators, one-active rule only for single-use types, stage locks, idempotency | `driver.service.ts`, `business.schema.ts`, `schema.prisma` | F05 statuses | Spec §4 |
| P2 | F03 | `PUT /preferences`, PIN-code area, shift/duration lookups, ≥1 vehicle | `driver-preferences.service.ts`, routes | — | Spec F03 |
| P2 | F01 | Optimistic concurrency (`updated_at`) on section saves | services + schemas | Section model | Spec 409 rule |
| P2 | All | Audit-log gaps: no SYSTEM actor, no view/OTP-send logs | `audit.service.ts`, `AuditLog.actorUserId` required | Schema change | Spec: every edit/payment/consent/assignment/decision logged |
| P2 | Roles | Align seeded role keys with `docs/roles.md` (`data_entry_operator`, `kyc_validator`, `sales_marketing`) or update the spec | `prisma/seed.ts`, menus, permission checks | TL decision | Spec/code naming drift |

### 11.2 Frontend Pending Work

| Priority | Feature | Pending Task | Affected Files | Dependency | Reason |
|---|---|---|---|---|---|
| P1 | F00 | Routes `/application`, `/drivers/new`, `/drivers/:driverId/edit?tab=` with tabs `personal\|documents\|preferences\|submit`, tab gating and progress %, unsaved-changes guard | `app.routes.ts`, new feature module | Backend contracts | Currently admin `/account/drivers` wizard + `/driver/profile` |
| P1 | F01 | Six-section Personal tab, phone OTP step, IFSC auto-fill, duplicate/409 messages, camera capture | `pages/account/drivers/drivers.ts`, `pages/driver/profile/profile.ts` | AD-001…AD-007 | Spec UX |
| P1 | F02 | Grouped type + per-type details, 1–2 files, required-set checklist, progress bar/Retry, removed filter | `pages/driver/documents/documents.ts`, `core/drivers/document-type-selection.ts` | AD-009…AD-013 | Spec UX |
| P1 | F04 | Submit step: consent, Razorpay, staff cash/UPI dialog, Admin confirm, processing/"deducted, not confirmed" states | `pages/driver/fee/fee.ts`, admin drivers page | AD-015…AD-019 | Spec UX |
| P1 | F05 | `application-intake` page, forward-with-validator, return-with-comments, status timeline, resubmit flow, KYC-review changes | new pages; `kyc-assignments`, `pill-review` | AD-020…AD-026 | Online journey |
| P1 | F06 | Account-status dialog (reason 10–500), banners (awaiting activation / suspended), history | admin drivers/profile view; driver dashboard | AD-027, AD-026 | Spec banners |
| P1 | F07/F08 | Driver dashboard: outstanding documents list; expiry countdown panel; staff tracking | new components | AD-029…AD-034 | Driver self-service |
| P1 | F09 | Refund block (driver + profile view) | new component | AD-035…AD-037 | Spec |
| P1 | F10 | `/notifications/log`, `/notifications/templates` admin screens | new pages | AD-038…AD-044 | Spec |
| P1 | F11 | Change-request mode banner/badges, `change-request-queue` page, KYC change-request tab | new pages/components | AD-046…AD-049 | Spec |
| P2 | F03 | Dedicated Preferences tab with PIN/shift/duration | new component | AD-014 | Spec |
| P2 | All | Permission-based UI per new permissions; 360 px / keyboard / WCAG pass; loading & error copy from the specs | all new components | — | Spec rules §8 |

### 11.3 Integration Pending Work

| Priority | Feature | Pending Task | Affected Files | Dependency | Reason |
|---|---|---|---|---|---|
| P0 | F04 | Point Razorpay dashboard webhook at the implemented path (or align) and confirm live `RAZORPAY_*` values and subscribed events (`payment.captured`, `payment.failed`, refund events) | Razorpay dashboard, deployment env | — | Needs Verification — not testable from repo |
| P0 | F02 | Provision private R2 bucket (`mera-driver-private`, recommendation) and wire credentials | deployment env, `lib/upload.ts` | R2 account | Local-disk files are not durable on Railway |
| P1 | F10 | Register DLT templates/sender ID; choose Email/SMS providers (Connect Express and SMTP clients exist for OTP only) | provider config | Business decision (Q5) | SMS needs DLT lead time |
| P1 | F07/F08/F09 | Configure scheduler (Railway cron) + `CRON_SECRET` for job routes; choose timezone (Asia/Kolkata?) and business-day calendar | Railway, env | Job endpoints | No scheduler exists |
| P1 | F04 | Frontend ↔ backend: replace `workflow/accounts/movements` usage for fee entry with the driver-scoped manual-payment API once built; remove duplicate settlement path or document it (`payment-confirm`) | `drivers-api.service.ts`, `fee.ts` | AD-017, AD-018 | Contract drift |
| P1 | F01 | Single lookup contract (`/lookups/:type`) or update spec to `/masters/*`; consistent `/api` base vs `environment.apiUrl` usage in Angular services | `api-client.service.ts`, `master-list-api.service.ts` | AD-008 | Two HTTP bases in use |
| P2 | F02 | Frontend must stop relying on `<img src="/uploads/…">`-style access once signed URLs replace authenticated static serving | `pill-review-api.service.ts#preview` | AD-012 | Contract change |

### 11.4 Specification Mismatches (recorded for clarification — not silently resolved)

| # | Type | Spec says | Code does | Source files | Needs decision |
|---|---|---|---|---|---|
| M-01 | Endpoint | Webhook `POST /payments/webhook` | `POST /payments/provider/webhook` | add-a-driver.md §4; `app.ts` | Align path |
| M-02 | Endpoint/payload | Section save `PATCH /drivers/:id/sections/:section` | Flat `PATCH /drivers/:id`, `/drivers/me`, `/drivers/me/pill` | personal-details §3; `drivers.routes.ts` | Adopt spec or amend spec |
| M-03 | Endpoint | `GET /drivers/:driverId` | No such route (`/:id/details`, `/me`) | add-a-driver.md §4 | Add route |
| M-04 | Endpoint | `PUT /drivers/:id/preferences` | Preferences are `Driver` columns saved by PATCH | job-preferences §3 | Adopt/amend |
| M-05 | Endpoint | `POST /drivers/:id/kyc-assignment`, `GET /kyc-validators` | `PATCH /drivers/:id/assign-verifier`, `GET /drivers/eligible-verifiers` | kyc-status-tracking §3 | Align |
| M-06 | Endpoint | `PATCH /drivers/:id/account-status` (4 actions) | `PATCH /drivers/:id/status` (`accountStatus` enum) | driver-activation §3 | Align |
| M-07 | Endpoint | `/payments`, `/payments/manual` | `/workflow/driver/payment-order`, `/workflow/accounts/movements` | consent-and-fee §3 | Align |
| M-08 | Endpoint | `/lookups/:type`, `/lookups/ifsc/:ifsc`, `/lookups/document-type` | `/masters/*`; no IFSC | personal-details §3 | Align |
| M-09 | Payload | Consent + fee `₹500` from server config | Per-driver `registrationFeePaise` set by Admin (default 0, not required) | consent-and-fee §4 | Confirm fee model |
| M-10 | Business rule | Upload ≤ 5 MB; PDF/JPG/PNG/GIF; magic bytes; R2 | 10 MB; no sniffing; local disk | document-upload §3 | Implement |
| M-11 | Business rule | Active driver edits → change requests, old data live | Edits overwrite / reset `status` to Non-Verified | profile-change-requests §2 | Implement F11 |
| M-12 | Business rule | Suspended driver gets dashboard-only session | Suspended + Inactive blocked at login (`DRIVER_DEACTIVATED`) | driver-activation §2 | Implement |
| M-13 | Authorization | DEO/S&M record cash/UPI; DEO/S&M forward & list validators | `payments.overview` and `drivers:assign` only for admin | consent-and-fee §1; `seed.ts` | Seed permissions |
| M-14 | Authorization | Admin may delete drivers | `drivers:delete` only via super_admin | add-a-driver.md §1; `seed.ts` | Grant or amend |
| M-15 | Auth | Session in httpOnly cookie | Bearer JWT (+ refresh sessions) | add-a-driver.md §5.3; `authenticate.ts` | Confirm |
| M-16 | Business rule | No credential/login-creation step; activation never automatic | `create-user`/`link-user` available with no eligibility; `accountStatus` default Active | driver-activation v1.1.0 changelog | Retire or gate |
| M-17 | Ownership | Approval by KYC Validator; activation by Admin | `kyc-approval` requires `drivers:edit`+`drivers:assign` (admin) | kyc-status-tracking §2; `drivers.routes.ts` L71 | Decide |
| M-18 | Response field | Role-masked fields; Aadhaar by role | Raw values | add-a-driver.md §1.1 | Implement |
| M-19 | Role keys | `data_entry_operator`, `kyc_validator`, `sales_marketing` | `data_operator`, `kyc_verification`, `sales`+`marketing` | `docs/roles.md`; `seed.ts` | Align |
| M-20 | Business rule | Partial payments forbidden ("Must not … partial payments") | Ledger supports partial registration payments (`Partial` fee state) | consent-and-fee §6; `registration-fee.service.ts` | Confirm |

---

<a id="section-12-api-contract-accuracy-notes-spec-conflicts-and-open-decisions"></a>
## 12. API Contract Accuracy Notes, Spec Conflicts and Open Decisions

### 12.1 How the contract-accuracy rules were applied

- Rules 1–2, 12–16: every `Endpoint (implemented)` was read from the route definition (`router.<verb>(…)` in `apps/mera-driver-api/src/routes/*.ts`, `app.ts`); no endpoint was invented; unspecified wire fields are labelled "inferred/not defined".
- Rules 3–6, 8–10: request fields come from Zod schemas (`business.schema.ts`, `driverSelf.schema.ts`, `auth.schema.ts`, inline `z.object` in routes); multipart fields for uploads are the `CreateDriverDocumentSchema` fields plus `file`; pagination/filter parameters are from `DriverListQuery` and the `assigned-to-me` query schema.
- Rule 7: authentication = Bearer JWT; authorization = permission keys + ownership as in §1.4.
- Rule 11: *Spec* vs *Impl* basis columns appear in each API's Response Codes table.
- Items that cannot be confirmed from code (live Razorpay/SMS/SMTP/IDSPay configuration, deployed env values, Razorpay retry behaviour) are marked **Needs Verification**.

### 12.2 Conflicting or inconsistent specifications (documented, not resolved)

| # | Conflict | Source files |
|---|---|---|
| C-01 | Who sends the day 0 / 7 / 12 expiry reminders — F07 (missing-document-reminders) or F08 (document-expiry)? Both specs describe them; page Q25 open. | missing-document-reminders §2/§8 Q9; document-expiry §1/§8 Q1; add-a-driver.md Q25 |
| C-02 | Which feature's notice wins for an automatic suspension (F06 driver-activation vs F08 document-expiry) — "sent once". | driver-activation §1; document-expiry §8 Q3 |
| C-03 | Retry endpoints: F07 and F08 define their own `…/retry` routes; F10 asks whether everything uses `POST /notifications/:id/retry`. | kyc-notifications §8 Q1 |
| C-04 | Photo formats: personal-details says GIF/PNG/JPG, document-upload/page says GIF/PNG/PDF/JPG; page recommendation 11 proposes dropping GIF. | personal-details §4; add-a-driver.md §4 notes & §11 |
| C-05 | Aadhaar duplicate: page §5.3 "warning only" vs recommendation 13 "block exact duplicates by keyed hash". | add-a-driver.md §5.3, §11 |
| C-06 | `unapproved` driver: "No resubmit" (state table) vs open question 30 (can they correct and resubmit / apply again / pay again?). | add-a-driver.md §6.1/Q30; kyc-status-tracking §2.1, Q11 |
| C-07 | Which rule wins on a timing clash — the 30-day rule or document expiry (`pending`)? Open Q1/Q4. | kyc-status-tracking §8 |
| C-08 | Roles version: specs cite `roles.md` v3.1.0; the file is v3.2.0 (changes not diffed here). | all feature front matter; `docs/roles.md` |
| C-09 | Document-upload: "Sales & Marketing view all except Aadhaar image" vs page §1.1 "Last 4, no image" and open Q32 ("keep?") — consistent but undecided. | document-upload §1; add-a-driver.md Q32 |
| C-10 | Spec contradiction on `approved`: page "Admin activates approved drivers" vs driver-activation "never automatic" (consistent) — but KYC `pending` (page §6.1) and account `pending_activation` are two separate pending-like states that readers may confuse. | add-a-driver.md §6.1; driver-activation §2 |
| C-11 | Page-spec file locations: `docs/add-a-driver/**` live in `delete-sky-md`, the monorepo has no copy; `optimize.md` is `docs/OPTIMIZE.md` (case). | repository layout |

### 12.3 Open questions carried from the specs that block implementation

Page Q1 (Flutter deep links), Q3 (progress %), Q5 (consent text owner/versioning), Q6 (field-cash verification), Q7 (customer-visible photo), Q8 (Vendor creates drivers), Q12 (Aadhaar legal review — required before release), Q21 (compliance hold storage), Q22 ("approved and valid" storage), Q25, Q27 (authorized cancellation), Q28 (notification language), Q29 (OTP via shared service), Q30, Q31 (unclaimed applications), Q32; feature-level: F01 Q4 (bank required before activation?), F03 Q1/Q5, F04 Q5/Q8/Q10, F05 Q9/Q10/Q12, F06 Q2/Q3/Q4/Q6, F07 Q1–Q11, F08 Q1–Q11, F09 Q2–Q12, F10 Q1–Q10, F11 Q1/Q2.

---

<a id="appendix-method-and-evidence"></a>
## Appendix — Method and Evidence

**Request-flow tracing used:** Angular component → `DriversApiService` / `DriverSelfApiService` / `DriverWorkflowApiService` (HttpClient, `authInterceptor` adds Bearer) → Express route (`app.ts` mounts: `/drivers/me` before `/drivers`, `/workflow`, `/payments/provider/webhook` before `express.json()`, `/masters/*`, `/uploads`) → `authenticate` → `requirePermission` / `resolveOwnDriver` / `requireDriverOwnership` → `validateBody` (Zod) → handler → service (`driver.service.ts`, `payment-provider.service.ts`, `accounts.service.ts`, `driver-pill.service.ts`) → Prisma / Razorpay REST → `{ data, error }` envelope → `unwrap()` in the Angular service.

**Files read (principal):** specs under `delete-sky-md/docs/add-a-driver/**`, `docs/roles.md`; backend `src/app.ts`, `src/main.ts`, `src/routes/{drivers,driverSelf,workflow,auth}.routes.ts`, `src/schemas/{business,driverSelf,auth}.schema.ts`, `src/services/{driver,driver-application,driver-onboarding,driver-pill,driver-preferences,payment-provider,registration-fee,accounts,otp,licence-policy}.service.ts`, `src/middleware/*`, `src/lib/{upload,resolveOwnDriver}.ts`, `prisma/schema.prisma`, `prisma/seed.ts`, `.env.example` (variable names only; `.env` was not opened); frontend `app.routes.ts`, `core/drivers/*.ts`, `core/api/api-client.service.ts`, `pages/driver/{fee,notifications,profile,documents,kyc}`, `pages/account/{drivers,kyc-assignments}`, `shared/driver-application`.

**Searches that returned no hits in `apps/mera-driver-api/src` (evidence of absence):** `intake`, `kyc-validators`, `change-request`, `status-history`, `document-requirement`, `document-reminder`, `document-expiry`, `/jobs`, `CRON_SECRET`, `lookups` (route), `/phone/otp`, `R2`, `S3_`, magic-byte/file-type libraries, `driver_status_history`, DB models for consent/refund/notification.

**Commands executed (read-only):** `git status`, file listing/grep/read, `npx vitest run` (backend), `npx nx run mera-driver:test --skip-nx-cache` (frontend). No file other than this document was created in the repositories.

**Limits of this analysis:** frontend templates (`*.html`) were not read line-by-line (component TypeScript, services and routes were); live provider configuration and database contents were not inspected; behaviour not exercised by an executed test is stated as read from code.
