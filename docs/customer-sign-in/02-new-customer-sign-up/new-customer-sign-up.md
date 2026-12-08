---
feature: New customer sign-up
slug: new-customer-sign-up
page: Customer Sign-in and Sign-up (../customer-sign-in.md, v1.0.1)
status: Specified
version: 1.0.1
created: 2026-12-08
updated: 2026-12-08
roles_source: docs/roles.md (v3.0.0)
---

# New customer sign-up

Part of [Customer Sign-in and Sign-up](../customer-sign-in.md). When a verified OTP belongs to a mobile number with no account, the visitor gives a First Name and accepts the terms, the Customer account is created and they land signed in.

## 1. Overview

| Item | Value |
|---|---|
| Purpose | Let a customer register directly, with the least effort |
| Users | Visitor with a mobile number that has no account |
| Place on the page | Step 3 of the sign-in screen, shown only for a new mobile |
| First release | Yes |

## 2. Roles

Same as page unless listed here.

### 2.1 Role table

| Role | View | Create | Edit | Delete | Notes |
|---|---|---|---|---|---|
| Visitor | ✅ | Own account | ❌ | ❌ | roles.md 3.2: Customer creates own account |
| Admin, Super Admin, all staff | ❌ | ❌ | ❌ | ❌ | No staff role creates a customer |

### 2.2 Field visibility

Same as page 2.2.

### 2.3 Roles affected without using the feature

| Event | Who | Channel |
|---|---|---|
| Account created | Customer | SMS welcome *(derived)* |
| Account created | Admin, Super Admin | None. They can view it per roles.md 3.2 |

## 3. Feature breakdown

| # | Step | Detail | Release |
|---|---|---|---|
| 1 | Mobile verified by OTP | Same steps as sign-in. The API sees no account for this mobile | First |
| 2 | Ask First Name and consent | First Name required. Terms and Privacy tick box required | First |
| 3 | Create the account | `POST /customers` with First Name, verified mobile and consent | First |
| 4 | Sign in | Session cookie set, redirect to `redirect` or `/` | First |

Dependencies: Sign in with mobile OTP (steps 1 to 2), Session and sign out.

## 4. API and routing

### 4.1 Routing

| Item | Value |
|---|---|
| Route | `/sign-up` or the same modal as sign-in |
| Added params, anchors or child routes | None |
| Back button / unsaved changes | Back from the First Name step does not cancel the verified OTP for 10 minutes *(derived)* |

### 4.2 API

| Purpose | Method | Path | In page contract | New / existing |
|---|---|---|---|---|
| Verify OTP (returns "new mobile, name needed" signal with a short-lived signup token) | POST | `/auth/otp/verify` | Yes | New (reconcile) |
| Create account (First Name, consent, signup token) | POST | `/customers` | Yes | New |

### 4.3 API behaviour

| Concern | Handling |
|---|---|
| Double submit | Create button disabled. API is idempotent on the signup token |
| Duplicate | If the mobile already exists the flow becomes a normal sign-in |
| Race | Two sign-ups for one mobile: the second gets a normal sign-in |
| Slow API | Spinner. After 15 seconds "Couldn't create your account. Try again." |

## 5. Data

### 5.1 Fields

| Section | Field | Mandatory | Type | Validation |
|---|---|---|---|---|
| Sign up | First Name | Yes | Text | Letters only, min 2 chars |
| Sign up | Terms and Privacy consent | Yes | Checkbox | Must be ticked. Text version and time recorded |
| Sign up (from OTP step) | Mobile Number | Yes | Phone | Already verified |

Inline messages: `"First Name is required"`, `"Enter a valid first name (letters only, min 2 characters)"`, `"Please accept the Terms and Privacy Policy to continue"`.

### 5.2 Tables and migrations

| Table | New / existing | Purpose |
|---|---|---|
| `Customer` | Existing: reconcile | The new account |
| `customer_consents` | New (proposed) | Consent text version, time, IP |
| `AuditLog` | Existing | Account creation |

### 5.3 Validation

| Rule | Where |
|---|---|
| First Name rule | Both |
| Consent ticked | Both |
| Mobile not already registered at creation | API |
| Signup token valid, single use, 10 minutes | API |

### 5.4 Sensitive data

| Data | Handling |
|---|---|
| Mobile | Masked on screen, memory only |
| Signup token | Single use, expires in 10 minutes, not logged |
| Consent | Stored with text version and time |

## 6. Error handling

Page errors apply. Feature-specific cases:

| Case | What the user sees | Source |
|---|---|---|
| Consent not ticked | "Please accept the Terms and Privacy Policy to continue" | *(derived)* |
| Signup token expired | "Your session timed out. Enter your mobile number again." | *(derived)* |
| Mobile registered meanwhile | Signed in normally, no error | *(derived)* |
| Account creation failed | "Couldn't create your account. Try again." with Retry | *(derived)* |

## 7. Must have / must not have

### 7.1 Must have

1. Only First Name, the verified mobile and consent are needed to register.
2. Consent recorded with text version.
3. Account creation audit logged.

### 7.2 Must not have

1. Email, address or date of birth required at sign-up.
2. Staff creating the account.
3. Account created before the OTP is verified.

## 8. Reuse

| Item | Value |
|---|---|
| Reusable | Partly |
| Configurable parts | Consent text |

## 9. Page linking questions

| # | Page question | Answer for this feature |
|---|---|---|
| 1 | Roles and what each sees | 2.1 and 2.2 |
| 2 | Visitor vs signed in | Only visitors reach it |
| 3 | APIs | 4.2, in the page contract |
| 4 | State changes and notifications | Creates account and session. SMS welcome |
| 5 | Limits | Same OTP limits as sign-in |
| 6 | Sensitive data and audit | 5.4. Creation audit logged |
| 7 | Browser storage | None |
| 8 | Errors | Page errors plus section 6 |
| 9 | 360 px and keyboard | Yes |
| 10 | Enumeration and open redirect | Same send response before this step. `redirect` same-site only |

## 10. Conflicts with the page

None.

## 11. Impact analysis

| Area | Impact |
|---|---|
| Frontend | First Name and consent step |
| Backend | Signup token, account creation, consent record, SMS welcome |
| API | 2 endpoints, both in contracts |
| Database | `customer_consents`, `Customer` |
| Error handling | 4 feature cases plus page cases |
| QA | New number, existing number race, expired token, missing consent, keyboard, 360 px |

## 12. Acceptance criteria

| # | Given | When | Then | Source |
|---|---|---|---|---|
| 1 | A verified mobile with no account | First Name and consent are given | The account is created and the Customer is signed in | *(derived)* |
| 2 | First Name empty | Continue is tapped | "First Name is required" appears | *(derived)* |
| 3 | Consent not ticked | Continue is tapped | The consent message appears and nothing is created | *(derived)* |
| 4 | Signup token older than 10 minutes | Create is tapped | "Your session timed out. Enter your mobile number again." appears | *(derived)* |
| 5 | The mobile registered in another tab meanwhile | Create is tapped | The Customer is signed in to the existing account | *(derived)* |
| 6 | Account created | It succeeds | Consent version, time and an audit row are stored | *(derived)* |

## 13. New linking questions for the page

None.

## 14. Claude recommendations

| # | Recommendation | Status |
|---|---|---|
| 1 | Ask only First Name at sign-up | Proposed |

## 15. Open questions

| # | Question | Owner | Raised |
|---|---|---|---|
| 1 | Is First Name the only thing asked at sign-up? | Developer | 2026-12-08 |
| 2 | Terms and Privacy consent: who writes the text, is it versioned? (page open question 5) | Developer | 2026-12-08 |

## 16. Changelog

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-12-08 | First spec. |
| 1.0.1 | 2026-12-08 | Removed account defaults (type, source, verification, status). |

## Appendix: original description

Customers can register directly (derived from: "in want the flow of customer from signin signup beacuase customer can register directly").
