# Email Triage — Singular Vault Skill #1

**Inbox zero by 9 AM. Every day.**

An open-source agentic Skill from the [Singular Vault](https://singular-innovation.com/vault) that turns Claude into an autonomous inbox operator. It reads your unread Gmail, classifies every message, archives the noise, flags what matters, and hands you a clean report — so you start your day with signal, not spam.

Part of the **Donna M.** (Chief of Staff) agent stack. Built with Hybrid Intelligence: human judgment encoded into AI execution.

> 75% reduction in time spent on email. Not months. Not quarters. Days to deploy.

---

## What It Does

Every 15 minutes (or on demand), this Skill:

1. **Scans** your inbox for unread messages
2. **Classifies** each email — is this a human who needs a response, or noise that's stealing your attention?
3. **Archives** cold outreach, newsletters, promotions, and sales spam — labeled and organized, not deleted
4. **Flags** important emails from real people — clients, partners, collaborators — with priority and action-required labels
5. **Reports** a structured triage summary with sender names, subjects, categories, and reasoning
6. **Tracks** stats over time so you can see the pattern of what's hitting your inbox

One Skill. Zero inbox anxiety.

---

## How It Thinks

The classification logic is conservative by design — **when in doubt, it keeps the email in your inbox.** Your Skill should never bury something important.

### Archived (noise)
| Category | Examples |
|----------|----------|
| Cold Outreach | SDR sequences, "I wanted to reach out...", unsolicited vendor pitches |
| Newsletters | Substack, Medium, digests, product announcements |
| Promotions | Marketing blasts, promotional emails |
| Sales Pitches | Tool demos, partnership spam, "quick question for you" |
| Automated Alerts | GitHub notifications, social media pings, app alerts (no action needed) |
| Mass Emails | BCC'd threads, large CC lists, LinkedIn/job board/webinar spam |

### Kept as Important
| Signal | Why It Stays |
|--------|-------------|
| Known contacts | Clients, partners, colleagues — real relationships |
| Direct questions | Someone needs a decision or response from you |
| Scheduling threads | Meeting requests with real people |
| Active projects | Follow-ups on work that's in motion |
| Customer inquiries | Inbound from customers or leads — revenue signal |
| 1:1 conversations | Anything that reads like a genuine human exchange |

### Safety Guardrails

Human-in-the-loop by default:

- **Never archives starred threads** — your star means "I'm watching this"
- **Never archives threads where you were the last sender** — you're waiting for a reply
- **Stops immediately on auth errors** — writes an error report instead of guessing
- **Multilingual** — handles English, Spanish, and any other language in your inbox

---

## Quick Start

### 1. Install Prerequisites

```bash
npm install -g @googleworkspace/cli
gws auth login
```

### 2. Install the Skill

```bash
claude install-skill https://github.com/jrsingular/email-triage-skill
```

### 3. Configure

Create `~/.config/email-triage/config.json` with your Gmail label IDs.

```json
{
  "user_email": "me",
  "user_name": "Your Name",
  "lookback": "20m",
  "max_results": 50,
  "report_path": "~/.claude/scripts/email-triage-latest.md",
  "stats_dir": "~/.claude/scripts/stats",
  "notify": true,
  "labels": {
    "spam_cold_outreach": "Label_XXX",
    "newsletter": "Label_XXX",
    "promotions": "Label_XXX",
    "sales_outreach": "Label_XXX",
    "high_priority": "Label_XXX",
    "action_required": "Label_XXX",
    "follow_up": "Label_XXX",
    "customer_inquiry": "Label_XXX"
  }
}
```

See [references/setup.md](references/setup.md) for the full setup guide with label creation instructions.

### 4. Run

Just tell Claude:
- *"Triage my inbox"*
- *"Check my email"*
- *"Clean up my inbox"*

Or schedule it to run autonomously every 15 minutes — inbox zero on autopilot.

---

## Report Output

Every run produces a structured markdown report:

```
# Email Triage Report — 9:15 AM

## Summary
Processed 12 emails: 9 archived, 3 flagged as important.

## What I Did
Archived 4 cold outreach emails from SaaS vendors, 3 newsletters (Substack, Morning Brew),
and 2 LinkedIn notifications. Flagged a client reply from Acme Corp as action required,
a meeting request from your designer, and a customer inquiry about pricing.

## Archived (9)
| # | Sender | Subject | Category | Reason |
...

## Important (3)
| # | Sender | Subject | Labels | Reason |
...
```

Stats are appended daily to JSONL files for trend tracking.

---

## The Singular Vault

This Skill is one of [101 pre-built AI Skills](https://singular-innovation.com/vault) from the Singular Vault — a library of agentic workflows across 17 industries with 400+ integrations.

Skills compound over time. They learn your patterns, adapt to your terminology, and get smarter every week. That's the moat your competitors can't copy.

**Want the full Donna M. agent stack?** Email Triage is just the start. The Chief of Staff agent also handles meeting action items, daily briefings, calendar coordination, and follow-up tracking. [Learn more](https://singular-innovation.com/vault).

**Need custom Skills built for your business?** [Singular Innovation](https://singular-innovation.com) deploys agentic AI frameworks in 3-5 days. Zero setup fees — you only pay for the Skills we build, deploy, and tune.

---

## Built By

[Singular Innovation](https://singular-innovation.com) — Outcome Partners, not a dev shop.

Strategy + Engineering + Design in a single feedback loop. Powered by Hybrid Intelligence.

## License

MIT — use it, fork it, make it yours.
