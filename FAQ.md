# FAQ

**Is it safe?** It only changes the system when you press a button that needs it, each admin action goes through a PolicyKit prompt, and every file it writes is listed. See Security Model.

**Does it work on my distro?** Debian/Ubuntu, Arch, Fedora/RHEL and openSUSE families are supported natively; see [Supported Distros](Supported-Distros). Other distros run the app but with installs disabled.

**Why do some driver rows say "Not available"?** Your distribution doesn't package that option (for example Arch only ships NVIDIA's current branch). The row explains the alternative.

**Do I need to install anything for the AppImage?** No (glibc 2.34+). You still need a PolicyKit agent in your session for admin actions.

**What's the difference between Griffin Play and Game Tweaks?** *Griffin Play* applies known fixes to games (mostly Steam games) from a community database. *Game Tweaks* takes a Windows game that ships its **own launcher EXE** and sets up a Proton prefix for it — see Game Tweaks.

**Does Game Tweaks need Steam?** Yes, Proton comes from Steam — even in standalone mode, which just avoids adding a Steam shortcut.

**What is Kernel Autotune?** A boot-time tool that detects your hardware and applies tuned kernel settings (CPU governor, memory, huge pages, zram, I/O scheduler, network). See Kernel Autotune.

**What is Process Sentry?** A background service that throttles processes that misbehave and leaves games alone. See Process Sentry.

**Why is the Kernel Autotune tab missing?** It appears after Kernel Autotune is installed. Before that the **Live Tuning** tab is shown, and it has the install button.

**Are plugins safe?** They are scanned, may only run allow-listed commands without root, and are sandboxed with bubblewrap when it is installed. See Plugins and Security Model.

**Does Griffin Hub phone home?** There is no telemetry or analytics code. It contacts the network only for features you use:
* **Update check** — GitHub releases API for `bobbycomet/GriffinHub`.
* **Plugin store** — the plugin index and files from jsDelivr (`bobbycomet/GriffinHub-Plugins`).
* **Griffin Play** — the games database (`bobbycomet/ProtonFix` on GitHub), ProtonDB report summaries, and GE-Proton releases when you install one.
* **Game Tweaks** — winetricks and cabextract downloads (checksum-verified).
* **Driver installs** — your package manager's repositories, and GitHub for out-of-tree drivers (xone, xpadneo, hid-tmff2, Realtek) when you choose them.

**Where are my settings?** `~/.local/share/griffinhub/settings.json` — Files and Paths.

**Can I use it without a GPU / on a laptop with hybrid graphics?** The Dashboard and System Tune work anywhere. The GPU Hub detects the cards it can; unsupported sensors show "not available".

**How do I contribute a game fix?** Add it to the games database — Games Database.

**How do I add support for my distro?** Write a distro module — Writing Distro Modules.

**Which license is it under?** Not yet specified — see [Known Issues](Known-Issues#license).