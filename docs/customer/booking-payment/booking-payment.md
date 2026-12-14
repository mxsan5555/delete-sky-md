---
feature: Booking payment and pricing config
slug: booking-payment
page: Customer (../customer.md, v1.9.0)
status: Specified
version: 1.0.0
updated: 2026-12-14
roles_source: docs/roles.md (v3.2.0)
---

# Booking payment and pricing config

One fare service on the server gives the estimate before a booking and the final fare at `completed`. The customer pays through Razorpay (postpaid). Admin and Super Admin keep every amount and rule in a versioned pricing config.

| Where | `/bookings/new` (estimate), `/bookings/:bookingId` (pay), `/admin/pricing-config` |
|---|---|
| Users | Customer (pays). Driver (sees own fare). Admin, Super Admin (edit config). Support (view) |
| Release | First |

## 1. Roles

Role definitions: `docs/roles.md`. Same as the page, no new roles.

| Role | Can do | Notes |
|---|---|---|
| Customer | See the estimate and the final breakdown. Pay a completed booking | Own bookings only |
| Driver | See the fare of own booking | Never the customer's charges or payment details |
| Admin, Super Admin | View payments. View and edit the pricing config | Config edits are versioned |
| Support | View payments and the fare breakdown | Config view: open question 6 |
| Others | ❌ | |

Notifications: open question 4.

## 2. Flow

1. **Estimate:** on `/bookings/new` the server calculates an estimated fare with its lines, from the config version live now. It is saved on the booking when the request is sent.
2. **Final fare:** at `completed`, the server calculates distance and time, adds any late-start lines ([waiting-charges](../waiting-charges/waiting-charges.md)), any owed cancellation charge ([booking-cancellation-refund](../booking-cancellation-refund/booking-cancellation-refund.md)), and taxes. The total is rounded to the rupee. The lines are saved in `booking_charges`.
3. **Breakdown:** the customer sees each line. The driver sees the fare without the customer's charges.
4. **Pay:** after `completed`, the customer taps Pay, from the booking or My Bookings. Razorpay offers all methods.
5. **Status:** the payment changes only on the verified Razorpay webhook. The screen refreshes every 5 seconds after checkout. A failed payment can be retried.
6. **Pricing config:** Admin or Super Admin edits the values on `/admin/pricing-config`, adds a reason and saves. A new version is created. Existing bookings keep the version live when the driver accepted.

## 3. API

| Purpose | Method | Path |
|---|---|---|
| Estimated fare (driver, addresses, pickup time, job type, vehicle type) | POST | `/fare-estimate` (new) |
| Final fare breakdown and payment status | GET | `/bookings/:bookingId` |
| Start a payment (idempotency key). Returns the Razorpay order | POST | `/bookings/:bookingId/payments` |
| Razorpay webhook (signature verified, public) | POST | `/webhooks/razorpay` (new) |
| Pricing config: read versions | GET | `/pricing-config` |
| Pricing config: save a new version | PUT | `/pricing-config` |

Behaviour:
- Routes: the page routes, plus `/admin/pricing-config` (Admin and Super Admin only).
- The estimate and the final fare use the same fare service. Distance and time come from Google Maps on the server. Keys never reach the browser.
- The checkout result in the browser or app is never trusted. The status changes only on the webhook.
- Payment creation is idempotent. The webhook is idempotent by event id. Timeout after 15 seconds.
- Saving the pricing config returns 409 if someone else saved first.
- Zod validation on every endpoint. Same API for web and Flutter.

## 4. Data

| Item | Rule |
|---|---|
| Estimate | Distance, time, fare lines and total, from the config version live now |
| Final fare | Distance and time, late-start lines, owed cancellation charge, taxes. Saved as lines in `booking_charges` with the config version |
| Rounding | The final total is rounded to the rupee. Amounts are kept in paise |
| Pricing config keys | Fare per km, fare per minute, free minutes and rates for late start, cancellation window, fixed cancellation amounts, driver penalties, tax rate (open questions 1 to 3) |
| Config version | Number, who saved it, when, reason (max 200), the values |
| Payment | Booking, amount (set by the server), currency INR, Razorpay order id and payment id, method, status (`created`, `paid`, `failed`), attempts, paid time |

Tables: `PaymentIntent` (reconcile), `booking_charges`, `pricing_config` (new), `payment_events` (new, one row per webhook event id), `booking_events`, `AuditLog`. `Booking` gets the estimate, the final total and the config version.

Validation (Both = app + API, API = server only):
- Every amount and total is calculated on the server (API)
- Only a `completed` booking can be paid, and only once (API)
- The webhook signature and event id (API)
- Config values: positive numbers within limits, all keys present, a reason on save (Both)
- An owed cancellation charge is applied to one booking only (API)

Sensitive:
- No card or UPI details are stored, only the Razorpay ids.
- The Razorpay keys and the webhook secret stay on the server.
- Every payment, webhook event and config change is audit logged with old and new values.

## 5. Errors

Same as page 7, plus:

| Case | Message |
|---|---|
| Payment failed | "Payment failed. Your booking is saved; pay from My Bookings." |
| Not payable yet | "You can pay once the trip is completed." |
| Already paid | "This booking is already paid." |
| Estimate failed | "Couldn't estimate the fare. Try again." |
| Config value invalid | "Enter a valid amount." |
| Config changed by someone else (409) | "Someone else updated the pricing. Reload to see the latest." |
| Not allowed (config) | "You don't have access to this page." |

## 6. Rules

Must:
1. One fare service on the server for the estimate and the final fare.
2. An estimate on the booking form, and the final fare with a full breakdown when the trip is `completed`.
3. Pay a completed booking through Razorpay (all methods), from the booking or My Bookings.
4. The payment status set only by the verified Razorpay webhook. A failed payment can be retried.
5. The pricing config screen for Admin and Super Admin, with every amount and rule, versioned, and a reason on each save.
6. A booking keeps the config version live when the driver accepted.
7. Every payment, webhook event and config change is audit logged.

Must not:
1. A fare or total calculated, or accepted, from the browser or app.
2. Hard-coded amounts, rates or tax.
3. Changing a payment's status from the checkout result.
4. Storing card or UPI details.
5. The driver seeing the customer's charges or payment details.
6. A new config version changing an existing booking.

## 7. Acceptance criteria

All *(derived)*.

| # | Given / When | Then |
|---|---|---|
| 1 | The customer fills the booking form | An estimated fare shows, with its lines |
| 2 | The estimate fails | "Couldn't estimate the fare. Try again." |
| 3 | The trip is `completed` | The server saves the final fare lines and total, rounded to the rupee |
| 4 | The customer has an owed cancellation charge | It is added to this fare once |
| 5 | A late-start charge exists | It appears as a line in the breakdown |
| 6 | The customer taps Pay on a `completed` booking | A Razorpay order is created, and every method is offered |
| 7 | Pay tapped twice | One payment is created |
| 8 | The checkout says success, but no webhook has arrived | The status stays unpaid until the webhook |
| 9 | A verified webhook arrives | The booking is marked paid, and the event is saved |
| 10 | The same webhook event arrives twice | It is applied once |
| 11 | A webhook with a wrong signature | Rejected and logged |
| 12 | Payment fails | "Payment failed. Your booking is saved; pay from My Bookings." |
| 13 | Pay on a booking that is not `completed` | "You can pay once the trip is completed." |
| 14 | Pay on a booking that is already paid | "This booking is already paid." |
| 15 | Admin saves the pricing config | A new version is created with a reason, and existing bookings keep their version |
| 16 | Two admins save the config | The second gets "Someone else updated the pricing. Reload to see the latest." |
| 17 | A driver opens the booking | Sees the fare but not the customer's charges |
| 18 | The page opens at 360 px, keyboard only | Every control works |

## 8. Open questions

| # | Question | Raised |
|---|---|---|
| 1 | What is the GST rate on fares, and is it shown separately? (page open question 1) | 2026-12-14 |
| 2 | Is there a night charge? (page open question 2) | 2026-12-14 |
| 3 | What are the fare per km, the fare per minute, a minimum fare and the other config values? | 2026-12-14 |
| 4 | Who is notified about payments (success, failure, the final fare ready), and by which channel? | 2026-12-14 |
| 5 | What is the Google Maps cost control for the estimate (caching, budget alert)? | 2026-12-14 |
| 6 | Can Support view the pricing config? (assumed yes, read only) | 2026-12-14 |
| 7 | When must the customer pay: right after `completed`, or before the next booking? What if they don't? | 2026-12-14 |
| 8 | Is an invoice or receipt needed, and what is its format (GST invoice)? | 2026-12-14 |

Claude recommendations (not requirements until accepted):
- Keep this spec in step with `waiting-charges`, `booking-cancellation-refund`, `trip-tracking` and `my-bookings`.
- Cache an estimate for the same route for a few minutes, and set a monthly Google Maps budget alert.
- Show the estimate as "about" and the final fare as exact.
- Send a receipt as an in-app message when a payment succeeds.

## 9. Changelog

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-12-14 | First spec from /feature guided questions |

Original description: [booking-payment-source.md](booking-payment-source.md)
