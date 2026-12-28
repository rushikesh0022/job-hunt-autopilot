# Sheet Schema & Deduplication (v2)

Strictly **two tabs** in the user's Google Sheet — do **not** create extra tabs for unverified, DM, or manual-apply leads.

## 1. Existing Companies Tab (Auto-Detected — Never Rename)

1. Locate the tab containing a `company` column (case-insensitive). Use `companies_tab` from `profile.md` if set; otherwise auto-detect and record the exact tab name without renaming it.
2. **Preserve every existing row and formula.** Never delete or reorder existing rows.
3. Map existing headers case-insensitively before appending missing columns (avoid duplicates):
   - `Role` / `Position` → `role`
   - `Link` / `Job Link` / `Apply` → `apply_link`
   - `Website` / `Site` → `website`
   - `Status` → `status`
   - `Resume` / `Resume Link` / `CV` → `resume_link`
   - `Notes` / `Comments` → `notes`
   - `Pay` / `Stipend` / `CTC` → `pay_text`
   - `Location` / `City` → `city`
   - `Applied` / `Done` / `Tick` → `applied_check`
4. Append only missing columns from this schema:
   `company` | `company_normalized` | `domain` | `role` | `role_type` | `pay_text` | `pay_status` | `city` | `apply_link` | `website` | `source` | `date_found` | `status` | `resume_link` | `applied_check` | `apply_mode` | `manual_apply_reason` | `applied_date` | `notes`
5. Format **`applied_check`** as a **native Google Sheets checkbox** (data validation checkbox: `FALSE` = `☐` pending manual apply, `TRUE` = `☑` auto-submitted or checked off by user).
6. Mark **pre-existing rows** with blank `status` as `HISTORICAL` (and leave `applied_check` as `FALSE` unless already marked applied) so they block duplicates without triggering auto-apply or outreach.

### `Companies` Allowed Values
- `role_type`: `INTERN` | `FTE`
- `pay_status`: `verified` | `unlisted`
- `status`: `HISTORICAL` | `NEW` | `SELECTED` | `RESUME_READY` | `RESUME_DRAFT_NO_JD` | `RESUME_NEEDS_INPUT` | `SHARE_BLOCKED` | `APPLIED` | `OUTREACH_ACTIVE` | `COMPANY_FULL` | `CLOSED` | `SKIPPED`
- `applied_check`: `TRUE` (`☑`) | `FALSE` (`☐`)
- `apply_mode`: `AUTO_SUBMITTED` | `MANUAL_REQUIRED` | `FORM_NEEDS_INPUT` | `SKIPPED`
- `manual_apply_reason`: `LOGIN_REQUIRED` | `CAPTCHA` | `UNKNOWN_QUESTION` | `CONSENT_REQUIRED` | `MISSING_PROFILE_FIELD` | `PORTAL_ERROR`

*(One row per company. If a company already exists under any status, do not add a second row for a different opening — optionally append the fresh link in that row's `notes`.)*

## 2. `Contacts` Tab (Create Once If Missing)

Columns (one row per contacted person):
`company` | `company_normalized` | `contact_name` | `contact_role` | `contact_source` | `email` | `email_source` | `email_confidence` | `gmail_thread_id` | `email_draft_status` | `email_date` | `linkedin_url` | `invite_status` | `invite_sent_date` | `invite_accepted_date` | `invite_cooldown_until` | `dm_sent_date` | `email_followup_draft_date` | `email_followup_sent_date` | `linkedin_followup_sent_date` | `reply_status` | `reply_date` | `reply_channel` | `reply_summary` | `last_checked` | `notes`

### `Contacts` Allowed Values
- `contact_source`: `apollo_zero_credit` | `google_fallback` | `public_post` | `user`
- `email_source`: `VERIFIED_PUBLIC` | `APOLLO_ALREADY_VISIBLE` | `PATTERN_INFERRED` | `USER_SUPPLIED` | `NOT_FOUND`
- `email_confidence`: `HIGH` | `MEDIUM` | `NONE`
- `email_draft_status`: `PENDING_DRAFT` | `DRAFT_READY` | `SENT` | `BOUNCED` | `SKIPPED`
- `invite_status`: `QUEUED` | `NEEDS_REVIEW` | `SENT` | `ACCEPTED` | `EXPIRED_WITHDRAWN` | `SKIPPED` | `CANCELLED`
- `reply_status`: `NONE` | `REPLIED` | `PAUSED_COMPANY` | `FOLLOWUP_DUE` | `FOLLOWED_UP` | `NO_RESPONSE`

All dates use `YYYY-MM-DD` in `Asia/Kolkata` (IST).

## 3. Company Normalization & Dedup Algorithm

**Never use bare substring regex** (e.g., `Up` falsely matches `Upwork` against `UpStack AI`).

For every candidate company:
1. Compute `company_normalized`:
   - Lowercase and trim whitespace.
   - Strip trailing legal/generic suffixes repeatedly: `private limited`, `pvt ltd`, `pvt. ltd.`, `limited`, `ltd`, `inc`, `incorporated`, `llc`, `llp`, `corp`, `corporation`, `co`, `technologies`, `technology`, `software`, `labs`, `india`, `global`.
   - Remove punctuation (`. , - _ &`), collapse spaces, strip leading `the `.
   - Example: `"Razorpay Software Pvt Ltd"` → `"razorpay"`; `"UpStack AI"` → `"upstack ai"`; `"Upwork"` → `"upwork"`.
2. Compute `domain`: registrable root domain of the official `website` (strip `https://`, `www.`, path). E.g., `razorpay.com`.
3. Match against **every row** in the Companies tab:
   - **DUPLICATE** if `candidate.company_normalized == row.company_normalized` **OR** (both non-empty and `candidate.domain == row.domain`) **OR** (both non-empty and `candidate.apply_link == row.apply_link`).
   - Also normalize legacy `company` cells on the fly if `company_normalized` is blank.
   - For concatenated names like `PayScaleCorp`, match by exact normalized name OR `domain` (`payscalecorp.com`) — never bare substring.
   - **NOT a duplicate** if only a short prefix or substring overlaps (e.g., `upstack ai` vs `upwork`).
4. On duplicate: **do not add a row**. Optionally append the fresh URL in the existing row's `notes`, report under *Duplicates Skipped*, and keep searching for a replacement.
