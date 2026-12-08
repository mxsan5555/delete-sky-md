# Personal Details: Changes Only

Numbering follows `personal-details.md`. Only parts that change are listed.

Parts with nothing to change say **No change needed** and are skipped.

---

## Frontmatter & Intro
- `page` v1.1.0 → v1.2.0, `roles_source` v2.1.0 → v3.0.0, `version` 1.0.0 → 1.1.0.
- Intro: remove `education` and "6 sections"; add demographics, lead source, bank/UPI payout, health insurance, registration fee.

## 1. Overview
- Purpose: add payout setup, lead source, health insurance, registration fee.
- Users, Place on the page, First release: no change needed.

## 2. Roles
**2.1 Role table**
- Rows Driver, DEO, Sales & Marketing, KYC, Super Admin, Support, Customer, Contributor: no change needed.
- Locked-fields note: no change needed (it already locks OTP-verified phone and email).
- Admin: remove "except medical conditions".
- Add `Vendor` and `Company` once decided. DEO can fill Address, State, Pincode in Draft.

**2.2 Field visibility**
- Height/weight/blood group, Languages, Employment rows: no change needed.
- Remove: Known medical conditions, Education rows.
- The table needs a Customer column for the new rows below.
- Add:
  - First Name, Last Name, Profile Image: Driver, DEO, Sales, KYC, Admin, Super Admin, Support, Customer.
  - Gender: same, confirm for Support and Customer.
  - Father Name, Mother Name, Marital Status, Eye Vision, Health Insurance: Driver, DEO, Sales, KYC, Admin, Super Admin.
  - Emergency Number: Driver, DEO, Sales, Admin, Super Admin, Support.
  - Religion, Color: Driver, DEO, Sales, Admin, Super Admin.
  - Payment Method, Bank fields, UPI ID, Source Type, Preferred Payment Mode: Driver, DEO, Sales, Admin, Super Admin. Mask Bank Account No and UPI ID after save for DEO and Sales.
  - Registration Fee Status: Driver, DEO, Sales, Admin, Super Admin. Support sees status only.

**2.3 Roles affected without using the feature:** No change needed.

## 3. Feature breakdown
Steps 1, 3, 9: no change needed.
- Step 2: remove the Aadhaar warning (duplicate check is Phone and Email only).
- Step 4: Photo → Profile Image (PNG, JPEG, WebP, max 10 MB).
- Step 5: remove "Same as current" checkbox. Fields: Address, City, State, Pincode.
- Step 6: Health adds Eye Vision.
- Step 7: Languages is now multi-select checkboxes (no add/remove rows).
- Step 8: remove Education.
- Step 10: mandatory set = First Name, Gender, Phone, Email, Address, City, State, Pincode, Profile Image, Payment Method (+ Bank or UPI fields), Phone OTP verified.
- Add a step: Lead source, payout, health insurance, registration fee.
- Dependencies: DOB is optional (match with documents only if filled).

## 4. API and routing
- 4.1 Anchors: remove `#education`; add `#payout`.
- 4.2 PATCH sections: remove `education`; add `payout`.
- 4.2 Lookups: remove `qualification`, `state`, `city`; add `eye-vision`, `source-type`, `marital-status`, `religion`, `color`, `preferred-payment-mode`.

**4.3 API behaviour:** No change needed. Other APIs (`POST /drivers`, `GET`, OTP send/verify, photo): no change needed.

## 5. Data
**5.1 Fields:** replace with the table below (32 fields). Employment is not a row; see open question 8.

| Field Label | Mandatory | Validation | Inline Error Message |
|---|---|---|---|
| **First Name** | Yes | Letters only, min 2 chars | Empty: `"First Name is required"`<br>Invalid: `"Enter a valid first name (letters only, min 2 characters)"` |
| **Last Name** | No | If entered, letters only | `"Enter a valid last name (letters only)"` |
| **Father Name** | No | If entered, letters only | `"Enter a valid father name (letters only)"` |
| **Mother Name** | No | If entered, letters only | `"Enter a valid mother name (letters only)"` |
| **Date of Birth** | No | Valid date, age 18 or over | `"You must be 18 or older"` |
| **Gender** | Yes | `Male`, `Female`, `Other` | `"Gender is required"` |
| **Marital Status** | No | `Unmarried`, `Married`, `Divorced`, `Widowed` | — |
| **Languages Spoken** | No | Active options from Languages master | — |
| **Phone** | Yes | `/^\d{10}$/`, unique, OTP verified | Empty: `"Phone number is required"`<br>Invalid: `"Enter a valid 10-digit mobile number"`<br>Duplicate: `"This phone number is already registered"` |
| **Email** | Yes | `/^[^\s@]+@[^\s@]+\.[^\s@]+$/`, unique | Empty: `"Email address is required"`<br>Invalid: `"Enter a valid email address"`<br>Duplicate: `"This email is already registered"` |
| **Emergency Number** | No | If entered, `/^\d{10}$/` | `"Enter a valid 10-digit emergency number"` |
| **Address** | Yes | Min 5 chars | `"Address is required"` |
| **City** | Yes | Min 2 chars | `"City is required"` |
| **State** | Yes | Min 2 chars | `"State is required"` |
| **Pincode** | Yes | `/^\d{6}$/` | Empty: `"Pincode is required"`<br>Invalid: `"Enter a valid 6-digit pincode"` |
| **Religion** | No | Value from lookup | — |
| **Color** | No | Value from lookup | — |
| **Height** | No | Number 120 to 220 cm | `"Enter height between 120 and 220 cm"` |
| **Weight** | No | Number 35 to 200 kg | `"Enter weight between 35 and 200 kg"` |
| **Blood Group** | No | Value from lookup | — |
| **Eye Vision** | No | Active options from Eye Vision master | — |
| **Profile Image** | Yes | PNG, JPEG, WebP, max 10 MB | Empty: `"Profile Image is required"`<br>Invalid: `"Upload a PNG, JPEG or WebP profile photo up to 10 MB"` |
| **Payment Method** | Yes | `Bank Account` or `UPI` (no default) | `"Payment Method is required for payout setup"` |
| **Bank Name** | If Bank Account | Min 2 chars | `"Enter bank name"` |
| **Bank Account No** | If Bank Account | Digits only, 9 to 18 digits | Empty: `"Enter account number"`<br>Invalid: `"Enter a valid account number (9-18 digits)"` |
| **IFSC Code** | If Bank Account | `/^[A-Z]{4}0[A-Z0-9]{6}$/` | Empty: `"Enter IFSC code"`<br>Invalid: `"Enter a valid 11-character IFSC code"` |
| **Branch Name** | No | If entered, min 2 chars | `"Enter a valid branch name"` |
| **UPI ID** | If UPI | `/^[\w.\-]{2,}@[a-zA-Z]{2,}$/` | Empty: `"Enter UPI ID"`<br>Invalid: `"Enter valid UPI ID (e.g. username@upi)"` |
| **Source Type** | No | Active options from Source Types master | — |
| **Health Insurance** | No | `Yes` or `No` | — |
| **Registration Fee Status** | No | `Unpaid` or `Paid` | — |
| **Preferred Payment Mode** | No | Value from lookup | — |

**5.2 Tables:** remove `driver_education`; add columns for the new fields.

**5.3 Validation**
- "Field rules in page 6.1" → "Field rules in 5.1 of this feature".
- Remove the Aadhaar last 4 + name + DOB warning.
- Photo rule: GIF, PNG, JPG, 5 MB → PNG, JPEG, WebP, 10 MB.
- Add conditional rules: Bank Account fields or UPI ID, by Payment Method.

**5.4 Sensitive data**
- Remove: Known medical conditions (and its audit-log hiding).
- Add: Bank Account No, IFSC Code, UPI ID, Emergency Number, Religion, Color. Bank and UPI masked per role.

**Date of birth, address, photo, audit log:** no change needed.

## 6. Error handling
409, wrong OTP, OTP expired, camera blocked: no change needed.
- Too many OTP requests: "30 minutes" → "1 hour" (max 5 sends per hour).
- Add all inline errors from 5.1.

## 7. Must have / must not have
- 7.1 #1: remove "6 sections".
- 7.1 #3: use the new mandatory set (see 3, step 10).
- 7.1 #5: Profile Image, PNG, JPEG, WebP, max 10 MB.
- 7.2 #5: replace "Medical conditions" with Bank Account No, IFSC Code, UPI ID, Emergency Number, religion, color (date of birth and address stay).

**7.1 #2, 4, 6 to 11 and 7.2 #1 to 4:** no change needed.

## 8. Reuse
No change needed.

## 9. Page linking questions
#1 to 5, 7, 9, 10: no change needed.
- #6: replace "medical conditions" with Bank Account No, IFSC Code, UPI ID, Emergency Number, religion, color (same list as 5.4).
- #8: add "plus inline field errors from 5.1".

## 10. Conflicts with the page
#1, 2, 4, 5, 6, 7: no change needed.
- #3: remove "education" from the wording.
- Add: Profile Image rules; Email mandatory; DOB, Height, Weight, Languages optional; City and State as text; payout fields added; Languages now checkboxes (no speak/read/write); Education, medical conditions, permanent address dropped.

## 11. Impact analysis
- API: no change needed (still 7 endpoints).
- Database: 5 section tables → 4 (Education removed), plus payout columns or table.
- Frontend: section count "6 section forms" must be rechecked (Education removed, payout added).
- Frontend, Backend, QA: remove Education and medical conditions (and the audit-log hiding). Add Bank/UPI validation, new lookups, payout masking.
- Error handling: add inline field errors.

## 12. Acceptance criteria
#1 to 8, 10: no change needed (#6 already says phone and email are read only).
- #9: "9 MB photo" → "11 MB photo" (9 MB is valid under the 10 MB limit).
- Add tests for Bank Account (name, number, IFSC) and UPI (UPI ID).

## 13. New linking questions for the page
- #1: No change needed.
- #2: No change needed.

## 14. Claude recommendations
- #1: No change needed.
- #2: No change needed.
- #3: No change needed.

## 15. Open questions
#1, 2: no change needed.
- Remove #3 (medical conditions dropped).
- Add:
  4. Exact options for Religion and Color.
  5. Is Registration Fee Status read-only (system updated)?
  6. Can DEO enter Address, State, Pincode in Draft?
  7. Bank Account No and UPI ID masking per role.
  8. Exact fields for Employment.
  9. Bank Account No length (9 to 18 assumed).
  10. Is Email mandatory? (page 6.1 says optional)

## 16. Changelog
- Add row 1.1.0 when `personal-details.md` is updated.
