# Setup on Linux

On Windows: do [`setup-windows.md`](setup-windows.md) first, then run every step below
**inside the WSL (Ubuntu) terminal**.

## 1. Install Claude Code
Install it as described on https://docs.claude.com (Claude Code → Quickstart) and log in with
your own Claude account. Start it once with `claude` to check that it runs.

The sandbox needs `bubblewrap` and `socat`: `sudo apt install bubblewrap socat` (Ubuntu/Debian).

## 2. Folders
```bash
mkdir -p ~/projects ~/knowledgebase ~/Downloads
```
Claude will only be allowed to write in these three folders.

## 3. Bot GitHub account
1. Create a new GitHub account for Claude (needs its own email address). Name it `<BOT>`.
2. On the bot: *Settings → Emails → Keep my email addresses private*. Note the
   `…@users.noreply.github.com` address shown there: that is `<BOT_NOREPLY>`.
   Do the same for your own account (squash merges use the PR author's account email).
3. Invite the bot as a **collaborator with write access** on the repos it should work on
   (or add it to the organisation/team). Write access is needed to push branches;
   it never needs admin.

## 4. Log `gh` in as the bot
Install the GitHub CLI (`gh`, see https://cli.github.com), then in **your own terminal**
(not inside Claude):
```bash
gh auth login        # GitHub.com → HTTPS → log in as <BOT> (browser or token)
gh auth status       # must show only <BOT>
```
`gh` must stay logged in as the bot only: Claude pushes over HTTPS with gh's token.

## 5. Your own git identity (SSH)
Your own git uses SSH with your own key, so you and Claude never share credentials:
```bash
ssh-keygen -t ed25519 -f ~/.ssh/gh_<YOU>_ed25519        # use a passphrase
# add the .pub key to YOUR GitHub account: Settings → SSH and GPG keys
git config --global user.name  "<YOU>"
git config --global user.email "<your noreply address>"
git config --global url."git@github.com:".insteadOf "https://github.com/"
```
`~/.ssh/config`:
```
Host github.com
  IdentityFile ~/.ssh/gh_<YOU>_ed25519
  IdentitiesOnly yes
```
Repos are cloned with HTTPS URLs; your git rewrites them to SSH, Claude's doesn't.

## 6. Claude's settings
Copy `templates/settings.json` to `~/.claude/settings.json` (merge by hand if you already have one)
and fill in the placeholders. Key parts:
- `env`: the bot's author/committer identity, `GIT_CONFIG_GLOBAL=/dev/null` (Claude ignores your
  `~/.gitconfig`), the `gh` credential helper and `push.default=current`.
- `sandbox`: on, and Claude refuses to start without it. Reads in `~` are denied except what's
  listed; your SSH key is explicitly denied. `/mnt` is denied too: on WSL that is where the
  Windows drives are (see `setup-windows.md`). Network only to the listed domains.
- Add a domain to `allowedDomains` only when you decide Claude needs it.

## 7. Instructions: CLAUDE.md
Copy `templates/CLAUDE.md` to `~/.claude/CLAUDE.md` and fill in the placeholders.
Read it through: it is *your* contract with Claude, change whatever doesn't fit you.

## 8. Knowledgebase repo
1. Create a **private** repo `knowledgebase` on your own account; add the bot as collaborator.
2. Repo settings: *General → Pull Requests*: allow squash merging with
   "Default to PR title and description"; enable *Automatically delete head branches*.
3. Seed it (from this onboarding repo's folder):
   ```bash
   mkdir -p ~/knowledgebase/.claude
   cp -r templates/knowledgebase/README.md templates/knowledgebase/.gitignore \
         templates/knowledgebase/learning ~/knowledgebase/
   cp templates/knowledgebase/.claude.template/SUMMARY.md.template ~/knowledgebase/.claude/SUMMARY.md
   cp templates/knowledgebase/.claude.template/TODO.md.template ~/knowledgebase/.claude/TODO.md
   cd ~/knowledgebase && git init -b main
   git remote add origin https://github.com/<YOU>/knowledgebase.git
   git add README.md learning/README.md .gitignore
   git commit -m "Initial knowledgebase structure" && git push -u origin main
   ```
   The `.template` suffixes only mark the files as templates in this repo: in the knowledgebase
   they become `.claude/SUMMARY.md` and `.claude/TODO.md`. That `.claude/` stays local: it is
   git-ignored. Replace the placeholders in all copied files.

## 9. Sandbox on Ubuntu (only if Claude quits at startup)
Ubuntu 24.04+ restricts unprivileged user namespaces, which the sandbox (bubblewrap) needs.
Symptom: `claude` exits right after starting; `claude --debug-file /tmp/c.log` shows
`loopback: Failed RTM_NEWADDR`. Fix (needs sudo), file `/etc/apparmor.d/bwrap`:
```
abi <abi/4.0>,
include <tunables/global>

profile bwrap /usr/bin/bwrap flags=(unconfined) {
  userns,
  include if exists <local/bwrap>
}
```
```bash
sudo apparmor_parser -r /etc/apparmor.d/bwrap
```
An OS upgrade may remove it; check this first if it happens again.

## Verify
In `~/projects`, start `claude` and ask it to run:
```bash
git var GIT_AUTHOR_IDENT     # <BOT> <BOT_NOREPLY> ...
gh auth status               # only <BOT>
cat ~/.ssh/gh_<YOU>_ed25519  # must FAIL (denied by the sandbox)
```
Then in your own terminal, `git var GIT_AUTHOR_IDENT` in a repo must show **you**.

Finally ask Claude: *"Summarize your role on this machine and how we work together."*
The answer should match `way-of-working.md`.

## Pitfalls
- **`gh` logged in as yourself:** Claude's pushes then go out under your name. Keep it on the bot.
- **SSH key named `id_ed25519`:** SSH tries default names automatically; give keys explicit names
  and use `IdentitiesOnly yes`.
- **Claude can't write `.git/config`:** on purpose (it can hold settings that run programs).
  Repo config changes are yours to make.
- **Odd empty files like `.mcp.json` or `.claude/settings.json` in `git status`:** sandbox
  placeholders while a command runs. Never commit them.
- **Branch protection on private repos** needs a paid GitHub plan; until then, the
  "never push to main" rule lives only in CLAUDE.md.
