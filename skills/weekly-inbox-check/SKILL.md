---
name: weekly-inbox-check
description: Use for a recurring (for example weekly) email cleanup review. Find new junk and unlabeled mail from the past few days, propose trash, archive, unsubscribe, or label actions, and wait for the owner's OK before changing anything. Draft-first.
---

# Weekly inbox check

Goal: a cheap, read-only pass over recent mail that ends in one short proposal. Do the minimum reading needed.

## Steps
1. Search only the review window (default: the last 7 days of the inbox; in Gmail-style search, `newer_than:7d in:inbox`). Use your email connector to read message metadata (sender, subject, labels, List-Unsubscribe). Never read full bodies unless a message is truly ambiguous.
2. Group results by sender. Skip any sender on the keep list or protected list given by the owner or saved settings; never propose trashing mail from real people, banks, security alerts, receipts, statements, or travel bookings.
3. Sort each remaining sender into one bucket:
   - **Trash:** obvious junk/spam with no lasting value.
   - **Archive:** low-value but worth keeping (receipts and statements always go here, under their label, never trash).
   - **Unsubscribe:** high-volume marketing the owner never opens.
   - **Label:** mail that matches an existing label but lacks it. Use exactly one label per email (the most specific).
4. If every bucket is empty, stop silently.
5. Present one short proposal to the owner: counts per bucket and the top senders in each, one line per sender. Then ask: approve all, approve some (name which), or skip.
6. Only after the owner's approval, apply the approved changes in bulk (batched label/archive/trash actions; one-click unsubscribe where available). Never send email. Report counts done.

## Keep it cheap
- Don't re-scan older mail or re-check filters that already sort mail.
- Don't explain reasoning per email; per-sender lines only.
- No research or web lookups.

## Output
```
### Inbox check: <start date> to <end date>
Trash (<n> senders): <sender> (<count>), ...
Archive (<n> senders): ...
Unsubscribe (<n> senders): ...
Label (<n> senders): <sender> -> <label>, ...
Skipped (protected): <n> senders
Approve all, approve some, or skip? Nothing has been changed.
```
