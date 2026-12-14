---
feature: Trip tracking
slug: trip-tracking
page: Customer (../customer.md, v1.6.0)
status: Specified
version: 1.0.0
updated: 2026-12-11
roles_source: docs/roles.md (v3.2.0)
---

# Trip tracking

From the moment the driver accepts, both sides see the ETA and the driver's live location. The status moves from `accepted` to `completed`. The driver enters an OTP at the pickup, marks the trip started, and ends it at the drop.

| Where | `/bookings/:bookingId` (the driver's side is in `driver-portal`) |
|---|---|
| Users | Customer, Driver (the 2 booking parties). Admin, Super Admin (view). Support (view status and ETA) |
| Release | First |

## 1. Roles

Role definitions: `docs/roles.md`. Same as the page, no new roles.

| Role | Can do | Notes |
|---|---|---|
| Customer | See the OTP, the ETA, the live location and the status | |
| Driver | Share location. Mark on the way, enter the OTP, mark started, end the trip | Only for their own booking |
| Admin, Super Admin | View the trip and its location | Read only |
| Support | View the status and ETA | No live location |
| Others | ❌ | |

Visibility: per page 1.1 and 5.3. Live location is visible only to the 2 parties and Admin. The driver sees a masked customer phone.

Notifications: open question 1.

## 2. Flow

1. **`accepted`:** the driver accepted ([booking-request](../booking-request/booking-request.md)). The customer sees the trip OTP.
2. **`on the way`:** the driver taps "Start driving to pickup". Both sides see the ETA to the pickup and the live location.
3. **`arrived`:** the driver enters the customer's OTP at the pickup.
4. **`started`:** the driver marks the trip as begun. Both sides see the ETA to the drop.
5. **`in progress`:** set by the server once the driver has covered 2% of the planned trip distance.
6. **`completed`:** the driver taps "End trip" at the drop. Tracking stops.

Status moves forward one step at a time. The `wait` step is in [waiting-charges](../waiting-charges/waiting-charges.md).

## 3. API

| Purpose | Method | Path |
|---|---|---|
| Status, ETA, route | GET | `/bookings/:bookingId` |
| Driver heads to the pickup (`on the way`) | POST | `/bookings/:bookingId/depart` (new) |
| Driver arrives, enters the OTP (`arrived`) | POST | `/bookings/:bookingId/arrive` |
| Driver marks the trip started (`started`) | POST | `/bookings/:bookingId/start` |
| Driver ends the trip (`completed`) | POST | `/bookings/:bookingId/end` |
| Live location and status updates | WebSocket | `/ws/bookings/:bookingId` |
| Location fallback when the socket is down | POST | `/bookings/:bookingId/location` (new) |

Behaviour:
- Route is the page route as-is. The back button never repeats an action.
- `in progress` is set by the server, with no endpoint.
- Every status change is idempotent. A change from the wrong status returns 409.
- The ETA and route come from Google Maps on the server, cached and recalculated at an interval (open question 2). Keys never reach the browser.
- Location is sent about every 5 seconds while moving, slower when stopped.
- If the socket drops, the page refreshes every 10 seconds and reconnects with a back-off.
- Zod validation on every endpoint. Same API for web and Flutter.

## 4. Data

| Item | Rule |
|---|---|
| Status | `accepted`, `on the way`, `arrived`, `started`, `in progress`, `completed`. Forward only, one step at a time |
| Trip OTP | Generated on accept, shown to the customer, entered by the driver at the pickup. Stored hashed (details: open question 3) |
| Planned trip | Distance and route from the pickup to the drop (Google Maps, server side) |
| ETA | To the pickup while `on the way`. To the drop while `started` and `in progress` |
| Location point | Latitude, longitude, accuracy, speed, recorded time |
| Times | `departed_at`, `arrived_at`, `started_at`, `in_progress_at`, `ended_at` |

Tables: `Booking` (reconcile: new status values and times, planned distance, OTP hash, expiry and attempts), `booking_events`, `booking_locations`, `AuditLog`. No other new table.

Validation (Both = app + API, API = server only):
- Only the booking's driver can send location or change status (API)
- Status changes in order only (API)
- Latitude and longitude in range, recorded time not in the future, accuracy limit (API)
- OTP matches, is not expired and tries are not exceeded (API)

Sensitive:
- Location is visible only to the 2 parties and Admin.
- The OTP is never in logs or in responses to the driver.
- Every status change and OTP attempt is audit logged.

## 5. Errors

Same as page 7, plus:

| Case | Message |
|---|---|
| Wrong OTP | "Wrong code. Ask the customer to check it." |
| OTP expired | "Code expired. Ask for a new one." |
| Too many wrong tries | "Too many attempts. Try again later." |
| Location off (driver) | "Turn on location to continue the trip." |
| Connection lost | "Live tracking paused. Reconnecting…" |
| Wrong status (409) | "This trip has already moved on. Reload to see the latest." |
| Booking not yours | "Booking not found." |

## 6. Rules

Must:
1. The status flow `accepted`, `on the way`, `arrived`, `started`, `in progress`, `completed`, moving forward only.
2. The ETA and the driver's live location for both parties, from accept to the end.
3. The trip OTP: the customer sees it, the driver enters it at the pickup, and that sets `arrived`.
4. The driver marks `started` and `completed`. The server sets `in progress` at 2% of the planned trip distance.
5. Location updates about every 5 seconds while moving, slower when stopped.
6. A "Live tracking paused" state with a reconnect, and a 10 second refresh as the fallback.
7. Every status change, OTP attempt and the location stream are logged. Location access is limited to the 2 parties and Admin.

Must not:
1. Tracking before the driver accepts, or after `completed`.
2. Anyone but the 2 parties and Admin seeing the live location (Support sees status and ETA only).
3. Moving a status backwards, or skipping a step.
4. The driver completing the trip without `started`.
5. The OTP shown to the driver, or kept in logs.
6. Hard-coding the 2% rule.

## 7. Acceptance criteria

All *(derived)*.

| # | Given / When | Then |
|---|---|---|
| 1 | The driver accepts a request | Status `accepted`, and the customer sees the OTP |
| 2 | The driver taps "Start driving to pickup" | Status `on the way`, and both sides see the ETA and live location |
| 3 | The driver enters the correct OTP at the pickup | Status `arrived`, and the customer is told |
| 4 | Wrong OTP | "Wrong code. Ask the customer to check it." |
| 5 | Too many wrong tries | "Too many attempts. Try again later." |
| 6 | The driver marks the trip started | Status `started` |
| 7 | The driver has covered 2% of the planned trip distance | The server sets `in progress` |
| 8 | The driver taps "End trip" after `started` | Status `completed`, and tracking stops |
| 9 | The driver taps "End trip" before `started` | Blocked |
| 10 | A status change from the wrong status | 409 "This trip has already moved on. Reload to see the latest." |
| 11 | The same status change sent twice | One change is recorded |
| 12 | The socket drops | "Live tracking paused. Reconnecting…", and the page refreshes every 10 seconds |
| 13 | A driver other than the booking's driver sends a location | "Booking not found." |
| 14 | Support opens a trip | Status and ETA only, no live location |
| 15 | The driver's location is off | "Turn on location to continue the trip." |
| 16 | The page opens at 360 px, keyboard only | Every control works |

## 8. Open questions

| # | Question | Raised |
|---|---|---|
| 1 | Who is notified at each status change, and by which channel? | 2026-12-11 |
| 2 | How often is the ETA recalculated, and what is the Google Maps budget? | 2026-12-11 |
| 3 | The trip OTP: how many digits, how long it is valid, how many wrong tries, and when it is generated | 2026-12-11 |
| 4 | How long is live location kept after a trip? (page open question 3) | 2026-12-11 |
| 5 | You answered "yes" to changing the validation or error messages but gave no details. What should change? | 2026-12-11 |
| 6 | Is the 2% of the planned trip distance kept in the Admin pricing config? | 2026-12-11 |
| 7 | What happens if the driver's connection is lost for a long time during a trip? | 2026-12-11 |
| 8 | Can the customer or driver cancel after `arrived`? (`booking-cancellation-refund` decides, but the status must allow it) | 2026-12-11 |

Claude recommendations (not requirements until accepted):
- Keep this spec in step with `waiting-charges` (it will use the `arrived` and `started` times), `booking-cancellation-refund`, `booking-payment` and `my-bookings`.
- Recalculate the ETA every 30 to 60 seconds, and only when the driver has moved.
- Store the 2% rule in the Admin pricing config.
- Add a short trip summary with the actual distance and times when the status is `completed`.

## 9. Changelog

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-12-11 | First spec from /feature guided questions |

Original description: [trip-tracking-source.md](trip-tracking-source.md)
