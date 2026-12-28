# Mode: Follow-ups, Reply Check & Daily Sync (v2)

Runs **FIRST** during every **Morning Run** (before scraping, resumes, auto-apply, or outreach) so replies, bounces, and pending outreach are never starved.

**Source-of-truth order:** Gmail (`Inbox`, `Sent`, `Drafts`, `Bounces`) **+** LinkedIn (`Messages`, `Invitations`, `Connections`) **ALWAYS** override the Sheet.

## Step 1 — Gmail Sent Sync & Bounce Check

For every `Contacts` row where `email_draft_status` is `DRAFT_READY` or `SENT` (and `reply_status` not in `REPLIED`, `NO_RESPONSE`):
1. **If `DRAFT_READY`:** Check Gmail **Sent** for `gmail_thread_id` (or exact `email` + subject if missing).
   - **Found in Sent:** Set `email_draft_status: SENT`, record actual IST send date in `email_date` (`YYYY-MM-DD`).
   - **Still only in Drafts:** Keep `DRAFT_READY` and `email_date` blank. **Never start the 3-day follow-up clock from a draft.**
2. **Bounce check:** Check Gmail Inbox for mailer-daemon / `"Delivery Status Notification"` / `"Address not found"` referencing `email`.
   - If bounced: set `email_draft_status: BOUNCED`, pause email follow-ups, note in chat (especially useful if a `PATTERN_INFERRED` email was sent with `auto_send_inferred_emails: true`).

## Step 2 — Mandatory Cross-Channel Reply Check (**Check BOTH Gmail & LinkedIn**)

For every active `Contacts` row (`email_draft_status: SENT` OR `invite_status: ACCEPTED` OR `dm_sent_date` non-empty):
1. Check **Gmail thread / messages from `email`** (and sender domain in case a teammate replied).
2. Check **LinkedIn Messages** from `linkedin_url` / `contact_name` — **never skip LinkedIn because Gmail is faster.**
3. **If a reply exists on EITHER channel:**
   - Immediately set `reply_status: REPLIED`, `reply_date`, `reply_channel` (`Gmail` or `LinkedIn`), and a crisp 1–2 line `reply_summary`.
   - **Cancel/pause ALL pending follow-ups on BOTH channels** for this contact (and purge any queued LinkedIn DM/follow-up or email follow-up).
   - **Same-company rule:**
     - If reply indicates **role/slots full, hiring paused, rejection, or interview/next-round active**: set `status: COMPANY_FULL` (or note active process) on the Companies tab, set `reply_status: PAUSED_COMPANY` on **other un-replied contacts at the same `company_normalized`**, remove them from today's queue, and flag in chat for confirmation.
     - If reply is a **redirect (`"reach out to X instead"`) or `"wrong team"`**: pause only the replying contact and keep other contacts active.
   - **Do NOT auto-send a reply.** Report every new reply prominently in chat.

## Step 3 — Poll Pending LinkedIn Invites & Send Welcome DMs

1. Drain `QUEUED` invites first (oldest / nearest deadline first), checking `invite_cooldown_until` is blank or past, respecting `max_linkedin_invites_per_day` (default **10/day** minus invites already sent today).
2. For every row with `invite_status: SENT` (check across multiple days — not just day 1!):
   - **If accepted (`Connections`):**
     - Set `invite_status: ACCEPTED`, `invite_accepted_date: YYYY-MM-DD`.
     - If `reply_status` is `REPLIED` or `PAUSED_COMPANY`, do **not** message.
     - Otherwise send a personalized welcome DM (respecting `max_linkedin_dms_per_day`, default **12/day** shared across welcome + follow-up DMs): thank them, reference `<Role>` + the email sent (**only** if `email_draft_status == SENT`!), 1 real detail from `profile.md` + verified `resume_link` (if public). Verify send → set `dm_sent_date: YYYY-MM-DD`.
   - **If pending ≥ `invite_expiry_days` (default 14 days):**
     - **Withdraw** the stale pending invite.
     - Set `invite_status: EXPIRED_WITHDRAWN`, `invite_cooldown_until: today + invite_reinvite_cooldown_days` (default **+21 days**). Stop polling. (Note email fallback if no email was sent and company is open.)

## Step 4 — 3-Day Follow-Ups (Strict Cross-Channel No-Reply Check)

For contacts where `reply_status` is **`NONE` or `FOLLOWED_UP`** (never `REPLIED`, `PAUSED_COMPANY`, or `NO_RESPONSE`; and `email_draft_status != BOUNCED`):
- Anchor wait: `followup_wait_days` from `profile.md` (default **3 days**).
- Gate each channel independently on its own blank `*_followup_*_date` so deferring one channel for daily cap overflow never blocks the other tomorrow.

1. **LinkedIn follow-up DM:** Eligible if `invite_status: ACCEPTED`, `dm_sent_date` non-empty, `(today - dm_sent_date) >= followup_wait_days`, `linkedin_followup_sent_date` blank, and `reply_status` in `NONE | FOLLOWED_UP`.
   - Respect remaining `max_linkedin_dms_per_day` (overflow stays queued for next morning — never burst!).
   - Send 1 short, polite follow-up asking what they thought / whether the 2027 role is still open, grounded in `profile.md`. Verify send → set `linkedin_followup_sent_date: YYYY-MM-DD`, `reply_status: FOLLOWED_UP`.
2. **Gmail follow-up (in-thread reply inside `gmail_thread_id`):** Eligible if `email_draft_status: SENT` (NOT `DRAFT_READY`), `email_date` non-empty, `(today - email_date) >= followup_wait_days`, both `email_followup_sent_date` and `email_followup_draft_date` blank, and `reply_status` in `NONE | FOLLOWED_UP`.
   - **Idempotency check first:** Check Gmail **Sent** inside `gmail_thread_id` so a prior timed-out send is never repeated.
   - **Auto-send ONLY if ALL gates pass:** `auto_send_gmail: true`, `profile.md` `full_name` & `email` non-empty, zero placeholders, today's sent emails `< max_emails_per_day` (`25`), and **no LinkedIn follow-up already sent on the exact same day** *(to prevent double-channel spam; if a LinkedIn follow-up DM fired today, hold Gmail as `DRAFT_READY` tagged `"Optional backup draft — LI follow-up already sent today"` or stagger by 1 day!)*.
     - If auto-sent and verified in Sent: set `email_followup_sent_date: YYYY-MM-DD`, `reply_status: FOLLOWED_UP`.
     - Otherwise save as Gmail **Draft** inside `gmail_thread_id`, set `email_followup_draft_date: YYYY-MM-DD`, `reply_status: FOLLOWED_UP`, and note exact hold reason in chat.
- **Cadence cap (1 follow-up per channel):** If all active channels have been followed up (no eligible channel remains with a blank `*_followup_*_date`) and `(today - last_followup_date) >= no_response_close_days` (default **7 days**) while `reply_status == FOLLOWED_UP`: set `reply_status: NO_RESPONSE` and stop nagging.

## Step 5 — Outage / Backlog Recovery Rule

If a prior run failed and queued >`max_linkedin_invites_per_day` or >`max_linkedin_dms_per_day` (or >`max_emails_per_day`):
1. **Reconcile & prune first:** remove cancelled (`COMPANY_FULL`, `REPLIED`, `PAUSED_COMPANY`, cooldown, duplicate, already-in-Sent) items.
2. **Prioritize:** (a) welcome DMs to newly accepted connections, (b) nearest deadlines, (c) remaining invites/follow-ups.
3. **Drain at normal daily cap only** (never double today's cap). Mark exact queue date in `notes` and set `last_checked: YYYY-MM-DD` on every checked row.

## Platform Failure Stop

If LinkedIn displays a login prompt, CAPTCHA, weekly-limit notice, or restriction banner: **stop all LinkedIn actions for this run**, keep remaining items `QUEUED`, finish Gmail + Sheet updates safely, and place the warning at the top of the digest.
