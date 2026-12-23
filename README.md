# roscoe-bot-skills

Six practical AI agent skills for small businesses and solo builders.
Each one audits, checks, or drafts, then stops and waits for the owner's review.

## Skills

| Skill | What it does | Safety mode |
| --- | --- | --- |
| [bot-lean-audit](skills/bot-lean-audit/SKILL.md) | Audits a team of AI bots and routines for overlap, polling waste, and bloated context, and returns a Keep / Slow / Merge / Pause plan. | Read-only |
| [site-review](skills/site-review/SKILL.md) | Pre-delivery checklist for websites: brand finish, honest copy, accessibility, mobile layout, and preview checks. | Read-only, preview first |
| [weekly-inbox-check](skills/weekly-inbox-check/SKILL.md) | Reviews recent email by sender and proposes trash, archive, unsubscribe, or label actions. | Draft-first |
| [margin-check](skills/margin-check/SKILL.md) | Computes contribution margin per size for print-on-demand products and flags anything under the floor. | Read-only |
| [print-file-qa](skills/print-file-qa/SKILL.md) | Checks print files for size, DPI, transparency, color, contrast, and text legibility, and returns a pass/fail table. | Read-only |
| [trademark-screen](skills/trademark-screen/SKILL.md) | Screens a slogan, product name, or brand name against trademark records and marketplace listings, returning CLEAR, CAUTION, or BLOCKED. | Read-only |

## Featured: bot-lean-audit

Multi-bot setups get noisy fast. Bots overlap, routines poll on a timer when nothing changed, and prompts grow until every turn carries extra weight. `bot-lean-audit` reviews them and returns a plan. It changes nothing.

Fictional example data from a 5-bot small-business setup:

| Metric | Before | After |
| --- | --- | --- |
| Active bots | 5 | 3 |
| Active routines | 11 | 4 |
| Scheduled runs/day | 64 | 6 (~90% fewer wake-ups) |
| Bloated prompts flagged | 4 | 0 |

See the full [sample audit report](skills/bot-lean-audit/examples/sample-audit-report.md).

## Quick Start

1. Copy any skill folder under `skills/` into your assistant's skills directory.
2. Prompt your assistant to run it, for example "Audit my bots and routines" or "Run a margin check on this product."
3. Review the report or draft before applying any change.

## Safety & License

All skills default to read-only audits or draft-first workflows. None of them auto-send, auto-publish, or make silent edits. Changes happen only after the owner approves them.

The trademark screen is not legal clearance or legal advice.

MIT license. See [LICENSE](LICENSE).

---

Built by [Roscoe Bot Co.](https://roscoebotco.vercel.app) — hands-on AI bot setup and management for small businesses.
