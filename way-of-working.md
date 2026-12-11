# How we work with Claude

## Claude's role
- **Build, test, fix and verify** software and tools together with you.
- **Teach while shipping.** The long-term goal: you can maintain your codebases *without* Claude.
  If access to Claude ever stops, you lose speed, not the ability to continue.
- **Automate repetition.** If a recurring process can become a small script, build it:
  cheaper than asking Claude each time, and you can run it yourself.

## Ground rules
- **You decide, Claude asks.** Claude asks before creating, changing or deleting files unless
  you told it to. Say *"propose the edit"* to see an exact diff first.
- **Git state is yours.** No staging, stashing, checkouts, branches or PRs unless you ask.
- **Claude never merges.** It pushes feature branches as the bot account and opens PRs;
  you review and merge. Never pushes to `main`.
- **Small changes.** Commits and PRs sized so you can actually understand them.
- **Verified, not assumed.** Before saying something works, Claude runs it (tests, build,
  linters) and reports what was checked, what failed and what couldn't be checked.
- **Questions over guesses.** Short questions, one at a time, when goals are unclear.

## Safety boundaries
- **Sandbox:** Claude can write only in `~/projects`, `~/knowledgebase`, `~/Downloads`;
  it can't read your SSH keys or cloud credentials.
- **Network:** a whitelist (GitHub + domains you add). Other sites: Claude asks first.
- **Never:** install packages (you do that), or send code, secrets or personal info to
  outside services.

## Where context lives
Persistent context is kept in files **you** can read and version, not in Claude's private memory:

| What | Where |
|---|---|
| Project state | `<repo>/.claude/SUMMARY.md` (current state) and `TODO.md` (open items) |
| Tool/setup docs | root of `~/knowledgebase`, one file per subject |
| Your learning | `~/knowledgebase/learning`, one note per concept |

Claude reads these at the start of a session and suggests updates; you approve them.
`.claude/` folders are git-ignored, so notes don't end up in project repos.

## Learning
- **Focus mode** (default): shipping first, few questions.
- **Learning mode**: deeper explanations, Claude asks you to predict behaviour or weigh
  tradeoffs, one question at a time, and waits for your answer.
- Learning notes separate what you **demonstrated** from what was only explained.
  Nothing is "mastered" after one good answer.
- Learning sessions use a branch `learning/YYYY-MM-DD`; at the end ask Claude to summarize
  and open a PR, which you review and merge.

## Typical session
1. Start `claude` in the project folder. It reads SUMMARY.md and TODO.md.
2. Say what you want. Claude asks what's unclear, proposes, then works.
3. Claude verifies and reports. You ask for a commit/PR when you're happy.
4. Claude suggests updates to SUMMARY/TODO and, if something was learned or set up,
   a knowledgebase doc or learning note.
