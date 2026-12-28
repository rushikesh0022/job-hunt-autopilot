# Design Doc: `job-hunt-autopilot` Muse Skill

- **Date:** 2026-12-28
- **Status:** Finalized with safe defaults (user requested GitHub repo creation & push)
- **Target agent:** Muse (with linked Gmail, LinkedIn, X.com, Google Sheets, Google Drive, and the installed `"Resume Buidler"` skill)
- **Output location:** `/Users/rushikesh/Desktop/stealth/job-hunt-autopilot/`

## 1. Intent and Why

The user is targeting a **2027-batch fresher software / SDE** internship or full-time role in South India (**Bengaluru, Hyderabad, or Chennai**). Right now, job discovery, spreadsheet tracking, resume tailoring, Drive sharing, recruiter outreach, LinkedIn networking, reply checking, and 3-day follow-ups are tedious to run by hand every morning—and easy to mess up (duplicate companies, forgotten follow-ups, awkward follow-ups after someone already replied, or broken Drive links).

This skill gives Muse one reliable, repeatable set of instructions covering the full daily pipeline while keeping the two highest-mistake actions—**sending emails** and **submitting job applications**—strictly with the user.

## 2. Goals

1. **Daily morning scrape & dedup:** Find up to **20 new companies** with 2027-batch fresher software/SDE openings in Bengaluru, Hyderabad, or Chennai (internships ₹60k–₹1L/month; full-time ₹1L+/month), check the existing Google Sheet's `company` column using normalized name + domain/apply URL matching, skip duplicates (strictly one row per company), and keep searching for replacements.
2. **Clear daily chat digest:** Report replies received, follow-up actions taken, and new roles found (company name, role, pay/status, city, apply link, company website, and source).
3. **Tailored resume prep on selection:** When the user replies with selected companies, invoke the existing `"Resume Buidler"` skill, save the tailored PDF to Google Drive with recruiter-ready naming, set sharing to **Anyone with the link → Viewer**, verify view-only access, and record the link beside the company in Google Sheets.
4. **Safe outreach prep on email list:** When the user shares contact email(s) for selected companies, create **Gmail drafts** (never auto-send) embedding the company's Drive resume link and facts from `profile.md`, search Google for each person's LinkedIn profile, and auto-send a LinkedIn connection invite only when the match is unambiguous.
5. **Automated daily sync, reply detection, and follow-up cadence:**
   - Detect sent outreach emails from Gmail **Sent** to record actual `email_date` automatically.
   - Check **both Gmail and LinkedIn** for replies every run; pause all follow-ups on reply, set status to `REPLIED`, and report the reply in chat.
   - Poll pending LinkedIn invites across multiple days; on acceptance, auto-send a personalized LinkedIn DM and record `dm_sent_date`.
   - After **3 days** with no reply, draft a Gmail follow-up (never auto-send) and/or auto-send a LinkedIn follow-up DM asking what they thought, using `profile.md`.

## 3. Non-Goals

- Auto-submitting job applications (user applies manually).
- Auto-sending any Gmail message—initial outreach or follow-up (user always clicks Send).
- Deleting or overwriting existing rows in the user's Google Sheet.
- Building an external app, scraper script, backend server, or custom MCP integration (pure Markdown skill package using Muse's existing connectors).
- Inventing user details, skills, projects, salary numbers, contact names, or job links.
- Bypassing CAPTCHAs, logins, rate limits, or platform restrictions on LinkedIn, X.com, or job boards.

## 4. Anti-Goals (Failure Modes Even If It Technically Runs)

- Sending a LinkedIn invite or DM to the **wrong person** who shares a name.
- Sending or drafting a follow-up for a contact who **already replied or rejected**.
- Double-logging the same company (`Razorpay` vs `Razorpay Software Pvt Ltd`) or falsely blocking unrelated companies with naive substring regex (`Up`, `Pay`).
- Sharing a Google Drive resume with **Editor/Commenter** access or recording an untested/broken link.
- Padding the daily 20-listing target with duplicates, stale posts, non-SDE roles, wrong cities, wrong grad year, or fabricated pay.
- Burning LinkedIn account standing through unthrottled bulk invites/DMs.
- Sending emails/DMs with placeholder tokens (`[Company]`, `[Project]`) or hallucinated personal facts.

## 5. Constraints

- **Platform:** Muse agent skill format (`SKILL.md` with YAML frontmatter `name` and `description`, plus progressive-disclosure reference files loaded only for the active mode).
- **Pre-existing skill dependency:** User's already-downloaded `"Resume Buidler"` skill (exact spelling provided by user).
- **Connected tools in Muse:** Gmail, LinkedIn, X.com, Google Sheets, Google Drive, plus web search/browse.
- **Timezone:** IST (`Asia/Kolkata`, UTC+05:30). Dates stored as `YYYY-MM-DD`.
- **Workspace context:** `/Users/rushikesh/Desktop/stealth/` is not a git repository; deliver skill files directly in `/Users/rushikesh/Desktop/stealth/job-hunt-autopilot/`.
- **Quality standard:** Author and verify the skill following `superpowers:writing-skills` (concise `SKILL.md`, trigger-only `description` starting with `"Use when..."`, discipline-rule bulletproofing, and subagent RED-GREEN-REFACTOR pressure tests on all hard safety rules).

## 6. Approaches Considered

| Approach | Summary | Trade-offs | Decision |
| --- | --- | --- | --- |
| **A. One modular skill folder** | `job-hunt-autopilot/` with compact `SKILL.md` router, `profile.md`, and 5 focused `references/*.md` files. | One skill to install/schedule; progressive disclosure keeps each run focused so safety checks aren't buried; `profile.md` is cleanly editable without touching workflow rules. Trade-off: 7 small files instead of 1 text block. | **Chosen by user** |
| **B. Single monolithic `SKILL.md`** | All 5 stages, Sheet schema, and profile template inline in one file. | Easiest to paste into a single text box, but long context on every run increases skipped rules (reply check, Viewer-only sharing) and is harder to maintain. | Rejected |
| **C. Four separate skills** | `job-scrape`, `job-resume-prep`, `job-outreach`, `job-followup`. | Ultra-scoped prompts, but duplicates Sheet schema, status enums, `profile.md`, and safety rules across 4 skills that can drift out of sync. | Rejected |

## 7. Architecture & File Layout (Option A)

```text
job-hunt-autopilot/
├── SKILL.md                      # Frontmatter, hard safety rules, mode router, scheduling snippet
├── profile.md                    # User facts & config template (filled in once by user)
└── references/
    ├── sheet-schema.md           # Two-tab schema, status enums, normalization & dedup rules
    ├── scrape-and-dedup.md       # Morning SDE 2027 scrape, pay/city filters, chat digest format
    ├── resume-prep.md            # "Resume Buidler" handoff, Drive upload, Viewer-only link check
    ├── outreach.md               # Gmail drafts + Google LinkedIn matching + safe invite sending
    └── followup-and-replies.md   # Sent sync, reply check, acceptance polling, 3-day follow-up
```

### Modes & Execution Order

- **Mode: Morning Run** (scheduled daily, e.g., 08:30 IST): Runs **`followup-and-replies.md` first**, then **`scrape-and-dedup.md`**, so urgent replies and due follow-ups are never starved if scraping takes long. Outputs **one morning digest** in chat.
- **Mode: Resume Prep** (user-triggered: replies with chosen companies): Loads `resume-prep.md` + `sheet-schema.md` + `profile.md`.
- **Mode: Outreach Prep** (user-triggered: shares contact emails for companies): Loads `outreach.md` + `sheet-schema.md` + `profile.md`.
- **Mode: Setup** (first run / when Sheet tabs, headers, or `profile.md` are incomplete): Checks/migrates Sheet headers non-destructively (preserving existing `company` column and rows) and reports any missing fields in `profile.md` or missing connector permissions.

## 8. Decided Rules vs. Design Calls

### Confirmed by user
- Target: 2027-batch fresher **software / SDE** roles (internship ₹60k–₹1L/month; full-time ₹1L+/month) in **Bengaluru, Hyderabad, or Chennai**.
- Morning target: up to 20 new companies after deduplicating against the Google Sheet's `company` column.
- Automation boundary: **everything automated except sending Gmail emails and applying to companies.**
- Resume generation delegates to the user's downloaded **`"Resume Buidler"`** skill, saved in Google Drive under a company-identifying name with "anyone with the link can view", link added beside the company in Sheets.
- All proposed upgrades accepted: reply check reported in chat, two Sheet tabs + status column, normalized name + domain/URL dedup, multi-day LinkedIn invite polling + safety caps, honest shortfall rule, recruiter-ready Drive naming + Viewer-only check, and `profile.md`.
- Approach A (modular skill folder).

### Design calls made (safe defaults — editable in `profile.md`)
1. **Full-time pay interpretation:** Default strict threshold is **₹1L+/month fixed/in-hand** (typically **≥16 LPA CTC**; configurable in `profile.md` if the user wants to relax to 12+ LPA headline CTC). Offers citing only vague `"competitive"` pay or third-party estimates (e.g., Glassdoor) are never counted as `verified`.
2. **Freshness cutoff:** LinkedIn / X.com posts must be from the **last 7 days**; company career-page listings must be **actively open** (and ≤14 days old when a posting date is shown). Configurable in `profile.md`.
3. **Pay-unlisted roles:** Verified-pay roles always fill the primary list first (`pay_status: verified`). Only if fewer than 20 verified matches exist that morning, surface strong 2027 SDE matches without stated pay in a separate **"Pay Unlisted (Worth Checking)"** section (`pay_status: unlisted`)—never mix them into verified picks or guess pay.
4. **LinkedIn tier, ambiguity & rate safety:**
   - Default assumes **LinkedIn Free** (`linkedin_tier: free` in `profile.md`): send **blank connection invites** (no note, to preserve Free monthly note caps) and put the personalized pitch in the post-accept DM. Users on Premium/Sales Navigator can flip `linkedin_tier: premium` to attach a short invite note.
   - Auto-send LinkedIn invite **only** when Google search yields a clear, unambiguous match (exact/near-exact name + current company match + plausible role). If ambiguous or missing, store up to 3 candidate URLs, set `invite_status: NEEDS_REVIEW`, skip auto-invite, and flag in chat.
   - Daily safety caps (configurable in `profile.md`): **max 10 LinkedIn invites/day** (~70/week, safer on Free), **max 12 LinkedIn DMs/follow-ups/day**. Queued overflow stays `QUEUED` for the next morning's run.
   - Poll pending LinkedIn invites for up to **14 days** after `invite_sent_date` (then set `invite_status: EXPIRED` and stop polling).
5. **3-day follow-up, cross-channel & company reply stop:**
   - Gmail follow-up triggers 3 days after `email_date` (auto-detected **only** from Gmail Sent matching contact email + `gmail_thread_id` — never from Drafts!), created as a **Gmail draft** (never auto-sent).
   - LinkedIn follow-up triggers 3 days after `dm_sent_date` (only if invite was accepted and DM was sent), sent on LinkedIn if no reply on either channel.
   - **Cross-channel reply stop (contact):** A reply on **either** Gmail **or** LinkedIn immediately sets `reply_status: REPLIED` and pauses follow-ups on **both** channels for that contact.
   - **Same-company reply rule:** If a reply indicates **role/slots full, rejection, or active interview process**, pause other contacts at the same company too and flag in chat for confirmation. If it is a **redirect or "wrong team"** reply, keep other contacts active.
   - **Cadence cap:** **1 follow-up per channel**. After 7 more silent days with no reply, set status to `NO_RESPONSE` and stop nagging.
6. **Sheet structure (non-destructive migration, one row per company):**
   - **Never rename** the existing tab containing the `company` column (record its exact tab name in `profile.md` as `companies_tab`, default auto-detected). Match existing header synonyms case-insensitively (`Role`, `Link`, `Status`, `Resume`, `Notes`, etc.) before appending missing tracking columns (`company_normalized`, `domain`, `role`, `role_type`, `pay_text`, `pay_status`, `city`, `apply_link`, `website`, `source`, `date_found`, `status`, `resume_link`, `notes`). Mark pre-existing rows without a pipeline status as `HISTORICAL` so they block duplicates without triggering outreach/follow-ups.
   - New tab `Contacts` stores one row per person (`company`, `company_normalized`, `contact_name`, `contact_role`, `email`, `gmail_thread_id`, `email_draft_status`, `email_date`, `linkedin_url`, `invite_status`, `invite_sent_date`, `invite_accepted_date`, `dm_sent_date`, `email_followup_draft_date`, `linkedin_followup_sent_date`, `reply_status`, `reply_date`, `reply_channel`, `reply_summary`, `last_checked`, `notes`).
7. **Drive naming, folder & Workspace sharing fallback:** `<FirstName_LastName>_<Company>_<Role>_Resume.pdf` inside a configurable Drive folder (default `Job Hunt 2027 Resumes`). Sharing strictly `Anyone with the link` → `Viewer` (verify view-only access after setting; never `Editor` or `Commenter`). If a college/org Workspace admin blocks `"Anyone with the link"`, stop sharing, save the file privately, set `status: SHARE_BLOCKED`, and alert the user to use a personal Drive account or enable sharing.
8. **Source priority:** Search **LinkedIn** and **X.com** first (per user's linked accounts); allow public company career pages / curated job boards only as supplemental sources to fill shortfalls while still enforcing every filter and noting the exact `source`.
9. **Resume skill lookup:** Call `"Resume Buidler"` first; if Muse reports no skill with that exact name, check case-insensitively for `"Resume Builder"` before stopping and asking the user. Inspect its output format (PDF / Doc / Markdown / LaTeX) and export to PDF if needed; if it requires missing JD details or interactive input, flag the company `RESUME_NEEDS_INPUT` instead of inventing requirements.
10. **Connector-agnostic execution & `profile.md` persistence:** Prefer Muse native connectors when available and fall back to browser VM for supported UI actions without inventing tool IDs. `profile.md` stays the single source of truth; if Muse runs in a read-only cloud skill mount where local edits do not persist, store a copy in a Google Doc/Sheet `Profile` tab and link its URL in `profile.md`.
11. **Gmail draft matching:** When the user shares emails, store the draft/thread ID (`gmail_thread_id`) in `Contacts` so Gmail Sent sync unambiguously detects when the user sent it and avoids logging unrelated emails.
12. **Platform failure handling:** If LinkedIn/X shows a login prompt, CAPTCHA, or restriction warning, stop touching that platform for the run, finish the remaining safe work (e.g., Gmail/Sheets), and report the blocker prominently at the top of the morning digest.

## 9. Left to the Builder

- Exact wording, tables, and red-flag/rationalization counters in `SKILL.md` and `references/*.md` (driven by RED baseline findings per `superpowers:writing-skills`).
- Exact concise cold-email, LinkedIn welcome DM, and 3-day follow-up templates grounded strictly in `profile.md` fields (no invented facts, no empty placeholder brackets).
- Exact copy-paste Muse scheduled-prompt snippet inside `SKILL.md` so the user can wire the morning schedule in one paste.
- Subagent RED-GREEN-REFACTOR pressure-test scenarios (testing: auto-sending Gmail temptation, skipping reply check under time/batch load, guessing an ambiguous LinkedIn profile, padding duplicate/unverified-pay jobs to hit 20, granting Drive Editor access, fabricating missing `profile.md` facts, and unthrottled LinkedIn invite bursts).
