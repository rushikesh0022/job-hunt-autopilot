# job-hunt-autopilot (v2)

A modular **Muse agent skill** for running a daily **2027-batch fresher SDE** job hunt end-to-end across LinkedIn, X.com, Apollo.io (**0 credits**), Gmail, Google Sheets, and Google Drive.

## What It Automates — And What Stays With You

- **Automated by Muse:**
  - **Morning follow-ups & reply checks:** Gmail Sent sync + bounce check, mandatory **Gmail + LinkedIn reply checks** (with contact-level cross-channel stop and same-company pause), multi-day LinkedIn invite polling (14-day withdraw + 21-day cooldown), post-accept DMs, and 3-day follow-ups (auto-sent within daily caps, staggered across channels).
  - **Morning scrape & dedup:** Up to **20 new companies** with 2027 SDE roles in **Bengaluru, Hyderabad, or Chennai** (internship ₹60k–₹1L/mo; full-time ≥₹1L/mo fixed/in-hand), normalized company/domain dedup against your existing Sheet, strictly 2 tabs, honest shortfall reporting.
  - **Custom resume per verified company:** Calls your installed `"Resume Buidler"` skill (with `"Resume Builder"` fallback), exports PDF to Google Drive with verified `Anyone with the link → Viewer` sharing (or retains PDF to attach if Workspace blocks public links).
  - **Auto-apply simple no-login forms:** Fills from `profile.md`, uploads the tailored PDF, and submits clean public forms (Google Form, Typeform, Tally, no-login Lever/Greenhouse/Ashby). Skips login/signup portals (e.g., Amazon, Qualcomm), CAPTCHAs, legal/perjury attestations, and unknown required questions — leaving **`applied_check` unchecked (`☐`)** in Sheets.
  - **Zero-credit Apollo.io discovery + free public email search:** Uses Apollo **People** strictly for **discovery (`0` credits — never reveals email/mobile, never enriches or exports)**. Targets Founder/CEO/CTO at small startups (`<100`), Recruiter/Talent/Eng Manager at larger companies (`>=100`). Finds emails free from public pages, GitHub, and Google.
  - **Gate-checked Gmail auto-send + safe LinkedIn invites:** Auto-sends verified public / 0-credit-visible emails when all 7 pre-send gates pass (non-empty `profile.md` identity, zero placeholders, verified Drive link or PDF, Sent idempotency, `<25/day`). Holds `PATTERN_INFERRED` emails as **Drafts** by default (`auto_send_inferred_emails: false`) to protect Gmail reputation. Google→LinkedIn invites apply a strict ambiguity gate (`NEEDS_REVIEW` if ≥2 matches) and Free-tier blank invites (`<=10/day`).
- **Stays with you:**
  - Login/signup portals (like Amazon Jobs or Qualcomm Workday), CAPTCHAs, unknown essay questions, and legal attestations — tick off the **`applied_check` (`☐` → `☑`)** checkbox column in Google Sheets as you finish each one.
  - Ambiguous LinkedIn matches (`NEEDS_REVIEW`), held Drafts (e.g., `PATTERN_INFERRED` addresses or missing `profile.md` fields), and any `pay_status: unlisted` leads you want to opt into.

## Layout

```text
job-hunt-autopilot/
├── SKILL.md                      # v2 hard rules, mode router, scheduled prompt
├── profile.md                    # Config & profile template (never commit real info!)
├── references/
│   ├── sheet-schema.md           # Non-destructive 2-tab schema + applied_check checkbox
│   ├── scrape-and-dedup.md       # SDE 2027 filters & 10-section morning digest
│   ├── resume-prep.md            # Auto "Resume Buidler" handoff & Drive sharing
│   ├── auto-apply.md             # Simple no-login form auto-submit + login/CAPTCHA skip
│   ├── apollo-contacts.md        # 0-credit Apollo People discovery + free email lookup
│   ├── outreach.md               # Gate-checked Gmail auto-send + safe LinkedIn invites
│   └── followup-and-replies.md   # Reply check, acceptance poll, 3-day auto follow-ups
└── docs/
    └── design.md                 # v2 design spec & decisions
```

## Quick Setup in Muse

1. Import or copy this folder into Muse's skills directory.
2. Put your real details in a private Google Doc (linked via `profile_doc_url`) or gitignored `profile.local.md` — **do NOT commit personal details into this public GitHub repo**.
3. Connect Gmail, LinkedIn, X.com, Apollo.io, Google Sheets, Google Drive, and `"Resume Buidler"` in Muse.
4. Run `"Set up job-hunt-autopilot"` once to add missing columns non-destructively (including the native `applied_check` checkbox column).
5. Paste the daily **8:30 AM IST** scheduled prompt from the bottom of `SKILL.md`.

## Key Defaults (Editable in `profile.md`)

- `apollo_credits_allowed`: `0` (hard zero-credit discovery rule)
- `max_contacts_per_company`: `2`
- `auto_run_scope`: `verified_only`
- `auto_send_gmail`: `true` (`max_emails_per_day`: `25`)
- `auto_send_inferred_emails`: `false` *(keeps pattern-inferred guesses as Drafts to avoid bounces)*
- `fulltime_pay_rule`: `100000/month fixed/in-hand (typically >= 16 LPA CTC)`
- `linkedin_tier`: `free` (`max_linkedin_invites_per_day`: `10`, `max_linkedin_dms_per_day`: `12`)
