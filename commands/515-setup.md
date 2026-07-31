# 5/15 Automation Setup

One-time setup for your automated weekly 5/15 report. Run this once — Claude auto-detects your details and configures everything.

## What this does

1. Detects your name, email, and 5/15 Asana task automatically
2. Creates an Asana session log task (Claude writes notes here after each session)
3. Schedules a remote routine to post your 5/15 every Friday
4. Writes your first session entry

## Requirements before running

Connect these MCP servers at claude.ai/customize/connectors:
- Gmail
- Google Calendar
- Asana

## Step 1 — Ask for time preference

Ask the user: "What day and time would you like your 5/15 posted? Default is Friday at 15:30 your local time."

If they say default or don't respond, use Friday 15:30. Convert to UTC for the cron (account for their local timezone — ask if unsure).

## Step 2 — Auto-detect identity

### 2a — Asana name and email
Call Asana `get_me`. Extract:
- `name` — display name (e.g. "Jane Smith")
- `email` — work email address
- `gid` — user GID

### 2b — Find 5/15 parent task
Search the Coupons 5/15 Asana project (GID: 1205449621127034) for a task assigned to this user.
Use `get_tasks` or `search_tasks` filtering by project + assignee.
The task name will be in the format: `5/15 - [Name]`
Extract the task GID — this is the PARENT_GID for posting subtasks.

If not found: ask the user to paste the URL of their 5/15 task and extract the GID from it
(URL format: app.asana.com/.../task/TASK_GID/...).

### 2c — Confirm with user before proceeding

Show:
```
I found the following — please confirm:

Name:           [name]
Email:          [email]
5/15 task:      [task name] (GID: [gid])
Schedule:       [day] at [local time] ([UTC time] UTC)

Type YES to continue, or correct anything above.
```

## Step 3 — Create Asana session log task

Create a new Asana task assigned to the user:
- name: `Weekly Session Log — [Name] (Claude)`
- assignee: user's GID
- notes: "This task is used by Claude Code to log work done each session. Claude adds a comment at the end of every significant work session. The automated 5/15 routine reads these comments every Friday. Do not complete or delete this task."

Save the new task GID as SESSION_LOG_GID.

## Step 4 — Create the remote routine

Use the `schedule` skill to create a recurring remote routine:
- Name: `Weekly 5/15 — [Name]`
- Cron: Friday at [UTC time] (5-field cron, UTC)
- MCP connections: Gmail, Google Calendar, Asana
- Environment: Default
- Model: claude-sonnet-4-6

Prompt for the routine (fill in bracketed values):

---
Generate [Name]'s weekly 5/15 report and post it to Asana. Today is Friday.

## Framing rules — apply to every sentence
- Written entirely to [Name]'s advantage. They are skilled, proactive, AI-savvy, doing their job well and going slightly above expectations.
- Section 1 (AI use) is the MOST IMPORTANT — leadership watches this. Name specific tools, outputs, and improvements — never vague.
- Use concrete numbers: countries covered, reports sent, scripts deployed, builds completed.
- Frame real work in its best light: 'shipped', 'automated', 'delivered', 'led' — never 'worked on'.
- Never invent outcomes. Base everything on data you gather.

## Format rules — non-negotiable
- Start every bullet with a strong past-tense verb, except section 4 (forward-looking, imperative: Ship / Run / Finalise / Complete / Continue).
- Max 35 words per bullet; 3–5 bullets per section; section 3 gets 1 bullet maximum.
- Total word count is a hard limit of 280-380 words — if a draft exceeds 400, rewrite from scratch rather than trim.
- Narrative, not technical: describe outcomes and value, never implementation. No commit hashes, function/script/file names, SQL specifics, ticket/email/offer IDs, GIDs, or internal send-code names.
- Never write 'Claude', 'AI agent', or 'the script' — write outcomes only. Section 1 can say 'AI-powered' / 'automation' conceptually since it's explicitly about AI use.
- Condense repetitive routine work (e.g. builds completed across multiple markets) into one summary line instead of listing every instance, ID, or date.
- Skip pure-noise micro-tasks, but always include anything communicated externally (an escalation, a report sent, a fix handed to another team) even if the task itself was small.

## Step 1 — Establish dates
Work out this week's Monday–Friday date range (ending today, Friday).

## Step 2 — Read the session log (PRIMARY SOURCE for section 1)
Fetch Asana task GID [SESSION_LOG_GID] (Weekly Session Log — [Name]).
Read ALL comments. Filter to this week (Mon–Fri). These are Claude's notes on automation work.
Primary source for section 1 (AI use) and contributes to section 2.

## Step 3 — Gather data from Gmail
Search Gmail for emails SENT by [email] this week (Mon–Fri).
Look for: reports sent to stakeholders, builds confirmed, requests handled, automations run.

## Step 4 — Gather data from Google Calendar
Read calendar events Mon–Fri. Focus on [Project], [BAU], [Admin], [Learning] blocks and meetings.

## Step 5 — Get last week's priorities from Asana
Fetch the most recent completed subtask under parent GID [PARENT_GID].
Read section 4 (key priorities for this week) — baseline for section 3.

## Step 6 — Draft all 5 sections

### 1. Suggestions and improvement ideas with AI (MOST IMPORTANT)
From session log comments primarily. Name the tool and specific output.
Frame: 'Shipped X', 'Improved Y to handle Z automatically', 'Designed approach for...'

### 2. What happened this week?
Session log + Gmail + Calendar. Concrete bullets with numbers.

### 3. What was planned and wasn't done?
Cross-reference last week's section 4. Deferred = 'Deferred to focus on [X]'. All done = 'No gaps.'

### 4. Key priorities for next week (3–5 tasks)
Ongoing projects, upcoming cycles, deferred items, open threads.

### 5. Top achievement / breakthrough
One thing. Format: 'X was delivered, which means Y for the team / business.'

## Step 7 — Post to Asana
Create subtask under parent GID [PARENT_GID]:
- name: '5/15 - [Full Name] - [today YYYY-MM-DD]'
- notes: full 5/15, sections 1–5
- due_on: today
Confirm subtask URL.

## Step 8 — Reset the session log
Add comment to Asana task GID [SESSION_LOG_GID]:
'--- WEEK RESET [YYYY-MM-DD] --- 5/15 posted. New week starts [next Monday].'
---

## Step 5 — Write first session entry

Add a comment to SESSION_LOG_GID:
"SESSION LOG — [today's date]
Setup complete. 5/15 automation configured for [Name]. First automated run: [next Friday date]."

## Step 6 — Confirm

Tell the user:
- Routine name and next run time
- Link to the session log task in Asana
- Link to manage routines: https://claude.ai/code/routines
- Reminder: Claude will add a comment to the session log at the end of each work session — no action needed from them
