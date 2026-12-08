---
feature: Session, redirect back and sign out
slug: session-sign-out
page: Customer Sign-in and Sign-up (../customer-sign-in.md, v1.0.1)
status: Specified
version: 1.0.1
created: 2026-12-08
updated: 2026-12-08
roles_source: docs/roles.md (v3.0.0)
---

# Session, redirect back and sign out

Part of [Customer Sign-in and Sign-up](../customer-sign-in.md). Keeps the Customer signed in, sends a visitor to sign-in when a protected page needs it and back again, shows the signed-in state in the header, and signs out.

## 1. Overview

| Item | Value |
|---|---|
| Purpose | Manage the signed-in state across the site |
| Users | Visitor, Customer |
| Place on the page | Header account menu, route guard on protected pages |
| First release | Yes |

## 2. Roles

Same as page unless listed here.

### 2.1 Role table

| Role | View | Create | Edit | Delete | Notes |
|---|---|---|---|---|---|
| Customer | Own session | ❌ | ❌ | Own (sign out) | Sign out ends the session |
| Visitor | ✅ | ❌ | ❌ | ❌ | Sent to sign-in on protected pages |
| All other roles | ❌ | ❌ | ❌ | ❌ | |

### 2.2 Field visibility

Header shows first name or "My Profile" and a menu: My Profile, My bookings (later), Sign out. The profile page is not specified yet (page open question 11).

### 2.3 Roles affected without using the feature

| Event | Who | Channel |
|---|---|---|
| Sign out | Nobody | None |

## 3. Feature breakdown

| # | Step | Detail | Release |
|---|---|---|---|
| 1 | Protected page opened signed out | Redirect to `/sign-in?redirect=<url>` | First |
| 2 | After sign-in | Return to `redirect` (same-site only) or `/` | First |
| 3 | Load session | `GET /auth/me` on app start fills the header and "recent activity" | First |
| 4 | Keep alive | Session extends on use up to the maximum length (open question 1) | First |
| 5 | Sign out | `POST /auth/sign-out`, cookie cleared, session revoked, return to `/` | First |
| 6 | Expired session | Next request returns 401 and the Customer is sent to sign-in | First |

Dependencies: Sign in with mobile OTP, New customer sign-up.

## 4. API and routing

### 4.1 Routing

| Item | Value |
|---|---|
| Route | Guard on booking pages, `/profile` once specified (page open question 11) and any customer-only route. Sign out has no route, it is a header action |
| Added params, anchors or child routes | `redirect` query on `/sign-in` |
| Back button / unsaved changes | After sign out the back button does not show cached private pages (`Cache-Control: no-store` on private pages) |

### 4.2 API

| Purpose | Method | Path | In page contract | New / existing |
|---|---|---|---|---|
| Current session | GET | `/auth/me` | Yes | New |
| Sign out | POST | `/auth/sign-out` | Yes | New |

### 4.3 API behaviour

| Concern | Handling |
|---|---|
| Cookie | httpOnly, Secure, SameSite=Lax |
| CSRF | Sign out and all writes protected by SameSite plus an anti-CSRF check *(derived)* |
| 401 | The app clears local state and goes to sign-in with `redirect` |
| Slow API | Header shows the signed-out state until `/auth/me` answers, then updates |
| Multiple devices | Each device has its own session. Sign out ends only that device (open question 2) |

## 5. Data

### 5.1 Fields

| Section | Field | Mandatory | Type | Validation |
|---|---|---|---|---|
| Session | `redirect` | No | Relative URL | Starts with `/`, no `//`, no scheme |

### 5.2 Tables and migrations

| Table | New / existing | Purpose |
|---|---|---|
| `sessions` | New or existing | Session id hash, customer, device, created, last seen, expires, revoked |
| `AuditLog` | Existing | Sign-outs |

### 5.3 Validation

| Rule | Where |
|---|---|
| `redirect` same-site relative | Both |
| Session valid, not revoked, not expired | API |

### 5.4 Sensitive data

| Data | Handling |
|---|---|
| Session id | httpOnly cookie, stored hashed on the server, never in browser storage or URLs |
| Private pages | `Cache-Control: no-store` |

## 6. Error handling

Page errors apply. Feature-specific cases:

| Case | What the user sees | Source |
|---|---|---|
| Session expired (401) | "Your session ended. Sign in again." then sign-in with `redirect` | *(derived)* |
| Sign out failed (network) | Local state cleared and "You're signed out." The server session expires on its own | *(derived)* |

## 7. Must have / must not have

### 7.1 Must have

1. Protected pages redirect to sign-in and return afterwards.
2. `redirect` accepts same-site relative paths only.
3. Sign out revokes the server session and clears the cookie.
4. Private pages not cached after sign out.
5. Sign-outs audit logged.

### 7.2 Must not have

1. Session id or token in local storage, session storage or URLs.
2. Open redirects.
3. Customer data visible after sign out, including with the back button.

## 8. Reuse

| Item | Value |
|---|---|
| Reusable | Yes: guard and session logic shared with Driver and staff sign-in |
| Configurable parts | Session length, cookie settings |

## 9. Page linking questions

| # | Page question | Answer for this feature |
|---|---|---|
| 1 | Roles and what each sees | 2.1 and 2.2 |
| 2 | Visitor vs signed in | Visitor redirected to sign-in. Customer sees the account menu |
| 3 | APIs | 4.2, in the page contract |
| 4 | State changes and notifications | Ends the session. No notification |
| 5 | Limits | Not applicable |
| 6 | Sensitive data and audit | 5.4. Sign-outs audit logged |
| 7 | Browser storage | None. Cookie only |
| 8 | Errors | Page errors plus section 6 |
| 9 | 360 px and keyboard | Yes. Account menu reachable by keyboard |
| 10 | Enumeration and open redirect | `redirect` same-site only |

## 10. Conflicts with the page

None.

## 11. Impact analysis

| Area | Impact |
|---|---|
| Frontend | Route guard, header account menu, `/auth/me` on start, 401 handler, no-store on private pages |
| Backend | Session store, revoke on sign out, audit |
| API | 2 endpoints, in the page contract |
| Database | `sessions`, `AuditLog` |
| Error handling | 2 feature cases plus page cases |
| QA | Redirect and return, open redirect test, sign out then back button, multiple devices, keyboard |

## 12. Acceptance criteria

| # | Given | When | Then | Source |
|---|---|---|---|---|
| 1 | A visitor | Opens a customer-only page such as `/profile` (page not specified yet) | They go to `/sign-in?redirect=/profile` and return there after sign-in | *(derived)* |
| 2 | `redirect=https://evil.example` | Sign-in succeeds | The Customer lands on `/` | *(derived)* |
| 3 | A signed-in Customer | Taps Sign out | The session is revoked, the cookie cleared and `/` shown | *(derived)* |
| 4 | After sign out | The back button is pressed | No private data is shown | *(derived)* |
| 5 | A session older than its maximum length | Any request is made | 401 and the Customer is sent to sign-in | *(derived)* |
| 6 | App start with a valid session | `/auth/me` answers | Header shows the Customer name | *(derived)* |
| 7 | Two devices | One signs out | The other stays signed in | *(derived)* |
| 8 | A Customer signs out | It happens | An audit row is written | *(derived)* |

## 13. New linking questions for the page

None.

## 14. Claude recommendations

| # | Recommendation | Status |
|---|---|---|
| 1 | Offer "Sign out of all devices" in the account menu (profile page not specified yet) | Proposed |

## 15. Open questions

| # | Question | Owner | Raised |
|---|---|---|---|
| 1 | Session length and sliding expiry (page open question 7) | Developer | 2026-12-08 |
| 2 | Does sign out end only this device or all devices? | Developer | 2026-12-08 |

## 16. Changelog

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-12-08 | First spec. |
| 1.0.1 | 2026-12-08 | Marked the profile page as not specified yet (page open question 11). |

## Appendix: original description

Session, redirect back and sign out (derived from: "in want the flow of customer from signin signup beacuase customer can register directly").
