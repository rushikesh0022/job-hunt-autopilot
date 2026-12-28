# Mode: Morning Scrape & Dedup

## Hard Filters (Must ALL Pass for Primary Verified List)

1. **Role:** Software / SDE (`target_roles` in `profile.md`: SDE, Software Engineer, SWE, Backend, Frontend, Full-Stack, Platform/Systems). Exclude sales, ops, QA-manual, pure data-entry, or non-software roles.
2. **Batch:** **2027 pass-out / fresher** explicitly eligible (or campus/new-grad 2027 intern/FTE). Exclude 2025/2026-only or 2+ years-experience roles.
3. **Location:** **Bengaluru**, **Hyderabad**, or **Chennai** (onsite or hybrid in one of those 3 cities; India-remote only counts if explicitly stated as remote — never assume `"remote-possible maybe"`).
4. **Freshness:**
   - LinkedIn / X.com posts: published within `social_freshness_days` (default **7 days**).
   - Official company career pages / curated boards: actively open, and ≤`career_page_freshness_days` (default **14 days**) when dated.
5. **Pay (`pay_status: verified`):**
   - `INTERN`: employer-stated stipend between **₹60,000 and ₹1,00,000 / month** (inclusive).
   - `FTE`: employer-stated pay meeting `fulltime_pay_rule` in `profile.md` (default: **≥ ₹1,00,000 / month fixed/in-hand**, typically ≥ 16 LPA CTC — if the user changed `fulltime_pay_rule` to `>= 12 LPA headline CTC`, apply that rule instead).
   - **Never** treat `"competitive salary"` or third-party estimates (Glassdoor, AmbitionBox, Levels.fyi rumors) as `verified`.
6. **New company:** Passes the normalization + domain + apply URL dedup check in `references/sheet-schema.md`.

## Source Priority

1. **LinkedIn** (jobs + hiring posts within last 7 days)
2. **X.com** (founder/engineer/recruiter hiring posts for 2027 SDE in BLR/HYD/CHN within last 7 days)
3. **Supplemental only if LinkedIn + X yield < 20 verified new companies:** official company career pages and YC/Wellfound/public hiring boards — enforce the exact same filters and record the exact `source`.

## Pay-Unlisted Secondary Group (`pay_status: unlisted`)

Only when verified matches are **fewer than `daily_target_new_companies` (20)**:
- Strong new 2027 SDE matches in BLR/HYD/CHN that pass Filters 1, 2, 3, 4, and 6 — but omit stated pay or cite vague `"competitive"` pay — may be added to the **same Companies tab** (do **not** create extra tabs) with:
  - `pay_text`: `Not stated`
  - `pay_status`: `unlisted`
  - `notes`: source note (if a third-party estimate exists, tag it explicitly as `(unverified 3rd-party est. — verify directly)`)
- **Never count `unlisted` rows toward the verified count.**
- Keep total newly added rows (verified + unlisted) sensible — prioritize quality over filling slots.

## Honest Shortfall & Time Cap

- If searching stalls or takes longer than ~25–30 minutes without reaching 20 verified companies, **STOP**, write the verified rows (and valid `unlisted` rows if any), and report the exact shortfall in chat (e.g., `8/20 verified — 12 short`).
- Never relax batch, city, role, or freshness filters to hit 20. Exclude wrong-city / wrong-batch near-misses from the Sheet (optionally mention in one *Filtered Out* footnote).

## Required Morning Chat Digest Order

Return **one** digest combining Follow-ups (run first) and Scrape:

1. **Blockers / Platform Warnings** *(omit section only if zero blockers)*
2. **Replies Received Today** *(Gmail + LinkedIn — sender, company, channel, summary, paused peers)*
3. **Follow-ups & LinkedIn Activity** *(Sent-synced emails, Gmail drafts created, bounces, invites sent/accepted/expired, DMs sent, `NEEDS_REVIEW` profiles, overflow deferred to tomorrow)*
4. **New Verified Companies (`X / 20`)** — one line/row per company with: **Company | Role & Type | Pay | City | Apply Link | Website | Source**
5. **Pay Unlisted — Worth Checking (`Y`, not counted in verified)** *(include only if verified < 20 and unlisted > 0)*
6. **Duplicates Skipped & Shortfall Note** *(e.g., legal-entity duplicates matched, exact shortfall, brief mention of excluded near-misses)*
7. **Prompt for Next Step:** *"Reply with the company names you want to apply to — I'll generate tailored resumes via `Resume Buidler`, upload them to Drive (View-only), and log the links."*
