# Onboarding: working with Claude Code

> **Supported platforms: Linux, and Windows via WSL2 only.**
> Claude Code runs inside a sandbox that only exists on Linux (and macOS). On Windows, Claude Code
> runs inside WSL2 (Ubuntu), which gives it the same sandbox. Native Windows is not supported here:
> without the sandbox, nothing technically stops Claude from reading your keys or reaching any website.

This package sets up Claude Code the way we use it: Claude works as a **separate GitHub user**
(a "bot" account) inside a **sandbox**, opens PRs that you review and merge, and keeps
**readable notes** (a personal knowledgebase) so you stay able to maintain everything yourself.

## Start here

1. Read [`way-of-working.md`](way-of-working.md): the why and the ground rules.
2. Pick your path:
   - **Linux** → [`setup-linux.md`](setup-linux.md)
   - **Windows** → [`setup-windows.md`](setup-windows.md) (installs WSL2, then continues with the Linux steps)

## What you get

| Piece | Where | Purpose |
|---|---|---|
| Your instructions to Claude | `~/.claude/CLAUDE.md` | Role, rules, workflow (template: `templates/CLAUDE.md`) |
| Claude's settings | `~/.claude/settings.json` | Bot git identity, sandbox, allowed folders and domains (template: `templates/settings.json`) |
| Bot GitHub account | github.com | Claude's commits and PRs are clearly not yours; only you merge |
| Knowledgebase | `~/knowledgebase` (private repo) | Docs on tools/setups + your learning notes (template: `templates/knowledgebase/`) |
| Project notes | `<repo>/.claude/SUMMARY.md`, `TODO.md` | Per-project state, git-ignored |

On Windows, every `~` path above is inside WSL (`/home/<user>`), not in your Windows profile.

## Placeholders

The templates contain placeholders; replace them all before use:

| Placeholder | Example |
|---|---|
| `<NAME>` | your first name, how Claude addresses you |
| `<YOU>` | your GitHub username |
| `<BOT>` | the bot's GitHub username, e.g. `<you>bot` |
| `<BOT_NOREPLY>` | the bot's noreply email, e.g. `12345678+<BOT>@users.noreply.github.com` |
| `<HOME>` | your (Linux/WSL) home folder, e.g. `/home/jane` |

Check that none are left: `grep -rn '<[A-Z_]*>' ~/.claude/CLAUDE.md ~/.claude/settings.json`

## Optional extras

Not needed for the setup above; install them when they're useful to you.

| Extra | Purpose |
|---|---|
| [`extras/gh-status`](extras/gh-status/README.md) | Status report of your GitHub orgs since the last check: releases, PRs and issues by people and bots, what's still open. Script + Claude skill. |
