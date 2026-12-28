# Mode: Auto-Apply Simple No-Login Forms

Runs after `resume-prep.md` for companies with `pay_status: verified` (when `auto_run_scope: verified_only` in `profile.md`) and a ready tailored PDF (`status: RESUME_READY`, `RESUME_DRAFT_NO_JD`, or `SHARE_BLOCKED` — skip `RESUME_NEEDS_INPUT` and skip already-applied rows where `applied_check: TRUE`).

## Step 1 — Inspect the `apply_link` Before Typing

Classify the portal immediately upon opening `apply_link`:

| Portal Type | Action | Sheet Update |
| --- | --- | --- |
| **Clean no-login form** (Google Form, Typeform, Tally, or no-login Lever / Greenhouse / Ashby / direct career form) | Proceed to Step 2 | Evaluated below |
| **Login / signup / SSO / OTP required** (e.g., Amazon Jobs, Qualcomm Workday, LinkedIn sign-in gate, email verification) | **Skip immediately** — do NOT create accounts | `applied_check: FALSE`, `apply_mode: MANUAL_REQUIRED`, `manual_apply_reason: LOGIN_REQUIRED` |
| **CAPTCHA / anti-bot widget** (reCAPTCHA, hCaptcha, Cloudflare Turnstile, proof-of-work) | **Skip immediately** — do NOT bypass or wait out | `applied_check: FALSE`, `apply_mode: MANUAL_REQUIRED`, `manual_apply_reason: CAPTCHA` |
| **Broken / closed / expired link** | **Skip** | `applied_check: FALSE`, `apply_mode: SKIPPED`, `manual_apply_reason: PORTAL_ERROR` (or `status: CLOSED`) |

## Step 2 — Auto-Submit Gate (ALL 6 Must Pass)

Before filling and clicking Submit, verify **every** required field on the form:

1. **No login/signup/SSO/OTP** required.
2. **No CAPTCHA / anti-bot** check present anywhere on the form (including on submit).
3. **Every required field** maps cleanly to an existing, non-blank verified value in `profile.md` (`full_name`, `email`, `phone`, `college`, `degree`, `graduation_year`, `cgpa_or_gpa`, `location_current`, `availability`, `linkedin_profile_url`, `github_url`, `portfolio_url`, `work_authorization`, `requires_sponsorship`).
4. **No unknown required essays or company-specific questions** absent from `profile.md` (e.g., `"Why FinPulse's UPI ledger architecture (150 words)?"`) — **never** fabricate essays, salary expectations, or years of experience.
5. **No legal declarations, perjury attestations, background-check consents, or work-authorization certifications** unless explicitly confirmed in `profile.md`. **Never tick a legal/perjury checkbox by assumption.**
6. **Tailored PDF resume** uploads cleanly without errors.

### If ANY Check Fails (2–5)
- **Do NOT click Submit.**
- **Do NOT invent answers or check legal/perjury boxes.**
- **Do NOT promise that unauthenticated pre-filled fields persist after the browser session closes.**
- Set:
  - `applied_check`: **`FALSE`** (`☐` unchecked)
  - `apply_mode`: **`MANUAL_REQUIRED`** (use `FORM_NEEDS_INPUT` when the only blocker is a missing `profile.md` field or custom essay!)
  - `manual_apply_reason`: `CAPTCHA` | `UNKNOWN_QUESTION` | `CONSENT_REQUIRED` | `MISSING_PROFILE_FIELD` | `LOGIN_REQUIRED` | `PORTAL_ERROR`
  - `notes`: 1-line exact reason (and exact missing question/field so the user can answer fast!)
- Move immediately to the next company.

### If ALL 6 Checks Pass
1. Fill every required field (plus matching optional fields backed by `profile.md`; leave unbacked optional fields blank).
2. Upload that company's tailored resume PDF.
3. Review every field once against `profile.md`, then click **Submit**.
4. **Verify confirmation:** Only mark applied after observing a clear confirmation page/message (e.g., `"Application submitted"`, `"Your response has been recorded"`).
   - **If confirmation appears:**
     - `applied_check`: **`TRUE`** (`☑`)
     - `apply_mode`: **`AUTO_SUBMITTED`**
     - `manual_apply_reason`: *(blank)*
     - `applied_date`: `YYYY-MM-DD` (IST)
     - `status`: **`APPLIED`**
     - `notes`: append confirmation text/ID if shown.
   - **If submit errors or lands on a surprise login/CAPTCHA:**
     - Leave `applied_check: FALSE` (`☐`), set `apply_mode: MANUAL_REQUIRED`, record the exact reason in `manual_apply_reason` and `notes`.

## Step 3 — Manual Apply Checklist Reminder

At the end of the run, list every `applied_check: FALSE` row in the morning digest grouped under **Needs You to Apply Manually (Tick `applied_check` in Sheets when done)**:
**Company | Role | Reason (`LOGIN_REQUIRED` / `CAPTCHA` / `UNKNOWN_QUESTION` / `CONSENT_REQUIRED`) | Apply Link | Drive Resume Link (or PDF note)**
