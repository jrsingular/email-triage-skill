# Email Triage — Setup Guide

Get from zero to inbox zero in under 10 minutes.

## 1. Install the gws CLI

```bash
npm install -g @googleworkspace/cli
```

## 2. Authenticate with Gmail

```bash
gws auth login
```

Follow the OAuth flow. The CLI needs Gmail read/write scopes to fetch messages and apply labels.

## 3. Create Gmail Labels

Head to Gmail > Settings (gear icon) > Labels > "Create new label" and create these:

| Label Name         | What Goes Here                        |
|--------------------|---------------------------------------|
| Spam/Cold Outreach | Cold emails, SDR sequences, vendor pitches |
| Newsletter         | Substack, Medium, digests, product updates |
| Promotions         | Marketing blasts, promotional emails   |
| Sales Outreach     | Sales pitches, demo requests, partnership spam |
| High Priority      | Important emails flagged by triage     |
| Action Required    | Needs your response or a decision      |
| Follow Up          | Needs follow-up but not urgent         |
| Customer Inquiry   | Inbound from customers or leads        |

You can name these whatever you want — the Skill uses label IDs, not names.

## 4. Get Your Label IDs

```bash
gws gmail users labels list --userId me
```

Find each label you created and note its `id` (e.g., `Label_189`). Gmail auto-assigns these.

## 5. Create Your Config

```bash
mkdir -p ~/.config/email-triage
```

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

Replace each `Label_XXX` with the actual ID from step 4.

### Config Options

| Field | Default | Description |
|-------|---------|-------------|
| `user_email` | `"me"` | Gmail userId — `"me"` uses the authenticated account |
| `user_name` | `"the user"` | Your name, used in classification context |
| `lookback` | `"20m"` | How far back to scan for unread emails |
| `max_results` | `50` | Max emails to process per run |
| `report_path` | `~/.claude/scripts/email-triage-latest.md` | Where to write the triage report |
| `stats_dir` | `~/.claude/scripts/stats` | Directory for daily stats JSONL files |
| `hub_state_path` | `null` | Optional — path to automation hub state file |
| `notify` | `true` | Send desktop notification after each run |
| `labels` | `{}` | Gmail label IDs — set to `null` to skip a category |

## 6. Schedule It (Optional)

Run triage automatically with a Claude Code scheduled task:

```
/schedule every 15 minutes: run email triage
```

Or with cron:
```bash
*/15 * * * * cd /your/workspace && claude -p "run email triage"
```

The Skill is designed to run unattended. It handles inbox-zero gracefully (writes a short report and stops) and fails safely on auth errors.

## 7. Hub State Integration (Optional)

If you run an automation hub (or want to build one), set `hub_state_path` to your state file.
Each triage run appends a status line:

```json
{"id":"claude-email-triage","timestamp":"2026-03-28T12:00:00Z","status":"ok","summary":"12 emails: 9 archived, 3 important"}
```

This lets dashboards and other agents check whether triage is running healthy.

## Troubleshooting

**gws auth error:** Run `gws auth login` again. OAuth tokens expire — re-authenticate and retry.

**Labels not found:** Double-check IDs with `gws gmail users labels list --userId me`. Gmail label IDs are stable once created.

**No emails processed:** Check the `lookback` window. If you haven't received email in the last 20 minutes, the Skill correctly reports "Inbox zero" and stops.

**Notifications not showing (macOS):** Make sure "Script Editor" or "osascript" has notification permissions in System Settings > Notifications.
