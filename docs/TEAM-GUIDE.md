# Team guide: Mera Driver specs

How to continue the spec work, and how to read the specs. Read this first, then pick the next piece of work from section 4.

## 1. What this repo is

Business requirement specs for **Mera Driver**: pages and features, written before any code. Developers build from these specs.

| Item | Value |
|---|---|
| Repo | https://github.com/mxsan5555/delete-sky-md.git |
| Working branch | `Add/A-Driver-11Dec26` |
| Target code | skylabs monorepo: `apps/mera-driver` (Angular 21), `apps/mera-driver-api` (Express, Prisma, Zod, PostgreSQL) |
| Mobile | A separate Flutter app on the same API. It must give the same journey as the web |
| Services | Cloudflare R2 (private files), Railway (API, database), Vercel (web), Razorpay, Google Maps, in-app notifications |

## 2. Folder layout

```
docs/
  roles.md                      roles, purpose, role-to-role CRUD (source of truth)
  TEAM-GUIDE.md                 this file
  <page>/
    <page>.md                   page spec
    <page>-source.md            the requester's original words, unedited
    <feature>/
      <feature>.md              feature spec
      <feature>-source.md       original words for the feature
.claude/
  commands/page.md              /page command
  commands/feature.md           /feature command
  templates/page-template.md    page format
  templates/feature-template.md feature format
```

## 3. How to write a spec

Use Claude Code in this folder.

| Step | Command | Result |
|---|---|---|
| New page | `/page <description>` | `docs/<page>/<page>.md` |
| Feature on a page | `/feature <page-slug> <feature-slug>` | `docs/<page>/<feature>/<feature>.md`, page updated |

Each command asks 6 rounds of questions, one at a time:
1. Roles
2. Features (or the feature's steps)
3. API and routing
4. Data, errors and validation
5. Must have and must not have
6. Reuse

Answer each round, or reply `skip` to turn it into an open question. Claude then shows a summary. Choose **Write the spec**.

### Rules every spec follows

1. **Roles come from `docs/roles.md` only.**
   - Never redefine a role in a spec.
   - If a role rule changes, update `roles.md`: bump its version and add a changelog row.
   - Keep `roles.md` to roles, purpose and CRUD. No feature details.
2. **Keep it short.**
   - Simple English, tables and bullets.
   - No repeated text, no analysis sections.
   - Answered questions go into the body. Only open questions stay in the list.
3. **Requirements vs ideas.** Your decisions are requirements. Claude's ideas go under "Claude recommendations" until you accept them.
4. **Original words.** The requester's text goes unedited into the `-source.md` file.
5. **Versions.**
   - Every change bumps `version`, sets `updated` and adds a changelog row.
   - A feature spec's `page:` line names the page version it matches.
6. **API style.** Routes at the root, no `/api/v1`. Zod validation on every endpoint. Masking and money calculations happen on the server only.
7. **Writing style.**
   - Active voice. No em dashes.
   - Banned words: delve, leverage, robust, seamless, furthermore, moreover.
   - Use numbers, not "many".
8. **Security.**
   - No secrets in the repo.
   - Keys go in environment variables.
   - HTTPS in production.
   - Input validation on every endpoint.

### Git rules

- **Commit message:** one line, `type(scope): Title`. Example: `docs(customer): Specify booking-request feature`. No body.
- **No AI attribution:** no "Co-Authored-By", no "Generated with".
- **One commit per finished piece of work.** Review the staged files before committing.
- **Access:** this repo pushes as `mxsan5555`. Ask the owner for access before pushing.

## 4. Where we are (2026-12-14)

### Page: Add a Driver (`docs/add-a-driver`, v2.1.0)

All 11 features are specified:
1. personal-details
2. document-upload
3. job-preferences
4. consent-and-fee
5. kyc-status-tracking
6. driver-activation
7. missing-document-reminders
8. document-expiry
9. application-refund
10. kyc-notifications
11. profile-change-requests

**Related pages still to spec with `/page`:**
- `driver-sign-in`: must support one login with a role switch to the customer role
- `driver-dashboard`
- `application-intake`
- `kyc-review`
- `change-request-queue`
- `driver-profile-view`
- `notification-log`
- `notification-templates`
- `driver-portal`: the Customer specs depend on it (see "Driver side" below)

### Page: Customer (`docs/customer`, v1.11.0)

All 11 features are specified. Each link opens the feature spec.

| # | Feature | What it covers | Status |
|---|---|---|---|
| 1 | [customer-sign-in](customer/customer-sign-in/customer-sign-in.md) | Sign up and sign in by phone or email OTP, or Google. One login for driver and customer with a role switch. Block and unblock | Specified |
| 2 | [customer-personal-details](customer/customer-personal-details/customer-personal-details.md) | My Account tab 1: personal details, labelled addresses, bank or UPI for refunds | Specified |
| 3 | [customer-driver-preferences](customer/customer-driver-preferences/customer-driver-preferences.md) | My Account tab 2: area, shift, duration, language, vehicle, states. Prefills driver search | Specified |
| 4 | [driver-search](customer/driver-search/driver-search.md) | Public search and public driver profile. Only active, KYC-approved drivers | Specified |
| 5 | [booking-request](customer/booking-request/booking-request.md) | Request to one picked driver. Accept, decline or a 10 minute timeout | Specified |
| 6 | [trip-tracking](customer/trip-tracking/trip-tracking.md) | Statuses, trip OTP, ETA and live location | Specified |
| 7 | [waiting-charges](customer/waiting-charges/waiting-charges.md) | Driver late-start penalty and customer waiting charge | Specified |
| 8 | [booking-cancellation-refund](customer/booking-cancellation-refund/booking-cancellation-refund.md) | Cancellation rules, charges, penalties and refunds | Specified |
| 9 | [booking-payment](customer/booking-payment/booking-payment.md) | Estimate, final fare, Razorpay payment, Admin pricing config | Specified |
| 10 | [my-bookings](customer/my-bookings/my-bookings.md) | The customer's four booking tabs | Specified |
| 11 | [driver-rating](customer/driver-rating/driver-rating.md) | One rating per booking, stars 1 to 5 and a comment | Specified |

### The customer journey in one view

Read this to understand the business. The feature specs hold the detail.

1. **Sign up or sign in.** Phone or email OTP, or Google. A person who is already a driver gets the customer role on the same login, with a role switch.
2. **Complete the profile.** Booking needs a name, a photo, at least 1 address and a verified email. Search does not need a login.
3. **Search.** Anyone can search for drivers by area, vehicle, language, shift, duration and states. A signed-in customer's saved preferences prefill the filters.
4. **Book one driver.** The customer sees an estimated fare, then sends a request with pickup address, drop address, pickup date and time, job type, vehicle type, own vehicle and notes. The request goes only to the picked driver, as an in-app notification.
5. **The driver answers.** The driver accepts or declines. No answer in 10 minutes expires the request.
6. **The trip.** The status moves `accepted`, `on the way`, `arrived`, `started`, `in progress`, `completed`.
   - `arrived`: the driver enters the customer's OTP at the pickup.
   - `started`: the driver marks the trip begun.
   - `in progress`: the server sets it at 2% of the planned trip distance.
   - `completed`: the driver taps End trip.
   - Both sides see the ETA and the driver's live location.
7. **Lateness charges.** A late driver pays a penalty. A customer who is late to start after the driver arrives pays a waiting charge.
8. **Cancellation.** Either side can cancel. Customer charges are added to the next trip, and refunds are sent by a person (Admin or Super Admin).
9. **Payment.** The fare is postpaid, calculated on the server, and paid through Razorpay. The status changes only on the verified webhook.
10. **My Bookings.** Four tabs: Upcoming, Ongoing, Completed, Cancelled, each with a count.
11. **Rate the driver.** Once per booking, after `completed`.

### Decisions already made for Customer (do not ask again)

- **Fields (Personal Details):**
  - Reuses the driver v2 field rules.
  - Last name and email are optional. Email is required before the first booking.
  - Religion and marital status are optional dropdowns.
  - No UPI QR code.
  - Phone is read only on the tab.
  - "Other" addresses are many, each with a label (Personal, Family, Office, Other).
  - Bank or UPI details are used for refunds.
- **Access:**
  - Search and the driver profile are public.
  - Booking needs sign-in, a complete profile (name, photo, 1 address) and a verified email.
  - The customer and the driver never see each other's charges, penalties or refunds. Both see the cancellation.
- **Roles for customer data:**
  - Admin and Super Admin are view only. They edit the pricing config and send refunds.
  - Support is view only, with limited fields: preferences, name, photo, phone, email (verified flag), languages, gender, account status, last sign-in, address city.
  - No staff role creates a customer or a booking.
  - `docs/roles.md` is not changed yet (see section 5).
- **Search:**
  - Only active, KYC-approved drivers appear.
  - "Near by" matches a locality or PIN code. There is no Google Maps call in search.
- **Booking:**
  - One driver per booking.
  - The request goes only to the picked driver, as an in-app notification. There is no SMS fallback, no nearby broadcast and no auto re-assign.
  - The drop address is always required.
  - The request expires after 10 minutes.
- **Statuses:** `pending`, `declined`, `expired`, `accepted`, `on the way`, `arrived`, `started`, `in progress`, `completed`, `cancelled`.
- **Tracking:** live by WebSocket, with a 10 second refresh as the fallback. Google Maps for the ETA and the route, on the server.
- **Payment:**
  - Postpaid. Fare is distance + time, plus the late-start charges, any owed cancellation charge and taxes.
  - The final total is rounded to the rupee.
  - Razorpay offers all methods. The payment status changes only on the verified webhook.
  - An estimate shows before the request is sent.
- **Pricing config:** every amount and rule is set by Admin and Super Admin, in a versioned config. A booking keeps the version live when the driver accepted.
- **Charges (defaults, editable in the config):**

  | Case | Rule |
  |---|---|
  | Driver late start (pickup time to `arrived`) | 5 free minutes, then a ₹5 per minute penalty. The driver pays |
  | Customer late start or waiting (`arrived` to `started`) | 5 free minutes, then a ₹5 per minute charge. The customer pays |

  Minutes are rounded up. There is no separate during-trip waiting.
- **Cancellation:**

  | Case | Result |
  |---|---|
  | Customer cancels before the driver accepts, or more than 24 hours before the pickup | Free |
  | Customer cancels within 24 hours of the pickup, after accept and before arrival | A charge, added to the next trip. It stays unpaid if there is no next trip |
  | Customer cancels after arrival | A fixed charge |
  | Driver cancels (after reaching the customer, or before arriving) | Driver penalty. Amounts decided later |

  The fixed amounts are decided later. Refunds are sent by Admin or Super Admin.
- **My Bookings:** four tabs. The driver's list is built separately, in `driver-portal`.
- **Rating:** one rating per booking, no time limit, no edit or delete.
- **Out of scope:**
  - Company and Vendor bulk search (later).
  - Support editing customers. Support views only.
  - Reuse in other projects (answered "No" for every Customer feature).
- **Platforms:** web and Flutter share one API and one journey.

### Driver side (not specified yet)

Several Customer features assume a `driver-portal` page. It needs to cover:
- the driver accepting or declining a request
- the trip actions (on the way, enter the OTP, start, end)
- the driver's own booking list
- seeing their own ratings and penalties

Run `/page driver-portal` next. The Customer specs link to it.

## 5. Open items for the owner

Answer these before or during the next pieces of work. The number is the question number in the page spec's open questions list.

### Customer page

1. **Money values:**
   - GST rate, and whether it is shown separately (1)
   - night charge (2)
   - fare per km, fare per minute, minimum fare (19)
   - the fixed cancellation amounts and the driver penalties (17)
   - a cap on late-start charges (16)
2. **Cancellation and payment:**
   - when a refund is due under postpaid (17)
   - how an unpaid charge is collected if the customer never books again (17)
   - how a driver penalty is recovered, for example from payouts (18)
   - when the customer must pay, and the invoice format (19)
3. **Booking and tracking:**
   - whether the acceptance timeout of 10 minutes is editable in the pricing config (6)
   - the trip OTP: digits, validity, tries (14)
   - ETA refresh interval and the Google Maps budget (15)
   - whether the 2% "in progress" rule sits in the pricing config (15)
   - location retention (3)
   - masked calls or no phone sharing (4)
4. **Notifications:** who is notified, and by which channel, for trip status changes, payments, refunds, penalties and ratings (14, 18, 19, 21). Booking request is in-app for the driver.
5. **Search:** the sort options, how a driver with no ratings is shown, whether a busy driver appears, how the driver photo is shown, and whether the profile needs an "about" field (12, 13).
6. **Account:** how a customer changes a phone or email, how an account is deleted, and what happens to an address used by an upcoming booking (8, 9). Also the Religion dropdown options, and which other fields in Personal Details should change.
7. **My Bookings and rating:** the status-to-tab mapping, the default tab, ratings on cards, how long old bookings stay, what the driver sees of a rating, and whether payment comes before rating (20, 21).
8. **Sign-in:** who writes the terms and privacy text, and which channel carries the welcome message and the new-device alert (see the sign-in spec).
9. **Company and Vendor bulk search:** when, and on which page (7).

### Roles

- **`docs/roles.md`** still says Admin and Super Admin can edit, delete and export customers. The Customer specs make them view only, with refunds and the pricing config as new actions. Decide whether to change `roles.md` (10).
- The Support field list for customer data applies to `customer-personal-details`, which still says bank last 4 (11).
- Vendor and Company permissions are TBD.

### Add a Driver

- question 30: `unapproved` resubmission
- question 31: unclaimed intake
- question 32: Sales & Marketing Aadhaar view
- question 12: Aadhaar legal review, required before release

### Risks to watch

- An unpaid cancellation charge, if the customer never books again (the page's open question 17).
- Google Maps cost: the estimate and the ETA call it on the server. Cache results and set a budget alert.
- Recovering driver penalties needs the driver's bank details (Add a Driver).

## 6. Before you start

1. Pull the branch. Check `git status`: the Customer work from 2026-12-11 to 2026-12-14 (11 feature specs and the page v1.11.0) must be committed and pushed.
2. Read `docs/roles.md`, `docs/customer/customer.md` and `docs/customer/customer-sign-in/customer-sign-in.md`. The sign-in spec is the best example of the expected format.
3. To understand the business, read section 4 of this file first, then the Customer page spec, then the feature specs in the order of the table.
4. Pick the next piece of work: usually `/page driver-portal`, or answer the open items in section 5.
