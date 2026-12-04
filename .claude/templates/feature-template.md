---
feature: {{feature_name}}
slug: {{feature_slug}}
page: {{page_name}} (../{{page_slug}}.md, v{{page_version}})
status: {{status}}
version: {{version}}
created: {{created_date}}
updated: {{updated_date}}
roles_source: docs/roles.md (v{{roles_version}})
---

# {{feature_name}}

Part of [{{page_name}}](../{{page_slug}}.md). {{one_paragraph_purpose}}

## 1. Overview

| Item | Value |
|---|---|
| Purpose | {{purpose}} |
| Users | {{users}} |
| Place on the page | {{place_on_page}} |
| First release | {{first_release}} |

## 2. Roles

Same as page unless listed here.

### 2.1 Role table

| Role | View | Create | Edit | Delete | Notes |
|---|---|---|---|---|---|
| {{role}} | {{view}} | {{create}} | {{edit}} | {{delete}} | {{notes}} |

### 2.2 Field visibility (only what differs from or extends the page)

| Field or section | {{role_columns}} |
|---|---|
| {{field}} | {{visibility_per_role}} |

### 2.3 Roles affected without using the feature

| Event | Who | Channel |
|---|---|---|
| {{event}} | {{who}} | {{channel}} |

## 3. Feature breakdown

| # | Step | Detail | Release |
|---|---|---|---|
| {{n}} | {{step}} | {{detail}} | {{release}} |

Dependencies: {{dependencies}}

## 4. API and routing

### 4.1 Routing

| Item | Value |
|---|---|
| Route | {{route}} |
| Added params, anchors or child routes | {{route_additions}} |
| Back button / unsaved changes | {{back_behaviour}} |

### 4.2 API

| Purpose | Method | Path | In page contract | New / existing |
|---|---|---|---|---|
| {{purpose}} | {{method}} | `{{path}}` | {{in_page_contract}} | {{new_or_existing}} |

### 4.3 API behaviour

| Concern | Handling |
|---|---|
| {{concern}} | {{handling}} |

## 5. Data

### 5.1 Fields

| Section | Field | Mandatory | Type | Validation |
|---|---|---|---|---|
| {{section}} | {{field}} | {{mandatory}} | {{type}} | {{validation}} |

### 5.2 Tables and migrations

| Table | New / existing | Purpose |
|---|---|---|
| {{table}} | {{new_or_existing}} | {{purpose}} |

### 5.3 Validation

| Rule | Where (app / API / both) |
|---|---|
| {{rule}} | {{where}} |

### 5.4 Sensitive data

| Data | Handling |
|---|---|
| {{data}} | {{handling}} |

## 6. Error handling

Page errors apply. Feature-specific cases:

| Case | What the user sees | Source |
|---|---|---|
| {{case}} | {{message}} | {{source}} |

Source is `Developer` or `*(derived)*`.

## 7. Must have / must not have

### 7.1 Must have

1. {{must_have}}

### 7.2 Must not have

1. {{must_not_have}}

## 8. Reuse

| Item | Value |
|---|---|
| Reusable | {{reuse}} |
| Configurable parts | {{configurable_parts}} |

## 9. Page linking questions

| # | Page question | Answer for this feature |
|---|---|---|
| {{n}} | {{page_question}} | {{answer}} |

## 10. Conflicts with the page

| # | Conflict | Resolution |
|---|---|---|
| {{n}} | {{conflict}} | {{resolution}} |

## 11. Impact analysis

| Area | Impact |
|---|---|
| Frontend | {{frontend}} |
| Backend | {{backend}} |
| API | {{api}} |
| Database | {{database}} |
| Error handling | {{error_handling}} |
| QA | {{qa}} |

## 12. Acceptance criteria

| # | Given | When | Then | Source |
|---|---|---|---|---|
| {{n}} | {{given}} | {{when}} | {{then}} | {{source}} |

## 13. New linking questions for the page

1. {{new_linking_question}}

## 14. Claude recommendations

Suggestions only. Not requirements until the developer accepts them.

| # | Recommendation | Status |
|---|---|---|
| {{n}} | {{recommendation}} | {{status}} |

## 15. Open questions

| # | Question | Owner | Raised |
|---|---|---|---|
| {{n}} | {{question}} | {{owner}} | {{date}} |

## 16. Changelog

| Version | Date | Change |
|---|---|---|
| {{version}} | {{date}} | {{change}} |

## Appendix: original description

{{original_description_unedited}}
