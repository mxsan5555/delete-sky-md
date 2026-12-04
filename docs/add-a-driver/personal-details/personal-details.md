---
feature: Personal Details tab
slug: personal-details
page: Add a Driver (../add-a-driver.md, v1.1.0)
status: Specified
version: 1.0.0
created: 2026-12-04
updated: 2026-12-04
roles_source: docs/roles.md (v2.1.0)
---

# Personal Details tab

Part of [Add a Driver](../add-a-driver.md). The first tab of the shared driver application. It collects personal info, address, health, languages, education and employment history in 6 sections, each saved on its own. The first save creates the draft driver. The Documents tab stays locked until every mandatory field is saved and the phone is OTP verified.

## 1. Overview

| Item | Value |
|---|---|
| Purpose | Capture the driver's personal details section by section, create the draft driver, verify the phone |
| Users | Driver (own application), Data Entry Operator, Sales & Marketing, Admin, Super Admin |
| Place on the page | Tab 1 of 3 (`tab=personal`). Label "Application" for Driver, "Add Driver" for staff |
| First release | Yes, all steps |

## 2. Roles

### 2.1 Role table

| Role | View | Create | Edit | Delete | Notes |
|---|---|---|---|---|---|
| Driver | Own | Own | Own, per page 6.6 | ❌ | Verifies own phone by OTP |
| Data Entry Operator | Per page 2.2 + 2.2 below | ✅ | ✅ except locked fields | ❌ | Cannot edit OTP-verified phone or email. Enters the OTP the driver reads out |
| Sales & Marketing | Per page 2.2 + 2.2 below | ✅ | ✅ except locked fields | ❌ | Same as Data Entry Operator |
| KYC Validator | ✅ | ❌ | ❌ | ❌ | Read only |
| Admin | ✅ except medical conditions | ✅ | ✅ | ✅ | |
| Super Admin | ✅ | ✅ | ✅ | ✅ | |
| Support | No access to this tab | ❌ | ❌ | ❌ | Edits contact details on the driver profile view page |
| Customer, Contributor | No access | ❌ | ❌ | ❌ | |

Locked for Data Entry Operator and Sales & Marketing across the application: OTP-verified phone, email, driving licence expiry date, police verification expiry date, any uploaded document. The last three live on the Documents tab.

### 2.2 Field visibility (extends page 2.2)

| Section | Driver | DEO | Sales & Mktg | KYC | Admin | Super Admin | Support |
|---|---|---|---|---|---|---|---|
| Height, weight, blood group | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| Known medical conditions | ✅ | ❌ | ❌ | ✅ | ❌ | ✅ | ❌ |
| Languages | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Education rows | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| Employment rows | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |

### 2.3 Roles affected without using the feature

| Event | Who | Channel |
|---|---|---|
| Section saved | Nobody | None |
| Phone OTP sent | Driver (owner of the phone) | SMS |

## 3. Feature breakdown

| # | Step | Detail | Release |
|---|---|---|---|
| 1 | Open the tab | Loads saved sections. Each section shows ✓ or "Incomplete" | First |
| 2 | Personal info, Save | Must be saved first. First save creates the draft driver (`POST /drivers`) with the duplicate check. Other sections disabled until then | First |
| 3 | Phone OTP | Code sent to the driver's phone. Driver enters it, or reads it out to staff. Staff can save before verification | First |
| 4 | Photo | Upload a file or take one with the camera | First |
| 5 | Address, Save | "Same as current" checkbox for permanent address | First |
| 6 | Health, Save | | First |
| 7 | Languages, Save | Add and remove rows | First |
| 8 | Education, Save | Add and remove rows | First |
| 9 | Employment, Save | Add and remove rows. Optional section | First |
| 10 | Unlock Documents | Documents tab and Next button enabled only when every mandatory field is saved and the phone is verified | First |

Partial save allowed: a section can be saved with mandatory fields empty (draft); it shows "Incomplete" until all are filled.

Progress %: not shown on this tab. Shown once at page level as overall completion (calculation: page open question 3).

Dependencies: Documents tab (name and date of birth must match documents; tab gating), driver dashboard and page header (progress %), driver profile view (displays this data).

## 4. API and routing

### 4.1 Routing

| Item | Value |
|---|---|
| Route | Same as page with `tab=personal`: `/application`, `/drivers/new`, `/drivers/:driverId/edit` |
| Added params, anchors or child routes | After the first save, `/drivers/new` is replaced (history replace) with `/drivers/:driverId/edit?tab=personal`. Optional section anchors: `#personal`, `#address`, `#health`, `#languages`, `#education`, `#employment` |
| Back button / unsaved changes | Same as page: route guard + browser warning naming the section |

### 4.2 API

| Purpose | Method | Path | In page contract | New / existing |
|---|---|---|---|---|
| Create draft driver (first Personal info save, duplicate check, idempotency key) | POST | `/drivers` | Yes | New |
| Load sections and completion | GET | `/drivers/:driverId` | Yes | New |
| Save a section (`personal`, `address`, `health`, `languages`, `education`, `employment`) | PATCH | `/drivers/:driverId/sections/:section` | Yes | New |
| Send phone OTP | POST | `/drivers/:driverId/phone/otp` | Added by this feature | New |
| Verify phone OTP | POST | `/drivers/:driverId/phone/verify` | Added by this feature | New |
| Upload photo | POST | `/drivers/:driverId/photo` | Added by this feature | New |
| Dropdowns (`gender`, `blood-group`, `language`, `qualification`, `state`, `city`) | GET | `/lookups/:type` | Yes | New |

### 4.3 API behaviour

| Concern | Handling |
|---|---|
| Double submit | Save disabled while saving. `POST /drivers` takes an idempotency key: one draft per double tap |
| Two people editing one section | Save sends the section's `updated_at`. If changed meanwhile, API returns 409 |
| Slow API | Spinner on Save. After 15 seconds, page timeout message |
| Lookups | Cached for the session |

## 5. Data

### 5.1 Fields

Same as page 6.1 for Personal info, Address, Health, Languages, Education and Employment. No fields added or removed.

### 5.2 Tables and migrations

| Table | New / existing | Purpose |
|---|---|---|
| `Driver` | Existing: reconcile | Personal info, phone verified flag, photo R2 key |
| `driver_addresses`, `driver_health`, `driver_languages`, `driver_education`, `driver_employment` | New | One per section |
| All section tables | New columns | `is_complete`, `updated_at` (tab gating and 409 check) |
| `OtpChallenge` | Existing | Reuse with a phone-verification purpose |
| `AuditLog` | Existing | Every section save |

### 5.3 Validation

| Rule | Where |
|---|---|
| Field rules in page 6.1 | Both |
| Personal info saved before any other section | Both |
| Locked fields for Data Entry Operator and Sales & Marketing | Both (API is the authority) |
| Duplicate block on phone, email; warning on Aadhaar last 4 + name + DOB | API |
| OTP: 6 digits, valid 5 minutes, 3 wrong tries, 30 seconds before resend, max 5 sends per hour | API |
| Photo: GIF, PNG, JPG, max 5 MB | Both |
| `updated_at` matches before save | API |

### 5.4 Sensitive data

| Data | Handling |
|---|---|
| Date of birth, address | Masked per page 2.2. Memory only in the browser |
| Known medical conditions | Visible per 2.2 above. Memory only in the browser. Hidden in audit log for roles that cannot see it |
| Photo | Private R2 bucket, signed URLs |
| Every save | Audit log: who, when, old value, new value |

## 6. Error handling

Page errors apply. Feature-specific cases:

| Case | What the user sees | Source |
|---|---|---|
| Someone else saved this section (409) | "Someone else updated this section. Reload to see the latest." with Reload | Developer |
| Wrong OTP | "Wrong code. 2 tries left." | Developer |
| OTP expired | "Code expired. Send a new one." | Developer |
| Too many OTP requests | "Too many attempts. Try again in 30 minutes." | Developer |
| Camera blocked | "Camera access is off. Upload a photo instead." | Developer |

## 7. Must have / must not have

### 7.1 Must have

1. 6 sections, each with its own Save. Partial (draft) save allowed.
2. Personal info saved first; it creates the driver. Other sections disabled until then.
3. Documents tab and Next button disabled until every mandatory field is saved and the phone is OTP verified.
4. Phone OTP; staff can enter the code the driver reads out.
5. Photo by upload or camera.
6. Data Entry Operator and Sales & Marketing cannot edit OTP-verified phone or email.
7. ✓ or "Incomplete" mark per section.
8. Idempotent draft creation and 409 conflict handling.
9. Unsaved-changes warning; session storage for non-sensitive fields only.
10. Every save audit logged with old and new values.
11. Mobile first, WCAG 2.2 AA.

### 7.2 Must not have

1. Progress % on the tab.
2. Document uploads.
3. Support editing contact details.
4. Notifications on section save.
5. Medical conditions, date of birth or address in browser storage.

## 8. Reuse

| Item | Value |
|---|---|
| Reusable | No (same as page) |
| Configurable parts | Not applicable |

## 9. Page linking questions

| # | Page question | Answer for this feature |
|---|---|---|
| 1 | Roles and what each sees | Section 2.1 and 2.2 |
| 2 | Driver vs staff | Label only. Staff enter the OTP the driver reads out |
| 3 | APIs | Page's `POST /drivers`, `GET /drivers/:driverId`, `PATCH /sections/:section`, `/lookups/:type`, plus 3 new (OTP send, OTP verify, photo) |
| 4 | Status changes and notifications | None. Creates draft with KYC `pending` |
| 5 | Editing per stage | Page 6.6 plus locked fields in 2.1 |
| 6 | Sensitive data and audit | Date of birth, address, medical conditions. Every save audit logged |
| 7 | Browser storage | Non-sensitive fields only; cleared on logout or driver switch |
| 8 | Errors | Page's 11 plus 5 in section 6 |
| 9 | Progress % | Contributes to page-level % |
| 10 | 360 px and keyboard | Yes |

## 10. Conflicts with the page

| # | Conflict | Resolution |
|---|---|---|
| 1 | 3 new APIs outside the page contract | Page spec updated |
| 2 | Tab gating rule missing from page | Page spec updated (must have + linking question) |
| 3 | Health, education, employment visibility missing from page 2.2 | Page spec updated |
| 4 | Locked fields for DEO and Sales & Marketing missing from page | Page spec updated (2.1, 6.6) |
| 5 | Page 2.1 gave Support Partial edit | Page spec updated: Support edits on the profile view page |
| 6 | Customer sees photo (page 2.2) but photo is in a private bucket | Open question 1 |
| 7 | Page uses roles v2.1.0; Vendor (roles v3.0.0) may be a creator | Open question 2 |

## 11. Impact analysis

| Area | Impact |
|---|---|
| Frontend | Angular standalone tab with 6 section forms (`md-*` components), section status marks, repeatable rows, OTP dialog, photo upload + camera capture, tab gating, idempotency key, 409 reload flow, unsaved-changes guard, session storage rules |
| Backend | Section save service with per-role locked fields and masking, duplicate check, OTP via `OtpChallenge` and SMS, R2 private photo upload, audit log with medical conditions hidden per role |
| API | 7 endpoints (3 new to the page contract) |
| Database | 5 new section tables with `is_complete` and `updated_at`; reconcile `Driver`; extend `OtpChallenge` purpose |
| Error handling | 5 new cases plus page cases |
| QA | Tests for each acceptance criterion, per-role field locks and visibility, OTP limits, idempotency, 409, photo limits, keyboard and screen reader |

## 12. Acceptance criteria

| # | Given | When | Then | Source |
|---|---|---|---|---|
| 1 | A new application | The user opens the tab | Only Personal info is enabled | *(derived)* |
| 2 | Personal info is filled | Save is tapped twice | One draft driver is created and the URL becomes `/drivers/:driverId/edit` | *(derived)* |
| 3 | A phone or email already registered | Personal info is saved | Save is blocked with the duplicate message | *(derived)* |
| 4 | Any mandatory field empty or phone not verified | The user looks at the tabs | Documents tab and Next are disabled | *(derived)* |
| 5 | An OTP was sent | A wrong code is entered 3 times | The code is invalid and "Send a new one" appears | *(derived)* |
| 6 | A DEO or Sales & Marketing user and a verified phone | The user opens Personal info | Phone and email are read only | *(derived)* |
| 7 | Two users edit the same section | The second one saves | The 409 message and Reload appear | *(derived)* |
| 8 | Unsaved changes in a section | The user presses Back | The unsaved-changes warning appears | *(derived)* |
| 9 | A 9 MB photo | The user uploads it | Upload is blocked with the file-size message | *(derived)* |
| 10 | Any section save | It succeeds | An audit row records who, when, old and new values | *(derived)* |

## 13. New linking questions for the page

1. Does this feature follow the tab gating rule (next tab disabled until every mandatory field is saved)?
2. Does this feature handle 409 conflicts using `updated_at`?

## 14. Claude recommendations

| # | Recommendation | Status |
|---|---|---|
| 1 | Rate-limit OTP sends per phone number, not only per session | Proposed |
| 2 | Use the `capture` attribute for camera on mobile | Proposed |
| 3 | Compress photos on the device before upload | Proposed |

## 15. Open questions

| # | Question | Owner | Raised |
|---|---|---|---|
| 1 | Customers see the driver photo, but it is stored in a private bucket. How is the customer-facing photo served (decide on the profile view page)? | Developer | 2026-12-04 |
| 2 | Can a Vendor (roles v3.0.0) create drivers through this tab, and with which limits? | Developer | 2026-12-04 |
| 3 | Page 2.2 now lets Admin see health documents, but this feature hides known medical conditions from Admin. Should Admin see medical conditions too? | Developer | 2026-12-04 |

## 16. Changelog

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-12-04 | First spec from /feature guided questions. |

## Appendix: original description

add-a-driver personal-details

(Picked from the page feature index, #1 "Personal Details tab". No separate description given.)
