# Getting Started

A five-minute tour. Griffin Hub has six pages in the left sidebar.

| Page | What it is | Read more |
|---|---|---|
| **Dashboard** | Live system stats and the state of the companion tools | Dashboard |
| **Griffin Play** | Sub-tabs **Griffin Play** (per-game fixes) and **Game Tweaks** (Windows launchers via Proton) | Griffin Play, Game Tweaks |
| **System Tune** | Kernel Autotune, Process Sentry, Steam wrappers, live tuning, one-time setup | System Tune |
| **Hardware Hub** | CPU governor, GPU drivers, controllers, WiFi | Hardware Hub |
| **Plugins** | Community plugins and the distro modules | Plugins, Distro Modules |
| **Settings** | Cache, notifications, plugin sandbox, store | Settings |

## Suggested first session

1. **Check the Dashboard.** CPU and RAM should be live. "not available" next to GPU just means no supported GPU sensor was found.
2. **Plugins → Distro Modules.** Confirm Griffin Hub picked the right module for your distribution (it shows "✓ ACTIVE"). Everything that installs software depends on it. See Distro Modules.
3. **System Tune → Setup.** One-time permissions: controller (udev) rules, a PolicyKit rule so Griffin Hub's services can be restarted without a password, and the `gamemode` group. Each step shows what it will write. See System Setup.
4. **System Tune → ProcessSentry** → install it, then start it. See Process Sentry.
5. **System Tune → Live Tuning** → press **Install Kernel Autotune** when you want tuning to persist across reboots. After installing, the *Kernel Autotune* tab replaces *Live Tuning*. See Kernel Autotune and Live Tuning.
6. **Hardware Hub → GPU / Controllers / WiFi.** Rows show what your system actually needs; "Not available" rows explain what your distro does not provide and what to use instead.
7. **Griffin Play.** Search a game, press **Make it work**. Use **Preview changes** first to see exactly what will change. For a Windows game that has its own launcher EXE, use the **Game Tweaks** sub-tab.

## What asks for administrator rights
Only buttons that must change the system: installing drivers/packages, installing services, writing system rules. You always get a PolicyKit prompt. Everything else (Dashboard, Game Tweaks, most of Griffin Play) runs as your normal user.

## Is it reversible?
* Steam launcher wrapper → **Restore Original**.
* Steam `config.vdf` edits by Game Tweaks → backups next to the file (`*.griffin-orig`, `*.griffin.bak`).
* Griffin Play writes → backups you can restore from the app.
* Kernel Autotune → `kernel-autotune uninstall` or **Reset** in its tab.
* Driver installs → the GPU rows have **Uninstall**; the hardware swap is a one-way convenience, so read its note first.

## Where to get help
[Troubleshooting](Troubleshooting) · [FAQ](FAQ) · [Known Issues](Known-Issues).