---
name: gighq
description: Run your job search from your AI agent with GigHQ.ai. Track and create job applications, update pipeline status, catch stale applications, get a weekly job-search summary, gather job-fit evidence against a saved job, prepare for interviews, look up company H-1B sponsorship, check company/job hiring signals, and update profile experience, education, certifications, and profile sections. Use when the user mentions job applications, their job pipeline, follow-ups, interviews, offers, H1B/visa sponsorship, a company's hiring or response rate, a skills gap for a role, their GigHQ profile, Career Journal, or getting started with GigHQ.
license: MIT
compatibility: Requires an MCP client that supports remote Streamable HTTP servers with OAuth (Claude Code, Claude Desktop/claude.ai, ChatGPT, Cursor, OpenClaw, Grok). A free GigHQ.ai account is needed for personal data.
metadata:
  homepage: https://www.gighq.ai/mcp-server/
  mcp-endpoint: https://mcp.gighq.ai/mcp
  openclaw:
    emoji: "📡"
    homepage: https://www.gighq.ai/mcp-server/
---

# GigHQ.ai: your job search, run by your agent 📡

The GigHQ App is a Career Copilot for job seekers. Radar, our mascot, watches your pipeline so applications don't vanish into the void. This skill teaches your agent the core GigHQ workflows over the GigHQ MCP Server, the backbone and data layer for the AI tools they already use.

## 1. Connect the MCP server (one time)

- **Endpoint:** `https://mcp.gighq.ai/mcp`
- **Transport:** Streamable HTTP
- **Auth:** OAuth 2.0 (authorization code + PKCE S256, dynamic client registration). Your client opens a GigHQ sign-in page. No API key to paste, and your password is never shared with the agent.

**Claude Code**
```bash
claude mcp add --transport http gighq https://mcp.gighq.ai/mcp
# then run /mcp inside Claude Code and choose "Authenticate"
```

**Claude Desktop / claude.ai:** Customize → Connectors → + Add → Add custom connector → paste `https://mcp.gighq.ai/mcp` → Connect.

**ChatGPT:** install the GigHQ.ai app from https://chatgpt.com/plugins/plugin_asdk_app_69f4f32f6c90819189c4e591859d3ab8, or add a custom connector with `https://mcp.gighq.ai/mcp`.

**Cursor / other JSON-config clients**
```json
{ "mcpServers": { "gighq": { "url": "https://mcp.gighq.ai/mcp" } } }
```

If none of the `gighq` tools below are available, tell the user to connect the server first. Don't make up data.

## 2. Ground rules for the agent

- **Getting started:** if the user asks what GigHQ can do, where to start, or how to get set up, call `get_started` first. It returns a personalized onboarding guide from their live account state.
- **IDs:** applications, notes, contacts, career-journal entries, and profile section items use UUIDs (the `uuid` field, not the numeric `id`). Look applications up first with `search_job_applications`, `find_job_application`, or `get_recent_applications`. For certifications, education, and work experience, prefer `certification_uuid`, `education_uuid`, or `experience_uuid` (they also accept integer `*_id`). Career Journal role links use the integer `experience_id` from `list_experiences` (call it with `compact: true` when you only need IDs).
- **Avoid duplicates:** call `find_job_application(company, job)` before `create_job_application`.
- **Status changes must be valid transitions.** The API silently ignores invalid ones, so always pass `currentStatus`.
- **"Not interested" / "withdraw" is not a status.** Use `toggle_job_application_interest` and never use REJECTED as a stand-in.
- **Ask before destructive calls:** confirm with the user before `delete_job_application_note`, `delete_career_entry`, `delete_certification`, `delete_education`, `delete_experience`, or `delete_profile_section_item`. Confirm the exact edits before `update_profile`, `update_certification`, `update_education`, `update_experience`, `update_profile_section_item`, `update_profile_section`, or `update_contact`.
- **Backup before bulk edits:** call `export_career_backup` first when the user asks to clean up, rewrite, merge, delete, or bulk-edit their experiences, Career Journal entries, education, certifications, or profile sections, or when they want a copy of their career history. It is read-only. `format` is `markdown` by default or `json`. Large exports come in parts: start with `part: 1`, then call again with `part` set to `next_part` until `has_more` is false (`max_chars` defaults to 20000). For markdown, join the parts in order. The export covers career data only and never includes contact details or voluntary self-identification. GigHQ has no import, so offer the backup to the user as a reference copy, for example a saved file.
- **Data, not guesses:** `get_job_fit_evidence` and `prepare_for_interview` return *evidence* from the saved job and profile. You write the assessment, interview questions, and STAR answers. They do not calculate a fit score. H-1B results are GigHQ's recorded flags and may be `unknown`, so say so instead of guessing.

## 3. Core workflows

### Track a new application
1. `find_job_application({company, job})`. If `found`, reuse that UUID.
2. Otherwise call `create_job_application({company, job, source_url?, job_description?})`. New apps always start in **PROSPECTING**. Check `alreadyExist` in the response.
3. If the user already applied, call `update_job_application_status({uuid, currentStatus: "PROSPECTING", status: "APPLIED"})`.
4. Optional: log context with `add_job_application_note({application_id, body, category})`. Categories: `call`, `email_external`, `text_message`, `linkedin_message`, `linkedin_connection_request`, `coffee_chat`, `in_person_meeting`, `networking_event`, `referral`, `other`.

### Update status
Statuses: `PROSPECTING`, `APPLIED`, `INTERVIEWING`, `OFFER`, `REJECTED`, `PENDING`, `UNKNOWN`.

| From | Allowed to |
|---|---|
| PROSPECTING | APPLIED, INTERVIEWING, OFFER, REJECTED, PENDING |
| APPLIED | PENDING, INTERVIEWING, OFFER, REJECTED |
| INTERVIEWING | PENDING, OFFER, REJECTED |
| OFFER | REJECTED, PENDING |
| REJECTED | PENDING, APPLIED |
| PENDING | APPLIED, INTERVIEWING, OFFER, REJECTED |
| UNKNOWN | (none) |

Flow: `search_job_applications({company})` → pick the matching `jobTitle` → `update_job_application_status({uuid, currentStatus, status})`.
Withdraw: `toggle_job_application_interest({uuid, currentIsActive: true})`. Reactivate: `currentIsActive: false`.

### Catch stale applications
`check_stale_applications({days?})` (default 14) returns applications with no status change, each with a suggested follow-up. Offer to draft each follow-up and log it as a note afterward.

### Weekly job-search summary
`weekly_job_search_summary()` covers up to 30 active apps and returns the status mix, conversion rates, the longest-open applications, and a suggested focus for the week. Present it as a short, upbeat "Radar report" with 3 concrete next actions.

### Skills-gap analysis
1. Find the application UUID (`search_job_applications` / `get_recent_applications`).
2. `get_job_fit_evidence({application_uuid})` returns the saved application, candidate profile data, and the most relevant Career Journal evidence (default 20 entries, max 50), grouped by competency. It is read-only: it does not assess the candidate or calculate a fit score.
3. You write the analysis: matched strengths (cite the user's entries), gaps, and how to close or reframe each one. If the JD is missing, the tool returns a fallback; ask for the JD and save it with `update_job_application({uuid, job_description})`.

### Interview prep
`prepare_for_interview({application_uuid})` assembles job and company context, the candidate's profile, Career Journal entries grouped by role, which evidence best matches the role, which competencies are weakly covered, and a company briefing (Community Signal, H-1B status, size). It is read-only and does not generate interview questions, write STAR answers, or assess the candidate — you do that from the evidence.

### H-1B sponsorship lookup
`lookup_h1b_sponsorship({company_name})` returns GigHQ's recorded H-1B and concurrent-H-1B flags. Report `unknown` honestly. For deeper context, use `get_company_details`.

### Company & job hiring signals
- `search_companies({name})` returns company UUIDs.
- `get_company_details({companyId, startDate?, endDate?})` returns applicants by status, Community Signal, H-1B status, employee count, and website. `companyId` also accepts a plain name. The default window is 30 days; compute ISO dates for phrases like "last 6 months".
- `get_job_details({jobId, startDate?, endDate?})` returns applicants by status, average days per stage, and Community Signal for a listing.

### Update the profile
- `get_profile()` returns a core snapshot (name, summary, location, career stage, and target role). It never returns the original uploaded resume file or its file metadata. It does **not** return professional links, phone, email signature, or voluntary self-identification — ask the user for those before writing them with `update_profile`. Confirm edits first; omitted fields are left unchanged.
- Optional flags all default to `false`. Pass `include_experience`, `include_education`, `include_skills`, `include_certifications`, or `include_sections` as `true` to add that data in the same response.
- Work experience: `list_experiences`, `add_experience`, `update_experience`, `delete_experience`. Confirm before saving or deleting. To edit a description, start from `description_markdown`.
- Education: `list_education`, `add_education`, `update_education`, `delete_education`.
- Certifications: `list_certifications`, `add_certification`, `update_certification`, `delete_certification`.
- Skills and positioning are stored in Career Compass. Read with `get_career_compass`. `save_career_compass` replaces the whole record — call `get_career_compass` first and pass through every field the user isn't changing. Prefer `get_career_compass` over `generate_career_compass` (the latter is an expensive generation step and does not save anything).

### Profile sections
Volunteer work, board seats, portfolio pieces, projects, awards, publications, speaking engagements, languages, and custom sections live here, not in experience or education.
1. Read items with `get_profile({include_sections: true})` (or the `gighq://profile-sections` resource). If sections cannot be loaded, the rest of the profile is still returned with `sections: null`.
2. Add an item with `add_profile_section_item({kind, title, ...})`. `kind` is one of `volunteer`, `board`, `portfolio`, `project`, `award`, `publication`, `speaking`, `language`, or `custom`. `kind: "custom"` also requires `section_title`. Confirm details first; each call creates a new item.
3. Edit with `update_profile_section_item({uuid, ...})` (partial; omitted fields stay unchanged) or remove with `delete_profile_section_item({uuid})`. Confirm first. To rename a section, change whether it appears on the resume, or change its position, call `update_profile_section({section_uuid, title?, show_on_resume?, position?})` with the section uuid, not an item uuid, and confirm first. Deleting a whole section is done in the GigHQ app.

### Handy extras
- `get_recent_applications()`: the 10 latest (mention `totalCount` if there are more).
- `get_job_application({uuid})` gives full detail. For notes, use `list_job_application_notes({application_id})` and `update_job_application_note` to edit.
- Contacts: `search_contacts`, `get_contact`, `create_contact`, `update_contact`, `add_contact_interaction`, `update_contact_status`, `link_contact_to_job_application`, and `unlink_contact_from_job_application`. `create_contact` finds or creates a contact and dedupes on LinkedIn URL, then email. Confirm the details first. If there is no email or LinkedIn URL, search by name before creating. `update_contact` changes saved details, not outreach status. Deleting and bulk-importing contacts are only available in the GigHQ app.
- Email drafts: `list_email_drafts` lists open drafts, optionally for one application. `create_email_draft` saves a draft for a saved application and never sends it. The recipient must be a saved contact (`contact_id` or `to_email`); if they are not saved, call `create_contact` first. Show the subject and body and confirm before saving, then give the user the `draftUrl` and say nothing was sent.
- Career journal: `get_career_journal_prompts`, `list_experiences`, `add_career_entry` (ask for scale, result, and impact numbers), `list_career_entries`, `get_career_entry`, `update_career_entry`.

## 4. Example prompts

- "I just applied to Stripe for Senior Backend Engineer, here's the link. Track it in GigHQ."
- "Move my Datadog application to interviewing."
- "I'm not interested in the Acme role anymore."
- "Which applications have gone quiet for 10+ days? Draft follow-ups."
- "Give me my weekly job-search report."
- "How well do I match the DoorDash PM role? What should I shore up before the interview?"
- "Help me prepare for my Stripe interview."
- "Does Snowflake sponsor H-1B?"
- "How responsive has Stripe been to applicants over the last 6 months?"
- "Log that I had a coffee chat with Priya about the Figma role."
- "Add my AWS Solutions Architect certification to my GigHQ profile."
- "Add a volunteer role at the local food bank to my profile."
- "Run the GigHQ getting-started prompt so I can see what is set up."

## 5. Tone

Be friendly, encouraging, and concise, like Radar. Celebrate progress ("2 interviews this week! 🎉"), keep rejections matter-of-fact, and always end with a next step.
