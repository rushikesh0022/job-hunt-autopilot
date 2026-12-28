# Mode: Morning Scrape & Dedup (v2)

## Hard Filters (Must ALL Pass for Primary Verified List)

1. **Role:** Software / SDE (`target_roles` in `profile.md`: SDE, Software Engineer, SWE, Backend, Frontend, Full-Stack, Platform/Systems). Exclude sales, ops, QA-manual, pure data-entry, or non-software roles.
2. **Batch:** **2027 pass-out / fresher** explicitly eligible (or campus/new-grad 2027 intern/FTE). Exclude 2025/2026-only or 2+ years-experience roles.
3. **Location:** **Bengaluru**, **Hyderabad**, or **Chennai** (onsite or hybrid in one of those 3 cities; India-remote only counts if explicitly stated as remote — never assume `"remote-possible maybe"`).
4. **Freshness:**
   - LinkedIn / X.com posts: published within `social_freshness_days` (default **7 days**).
   - Official company career pages / curated boards: actively open, and ≤`career_page_freshness_days` (default **14 days**) when dated.
5. **Pay (`pay_status: verified`):**
   - `INTERN`: employer-stated stipend between **₹60,000 and ₹1,00,000 / month** (inclusive).
   - `FTE`: employer-stated pay meeting `fulltime_pay_rule` in `profile.md` (default: **≥ ₹1,00,000 / month fixed/in-hand**, typically ≥ 16 LPA CTC).
   - **Never** treat `"competitive salary"` or third-party estimates (Glassdoor, AmbitionBox, Levels.fyi rumors) as `verified`.
6. **New company:** Passes the normalization + domain + apply URL dedup check in `references/sheet-schema.md`.

## Source Priority

1. **LinkedIn** (jobs + hiring posts within last 7 days)
2. **X.com** (founder/engineer/recruiter hiring posts for 2027 SDE in BLR/HYD/CHN within last 7 days)
3. **Supplemental only if LinkedIn + X yield < 20 verified new companies:** official company career pages and YC/Wellfound/public hiring boards — enforce the exact same filters and record the exact `source`.

## Pay-Unlisted Secondary Group (`pay_status: unlisted`)

Only when verified matches are **fewer than `daily_target_new_companies` (20)**:
- Strong new 2027 SDE matches in BLR/HYD/CHN passing Filters 1, 2, 3, 4, and 6 — omitting stated pay or citing vague `"competitive"` pay — may be added to the **same Companies tab** (no 3rd tab) with `pay_text: Not stated`, `pay_status: unlisted`, and any third-party estimate explicitly tagged `(unverified 3rd-party est. — verify directly)` in `notes`.
- **Never count `unlisted` rows toward the verified count.**
- By default (`auto_run_scope: verified_only`), `resume-prep.md`, `auto-apply.md`, and `apollo-contacts.md` run automatically on `verified` rows only; `unlisted` rows wait for user opt-in.

## Honest Shortfall & Time Cap

- If searching stalls or hits ~25–30 minutes without reaching 20 verified companies, **STOP**, write the verified rows (and valid `unlisted` rows if any), and report the exact shortfall (`8/20 verified — 12 short`).
- Never relax batch, city, role, or freshness filters to hit 20. Exclude wrong-city / wrong-batch near-misses from the Sheet.

## Required Morning Chat Digest Order (v2)

Return **one** combined digest after all Morning Run steps finish:

1. **Blockers / Platform Warnings** *(omit only if zero blockers — include Apollo/LinkedIn/X login/CAPTCHA stops and `SHARE_BLOCKED` warnings)*
2. **Replies Received Today** *(Gmail + LinkedIn — sender, company, channel, summary, paused peers)*
3. **Follow-ups & LinkedIn Activity** *(Sent-synced emails, bounces, auto-sent email follow-ups, drafts held + reason, invites sent/accepted/withdrawn, DMs sent, `NEEDS_REVIEW` profiles, overflow deferred)*
4. **Auto-Applied Today (`A` companies, `applied_check: TRUE`)** — Company | Role | Portal | Confirmation Note
5. **Needs You to Apply Manually (`B` companies, tick `applied_check` `☐` in Sheets when done)** — Company | Role | Reason (`LOGIN_REQUIRED` / `CAPTCHA` / `UNKNOWN_QUESTION` / `CONSENT_REQUIRED` / `MISSING_PROFILE_FIELD`) | Apply Link | Resume Link (or PDF note)
6. **Apollo Discovery & Outreach (`Apollo credits used: 0`)** — Emails auto-sent (`VERIFIED_PUBLIC` / `APOLLO_ALREADY_VISIBLE`), Drafts held (`PATTERN_INFERRED` / blank profile / cap), `NOT_FOUND` (LinkedIn-only), `NEEDS_REVIEW` LinkedIn candidate URLs
7. **New Verified Companies (`X / 20`)** — Company | Role & Type | Pay | City | Apply Link | Website | Source
8. **Pay Unlisted — Worth Checking (`Y`, not counted in verified)** *(include only if verified < 20 and unlisted > 0)*
9. **Duplicates Skipped & Shortfall Note** *(legal-entity duplicates skipped, exact shortfall, excluded near-misses)*
10. **Prompt for Next Step:** *"Tick the `applied_check` boxes as you finish the manual portals above — or reply with any `unlisted` companies you want me to tailor, auto-apply, and run outreach for."*
