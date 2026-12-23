---
name: bot-lean-audit
description: Read-only audit of a team of AI bots and scheduled routines for role overlap, polling waste, and bloated context. Outputs a Keep / Slow / Merge / Pause action plan without changing anything.
---

# bot-lean-audit

Audit a set of AI bots and scheduled routines. Find overlap, wasted polling, and bloated context. Return a plan. Change nothing.

## Hard guardrail: read-only

- Never pause, delete, merge, or edit any bot, routine, schedule, or prompt during the audit.
- Do not make external API calls to change anything.
- Output the plan only.
- Wait for the owner's explicit approval before any change is made. Approval covers only the specific items the owner names.

## Inputs to gather (read-only)

Collect what the owner can share or show you. Ask for missing pieces. Do not go looking in accounts on your own.

1. **Bot roster.** Each bot's name, role, and description. Note which inbox, channel, or job each one covers.
2. **Active routines.** For each routine: which bot owns it, its schedule or trigger, estimated runs per day, and where it delivers (chat, email, channel).
3. **Prompt and context footprint.** Approximate length of each bot's instructions, rules repeated across bots, and large files loaded on every turn.

If an input is missing, say so in the report and mark the affected estimates as approximate.

## Audit rubric

Score every bot, routine, and prompt against these four checks.

### 1. Role overlap
Two or more bots cover the same inbox, channel, or job.
- Recommend a single owner, or a merge.
- Flag handoffs where one bot's output is another bot's only input.

### 2. Polling vs. event triggers
Frequent cron or interval loops (for example `@every 15m` or hourly) that exist only to check for new items.
- Recommend an event trigger (webhook, inbox trigger, calendar trigger) where the platform supports one.
- Otherwise recommend a single daily batch.

### 3. Cadence and quiet-run waste
- High-frequency routines that fire when nothing has changed.
- Scattered digests that belong in one morning brief or one weekly brief.
- Routines that run overnight or on weekends with no one reading them.

### 4. Context and prompt bloat
- Oversized system prompts.
- Standing instructions duplicated across several bots.
- Stale reference docs loaded on every turn.

## Action tags

- **Keep.** The item earns its place as it is.
- **Slow.** Keep the item, but lower its frequency or switch it to an event trigger or batch.
- **Merge.** Fold the item into another bot, routine, or prompt with a clear owner.
- **Pause.** Stop the item. It adds runs or noise without adding value.

## Output template

Produce the report in this order.

### 1. Scorecard

| Metric | Current | Proposed |
| --- | --- | --- |
| Active bots | | |
| Active routines | | |
| Scheduled runs/day | | |
| Bloated prompts flagged | | |

### 2. Decision table

| Item | Type (Bot/Routine/Prompt) | Action | Why | Est. Runs/Day Saved |
| --- | --- | --- | --- | --- |
| | | Keep / Slow / Merge / Pause | | |

Rules for the table:
- Include every bot, routine, and flagged prompt.
- For routines, "Est. Runs/Day Saved" is current runs per day minus proposed runs per day.
- For bots and prompts, put 0 unless the change removes routines, and then count those runs once, on the routine rows.
- The sum of runs saved must equal current runs per day minus proposed runs per day.

### 3. Top 3 quickest wins

List the three changes that save the most runs or noise for the least risk. One line each.

### 4. Approval prompt

Close with a plain question:

> Which of these changes, if any, would you like applied? Nothing has been changed. I will only act on the items you name.
