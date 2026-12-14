---
feature: Preferences tab
slug: job-preferences
page: Add a Driver (../add-a-driver.md, v2.1.0)
status: Specified
version: 2.1.0
updated: 2026-12-11
roles_source: docs/roles.md (v3.1.0)
---

# Preferences tab

Tab 3. Records where and how the driver wants to work, for job matching after activation. After saving, Next opens the submit step.

| Where | `tab=preferences`, after Personal Details and Documents are complete |
|---|---|
| Users | Driver, DEO, Sales & Marketing, Admin, Super Admin (edit). KYC Validator, Support (view) |
| Release | First |

## 1. Roles

| Role | Can do | Notes |
|---|---|---|
| Driver, DEO, Admin, Super Admin | View, edit | When active: saved at once, no review |
| Sales & Marketing | Edit in `draft` and flagged items | View only after approval |
| KYC Validator, Support | View | |
| Customer, Contributor | ❌ | |

Visibility: every field is visible to every role with access. Nothing is confidential.

Notifications: preferences changed on an active driver go to Admin, Super Admin and Support (channel: open question 1).

## 2. Flow

1. Choose the preferences. At least 1 vehicle is required.
2. One Save for the whole tab.
3. Next opens the submit step.
4. Locked in `submitted` and `under_review`. On `changes_requested`, editable only if this tab is flagged.
5. When the driver is active: saved directly and logged.

## 3. API

| Purpose | Method | Path |
|---|---|---|
| Load | GET | `/drivers/:driverId` |
| Save the tab | PUT | `/drivers/:driverId/preferences` |
| Options (`shift`, `duration`, `vehicle`, `state`) | GET | `/lookups/:type` |

Behaviour:
- Save is disabled while saving. 409 on an `updated_at` conflict. Timeout after 15 seconds.
- Options come only from lookups. The API stores lookup keys, not labels.
- Opening the tab too early redirects to the first incomplete tab.

## 4. Data

| Field | Required | Rule |
|---|---|---|
| Preferred area: city or locality | No | Max 80 |
| Preferred area: PIN codes | No | Up to 5, 6 digits each, no duplicates |
| Shift | No | Hourly, Day, Night, Full day (24 hours) |
| Duration | No | 1 day, 2 to 5 days, 6 to 30 days, More than 30 days |
| Vehicle | Yes, at least 1 | Two wheeler, Three wheeler (auto), Car, Light commercial (tempo, pickup), Bus, Truck or heavy vehicle, Industrial or construction, Other (text, max 50) |
| Preferred states | No | State lookup, multi-select |

Not on this tab:
- Languages and driving experience: they come from Personal Details.
- Expected salary.

Tables:
- `driver_preferences`: one row per driver.
- `driver_preference_values`: one row per selected option or PIN code.
- Also `MasterListItem` and `AuditLog`.

Validation (Both = app + API):
- At least 1 vehicle (Both)
- "Other" needs text (Both)
- PIN code rules (Both)
- Valid lookup keys (API)
- Stage locks (API)

Sensitive: none. Every save is audit logged with old and new values.

## 5. Errors

| Case | Message |
|---|---|
| No vehicle | "Select at least one vehicle." |
| Other without text | "Tell us which other vehicle." |
| Bad PIN | "Enter a 6-digit PIN code." |
| Too many PINs | "Add up to 5 PIN codes." |
| Locked | "Preferences are locked while your application is being reviewed." |
| 409 | "Someone else updated this section. Reload to see the latest." |
| Bad option | "Choose a valid option." |

## 6. Rules

Must:
1. Options from lookups only.
2. At least 1 vehicle.
3. Saved at once on active drivers, with no review.

Must not:
1. Job matching (a separate feature).
2. Hard-coded options.
3. A language or salary field.

## 7. Acceptance criteria

| # | Given / When | Then |
|---|---|---|
| 1 | No vehicle, Save | Blocked |
| 2 | Sixth PIN code added | Blocked |
| 3 | `under_review`, edit attempted | Locked |
| 4 | Active driver changes the shift | Saved, logged, Admin, Super Admin and Support notified |
| 5 | Sales & Marketing opens the tab after approval | Read only |

## 8. Open questions

| # | Question | Raised |
|---|---|---|
| 1 | Which channel carries the preference-change notice? | 2026-12-08 |
| 5 | Did "Near by" mean a locality and PIN codes (as specified), or a distance from home? | 2026-12-11 |

Claude recommendations (proposed):
- Notify once per save.
- Keep retired lookup keys readable.
- Warn when a vehicle is not covered by the licence class.

## 9. Changelog

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-12-08 | First spec (8 groups) |
| 2.0.0 | 2026-12-11 | Replaced by area, shift, duration, vehicle and states. Salary removed |
| 2.1.0 | 2026-12-11 | Condensed. No requirement changed |

Original description: [job-preferences-source.md](job-preferences-source.md)
