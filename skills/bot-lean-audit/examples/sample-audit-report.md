# Sample Audit Report

> **Example data:** Fictional 5-bot small-business setup ("Cedar Creek Plumbing", a fictional local service business) used to illustrate the audit output format.

## Setup audited

| Bot | Role | Routines |
| --- | --- | --- |
| Front Desk | Reads the shared inbox and drafts replies | Inbox check, Overnight inbox check |
| Lead Intake | Watches the same shared inbox for new quote requests | Lead check |
| Scheduling | Tracks bookings and appointment alerts | Calendar check, Alert check |
| Reviews | Asks for and tracks customer reviews | New review check, Review request queue |
| Daily Brief | Sends summaries of the day | Morning brief, Midday brief, Evening brief, Weekly summary prep |

## 1. Scorecard

| Metric | Current | Proposed |
| --- | --- | --- |
| Active bots | 5 | 3 |
| Active routines | 11 | 4 |
| Scheduled runs/day | 64 | 6 (~90% fewer wake-ups) |
| Bloated prompts flagged | 4 | 0 |

## 2. Decision table

### Bots

| Item | Type | Action | Why | Est. Runs/Day Saved |
| --- | --- | --- | --- | --- |
| Front Desk | Bot | Keep | Becomes the single owner of the shared inbox. | 0 |
| Lead Intake | Bot | Merge | Reads the same shared inbox as Front Desk. Fold into Front Desk. | 0 |
| Scheduling | Bot | Keep | Owns bookings. No overlap. | 0 |
| Reviews | Bot | Keep | Owns review requests. No overlap. | 0 |
| Daily Brief | Bot | Merge | Its summaries repeat what the other bots already report. Fold the morning brief into Front Desk. | 0 |

### Routines

| Item | Type | Action | Why | Est. Runs/Day Saved |
| --- | --- | --- | --- | --- |
| Inbox check (Front Desk), `@every 30m`, 20/day | Routine | Slow | Most runs find no new mail. Switch to an inbox event trigger, with a morning and an afternoon catch-up. 20 → 2. | 18 |
| Overnight inbox check (Front Desk), hourly overnight, 8/day | Routine | Pause | No one reads replies overnight. The morning catch-up covers it. 8 → 0. | 8 |
| Lead check (Lead Intake), `@every 30m`, 16/day | Routine | Merge | Second poll of the same inbox. Front Desk flags quote requests when a new email arrives. 16 → 0. | 16 |
| Calendar check (Scheduling), hourly, 10/day | Routine | Slow | Switch to a calendar event trigger, plus a morning and an afternoon check. 10 → 2. | 8 |
| Alert check (Scheduling), every 3 hours, 4/day | Routine | Merge | Fold into the two daily Scheduling checks. 4 → 0. | 4 |
| New review check (Reviews), hourly, 2/day | Routine | Slow | One daily batch is enough for reviews. 2 → 1. | 1 |
| Review request queue (Reviews), twice daily, 1/day | Routine | Merge | Fold into the daily review batch. 1 → 0. | 1 |
| Morning brief (Daily Brief), daily, 1/day | Routine | Keep | One brief a day is useful. Delivered by Front Desk after the merge. 1 → 1. | 0 |
| Midday brief (Daily Brief), daily, 1/day | Routine | Pause | Repeats the morning brief. 1 → 0. | 1 |
| Evening brief (Daily Brief), daily, 1/day | Routine | Pause | Repeats the morning brief. 1 → 0. | 1 |
| Weekly summary prep (Daily Brief), daily, 0/day (runs once a week) | Routine | Merge | Fold into the Monday morning brief. | 0 |
| **Total** | | | **64 → 6 runs/day. 11 → 4 active routines.** | **58** |

### Prompts

| Item | Type | Action | Why | Est. Runs/Day Saved |
| --- | --- | --- | --- | --- |
| Front Desk prompt | Prompt | Keep | Bloated: repeats the full service list and business hours. Trim to a short summary. | 0 |
| Lead Intake prompt | Prompt | Merge | Bloated: duplicates Front Desk inbox rules. Keep one copy in Front Desk. | 0 |
| Scheduling prompt | Prompt | Keep | Bloated: loads an old price sheet on every turn. Remove it. | 0 |
| Daily Brief prompt | Prompt | Merge | Bloated: repeats reporting rules from three other bots. Keep the brief format only, in Front Desk. | 0 |
| Reviews prompt | Prompt | Keep | Short and current. No change. | 0 |

## After the plan

| Active routine | Owner | Runs/day |
| --- | --- | --- |
| Inbox catch-up (morning and afternoon, plus event trigger) | Front Desk | 2 |
| Scheduling check (morning and afternoon, plus event trigger) | Scheduling | 2 |
| Daily review batch | Reviews | 1 |
| Morning brief | Front Desk | 1 |
| **Total** | **3 bots** | **6** |

## 3. Top 3 quickest wins

1. Pause the overnight inbox check, midday brief, and evening brief. Saves 10 runs/day with no loss of coverage.
2. Merge Lead Intake into Front Desk and stop the lead check. Saves 16 runs/day and leaves one owner for the shared inbox.
3. Switch the inbox check and calendar check to event triggers with two daily catch-ups. Saves 26 runs/day.

## 4. Approval

> Which of these changes, if any, would you like applied? Nothing has been changed. I will only act on the items you name.
