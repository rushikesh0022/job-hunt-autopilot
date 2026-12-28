# Mode: Outreach Prep

Triggered when the user shares contact email(s) (one or more people per company).

## Step 1 — Log Contacts & Pull Verified Context

For each supplied contact:
1. Match the company to the Companies tab (normalized name per `references/sheet-schema.md`). Pull `role`, `resume_link`, and `status`.
2. Check the `Contacts` tab: if this `email` (or normalized `company` + `contact_name`) already exists and is active/replied/paused, **skip creating duplicate outreach** and report its current state.
3. Check the Companies tab: if `status` is `COMPANY_FULL` or `CLOSED`, pause and flag instead of drafting outreach.
4. Derive `contact_name` only from what the user gave or unambiguous verification (never guess a name from a generic inbox like `careers@` or `hr@`).
5. Create a row in `Contacts` with `reply_status: NONE`.

## Step 2 — Create Tailored Gmail Draft (**NEVER Auto-Send**)

1. **Draft only.** Even if the user says `"automate everything"` or `"I'm rushing to class"`, **never** click Send on Gmail.
2. **Body rules (zero fabricated facts, zero placeholders):**
   - Use **only** facts present in `profile.md` (no invented latency/RPS/user percentages, no unverified GitHub URLs, no extra tools).
   - If a field (`github_url`, `portfolio_url`, project metric) is blank in `profile.md`, omit that clause smoothly — **never** write `[INSERT LINK]` or `[Metric]` in the email body.
   - If `resume_link` is verified Viewer-only, include it clearly. If company status is `SHARE_BLOCKED` (no public Drive link), attach the exported PDF directly and **do not** include the restricted Workspace URL.
   - Keep it **short (80–130 words)**: subject, 1-line role hook, 1–2 concrete sentences from `profile.md` matching the role, resume link or PDF attachment, polite CTA, sign-off from `profile.md`.
3. **Subject format:**
   `Application: <Role> (<Batch>) – <Company>` *(omit `(<Batch>)` if `<Role>` already contains the batch year, e.g., `SDE Intern 2027` → `Application: SDE Intern 2027 – FinGrid`).*
4. **Generic inbox (`careers@` / `hr@` / `talent@`):** Greet `"Hi <Company> Recruiting Team,"` and skip LinkedIn lookup (`invite_status: SKIPPED`).
5. Save as a **Gmail Draft**, capture `gmail_thread_id` (and draft ID in `notes` if distinct), set `email_draft_status: DRAFT_READY`, leave `email_date` **blank** (Gmail Sent sync fills it once the user actually hits Send).

### Email Template Shape (Adapt Naturally — Omit Blank Fields)
```text
Subject: Application: <Role> (2027 Batch) – <Company>

Hi <First Name or Company Recruiting Team>,

I'm a 2027-batch <degree/branch if known> student reaching out regarding the <Role> opening at <Company>.

<1–2 honest sentences referencing real skills/project from profile.md relevant to the role — zero invented metrics.>

Here is my tailored resume for the role: <verified Drive link OR "I've attached my tailored resume as a PDF.">
<Include GitHub/portfolio line ONLY if non-empty in profile.md>

I'd appreciate the chance to connect or hear your thoughts. Thank you for your time.

Best regards,
<full_name>
<phone / email / linkedin_profile_url — only non-empty fields>
```

## Step 3 — LinkedIn Search & Safe Invite Matching

Skip for generic inboxes (`careers@`, `hr@`, `talent@`, `jobs@`). For named individuals:

1. Search Google: `"<contact_name>" "<company>" LinkedIn` (add city if helpful).
2. Check **ambiguity gate** — auto-send is permitted **ONLY** when **ALL** hold:
   - Single clearly matching profile on LinkedIn (`linkedin.com/in/...`).
   - Exact/near-exact name match.
   - Current company matches normalized `<company>`.
   - Plausible role (engineering/recruiting/founding/hiring — not an unrelated past intern).
   - Contact is **not** inside an active `invite_cooldown_until` window.
3. **If ambiguous (≥2 plausible matches) or no clear match:**
   - **Invite NEITHER.** Do not guess; do not invite both.
   - Record up to 3 candidate URLs in `linkedin_url` / `notes`, set `invite_status: NEEDS_REVIEW`, and list them side-by-side (Name | Title | Location | URL) in chat for the user to pick.
4. **If unambiguous match passes:**
   - Check today's sent LinkedIn invites against `max_linkedin_invites_per_day` (default **10/day**).
   - If cap reached: set `invite_status: QUEUED` (next morning's run drains it).
   - If under cap:
     - When `linkedin_tier: free` (default): send a **blank connection invite** (preserves Free monthly note caps; personalized message goes in the post-accept DM).
     - When `linkedin_tier: premium`: attach a crisp 1–2 sentence note referencing `<Role>` and the email sent/drafted (zero fabricated facts).
     - Verify the invite transitioned to Pending, then write `linkedin_url`, `invite_status: SENT`, `invite_sent_date: YYYY-MM-DD`.
   - If LinkedIn shows a login prompt, CAPTCHA, weekly-limit warning, or restriction banner: **stop LinkedIn actions immediately**, leave remaining contacts `QUEUED`, and report the warning at the top of chat.

## Step 4 — Report in Chat

List per contact: **Company | Contact | Email Draft Status (+ attachment/link note) | LinkedIn Status (`SENT` / `QUEUED` / `NEEDS_REVIEW` + candidate URLs) | Missing Optional Profile Upgrades** *(listed outside the email body only)*.
Remind the user: *"Open Gmail Drafts to review and hit Send — I'll detect the real sent date automatically on the next run."*
