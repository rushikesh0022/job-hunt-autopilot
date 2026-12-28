# Mode: Outreach (v2 — Gate-Checked Auto-Send + Safe LinkedIn Invites)

Consumes contacts discovered by `references/apollo-contacts.md` (0 Apollo credits!) or supplied manually by the user.

## Step 1 — Pre-Checks & Logging

For each contact:
1. Match the company in the Companies tab (`company_normalized` or `domain` per `references/sheet-schema.md`). Pull `role`, `resume_link`, and `status`.
2. Skip outreach if company `status` is `COMPANY_FULL` or `CLOSED`.
3. Check the `Contacts` tab: if this `email` (or `company_normalized` + `contact_name`) already exists and is active/replied/paused, **skip duplicate outreach** and report its state.
4. Check Gmail **Sent** (idempotency — overrides Sheet!): if an outreach email to this `email` is **already in Sent** (e.g., from a timed-out prior run), reconcile `email_draft_status: SENT`, record the real IST `email_date` + `gmail_thread_id`, **SKIP sending**, and run bounce/reply checks.
5. Derive `contact_name` only from verified sources (Apollo, public page, user). Never guess a name for generic inboxes (`careers@`, `hr@`, `talent@`, `jobs@`).
6. Create/update the `Contacts` row with `contact_source`, `email_source`, `email_confidence`, and `reply_status: NONE`. If `email_source == NOT_FOUND`, set `email_draft_status: SKIPPED` and go straight to Step 3 (LinkedIn-only).

## Step 2 — Tailored Gmail (**Auto-Send ONLY When ALL 7 Gates Pass**)

Compose a crisp **80–130 word** email using **only** verified `profile.md` facts:
- Zero fabricated metrics, URLs, or tools; zero `[INSERT X]` / `<placeholder>` text (omit blank optional fields cleanly).
- Subject format: `Application: <Role> (<Batch>) – <Company>` *(omit `(<Batch>)` if `<Role>` already contains the batch year, e.g., `SDE Intern 2027` → `Application: SDE Intern 2027 – FinGrid`).*
- If `resume_link` is verified `Viewer`-only, embed it clearly. If company `status: SHARE_BLOCKED`, attach the local PDF directly and **omit** the restricted Workspace URL.
- Generic inbox (`careers@`/`hr@`/`talent@`): greet `"Hi <Company> Recruiting Team,"` and skip LinkedIn lookup (`invite_status: SKIPPED`).

### Pre-Send Safety Gates (ALL 7 Must Hold to Auto-Send)
1. `auto_send_gmail: true` in `profile.md`.
2. `email_source` is `VERIFIED_PUBLIC`, `APOLLO_ALREADY_VISIBLE`, or `USER_SUPPLIED` *(if `PATTERN_INFERRED`, **hold as `DRAFT_READY`** unless user explicitly set `auto_send_inferred_emails: true` — never spray permutations!)*.
3. `profile.md` identity fields (`full_name` and `email`) are **non-empty**.
4. Zero `[INSERT]`/`<placeholder>` tokens in subject or body, and zero unverified claims.
5. Verified `Viewer`-only `resume_link` is present **OR** the tailored PDF is attached (`SHARE_BLOCKED`).
6. Gmail **Sent** idempotency confirmed 0 prior outreach emails to this address, company is not `COMPANY_FULL`/`CLOSED`, and `reply_status` is not `REPLIED`/`PAUSED_COMPANY`.
7. Today's sent email count is `< max_emails_per_day` (default **`25`**).

- **ALL 7 pass:** Send the email, verify it appears in Gmail **Sent**, record `gmail_thread_id`, `email_draft_status: SENT`, `email_date: YYYY-MM-DD` (IST).
- **ANY gate fails:** Save as **Gmail Draft ONLY** (`email_draft_status: DRAFT_READY`, leave `email_date` blank, record `gmail_thread_id`, and log the exact failed gate in `notes` — e.g., `Held as draft: profile.md full_name/email blank` or `PATTERN_INFERRED — verify before sending`).

### Email Template Shape (Adapt Naturally — Omit Blank Fields)
```text
Subject: Application: <Role> (<Batch>) – <Company>

Hi <First Name or Company Recruiting Team>,

I'm a 2027-batch <degree if known> student reaching out regarding the <Role> opening at <Company>.

<1–2 honest sentences referencing real skills/project from profile.md relevant to the role — zero invented metrics.>

Here is my tailored resume for the role: <verified Drive link OR "I've attached my tailored resume as a PDF.">
<Include GitHub/portfolio line ONLY if non-empty in profile.md>

I'd appreciate the chance to connect or hear your thoughts. Thank you for your time.

Best regards,
<full_name>
<phone / email / linkedin_profile_url — only non-empty fields>
```

## Step 3 — LinkedIn Search & Safe Invite Matching

Skip for generic inboxes (`careers@`, `hr@`, `talent@`, `jobs@` → `invite_status: SKIPPED`). For named individuals:

1. Search Google: `"<contact_name>" "<company>" LinkedIn` (add city if helpful).
2. **Ambiguity gate** — auto-send invite **ONLY** when **ALL** hold:
   - Single clearly matching `linkedin.com/in/...` profile.
   - Exact/near-exact name match.
   - Current company matches normalized `<company>` (or `domain`).
   - Plausible role (engineering/recruiting/founding/hiring).
   - Not inside an active `invite_cooldown_until` window.
3. **Ambiguous (≥2 plausible matches) or no clear match:** **Invite NEITHER.** Store up to 3 candidate URLs in `linkedin_url` / `notes`, set `invite_status: NEEDS_REVIEW`, list side-by-side (Name | Title | Location | URL) in chat.
4. **Unambiguous match:**
   - Check today's count vs `max_linkedin_invites_per_day` (default **`10/day`**). If reached → `invite_status: QUEUED`.
   - When `linkedin_tier: free` (default): send a **blank connection invite** (preserves Free monthly note caps; personalized pitch goes in post-accept DM).
   - When `linkedin_tier: premium`: attach a crisp 1–2 sentence note (zero fabricated facts).
   - Verify Pending state, then save `linkedin_url`, `invite_status: SENT`, `invite_sent_date: YYYY-MM-DD`.
   - On LinkedIn login/CAPTCHA/weekly-limit/restriction warning: **stop LinkedIn actions immediately**, leave remaining `QUEUED`, and report blocker first in chat.

## Step 4 — Digest Summary Fields

Report per contact: **Company | Contact | Email (`SENT` / `DRAFT_READY` + reason / `SKIPPED`) | `email_source` | LinkedIn (`SENT` / `QUEUED` / `NEEDS_REVIEW` + candidate URLs / `SKIPPED`) | Missing Optional Profile Upgrades** *(outside email body)*.
