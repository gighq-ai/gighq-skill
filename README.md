# GigHQ.ai Agent Skill 📡

<p align="center"><img src="logo.png" alt="GigHQ" width="400"></p>

**Let your AI agent run your job search.** The [GigHQ](https://www.gighq.ai) App is a free Career Copilot for job seekers. This skill connects Claude Code, Claude, ChatGPT, Cursor, OpenClaw, and other MCP clients to the [GigHQ MCP Server](https://www.gighq.ai/mcp-server/) — the backbone and data layer for the AI tools you already use. With it, your agent can track applications, flag stale ones, write your weekly pipeline report, gather job-fit evidence, check Job Market Radar hiring signals and H-1B sponsorship, and keep your profile and Career Journal up to date.

## What it can do
- Track a new application (with duplicate check) and move it through your pipeline
- Flag applications that have gone quiet and draft follow-ups
- Weekly job-search summary: conversion rates, longest-open apps, focus for the week
- Job-fit evidence against a saved role (you write the assessment) and interview-prep context
- H-1B sponsorship lookup, plus company and job hiring signals (Job Market Radar / Community Signal)
- Notes, contacts (create, update, and link them to applications), Career Journal entries, and email drafts saved in GigHQ (the agent never sends email)
- Profile updates: work experience, education, certifications, and profile sections (volunteer, board, portfolio, projects, awards, publications, speaking, languages, or custom)
- Export a read-only, career-only backup of your profile and Career Journal before bulk edits or deletes, or to keep a copy of your career history

## Where to use GigHQ

- [GigHQ MCP Server overview](https://www.gighq.ai/mcp-server/): connect your AI assistant to your job search
- [Use GigHQ inside ChatGPT](https://www.gighq.ai/gighq-in-chatgpt/)
- [Use GigHQ inside Claude](https://www.gighq.ai/gighq-in-claude/)
- [Connect Meta Muse to GigHQ for your job search](https://www.gighq.ai/meta-muse/)
- [Connect Grok Bot to GigHQ for your job search](https://www.gighq.ai/grok-bot/)
- [Personal AI agents for job search](https://www.gighq.ai/personal-ai-agents/)

## Install

**1. Connect the GigHQ MCP server** (Streamable HTTP, OAuth sign-in, no API key):
```bash
claude mcp add --transport http gighq https://mcp.gighq.ai/mcp
```
Other clients: add a custom connector with `https://mcp.gighq.ai/mcp`. ChatGPT users can install the [GigHQ.ai app](https://chatgpt.com/plugins/plugin_asdk_app_69f4f32f6c90819189c4e591859d3ab8).

**2. Add the skill**
```bash
# Claude Code (personal)
mkdir -p ~/.claude/skills/gighq && curl -fsSL https://raw.githubusercontent.com/gighq-ai/gighq-skill/main/SKILL.md -o ~/.claude/skills/gighq/SKILL.md
# OpenClaw / ClawHub
openclaw skills install @gighq-ai/gighq
```

## Try it
> "Give me my weekly job-search report."
> "Does Datadog sponsor H-1B?"
> "Which applications have gone quiet? Draft follow-ups."
> "Help me prepare for my Stripe interview."

## Links
- Sign up (free): https://app.gighq.ai/auth/sign-up
- Privacy: your GigHQ data stays scoped to your account, and the agent never sees your password.

MIT licensed.
