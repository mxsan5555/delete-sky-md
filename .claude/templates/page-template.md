---
page: {{page_name}}
slug: {{page_slug}}
app: {{app_name}}
status: {{status}}
version: {{version}}
created: {{created_date}}
updated: {{updated_date}}
roles_source: docs/roles.md (v{{roles_version}})
---

# {{page_name}}

{{one_paragraph_purpose}}

## 1. Overview

| Item | Value |
|---|---|
| Purpose | {{purpose}} |
| Primary users | {{primary_users}} |
| Labels per role | {{labels_per_role}} |
| Stack | {{stack}} |
| First release | {{first_release_scope}} |

## 2. Roles

Role definitions and role-to-role CRUD live in `docs/roles.md`. This section covers only what is specific to this page.

### 2.1 Role matrix on this page

| Role | View | Create | Edit | Delete | Export | Change status |
|---|---|---|---|---|---|---|
| {{role}} | {{view}} | {{create}} | {{edit}} | {{delete}} | {{export}} | {{change_status}} |

### 2.2 Field and section visibility

| Section | {{role_columns}} |
|---|---|
| {{section}} | {{visibility_per_role}} |

### 2.3 Roles affected without opening the page

| Event | Who is notified | Channel |
|---|---|---|
| {{event}} | {{recipients}} | {{channel}} |

## 3. Features

### 3.1 Feature index

| # | Feature | Slug | Release | Shared with | Status | Spec |
|---|---|---|---|---|---|---|
| {{n}} | {{feature_name}} | `{{feature_slug}}` | {{release}} | {{shared_with}} | Not started | [{{feature_slug}}](./{{feature_slug}}/{{feature_slug}}.md) |

### 3.2 Related pages (out of this page)

| Page | Slug | Why separate |
|---|---|---|
| {{related_page}} | `{{related_slug}}` | {{reason}} |

## 4. Routing

| Item | Value |
|---|---|
| Routes | {{routes}} |
| Path params | {{path_params}} |
| Query params | {{query_params}} |
| Who can open | {{route_access}} |
| Not logged in | {{unauthenticated_behaviour}} |
| Wrong role | {{forbidden_behaviour}} |
| Not found | {{not_found_behaviour}} |
| Back button / unsaved changes | {{back_button_behaviour}} |
| Deep links (mobile) | {{deep_links}} |
| SEO | {{seo}} |

## 5. API

| Purpose | Method | Path | New / existing | Roles |
|---|---|---|---|---|
| {{api_purpose}} | {{method}} | `{{path}}` | {{new_or_existing}} | {{api_roles}} |

API notes (pagination, versioning, uploads, webhooks): {{api_notes}}

## 6. Data

### 6.1 Fields

| Section | Field | Mandatory | Type | Validation |
|---|---|---|---|---|
| {{section}} | {{field}} | {{mandatory}} | {{type}} | {{validation_rule}} |

### 6.2 Tables and migrations

| Table | New / existing | Purpose |
|---|---|---|
| {{table}} | {{new_or_existing}} | {{table_purpose}} |

### 6.3 Validation

| Rule | Where (app / API / both) |
|---|---|
| {{rule}} | {{where}} |

### 6.4 Sensitive data

| Data | Handling (masking, encryption, storage, audit) |
|---|---|
| {{sensitive_data}} | {{handling}} |

### 6.5 Client-side storage

| Data | Where | Why |
|---|---|---|
| {{data}} | {{storage}} | {{reason}} |

## 7. Error handling

| Case | What the user sees | Source |
|---|---|---|
| No internet | {{offline_message}} | {{source}} |
| Invalid input | {{invalid_input_message}} | {{source}} |
| Not allowed (403) | {{forbidden_message}} | {{source}} |
| Not found (404) | {{not_found_message}} | {{source}} |
| Server error (5xx) | {{server_error_message}} | {{source}} |
| Timeout | {{timeout_message}} | {{source}} |
| {{page_specific_case}} | {{message}} | {{source}} |

Source is `Developer` or `*(derived)*`. Derived rows need review.

## 8. Must have / must not have

### 8.1 Must have

1. {{must_have}}

### 8.2 Must not have

1. {{must_not_have}}

## 9. Reuse

| Item | Value |
|---|---|
| Generic template | {{reuse_yes_no_partly}} |
| Configurable parts | {{configurable_parts}} |

## 10. Impact analysis

| Area | Impact |
|---|---|
| Frontend | {{frontend_impact}} |
| Backend | {{backend_impact}} |
| API | {{api_impact}} |
| Database | {{database_impact}} |
| Error handling | {{error_handling_impact}} |
| QA | {{qa_impact}} |

## 11. Linking questions (every feature spec must answer these)

1. {{linking_question}}

## 12. Risks and gaps

| # | Risk or gap | Impact | Suggested mitigation |
|---|---|---|---|
| {{n}} | {{risk}} | {{impact}} | {{mitigation}} |

## 13. Claude recommendations

Suggestions only. Not requirements until the developer accepts them.

| # | Recommendation | Status |
|---|---|---|
| {{n}} | {{recommendation}} | {{proposed_or_accepted}} |

## 14. Open questions

| # | Question | Owner | Raised |
|---|---|---|---|
| {{n}} | {{question}} | {{owner}} | {{date}} |

## 15. Changelog

| Version | Date | Change |
|---|---|---|
| {{version}} | {{date}} | {{change}} |

## Appendix: original description

{{original_description_unedited}}
