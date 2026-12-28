# Mode: Resume Prep (v2)

Runs **automatically** during Morning Run for each new `pay_status: verified` company (when `auto_run_scope: verified_only` in `profile.md`), or interactively whenever the user selects `unlisted`/specific companies.

## Step 1 — Resolve Company & JD

For each target company:
1. Locate its row in the Companies tab (`references/sheet-schema.md` — match by `company_normalized` or `domain`). Skip if already `RESUME_READY`, `APPLIED`, `COMPANY_FULL`, `CLOSED`, or `HISTORICAL`.
2. Update `status: SELECTED`.
3. Collect the job description (JD) from `apply_link` (read-only fetch).
   - If `apply_link` lacks a full JD (e.g., an X.com `"DM me"` post), run one quick web search for the company's official career-page listing for that role.
   - Do **not** invent JD requirements or keywords.

## Step 2 — Invoke `"Resume Buidler"`

1. Look up and invoke the installed skill named **`"Resume Buidler"`** (exact spelling).
2. If Muse reports no skill named `"Resume Buidler"`, check case-insensitively for **`"Resume Builder"`** and note the spelling resolution in chat.
3. If neither skill is found, stop, set `status: RESUME_NEEDS_INPUT`, and report the missing skill name.
4. Pass: `base_resume_path_or_url` from `profile.md`, verified facts from `profile.md`, company name, role title, and verified JD text.
5. **Edge cases:**
   - If the skill pauses asking for user-only facts not in `profile.md`, do **not** guess — set `status: RESUME_NEEDS_INPUT`, capture the exact question(s) in `notes`, and move to the next company.
   - If no full JD exists publicly, build only from the verified role title + `profile.md` facts (zero invented stack/metrics), tag `RESUME_DRAFT_NO_JD`, and note it plainly in chat.
6. **PDF output:** Verify the output is a real, non-empty PDF (export/convert from Markdown/LaTeX/HTML/Google Doc if needed).
7. Filename format (sanitize spaces/slashes to `_`):
   `<FirstName_LastName>_<Company>_<Role>_Resume.pdf` *(fall back to `<Company>_<Role>_Resume.pdf` if `full_name` is blank).*

## Step 3 — Upload to Google Drive & Verify `Viewer`-Only Sharing

1. Upload the PDF into `drive_folder_name` from `profile.md` (default: `Job Hunt 2027 Resumes`; create if missing).
2. Set sharing strictly to **`Anyone with the link` → `Viewer`**.
   - **Never** set `Editor` or `Commenter`.
3. Verify the share setting reads `Anyone with the link` + `Viewer` and the link resolves to a readable file preview.
4. **If `"Anyone with the link"` is blocked by Workspace/admin policy:**
   - Do **not** bypass admin policy or promise `"anyone can view"`.
   - Keep Drive permission at `Viewer` (org-safe), leave `resume_link` **blank** (never paste a restricted org URL), retain the exported PDF for **auto-apply uploads and Gmail attachments**, set `status: SHARE_BLOCKED`, and note in chat: *"Drive sharing to 'Anyone with the link' is blocked by your org/college policy. Use a personal Google Drive if a portal strictly requires a public URL; I'll attach the PDF directly."*

## Step 4 — Update Sheet & Hand Off

- If sharing succeeded and verified: write the Drive URL into `resume_link` and set `status: RESUME_READY` (or `RESUME_DRAFT_NO_JD` if JD was missing).
- Hand ready PDFs (`RESUME_READY`, `RESUME_DRAFT_NO_JD`, `SHARE_BLOCKED`) straight to **`references/auto-apply.md`** next during Morning Run (never submit portals requiring login/CAPTCHA/unknown answers).
