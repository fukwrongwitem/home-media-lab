---
tags: [homelab, windows, hyper-v, docker]
created: 2026-11-24
updated: 2026-12-07
---

# Hyper-V on/off for Docker

## Status
- Since 2026-11-24, Hyper-V is **off** by default on the media PC
- I turn it on only when I need Docker Desktop and the containers, then turn it off again
- Jellyfin runs as a native Windows service, so playback doesn't depend on Docker or Hyper-V

## How
Two small PowerShell scripts, run as admin:

```powershell
# on: Docker Desktop needs the hypervisor
bcdedit /set hypervisorlaunchtype auto

# off: plain Windows, no hypervisor
bcdedit /set hypervisorlaunchtype off
```

Either change needs a **reboot** before it takes effect.

## Ops
- Do: reboot after switching, then check Docker Desktop starts (`docker info`) before running compose
- Do: turn Hyper-V off when the containers aren't needed
- Don't: expect containers (Homarr, Unmanic, DNS profile) to be up while Hyper-V is off
- Don't: flip it right before you need the PC, since it costs a reboot either way
