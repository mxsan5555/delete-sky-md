---
feature: Sign in with mobile OTP
slug: sign-in-otp
page: Customer Sign-in and Sign-up (../customer-sign-in.md, v1.0.1)
status: Specified
version: 1.0.1
created: 2026-12-08
updated: 2026-12-08
roles_source: docs/roles.md (v3.0.0)
---

# Sign in with mobile OTP

Part of [Customer Sign-in and Sign-up](../customer-sign-in.md). A returning Customer enters a mobile number, receives a 6-digit OTP by SMS, enters it and is signed in.

## 1. Overview

| Item | Value |
|---|---|
| Purpose | Sign in an existing Customer without a password |
| Users | Visitor with an existing Customer account |
| Place on the page | Steps 1 (mobile) and 2 (OTP) of the sign-in screen or modal |
| First release | Yes |

## 2. Roles

Same as page unless listed here.

### 2.1 Role table

| Role | View | Create | Edit | Delete | Notes |
|---|---|---|---|---|---|
| Visitor | ✅ | Session | ❌ | ❌ | Becomes a Customer session on success |
| Customer | Redirected away | ❌ | ❌ | ❌ | Already signed in |
| All other roles | ❌ | ❌ | ❌ | ❌ | Own entry (page open question 2) |

### 2.2 Field visibility

Same as page 2.2. Mobile is masked on the OTP step.

### 2.3 Roles affected without using the feature

| Event | Who | Channel |
|---|---|---|
| OTP requested | Mobile number owner | SMS *(derived)* |
| Sign-in from a new device | Customer | SMS *(derived)* |

## 3. Feature breakdown

| # | Step | Detail | Release |
|---|---|---|---|
| 1 | Enter mobile | 10 digits. "Send OTP" | First |
| 2 | Send OTP | `POST /auth/otp/send`. Same response whether or not the number has an account | First |
| 3 | Enter OTP | 6 digits, auto-fill where the device allows, resend after 30 seconds | First |
| 4 | Verify | `POST /auth/otp/verify`. Known mobile: session cookie set | First |
| 5 | Return | To `redirect` or `/`. Header shows the account menu | First |

Dependencies: New customer sign-up (when the mobile is unknown, verify returns a signup token and the flow continues there), Session and sign out.

## 4. API and routing

### 4.1 Routing

| Item | Value |
|---|---|
| Route | `/sign-in?redirect=` or the modal over any public page |
| Added params, anchors or child routes | None |
| Back button / unsaved changes | Back from OTP step goes to the mobile step |

### 4.2 API

| Purpose | Method | Path | In page contract | New / existing |
|---|---|---|---|---|
| Send OTP | POST | `/auth/otp/send` | Yes | New (reconcile) |
| Verify OTP | POST | `/auth/otp/verify` | Yes | New (reconcile) |

### 4.3 API behaviour

| Concern | Handling |
|---|---|
| Double submit | Buttons disabled while the request runs |
| OTP | 6 digits, 10 minutes, single use, stored hashed |
| Limits | Max 5 sends per hour per mobile, max 5 wrong codes per OTP, rate limit per IP |
| Enumeration | Same response and timing class for known and new numbers on send |
| Slow API | Spinner. After 15 seconds "Couldn't sign you in. Try again." |

## 5. Data

### 5.1 Fields

| Section | Field | Mandatory | Type | Validation |
|---|---|---|---|---|
| Sign in | Mobile Number | Yes | Phone | `/^\d{10}$/` |
| Sign in | OTP | Yes | 6 digits | Numeric, exactly 6 |

Inline messages: empty mobile `"Mobile number is required"`, invalid `"Enter a valid 10-digit mobile number"`, empty OTP `"Enter the 6-digit code"`.

### 5.2 Tables and migrations

| Table | New / existing | Purpose |
|---|---|---|
| `otp_challenges` | New (proposed) | Hashed OTP, expiry, attempts |
| `sessions` | New or existing | Session created on success |
| `AuditLog` | Existing | Sign-ins and failures |

### 5.3 Validation

| Rule | Where |
|---|---|
| Mobile and OTP format | Both |
| Expiry, attempts, send limits | API |

### 5.4 Sensitive data

| Data | Handling |
|---|---|
| OTP | Hashed, never logged or returned |
| Mobile | Masked on screen, memory only |

## 6. Error handling

Page errors apply. Feature-specific cases:

| Case | What the user sees | Source |
|---|---|---|
| Wrong OTP | "That code is not correct. Try again." | *(derived)* |
| OTP expired | "This code has expired. Request a new one." | *(derived)* |
| Too many sends | "Too many requests. Try again in 1 hour." | *(derived)* |
| Too many wrong codes | "Too many wrong attempts. Request a new code." | *(derived)* |

## 7. Must have / must not have

### 7.1 Must have

1. OTP limits enforced in the API.
2. Identical send response for known and new numbers.
3. Resend with a visible timer.
4. Every attempt audit logged.

### 7.2 Must not have

1. Password login.
2. OTP in logs, URLs or storage.
3. Telling the visitor whether the number is registered.

## 8. Reuse

| Item | Value |
|---|---|
| Reusable | Yes: same OTP service as the Driver phone OTP |
| Configurable parts | OTP length, expiry, limits, SMS template |

## 9. Page linking questions

| # | Page question | Answer for this feature |
|---|---|---|
| 1 | Roles and what each sees | 2.1 and 2.2 |
| 2 | Visitor vs signed in | Signed-in Customer is redirected away |
| 3 | APIs | 4.2, in the page contract |
| 4 | State changes and notifications | Creates a session. SMS with the OTP |
| 5 | Limits | 5 sends per hour, 5 wrong codes per OTP |
| 6 | Sensitive data and audit | 5.4. Every attempt audit logged |
| 7 | Browser storage | None |
| 8 | Errors | Page errors plus section 6 |
| 9 | 360 px and keyboard | Yes. OTP field uses `autocomplete="one-time-code"` |
| 10 | Enumeration and open redirect | Same send response. `redirect` is same-site only |

## 10. Conflicts with the page

None.

## 11. Impact analysis

| Area | Impact |
|---|---|
| Frontend | Mobile and OTP steps, resend timer, error messages |
| Backend | OTP generate, hash, verify, limits, SMS, session issue, audit |
| API | 2 endpoints, in the page contract |
| Database | `otp_challenges`, `sessions` |
| Error handling | 4 feature cases plus page cases |
| QA | Right and wrong OTP, expiry, limits, enumeration, keyboard, 360 px |

## 12. Acceptance criteria

| # | Given | When | Then | Source |
|---|---|---|---|---|
| 1 | A registered mobile | A correct OTP is entered | The Customer is signed in and sent to `redirect` or `/` | *(derived)* |
| 2 | Any mobile, registered or not | OTP send is requested | The response is identical | *(derived)* |
| 3 | A wrong OTP | It is submitted | "That code is not correct. Try again." appears | *(derived)* |
| 4 | An OTP older than 10 minutes | It is submitted | "This code has expired. Request a new one." appears | *(derived)* |
| 5 | 5 sends in an hour | A sixth is requested | "Too many requests. Try again in 1 hour." appears | *(derived)* |
| 6 | 5 wrong codes | A sixth is submitted | "Too many wrong attempts. Request a new code." appears | *(derived)* |
| 7 | A used OTP | It is submitted again | It is rejected | *(derived)* |
| 8 | Any attempt | It finishes | An audit row records time, result and IP | *(derived)* |

## 13. New linking questions for the page

None.

## 14. Claude recommendations

| # | Recommendation | Status |
|---|---|---|
| 1 | Fall back to email OTP when SMS delivery fails | Proposed |

## 15. Open questions

| # | Question | Owner | Raised |
|---|---|---|---|
| 1 | OTP length, expiry and limits as assumed in 4.3? | Developer | 2026-12-08 |
| 2 | Email OTP as an alternative? (page open question 3) | Developer | 2026-12-08 |

## 16. Changelog

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-12-08 | First spec. |
| 1.0.1 | 2026-12-08 | Clarified that verify returns a signup token for an unknown mobile (account creation is in new-customer-sign-up). |

## Appendix: original description

Customer sign-in with mobile OTP (derived from: "in want the flow of customer from signin signup beacuase customer can register directly").
