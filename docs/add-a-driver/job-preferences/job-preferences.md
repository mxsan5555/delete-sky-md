---
feature: Preferences tab
slug: job-preferences
page: Add a Driver (../add-a-driver.md, v1.4.0)
status: Specified
version: 1.0.0
created: 2026-12-08
updated: 2026-12-08
roles_source: docs/roles.md (v3.0.0)
---

# Preferences tab

Part of [Add a Driver](../add-a-driver.md). Tab 3 of 3 of the driver application. It records the kind of work the driver wants, in 8 preference groups, so jobs can be matched to the driver after KYC approval. The driver or staff fill it in. After saving, the driver submits for KYC.

## 1. Overview

| Item | Value |
|---|---|
| Purpose | Collect the driver's preferred work requirements for job matching |
| Users | Driver, Data Entry Operator, Admin, Super Admin (create and edit). Sales & Marketing, KYC Validator, Support (view) |
| Place on the page | Tab 3 of 3 (`tab=preferences`). Opens only after Personal Details and Documents are complete |
| First release | Yes, all steps |

## 2. Roles

Same as page unless listed here.

### 2.1 Role table

| Role | View | Create | Edit | Delete | Notes |
|---|---|---|---|---|---|
| Driver | Own | Own | Own | ❌ | Also after approval |
| Data Entry Operator | ✅ | ✅ | ✅ | ❌ | In draft and after approval (page 6.6) |
| Sales & Marketing | ✅ | ❌ | ❌ | ❌ | View only, takes no action in this tab |
| KYC Validator | ✅ | ❌ | ❌ | ❌ | Read only. Does not see Expected Salary |
| Admin | ✅ | ✅ | ✅ | ❌ | |
| Super Admin | ✅ | ✅ | ✅ | ❌ | |
| Support | ✅ | ❌ | ❌ | ❌ | Does not see Expected Salary |
| Customer, Contributor | ❌ | ❌ | ❌ | ❌ | |

Nothing is deleted. Preferences are replaced on save.

### 2.2 Field visibility (extends page 2.2)

| Field or section | Driver | DEO | Sales & Mktg | KYC | Admin | Super Admin | Support |
|---|---|---|---|---|---|---|---|
| Expected Salary | ✅ own | ✅ | ✅ | ❌ | ✅ | ✅ | ❌ |
| Other 7 preference groups | ✅ own | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Customer and Contributor: no access. Masking happens in the API, never in the browser.

### 2.3 Roles affected without using the feature

| Event | Who | Channel |
|---|---|---|
| Preferences changed | Admin, Super Admin, Support | Trigger and channel: open question 1 |

## 3. Feature breakdown

| # | Step | Detail | Release |
|---|---|---|---|
| 1 | Open the tab | Opens only after Personal Details and Documents are complete | First |
| 2 | Choose preferences | The 8 groups. Driver Type needs at least 1 selection. Other States needs at least 1 destination state | First |
| 3 | Save | One Save for the tab. Saved values come back when reopened | First |
| 4 | Finish the application | After saving, the driver submits for KYC (`kyc-status-tracking`) | First |
| 5 | Locked during KYC review | No edits while KYC is under review | First |
| 6 | Edit after approval | The Driver, DEO, Admin and Super Admin change preferences directly | First |
| 7 | Notify | Admin, Super Admin and Support are notified of a change | First |
| 8 | Used for job matching | After KYC approval. The matching itself is outside this feature | First |

Dependencies: none declared. The tab gating (Personal Details and Documents first) comes from the page.

## 4. API and routing

### 4.1 Routing

| Item | Value |
|---|---|
| Route | Same as page with `tab=preferences` |
| Added params, anchors or child routes | None. Opening it before Personal Details and Documents are complete redirects to the first incomplete tab |
| Back button / unsaved changes | Same as page: route guard plus "You have unsaved changes in <section>. Leave anyway?" |

### 4.2 API

| Purpose | Method | Path | In page contract | New / existing |
|---|---|---|---|---|
| Load driver details and saved preferences | GET | `/drivers/:driverId` | Yes | New (reconcile). A separate `GET .../preferences` is added only if this cannot return preferences with the right access control |
| Save the complete Preferences tab | PUT | `/drivers/:driverId/preferences` | Yes | New |
| Option lists for the 8 groups and the state list | GET | `/lookups/:type` | Yes | New (check `MasterListItem`) |

### 4.3 API behaviour

| Concern | Handling |
|---|---|
| Duplicate Save | Save disabled while a request is in progress |
| Conflicts | `updated_at` check. 409 if another user updated the preferences |
| Slow save | Spinner while saving. Timeout message after 15 seconds |
| Locks | The API rejects updates during KYC review and for read-only sections. When changes are requested, only flagged sections are editable. After approval, direct edit for the roles in 2.1 |
| Option lists | All from `/lookups/:type`. The app has no hard-coded options. The API stores lookup keys, not labels |

## 5. Data

### 5.1 Fields

| Section | Field | Mandatory | Type | Validation |
|---|---|---|---|---|
| Preferences | Driver Type: Bike Rider, Car Driver, Construction Vehicle Driver, Ambulance Driver | Yes, at least 1 | Multi-pick | From lookup |
| Preferences | Job Type: Full Time, Contract Basis, Part Time | No | Multi-pick | From lookup |
| Preferences | Preferred Shift: Day, Night, Hourly, Rotational/Any | No | Multi-pick | From lookup |
| Preferences | Job Choice: Local Trips, Outstation Trips, Personal Driver, Corporate Duty | No | Multi-pick | From lookup |
| Preferences | Work Location: Same State, Other States | No | Multi-pick | From lookup |
| Preferences | Destination states | Yes, when Other States is chosen | Multi-pick | From the state lookup. Excludes the driver's current address state |
| Preferences | Vehicle Choice: Two Wheeler, Hatchback, Sedan, SUV/MUV, Commercial/Heavy Vehicle, Auto Rickshaw | No | Multi-pick | From lookup |
| Preferences | Driving Experience: 1, 2, 3, 4, 5+ Years | No | Single-pick | From lookup |
| Preferences | Expected Salary: ₹10,000–15,000, ₹15,000–20,000, ₹20,000–25,000, ₹25,000+ | No | Single-pick | From lookup. Confidential |

### 5.2 Tables and migrations

| Table | New / existing | Purpose |
|---|---|---|
| `driver_preferences` | New | One row per driver: `updated_at`, `updated_by`, `is_complete` |
| `driver_preference_values` | New | One row per selected option: preference ID, group, lookup key |
| `MasterListItem` | Existing: check | Lookups for the 8 groups and the states |
| `AuditLog` | Existing | Every successful save, with old and new values |

### 5.3 Validation

| Rule | Where (app / API / both) |
|---|---|
| Driver Type: at least 1 | Both |
| Other States needs at least 1 destination state | Both |
| The current address state is not a destination | API |
| Every option is a valid lookup key for its group | API |
| No duplicate selections | API |
| Single-pick groups accept one value | Both |
| No edit during KYC review or in a read-only section | API |
| Role and stage access | API |

**Both** means the Angular app checks it first for an instant message, and the API checks again. **API** means only the server checks it.

### 5.4 Sensitive data

| Data | Handling |
|---|---|
| Expected Salary | Confidential. Returned only to the Driver (own), DEO, Sales & Marketing, Admin and Super Admin. Masked in the API for the rest |
| Audit | Every successful save logged with actor, role, time, driver, old and new values. The log is protected against change and deletion |
| Browser | The page's rule. Non-sensitive typing in session storage. Expected Salary in memory only |

## 6. Error handling

Page errors apply. Feature-specific cases:

| Case | What the user sees | Source |
|---|---|---|
| No driver type chosen | "Select at least one driver type." | Developer |
| Other States without a state | "Select at least one other work state." | Developer |
| Locked during KYC review | "Preferences are locked while KYC review is in progress." | Developer |
| Conflict (409) | "Someone else updated this section. Reload to see the latest." | Developer |
| Invalid option | "Choose a valid option." | Developer |
| Several values in a single-pick group | "Select only one option." | Developer |

Source is `Developer` or `*(derived)*`.

## 7. Must have / must not have

### 7.1 Must have

1. 8 preference groups with options from `/lookups/:type`, stored as lookup keys.
2. Driver Type needs at least 1. Other States needs at least 1 destination state, excluding the current address state.
3. Multi-pick and single-pick rules enforced in the API, with no duplicates.
4. One Save for the tab, disabled while saving, with a 409 conflict message.
5. Locked during KYC review. When changes are requested, only flagged sections are editable. After approval, direct edit for the roles in 2.1.
6. Expected Salary visible only to the Driver (own), DEO, Sales & Marketing, Admin and Super Admin.
7. Every successful save audit logged with old and new values.
8. Admin, Super Admin and Support notified when preferences change.
9. After saving, the driver can submit for KYC.
10. Mobile first, 360 px, keyboard only.
11. A completed tab counts toward the progress %.

### 7.2 Must not have

1. Job matching itself. It is a separate feature.
2. Hard-coded option lists in the app.
3. Delete of preferences.
4. Any edit during KYC review.
5. Expected Salary shown to KYC Validator, Support, Customer or Contributor.
6. KYC approval or rejection, and account status changes.
7. Job access or driver portal access before the account is active.

## 8. Reuse

| Item | Value |
|---|---|
| Reusable | No |
| Configurable parts | None. Only the lookups can change, and only for this project |

## 9. Page linking questions

| # | Page question | Answer for this feature |
|---|---|---|
| 1 | Roles and what each sees | 2.1 and 2.2 |
| 2 | Driver vs staff | Same for the Driver ("Application") and staff ("Add Driver") |
| 3 | APIs | The page's `GET /drivers/:driverId`, `PUT .../preferences` and `GET /lookups/:type`. Nothing new |
| 4 | Status and notifications | Changes no KYC or account status. Admin, Super Admin and Support are notified of changes |
| 5 | Editing per stage | Draft: editable. Under review: locked. Changes requested: flagged sections only. Approved: direct edit |
| 6 | Sensitive data and audit | Expected Salary is confidential. Every successful save is audit logged |
| 7 | Browser storage | Page rule. Expected Salary in memory only |
| 8 | Errors | Page errors plus 6 in section 6 |
| 9 | Progress % | Counted |
| 10 | 360 px and keyboard | Yes |
| 11 | Tab gating | Yes. Opens after Personal Details and Documents are complete |
| 12 | 409 conflicts | Yes. `updated_at` |
| 13 | Aadhaar masking | Not applicable |

## 10. Conflicts with the page

| # | Conflict | Resolution |
|---|---|---|
| 1 | Page 6.1 had 5 preference rows (job duration, outstation, long term, customer language, job locations) | Page spec updated: replaced by the 8 groups |
| 2 | Page 2.1 and 6.6 let Sales & Marketing create and edit | Page spec updated: Sales & Marketing is view only on this tab |
| 3 | Expected Salary hidden from KYC Validator and Support, while page 2.2 gives KYC the full application | Page spec updated: new 2.2 row and 6.4 |
| 4 | Page 2.3 had no preferences notification | Page spec updated: Admin, Super Admin and Support notified |
| 5 | New destination states field and state lookup | Page spec updated: added to 6.1 and 6.2 |
| 6 | Feature index described the tab with the old fields | Page spec updated |
| 7 | Customer language and specific job locations are dropped, and Driving Experience may overlap with Personal Details | Left as open questions 2 and 3 |

## 11. Impact analysis

| Area | Impact |
|---|---|
| Frontend | Tab with 8 groups driven by lookups, destination states, role-based hiding of Expected Salary, 409 handling, route guard |
| Backend | Save with lookup validation, single and multi-pick rules, stage and role locks, audit, notifications |
| API | 3 existing endpoints, none new |
| Database | New `driver_preferences` and `driver_preference_values`, new lookup data for the groups and states |
| Error handling | 6 feature cases plus page cases |
| QA | Per-role Expected Salary visibility, lock during review, 409, duplicate and single-pick rules, current-state exclusion, notifications |

## 12. Acceptance criteria

| # | Given | When | Then | Source |
|---|---|---|---|---|
| 1 | No driver type chosen | The user saves | Blocked with "Select at least one driver type." | *(derived)* |
| 2 | Other States chosen with no destination state | The user saves | Blocked with "Select at least one other work state." | *(derived)* |
| 3 | The driver's current state is picked as a destination | The user saves | Rejected by the API | *(derived)* |
| 4 | Several values in Driving Experience or Expected Salary | The user saves | "Select only one option." | *(derived)* |
| 5 | KYC under review | Anyone tries to edit | The API rejects it with the locked message | *(derived)* |
| 6 | Changes requested by the KYC Validator | The user edits | Only flagged sections are editable | *(derived)* |
| 7 | KYC approved | The Driver, DEO, Admin or Super Admin edit | Saved directly. Sales & Marketing cannot edit | *(derived)* |
| 8 | A KYC Validator or Support user opens preferences | The page loads | Expected Salary is not returned | *(derived)* |
| 9 | Another user saved first | The user saves | 409 with "Someone else updated this section. Reload to see the latest." | *(derived)* |
| 10 | Any successful save | | An audit row with old and new values, and Admin, Super Admin and Support are notified | *(derived)* |
| 11 | Personal Details or Documents incomplete | The user opens `?tab=preferences` | Redirect to the first incomplete tab | *(derived)* |

## 13. New linking questions for the page

1. Which fields are confidential from some roles (like Expected Salary), and does the API hide them?

## 14. Claude recommendations

Suggestions only. Not requirements until the developer accepts them.

| # | Recommendation | Status |
|---|---|---|
| 1 | Show Expected Salary as a range label only, and never log it in plain text outside the audit table | Proposed |
| 2 | Notify once per save, not per field | Proposed |
| 3 | Keep removed lookup keys readable for existing drivers, so a retired option doesn't break old records | Proposed |

## 15. Open questions

| # | Question | Owner | Raised |
|---|---|---|---|
| 1 | When is the change notification sent (every save or only after approval), and by which channel? | Developer | 2026-12-08 |
| 2 | Customer language and specific job locations are dropped. Is that intended, or is customer language covered by the Personal Details languages? | Developer | 2026-12-08 |
| 3 | Does Driving Experience duplicate the experience in Personal Details? | Developer | 2026-12-08 |
| 4 | Support is assumed to view preferences without Expected Salary. Confirm | Developer | 2026-12-08 |

## 16. Changelog

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-12-08 | First spec from /feature guided questions. |

## Appendix: original description

It is Tab 3 of 3 and collects the driver's preferred work requirements for future job matching. It becomes accessible after Personal Details and Documents are completed.

Both (driver and staff fill it in).

Replace old fields with these 8 preference groups:
Driver Type: Bike Rider, Car Driver, Construction Vehicle Driver, Ambulance Driver. Yes (minimum 1)
Job Type: Full Time, Contract Basis, Part Time. No
Preferred Shift: Day, Night, Hourly, Rotational/Any. No
Job Choice: Local Trips, Outstation Trips, Personal Driver, Corporate Duty. No
Work Location: Same State, Other States. No
Vehicle Choice: Two Wheeler, Hatchback, Sedan, SUV/MUV, Commercial/Heavy Vehicle, Auto Rickshaw. No
Driving Experience: 1, 2, 3, 4, 5+ Years. No
Expected Salary: ₹10,000–₹15,000, ₹15,000–₹20,000, ₹20,000–₹25,000, ₹25,000+. No

Preferences are used for job matching after KYC approval.
