# Mode: Follow-ups, Reply Check & Daily Sync

Runs **FIRST** during every **Morning Run** (before scraping) so replies, bounces, and pending outreach are never starved.

**Source-of-truth order:** Gmail (`Inbox`, `Sent`, `Drafts`, `Bounces`) **+** LinkedIn (`Messages`, `Invitations`, `Connections`) **ALWAYS** override the Sheet. Never trust the Sheet alone.

## Step 1 — Gmail Sent Sync & Bounce Check

For every `Contacts` row where `email_draft_status` is `DRAFT_READY` or `SENT` (and `reply_status` not in `REPLIED`, `NO_RESPONSE`):
1. **If `DRAFT_READY`:** Check Gmail **Sent** for `gmail_thread_id` (or exact `email` + subject if thread ID missing).
   - **Found in Sent:** Set `email_draft_status: SENT`, record the **actual send date** in `email_date` (`YYYY-MM-DD`).
   - **Still only in Drafts:** Keep `DRAFT_READY` and `email_date` blank. **Never start the 3-day follow-up clock from a draft.**
2. **Bounce check:** Check Gmail Inbox for mailer-daemon / `"Delivery Status Notification"` / `"Address not found"` referencing `email`.
   - If bounced: set `email_draft_status: BOUNCED`, pause email follow-ups, note in chat.

## Step 2 — Mandatory Cross-Channel Reply Check (**Check BOTH Gmail & LinkedIn**)

For every active `Contacts` row (`email_draft_status: SENT` OR `invite_status: ACCEPTED` OR `dm_sent_date` non-empty):
1. Check **Gmail thread / messages from `email`** (and search by sender domain in case a teammate replied).
2. Check **LinkedIn Messages** from `linkedin_url` / `contact_name` — **never skip LinkedIn because Gmail is faster.**
3. **If a reply exists on EITHER channel:**
   - Immediately set `reply_status: REPLIED`, `reply_date`, `reply_channel` (`Gmail` or `LinkedIn`), and a crisp 1–2 line `reply_summary` (verbatim key sentence if short).
   - **Cancel/pause ALL pending follow-ups on BOTH channels** for this contact (and purge any queued LinkedIn DM/follow-up for them).
   - **Same-company rule:**
     - If the reply says **role/slots full, hiring paused, rejection, or interview/next-round active**: set `status: COMPANY_FULL` (or note active process) on the Companies tab, set `reply_status: PAUSED_COMPANY` on **other un-replied contacts at the same `company_normalized`**, remove them from today's LinkedIn queue, and flag in chat for confirmation.
     - If the reply is a **redirect (`"reach out to X instead"`) or `"wrong team"`**: pause only the replying contact and keep other contacts at that company active.
   - **Do NOT auto-send a reply.** Report every new reply prominently in the morning digest (plus optional drafted acknowledgment if helpful).

## Step 3 — Poll Pending LinkedIn Invites & Send Welcome DMs

1. First, drain `QUEUED` invites (oldest / nearest deadline first), checking `invite_cooldown_until` is blank or past, and respecting `max_linkedin_invites_per_day` (default **10/day**; minus any invites already sent today).
2. For every row with `invite_status: SENT` (check across multiple days — not just day 1!):
   - **If now accepted (`Connections`):**
     - Set `invite_status: ACCEPTED`, `invite_accepted_date: YYYY-MM-DD`.
     - Check `reply_status` — if `REPLIED` or `PAUSED_COMPANY`, do **not** message.
     - Otherwise queue a personalized welcome DM (respecting `max_linkedin_dms_per_day`, default **12/day**; shared across welcome + follow-up DMs):
       - Thank them for connecting, reference the `<Role>` and the email sent (only if `email_draft_status: SENT`!), share 1 concrete real detail from `profile.md` + verified `resume_link` (if public), zero fabricated facts or placeholders.
       - After verifying send: record `dm_sent_date: YYYY-MM-DD`.
   - **If still pending and `(today - invite_sent_date) >= invite_expiry_days` (default 14 days):**
     - **Withdraw** the stale pending invite to protect LinkedIn account health.
     - Set `invite_status: EXPIRED_WITHDRAWN`, `invite_cooldown_until: today + invite_reinvite_cooldown_days` (default **+21 days**).
     - Stop polling this invite. (If no email was ever sent and company is still open, note in chat that email outreach is the fallback.)

## Step 4 — 3-Day Follow-Ups (Strict No-Reply Check)

For contacts where `reply_status` is **`NONE` or `FOLLOWED_UP`** (never `REPLIED`, `PAUSED_COMPANY`, or `NO_RESPONSE`; and `email_draft_status != BOUNCED`):
- Anchor wait: `followup_wait_days` from `profile.md` (default **3 days**).
- Gate each channel independently on its own blank `*_followup_*_date` so deferring one channel for daily cap overflow never blocks the other tomorrow.
- **Never** follow up on both channels blindly without visibility — protect against double-channel fatigue:
  1. **LinkedIn follow-up DM:** Eligible if `invite_status: ACCEPTED`, `dm_sent_date` is non-empty, `(today - dm_sent_date) >= followup_wait_days`, `linkedin_followup_sent_date` is blank, and `reply_status` is in `NONE | FOLLOWED_UP`.
     - Respect remaining `max_linkedin_dms_per_day` (overflow stays queued for next morning — never burst!).
     - Send 1 short, polite LinkedIn follow-up asking what they thought / whether the 2027 role is still open, grounded in `profile.md`. Verify send, set `linkedin_followup_sent_date: YYYY-MM-DD`, `reply_status: FOLLOWED_UP`.
  2. **Gmail follow-up (**DRAFT ONLY — NEVER auto-send**):** Eligible if `email_draft_status: SENT` (NOT `DRAFT_READY`), `email_date` is non-empty, `(today - email_date) >= followup_wait_days`, `email_followup_draft_date` is blank, and `reply_status` is in `NONE | FOLLOWED_UP`.
     - Create a short reply **draft inside the existing `gmail_thread_id`** (never start a disconnected thread, never auto-send).
     - If a LinkedIn follow-up DM was sent the **same day**, add a note in the chat digest (not inside the email body): *"Optional backup draft — LI follow-up already sent today; send only if you want an email nudge too."*
     - Set `email_followup_draft_date: YYYY-MM-DD`, `reply_status: FOLLOWED_UP`.
- **Cadence cap (1 follow-up per channel):**
  - If already followed up on all active channels (no eligible channel remains with a blank `*_followup_*_date`) and `(today - last_followup_date) >= no_response_close_days` (default **7 days**) with `reply_status` still `FOLLOWED_UP`: set `reply_status: NO_RESPONSE` and stop nagging.

## Step 5 — Outage / Backlog Recovery Rule

If a previous day's run failed and queued >`max_linkedin_invites_per_day` or >`max_linkedin_dms_per_day`:
1. **Reconcile & prune first:** remove cancelled (`COMPANY_FULL`, `REPLIED`, `PAUSED_COMPANY`, cooldown, duplicate) items.
2. **Prioritize:** (a) welcome DMs to newly accepted connections, (b) contacts at companies with nearest deadlines, (c) remaining invites/follow-ups.
3. **Drain at normal daily cap only** (never double today's cap to "catch up"). Spread overflow across subsequent mornings and mark each row's exact queue date in `notes`.
4. Update `last_checked: YYYY-MM-DD` on every row checked this run.

## Platform Failure Stop

If LinkedIn displays a login prompt, CAPTCHA, weekly-limit notice, or restriction banner: **stop all LinkedIn actions for this run**, keep remaining LinkedIn items `QUEUED`, finish Gmail + Sheet updates safely, and place the warning at the top of the morning digest.
