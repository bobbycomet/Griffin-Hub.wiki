# Troubleshooting

Start by running Griffin Hub from a terminal (`griffinhub`, or `./GriffinHub-*.AppImage`) so errors are visible. The log file is `~/.local/share/griffinhub/logs/griffinhub.log` (rotating: 1 MB, 3 backups). Game Tweaks writes its own log under `~/.local/share/griffin-game-tweaks/logs/`.

## It won't start

| Symptom | Cause / fix |
|---|---|
| `Could not load the Qt platform plugin "xcb"` (not the AppImage) | Qt 6.5+ needs `libxcb-cursor0` (Debian/Ubuntu) / `xcb-util-cursor` (Fedora, Arch). The AppImage bundles it. |
| AppImage: `dlopen(): error loading libfuse.so.2` | Install `libfuse2`, or run with `--appimage-extract-and-run`. |
| AppImage: `version GLIBC_2.34 not found` | Your system is older than the AppImage supports. Use the `.deb`/`.rpm`/PKGBUILD with your distro's PyQt6. |
| `ModuleNotFoundError: No module named 'PyQt6'` | Install `python3-pyqt6` (or `pip install PyQt6`). |
| Nothing happens when you press an admin button | No PolicyKit agent is running in your session. Start one (for example `polkit-gnome-authentication-agent-1`, `lxqt-policykit-agent`, or the one from your desktop). |

## Griffin Play → Game Tweaks tab says it could not load
Install the Python `requests` module (`python3-requests` / `python-requests`) and restart. The message names the missing module.

## "Not available" rows
That is intentional: your distribution does not package that option. The row says why and what to use instead — see [Supported Distros](Supported-Distros#why-a-). If *every* row is unavailable, check **Plugins → Distro Modules**: you may have the "Generic" module active (unknown distro) or have switched your distro's module off.

## An install failed
* The status line shows the last error line; **hover it** for the full output.
* Installs and DKMS builds can take several minutes; the limit is 30 minutes.
* "none of these package sets is available" → the package isn't in your enabled repositories. Debian needs the `contrib`, `non-free` and `non-free-firmware` components for NVIDIA/Broadcom firmware; Fedora needs RPM Fusion; openSUSE NVIDIA needs NVIDIA's repo (the module adds it); on Arch, 404 errors mean your package database is stale — run `pacman -Syu` (Arch does not support partial upgrades).

## A driver installed but doesn't work
1. **Reboot.** Kernel modules and initramfs changes need it.
2. **Secure Boot.** `mokutil --sb-state`. If enabled, an out-of-tree module must be signed. The install output prints the steps (Fedora: `mokutil --import /etc/pki/akmods/certs/public_key.der`, then enrol on reboot). openSUSE's signed open NVIDIA driver and Ubuntu's prebuilt NVIDIA modules avoid this.
3. **Headers must match the running kernel.** `uname -r`, then `dkms status`. After a kernel update on Tumbleweed/Arch run `dkms autoinstall`.
4. **Fedora NVIDIA:** the module builds in the background — wait, or run `sudo akmods --force`, then reboot. Logs: `/var/cache/akmods/`.
5. **NVIDIA proprietary vs open:** GPUs older than Turing need the proprietary module.

## Kernel Autotune
* See what it would do without changing anything: `sudo kernel-autotune --dry-run --verbose apply`.
* See what it detected: `kernel-autotune detect`; current state: `kernel-autotune status`.
* Settings didn't stick after reboot? Check that the service is enabled (the tab's **Enable at Boot**), and that a power service isn't overriding the governor (the CPU Hub warns when power-profiles-daemon, tuned, TLP or auto-cpufreq is active).
* The **Kernel Autotune tab only exists once it is installed.** Until then you see **Live Tuning**, which has the **Install Kernel Autotune** button.

## Process Sentry isn't throttling anything
* It deliberately leaves game processes alone and respects GameMode.
* A kill switch pauses it: check whether `/etc/no-auto-throttle` exists (while it does, Sentry logs "Kill switch active -- pausing").
* It runs under the **system** `python3` and needs `python3-psutil` and `python3-yaml` installed.
* Logs: `journalctl -u resource-sentry` (systemd).

## Steam wrapper
**System Tune → Advanced · Steam Wrappers → Restore Original** removes the wrapper and restores the original Steam launcher; restart Steam afterwards. Always press **Backup Original Steam Launcher** *before* applying.

## Game Tweaks
* **"Steam is running"** — shortcuts can be overwritten while Steam runs. Fully exit Steam (Steam → Exit), run setup, start Steam again.
* The non-Steam game appears only after Steam restarts.
* A setup that fails is rolled back automatically (shortcut, prefix created in that run, registration).
* Missing DLLs after setup → **Managed Games → Repair** or re-run winetricks for that game.
* Standalone game won't start → run its launcher script from a terminal; scripts live under `~/GriffinGameTweaks/launchers/`. Launch logs: `~/.cache/griffin-game-tweaks/launch-logs/`.

## Plugins
* **"Blocked by safety scanner"** — the plugin contains code the scanner rejects (see Security Model).
* **Checksum mismatch** for a just-published plugin — the CDN may still serve the old file; wait and retry, or refresh the store.
* Plugin check/action "not in the allowlist" — non-root plugin commands may only use allowlisted programs (Plugin Development).

## Start over
Close Griffin Hub and remove `~/.local/share/griffinhub/settings.json` to reset settings. See Files and Paths.

## Game freezes when starting

Some games may freeze during startup when running through Proton. Certain Unreal Engine titles are known to encounter launch issues that can sometimes be resolved by running the game through Gamescope.

Try adding the following to the game's Steam launch options:

```bash
STEAM_COMPAT_MOUNTS=/home/USER/.steam:/home/USER/.steam/debian-installation:/mnt/sdc1:/mnt/sdc1/SteamLibrary ENABLE_GAMESCOPE_WSI=0 SteamDeck=1 gamescope -w 1920 -h 1080 -W 1600 -H 900 -b -- %command% --disable-gpu --no-sandbox --disable-gpu-sandbox
```

**Important notes:**

- Replace `/home/USER` with your actual home directory.
- The mount paths shown above were used to test mounted-drive support with Petit Planet. If your game is installed on your main drive, your mount configuration will look different. You may not need the additional mount paths at all.
- `ENABLE_GAMESCOPE_WSI=0` must appear **after the game location/mount configuration** and before the Gamescope command. The important part is that this environment variable is set before Gamescope starts.
- The resolution parameters in this example configure Gamescope to use a 1920×1080 game resolution with a 1600×900 output resolution.
- `-b` enables borderless mode.
- The `--disable-gpu`, `--no-sandbox`, and `--disable-gpu-sandbox` arguments are passed to the game. These are not universal launch arguments and may need to be adjusted for individual titles.

**Hoyoverse games:** This configuration may also work with Hoyoverse titles, provided you have a compatible Proton version and the necessary game-specific anti-cheat workarounds. Gamescope itself does not bypass anti-cheat requirements.

This is a workaround for games that experience startup freezes or compatibility issues. It is not required for every Unreal Engine game or every Proton title.

Mount support tested with petit planet.