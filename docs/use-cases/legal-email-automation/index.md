---
title: "Legal Email Automation"
summary: "Two-agent pipeline that extracts parameters from incoming emails and decides what action to take, with pattern-based learning over time"
read_when:
  - Setting up automated email triage for a law firm
  - Building a multi-agent email processing pipeline
  - Learning how to combine webhooks, agent workspaces, and cron jobs
---

# Legal Email Automation

This use case wires together the Gmail Pub/Sub webhook, two specialized agents, and the cron scheduler to build an automated legal email triage pipeline — with no custom code, only configuration and agent workspace files.

## How it works

```
Gmail inbox
    │
    ▼ Gmail Pub/Sub → OpenClaw webhook
    │
    ▼
email-extractor agent
  Reads the email and saves a structured JSON record to
  ~/.openclaw/legal/emails/<id>.json, then spawns email-action.
    │
    ▼
email-action agent
  Reads the JSON record, consults pattern history, browses
  ~/legal-documents/ if needed, drafts a response or flags
  for human review, and logs the outcome for future runs.
    │
    ▼
~/.openclaw/legal/patterns/history.jsonl
  Appended after every run. Future emails with similar
  parameters benefit from past decisions.
```

Both agents run in isolated sessions per email so threads never bleed into each other.

## Files in this use case

| File                                                                                    | Copy to                                              |
| --------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| [`openclaw.json`](/use-cases/legal-email-automation/openclaw-config)                    | `~/.openclaw/openclaw.json` (or merge into existing) |
| [`agents/email-extractor/AGENTS.md`](/use-cases/legal-email-automation/extractor-agent) | `~/.openclaw/agents/email-extractor/AGENTS.md`       |
| [`agents/email-action/AGENTS.md`](/use-cases/legal-email-automation/action-agent)       | `~/.openclaw/agents/email-action/AGENTS.md`          |

## Setup

### 1. Create runtime directories

```bash
mkdir -p ~/.openclaw/legal/{emails,patterns,drafts}
touch ~/.openclaw/legal/patterns/history.jsonl
mkdir -p ~/legal-documents/{contracts,cases,templates,clients}
```

### 2. Copy config and create agent workspace files

Copy the config template:

```bash
cp docs/use-cases/legal-email-automation/openclaw.json ~/.openclaw/openclaw.json
```

Create the agent workspaces and paste the `AGENTS.md` content from
[email-extractor](/use-cases/legal-email-automation/extractor-agent) and
[email-action](/use-cases/legal-email-automation/action-agent) into the
corresponding files:

```bash
mkdir -p ~/.openclaw/agents/email-extractor ~/.openclaw/agents/email-action
# Then create each AGENTS.md from the content in the docs pages above
```

Edit `~/.openclaw/openclaw.json` and replace:

- `hooks.gmail.account` — your Gmail address
- `hooks.mappings[0].to` — the channel/number to deliver responses to

### 3. Set up Gmail

```bash
openclaw webhooks gmail setup --account legal@yourfirm.com
```

See [Gmail Pub/Sub](/automation/gmail-pubsub) for the full setup guide including GCP prerequisites.

### 4. Populate your document repository

```bash
# Organize legal documents so the action agent can browse them
~/legal-documents/
├── contracts/       # MSAs, NDAs, service agreements
├── cases/           # Folders by case number, e.g. cases/2024-CV-1234/
├── templates/       # Standard response templates
└── clients/         # Per-client folders, e.g. clients/acme-corp/
```

### 5. Start the gateway

```bash
openclaw gateway run
```

### 6. Test

Send an email to the monitored inbox and watch the pipeline:

```bash
openclaw gateway logs --follow
```

Check the output:

```bash
ls ~/.openclaw/legal/emails/          # JSON records
ls ~/.openclaw/legal/drafts/          # Generated drafts
tail -5 ~/.openclaw/legal/patterns/history.jsonl | jq -s .
```

## What the agents can and cannot do

| Capability                                  | email-extractor |             email-action             |
| ------------------------------------------- | :-------------: | :----------------------------------: |
| Read email content                          |       Yes       |                  —                   |
| Write JSON records                          |       Yes       |         Yes (update status)          |
| Read local documents (`~/legal-documents/`) |        —        |                 Yes                  |
| Browse folders with `ls`/`find`/`grep`      |        —        |                 Yes                  |
| Write draft responses                       |        —        | Yes (to `~/.openclaw/legal/drafts/`) |
| Schedule cron reminders                     |        —        |                 Yes                  |
| Spawn the other agent                       |       Yes       |                  —                   |
| Send emails or messages                     |       No        |                  No                  |
| Delete or modify emails                     |       No        |                  No                  |
| Execute arbitrary shell commands            |       No        |            Read-only only            |

## Scheduled tasks

Two cron jobs are included in the config:

| Job                       | Schedule     | What it does                                               |
| ------------------------- | ------------ | ---------------------------------------------------------- |
| `daily-deadline-review`   | 8 AM Mon–Fri | Reviews pending email records with upcoming deadlines      |
| `weekly-pattern-analysis` | 9 AM Monday  | Analyzes `history.jsonl` and suggests process improvements |

See [Cron Jobs](/automation/cron-jobs) for how to add more.

## Delivery

Responses are delivered to the channel configured in `hooks.mappings[0]`. Change `channel` and `to` to route to Slack, WhatsApp, Telegram, or any other configured channel:

```json5
{
  hooks: {
    mappings: [
      {
        // ...
        channel: "slack",
        to: "#legal-inbox",
      },
    ],
  },
}
```

See [Webhooks](/automation/webhook) for the full mapping reference.

## Related

- [Gmail Pub/Sub](/automation/gmail-pubsub) — prerequisite for email ingestion
- [Webhooks](/automation/webhook) — full webhook mapping reference
- [Cron Jobs](/automation/cron-jobs) — scheduling reference
- [Agent Workspace](/concepts/agent-workspace) — how `AGENTS.md` files work
- [Tool Policies](/gateway/configuration#tools) — how `tools.profile` and `alsoAllow` work
