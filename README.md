# job-hunt-autopilot

A modular **Muse agent skill** (`SKILL.md` + `profile.md` + progressive-disclosure `references/`) for running a daily **2027-batch fresher SDE** job hunt across LinkedIn, X.com, Gmail, Google Sheets, and Google Drive.

## What It Automates — And What Stays With You

- **Automated by Muse:**
  - Morning sync: Gmail Sent detection, bounce check, **Gmail + LinkedIn reply checks** (with cross-channel and same-company pause rules), multi-day LinkedIn invite polling (14-day withdraw + 21-day cooldown), post-accept personalized LinkedIn DMs, and 3-day follow-ups (capped to protect your LinkedIn account).
  - Morning scrape: up to **20 new companies** with 2027 SDE roles in **Bengaluru, Hyderabad, or Chennai** (internship ₹60k–₹1L/mo; full-time ≥₹1L/mo fixed/in-hand), normalized company/domain deduplication against your existing Sheet, honest shortfall reporting, and one combined morning digest.
  - Tailored resume prep: calls your installed `"Resume Buidler"` skill (with `"Resume Builder"` fallback), exports recruiter-ready PDFs to Google Drive with verified `Anyone with the link → Viewer` sharing (or attaches PDFs to Gmail drafts if Workspace policy blocks public links), and logs the Drive link in Sheets.
  - Outreach prep: creates Gmail drafts embedding verified details from `profile.md`, searches Google for LinkedIn profiles with strict ambiguity checks (`NEEDS_REVIEW` if multiple matches), and sends blank/note invites within daily caps.
- **Always stays manual with you:**
  - Choosing companies & submitting job applications.
  - Clicking **Send** on every Gmail email (initial outreach and email follow-ups).

## Layout

```text
job-hunt-autopilot/
├── SKILL.md                      # Safety rules, mode router, scheduled prompt
├── profile.md                    # Fill in your real details & config once
├── references/
│   ├── sheet-schema.md           # Non-destructive 2-tab schema & dedup rules
│   ├── scrape-and-dedup.md       # SDE 2027 filters & morning digest shape
│   ├── resume-prep.md            # "Resume Buidler" handoff & Drive sharing
│   ├── outreach.md               # Draft-only Gmail + safe LinkedIn matching
│   └── followup-and-replies.md   # Reply check, acceptance poll, 3-day cadence
└── docs/
    └── design.md                 # Design spec & architectural decisions
```

## Quick Setup in Muse

1. Import or copy this folder into Muse's skills directory.
2. Fill in `profile.md` with your real details, Google Sheet link, and Drive folder name. *(Keep this repository **private** if you commit filled-in personal details — or put real details in `profile.local.md` / a Google Doc linked via `profile_doc_url`.)*
3. Ensure Muse has Gmail, LinkedIn, X.com, Google Sheets, Google Drive, and `"Resume Buidler"` connected.
4. Set a daily **8:30 AM IST** scheduled task in Muse using the copy-paste prompt at the bottom of `SKILL.md`.
5. Run `"Set up job-hunt-autopilot"` once to verify/append missing Sheet columns non-destructively (your existing tab name and rows are preserved, and pre-existing rows are marked `HISTORICAL`).

## Defaults Worth Knowing

- **Full-time pay cutoff:** `₹1L+/month fixed/in-hand` (typically `≥16 LPA CTC`). Edit `fulltime_pay_rule` in `profile.md` if you prefer `≥12 LPA headline CTC`.
- **LinkedIn tier:** `free` (sends blank invites to preserve monthly note caps; personalized message goes in the post-accept DM). Flip to `premium` if you have Premium/Sales Navigator.
- **Daily LinkedIn caps:** 10 invites/day, 12 DMs/day (overflow rolls to the next morning).
- **Freshness:** 7 days for LinkedIn/X posts; active/14 days for career pages.
- **Follow-up cadence:** 3 days after actual `email_date` (Gmail Sent) or `dm_sent_date`, 1 follow-up per channel, closes `NO_RESPONSE` after 7 more silent days.
