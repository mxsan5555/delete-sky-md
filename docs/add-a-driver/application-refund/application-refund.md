---
feature: Application Refund
slug: application-refund
page: Add a Driver (../add-a-driver.md, v1.8.0)
status: Draft
version: 1.0.0
created: 2026-12-09
updated: 2026-12-09
roles_source: docs/roles.md (v3.0.0)
---

# Application Refund

Part of [Add a Driver](../add-a-driver.md). Refunds of the ₹500 registration fee after a payment problem or an authorized cancellation. A Driver, Admin or Super Admin raises a refund request, Admin or Super Admin approve or reject it, and the money goes back through Razorpay to the original payment method. A refund counts as successful only when Razorpay confirms it. This feature no longer owns the 30-day timeout: the 30-day rule and the `unapproved` KYC change belong to [kyc-status-tracking](../kyc-status-tracking/kyc-status-tracking.md). Because the fee is paid after KYC approval, a Driver who times out before paying has nothing to refund.

## 1. Overview

| Item | Value |
|---|---|
| Purpose | Let a paid driver get the registration fee back in four cases, with an approval step, a Razorpay refund and a visible status |
| Users | Driver (requests, views own). Admin, Super Admin (request on behalf, approve or reject, view). Support (read-only view, notified) |
| Place on the page | Shared with payments and a background job. No tab on the form. Shown on the Driver Profile View (staff) and to the Driver after payment (open question 1) |
| First release | Yes |

## 2. Roles

Same as page unless listed here.

### 2.1 Role table

| Role | View | Create | Edit | Delete | Notes |
|---|---|---|---|---|---|
| Driver | Own refund requests | Own request | ❌ | ❌ | Cannot approve. A request does not guarantee approval |
| Admin | ✅ | Request on behalf of a driver | Approve or reject (reason required) | ❌ | `driver.refund.request`, `driver.refund.decide` (proposed) |
| Super Admin | ✅ | Request on behalf of a driver | Approve or reject (reason required) | ❌ | Same as Admin |
| Support | Read only | ❌ | ❌ | ❌ | Notified. Cannot request, approve or reject |
| Data Entry Operator, Sales & Marketing | ❌ | ❌ | ❌ | ❌ | No role in payments |
| KYC Validator, Customer, Contributor | ❌ | ❌ | ❌ | ❌ | |
| Vendor, Company | ❌ | ❌ | ❌ | ❌ | Permissions TBD in roles.md |

Nobody can delete or edit a refund record. Whether the requester may also approve their own request is open question 2.

### 2.2 Field visibility (extends page 2.2)

| Field or section | Driver | Admin | Super Admin | Support |
|---|---|---|---|---|
| Amount, reason, status | ✅ own | ✅ | ✅ | ✅ |
| Decision (approved or rejected) and driver-appropriate reason | ✅ own | ✅ | ✅ | ✅ |
| Initiation date | ✅ own | ✅ | ✅ | ✅ |
| Razorpay payment and refund reference | ✅ own | ✅ | ✅ | ❌ (open question 3) |
| Processing information | ✅ own | ✅ | ✅ | ✅ |
| Requester, approver, internal decision notes | ❌ | ✅ | ✅ | ❌ |
| Audit trail | ❌ | ✅ | ✅ | ❌ |

Masking happens in the API.

### 2.3 Roles affected without using the feature

| Event | Who | Channel |
|---|---|---|
| Refund requested | Driver, Admin, Super Admin, Support | Channel: open question 4 |
| Refund approved or rejected | Driver, Admin, Super Admin, Support | Channel: open question 4 |
| Refund initiated with Razorpay | Driver, Admin, Super Admin, Support | Channel: open question 4 |
| Refund processed or failed (confirmed by Razorpay) | Driver, Admin, Super Admin, Support | Channel: open question 4 |
| Approved refund not initiated within 5 business days | Admin, Super Admin | Channel: open question 4 |

Support receives these notifications as read-only information.

## 3. Feature breakdown

| # | Step | Detail | Release |
|---|---|---|---|
| 1 | Check eligibility | The request must be for a registration fee payment and for one of four reasons: duplicate payment, accidental double deduction, technical payment failure with money deducted, authorized cancellation before service activation | First |
| 2 | Raise a request | Driver, Admin or Super Admin. Reason and payment reference required | First |
| 3 | Review | Admin or Super Admin approve or reject, with a reason. A request guarantees nothing | First |
| 4 | Initiate | After approval, the system starts the Razorpay refund to the original payment method, within 5 business days of approval | First |
| 5 | Confirm | Success is recorded only after Razorpay confirms it (webhook). Until then the status stays "initiated" | First |
| 6 | Notify | Driver, Admin, Super Admin and Support at each stage | First |
| 7 | Show status | Driver and staff see amount, reason, status, decision, initiation date, Razorpay reference and processing information, per 2.2 | First |
| 8 | Background job | Starts approved refunds that are not yet initiated, flags any that pass the 5-business-day limit, and checks refunds still "initiated" against Razorpay | First |

Not eligible, by decision: a Driver who times out before paying ₹500; a suspension or deactivation on its own; a refund to anything other than the original Razorpay payment method.

Dependencies: [consent-and-fee](../consent-and-fee/consent-and-fee.md) (the payment being refunded, `PaymentIntent`, webhook), [kyc-status-tracking](../kyc-status-tracking/kyc-status-tracking.md) (owns the 30-day timeout), [driver-activation](../driver-activation/driver-activation.md) ("before service activation"; a suspension or deactivation never starts a refund), `kyc-notifications` (not yet specified), the Driver Profile View page (not yet specified), Razorpay.

## 4. API and routing

### 4.1 Routing

| Item | Value |
|---|---|
| Route | No route on the Add a Driver page. A block on the Driver Profile View for staff. Driver access: open question 1 |
| Added params, anchors or child routes | None |
| Back button / unsaved changes | The request form warns before leaving with unsent input. A submitted request is never lost by going back |

### 4.2 API

| Purpose | Method | Path | In page contract | New / existing |
|---|---|---|---|---|
| Raise a refund request | POST | `/drivers/:driverId/refund-requests` | No | New, added to the page. Driver (own), Admin, Super Admin |
| List refund requests with status (role filtered) | GET | `/drivers/:driverId/refund-requests` | No | New, added to the page. Per 2.2 |
| Approve or reject (reason required) | POST | `/drivers/:driverId/refund-requests/:refundId/decision` | No | New, added to the page. Admin, Super Admin |
| Razorpay refund events (`refund.processed`, `refund.failed`) | POST | `/payments/webhook` | Yes | Existing. Refund events added |
| Daily refund job | POST | `/jobs/application-refund` | No | New, added to the page. Path follows the existing job convention (check). `CRON_SECRET` only |

### 4.3 API behaviour

| Concern | Handling |
|---|---|
| Duplicate submit | Idempotency key on the request. A repeat returns the original result. One open request per payment |
| Verify before approval | The API reads the payment from Razorpay (captured, amount, already refunded) before a request is accepted or approved |
| Approve conflicts | Decision uses `updated_at`. A second decision gets 409 |
| Razorpay refund call | Idempotency key on the refund call so a retry never refunds twice. Amount set on the server from the original payment, never from the browser |
| Success | Only a verified webhook (signature checked) moves a refund to `processed` or `failed` |
| Late or duplicate webhook | Processed once. Status updates when it arrives |
| Razorpay down | The refund stays `approved`. The job retries. Admin is flagged after 5 business days |
| Timezone and business days | One configured timezone and one business-day calendar (open question 5) |
| Role filtering | Fields returned per 2.2. Frontend hiding is not authorization |

## 5. Data

### 5.1 Fields

| Section | Field | Mandatory | Type | Validation |
|---|---|---|---|---|
| Request | Driver and payment reference | Yes | Reference | Must be a `DRIVER_REGISTRATION_FEE` payment of this driver, captured at Razorpay |
| Request | Reason | Yes | Select | `duplicate_payment`, `double_deduction`, `technical_failure_deducted`, `authorized_cancellation` |
| Request | Note | No | Text | Max length, no personal or card details |
| Request | Requested by, requested at | Yes | Reference, timestamp | Driver, Admin or Super Admin |
| Request | Status | Yes | Enum | `requested`, `approved`, `rejected`, `initiated`, `processed`, `failed` |
| Decision | Decided by, decided at, reason, driver-visible reason | On decision | Mixed | Reason required |
| Refund | Amount | Yes | Number | Set by the server from the payment. Not above the paid, unrefunded amount |
| Refund | Razorpay refund ID, initiated at, processed at, failure reason | When used | Mixed | From Razorpay |
| Refund | Approval due date | Yes | Date | Approval date plus 5 business days |

### 5.2 Tables and migrations

| Table | New / existing | Purpose |
|---|---|---|
| `payment_refunds` | New (proposed) | One row per request: payment, reason, status, decision, Razorpay refund ID, dates |
| `PaymentIntent` | Existing: reconcile | Read, with Razorpay payment ID. Add a refunded amount or derive it from `payment_refunds` |
| `driver_status_history` | Existing (proposed by page) | Not used. A refund changes neither KYC nor account status |
| `notifications` | Existing (proposed by page) | Delivery log |
| `AuditLog` | Existing | Every request, decision, initiation, webhook result and view |

### 5.3 Validation

| Rule | Where (app / API / both) |
|---|---|
| Reason is one of the four values | Both |
| Payment belongs to the driver, is a registration fee and is captured | API |
| No open or processed refund already exists for the payment | API |
| Amount does not exceed the paid, unrefunded amount | API |
| Only Admin or Super Admin can decide | API |
| Decision needs a reason | Both |
| Refund marked successful only after a verified Razorpay confirmation | API |
| Role and field access per 2.2 | API |

### 5.4 Sensitive data

| Data | Handling |
|---|---|
| Razorpay payment and refund references | Driver (own), Admin, Super Admin. Hidden from Support (open question 3). Audit logged |
| Card, UPI or bank details | Never stored or shown. Money returns to the original method inside Razorpay |
| Internal decision notes | Staff only. Never in a Driver response |
| Aadhaar number | Never appears |

## 6. Error handling

Page errors apply. Feature-specific cases:

| Case | What the user sees | Source |
|---|---|---|
| Payment not found, or not a registration fee | "We couldn't find this payment." | *(derived)* |
| A refund already exists for this payment | "A refund for this payment is already in progress." | *(derived)* |
| Reason not eligible (for example no payment was made) | "This request isn't eligible for a refund." | Developer |
| Approve or reject by a non-authorized role | 403 "You don't have access to this action." | Developer |
| Decision conflicts with a newer change | "This request changed while you were reviewing it. Review the latest status." | *(derived)* |
| Razorpay refund call fails | Staff see "Refund not started. It will be retried." Driver sees status "Approved" | *(derived)* |
| Refund not confirmed yet | "Your refund has been started. We'll confirm when your bank processes it." | Developer |
| Refund failed at Razorpay | "The refund could not be completed. Support will contact you." | *(derived)* |
| Request rejected | "Your refund request was not approved. <reason>" | Developer |

Source is `Developer` or `*(derived)*`.

## 7. Must have / must not have

### 7.1 Must have

1. Refund eligibility limited to duplicate payment, accidental double deduction, technical payment failure with money deducted, and authorized cancellation before service activation.
2. Requests by the Driver, Admin or Super Admin. Approval or rejection by Admin or Super Admin only.
3. Refund through Razorpay to the original payment method.
4. Initiation within 5 business days after approval, tracked and flagged when late.
5. A refund successful only after Razorpay confirms it.
6. Notifications to the Driver, Admin, Super Admin and Support, with Support read only.
7. Driver view of amount, reason, status, decision, initiation date, Razorpay reference and processing information.
8. Idempotency on request, decision, Razorpay call and webhook.
9. Audit log of every step with actor and time.
10. A verified payment before any refund is accepted or approved.
11. The parent page corrected so it no longer promises a refund after a timeout.

### 7.2 Must not have

1. A refund for a Driver who timed out before paying the ₹500.
2. A refund triggered by a suspension or deactivation alone.
3. A guarantee of approval when a request is raised.
4. Marking a refund successful before Razorpay confirms it.
5. A refund to any method other than the original Razorpay payment method, including cash.
6. The 30-day timeout or any KYC status change (kyc-status-tracking owns them).
7. Any account status change or KYC change from a refund.
8. Storing or showing card, UPI or bank details.
9. Editing or deleting a refund record.
10. A refund amount taken from the browser, or above the amount paid.
11. Duplicate refunds from repeated clicks, retries or repeated webhooks.

## 8. Reuse

| Item | Value |
|---|---|
| Reusable | Partly. The request, approval, Razorpay refund and webhook confirmation flow suits any paid fee. The four reasons and the roles are Mera Driver specific |
| Configurable parts | Eligible reasons, processing limit (5 business days), approver roles, business-day calendar, notification recipients |

## 9. Page linking questions

| # | Page question | Answer for this feature |
|---|---|---|
| 1 | Roles and visibility | Section 2. Support read only |
| 2 | Driver vs staff | Yes. The Driver raises and watches own requests. Admin and Super Admin also decide. Support only views |
| 3 | API endpoints | Three new, one new job, and refund events on the existing webhook (4.2) |
| 4 | Status changes and notifications | Changes no KYC or account status. Notifications per 2.3 |
| 5 | Editing by stage | Not applicable. Eligibility depends on payment state and service activation, not on the application stage |
| 6 | Sensitive data and audit | Razorpay references only. No card or bank details. Every step audit logged |
| 7 | Browser storage | None |
| 8 | Error cases | Page cases plus section 6 |
| 9 | Progress % | No effect |
| 10 | 360 px and keyboard | The request form and status list must work at 360 px and by keyboard |
| 11 | Tab gating | Not applicable |
| 12 | 409 conflicts | A decision uses `updated_at`. A second decision gets 409 |
| 13 | Aadhaar masking | Aadhaar never appears |
| 14 | Login or token link | Login for staff. Driver access is open question 1 |
| 15 | Confidential fields | No Expected Salary. Internal decision notes hidden from the Driver and Support |
| 16 | Status changes and history | None. Nothing is written to `driver_status_history` |
| 17 | Account status | Does not change it. A suspension or deactivation never starts a refund |
| 18 | Notifications | Per 2.3: recipients, events and the 5-business-day flag. Channel is open question 4 |
| 19 | Timers | Only the 5-business-day initiation limit. It starts at approval and is never reset |
| 20 | Money movement | Refund through Razorpay to the original method. Requested by Driver, Admin or Super Admin. Decided by Admin or Super Admin. Confirmed by a verified webhook |

## 10. Conflicts with the page

| # | Conflict | Resolution |
|---|---|---|
| 1 | Page 6.7 says a 30-day `unapproved` driver "is eligible for a refund" | Update the page: wording corrected. The 30-day rule never triggers a refund |
| 2 | The feature index names this feature "Application timeout (30 days) and refund", but the timeout belongs to kyc-status-tracking | Update the page: feature renamed "Application refund" in the index. The slug stays |
| 3 | Page open questions 4 and 13 and risk 5 ask for the refund flow | Update the page: answered and closed |
| 4 | The page has no refund APIs, table, notifications or role view | Update the page: APIs in section 5, `payment_refunds` in 6.2, rows in 2.2 and 2.3 |
| 5 | consent-and-fee 2.2 hides the payment reference from Support, but Support needs to follow a refund | Hidden from Support here too. Open question 3 |
| 6 | consent-and-fee lists refunds as out of scope, and its open questions 1 and 9 depend on this feature | No page change. Those questions are now answered by this spec |
| 7 | "Authorized cancellation before service activation" needs a cancellation flow. None exists on the page | Leave as open question 6 |
| 8 | Page open question 14 (cash recorded by staff) | A refund goes only to the original Razorpay method, so cash is never refunded. The question can be closed |

## 11. Impact analysis

| Area | Impact |
|---|---|
| Frontend | Request form (Driver, Admin, Super Admin). Decision panel for Admin and Super Admin. Status block on the Driver Profile View and on the Driver view. 360 px and keyboard |
| Backend | Eligibility checks against Razorpay, request and decision services, Razorpay refund call with idempotency, refund webhook handling, daily job (initiate, flag late, reconcile), notifications, audit |
| API | Three new endpoints, one job endpoint, refund events on the existing webhook |
| Database | `payment_refunds`, refunded amount, indexes on payment and status |
| Error handling | Ineligible request, duplicate request, decision conflict, Razorpay failure, late and duplicate webhook |
| QA | Each of the four reasons, ineligible cases (timeout, suspension, no payment), duplicate request, amount limits, approve and reject, 409, webhook confirmation and failure, idempotent refund call, 5-business-day flag and holidays, role views, no status change |

## 12. Acceptance criteria

| # | Given | When | Then | Source |
|---|---|---|---|---|
| 1 | A captured registration fee paid twice | A refund is requested for the duplicate | It is accepted as `duplicate_payment` | *(derived)* |
| 2 | Money was deducted twice by mistake | A refund is requested | It is accepted as `double_deduction` | *(derived)* |
| 3 | Money was deducted but the payment failed in the system | A refund is requested | It is accepted as `technical_failure_deducted` | *(derived)* |
| 4 | An authorized cancellation before the account is activated | A refund is requested | It is accepted as `authorized_cancellation` | *(derived)* |
| 5 | A Driver whose 30-day timeout passed before paying ₹500 | A refund is requested | It is not eligible | *(derived)* |
| 6 | An account is suspended or deactivated | It happens | No refund is started or created | *(derived)* |
| 7 | A request exists | It is created | It is not approved automatically | *(derived)* |
| 8 | The Driver, Admin or Super Admin | They request a refund | The request is created | *(derived)* |
| 9 | Any other role | It tries to create a request | The API returns 403 | *(derived)* |
| 10 | A pending request | Admin or Super Admin decide with a reason | It becomes approved or rejected | *(derived)* |
| 11 | A Driver or Support | They try to approve or reject | The API returns 403 | *(derived)* |
| 12 | An approved refund | It is initiated | It goes through Razorpay to the original payment method | *(derived)* |
| 13 | An approved refund | 5 business days pass without initiation | Admin and Super Admin are flagged | *(derived)* |
| 14 | A refund started with Razorpay | Razorpay has not confirmed it | The status is "initiated", not successful | *(derived)* |
| 15 | A verified Razorpay refund event | It arrives | The refund becomes `processed` or `failed` | *(derived)* |
| 16 | The same webhook event arrives twice | It is processed | The refund is recorded once | *(derived)* |
| 17 | A payment with a refund in progress or done | Another request is made | It is blocked | *(derived)* |
| 18 | Any refund event | It happens | The Driver, Admin, Super Admin and Support are notified, Support read only | *(derived)* |
| 19 | A Driver opens their refund | They view it | Amount, reason, status, decision, initiation date, Razorpay reference and processing information show | *(derived)* |
| 20 | Support opens a refund | They view it | It is read only with no action buttons | *(derived)* |
| 21 | Any refund step | It completes | No KYC or account status changes | *(derived)* |
| 22 | Any refund step | It completes | It is recorded in the audit log with actor and time | *(derived)* |

## 13. New linking questions for the page

1. Does this feature move money or reverse a payment, and for each case: who can ask for it, who approves, how is it confirmed, and how is a duplicate prevented?

## 14. Claude recommendations

Suggestions only. Not requirements until the developer accepts them.

| # | Recommendation | Status |
|---|---|---|
| 1 | The approver should not be the person who raised the request, to keep a second pair of eyes on money movement | Proposed |
| 2 | Reconcile Razorpay payments with `PaymentIntent` daily, so duplicate and double-deduction cases are found before the driver asks | Proposed |
| 3 | Let Admin or Super Admin attach a Razorpay payment ID or screenshot reference to a request to speed up review | Proposed |
| 4 | Show the Driver a plain-language timeline ("Requested, Approved, Started, Done") on the status block | Proposed |
| 5 | Use Razorpay's own refund status text as the "processing information" instead of promising a number of days | Proposed |

## 15. Open questions

| # | Question | Owner | Raised |
|---|---|---|---|
| 1 | The Driver cannot sign in until activation (page open question 20). Where does the Driver raise and watch a refund: the fee link page, a token link, or only through Support or Admin? | Developer | 2026-12-09 |
| 2 | May an Admin approve a request they raised themselves? | Developer | 2026-12-09 |
| 3 | Should Support see the Razorpay reference? consent-and-fee hides it from Support, but Support needs it to help | Developer | 2026-12-09 |
| 4 | What channel carries refund notifications: Email, SMS or in-app? | Developer | 2026-12-09 |
| 5 | Which business-day calendar applies (weekends only, or national and state holidays), and in which timezone? | Developer | 2026-12-09 |
| 6 | What is an "authorized cancellation"? Who authorizes it, and is there a cancel-application action on the page? | Developer | 2026-12-09 |
| 7 | Is initiation automatic on approval, or does Admin start it? The limit is 5 business days either way | Developer | 2026-12-09 |
| 8 | Is a partial refund allowed, or always the full ₹500 paid? | Developer | 2026-12-09 |
| 9 | A payment confirmed manually by Admin may have no Razorpay payment. How is that refunded? | Developer | 2026-12-09 |
| 10 | After a rejection, can the Driver raise a new request for the same payment? | Developer | 2026-12-09 |
| 11 | Does a refund after cancellation also cancel credentials or stop activation? Page and driver-activation do not say | Developer | 2026-12-09 |

## 16. Changelog

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-12-09 | First spec from the developer's final decisions. Acceptance criteria derived from them. |

## Appendix: original description

Confirmed — Question 6, Option A: Proceed with the recommendation.

All six guided questions are now complete.
Final decisions — Application Refund (#9)
Area    Confirmed decision
Eligibility    Duplicate payment, accidental double deduction, technical payment failure with money deducted, or authorized cancellation before service activation
Request initiation    Driver, Admin, or Super Admin
Approval/rejection    Admin or Super Admin
Refund method    Razorpay to the original payment method
Processing deadline    Initiate within 5 business days after approval
Notifications    Driver, Admin, Super Admin, and Support (read-only visibility for Support)
Driver visibility    Amount, reason, status, decision, initiation date, Razorpay reference, and processing information

Important boundaries
- A Driver timing out before paying ₹500 is not eligible for a refund.
- Suspension or deactivation alone does not trigger a refund.
- A refund request does not guarantee approval.
- A refund is successful only after Razorpay confirms it.
- The existing KYC Status Tracking feature owns the 30-day timeout and KYC status transition.
- The outdated parent-page wording that promises refund eligibility after timeout must be corrected.
