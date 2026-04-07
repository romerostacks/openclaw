---
title: "Config: Legal Email Automation"
summary: "openclaw.json template for the legal email automation use case"
read_when:
  - Configuring the legal email automation pipeline
---

# Configuration template

Copy this to `~/.openclaw/openclaw.json`. If you already have a config, merge the relevant sections.

Replace `legal@yourfirm.com` with your Gmail address and update `to` in the mapping with your preferred delivery channel.

```json5
{
  identity: {
    name: "Legal Assistant",
    theme: "professional legal process automation",
    emoji: "⚖️",
  },

  hooks: {
    enabled: true,
    token: { env: "OPENCLAW_HOOK_TOKEN" },
    path: "/hooks",
    presets: ["gmail"],

    mappings: [
      {
        id: "legal-email-intake",
        match: { source: "gmail" },
        action: "agent",
        agentId: "email-extractor",
        wakeMode: "now",
        name: "Legal Email Intake",
        // One session per email — threads never share context
        sessionKey: "legal:extract:{{messages[0].id}}",
        messageTemplate: "NEW EMAIL\n\nEmail ID: {{messages[0].id}}\nThread ID: {{messages[0].threadId}}\nFrom: {{messages[0].from}}\nSubject: {{messages[0].subject}}\nDate: {{messages[0].date}}\n\n---BODY---\n{{messages[0].body}}\n---END BODY---\n\nExtract parameters and save to:\n~/.openclaw/legal/emails/{{messages[0].id}}.json\nThen spawn the email-action agent to process this record.",
        deliver: true,
        channel: "slack", // change to your preferred channel
        to: "#legal-inbox", // change to your target
        thinking: "low",
        timeoutSeconds: 300,
      },
    ],

    gmail: {
      account: "legal@yourfirm.com", // replace with your Gmail address
      label: "INBOX",
      includeBody: true,
      maxBytes: 50000,
    },
  },

  agents: {
    defaults: {
      workspace: "~/.openclaw/agents/default",
      userTimezone: "America/New_York",
      model: {
        primary: "anthropic/claude-sonnet-4-6",
        fallbacks: ["anthropic/claude-opus-4-6"],
      },
      thinkingDefault: "low",
      timeoutSeconds: 600,
    },

    list: [
      {
        id: "email-extractor",
        workspace: "~/.openclaw/agents/email-extractor",
        model: { primary: "anthropic/claude-sonnet-4-6" },
        identity: { name: "Email Extractor", emoji: "📧" },
        thinkingDefault: "low",
        // Only needs to write JSON records and spawn the action agent
        tools: {
          profile: "minimal",
          alsoAllow: ["write", "read", "sessions_spawn"],
        },
      },
      {
        id: "email-action",
        workspace: "~/.openclaw/agents/email-action",
        model: { primary: "anthropic/claude-opus-4-6" },
        identity: { name: "Legal Action Bot", emoji: "⚖️" },
        thinkingDefault: "medium",
        // Reads documents and email records, writes drafts, schedules cron reminders.
        // exec is included so the agent can browse ~/legal-documents/ folders
        // (ls, find, grep) when an email doesn't reference a specific file.
        // No browser or message tool — all responses are saved as drafts, never sent.
        tools: {
          profile: "minimal",
          alsoAllow: ["read", "write", "edit", "exec", "cron", "sessions_spawn"],
        },
      },
    ],
  },

  cron: {
    enabled: true,
    store: "~/.openclaw/cron/cron.json",
    maxConcurrentRuns: 2,
    sessionRetention: "24h",
    jobs: [
      {
        id: "daily-deadline-review",
        name: "Daily Deadline Review",
        enabled: true,
        schedule: { kind: "cron", expr: "0 8 * * 1-5", tz: "America/New_York" },
        payload: {
          kind: "agentTurn",
          message: "Review all pending emails in ~/.openclaw/legal/emails/ that have deadlines in the next 7 days. Summarize urgent items and check for any missed deadlines.",
        },
        sessionTarget: "session:daily-review",
        agentId: "email-action",
        delivery: { mode: "announce", channel: "last" },
      },
      {
        id: "weekly-pattern-analysis",
        name: "Weekly Pattern Analysis",
        enabled: true,
        schedule: { kind: "cron", expr: "0 9 * * 1", tz: "America/New_York" },
        payload: {
          kind: "agentTurn",
          message: "Analyze the pattern history in ~/.openclaw/legal/patterns/history.jsonl. Identify successful action patterns and areas where human intervention was frequently needed. Suggest process improvements.",
        },
        sessionTarget: "session:weekly-analysis",
        agentId: "email-action",
        delivery: { mode: "announce", channel: "last" },
      },
    ],
  },

  gateway: {
    mode: "local",
    port: 18789,
    bind: "loopback",
  },

  // Global tool policy — exec is short-lived (ls/find/grep only)
  tools: {
    allow: ["read", "write", "edit", "apply_patch", "exec", "process"],
    exec: {
      timeoutSec: 30,
    },
  },

  session: {
    scope: "per-sender",
    store: "~/.openclaw/agents/default/sessions/sessions.json",
  },
}
```
