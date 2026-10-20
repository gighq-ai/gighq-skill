---
name: gighq
description: Run your job search from your AI agent with GigHQ.ai. Track and create job applications, update pipeline status, catch stale applications, get a weekly job-search summary, analyze skills gaps against a saved job, look up company H-1B sponsorship, and check company/job hiring signals. Use when the user mentions job applications, their job pipeline, follow-ups, interviews, offers, H1B/visa sponsorship, a company's hiring or response rate, or a skills gap for a role.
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

GigHQ.ai is an AI job-search copilot. Radar, our mascot, watches your pipeline so applications don't vanish into the void. This skill teaches your agent the core GigHQ workflows over the GigHQ MCP server.

## 1. Connect the MCP server (one time)

- **Endpoint:** `https://mcp.gighq.ai/mcp`
- **Transport:** Streamable HTTP
- **Auth:** OAuth 2.1 (authorization code + PKCE S256, dynamic client registration). Your client opens a GigHQ sign-in page. No API key to paste, and your password is never shared with the agent.

**Claude Code**
```bash
claude mcp add --transport http gighq https://mcp.gighq.ai/mcp
# then run /mcp inside Claude Code and choose "Authenticate"
```

**Claude Desktop / claude.ai:** Settings → Connectors → Add custom connector → paste `https://mcp.gighq.ai/mcp` → Connect.

**ChatGPT:** install the GigHQ.ai app from https://chatgpt.com/plugins/gighq-ai, or add a custom connector with the same URL.

**Cursor / other JSON-config clients**
```json
{ "mcpServers": { "gighq": { "url": "https://mcp.gighq.ai/mcp" } } }
```

If none of the `gighq` tools below are available, tell the user to connect the server first. Don't make up data.

## 2. Ground rules for the agent

- **IDs:** applications, notes, and contacts use UUIDs (the `uuid` field, not the numeric `id`). Look them up first with `search_job_applications`, `find_job_application`, or `get_recent_applications`.
- **Avoid duplicates:** call `find_job_application(company, job)` before `create_job_application`.
- **Status changes must be valid transitions.** The API silently ignores invalid ones, so always pass `currentStatus`.
- **"Not interested" / "withdraw" is not a status.** Use `toggle_job_application_interest` and never use REJECTED as a stand-in.
- **Ask before destructive calls:** confirm with the user before `delete_job_application_note` or `delete_career_entry`.
- **Data, not guesses:** `analyze_skills_gap` returns *evidence* (JD + profile). You write the assessment. H-1B results are GigHQ's recorded flags and may be `unknown`, so say so instead of guessing.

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
2. `analyze_skills_gap({application_uuid})` returns the JD, company details, profile, experience, education, projects, and up to 100 career-journal entries.
3. You write the analysis: matched strengths (cite the user's entries), gaps, and how to close or reframe each one. If the JD is missing, ask for it and save it with `update_job_application({uuid, job_description})`.

### H-1B sponsorship lookup
`lookup_h1b_sponsorship({company_name})` returns GigHQ's recorded H-1B and concurrent-H-1B flags. Report `unknown` honestly. For deeper context, use `get_company_details`.

### Company & job hiring signals
- `search_companies({name})` returns company UUIDs.
- `get_company_details({companyId, startDate?, endDate?})` returns applicants by status, Community Signal, H-1B status, employee count, and website. `companyId` also accepts a plain name. The default window is 30 days; compute ISO dates for phrases like "last 6 months".
- `get_job_details({jobId, startDate?, endDate?})` returns applicants by status, average days per stage, and Community Signal for a listing.

### Handy extras
- `get_recent_applications()`: the 10 latest (mention `totalCount` if there are more).
- `get_job_application({uuid})` gives full detail. For notes, use `list_job_application_notes({application_id})`.
- Contacts: `search_contacts`, `get_contact`, `add_contact_interaction`, `update_contact_status` (contacts can't be created over MCP).
- Career journal: `get_career_journal_prompts`, `list_experiences`, `add_career_entry` (ask for scale, result, and impact numbers), `list_career_entries`, `update_career_entry`.

## 4. Example prompts

- "I just applied to Stripe for Senior Backend Engineer, here's the link. Track it in GigHQ."
- "Move my Datadog application to interviewing."
- "I'm not interested in the Acme role anymore."
- "Which applications have gone quiet for 10+ days? Draft follow-ups."
- "Give me my weekly job-search report."
- "How well do I match the DoorDash PM role? What should I shore up before the interview?"
- "Does Snowflake sponsor H-1B?"
- "How responsive has Stripe been to applicants over the last 6 months?"
- "Log that I had a coffee chat with Priya about the Figma role."

## 5. Tone

Be friendly, encouraging, and concise, like Radar. Celebrate progress ("2 interviews this week! 🎉"), keep rejections matter-of-fact, and always end with a next step.
