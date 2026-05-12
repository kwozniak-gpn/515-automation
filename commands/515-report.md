# Weekly 5/15 Report — Automated

Generate and post the weekly 5/15 report to Asana. Normally runs automatically via remote routine every Friday — invoke manually if the routine missed a week or you want to run it early.

## Usage

Run `/515-report` in a Claude Code session. Claude will:
1. Read your session log from Asana
2. Pull Gmail sent items and Calendar for the week
3. Draft all 5 sections
4. Post the subtask to Asana

## Setup required first

Run `/515-setup` once to configure this for your account. The setup skill auto-detects your name, email, and Asana task — you only need to provide your preferred time.

## What the 5/15 covers

Five sections, in this order:
1. **Suggestions and improvement ideas with AI** — most important for leadership visibility
2. **What happened this week** — concrete outputs with numbers
3. **What was planned and wasn't done** — honest but constructive
4. **Key priorities for next week** — 3–5 tasks
5. **Top achievement / breakthrough** — single most impactful thing

## Framing

Written to show the team member at their best: skilled, proactive, AI-savvy. Uses real data only — no invented outcomes. Favours concrete language: "shipped", "automated", "delivered" over "worked on" or "helped with".

## Session log

Claude writes a comment to your Asana session log task at the end of each significant work session. This is the primary source for section 1 (AI use). The remote routine reads these comments every Friday before drafting.

If Claude forgets to write a session entry, you can prompt: "add a session log entry for today's work."
