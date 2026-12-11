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

## 4. Already using WSL? Create a separate account (optional)
If your WSL default user already has personal files and keys in its home folder, work with
Claude in a **new account without sudo** that can't read that home folder. The sandbox only
denies Claude's own `~/`, not other users' homes: there, normal Linux permissions are the wall.

This protects the existing home and its keys, and without sudo the account can't become root.
It does **not** shield `/mnt/c`: every Linux user reaches it with your Windows user's rights
(for Claude, the `/mnt` denyRead from section 3 covers that).

As the existing default user (it has sudo):
1. Install what needs sudo first; the new account can't do it later:
   ```bash
   sudo apt update && sudo apt install -y git gh bubblewrap socat
   ```
2. Create the account, **without** adding it to the `sudo` group:
   ```bash
   sudo adduser claudework
   ```
3. Close the existing home folder (recent Ubuntu already uses 750; older installs 755):
   ```bash
   ls -ld /home/*
   sudo chmod 750 /home/<default user>
   sudo -u claudework ls /home/<default user>   # must say: Permission denied
   ```
4. Start WSL as the new account, leaving the default user as it is: add a Windows Terminal
   profile with command line `wsl.exe -d Ubuntu -u claudework --cd ~`, or run
   `wsl -u claudework` in PowerShell.
5. Continue below as `claudework`. In step 5 of the Linux guide, create a **new** SSH key for
   your GitHub account in this account; don't copy the old one.

Alternative: a separate WSL distro just for Claude work. It has its own filesystem, so the old
home isn't reachable at all, but you maintain a second distro and install everything again.

## 5. Continue with the Linux steps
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
