# Job Hunt Profile & Config

Fill in the blank fields once before your first run. Leave a field blank if you do not have it — the agent will omit it cleanly (or hold a Gmail draft / mark a form `MANUAL_REQUIRED` when a required field is missing) rather than inventing values or inserting `[PLACEHOLDER]` text.

*(If your Muse runtime mounts this skill read-only in the cloud, copy this file to a Google Doc or Sheet tab and put its URL in `profile_doc_url` below. **Never commit real personal details to a public GitHub repository** — use `profile.local.md` or `profile_doc_url`.)*

## Remote Override (Optional)
- `profile_doc_url`: 

## Personal Facts (Used in Applications, Emails & LinkedIn DMs)
- `full_name`: 
- `first_name`: 
- `email`: 
- `phone`: 
- `graduation_year`: 2027
- `degree`: 
- `college`: 
- `cgpa_or_gpa`: 
- `location_current`: 
- `preferred_locations`: Bengaluru, Hyderabad, Chennai
- `availability`: 
- `work_authorization`: 
- `requires_sponsorship`: 
- `github_url`: 
- `portfolio_url`: 
- `linkedin_profile_url`: 
- `base_resume_path_or_url`: 

## Technical Profile (Verified Facts Only)
- `target_roles`: Software Engineer, SDE, SWE, Backend Engineer, Frontend Engineer, Full-Stack Engineer, Platform/Systems Engineer
- `primary_skills`: 
- `projects`:
  - *(Example format — replace with your own real projects & verified metrics only)*
  - `- Project name | stack | 1-line what it does | real link or metric (leave blank if none)`

## Search & Filter Config
- `batch_year`: 2027
- `cities`: Bengaluru, Hyderabad, Chennai
- `internship_pay_range_monthly_inr`: 60000-100000
- `fulltime_pay_rule`: 100000/month fixed/in-hand (typically >= 16 LPA CTC)
  *(To relax to headline CTC instead, change this to: `>= 12 LPA headline CTC`)*
- `daily_target_new_companies`: 20
- `social_freshness_days`: 7
- `career_page_freshness_days`: 14
- `timezone`: Asia/Kolkata

## Connected Assets
- `sheet_name_or_url`: 
- `companies_tab`: *(leave blank to auto-detect the existing tab with a `company` column — never rename it)*
- `contacts_tab`: Contacts
- `drive_folder_name`: Job Hunt 2027 Resumes
- `resume_skill_name`: Resume Buidler

## Full-Autopilot, Apollo & Safety Caps
- `auto_run_scope`: verified_only
  *(Runs Resume + Auto-Apply + Apollo + Outreach automatically for `pay_status: verified` companies; `unlisted` waits for your opt-in. Set to `all_new` only if you want `unlisted` included too.)*
- `apollo_credits_allowed`: 0
  *(Hard zero-credit rule: Apollo People search is discovery-only — never click reveal/enrich/export.)*
- `max_contacts_per_company`: 2
- `auto_send_gmail`: true
- `auto_send_inferred_emails`: false
  *(Public / already-visible / user-supplied emails auto-send. Single confirmed-pattern guesses stay as Drafts to protect Gmail deliverability; set to `true` only if you accept bounce risk.)*
- `max_emails_per_day`: 25
- `linkedin_tier`: free
  *(Set to `premium` only if you have Premium or Sales Navigator and want short connection notes attached.)*
- `max_linkedin_invites_per_day`: 10
- `max_linkedin_dms_per_day`: 12
- `invite_expiry_days`: 14
- `invite_reinvite_cooldown_days`: 21
- `followup_wait_days`: 3
- `no_response_close_days`: 7
- `email_tone`: concise, direct, polite, zero buzzwords
