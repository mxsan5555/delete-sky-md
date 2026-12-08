---
feature: Consent and registration fee
slug: consent-and-fee
page: Add a Driver (../add-a-driver.md, v1.3.0)
status: Specified
version: 1.0.0
created: 2026-12-08
updated: 2026-12-08
roles_source: docs/roles.md (v3.0.0)
---

# Consent and registration fee

Part of [Add a Driver](../add-a-driver.md). A separate step at the end of driver onboarding. After KYC is complete and Admin has created the driver's login credentials, the driver gets a notification with a payment link. On the fee page the driver reads and accepts the consent text, then pays the registration fee (₹500 for now). After the backend confirms the payment, the credentials are shared with the driver. It is not one of the 3 tabs and does not follow Preferences directly.

## 1. Overview

| Item | Value |
|---|---|
| Purpose | Take consent and the registration fee after KYC, then release the login credentials |
| Users | Driver (pays). Admin, Super Admin (view status, confirm a payment, resend a link). Support (view status, resend a link) |
| Place on the page | Separate step, outside the 3 tabs. Opens from a link in the payment notification, with no login |
| First release | Yes, all steps |

## 2. Roles

Same as page unless listed here. This feature has no staff-created flow: Data Entry Operator and Sales & Marketing have no role in this step.

### 2.1 Role table

| Role | View | Create | Edit | Delete | Notes |
|---|---|---|---|---|---|
| Driver | Own | Own (accepts consent, pays) | ❌ | ❌ | Opens the page through the payment link, no login |
| Admin | ✅ status | ❌ | Confirm a payment (reason required), resend a link | ❌ | Admin can also create the driver's credentials, before this step |
| Super Admin | ✅ status | ❌ | Confirm a payment (reason required), resend a link | ❌ | |
| Support | Status only | ❌ | Resend a link | ❌ | Does not see the payment reference |
| Data Entry Operator, Sales & Marketing | ❌ | ❌ | ❌ | ❌ | Staff recording of cash or UPI is not defined |
| KYC Validator, Customer, Contributor | ❌ | ❌ | ❌ | ❌ | |

New permissions this feature needs: Admin and Super Admin confirm a payment manually; Admin, Super Admin and Support resend a payment link.

### 2.2 Field visibility (extends page 2.2)

| Field or section | Driver | Admin | Super Admin | Support |
|---|---|---|---|---|
| Payment status | ✅ own | ✅ | ✅ | ✅ |
| Payment reference | ✅ own | ✅ | ✅ | ❌ |
| Consent record (text version, date and time) | ✅ own | ✅ | ✅ | ❌ |
| Manual confirmation (who, reason) | ❌ | ✅ | ✅ | ❌ |

The link token is never shown to anyone after it is created. Masking happens in the API.

### 2.3 Roles affected without using the feature

| Event | Who | Channel |
|---|---|---|
| Fee due: payment link issued or resent | Driver | Notification (channel: open question 3) |
| Payment succeeded or failed | Driver, Admin, Super Admin | Channel: open question 3 |
| Credentials released after confirmed payment | Driver | Email + SMS, password-setup link |
| Credential notification failed | Admin, Super Admin (retry) | In app log |

## 3. Feature breakdown

| # | Step | Detail | Release |
|---|---|---|---|
| 1 | Payment notification | After Admin creates the credentials, the driver gets a notification with a payment link | First |
| 2 | Open the fee page | The driver opens the link. The page shows the amount, the consent text and the payment status | First |
| 3 | Accept consent | Read the consent text and tick the checkbox. Pay stays disabled until it is ticked | First |
| 4 | Pay | The driver pays the registration fee (method: open question 4) | First |
| 5 | Confirm payment | Automatically on a verified webhook, or manually by Admin or Super Admin with a reason | First |
| 6 | Notify | The Driver, Admin and Super Admin are told about success or failure | First |
| 7 | Share credentials | After a confirmed payment the driver gets a password-setup link by email and SMS | First |
| 8 | Link expiry and resend | The link expires after a configurable period (for example 24 hours). Admin, Super Admin or Support resends a new link for the same order | First |

Dependencies: KYC status tracking (`kyc-status-tracking`, the step starts when KYC is complete), driver activation (`driver-activation`, only Admin or Super Admin activates; a payment does not), KYC notifications (`kyc-notifications`), application refund (`application-refund`, out of scope here).

## 4. API and routing

### 4.1 Routing

| Item | Value |
|---|---|
| Route | `/registration-fee/:token`. Outside the page's 3 tabs, no login |
| Added params, anchors or child routes | Path param `token` (unguessable, expiring, stored as a hash) |
| Back button / unsaved changes | Going back does not cancel the payment. The order is kept and its status is checked when the driver returns. A warning shows while a payment is in progress |

### 4.2 API

| Purpose | Method | Path | In page contract | New / existing |
|---|---|---|---|---|
| Open the fee page (amount, status, consent text) | GET | `/registration-fee/:token` | Added by this feature | New |
| Record consent | POST | `/drivers/:driverId/consent` | Yes | Existing |
| Start the payment, purpose `DRIVER_REGISTRATION_FEE` | POST | `/drivers/:driverId/payments` | Yes | Existing (verify it can carry a purpose, open question 8) |
| Payment webhook | POST | `/payments/webhook` | Yes | Existing |
| Admin confirms a payment (reason required) | POST | `/drivers/:driverId/payments/:paymentId/confirm` | Added by this feature | New |
| Resend or regenerate a link | POST | `/drivers/:driverId/payment-links` | Added by this feature | New |

A separate payment endpoint is created only if the existing one cannot carry a purpose safely.

### 4.3 API behaviour

| Concern | Handling |
|---|---|
| Duplicate Pay clicks | Pay disabled after the first click, plus an idempotency key. Never two orders |
| Slow or lost response | Show Pending or Processing. The driver can check the status. No second payment is started blindly |
| Late webhook | Status updates when it arrives. The webhook, after server-side verification, is the source of truth |
| Duplicate webhook | Processed once. The same event never records a payment twice |
| Back button | Navigating away is not a cancellation. The order is kept |
| Link reuse | The same link works while valid, including after a failed payment. A resend never creates a second order while one is pending |
| Admin confirm vs webhook | Both check `updated_at`. The later one gets a 409 |
| Credentials | Sent only after the backend confirms the payment. Failures are logged and can be retried |

## 5. Data

### 5.1 Fields

| Section | Field | Mandatory | Type | Validation |
|---|---|---|---|---|
| Consent | Consent accepted, text version, date and time | Yes | Record | Before the Pay button works |
| Payment | Amount | Yes | Number | From config (₹500 now), set on the server, never taken from the browser |
| Payment | Purpose | Yes | Text | `DRIVER_REGISTRATION_FEE` |
| Payment | Status | Yes | Select | `pending`, `processing`, `paid`, `failed`, `expired` |
| Payment | Reference, method, date and time | Yes | Record | From the payment provider |
| Payment link | Token (hash), expiry, created by, resend count | Yes | Record | Valid and not expired |
| Manual confirmation | Confirmed by, confirmed at, reason, reference | When used | Record | Reason required |
| Notification | Message, status, retry count | Yes | Record | Logged for every send |

### 5.2 Tables and migrations

| Table | New / existing | Purpose |
|---|---|---|
| `payment_links` | New | Link token hash, expiry, created by, resend count |
| `PaymentIntent` | Existing: reconcile | Add `purpose`, `confirmed_by`, `confirmed_at`, `confirm_reason` |
| `driver_consents` | New (proposed by page) | Consent with text version, captured on the fee page |
| `notifications` | New (proposed by page) | Add retry fields |
| `AuditLog` | Existing | Every consent, payment, manual confirmation and link resend |

### 5.3 Validation

| Rule | Where (app / API / both) |
|---|---|
| Link token valid and not expired | API |
| Consent accepted before the Pay button works | Both |
| One open fee order per driver | API |
| Amount set on the server | API |
| Webhook signature verified | API |
| Admin confirmation needs a reason | Both |
| Credentials sent only after status `paid` | API |

**Both** means the Angular app checks it first for an instant message, and the API checks again. **API** means only the server checks it.

### 5.4 Sensitive data

| Data | Handling |
|---|---|
| Payment reference | Visible to Driver (own), Admin, Super Admin. Hidden from Support. Audit logged |
| Link token | Stored only as a hash. Never shown after creation |
| Consent record | Audit logged. Visible per 2.2 |
| Browser | Nothing stored. The token is only in the URL |

## 6. Error handling

Page errors apply. Feature-specific cases:

| Case | What the user sees | Source |
|---|---|---|
| Link invalid or expired | "This payment link has expired. Contact Support for a new link." | Developer |
| Consent not ticked | "Accept the consent to continue." | Developer |
| Payment pending or processing | "Your payment is being processed. Check back in a few minutes." | Developer |
| Payment already made | "Registration fee already paid." | Developer |
| Payment failed | "Payment didn't go through. No money was taken. You can try again with the same link." | Developer |
| Money deducted, payment not confirmed | "We haven't received your payment confirmation yet. If money was deducted, please don't pay again. We'll confirm it shortly, or contact Support with your payment reference." | Developer |
| Credential notification failed | Staff see "Credentials not delivered. Retry." | Developer |
| Admin confirm conflicts with a newer change | "This payment changed while you were confirming. Review the latest status." | *(derived)* |

Source is `Developer` or `*(derived)*`.

## 7. Must have / must not have

### 7.1 Must have

1. A separate fee page opened from a notification link with no login. The link holds a secure, unguessable, expiring token.
2. Consent text read and ticked before payment. Pay stays disabled until then.
3. A configurable link expiry. Admin, Super Admin or Support resend a link for the existing order, never a duplicate order.
4. One open fee order per driver. A retry uses the same pending order.
5. The webhook is the source of truth. Admin or Super Admin can confirm manually with a reason, as an audited exception, not a bypass of gateway verification.
6. Credentials sent only after backend-confirmed payment, as a password-setup link by email and SMS to the driver's verified contacts. Failures logged and retryable. Subject to business approval (open question 2).
7. Notifications to the Driver, Admin and Super Admin on payment success or failure.
8. Audit log for every consent, payment, manual confirmation and link resend, with actor, action, time, order reference and status change.
9. Payment status shown as Pending, Processing, Successful or Failed from the backend-verified status. A delayed or lost response is not treated as failed.
10. Backend idempotency against duplicate orders and duplicate webhook events.
11. The existing order and its latest status recoverable after the driver closes the page or uses the back button.
12. Webhook signature and payment details verified before any status update.
13. Expired or invalid links cannot pay. A link never exposes another driver's application or payment.

### 7.2 Must not have

1. Digital signature, receipt generation, refunds, partial payments and staff-recorded cash or UPI. Out of scope until defined.
2. Credentials sent before the backend confirms payment.
3. Payment status set or confirmed by the browser.
4. Account activation or account status changes. Admin or Super Admin does that on the activation page.
5. Delete actions. Global deletion permissions are not changed.
6. KYC approval or rejection.
7. Full Aadhaar number shown to roles or stages not allowed.
8. Job access or driver portal access before the account is active.
9. Payment without accepted consent.
10. Duplicate orders or duplicate payment processing from retries, repeated clicks or repeated webhooks.

## 8. Reuse

| Item | Value |
|---|---|
| Reusable | No |
| Configurable parts | None. The fee amount and link expiry are settings of this project only |

## 9. Page linking questions

| # | Page question | Answer for this feature |
|---|---|---|
| 1 | Roles and what each sees | 2.1 and 2.2 |
| 2 | Driver vs staff | Driver only. Staff have no role except Admin, Super Admin and Support actions in 2.1 |
| 3 | APIs | Reuses consent, payments and webhook. New: open by token, Admin confirm, resend link |
| 4 | Status and notifications | Changes payment status only. Notifies Driver, Admin and Super Admin |
| 5 | Editing per stage | Application is locked. Only the link and payment status are active |
| 6 | Sensitive data and audit | Payment reference, link token hash, consent record. All audit logged |
| 7 | Browser storage | None. Token only in the URL |
| 8 | Errors | Page errors plus 8 in section 6 |
| 9 | Progress % | Not counted |
| 10 | 360 px and keyboard | Yes |
| 11 | Tab gating | Not applicable. Separate step |
| 12 | 409 conflicts | Yes. Admin confirm and webhook check `updated_at` |
| 13 | Aadhaar masking | No Aadhaar shown on this page |

## 10. Conflicts with the page

| # | Conflict | Resolution |
|---|---|---|
| 1 | Page flow was consent, fee, then submit, with "payment recorded before submit" | Page spec updated: the fee is paid after KYC. Submit no longer needs a payment |
| 2 | Page had no credential creation or sharing | Page spec updated: flow and 2.3 |
| 3 | Page let DEO, Sales & Marketing, Admin and Super Admin record cash or UPI and capture consent | Page spec updated: staff recording removed. Admin or Super Admin confirm manually |
| 4 | Support was status only | Page spec updated: Support also resends links |
| 5 | Page 2.3 notifies 7 roles on KYC changes | Page spec updated: payment events notify Driver, Admin and Super Admin |
| 6 | New route with no login and 3 new APIs outside the page | Page sections 4 and 5 updated |
| 7 | Page 6.7 refund rule and page open question 6 assume a fee paid before submit | Left as open questions (9 here) |

## 11. Impact analysis

| Area | Impact |
|---|---|
| Frontend | Fee page by token with consent text and checkbox, status view, Pay disabled until consent, 360 px and keyboard |
| Backend | Link generation, expiry and resend, idempotent orders, webhook verification, Admin confirm, password-setup link, notification retry |
| API | 3 existing endpoints reused, 3 new |
| Database | New `payment_links`. `PaymentIntent` gets `purpose` and confirmation columns. Notification retry fields |
| Error handling | 8 feature cases plus page cases |
| QA | Link expiry and reuse, duplicate Pay and webhook, late webhook, back button, consent gate, Admin confirm needs a reason, 409, credentials only after `paid`, role access, no cross-driver data |

## 12. Acceptance criteria

| # | Given | When | Then | Source |
|---|---|---|---|---|
| 1 | Consent not ticked | The driver is on the fee page | Pay stays disabled | *(derived)* |
| 2 | The link has expired | The driver opens it | Payment is blocked with the expired message. Admin, Super Admin or Support can resend a link | *(derived)* |
| 3 | A valid link and the driver left the page | The driver reopens it | The latest payment status shows | *(derived)* |
| 4 | Pay is clicked twice | | Only one order exists | *(derived)* |
| 5 | The same webhook arrives twice | | The payment is recorded once | *(derived)* |
| 6 | A payment is pending | A new link is sent | No second order is created | *(derived)* |
| 7 | Payment is `paid` | | The password-setup link goes out and the Driver, Admin and Super Admin are notified | *(derived)* |
| 8 | Payment is not `paid` | | No credentials are sent | *(derived)* |
| 9 | Admin confirms without a reason | | Blocked | *(derived)* |
| 10 | Support views a payment | | Status shows, reference does not | *(derived)* |
| 11 | A DEO or Sales & Marketing user opens the fee step | | Not allowed | *(derived)* |
| 12 | Admin confirms while a webhook just updated the payment | | 409 with the conflict message | *(derived)* |

## 13. New linking questions for the page

1. Does this feature open by a login or by a token link, and who can resend it?

## 14. Claude recommendations

Suggestions only. Not requirements until the developer accepts them.

| # | Recommendation | Status |
|---|---|---|
| 1 | Save the fee amount on each payment record, so old payments keep what was paid when the config changes | Proposed |
| 2 | Run a scheduled job that checks old `pending` orders against Razorpay and settles stuck ones | Proposed |
| 3 | Rate limit attempts to open a payment link | Proposed |
| 4 | Allow only one active link at a time. A resend replaces the old one | Proposed |

## 15. Open questions

| # | Question | Owner | Raised |
|---|---|---|---|
| 1 | Refund (`application-refund`) is out of scope for now | Developer | 2026-12-08 |
| 2 | Business approval to send a password-setup link by email and SMS | Developer | 2026-12-08 |
| 3 | Channels (email, SMS or both) for fee due and for payment success or failure notices | Developer | 2026-12-08 |
| 4 | Which payment method does the driver use online? | Developer | 2026-12-08 |
| 5 | How long before a pending payment counts as stuck? | Developer | 2026-12-08 |
| 6 | Default link expiry (for example 24 hours) | Developer | 2026-12-08 |
| 7 | Who writes the consent text, and is it versioned? (page open question 5) | Developer | 2026-12-08 |
| 8 | Verify the existing `/payments` endpoint can carry a purpose, against the current backend | Developer | 2026-12-08 |
| 9 | Refund eligibility in page 6.7 once the fee is paid after KYC | Developer | 2026-12-08 |

## 16. Changelog

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-12-08 | First spec from /feature guided questions. |

## Appendix: original description

Registration fee payment KYC verification complete hone ke baad ek separate step hoga.
- Ye initial registration form ke 3 tabs ka part nahi hoga.
- Ye Preferences ke baad immediately nahi aayega.
- Ye tab start hoga jab Admin KYC verification complete hone ke baad driver ke login credentials create karega.
- Driver ko payment notification milega.

Driver onboarding ke final stage mein a separate Registration Fee Payment step/page.

Online registration flow:
1. Driver submits registration form: Driver clicks Become a Driver and submits all required registration details.
2. Application received: Application details are received by Superadmin, Admin and Support.
3. Support team contacts the driver: Support explains company policies, benefits and other relevant information.
4. KYC assignment: Admin assigns a KYC verifier to validate the driver's documents.
5. KYC verification completed: The verifier validates the submitted documents.
6. Credentials created: Admin creates the driver's login credentials.
7. Payment notification: Driver receives a notification regarding the registration fee.
8. Registration fee payment: Driver completes the registration fee payment.
9. Credentials shared: After successful payment, login credentials are shared with the driver.

Consent checkbox, digital signature and receipt generation are not mentioned in your current process.

Role / Responsibility: Driver: submit registration details and pay registration fee. Support: contact driver and explain company policies and benefits. Admin: assign KYC verifier and create login credentials. KYC Verifier: verify submitted documents. Superadmin: receive registration application details.
- Driver online payment: payment is required, but the exact payment method is not yet specified.
- Staff cash/UPI payment recording: not defined in the current flow.
- Staff manually collecting payment: not defined.

Unspecified rules: successful payment: credentials shared. Failed payment, refund, partial payment, duplicate payment, payment receipt: not defined.

Consent: driver must read the consent text and tick the checkbox on the fee payment page before proceeding with payment. Payment should not be allowed until consent is accepted.
