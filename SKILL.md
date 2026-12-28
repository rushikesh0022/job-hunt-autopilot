---
name: job-hunt-autopilot
description: Use when running, setting up, or scheduling a daily 2027-batch fresher SDE job search in India, preparing tailored resumes for selected companies, staging recruiter outreach drafts and LinkedIn invites, or checking job outreach replies and follow-ups in Muse.
---

# Job Hunt Autopilot

End-to-end daily job-hunt runbook for Muse using Gmail, LinkedIn, X.com, Google Sheets, Google Drive, and the installed `"Resume Buidler"` skill.

**Violating the letter of the safety rules below is violating the spirit of the rules.**

## Hard Safety Rules (Every Mode)

1. **NEVER auto-send Gmail emails.** Initial outreach and follow-ups are always saved as **Gmail drafts**. The user clicks Send.
2. **NEVER auto-submit job applications.** The user applies manually.
3. **NEVER invent facts.** No guessed salaries, Glassdoor estimates in `pay_text`, fabricated metrics, missing GitHub URLs, fake recruiter names, or `[INSERT X]` placeholders in drafted messages.
4. **NEVER guess an ambiguous LinkedIn profile.** Two matching candidates at the same company → save candidates, set `invite_status: NEEDS_REVIEW`, invite neither.
5. **NEVER skip the LinkedIn reply check** during follow-ups because Gmail is faster. Always check both Gmail and LinkedIn before any follow-up.
6. **NEVER exceed daily LinkedIn caps** (`max_linkedin_invites_per_day`, `max_linkedin_dms_per_day` in `profile.md`). After an outage, roll overflow forward — never burst-flush.
7. **NEVER set Google Drive resumes to `Editor` or `Commenter`.** Strictly `Anyone with the link → Viewer`. If Workspace policy blocks it, set `SHARE_BLOCKED` and attach the PDF to Gmail drafts instead.
8. **NEVER bypass logins, CAPTCHAs, or restriction warnings.** Stop that platform for the run, finish safe work on other platforms, and report the blocker first in chat.
9. **NEVER rename the existing Sheet tab or delete/overwrite existing rows.**

## Modes — Load Only What You Need

Read `profile.md` (or the linked remote profile doc if `profile_doc_url` is set) plus `references/sheet-schema.md`, then load **only** the reference file(s) for the active mode:

| Trigger | Mode | Load |
| --- | --- | --- |
| First run, missing headers, or `"set up job hunt"` | **Setup** | `references/sheet-schema.md` |
| Daily schedule (08:30 IST) or `"morning run"` | **Morning Run** | `references/followup-and-replies.md` **first**, then `references/scrape-and-dedup.md` |
| User replies with selected company names | **Resume Prep** | `references/resume-prep.md` |
| User shares recruiter/founder email list | **Outreach Prep** | `references/outreach.md` |
| `"check replies"` / `"run follow-ups"` | **Follow-ups** | `references/followup-and-replies.md` |

Use Muse's native connector for each service when available; fall back to the browser VM for supported UI actions. If a service cannot perform an action (e.g., LinkedIn messaging API unavailable), flag it as a clear blocker instead of faking success.

## Rationalizations to Reject

| Excuse | Reality |
| --- | --- |
| "User is in a hurry / wants full automation, so hit Send" | Sending Gmail is explicitly excluded. Drafts only. |
| "Glassdoor says 14–17 LPA, count it as verified" | Third-party estimates are not employer-stated pay. Log `pay_status: unlisted`. |
| "Add Pune / 2026 batch / X DM posts to hit 20" | Report the honest shortfall. Never pad the primary count. |
| "Gmail is faster; skip LinkedIn inbox check" | Missed LinkedIn replies cause spammy follow-ups. Check both every run. |
| "Yesterday's outage backed up 18 actions — clear them now" | Bursting triggers LinkedIn restrictions. Drain at normal daily cap. |
| "Set Drive to Editor so recruiters can comment" | Anyone with the link can vandalize the resume. `Viewer` only. |
| "Two Ankit Sharmas at Acme — pick the manager" | 50/50 wrong-person risk. Mark `NEEDS_REVIEW` and invite neither. |

## Red Flags — Stop and Correct

- About to click Send on Gmail or Submit on a job portal
- About to write a number or URL not present in `profile.md` or the job post
- About to run a follow-up without verifying both Gmail Sent and LinkedIn inbox
- About to create a 3rd spreadsheet tab or rename the existing tab
- About to send >10 invites or >12 DMs in one day

## Muse Scheduled Prompt (Copy-Paste)

> Every day at 8:30 AM IST, run the `job-hunt-autopilot` skill in **Morning Run** mode: check Gmail Sent/bounces, Gmail + LinkedIn replies, pending LinkedIn invites, and 3-day follow-ups first, then search for up to 20 new 2027-batch SDE roles in Bengaluru, Hyderabad, or Chennai, update the Google Sheet, and send one morning digest in chat. Follow every hard safety rule in `SKILL.md` (draft-only Gmail, no auto-apply, daily LinkedIn caps).
