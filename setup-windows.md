# Setup on Windows (WSL2)

Claude Code runs **inside WSL2**, never natively on Windows. WSL2 runs a real Linux kernel,
so Claude gets the same sandbox as on Linux. After the steps below you continue with
[`setup-linux.md`](setup-linux.md), and everything there happens **inside the WSL terminal**.

## 1. Install WSL2 with Ubuntu
In PowerShell **as administrator**:
```powershell
wsl --install -d Ubuntu
```
Reboot when asked, open *Ubuntu* from the Start menu and create your Linux user and password.

Check that it's WSL **2** (WSL 1 has no sandbox support):
```powershell
wsl -l -v          # VERSION column must show 2
```
If it shows 1: `wsl --set-version Ubuntu 2`.

Update Ubuntu (in the Ubuntu terminal):
```bash
sudo apt update && sudo apt upgrade -y
```

## 2. Rules for working with WSL
- **Everything Claude-related lives inside WSL:** Claude Code, git, `gh`, SSH keys, `~/projects`,
  `~/knowledgebase`. Windows versions of git or `gh` are separate programs with their own logins;
  don't use them for these repos, or you may push as the wrong account.
- **Keep files in the WSL filesystem** (`/home/<user>/...`), not under `/mnt/c/...`.
  The Windows drive is slow from WSL and its file permissions don't map cleanly.
- **Editing files from Windows:** use VS Code with the *WSL* extension (`code .` in the Ubuntu
  terminal), or open `\\wsl$\Ubuntu\home\<user>` in Explorer.
- **Browser logins** (Claude, `gh auth login`) open or print a URL; complete it in your Windows browser.

## 3. Continue with the Linux steps
Open the Ubuntu terminal and follow [`setup-linux.md`](setup-linux.md) from step 1.
Notes for WSL along the way:
- **Step 1 (install Claude Code):** use the Linux install instructions, inside WSL.
- **Sandbox fix (last step):** probably not needed in WSL, as the WSL kernel usually doesn't restrict
  user namespaces. Only apply it if `claude` quits right after starting.

## Pitfalls
- **`claude` not found in Windows terminals:** expected; it only exists inside WSL. Start it from the
  Ubuntu terminal (or `wsl` in PowerShell first).
- **Git shows every file as changed:** you're probably in `/mnt/c/...` with Windows line endings.
  Clone inside the WSL filesystem instead.
