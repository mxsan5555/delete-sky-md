---
feature: Documents tab
slug: document-upload
page: Add a Driver (../add-a-driver.md, v1.2.0)
status: Specified
version: 1.0.0
created: 2026-12-04
updated: 2026-12-04
roles_source: docs/roles.md (v2.1.0)
---

# Documents tab

Part of [Add a Driver](../add-a-driver.md). Tab 2 of the driver application. The user picks a category and document type, fills the details that type needs, and adds 1 or 2 files. A checklist shows what is uploaded and what is still missing, and a table at the bottom lists every document record. Preferences unlocks only when the mandatory set is complete. An active driver also uses this tab to upload new documents or remove old ones.

## 1. Overview

| Item | Value |
|---|---|
| Purpose | Collect the driver's documents with the details KYC needs, and lock them during review |
| Users | Driver, Data Entry Operator, Sales & Marketing, Admin, Super Admin (upload); KYC Validator (view) |
| Place on the page | Tab 2 of 3 (`tab=documents`). Opens only after Personal Details is complete |
| First release | Yes, all steps |

## 2. Roles

### 2.1 Role table

| Role | View files | Upload | Remove | Notes |
|---|---|---|---|---|
| Driver | Own | Draft, changes requested, after activation | Draft, changes requested, after activation | Locked during KYC review |
| Data Entry Operator | ✅ any time, except the Aadhaar image | Draft only | Draft only | Read only after draft |
| Sales & Marketing | ✅ any time, except the Aadhaar image | Draft only | Draft only | Read only after draft |
| KYC Validator | ✅ | ❌ | ❌ | Approves or rejects on the KYC review page |
| Admin | ✅ (Aadhaar image until KYC approved) | Draft only | Draft only | |
| Super Admin | ✅ (Aadhaar image until KYC approved) | Draft only | Draft only | |
| Support, Customer, Contributor | ❌ | ❌ | ❌ | |

### 2.2 Field visibility (extends page 2.2)

Aadhaar number and Aadhaar card image:

| Stage | Driver | DEO | Sales & Mktg | KYC | Admin | Super Admin |
|---|---|---|---|---|---|---|
| Before KYC approval: number | Full | Last 4 | Last 4 | Full | Full | Full |
| Before KYC approval: image | ✅ | ❌ | ❌ | ✅ | ✅ | ✅ |
| After KYC approval: number | Full | Last 4 | Last 4 | Last 4 | Last 4 | Last 4 |
| After KYC approval: image | ✅ | ❌ | ❌ | ✅ | ❌ | ❌ |

Document view history (who opened which file) is internal only; the driver does not see it.

### 2.3 Roles affected without using the feature

| Event | Who | Channel |
|---|---|---|
| Upload or remove in draft | Nobody | None |
| Upload while changes are requested (under review) | Driver, KYC Validator | Email + SMS |
| New document or removal after activation | Driver, KYC Validator (goes to KYC review, page 6.7) | Email + SMS |

## 3. Feature breakdown

| # | Step | Detail | Release |
|---|---|---|---|
| 1 | Open the tab | Checklist by category: each document ✓ uploaded or ✗ missing, mandatory ones flagged | First |
| 2 | Choose category, then type | For example Personal → Driving licence | First |
| 3 | Enter details | Per the type table in 5.1 (number, issue date, expiry date) | First |
| 4 | Add files | 1 or 2 files (front and back), upload or camera. Type and size checked before upload | First |
| 5 | Upload | Progress bar. Document appears in the checklist and the table with View and Remove (Remove only when allowed) | First |
| 6 | Unlock Preferences | When the mandatory set is complete | First |
| 7 | Bottom table | Every document record, newest first, category filter, removed ones shown as "Removed" | First |

Mandatory set to unlock Preferences: driving licence, at least 1 address proof (Aadhaar, electricity bill, ration card or water bill), police verification (file and all 3 details), at least 1 education document, health certificate. PAN and employment documents are optional.

Dependencies: Personal Details (must be complete; tab gating), Preferences (unlocked by this tab), KYC review page (reviews documents), `document-expiry` (uses expiry dates), `missing-document-reminders` (uses the mandatory set), page progress %.

## 4. API and routing

### 4.1 Routing

| Item | Value |
|---|---|
| Route | Same as page with `tab=documents` |
| Added params, anchors or child routes | None. Opening `?tab=documents` before Personal Details is complete redirects to `?tab=personal` with "Complete Personal Details first." |
| Back button / unsaved changes | Page rule, plus "Upload in progress. Leave anyway?" during an upload |

Staff opening a submitted or active driver see the tab read only.

### 4.2 API

| Purpose | Method | Path | In page contract | New / existing |
|---|---|---|---|---|
| Upload document (multipart, 1 or 2 files, details, idempotency key) | POST | `/drivers/:driverId/documents` | Yes | New |
| List document records (bottom table and checklist) | GET | `/drivers/:driverId/documents` | Yes | New |
| Remove document (soft delete) | DELETE | `/drivers/:driverId/documents/:documentId` | Yes | New |
| Open a file (signed URL, 5 minutes, audit logged) | GET | `/drivers/:driverId/documents/:documentId/file` | Added by this feature | New |
| Document categories and types | GET | `/lookups/:type` | Yes | New |

### 4.3 API behaviour

| Concern | Handling |
|---|---|
| Upload path | Multipart through the API; API checks real file type (magic bytes), then stores in the private R2 bucket |
| Double tap | Upload disabled while uploading, plus idempotency key |
| Slow mobile network | Progress bar; 60-second timeout for uploads (other calls 15 seconds) |
| Failed upload | File stays selected in memory, Retry button |
| Conflicts | Remove checks `updated_at`; one-per-type rule blocks parallel uploads of the same type |
| List size | No pagination; newest first; category filter |

## 5. Data

### 5.1 Fields

Details required per document type (all files: GIF, PNG, PDF or JPG, 1 or 2 files, max 5 MB each):

| Category | Type | Number | Issue date | Expiry date | Mandatory document |
|---|---|---|---|---|---|
| Personal: ID | Driving licence | Required | Required | Required | Yes |
| Personal: ID | PAN | Required | ❌ | ❌ | No |
| Personal: address proof | Aadhaar | Required (full 12 digits) | ❌ | ❌ | At least 1 address proof |
| Personal: address proof | Electricity bill | ❌ | ❌ | ❌ | At least 1 address proof |
| Personal: address proof | Ration card | ❌ | ❌ | ❌ | At least 1 address proof |
| Personal: address proof | Water bill | ❌ | ❌ | ❌ | At least 1 address proof |
| Education | 10th, 12th, others | ❌ | ❌ | ❌ | At least 1 |
| Health | Health certificate | ❌ | Required | ❌ | Yes |
| Health | Others | ❌ | ❌ | ❌ | No |
| Police verification | Certificate | Required | Required | Required | Yes |
| Employment history | Any | ❌ | ❌ | ❌ | No |

Aadhaar: the uploaded card must be the real card showing the full number.

### 5.2 Tables and migrations

| Table | New / existing | Purpose |
|---|---|---|
| `DriverDocument` | Existing: reconcile | `category`, `type`, `number`, `issue_date`, `expiry_date`, `status` (`uploaded`, `under_review`, `approved`, `unapproved`, `removed`), `uploaded_by`, `uploaded_at`, `removed_by`, `removed_at`, `updated_at` |
| `driver_document_files` | New | `document_id`, `side` (front, back, single), `r2_key`, `mime_type`, `size`, `sha256` |
| Aadhaar number store | New | Full number encrypted in a separate, access-controlled store; `DriverDocument` keeps a reference and the last 4 digits |
| `MasterListItem` | Existing: check | Categories and types with their required details |
| `AuditLog` | Existing | Every upload, file view and removal |

Remove is a soft delete: status `removed`, file kept for audit, hidden from the checklist, shown as "Removed" in the table.

One active document per type for driving licence, Aadhaar, PAN, police verification and health certificate. Several allowed for education, other health and employment documents.

### 5.3 Validation

| Rule | Where |
|---|---|
| File type by content (magic bytes) | API (extension check in app) |
| 1 or 2 files, each up to 5 MB | Both |
| Valid category and type pair | Both |
| Required details per type (5.1) | Both |
| PAN format `ABCDE1234F` | Both |
| Driving licence number in Indian format, unique | Both (unique in API) |
| Aadhaar number 12 digits | Both |
| Expiry date in the future | Both |
| One active document per single-use type | API |
| Upload and remove blocked during KYC review; staff blocked after draft | API |

### 5.4 Sensitive data

| Data | Handling |
|---|---|
| Aadhaar number | Full number stored encrypted in a separate store; masked by role and stage (2.2) in the API |
| Aadhaar image | Opened only by roles in 2.2, by stage |
| Health documents | Per page 2.2 |
| All files | Private R2 bucket, 5-minute signed URLs, every view audit logged (internal only) |
| Browser | No files or ID numbers in browser storage; selected file in memory only |

## 6. Error handling

Page errors apply (file too large or wrong type, expired document, and the rest). Feature-specific cases:

| Case | What the user sees | Source |
|---|---|---|
| File content does not match its type | "This file isn't a valid PDF, JPG, PNG or GIF." | Developer |
| More than 2 files | "Add up to 2 files (front and back)." | Developer |
| Driving licence number already used | "This driving licence is already registered with another driver." | Developer |
| Wrong PAN format | "Enter a valid PAN, for example ABCDE1234F." | Developer |
| Type already uploaded | "A driving licence is already uploaded. Remove it to add a new one." | Developer |
| Locked during review | "Documents are locked while KYC review is in progress." | Developer |
| Tab opened too early | "Complete Personal Details first." | Developer |
| Leaving during upload | "Upload in progress. Leave anyway?" | Developer |

## 7. Must have / must not have

### 7.1 Must have

1. Checklist by category with uploaded or missing and mandatory or optional per document.
2. Category → type → details (5.1) → 1 or 2 files, upload or camera.
3. Number, issue date and expiry date mandatory for driving licence and police verification; PAN number; health certificate issue date; full Aadhaar number.
4. Expired documents rejected, real file type checked, one active document per single-use type.
5. Preferences unlocked only when the mandatory set is complete.
6. Upload and remove in draft for whoever creates the application; after that the driver only; locked during KYC review.
7. Bottom table of every document record, newest first, category filter, removed shown as "Removed".
8. 5-minute signed URLs; every upload, view and removal audit logged, internal only.
9. Full Aadhaar number stored encrypted, masked by role and stage, for both number and image.
10. Progress bar, 60-second upload timeout, Retry, leave warning during upload.
11. During review, notifications only between the Driver and the KYC Validator.

### 7.2 Must not have

1. KYC approve or reject actions.
2. Upload or remove for staff after the draft stage.
3. Document view history shown to the driver.
4. Hard delete of document files.

## 8. Reuse

| Item | Value |
|---|---|
| Reusable | No (same as page) |
| Configurable parts | Not applicable |

## 9. Page linking questions

| # | Page question | Answer for this feature |
|---|---|---|
| 1 | Roles and what each sees | 2.1 and 2.2 |
| 2 | Driver vs staff | Staff upload and remove in draft only; the driver also when changes are requested and after activation |
| 3 | APIs | Page's POST, GET, DELETE documents and `/lookups/:type`, plus new `GET .../documents/:documentId/file` |
| 4 | Status and notifications | Per-document status. During review only Driver and KYC Validator notified. New documents after approval go to KYC review |
| 5 | Editing per stage | Draft: creator. Under review: locked. Changes requested and after activation: driver only |
| 6 | Sensitive data and audit | Aadhaar (encrypted, masked by stage), health documents, all files. Every upload, view and removal logged |
| 7 | Browser storage | None for files or ID numbers; selected file in memory for Retry |
| 8 | Errors | Page errors plus 8 in section 6 |
| 9 | Progress % | Mandatory documents count toward it (calculation: page open question 3) |
| 10 | 360 px and keyboard | Yes |
| 11 | Tab gating | Yes; Preferences unlocks on the mandatory set |
| 12 | 409 conflicts | Yes; remove checks `updated_at`, one-per-type blocks parallel uploads |

## 10. Conflicts with the page

| # | Conflict | Resolution |
|---|---|---|
| 1 | DEO and Sales & Marketing view files any time; page 2.2 said "Uploaded / missing" | Page spec updated (except Aadhaar image) |
| 2 | Full Aadhaar number stored; page 6.4 and must-not 4 said last 4 only | Page spec updated: full number encrypted in a separate store, masked by role and stage |
| 3 | During review only Driver and KYC Validator notified; page 2.3 notified 7 roles on submission | Page spec updated: submission and uploads during review go to Driver and KYC Validator; final KYC decisions still go to all 7 |
| 4 | Page 6.6 and DELETE let staff act when changes are requested | Page spec updated: for documents, staff act in draft only |
| 5 | Page 6.4 hid health documents from Admin; page 2.2 gives Admin access | Page 6.4 updated to match 2.2 |
| 6 | File view endpoint outside the page contract | Page section 5 updated |
| 7 | Page 6.1 lacked per-type details and mandatory documents | Page 6.1 updated; page open question 2 closed |

## 11. Impact analysis

| Area | Impact |
|---|---|
| Frontend | Angular tab with checklist, category and type pickers driven by lookups, per-type detail fields, 1 or 2 file inputs with camera, progress bar and Retry, bottom table with filter, read-only mode for staff after draft, Aadhaar masking in UI, tab gating to Preferences |
| Backend | Multipart upload with magic-byte check, R2 private storage, signed URL issuing with audit, soft delete, one-per-type rule, stage and role locks, Aadhaar encryption store and masking by stage, notifications during review |
| API | 5 endpoints (1 new to the page contract) |
| Database | Reconcile `DriverDocument` (new columns), new `driver_document_files`, new encrypted Aadhaar store, lookup data for types and required details |
| Error handling | 8 feature cases plus page cases |
| QA | Tests for every acceptance criterion, per-role and per-stage Aadhaar masking, file type spoofing, size and count limits, expiry, one-per-type, locks, signed URL expiry, audit rows |

## 12. Acceptance criteria

| # | Given | When | Then | Source |
|---|---|---|---|---|
| 1 | Personal Details incomplete | The user opens `?tab=documents` | Redirect to Personal Details with "Complete Personal Details first." | *(derived)* |
| 2 | Driving licence or police verification without number, issue date or expiry date | The user tries to upload | Upload stays disabled | *(derived)* |
| 3 | Expiry date in the past | The user uploads | Blocked with the expired-document message | *(derived)* |
| 4 | A `.jpg` that is really a text file | The user uploads | API rejects it with the invalid-file message | *(derived)* |
| 5 | A driving licence already uploaded | A second one is added | One-per-type message | *(derived)* |
| 6 | Mandatory set incomplete | The user looks at the tabs | Preferences is disabled | *(derived)* |
| 7 | KYC under review | Anyone tries to upload or remove | "Documents are locked while KYC review is in progress." | *(derived)* |
| 8 | A Data Entry Operator | Views an Aadhaar document | Image cannot be opened; number shows last 4 only | *(derived)* |
| 9 | KYC approved | Any role views Aadhaar | Only the driver sees the full number; only the driver and KYC Validator can open the image | *(derived)* |
| 10 | Any file view | The file opens | A 5-minute signed URL is issued and an audit row is written | *(derived)* |
| 11 | A document is removed | The user looks at the tab | It is gone from the checklist and shown as "Removed" in the table | *(derived)* |

## 13. New linking questions for the page

1. Does this feature respect Aadhaar masking by role and stage, for both the number and the image?

## 14. Claude recommendations

| # | Recommendation | Status |
|---|---|---|
| 1 | Scan uploads for malware | Proposed |
| 2 | Strip location data (EXIF GPS) from camera photos | Proposed |
| 3 | Keep the Aadhaar encryption key in its own secret, separate from other secrets | Proposed |
| 4 | Validate Aadhaar numbers with the Verhoeff checksum | Proposed |
| 5 | Compress images on the device before upload | Proposed |

## 15. Open questions

| # | Question | Owner | Raised |
|---|---|---|---|
| 1 | If an active driver removes a mandatory document, does KYC go back to `pending`? | Developer | 2026-12-04 |
| 2 | Legal review of storing full Aadhaar numbers and full card images (UIDAI compliance) | Developer | 2026-12-04 |

## 16. Changelog

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-12-04 | First spec from /feature guided questions. |

## Appendix: original description

add-a-driver document-upload

(Picked from the page feature index, #2 "Documents tab". Details given during the guided questions: "A couple of information especially related with Aadhar card case a user must have to be upload a real Aadhar card which have all number Once he upload then his uh number adhar card number will be masked and only last 4 digit will be visible but in record or as attachment perspective he must have to be upload his real Aadhaar card which show his entire number. I want to update one more important information There are some documents in that a part of uploading document we need to collect manually information about the document number document issue date expiry date and these three fields will be mandatory take example of driving license police verification in that case whatever the ID he received that he have to be entered or number he have to be entered following with when it was issued and what is the expiry date and these all three fields will be mandatory always but some other documents may be OK to upload as a PDF only mostly relate with uh uh address pro creation perspective here we have in this situation Aadhar card electricity bill, ration card, water bill")
