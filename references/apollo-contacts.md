# Apollo.io Zero-Credit Discovery & Free Email Lookup

**Hard rule: `apollo_credits_allowed: 0`. ZERO Apollo credits may be spent. No exceptions.**

## Step 1 — Check Existing Contacts & Public Sources First

For each target company (by default `pay_status: verified` companies during Morning Run):
1. Check the `Contacts` tab: if the company already has `max_contacts_per_company` (default **`2`**) active/replied contacts, skip discovery.
2. Check if the job post, X.com post, or official `/careers` / `/team` page already names a hiring contact or direct email (0 credits — use it!).

## Step 2 — Apollo.io People Search (**Discovery ONLY — `0` Credits**)

If fewer than `max_contacts_per_company` contacts are known:
1. Open Apollo.io → **People** search.
2. Filter by **Company** (match normalized name + domain) and **India / target city** when helpful.
3. **Target titles by company size** (avoid wasting outreach on unreachable executives at giant firms):
   - **Small / early-stage (`< 100` employees):** `Founder`, `Co-Founder`, `CEO`, `CTO`, `VP Engineering`, `Engineering Lead`, `Founding Engineer`.
   - **Mid-to-large (`>= 100` employees, e.g., Amazon, Qualcomm, Razorpay):** `University Recruiter`, `Campus Recruiter`, `Technical Recruiter`, `Talent Acquisition`, `Engineering Manager`, `Hiring Manager`. *(Skip the CEO at large companies.)*
4. Pick up to **`max_contacts_per_company` (2)** best-fit hiring contacts.
5. Read **Name, Title, Company, City, and profile link** directly from the list.
   - If an email is **already revealed/visible** without spending any credit (e.g., previously unlocked in the account), record it with `email_source: APOLLO_ALREADY_VISIBLE`, `email_confidence: HIGH`, `contact_source: apollo_zero_credit`.

### Forbidden Apollo Actions (NEVER Click — Even If Credits Exist)
- `"Access email"` / `"Reveal email"` / `"Show email"` (`1 credit`)
- `"Access mobile"` / `"Access phone"` / `"Reveal mobile"` (`8` non-refundable credits)
- `"Enrich"` / `"Enrich selected"` / `"Save & Reveal"`
- `"Export CSV"` / bulk export
- `"Add to Sequence"` or any button showing a credit cost > `0`

### Fallback If Apollo Blocks Search / Requires Login
Stop touching Apollo for the run, report the blocker in chat, and run Google fallback (`0` credits, `contact_source: google_fallback`):
`site:linkedin.com/in "<Company>" ("Engineering Manager" OR "Technical Recruiter" OR "University Recruiter" OR "Hiring Manager" OR "Founder" OR "CTO")`

## Step 3 — Find Email Independently (Free / Public Sources Only)

For each discovered contact without an already-visible email, run in order:

1. **Direct public search (`VERIFIED_PUBLIC`, `HIGH`):**
   - Check the company's `/team`, `/about`, `/contact`, `/careers`, and blog pages.
   - Search Google:
     - `"<Full Name>" "<Company>" email`
     - `"<Full Name>" "@<domain>"`
     - `site:<domain> (team OR careers OR contact OR engineering)`
   - Check the person's public GitHub profile / README / personal website if linked (do not scrape private data or bypass logins).
   - If the exact email for this person is published → `email_source: VERIFIED_PUBLIC`, `email_confidence: HIGH`.
2. **Confirmed `@<domain>` pattern (`PATTERN_INFERRED`, `MEDIUM`):**
   - Only if **no** direct email was found AND you found **≥ 2 real public employee emails** (or 1 explicit format stated by the company) at `@<domain>` confirming the exact pattern (e.g., `amit.sharma@payscalecorp.com` + `dev.patel@payscalecorp.com` → `first.last@payscalecorp.com`).
   - Construct **at most 1** single email matching that confirmed pattern (`email_source: PATTERN_INFERRED`, `email_confidence: MEDIUM`).
   - **Never** spray 3–5 guessed permutations (`first@`, `flast@`, `first.last@`, `last@`).
   - By default (`auto_send_inferred_emails: false`), `outreach.md` holds `PATTERN_INFERRED` emails as **Gmail drafts** with a verification note to protect Gmail reputation from bounces.
3. **Not found (`NOT_FOUND`, `NONE`):**
   - If **zero** direct emails and **zero** confirmed `@<domain>` patterns exist (e.g., no public emails at `@bytenest.in`):
   - **Do NOT invent an email.** Leave `email` blank, set `email_source: NOT_FOUND`, `email_confidence: NONE`, `email_draft_status: SKIPPED`, and hand the contact straight to `outreach.md` Step 3 for **LinkedIn-only outreach**!

## Step 4 — Report Zero Credit Usage

Track and report in the morning digest: **`Apollo credits used: 0`** plus counts for `VERIFIED_PUBLIC`, `APOLLO_ALREADY_VISIBLE`, `PATTERN_INFERRED` (held as Draft), and `NOT_FOUND` (LinkedIn-only).
