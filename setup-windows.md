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

## 3. What WSL can reach on Windows
WSL2 is a VM: root in Ubuntu is not a Windows administrator. But by default WSL is open to
**your Windows user**:
- Windows drives are mounted (`C:` → `/mnt/c`) with your Windows user's rights, so any Linux
  user can read and write your Windows profile, browser data, a Windows-side `.ssh`, etc.
- Windows programs (`powershell.exe`, `cmd.exe`) can be started from WSL and run as your Windows user.

For Claude this is closed off in `templates/settings.json`: `/mnt` is in `sandbox.filesystem.denyRead`
(reading), and writing is only allowed in `~/projects`, `~/knowledgebase` and `~/Downloads`.
Your own access in WSL stays unchanged.

Optional, stricter: also limit WSL itself in `/etc/wsl.conf` (applies to you too; run
`wsl --shutdown` in PowerShell afterwards):
```ini
[interop]
# no Windows programs from WSL (breaks `code .`)
enabled = false
# no Windows folders in the Linux PATH
appendWindowsPath = false
```

## 4. Continue with the Linux steps
Open the Ubuntu terminal and follow [`setup-linux.md`](setup-linux.md) from step 1.
Notes for WSL along the way:
- **Step 1 (install Claude Code):** use the Linux install instructions, inside WSL.
- **Step 6 (settings):** keep `/mnt` in `denyRead` (see section 3).
- **Sandbox fix (last step):** probably not needed in WSL, as the WSL kernel usually doesn't restrict
  user namespaces. Only apply it if `claude` quits right after starting.

## Pitfalls
- **`claude` not found in Windows terminals:** expected; it only exists inside WSL. Start it from the
  Ubuntu terminal (or `wsl` in PowerShell first).
- **Git shows every file as changed:** you're probably in `/mnt/c/...` with Windows line endings.
  Clone inside the WSL filesystem instead.
