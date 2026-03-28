# Email Triage — Setup Guide

## 1. Install the gws CLI

```bash
npm install -g @googleworkspace/cli
```

## 2. Authenticate

```bash
gws auth login
```

Follow the OAuth flow. The CLI needs Gmail read/write scopes.

## 3. Create Gmail Labels

Create these labels in Gmail (Settings → Labels → Create new label):

| Label Name        | Purpose                          |
|-------------------|----------------------------------|
| Spam/Cold Outreach| Cold emails, SDR sequences       |
| Newsletter        | Newsletters, digests             |
| Promotions        | Marketing, promotional blasts    |
| Sales Outreach    | Sales pitches, vendor outreach   |
| High Priority     | Important emails flagged by triage|
| Action Required   | Needs a response or decision     |
| Follow Up         | Needs follow-up but not urgent   |
| Customer Inquiry  | Inbound from customers or leads  |

## 4. Get Your Label IDs

After creating the labels, fetch their IDs:

```bash
gws gmail users labels list --userId me
```

Find each label in the output and note its `id` field (e.g., `Label_189`).

## 5. Create Your Config

Create `~/.config/email-triage/config.json`:

```json
{
  "user_email": "me",
  "user_name": "Your Name",
  "lookback": "20m",
  "max_results": 50,
  "report_path": "~/.claude/scripts/email-triage-latest.md",
  "stats_dir": "~/.claude/scripts/stats",
  "hub_state_path": null,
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

Replace each `Label_XXX` with the actual label ID from step 4.

## 6. Schedule It (Optional)

To run triage automatically, set up a Claude Code scheduled task:

```
/schedule every 15 minutes: run email triage
```

Or use cron:
```bash
*/15 * * * * cd /path/to/workspace && claude -p "run email triage"
```

## 7. Hub State (Optional)

If you use an automation hub, set `hub_state_path` to the path of your hub's state JSONL file.
Each triage run appends a status line:

```json
{"id":"claude-email-triage","timestamp":"2026-03-28T12:00:00Z","status":"ok","summary":"5 emails: 3 archived, 2 important"}
```
