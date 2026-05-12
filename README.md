# 5/15 Automation for Claude Code

Automates your weekly 5/15 report: every Friday at your chosen time, a remote Claude agent reads your session notes, Gmail, and Google Calendar, drafts all five sections, and posts the subtask to Asana. You proof-read and edit in Asana — no writing from scratch.

## What Claude auto-detects

| Info | How |
|------|-----|
| Your name | Asana profile (`get_me`) |
| Your email | Asana profile |
| Your 5/15 parent task | Searches Coupons 5/15 project (GID 1205449621127034) for your task |

**You only need to provide:** your preferred day and time (default: Friday 15:30 local).

## Requirements

1. **Claude Code** installed (claude.ai/code)
2. These MCP connectors active at claude.ai/customize/connectors:
   - Gmail
   - Google Calendar
   - Asana

## Install

Copy the two skill files to your Claude commands folder:

```
# Mac / Linux
cp commands/515-report.md ~/.claude/commands/
cp commands/515-setup.md ~/.claude/commands/

# Windows
copy commands\515-report.md %USERPROFILE%\.claude\commands\
copy commands\515-setup.md %USERPROFILE%\.claude\commands\
```

## First-time setup

Open Claude Code and run:

```
/515-setup
```

Claude will find your Asana task, create a session log, schedule the routine, and confirm. Takes about 2 minutes.

## After setup

- **During the week:** Claude adds a comment to your Asana session log at the end of each work session automatically. No action needed.
- **Every Friday at your chosen time:** Remote agent posts the 5/15 subtask to Asana.
- **You:** Open the subtask in Asana, proof-read, add anything that happened away from Claude (meetings, decisions, ad-hoc work), mark complete.

## Manual run

If you want to run it early or the routine missed a week:

```
/515-report
```

## Managing your routine

View, pause, or delete at: https://claude.ai/code/routines

## How section 1 (AI use) gets populated

The session log is an Asana task Claude writes to after each session — it records what automations were built, improved, or used. On Friday, the remote agent reads that week's comments and turns them into section 1. This is the most important section for leadership, so the more sessions you have with Claude during the week, the stronger it gets.

If Claude doesn't write a session entry automatically, prompt: *"add a session log entry for today's work."*

## Adapting for your team

The setup skill works for any team member — it auto-detects their own Asana task and Gmail. Each person runs `/515-setup` once in their own Claude Code session. The routine runs independently per person at their chosen time.

If your team uses a different Asana project for 5/15s, update the project GID in `515-setup.md` (search for `1205449621127034`).

## Files

```
515-automation/
├── README.md
└── commands/
    ├── 515-report.md   # Weekly generation skill (invoke manually)
    └── 515-setup.md    # One-time setup skill
```
