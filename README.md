# Email Triage Skill for Claude Code

An autonomous Gmail inbox triage agent that runs as a Claude Code skill. It classifies unread emails, archives noise, flags important messages, and generates structured reports.

## What It Does

- **Fetches** unread emails from your Gmail inbox
- **Classifies** each email as archive (noise) or important (keep)
- **Labels** emails with the appropriate Gmail label
- **Archives** newsletters, cold outreach, promotions, and sales spam
- **Flags** important emails from real humans, clients, and collaborators
- **Reports** a structured markdown triage summary
- **Tracks** stats over time in JSONL format

## Quick Start

### 1. Install Prerequisites

```bash
npm install -g @googleworkspace/cli
gws auth login
```

### 2. Install the Skill

```bash
claude install-skill /path/to/email-triage-skill
```

Or install directly from GitHub:
```bash
claude install-skill https://github.com/singularagency/email-triage-skill
```

### 3. Configure

Create `~/.config/email-triage/config.json` with your Gmail label IDs. See [references/setup.md](references/setup.md) for the full setup guide.

### 4. Run

Just tell Claude:
- "Triage my inbox"
- "Check my email"
- "Clean up my inbox"

Or schedule it to run automatically every 15 minutes.

## Classification Logic

### Archived (noise)
- Cold sales outreach and SDR sequences
- Newsletters and digests
- Marketing promotions
- Automated notifications (no action required)
- LinkedIn/job board/webinar spam
- Mass CC/BCC emails

### Kept as Important
- Emails from known contacts, clients, partners
- Direct questions or action requests
- Meeting/scheduling threads
- Customer inquiries
- Any genuine 1:1 human conversation

**Conservative by default** — when in doubt, emails are kept as important.

## Safety Rules

- Never archives starred threads
- Never archives threads where you were the last sender
- Stops immediately on auth errors
- Handles English, Spanish, and other languages

## Report Output

Each run generates a markdown report with:
- Summary counts
- Qualitative description of what was triaged
- Tables of archived and important emails with reasons
- Category breakdown
- Error log

## License

MIT
