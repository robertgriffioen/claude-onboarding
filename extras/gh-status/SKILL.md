---
name: gh-status
description: Status report of the GitHub orgs <ORGS>: what happened since the last check (releases, PRs and issues by people and by bots) and what is still open. Use when <NAME> asks what happened on GitHub, asks for a status update of these orgs, or for the gh-status report.
---

# gh-status

Run the report (it prints progress on stderr and the report on stdout):

```bash
GH_STATUS_STATE=~/knowledgebase/.claude/gh-status ~/.claude/skills/gh-status/gh-status \
  --personal-bots <PERSONAL_BOTS> <ORGS>
```

Keep the orgs as separate words and the personal bots as one comma-separated word, without quotes.

Add options when the request asks for them:
- a period ("this week", "since Monday"): `--since "<date>"`, plus `--dry` so the regular "last check" stays put
- just a peek, without moving the "last check": `--dry`
- every bot item and every open issue: `-v`

Then answer in this order, briefly:
1. The summary: releases, and what people, personal bots and bots did.
2. What needs <NAME>'s attention: PRs by <NAME> or <BOT> that were merged or closed, open PRs that wait
   for a review, new issues opened by people, bot PRs closed without merging.
3. If a merged or closed PR or issue appears in a `.claude/TODO.md` or `.claude/SUMMARY.md`, suggest the
   update (ask before changing the file).

Don't paste the whole report: <NAME> can run `gh-status` in a terminal.
