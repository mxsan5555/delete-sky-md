---
page: Customer Sign-in and Sign-up
slug: customer-sign-in
app: mera-driver (Angular 21) + mera-driver-api (Express, Prisma, PostgreSQL)
status: Draft
version: 1.0.1
created: 2026-12-08
updated: 2026-12-08
roles_source: docs/roles.md (v3.0.0)
---

# Customer Sign-in and Sign-up

The entry point for Customers. A visitor on the public home page (`/`) taps **Login / Sign Up**, enters a mobile number and an OTP, and is signed in. A new mobile number is asked for a First Name and consent after the OTP, and that creates the Customer account, because customers register directly (roles.md 3.2: no staff role creates a customer).

**Flow at a glance**

1. The visitor is on the public home page `/` and taps **Login / Sign Up** (section 3.3).
2. Enters a mobile number and the OTP sent by SMS. Feature 1: [sign-in-otp](./01-sign-in-otp/sign-in-otp.md).
3. New mobile number only: enters First Name and accepts the terms, and the account is created. Feature 2: [new-customer-sign-up](./02-new-customer-sign-up/new-customer-sign-up.md).
4. Lands back on the page they came from, signed in.
5. Later signs out. Feature 3: [session-sign-out](./03-session-sign-out/session-sign-out.md).

## 1. Overview

| Item | Value |
|---|---|
| Purpose | Let a visitor sign in or create a Customer account with a mobile OTP, return to where they were, and sign out |
| Primary users | Visitor (not signed in), Customer |
| Labels per role | Header button: **"Login / Sign Up"** for a visitor, the Customer's first name or "My Profile" once signed in (profile page not specified yet, open question 11). Hero hint "Log in to see your recent activity" becomes recent activity |
| Stack | `mera-driver` Angular 21 standalone, server-rendered, responsive, mobile first (runs at `http://localhost:4400/` in development). `mera-driver-api` Express + TypeScript + Prisma + Zod + PostgreSQL (`mera_driver`). Separate Flutter customer app uses the same API |
| First release | All features in section 3 |

## 2. Roles

Role definitions live in `docs/roles.md`. This page is the door in, so most roles have no action here.

### 2.1 Role matrix on this page

| Role | View | Create | Edit | Delete | Export | Change status |
|---|---|---|---|---|---|---|
| Visitor (not signed in) | ✅ | Own account (sign up) | ❌ | ❌ | ❌ | ❌ |
| Customer | Own session | ❌ | ❌ | ❌ | ❌ | ❌ |
| Driver, Data Entry Operator, Sales & Marketing, KYC Validator, Admin, Super Admin, Support, Contributor | ❌ not on this page. Sign in through their own entry (open question 2) | ❌ | ❌ | ❌ | ❌ | ❌ |
| Vendor, Company | TBD (open question 9) | TBD | TBD | TBD | TBD | TBD |

Customers create their own account only. No internal role creates one (roles.md 3.2).

### 2.2 Field and section visibility

| Section | Visitor | Customer |
|---|---|---|
| Public home, header, footer | ✅ | ✅ |
| "Login / Sign Up" button | ✅ | Replaced by account menu |
| Recent activity on home | "Log in to see your recent activity" | Own recent activity |
| Sign-in form | ✅ | Redirected away (already signed in) |

Mobile number is never shown after entry except masked (`98••••••10`) on the OTP step.

### 2.3 Roles affected without opening the page

| Event | Who is notified | Channel |
|---|---|---|
| OTP requested | The mobile number owner | SMS *(derived)* |
| New account created | Customer | SMS welcome *(derived)* |
| Sign-in from a new device | Customer | SMS *(derived, open question 7)* |

## 3. Features

### 3.1 Feature index

| # | Feature | Slug | Release | Shared with | Status | Spec |
|---|---|---|---|---|---|---|
| 1 | Sign in with mobile OTP | `sign-in-otp` | First | Flutter customer app | Specified | [sign-in-otp](./01-sign-in-otp/sign-in-otp.md) |
| 2 | New customer sign-up (verified OTP, name and consent create the account) | `new-customer-sign-up` | First | Customer pages | Specified | [new-customer-sign-up](./02-new-customer-sign-up/new-customer-sign-up.md) |
| 3 | Session, redirect back and sign out | `session-sign-out` | First | All customer pages | Specified | [session-sign-out](./03-session-sign-out/session-sign-out.md) |

### 3.2 Related pages (out of this page)

| Page | Slug | Why separate |
|---|---|---|
| Public home (built, `/`) | `home` | Public page that hosts the "Login / Sign Up" entry points |
| Find a driver, Book a driver | `find-a-driver`, `book-a-driver` | Need a signed-in Customer |
| Driver and staff sign-in | `driver-sign-in` | Other roles (open question 2) |

### 3.3 Entry points on the existing home page

**The customer flow starts on the public home page `/` (see "Flow at a glance" above).** Seen on `http://localhost:4400/`: header **Login / Sign Up**, hero **See prices** (and "Log in to see your recent activity"), **Get started**, "Already have an account? Sign in". All open the same sign-in flow. **Become a Driver** goes to `/become-driver` (driver flow, not this page).

## 4. Routing

| Item | Value |
|---|---|
| Routes | `/sign-in?redirect=<url>` and `/sign-up` (same screen, different heading). May open as a modal over the current page (open question 1) with the same URLs |
| Path params | None |
| Query params | `redirect` = original relative URL (same site only) |
| Who can open | Visitor. A signed-in Customer is sent to `redirect` or `/` |
| Not logged in | Protected pages (booking pages, and `/profile` once specified, open question 11) redirect to `/sign-in?redirect=<original url>` |
| Wrong role | A signed-in Driver or staff member opening `/sign-in` sees "You are signed in as a different account type." with Sign out (derived) |
| Not found | Not applicable |
| Back button / unsaved changes | Back from the OTP step returns to the mobile step. Nothing to lose, no unsaved-changes warning |
| Deep links (mobile) | Flutter app handles its own sign-in. App Links open question 8 |
| SEO | `/sign-in` and `/sign-up`: `noindex`. Home `/` stays indexable |

`redirect` must be a relative path on the same site. Any other value is ignored and replaced by `/` (prevents open redirect).

## 5. API

Root mounted, no `/api/v1`, as in Add a Driver. Reconcile with the existing auth module in `mera-driver-api`.

| Purpose | Method | Path | New / existing | Roles |
|---|---|---|---|---|
| Send OTP to a mobile | POST | `/auth/otp/send` | New (reconcile) | Public, rate limited |
| Verify OTP: signs in a known mobile, or returns a signup token for a new one | POST | `/auth/otp/verify` | New (reconcile) | Public, rate limited |
| Create the account (First Name, consent, signup token) | POST | `/customers` | New (reconcile with existing Customer module) | Public, rate limited |
| Current session | GET | `/auth/me` | New | Signed in |
| Sign out | POST | `/auth/sign-out` | New | Signed in |

API notes: all input validated with Zod. Session is an httpOnly, Secure, SameSite cookie, never a token in browser storage. `/auth/otp/send` returns the same response for known and new numbers (no account enumeration). Verifying an OTP for an unknown mobile returns a short-lived signup token and no session. `POST /customers` (First Name, consent, signup token) then creates the account and the session, with a duplicate check on mobile. No pagination, uploads or webhooks.

## 6. Data

### 6.1 Fields

| Section | Field | Mandatory | Type | Validation |
|---|---|---|---|---|
| Sign in | Mobile Number | Yes | Phone | `/^\d{10}$/`, Indian mobile |
| Sign in | OTP | Yes | 6 digits | Numeric, 6 digits |
| Sign up (new number only) | First Name | Yes | Text | Letters only, min 2 chars |
| Sign up | Terms and Privacy consent | Yes | Checkbox | Must be ticked, text version recorded (open question 5) |

### 6.2 Tables and migrations

| Table | New / existing | Purpose |
|---|---|---|
| `Customer` | Existing: reconcile | The account. Created after a verified OTP, First Name and consent |
| `otp_challenges` | New (proposed) | Hashed OTP, mobile, expiry, attempts, send count |
| `sessions` | New or existing: reconcile | Server side session, device, last seen |
| `AuditLog` | Existing | Sign-ins, failures, sign-outs, account creation |

### 6.3 Validation

| Rule | Where |
|---|---|
| Mobile format | Both |
| OTP 6 digits, expires in 10 minutes, one use | API |
| Max 5 OTP sends per hour per mobile, max 5 wrong codes per OTP | API |
| Rate limit per IP | API |
| First Name letters only, min 2 characters | Both |
| Terms and Privacy consent ticked | Both |
| `redirect` same-site relative only | Both |

### 6.4 Sensitive data

| Data | Handling |
|---|---|
| OTP | Stored hashed only, never logged, never returned by the API |
| Mobile number | Masked on screen after entry. Memory only in the browser |
| Session | httpOnly cookie. Revoked on sign out |
| Failed attempts | Audit logged with time and IP, no OTP value |

### 6.5 Client-side storage

| Data | Where | Why |
|---|---|---|
| Session | Secure httpOnly cookie | Not readable by JavaScript |
| Mobile number and OTP being typed | Memory only | Privacy on shared devices |
| `redirect` target | URL query | Return the Customer to where they were |
| Resend timer | Memory | Cleared on refresh, server enforces the real limit |

## 7. Error handling

| Case | What the user sees | Source |
|---|---|---|
| No internet | "You're offline. Check your connection and try again." Buttons disabled | *(derived)* |
| Invalid input | Red message under the field (for example "Enter a valid 10-digit mobile number.") | *(derived)* |
| Wrong OTP | "That code is not correct. Try again." | *(derived)* |
| OTP expired | "This code has expired. Request a new one." | *(derived)* |
| Too many OTP requests | "Too many requests. Try again in 1 hour." | *(derived)* |
| Too many wrong codes | "Too many wrong attempts. Request a new code." | *(derived)* |
| Not found (404) | "We couldn't find that page." | *(derived)* |
| Not allowed (403) | "You don't have access to this page." | *(derived)* |
| Server error (5xx) | "Couldn't sign you in. Try again." with Retry | *(derived)* |
| Timeout | "Couldn't sign you in. Try again." with Retry | *(derived)* |

All rows are derived from Add a Driver and need review.

## 8. Must have / must not have

### 8.1 Must have

1. Customers register directly: a verified OTP on a new mobile number, then First Name and consent, creates the account.
2. OTP sign-in on mobile first, responsive from 360 px, keyboard only usable, WCAG 2.2 AA.
3. Return to the page the visitor came from after sign-in (`redirect`).
4. Same response for known and new numbers when sending the OTP.
5. OTP rate limits and wrong-code limits enforced in the API.
6. Session in an httpOnly cookie. Sign out revokes it.
7. Every sign-in, failure and sign-out audit logged.

### 8.2 Must not have

1. Password login or password reset (OTP only, derived).
2. Any staff role creating a customer account.
3. OTP, token or mobile number in browser storage, URLs or logs.
4. Open redirects.
5. Driver or staff sign-in on this page (open question 2).

## 9. Reuse

| Item | Value |
|---|---|
| Generic template | Partly: the OTP and session logic can be shared with the Driver sign-in |
| Configurable parts | OTP length, expiry, limits, SMS template, redirect allow list |

## 10. Impact analysis

| Area | Impact |
|---|---|
| Frontend | Sign-in and sign-up screen or modal (mobile step, OTP step, first name step), wiring of the existing home buttons, route guard with `redirect`, account menu in header, `md-*` components |
| Backend | OTP service (generate, hash, expire, limit), SMS sending, account creation after verify, First Name and consent, session issue and revoke, audit log |
| API | 5 endpoints (section 5), root mounted |
| Database | Reconcile `Customer`. New `otp_challenges`, `sessions`. Migration needed |
| Error handling | 10 cases in section 7 |
| QA | Sign-in, sign-up, wrong and expired OTP, rate limits, enumeration check, open redirect test, sign out, keyboard and screen reader, 360 px |

## 11. Linking questions (every feature spec must answer these)

1. Which roles from 2.1 can use this feature, and what does each see per 2.2?
2. Does this feature behave differently for a visitor and a signed-in Customer?
3. Which API endpoints from section 5 does it call, and does it need a new one?
4. Which account or session state can it change, and who is notified per 2.3?
5. What happens when a limit is hit (OTP sends, wrong codes)?
6. Does it touch sensitive data from 6.4, and is every attempt audit logged?
7. What is kept in browser storage per 6.5?
8. Which error cases from section 7 apply, and are there new ones?
9. Does it work on a 360 px phone screen and with keyboard only?
10. Does it protect against account enumeration and open redirects?

## 12. Risks and gaps

| # | Risk or gap | Impact | Suggested mitigation |
|---|---|---|---|
| 1 | SMS OTP abuse (pumping, cost) | Cost, blocked numbers | Rate limits per mobile and IP, CAPTCHA after repeated sends |
| 2 | SMS in India needs DLT template registration | OTP blocked at launch | Start DLT registration early (same as Add a Driver risk 6) |
| 3 | Account enumeration through different responses | Privacy leak | Same response on send for known and new numbers |
| 4 | Open redirect through `redirect` | Phishing | Same-site relative paths only |
| 5 | Existing auth module may not match this spec | Rework | Reconciliation pass before building |
| 6 | Driver and staff share or do not share this screen is undecided | Rework | Open question 2 |
| 7 | OTP only, no fallback if SMS fails | Customer locked out | Email OTP fallback (open question 3) |

## 13. Claude recommendations

Suggestions only. Not requirements until the developer accepts them.

| # | Recommendation | Status |
|---|---|---|
| 1 | Use one screen for sign-in and sign-up (the mobile number decides), with the heading "Login / Sign Up" | Proposed |
| 2 | Open it as a modal from the home page and as a full page on `/sign-in` | Proposed |
| 3 | Reuse the Driver phone OTP and rate limit logic | Proposed |
| 4 | Auto-fill the OTP on mobile (`autocomplete="one-time-code"`, WebOTP) | Proposed |
| 5 | Ask only First Name at sign-up | Proposed |

## 14. Open questions

| # | Question | Owner | Raised |
|---|---|---|---|
| 1 | Is Login / Sign Up a modal on the home page or its own `/sign-in` page? | Developer | 2026-12-08 |
| 2 | Do Driver and staff sign in on the same screen (role detected from the mobile) or on their own pages? | Developer | 2026-12-08 |
| 3 | Mobile OTP only, or email OTP too? | Developer | 2026-12-08 |
| 4 | Can a visitor use "See prices" before signing in, or is sign-in required first? | Developer | 2026-12-08 |
| 5 | Terms and Privacy consent at sign-up: who writes the text, is it versioned? | Developer | 2026-12-08 |
| 6 | SMS provider and DLT registration status? | Developer | 2026-12-08 |
| 7 | Session length, "remember me", and a notice on sign-in from a new device? | Developer | 2026-12-08 |
| 8 | Should sign-in links open the Flutter app when installed? | Developer | 2026-12-08 |
| 9 | Can Vendor or Company sign in here (roles.md TBD)? | Developer | 2026-12-08 |
| 10 | Is Google sign-in wanted? | Developer | 2026-12-08 |
| 11 | Which customer pages exist and are protected, and what does the account menu contain? (a profile page is not specified) | Developer | 2026-12-08 |

## 15. Changelog

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-12-08 | First spec. Customers register directly with a mobile OTP. Based on the running home page at localhost:4400 and docs/roles.md v3.0.0. |
| 1.0.1 | 2026-12-08 | Added "Flow at a glance", 404 error row and First Name and consent validation. Clarified that the account is created by `POST /customers` after verify. Numbered feature folders in flow order. Marked the profile page as not specified (open question 11). |

## Appendix: original description

in want the flow of customer from signin signup beacuase customer can register directly so first create like that http://localhost:4400/
