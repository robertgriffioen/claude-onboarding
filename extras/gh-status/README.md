# gh-status (optional)

A status report of one or more GitHub organizations: what happened since you last looked.

- 🚀 releases published
- 👤 PRs and issues by people: opened, merged (and by whom), closed, other activity
- 🧑‍💻 the same for personal bot accounts (like `<BOT>`), in their own section
- 🤖 bots (Dependabot, Renovate, GitHub Actions, ...): counts per bot, and which repos got merges
- 📂 still open: PRs from people, and counts of open issues and bot PRs per repo

It remembers when you last ran it, so the next run only shows what is new. It's a plain bash script
around `gh`, so it works without Claude. The Claude skill runs it for you and summarizes it.

## Requirements

- `gh`, logged in with an account that can see the orgs (`gh auth status`)
- `jq`
- GNU `date` (Linux and WSL have it)

## Install

From this repo's folder:

```bash
mkdir -p ~/.claude/skills/gh-status ~/.local/bin
cp extras/gh-status/gh-status extras/gh-status/SKILL.md ~/.claude/skills/gh-status/
ln -s ~/.claude/skills/gh-status/gh-status ~/.local/bin/gh-status
```

Then:

1. In `~/.claude/skills/gh-status/SKILL.md`, replace `<ORGS>` with your orgs separated by spaces
   (e.g. `my-org my-other-org`), `<PERSONAL_BOTS>` with the personal bot accounts separated by commas
   (e.g. `janebot,johnbot`), both **without quotes** (see [Arguments](#arguments)), and fill in
   `<NAME>` and `<BOT>` (see the main README). In the `description:` line, list the orgs too: that's
   plain text, there quotes don't matter.
2. For your own runs, list the orgs and personal bot accounts once:
   ```bash
   mkdir -p ~/.config/gh-status
   printf '%s\n' my-org my-other-org > ~/.config/gh-status/orgs
   printf '%s\n' janebot johnbot > ~/.config/gh-status/personal-bots
   ```

Why the script lives in the skill folder: Claude's sandbox can only read `~/.claude` in your home
folder (see `templates/settings.json`), so a script in `~/.local/bin` would be invisible to Claude.
Claude can't write to `~/.claude/skills`, so you do the install yourself.

## Use

```bash
gh-status                    # orgs from ~/.config/gh-status/orgs, since the last check
gh-status my-org             # these orgs instead
gh-status --since 2026-12-01 --dry   # a fixed period, without moving the last check
gh-status -v                 # list every bot item and open issue
```

Or ask Claude: "what happened on GitHub?" or `/gh-status`.

### Arguments

The shell splits a command into arguments at spaces; quotes make everything between them **one**
argument. gh-status expects:

- every org as its own argument: separated by spaces, no quotes
- `--personal-bots` followed by one argument: the logins separated by commas, no spaces, no quotes

```bash
# right
gh-status --personal-bots janebot,johnbot my-org my-other-org

# wrong: one "org" called "my-org my-other-org", and one login "janebotjohnbot"
gh-status --personal-bots "janebot johnbot" "my-org my-other-org"
```

The quoted orgs stop the script with `Could not resolve to an Organization with the login of
'my-org my-other-org'`. The quoted personal bots are worse: no error, but no account matches, so they
all end up under People. If the personal bots section is missing, check that argument first.

## How it works

- Per org: two GitHub searches (items updated since the last check, and everything still open) and one
  query for the latest releases of every repo. That's 3 API calls per org, however many repos it has.
- "Bot" means the GitHub account type is Bot, or the login ends in `[bot]`.
- Personal bot accounts (an ordinary user account that someone uses for their bot or AI assistant, like
  `<BOT>`) look like people to GitHub, so you list them: `--personal-bots a,b` or
  `~/.config/gh-status/personal-bots`. Their open PRs stay under "Still open", because they need a review.
- The time of the last check is kept per set of orgs in `~/.local/state/gh-status/`, or in
  `$GH_STATUS_STATE`. The skill points that to `~/knowledgebase/.claude/gh-status`, a folder Claude can
  write to, so your runs and Claude's runs each have their own "last check". The first run looks back 7 days.

## Limits

- Releases of repos beyond the first 100 of an org are skipped (it warns when that happens).
- GitHub search returns at most 1000 results per query; a very busy org over a long period can hit that.
- Archived repos are skipped for releases, but still show up in searches.
