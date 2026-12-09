---
feature: KYC Notifications
slug: kyc-notifications
page: Add a Driver (../add-a-driver.md, v1.9.0)
status: Draft
version: 1.0.0
created: 2026-12-09
updated: 2026-12-09
roles_source: docs/roles.md (v3.0.0)
---

# KYC Notifications

Part of [Add a Driver](../add-a-driver.md). The shared notification service for this page: one place that queues, sends, retries and logs Email and SMS for every feature. The other features keep ownership of their own business events, recipients and rules; this feature owns delivery. It adds two management screens: a Notification Delivery Log (Admin, Super Admin, and Support read only) and a Notification Template Manager (Admin and Super Admin, English and Hindi). In-app notifications are not in the first release but the service is built so the channel can be added.

## 1. Overview

| Item | Value |
|---|---|
| Purpose | Deliver Email and SMS reliably and consistently for every feature on the page, with managed templates, DLT-compliant SMS, configurable retries, independent channel tracking and a visible delivery log |
| Users | Admin and Super Admin (log, retry, templates). Support (read-only log). Every other role is only a recipient |
| Place on the page | Shared service used by all features. Two new screens outside the form: Notification Delivery Log and Notification Template Manager |
| First release | Yes |

## 2. Roles

Same as page unless listed here.

### 2.1 Role table

| Role | View | Create | Edit | Delete | Notes |
|---|---|---|---|---|---|
| Admin | Delivery log, templates | Templates | Templates, manual retry of failed deliveries | ❌ | `notification.log.view`, `notification.log.retry`, `notification.template.manage` (proposed) |
| Super Admin | Delivery log, templates | Templates | Templates, manual retry | ❌ | Same as Admin |
| Support | Delivery log (read only) | ❌ | ❌ | ❌ | Cannot retry, cannot open the Template Manager for editing |
| Driver | Own notifications are received only | ❌ | ❌ | ❌ | No log access |
| Data Entry Operator, Sales & Marketing, KYC Validator | ❌ | ❌ | ❌ | ❌ | Recipients only, where another feature names them |
| Customer, Contributor | ❌ | ❌ | ❌ | ❌ | Never recipients |
| Vendor, Company | ❌ | ❌ | ❌ | ❌ | Permissions TBD in roles.md |

Whether Support can open the Template Manager to read templates is open question 6. Nobody can delete a template or a log row.

### 2.2 Field visibility (extends page 2.2)

| Field or section | Admin | Super Admin | Support |
|---|---|---|---|
| Event, channel, status, timestamps, attempts | ✅ | ✅ | ✅ |
| Recipient (name, role, masked phone or email) | ✅ | ✅ | ✅ |
| Provider response and failure reason | ✅ | ✅ | ✅ (safe text only) |
| Message content | Rendered text with sensitive values redacted | Same | Same |
| Retry actor and time | ✅ | ✅ | ✅ |
| Template text, variables, DLT details | ✅ edit | ✅ edit | ❌ (open question 6) |
| Provider credentials and sender configuration | ❌ (deployment config) | ❌ | ❌ |

Masking happens in the API, never in the browser.

### 2.3 Roles affected without using the feature

| Event | Who | Channel |
|---|---|---|
| Any business event on the page (KYC, account, payment, document, refund) | The recipients named by the owning feature | Email and SMS, in the recipient's language when a Hindi template exists |
| A delivery fails after the configured retries | Admin, Super Admin (visible in the log) | Notification Delivery Log |

This feature adds no business event of its own. Events and recipients stay with the owning feature (section 3.1).

## 3. Feature breakdown

| # | Step | Detail | Release |
|---|---|---|---|
| 1 | Accept a send request | An owning feature hands over: event key, recipient, variables, idempotency key. The service never decides who gets a message | First |
| 2 | Resolve template | Template for the event, channel and language. Hindi falls back to English when missing | First |
| 3 | Render and queue | Merge variables, store the message in the outbox as `queued` | First |
| 4 | Send | Through the configured Email or SMS provider. Each channel and recipient is a separate record | First |
| 5 | Track | Status, attempts, provider message ID, provider response, failure reason | First |
| 6 | Retry automatically | Configurable attempts and wait times per channel. A sent channel is never resent | First |
| 7 | Delivery Log screen | Search and filter history. Admin and Super Admin retry failed rows. Support reads | First |
| 8 | Template Manager screen | Admin and Super Admin create and edit English and Hindi templates with reusable variables and fallback | First |
| 9 | SMS compliance | Each SMS template carries its registered DLT template ID. Registered sender IDs only | First |
| 10 | In-app channel | Added later. The service keeps channel as a value, not a fixed pair | Later |

### 3.1 Events and who owns them

| Event group | Owner spec |
|---|---|
| Submit, `changes_requested`, `unapproved`, resubmit, new document, approved | [kyc-status-tracking](../kyc-status-tracking/kyc-status-tracking.md) |
| Fee link, payment result, credentials | [consent-and-fee](../consent-and-fee/consent-and-fee.md) |
| Activation, deactivation, suspension, reactivation | [driver-activation](../driver-activation/driver-activation.md) |
| Preferences changed | [job-preferences](../job-preferences/job-preferences.md) |
| Missing document reminders | [missing-document-reminders](../missing-document-reminders/missing-document-reminders.md) |
| Expiry notice, expiry day, grace reminders, expiry suspension, replacement approved | [document-expiry](../document-expiry/document-expiry.md) |
| Refund requested, decided, initiated, processed | [application-refund](../application-refund/application-refund.md) |

Dependencies: every feature above, the OTP flows in personal-details (open question 4), the Driver Profile View page (links to the log, not yet specified), the configured email and SMS providers, DLT registration, Admin and Super Admin sign-in.

## 4. API and routing

### 4.1 Routing

| Item | Value |
|---|---|
| Route | Notification Delivery Log: `/notifications/log`. Template Manager: `/notifications/templates`. Path style follows existing admin routing (check) |
| Added params, anchors or child routes | Log query params: `status`, `channel`, `event`, `driverId`, `from`, `to`, `page`. Template Manager child route `/notifications/templates/:templateId` |
| Who can open | Log: Admin, Super Admin, Support. Template Manager: Admin, Super Admin (Support: open question 6) |
| Not logged in / wrong role | Redirect to `/sign-in?redirect=<url>`. 403 "You don't have access to this page." |
| Back button / unsaved changes | Template editor: route guard and `beforeunload` warning "You have unsaved changes to this template. Leave anyway?" Filters live in the URL so Back keeps them |
| SEO | `noindex` |

### 4.2 API

| Purpose | Method | Path | In page contract | New / existing |
|---|---|---|---|---|
| List delivery log (filters, pagination) | GET | `/notifications` | No | New, added to the page. Admin, Super Admin, Support |
| Delivery detail with attempts | GET | `/notifications/:notificationId` | No | New, added to the page. Same roles |
| Manually retry a failed delivery | POST | `/notifications/:notificationId/retry` | No | New, added to the page. Admin, Super Admin |
| List templates | GET | `/notification-templates` | No | New, added to the page. Admin, Super Admin |
| Create a template | POST | `/notification-templates` | No | New, added to the page. Admin, Super Admin |
| Update a template (uses `updated_at`) | PUT | `/notification-templates/:templateId` | No | New, added to the page. Admin, Super Admin |
| Preview a template with sample data | POST | `/notification-templates/:templateId/preview` | No | New, added to the page. Admin, Super Admin |
| Process the outbox and automatic retries | POST | `/jobs/notifications` | No | New, added to the page. Path follows the existing job convention (check). `CRON_SECRET` only |
| Provider delivery receipts | POST | `/notifications/provider-webhook/:provider` | No | New, proposed (open question 3). Signature verified |
| Send a notification (internal service call, not HTTP) | n/a | `NotificationService.send()` | n/a | New. Used by every feature |

### 4.3 API behaviour

| Concern | Handling |
|---|---|
| Idempotency | Unique key per send: event key, business reference, recipient, channel and cycle, as defined by the owning feature. A repeat returns the original row and creates no new message |
| Independent channels | Email and SMS are separate rows with separate status, attempts and retries. One failing never blocks the other |
| Successful channels | Never resent, by retry or by the job |
| Retry | Configurable maximum attempts and wait times per channel. Retry uses the same row and keeps every attempt |
| Manual retry | Only a `failed` row. A `sent` or `delivered` row returns 409. Actor and time recorded |
| Concurrent retry | `updated_at` check. The second request gets 409 |
| Failure isolation | A notification failure never rolls back or changes any business status in another feature |
| Missing contact | Row is `skipped` or `failed` with a safe reason. The other channel continues |
| Pagination | Log is paged server side, newest first, with filters. No full export in V1 |
| Template save | `updated_at` check. A newer change returns 409 |
| Provider config | From deployment configuration, never hardcoded or editable in a screen |
| Job | `CRON_SECRET` on every call. Re-running creates no duplicate send |
| Role filtering | Fields returned per 2.2. Frontend hiding is not authorization |

## 5. Data

### 5.1 Fields

| Section | Field | Mandatory | Type | Validation |
|---|---|---|---|---|
| Notification | Event key, driver reference, business reference | Yes | Text, references | Event key must exist in the event registry |
| Notification | Recipient (user or driver reference, role) | Yes | Reference | Resolved by the owning feature |
| Notification | Channel | Yes | Enum | `email`, `sms` now. `in_app` later |
| Notification | Template, version, language used | Yes | References | Language falls back to English |
| Notification | Variables (stored without sensitive values) | Yes | JSON | Sensitive values redacted |
| Notification | Status | Yes | Enum | `queued`, `sending`, `sent`, `delivered`, `failed`, `skipped`, `cancelled` |
| Notification | Attempts, next attempt time | Yes | Number, timestamp | Max from configuration |
| Notification | Provider, provider message ID, provider response, failure reason | When sent | Text | Response stored sanitized |
| Notification | Idempotency key | Yes | Text | Unique |
| Notification | Created, sent, delivered times, retry actor and time | Mixed | Timestamps, reference | |
| Template | Event key, channel, language (`en`, `hi`), audience | Yes | Text, enum | One active template per event, channel, language and audience |
| Template | Subject (email), body | Yes | Text | Only declared variables allowed |
| Template | Variables | Yes | List | Each with a name and a sample value |
| Template | DLT template ID and sender ID (SMS) | SMS only | Text | Required before an SMS template can be active |
| Template | Status, version, updated by, updated at | Yes | Mixed | `draft`, `active`, `inactive` |

### 5.2 Tables and migrations

| Table | New / existing | Purpose |
|---|---|---|
| `notifications` | Proposed by the page: this feature defines it | Outbox and delivery log. One row per recipient per channel. The other features' delivery rows are rows here |
| `notification_templates` | New (proposed) | Templates with language, variables, DLT details and version |
| `notification_events` | New (proposed): or a code registry | Event keys and their owner feature |
| `AuditLog` | Existing | Template changes, manual retries, log views |

Provider credentials and retry settings live in deployment configuration, not in these tables. No row is deleted through the app.

### 5.3 Validation

| Rule | Where (app / API / both) |
|---|---|
| English template required for every event and channel | Both |
| Hindi optional. Missing Hindi falls back to English | API |
| Template uses only declared variables, and every required variable is supplied at send time | Both |
| SMS template needs a DLT template ID and a registered sender ID before it is active | Both |
| SMS body matches the registered DLT text format | API |
| Idempotency key unique | API |
| Retry only for `failed`, only Admin or Super Admin | API |
| Role and field access per 2.2 | API |

### 5.4 Sensitive data

| Data | Handling |
|---|---|
| OTPs, passwords, tokens, payment link tokens | Never stored in message content or the log. Variables of this kind are redacted |
| Phone and email | Masked in the log. Looked up at send time |
| Aadhaar number | Never in any template variable, message or log |
| Provider credentials | Deployment configuration only |
| Provider response | Stored sanitized |
| Template edits and retries | Audit logged with actor and time |

## 6. Error handling

Page errors apply. Feature-specific cases:

| Case | What the user sees | Source |
|---|---|---|
| Retry on a delivered or sent row | 409 "This message was already delivered." | *(derived)* |
| Retry by Support or any other role | 403 "You don't have access to this action." | Developer |
| Template saved by someone else first | "This template changed while you were editing it. Review the latest version." | *(derived)* |
| SMS template missing a DLT template ID | "Add the DLT template ID before activating this SMS template." | *(derived)* |
| Template uses an unknown variable | "Variable {{name}} is not allowed for this event." | *(derived)* |
| English template missing for an event | "An English template is required." | *(derived)* |
| No delivery matches the filters | "No notifications match these filters." | *(derived)* |
| Log fails to load | "Couldn't load the delivery log. Try again." with Retry | *(derived)* |
| Provider unavailable | Row stays `queued` or `failed` with "Provider unavailable". Retried automatically | Developer |
| Missing phone or email | Row `skipped` or `failed` with "No valid phone number" or "No valid email address" | Developer |

Source is `Developer` or `*(derived)*`.

## 7. Must have / must not have

### 7.1 Must have

1. One shared notification service for every feature on the page. Individual features keep ownership of their business events.
2. Email and SMS in the first release, with a design that allows an in-app channel later.
3. Configurable email and SMS providers, set at deployment.
4. Centrally managed templates in English and Hindi, with reusable variables and a fallback to English.
5. Indian DLT compliance for SMS: registered sender IDs and approved templates, each SMS template carrying its DLT template ID.
6. Configurable automatic retries. Independent tracking per channel and recipient.
7. Idempotent delivery. A sent or delivered channel is never resent.
8. A Notification Delivery Log with history, status, channel, recipient, attempts, provider response and failure reason.
9. Manual retry of failed deliveries by Admin and Super Admin only. Support read only.
10. A Template Manager for Admin and Super Admin. Support cannot modify templates.
11. Audit log of template changes and manual retries.
12. No sensitive values in messages, logs or the response.
13. Alignment of the retry and delivery rules in the other features with this service, without moving their event ownership.

### 7.2 Must not have

1. Business rules or recipient decisions inside the notification service.
2. A notification failure changing any business status.
3. Resending a channel that already succeeded.
4. Duplicate messages from retries, job reruns or repeated events.
5. Provider credentials or DLT details hardcoded in code.
6. SMS sent without an approved DLT template and a registered sender ID.
7. Support retrying or editing templates.
8. Deleting a template or a log row.
9. OTPs, passwords, tokens or full Aadhaar numbers in content or logs.
10. An in-app channel in the first release.
11. A separate delivery log or retry system inside another feature.

## 8. Reuse

| Item | Value |
|---|---|
| Reusable | Yes. Outbox, templates with languages, DLT-aware SMS, retry and the delivery log work for any project. The events and templates are Mera Driver specific |
| Configurable parts | Providers, languages, retry attempts and wait times, channels, DLT details, event registry, sender IDs |

## 9. Page linking questions

| # | Page question | Answer for this feature |
|---|---|---|
| 1 | Roles and visibility | Section 2. Admin and Super Admin manage. Support reads |
| 2 | Driver vs staff | Driver only receives. Staff screens are Admin, Super Admin and Support only |
| 3 | API endpoints | Section 4.2. Nine new endpoints plus the internal send call |
| 4 | Status changes and notifications | Changes no KYC or account status. It is the delivery path for 2.3 |
| 5 | Editing by stage | Not applicable |
| 6 | Sensitive data and audit | No OTP, token or Aadhaar in content or logs. Retries and template edits audit logged |
| 7 | Browser storage | None. Filters live in the URL |
| 8 | Error cases | Page cases plus section 6 |
| 9 | Progress % | No effect |
| 10 | 360 px and keyboard | Log and Template Manager must work at 360 px and by keyboard. Status is text, not colour only |
| 11 | Tab gating | Not applicable |
| 12 | 409 conflicts | Retry and template save use `updated_at` |
| 13 | Aadhaar masking | Aadhaar never appears |
| 14 | Login or token link | Login for both screens |
| 15 | Confidential fields | Expected Salary never appears in a message or log |
| 16 | Status changes and history | None |
| 17 | Account status | Does not change it |
| 18 | Notifications | This feature is the shared path. Per-feature recipients and events stay in the owning specs |
| 19 | Timers | Retry wait times only. They never reset business timers |
| 20 | Money movement | None. Payment link tokens are redacted from the log |
| 21 | Templates | Every event has English and may have Hindi. SMS needs a DLT-approved template. Template changes audit logged |

## 10. Conflicts with the page

| # | Conflict | Resolution |
|---|---|---|
| 1 | document-expiry sends Email, SMS and in-app. This feature ships Email and SMS only | Update the page and document-expiry: in-app deferred. Both are edited with this spec |
| 2 | The page 2.3 rows for document-expiry list in-app | Update the page: in-app removed from 2.3 |
| 3 | Retry and delivery rules are defined separately in missing-document-reminders, document-expiry and consent-and-fee, with their own retry endpoints | Align: all use this service. Their business events and recipients stay unchanged. Open question 1 asks whether the two feature retry endpoints stay |
| 4 | The page lists `notifications` as one proposed table with no templates | Update the page: `notifications` defined here, `notification_templates` added |
| 5 | The two screens have no route on the page | Update the page: two related pages and the API rows added |
| 6 | The page has no preferred notification language, but templates are English and Hindi | Leave as open question 2 |
| 7 | Page open question 18 and personal-details send OTP by SMS. It is unclear whether OTP goes through this service | Leave as open question 4 |
| 8 | Support: consent-and-fee hides payment references. The log could expose them | Content is redacted. No payment link tokens or references in the log |
| 9 | The page says SMS DLT registration should start early (risk 6) | Update the page: a deployment requirement, tracked here |

## 11. Impact analysis

| Area | Impact |
|---|---|
| Frontend | Delivery Log screen (filters, paging, detail, retry). Template Manager (list, editor, preview, language tabs, variable list). 360 px and keyboard. `noindex` |
| Backend | Notification service, outbox worker and retry, provider adapters (email, SMS), template resolution and fallback, DLT checks, delivery receipts, audit, migration of the other features' sends to this service |
| API | Nine new endpoints plus an internal send call |
| Database | `notifications`, `notification_templates`, event registry. Indexes on status, next attempt, idempotency key and driver |
| Error handling | Provider down, missing contact, template and DLT validation, retry conflicts |
| QA | Idempotent sends, independent channels, retry limits, no resend of success, Hindi fallback, DLT rule, variable validation, redaction, role access, 409s, provider failure, other features switched to this service |

## 12. Acceptance criteria

| # | Given | When | Then | Source |
|---|---|---|---|---|
| 1 | A feature raises a business event | It calls the service | The message is queued and sent, and the feature keeps ownership of the event and recipients | *(derived)* |
| 2 | Email and SMS for one recipient | One fails | The other still sends and each is tracked separately | *(derived)* |
| 3 | A delivery fails | The configured retries run | It retries with the set attempts and waits, then stays `failed` | *(derived)* |
| 4 | A channel has already succeeded | A retry or job runs | It is not resent | *(derived)* |
| 5 | The same send request arrives twice | It is processed | One message is created | *(derived)* |
| 6 | A Hindi template exists | The recipient prefers Hindi | The Hindi template is used | *(derived)* |
| 7 | No Hindi template exists | The message is built | The English template is used | *(derived)* |
| 8 | An SMS template without a DLT template ID | Admin activates it | It is blocked with a message | *(derived)* |
| 9 | An SMS send | It is sent | It uses an approved DLT template and a registered sender ID | *(derived)* |
| 10 | Admin or Super Admin open the log | They filter by status, channel, event, driver or date | Matching rows show with recipient, attempts, provider response and failure reason | *(derived)* |
| 11 | Support opens the log | They view it | It is read only with no retry button | *(derived)* |
| 12 | A failed delivery | Admin or Super Admin retry it | Only that row is retried, with actor and time recorded | *(derived)* |
| 13 | A delivered row | A retry is attempted | The API returns 409 | *(derived)* |
| 14 | Support or another role | They retry or edit a template | The API returns 403 | *(derived)* |
| 15 | Admin or Super Admin edit a template | They save it | A new version is stored and the change is audit logged | *(derived)* |
| 16 | A template uses an undeclared variable | It is saved | It is blocked | *(derived)* |
| 17 | Two admins edit the same template | The second saves | It returns 409 | *(derived)* |
| 18 | A message with an OTP, password, token or Aadhaar number | It is logged | Those values are not stored or shown | *(derived)* |
| 19 | A recipient has no valid phone or email | The send runs | That channel is `skipped` or `failed` with a safe reason and the other continues | *(derived)* |
| 20 | A notification fails | Any time | No KYC, account, document or payment status changes | *(derived)* |
| 21 | The outbox job is called | The secret is wrong or the job reruns | A wrong secret gets 401. A rerun creates no duplicates | *(derived)* |
| 22 | document-expiry sends a notice | It is sent | It goes by Email and SMS only. In-app is not sent in V1 | *(derived)* |
| 23 | Another feature's retry rules | They are reviewed | They use this service without changing their business events | *(derived)* |

## 13. New linking questions for the page

1. Does this feature add or change a notification template, in which languages, and does an SMS need a new DLT-approved template?

## 14. Claude recommendations

Suggestions only. Not requirements until the developer accepts them.

| # | Recommendation | Status |
|---|---|---|
| 1 | Read delivery receipts from the SMS provider so "delivered" means the handset received it, not just that the provider accepted it | Proposed |
| 2 | Keep each template version so an old log row can show exactly what was sent | Proposed |
| 3 | Send SMS only in a daytime window, with an exception for security messages | Proposed |
| 4 | Add a "send test" to the template preview, to a number Admin enters | Proposed |
| 5 | Show a failure count on the Driver Profile View that links to the log filtered to that driver | Proposed |
| 6 | Use the transactional SMS category in the DLT registration | Proposed |
| 7 | Alert Admin when failures cross a threshold in an hour, so a provider outage is noticed | Proposed |

## 15. Open questions

| # | Question | Owner | Raised |
|---|---|---|---|
| 1 | Do the feature-specific retry endpoints (document reminders and document expiry) stay, or does everything use `/notifications/:id/retry`? | Developer | 2026-12-09 |
| 2 | Where is a recipient's preferred language kept? The page has spoken languages but no notification language. Do staff always get English? | Developer | 2026-12-09 |
| 3 | Do the chosen providers send delivery receipts, and is `delivered` required, or is `sent` enough? | Developer | 2026-12-09 |
| 4 | Do OTP messages (phone verification, sign-in) go through this service? They need DLT templates and the code must never be logged | Developer | 2026-12-09 |
| 5 | Which email and SMS providers, and is a backup provider needed? | Developer | 2026-12-09 |
| 6 | May Support open the Template Manager to read templates? | Developer | 2026-12-09 |
| 7 | How many retries, how far apart, and do they differ for email and SMS? | Developer | 2026-12-09 |
| 8 | How long are log rows retained, given the DPDP review (page risk 2)? | Developer | 2026-12-09 |
| 9 | Should template changes need a second person's approval, especially SMS, which must match the DLT-approved text? | Developer | 2026-12-09 |
| 10 | Is the outbox worker part of the daily job or a continuous process? A daily run alone is too slow for retries | Developer | 2026-12-09 |

## 16. Changelog

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-12-09 | First spec from the developer's final decisions (Option D). Acceptance criteria derived from them. |

## Appendix: original description

Confirmed — **Option D**.

The feature will include two dedicated management screens:

1\. **Notification Delivery Log**

- View notification history, delivery status, channel, recipient, attempts, provider response, and failure reason.
- Admin and Super Admin can manually retry failed deliveries.
- Support has read-only access.

2\. **Notification Template Manager**

- Admin and Super Admin can manage English and Hindi templates.
- Support cannot modify templates.
- Templates support reusable variables and language fallback.

## **All six questions are complete**

### **Final decisions — KYC Notifications (#10)**

| Area               | Confirmed decision                                                 |
| ------------------ | ------------------------------------------------------------------ |
| Scope              | Shared notification delivery infrastructure                        |
| Event ownership    | Individual features retain ownership of their business events      |
| Channels           | Email and SMS initially; extensible for in-app later               |
| Providers          | Configurable email and SMS providers                               |
| Templates          | Centrally managed, English and Hindi                               |
| SMS compliance     | Indian DLT registration, approved templates, registered sender IDs |
| Failure handling   | Configurable automatic retries; independent channel tracking       |
| Manual retry       | Admin and Super Admin only                                         |
| Support access     | Read-only delivery logs                                            |
| Management screens | Notification Delivery Log and Template Manager                     |

**Important specification alignment points:**

- Document Expiry currently includes in-app notifications. This conflicts with the initial Email + SMS scope and must be explicitly addressed.
- Existing feature-specific retry and delivery rules must be consolidated or aligned with this shared service, without changing their business-event ownership.
- The notification service must use idempotent delivery and must not resend successful channels.
- DLT registration and provider configuration must be deployment requirements, not hardcoded assumptions.

The requirements for **KYC Notifications (#10)** are now defined.
