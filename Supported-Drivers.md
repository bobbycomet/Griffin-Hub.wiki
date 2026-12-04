# Supported Drivers

Griffin Hub's Hardware Hub offers the driver and firmware options below.
Community plugins can add support for other hardware. Some of these drivers are
developed outside the Griffin Hub project. Those third-party drivers are
maintained by their upstream maintainers and contributors; please direct
driver-specific bug reports and support requests to the linked project.

Device support depends on the exact hardware revision, kernel, firmware, and
Linux distribution. Check each upstream project's supported-device list and
your distribution's package availability before installing.

## Third-Party Controllers

### Xbox

- [xone](https://github.com/medusalix/xone) — Xbox One and Xbox Series X|S
  controllers and accessories over USB or the Xbox Wireless Adapter.
- [xpad-noone](https://github.com/medusalix/xpad-noone) — a modified xpad
  driver used alongside xone. It keeps original Xbox and Xbox 360 support when
  xone replaces the standard xpad driver; it is only needed if you use those
  older controllers.
- [xpadneo](https://github.com/atar-axis/xpadneo) — Xbox One, Series X|S, and
  Elite 2 controllers over Bluetooth. Use xone for USB or the wireless adapter.
- [paroj/xpad](https://github.com/paroj/xpad) — a community xpad fork for Xbox,
  Xbox 360, and some Xbox One controllers over USB. It does not support the
  Xbox Wireless Adapter.

### Racing simulators

- [hid-tmff2](https://github.com/Kimplul/hid-tmff2) — force-feedback support
  for supported Thrustmaster wheels. See the upstream project's supported
  devices and firmware requirements; support varies by wheel.

## Other Controller Support

- **Xbox xpad** — the Linux kernel's built-in driver supports Xbox and Xbox 360
  controllers and basic Xbox One USB support. It is already part of the kernel.
- **PlayStation** — the kernel's `hid-playstation` driver supports modern
  PlayStation controllers; DualShock 4 also works natively over USB or
  Bluetooth. Griffin Hub's controller setup can install the joystick tools
  package where the distribution provides it.

## Wi-Fi

### Realtek

These are community-maintained, out-of-tree DKMS drivers offered for specific
chipsets. They rebuild for kernel updates, but kernel compatibility and device
coverage are determined by their upstream projects.

- [RTL8821CE](https://github.com/tomaspinho/rtl8821ce)
- [RTL8822BE](https://github.com/nickhardiman/rtl8822be)
- [RTL8723DE](https://github.com/smlinux/rtl8723de)
- **RTL8188EE** — uses the kernel's `rtl8188ee` driver. The Hardware Hub
  offers a power-management configuration for systems experiencing packet loss;
  it does not install a separate driver.
- **RTL8852AE** — uses the kernel's `rtw89_8852ae` driver and requires Linux
  5.16 or newer. The Hardware Hub offers a kernel update option for systems
  running an older kernel.

### Broadcom

- **Broadcom `wl` (STA)** — Broadcom's proprietary driver, installed through
  distribution packages or repositories. The Hardware Hub offers it for
  chipsets including BCM43142, BCM4360, BCM43228, and some BCM4352 revisions.
  Availability and repository setup differ by distribution.
- [`b43`](https://wireless.wiki.kernel.org/en/users/drivers/b43) — an
  in-kernel driver offered for BCM4312/4313 and BCM4321/4322. It requires
  compatible firmware, which Griffin Hub can install where the distribution
  provides it. The firmware installer is not available on every supported
  distribution.
- **Broadcom `brcmfmac`** — the in-kernel driver offered for some BCM4352
  revisions. Griffin Hub can install the required `brcm` firmware package; some
  revisions may need the proprietary `wl` driver instead.

### Kernel updates

Some adapters work with a newer kernel's built-in driver rather than an
additional third-party module. Griffin Hub can offer a distribution-native
kernel update option for Wi-Fi troubleshooting. This is an update action, not
a separate Wi-Fi driver.

## Other Network Adapters

- [r8168](https://github.com/mtorromeo/r8168) — community DKMS driver for
  certain Realtek **wired Ethernet** adapters. This is not a Wi-Fi driver.

## Notes

- Griffin Hub provides distribution-specific installation recipes; it does not
  guarantee that every listed driver supports every device or kernel.
- DKMS drivers require matching kernel headers. Secure Boot may also require
  signing the built module before Linux will load it.
- For device-specific support, installation instructions, and release updates,
  follow the upstream project or your distribution's documentation.
