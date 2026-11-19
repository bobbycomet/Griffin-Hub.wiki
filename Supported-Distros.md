# Supported Distros

Griffin Hub is built to be **native on each distribution**: every install uses your package manager, your distro's package names, the kernel headers for the *running* kernel, and your distro's own way of rebuilding the initramfs. This is done by distro modules.

## Modules

| Module | Package manager | Claims |
|---|---|---|
| Debian / Ubuntu | `apt` | Debian, Ubuntu, Linux Mint, Pop!_OS, elementary, Zorin, KDE neon, Kali, MX, Raspberry Pi OS, Devuan, PureOS, LMDE, … |
| Arch | `pacman` | Arch, Manjaro, EndeavourOS, CachyOS, Garuda, Artix, SteamOS, ArcoLinux, BlendOS, … |
| Fedora / RHEL | `dnf` | Fedora, Nobara, Ultramarine, RHEL, CentOS Stream, AlmaLinux, Rocky, Bazzite*, … |
| openSUSE | `zypper` | Tumbleweed, Slowroll, Leap, SLE, MicroOS*, … |
| Generic | none | Everything else: installs are disabled with an explanation |

\* Image-based / read-only systems (Bazzite, Silverblue, MicroOS, Aeon…) are **detected**. Features that would install packages report why they cannot, and point to `rpm-ostree` / `ujust` / `transactional-update`.

The best-matching enabled module is chosen automatically from `/etc/os-release` (`ID`, then `ID_LIKE`). You can switch modules off or force one in **Plugins → Distro Modules**.

## Feature matrix
Generated from the modules themselves. "✔" = Griffin Hub can install it natively; "—" = not offered on that distro (the UI shows the reason).

| Feature | Ubuntu 24.04 | Debian 13 | Arch | Fedora | openSUSE TW |
|---|---|---|---|---|---|
| NVIDIA proprietary (current / R580 row) | ✔ | ✔ | ✔ | ✔ | ✔ |
| NVIDIA 570 branch | ✔ | — | — | — | — |
| NVIDIA 550 branch | ✔ | — | — | — | — |
| NVIDIA open kernel module | ✔ | — | ✔ | — | ✔ |
| CUDA libraries | ✔ | ✔ | ✔ | ✔ | ✔ |
| NVENC / NVDEC | ✔ | ✔ | ✔ | ✔ | ✔ |
| nvidia-settings | ✔ | ✔ | ✔ | ✔ | ✔ |
| Swap to nouveau (hardware swap) | ✔ | ✔ | ✔ | ✔ | ✔ |
| AMD Xorg driver | ✔ | ✔ | ✔ | ✔ | ✔ |
| AMD ROCm | ✔ | ✔ | ✔ | ✔ | ✔ |
| AMD Vulkan (RADV) | ✔ | ✔ | ✔ | ✔ | ✔ |
| AMD VA-API | ✔ | ✔ | ✔ | ✔ | ✔ |
| Intel media driver (VA-API) | ✔ | ✔ | ✔ | ✔ | ✔ |
| Intel Xorg driver | ✔ | ✔ | ✔ | ✔ | ✔ |
| Joystick / PlayStation tools | ✔ | ✔ | ✔ | ✔ | ✔ |
| xone (Xbox wireless) | ✔ | ✔ | ✔ | ✔ | ✔ |
| xpadneo (Xbox Bluetooth) | ✔ | ✔ | ✔ | ✔ | ✔ |
| r8168 Ethernet | ✔ | ✔ | ✔ | ✔ | ✔ |
| Broadcom wl | ✔ | ✔ | ✔ | ✔ | ✔ |
| Broadcom b43 firmware | ✔ | ✔ | ✔ | — | — |
| Broadcom brcm firmware | ✔ | ✔ | ✔ | ✔ | ✔ |
| Newer kernel for WiFi (RTL8852AE) | ✔ | ✔ | ✔ | ✔ | ✔ |
| RTL8821CE (DKMS) | ✔ | ✔ | ✔ | ✔ | ✔ |
| RTL8822BE (DKMS) | ✔ | ✔ | ✔ | ✔ | ✔ |
| RTL8723DE (DKMS) | ✔ | ✔ | ✔ | ✔ | ✔ |
| xpad-noone | ✔ | ✔ | ✔ | ✔ | ✔ |
| paroj/xpad | ✔ | ✔ | ✔ | ✔ | ✔ |
| hid-tmff2 (Thrustmaster) | ✔ | ✔ | ✔ | ✔ | ✔ |
| DKMS build dependencies | ✔ | ✔ | ✔ | ✔ | ✔ |
| linux-firmware | ✔ | ✔ | ✔ | ✔ | ✔ |
| Gaming packages | ✔ | ✔ | ✔ | ✔ | ✔ |
| winetricks + cabextract (Game Tweaks) | ✔ | ✔ | ✔ | ✔ | ✔ |

### Why a "—"?
- Debian 13 / NVIDIA 570 branch: Debian packages a single NVIDIA branch - use the first option (nvidia-driver).
- Debian 13 / NVIDIA 550 branch: Debian packages a single NVIDIA branch - use the first option (nvidia-driver).
- Debian 13 / NVIDIA open kernel module: Debian's repositories do not provide a separate open-module driver package that Griffin Hub can verify - use the first option (nvidia-driver).
- Arch / NVIDIA 570 branch: Arch does not package this branch - use the first option (current repository driver). Legacy branches exist in the AUR (nvidia-580xx-dkms).
- Arch / NVIDIA 550 branch: Arch does not package this branch - use the first option (current repository driver). Legacy branches exist in the AUR (nvidia-470xx-dkms).
- Fedora / NVIDIA 570 branch: RPM Fusion offers the current driver and the legacy 580xx, 470xx and 390xx branches only - use the first option.
- Fedora / NVIDIA 550 branch: RPM Fusion offers the current driver and the legacy 580xx, 470xx and 390xx branches only - use the first option.
- Fedora / NVIDIA open kernel module: RPM Fusion ships a single akmod-nvidia package - use the first option. See rpmfusion.org/Howto/NVIDIA for kernel-module flavour options.
- Fedora / Broadcom b43 firmware: Fedora does not package the b43 firmware installer - use the Broadcom wl (RPM Fusion) option for these chips.
- openSUSE TW / NVIDIA 570 branch: NVIDIA's openSUSE repository tracks one driver branch - use the first option.
- openSUSE TW / NVIDIA 550 branch: NVIDIA's openSUSE repository tracks one driver branch - use the first option.
- openSUSE TW / Broadcom b43 firmware: openSUSE does not package the b43 firmware installer - use the Broadcom wl (Packman) option for these chips.

## What is consistent everywhere
* DKMS builds always use headers for the **running kernel**, with fallbacks.
* After driver changes the initramfs is regenerated with whatever your system has (`update-initramfs`, `mkinitcpio`, `dracut` or `mkinitrd`).
* If Secure Boot is enabled, installs print the steps needed to enrol a Machine Owner Key so the module can load.
* Unknown package names fail with a clear "not available in your enabled repositories" message instead of a half-finished install.

## Testing status
| Distro family | How it was tested |
|---|---|
| Debian / Ubuntu | Run for real; every package name checked against the Ubuntu 24.04 archive |
| Arch, Fedora, openSUSE | Scripts executed against stub package managers (kernel flavours, AUR build as user, RPM Fusion vs EPEL, openSUSE NVIDIA repo, DKMS parsing…) and checked against current distro documentation. **No real installs yet** — see [Known Issues](Known-Issues). |

Package names without a confirmed source use "first available" fallbacks or fail with a clear message: ROCm and the joystick tools (Fedora/openSUSE/Arch), AMD VA-API (Arch/openSUSE), `nvidia-settings` and NVENC libraries (openSUSE), `r8168` (Arch), and RHEL clones.

## Distros without a module
Void, Alpine, Gentoo, NixOS and others run Griffin Hub fine, but anything that installs software is disabled. You can write a module yourself — see Writing Distro Modules.