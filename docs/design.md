# Design Doc: `job-hunt-autopilot` Muse Skill (v2 — Full Autopilot, Zero Apollo Credits)

- **Date:** 2026-12-28 (v2 update)
- **Status:** Finalized (approved by user: Approach 1 + full autopilot + strict 0 Apollo credits)
- **Target agent:** Muse (Gmail, LinkedIn, X.com, Apollo.io, Google Sheets, Google Drive, and `"Resume Buidler"`)
- **Repository:** `https://github.com/rushikesh0022/job-hunt-autopilot` (public — keep all personal data out of tracked files!)
- **Output location:** `/Users/rushikesh/Desktop/stealth/job-hunt-autopilot/`

## 1. Intent and Why

End-to-end daily automation for a **2027-batch fresher software / SDE** job hunt in South India (**Bengaluru, Hyderabad, or Chennai**). In v1, Gmail sending and job applications stayed manual. In v2, the user upgraded the workflow to **full autopilot**—automatic resume curation, auto-submit on simple no-login application forms, **zero-credit** decision-maker discovery via Apollo.io + public web search, safe Google→LinkedIn invites, **auto-sent** Gmail outreach & 3-day follow-ups (guarded by strict pre-send safety gates), and a Google Sheets **checkbox column** tracking login-gated portals (like Amazon or Qualcomm) that only the user can complete.

## 2. Goals (v2)

1. **Daily sync, reply check & auto-sent 3-day follow-ups:** Sync Gmail Sent & bounces, check **both Gmail and LinkedIn** for replies (pausing contact + same-company peers on full/rejection/interview replies), poll pending LinkedIn invites (14-day withdraw + 21-day cooldown), send post-accept DMs, and auto-send 3-day follow-ups (within caps, zero double-sends via Sent idempotency).
2. **Morning scrape & dedup:** Up to **20 new companies** with 2027 SDE roles in Bengaluru, Hyderabad, or Chennai (internship ₹60k–₹1L/mo; full-time ≥₹1L/mo fixed/in-hand ~≥16 LPA CTC), normalized name + domain + URL dedup, honest shortfall reporting, strictly 2 Sheet tabs.
3. **Automatic custom resume per verified company:** Invoke `"Resume Buidler"` (fallback `"Resume Builder"`), export PDF, upload to Drive (`Anyone with the link → Viewer`, or `SHARE_BLOCKED` PDF-attach fallback).
4. **Auto-apply simple no-login forms + Sheet checkbox:** Auto-fill & submit clean public forms (Google Form, Typeform, Tally, no-login Lever/Greenhouse/Ashby) using verified `profile.md` facts + tailored PDF. **Skip** login/signup/SSO/OTP portals (e.g., Amazon, Qualcomm), CAPTCHAs, consent declarations requiring user review, or unknown required questions — leaving the native Google Sheets checkbox `applied_check` unchecked (`FALSE` / `☐`) with `manual_apply_reason`.
5. **Zero-credit Apollo.io discovery + free web email lookup:** Use Apollo.io **People** search strictly at **0 credits** (read names/titles/company/already-visible emails only — **never** click email reveal, phone/mobile reveal, enrich, export, or add-to-sequence!). Target Founder/CEO/CTO/Eng Lead for small startups (`<100`), Recruiter/Talent/Eng Manager/Hiring Manager for larger companies (`>=100`). Find emails independently for free from public posts, career/team pages, GitHub, and Google searches; verify company `@domain` patterns carefully.
6. **Auto-sent Gmail outreach + safe LinkedIn invites:** Auto-send Gmail only when pre-send safety gates pass (verified email, populated `profile.md` identity, zero placeholders, verified public Drive link or PDF attached, no duplicate in Sent, within `max_emails_per_day: 25`). Hold `PATTERN_INFERRED` emails as Drafts by default (`auto_send_inferred_emails: false` in `profile.md`) to protect Gmail sender reputation from bounces. Google-search LinkedIn with strict ambiguity gate (`NEEDS_REVIEW` if ≥2 matches), Free-tier blank invites, capped daily.
7. **Clear end-of-run digest:** Highlight replies, auto-applied companies, **Manual Apply Checklist (unchecked `☐` rows in Sheets)**, outreach sent, drafts held (e.g. pattern-inferred / missing profile), Apollo credits spent (**always `0`**), `NEEDS_REVIEW` LinkedIn profiles, and scrape shortfall.

## 3. Non-Goals

- Spending **any** Apollo.io credits (0 credits hard cap — no reveals, no mobile numbers, no bulk enrich, no exports).
- Creating accounts, signing up, logging into external job portals (e.g., Amazon Jobs, Qualcomm Workday), or solving/bypassing CAPTCHAs.
- Guessing answers to unknown required application questions, legal/EEO/background declarations, or fabricating profile facts/metrics/links.
- Auto-sending blind email guesses when a company's email pattern isn't confirmed, or sending when `profile.md` identity fields are blank.
- Exceeding daily LinkedIn caps (`10` invites/day, `12` DMs/day) or Gmail cap (`25` emails/day).
- Committing real personal data or secrets to the public GitHub repository.

## 4. Anti-Goals

- Clicking `"Access email"` (1 credit), `"Access mobile"` (8 non-refundable credits), `"Enrich"`, or `"Export"` in Apollo.io.
- Auto-submitting a form with guessed answers, skipped consent checkboxes, or CAPTCHA workarounds.
- Sending an email with `[PLACEHOLDER]` text, blank sender name, restricted college Drive URL, or to a bounced/replied/duplicate contact.
- Spraying 4–5 guessed email permutations per person (destroys Gmail reputation).
- Guessing between two same-name LinkedIn profiles.
- Creating a 3rd Sheet tab or overwriting existing rows/formulas.

## 5. Architecture & File Layout (Approach 1 — Modular In-Place Upgrade)

```text
job-hunt-autopilot/
├── SKILL.md                      # v2 hard rules (0 Apollo credits, auto-apply/auto-send gates, caps)
├── profile.md                    # Adds auto-apply, Apollo 0-credit, email cap & inferred-email config
├── README.md                     # Updated v2 overview + public-repo privacy reminder
├── .gitignore
├── docs/
│   └── design.md                 # This v2 design spec
└── references/
    ├── sheet-schema.md           # Adds applied_check checkbox, apply_mode, manual_apply_reason, email_source/confidence
    ├── scrape-and-dedup.md       # Unchanged filters; updated digest sections (Auto-Applied vs Manual Checklist + Apollo 0 credits)
    ├── resume-prep.md            # Runs automatically per verified company (unlisted only on user selection)
    ├── auto-apply.md             # NEW: simple no-login form fill/submit; skip login/CAPTCHA/unknown Qs
    ├── apollo-contacts.md        # NEW: 0-credit Apollo People discovery + free public email search/pattern rules
    ├── outreach.md               # Auto-send Gmail (strict pre-send gates) + safe LinkedIn invites
    └── followup-and-replies.md   # Auto-send Gmail + LI 3-day follow-ups after BOTH reply checks & Sent idempotency
```

### Morning Run Execution Order (08:30 IST)
1. **`followup-and-replies.md`** — Sent sync + bounce check → mandatory Gmail + LinkedIn reply check → invite polling / welcome DMs → 3-day follow-ups (auto-sent after gates).
2. **`scrape-and-dedup.md`** — up to 20 new companies (`pay_status: verified` + optional `unlisted`).
3. **`resume-prep.md`** — auto-run for new `verified` companies (skip `unlisted` unless user opts in).
4. **`auto-apply.md`** — auto-fill & submit simple no-login forms; mark login/CAPTCHA/unknown-Q portals `MANUAL_REQUIRED` with `applied_check: FALSE` (`☐`).
5. **`apollo-contacts.md` + `outreach.md`** — 0-credit Apollo People discovery → free public email lookup → auto-send verified emails (hold `PATTERN_INFERRED` as Draft by default) → Google→LinkedIn safe invites.
6. **Single Combined Digest** in chat (including **Manual Apply Checklist** pointing to Sheet checkboxes and confirming **Apollo credits used: `0`**).

## 6. Key v2 Defaults (Editable in `profile.md`)

- `apollo_credits_allowed`: `0` *(hard zero-credit rule — do not consume credits)*
- `max_contacts_per_company`: `2`
- `auto_run_scope`: `verified_only` *(resume/auto-apply/Apollo run automatically on `pay_status: verified`; `unlisted` waits for user opt-in)*
- `auto_send_gmail`: `true` *(with strict pre-send verification gates; falls back to Draft if any gate fails)*
- `auto_send_inferred_emails`: `false` *(public/verified/0-credit-visible emails auto-send; pattern-inferred single guesses stay as Drafts to protect Gmail deliverability)*
- `max_emails_per_day`: `25`
- `max_linkedin_invites_per_day`: `10`, `max_linkedin_dms_per_day`: `12`, `linkedin_tier`: `free`
- `fulltime_pay_rule`: `100000/month fixed/in-hand (typically >= 16 LPA CTC)`
- `sheet_checkbox_column`: `applied_check` (native Sheets checkbox: `TRUE` = auto-submitted or user checked off, `FALSE` = unchecked `☐` manual pending)
- Extra `Companies` columns: `applied_check`, `apply_mode` (`AUTO_SUBMITTED` | `MANUAL_REQUIRED` | `FORM_NEEDS_INPUT` | `SKIPPED`), `manual_apply_reason`, `applied_date`
- Extra `Contacts` columns: `contact_source` (`apollo_zero_credit` | `google_fallback` | `public_post` | `user`), `email_source` (`VERIFIED_PUBLIC` | `APOLLO_ALREADY_VISIBLE` | `PATTERN_INFERRED` | `USER_SUPPLIED` | `NOT_FOUND`), `email_confidence` (`HIGH` | `MEDIUM` | `NONE`)
