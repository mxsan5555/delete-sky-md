---
page: Customer
slug: customer
app: mera-driver (Angular 21) + mera-driver-api (Express, Prisma, PostgreSQL) + Flutter app (same API)
status: Draft
version: 1.1.0
updated: 2026-12-11
roles_source: docs/roles.md (v3.2.0)
---

# Customer

A customer signs up by email or phone and searches for drivers. They book one driver for a saved address. Nearby drivers get the request, and the first to accept takes it. Both sides see the ETA, and the trip is tracked live. Payment is postpaid, with waiting, late-start and cancellation rules. Both sides see their booking history.

| Users | Customer. Driver (sees the booking side). Admin, Super Admin, Support |
|---|---|
| Labels | "My Account", "Find a Driver", "My Bookings" |
| Stack | Angular 21 (`mera-driver` app), Express + Prisma + Zod + PostgreSQL, Google Maps (ETA, maps), WebSocket (live tracking), Firebase push + SMS fallback (driver alerts), Razorpay. The separate Flutter app must give the same journey on the same API |
| Release | All 11 features in the first release |

## 1. Roles

Role definitions: `docs/roles.md` (3.2 Customer). Only page-specific rules here.

| Role | View | Create | Edit | Delete | Export | Status |
|---|---|---|---|---|---|---|
| Customer | Own | Own (self sign-up only) | Own | ❌ | Own | ❌ |
| Driver | Partial (on own bookings) | ❌ | ❌ | ❌ | ❌ | ❌ |
| Admin, Super Admin | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ |
| Support | Partial (view only) | ❌ | ❌ | ❌ | ❌ | ❌ |
| DEO, Sales & Marketing, KYC Validator, Contributor | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Company, Vendor | Later (open question 7) | | | | | |

- No internal role creates a customer.
- Search is public. Booking needs a signed-in customer with a complete profile (name, photo, 1 address) and a verified email.
- One login can hold both the driver and customer roles, with a role switch. This affects the Add a Driver `driver-sign-in` page.
- Admin and Super Admin can block a customer. Blocking stops sign-in and cancels upcoming bookings.

### 1.1 Visibility

| Data | Customer | Driver (own booking) | Support | Admin, Super Admin |
|---|---|---|---|---|
| Name, photo | ✅ | First name, photo | ✅ | ✅ |
| Phone, email | ✅ | Masked phone | ✅ | ✅ |
| Addresses | ✅ | Trip pickup and drop only | City | ✅ |
| Date of birth, gender, languages | ✅ | Languages | ✅ | ✅ |
| Bank and UPI | ✅ | ❌ | Last 4 | ✅ |
| Driver preferences | ✅ | ❌ | ✅ | ✅ |
| Bookings, fares, charges | ✅ | Own bookings | ✅ | ✅ |
| Rating given | ✅ | Own rating | ✅ | ✅ |

Customers see only active, KYC-approved drivers. They see the name, photo, rating, experience, languages and vehicles, and never the driver's documents, Aadhaar, bank or full address.

### 1.2 Notifications

Not confirmed by the developer. Listed under Claude recommendations until each feature spec confirms them.

## 2. Features

| # | Feature | Spec | Status |
|---|---|---|---|
| 1 | Customer sign-up and sign-in (OTP, Google, one login with the driver role) | [customer-sign-in](./customer-sign-in/customer-sign-in.md) | Specified |
| 2 | Personal Details (personal, labelled addresses, bank) | [customer-personal-details](./customer-personal-details/customer-personal-details.md) | Not started |
| 3 | Driver Preferences | [customer-driver-preferences](./customer-driver-preferences/customer-driver-preferences.md) | Not started |
| 4 | Driver search (public) | [driver-search](./driver-search/driver-search.md) | Not started |
| 5 | Booking request (nearby drivers, first to accept, timeout) | [booking-request](./booking-request/booking-request.md) | Not started |
| 6 | Trip tracking (ETA, arrival, live location) | [trip-tracking](./trip-tracking/trip-tracking.md) | Not started |
| 7 | Waiting and late-start charges | [waiting-charges](./waiting-charges/waiting-charges.md) | Not started |
| 8 | Cancellation charges and refunds | [booking-cancellation-refund](./booking-cancellation-refund/booking-cancellation-refund.md) | Not started |
| 9 | Booking payment and pricing config | [booking-payment](./booking-payment/booking-payment.md) | Not started |
| 10 | My Bookings (current, upcoming, completed). Shared with the driver portal | [my-bookings](./my-bookings/my-bookings.md) | Not started |
| 11 | Driver rating after a trip | [driver-rating](./driver-rating/driver-rating.md) | Not started |

Related pages: `driver-portal` (the driver accepts requests, runs the trip, sees own history), `pricing-config` (Admin screen, defined in booking-payment), [add-a-driver](../add-a-driver/add-a-driver.md) (the field rules reused here).

## 3. Routing

| Item | Value |
|---|---|
| Routes | `/customer/sign-in`, `/account?tab=personal\|preferences`, `/drivers/search?near=&vehicle=&lang=`, `/drivers/:driverId/profile`, `/bookings/new?driverId=&addressId=`, `/bookings/:bookingId`, `/bookings?tab=current\|upcoming\|completed` |
| Access | Search and driver profile: public. Everything else: signed-in customer (own data only) |
| Not logged in / wrong role / not found | `/customer/sign-in?redirect=<url>` / 403 "You don't have access to this page." / 404 "Booking not found." |
| Unsaved changes | Route guard + `beforeunload` on My Account |
| SEO, deep links | Search and driver profile are indexable. Account and bookings are `noindex`. The Flutter app follows the same journey |

## 4. API

Root mounted, no `/api/v1`. New endpoints, reconciled with the existing `Customer` and `Booking` models. Each feature spec has the details.

| Purpose | Method | Path | Roles |
|---|---|---|---|
| OTP and Google sign-up and sign-in | POST | `/customers/auth/otp`, `/customers/auth/verify`, `/customers/auth/google` | Public |
| Email verify, sessions | POST, GET | `/customers/me/email/otp`, `/customers/me/email/verify`, `/customers/me/sessions` | Customer |
| Shared login: me, role switch, sign out | GET, POST | `/auth/me`, `/auth/role`, `/auth/sign-out`, `/auth/sign-out-all` | Signed in |
| Block or unblock | PATCH | `/customers/:customerId/status` | Admin, Super Admin |
| Profile and sections | GET, PATCH | `/customers/me`, `/customers/me/sections/:section` | Customer |
| Addresses | GET, POST, PATCH, DELETE | `/customers/me/addresses[/:addressId]` | Customer |
| Driver preferences | PUT | `/customers/me/preferences` | Customer |
| Search drivers | GET | `/drivers/search` | Public |
| Create booking | POST | `/bookings` | Customer |
| Driver accepts or declines | POST | `/bookings/:bookingId/accept`, `/decline` | Driver |
| Booking detail, list | GET | `/bookings/:bookingId`, `/bookings?tab=` | Customer, Driver (own), Admin, Support |
| Arrive, start, wait, end | POST | `/bookings/:bookingId/arrive`, `/start`, `/wait`, `/end` | Driver (customer confirms start) |
| Cancel | POST | `/bookings/:bookingId/cancel` | Customer, Driver |
| Pay | POST | `/bookings/:bookingId/payments` | Customer |
| Rate | POST | `/bookings/:bookingId/rating` | Customer |
| Live location | WebSocket | `/ws/bookings/:bookingId` | Booking parties only |
| Pricing config | GET, PUT | `/pricing-config` | Admin, Super Admin |

Notes:
- Zod validation on every endpoint.
- Fares are calculated on the server only.
- Payment status changes only on a verified Razorpay webhook.
- Google Maps keys stay on the server or are restricted by domain and app.

## 5. Data

### 5.1 Fields

| Area | Field | Required | Rule |
|---|---|---|---|
| Personal | Same rules as [add-a-driver personal-details](../add-a-driver/personal-details/personal-details.md) | | Last name and email optional, no religion |
| Address | Current, permanent | Yes | Same rules as the driver |
| Address | Other addresses | No, many allowed | Label (Personal, Family, Office, Other) + line 1, line 2, city, state, PIN |
| Bank | UPI or bank account | No | Same as the driver, no QR code. Encrypted. Used for refunds and charges |
| Driver preferences | Near by, job (shift, duration), language, vehicle, states | No | Same options as the driver's Preferences tab |
| Booking | Pickup address | Yes | Saved address or a new one |
| Booking | Destination | Depends on the job type | |
| Booking | Start date and time | Yes | Not in the past |
| Booking | Job type, vehicle type, own vehicle (yes or no), notes | Job type, vehicle: yes | Lookups |
| Booking card | Driver photo, start location, destination, start time, estimated end, late start, cost (taxes and charges), status | | Status: pending, accepted, arriving, running, completed, cancelled |
| Rating | Stars 1 to 5, comment | Stars: yes | Completed bookings only, once |

### 5.2 Tables

| Table | New / existing | Holds |
|---|---|---|
| `Customer` | Existing, reconcile | Core record |
| `customer_addresses` | New | Labelled addresses |
| `customer_bank_accounts` | New | Encrypted, last 4 |
| `customer_preferences`, `customer_preference_values` | New | Driver preferences |
| `Booking` | Existing, reconcile | Booking, status, times, fare |
| `booking_events` | New | Accept, arrive, start, wait, end, cancel, with time and actor |
| `booking_locations` | New | Live location points (retention: open question 3) |
| `booking_charges` | New | Fare lines: distance, time, waiting, late start, cancellation, penalty, tax |
| `pricing_config` | New | Every amount and rule, versioned, edited by Admin |
| `driver_ratings` | New | Ratings |
| `PaymentIntent` | Existing, reconcile | Booking payments and charges |

### 5.3 Validation, sensitive data, storage

Validation:
- Every rule is checked in the app and again in the API.
- One driver per booking.
- Only active, KYC-approved drivers appear in search or can be booked.

Sensitive data:
- Bank and UPI details are encrypted.
- The customer's phone is masked for the driver.
- Live location is visible only to the 2 booking parties and Admin.

Storage and audit:
- The session lives in an httpOnly cookie. Sensitive fields are held in memory only.
- Every booking event and every money change is logged.

## 6. Workflow and status rules

**Booking:**
1. The customer picks a driver and an address and sends the request.
2. The request goes to nearby drivers by push, with SMS as the fallback.
3. The first driver to accept gets the booking. If nobody accepts before the timeout, the customer is told.
4. Both sides see the ETA, and the driver's location is tracked live.
5. The driver arrives, then the trip starts, then it ends.
6. The fare is calculated and the customer pays (postpaid).

**Charges** (every amount comes from the pricing config, editable by Admin and Super Admin):

| Rule | Default |
|---|---|
| Fare | Distance + time |
| Waiting | First 5 minutes free, then ₹5 per minute |
| Driver late start | First 5 minutes free, then a ₹5 per minute penalty |
| Customer late start | First 5 minutes free, then a ₹5 per minute charge |
| Taxes | GST (rate: open question 1) |

**Cancellation:**

| Case | Result |
|---|---|
| Customer cancels before the driver accepts | Free |
| Customer cancels after accept, before arrival | Fixed fee |
| Customer cancels after arrival or during the trip | Time used + fee |
| Driver cancels before the trip starts | Driver penalty |
| Driver cancels a running trip | Customer pays the time used. Driver pays the fee + penalty (open question 5) |

Customer charges come from the saved bank or UPI details. Driver penalties are recovered from the driver.

## 7. Errors

| Case | Message |
|---|---|
| Offline | "You're offline. Your unsaved changes are kept on this tab." |
| Invalid input | Message under the field, plus a summary at the top |
| 403 | "You don't have access to this page." |
| 404 | "Booking not found." |
| 5xx or timeout | "Couldn't save. Try again." with Retry |
| No driver nearby | "No drivers available nearby. Try again or change the time." |
| Driver cancelled | "Driver cancelled. Finding another driver…" |
| Payment failed | "Payment failed. Your booking is saved; pay from My Bookings." |

## 8. Rules

Must:
1. Self sign-up by email or phone OTP, or Google. Search without login; booking needs login, a complete profile and a verified email.
2. Multiple labelled addresses. Every booking starts from one.
3. Nearby drivers are alerted, and the first to accept wins. A timeout tells the customer.
4. Both sides see the ETA. Live tracking from accept to trip end.
5. Postpaid fare with a cost breakdown (distance, time, waiting, late start, taxes).
6. Every money rule comes from the Admin pricing config. Nothing is hard-coded.
7. A cancellation charge or penalty for each case.
8. My Bookings: current, upcoming and completed, with counts. The driver sees the same from their side.
9. Rate the driver after a completed trip.
10. Web and Flutter give the same journey on one API.
11. Mobile first, WCAG 2.2 AA, keyboard only.

Must not:
1. Company and Vendor bulk search (later).
2. The customer seeing the driver's documents, Aadhaar, bank or full address.
3. The driver seeing the customer's full phone number, bank or non-trip addresses.
4. Inactive, suspended or non-approved drivers in search.
5. Support editing customer records.
6. More than one driver per booking.
7. Fares calculated in the browser.

## 9. Every feature spec must answer

1. Which roles use it, and what does each see (1.1)?
2. Is it the same on web and Flutter, using the same API?
3. Which booking status does it change, and is the event logged in `booking_events`?
4. Which notifications does it send, to whom, by which channel?
5. Does it move money? Which pricing config keys does it read, and how are duplicates prevented?
6. Does it use live location or Google Maps, and how are the cost and the update rate controlled?
7. Which errors does it add, and does it handle offline, timeout and 409?
8. Does it work at 360 px and by keyboard?

## 10. Risks

| Risk | Mitigation |
|---|---|
| A bank or UPI account can't be charged without prior authorisation | Razorpay UPI AutoPay or an e-mandate when booking (recommendation 1) |
| Google Maps costs grow with ETA and tracking calls | Server-side caching, throttled location updates, budget alerts |
| Web and Flutter drift apart | This spec and one API contract are the single source for both teams |
| Recovering driver penalties | Deduct from payouts (needs driver bank details, add-a-driver) |
| Location data privacy (DPDP) | Short retention, parties-only access |
| No driver accepts | A clear timeout and retry flow |

## 11. Open questions

| # | Question | Raised |
|---|---|---|
| 1 | What is the GST rate on fares, and is it shown separately? | 2026-12-11 |
| 2 | Is there a night charge? | 2026-12-11 |
| 3 | How long is live location kept after a trip? | 2026-12-11 |
| 4 | Does the driver call the customer through a masked number (Exotel or similar, paid), or is the phone not shared at all? | 2026-12-11 |
| 5 | Driver cancels a running trip: confirm that the customer pays the time used and the driver pays the fee + penalty | 2026-12-11 |
| 6 | Booking acceptance timeout, and the radius for "nearby" drivers? | 2026-12-11 |
| 7 | Company and Vendor bulk search ("bulk vs bulk"): when, and on which page? | 2026-12-11 |

Claude recommendations (not requirements until accepted):
1. Razorpay UPI AutoPay or e-mandate when booking, for cancellation charges.
2. Notifications (each to be confirmed in the feature specs):
   - New request: nearby drivers.
   - Accept, ETA and arrival: the customer.
   - Start and end: both sides.
   - Waiting started: both sides.
   - Cancellation: the other party, plus Admin and Support if the trip was running.
   - No driver: the customer.
   - Disputes: Admin, Super Admin, Support.
3. Auto re-assign to the next nearby driver when a driver cancels before the trip starts.
4. Throttle location updates to every 5 seconds while moving, slower when stopped.
5. A single fare service, used for both the estimate and the final cost.

## 12. Changelog

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-12-11 | First spec from /page guided questions |
| 1.1.0 | 2026-12-11 | Feature customer-sign-in specified: Google sign-in, one login with a role switch, booking prerequisites, block and unblock, 7 auth APIs |

Original description: [customer-source.md](customer-source.md)
