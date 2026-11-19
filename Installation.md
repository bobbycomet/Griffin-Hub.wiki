# Installation

Pick **one** of the formats below. All of them install the same application (version 2.0.0).

| Format | Best for | Needs |
|---|---|---|
| [AppImage](#appimage) | Any modern x86_64 distro, no install | glibc 2.34+ |
| [.deb](#deb-debian-ubuntu-mint-pop_os) | Debian, Ubuntu and derivatives | apt |
| [.rpm](#rpm-fedora-opensuse) | Fedora, openSUSE | dnf / zypper |
| [Arch PKGBUILD](#arch-linux-pkgbuild) | Arch, Manjaro, EndeavourOS, CachyOS | makepkg |
| [From source](#from-source) | Developers, other distros | Python 3.10+, PyQt6, requests |

Every format needs a **PolicyKit authentication agent** running in your session (every desktop environment has one) — Griffin Hub asks for administrator rights through it.

## Verify your download
Each release ships a `SHA256SUMS` file:
```bash
sha256sum -c SHA256SUMS
```

## AppImage
```bash
chmod +x GriffinHub-2.0.0-x86_64.AppImage
./GriffinHub-2.0.0-x86_64.AppImage
```
* Bundles its own Python, PyQt6, `requests` and the xcb libraries Qt needs, so nothing else has to be installed.
* **Minimum host glibc is 2.34** (set by Qt 6.11): Ubuntu 22.04+, Debian 12+, Fedora 35+, RHEL/Alma/Rocky 9+, openSUSE Leap 15.6+, Arch.
* No FUSE on your system? Run `./GriffinHub-2.0.0-x86_64.AppImage --appimage-extract-and-run`, or install `libfuse2`.
* For a menu entry use an AppImage integrator (for example AppImageLauncher) or the `.deb` / `.rpm`.
* The AppImage restores your original environment before launching other programs, so `pkexec`, the package managers and Process Sentry never see its bundled libraries (see Packaging Internals).

## .deb (Debian, Ubuntu, Mint, Pop!_OS)
```bash
sudo apt install ./griffinhub_2.0.0-1_all.deb
griffinhub
```
* **Depends:** `python3 (>= 3.10)`, `python3-pyqt6`, `python3-requests`, `polkitd | policykit-1`
* **Recommends:** `python3-psutil`, `python3-yaml` (Process Sentry), `dkms`, `bubblewrap`, `cabextract`
* **Suggests:** `winetricks` (Game Tweaks downloads its own verified copy; the Debian package pulls in all of Wine)

## .rpm (Fedora, openSUSE)
```bash
sudo dnf install ./griffinhub-2.0.0-1.noarch.rpm        # Fedora
sudo zypper install ./griffinhub-2.0.0-1.noarch.rpm     # openSUSE
```
Requires `python3 >= 3.10`, `python3-requests`, `polkit`, and `python3-pyqt6` (Fedora) or `python3-qt6` (openSUSE). Recommends `python3-psutil`, PyYAML, `dkms`.

> The `.rpm` is verified by inspection and extraction only; it has not been installed on a real Fedora or openSUSE system. Please report problems.

## Arch Linux (PKGBUILD)
Put `PKGBUILD` and `griffinhub-2.0.0.tar.gz` in the same folder:
```bash
makepkg -si
```
Depends on `python`, `python-pyqt6`, `python-requests`, `polkit`; optional: `dkms`, `linux-headers`, `python-psutil`, `python-yaml`, `bubblewrap`, `gamemode`, `mangohud`, `winetricks`, `cabextract`.
Not yet tested with a real `makepkg` run.

## From source
```bash
sudo apt install python3-pyqt6 python3-requests     # or your distro's equivalents
python3 griffinhub.py
```
See Building From Source.

## What you may want installed (all formats)
| Package | Used by |
|---|---|
| `python3-psutil`, `python3-yaml` (system Python) | Process Sentry — it runs under the system `python3` |
| `dkms` + kernel headers | controller and WiFi drivers (the distro modules install them for you) |
| `bubblewrap` | plugin sandbox (without it a weaker fallback is used) |
| `gamemode`, `mangohud`, `gamescope` | Steam Wrappers |

## First launch
On first launch nothing is changed on your system. Administrator actions only happen when you press a button that needs them, and each one shows a PolicyKit prompt. Griffin Hub installs a small PolicyKit helper the first time you use such a button (see Security Model).

## Updating
Install the new package over the old one (`.deb`/`.rpm`/PKGBUILD) or replace the AppImage. Settings in `~/.local/share/griffinhub/` and `~/.config/griffinhub/` are kept.

## Uninstalling
1. **Package:** `sudo apt remove griffinhub` / `sudo dnf remove griffinhub` / `sudo pacman -R griffinhub`, or delete the AppImage.
2. **Services you installed from the app (optional):**
   ```bash
   sudo systemctl disable --now resource-sentry.service kernel-autotune.service
   sudo kernel-autotune uninstall        # removes Kernel Autotune completely, including logs
   ```
   (On OpenRC / runit use your init's equivalent — Process Sentry and Kernel Autotune list the paths.)
3. **Other system files** Griffin Hub may have written are listed in Files and Paths. The Steam launcher can be restored from **System Tune → Advanced · Steam Wrappers → Restore Original**.
4. **Your data (optional):** `~/.local/share/griffinhub/`, `~/.config/griffinhub/`, and for Game Tweaks `~/.config/griffin-game-tweaks/`, `~/.cache/griffin-game-tweaks/`, `~/.local/share/griffin-game-tweaks/` and `~/GriffinGameTweaks/` (your game prefixes — delete only if you no longer need them).