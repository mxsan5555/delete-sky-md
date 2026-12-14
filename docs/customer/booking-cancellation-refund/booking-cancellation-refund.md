---
feature: Cancellation charges and refunds
slug: booking-cancellation-refund
page: Customer (../customer.md, v1.8.0)
status: Specified
version: 1.0.0
updated: 2026-12-14
roles_source: docs/roles.md (v3.2.0)
---

# Cancellation charges and refunds

The customer or the driver can cancel a booking. The server decides the charge or penalty from the status, the time to the pickup and the pricing config. A customer's charge is added to the next trip. A person (Admin or Super Admin) sends any refund.

| Where | `/bookings/:bookingId` (Cancel booking), Admin refunds list |
|---|---|
| Users | Customer, Driver (cancel own). Admin, Super Admin (view, send refunds). Support (view) |
| Release | First |

## 1. Roles

Role definitions: `docs/roles.md`. Same as the page, with one new action: Admin and Super Admin send refunds (`roles.md` is not changed here).

| Role | Can do | Notes |
|---|---|---|
| Customer | Cancel own booking. See the cancellation and own charge or refund | Never sees the driver's penalty |
| Driver | Cancel own booking. See the cancellation and own penalty | Never sees the customer's charge or refund |
| Admin, Super Admin | View cancellations, charges and refunds. Send refunds. Edit the amounts in the pricing config | Cannot change or reverse a saved charge |
| Support | View cancellations, charges and refunds | Read only |
| Others | ❌ | |

Visibility: both parties see the cancellation. The amounts are visible only to the person charged, Admin, Super Admin and Support.

Notifications:

| Event | To | Channel |
|---|---|---|
| Booking cancelled | The other party, without amounts | In-app |
| Refund sent, penalty applied | Open question 3 | Open question 3 |

## 2. Flow

1. The customer or driver taps "Cancel booking". A confirmation states the rule in plain words. The customer sees only their own charge.
2. **Customer cancels:**
   - More than 24 hours before the pickup, or before the driver accepts (`pending`): free.
   - Within 24 hours of the pickup, after accept and before `arrived`: a charge is saved and added to the customer's next trip fare.
   - After `arrived`: a fixed charge.
   - Amounts: open question 1.
3. **Driver cancels:** a penalty from the pricing config. Two cases: after reaching the customer, and before arriving. Amounts: open question 1.
4. The status becomes `cancelled`. The other party is told, without amounts.
5. **Charge unpaid:** if the customer never takes another trip, it stays unpaid (open question 4).
6. **Refund:** when money is due back, it shows in the Admin refunds list. Admin or Super Admin sends it outside the app and marks it as sent, with a reference.

## 3. API

| Purpose | Method | Path |
|---|---|---|
| What cancelling now would cost (the customer's own charge only) | GET | `/bookings/:bookingId/cancel-preview` (new) |
| Cancel (idempotency key, reason) | POST | `/bookings/:bookingId/cancel` |
| Booking with cancellation and own charge or refund | GET | `/bookings/:bookingId` |
| Refunds waiting to be sent (Admin, Super Admin) | GET | `/refunds?status=due` (new) |
| Mark a refund as sent (amount, reference, note) | POST | `/refunds/:refundId/sent` (new) |

Behaviour:
- Route is the page route as-is, with the confirmation on the booking page.
- Cancelling is allowed from `pending` to `in progress`. A cancel on a `completed` or `cancelled` booking returns 409.
- The server decides the charge from the status, the time to the pickup and the pricing config version. The client never sends an amount.
- A customer charge becomes a line on the customer's next trip fare. That is added by the server ([booking-payment](../booking-payment/booking-payment.md)).
- The cancel is idempotent. The button is disabled while sending. Timeout after 15 seconds.
- Zod validation on every endpoint. Same API for web and Flutter.

## 4. Data

| Item | Rule |
|---|---|
| Cancel | Booking, who cancelled, status at that time, time, reason (max 300), pickup time at that moment |
| Customer charge | `cancellation_late` (within 24 hours of the pickup, after accept, before arrival) or `cancellation_after_arrival` (fixed). Free more than 24 hours ahead or before accept. Added to the next trip fare |
| Driver penalty | `driver_cancel_before_arrival` or `driver_cancel_after_arrival`. Amounts from the pricing config |
| Unpaid charge | Stays on the customer's account as owed until a next trip applies it |
| Refund | Booking, customer, amount, status (`due`, `sent`), sent by, sent at, reference, note |
| Pricing config keys | Late-cancel window (24 hours), late-cancel amount, after-arrival amount, 2 driver penalties. The config version live at accept time is used |

Tables: `booking_charges` (new, with `owed` and `applied_to_booking_id`), `refunds` (new), `pricing_config` (read only here), `booking_events`, `AuditLog`. `Booking` gets `cancelled_by`, `cancelled_at` and the reason.

Validation (Both = app + API, API = server only):
- Reason max 300 (Both)
- Cancel only from `pending` to `in progress` (API)
- All amounts calculated on the server from the config (API)
- One cancellation per booking, one charge line per type (API)
- Only Admin and Super Admin can mark a refund sent, once per refund (API)

Sensitive: each charge or penalty is visible only to the person charged, Admin, Super Admin and Support. Cancellations, charges, penalties and refunds are audit logged with old and new values.

## 5. Errors

Same as page 7, plus:

| Case | Message |
|---|---|
| Already completed or cancelled | "This booking can't be cancelled now." |
| Cancel failed | "Couldn't cancel. Try again." |
| Booking not found or not yours | "Booking not found." |
| Refund already sent | "This refund is already marked as sent." |
| Not allowed (refund) | "You don't have access to this page." |

## 6. Rules

Must:
1. A "Cancel booking" action for the customer and the driver, from `pending` to `in progress`, with a confirmation that states the rule in plain words.
2. Customer cancellation: free more than 24 hours before the pickup or before the driver accepts. Within 24 hours the charge is added to the next trip. After the driver arrives, a fixed charge.
3. Driver cancellation: a penalty from the pricing config (the amounts are decided later).
4. All amounts and the 24 hour window come from the pricing config. The server calculates every amount.
5. Both parties see the cancellation, but never each other's charge, penalty or refund.
6. Admin and Super Admin see the refunds that are due and mark them as sent.
7. Every cancellation, charge, penalty and refund is audit logged.

Must not:
1. Hard-coded amounts or the 24 hour window.
2. The customer's charge or refund shown to the driver, or the driver's penalty shown to the customer.
3. A cancellation or charge changed by the client, Support, or Admin after it is saved.
4. Taking money from the saved bank or UPI at cancellation (the charge is added to the next trip).
5. Cancelling a `completed` or already `cancelled` booking.
6. Auto re-assigning the booking to another driver.

## 7. Acceptance criteria

All *(derived)*.

| # | Given / When | Then |
|---|---|---|
| 1 | The customer cancels more than 24 hours before the pickup | Free, and the booking is `cancelled` |
| 2 | The customer cancels while the booking is `pending` | Free |
| 3 | The customer cancels within 24 hours of the pickup, after the driver accepted | A charge line is saved and added to the next trip fare |
| 4 | The customer cancels after `arrived` | The fixed charge applies |
| 5 | The customer has no next trip | The charge stays unpaid |
| 6 | The driver cancels | A penalty is saved, and the customer is told of the cancellation without the amount |
| 7 | A customer opens the booking | Sees the cancellation and own charge, never the driver's penalty |
| 8 | A driver opens the booking | Sees the cancellation and own penalty, never the customer's charge or refund |
| 9 | Cancel tapped twice | One cancellation is recorded |
| 10 | Cancelling a `completed` or `cancelled` booking | "This booking can't be cancelled now." |
| 11 | The pricing config amounts change after the booking is accepted | The booking keeps the version it was accepted with |
| 12 | Admin or Super Admin opens the refunds due | Sees the list and marks a refund as sent with a reference |
| 13 | The same refund marked sent twice | "This refund is already marked as sent." |
| 14 | Support opens a cancelled booking | Read only, with no refund action |
| 15 | The confirmation before cancelling | Shows the rule in plain words and the customer's own charge only |
| 16 | The page opens at 360 px, keyboard only | Every control works |

## 8. Open questions

| # | Question | Raised |
|---|---|---|
| 1 | What are the fixed amounts (late cancel, after arrival) and the driver penalties (after reaching the customer, before arriving)? | 2026-12-14 |
| 2 | When is a refund due, given that payment is postpaid? | 2026-12-14 |
| 3 | Who is notified when a refund is marked as sent or a penalty applies, and by which channel? | 2026-12-14 |
| 4 | If the customer never takes another trip, how is the unpaid charge collected, or is it written off after some time? | 2026-12-14 |
| 5 | How is a driver's penalty recovered: deducted from payouts (needs the driver's bank details), and when? | 2026-12-14 |
| 6 | Can a customer or driver cancel after `started`? The driver's cases are decided later, and the page's running-trip rule is removed until then | 2026-12-14 |
| 7 | Does GST apply to cancellation charges? (page open question 1) | 2026-12-14 |
| 8 | Can Admin or Super Admin reverse a refund or a charge in a dispute? (assumed no) | 2026-12-14 |

Claude recommendations (not requirements until accepted):
- Keep this spec in step with `booking-payment` (the next trip fare and refunds), `waiting-charges` and `trip-tracking` (the statuses).
- Show the customer a clear cancellation policy before they confirm a booking.
- Add a reason list (for example "Change of plans", "Driver late") so disputes are easier to review.
- Notify the customer when a refund is sent.

## 9. Changelog

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-12-14 | First spec from /feature guided questions |

Original description: [booking-cancellation-refund-source.md](booking-cancellation-refund-source.md)
