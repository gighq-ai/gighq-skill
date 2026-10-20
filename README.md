# GigHQ.ai Agent Skill 📡

<p align="center"><img src="logo.png" alt="GigHQ" width="400"></p>

**Let your AI agent run your job search.** This skill connects Claude Code, Claude, ChatGPT, Cursor, OpenClaw, and other MCP clients to [GigHQ.ai](https://www.gighq.ai), a free AI job-search copilot. With it, your agent can track applications, flag stale ones, write your weekly pipeline report, find skills gaps, and check whether a company sponsors H-1B.

## What it can do
- Track a new application (with duplicate check) and move it through your pipeline
- Flag applications that have gone quiet and draft follow-ups
- Weekly job-search summary: conversion rates, longest-open apps, focus for the week
- Skills-gap analysis against a saved job description
- H-1B sponsorship lookup, plus company and job hiring signals (response rates, Community Signal)
- Notes, contacts, and career-journal entries

## Install

**1. Connect the GigHQ MCP server** (Streamable HTTP, OAuth sign-in, no API key):
```bash
claude mcp add --transport http gighq https://mcp.gighq.ai/mcp
```
Other clients: add a custom connector with `https://mcp.gighq.ai/mcp`. ChatGPT users can install the [GigHQ.ai app](https://chatgpt.com/plugins/gighq-ai).

**2. Add the skill**
```bash
# Claude Code (personal)
mkdir -p ~/.claude/skills/gighq && curl -fsSL <RAW_URL_TO_SKILL.md> -o ~/.claude/skills/gighq/SKILL.md
# OpenClaw / ClawHub
clawhub install gighq-ai/gighq
```

## Try it
> "Give me my weekly job-search report."
> "Does Datadog sponsor H-1B?"
> "Which applications have gone quiet? Draft follow-ups."

## Links
- MCP docs: https://www.gighq.ai/mcp-server/
- Sign up (free): https://app.gighq.ai
- Privacy: your GigHQ data stays scoped to your account, and the agent never sees your password.

MIT licensed.
