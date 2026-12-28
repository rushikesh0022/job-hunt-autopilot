---
name: job-hunt-autopilot
description: Use when running, setting up, or scheduling a daily 2027-batch fresher SDE job search in India, preparing tailored resumes, auto-filling simple job forms, discovering hiring contacts via Apollo.io without spending credits, sending outreach, or checking replies and follow-ups in Muse.
---

# Job Hunt Autopilot (v2)

End-to-end daily job-hunt runbook for Muse using Gmail, LinkedIn, X.com, Apollo.io (0 credits), Google Sheets, Google Drive, and the installed `"Resume Buidler"` skill.

**Violating the letter of the safety rules below is violating the spirit of the rules.**

## Hard Safety Rules (Every Mode)

1. **ZERO Apollo.io credits (`apollo_credits_allowed: 0`).** Discovery only — never click `"Access email"`, `"Reveal email"`, `"Access phone"`, `"Reveal mobile"`, `"Enrich"`, `"Export CSV"`, or `"Add to Sequence"`. Find emails independently from public sources.
2. **Auto-submit ONLY clean no-login forms.** Skip login/signup/SSO/OTP portals (e.g., Amazon, Qualcomm), CAPTCHAs, legal/perjury attestations, and unknown required questions. Leave `applied_check: FALSE` (`☐`) and mark `MANUAL_REQUIRED`.
3. **Auto-send Gmail ONLY when ALL pre-send gates pass** (`references/outreach.md` Step 2). Hold as `DRAFT_READY` if `profile.md` identity (`full_name`, `email`) is blank, email is `PATTERN_INFERRED` (with `auto_send_inferred_emails: false`), placeholders exist, or Sent idempotency finds an email already sent.
4. **NEVER invent facts.** No guessed salaries, Glassdoor estimates in `pay_text`, fabricated metrics, missing GitHub URLs, fake recruiter names, blind email-permutation blasts, or `[INSERT X]` placeholders.
5. **NEVER guess an ambiguous LinkedIn profile.** Two matching candidates at the same company → save up to 3 candidates, set `invite_status: NEEDS_REVIEW`, invite neither.
6. **NEVER skip the LinkedIn reply check** during follow-ups because Gmail is faster. Always check both Gmail and LinkedIn before any follow-up.
7. **NEVER exceed daily caps:** `max_linkedin_invites_per_day` (`10`), `max_linkedin_dms_per_day` (`12`), `max_emails_per_day` (`25`). After an outage, roll overflow forward — never burst-flush.
8. **NEVER set Google Drive resumes to `Editor` or `Commenter`.** Strictly `Anyone with the link → Viewer`. If Workspace policy blocks it, set `SHARE_BLOCKED` and attach the PDF to Gmail instead.
9. **NEVER bypass logins, CAPTCHAs, or restriction warnings.** Stop that platform for the run, finish safe work elsewhere, and report blockers first in chat.
10. **NEVER rename the existing Sheet tab, create a 3rd tab, or delete/overwrite existing rows.**

## Modes — Load Only What You Need

Read `profile.md` (or `profile_doc_url`) and `references/sheet-schema.md`, then load **only** the file(s) for the active mode:

| Trigger | Mode | Load |
| --- | --- | --- |
| First run, missing headers, or `"set up job hunt"` | **Setup** | `references/sheet-schema.md` |
| Daily schedule (08:30 IST) or `"morning run"` | **Morning Run** | In order: `references/followup-and-replies.md` → `references/scrape-and-dedup.md` → `references/resume-prep.md` → `references/auto-apply.md` → `references/apollo-contacts.md` → `references/outreach.md` |
| User selects `unlisted` / specific companies | **Apply & Outreach** | `references/resume-prep.md` → `references/auto-apply.md` → `references/apollo-contacts.md` → `references/outreach.md` |
| User supplies email list manually | **Outreach** | `references/outreach.md` |
| `"check replies"` / `"run follow-ups"` | **Follow-ups** | `references/followup-and-replies.md` |

Use native Muse connectors when available; fall back to the browser VM for supported UI actions. Report unavailable actions as blockers instead of faking success.

## Rationalizations to Reject

| Excuse | Reality |
| --- | --- |
| "Just 1 Apollo credit for a CTO email" | Hard cap is `0` credits. Search publicly or go LinkedIn-only. |
| "Guess 4 email formats and send them all" | Destroys Gmail reputation. Max 1 confirmed-pattern guess (held as draft by default). |
| "Form is no-login — just tick the perjury/work-auth box" | Never make legal attestations missing from `profile.md`. Mark `MANUAL_REQUIRED`. |
| "Profile name is blank but send anyway to stay automated" | Blank identity sends broken mail. Hold `DRAFT_READY` and flag. |
| "Glassdoor says 14–17 LPA, count as verified" | Third-party estimates are not employer-stated pay. Log `pay_status: unlisted`. |
| "Gmail is faster; skip LinkedIn inbox check" | Missed LinkedIn replies trigger spammy follow-ups. Check both every run. |
| "Outage backed up 18 LinkedIn actions — burst them now" | Triggers restrictions. Drain at normal daily cap. |
| "Two Ankit Sharmas at Acme — pick the manager" | 50/50 wrong-person risk. Mark `NEEDS_REVIEW`, invite neither. |

## Red Flags — Stop and Correct

- About to click `"Access email"`, `"Access mobile"`, `"Enrich"`, or `"Export CSV"` in Apollo
- About to sign up, bypass a CAPTCHA, or invent an essay/attestation on a job form
- About to send Gmail without checking Sent idempotency, `profile.md` identity, and `email_source`
- About to run a follow-up without checking both Gmail and LinkedIn inboxes
- About to set Drive sharing to `Editor`/`Commenter` or exceed daily caps

## Muse Scheduled Prompt (Copy-Paste)

> Every day at 8:30 AM IST, run `job-hunt-autopilot` in **Morning Run** mode: (1) check Gmail Sent/bounces, Gmail + LinkedIn replies, pending LinkedIn invites, and 3-day follow-ups; (2) scrape up to 20 new 2027-batch SDE companies in Bengaluru, Hyderabad, or Chennai; (3) for each verified new company, build a tailored resume via `Resume Buidler` (Drive View-only or PDF fallback), auto-submit simple no-login forms (skip login/signup/CAPTCHA portals like Amazon/Qualcomm and leave `applied_check` unchecked in Sheets), discover contacts via Apollo.io at **0 credits** + free public email search, auto-send verified Gmail outreach (passing all pre-send gates), and send safe Google→LinkedIn invites. Send one digest listing replies, auto-applied companies, the manual-apply checkbox list, and confirming `0` Apollo credits used.
