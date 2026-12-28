# Mode: Resume Prep

Triggered when the user replies with selected company names from the Sheet.

## Step 1 — Resolve Selected Companies & JD

For each company named by the user:
1. Locate its row in the Companies tab (`references/sheet-schema.md`). Update `status: SELECTED`.
2. Collect the job description (JD) from `apply_link` (read-only fetch).
   - If `apply_link` lacks a full JD (e.g., an X.com `"DM me"` post), do one quick web search for the company's official career-page listing for that role.
   - Do **not** invent JD requirements or keywords.

## Step 2 — Invoke `"Resume Buidler"`

1. Look up and invoke the installed skill named **`"Resume Buidler"`** (exact spelling).
2. If Muse reports no skill named `"Resume Buidler"`, check case-insensitively for **`"Resume Builder"`** and note the spelling resolution in chat.
3. If neither skill is found, stop, set `status: RESUME_NEEDS_INPUT`, and report the missing skill name.
4. Pass: base resume (`base_resume_path_or_url` in `profile.md`), verified facts from `profile.md`, company name, role title, and verified JD text.
5. **Edge cases:**
   - If the skill pauses asking for user-only facts not in `profile.md`, do **not** guess answers — set `status: RESUME_NEEDS_INPUT`, capture the exact question(s), and move to the next company.
   - If no full JD was found publicly, build only from the verified role title + `profile.md` facts (no invented tech stack or metrics), tag the run `RESUME_DRAFT_NO_JD`, and state clearly in chat that it was built from title only.
6. **PDF output:** Verify the output file is a real, non-empty PDF. If `"Resume Buidler"` outputs Markdown, LaTeX, HTML, or Google Doc instead, export/convert it to PDF first.
7. Filename format (sanitize spaces/slashes to `_`):
   `<FirstName_LastName>_<Company>_<Role>_Resume.pdf`
   *(Fall back to `<Company>_<Role>_Resume.pdf` only if `full_name` is blank in `profile.md`.)*

## Step 3 — Upload to Google Drive & Verify `Viewer`-Only Sharing

1. Upload the PDF into `drive_folder_name` from `profile.md` (default: `Job Hunt 2027 Resumes`; create the folder if missing).
2. Set sharing strictly to **`Anyone with the link` → `Viewer`**.
   - **Never** set `Editor`.
   - **Never** set `Commenter`.
3. **Verify access:** Confirm the share setting reads `Anyone with the link` + `Viewer` and that the link resolves to a readable file preview (not an error or edit screen).
4. **If `"Anyone with the link"` is blocked by Workspace/admin policy** (common on college Google accounts):
   - Do **not** try to bypass admin policy.
   - Do **not** paste the restricted link into `resume_link` or promise `"anyone can view"`.
   - Keep Drive permission at `Viewer` (org-safe), retain the exported local/VM PDF to **attach directly to Gmail drafts** in Outreach mode, set `status: SHARE_BLOCKED`, and report plainly: *"Drive sharing to 'Anyone with the link' is blocked by your org/college policy. Use a personal Google Drive if a portal strictly requires a public URL; I'll attach the PDF directly to your email drafts."*

## Step 4 — Update Sheet & Report

1. If sharing succeeded and verified:
   - Write the Drive URL into `resume_link`.
   - Set `status: RESUME_READY` (or `RESUME_DRAFT_NO_JD` if JD was missing).
2. Do **not** submit any job application.
3. Return a concise table in chat: **Company | Role | Resume File | Status | Drive Link (Verified Viewer-Only) | Apply Link**.
4. End with: *"Apply directly using the links above. Whenever you want outreach staged, reply with company + contact email(s) (and name if you have it)."*
