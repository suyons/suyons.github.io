---
title: "Windows Server Troubleshooting - Mounting a Read-Only Cloud NAS Over WireGuard, One Dead End at a Time"
date: 2026-12-24
draft: false
tags: ["wireguard", "rclone", "winfsp", "windows-server", "powershell"]
categories: ["Infrastructure"]
description: "Mounting a cloud NAS as a read-only drive on Windows Server, without touching the machine's existing VPN tunnel or web server, took five separate dead ends before the drive was visible to every session and safe to leave unattended."
showToc: true
---

A Windows Server machine needed to see files on a cloud NAS that's only reachable from inside the cloud provider's network. The files mattered, so the job wasn't just "mount it" - it was "mount it without any risk of breaking them, or the apps already running on that machine."

## Reaching the NAS without hijacking the machine

The route was a WireGuard tunnel to a cloud server that relays traffic to the NAS. The machine already ran its own WireGuard server and a web server, and the generated client config would have sent all traffic and DNS through the new tunnel. Narrowing it to just the two addresses actually needed avoided that:

```ini
# Before
DNS = 1.1.1.1
AllowedIPs = 0.0.0.0/0

# After (no DNS line)
AllowedIPs = <relay tunnel address>/32, <NAS address>/32
```

WireGuard for Windows also needs `MultipleSimultaneousTunnels` set in the registry before the app will keep two tunnels up at once. After activating the second tunnel, the default route, the existing tunnel, and the web server processes were all unchanged.

## "The drive is mapped, but Explorer can't see it"

`net use` succeeded, yet Explorer in the Remote Desktop session showed nothing. The mapping had been made under a different logon. Windows keeps mapped drives per logon session, and comparing session IDs (`query session`, plus the `SessionId` property of `explorer.exe` and the shell) explains this in about ten seconds. Mapping again from inside the actual desktop session fixed it - but it was a preview of a bigger problem later.

## Making it read-only

`net use` has no read-only switch, and the NAS had no read-only account option either. The fix was `rclone mount --read-only`, which needs WinFsp as its filesystem driver. Both came from Chocolatey:

```powershell
# Before: writable
net use K: \\<nas>\<share> /user:<user> * /persistent:yes

# After: read-only
rclone mount nas:<share> K: --read-only --network-mode --volname \\nas\readonly
```

Testing against a scratch folder first paid off twice:

- The first run reported every write attempt as "blocked" - but only because the drive didn't exist yet. A negative test means nothing until a positive one (reading a real file) also passes.
- With `--network-mode`, the auto-generated volume name contained a `?`, and every single file access failed. Setting `--volname` explicitly fixed it.

After that, reads worked, and create, modify, and rename were correctly refused as write-protected. Delete was never tested.

## A profile that swallowed the script

Running the mount script with `powershell -File` returned an empty prompt and did nothing. The Windows PowerShell profile on that machine launches PowerShell 7 and exits, so the script never actually ran inside the process that loaded it. A child `pwsh.exe` sitting under a waiting `powershell.exe` in the process tree gave it away.

```powershell
# Before
powershell -ExecutionPolicy Bypass -File mount.ps1

# After
pwsh -NoProfile -ExecutionPolicy Bypass -File mount.ps1
```

## A drive every session can see

A foreground mount dies with its window, or with a stray Ctrl+C. The first fix was a hidden scheduled task running at sign-in. That kept the drive alive and visible in Explorer - but it was still tied to one logon: a shell running in a terminal multiplexer, under a different logon than the one that triggered the task, reported that `K:` simply didn't exist. Same root cause as the Explorer problem earlier, just in a new place.

Running the mount as `SYSTEM` creates a drive every session can see, because `SYSTEM` isn't scoped to any one interactive logon. The task now starts at boot instead of at sign-in:

```powershell
# Before: tied to one user's logon
New-ScheduledTaskTrigger -AtLogOn -User $user
New-ScheduledTaskPrincipal -UserId $user -LogonType Interactive

# After: visible to every session
New-ScheduledTaskTrigger -AtStartup
New-ScheduledTaskPrincipal -UserId 'SYSTEM' -LogonType ServiceAccount -RunLevel Highest
New-ScheduledTaskSettingsSet -ExecutionTimeLimit ([TimeSpan]::Zero)   # default stops the task after 3 days
```

Moving to `SYSTEM` changes what the script is allowed to assume:

- `SYSTEM` has its own profile, so the script points `RCLONE_CONFIG` at the existing config file explicitly and writes its log to a fixed path, instead of relying on a user-specific default location.
- The VPN tunnel may not be connected yet at boot, so the script retries listing the NAS before attempting the mount, rather than mounting against a tunnel that isn't up yet.
- A script `SYSTEM` executes must not be writable by standard users. Checking its file permissions came before scheduling it, not after.

## Outcome and takeaways

The drive mounted as `SYSTEM`, and its folders listed cleanly from a separate administrator logon. A full reboot hasn't been tested yet, so boot-time ordering against the VPN tunnel is still a theory, not a confirmed result.

- "System-wide" also means every local account and service on that machine can read the files, not just the one that needed to. If that's too broad, restrict it further.
- Read-only here protects one drive letter, not the data behind it. Anyone holding the NAS credentials can still connect directly and write, and `rclone` stores that credential in a reversible form on disk. NAS-side snapshots are the actual safety net, not this mount flag.
- Before debugging a "drive not found" error on Windows, check which logon session the drive actually belongs to. It's a five-second check that would have saved two separate rounds of confusion here.
- Hand off scripts with `-NoProfile`. A profile that launches a different shell and exits will silently eat whatever you pass it.
