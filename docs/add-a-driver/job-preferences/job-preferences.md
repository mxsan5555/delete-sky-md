---
feature: Job Preferences tab
slug: job-preferences
page: Add a Driver (../add-a-driver.md, v1.2.0)
status: Specified
version: 1.1.0
created: 2026-12-07
updated: 2026-12-07
roles_source: docs/roles.md (v3.0.0)
---

# Job Preferences tab

Part of [Add a Driver](../add-a-driver.md). The third tab of the shared driver application. It collects what work the driver wants: driver type, job type, shift, job choice, work location, vehicle, experience and expected salary. The tab is saved with one Save. Driver Type is the only mandatory field.

## 1. Overview

| Item | Value |
|---|---|
| Purpose | Capture the driver's job preferences so jobs can be matched after KYC approval |
| Users | Driver (own application), Data Entry Operator, Sales & Marketing, Admin, Super Admin. KYC Validator views only |
| Place on the page | Tab 3 of 3 (`tab=preferences`) |
| First release | Yes, all steps |

## 2. Roles

### 2.1 Role table

Follows page 2.1 and 6.6. Role keys are defined in `docs/roles.md`.

| Role | View | Create | Edit | Delete | Notes |
|---|---|---|---|---|---|
| Driver | Own | Own | Own, per page 6.6 | ❌ | After approval, preferences can be edited directly |
| Data Entry Operator | ✅ | ✅ | ✅ | ❌ | Per page 6.6 |
| Sales & Marketing | ✅ | ✅ | ✅ | ❌ | Same as Data Entry Operator |
| KYC Validator | ✅ | ❌ | ❌ | ❌ | Read only |
| Admin | ✅ | ✅ | ✅ | ❌ | No delete endpoint. Preferences are replaced by `PUT`, and removed only when the driver record is deleted |
| Super Admin | ✅ | ✅ | ✅ | ❌ | Same as Admin |
| Support | Driving Experience only | ❌ | ❌ | ❌ | Page 2.2 shows experience to Support (proposed, open question 11) |
| Customer | Driving Experience only | ❌ | ❌ | ❌ | Page 2.2 shows experience to Customer. No access to this tab itself |
| Contributor | No access | ❌ | ❌ | ❌ | |
| Vendor, Company | TBD | TBD | TBD | TBD | Not decided in `roles.md` (open question 6) |

### 2.2 Field visibility

All preference fields are visible to Driver, DEO, Sales & Marketing, KYC Validator, Admin and Super Admin. Support and Customer see only Driving Experience (page 2.2 lists experience as visible to them). Contributor sees nothing. None of these fields is sensitive. Masking happens in the API.

### 2.3 Roles affected without using the feature

| Event | Who | Channel |
|---|---|---|
| Preferences saved | Nobody | None |

## 3. Feature breakdown

| # | Step | Detail | Release |
|---|---|---|---|
| 1 | Open the tab | Enabled only after Personal Details and Documents are complete (tab gating). Loads saved preferences | First |
| 2 | Choose Driver Type | Multi-select, at least 1 | First |
| 3 | Choose Job Type, Preferred Shift, Job Choice | All optional | First |
| 4 | Choose Work Location | Same State, Other States (1 or more states), or both | First |
| 5 | Choose Vehicle Choice, Driving Experience, Expected Salary | All optional | First |
| 6 | Save | `PUT /drivers/:driverId/preferences`. Saves the whole tab | First |

No draft save: Save is rejected until Driver Type has at least 1 value (proposed, open question 11). A tab that has never been saved shows "Incomplete". Optional fields can stay empty.

Dependencies: Personal Details (the Current address State is used for "Same State"), Documents (tab gating), consent and payment (come after this tab).

## 4. API and routing

### 4.1 Routing

| Item | Value |
|---|---|
| Route | Same as page with `tab=preferences`: `/application`, `/drivers/:driverId/edit` |
| Back button / unsaved changes | Same as page: route guard + browser warning |

### 4.2 API

| Purpose | Method | Path | In page contract | New / existing |
|---|---|---|---|---|
| Save preferences | PUT | `/drivers/:driverId/preferences` | Yes | New |
| Load preferences and completion | GET | `/drivers/:driverId` | Yes | New |
| Dropdowns (`driver-type`, `job-type`, `shift`, `job-choice`, `vehicle`, `experience`, `salary-range`, `state`) | GET | `/lookups/:type` | Yes | New |

### 4.3 API behaviour

| Concern | Handling |
|---|---|
| Double submit | Save disabled while saving |
| Two people editing | Save sends `updated_at`. If changed meanwhile, API returns 409 (same as personal-details; confirm for `PUT`, open question 8) |
| Slow API | Spinner on Save. After 15 seconds, page timeout message |
| Lookups | Cached for the session |

## 5. Data

### 5.1 Fields

| Field label | Mandatory | Validation | Inline error message |
|---|---|---|---|
| **Driver Type** | Yes (min 1) | Multi-select: Bike Rider, Car Driver, Construction Vehicle Driver, Ambulance Driver | `"At least one Driver Type is required"` |
| **Job Type** | No | Full Time, Contract Basis, Part Time | — |
| **Preferred Shift** | No | Day Shift, Night Shift, Hourly Basis, Rotational / Any Shift | — |
| **Job Choice** | No | Local Trips, Outstation Trips, Personal Driver, Corporate Duty | — |
| **Work Location** | No | Same State, Other States, or both. Other States needs 1 or more states, and the list excludes the driver's current-address state | `"Select at least one other work state"` |
| **Vehicle Choice** | No | Two Wheeler / Bike, Hatchback, Sedan, SUV / MUV, Commercial / Heavy Vehicle, Auto Rickshaw | — |
| **Driving Experience** | No | 1 Year, 2 Year, 3 Year, 4 Year, 5+ Years | — |
| **Expected Salary** | No | ₹10,000 – ₹15,000, ₹15,000 – ₹20,000, ₹20,000 – ₹25,000, ₹25,000+ (monthly). Lower value included, upper value excluded, so ₹15,000 belongs to the second range | — |

Input types and defaults: Driver Type is a multi-select dropdown. Job Type and Job Choice are checkbox groups (`fieldset`). Preferred Shift is a select dropdown or checkboxes (open question 4). Work Location is a checkbox pair (Same State, Other States), with a multi-select state list shown when Other States is ticked. Unticking Other States clears the chosen states. Vehicle Choice is a checkbox group. Driving Experience and Expected Salary are select dropdowns. All defaults are empty.

Option meanings:

| Category | Option | Meaning |
|---|---|---|
| Driver Type | Bike Rider | Two-wheeler courier, delivery and bike taxi |
| | Car Driver | Passenger car, cab and private car chauffeur |
| | Construction Vehicle Driver | Heavy construction machinery and earthmover equipment (JCB, Crane, Dumper) |
| | Ambulance Driver | Emergency medical response and patient transport vehicle |
| Job Type | Full Time | 8 to 10 hours daily continuous duty |
| | Part Time | 4 to 5 hours half-day morning or evening duty |
| | Contract Basis | Fixed-term project or seasonal contract assignment |
| Preferred Shift | Day Shift | Daytime hours (08:00 AM to 08:00 PM) |
| | Night Shift | Night hours (08:00 PM to 08:00 AM) |
| | Hourly Basis | On-call flexible hours |
| | Rotational / Any Shift | Open to day or night shifts |
| Job Choice | Local Trips | Intra-city local rides |
| | Outstation Trips | Inter-state highway transit |
| | Personal Driver | Dedicated private driver for individual or family |
| | Corporate Duty | Corporate staff commute |
| Work Location | Same State | Uses the state of the Current address (Personal Details). Stored as a flag, not a copy, so it follows the address if it changes |
| | Other States | Select 1 or more destination states |
| Vehicle Choice | Two Wheeler / Bike | Motorcycles and scooters |
| | Hatchback | Compact cars (Swift, WagonR, i10) |
| | Sedan | Mid-size sedans (Dzire, Etios, Aura) |
| | SUV / MUV | 6 to 8 seaters (Ertiga, Innova, Scorpio) |
| | Commercial / Heavy Vehicle | Vans, buses, trucks, ambulances and construction equipment |
| | Auto Rickshaw | Three-wheeler commercial |
| Driving Experience | 1 Year to 5+ Years | Years of driving experience |
| Expected Salary | Four ranges | Monthly payout range |

### 5.2 Tables and migrations

| Table | New / existing | Purpose |
|---|---|---|
| `driver_preferences` | New | One row per driver with the 8 preference fields, `is_complete`, `updated_at`. Multi-value fields (and the Other States list) are stored as arrays of lookup keys or in child tables |
| `AuditLog` | Existing | Every save |

### 5.3 Validation

| Rule | Where |
|---|---|
| At least 1 Driver Type | Both |
| Other States needs 1 or more states | Both |
| Every value must be an active option from the lookup | API |
| Preferences tab saved only after Personal Details and Documents are complete | Both |

### 5.4 Sensitive data

| Data | Handling |
|---|---|
| Preferences | Not sensitive. Can be kept in session storage |
| Every save | Audit log: who, when, old value, new value |

## 6. Error handling

Page errors apply. Feature-specific cases:

| Case | What the user sees | Source |
|---|---|---|
| No Driver Type chosen | "At least one Driver Type is required" | Developer |
| Other States chosen with no state | "Select at least one other work state" | Developer |
| Someone else saved this tab (409) | "Someone else updated this section. Reload to see the latest." with Reload | Developer |

## 7. Must have / must not have

### 7.1 Must have

1. One Save for the whole tab. No draft save: Driver Type is required to save.
2. Driver Type is mandatory, minimum 1.
3. Work Location: Other States requires 1 or more states.
4. Tab enabled only after Personal Details and Documents are complete.
5. Options come from lookup data, not hardcoded.
6. Every save audit logged with old and new values.
7. Mobile first, WCAG 2.2 AA.

### 7.2 Must not have

1. Progress % on the tab.
2. Notifications on save.
3. Hardcoded option lists in the code.

## 8. Reuse

| Item | Value |
|---|---|
| Reusable | No (same as page) |
| Configurable parts | Option lists (lookup data) |

## 9. Page linking questions

| # | Page question | Answer for this feature |
|---|---|---|
| 1 | Roles and what each sees | Section 2.1 and 2.2 |
| 2 | Driver vs staff | Same tab. Staff fill it for the driver |
| 3 | APIs | Page's `PUT /preferences`, `GET /drivers/:driverId`, `/lookups/:type` |
| 4 | Status changes and notifications | None |
| 5 | Editing per stage | Page 6.6. After approval, preferences can be edited directly |
| 6 | Sensitive data and audit | None sensitive. Every save audit logged |
| 7 | Browser storage | Allowed, cleared on logout or driver switch |
| 8 | Errors | Page's 11 plus 3 in section 6 |
| 9 | Progress % | Contributes to page-level % |
| 10 | 360 px and keyboard | Yes |
| 11 | Tab gating | Yes. Tab 3 is enabled only after Personal Details and Documents are complete. Consent and fee needs Driver Type saved |
| 12 | 409 conflicts | Yes, using `updated_at` (pending open question 8) |
| 13 | Aadhaar masking | Not applicable. No Aadhaar data on this tab |

## 10. Conflicts with the page

| # | Conflict | Resolution |
|---|---|---|
| 1 | Page 6.1 lists Job duration, Outstation, Long term, Customer language and Job locations. This feature uses 8 different categories | Page spec to be updated. Open question 1 |
| 2 | Page 6.1 had Job duration, Customer language and Job locations mandatory. Here only Driver Type is mandatory | Open question 2 |
| 3 | "Customer language" has no equivalent in the new categories | Open question 1 |
| 4 | Page API uses `PUT /preferences`, personal-details uses `PATCH` with `updated_at` | Open question 8 |
| 5 | Page 6.6 lists "languages, job locations" as directly editable after approval. Now "Work Location" | Page spec to be updated |
| 6 | Page feature index still shows this feature as "Not started" with the old field list. Page 5 lookups list (`job durations`), 6.1, 6.2 and 6.6 are also old. Page `roles_source` is v2.1.0, not v3.0.0 | Page spec to be updated |

## 11. Impact analysis

| Area | Impact |
|---|---|
| Frontend | Angular standalone tab with 8 preference groups (`md-*` components), multi-select, checkbox groups, state list, tab gating, unsaved-changes guard |
| Backend | `PUT` preferences service, validation, lookups, audit log |
| API | 3 endpoints, all already in the page contract |
| Database | New `driver_preferences` table with `is_complete` and `updated_at` |
| Error handling | 3 new cases plus page cases |
| QA | Tests for each acceptance criterion, option lists, Other States rule, tab gating, keyboard and screen reader |

## 12. Acceptance criteria

| # | Given | When | Then | Source |
|---|---|---|---|---|
| 1 | Personal Details or Documents incomplete | The user looks at the tabs | The Preferences tab is disabled | *(derived)* |
| 2 | No Driver Type chosen | Save is tapped | Nothing is saved and "At least one Driver Type is required" appears | Developer |
| 3 | Driver Type chosen, other fields empty | Save is tapped | Preferences are saved | *(derived)* |
| 4 | Work Location is Other States with no state chosen | Save is tapped | "Select at least one other work state" appears | Developer |
| 5 | Work Location is Same State | The user saves | No state list is needed. The Current address state is used | *(derived)* |
| 6 | Two users edit the same tab | The second one saves | The 409 message and Reload appear | *(derived)* |
| 7 | Unsaved changes | The user presses Back | The unsaved-changes warning appears | *(derived)* |
| 8 | Any save | It succeeds | An audit row records who, when, old and new values | *(derived)* |
| 9 | An approved driver | The driver, DEO, Sales & Marketing, Admin or Super Admin edits preferences | The change is saved directly (page 6.6) | *(derived)* |
| 10 | The application is submitted or under review | Anyone opens the tab | It is read only (page 6.6) | *(derived)* |
| 11 | Changes requested by the validator | The tab was not flagged | It is read only. Only flagged sections are editable | *(derived)* |
| 12 | KYC Validator opens the tab | Any stage | Fields show, with no Save | *(derived)* |
| 13 | Support or Customer calls the API | Any stage | Only Driving Experience is returned. Contributor gets 403 | *(derived)* |
| 14 | A value is not an active lookup option | Save is tapped | The API rejects it | *(derived)* |
| 15 | Other States was ticked with states chosen | The user unticks Other States | The chosen states are cleared | *(derived)* |
| 16 | Work Location has Same State and Other States ticked | The user saves | Both are saved. The state list excludes the current-address state | *(derived)* |

## 13. New linking questions for the page

None. Page questions 11 to 13 already cover tab gating, 409 conflicts and Aadhaar masking, and are answered in section 9.

## 14. Claude recommendations

| # | Recommendation | Status |
|---|---|---|
| 1 | Keep all option lists and their descriptions in lookup data, not in code | Proposed |
| 2 | Store selected values by lookup key, not by label, so labels can change | Proposed |

## 15. Open questions

| # | Question | Owner | Raised |
|---|---|---|---|
| 1 | Page 6.1 has different Preferences fields (Job duration, Outstation, Long term, Customer language, Job locations). Do these 8 categories replace them? Where does "Customer language" go? | Developer | 2026-12-07 |
| 2 | Only Driver Type is mandatory now. Is that correct? | Developer | 2026-12-07 |
| 3 | "Same State" now uses the Current address State. That State is a text field on Personal Details, so how is it matched to the `state` lookup keys? | Developer | 2026-12-07 |
| 4 | Preferred Shift: select dropdown or checkboxes? | Developer | 2026-12-07 |
| 5 | Is Driving Experience also captured anywhere else (for example the licence)? | Developer | 2026-12-07 |
| 6 | Can Vendor or Company fill this tab? (`TBD` in `roles.md`) | Developer | 2026-12-07 |
| 7 | Are the option lists fixed or managed from lookup data by Admin? | Developer | 2026-12-07 |
| 8 | Does `PUT /preferences` use `updated_at` and return 409, like the personal-details sections? | Developer | 2026-12-07 |
| 9 | Driver Type has no Auto Rickshaw, Bus or Truck driver, though Vehicle Choice has Auto Rickshaw and Commercial / Heavy Vehicle. Add types, or cross-check Driver Type against Vehicle Choice? | Developer | 2026-12-07 |
| 10 | Add "Below ₹10,000" to Expected Salary and "Less than 1 year" to Driving Experience? | Developer | 2026-12-07 |
| 11 | Confirm the review defaults: no draft save, Support and Customer see Driving Experience, Same State uses the Current address | Developer | 2026-12-07 |

## 16. Changelog

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-12-07 | First spec from the job preference categories supplied by the developer. |
| 1.1.0 | 2026-12-07 | Review fixes: removed the draft-save contradiction, no Delete for Admin and Super Admin, Driving Experience visible to Support and Customer, Same State tied to Current address, Work Location allows both, salary boundaries, array storage, answers to page questions 11 to 13, 7 more acceptance criteria, 3 open questions. |

## Appendix: original description

add-a-driver job-preferences

(Categories, options, mandatory flags and the two error messages were supplied by the developer as a table.)
